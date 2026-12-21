# Capítulo 2 — Diseño técnico del ED Park (Español)

## 2.1. Infraestructura de telecomunicaciones

El ED Park implementa las 17 tecnologías de telecomunicaciones del Tema Nº 12, organizadas en cuatro bloques funcionales:

### 2.1.1. Red cableada (Ethernet industrial)

| Tecnología | Estándar | Descripción |
|------------|----------|-------------|
| Ethernet backbone | IEEE 802.3 | Fibra OM4 10G + Cat6A S/FTP, anillo núcleo redundante SW-C1/SW-C2 |
| Industrial Ethernet | ГОСТ Р ИСО 15745-4-2010 | Jerarquía 3 niveles (núcleo/distribución/campo), 10 switches industriales |
| Canales redundantes | ГОСТ Р МЭК 61850-3 | RSTP (< 50 ms) + WAN dual (fibra + LTE) + SAI + dual radio AGV |

### 2.1.2. Red inalámbrica

| Tecnología | Estándar | Descripción |
|------------|----------|-------------|
| Wi-Fi industrial / Wi-Fi 6/6E | IEEE 802.11ax | 14 APs, controlador WLC, bandas 2.4/5/6 GHz, solapamiento 20 %, WPA3-Enterprise |
| Redes mesh | IEEE 802.11ax | 6 nodos mesh fijos + embarcados en AGV, cobertura exterior |
| Redes IoT dedicadas | ГОСТ IEC 62026-3-2015 | Zigbee, 30–40 sensores T°/HR, VLAN IoT dedicada |
| Puntos de acceso | IEEE 802.11ax | Planificación RF, 14 APs en planta, solapamiento 20 % |

### 2.1.3. Redes móviles y V2X/V2I

| Tecnología | Estándar | Descripción |
|------------|----------|-------------|
| Redes LTE privadas | ГОСТ Р МЭК 61850-3 | eNodeB, módems AGV, cobertura exterior |
| Private 5G | ГОСТ Р 70982-2023 | gNB ×4, core UPF+AMF, módems 5G para AGV |
| V2X/V2I | ГОСТ Р 70982-2023 | RSU ×5, OBU ×5–8, mensajes BSM/SPaT/ICA/MAP, latencia ICA < 5 ms |
| M2M | ГОСТ Р 70982-2023 | MQTT v5 + OPC-UA + Modbus TCP, arquitectura publisher/subscriber |

### 2.1.4. Servidores, gateways y sincronización

| Tecnología | Estándar | Descripción |
|------------|----------|-------------|
| Servidores de comunicación | ГОСТ Р МЭК 62443-3-3-2016 | SRV-01 WMS, SRV-02 AGV/SCADA, SRV-03 backup |
| Gateways y edge gateways | ГОСТ Р ИСО 15745-4-2010 | 4 gateways (Zigbee→MQTT, RFID→TCP, Modbus→OPC-UA), 4 edge gateways |
| PTP (sincronización temporal) | IEEE 1588-2019 | Jerarquía GM→BC→TC→OC, precisión < 1 µs |

## 2.2. Infraestructura física

| Elemento | Especificación |
|----------|----------------|
| Nave principal | 2,000 m², zonas A/B/C, área de picking 350 m² |
| Nave recepción/expedición | 1,100 m², 4 muelles hidráulicos (6,000 kg), cinta CT-01/02/03 |
| Patio de maniobras | 700 m², circulación antihoraria, radio de giro ≥ 13 m |
| Oficinas y sala de control | 250 m², NOC, servidores rack, videovigilancia, SAI |
| Zona de almacenamiento A | Convencional, portapalets selectivo |
| Zona de almacenamiento B | Temperatura controlada, estantería dinámica FIFO |
| Zona de almacenamiento C | Alta rotación, cantilever |

## 2.3. Software de gestión (diseño virtual)

| Módulo | Tecnología | Requisitos funcionales |
|--------|------------|------------------------|
| M-01 WMS | Spring Boot + PostgreSQL | 10 requisitos, integración MQTT/REST |
| M-02 Control AGV | ROS 2, Python | 10 requisitos, latencia < 50 ms, parada emergencia < 500 ms |
| M-03 V2X/V2I | Procesador mensajes | Mensajes BSM/SPaT/ICA/MAP, latencia ICA < 5 ms |
| M-04 SCADA | Ignition/WinCC, InfluxDB | 8 requisitos, OPC-UA, 2,000 tags |
| M-05 Integración | API Gateway, OAuth 2.0 | EDI, webhooks, portal cliente, ERP/TMS |
| M-06 UI | React 18, React Native | 5 perfiles, WebSocket, app móvil |

Metodología: Scrum, sprints de 2 semanas, 9 hitos, 15 meses de desarrollo, 74 persona-mes.

## 2.4. Equipos de hardware

| Categoría | Cantidad | Modelo de referencia | Costo total (₽) |
|-----------|----------|---------------------|-----------------|
| AGV/AMR | 6 | STILL RX 20-20 AGV equiv. | 21,000,000 |
| Carretillas elevadoras | 4 | Toyota 8FBMKT25, Crown RR 5700, Jungheinrich EJC 110 | 4,400,000 |
| Transpaletas eléctricas | 4 | Crown WP 3035, Toyota LWE160 | 1,260,000 |
| Cintas transportadoras | 3 | Recta 10 m, desvío 15 m, pesaje integrado | 1,650,000 |
| Lectores RFID | 6 pórticos + 6 terminales + 10 escáneres | Zebra FX9600, MC9300, Granit | 1,804,000 |
| Básculas digitales | 3 | Plataforma 3,000 kg ×2, mesa 30 kg ×1 | 218,000 |
| Sensores IoT | 76 | T°/HR ×30, presencia ×20, incendio ×20, puertas ×6 | 676,000 |
| Servidores físicos | 3 + SAI ×2 + rack | SRV-01 WMS, SRV-02 AGV/SCADA, SRV-03 backup | 2,475,000 |
| Climatización | 6 | Precisión zona B ×2, naves ×2, sala control ×1, oficinas ×1 | 1,320,000 |
| Impresoras etiquetas RFID+CB | 4 | Zebra ZT411 equiv. | 220,000 |
| Cámaras IP industriales | 12 | Interior ×8 + PTZ exterior ×4 | 484,000 |
| PLC y controladores | 4 | Muelles ×2, cintas ×1, climatización ×1 | 290,000 |
| Equipos telecom | Consolidado | APs ×14, switches ×10, gNB ×4, RSU ×5, edge GW ×4 | 14,770,000 |
| **Total hardware** | **~293 unidades** | | **~52,967,000** |

## 2.5. Ciberseguridad (SL 2)

Conforme a ГОСТ Р МЭК 62443-3-3-2016, se implementan 9 medidas de seguridad:

1. Segmentación de red OT/IT mediante VLAN y firewall Edge-GW-03.
2. Control de acceso basado en roles (RBAC) en WMS y UI.
3. Cifrado TLS 1.3 en todas las comunicaciones externas.
4. Autenticación ECDSA para mensajes V2X (BSM, ICA, SPaT, MAP).
5. WPA3-Enterprise con 802.1X y certificados X.509 en Wi-Fi.
6. Gestión de parches y actualizaciones OTA para sensores IoT.
7. Backup diario en SRV-03 con procedimiento de recuperación.
8. Auditoría de logs y eventos con timestamps PTP ±1 µs.
9. Escaneo de vulnerabilidades OWASP ZAP (objetivo: 0 vulnerabilidades críticas).

## 2.6. Checklist del capítulo

- [x] Infraestructura de telecomunicaciones (17 tecnologías, 4 bloques funcionales)
- [x] Infraestructura física (naves, muelles, patio, zonas, oficinas)
- [x] Software de gestión (6 módulos, metodología Scrum)
- [x] Equipos de hardware (13 categorías, ~293 unidades, ~52,967,000 ₽)
- [x] Ciberseguridad SL 2 (9 medidas, ГОСТ Р МЭК 62443-3-3-2016)
- [x] Coherencia con Fase 2 (03_Fase_2_Diseno_Tecnico/03_02 a 03_07)

---

*Capítulo elaborado conforme a ГОСТ 7.32-2017 "Отчет о научно-исследовательской работе. Структура и правила оформления".*
