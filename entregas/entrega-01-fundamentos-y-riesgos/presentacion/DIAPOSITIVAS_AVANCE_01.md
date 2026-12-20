---
marp: true
theme: default
paginate: true
size: 16:9
---

# Seguridad Informática (`UEA-L-UFPTI-015`)
## Entrega 01 — Fundamentos, Entorno Organizacional y Gestión de Riesgos

- **Institución:** Universidad Estatal Amazónica (UEA)
- **Integrantes:** Portilla Denisis, Ramirez Jorge
- **Caso de estudio:** GAD Municipal del Cantón Camilo Ponce Enríquez (Azuay)
- **Alcance:** Secciones 1, 2 y 3 (entregable documental, sin pruebas activas)
- **Fecha:** 20 de diciembre de 2026

---

## 1. Contexto Organizacional y Procedencia de Datos

- **Entidad:** GAD Municipal del Cantón Camilo Ponce Enríquez (**Opción C**: institución real con datos públicos).
- **Fuentes verificadas (🟢):** Portal web institucional y **LOTAIP Transparencia 2025** (`Portal Web`, `Webmail`, `e-GOB`, `Actas/Ordenanzas`).
- **Modelo académico (🟣):** ~190 usuarios internos, 8 áreas funcionales, red LAN/Wi-Fi, servidores y BD financiera/catastral.
- **Ética:** Cero datos personales, cero credenciales y cero escaneos sobre sistemas reales.

---

## 2. Hallazgos Iniciales del Entorno

| Dimensión | Situación observada / modelada | Origen |
| :--- | :--- | :---: |
| **Servicios expuestos** | Portal Web + LOTAIP 2025, `webmail.camiloponce.gob.ec` y Sistema `e-GOB` | 🟢 |
| **Operación crítica** | Recaudación tributaria, catastro, nómina y trámites ciudadanos | 🟢🟣 |
| **Brechas principales** | Sin MFA en Webmail/admin, sin VLAN de invitados, sin EDR y sin respaldo 3-2-1 inmutable | 🟣 |

---

## 3. Inventario y Clasificación CID (14 Activos / 9 Categorías)

| Nivel (`C + I + D`) | Cantidad | Activos representativos |
| :---: | :---: | :--- |
| 🔴 **Crítico (8–9)** | **8** | `ACT-01` BD Financiera/Catastro (9), `ACT-03` e-GOB (9), `ACT-05` Servidores (9), `ACT-04` Webmail (8), `ACT-07` Directorio (8), `ACT-08` Expedientes (8), `ACT-13` Respaldos (8) |
| 🟠 **Alto (6–7)** | **5** | `ACT-02` Portal/LOTAIP (7), `ACT-09` Red LAN (7), `ACT-10` Wi-Fi (6), `ACT-11` Estaciones (6), `ACT-14` Archivo Actas (6) |
| 🟡 **Medio (4–5)** | **1** | `ACT-12` Dispositivos móviles de campo (5) |

---

## 4. Arquitectura Tecnológica Inicial (Modelo Académico)

- **Modelo académico, no representa la red real.**
- **Perímetro:** Enlace ISP → Firewall básico (sin WAF/IPS ni SIEM) → Switch Core (`ACT-09`).
- **Núcleo interno (🟣):** Servidores (`ACT-05`), BD Financiera (`ACT-01`), Directorio (`ACT-07`).
- **Brechas de red:** Wi-Fi de invitados comparte segmento con LAN interna (`ACT-10`); respaldos manuales sin inmutabilidad (`ACT-13`).

---

## 5. Fundamentos y Estándares Aplicados (Sección 2)

- **8 conceptos aplicados:** Confidencialidad, Integridad, Disponibilidad, Autenticación, Autorización, Trazabilidad, No repudio y Continuidad.
- **ISO/IEC 27001:2022** (Cláusulas 4–10) e **ISO/IEC 27002:2022** (`5.15`, `8.5`, `8.7`, `8.8`, `8.13`, `8.22`).
- **NIST CSF 2.0:** `GV.OC-01`, `ID.AM-01`, `PR.AA-03`, `PR.DS-11`, `PR.IR-01`, `DE.CM-01`, `RC.RP-01`.
- **CIS Controls v8 IG1:** Higiene cibernética esencial (`CIS 5`, `6`, `7`, `8`, `10`, `11`, `12`, `14`).

---

## 6. Controles Prioritarios Justificados

1. **Respaldos 3-2-1 inmutables (`ISO 8.13` / `CIS 11`):** Protege `ACT-01` ante *ransomware* con menor costo que alta disponibilidad multi-sitio.
2. **MFA obligatorio (`ISO 8.5` / `CIS 6`):** Neutraliza robo de credenciales por *phishing* en `ACT-04` (Webmail) y `ACT-07`.
3. **Segmentación VLAN (`ISO 8.22` / `CIS 12`):** Aísla Wi-Fi de invitados de la LAN financiera usando switches existentes.
4. **EDR y parcheo mensual (`ISO 8.7`, `8.8` / `CIS 7`, `10`):** Cierra vulnerabilidades conocidas en servidores y estaciones.

---

## 7. Matriz de Riesgos 5×5 (12 Riesgos Evaluados)

| Nivel (`P × I`) | Cantidad | Riesgos clave |
| :---: | :---: | :--- |
| 🔴 **Crítico (16–25)** | **4** | `R-01` Ransomware BD (20), `R-02` Phishing Webmail (20), `R-03` Malware Servidores (20), `R-04` Escalación Directorio (16) |
| 🟠 **Alto (10–15)** | **5** | `R-05` e-GOB (15), `R-06` Defacement LOTAIP (12), `R-07` Fuga datos (12), `R-08` Wi-Fi (12), `R-09` USB/PCs (12) |
| 🟡 **Moderado / 🟢 Bajo** | **3** | `R-10` Logs LAN (9), `R-11` Actas LOTAIP (8), `R-12` Móviles (4) |

---

## 8. Caso Prioritario: Riesgo `R-01` y su Tratamiento

- **Activo afectado:** `ACT-01` — Base de datos financiera, tributaria y de catastro (Criticidad 9/9 🔴).
- **Escenario:** Infección por *ransomware* (`P=4, I=5 → NR=20 🔴 Crítico`) por falta de respaldo inmutable y ausencia de EDR.
- **Tratamiento (`0–30 días`):**
  1. Estrategia **3-2-1** (3 copias, 2 medios, 1 copia externa/inmutable offline).
  2. Pruebas mensuales de restauración y despliegue de EDR en servidores (`ACT-05`).
  3. Alineado a **ISO/IEC 27002:2022 `8.13`**, **NIST `PR.DS-11`** y **CIS `11`**.

---

## 9. Hoja de Ruta y Conclusiones Parciales

- **0–30 días:** MFA, respaldos 3-2-1, VLAN Wi-Fi invitados, EDR y depuración de privilegios (`R-01`, `R-02`, `R-03`, `R-04`, `R-08`).
- **1–3 meses:** WAF y endurecimiento de `e-GOB` / Portal LOTAIP, cifrado de expedientes, bloqueo USB (`R-05` a `R-07`, `R-09`).
- **3–6 meses:** Centralización de logs, control de versiones LOTAIP y políticas móviles (`R-10` a `R-12`).
- **Próximo paso (Entrega 02):** Análisis de seguridad web (OWASP) en entorno controlado.
