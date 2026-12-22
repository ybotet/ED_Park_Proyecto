# Capítulo 3 — Gestión del Proyecto y Análisis de Variantes (Español)

## 3.1. Pasaporte del proyecto

| Campo | Valor |
|-------|-------|
| Nombre del proyecto | Implementación del Sistema Completo de Automatización y Telecomunicaciones del ED Park |
| Código del proyecto | ED-PARK-2025-001 |
| Tipo | Proyecto de infraestructura industrial — diseño virtual académico |
| Cliente | Operador del parque logístico ED Park, Matanzas, Cuba |
| Ejecutor | Empresa contratista de automatización e integración de sistemas |
| Fecha de inicio | 02.11.2026 |
| Fecha de fin | 14.07.2028 |
| Duración total | 445 días |
| Presupuesto base | 97,049,000 ₽ |
| Versión del documento | 1.0 |
| Estado | Aprobado para ejecución |

## 3.2. Objetivo general y criterios de éxito

**Objetivo general:** Diseñar virtualmente e implementar (en simulación de proyecto) el sistema completo de infraestructura física, telecomunicaciones, software de gestión y equipamiento del parque logístico ED Park en Matanzas, Cuba, garantizando la automatización media de las operaciones logísticas, la cobertura total de las 17 tecnologías de telecomunicaciones del Tema Nº 12 y el cumplimiento de los estándares ГОСТ e IEEE aplicables, dentro de un plazo de 445 días y un presupuesto base de 97,049,000 ₽.

**12 criterios de éxito (CS-01 a CS-12):** Cada criterio tiene métrica y valor objetivo definido, cubriendo plazo, presupuesto, calidad, cobertura de tecnologías, ciberseguridad, capacitación y aceptación del cliente.

## 3.3. Estructura de desglose del trabajo (WBS/EDT)

El WBS se organiza en 6 fases y 42 tareas:

| Código | Fase | Duración | Periodo | Costo (₽) | Entregable principal |
|--------|------|----------|---------|-----------|---------------------|
| 1.1 | Análisis | 60 días | 02.11.2026 – 22.01.2027 | 950,080 | Informe normativo, estudio de viabilidad |
| 1.2 | Diseño | 150 días | 25.01.2027 – 20.08.2027 | 16,372,800 | Planos arquitectónicos, licencias |
| 1.3 | Desarrollo | 115 días | 28.12.2026 – 04.06.2027 | 60,748,200 | WMS, red instalada, equipos entregados |
| 1.4 | Montaje | 170 días | 23.08.2027 – 14.04.2028 | 9,055,840 | Estructuras, muelles, estanterías, zona AGV |
| 1.5 | Pruebas | 60 días | 21.02.2028 – 12.05.2028 | 640,080 | Sistemas probados, puesta en marcha |
| 1.6 | Despliegue | 45 días | 15.05.2028 – 14.07.2028 | 560,000 | Personal formado, producción iniciada, cierre |
| **Total** | **445 días** | **02.11.2026 – 14.07.2028** | **97,049,000** | |

> **Véase Anexo F** — WBS completa con las 42 tareas y dependencias.

## 3.4. Detalle de tareas del WBS

### 3.4.1. Fase 1.1 — Análisis

| ID | Tarea | Duración | Inicio | Fin | Costo (₽) | Predecesoras | Recursos |
|:--:|-------|:--------:|:------:|:---:|:---------:|:------------:|----------|
| 1.1.1 | Estudio de normativa aplicable | 20 días | 02.11.2026 | 27.11.2026 | 250,080 | — | Arquitecto, Administrativo |
| 1.1.2 | Selección y adquisición de suelo | 50 días | 02.11.2026 | 08.01.2027 | 250,000 | — | Administrativo |
| 1.1.3 | Estudio de viabilidad técnica y económica | 30 días | 30.11.2026 | 08.01.2027 | 150,000 | 1.1.1 | Administrativo |
| 1.1.4 | Definición de requisitos funcionales | 20 días | 30.11.2026 | 25.12.2026 | 100,000 | 1.1.1 | Administrativo |
| 1.1.5 | Estudio de impacto ambiental | 40 días | 30.11.2026 | 22.01.2027 | 200,000 | 1.1.1 | Administrativo |

### 3.4.2. Fase 1.2 — Diseño

| ID | Tarea | Duración | Inicio | Fin | Costo (₽) | Predecesoras | Recursos |
|:--:|-------|:--------:|:------:|:---:|:---------:|:------------:|----------|
| 1.2.1 | Diseño arquitectónico de naves | 30 días | 25.01.2027 | 05.03.2027 | 225,120 | 7;8 | Arquitecto |
| 1.2.2 | Diseño estructural | 25 días | 08.03.2027 | 09.04.2027 | 175,000 | 10 | Ingeniero estructural |
| 1.2.3 | Diseño de instalaciones | 25 días | 08.03.2027 | 09.04.2027 | 175,000 | 10 | Ingeniero de sistemas |
| 1.2.4 | Diseño de muelles y patio | 15 días | 08.03.2027 | 26.03.2027 | 97,560 | 10 | Ingeniero civil |
| 1.2.5 | Diseño de estanterías y almacenamiento | 15 días | 08.03.2027 | 26.03.2027 | 97,560 | 10 | Ingeniero logístico |
| 1.2.6 | Diseño de oficinas y sala de control | 15 días | 08.03.2027 | 26.03.2027 | 112,560 | 10 | Arquitecto |
| 1.2.7 | Memoria de seguridad y salud | 15 días | 12.04.2027 | 30.04.2027 | 90,000 | 11;12 | Coordinador seguridad |
| 1.2.8 | Tramitación de licencias y permisos | 80 días | 03.05.2027 | 20.08.2027 | 15,400,000 | 10;16 | Administrativo, Subcontratista civil |

### 3.4.3. Fase 1.3 — Desarrollo

| ID | Tarea | Duración | Inicio | Fin | Costo (₽) | Predecesoras | Recursos |
|:--:|-------|:--------:|:------:|:---:|:---------:|:------------:|----------|
| 1.3.1 | Adquisición de estanterías y equipos | 40 días | 29.03.2027 | 21.05.2027 | 14,680,320 | 14 | Ingeniero logístico, Compras |
| 1.3.2 | Adquisición de carretillas y AGV | 50 días | 29.03.2027 | 04.06.2027 | 35,092,400 | 14 | Ingeniero logístico, Compras |
| 1.3.3 | Desarrollo e implementación de WMS | 60 días | 28.12.2026 | 19.03.2027 | 1,950,240 | 7 | Desarrollador WMS ×3, Consultor WMS |
| 1.3.4 | Instalación de red y comunicaciones | 30 días | 12.04.2027 | 21.05.2027 | 225,120 | 12 | Ingeniero de sistemas |
| 1.3.5 | Instalación de videovigilancia y control de accesos | 30 días | 12.04.2027 | 21.05.2027 | 7,085,000 | 12 | Proveedor seguridad |
| 1.3.6 | Compra de mobiliario y equipamiento oficinas | 30 días | 29.03.2027 | 07.05.2027 | 1,715,120 | 15 | RRHH, Compras |

### 3.4.4. Fase 1.4 — Montaje

| ID | Tarea | Duración | Inicio | Fin | Costo (₽) | Predecesoras | Recursos |
|:--:|-------|:--------:|:------:|:---:|:---------:|:------------:|----------|
| 1.4.1 | Obras de cimentación y estructura | 100 días | 23.08.2027 | 07.01.2028 | 1,200,000 | 17 | Constructor ×3, Ingeniero estructural |
| 1.4.2 | Instalación de pavimentos y muelles | 40 días | 10.01.2028 | 03.03.2028 | 460,160 | 26 | Constructor ×3, Ingeniero civil |
| 1.4.3 | Montaje de instalaciones técnicas | 50 días | 10.01.2028 | 17.03.2028 | 325,200 | 26 | Instalador autorizado |
| 1.4.4 | Montaje de estanterías y zonas de almacenamiento | 30 días | 10.01.2028 | 18.02.2028 | 270,240 | 19;26 | Montador estanterías ×2 |
| 1.4.5 | Montaje de oficinas y sala de control | 30 días | 10.01.2028 | 18.02.2028 | 450,000 | 24;26 | Constructor ×3 |
| 1.4.6 | Montaje de zona de carga AGV | 20 días | 20.03.2028 | 14.04.2028 | 6,350,240 | 20;28 | Ingeniero logístico, Electricista ×2, Proveedor AGV |

### 3.4.5. Fase 1.5 — Pruebas

| ID | Tarea | Duración | Inicio | Fin | Costo (₽) | Predecesoras | Recursos |
|:--:|-------|:--------:|:------:|:---:|:---------:|:------------:|----------|
| 1.5.1 | Pruebas de instalaciones técnicas | 20 días | 20.03.2028 | 14.04.2028 | 140,000 | 28 | Ingeniero de instalaciones |
| 1.5.2 | Pruebas de estanterías y capacidad de carga | 10 días | 21.02.2028 | 03.03.2028 | 70,000 | 29 | Ingeniero estructural |
| 1.5.3 | Pruebas de WMS y comunicaciones | 20 días | 20.03.2028 | 14.04.2028 | 170,080 | 21;28 | Consultor WMS |
| 1.5.4 | Pruebas de AGV y zona de carga | 10 días | 17.04.2028 | 28.04.2028 | 90,000 | 31;35 | Proveedor AGV |
| 1.5.5 | Pruebas de seguridad y evacuación | 10 días | 21.02.2028 | 03.03.2028 | 60,000 | 16;30 | Coordinador seguridad |
| 1.5.6 | Puesta en marcha en vacío | 10 días | 01.05.2028 | 12.05.2028 | 110,000 | 33;35;36 | Formador, RRHH |

### 3.4.6. Fase 1.6 — Despliegue

| ID | Tarea | Duración | Inicio | Fin | Costo (₽) | Predecesoras | Recursos |
|:--:|-------|:--------:|:------:|:---:|:---------:|:------------:|----------|
| 1.6.1 | Formación de personal operativo | 20 días | 15.05.2028 | 09.06.2028 | 220,000 | 38 | Formador, RRHH |
| 1.6.2 | Carga inicial de mercancía | 10 días | 15.05.2028 | 26.05.2028 | 110,000 | 38 | RRHH, Formador |
| 1.6.3 | Puesta en producción | 5 días | 12.06.2028 | 16.06.2028 | 50,000 | 40;41 | Director de operaciones |
| 1.6.4 | Entrega y cierre del proyecto | 20 días | 19.06.2028 | 14.07.2028 | 180,000 | 42 | Project Manager |

## 3.5. Cronograma Gantt y hitos

| Hito | ID asociado | Fecha estimada | Descripción |
|------|-------------|----------------|-------------|
| M1 | 1.1.2 | 08.01.2027 | Terreno adquirido y disponible para obra |
| M2 | 1.2.8 | 20.08.2027 | Licencia de obras concedida |
| M3 | 1.4.1 | 07.01.2028 | Estructura de ambas naves terminada |
| M4 | 1.6.3 | 16.06.2028 | Puesta en producción: inicio de operaciones reales |
| M5 | 1.6.4 | 14.07.2028 | Proyecto entregado y cerrado administrativamente |

**Duración total del proyecto:** 445 días (02.11.2026 – 14.07.2028)  
**Costo base total:** 97,049,000 ₽

> **Véase Anexo G** — Diagrama de Gantt completo con todas las tareas y hitos M1-M5.

## 3.6. Recursos y presupuesto

### 3.6.1. Presupuesto por categoría

| Categoría | Costo base (₽) | % del total |
|-----------|---------------|-------------|
| Personal | 19,082,000 | 19.7% |
| Equipos y materiales | 77,967,000 | 80.3% |
| **Costo base total** | **97,049,000** | **100.0%** |

### 3.6.2. Precios: costo y venta

| Concepto | Importe (₽) |
|----------|-------------|
| Costo base del proyecto | 97,049,000 |
| Reserva de riesgos (30%) | 29,114,700 |
| **Precio de costo** | **126,163,700** |
| Margen comercial (25%) | 31,540,925 |
| **Precio de venta** | **157,704,625** |

> **Véase Anexo D** — Presupuesto detallado con flujo de caja por fases y reserva de riesgos por tipo.

### 3.6.3. Matriz RACI

| Actividad | PM | Arquitecto | Ingenieros | Compras | Desarrolladores | Constructor | RRHH | Cliente |
|-----------|----|------------|------------|---------|-----------------|-------------|------|---------|
| Definición de requisitos | A | R | C | I | C | I | I | R |
| Diseño arquitectónico | A | R | C | I | I | I | I | C |
| Adquisición de equipos | A | C | C | R | I | I | I | C |
| Desarrollo WMS | A | I | I | I | R | I | I | C |
| Montaje de naves | A | R | R | C | I | R | I | I |
| Pruebas de sistemas | A | C | R | I | R | I | I | C |
| Formación personal | A | I | I | I | C | I | R | C |
| Puesta en producción | R | C | C | I | C | C | I | R |
| Cierre del proyecto | R | I | I | I | I | I | I | A |

**Leyenda:** R = Responsable, A = Responsable de aprobación, C = Consultado, I = Informado

## 3.7. Gestión de riesgos

Se identificaron **28 riesgos** en 6 categorías:

| Categoría | Cantidad de riesgos | Riesgos Alto/Crítico |
|-----------|---------------------|---------------------|
| Técnico (telecom, automatización) | 8 (R-01 a R-08) | R-01, R-05 |
| Ciberseguridad | 4 (R-09 a R-12) | — |
| Plazo y presupuesto | 4 (R-13 a R-16) | R-13 |
| Financiero | 3 (R-17 a R-19) | — |
| Regulatorio (Cuba) | 3 (R-20 a R-22) | — |
| Proveedores y subcontratistas | 6 (R-23 a R-28) | — |

**Reserva de riesgos:** 29,114,700 ₽ (30 % del costo base)

### 3.7.1. Planes de mitigación principales

- **R-01 Interferencias RF:** Site survey RF, diseño de canales Wi-Fi 6E (6 GHz), cableado blindado S/FTP, filtros EMI, pruebas de convivencia.
- **R-05 Degradación V2X/V2I:** RSU ×5 con diversidad espacial, OBU dual radio, pruebas de canal, algoritmo de fallback, monitoreo PER < 1 %.
- **R-13 Retraso licencias:** Gestor administrativo dedicado, pre-tramitación, contrato con gestoría local, hito M-03 con holgura de 4 semanas.

> **Véase Anexo E** — Matriz de riesgos completa con los 28 riesgos, niveles y análisis cuantitativo.

## 3.8. Comunicación y seguimiento

**KPIs de seguimiento:** SPI (Schedule Performance Index) y CPI (Cost Performance Index) mediante Earned Value Management (EVM). Reuniones quincenales de avance, reportes periódicos, dashboard de KPIs para el director del proyecto.

**Gestión de cambios:** Proceso formal de solicitud, evaluación de impacto, aprobación por el comité de cambios y actualización de línea base del WBS y Gantt.

## 3.9. Análisis de variantes

Se definen tres variantes de implementación para el cliente del ED Park: básica, intermedia (recomendada) y completa.

### 3.9.1. Descripción de variantes

**Variante básica — Solo lo esencial:**
- Automatización baja (2 AGV, RFID básico), 8 de 17 tecnologías telecom, presupuesto 87,750,000 ₽, plazo 15 meses.

**Variante intermedia — Recomendada:**
- Automatización media (6 AGV/AMR, RFID completo, WMS, SCADA), 17 de 17 tecnologías telecom, presupuesto 117,000,000 ₽, plazo 18 meses.

**Variante completa — Con expansión futura:**
- Automatización alta (8 AGV/AMR, RFID completo, WMS avanzado, SCADA completo), 17 de 17 + redundancia mejorada + 5G público, presupuesto 146,250,000 ₽, plazo 21 meses.

### 3.9.2. Comparativa de costos y beneficios

| Aspecto | Básica | Intermedia (recomendada) | Completa |
|---------|--------|-------------------------|----------|
| Presupuesto total | 87,750,000 ₽ | 117,000,000 ₽ | 146,250,000 ₽ |
| Costo base | 67,500,000 ₽ | 90,000,000 ₽ | 112,500,000 ₽ |
| Reserva de riesgos (30%) | 20,250,000 ₽ | 27,000,000 ₽ | 33,750,000 ₽ |
| AGV/AMR | 2 | 6 | 8 |
| Tecnologías telecom | 8 de 17 | 17 de 17 | 17 de 17 + mejoras |
| Sensores IoT | 30 | 76 | 120 |
| Plazo | 15 meses | 18 meses | 21 meses |
| Automatización | Baja | Media | Alta |
| Ciberseguridad | SL 1 | SL 2 | SL 2 + mejoras |
| ROI estimado | 24 meses | 20 meses | 28 meses |
| Flexibilidad de expansión | Baja | Media | Alta |

### 3.9.3. Recomendación

**Variante recomendada: Intermedia**

Justificación:
- Cubre el 100 % de las 17 tecnologías de telecomunicaciones del Tema Nº 12.
- Equilibrio óptimo entre costo (117,000,000 ₽) y funcionalidad.
- Automatización media con 6 AGV/AMR es viable para 5,000 m² sin sobredimensionar.
- Ciberseguridad SL 2 completa conforme a ГОСТ Р МЭК 62443-3-3-2016.
- Plazo de 18 meses es realista y cumple con los requisitos académicos.
- ROI estimado de 20 meses es aceptable para un cliente industrial.
- Permite expansión futura hacia la variante completa sin rediseño de arquitectura base.

## 3.10. Checklist del capítulo

- [x] Pasaporte del proyecto (código, cliente, plazo, presupuesto)
- [x] Objetivo general y criterios de éxito (CS-01 a CS-12)
- [x] WBS/EDT (6 fases, 42 tareas, ruta crítica)
- [x] Cronograma Gantt (445 días, hitos M1-M5)
- [x] Recursos y presupuesto (costo base, precios, matriz RACI)
- [x] Gestión de riesgos (28 riesgos, planes de mitigación, reserva)
- [x] Comunicación y seguimiento (KPIs, EVM, gestión de cambios)
- [x] Análisis de variantes (básica, intermedia, completa con comparativa y recomendación)
- [x] Coherencia con Fase 4 (05_Fase_4_Gestion_Proyecto/05_01 a 05_07)

---

*Capítulo elaborado conforme a ГОСТ 7.32-2017 "Отчет о научно-исследовательской работе. Структура и правила оформления".*
