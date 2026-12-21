# Introducción — Proyecto ED Park (Español)

## 1. Justificación del proyecto

El proyecto ED Park surge de la necesidad de modernizar la logística de productos electrónicos en Matanzas, Cuba, mediante la implementación de una infraestructura de telecomunicaciones y automatización industrial que garantice la trazabilidad, la eficiencia operativa y la seguridad de las operaciones del almacén. El crecimiento del comercio electrónico y la demanda de entregas rápidas exigen centros logísticos con automatización media, conectividad inalámbrica de alta densidad y sincronización temporal precisa entre vehículos autónomos (AGV/AMR), sensores, sistemas de gestión y equipos de campo.

La asignatura «Управление проектами» (Gestión de Proyectos), Tema Nº 12: Telecomunicaciones, requiere el desarrollo de un proyecto académico de nivel maestría que integre las 17 tecnologías de telecomunicaciones del programa, respaldadas por los estándares ГОСТ e IEEE aplicables. El ED Park responde a esta necesidad académica y técnica, presentando un diseño virtual completo, viable y vendible a un cliente industrial real.

## 2. Objetivo general

Diseñar virtualmente e implementar (en simulación de proyecto) el sistema completo de infraestructura física, telecomunicaciones, software de gestión y equipamiento del parque logístico ED Park en Matanzas, Cuba, garantizando la automatización media de las operaciones logísticas, la cobertura total de las 17 tecnologías de telecomunicaciones del Tema Nº 12 y el cumplimiento de los estándares ГОСТ e IEEE aplicables, dentro de un plazo de 18 meses y un presupuesto de 117 000 000 ₽ (variante intermedia).

## 3. Objetivos específicos

| # | Objetivo específico | Indicador de logro | Plazo |
|---|---------------------|--------------------|-------|
| OE-01 | Diseñar la infraestructura física del ED Park (5,000 m², 2 naves, 4 muelles) | Plano aprobado por el cliente | Mes 3 |
| OE-02 | Diseñar e implementar la infraestructura de telecomunicaciones con las 17 tecnologías del Tema Nº 12 | 17 tecnologías operativas verificadas | Mes 12 |
| OE-03 | Diseñar e implementar virtualmente el software de gestión (WMS, SCADA, AGV, V2X/V2I, UI) | 8 escenarios de integración aprobados en pruebas | Mes 15 |
| OE-04 | Poner en servicio los 6 AGV/AMR con comunicaciones V2X/V2I | 0 colisiones en prueba de 8 h; ≥ 95 % misiones completadas | Mes 16 |
| OE-05 | Cumplir los requisitos de ciberseguridad SL 2 (ГОСТ Р МЭК 62443-3-3-2016) | 0 vulnerabilidades críticas en escaneo OWASP ZAP | Mes 16 |
| OE-06 | Capacitar al personal operativo y técnico del parque | 100 % del personal aprueba evaluación práctica | Mes 17 |
| OE-07 | Obtener la aceptación formal del cliente con acta firmada | Acta de aceptación firmada | Mes 18 |

## 4. Alcance

### 4.1 Incluye

- **Diseño virtual de la infraestructura física**: nave principal 2,000 m², nave recepción/expedición 1,100 m², patio 700 m², aparcamiento 350 m², zona AGV 300 m², oficinas 250 m², área verde 300 m².
- **Telecomunicaciones**: las 17 tecnologías del Tema Nº 12 (Wi-Fi industrial, Wi-Fi 6/6E, LTE privado, 5G privado, Ethernet, Industrial Ethernet, Mesh, IoT, APs ×14, switches ×10, redundancia, servidores, gateways ×8, edge gateways ×4, PTP, M2M, V2X/V2I).
- **Software de gestión**: diseño virtual de M-01 WMS, M-02 Control AGV, M-03 V2X/V2I, M-04 SCADA, M-05 Integración, M-06 UI.
- **Equipos de hardware**: AGV ×6, carretillas ×4, transpaletas ×4, cintas transportadoras ×3, RFID ×20, básculas ×3, sensores IoT ×76, servidores ×3, climatización ×6, PLC ×4, cámaras IP ×12.
- **Montaje físico**: estanterías, cintas, muelles, sensores, climatización (~10 semanas).
- **Instalación de red y software**: cableado, switches, APs, gateways, servidores, VLANs, QoS, redundancia, WMS, SCADA, control AGV, integración (~12 semanas).
- **Pruebas de aceptación**: 8 bloques de prueba técnica y operativa (~3 semanas).
- **Capacitación**: 7 perfiles de personal, 4 módulos (~5 días).
- **Documentación**: diseño técnico, planes de montaje e instalación, manuales, acta de aceptación (formato ГОСТ 7.32-2017).
- **Gestión del proyecto**: pasaporte, WBS, Gantt 18 meses, presupuesto, riesgos, comunicación, análisis de variantes.

### 4.2 No incluye

- Construcción real del parque (obra civil).
- Compra real de equipos.
- Programación real de software (solo diseño y planificación virtual).
- Integración real con ERP/TMS del cliente (solo definición de interfaces y protocolo).
- Certificación oficial de sistemas.
- Mantenimiento post-garantía.
- Expansión futura del parque (solo la variante intermedia actual, 5,000 m²).

## 5. Metodología

El proyecto se desarrolla siguiendo un enfoque de gestión de proyectos basado en las mejores prácticas del PMI y adaptado al contexto académico de maestría. La metodología comprende las siguientes etapas:

1. **Análisis y definición de requisitos**: identificación de necesidades del cliente, normativa aplicable y restricciones del proyecto.
2. **Diseño técnico**: definición de la arquitectura de red, topología, equipos y software necesarios.
3. **Planificación**: elaboración del WBS, cronograma Gantt de 18 meses, identificación de la ruta crítica y estimación de recursos.
4. **Ejecución virtual**: simulación de montaje, instalación y puesta en marcha del sistema.
5. **Pruebas y validación**: ejecución de 8 bloques de pruebas de aceptación técnica.
6. **Control y seguimiento**: monitoreo de KPIs, gestión de riesgos y control de cambios mediante EVM (SPI/CPI).
7. **Documentación final**: elaboración del informe conforme a ГОСТ 7.32-2017 y bibliografía conforme a ГОСТ 7.1-2003.

## 6. Estructura del documento

El presente informe se organiza de acuerdo con la estructura establecida por ГОСТ 7.32-2017, y comprende las siguientes secciones:

| Sección | Contenido | Archivo |
|---------|-----------|---------|
| 1 | Portada firmable | `06_01_Portada_GOST.md` |
| 2 | Introducción y justificación | `06_02_Introduccion.md` |
| 3 | Descripción del ED Park (objeto virtual) | Compilación Fase 2 |
| 4 | Base normativa (GOST e IEEE) | `02_Fase_1_Normativa.md` |
| 5 | Diseño técnico (infraestructura, telecom, software, equipos) | `03_Fase_2_Diseno_Tecnico/` |
| 6 | Plan de desarrollo de software | `03_04_Software_Gestion.md` |
| 7 | Plan de montaje e instalación | `04_Fase_3_Montaje_Instalacion/` |
| 8 | Gestión del proyecto (pasaporte, WBS, Gantt, recursos, riesgos) | `05_Fase_4_Gestion_Proyecto/` |
| 9 | Análisis de variantes | `05_07_Analisis_Variantes.md` |
| 10 | Conclusiones | `06_03_Conclusiones.md` |
| 11 | Bibliografía (ГОСТ 7.1-2003) | `06_04_Bibliografia.md` |
| 12 | Anexos (planos, diagramas, tablas) | `06_05_Anexos.md` |

## 7. Checklist de la sección 06_02 — Introducción

- [x] Justificación del proyecto
- [x] Objetivo general
- [x] Objetivos específicos (OE-01 a OE-07)
- [x] Alcance (incluye y no incluye)
- [x] Metodología (7 etapas)
- [x] Estructura del documento (tabla de secciones)
- [x] Checklist de la sección

---

*Sección elaborada conforme a ГОСТ 7.32-2017 "Отчет о научно-исследовательской работе. Структура и правила оформления".*
