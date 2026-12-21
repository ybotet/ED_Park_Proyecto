# Anexos — Proyecto ED Park (Español)

---

## Anexo A — Diagramas y esquemas

### A-01. Topología de red del ED Park
**Fuente:** `03_Fase_2_Diseno_Tecnico/03_06_Esquemas_Diagramas.md` — Diagrama 1

Arquitectura jerárquica de tres niveles (núcleo, distribución, campo) con anillo de fibra OM4 10G redundante entre SW-C1 y SW-C2. Backbone conecta servidores (SRV-01/02/03), controlador Wi-Fi (WLC), Grandmaster PTP GPS, eNodeB LTE, Core 5G NPN y gateway de seguridad OT. WAN dual (fibra ISP 1 Gbps + LTE backup 100 Mbps) al firewall perimetral. Catorce APs Wi-Fi 6/6E, cuatro gNB 5G privado, cinco RSU V2X y cuatro edge gateways distribuidos entre las dos naves y el patio.

### A-02. Ubicación física de equipos en el plano
**Fuente:** `03_Fase_2_Diseno_Tecnico/03_06_Esquemas_Diagramas.md` — Diagrama 2

Plano esquemático de 5,000 m² organizado en 7 zonas: área verde (300 m²), oficinas + sala de control (250 m²), zona AGV (300 m²), nave principal (2,000 m² con zonas A/B/C y picking), nave recepción/expedición (1,100 m² con 4 muelles y cintas), patio de maniobras (700 m²) y muelles M-01 a M-04. Ubicación de switches, servidores, APs, gNB, RSU, edge gateways, cámaras IP y sensores.

### A-03. Segmentación VLAN y QoS
**Fuente:** `03_Fase_2_Diseno_Tecnico/03_06_Esquemas_Diagramas.md` — Diagrama 3

Ocho VLANs: VLAN 10 (AGV-CONTROL, DSCP EF, latencia < 5 ms), VLAN 20 (INDUSTRIAL-CTRL, DSCP AF41, latencia < 20 ms), VLAN 30 (WMS-SERVERS, DSCP AF31, disponibilidad 99.9 %), VLAN 40 (IOT-SENSORS, DSCP AF21), VLAN 50 (WIFI-OPERARIOS, DSCP AF11), VLAN 60 (CAMERAS-CCTV, DSCP CS0), VLAN 70 (ADMIN-OFICINAS, DSCP CS0), VLAN 99 (MGMT, DSCP CS6). Separación OT/IT mediante Edge-GW-03 con ACLs estrictas.

### A-04. Redundancia de canales de comunicación
**Fuente:** `03_Fase_2_Diseno_Tecnico/03_06_Esquemas_Diagramas.md` — Diagrama 4

Cuatro niveles de redundancia: (1) backbone en anillo RSTP con recuperación < 50 ms, (2) WAN dual fibra ISP + LTE backup con failover < 30 s, (3) AGV doble radio Wi-Fi 6E primario + 5G privado backup con handover < 100 ms, (4) alimentación ininterrumpida con SAI ×2 (3,000 VA, 15 min) + generador 20 kVA.

### A-05. Arquitectura V2X/V2I para AGV
**Fuente:** `03_Fase_2_Diseno_Tecnico/03_06_Esquemas_Diagramas.md` — Diagrama 5

Flujo de mensajes V2X en cuatro fases: (1) transmisión BSM a 10 Hz desde OBU de AGV a RSU, (2) detección de riesgo de colisión por servidor V2X con cálculo TTC, (3) generación de alertas ICA para maniobra de seguridad, (4) sincronización con muelles mediante SPaT (puerta ABIERTA/CERRADA) y MAP (ruta actualizada). Latencia ICA < 5 ms.

### A-06. Cobertura Wi-Fi 6/6E del ED Park
**Fuente:** `03_Fase_2_Diseno_Tecnico/03_06_Esquemas_Diagramas.md` — Diagrama 6

Catorce APs distribuidos: 6 en nave principal (2,000 m², disposición 2×3, radio ~25 m), 4 en nave recepción (1,100 m², disposición 2×2, radio ~22 m), 4 en exterior/patio (mástiles h=4 m, radio ~40 m). Solapamiento ≥ 20 % entre celdas adyacentes. Bandas: 2.4 GHz legacy, 5 GHz operarios, 6 GHz exclusiva AGV. Seguridad WPA3-Enterprise con 802.1X y certificados X.509.

### A-07. Jerarquía de sincronización PTP (IEEE 1588)
**Fuente:** `03_Fase_2_Diseno_Tecnico/03_06_Esquemas_Diagramas.md` — Diagrama 7

Nivel 0: Grandmaster GPS Meinberg LANTIME M300 (±50 ns). Nivel 1: Boundary Clocks en SW-C1/SW-C2 (±100 ns). Nivel 2: Transparent Clocks en switches de distribución y campo (±500 ns). Nivel 3: Ordinary Clocks en nodos finales (SRV-01/02, AGV ×6, PLC, RSU, cámaras IP ±1 µs). Algoritmo BMCA para elección de maestro ante fallo del GM.

### A-08. Arquitectura de software del ED Park
**Fuente:** `03_Fase_2_Diseno_Tecnico/03_06_Esquemas_Diagramas.md` — Diagrama 8

Seis módulos: M-01 WMS (Spring Boot, SRV-01), M-02 Control AGV (ROS 2/Python, SRV-02), M-03 V2X/V2I (SRV-02), M-04 SCADA (Ignition/WinCC, SRV-02), M-05 Integración (Kong API Gateway, SRV-01), M-06 UI (React 18 + React Native). Bus de integración: MQTT Broker v5, REST API Gateway, WebSocket. Capa de datos: PostgreSQL, InfluxDB, TimescaleDB, backup SRV-03.

### A-09. Flujo de datos del proceso operativo
**Fuente:** `03_Fase_2_Diseno_Tecnico/03_06_Esquemas_Diagramas.md` — Diagrama 9

Flujo: recepción (camión → muelle → verificación RFID/pesaje → WMS) → almacenamiento (staging → AGV → ubicación A/B/C) → picking (orden cliente → ruta WMS → AGV → operario → embalaje) → expedición (consolidación → staging salida → muelle → carga → notificación ERP). SCADA y PTP monitorean transversalmente con timestamps ±1 µs.

### A-10. Integración de sistemas
**Fuente:** `03_Fase_2_Diseno_Tecnico/03_06_Esquemas_Diagramas.md` — Diagrama 10

Tres zonas: OT (VLAN 10/20/40, naranja), IT (VLAN 30/50, verde), exterior (azul). Protocolos: MQTT v5 (asíncrono, QoS 1), OPC-UA (síncrono), REST/JSON (TLS 1.3), EDI X12/EDIFACT, Webhooks HTTPS. Firewall OT/IT (Edge-GW-03) con ACLs estrictas. M-05 gestiona integración externa con ERP, TMS, portal cliente y notificaciones.

---

## Anexo B — Tablas de equipos

### B-01. AGV / AMR — Vehículos automatizados de guiado autónomo
**Fuente:** `03_Fase_2_Diseno_Tecnico/03_05_Equipos_Hardware.md`

| ID | Modelo de referencia | Cantidad | Función | Zona de operación | Costo unitario (₽) | Costo total (₽) |
|----|---------------------|:--------:|---------|------------------|:-----------------:|:---------------:|
| AGV-01 a AGV-06 | STILL RX 20-20 AGV (o equiv.) | 6 | Transporte de pallets entre zonas | Nave principal + nave recepción + zona AGV | 3,500,000 | 21,000,000 |

**Especificaciones:** Capacidad 1,000 kg; velocidad 6 km/h (cargado) / 8 km/h (vacío); autonomía 8 h; guiado cinta magnética + LiDAR; comunicación Wi-Fi 6E + 5G privado + OBU V2X; parada emergencia < 500 ms.

### B-02. Carretillas elevadoras
| # | Tipo | Modelo de referencia | Cantidad | Capacidad | Función | Costo unitario (₽) | Costo total (₽) |
|---|------|---------------------|:--------:|:---------:|---------|:-----------------:|:---------------:|
| CE-01/02 | Carretilla contrapeso eléctrica | Toyota 8FBMKT25 (o equiv.) | 2 | 2,500 kg | Carga/descarga en muelles, reposición zona A | 1,200,000 | 2,400,000 |
| CE-03 | Carretilla retráctil eléctrica | Crown RR 5700 (o equiv.) | 1 | 1,600 kg | Almacenamiento en altura, zona B | 1,400,000 | 1,400,000 |
| CE-04 | Apilador eléctrico | Jungheinrich EJC 110 (o equiv.) | 1 | 1,000 kg | Manipulación pasillos estrechos zona C | 600,000 | 600,000 |
| **Subtotal** | | | **4** | | | | **4,400,000** |

### B-03. Transpaletas eléctricas
| # | Tipo | Modelo de referencia | Cantidad | Capacidad | Función | Costo unitario (₽) | Costo total (₽) |
|---|------|---------------------|:--------:|:---------:|---------|:-----------------:|:---------------:|
| TP-01/02 | Transpaleta eléctrica acompañante | Crown WP 3035 (o equiv.) | 2 | 3,000 kg | Muelles: descarga a zona staging | 280,000 | 560,000 |
| TP-03/04 | Transpaleta eléctrica montada | Toyota LWE160 (o equiv.) | 2 | 1,600 kg | Nave recepción: consolidación y staging salida | 350,000 | 700,000 |
| **Subtotal** | | | **4** | | | | **1,260,000** |

### B-04. Cintas transportadoras, RFID, básculas y otros equipos
| Categoría | Ítem | Cantidad | Costo unitario (₽) | Costo total (₽) |
|-----------|------|----------|-------------------|-----------------|
| Equipos | Cintas transportadoras | 3 | 550,000 | 1,650,000 |
| Equipos | Lectores RFID pórtico fijos | 6 | 150,000 | 900,000 |
| Equipos | Terminales RFID portátiles | 6 | 80,000 | 480,000 |
| Equipos | Escáneres código de barras | 10 | 42,400 | 424,000 |
| Equipos | Básculas plataforma 3,000 kg | 2 | 90,000 | 180,000 |
| Equipos | Básculas de mesa 30 kg | 1 | 38,000 | 38,000 |
| Equipos | Sensores IoT T°/HR | 30 | 4,000 | 120,000 |
| Equipos | Sensores IoT presencia | 20 | 5,000 | 100,000 |
| Equipos | Sensores IoT incendio | 20 | 6,000 | 120,000 |
| Equipos | Sensores IoT puertas | 6 | 7,000 | 42,000 |
| Equipos | Impresoras etiquetas RFID+CB | 4 | 55,000 | 220,000 |
| Equipos | Cámaras IP interiores | 8 | 30,000 | 240,000 |
| Equipos | Cámaras IP PTZ exteriores | 4 | 61,000 | 244,000 |
| Equipos | PLC muelles | 2 | 80,000 | 160,000 |
| Equipos | PLC cintas | 1 | 80,000 | 80,000 |
| Equipos | PLC climatización | 1 | 70,000 | 70,000 |
| Climatización | Unidades precisión zona B | 2 | 250,000 | 500,000 |
| Climatización | Unidades naves | 2 | 200,000 | 400,000 |
| Climatización | Unidad sala control | 1 | 180,000 | 180,000 |
| Climatización | Unidad oficinas | 1 | 160,000 | 160,000 |

### B-05. Servidores y equipos de red
| Ítem | Cantidad | Costo unitario (₽) | Costo total (₽) |
|------|----------|-------------------|-----------------|
| SRV-01 WMS | 1 | 850,000 | 850,000 |
| SRV-02 AGV/SCADA | 1 | 850,000 | 850,000 |
| SRV-03 backup | 1 | 775,000 | 775,000 |
| SAI / UPS industrial | 2 | 200,000 | 400,000 |
| Switches industriales (núcleo 10G ×2, dist. 1G ×4, campo ×4) | 10 | — | Consolidado en telecom |
| APs Wi-Fi 6/6E | 14 | — | Consolidado en telecom |
| gNB 5G privado | 4 | — | Consolidado en telecom |
| RSU V2X | 5 | — | Consolidado en telecom |
| Edge gateways | 4 | — | Consolidado en telecom |

**Subtotal equipos y materiales: 52,967,000 ₽**

---

## Anexo C — Tablas de trazabilidad GOST

### C-01. Base normativa — 12 estándares aplicables
**Fuente:** `03_Fase_2_Diseno_Tecnico/03_07_Trazabilidad_GOST.md`

| Código | Norma / Estándar | Título abreviado | Año | Organismo |
|:------:|-----------------|-----------------|:---:|-----------|
| N-01 | ГОСТ Р ИСО 15745-4-2010 | Sistemas de automatización. Perfiles. Parte 4: Ethernet industrial | 2010 | Росстандарт / ISO |
| N-02 | ГОСТ Р МЭК 61850-3 | Comunicaciones industriales. Requisitos generales de red | 2010+ | Росстандарт / IEC |
| N-03 | ГОСТ Р 70982-2023 | V2X/V2I — Interacción vehículos e infraestructura | 2023 | Росстандарт |
| N-04 | ГОСТ Р МЭК 62443-3-3-2016 | Ciberseguridad industrial. Requisitos de sistema SL 1–4 | 2016 | Росстандарт / IEC |
| N-05 | ГОСТ IEC 62026-3-2015 | Redes de dispositivos industriales (DeviceNet / buses de campo) | 2015 | Росстандарт / IEC |
| N-06 | ГОСТ Р МЭК 61131-1 | Controladores programables. Parte 1: Principios generales | 2011 | Росстандарт / IEC |
| N-07 | ГОСТ Р МЭК 60870-5-104 | Telecontrol. Protocolo de transmisión de datos | 2013+ | Росстандарт / IEC |
| N-08 | IEEE 802.11ax | Wi-Fi 6/6E — High Efficiency WLAN | 2019 | IEEE |
| N-09 | IEEE 802.3 | Ethernet estándar | vigente | IEEE |
| N-10 | IEEE 1588-2019 (PTP v2.1) | Protocolo de sincronización de tiempo de precisión | 2019 | IEEE |
| N-11 | ГОСТ 7.32-2017 | Informe de investigación. Estructura y formato | 2017 | Росстандарт |
| N-12 | ГОСТ 7.1-2003 | Bibliografía. Descripción bibliográfica | 2003 | Росстандарт |

### C-02. Trazabilidad equipo → GOST (resumen consolidado)

**Telecomunicaciones (T-01 a T-38):** 38 vínculos entre equipos de red y normas aplicables, cubriendo Wi-Fi industrial, LTE/5G privado, Ethernet backbone, Industrial Ethernet, red mesh, IoT Zigbee, puntos de acceso, switches industriales, canales redundantes, servidores de comunicación, gateways, edge gateways, PTP, M2M y V2X/V2I.

**Hardware (H-01 a H-40):** 40 vínculos entre equipos físicos y normas, cubriendo AGV/AMR, carretillas, transpaletas, cintas transportadoras, lectores RFID, terminales portátiles, escáneres, básculas, sensores IoT, servidores, SAI, climatización, impresoras, cámaras IP, PLC de muelles/cintas/climatización.

**Software (S-01 a S-16):** 16 vínculos entre módulos de software y normas, cubriendo M-01 WMS, M-02 Control AGV, M-03 V2X/V2I, M-04 SCADA, M-05 Integración, M-06 UI, y documentación/bibliografía.

### C-03. Resumen por GOST — Número de elementos cubiertos

| Código | Norma | Elementos cubiertos | Categorías |
|:------:|-------|:-------------------:|------------|
| N-01 | ГОСТ Р ИСО 15745-4-2010 | 15 elementos | Automatización industrial, Ethernet industrial, integración de sistemas |
| N-02 | ГОСТ Р МЭК 61850-3 | 8 elementos | Disponibilidad de red, entornos industriales duros, alimentación continua |
| N-03 | ГОСТ Р 70982-2023 | 9 elementos | V2X/V2I, AGV, comunicaciones vehículo-infraestructura |
| N-04 | ГОСТ Р МЭК 62443-3-3-2016 | 23 elementos | Ciberseguridad en toda la cadena IT/OT |
| N-05 | ГОСТ IEC 62026-3-2015 | 8 elementos | Dispositivos de campo IoT, RFID, sensores, buses industriales |
| N-06 | ГОСТ Р МЭК 61131-1 | 13 elementos | PLC en AGV, carretillas, cintas, muelles, climatización, sensores |
| N-07 | ГОСТ Р МЭК 60870-5-104 | 3 elementos | Telecontrol remoto de PLC, SCADA, supervisión remota de muelles |
| N-08 | IEEE 802.11ax | 7 elementos | Wi-Fi 6/6E en APs, AGV, terminales, mesh, OBU V2X |
| N-09 | IEEE 802.3 | — | Backbone Ethernet, switches, servidores |
| N-10 | IEEE 1588-2019 | — | Sincronización PTP GM→BC→TC→OC |
| N-11 | ГОСТ 7.32-2017 | — | Estructura del documento final |
| N-12 | ГОСТ 7.1-2003 | — | Formato de bibliografía |

**Total: 95 vínculos de trazabilidad** (38 telecom + 40 hardware + 16 software + 1 documentación)

---

## Anexo D — Presupuesto detallado

### D-01. Costo base por categoría
**Fuente:** `05_Fase_4_Gestion_Proyecto/05_04_Recursos_Presupuesto.md`

| Categoría | Costo base (₽) | % del total |
|-----------|---------------|-------------|
| Personal (trabajadores, por fases reales) | 19,082,000 | 19.7% |
| Equipos y materiales | 77,967,000 | 80.3% |
| **Costo base total** | **97,049,000** | **100.0%** |
| Reserva de riesgos (30%) | 29,114,700 | 30.0% |
| **Precio total del proyecto** | **126,163,700** | **130.0%** |

### D-02. Precios: costo y venta

| Concepto | Importe (₽) |
|----------|-------------|
| Costo base del proyecto | 97,049,000 |
| Reserva de riesgos (30%) | 29,114,700 |
| **Precio de costo** | **126,163,700** |
| Margen comercial (25%) | 31,540,925 |
| **Precio de venta** | **157,704,625** |

### D-03. Flujo de caja estimado por fases

| Fase | Mes | Costo acumulado (₽) | % del presupuesto |
|------|-----|---------------------|-------------------|
| 1.1 Análisis | 1–3 | 1,000,000 | 1.0% |
| 1.2 Diseño | 4–9 | 16,372,800 | 16.9% |
| 1.3 Desarrollo | 5–11 | 60,748,200 | 62.6% |
| 1.4 Montaje | 10–16 | 9,055,840 | 9.3% |
| 1.5 Pruebas | 14–17 | 640,080 | 0.7% |
| 1.6 Despliegue | 17–18 | 560,000 | 0.6% |
| **TOTAL VARIANTE INTERMEDIA** | **18 meses** | **97,049,000** | **100.0%** |

### D-04. Reserva de riesgos por tipo

| Tipo de riesgo | Reserva asignada (₽) |
|----------------|---------------------|
| Riesgos técnicos (interferencias, latencia) | 6,000,000 |
| Riesgos de ciberseguridad (V2X, IoT, red) | 5,000,000 |
| Riesgos de plazo y presupuesto | 5,500,000 |
| Riesgos financieros (tipo de cambio, inflación) | 4,000,000 |
| Riesgos regulatorios en Cuba | 3,500,000 |
| Riesgos de proveedores | 5,114,700 |
| **Reserva total de riesgos** | **29,114,700** |

---

## Anexo E — Matriz de riesgos

**Fuente:** `05_Fase_4_Gestion_Proyecto/05_05_Riesgos.md`

### E-01. Registro de riesgos (28 riesgos en 6 categorías)

| ID | Riesgo | Categoría | Prob. | Impacto | Nivel |
|:--:|--------|-----------|:-----:|:-------:|:-----:|
| R-01 | Interferencias RF en entorno industrial | Técnico | 4 | 4 | 16 — Alto |
| R-02 | Latencia de red superior a especificación | Técnico | 3 | 4 | 12 — Medio |
| R-03 | Cobertura Wi-Fi insuficiente en zonas críticas | Técnico | 3 | 3 | 9 — Medio |
| R-04 | Fallo de sincronización PTP (IEEE 1588) | Técnico | 2 | 4 | 8 — Medio |
| R-05 | Degradación de enlaces V2X/V2I | Técnico | 3 | 5 | 15 — Alto |
| R-06 | Fallo de redundancia de comunicaciones | Técnico | 2 | 5 | 10 — Medio |
| R-07 | Incompatibilidad de protocolos industriales | Técnico | 3 | 3 | 9 — Medio |
| R-08 | Capacidad insuficiente de edge computing | Técnico | 2 | 3 | 6 — Bajo |
| R-09 | Compromiso de red V2X/V2I | Ciberseguridad | 2 | 5 | 10 — Medio |
| R-10 | Explotación de dispositivos IoT (Zigbee/MQTT) | Ciberseguridad | 3 | 4 | 12 — Medio |
| R-11 | Acceso no autorizado a red OT/IT | Ciberseguridad | 2 | 5 | 10 — Medio |
| R-12 | Fuga de datos operacionales y de clientes | Ciberseguridad | 2 | 3 | 6 — Bajo |
| R-13 | Retraso en tramitación de licencias (Cuba) | Plazo/Presupuesto | 4 | 4 | 16 — Alto |
| R-14 | Retraso en entrega de equipos importados | Plazo/Presupuesto | 3 | 4 | 12 — Medio |
| R-15 | Sobrecoste en obra civil no prevista | Presupuesto | 3 | 3 | 9 — Medio |
| R-16 | Desviación en desarrollo software (WMS/SCADA/AGV) | Plazo/Presupuesto | 3 | 3 | 9 — Medio |
| R-17 | Volatilidad tipo de cambio ₽/USD / ₽/EUR | Financiero | 3 | 4 | 12 — Medio |
| R-18 | Inflación en materiales y mano de obra (Cuba) | Financiero | 3 | 3 | 9 — Medio |
| R-19 | Impago o retraso de pagos del cliente | Financiero | 2 | 4 | 8 — Medio |
| R-20 | Nuevas restricciones de importación equipos telecom | Regulatorio | 2 | 5 | 10 — Medio |
| R-21 | Requisitos de ciberseguridad obligatorios (Cuba) | Regulatorio | 2 | 4 | 8 — Medio |
| R-22 | Normativa laboral y de seguridad industrial | Regulatorio | 2 | 3 | 6 — Bajo |
| R-23 | Quiebra o incumplimiento proveedor AGV | Proveedor | 2 | 5 | 10 — Medio |
| R-24 | Calidad deficiente en subcontrata civil | Proveedor | 3 | 3 | 9 — Medio |
| R-25 | Falta de personal cualificado local (Matanzas) | Proveedor/Recursos | 3 | 3 | 9 — Medio |
| R-26 | Disputa contractual con subcontratista eléctrico/HVAC | Proveedor | 2 | 3 | 6 — Bajo |
| R-27 | Obsolescencia de componentes durante el proyecto | Proveedor | 2 | 3 | 6 — Bajo |
| R-28 | Dependencia de proveedor único para SAI/UPS industriales | Proveedor | 2 | 4 | 8 — Medio |

### E-02. Niveles de riesgo

| Nivel | Rango | Acción |
|-------|:-----:|--------|
| Bajo | 1–6 | Aceptar, monitorizar pasivamente |
| Medio | 7–12 | Mitigar, plan de acción asignado |
| Alto | 13–19 | Mitigar prioritario, escalar a dirección |
| Crítico | 20–25 | Evitar o transferir, plan de contingencia obligatorio |

### E-03. Análisis cuantitativo de riesgos críticos

| ID | Riesgo | Coste esperado (₽) | Días esperados | Reserva asignada (₽) |
|:--:|--------|:------------------:|:--------------:|:--------------------:|
| R-01 | Interferencias RF | 9,000,000 | 27 | 7,000,000 |
| R-05 | Degradación V2X/V2I | 15,000,000 | 36 | 5,000,000* |
| R-13 | Retraso licencias | 9,600,000 | 48 | 6,000,000 |
| **Total Alto/Crítico** | | **33,600,000** | — | **18,000,000** |

*\*R-05 comparte reserva con ciberseguridad (R-09–R-11).*

---

## Anexo F — WBS completa

**Fuente:** `05_Fase_4_Gestion_Proyecto/05_02_WBS_EDT.md`

### F-01. Estructura de desglose del trabajo (niveles 1 y 2)

| Código | Nombre | Descripción |
|--------|--------|-------------|
| 1.0 | Proyecto ED Park | Implementación del Sistema Completo de Automatización y Telecomunicaciones del Centro Logístico ED Park (Matanzas, Cuba) |
| 1.1 | Análisis | Definición de requisitos, estudio de normativa, selección de suelo y viabilidad |
| 1.2 | Diseño | Arquitectura, ingeniería, planos de planta, instalaciones y especificaciones técnicas |
| 1.3 | Desarrollo | Adquisición de equipamiento, desarrollo de software WMS, configuración de sistemas |
| 1.4 | Montaje | Construcción de naves, instalación de estanterías, muelles y equipos |
| 1.5 | Pruebas | Puesta en marcha, pruebas de sistemas, pruebas de carga y comisiones |
| 1.6 | Despliegue | Puesta en producción, formación de personal, entrega y cierre del proyecto |

### F-02. Paquetes de trabajo y tareas (niveles 3 y 4)

**Fase 1.1 — Análisis:**
- 1.1.1 Estudio de normativa aplicable (2 semanas)
- 1.1.2 Selección y adquisición de suelo (4 semanas)
- 1.1.3 Estudio de viabilidad técnica y económica (3 semanas)
- 1.1.4 Definición de requisitos funcionales (2 semanas)
- 1.1.5 Estudio de impacto ambiental (3 semanas)

**Fase 1.2 — Diseño:**
- 1.2.1 Diseño arquitectónico de naves (4 semanas)
- 1.2.2 Diseño estructural (3 semanas)
- 1.2.3 Diseño de instalaciones (eléctrica, HVAC, contraincendios) (3 semanas)
- 1.2.4 Diseño de muelles y patio de maniobras (2 semanas)
- 1.2.5 Diseño de estanterías y almacenamiento (2 semanas)
- 1.2.6 Diseño de oficinas y sala de control (2 semanas)
- 1.2.7 Memoria de seguridad y salud (2 semanas)
- 1.2.8 Tramitación de licencias y permisos (6 semanas)

**Fase 1.3 — Desarrollo:**
- 1.3.1 Adquisición de estanterías y equipos (4 semanas)
- 1.3.2 Adquisición de carretillas y AGV (5 semanas)
- 1.3.3 Desarrollo e implementación de WMS (6 semanas)
- 1.3.4 Instalación de red y comunicaciones (3 semanas)
- 1.3.5 Instalación de videovigilancia y control de accesos (3 semanas)
- 1.3.6 Compra de mobiliario y equipamiento oficinas (3 semanas)

**Fase 1.4 — Montaje:**
- 1.4.1 Obras de cimentación y estructura (8 semanas)
- 1.4.2 Instalación de pavimentos y muelles (4 semanas)
- 1.4.3 Montaje de instalaciones técnicas (5 semanas)
- 1.4.4 Montaje de estanterías y zonas de almacenamiento (3 semanas)
- 1.4.5 Montaje de oficinas y sala de control (3 semanas)
- 1.4.6 Montaje de zona de carga AGV (2 semanas)

**Fase 1.5 — Pruebas:**
- 1.5.1 Pruebas de instalaciones técnicas (2 semanas)
- 1.5.2 Pruebas de estanterías y capacidad de carga (1 semana)
- 1.5.3 Pruebas de WMS y comunicaciones (2 semanas)
- 1.5.4 Pruebas de AGV y zona de carga (1 semana)
- 1.5.5 Pruebas de seguridad y evacuación (1 semana)
- 1.5.6 Puesta en marcha en vacío (1 semana)

**Fase 1.6 — Despliegue:**
- 1.6.1 Formación de personal operativo (2 semanas)
- 1.6.2 Carga inicial de mercancía (1 semana)
- 1.6.3 Puesta en producción (1 semana)
- 1.6.4 Entrega y cierre del proyecto (2 semanas)

**Duración total: 42 semanas de trabajo efectivo (18 meses con margen de contingencia)**

---

## Anexo G — Gantt completo

**Fuente:** `05_Fase_4_Gestion_Proyecto/05_03_Gantt.md`

### G-01. Fases del proyecto (18 meses)

| Fase | Código | Duración | Periodo estimado | Objetivo |
|------|--------|----------|------------------|----------|
| Análisis | 1.1 | ~3 meses | Nov 2026 – Ene 2027 | Requisitos, normativa, suelo y viabilidad |
| Diseño | 1.2 | ~6 meses | Ene 2027 – Jul 2027 | Arquitectura, ingeniería, licencias |
| Desarrollo | 1.3 | ~7 meses | Mar 2027 – Sep 2027 | Adquisiciones, WMS, sistemas |
| Montaje | 1.4 | ~9 meses | Jul 2027 – Feb 2028 | Construcción e instalación de naves |
| Pruebas | 1.5 | ~3 meses | Ene 2028 – Mar 2028 | Validación técnica y operativa |
| Despliegue | 1.6 | ~2 meses | Feb 2028 – Abr 2028 | Formación, producción y cierre |

### G-02. Lista de tareas con detalle

| ID | Nombre | Duración | Inicio | Fin | Predecesoras | Hito |
|:--:|--------|:--------:|:------:|:---:|:------------:|:----:|
| 1.1.1 | Estudio de normativa aplicable | 4 semanas | 2026-11-02 | 2026-11-30 | — | — |
| 1.1.2 | Selección y adquisición de suelo | 10 semanas | 2026-11-02 | 2027-01-09 | — | M1: Terreno adquirido |
| 1.1.3 | Estudio de viabilidad técnica y económica | 6 semanas | 2026-12-02 | 2027-01-13 | 1.1.1 | — |
| 1.1.4 | Definición de requisitos funcionales | 4 semanas | 2026-12-02 | 2026-12-30 | 1.1.1 | — |
| 1.1.5 | Estudio de impacto ambiental | 8 semanas | 2026-12-02 | 2027-01-27 | 1.1.1 | — |
| 1.2.1 | Diseño arquitectónico de naves | 6 semanas | 2027-01-04 | 2027-02-14 | 1.1.4, 1.1.5 | — |
| 1.2.2 | Diseño estructural | 5 semanas | 2027-02-15 | 2027-03-22 | 1.2.1 | — |
| 1.2.3 | Diseño de instalaciones | 5 semanas | 2027-02-15 | 2027-03-22 | 1.2.1 | — |
| 1.2.4 | Diseño de muelles y patio | 3 semanas | 2027-02-15 | 2027-03-08 | 1.2.1 | — |
| 1.2.5 | Diseño de estanterías y almacenamiento | 3 semanas | 2027-02-15 | 2027-03-08 | 1.2.1 | — |
| 1.2.6 | Diseño de oficinas y sala de control | 3 semanas | 2027-02-15 | 2027-03-08 | 1.2.1 | — |
| 1.2.7 | Memoria de seguridad y salud | 3 semanas | 2027-03-22 | 2027-04-12 | 1.2.2, 1.2.3 | — |
| 1.2.8 | Tramitación de licencias y permisos | 16 semanas | 2027-03-22 | 2027-07-11 | 1.2.1, 1.2.7 | M2: Licencia concedida |
| 1.3.1 | Adquisición de estanterías y equipos | 8 semanas | 2027-03-22 | 2027-05-17 | 1.2.5 | — |
| 1.3.2 | Adquisición de carretillas y AGV | 10 semanas | 2027-03-22 | 2027-05-31 | 1.2.5 | — |
| 1.3.3 | Desarrollo e implementación de WMS | 12 semanas | 2027-04-12 | 2027-07-04 | 1.1.4 | — |
| 1.3.4 | Instalación de red y comunicaciones | 6 semanas | 2027-07-05 | 2027-08-16 | 1.2.3 | — |
| 1.3.5 | Instalación de videovigilancia y accesos | 6 semanas | 2027-07-05 | 2027-08-16 | 1.2.3 | — |
| 1.3.6 | Compra de mobiliario y equipamiento oficinas | 6 semanas | 2027-07-05 | 2027-08-16 | 1.2.6 | — |
| 1.4.1 | Obras de cimentación y estructura | 20 semanas | 2027-07-11 | 2027-11-28 | 1.2.8 | M3: Estructura terminada |
| 1.4.2 | Instalación de pavimentos y muelles | 8 semanas | 2027-11-01 | 2027-12-26 | 1.4.1 | — |
| 1.4.3 | Montaje de instalaciones técnicas | 10 semanas | 2027-11-01 | 2028-01-09 | 1.4.1 | — |
| 1.4.4 | Montaje de estanterías y zonas de almacenamiento | 6 semanas | 2027-11-29 | 2028-01-09 | 1.4.1, 1.3.1 | — |
| 1.4.5 | Montaje de oficinas y sala de control | 6 semanas | 2027-11-29 | 2028-01-09 | 1.4.1, 1.3.6 | — |
| 1.4.6 | Montaje de zona de carga AGV | 4 semanas | 2028-01-10 | 2028-02-06 | 1.4.3, 1.3.2 | — |
| 1.5.1 | Pruebas de instalaciones técnicas | 4 semanas | 2028-01-10 | 2028-02-06 | 1.4.3 | — |
| 1.5.2 | Pruebas de estanterías y capacidad de carga | 2 semanas | 2028-01-10 | 2028-01-23 | 1.4.4 | — |
| 1.5.3 | Pruebas de WMS y comunicaciones | 4 semanas | 2028-01-10 | 2028-02-06 | 1.4.3, 1.3.3 | — |
| 1.5.4 | Pruebas de AGV y zona de carga | 2 semanas | 2028-02-07 | 2028-02-20 | 1.4.6, 1.5.3 | — |
| 1.5.5 | Pruebas de seguridad y evacuación | 2 semanas | 2028-02-07 | 2028-02-20 | 1.4.5, 1.2.7 | — |
| 1.5.6 | Puesta en marcha en vacío | 2 semanas | 2028-02-21 | 2028-03-06 | 1.5.1, 1.5.3, 1.5.4 | — |
| 1.6.1 | Formación de personal operativo | 4 semanas | 2028-02-21 | 2028-03-19 | 1.5.6 | — |
| 1.6.2 | Carga inicial de mercancía | 2 semanas | 2028-03-06 | 2028-03-19 | 1.5.6 | — |
| 1.6.3 | Puesta en producción | 1 semana | 2028-03-20 | 2028-03-26 | 1.6.1, 1.6.2 | M4: Producción iniciada |
| 1.6.4 | Entrega y cierre del proyecto | 4 semanas | 2028-03-20 | 2028-04-16 | 1.6.3 | M5: Proyecto cerrado |

### G-03. Hitos principales

| Hito | ID asociado | Fecha estimada | Descripción |
|------|-------------|----------------|-------------|
| M1 | 1.1.2 | 2027-01-09 | Terreno adquirido y disponible para obra |
| M2 | 1.2.8 | 2027-07-11 | Licencia de obras concedida por el ayuntamiento |
| M3 | 1.4.1 | 2027-11-28 | Estructura de ambas naves terminada |
| M4 | 1.6.3 | 2028-03-26 | Puesta en producción: inicio de operaciones reales |
| M5 | 1.6.4 | 2028-04-16 | Proyecto entregado y cerrado administrativamente |

### G-04. Ruta crítica

```
1.1.1 Estudio normativa → 1.1.4 Requisitos funcionales →
1.2.1 Diseño arquitectónico → 1.2.8 Licencias y permisos →
1.4.1 Cimentación y estructura → 1.4.3 Instalaciones técnicas →
1.4.4 Montaje estanterías → 1.5.1 Pruebas instalaciones →
1.5.6 Puesta en marcha en vacío → 1.6.1 Formación personal →
1.6.4 Entrega y cierre
```

**Duración de la ruta crítica:** aproximadamente 17 meses.  
**Margen de contingencia:** ~1 mes dentro de los 18 meses planificados.

---

## Checklist de la sección 06_05 — Anexos

- [x] Anexo A: Diagramas y esquemas (10 diagramas D-01 a D-10)
- [x] Anexo B: Tablas de equipos (AGV, carretillas, transpaletas, cintas, RFID, básculas, sensores, servidores, red)
- [x] Anexo C: Tablas de trazabilidad GOST (12 estándares, 95 vínculos, resumen por norma)
- [x] Anexo D: Presupuesto detallado (costo base, precios costo/venta, flujo de caja, reserva de riesgos)
- [x] Anexo E: Matriz de riesgos (28 riesgos, 6 categorías, análisis cuantitativo, planes de mitigación)
- [x] Anexo F: WBS completa (6 fases, 42 tareas, entregables, dependencias)
- [x] Anexo G: Gantt completo (18 meses, lista de tareas, hitos M1-M5, ruta crítica)
- [x] Checklist de la sección

---

*Anexos elaborados conforme a ГОСТ 7.32-2017 "Отчет о научно-исследовательской работе. Структура и правила оформления".*
