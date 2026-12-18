# Propuesta de Trabajo — Entrega 01: Fundamentos, Entorno Organizacional y Gestión de Riesgos

- **Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)
- **Alcance:** Secciones **1, 2 y 3** de la Guía de Prácticas #01 (entregable 100 % documental; **sin escaneos ni pruebas activas**).
- **Fecha de cierre en EVA:** Domingo **20 de diciembre de 2026, 23:59** (Ecuador continental).
- **Valor:** 10 puntos (PII–APE).

---

## 1. Organización Seleccionada y Enfoque de Datos

Se trabajará bajo la **Opción C (Institución real con datos públicos)**:

- **Institución:** Gobierno Autónomo Descentralizado (GAD) Municipal del Cantón **Camilo Ponce Enríquez** (Provincia del Azuay, Ecuador).
- **Fuentes públicas oficiales de referencia:**
  - Portal web institucional: <https://www.camiloponce.gob.ec/camiloponce2020/>
  - Portal de Transparencia (LOTAIP 2025): <https://www.camiloponce.gob.ec/camiloponce2020/index.php/lotaip/transparencia-2025>

### Convención obligatoria de etiquetado de datos

Para garantizar transparencia académica y separar lo verificable de lo modelado, cada dato en los documentos llevará su etiqueta de origen:

| Etiqueta | Significado | Uso en este proyecto |
| :---: | :--- | :--- |
| 🟢 | **Público verificado** | Información observada directamente en el portal web oficial o en los literales de LOTAIP 2025 (estructura orgánica, servicios ciudadanos, presencia web). |
| 🟣 | **Generado (modelo académico)** | Topología interna de red LAN/Wi-Fi, servidores internos, bases de datos y controles ausentes modelados académicamente para el análisis. |
| 🟢🟣 | **Mixto** | Dato base público combinado con parámetros técnicos modelados. |
| ⚪ | **Juicio del analista** | Valoraciones de Confidencialidad/Integridad/Disponibilidad (CID), probabilidad, impacto y priorización de riesgos. |

### Restricciones éticas y de seguridad
- **Prohibido incluir:** contraseñas, claves API, tokens, datos personales (nombres de funcionarios, correos personales, sueldos individuales, cédulas/RUC privados) ni diagramas internos reales.
- **Prohibido ejecutar:** escaneos de puertos, pruebas de vulnerabilidades o intrusión contra `camiloponce.gob.ec`.
- El diagrama de red llevará explícitamente la leyenda: *"Modelo académico, no representa la red real"*.

---

## 2. Arquitectura de Archivos Markdown (`.md`) a Generar

Todos los artefactos se construirán en formato **Markdown** dentro de [`entregas/entrega-01-fundamentos-y-riesgos/`](./README.md) para poder revisarlos y versionarlos en GitHub en todo momento:

| # | Archivo | Carpeta | Contenido principal | Criterio de rúbrica que cubre |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `01_contexto_organizacional.md` | `evidencias/` | Sección 1.2: perfil del GAD Municipal, áreas administrativas (según LOTAIP), usuarios aproximados, servicios tecnológicos, conectividad y necesidades de protección. | Organización, activos y diagrama (2 pts) |
| 2 | `02_inventario_y_clasificacion_activos_cid.md` | `evidencias/` | Secciones 1.3 y 1.4: mínimo **12 activos** (`ACT-01`+) cubriendo las **9 categorías** (equipos, servidores, BD, apps web, autenticación, info sensible, LAN/Wi-Fi, móviles, nube) con C, I, D (1–3), total, criticidad, justificación y origen. | Organización, activos y diagrama (2 pts) |
| 3 | `03_diagrama_general_entorno_inicial.md` (+ `.drawio`) | `evidencias/` | Sección 1.5: diagrama en **Mermaid** y archivo editable `.drawio` con áreas/usuarios, LAN, Wi-Fi, servidores, BD, portal web, Internet y controles existentes/faltantes. | Organización, activos y diagrama (2 pts) |
| 4 | `04_tablas_controles_y_matriz_riesgos.md` | `evidencias/` | **Sección 2:** 8 conceptos de seguridad aplicados, relación con **ISO/IEC 27001**, **ISO/IEC 27002:2022**, **NIST CSF 2.0** y **CIS Controls v8 IG1**, 10 medidas físico/lógicas, tabla relacional y justificación de controles.<br>**Sección 3:** amenazas, perfiles de atacantes, matriz 5×5 (≥12 riesgos), mapa de calor 5×5 y hoja de ruta (`0–30 d`, `1–3 m`, `3–6 m`). | Fundamentos, estándares y controles (1 pt) + Matriz y priorización (3 pts) |
| 5 | `05_registro_procedencia_datos.md` | `evidencias/` | Registro detallado de fuentes públicas (`🟢`) con URL/literal LOTAIP y datos modelados (`🟣`) con su justificación de plausibilidad. | Transparencia metodológica (soporte transversal) |
| 6 | `INFORME_AVANCE_01.md` → `.pdf` | `documento/` | Informe formal en formato UEA: datos informativos, introducción (APA 7 ≤5 años), objetivos, desarrollo, resultados (Secciones 1–3), conclusiones parciales, bibliografía y anexos. | Informe y evidencias (1 pt) |
| 7 | `DIAPOSITIVAS_AVANCE_01.md` → `.pdf` | `presentacion/` | 10 diapositivas en formato **Marp (16:9)** con el resumen ejecutivo del avance y aviso de procedencia de datos. | Diapositivas y guion (1 pt) |
| 8 | `GUION_EXPOSICION_AVANCE_01.md` | `guion-video/` | Guion cronometrado de **5 a 7 minutos** (~650–900 palabras, ~130 ppm) lámina por lámina, explicando el caso, **un riesgo prioritario** y su tratamiento. | Diapositivas y guion (1 pt) + Video (1 pt) |
| 9 | `README.md` | raíz de entrega | Índice de materiales, enlace al video en Teams/OneDrive, tabla de cumplimiento de rúbrica (10 pts) y checklist final. | Repositorio y organización (1 pt) |

---

## 3. Plan de Ejecución Paso a Paso

1. **Fase 1 — Levantamiento y Contexto (Sección 1):**
   - Revisar en `transparencia-2025` los literales públicos relevantes (estructura orgánica, servicios, presencia web) sin extraer datos personales.
   - Generar `01_contexto_organizacional.md`, `02_inventario_y_clasificacion_activos_cid.md` y `05_registro_procedencia_datos.md`.
   - Generar `03_diagrama_general_entorno_inicial.md` (Mermaid) y su equivalente `.drawio`.
2. **Fase 2 — Estándares, Controles y Riesgos (Secciones 2 y 3):**
   - Construir `04_tablas_controles_y_matriz_riesgos.md` verificando cada código de control de ISO/IEC 27002:2022, NIST CSF 2.0 y CIS Controls v8 IG1.
   - Justificar probabilidades, impactos y criterios de priorización.
3. **Fase 3 — Documentación Formal y Exposición:**
   - Redactar `INFORME_AVANCE_01.md` y exportarlo a PDF.
   - Crear `DIAPOSITIVAS_AVANCE_01.md` (Marp) y `GUION_EXPOSICION_AVANCE_01.md`.
   - Grabar el video (5–7 min), subirlo con permiso de visualización y enlazarlo en el `README.md` de la entrega.
4. **Fase 4 — Auditoría y Entrega en EVA:**
   - Auditar toda la carpeta contra la rúbrica de 10 puntos (coherencia de cifras, cero datos sensibles, enlaces válidos).
   - Hacer `commit` + `push` a `main` y entregar el enlace directo de la carpeta en el EVA.

---

## 4. Siguiente Paso

Si apruebas esta propuesta, comenzaremos con la **Fase 1** generando en Markdown:
1. `evidencias/01_contexto_organizacional.md`
2. `evidencias/02_inventario_y_clasificacion_activos_cid.md`
3. `evidencias/05_registro_procedencia_datos.md`
