# SeguroData Bogotá

> Sistema de predicción y prescripción de crimen urbano para Bogotá D.C., construido sobre datos abiertos, XGBoost y OpenRouter.

**Concurso:** Datos al Ecosistema 2026 — MinTIC · Reto #2 Seguridad Ciudadana · Nivel Medio  
**Repositorio:** https://github.com/angelestrada14019/segurodata  
**Estado:** Sistema completo en producción — pipeline de datos, modelo XGBoost y los 4 módulos
desplegados con datos reales.

| Componente | URL |
|---|---|
| Frontend | https://segurodata-frontend.vercel.app |
| Backend | https://segurodata-api-production.up.railway.app |

---

## Las 4 preguntas que responde (+ 1 capa transversal)

4 módulos analíticos, cada uno respondiendo una pregunta, más una capa de participación
ciudadana (autenticación por rol, mapa interactivo) que atraviesa a los 4 — no es un
"Módulo 5" aparte, ver [[Plataforma-Ciudadana]].

| # | Pregunta | Módulo | Tecnología |
|---|---------|--------|-----------|
| 1 | ¿Qué está pasando? | Diagnóstico | React + deck.gl + Supabase Realtime |
| 2 | ¿Qué va a pasar? | Predicción | XGBoost + SHAP + ruptures |
| 3 | ¿Qué hacer? | Prescriptivo | Tabla ontológica (determinista) + LLM (diagnóstico/acción) |
| 4 | ¿Por qué? | Chatbot causal | FastAPI (Railway) + pgvector + OpenRouter |

## El diferenciador clave

> *"SeguroData no solo predice dónde habrá delitos — le dice exactamente a qué cuadrante de la Policía tiene que ir y por qué. Ese es el puente que hoy no existe entre los datos abiertos de Bogotá y la acción institucional."*

El **Módulo 3 (Prescriptivo)** combina SHAP values + detección de cambios estructurales
(`ruptures`) + tabla ontológica de intervenciones → un LLM (OpenRouter) redacta el
diagnóstico y la acción de cada variable con los números reales, mientras la entidad
responsable de cada una queda fija (nunca la decide el LLM). El **Módulo 4 (Chatbot
causal)** usa GraphRAG (FastAPI + Supabase pgvector + OpenRouter) para responder preguntas
como "¿por qué está subiendo el hurto en Kennedy?" citando noticias reales indexadas — ver
[[Fuentes-de-Datos]] para el estado actual del corpus.

---

## Navegación

### Empezar aquí

- [[Modulos]] — Los 4 módulos del sistema, perfiles de usuario y matriz de acceso por rol
- [[Arquitectura]] — Stack completo: frontend, backend, base de datos, GraphRAG, autenticación
- [[Instalacion]] — Guía paso a paso para correr el proyecto o replicar el despliegue

### Datos y metodología (criterios del concurso)

- [[Fuentes-de-Datos]] — Las 12 fuentes activas + 1 planificada: URLs, licencias, evidencia causal
- [[Investigacion-Fuentes]] — Proceso de investigación: qué se evaluó, qué se descartó y por qué
- [[Transformacion]] — Capa Silver: de dato crudo a tabla lista para el modelo
- [[Metodologia]] — CRISP-ML, validación temporal, análisis de sesgo, capa prescriptiva
- [[Analisis-Exploratorio]] — Hallazgos del EDA: distribución espacial, estacionalidad, factor socioeconómico

### Referencia técnica

- [[Supabase-Schema]] — Schema completo, RLS por tabla, RPCs y decisiones de diseño
- [[Replicacion]] — Cómo llevar SeguroData a otra ciudad colombiana

### Contexto del concurso

- [[Reglas-Concurso]] — Criterios de evaluación, checklist de entrega, decisiones de diseño
- [[Plataforma-Ciudadana]] — Roles y acceso (resumen, detalle en [[Modulos]]), roadmap de features
- [[Estado-del-Arte]] — 20+ sistemas internacionales revisados, 18 papers, diferenciación
