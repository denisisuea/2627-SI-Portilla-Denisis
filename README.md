# 2627-SI-Portilla-Denisis

Repositorio del proyecto para la **Guía de Prácticas #01** de la asignatura **Seguridad Informática (`UEA-L-UFPTI-015`)** — Universidad Estatal Amazónica (UEA).

## Estado del Proyecto

- **Empresa / organización del caso de estudio:** **GAD Municipal del Cantón Camilo Ponce Enríquez** (Provincia del Azuay, Ecuador) — Opción C: institución real con datos públicos ([Portal web](https://www.camiloponce.gob.ec/camiloponce2020/) | [LOTAIP Transparencia 2025](https://www.camiloponce.gob.ec/camiloponce2020/index.php/lotaip/transparencia-2025)).
- **Guía oficial PDF:** Pendiente de colocar en [`guia/Guia_Practicas_01_Seguridad_Informatica.pdf`](./guia/Guia_Practicas_01_Seguridad_Informatica.pdf) para completar el análisis detallado de las 9 secciones.
- **Estructura incremental:** Configurada en [`entregas/`](./entregas/README.md) para 4 entregas parciales.
- **Memoria persistente:** Configurada con **Graphify** en [`graphify-out/`](./graphify-out/GRAPH_REPORT.md).

## Estructura del Repositorio

```text
2627-SI-Portilla-Denisis/
├── .agents/                    # Reglas y workflows de Antigravity (Graphify)
├── guia/                       # Guías de referencia y PDF oficial UEA
├── entregas/                   # 4 entregas parciales e incrementales
│   ├── entrega-01-fundamentos-y-riesgos/
│   ├── entrega-02-seguridad-web/
│   ├── entrega-03-seguridad-bases-datos/
│   └── entrega-04-redes-y-propuesta-final/
└── graphify-out/               # Grafo de conocimiento y memoria persistente
```

## Hoja de Ruta (4 Entregas Incrementales)

| Entrega | Bloque Temático | Secciones de la Guía | Carpeta |
| :--- | :--- | :--- | :--- |
| **Entrega 01** | Fundamentos y Gestión de Riesgos | Secciones 1, 2 y 3 | [`entrega-01-fundamentos-y-riesgos`](./entregas/entrega-01-fundamentos-y-riesgos/README.md) |
| **Entrega 02** | Seguridad en Aplicaciones Web | Acumulado + Sección 4 (OWASP / Web) | [`entrega-02-seguridad-web`](./entregas/entrega-02-seguridad-web/README.md) |
| **Entrega 03** | Seguridad en Bases de Datos | Acumulado + Sección 5 (SGBD / SQLi) | [`entrega-03-seguridad-bases-datos`](./entregas/entrega-03-seguridad-bases-datos/README.md) |
| **Entrega 04** | Redes LAN/Wi-Fi y Propuesta Final | Acumulado + Secciones 6, 7, 8 y 9 | [`entrega-04-redes-y-propuesta-final`](./entregas/entrega-04-redes-y-propuesta-final/README.md) |

Cada entrega cuenta con sus propias subcarpetas:
- `documento/`: Informe de avance en formato UEA.
- `presentacion/`: Diapositivas de apoyo para exponer.
- `guion-video/`: Guion cronometrado para grabar el video.
- `evidencias/`: Diagramas, matrices, scripts y capturas.

## Restricciones Éticas y Legales

- Todas las pruebas, simulaciones y análisis técnicos se realizarán exclusivamente en entornos autorizados o controlados (laboratorios locales o caso de estudio definido), sin ejecutar ataques ni escaneos contra infraestructuras reales sin autorización explícita.
