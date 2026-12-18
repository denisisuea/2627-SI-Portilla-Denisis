# 05. Registro de Procedencia de Datos

Este documento garantiza la trazabilidad y transparencia metodológica de la **Entrega 01** bajo la **Opción C (Institución real con datos públicos)** para el **GAD Municipal del Cantón Camilo Ponce Enríquez**.

---

## 1. Datos Públicos Verificados (`🟢`)

| Dato utilizado | Fuente oficial verificable | Observación |
| :--- | :--- | :--- |
| Nombre oficial de la institución y ubicación cantonal (Azuay, Ecuador) | Portal institucional: <https://www.camiloponce.gob.ec/camiloponce2020/> | Verificado en encabezado y sección *El Cantón* |
| Existencia del Portal Web Institucional y estructura de menús públicos | <https://www.camiloponce.gob.ec/camiloponce2020/index.php> | Se observan módulos de Servicios, Ordenanzas, Resoluciones, Actas, Contratación y Rendición de Cuentas |
| Publicación mensual de transparencia LOTAIP 2025 | <https://www.camiloponce.gob.ec/camiloponce2020/index.php/lotaip/transparencia-2025> | Repositorio público de literales de transparencia |
| Servicio de correo electrónico institucional (Webmail) | Enlace público `https://webmail.camiloponce.gob.ec` en el menú principal | Solo se referencia la existencia del servicio público; no se realizan pruebas |
| Sistema e-GOB y módulo de control de asistencia enlazados en menú | Menú *Municipio* del portal institucional (`/index.php/municipio/sistemas`) | Referenciados únicamente por su nombre funcional público, sin exponer direcciones IP internas |
| Documentación institucional pública (Actas, Ordenanzas, Resoluciones, Organigrama) | Menú *Municipio* del portal institucional | Base para identificar áreas administrativas principales (`ACT-14`) |

---

## 2. Datos Generados / Modelo Académico (`🟣` y `🟢🟣`)

| Elemento modelado | Categoría | Razón de plausibilidad académica |
| :--- | :---: | :--- |
| Número aproximado de usuarios internos (~190 funcionarios) | 🟣 | Dimensión estándar para un GAD cantonal ecuatoriano de tamaño intermedio con áreas administrativas, financieras y técnicas |
| Topología interna de red LAN, switches, firewall y segmentos Wi-Fi | 🟣 | Infraestructura típica de oficinas municipales; la red real no es pública ni se ha inspeccionado |
| Servidores internos de aplicaciones, bases de datos y directorio de usuarios (`ACT-05`, `ACT-07`) | 🟣 | Necesarios para sostener sistemas financieros, catastrales y de gestión documental municipales |
| Base de datos financiera/tributaria (`ACT-01`) y expedientes internos (`ACT-08`) | 🟣 | Activos inherentes a la recaudación de tributos locales y gestión de talento humano municipal |
| Dispositivos móviles de campo (`ACT-12`) y respaldos externos en la nube (`ACT-13`) | 🟣 | Componentes estándar de continuidad operativa e inspección territorial en gobiernos locales |
| Valoraciones C, I, D (1–3), probabilidad e impacto de riesgos | ⚪ | Juicio técnico del analista aplicando criterios académicos de la Guía de Prácticas #01 |

---

## 3. Reglas de Generación y Exclusión de Información Sensible

1. **Cero datos personales:** No se incluyen nombres propios de funcionarios o ciudadanos, correos personales, números de teléfono, cédulas, RUC privados ni remuneraciones individuales.
2. **Cero secretos o credenciales:** No se registran contraseñas, claves de API, tokens ni rutas administrativas privadas.
3. **Cero diagramas reales:** El diagrama de red es un **modelo académico** diseñado exclusivamente para fines educativos y no representa la infraestructura real del GAD Municipal.
4. **Cero pruebas activas:** Toda la información pública fue consultada mediante navegación pasiva de páginas abiertas; no se ejecutaron escaneos de puertos, fuzzing ni pruebas de intrusión.
