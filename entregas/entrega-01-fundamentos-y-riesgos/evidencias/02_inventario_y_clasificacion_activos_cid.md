# 02. Inventario y Clasificación CID de Activos de Información

- **Organización:** GAD Municipal del Cantón Camilo Ponce Enríquez (Opción C)
- **Alcance:** Secciones **1.3** y **1.4** de la Guía de Prácticas #01.
- **Escala de valoración CID (1 a 3):**
  - `1` = Bajo (impacto menor si se compromete)
  - `2` = Medio (afectación operativa o reputacional moderada)
  - `3` = Alto (impacto grave en operación, finanzas, legalidad o ciudadanía)
- **Escala de Criticidad (`Total = C + I + D`):**
  - 🔴 **Crítico:** `8 – 9`
  - 🟠 **Alto:** `6 – 7`
  - 🟡 **Medio:** `4 – 5`
  - 🟢 **Bajo:** `3`

---

## Inventario de Activos (14 activos en las 9 categorías obligatorias)

| ID | Categoría | Activo | Propietario | C | I | D | Total | Criticidad | Justificación | Origen |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :--- | :---: |
| **ACT-01** | Bases de datos | Base de datos financiera, tributaria y de catastro municipal | Dirección Financiera | 3 | 3 | 3 | **9** | 🔴 Crítico | Sostiene la recaudación, contabilidad y registros prediales del cantón | 🟣 |
| **ACT-02** | Aplicaciones web | Portal Web Institucional y módulo LOTAIP Transparencia 2025 | Unidad TIC / Secretaría General | 1 | 3 | 3 | **7** | 🟠 Alto | Canal oficial de transparencia pública; su alteración afecta la confianza ciudadana | 🟢 |
| **ACT-03** | Aplicaciones web | Sistema e-GOB de gestión municipal y trámites | Unidad TIC | 3 | 3 | 3 | **9** | 🔴 Crítico | Centraliza trámites administrativos y datos operativos de usuarios y ciudadanos | 🟢🟣 |
| **ACT-04** | Aplicaciones web | Plataforma de correo institucional (`webmail.camiloponce.gob.ec`) | Unidad TIC | 3 | 2 | 3 | **8** | 🔴 Crítico | Medio principal de comunicación oficial y vector frecuente de phishing | 🟢 |
| **ACT-05** | Servidores | Servidor de aplicaciones y bases de datos internas | Unidad TIC | 3 | 3 | 3 | **9** | 🔴 Crítico | Aloja los sistemas misionales internos y concentra la operación municipal | 🟣 |
| **ACT-06** | Servidores | Servidor web público / hosting del portal institucional | Unidad TIC | 2 | 3 | 3 | **8** | 🔴 Crítico | Expuesto a Internet; soporta el portal web y la publicación LOTAIP | 🟢🟣 |
| **ACT-07** | Sistemas de autenticación | Directorio de usuarios y control de acceso institucional | Unidad TIC | 3 | 3 | 2 | **8** | 🔴 Crítico | Controla identidades y privilegios de acceso a equipos y sistemas internos | 🟣 |
| **ACT-08** | Información sensible | Expedientes de talento humano, nómina y datos de contribuyentes | Dir. Administrativa / Financiera | 3 | 3 | 2 | **8** | 🔴 Crítico | Contiene datos personales y tributarios sujetos a reserva y protección legal | 🟣 |
| **ACT-09** | Redes LAN e inalámbricas | Infraestructura de red LAN (switches, cableado estructurado y firewall) | Unidad TIC | 2 | 2 | 3 | **7** | 🟠 Alto | Interconecta todas las dependencias municipales y soporta los sistemas internos | 🟣 |
| **ACT-10** | Redes LAN e inalámbricas | Red inalámbrica institucional (puntos de acceso Wi-Fi) | Unidad TIC | 2 | 2 | 2 | **6** | 🟠 Alto | Brinda movilidad a funcionarios; sin segmentación expone la red interna | 🟣 |
| **ACT-11** | Equipos informáticos | Estaciones de trabajo de recaudación, tesorería y secretaría (~190 equipos) | Áreas usuarias / TIC | 2 | 2 | 2 | **6** | 🟠 Alto | Puntos finales de operación diaria expuestos a malware y errores humanos | 🟣 |
| **ACT-12** | Dispositivos móviles | Teléfonos institucionales y tabletas de inspección territorial/obras | Dir. Planificación / Obras Públicas | 2 | 2 | 1 | **5** | 🟡 Medio | Usados en campo para inspecciones y mensajería; riesgo de pérdida o robo | 🟣 |
| **ACT-13** | Servicios en la nube | Respaldos externos y almacenamiento colaborativo en la nube | Unidad TIC | 3 | 3 | 2 | **8** | 🔴 Crítico | Garantiza la recuperación ante ransomware o fallas graves del sitio principal | 🟣 |
| **ACT-14** | Información sensible | Archivo digital de actas, resoluciones, ordenanzas y LOTAIP | Secretaría General | 1 | 3 | 2 | **6** | 🟠 Alto | Documentación pública oficial cuya integridad normativa debe preservarse | 🟢 |

---

## Resumen de Criticidad (`⚪` Juicio del analista)

| Nivel de Criticidad | Cantidad | Activos |
| :--- | :---: | :--- |
| 🔴 **Crítico (8–9)** | **8** | `ACT-01`, `ACT-03`, `ACT-04`, `ACT-05`, `ACT-06`, `ACT-07`, `ACT-08`, `ACT-13` |
| 🟠 **Alto (6–7)** | **5** | `ACT-02`, `ACT-09`, `ACT-10`, `ACT-11`, `ACT-14` |
| 🟡 **Medio (4–5)** | **1** | `ACT-12` |
| 🟢 **Bajo (3)** | **0** | — |
| **Total** | **14** | **9 de 9 categorías cubiertas** |
