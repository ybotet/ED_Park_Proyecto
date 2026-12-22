# Capítulo 1 — Descripción del ED Park y Diseño Técnico (Español)

## 1.1. Identificación del objeto

| Campo | Valor |
|-------|-------|
| Nombre del objeto | Parque Logístico de Productos Electrónicos **ED Park** |
| Ubicación | Matanzas, Cuba (cercanías del Puerto de Matanzas) |
| Tipo de mercancía | Productos electrónicos (consumo, componentes, telecom, industrial) |
| Superficie | 0,5 hectáreas (5,000 m²) |
| Estructura física | 2 naves + oficinas + patio de maniobras |
| Nivel de automatización | Medio (6 AGV/AMR, RFID, WMS, cintas básicas) |
| Personal estimado | ~38 personas |
| Muelles de carga | 4 (ampliables a 6) |
| Código del proyecto | ED-PARK-2025-001 |

El ED Park es un **objeto virtual** diseñado académicamente dentro de la asignatura «Gestión de Proyectos», Tema Nº 12: Telecomunicaciones, nivel maestría. No se trata de una construcción real, sino de un diseño completo, viable y presentable a un cliente industrial, elaborado conforme a la normativa ГОСТ 7.32-2017.

## 1.2. Distribución física del parque

El parque se organiza en siete zonas funcionales sobre una superficie de 5,000 m²:

| Zona | Superficie | Descripción |
|------|-----------|-------------|
| Nave principal | 2,000 m² | Zona A (almacenamiento convencional), Zona B (temperatura controlada), Zona C (alta rotación), área de picking (350 m², 8 mesas, 10 terminales WMS, 2 pórticos RFID) |
| Nave recepción/expedición | 1,100 m² | 4 muelles de carga hidráulicos (capacidad 6,000 kg, ampliables a 6), niveladores, puertas seccionales, zona de verificación y staging |
| Patio de maniobras | 700 m² | Circulación antihoraria, radio de giro ≥ 13 m, cámaras PTZ, barreras de acceso |
| Zona AGV | 300 m² | Estaciones de carga inductiva, marcado de suelo, routers de campo |
| Aparcamiento | 350 m² | Plazas para vehículos de personal y visitantes |
| Oficinas y sala de control | 250 m² | NOC, servidores rack, videovigilancia, SAI, puestos de trabajo |
| Área verde | 300 m² | Jardinería perimetral y zonas de descanso |

## 1.3. Flujos operativos diarios

El ED Park opera bajo el siguiente ciclo logístico:

1. **Recepción**: Camión proveedor accede al patio, se asigna muelle mediante SPaT (puerta ABIERTA), descarga con transpaleta/carretilla, verificación mediante escaneo RFID pórtico y pesaje en báscula de plataforma.
2. **Almacenamiento**: WMS asigna ubicación en Zona A/B/C, AGV transporta el pallet desde staging hasta la ubicación definitiva, actualización de stock en tiempo real.
3. **Picking y preparación**: Orden de cliente ingresa vía M-05 Integración, WMS genera ruta de picking optimizada, AGV trae pallet a zona de picking, operario extrae unidades y confirma con escáner RFID, embalaje y pesaje en mesa.
4. **Expedición**: Consolidación por ruta o cliente, zona de staging salida, carga en camión mediante muelle M-03/M-04, cierre de pedido en WMS y notificación webhook al ERP del cliente.

## 1.4. Experiencia del cliente

El cliente operador del ED Park dispone de:
- **Portal web** (M-06 UI): consulta de inventario en tiempo real, seguimiento de pedidos, gestión de entradas/salidas.
- **App móvil** (React Native): recepción de notificaciones, confirmación de recepción de mercancía, alertas de stock bajo.
- **ERP/TMS integrado** (M-05): intercambio de albaranes, órdenes de compra y confirmaciones de despacho mediante REST/EDI con TLS 1.3 y OAuth 2.0.

## 1.5. Restricciones y supuestos del objeto

**Restricciones:**
- Superficie fija de 5,000 m² sin expansión prevista en la variante intermedia.
- Entorno tropical de Matanzas (humedad, temperatura, salinidad próxima al litoral).
- Normativa cubana de importación de equipos de telecomunicación.
- Presupuesto limitado a 117,000,000 ₽ (variante intermedia recomendada).
- Plazo de ejecución de 18 meses.

**Supuestos:**
- Disponibilidad de energía eléctrica estable con respaldo de SAI y generador.
- Conectividad WAN dual (fibra ISP + LTE backup) disponible en el sitio.
- Personal operativo disponible para capacitación en los 7 perfiles definidos.
- Equipos de referencia (STILL, Toyota, Crown, Zebra, Axis, Siemens) disponibles para importación.

---

## 1.6. Infraestructura de telecomunicaciones

El ED Park implementa las 17 tecnologías de telecomunicaciones del Tema Nº 12, organizadas en cuatro bloques funcionales:

### 1.6.1. Red cableada (Ethernet industrial)

| Tecnología | Estándar | Descripción |
|------------|----------|-------------|
| Ethernet backbone | IEEE 802.3 | Fibra OM4 10G + Cat6A S/FTP, anillo núcleo redundante SW-C1/SW-C2 |
| Industrial Ethernet | ГОСТ Р ИСО 15745-4-2010 | Jerarquía 3 niveles (núcleo/distribución/campo), 10 switches industriales |
| Canales redundantes | ГОСТ Р МЭК 61850-3 | RSTP (< 50 ms) + WAN dual (fibra + LTE) + SAI + dual radio AGV |

### 1.6.2. Red inalámbrica

| Tecnología | Estándar | Descripción |
|------------|----------|-------------|
| Wi-Fi industrial / Wi-Fi 6/6E | IEEE 802.11ax | 14 APs, controlador WLC, bandas 2.4/5/6 GHz, solapamiento 20 %, WPA3-Enterprise |
| Redes mesh | IEEE 802.11ax | 6 nodos mesh fijos + embarcados en AGV, cobertura exterior |
| Redes IoT dedicadas | ГОСТ IEC 62026-3-2015 | Zigbee, 30–40 sensores T°/HR, VLAN IoT dedicada |
| Puntos de acceso | IEEE 802.11ax | Planificación RF, 14 APs en planta, solapamiento 20 % |

### 1.6.3. Redes móviles y V2X/V2I

| Tecnología | Estándar | Descripción |
|------------|----------|-------------|
| Redes LTE privadas | ГОСТ Р МЭК 61850-3 | eNodeB, módems AGV, cobertura exterior |
| Private 5G | ГОСТ Р 70982-2023 | gNB ×4, core UPF+AMF, módems 5G para AGV |
| V2X/V2I | ГОСТ Р 70982-2023 | RSU ×5, OBU ×5–8, mensajes BSM/SPaT/ICA/MAP, latencia ICA < 5 ms |
| M2M | ГОСТ Р 70982-2023 | MQTT v5 + OPC-UA + Modbus TCP, arquitectura publisher/subscriber |

### 1.6.4. Servidores, gateways y sincronización

| Tecnología | Estándar | Descripción |
|------------|----------|-------------|
| Servidores de comunicación | ГОСТ Р МЭК 62443-3-3-2016 | SRV-01 WMS, SRV-02 AGV/SCADA, SRV-03 backup |
| Gateways y edge gateways | ГОСТ Р ИСО 15745-4-2010 | 4 gateways (Zigbee→MQTT, RFID→TCP, Modbus→OPC-UA), 4 edge gateways |
| PTP (sincronización temporal) | IEEE 1588-2019 | Jerarquía GM→BC→TC→OC, precisión < 1 µs |

> **Véase Anexo A** — Diagramas y esquemas de telecomunicaciones (A-01 a A-07).

## 1.7. Infraestructura física

| Elemento | Especificación |
|----------|----------------|
| Nave principal | 2,000 m², zonas A/B/C, área de picking 350 m² |
| Nave recepción/expedición | 1,100 m², 4 muelles hidráulicos (6,000 kg), cinta CT-01/02/03 |
| Patio de maniobras | 700 m², circulación antihoraria, radio de giro ≥ 13 m |
| Oficinas y sala de control | 250 m², NOC, servidores rack, videovigilancia, SAI |
| Zona de almacenamiento A | Convencional, portapalets selectivo |
| Zona de almacenamiento B | Temperatura controlada, estantería dinámica FIFO |
| Zona de almacenamiento C | Alta rotación, cantilever |

## 1.8. Software de gestión (diseño virtual)

| Módulo | Tecnología | Requisitos funcionales |
|--------|------------|------------------------|
| M-01 WMS | Spring Boot + PostgreSQL | 10 requisitos, integración MQTT/REST |
| M-02 Control AGV | ROS 2, Python | 10 requisitos, latencia < 50 ms, parada emergencia < 500 ms |
| M-03 V2X/V2I | Procesador mensajes | Mensajes BSM/SPaT/ICA/MAP, latencia ICA < 5 ms |
| M-04 SCADA | Ignition/WinCC, InfluxDB | 8 requisitos, OPC-UA, 2,000 tags |
| M-05 Integración | API Gateway, OAuth 2.0 | EDI, webhooks, portal cliente, ERP/TMS |
| M-06 UI | React 18, React Native | 5 perfiles, WebSocket, app móvil |

Metodología: Scrum, sprints de 2 semanas, 9 hitos, 15 meses de desarrollo, 74 persona-mes.

> **Véase Anexo A** — Diagrama de arquitectura de software (A-08) y flujo de datos (A-09).

## 1.9. Equipos de hardware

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

> **Véase Anexo B** — Tablas detalladas de equipos (B-01 a B-05).

## 1.10. Ciberseguridad (SL 2)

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

> **Véase Anexo C** — Trazabilidad GEST (equipos y módulos → normas aplicables).

## 1.11. Checklist del capítulo

- [x] Identificación del objeto (nombre, ubicación, tipo, superficie, estructura)
- [x] Distribución física por zonas (tabla de 7 zonas)
- [x] Flujos operativos diarios (recepción, almacenamiento, picking, expedición)
- [x] Experiencia del cliente (portal, app, integración ERP/TMS)
- [x] Restricciones y supuestos del objeto
- [x] Infraestructura de telecomunicaciones (17 tecnologías, 4 bloques funcionales)
- [x] Infraestructura física (naves, muelles, patio, zonas, oficinas)
- [x] Software de gestión (6 módulos, metodología Scrum)
- [x] Equipos de hardware (13 categorías, ~293 unidades, ~52,967,000 ₽)
- [x] Ciberseguridad SL 2 (9 medidas, ГОСТ Р МЭК 62443-3-3-2016)
- [x] Coherencia con Fase 2 (03_Fase_2_Diseno_Tecnico/03_01 a 03_07)

---

*Capítulo elaborado conforme a ГОСТ 7.32-2017 "Отчет о научно-исследовательской работе. Структура и правила оформления".*
