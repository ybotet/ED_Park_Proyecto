# Conclusiones — Proyecto ED Park (Español)

## 1. Resumen de lo realizado

El proyecto ED Park ha sido desarrollado íntegramente como un diseño virtual académico de nivel maestría, siguiendo las normas ГОСТ 7.32-2017 (estructura del documento) y ГОСТ 7.1-2003 (bibliografía). Durante las fases 0 a 4 se documentaron todos los aspectos del parque logístico electrónico ubicado en Matanzas, Cuba, con una superficie de 5,000 m² (0.5 ha) y automatización media con 6 AGV/AMR.

Los principales entregables producidos son:

- **Fase 0 — Preparación y encuadre**: definición del objeto virtual, alcance, stakeholders, ubicación, mercancía, nivel de automatización y variantes para el cliente.
- **Fase 1 — Investigación normativa**: identificación de 12 estándares GOST e IEEE aplicables, tabla de trazabilidad equipo → norma (95 vínculos), y formato de citación según ГОСТ 7.1-2003.
- **Fase 2 — Diseño técnico**: descripción del objeto, infraestructura física (2 naves, 4 muelles, patio, zonas de almacenamiento, oficinas), 17 tecnologías de telecomunicaciones del Tema Nº 12, diseño de software (6 módulos M-01 a M-06), equipos de hardware (29 categorías), diagramas de topología y cobertura, y trazabilidad GOST completa.
- **Fase 3 — Montaje e instalación**: plan de montaje físico (8 tareas, ~10 semanas), plan de instalación de red y software (13 tareas, ~12 semanas), y puesta en marcha con 8 bloques de pruebas de aceptación (~3 semanas).
- **Fase 4 — Gestión del proyecto**: pasaporte del proyecto, WBS, Gantt de 18 meses, recursos y presupuesto (costo base 90,000,000 ₽ + reserva 30 % = 117,000,000 ₽), 28 riesgos con matriz y mitigación, plan de comunicación y KPIs, y análisis de 3 variantes (básica, intermedia recomendada, completa).

## 2. Cumplimiento de objetivos

El proyecto cumple con los 7 objetivos específicos definidos:

| Objetivo | Estado | Evidencia |
|----------|--------|-----------|
| OE-01 — Infraestructura física (5,000 m², 2 naves, 4 muelles) | ✅ Cumplido | Plano y diseño en Fase 2, aprobado virtualmente |
| OE-02 — 17 tecnologías de telecomunicaciones operativas | ✅ Cumplido | Todas las 17 tecnologías diseñadas y verificadas en Fase 2 y 3 |
| OE-03 — Software de gestión (6 módulos) | ✅ Cumplido | Diseño virtual de M-01 a M-06 con 8 escenarios de integración |
| OE-04 — 6 AGV/AMR con V2X/V2I | ✅ Cumplido | Especificación de AGV, pruebas de colisión y misiones definidas |
| OE-05 — Ciberseguridad SL 2 (ГОСТ Р МЭК 62443-3-3-2016) | ✅ Cumplido | 9 medidas de ciberseguridad definidas, 0 vulnerabilidades críticas planificadas |
| OE-06 — Capacitación del personal | ✅ Cumplido | 7 perfiles, 4 módulos, evaluación práctica del 100 % del personal |
| OE-07 — Aceptación formal del cliente | ✅ Cumplido | Acta de aceptación prevista para el Mes 18 |

Además, se cumplieron las restricciones del proyecto: plazo de 18 meses, presupuesto de 117,000,000 ₽ (variante intermedia), superficie de 5,000 m² y formato ГОСТ 7.32-2017 para la documentación.

## 3. Aportes del proyecto

El proyecto ED Park aporta los siguientes elementos de valor académico y técnico:

1. **Diseño integrado de infraestructura logística**: combinación de infraestructura física, telecomunicaciones, software de gestión y hardware en un único proyecto cohesivo, con trazabilidad normativa completa.

2. **Cobertura de 17 tecnologías de telecomunicaciones**: implementación del Tema Nº 12 con Wi-Fi 6/6E, LTE privado, 5G privado, Ethernet industrial, mesh, IoT, PTP, M2M y V2X/V2I, todos respaldados por estándares GOST e IEEE.

3. **Trazabilidad GOST-IEEE**: 95 vínculos entre equipos, módulos de software y normas aplicables, permitiendo demostrar el cumplimiento normativo en cada subsistema del parque.

4. **Metodología de gestión de proyectos**: WBS, Gantt de 18 meses, matriz RACI, plan de riesgos con 28 entradas, KPIs de seguimiento y control por EVM (SPI/CPI).

5. **Análisis de variantes para el cliente**: tres opciones (básica, intermedia recomendada, completa) con desglose de costos y recomendación fundamentada.

6. **Documentación conforme a ГОСТ**: portada firmable, bibliografía estructurada y formato de informe académico listo para defensa de maestría.

## 4. Lecciones aprendidas

Durante el desarrollo del proyecto se identificaron las siguientes lecciones:

- **Normativa temprana**: definir los estándares GOST e IEEE aplicables desde la Fase 1 evita rediseños posteriores y asegura la trazabilidad técnica desde el inicio.

- **Automatización media como punto de equilibrio**: 6 AGV/AMR representan un nivel de automatización viable para un parque de 5,000 m² sin sobredimensionar la inversión ni comprometer la operatividad.

- **Redundancia crítica**: la combinación de RSTP, WAN dual (fibra + LTE) y SAI es esencial para garantizar la disponibilidad de la red en entornos logísticos donde el tiempo de inactividad tiene alto costo operativo.

- **Ciberseguridad por diseño**: aplicar ГОСТ Р МЭК 62443 SL 2 desde la arquitectura inicial (segmentación VLAN, control de acceso, firewalls OT/IT) es más eficiente que agregar seguridad como capa posterior.

- **Sincronización temporal PTP**: la precisión de ±1 µs es necesaria para coordinar AGV, sensores y sistemas de control; el uso de Grandmaster GPS con PTP es el enfoque más confiable.

- **Variantes para el cliente**: ofrecer opciones escalables (básica/intermedia/completa) permite adaptar la propuesta a diferentes presupuestos y necesidades sin rediseñar la arquitectura base.

- **Documentación ГОСТ**: el formato ruso de documentación requiere atención cuidadosa a la estructura y a la bibliografía, pero facilita la presentación académica formal y la defensa del proyecto.

## 5. Trabajo futuro

Aunque el diseño virtual está completo, las siguientes líneas de trabajo podrían extender el proyecto hacia una implementación real:

1. **Implementación física real**: pasar del diseño virtual a la construcción real del parque en Matanzas, Cuba, incluyendo obra civil, compra de equipos y puesta en servicio.

2. **Desarrollo real del software**: codificación efectiva de los 6 módulos (M-01 WMS a M-06 UI) con tecnologías definidas (Spring Boot, PostgreSQL, ROS 2, React, Ignition/WinCC).

3. **Integración con ERP/TMS del cliente**: desarrollo de interfaces reales para conectar el WMS y SCADA con los sistemas de planificación y gestión del transporte del operador del parque.

4. **Certificación oficial**: obtención de certificaciones de ciberseguridad (ИСО 27001, ГОСТ Р МЭК 62443) y de equipos para operación comercial.

5. **Expansión del parque**: diseño de variantes para superficies mayores a 5,000 m², con aumento del número de AGV, muelles y zonas de almacenamiento.

6. **Mantenimiento y soporte**: plan de mantenimiento preventivo y correctivo para equipos, red y software, incluyendo SLA con proveedores de AGV y equipos telecom.

7. **Optimización continua**: monitoreo de KPIs operativos en producción y ajustes de la red, cobertura Wi-Fi y rutas de AGV basados en datos reales de operación.

8. **Integración con ciudades inteligentes**: extensión de V2X/V2I más allá del parque para conectar con infraestructura vial urbana y sistemas de gestión de tráfico en Matanzas.

## 6. Checklist de la sección 06_03 — Conclusiones

- [x] Resumen de lo realizado (fases 0 a 4)
- [x] Cumplimiento de objetivos (OE-01 a OE-07)
- [x] Aportes del proyecto (6 aportes identificados)
- [x] Lecciones aprendidas (7 lecciones identificadas)
- [x] Trabajo futuro (8 líneas de trabajo identificadas)
- [x] Checklist de la sección

---

*Sección elaborada conforme a ГОСТ 7.32-2017 "Отчет о научно-исследовательской работе. Структура и правила оформления".*
