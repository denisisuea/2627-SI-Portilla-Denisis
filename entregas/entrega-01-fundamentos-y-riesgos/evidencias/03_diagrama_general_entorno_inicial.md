# 03. Diagrama General del Entorno Tecnológico Inicial

> ⚠️ **Aviso:** **Modelo académico, no representa la red real** del GAD Municipal del Cantón Camilo Ponce Enríquez.  
> **Leyenda de procedencia:** `🟢` Servicio público verificado · `🟣` Componente interno modelado académicamente · `🔴` Brecha / control inexistente en el estado inicial

---

## Diagrama de Arquitectura Inicial (Mermaid)

```mermaid
flowchart TB
    subgraph EXT["🌐 Entorno Externo / Internet (🟢 Servicios Públicos)"]
        CIUD["👥 Ciudadanos / Proveedores\n(Consultas LOTAIP y Trámites)"]
        CLOUD["☁️ Nube / Respaldos Externos\nACT-13 (🟣)\n🔴 Sin inmutabilidad 3-2-1"]
        WEB["🌐 Portal Web + LOTAIP 2025\nACT-02 / ACT-06 (🟢🟣)"]
        MAIL["📧 Webmail Institucional\nACT-04 (🟢)\n🔴 Sin MFA obligatorio"]
        EGOB["🏛️ Sistema e-GOB\nACT-03 (🟢🟣)"]
    end

    subgraph PERIM["🛡️ Perímetro de Red (🟣)"]
        ISP["📡 Enlace Fibra ISP"]
        FW["🧱 Firewall Perimetral Básico\n✅ Reglas de entrada/salida básicas\n🔴 Sin IPS/WAF dedicado ni monitoreo 24/7"]
    end

    subgraph LAN["🏢 Red LAN Interna — Modelo Académico (🟣)"]
        SW["🔀 Switch Core / Acceso\nACT-09 (🟣)\n🔴 Sin segmentación VLAN estricta"]
        SRV["🖥️ Servidores Internos\nACT-05 (🟣)\n🔴 Parches manuales / sin EDR"]
        DB["🗄️ BD Financiera, Tributaria y Catastro\nACT-01 (🟣)\n🔴 Sin auditoría centralizada de consultas"]
        AUTH["🔐 Directorio de Usuarios\nACT-07 (🟣)\n🔴 Política de contraseñas básica, sin MFA"]
        DOC["📁 Archivo Digital / Expedientes\nACT-08 / ACT-14 (🟢🟣)"]
    end

    subgraph USR["👥 Áreas Internas y Red Inalámbrica (🟣)"]
        PC_FIN["💻 Financiero / Tesorería\nACT-11 (🟣) ✅ Antivirus local"]
        PC_ADM["💻 Alcaldía / Secretaría / Planificación\nACT-11 (🟣)"]
        PC_TIC["💻 Unidad TIC\nACT-11 (🟣)"]
        WIFI["📶 Puntos de Acceso Wi-Fi\nACT-10 (🟣)\n🔴 Red invitados comparte segmento / sin portal cautivo"]
        MOB["📱 Dispositivos Móviles Campo\nACT-12 (🟣)\n🔴 Sin MDM"]
    end

    CIUD -->|HTTPS| WEB
    CIUD -->|HTTPS| EGOB
    CIUD -->|HTTPS| MAIL

    WEB --- ISP
    EGOB --- ISP
    MAIL --- ISP
    ISP --- FW
    FW --- SW

    SW --- SRV
    SRV --- DB
    SRV --- AUTH
    SRV --- DOC
    SRV -.->|Copias manuales| CLOUD

    SW --- PC_FIN
    SW --- PC_ADM
    SW --- PC_TIC
    SW --- WIFI
    WIFI -.-> MOB
```

---

## Controles Existentes vs. Controles Inexistentes (Estado Inicial `🟣`)

| Ámbito | Controles existentes (básicos) | Controles que NO existen (brechas iniciales) |
| :--- | :--- | :--- |
| **Perímetro y Web** | Firewall perimetral básico y cifrado HTTPS en portal público (`🟢`) | Sin WAF dedicado, sin IPS activo ni correlación centralizada de logs (`SIEM`) |
| **Red LAN / Wi-Fi** | Conectividad cableada y Wi-Fi con contraseña WPA2 compartida | Sin segmentación VLAN por áreas, sin portal cautivo/aislamiento estricto de invitados |
| **Identidades y Endpoints** | Usuarios/contraseñas en directorio interno y antivirus básico en PCs | Sin MFA en Webmail/administración, sin EDR, sin MDM para móviles |
| **Bases de Datos y Respaldos** | Respaldos locales periódicos | Sin estrategia 3-2-1 automatizada e inmutable ni auditoría continua de consultas BD |

- **Archivo editable:** [`diagrama_entorno_inicial.drawio`](./diagrama_entorno_inicial.drawio)
