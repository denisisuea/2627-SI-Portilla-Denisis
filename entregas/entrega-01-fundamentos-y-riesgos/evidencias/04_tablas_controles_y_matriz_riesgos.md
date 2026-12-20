# 04. Fundamentos, Controles y Matriz de Riesgos (Secciones 2 y 3)

- **Organización:** GAD Municipal del Cantón Camilo Ponce Enríquez (Opción C)
- **Alcance:** Sección **2** (Fundamentos, modelos, estándares y controles) y Sección **3** (Amenazas, perfiles de atacantes, matriz de riesgos 5×5 y priorización).
- **Convención de procedencia:** `🟢` Público verificado · `🟣` Generado (modelo académico) · `🟢🟣` Mixto · `⚪` Juicio del analista

---

## 1. Fundamentos, Estándares y Controles (Sección 2)

### 1.1 Aplicación de los 8 Conceptos Básicos de Seguridad al GAD Municipal (`⚪`)

| Concepto | Aplicación concreta en el GAD Municipal Camilo Ponce Enríquez | Activos relacionados |
| :--- | :--- | :--- |
| **Confidencialidad** | Garantizar que únicamente personal autorizado de Financiero y Talento Humano acceda a expedientes de personal, nómina y datos tributarios de contribuyentes. | `ACT-01`, `ACT-08` |
| **Integridad** | Asegurar que los títulos de crédito, catastros, actas de concejo y documentos publicados en **LOTAIP Transparencia 2025** no sean alterados sin autorización. | `ACT-01`, `ACT-02`, `ACT-14` |
| **Disponibilidad** | Mantener operativos el sistema **e-GOB**, la recaudación en ventanilla, el portal web institucional y el `webmail.camiloponce.gob.ec` durante la jornada laboral y cierres fiscales. | `ACT-02`, `ACT-03`, `ACT-04`, `ACT-05` |
| **Autenticación** | Verificar la identidad de cada funcionario mediante credenciales únicas y autenticación multifactor (MFA) antes de ingresar al directorio interno, e-GOB o Webmail. | `ACT-04`, `ACT-07` |
| **Autorización** | Aplicar control de acceso basado en roles (RBAC) y mínimo privilegio: un recaudador no debe tener permisos de administrador de base de datos ni de servidor web. | `ACT-01`, `ACT-03`, `ACT-07` |
| **Trazabilidad** | Registrar logs de inicio de sesión, modificaciones en el sistema financiero/catastral y publicaciones en el portal web para auditorías de Contraloría o TIC. | `ACT-01`, `ACT-05`, `ACT-06` |
| **No repudio** | Asociar cada aprobación de orden de pago, emisión de comprobante o publicación LOTAIP a un usuario autenticado y sello de tiempo verificable. | `ACT-03`, `ACT-04`, `ACT-14` |
| **Continuidad de servicios** | Disponer de respaldos 3-2-1 probados y enlace secundario de Internet para restablecer la atención ciudadana ante fallas eléctricas, de hardware o ransomware. | `ACT-05`, `ACT-09`, `ACT-13` |

---

### 1.2 Relación con Estándares y Marcos de Seguridad

| Marco / Estándar | Cláusulas / Controles aplicables al caso | Cómo se alinea al GAD Municipal |
| :--- | :--- | :--- |
| **ISO/IEC 27001:2022** | Cláusulas **4** (Contexto), **5** (Liderazgo), **6** (Planificación y riesgos), **8** (Operación), **9** (Evaluación) y **10** (Mejora) | Permite estructurar un Sistema de Gestión de Seguridad de la Información (SGSI) gradual en la Unidad TIC con respaldo de Alcaldía. |
| **ISO/IEC 27002:2022** | `5.1` Políticas; `5.15` Control de acceso; `5.17` Información de autenticación; `5.23` Seguridad en nube; `8.1` Dispositivos de usuario; `8.5` Autenticación segura; `8.7` Protección contra malware; `8.8` Vulnerabilidades técnicas; `8.13` Respaldos; `8.15` Registro de eventos; `8.20` Seguridad de redes; `8.22` Segregación de redes; `8.24` Criptografía | Provee controles técnicos y organizativos específicos para cerrar las brechas detectadas en servidores, red LAN/Wi-Fi y respaldos. |
| **NIST CSF 2.0** | `GV.OC-01` (Contexto), `ID.AM-01`/`ID.AM-02` (Activos), `ID.RA-01` (Vulnerabilidades), `PR.AA-01`/`PR.AA-03` (Identidades y MFA), `PR.DS-01`/`PR.DS-02`/`PR.DS-11` (Datos y respaldos), `PR.PS-02` (Parcheo), `PR.IR-01` (Redes), `DE.CM-01` (Monitoreo), `RS.MA-01` (Respuesta), `RC.RP-01` (Recuperación) | Facilita priorizar acciones por funciones (*Govern, Identify, Protect, Detect, Respond, Recover*) con métricas claras para la administración municipal. |
| **CIS Controls v8 (IG1)** | `CIS 1` (Activos físicos), `CIS 2` (Software), `CIS 3` (Protección de datos), `CIS 4` (Configuración segura), `CIS 5` (Cuentas), `CIS 6` (Control de acceso), `CIS 7` (Vulnerabilidades), `CIS 8` (Logs), `CIS 10` (Malware), `CIS 11` (Recuperación de datos), `CIS 12` (Infraestructura de red), `CIS 14` (Concienciación) | Ideal para un GAD cantonal con presupuesto moderado: el Grupo de Implementación 1 (IG1) cubre higiene cibernética esencial de alto impacto y bajo costo. |

---

### 1.3 Diez Medidas de Seguridad Física y Lógica (Acordes al Presupuesto Municipal `🟣⚪`)

| # | Tipo | Medida recomendada | Activo(s) protegido(s) |
| :-: | :--- | :--- | :--- |
| 1 | **Física** | Control de acceso con cerradura biométrica/llave restringida, UPS y climatización en el cuarto de servidores | `ACT-05`, `ACT-09` |
| 2 | **Física** | Resguardo físico bajo llave de medios de respaldo externos fuera del cuarto principal (copia offline) | `ACT-13` |
| 3 | **Lógica** | Habilitar **MFA** obligatorio en Webmail institucional, VPN y cuentas administrativas | `ACT-04`, `ACT-07` |
| 4 | **Lógica** | Implementar estrategia de respaldos **3-2-1** automatizada e inmutable con pruebas mensuales de restauración | `ACT-01`, `ACT-13` |
| 5 | **Lógica** | Segmentación de red mediante **VLANs** (Financiero/Servidores, Administrativo, Wi-Fi Invitados aislado) | `ACT-09`, `ACT-10` |
| 6 | **Lógica** | Migración de antivirus básico a solución **EDR** centralizada en estaciones y servidores | `ACT-05`, `ACT-11` |
| 7 | **Lógica** | Política mensual de parcheo y endurecimiento (*hardening*) en servidor web, e-GOB y BD | `ACT-01`, `ACT-03`, `ACT-06` |
| 8 | **Lógica** | Principio de mínimo privilegio y revisión trimestral de cuentas en directorio y bases de datos | `ACT-01`, `ACT-07`, `ACT-08` |
| 9 | **Lógica** | Centralización de logs críticos (accesos, firewall, BD) y alertas tempranas en servidor de registros | `ACT-05`, `ACT-06`, `ACT-09` |
| 10 | **Organizativa** | Campañas trimestrales de concienciación contra *phishing* e ingeniería social para funcionarios | `ACT-04`, `ACT-11` |

---

### 1.4 Tabla Relacional: Activo → Amenaza → Vulnerabilidad → Impacto → Controles

| Activo | Amenaza | Vulnerabilidad | Impacto | Control (ISO 27002:2022 / CIS v8) | NIST CSF 2.0 | Origen |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `ACT-01` BD Financiera y Catastro | Cifrado por ransomware o alteración | Sin respaldo 3-2-1 inmutable ni auditoría de consultas | Paralización de recaudación y pérdida de registros tributarios | ISO `8.13`, `8.15` / CIS `11`, `8` | `PR.DS-11`, `RC.RP-01` | 🟣⚪ |
| `ACT-03` Sistema e-GOB | Acceso no autorizado / inyección | Falta de parcheo periódico y validación estricta | Filtración o alteración de trámites ciudadanos | ISO `8.8`, `8.26` / CIS `7`, `16` | `ID.RA-01`, `PR.PS-02` | 🟢🟣 |
| `ACT-04` Webmail Institucional | Phishing y robo de credenciales | Sin MFA obligatorio ni filtro anti-phishing avanzado | Suplantación de identidad y propagación interna | ISO `8.5`, `6.3` / CIS `6`, `14` | `PR.AA-03`, `PR.AT-01` | 🟢🟣 |
| `ACT-05` Servidores Internos | Malware / movimiento lateral | Parcheo manual y ausencia de EDR | Caída simultánea de servicios internos | ISO `8.7`, `8.8` / CIS `10`, `7` | `PR.PS-02`, `DE.CM-09` | 🟣⚪ |
| `ACT-06` Servidor Web / LOTAIP | Defacement o caída (DoS) | Sin WAF ni monitoreo continuo | Desinformación ciudadana y afectación reputacional | ISO `8.20`, `8.15` / CIS `12`, `8` | `PR.IR-01`, `DE.CM-01` | 🟢🟣 |
| `ACT-07` Directorio de Usuarios | Escalación de privilegios | Contraseñas débiles y permisos excesivos | Control total de red y sistemas por atacante | ISO `5.15`, `5.17` / CIS `5`, `6` | `PR.AA-01`, `PR.AA-05` | 🟣⚪ |
| `ACT-10` Red Wi-Fi | Interceptación o acceso lateral | Red de invitados comparte segmento con LAN interna | Acceso desde dispositivos no confiables a servidores | ISO `8.22`, `8.24` / CIS `12` | `PR.IR-01`, `PR.DS-02` | 🟣⚪ |
| `ACT-11` Estaciones de Trabajo | Infección por USB / correo | Antivirus básico sin EDR y usuarios con privilegios locales | Punto de entrada para ransomware hacia la LAN | ISO `8.1`, `8.7` / CIS `4`, `10` | `PR.AA-05`, `DE.CM-09` | 🟣⚪ |

---

### 1.5 Justificación de Controles Prioritarios (`⚪`)

1. **Respaldos 3-2-1 inmutables (`ISO 8.13` / `CIS 11`) para `ACT-01` y `ACT-13`:** Frente al riesgo crítico de ransomware, implementar un esquema 3-2-1 con copia offline/inmutable tiene menor costo que soluciones de alta disponibilidad redundante en múltiples sitios, cierra la brecha de pérdida irreversible de información tributaria y garantiza recuperación operativa en horas.
2. **MFA obligatorio (`ISO 8.5` / `CIS 6`) en `ACT-04` y `ACT-07`:** El correo `webmail.camiloponce.gob.ec` es un servicio público expuesto. Activar MFA tiene costo bajo o nulo (integrable con apps TOTP), requiere esfuerzo moderado de despliegue y neutraliza más del 90 % de compromisos por robo de contraseñas vía phishing.
3. **Segmentación VLAN (`ISO 8.22` / `CIS 12`) en `ACT-09` y `ACT-10`:** Permite aislar la red de invitados y dispositivos móviles de la VLAN financiera y de servidores aprovechando los switches administrables existentes, cerrando el vector de movimiento lateral sin requerir inversión inmediata en nuevo hardware.
4. **Gestión de parches y endurecimiento (`ISO 8.8` / `CIS 7`) en `ACT-03`, `ACT-05` y `ACT-06`:** Estandarizar ventanas mensuales de actualización reduce vulnerabilidades conocidas en CMS, e-GOB y servidores con costo operativo mínimo frente al impacto de una intrusión o *defacement* en el portal LOTAIP.

---

## 2. Gestión del Riesgo, Amenazas y Vulnerabilidades (Sección 3)

### 2.1 Amenazas Internas y Externas Aplicadas al Caso (`🟢🟣`)

- **Malware / Ransomware:** Cifrado de servidores internos (`ACT-05`) y base financiera (`ACT-01`) iniciado desde estaciones de trabajo (`ACT-11`).
- **Phishing e Ingeniería Social:** Correos falsos simulando notificaciones municipales o bancarias dirigidos al personal vía `webmail.camiloponce.gob.ec` (`ACT-04`).
- **Robo de credenciales y Accesos no autorizados:** Uso de contraseñas reutilizadas o débiles en el directorio (`ACT-07`) o sistema `e-GOB` (`ACT-03`).
- **Pérdida de información:** Fallas de disco o borrado accidental sin respaldo inmutable verificado (`ACT-13`).
- **Errores humanos y Fallas de configuración:** Publicación errónea o permisos excesivos en carpetas compartidas y expedientes (`ACT-08`, `ACT-14`).
- **Ataques a servicios web y bases de datos:** Explotación de vulnerabilidades web en el portal CMS/LOTAIP (`ACT-02`, `ACT-06`) o inyección hacia `e-GOB` (`ACT-03`).
- **Interceptación en redes inalámbricas:** Captura de tráfico o intrusión desde el Wi-Fi por falta de aislamiento de invitados (`ACT-10`).

### 2.2 Perfiles de Posibles Atacantes (`⚪`)

| Perfil | Motivación / Capacidad | Escenario aplicable en el GAD Municipal |
| :--- | :--- | :--- |
| **Usuario interno negligente** | Sin intención maliciosa; baja conciencia | Abre adjunto malicioso en Webmail o conecta USB personal infectado en Tesorería |
| **Usuario interno malintencionado** | Resentimiento, fraude o beneficio personal | Altera registros catastrales/tributarios o filtra expedientes de Talento Humano (`ACT-08`) |
| **Ciberdelincuente** | Beneficio económico (extorsión/ransomware) | Cifra servidores municipales (`ACT-01`, `ACT-05`) exigiendo rescate |
| **Atacante externo / Hacktivista** | Visibilidad o daño reputacional | Realiza *defacement* al portal público o altera documentos LOTAIP (`ACT-02`, `ACT-06`) |
| **Bot automatizado** | Escaneo masivo oportunista 24/7 | Fuerza bruta contra `webmail.camiloponce.gob.ec` o explotación de plugins CMS desactualizados |
| **Actor oportunista** | Curiosidad o acceso gratuito | Aprovecha Wi-Fi municipal mal segmentado desde zonas de espera ciudadana (`ACT-10`) |
| **Competidor / Actor desleal** | Ventaja en procesos públicos | Intenta acceder indebidamente a información reservada de procesos de contratación (`ACT-08`) |

---

### 2.3 Matriz de Riesgos 5×5 (`⚪`)

**Escala de Probabilidad (`P`) e Impacto (`I`):** `1` Muy Bajo · `2` Bajo · `3` Medio · `4` Alto · `5` Muy Alto.  
**Nivel de Riesgo (`NR = P × I`):** 🔴 **Crítico** `16–25` · 🟠 **Alto** `10–15` · 🟡 **Moderado** `5–9` · 🟢 **Bajo** `1–4`.

| ID | Activo | Amenaza | Vulnerabilidad | P | I | NR | Nivel | Tratamiento | Plazo | Origen |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :--- | :-: | :-: |
| **R-01** | `ACT-01` BD Financiera y Catastro | Ransomware / cifrado de datos | Sin respaldo 3-2-1 inmutable ni EDR en servidores | 4 | 5 | **20** | 🔴 Crítico | **Mitigar:** Implementar respaldo 3-2-1 inmutable y pruebas mensuales de restauración | 0–30 d | 🟣⚪ |
| **R-02** | `ACT-04` Webmail Institucional | Phishing y robo de credenciales | Ausencia de MFA obligatorio en cuentas de correo | 5 | 4 | **20** | 🔴 Crítico | **Mitigar:** Activar MFA obligatorio y capacitación anti-phishing | 0–30 d | 🟢🟣⚪ |
| **R-03** | `ACT-05` Servidores Internos | Propagación lateral de malware | Parcheo manual y falta de EDR centralizado | 4 | 5 | **20** | 🔴 Crítico | **Mitigar:** Desplegar EDR y cronograma mensual de parches críticos | 0–30 d | 🟣⚪ |
| **R-04** | `ACT-07` Directorio de Usuarios | Escalación de privilegios | Política básica de contraseñas y cuentas con exceso de permisos | 4 | 4 | **16** | 🔴 Crítico | **Mitigar:** Aplicar mínimo privilegio, contraseñas robustas y MFA administrativo | 0–30 d | 🟣⚪ |
| **R-05** | `ACT-03` Sistema e-GOB | Ataque web / acceso no autorizado | Falta de revisión periódica de seguridad y endurecimiento | 3 | 5 | **15** | 🟠 Alto | **Mitigar:** Endurecer servidor de aplicaciones, HTTPS estricto y revisión de roles | 1–3 m | 🟢🟣⚪ |
| **R-06** | `ACT-02` / `ACT-06` Portal Web y LOTAIP | Defacement / indisponibilidad | Sin WAF dedicado ni monitoreo continuo de integridad | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** Implementar WAF, copias diarias del CMS y monitoreo de disponibilidad | 1–3 m | 🟢🟣⚪ |
| **R-07** | `ACT-08` Expedientes y Datos Sensibles | Fuga de información interna | Permisos amplios en carpetas compartidas y sin cifrado | 3 | 4 | **12** | 🟠 Alto | **Mitigar:** Restringir permisos por área y habilitar cifrado en reposo | 1–3 m | 🟣⚪ |
| **R-08** | `ACT-10` Red Wi-Fi Institucional | Acceso no autorizado / interceptación | Red de invitados comparte segmento con LAN interna | 4 | 3 | **12** | 🟠 Alto | **Mitigar:** Separar SSID de invitados en VLAN aislada con salida solo a Internet | 0–30 d | 🟣⚪ |
| **R-09** | `ACT-11` Estaciones de Trabajo | Infección por USB o descarga maliciosa | Usuarios con privilegios locales y puertos USB abiertos | 4 | 3 | **12** | 🟠 Alto | **Mitigar:** Retirar privilegios de administrador local y restringir uso de USB | 1–3 m | 🟣⚪ |
| **R-10** | `ACT-09` Red LAN y Firewall | Falla de configuración o intrusión | Sin correlación centralizada de logs ni IPS activo | 3 | 3 | **9** | 🟡 Moderado | **Mitigar:** Centralizar logs de firewall/switches y activar alertas de intrusión | 3–6 m | 🟣⚪ |
| **R-11** | `ACT-14` Archivo Digital LOTAIP / Actas | Alteración accidental o error humano | Control básico de versiones y flujos manuales de publicación | 2 | 4 | **8** | 🟡 Moderado | **Mitigar:** Control de versiones, bitácora de publicación y revisión previa | 3–6 m | 🟢🟣⚪ |
| **R-12** | `ACT-12` Dispositivos Móviles Campo | Robo o extravío del dispositivo | Falta de MDM y bloqueo/borrado remoto | 2 | 2 | **4** | 🟢 Bajo | **Aceptar / Mitigar leve:** PIN obligatorio, cifrado nativo y borrado remoto básico | 3–6 m | 🟣⚪ |

---

### 2.4 Mapa de Calor 5×5 (`⚪`)

| Probabilidad \ Impacto | 1 (Muy Bajo) | 2 (Bajo) | 3 (Medio) | 4 (Alto) | 5 (Muy Alto) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **5 (Muy Alta)** | — | — | — | **R-02** (20 🔴) | — |
| **4 (Alta)** | — | — | **R-08, R-09** (12 🟠) | **R-04** (16 🔴) | **R-01, R-03** (20 🔴) |
| **3 (Media)** | — | — | **R-10** (9 🟡) | **R-06, R-07** (12 🟠) | **R-05** (15 🟠) |
| **2 (Baja)** | — | **R-12** (4 🟢) | — | **R-11** (8 🟡) | — |
| **1 (Muy Baja)** | — | — | — | — | — |

---

### 2.5 Priorización Justificada y Hoja de Ruta (`⚪`)

#### Criterios de priorización
1. **Nivel de riesgo (`NR ≥ 16`):** Los riesgos críticos (`R-01`, `R-02`, `R-03`, `R-04`) comprometen simultáneamente la recaudación municipal, las finanzas y la confidencialidad de datos ciudadanos.
2. **Exposición pública e impacto operativo:** `R-02` (Webmail) y `R-08` (Wi-Fi) tienen probabilidad alta/muy alta por estar expuestos a Internet o a zonas de atención ciudadana.
3. **Relación costo / esfuerzo:** Se priorizan en los primeros 30 días acciones de alto impacto y baja inversión (MFA, respaldos 3-2-1, VLAN de invitados y endurecimiento de cuentas).

#### Hoja de ruta de tratamiento

| Horizonte | Riesgos atendidos | Acciones clave | Tipo de control |
| :--- | :--- | :--- | :--- |
| **0–30 días (Inmediato)** | `R-01`, `R-02`, `R-03`, `R-04`, `R-08` | Activar MFA en Webmail/admin; implementar respaldos 3-2-1 inmutables; aislar Wi-Fi invitados por VLAN; desplegar EDR y aplicar parches críticos; depurar privilegios en directorio | Preventivo y Correctivo |
| **1–3 meses (Corto plazo)** | `R-05`, `R-06`, `R-07`, `R-09` | Endurecer `e-GOB` y portal LOTAIP (WAF/monitoreo); restringir permisos en carpetas sensibles y cifrar repositorios; retirar permisos locales y bloquear USB en estaciones | Preventivo y Detectivo |
| **3–6 meses (Mediano plazo)** | `R-10`, `R-11`, `R-12` | Centralizar logs (SIEM básico); formalizar control de versiones para actas/LOTAIP; políticas de dispositivos móviles y auditoría semestral | Detectivo y de Monitoreo |
