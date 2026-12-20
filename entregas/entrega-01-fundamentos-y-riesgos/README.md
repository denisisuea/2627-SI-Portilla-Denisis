# Entrega 01 — Fundamentos, Entorno Organizacional y Gestión de Riesgos

- **Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`)
- **Alcance:** Secciones **1, 2 y 3** de la Guía de Prácticas #01 (100 % documental; sin pruebas activas).
- **Caso de estudio:** **GAD Municipal del Cantón Camilo Ponce Enríquez** (Azuay, Ecuador) — Opción C (institución real con datos públicos).
- **Video de exposición (5–7 min):** `[PEGAR ENLACE DE TEAMS / ONEDRIVE AQUÍ]` *(verificar permiso de visualización para el docente antes de entregar en el EVA)*.

---

## 1. Índice de Materiales de la Entrega 01

| Carpeta | Archivo | Descripción |
| :--- | :--- | :--- |
| `documento/` | [`INFORME_AVANCE_01.md`](./documento/INFORME_AVANCE_01.md) | Informe formal en formato UEA (datos informativos, introducción APA 7, objetivos, desarrollo, resultados Secciones 1–3, conclusiones, bibliografía y anexos). *Exportar a `INFORME_AVANCE_01.pdf` antes del cierre.* |
| `presentacion/` | [`DIAPOSITIVAS_AVANCE_01.md`](./presentacion/DIAPOSITIVAS_AVANCE_01.md) | 10 diapositivas en formato Marp (16:9) con el resumen ejecutivo del avance. *Exportar a `DIAPOSITIVAS_AVANCE_01.pdf`.* |
| `guion-video/` | [`GUION_EXPOSICION_AVANCE_01.md`](./guion-video/GUION_EXPOSICION_AVANCE_01.md) | Guion cronometrado (5 min 50 s, ~755 palabras) lámina por lámina, explicando el caso y el riesgo prioritario `R-01`. |
| `evidencias/` | [`01_contexto_organizacional.md`](./evidencias/01_contexto_organizacional.md) | Sección 1.2: perfil del GAD Municipal, áreas, sistemas públicos y conectividad. |
| `evidencias/` | [`02_inventario_y_clasificacion_activos_cid.md`](./evidencias/02_inventario_y_clasificacion_activos_cid.md) | Secciones 1.3 y 1.4: 14 activos en las 9 categorías con valoración CID y criticidad. |
| `evidencias/` | [`03_diagrama_general_entorno_inicial.md`](./evidencias/03_diagrama_general_entorno_inicial.md) | Sección 1.5: diagrama Mermaid del entorno inicial (*modelo académico, no representa la red real*). |
| `evidencias/` | [`diagrama_entorno_inicial.drawio`](./evidencias/diagrama_entorno_inicial.drawio) | Versión editable en Draw.io del diagrama de entorno inicial. |
| `evidencias/` | [`04_tablas_controles_y_matriz_riesgos.md`](./evidencias/04_tablas_controles_y_matriz_riesgos.md) | Secciones 2 y 3: 8 conceptos, ISO 27001/27002:2022, NIST CSF 2.0, CIS v8 IG1, 10 medidas, matriz 5×5 (12 riesgos), mapa de calor y hoja de ruta. |
| `evidencias/` | [`05_registro_procedencia_datos.md`](./evidencias/05_registro_procedencia_datos.md) | Trazabilidad completa de fuentes públicas (`🟢`) y datos modelados (`🟣`). |
| raíz entrega | [`PROPUESTA_ENTREGA_01.md`](./PROPUESTA_ENTREGA_01.md) | Plan inicial de trabajo y arquitectura de archivos Markdown. |

---

## 2. Tabla de Cumplimiento de la Rúbrica (10 puntos)

| Criterio | Pts | Dónde se cumple en el repositorio |
| :--- | :-: | :--- |
| **Organización, activos y diagrama inicial** | 2 | [`01_contexto_organizacional.md`](./evidencias/01_contexto_organizacional.md), [`02_inventario_y_clasificacion_activos_cid.md`](./evidencias/02_inventario_y_clasificacion_activos_cid.md) (14 activos / 9 categorías), [`03_diagrama_general_entorno_inicial.md`](./evidencias/03_diagrama_general_entorno_inicial.md) y [`.drawio`](./evidencias/diagrama_entorno_inicial.drawio) |
| **Fundamentos, estándares y controles** | 1 | [`04_tablas_controles_y_matriz_riesgos.md`](./evidencias/04_tablas_controles_y_matriz_riesgos.md) (§1.1–1.5) e [`INFORME_AVANCE_01.md`](./documento/INFORME_AVANCE_01.md) (§5.2) |
| **Matriz y priorización de riesgos** | 3 | [`04_tablas_controles_y_matriz_riesgos.md`](./evidencias/04_tablas_controles_y_matriz_riesgos.md) (§2.1–2.5: 12 riesgos 5×5, mapa de calor y hoja de ruta) |
| **Informe y evidencias** | 1 | [`INFORME_AVANCE_01.md`](./documento/INFORME_AVANCE_01.md) (exportar a `.pdf`) + carpeta `evidencias/` |
| **Diapositivas y guion** | 1 | [`DIAPOSITIVAS_AVANCE_01.md`](./presentacion/DIAPOSITIVAS_AVANCE_01.md) (exportar a `.pdf`) y [`GUION_EXPOSICION_AVANCE_01.md`](./guion-video/GUION_EXPOSICION_AVANCE_01.md) |
| **Video grabado (5–7 min)** | 1 | Enlace en la cabecera de este `README.md` *(pendiente de grabar y pegar enlace)* |
| **Repositorio y organización** | 1 | Repositorio público en GitHub + este `README.md` con índice y rúbrica |

---

## 3. Convención de Etiquetas de Datos

- 🟢 **Público verificado:** observado directamente en <https://www.camiloponce.gob.ec/camiloponce2020/> o en [LOTAIP Transparencia 2025](https://www.camiloponce.gob.ec/camiloponce2020/index.php/lotaip/transparencia-2025).
- 🟣 **Generado (modelo académico):** topología interna LAN/Wi-Fi, servidores, bases de datos y brechas modeladas académicamente.
- 🟢🟣 **Mixto:** servicio público combinado con parámetros técnicos modelados.
- ⚪ **Juicio del analista:** valoraciones CID, probabilidad, impacto y priorización.

---

## 4. Lista Final de Verificación Antes de Entregar en el EVA

- [ ] Exportar [`INFORME_AVANCE_01.md`](./documento/INFORME_AVANCE_01.md) a `documento/INFORME_AVANCE_01.pdf` (revisar tablas y enlaces).
- [ ] Exportar [`DIAPOSITIVAS_AVANCE_01.md`](./presentacion/DIAPOSITIVAS_AVANCE_01.md) a `presentacion/DIAPOSITIVAS_AVANCE_01.pdf` (Marp / VS Code / navegador).
- [ ] Grabar el video (5 a 7 minutos) siguiendo [`GUION_EXPOSICION_AVANCE_01.md`](./guion-video/GUION_EXPOSICION_AVANCE_01.md), subirlo a Teams/OneDrive con permiso para el docente y pegar el enlace arriba.
- [ ] Verificar en ventana de incógnito que el repositorio sea **público** y que el enlace del video abra sin error.
- [ ] Pegar el enlace directo de esta carpeta (`https://github.com/denisisuea/2627-SI-Portilla-Denisis/tree/main/entregas/entrega-01-fundamentos-y-riesgos`) en el campo **Texto en línea** del EVA y confirmar envío.
