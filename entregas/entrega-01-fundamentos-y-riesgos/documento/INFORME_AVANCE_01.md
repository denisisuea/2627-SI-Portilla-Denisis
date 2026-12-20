# Informe de Práctica #01 — Avance 01: Fundamentos, Entorno Organizacional y Gestión de Riesgos

---

## 1. Datos Informativos

| Campo | Detalle |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Carrera / Unidad** | Ingeniería en Telecomunicaciones e Informática — Unidad Profesional |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Práctica** | Guía de Prácticas #01 — Entrega 01 (Secciones 1, 2 y 3) |
| **Estudiante(s)** | Portilla Denisis *(completar si trabaja en equipo en el EVA)* |
| **Caso de estudio** | GAD Municipal del Cantón Camilo Ponce Enríquez (Azuay, Ecuador) — Opción C |
| **Fecha** | 20 de diciembre de 2026 |

---

## 2. Introducción

La protección de los activos de información en las instituciones públicas locales exige un enfoque estructurado que integre gobierno, gestión de riesgos y controles técnicos proporcionales a su realidad operativa. De acuerdo con la **Organización Internacional de Normalización (ISO/IEC, 2022a)**, un Sistema de Gestión de Seguridad de la Información (SGSI) basado en la norma ISO/IEC 27001:2022 permite preservar la confidencialidad, integridad y disponibilidad de la información mediante un proceso continuo de evaluación y tratamiento del riesgo. En la misma línea, el **National Institute of Standards and Technology (NIST, 2024)**, a través del *Cybersecurity Framework (CSF) 2.0*, destaca la importancia de gobernar, identificar, proteger, detectar, responder y recuperar los servicios tecnológicos críticos frente a amenazas crecientes como el *ransomware* y el *phishing*.

En el ámbito municipal ecuatoriano, los Gobiernos Autónomos Descentralizados (GAD) combinan servicios ciudadanos en línea —como portales de transparencia bajo la LOTAIP, sistemas de trámites y correo institucional— con operaciones internas sensibles de recaudación tributaria, catastro y talento humano. Para organizaciones con recursos tecnológicos moderados, el **Center for Internet Security (CIS, 2021)** propone en los *CIS Controls v8* (Grupo de Implementación 1, IG1) una línea base de higiene cibernética enfocada en inventario de activos, respaldo de datos, control de acceso y gestión de vulnerabilidades.

El presente informe documenta el **Avance 01** de la Guía de Prácticas #01 aplicado al **GAD Municipal del Cantón Camilo Ponce Enríquez**, abordando la caracterización organizacional y clasificación CID de activos (Sección 1), el análisis de fundamentos, estándares y controles (Sección 2) y la gestión inicial de riesgos y priorización (Sección 3), bajo estricto apego a principios éticos y sin ejecutar pruebas activas sobre sistemas reales.

---

## 3. Objetivos

### Objetivo General
Analizar el entorno tecnológico inicial y gestionar los riesgos de seguridad informática del **GAD Municipal del Cantón Camilo Ponce Enríquez** (Secciones 1, 2 y 3), mediante la identificación y clasificación CID de activos, la aplicación de estándares internacionales y la formulación de una matriz de riesgos priorizada en un entorno académico controlado.

### Objetivos Específicos
1. Caracterizar la organización, sus áreas, servicios tecnológicos públicos y activos de información en las 9 categorías requeridas, clasificándolos según criterios de Confidencialidad, Integridad y Disponibilidad (CID) y elaborando el diagrama inicial del entorno.
2. Aplicar los 8 conceptos fundamentales de seguridad informática y relacionar el escenario con los estándares **ISO/IEC 27001:2022**, **ISO/IEC 27002:2022**, **NIST CSF 2.0** y **CIS Controls v8 IG1**, definiendo 10 medidas físicas y lógicas justificadas.
3. Identificar amenazas, vulnerabilidades y perfiles de atacantes para construir una matriz de riesgos 5×5 con 12 riesgos evaluados, mapa de calor y hoja de ruta priorizada en horizontes de corto y mediano plazo.

---

## 4. Desarrollo (Escenario, Procedimiento y Etiquetado de Datos)

### 4.1 Escenario y Enfoque Ético (Opción C)
El estudio se desarrolló en modalidad de escritorio bajo la **Opción C (Institución real con datos públicos)**, tomando como referencia al **GAD Municipal del Cantón Camilo Ponce Enríquez** (Provincia del Azuay, Ecuador). Toda la información pública fue consultada de forma pasiva en el portal institucional (`https://www.camiloponce.gob.ec/camiloponce2020/`) y en el apartado **Transparencia 2025 (LOTAIP)** (`https://www.camiloponce.gob.ec/camiloponce2020/index.php/lotaip/transparencia-2025`).

En cumplimiento de la Guía de Prácticas #01:
- **No se ejecutaron escaneos de puertos, pruebas de intrusión ni accesos no autorizados.**
- **No se incluyeron datos personales** (nombres de funcionarios, correos personales, sueldos individuales, cédulas ni RUC privados), credenciales ni diagramas internos reales.
- Los componentes internos no públicos (red LAN, Wi-Fi, servidores internos y bases de datos) fueron **modelados académicamente**.

### 4.2 Convención de Etiquetado de Datos
Para garantizar trazabilidad entre lo observado públicamente y el modelo académico, cada dato se identificó con la siguiente convención (detallada en [`05_registro_procedencia_datos.md`](../evidencias/05_registro_procedencia_datos.md)):

| Etiqueta | Significado | Aplicación en el informe |
| :---: | :--- | :--- |
| 🟢 | **Público verificado** | Datos observables en el portal institucional y LOTAIP 2025 |
| 🟣 | **Generado (modelo académico)** | Topología interna LAN/Wi-Fi, servidores, BD y brechas modeladas |
| 🟢🟣 | **Mixto** | Servicio público combinado con parámetros técnicos modelados |
| ⚪ | **Juicio del analista** | Valoraciones CID, probabilidad, impacto y priorización |

---

## 5. Resultados

### 5.1 Sección 1 — Caracterización Organizacional, Activos CID y Diagrama Inicial

El GAD Municipal del Cantón Camilo Ponce Enríquez (`🟢`) presta servicios administrativos, de planificación territorial, recaudación de tributos locales, contratación pública y transparencia LOTAIP para la ciudadanía, con una operación interna modelada en ~190 funcionarios (`🟢🟣`) distribuidos en 8 áreas principales (Alcaldía y Concejo, Secretaría General, Dirección Administrativa y Talento Humano, Dirección Financiera y Tesorería, Planificación y Ordenamiento Territorial, Compras Públicas, Obras Públicas y Unidad TIC).

Se inventariaron **14 activos de información** (`ACT-01` a `ACT-14`) cubriendo las **9 categorías** exigidas por la guía (detalle completo en [`02_inventario_y_clasificacion_activos_cid.md`](../evidencias/02_inventario_y_clasificacion_activos_cid.md)):

| Criticidad (`C+I+D`) | Cantidad | Activos |
| :---: | :---: | :--- |
| 🔴 **Crítico (8–9)** | **8** | `ACT-01` (BD Financiera/Catastro), `ACT-03` (Sistema e-GOB), `ACT-04` (Webmail), `ACT-05` (Servidores internos), `ACT-06` (Servidor Web), `ACT-07` (Directorio usuarios), `ACT-08` (Expedientes/contribuyentes), `ACT-13` (Respaldos nube) |
| 🟠 **Alto (6–7)** | **5** | `ACT-02` (Portal Web/LOTAIP), `ACT-09` (Red LAN/Firewall), `ACT-10` (Wi-Fi), `ACT-11` (Estaciones de trabajo), `ACT-14` (Archivo LOTAIP/Actas) |
| 🟡 **Medio (4–5)** | **1** | `ACT-12` (Dispositivos móviles de campo) |
| 🟢 **Bajo (3)** | **0** | — |

El diagrama general del entorno inicial se encuentra en [`03_diagrama_general_entorno_inicial.md`](../evidencias/03_diagrama_general_entorno_inicial.md) y en formato editable [`diagrama_entorno_inicial.drawio`](../evidencias/diagrama_entorno_inicial.drawio), rotulado explícitamente como **"Modelo académico, no representa la red real"**, evidenciando brechas iniciales como ausencia de MFA en Webmail, falta de segmentación VLAN para Wi-Fi de invitados, ausencia de EDR y falta de respaldos 3-2-1 inmutables.

---

### 5.2 Sección 2 — Fundamentos, Estándares y Controles

Se aplicaron los **8 conceptos fundamentales** (confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios) a la operación municipal y se alineó el caso con cuatro marcos vigentes: **ISO/IEC 27001:2022** (Cláusulas 4–10), **ISO/IEC 27002:2022** (controles `5.1`, `5.15`, `5.17`, `5.23`, `8.1`, `8.5`, `8.7`, `8.8`, `8.13`, `8.15`, `8.20`, `8.22`, `8.24`), **NIST CSF 2.0** (`GV.OC-01`, `ID.AM-01`, `ID.RA-01`, `PR.AA-01/03`, `PR.DS-01/02/11`, `PR.PS-02`, `PR.IR-01`, `DE.CM-01/09`, `RS.MA-01`, `RC.RP-01`) y **CIS Controls v8 IG1** (`CIS 1–8`, `10–12`, `14`).

Con base en ello se definieron **10 medidas físicas y lógicas** acordes al presupuesto municipal, destacando por su relación costo-beneficio (`⚪`):
1. **Respaldos 3-2-1 inmutables (`ISO 8.13` / `CIS 11`):** mitiga la pérdida irreversible de la BD financiera ante *ransomware* con menor costo que esquemas de alta disponibilidad multi-sitio.
2. **MFA obligatorio (`ISO 8.5` / `CIS 6`):** protege el servicio público `webmail.camiloponce.gob.ec` y cuentas administrativas contra *phishing* con inversión mínima.
3. **Segmentación VLAN (`ISO 8.22` / `CIS 12`):** aísla el Wi-Fi de invitados de la red financiera aprovechando switches administrables existentes.
4. **Parcheo mensual y EDR (`ISO 8.7`, `8.8` / `CIS 7`, `10`):** reduce la superficie de ataque en servidores y estaciones.

El desarrollo completo y la tabla relacional se encuentran en [`04_tablas_controles_y_matriz_riesgos.md`](../evidencias/04_tablas_controles_y_matriz_riesgos.md).

---

### 5.3 Sección 3 — Matriz de Riesgos 5×5 y Priorización

Se evaluaron **12 riesgos** (`R-01` a `R-12`) considerando amenazas internas y externas (*ransomware*, *phishing*, escalación de privilegios, ataques web, interceptación Wi-Fi, errores humanos) y 7 perfiles de atacantes.

#### Resumen de la Matriz de Riesgos 5×5 (`⚪`)

| Nivel (`NR = P × I`) | Cantidad | Riesgos | Horizonte de atención |
| :---: | :---: | :--- | :--- |
| 🔴 **Crítico (16–25)** | **4** | `R-01` (20: Ransomware en BD Financiera), `R-02` (20: Phishing en Webmail), `R-03` (20: Malware lateral en Servidores), `R-04` (16: Escalación en Directorio) | **0–30 días** (Inmediato) |
| 🟠 **Alto (10–15)** | **5** | `R-05` (15: Ataque a e-GOB), `R-06` (12: Defacement Portal/LOTAIP), `R-07` (12: Fuga de expedientes), `R-08` (12: Wi-Fi sin aislamiento), `R-09` (12: USB/privilegios en PCs) | **0–30 días** (`R-08`) y **1–3 meses** (`R-05`, `R-06`, `R-07`, `R-09`) |
| 🟡 **Moderado (5–9)** | **2** | `R-10` (9: Falta de correlación de logs LAN), `R-11` (8: Alteración accidental LOTAIP/Actas) | **3–6 meses** |
| 🟢 **Bajo (1–4)** | **1** | `R-12` (4: Extravío de móviles de campo) | **3–6 meses** |

La matriz completa con las 11 columnas obligatorias, el mapa de calor 5×5 y la hoja de ruta se detallan en [`04_tablas_controles_y_matriz_riesgos.md`](../evidencias/04_tablas_controles_y_matriz_riesgos.md).

---

## 6. Conclusiones Parciales

1. La clasificación CID de los **14 activos** del GAD Municipal del Cantón Camilo Ponce Enríquez evidencia que el **57.1 % (8 activos)** tienen criticidad **Crítica**, concentrándose en la base financiera/catastral, el sistema e-GOB, el webmail institucional, los servidores y los respaldos.
2. El análisis de riesgos identificó **4 riesgos críticos (`R-01` a `R-04`)** y **5 altos (`R-05` a `R-09`)**. Atender de forma inmediata (`0–30 días`) la activación de MFA, los respaldos 3-2-1 inmutables, el aislamiento VLAN del Wi-Fi de invitados y el parcheo/EDR permite reducir la exposición crítica sin requerir inversiones desproporcionadas para la entidad.
3. La trazabilidad explícita entre datos públicos (`🟢`) y modelo académico (`🟣`) garantiza el cumplimiento ético y metodológico de la práctica, dejando establecida la línea base para profundizar en la seguridad web (`e-GOB` y Portal LOTAIP) en la **Entrega 02**.

---

## 7. Bibliografía (Norma APA 7ma. Edición)

- Center for Internet Security. (2021). *CIS Critical Security Controls Version 8*. CIS. https://www.cisecurity.org/controls/v8
- Gobierno Autónomo Descentralizado Municipal del Cantón Camilo Ponce Enríquez. (2025). *Portal institucional y Transparencia LOTAIP 2025*. https://www.camiloponce.gob.ec/camiloponce2020/index.php/lotaip/transparencia-2025
- International Organization for Standardization. (2022a). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. ISO.
- International Organization for Standardization. (2022b). *ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection — Information security controls*. ISO.
- National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). U.S. Department of Commerce. https://doi.org/10.6028/NIST.CSWP.29

---

## 8. Anexos (Evidencias en el Repositorio)

1. [`01_contexto_organizacional.md`](../evidencias/01_contexto_organizacional.md) — Caracterización organizacional (Sección 1.2).
2. [`02_inventario_y_clasificacion_activos_cid.md`](../evidencias/02_inventario_y_clasificacion_activos_cid.md) — Inventario de 14 activos y clasificación CID (Secciones 1.3 y 1.4).
3. [`03_diagrama_general_entorno_inicial.md`](../evidencias/03_diagrama_general_entorno_inicial.md) y [`diagrama_entorno_inicial.drawio`](../evidencias/diagrama_entorno_inicial.drawio) — Diagrama inicial en Mermaid y Draw.io (Sección 1.5).
4. [`04_tablas_controles_y_matriz_riesgos.md`](../evidencias/04_tablas_controles_y_matriz_riesgos.md) — Fundamentos, estándares, controles, matriz 5×5, mapa de calor y hoja de ruta (Secciones 2 y 3).
5. [`05_registro_procedencia_datos.md`](../evidencias/05_registro_procedencia_datos.md) — Registro detallado de procedencia de datos (`🟢` vs `🟣`).
