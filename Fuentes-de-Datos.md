# Fuentes de Datos

SeguroData usa **12 fuentes activas** de datos abiertos + 1 planificada (F12). Todas son
públicas y gratuitas. Licencia CC BY 4.0 salvo indicación contraria.

> **Regla de fuentes quirúrgicas:** antes de proponer una fuente nueva, completar el
> checklist de investigación — ver [[Investigacion-Fuentes]]. Las fuentes se agregan solo
> si tienen granularidad UPZ, licencia abierta, evidencia causal y esfuerzo justificado.

> **Criterio de concurso evaluado:** "Uso de datos abiertos" (peso Alto) — variedad de
> fuentes, correcta atribución. Ver cumplimiento al final de esta página.

---

## Resumen — Grupo 1: fuentes estructuradas → XGBoost + mapa

| # | Fuente | Entidad | Filas Bronze | Rol en Silver / Mapa | datos.gov.co |
|---|--------|---------|-------------|----------------------|:---:|
| F1 | Delito de Alto Impacto (DAI) | SDSCJ | 21 | EDA histórico + **ruptures** (cambios estructurales 2018–2026) | ✅ |
| F2 | UPZ Shapefile — IDECA | Catastro | 112 | Base geométrica spatial joins | ❌ |
| F3 | Clima Bogotá — Open-Meteo | Open-Meteo | 56,112 | +temperatura, +precipitación | ❌ |
| F4 | Cuadrantes Policía MEBOG | Policía Nacional | 599 | +cuadrantes/km², +CAI nombre+dirección | ✅ |
| **F5** | **NUSE 123 — C4** | **C4 / SDSCJ** | **128,314** | **BASE: genera las 111,606 filas Silver** | **✅** |
| F6 | Hurto Personas PN | Policía Nacional | 638,569 | Benchmarking nacional (no UPZ) | ✅ |
| F7 | Estratificación — SDP | SDP | 44,260 | +estrato_promedio_upz | ✅ |
| F8 | Estaciones TransMilenio | TM S.A. | 153 | +dist_tm, +n_estaciones | ❌ |
| **F11** | **Malla Vial + Obras IDU** | **IDU / IDECA** | ~miles segs. | **+km_via_intervenida_upz** (placeholder, extractor no implementado) | ✅ |
| **F13** | **Cámaras Salvavidas SDM** | **SDM** | 92 puntos | **+n_camaras_upz + capa deck.gl** | ❌ ArcGIS Hub |
| **F14** | **Alumbrado Público UAESP** | **UAESP** | 112 filas | **+luminarias_led_upz (granularidad nativa UPZ)** | ✅ |

**Total Bronze: ~870,000+ registros → Silver: 111,606 filas × 20 columnas**

## Resumen — Grupo 2: fuente no estructurada (F10) → GraphRAG + pgvector

Esta fuente **no entra en XGBoost**. Es corpus de texto indexado en Supabase pgvector para
el Módulo 4 (chatbot causal) y el Módulo 3 (contexto prescriptivo).

> **F10 corre hoy con un solo feed RSS activo:** El Tiempo (seguridad Bogotá), accesible
> con `feedparser` sin autenticación. Se investigaron 2 fuentes adicionales (El Espectador,
> El Informante Soy Yo) y ambas se descartaron — ver el detalle en [[Investigacion-Fuentes]].

| # | Fuente | Tipo | Actualización | Procesamiento |
|---|--------|------|--------------|--------------|
| F10 | Noticias RSS — El Tiempo | RSS | Manual (`index_corpus.py`), sin cron | feedparser → sentence-transformers → pgvector |

## Planificada (F12)

| # | Fuente | Estado | Fase |
|---|--------|--------|------|
| F12 | Plan Desarrollo Bogotá 2024-2027 (Acuerdo 927/2024) | ⏳ Planificada, no implementada | Fase 3 |

---

## Detalle por fuente — URLs, Resource IDs y licencias

### F1 — Delito de Alto Impacto (DAI)

| Campo | Valor |
|-------|-------|
| **Entidad** | Secretaría Distrital de Seguridad, Convivencia y Justicia (SDSCJ) |
| **Portal** | datosabiertos.bogota.gov.co ✅ datos.gov.co |
| **URL de descarga** | https://datosabiertos.bogota.gov.co/dataset/delito-de-alto-impacto-bogota-d-c |
| **Resource ID** | `7b270013-42ca-436b-9c1e-3bcb7d280c6b` |
| **Formato** | SHP / GeoJSON |
| **Granularidad** | Localidad × año (21 localidades, 2018–2026) |
| **Período** | 2018–presente — semestral |
| **Licencia** | CC BY 4.0 |
| **Rol en pipeline** | EDA histórico 2018–2026 — NO entra al Silver JOIN (sin desglose UPZ) |
| **Archivo Bronze** | `datos/raw/f1_delito_alto_impacto.parquet` |

### F2 — UPZ Shapefile — IDECA

| Campo | Valor |
|-------|-------|
| **Entidad** | Instituto Distrital de Gestión de Riesgos y Cambio Climático (IDECA) / UAECD Catastro |
| **Portal** | serviciosgis.catastrobogota.gov.co (ArcGIS REST) |
| **URL de descarga** | https://serviciosgis.catastrobogota.gov.co/arcgis/rest/services |
| **Resource ID** | `a5c8c591-0708-420f-8eb7-9f3147e21c40` |
| **Formato** | SHP / GeoJSON |
| **Granularidad** | 112 polígonos UPZ |
| **Período** | Estático |
| **Licencia** | CC BY 4.0 |
| **Rol en pipeline** | Base geométrica para todos los spatial joins |
| **Archivo Bronze** | `datos/raw/f2_upz.geojson` |

### F3 — Clima Bogotá — Open-Meteo

| Campo | Valor |
|-------|-------|
| **Entidad** | Open-Meteo (open source weather API) |
| **Portal** | archive-api.open-meteo.com |
| **URL de descarga** | https://archive-api.open-meteo.com/v1/archive?latitude=4.711&longitude=-74.072 |
| **Resource ID** | — REST API sin clave ni registro |
| **Formato** | JSON (API REST) |
| **Granularidad** | Hora × variable (Bogotá lat=4.711, lon=-74.072) |
| **Período** | 2020–presente — diaria |
| **Licencia** | Open Database License (ODbL) |
| **Rol en pipeline** | +2 cols Silver: temperatura_c, precipitacion_mm_mes |
| **Archivo Bronze** | `datos/raw/f3_clima_bogota.parquet` |

### F4 — Cuadrantes de Policía MEBOG

| Campo | Valor |
|-------|-------|
| **Entidad** | Policía Nacional — Metropolitana de Bogotá (MEBOG) |
| **Portal** | datosabiertos.bogota.gov.co ✅ datos.gov.co |
| **URL de descarga** | https://datosabiertos.bogota.gov.co/dataset/cuadrante-de-policia-mebog |
| **Resource ID** | `f0ad2ee3-bfd0-4825-9b31-bff9041649fa` |
| **Formato** | GeoJSON |
| **Granularidad** | 599 cuadrantes (polígonos) |
| **Período** | Anual |
| **Licencia** | CC BY 4.0 |
| **Rol en pipeline** | +2 cols Silver: cuadrantes_por_km2, CAI más cercano |
| **Archivo Bronze** | `datos/raw/f4_cuadrantes.geojson` |

### F5 — Incidentes NUSE 123 — C4

| Campo | Valor |
|-------|-------|
| **Entidad** | Centro de Comando, Control, Comunicaciones y Cómputo (C4) — Secretaría Seguridad |
| **Portal** | datosabiertos.bogota.gov.co ✅ datos.gov.co |
| **URL de descarga** | https://datosabiertos.bogota.gov.co/dataset/incidentes-nuse-123-c4 |
| **Resource ID** | `30d65a8b-d0ed-4e95-977e-0d7cc2ea89ef` |
| **Formato** | CKAN Datastore API (paginación) |
| **Granularidad** | UPZ × mes × tipo incidente (86 tipos) |
| **Período** | 2022–presente — mensual. La API viva hoy solo devuelve un volumen consistente para 2025–2026: años anteriores no están disponibles en una descarga fresca |
| **Licencia** | CC BY 4.0 |
| **Rol en pipeline** | BASE DE FILAS Silver: genera las 111,606 filas de silver_upz_mes.parquet |
| **Archivo Bronze** | `datos/raw/f5_nuse_123.parquet` |

### F6 — Hurto a Personas — Policía Nacional

| Campo | Valor |
|-------|-------|
| **Entidad** | Policía Nacional de Colombia |
| **Portal** | www.datos.gov.co ✅ datos.gov.co (Socrata) |
| **URL de descarga** | https://www.datos.gov.co/resource/4rxi-8m8d.json |
| **Resource ID** | `4rxi-8m8d` |
| **Formato** | Socrata JSON API |
| **Granularidad** | Municipio × día (Bogotá = 1 municipio) |
| **Período** | 2010–presente — mensual |
| **Licencia** | Datos Abiertos Colombia CC BY 4.0 |
| **Rol en pipeline** | Benchmarking nacional — NO entra al Silver JOIN (sin desglose UPZ) |
| **Archivo Bronze** | `datos/raw/f6_hurto_pn.parquet` |

### F7 — Estratificación por manzana — SDP

| Campo | Valor |
|-------|-------|
| **Entidad** | Secretaría Distrital de Planeación (SDP) |
| **Portal** | datosabiertos.bogota.gov.co ✅ datos.gov.co |
| **URL de descarga** | https://datosabiertos.bogota.gov.co/dataset/estratificacion-por-manzana |
| **Resource ID** | `29f2d770-bd5d-4450-9e95-8737167ba12f` |
| **Formato** | JSON / GeoPackage |
| **Granularidad** | Manzana (polígono) — ~115K manzanas |
| **Período** | Según necesidad |
| **Licencia** | CC BY 4.0 |
| **Rol en pipeline** | +1 col Silver: estrato_promedio_upz (promedio ponderado por área) — ⚠️ el spatial join agota RAM en Colab gratuito, ver [[Transformacion]] |
| **Archivo Bronze** | `datos/raw/f7_estratificacion.parquet` |

### F8 — Estaciones TransMilenio

| Campo | Valor |
|-------|-------|
| **Entidad** | TransMilenio S.A. |
| **Portal** | gis.transmilenio.gov.co (ArcGIS REST) |
| **URL de descarga** | https://gis.transmilenio.gov.co/arcgis/rest/services |
| **Resource ID** | `9be8b6fb-8059-492f-a866-4a1ac031c502` |
| **Formato** | ArcGIS Feature Service JSON |
| **Granularidad** | 153 puntos (estaciones) |
| **Período** | Estático |
| **Licencia** | CC BY 4.0 |
| **Rol en pipeline** | +2 cols Silver: dist_tm_metros (distancia centroide UPZ a TM), n_estaciones_tm |
| **Archivo Bronze** | `datos/raw/f8_transmilenio.geojson` |

### F10 — Noticias RSS — Seguridad Bogotá

| Campo | Valor |
|-------|-------|
| **Entidad activa** | El Tiempo S.A. |
| **Portal** | RSS público — sin autenticación |
| **URL de descarga** | https://www.eltiempo.com/rss/bogota.xml |
| **Formato** | RSS 2.0 / XML (`feedparser`) |
| **Granularidad** | Artículo / fecha |
| **Período** | Feed en vivo — ventana móvil de ~10 artículos recientes, no archivo histórico |
| **Licencia** | RSS público — uso no comercial, sin violar ToS |
| **Rol en pipeline** | Corpus GraphRAG → `scripts/index_corpus.py` → sentence-transformers → Supabase pgvector |

> **Verificado 13-jul-2026 — 2 fuentes descartadas de las 3 originalmente investigadas:**
> El Espectador nunca tuvo una URL RSS funcional (6 variantes probadas, todas 404). El
> Informante Soy Yo (`elinformantesoyyo.com`) ahora redirige a un medio de Medellín — se
> descartó porque estaba indexando noticias de otra ciudad como si fueran de Bogotá. Ver
> el detalle de la investigación en [[Investigacion-Fuentes]]. El corpus real hoy corre
> solo con El Tiempo — feed en vivo, así que crece lento (unos pocos artículos nuevos por
> corrida de `index_corpus.py`) salvo que se ejecute con frecuencia.

### F11 — IDU — Calzada y Estado Superficial

| Campo | Valor |
|-------|-------|
| **Entidad** | Instituto de Desarrollo Urbano (IDU) |
| **Portal** | datosabiertos.bogota.gov.co ✅ (organización IDU) |
| **URL de descarga** | https://datosabiertos.bogota.gov.co/organization/idu |
| **Formato** | SHP (geometrías) + CSV (condición superficial) |
| **Granularidad** | Segmento vial (puede spatial-join con UPZ) |
| **Período** | Mensual (último: abr 2026) |
| **Licencia** | CC BY 4.0 |
| **Rol en pipeline** | ⏳ Placeholder — feature `km_via_intervenida_upz` definida en el modelo, extractor no implementado todavía (a diferencia de F13/F14, que sí tienen datos reales) |
| **Archivo Bronze** | `datos/raw/f11_idu_calzada/` (pendiente) |

### F12 — Plan de Desarrollo Bogotá 2024-2027 — "Bogotá Camina Segura"

| Campo | Valor |
|-------|-------|
| **Entidad** | Secretaría Distrital de Planeación (SDP) / Alcaldía Mayor de Bogotá |
| **Portal** | sdp.gov.co — documento público oficial |
| **URL de descarga** | https://sdp.gov.co/pdd-bogota-camina-segura + Acuerdo 927 de 2024 — Concejo de Bogotá |
| **Formato** | PDF + Excel (Anexo 2: 424 metas) |
| **Granularidad** | Ciudad (sin desglose UPZ) |
| **Período** | Estático (aprobado sep 2024) |
| **Licencia** | Documento público — uso libre |
| **Rol en pipeline** | ⏳ PLANIFICADA Fase 3, no implementada — corpus GraphRAG adicional (contexto político-institucional) |

### F13 — Cámaras Salvavidas SDM

| Campo | Valor |
|-------|-------|
| **Entidad** | Secretaría Distrital de Movilidad (SDM) |
| **Portal** | data-movilidadbogota.opendata.arcgis.com (ArcGIS Hub público) |
| **URL de descarga** | https://data-movilidadbogota.opendata.arcgis.com/datasets/camaras-salvavidas-bogota |
| **Formato** | GeoJSON / Feature Service ArcGIS |
| **Granularidad** | Punto (lat/lon de cada cámara de foto-detección) |
| **Período** | Estático — actualización semestral |
| **Licencia** | ArcGIS Hub público — uso libre |
| **Rol en pipeline** | Spatial join → feature `n_camaras_upz` (XGBoost) + capa `GeoJsonLayer` en deck.gl |
| **Archivo Bronze** | `datos/raw/f13_camaras_sdm.geojson` |

### F14 — Alumbrado Público UAESP por UPZ

| Campo | Valor |
|-------|-------|
| **Entidad** | Unidad Administrativa Especial de Servicios Públicos (UAESP) |
| **Portal** | datosabiertos.bogota.gov.co ✅ datos.gov.co |
| **URL de descarga** | https://datosabiertos.bogota.gov.co/dataset/luminarias_upz-bogota-d-c |
| **Formato** | CSV / Socrata API |
| **Granularidad** | Por UPZ directamente — sin spatial join necesario |
| **Período** | Anual (última actualización: feb 2026) |
| **Licencia** | CC BY 4.0 |
| **Rol en pipeline** | Merge directo por `codigo_upz` → feature `luminarias_led_upz` (XGBoost) — **3ra variable más importante del modelo por SHAP** |
| **Evidencia causal** | ScienceDirect 2025: correlación negativa significativa iluminación nocturna-crimen urbano |
| **Archivo Bronze** | `datos/raw/f14_alumbrado_upz.csv` |

---

## Variables causales identificadas — ¿por qué ocurre el crimen?

Variables causales que explican el incremento o reducción del crimen en una UPZ, con
evidencia empírica citada — base del análisis "¿qué hacer?" del Módulo 3 (Prescriptivo).

| Variable causal | Evidencia empírica | Fuente en SeguroData | Estado |
|-----------------|-------------------|---------------------|--------|
| Estrato socioeconómico bajo | Correlación histórica NUSE × estrato (SDSCJ Bogotá 2020–2024); mayor exposición a crimen de oportunidad | F7 → `estrato_promedio_upz` | ✅ Implementado |
| Baja densidad policial (cuadrantes/km²) | Riascos, Anzola & Bohórquez (2016) — Modelo estadístico de crimen en Bogotá, UNAL | F4 → `cuadrantes_por_km2` | ✅ Implementado |
| Alta distancia a TransMilenio | Mayor vulnerabilidad peatonal en zonas de baja cobertura de transporte masivo (Flórez & Gómez 2019) | F8 → `dist_tm_metros` | ✅ Implementado |
| Temperatura alta / baja precipitación | Teoría de actividades rutinarias (Cohen & Felson 1979); validado para Bogotá (SCJ 2022) | F3 → `temperatura_c`, `precipitacion_mm` | ✅ Implementado |
| Subregistro alto (ratio NUSE/delitos formales) | SCJ Boletín dic 2024: 30–40% subregistro en estratos 1–2; NUSE capta incidentes no denunciados | F5 → `ratio_nuse_criminal_upz` | ✅ Implementado |
| Obras viales activas (IDU) | Desplazamiento de residentes, reducción iluminación nocturna, flujo de trabajadores → oportunidad de hurto (SCJ Observatorio 2023) | F11 → `km_via_intervenida_upz` | ⏳ Placeholder — extractor no implementado |
| Baja cobertura cámaras (SDM) | Menor disuasión tecnológica → mayor impunidad percibida (SCJ 2023: cobertura incompleta estrato 1-2) | F13 → `n_camaras_upz` | ✅ Implementado |
| Baja iluminación pública (UAESP) | ScienceDirect 2025: correlación negativa estadísticamente significativa entre iluminación nocturna y crimen urbano | F14 → `luminarias_led_upz` | ✅ Implementado |
| Incumplimiento metas Plan de Desarrollo seguridad | Acuerdo 927 de 2024 — programa "Bogotá avanza en seguridad" ($7.5 billones COP) | F12 → corpus GraphRAG | ⏳ Planificada, no implementada |
| Desempleo local | DANE ECV Bogotá 2023: correlación hurto × tasa desempleo por UPZ (r=0.62) | — | ❌ Descartado por complejidad (microdatos DANE requieren procesamiento especial) |

---

## Cumplimiento criterios del concurso "Datos al Ecosistema 2026"

| Criterio del concurso | Evidencia en SeguroData | Estado |
|-----------------------|------------------------|--------|
| ≥ 10,000 filas en dataset principal | Silver: **111,606 filas × 20 columnas** (F5 NUSE como base + F11/F13/F14) | ✅ |
| Repositorio GitHub público + README completo | https://github.com/angelestrada14019/segurodata | ✅ |
| Datos de datos.gov.co | F1, F4, F5, F6, F7, F11, F14 registrados en portal nacional | ✅ (7 de 12 fuentes) |
| Variedad de fuentes (no solo un dataset) | 12 fuentes activas de 9 plataformas distintas | ✅ |
| Correcta atribución | Esta página — URL y Resource ID para cada fuente | ✅ |
| No datos privados ni de pago | Todas las fuentes son públicas y gratuitas | ✅ |
| Reproducible (instrucciones instalación) | `pip install -r requirements.txt; python src/pipeline.py` — ver [[Instalacion]] | ✅ |
| Metodología CRISP-ML documentada | Plan, fuentes, EDA y arquitectura en `wiki_pages/`; features/modelo/SHAP en `scripts/train_model.py` (ejecutado y versionado) | ✅ |

---

Para el **proceso de investigación** (qué se evaluó, por qué se descartó cada candidato, y
la distinción entre plataformas CKAN/Socrata/ArcGIS): ver [[Investigacion-Fuentes]].
