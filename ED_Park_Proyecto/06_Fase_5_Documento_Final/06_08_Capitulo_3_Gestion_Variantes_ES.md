# Capítulo 3 — Gestión del Proyecto y Análisis de Variantes (Español)

## 3.1. Pasaporte del proyecto

| Campo | Valor |
|-------|-------|
| Nombre del proyecto | Implementación del Sistema Completo de Automatización y Telecomunicaciones del ED Park |
| Código del proyecto | ED-PARK-2025-001 |
| Tipo | Proyecto de infraestructura industrial — diseño virtual académico |
| Cliente | Operador del parque logístico ED Park, Matanzas, Cuba |
| Ejecutor | Empresa contratista de automatización e integración de sistemas |
| Plazo total | 18 meses |
| Presupuesto total (variante intermedia) | 117,000,000 ₽ |
| Versión del documento | 1.0 |
| Estado | Aprobado para ejecución |

## 3.2. Objetivo general y criterios de éxito

**Objetivo general:** Diseñar virtualmente e implementar (en simulación de proyecto) el sistema completo de infraestructura física, telecomunicaciones, software de gestión y equipamiento del parque logístico ED Park en Matanzas, Cuba, garantizando la automatización media de las operaciones logísticas, la cobertura total de las 17 tecnologías de telecomunicaciones del Tema Nº 12 y el cumplimiento de los estándares ГОСТ e IEEE aplicables, dentro de un plazo de 18 meses y un presupuesto de 117,000,000 ₽ (variante intermedia).

**12 criterios de éxito (CS-01 a CS-12):** Cada criterio tiene métrica y valor objetivo definido, cubriendo plazo, presupuesto, calidad, cobertura de tecnologías, ciberseguridad, capacitación y aceptación del cliente.

## 3.3. Estructura de desglose del trabajo (WBS/EDT)

El WBS se organiza en 6 fases y 42 tareas:

| Código | Fase | Duración | Entregable principal |
|--------|------|----------|---------------------|
| 1.1 | Análisis | ~3 meses | Informe normativo, estudio de viabilidad |
| 1.2 | Diseño | ~6 meses | Planos arquitectónicos, licencias |
| 1.3 | Desarrollo | ~7 meses | WMS, red instalada, equipos entregados |
| 1.4 | Montaje | ~9 meses | Estructuras, muelles, estanterías, zona AGV |
| 1.5 | Pruebas | ~3 meses | Sistemas probados, puesta en marcha |
| 1.6 | Despliegue | ~2 meses | Personal formado, producción iniciada, cierre |

**Duración total:** 42 semanas de trabajo efectivo (18 meses con margen de contingencia)

**Ruta crítica:** 1.1.1 → 1.1.4 → 1.2.1 → 1.2.8 → 1.4.1 → 1.4.3 → 1.4.4 → 1.5.1 → 1.5.6 → 1.6.1 → 1.6.4

## 3.4. Cronograma Gantt (18 meses)

| Hito | ID asociado | Fecha estimada | Descripción |
|------|-------------|----------------|-------------|
| M1 | 1.1.2 | 2027-01-09 | Terreno adquirido y disponible para obra |
| M2 | 1.2.8 | 2027-07-11 | Licencia de obras concedida |
| M3 | 1.4.1 | 2027-11-28 | Estructura de ambas naves terminada |
| M4 | 1.6.3 | 2028-03-26 | Puesta en producción |
| M5 | 1.6.4 | 2028-04-16 | Proyecto entregado y cerrado |

## 3.5. Recursos y presupuesto

### 3.5.1. Presupuesto por categoría

| Categoría | Costo base (₽) | % del total |
|-----------|---------------|-------------|
| Personal | 19,082,000 | 19.7% |
| Equipos y materiales | 77,967,000 | 80.3% |
| **Costo base total** | **97,049,000** | **100.0%** |
| Reserva de riesgos (30%) | 29,114,700 | 30.0% |
| **Precio total del proyecto** | **126,163,700** | **130.0%** |

### 3.5.2. Precios: costo y venta

| Concepto | Importe (₽) |
|----------|-------------|
| Costo base del proyecto | 97,049,000 |
| Reserva de riesgos (30%) | 29,114,700 |
| **Precio de costo** | **126,163,700** |
| Margen comercial (25%) | 31,540,925 |
| **Precio de venta** | **157,704,625** |

### 3.5.3. Matriz RACI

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

## 3.6. Gestión de riesgos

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

### 3.6.1. Planes de mitigación principales

- **R-01 Interferencias RF:** Site survey RF, diseño de canales Wi-Fi 6E (6 GHz), cableado blindado S/FTP, filtros EMI, pruebas de convivencia.
- **R-05 Degradación V2X/V2I:** RSU ×5 con diversidad espacial, OBU dual radio, pruebas de canal, algoritmo de fallback, monitoreo PER < 1 %.
- **R-13 Retraso licencias:** Gestor administrativo dedicado, pre-tramitación, contrato con gestoría local, hito M-03 con holgura de 4 semanas.

## 3.7. Comunicación y seguimiento

**KPIs de seguimiento:** SPI (Schedule Performance Index) y CPI (Cost Performance Index) mediante Earned Value Management (EVM). Reuniones quincenales de avance, reportes periódicos, dashboard de KPIs para el director del proyecto.

**Gestión de cambios:** Proceso formal de solicitud, evaluación de impacto, aprobación por el comité de cambios y actualización de línea base del WBS y Gantt.

## 3.8. Análisis de variantes

Se definen tres variantes de implementación para el cliente del ED Park: básica, intermedia (recomendada) y completa.

### 3.8.1. Descripción de variantes

**Variante básica — Solo lo esencial:**
- Automatización baja (2 AGV, RFID básico), 8 de 17 tecnologías telecom, presupuesto 87,750,000 ₽, plazo 15 meses.

**Variante intermedia — Recomendada:**
- Automatización media (6 AGV/AMR, RFID completo, WMS, SCADA), 17 de 17 tecnologías telecom, presupuesto 117,000,000 ₽, plazo 18 meses.

**Variante completa — Con expansión futura:**
- Automatización alta (8 AGV/AMR, RFID completo, WMS avanzado, SCADA completo), 17 de 17 + redundancia mejorada + 5G público, presupuesto 146,250,000 ₽, plazo 21 meses.

### 3.8.2. Comparativa de costos y beneficios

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

### 3.8.3. Recomendación

**Variante recomendada: Intermedia**

Justificación:
- Cubre el 100 % de las 17 tecnologías de telecomunicaciones del Tema Nº 12.
- Equilibrio óptimo entre costo (117,000,000 ₽) y funcionalidad.
- Automatización media con 6 AGV/AMR es viable para 5,000 m² sin sobredimensionar.
- Ciberseguridad SL 2 completa conforme a ГОСТ Р МЭК 62443-3-3-2016.
- Plazo de 18 meses es realista y cumple con los requisitos académicos.
- ROI estimado de 20 meses es aceptable para un cliente industrial.
- Permite expansión futura hacia la variante completa sin rediseño de arquitectura base.

## 3.9. Checklist del capítulo

- [x] Pasaporte del proyecto (código, cliente, plazo, presupuesto)
- [x] Objetivo general y criterios de éxito (CS-01 a CS-12)
- [x] WBS/EDT (6 fases, 42 tareas, ruta crítica)
- [x] Cronograma Gantt (18 meses, hitos M1-M5)
- [x] Recursos y presupuesto (costo base, precios, matriz RACI)
- [x] Gestión de riesgos (28 riesgos, planes de mitigación, reserva)
- [x] Comunicación y seguimiento (KPIs, EVM, gestión de cambios)
- [x] Análisis de variantes (básica, intermedia, completa con comparativa y recomendación)
- [x] Coherencia con Fase 4 (05_Fase_4_Gestion_Proyecto/05_01 a 05_07)

---

*Capítulo elaborado conforme a ГОСТ 7.32-2017 "Отчет о научно-исследовательской работе. Структура и правила оформления".*
