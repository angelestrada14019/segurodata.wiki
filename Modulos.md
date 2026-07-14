# Los Módulos del Sistema

> **Estado: en producción.**
> - **Frontend:** https://segurodata-frontend.vercel.app · **Backend:** https://segurodata-api-production.up.railway.app
> - **Backend FastAPI completo** — 7 endpoints, suite pytest verde (incl. E3 JWT end-to-end y T5 verificados en vivo contra Supabase real; conteo exacto en `backend/tests/`, crece con cada endpoint nuevo)
> - **Modelo XGBoost** — entrenado vía `scripts/train_model.py` con 18 variables y split temporal dinámico (últimos 6 meses = test, se recalcula solo en cada corrida). Test temporal actual (nov 2025 – abr 2026): acierto dentro de ±1 banda 100%, macro-F1 0.867. Reentrenamiento automatizado con quality-gate en GitHub Actions (cron semanal desactivado por decisión de diseño, se dispara manualmente)
> - **Supabase** — migraciones + RLS + hook JWT + Realtime ON. Artefactos reales del modelo (`origen='notebook_04'`): 1,918 predicciones + 34,524 SHAP + RPCs GeoJSON para el mapa. `upz_geometrias` con localidad real (112/112 UPZ, 19 localidades)
> - **change_points**: 40 breakpoints ruptures PELT cargados (F1 DAI 2018-2026), COVID 2020 validado — marcadores visibles en el mapa sobre las 112 UPZs con localidad
> - **Corpus GraphRAG**: solo El Tiempo aporta noticias reales hoy — El Espectador y El Informante Soy Yo se descartaron (ver [[Investigacion-Fuentes]]). Conteo exacto vía `SELECT count(*) FROM documents_corpus` (crece con cada corrida de `index_corpus.py`, no se fija un número aquí a propósito)
> - **Frontend React** — 4 módulos + modal de 5 pestañas + Panel Admin construidos y verificados con datos reales. Pendiente: heatmap día×hora (Plotly, menor prioridad).

La aplicación responde 5 preguntas: 4 módulos analíticos (Diagnóstico · Predicción · Prescriptivo · Chatbot causal) más una capa de participación ciudadana (autenticación, mapa interactivo con modal, alertas comunitarias — ver [[Plataforma-Ciudadana]]).

## Perfiles de Usuario

Cuatro perfiles acceden a módulos distintos según su necesidad operacional:

| Perfil | Rol técnico | Módulos que usa | Pregunta clave |
|---|---|---|---|
| **Comandante de Cuadrante / CAI** | `COMANDANTE_CAI` | 1 (ciudad completa), 2 y 3 (solo su cuadrante) | ¿A dónde mando el patrullaje esta semana? |
| **Secretaría Distrital de Seguridad** | `ANALISTA_SDSCJ` | 1, 2, 3, 4 (todas las UPZs) | ¿Qué zonas requieren intervención estructural? |
| **Ciudadano / Habitante de Bogotá** | `CIUDADANO` | 1 (lectura), 4 (chatbot básico), reportes y pánico (opcional) | ¿Es seguro mi barrio hoy? |
| **Periodista / Investigador** | `CIUDADANO` | 1, 4 | ¿Por qué aumentó el crimen en X zona? |

> El diseño de cada módulo prioriza al usuario principal: lenguaje operacional (no jerga de ML), acciones concretas con nombre de CAI y teléfono, sin visualizaciones académicas innecesarias.

---

---

## Módulo 1 — Diagnóstico ("¿Qué está pasando?")

**Usuarios:** Secretaría de Seguridad, ciudadano informado, periodista  
**Tecnología:** React + deck.gl + Supabase Realtime

- **Mapa WebGL interactivo**: choropleth de Bogotá, 112 UPZs coloreadas por nivel de riesgo actual. Hover muestra estadísticas de la UPZ. Click activa el panel de detalle.
- **Zoom adaptativo**: vista ciudad completa → 20 Localidades (zoom < 12) → 112 UPZs (zoom ≥ 12), transición automática según el nivel de zoom. El usuario ve primero la ciudad entera, luego el detalle de zona.
- **Modal de análisis por zona (5 pestañas)**: clic en cualquier UPZ abre un panel lateral contextualizado en esa zona:
  - 📊 **Descripción** — serie histórica NUSE, top 3 tipos de incidente, tendencia últimas 8 semanas
  - 🔮 **Predicción** — nivel de riesgo XGBoost del próximo mes + probabilidades + proyección +4 semanas
  - 💡 **Sugerencia** — diagnóstico causal SHAP + recomendación prescriptiva + CAI responsable
  - 📚 **Fuentes** — noticias citadas sobre esta UPZ; botón propio "Generar fuentes de esta UPZ" o se completa automáticamente al preguntar en la pestaña Chatbot
  - 💬 **Chatbot** — pregunta libre contextualizada en la UPZ seleccionada
- **Capas toggleables**: 5 capas reales — cuadrantes de Policía, cambios estructurales (`ruptures`), cámaras Salvavidas SDM, alumbrado público UAESP y estaciones TransMilenio, todas con geometría real en Supabase. Acceso público en 4 de las 5; solo cuadrantes de Policía requiere sesión (expone nombre de CAI y teléfono) — ver [Matriz de acceso por rol](#matriz-de-acceso-por-rol)
- **Slider temporal**: navega los meses históricos de `predicciones`, recolorea el mapa
- **Tendencia con change points**: marcadores en el mapa para las UPZs con un punto de ruptura reciente (`ruptures` sobre F1 DAI 2018–2026)
- **Realtime**: suscripción a inserciones nuevas en `silver_upz_mes` — notifica con un aviso en pantalla cuando llega un dato nuevo para la UPZ que se está viendo

---

## Módulo 2 — Predicción ("¿Qué va a pasar?")

**Usuarios:** Comandante de CAI, planeación policial  
**Tecnología:** XGBoost + SHAP + FastAPI (Railway) + Supabase

> **¿Qué predice exactamente?** XGBoost predice el nivel de riesgo del **próximo mes**, no el estado actual. Las features de entrada (n_delitos de las últimas 4, 8 y 12 semanas, tendencia reciente, delitos en UPZs vecinas, cobertura policial, clima, estacionalidad, estrato) describen el presente — el modelo aprendió qué nivel de riesgo sigue a cada combinación de esas condiciones. El output categórico (CRÍTICO/ALTO/MEDIO/BAJO) es la predicción del período siguiente. Ejemplo: si Kennedy tuvo 43 hurtos en las últimas 4 semanas con baja cobertura de cuadrantes y es temporada de diciembre → el modelo predice ALTO para enero con 82% de probabilidad.

- **Predicción por UPZ**: seleccionar UPZ + mes → FastAPI `/predict` → nivel de riesgo CRÍTICO/ALTO/MEDIO/BAJO + probabilidades de cada clase
- **Mapa predictivo**: todas las 112 UPZs coloreadas rojo/naranja/amarillo/verde para el mes seleccionado
- **Top-10 UPZs en riesgo ALTO o CRÍTICO**: tabla con las UPZs más críticas + nombre del CAI responsable
- **SHAP values**: los 3 features que más explican el riesgo en esa UPZ (cargados desde Supabase — pre-computados, sin cálculo on-demand)
- **Cambio estructural**: indicador si la UPZ tiene un breakpoint reciente (ruptures) — "Riesgo estructural persistente" vs "Pico temporal"
- **Proyección temporal +4 semanas**: gráfica de tendencia con `lag4sem` y `lag8sem` del Silver — muestra si la UPZ está subiendo o bajando de categoría, con banda de confianza (±1 desv. est. de los últimos 3 meses). El `n_delitos` proyectado se pasa al modelo para calcular la probabilidad de clase futura. Ejemplo de output: *"A este ritmo, UPZ Kennedy escalará de MEDIO a ALTO en ~3 semanas."*

---

## Módulo 3 — Prescriptivo ("¿Qué hacer?")

**Usuarios:** Comandante de CAI, Secretaría de Seguridad  
**Tecnología:** Tabla ontológica + SHAP + ruptures + OpenRouter

Este módulo no dice "hay riesgo ALTO". Dice **quién actúa, qué hace, cuándo y por qué**.

### Cómo funciona — diseño híbrido (determinista + LLM):

```
1. Usuario selecciona UPZ en el mapa
2. Sistema obtiene: SHAP top-3 features (con % de peso real) + nivel de riesgo +
   tipo de delito predominante + ¿hay breakpoint reciente?
3. Por cada feature: lookup DETERMINISTA en la tabla ontológica → entidad_responsable
   fija (nunca la decide el LLM — atribuir mal una responsabilidad institucional es un
   error grave, no un detalle de redacción)
4. El LLM configurado (OpenRouter — variable LLM_MODEL en Railway) redacta el
   diagnóstico y la acción de CADA feature citando el % y la dirección reales, más un
   resumen ejecutivo — en JSON estructurado, nunca copiando un texto fijo
5. Si el LLM falla o su respuesta no es JSON válido: esa variable puntual degrada al
   texto de referencia de la ontología — nunca se rompe la respuesta completa
```

> *"**UPZ 44 — Américas (Kennedy)**: el factor dominante es la baja cobertura de
> cuadrantes (34% del peso del modelo), agravada por un repunte de hurtos en las
> últimas 4 semanas (21% del peso). Tipo de delito predominante: hurto a personas.*
>
> *Intervención recomendada:*
> *• **MEBOG/SIJIN**: con solo 34% de cobertura relativa, operativo de inteligencia +
> saturación de cuadrante 48h*
> *• **CAI Américas**: Cra 68 #6-05, tel 3820000*"

La tabla ontológica completa (17 filas: feature → entidad responsable → texto de
referencia) vive en `backend/app/data/tabla_ontologica_seed.json` — no se reproduce aquí
para evitar que esta página quede desactualizada cada vez que cambie una fila (ya pasó:
ver historial de esta sección). El mapeo determinista y la lógica de redacción están en
`backend/app/services/prescribe_service.py`.

---

## Módulo 4 — Chatbot Causal ("¿Por qué?")

**Usuarios:** Ciudadano, periodista, funcionario distrital, investigador  
**Tecnología:** FastAPI (Railway) + pgvector + OpenRouter (GraphRAG)

Permite preguntas en lenguaje natural. El sistema busca en el knowledge graph de noticias + Plan de Desarrollo:

**Ejemplo de interacción:**

> 👤 *"¿Por qué aumentó el hurto en Kennedy en octubre 2023?"*
>
> 🤖 *"Según una nota de El Tiempo de noviembre 2023, el incremento en Kennedy (especialmente UPZs Américas y Timiza) coincide con: (1) el desplazamiento de grupos dedicados al hurto de celulares desde La Candelaria tras operativos de octubre, y (2) el inicio de obras IDU en Av. 1° de Mayo que redujo la visibilidad policial en la zona. El Plan de Desarrollo 2024-2027 contempla la instalación de 45 cámaras adicionales en las UPZs afectadas (meta 2.3.1 del Programa Bogotá Avanza en Seguridad)."*

El chatbot cita fuentes reales con título del artículo, medio y fecha — no genera respuestas genéricas. El modelo LLM se configura vía variable de entorno `LLM_MODEL` en FastAPI (Railway). Por defecto: `google/gemini-2.5-flash-lite` vía OpenRouter (costo marginal, menos de US$0.001 por consulta — los modelos verdaderamente gratis de OpenRouter resultaron poco confiables en pruebas: rate-limited por el proveedor o con respuestas incoherentes). La `OPENROUTER_API_KEY` permanece en Railway — nunca se expone al browser.

---

## Matriz de acceso por rol

La plataforma tiene 4 roles con acceso diferenciado via Supabase Auth + RLS:

| Módulo / Feature | Sin login | CIUDADANO | COMANDANTE_CAI | ANALISTA_SDSCJ | ADMIN |
|---|---|---|---|---|---|
| Mapa heatmap (Módulo 1) | ✅ lectura | ✅ | ✅ | ✅ | ✅ |
| Capas mapa: TransMilenio, Cámaras, Alumbrado | ✅ | ✅ | ✅ | ✅ | ✅ |
| Capa mapa: Cuadrantes de Policía | ❌ | ✅ | ✅ | ✅ | ✅ |
| Modal 5 pestañas por UPZ | ✅ parcial | ✅ | ✅ | ✅ | ✅ |
| Predicción por UPZ (Módulo 2) | ❌ | ❌ | ✅ solo su cuadrante | ✅ todas | ✅ |
| Proyección +4 semanas | ❌ | ❌ | ✅ su zona | ✅ | ✅ |
| Prescriptivo (Módulo 3) | ❌ | ❌ | ✅ solo su cuadrante | ✅ | ✅ |
| Chatbot causal (Módulo 4) | ❌ | ✅ básico | ✅ | ✅ + SHAP completo | ✅ |
| Reportes comunitarios (opcional) | ❌ | ✅ | ✅ recibe alertas | ✅ | ✅ |
| Botón de pánico (opcional) | ❌ | ✅ | ✅ recibe alarma | ✅ | ✅ |
| Gestión de usuarios | ❌ | ❌ | ❌ | ❌ | ✅ |

*Implementación: Supabase Auth (email + magic link) + RLS por `cuadrante_asignado` en JWT claim. La predicción filtra UPZs usando el mapeo `cuadrante_id → upz_cod` de F4 Cuadrantes (Supabase PostGIS).  
Ver detalles técnicos en [[Arquitectura#autenticación-y-control-de-acceso]] y [[Plataforma-Ciudadana]].*
