# Capítulo 2 — Plan de Desarrollo de Software y Montaje/Instalación (Español)

## 2.1. Visión general del software

El software de gestión del ED Park se diseña virtualmente como una plataforma integrada de seis módulos (M-01 a M-06) que cubren el ciclo completo de operaciones logísticas: WMS, control de AGV, V2X/V2I, SCADA, integración externa e interfaz de usuario. El desarrollo no implica código productivo real; es un diseño de arquitectura y planificación de implementación conforme a la metodología Scrum.

## 2.2. Módulos de software

| Módulo | Nombre | Tecnología | Servidor | Requisitos funcionales |
|--------|--------|------------|----------|------------------------|
| M-01 | WMS | Spring Boot + PostgreSQL | SRV-01 | 10 requisitos, integración MQTT/REST |
| M-02 | Control de AGV | ROS 2 / Python | SRV-02 | 10 requisitos, latencia < 50 ms, parada emergencia < 500 ms |
| M-03 | V2X/V2I | Procesador de mensajes | SRV-02 | Mensajes BSM/SPaT/ICA/MAP, latencia ICA < 5 ms |
| M-04 | SCADA | Ignition / WinCC + InfluxDB | SRV-02 | 8 requisitos, OPC-UA, 2,000 tags |
| M-05 | Integración | API Gateway (Kong), OAuth 2.0 | SRV-01 | EDI, webhooks, portal cliente, ERP/TMS |
| M-06 | UI | React 18 + React Native | Cliente | 5 perfiles, WebSocket, app móvil |

## 2.3. Arquitectura de software

La arquitectura se basa en un bus de integración con tres protocolos:
- **MQTT v5** (Mosquitto): tráfico de tiempo real (AGV, sensores, V2X)
- **REST / JSON** (TLS 1.3): operaciones transaccionales (WMS, SCADA, integración)
- **WebSocket** (socket.io): actualizaciones en tiempo real del dashboard

Capa de datos con tres motores especializados:
- **PostgreSQL**: datos relacionales (inventario, pedidos)
- **InfluxDB**: series temporales de proceso (SCADA, T°/HR)
- **TimescaleDB**: telemetría de AGV y misiones

Backup diario en SRV-03.

> **Véase Anexo A** — Diagrama de arquitectura de software (A-08), flujo de datos (A-09) e integración (A-10).

## 2.4. Metodología de desarrollo

| Parámetro | Valor |
|-----------|-------|
| Metodología | Scrum |
| Duración del sprint | 2 semanas |
| Número de sprints | ~30 sprints (15 meses) |
| Hitos | 9 (MS-01 a MS-09) |
| Equipo de desarrollo | 13 roles (arquitecto, backend ×3, frontend ×2, DevOps, QA ×2, seguridad, SM, etc.) |
| Esfuerzo estimado | 74 persona-mes |
| Costo estimado | ~7,400,000 € |

## 2.5. Hitos de desarrollo (MS-01 a MS-09)

| Hito | Descripción | Mes estimado |
|------|-------------|--------------|
| MS-01 | Arquitectura de software y requisitos aprobados | Mes 3 |
| MS-02 | M-01 WMS: MVP de recepción y almacenamiento | Mes 6 |
| MS-03 | M-02 Control AGV: navegación básica y flota | Mes 8 |
| MS-04 | M-03 V2X/V2I: mensajes BSM/ICA y coordinación | Mes 10 |
| MS-05 | M-04 SCADA: monitoreo de naves y muelles | Mes 11 |
| MS-06 | M-05 Integración: API Gateway y conexión ERP | Mes 13 |
| MS-07 | M-06 UI: portal web y app móvil | Mes 14 |
| MS-08 | Pruebas de integración end-to-end (8 escenarios) | Mes 15 |
| MS-09 | Puesta en producción y aceptación del cliente | Mes 18 |

## 2.6. Ciberseguridad del software (SL 2)

Conforme a ГОСТ Р МЭК 62443-3-3-2016, se implementan 10 medidas:

1. RBAC (control de acceso basado en roles) en todos los módulos.
2. Autenticación multifactor (MFA) para acceso administrativo.
3. Cifrado TLS 1.3 en todas las comunicaciones externas.
4. Firmado ECDSA de mensajes V2X (BSM, ICA, SPaT, MAP).
5. Segmentación de red OT/IT mediante VLAN y firewall Edge-GW-03.
6. Gestión de secretos y claves (API keys, certificados X.509).
7. Auditoría de logs con timestamps PTP ±1 µs.
8. Backup diario y procedimiento de recuperación ante desastres.
9. Escaneo de vulnerabilidades OWASP ZAP (0 vulnerabilidades críticas).
10. Validación de entrada y sanitización de datos en todas las APIs.

## 2.7. Integración con sistemas externos

| Sistema externo | Protocolo | Autenticación | VLAN |
|-----------------|-----------|---------------|------|
| ERP del cliente | REST / EDI (X12, EDIFACT) | TLS 1.3 + OAuth 2.0 | VLAN 30 (IT) |
| TMS del cliente | REST / JSON | TLS 1.3 | VLAN 30 (IT) |
| Portal web del cliente | Webhooks HTTPS | OAuth 2.0 | VLAN 50 (Wi-Fi operarios) |
| Notificaciones (email/SMS) | SMTP / SMS API | API key | VLAN 30 (IT) |

## 2.8. Plan de montaje físico (MT-01 a MT-08)

| ID | Tarea | Duración | Recursos | Dependencias | Entregable |
|----|-------|----------|----------|--------------|------------|
| MT-01 | Preparación del suelo y marcaje (cinta magnética AGV, señalización) | 5 días | Ingeniero logístico, Electricista | — | Suelo preparado y marcado |
| MT-02 | Montaje de estanterías (zonas A/B/C, 4 subtareas, anclaje tacos químicos) | 15 días | Montador de estanterías ×2 | 1.4.1 | Estanterías instaladas |
| MT-03 | Montaje de cintas transportadoras (CT-01/02/03, PLC Siemens S7-1200) | 10 días | Instalador autorizado | 1.4.3 | Cintas operativas |
| MT-04 | Instalación de muelles de carga (4 muelles, niveladores hidráulicos, puertas seccionales) | 12 días | Constructor, Ingeniero civil | 1.4.1 | Muelles listos |
| MT-05 | Montaje de sensores IoT (76 sensores Zigbee, 5 subtareas, edge gateways) | 10 días | Ingeniero de sistemas | 1.3.4 | Sensores operativos |
| MT-06 | Puesta en servicio AGV/AMR (6 AGV, 7 subtareas, pruebas V2X/V2I) | 15 días | Proveedor AGV | 1.4.6, 1.3.2 | AGV en servicio |
| MT-07 | Montaje climatización (6 unidades, F-Gas, PLC precisión zona B) | 8 días | Instalador HVAC | 1.4.3 | Climatización operativa |
| MT-08 | Verificación y pruebas de montaje (checklist técnico integral) | 5 días | Coordinador de seguridad | MT-01 a MT-07 | Informe de verificación |

**Resumen montaje:** 8 tareas, ~50 días hábiles, 20 personas, costo mano de obra ~1,380,000 €

> **Véase Anexo A** — Esquemas de montaje y ubicación física (A-02).

## 2.9. Plan de instalación de red y software (IT-01 a IT-13)

| ID | Tarea | Duración | Recursos | Dependencias | Entregable |
|----|-------|----------|----------|--------------|------------|
| IT-01 | Cableado estructurado (fibra OM4 180 m + Cat6A S/FTP 850 m, certificación Fluke) | 12 días | Ingeniero de sistemas | 1.2.3 | Cableado certificado |
| IT-02 | Switches industriales ×10 (RSTP, VLAN 99 gestión, NTP→PTP) | 6 días | Ingeniero de sistemas | IT-01 | Switches configurados |
| IT-03 | Puntos de acceso Wi-Fi 6/6E ×14 (WPA3-Enterprise, SSIDs por VLAN) | 5 días | Ingeniero de sistemas | IT-02 | APs operativos |
| IT-04 | Gateways + edge gateways ×8 + PTP Grandmaster (Zigbee, OPC-UA, firewall OT/IT) | 6 días | Ingeniero de sistemas | IT-02 | Gateways configurados |
| IT-05 | Servidores SRV-01/02/03 + SAI ×2 (RAID, SO base Linux, 10GbE) | 5 días | Ingeniero de sistemas | IT-04 | Servidores listos |
| IT-06 | VLANs (4 días, 8 segmentos, ACLs OT/IT, asignación a SSIDs Wi-Fi) | 4 días | Ingeniero de sistemas | IT-02 | VLANs activas |
| IT-07 | QoS (3 días, DSCP EF/AF/CS, colas WRR, latencia VLAN 10 < 5 ms) | 3 días | Ingeniero de sistemas | IT-06 | QoS configurado |
| IT-08 | Redundancia (3 días, RSTP < 50 ms, WAN failover < 30 s, SAI verificado) | 3 días | Ingeniero de sistemas | IT-02, IT-05 | Redundancia verificada |
| IT-09 | WMS (8 días, Spring Boot + PostgreSQL, datos maestros, flujo recepción→expedición) | 8 días | Desarrollador software, Consultor WMS | 1.3.3 | WMS operativo |
| IT-10 | SCADA (8 días, Ignition/WinCC, OPC-UA, InfluxDB, 100+ tags, prueba 24 h) | 8 días | Ingeniero de sistemas | 1.3.5 | SCADA operativo |
| IT-11 | Control AGV + V2X/V2I (10 días, ROS 2, MQTT, mapa digital, misión end-to-end) | 10 días | Proveedor AGV, Desarrollador | 1.4.6, IT-03 | Control AGV operativo |
| IT-12 | Integración sistemas (8 días, API Gateway, OAuth 2.0, TLS 1.3, webhook ERP) | 8 días | Desarrollador, Integrador | IT-09, IT-10 | Integración lista |
| IT-13 | Verificación integral (5 días, RF survey, iperf3, OWASP ZAP, informe firmado) | 5 días | Especialista ciberseguridad | IT-01 a IT-12 | Informe de verificación |

**Resumen instalación:** 13 tareas, ~58 días, 17 personas, ~1,195,000 €

> **Véase Anexo A** — Diagramas de red y cobertura (A-01, A-03, A-04, A-06, A-07).

## 2.10. Puesta en marcha y pruebas de aceptación (PT-01 a PT-08)

| ID | Prueba | Criterios de aceptación | Duración |
|----|--------|------------------------|----------|
| PT-01 | Cobertura Wi-Fi | RSSI ≥ −65 dBm, SNR ≥ 20 dB, handover < 50 ms | 2 días |
| PT-02 | Latencia de red | VLAN 10 AGV < 5 ms (P99), jitter < 1 ms | 2 días |
| PT-03 | Redundancia | RSTP < 50 ms, WAN failover < 30 s, SAI < 20 ms | 2 días |
| PT-04 | Sincronización PTP | ±1 µs nodos finales, BMCA < 10 s | 1 día |
| PT-05 | V2X/V2I | BSM 10 Hz, latencia ICA < 5 ms, reacción AGV < 500 ms | 2 días |
| PT-06 | Ciberseguridad | RBAC, TLS 1.3, ECDSA, OWASP ZAP, 0 vulns críticas | 2 días |
| PT-07 | Integración software | 8 escenarios E-01 a E-08 end-to-end | 3 días |
| PT-08 | Operación AGV real | 8 h, 6 AGV, 0 colisiones, ≥ 95 % misiones | 2 días |

**Resumen pruebas:** ~26 días hábiles, ~400,000 €

> **Véase Anexo A** — Diagramas de validación y operación (A-05, A-09, A-10).

## 2.11. Plan de validación global

El plan de validación incluye:
- Diagrama flowchart de validación (recepción → instalación → pruebas → aceptación)
- Diagrama Gantt de validación (3 semanas)
- Diagrama Gantt de operación AGV (8 h)
- Tabla de criterios de aceptación global (8 bloques → APROBADO)

## 2.12. Capacitación del personal

| Perfil | Módulo | Duración | Evaluación |
|--------|--------|----------|------------|
| Supervisor de operaciones | C-01: WMS y monitoreo | 1 día | Prueba práctica |
| Operario de almacén | C-02: Terminales y escáneres RFID | 1 día | Prueba práctica |
| Técnico de sistemas | C-03: Red y SCADA | 2 días | Examen escrito + práctico |
| Especialista AGV | C-04: Control y mantenimiento AGV | 2 días | Prueba de operación |
| Coordinador de seguridad | C-05: Ciberseguridad y procedimientos | 1 día | Examen escrito |
| Personal administrativo | C-06: Oficina y documentación | 0.5 días | Prueba práctica |
| Director de operaciones | C-07: Gestión y KPIs | 1 día | Entrevista de evaluación |

**Resumen capacitación:** 7 perfiles, 4 módulos (C-01 a C-04 con extensiones), ~5 días, 100 % del personal aprueba.

## 2.13. Checklist del capítulo

- [x] Visión general y módulos de software (M-01 a M-06)
- [x] Arquitectura de software (bus de integración, capa de datos)
- [x] Metodología Scrum (sprints, hitos, equipo, esfuerzo)
- [x] Hitos de desarrollo (MS-01 a MS-09)
- [x] Ciberseguridad del software (10 medidas SL 2)
- [x] Integración con sistemas externos (ERP, TMS, portal)
- [x] Plan de montaje físico (8 tareas MT-01 a MT-08)
- [x] Plan de instalación de red y software (13 tareas IT-01 a IT-13)
- [x] Pruebas de aceptación (8 bloques PT-01 a PT-08)
- [x] Plan de validación global (flowchart, Gantt, criterios de aceptación)
- [x] Capacitación del personal (7 perfiles, 4 módulos)
- [x] Coherencia con Fase 2 (03_04) y Fase 3 (04_01 a 04_03)

---

*Capítulo elaborado conforme a ГОСТ 7.32-2017 "Отчет о научно-исследовательской работе. Структура и правила оформления".*
