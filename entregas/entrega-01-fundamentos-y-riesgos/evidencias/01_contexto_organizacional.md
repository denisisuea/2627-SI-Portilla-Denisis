# 01. Contexto Organizacional — GAD Municipal del Cantón Camilo Ponce Enríquez

> **Modalidad del caso de estudio:** Opción C — Institución real con datos públicos y modelado académico de componentes internos.  
> **Convención de procedencia de datos:**  
> `🟢` Público verificado · `🟣` Generado (modelo académico) · `🟢🟣` Mixto · `⚪` Juicio del analista

---

## 1.1 Identificación General

| Campo | Descripción | Origen |
| :--- | :--- | :---: |
| **Nombre de la organización** | Gobierno Autónomo Descentralizado (GAD) Municipal del Cantón Camilo Ponce Enríquez (Provincia del Azuay, Ecuador) | 🟢 |
| **Actividad principal** | Administración pública local: prestación de servicios municipales, planificación y ordenamiento territorial, recaudación de tributos locales, contratación pública y rendición de cuentas (LOTAIP) | 🟢 |
| **Sitio web institucional** | `https://www.camiloponce.gob.ec/camiloponce2020/` | 🟢 |
| **Portal de Transparencia** | `https://www.camiloponce.gob.ec/camiloponce2020/index.php/lotaip/transparencia-2025` | 🟢 |
| **Número aproximado de usuarios** | ~190 usuarios internos (personal administrativo, técnico, operativo y autoridades) y miles de ciudadanos externos que consultan trámites y LOTAIP | 🟢🟣 |

---

## 1.2 Áreas o Departamentos Principales

Con base en la estructura funcional visible en los módulos públicos del portal institucional (Organigrama, Contratación, Rendición de Cuentas, Actas, Ordenanzas y LOTAIP) y la organización estándar de un GAD cantonal ecuatoriano:

1. **Alcaldía y Concejo Municipal** (`🟢`) — Dirección ejecutiva y normativa (ordenanzas, resoluciones y actas de sesiones).
2. **Secretaría General** (`🟢`) — Gestión documental, actas, certificaciones y archivo institucional.
3. **Dirección Administrativa y Talento Humano** (`🟢🟣`) — Administración de personal, control de asistencia, bienes y servicios generales.
4. **Dirección Financiera y Tesorería** (`🟢🟣`) — Presupuesto, recaudación de tasas/impuestos municipales, contabilidad y pagos.
5. **Dirección de Planificación y Ordenamiento Territorial** (`🟢`) — PDOT, catastros, permisos de construcción y uso de suelo.
6. **Unidad de Compras Públicas / Contratación** (`🟢`) — Gestión de procesos de contratación pública y publicación en LOTAIP.
7. **Dirección de Obras Públicas y Servicios Municipales** (`🟢🟣`) — Ejecución de proyectos de infraestructura y servicios cantonales.
8. **Unidad de Tecnologías de la Información y Comunicación (TIC)** (`🟣`) — Soporte técnico, administración de servidores, red LAN/Wi-Fi, correo y portal web.

---

## 1.3 Servicios Tecnológicos y Sistemas de Información Principales

| Servicio / Sistema | Descripción funcional | Origen |
| :--- | :--- | :---: |
| **Portal Web Institucional** | Sitio público en CMS (`/camiloponce2020/index.php/...`) con noticias, ordenanzas, convocatorias, servicios, envío de archivos y portal LOTAIP 2025 | 🟢 |
| **Correo Electrónico Institucional (Webmail)** | Plataforma de mensajería oficial accesible vía `webmail.camiloponce.gob.ec` para comunicaciones internas y externas | 🟢 |
| **Sistema e-GOB** | Sistema de gestión municipal y trámites en línea enlazado desde el menú institucional (`/municipio/sistemas`) | 🟢 |
| **Sistema de Control de Asistencia** | Aplicación interna de registro de marcaciones y asistencia del personal municipal | 🟢🟣 |
| **Sistema Financiero, Catastral y Tributario** | Plataforma interna para emisión de títulos de crédito, recaudación en ventanilla, contabilidad y catastro predial | 🟣 |
| **Gestión Documental y Respaldos** | Repositorio interno de oficios, actas, respaldos contables y archivos digitales de LOTAIP | 🟣 |

---

## 1.4 Conectividad Interna y Externa

- **Conectividad externa (`🟣`):** Enlace dedicado de fibra óptica provisto por un ISP nacional hacia el edificio municipal para salida a Internet, publicación de servicios web y correo institucional, con un enlace secundario de respaldo para continuidad operativa.
- **Conectividad interna (`🟣`):**
  - **Red LAN cableada:** Interconexión Ethernet hacia las oficinas de Alcaldía, Financiero/Recaudación, Planificación, Secretaría, Compras Públicas y TIC mediante switches de acceso y núcleo.
  - **Red inalámbrica (Wi-Fi):** Puntos de acceso distribuidos para funcionarios con equipos portátiles/móviles y red separada (o requerida) para visitantes/ciudadanos en áreas de atención.
  - **Nota metodológica:** La topología exacta, direccionamiento IP interno y equipamiento específico no son públicos; se modelan académicamente en [`03_diagrama_general_entorno_inicial.md`](./03_diagrama_general_entorno_inicial.md).

---

## 1.5 Necesidades de Protección de la Información

1. **Confidencialidad (`⚪`):** Proteger datos tributarios de contribuyentes, expedientes de talento humano, credenciales de acceso y comunicaciones internas en el webmail y sistemas municipales.
2. **Integridad (`⚪`):** Garantizar que los registros financieros, catastros, resoluciones, actas y documentos publicados en LOTAIP Transparencia 2025 no sufran alteraciones no autorizadas.
3. **Disponibilidad (`⚪`):** Asegurar la operación continua de la recaudación municipal, el sistema e-GOB, el portal web institucional y el correo electrónico durante jornadas laborales y cierres fiscales/LOTAIP.
4. **Trazabilidad y Cumplimiento (`⚪`):** Mantener registros de auditoría sobre accesos administrativos, cambios en bases de datos y publicaciones de transparencia pública conforme al marco normativo ecuatoriano.
