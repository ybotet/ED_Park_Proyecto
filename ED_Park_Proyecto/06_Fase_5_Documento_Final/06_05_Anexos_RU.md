# Приложения — Проект ED Park (Русский)

---

## Приложение А — Диаграммы и схемы

### А-01. Топология сети ED Park
**Источник:** `03_Фаза_2_Дизайн_Техник/03_06_Схемы_Диаграммы.md` — Диаграмма 1

Иерархическая архитектура трех уровней (ядро, распределение, поле) с избыточным кольцом волокна OM4 10G между SW-C1 и SW-C2. Ядро сети соединяет серверы (SRV-01/02/03), контроллер Wi-Fi (WLC), Grandmaster PTP GPS, eNodeB LTE, Core 5G NPN и шлюз безопасности OT. Двойной WAN (волокно ISP 1 Гбит/с + резерв LTE 100 Мбит/с) на периметральном файрволе. Четырнадцать точек доступа Wi-Fi 6/6E, четыре gNB частной 5G, пять RSU V2X и четыре пограничных шлюза распределены между двумя корпусами и маневровой площадкой.

```mermaid
graph TD
    subgraph WAN["WAN — доступ exterior"]
        ISP[Fibra ISP\n1 Gbps]
        LTE_W[LTE backup\n100 Mbps]
    end

    subgraph NUCLEO["Núcleo — Sala de control"]
        FW[Firewall / Router\nperimetral]
        SW_C1[SW-C1\nSwitch núcleo 10G]
        SW_C2[SW-C2\nSwitch núcleo 10G]
        SRV1[SRV-01\nWMS]
        SRV2[SRV-02\nAGV / SCADA]
        SRV3[SRV-03\nBackup]
        WLC[WLC\nControlador Wi-Fi]
        GM[Grandmaster\nPTP GPS]
        LTE_ENB[eNodeB\nLTE privado]
        CORE5G[Core 5G NPN]
        EDGE_SEC[Edge-GW-03\nSeguridad OT]
    end

    subgraph NAVE_P["Distribución — Nave principal"]
        SW_D1[SW-D1 1G]
        SW_D2[SW-D2 1G]
        AP1[AP-1] & AP2[AP-2] & AP3[AP-3]
        AP4[AP-4] & AP5[AP-5] & AP6[AP-6]
        GNB1[gNB-1 5G] & GNB2[gNB-2 5G]
        EDGE_IOT[Edge-GW-01 IoT]
        RSU1[RSU-1] & RSU2[RSU-2]
    end

    subgraph NAVE_R["Distribución — Nave recepción"]
        SW_D3[SW-D3 1G]
        SW_D4[SW-D4 1G]
        AP7[AP-7] & AP8[AP-8]
        AP9[AP-9] & AP10[AP-10]
        GNB3[gNB-3 5G] & GNB4[gNB-4 5G]
        EDGE_MU[Edge-GW-04 Muelles]
        RSU3[RSU-3] & RSU4[RSU-4]
    end

    subgraph CAMPO["Campo — Patio y zona AGV"]
        SW_F1[SW-F1 campo AGV]
        SW_F2[SW-F2 campo muelles]
        AP11[AP-11 ext] & AP12[AP-12 ext]
        AP13[AP-13 ext] & AP14[AP-14 ext]
        MESH1[MESH-1] & MESH2[MESH-2]
        EDGE_AGV[Edge-GW-02 AGV]
        RSU5[RSU-5]
    end

    ISP --> FW
    LTE_W -.->|failover| FW
    FW --> SW_C1
    SW_C1 <-->|anillo fibra OM4 10G| SW_C2
    SW_C1 --> SRV1 & SRV2 & SRV3 & WLC & GM & LTE_ENB & CORE5G & EDGE_SEC
    SW_C2 --> SW_D1 & SW_D3 & SW_F1
    SW_D1 --> SW_D2
    SW_D1 --> AP1 & AP2 & AP3 & GNB1 & EDGE_IOT & RSU1 & RSU2
    SW_D2 --> AP4 & AP5 & AP6 & GNB2
    SW_D3 --> SW_D4
    SW_D3 --> AP7 & AP8 & GNB3 & EDGE_MU & RSU3 & RSU4
    SW_D4 --> AP9 & AP10 & GNB4
    SW_F1 --> SW_F2
    SW_F1 --> AP11 & AP12 & MESH1 & EDGE_AGV & RSU5
    SW_F2 --> AP13 & AP14 & MESH2
```

### А-02. Физическое расположение оборудования на плане
**Источник:** `03_Фаза_2_Дизайн_Техник/03_06_Схемы_Диаграммы.md` — Диаграмма 2

Схематический план 5,000 м² в 7 зонах: зеленая зона (300 м²), офисы + пульт управления (250 м²), зона AGV (300 м²), главный корпус (2,000 м² с зонами A/B/C и зоной комплектации), корпус приемки/отгрузки (1,100 м² с 4 причалами и конвейерами), маневровая площадка (700 м²) и причалы M-01 до M-04. Расположение коммутаторов, серверов, точек доступа, gNB, RSU, пограничных шлюзов, IP-камер и датчиков.

```mermaid
block-beta
    columns 7

    space:1
    VERDE["Área verde 300 m²\n[MESH-1] [MESH-2]"]:3
    space:1
    space:2

    AP_OF["[AP-11]\n[AP-12]"]:1
    OFIC["OFICINAS + SALA CONTROL 250 m²\n[SW-C1][SW-C2][SRV-01..03]\n[WLC][GM-PTP][EDGE-SEC]"]:2
    AGV_Z["ZONA AGV 300 m²\n[SW-F1][EDGE-AGV]\n[RSU-5][Est.carga ×6]"]:2
    AP_EXT["[AP-13]\n[AP-14]"]:1
    space:1

    AP_Z["[AP-1..6]\n[GNB-1..2]"]:1
    NAVE_P["NAVE PRINCIPAL 2,000 m²\n— Zona A: estant. convecc. [RFID-pórtico ×2]\n— Zona B: T°control [EDGE-IOT][Sens.T°/HR ×20]\n— Zona C: alta rotación\n— Picking: [RFID-fijo ×2][básc.×3]\n[RSU-1][RSU-2][PLC-cintas]"]:4
    space:1
    space:1

    AP_R["[AP-7..10]\n[GNB-3..4]"]:1
    NAVE_R["NAVE RECEPCIÓN/EXPEDICIÓN 1,100 m²\n— Muelles M-01..M-04 [PLC-muelles ×2]\n— Verificación [básc.plat.×2][RFID-pórtico ×2]\n— Staging entrada/salida\n[EDGE-MU][RSU-3][RSU-4]\n[Cinta CT-01..CT-03]"]:4
    space:1
    space:1

    AP_PT["[AP-11ext]\n[AP-12ext]"]:1
    PATIO["PATIO MANIOBRAS 700 m²\n[Cámaras PTZ ×4][barreras]\n[AGV-1..6 en tránsito]"]:4
    space:1
    APARCA:1

    space:1
    MUELLES["MUELLES  M-01  M-02  M-03  M-04\n[SW-F2][Sens.puertas ×6]"]:5
    space:1
```

### А-03. Сегментация VLAN и QoS
**Источник:** `03_Фаза_2_Дизайн_Техник/03_06_Схемы_Диаграммы.md` — Диаграмма 3

Восемь VLAN: VLAN 10 (УПРАВЛЕНИЕ AGV, DSCP EF, задержка < 5 мс), VLAN 20 (ПРОМЫШЛЕННЫЙ-КОНТРОЛЬ, DSCP AF41, задержка < 20 мс), VLAN 30 (СЕРВЕРЫ WMS, DSCP AF31, доступность 99.9 %), VLAN 40 (ДАТЧИКИ IoT, DSCP AF21), VLAN 50 (Wi-Fi ОПЕРАТОРОВ, DSCP AF11), VLAN 60 (КАМЕРЫ CCTV, DSCP CS0), VLAN 70 (ОФИСЫ, DSCP CS0), VLAN 99 (УПРАВЛЕНИЕ, DSCP CS6). Разделение OT/IT через Edge-GW-03 с жесткими ACL.

```mermaid
graph LR
    subgraph FIREWALL["Firewall perimetral\n+ Edge-GW-03 IDS/IPS OT"]
        FW_NODE[" "]
    end

    subgraph OT["Zona OT — control industrial"]
        VLAN10["VLAN 10 — AGV-CONTROL\nPrioridad: MÁXIMA DSCP EF\nAGV OBU · RSU V2X · Edge-GW-02\nLatencia: < 5 ms"]
        VLAN20["VLAN 20 — INDUSTRIAL-CTRL\nPrioridad: ALTA DSCP AF41\nPLC muelles · PLC cintas · Edge-GW-04\nLatencia: < 20 ms"]
        VLAN40["VLAN 40 — IOT-SENSORS\nPrioridad: MEDIA DSCP AF21\nSensores T°/HR · presencia · puertas\nRetención: 90 días"]
    end

    subgraph IT["Zona IT — negocio y gestión"]
        VLAN30["VLAN 30 — WMS-SERVERS\nPrioridad: ALTA DSCP AF31\nSRV-01 · SRV-02 · SRV-03\nDisponibilidad: 99.9 %"]
        VLAN50["VLAN 50 — WIFI-OPERARIOS\nPrioridad: MEDIA DSCP AF11\nTerminales mano · tabletas · escáneres\nUsuarios: hasta 30"]
        VLAN60["VLAN 60 — CAMERAS-CCTV\nPrioridad: NORMAL DSCP CS0\nCámaras IP interior · exterior\nAncho de banda: 4 Mbps/cámara"]
        VLAN70["VLAN 70 — ADMIN-OFICINAS\nPrioridad: NORMAL DSCP CS0\nPCs · impresoras · teléfonos"]
    end

    subgraph MGMT["Gestión de red"]
        VLAN99["VLAN 99 — MGMT\nPrioridad: ALTA DSCP CS6\nInterfaces mgmt switches · APs · WLC"]
    end

    subgraph EXTERIOR["Zona exterior / clientes"]
        EXT[ERP cliente · TMS · Portal web]
    end

    VLAN10 <-->|"ACL: solo MQTT/V2X"| VLAN20
    VLAN20 <-->|"ACL: solo OPC-UA"| VLAN30
    VLAN40 -->|"MQTT → broker SRV-02"| VLAN30
    VLAN30 <-->|"REST API interna"| VLAN50
    VLAN30 -->|"API Gateway TLS 1.3\nOAuth 2.0"| EXTERIOR
    FIREWALL <-->|"Segmentación OT/IT"| OT
    FIREWALL <-->|"Segmentación IT/Exterior"| IT
    VLAN99 -.->|"Acceso mgmt restringido"| OT
    VLAN99 -.->|"Acceso mgmt restringido"| IT
```

### А-04. Избыточность каналов связи
**Источник:** `03_Фаза_2_Дизайн_Техник/03_06_Схемы_Диаграммы.md` — Диаграмма 4

Четыре уровня избыточности: (1) кольцевой основной канал RSTP с восстановлением < 50 мс, (2) двойной WAN (волокно ISP + резерв LTE) с переключением < 30 с, (3) двойное радио AGV (Wi-Fi 6E первичный + частная 5G резерв) с handover < 100 мс, (4) бесперебойное питание с SAI ×2 (3,000 ВА, 15 мин) + генератор 20 кВА.

```mermaid
graph TD
    subgraph NIVEL_1["Nivel 1 — Backbone en anillo RSTP"]
        C1[SW-C1 10G] <-->|"Primario\nfibra OM4 10G\nRSTP < 50 ms"| C2[SW-C2 10G]
        C1 <-.->|"Backup\nanillo cerrado"| C2
    end

    subgraph NIVEL_2["Nivel 2 — WAN dual"]
        FIBRA["Fibra ISP 1 Gbps\n↑↓ primario"]
        LTE_BK["LTE backup 100 Mbps\nfailover < 30 s"]
        FIBRA -->|normal| C1
        LTE_BK -.->|failover automático| C1
    end

    subgraph NIVEL_3["Nivel 3 — AGV doble radio"]
        AGV_N[AGV-1..6]
        WIFI6["Wi-Fi 6E 5 GHz\nprimario < 5 ms"]
        G5["5G privado\nbackup < 1 ms"]
        AGV_N <-->|primario| WIFI6
        AGV_N <-.->|backup activo| G5
        WIFI6 --> C2
        G5 --> CORE5G[Core 5G NPN]
        CORE5G --> C1
    end

    subgraph NIVEL_4["Nivel 4 — Alimentación ininterrumpida"]
        RED_E["Red eléctrica\nprincipal"]
        SAI1["SAI-1 UPS\n3,000 VA / 15 min"]
        SAI2["SAI-2 UPS\n3,000 VA / 15 min"]
        GEN["Generador\nemergencia 20 kVA"]
        RED_E --> SAI1 & SAI2
        GEN -.->|"arranque < 10 s"| SAI1
        SAI1 --> C1 & SRV1[SRV-01] & SRV2[SRV-02]
        SAI2 --> C2 & SRV3[SRV-03]
    end

    classDef primary fill:#d4edda,stroke:#28a745
    classDef backup fill:#fff3cd,stroke:#ffc107,stroke-dasharray:5 5
    class FIBRA,WIFI6,RED_E primary
    class LTE_BK,G5,GEN backup
```

### А-05. Архитектура V2X/V2I для AGV
**Источник:** `03_Фаза_2_Дизайн_Техник/03_06_Схемы_Диаграммы.md` — Диаграмма 5

Поток сообщений V2X в четырех фазах: (1) передача BSM с частотой 10 Гц от OBU AGV к RSU, (2) обнаружение риска столкновения сервером V2X с расчетом TTC, (3) генерация оповещений ICA для безопасного маневра, (4) синхронизация с причалами через SPaT (дверь ОТКРЫТА/ЗАКРЫТА) и MAP (обновленный маршрут). Задержка ICA < 5 мс.

```mermaid
sequenceDiagram
    participant AGV1 as AGV-1 (OBU)
    participant AGV2 as AGV-2 (OBU)
    participant RSU1 as RSU-1 (intersección nave P)
    participant SRV as Servidor V2X (SRV-02)
    participant RSU3 as RSU-3 (muelle M-01)
    participant CAM as Cámara IP + visión

    Note over AGV1,RSU1: Fase 1 — Transmisión de posición (10 Hz)
    AGV1->>RSU1: BSM: pos(4.2,12.1) v=1.2m/s dir=N
    AGV2->>RSU1: BSM: pos(4.0,8.3) v=0.9m/s dir=N
    RSU1->>SRV: Reenvío BSM AGV-1 y AGV-2

    Note over SRV,RSU1: Fase 2 — Detección de riesgo de colisión
    CAM->>SRV: Detección visual: 2 AGV en trayectoria convergente
    SRV->>SRV: Cálculo TTC (Time to Collision) = 2.3 s
    SRV->>RSU1: ICA: alerta colisión inminente zona (4.1, 10.0)
    RSU1->>AGV1: ICA: reducir velocidad, ceder paso
    RSU1->>AGV2: ICA: detener en posición actual

    Note over AGV1,AGV2: Fase 3 — Maniobra de seguridad
    AGV1->>AGV1: Reducir v → 0.3 m/s
    AGV2->>AGV2: Detener (v=0)
    AGV1->>RSU1: BSM: pos(4.2,10.5) v=0.3m/s
    Note over AGV1,AGV2: Cruce completado sin colisión

    Note over RSU3,AGV1: Fase 4 — Acceso a muelle
    RSU3->>AGV1: SPaT: puerta M-01 ABIERTA, acceso habilitado
    AGV1->>RSU3: ACK avanzando a M-01
    SRV->>AGV1: MAP: ruta actualizada → zona staging entrada

    Note over SRV: Registro de todos los mensajes con timestamp PTP ±1 µs
```

### А-06. Покрытие Wi-Fi 6/6E ED Park
**Источник:** `03_Фаза_2_Дизайн_Техник/03_06_Схемы_Диаграммы.md` — Диаграмма 6

Четырнадцать точек доступа: 6 в главном корпусе (2,000 м², расположение 2×3, радиус ~25 м), 4 в корпусе приемки (1,100 м², расположение 2×2, радиус ~22 м), 4 на внешней стороне/маневровой площадке (мачты h=4 м, радиус ~40 м). Перекрытие ≥ 20 % между соседними ячейками. Частоты: 2.4 ГГц (устаревшие устройства), 5 ГГц (операторы), 6 ГГц (исключительно для AGV). Безопасность WPA3-Enterprise с 802.1X и сертификатами X.509.

```mermaid
graph TB
    subgraph PLANTA["Planta del ED Park — Vista esquemática de cobertura"]

        subgraph NP["NAVE PRINCIPAL 2,000 m²\nAltura libre 8 m — APs en techo h=7 m"]
            AP1C(("AP-1\nCh 36\n25m"))
            AP2C(("AP-2\nCh 40\n25m"))
            AP3C(("AP-3\nCh 44\n25m"))
            AP4C(("AP-4\nCh 36\n25m"))
            AP5C(("AP-5\nCh 40\n25m"))
            AP6C(("AP-6\nCh 44\n25m"))
            AP1C -.-|"solapamiento\n≥ 20 %"| AP2C
            AP2C -.-|"solapamiento\n≥ 20 %"| AP3C
            AP4C -.-|"solapamiento\n≥ 20 %"| AP5C
            AP5C -.-|"solapamiento\n≥ 20 %"| AP6C
            AP1C -.-|"solapamiento\n≥ 20 %"| AP4C
            AP2C -.-|"solapamiento\n≥ 20 %"| AP5C
            AP3C -.-|"solapamiento\n≥ 20 %"| AP6C
        end

        subgraph NR["NAVE RECEPCIÓN 1,100 m²\nAltura libre 7 m — APs en techo h=6 m"]
            AP7C(("AP-7\nCh 36\n22m"))
            AP8C(("AP-8\nCh 40\n22m"))
            AP9C(("AP-9\nCh 44\n22m"))
            AP10C(("AP-10\nCh 36\n22m"))
            AP7C -.-|"solapamiento\n≥ 20 %"| AP8C
            AP8C -.-|"solapamiento\n≥ 20 %"| AP9C
            AP9C -.-|"solapamiento\n≥ 20 %"| AP10C
            AP7C -.-|"solapamiento\n≥ 20 %"| AP10C
        end

        subgraph EXT["EXTERIOR — Patio y zona AGV\nAPs en mástil h=4 m"]
            AP11C(("AP-11\nCh 149\n40m\next"))
            AP12C(("AP-12\nCh 153\n40m\next"))
            AP13C(("AP-13\nCh 157\n40m\next"))
            AP14C(("AP-14\nCh 161\n40m\next"))
            AP11C -.-|"solapamiento"| AP12C
            AP12C -.-|"solapamiento"| AP13C
            AP13C -.-|"solapamiento"| AP14C
        end

        NP -.-|"handover\nseamless"| NR
        NR -.-|"handover\nseamless"| EXT
        NP -.-|"handover\nseamless"| EXT
    end

    subgraph PARAMS["Parámetros de diseño RF"]
        P1["Radio cobertura interior: ~25 m\n(obstáculos metálicos, h=7 m)"]
        P2["Radio cobertura exterior: ~40 m\n(línea de vista, h=4 m)"]
        P3["Solapamiento mínimo: 20 %\n(condición para handover sin pérdida)"]
        P4["Bandas utilizadas:\n2.4 GHz (legacy) + 5 GHz (operarios)\n6 GHz (AGV — canal exclusivo)"]
        P5["Seguridad: WPA3-Enterprise\n802.1X + certificados X.509"]
    end
```

### А-07. Иерархия синхронизации PTP (IEEE 1588)
**Источник:** `03_Фаза_2_Дизайн_Техник/03_06_Схемы_Диаграммы.md` — Диаграмма 7

Уровень 0: Grandmaster GPS Meinberg LANTIME M300 (±50 нс). Уровень 1: Boundary Clocks на SW-C1/SW-C2 (±100 нс). Уровень 2: Transparent Clocks на коммутаторах распределения и поля (±500 нс). Уровень 3: Ordinary Clocks на конечных узлах (SRV-01/02, AGV ×6, ПЛК, RSU, IP-камеры ±1 мкс). Алгоритм BMCA для выбора мастера при сбое GM.

```mermaid
graph TD
    GPS_ANT["🛰 Antena GPS exterior\nReferencia UTC global"]

    subgraph GM_LEVEL["Grandmaster Clock — Nivel 0"]
        GM["Meinberg LANTIME M300\nGrandmaster PTP GPS\nPrecisión: ±50 ns\nProtocolo: PTP v2.1 IEEE 1588-2019"]
    end

    subgraph BC_LEVEL["Boundary Clock — Nivel 1\nSwitches núcleo"]
        BC1["SW-C1\nBoundary Clock\n±100 ns\nDomain: 0"]
        BC2["SW-C2\nBoundary Clock\n±100 ns\nDomain: 0\n(backup BC)"]
    end

    subgraph TC_LEVEL["Transparent Clock — Nivel 2\nSwitches distribución y campo"]
        TC1["SW-D1\nTransparent Clock\n±500 ns"]
        TC2["SW-D2\nTransparent Clock\n±500 ns"]
        TC3["SW-D3\nTransparent Clock\n±500 ns"]
        TC4["SW-D4\nTransparent Clock\n±500 ns"]
        TC5["SW-F1\nTransparent Clock\n±500 ns"]
    end

    subgraph OC_LEVEL["Ordinary Clock — Nivel 3\nNodos finales"]
        OC1["SRV-01 WMS\nNIC Intel I210\n±1 µs"]
        OC2["SRV-02 AGV/SCADA\nNIC Intel I210\n±1 µs"]
        OC3["AGV-1..6\nControlador embarcado\n±1 µs"]
        OC4["PLC muelles ×2\n±1 µs"]
        OC5["RSU V2X ×5\n±1 µs"]
        OC6["Cámaras IP ×12\n±1 µs"]
    end

    GPS_ANT -->|"señal GPS 1PPS\n±20 ns"| GM
    GM -->|"PTP Announce\nSync / Follow_Up\nDelay_Req / Resp"| BC1
    GM -.->|"PTP backup\n(GM falla → BC1 asume)"| BC2
    BC1 -->|"PTP Sync"| TC1 & TC3
    BC2 -->|"PTP Sync"| TC2 & TC4 & TC5
    TC1 -->|"PTP transparente"| OC1 & OC3
    TC2 -->|"PTP transparente"| OC2
    TC3 -->|"PTP transparente"| OC4 & OC5
    TC4 -->|"PTP transparente"| OC6
    TC5 -->|"PTP transparente"| OC3

    BC1 <-->|"BMCA\n(Best Master\nClock Algorithm)"| BC2

    style GM fill:#ff9900,color:#000,font-weight:bold
    style BC1 fill:#4da6ff,color:#000
    style BC2 fill:#4da6ff,color:#000
    style GPS_ANT fill:#90ee90,color:#000
```

### А-08. Архитектура программного обеспечения ED Park
**Источник:** `03_Фаза_2_Дизайн_Техник/03_06_Схемы_Диаграммы.md` — Диаграмма 8

Шесть модулей: M-01 WMS (Spring Boot, SRV-01), M-02 Управление AGV (ROS 2/Python, SRV-02), M-03 V2X/V2I (SRV-02), M-04 SCADA (Ignition/WinCC, SRV-02), M-05 Интеграция (Kong API Gateway, SRV-01), M-06 UI (React 18 + React Native). Шина интеграции: MQTT Broker v5, REST API Gateway, WebSocket. Слой данных: PostgreSQL, InfluxDB, TimescaleDB, резерв SRV-03.

```mermaid
graph LR
    subgraph USUARIOS["Usuarios"]
        U1["👤 Supervisor\nPC sala control"]
        U2["📱 Operario\nTerminal mano"]
        U3["🔧 Técnico\nTablet"]
        U4["🌐 Cliente\nNavegador web"]
    end

    subgraph UI_MOD["M-06 Interfaz de usuario"]
        WEB["Portal web\nReact 18 + TypeScript"]
        APP["App móvil\nReact Native"]
    end

    subgraph BUS["Bus de integración — SRV-02"]
        MQTT_B["MQTT Broker v5\nMosquitto"]
        REST_GW["REST API Gateway\nOpenAPI 3.0"]
        WS_SRV["WebSocket\nsocket.io"]
    end

    subgraph MODULOS["Módulos de negocio"]
        M01["M-01 WMS\nSpring Boot\nSRV-01"]
        M02["M-02 Control AGV\nROS 2 / Python\nSRV-02"]
        M03["M-03 V2X/V2I\nProcesador mensajes\nSRV-02"]
        M04["M-04 SCADA\nIgnition / WinCC\nSRV-02"]
        M05["M-05 Integración\nKong API Gateway\nSRV-01"]
    end

    subgraph DATOS["Capa de datos"]
        DB1[("PostgreSQL\nWMS + pedidos")]
        DB2[("InfluxDB\nSCADA + T°")]
        DB3[("TimescaleDB\nAGV + misiones")]
        BK[("SRV-03\nBackup diario")]
    end

    subgraph CAMPO["Campo"]
        AGV_F["AGV ×6\nOBU + LiDAR"]
        RSU_F["RSU ×5\nV2X fijos"]
        PLC_F["PLC ×4\nmuelles + cintas"]
        IOT_F["Sensores IoT ×76\nZigbee T°/HR"]
        EGW_F["Edge GW ×4\nMQTT + OPC-UA"]
    end

    subgraph EXTERNO["Externo"]
        ERP["ERP cliente"]
        TMS["TMS cliente"]
    end

    U1 & U3 --> WEB
    U2 --> APP
    U4 --> WEB
    WEB & APP --> REST_GW & WS_SRV
    REST_GW --> M01 & M04 & M05
    MQTT_B --> M02 & M03
    WS_SRV --> M01 & M02 & M04
    M01 --> DB1
    M02 --> DB3
    M04 --> DB2
    M03 --> DB3
    DB1 & DB2 & DB3 --> BK
    M02 <-->|"MQTT 5G/Wi-Fi"| AGV_F
    M03 <-->|"MQTT V2X"| RSU_F
    M04 <-->|"OPC-UA via EGW"| EGW_F
    EGW_F <-->|Zigbee| IOT_F
    EGW_F <-->|"Modbus RTU"| PLC_F
    M05 <-->|"REST / EDI"| ERP & TMS
    M01 <-->|"MQTT interno"| M02
    M02 <-->|"MQTT interno"| M03
    M04 <-->|"REST interno"| M01
    M05 <-->|"REST interno"| M01
```

### А-09. Поток данных основного операционного процесса
**Источник:** `03_Фаза_2_Дизайн_Техник/03_06_Схемы_Диаграммы.md` — Диаграмма 9

Поток: приемка (грузовик → причал → проверка RFID/весы → WMS) → хранение (зона приема → AGV → место хранения А/В/С) → комплектация (заказ клиента → маршрут WMS → AGV → оператор → упаковка) → отгрузка (консолидация → зона приема отправки → причал → погрузка → уведомление ERP). SCADA и PTP мониторят процесс поперечно с отметками времени ±1 мкс.

```mermaid
flowchart TD
    PROV["🚛 Camión en patio\nproveedor / transportista"]

    subgraph RECEPCION["RECEPCIÓN"]
        MUELLE["Muelle M-01 o M-02\nSPaT: puerta ABIERTA"]
        DESCARGA["Descarga de mercancía\noperario + transpaleta"]
        VERIF["Verificación:\n• Escaneo RFID pórtico\n• Pesaje báscula plataforma\n• Inspección visual"]
        REG_WMS["Registro en WMS M-01:\n• Albarán vs. orden de compra\n• Asignación de ubicación\n• Generación etiqueta RFID pallet"]
    end

    subgraph ALMACENAMIENTO["ALMACENAMIENTO"]
        STAGING["Zona staging entrada"]
        AGV_TR["AGV asignado\npor M-02 Control AGV"]
        V2X_RUTA["Ruta calculada + V2X\ncoordinación intersecciones"]
        UBIC["Pallet depositado en\nZona A / B / C\nWMS actualiza stock"]
    end

    subgraph PICKING["PICKING Y PREPARACIÓN"]
        ORDEN["Orden de pedido\ncliente vía M-05"]
        PICK_TASK["WMS genera ruta\nde picking optimizada"]
        AGV_PICK["AGV trae pallet\na zona de picking"]
        PICK_OP["Operario: extrae unidades\n+ escáner RFID confirmación"]
        EMBAL["Embalaje + pesaje mesa\n+ impresión etiqueta envío"]
    end

    subgraph EXPEDICION["EXPEDICIÓN"]
        CONSOLID["Consolidación por\nruta o cliente"]
        STAGING_OUT["Zona staging salida"]
        MUELLE_EXP["Muelle M-03 o M-04\nSPaT: puerta ABIERTA"]
        DESPACHO["Carga en camión\n+ cierre pedido WMS"]
        NOTIF["Webhook → ERP cliente\nconfirmación despacho"]
    end

    subgraph MONITOREO["MONITOREO TRANSVERSAL"]
        SCADA_M["SCADA M-04:\n• T°/HR zona B\n• Estado muelles\n• Alertas"]
        PTP_M["PTP IEEE 1588:\ntimestamp ±1 µs\nen todos los eventos"]
        LOG["Logs auditables\nSRV-03 backup"]
    end

    PROV --> MUELLE
    MUELLE --> DESCARGA --> VERIF --> REG_WMS
    REG_WMS --> STAGING --> AGV_TR
    AGV_TR <-->|"BSM / ICA"| V2X_RUTA
    V2X_RUTA --> UBIC
    UBIC -->|"pedido recibido"| ORDEN
    ORDEN --> PICK_TASK --> AGV_PICK --> PICK_OP --> EMBAL
    EMBAL --> CONSOLID --> STAGING_OUT --> MUELLE_EXP --> DESPACHO --> NOTIF
    SCADA_M -.->|"alertas T°"| REG_WMS
    SCADA_M -.->|"control puertas"| MUELLE & MUELLE_EXP
    PTP_M -.->|"timestamp"| VERIF & UBIC & PICK_OP & DESPACHO
    LOG -.->|"registro"| REG_WMS & UBIC & DESPACHO
```

### А-10. Интеграция систем
**Источник:** `03_Фаза_2_Дизайн_Техник/03_06_Схемы_Диаграммы.md` — Диаграмма 10

Три зоны: OT (VLAN 10/20/40, оранжевая), IT (VLAN 30/50, зеленая), внешняя (синяя). Протоколы: MQTT v5 (асинхронный, QoS 1), OPC-UA (синхронный), REST/JSON (TLS 1.3), EDI X12/EDIFACT, Webhooks HTTPS. Межзональный файрвол OT/IT (Edge-GW-03) с жесткими ACL. M-05 управляет внешней интеграцией с ERP, TMS, порталом клиента и уведомлениями.

```mermaid
graph TB
    subgraph INTERNO["ED Park — Sistemas internos"]
        subgraph OT_INT["Zona OT (VLAN 10/20/40)"]
            M02_I["M-02\nControl AGV"]
            M03_I["M-03\nV2X/V2I"]
            M04_I["M-04\nSCADA"]
        end

        subgraph IT_INT["Zona IT (VLAN 30/50)"]
            M01_I["M-01\nWMS"]
            M05_I["M-05\nIntegración"]
            M06_I["M-06\nUI"]
        end

        FW_OT["Firewall OT/IT\nEdge-GW-03"]
    end

    subgraph CAMPO_INT["Infraestructura física"]
        AGV_INT["AGV ×6\nOBU V2X"]
        RSU_INT["RSU ×5\nV2X fijos"]
        PLC_INT["PLC ×4\nmuelles + cintas"]
        IOT_INT["Sensores IoT ×76"]
        EGW_INT["Edge GW ×4"]
    end

    subgraph EXTERNO_INT["Sistemas externos del cliente"]
        ERP_INT["ERP cliente\n(SAP / 1C)"]
        TMS_INT["TMS cliente"]
        PORTAL_INT["Portal web\ncliente"]
        EMAIL_INT["Email / SMS\nnotificaciones"]
    end

    subgraph PROTOCOLOS["Protocolos de integración"]
        P_MQTT["MQTT v5\nasíncrono\nQoS 1"]
        P_OPCUA["OPC-UA\nsíncrono\ngarantizado"]
        P_REST["REST / JSON\nHTTPS TLS 1.3\nsíncrono"]
        P_EDI["EDI X12 / EDIFACT\no REST/JSON\ncliente ERP legacy"]
        P_WH["Webhooks HTTPS\nasíncrono\neventos"]
    end

    M02_I <-->|"MQTT v5\nVLAN 10"| AGV_INT
    M03_I <-->|"MQTT V2X\nVLAN 10"| RSU_INT
    M04_I <-->|"OPC-UA via EGW\nVLAN 20"| EGW_INT
    EGW_INT <-->|"Zigbee"| IOT_INT
    EGW_INT <-->|"Modbus RTU"| PLC_INT

    M02_I <-->|"MQTT interno\nVLAN 30"| M01_I
    M03_I <-->|"MQTT interno\nVLAN 30"| M02_I
    M04_I <-->|"REST API\nVLAN 30"| M01_I
    M01_I <-->|"REST API\nVLAN 30"| M05_I
    M06_I <-->|"REST + WebSocket\nVLAN 50"| M01_I
    M06_I <-->|"REST + WebSocket\nVLAN 50"| M04_I

    OT_INT <-->|"ACL estricta\nfirewall OT/IT"| FW_OT
    FW_OT <-->|"tráfico permitido"| IT_INT

    M05_I <-->|"REST / EDI\nTLS 1.3 + OAuth 2.0"| ERP_INT
    M05_I <-->|"REST / JSON\nTLS 1.3"| TMS_INT
    M05_I -->|"Webhooks HTTPS"| PORTAL_INT
    M04_I -->|"SMTP / SMS API"| EMAIL_INT

    classDef ot fill:#fff3cd,stroke:#ffc107
    classDef it fill:#d4edda,stroke:#28a745
    classDef ext fill:#d1ecf1,stroke:#17a2b8
    class M02_I,M03_I,M04_I,AGV_INT,RSU_INT,PLC_INT,IOT_INT,EGW_INT ot
    class M01_I,M05_I,M06_I it
    class ERP_INT,TMS_INT,PORTAL_INT,EMAIL_INT ext
```

---

## Приложение Б — Таблицы оборудования

### Б-01. AGV / AMR — Автоматизированные транспортные средства с автономным управлением
**Источник:** `03_Фаза_2_Дизайн_Техник/03_05_Оборудование_Аппаратное.md`

| ID | Модель reference | Количество | Функция | Зона работы | Стоимость ед. (₽) | Общая стоимость (₽) |
|:--:|-----------------|:--------:|---------|-------------|:-----------------:|:-------------------:|
| AGV-01 до AGV-06 | STILL RX 20-20 AGV (или экв.) | 6 | Транспортировка паллет между зонами | Главный корпус + корпус приемки + зона AGV | 3,500,000 | 21,000,000 |

**Спецификации:** Грузоподъемность 1,000 кг; скорость 6 км/ч (загружен) / 8 км/ч (пустой); autonomía 8 ч; наведение магнитной лентой + LiDAR; связь Wi-Fi 6E + частная 5G + OBU V2X; экстренная остановка < 500 мс.

### Б-02. Погрузочно-разгрузочные машины
| # | Тип | Модель reference | Количество | Грузоподъемность | Функция | Стоимость ед. (₽) | Общая стоимость (₽) |
|:--:|-----|-----------------|:--------:|:--------------:|---------|:-----------------:|:-------------------:|
| CE-01/02 | Электрический фронтальный погрузчик | Toyota 8FBMKT25 (или экв.) | 2 | 2,500 кг | Погрузка/выгрузка на причалах, пополнение зоны А | 1,200,000 | 2,400,000 |
| CE-03 | Электрический Retrieve погрузчик | Crown RR 5700 (или экв.) | 1 | 1,600 кг | Хранение в высоту, зона В | 1,400,000 | 1,400,000 |
| CE-04 | Электрический штабелер | Jungheinrich EJC 110 (или экв.) | 1 | 1,000 кг | Обработка в узких проходах зона С | 600,000 | 600,000 |
| **Итого** | | | **4** | | | | **4,400,000** |

### Б-03. Электрические ручные тележки
| # | Тип | Модель reference | Количество | Грузоподъемность | Функция | Стоимость ед. (₽) | Общая стоимость (₽) |
|:--:|-----|-----------------|:--------:|:--------------:|---------|:-----------------:|:-------------------:|
| TP-01/02 | Электрическая тележка с’accompanyющим оператором | Crown WP 3035 (или экв.) | 2 | 3,000 кг | Причалы: выгрузка в зону приема | 280,000 | 560,000 |
| TP-03/04 | Электрическая тележка с сидящим оператором | Toyota LWE160 (или экв.) | 2 | 1,600 кг | Корпус приемки: консолидация и приемка отправки | 350,000 | 700,000 |
| **Итого** | | | **4** | | | | **1,260,000** |

### Б-04. Конвейеры, RFID, весы и другое оборудование
| Категория | Предмет | Количество | Стоимость ед. (₽) | Общая стоимость (₽) |
|-----------|---------|------------|-------------------|---------------------|
| Оборудование | Конвейеры | 3 | 550,000 | 1,650,000 |
| Оборудование | RFID порталы фиксированные | 6 | 150,000 | 900,000 |
| Оборудование | Переносные RFID терминалы | 6 | 80,000 | 480,000 |
| Оборудование | Сканеры штрих-кодов | 10 | 42,400 | 424,000 |
| Оборудование | Платформенные весы 3,000 кг | 2 | 90,000 | 180,000 |
| Оборудование | Настольные весы 30 кг | 1 | 38,000 | 38,000 |
| Оборудование | Датчики IoT T°/HR | 30 | 4,000 | 120,000 |
| Оборудование | Датчики IoT присутствия | 20 | 5,000 | 100,000 |
| Оборудование | Датчики IoT пожарной сигнализации | 20 | 6,000 | 120,000 |
| Оборудование | Датчики IoT дверей | 6 | 7,000 | 42,000 |
| Оборудование | Принтеры этикеток RFID+CB | 4 | 55,000 | 220,000 |
| Оборудование | Внутренние IP-камеры | 8 | 30,000 | 240,000 |
| Оборудование | Наружные PTZ IP-камеры | 4 | 61,000 | 244,000 |
| Оборудование | ПЛК причалов | 2 | 80,000 | 160,000 |
| Оборудование | ПЛК конвейеров | 1 | 80,000 | 80,000 |
| Оборудование | ПЛК кондиционирования | 1 | 70,000 | 70,000 |
| Кондиционирование | Точные блоки кондиционирования zona B | 2 | 250,000 | 500,000 |
| Кондиционирование | Блоки кондиционирования корпусов | 2 | 200,000 | 400,000 |
| Кондиционирование | Блок sala de control | 1 | 180,000 | 180,000 |
| Кондиционирование | Блок офисов | 1 | 160,000 | 160,000 |

### Б-05. Серверы и сетевое оборудование
| Предмет | Количество | Стоимость ед. (₽) | Общая стоимость (₽) |
|---------|------------|-------------------|---------------------|
| SRV-01 WMS | 1 | 850,000 | 850,000 |
| SRV-02 AGV/SCADA | 1 | 850,000 | 850,000 |
| SRV-03 backup | 1 | 775,000 | 775,000 |
| SAI / UPS промышленный | 2 | 200,000 | 400,000 |
| Промышленные коммутаторы (ядро 10G ×2, распред. 1G ×4, поле ×4) | 10 | — | Включено в телеком |
| Точки доступа Wi-Fi 6/6E | 14 | — | Включено в телеком |
| gNB частная 5G | 4 | — | Включено в телеком |
| RSU V2X | 5 | — | Включено в телеком |
| Пограничные шлюзы | 4 | — | Включено в телеком |

**Итого оборудование и материалы: 52,967,000 ₽**

---

## Приложение В — Таблицы прослеживаемости ГОСТ

### В-01. Нормативная база — 12 применимых стандартов
**Источник:** `03_Фаза_2_Дизайн_Техник/03_07_Прослеживаемость_ГОСТ.md`

| Код | Стандарт / ГОСТ | Сокращенное название | Год | Организм |
|:---:|----------------|---------------------|:---:|----------|
| N-01 | ГОСТ Р ИСО 15745-4-2010 | Системы автоматизации. Профили. Часть 4: 산업 Ethernet | 2010 | Росстандарт / ISO |
| N-02 | ГОСТ Р МЭК 61850-3 | Коммуникации промышленных сетей. Общие требования | 2010+ | Росстандарт / IEC |
| N-03 | ГОСТ Р 70982-2023 | V2X/V2I — Взаимодействие транспортных средств и инфраструктуры | 2023 | Росстандарт |
| N-04 | ГОСТ Р МЭК 62443-3-3-2016 | Кибербезопасность промышленных систем. Требования SL 1–4 | 2016 | Росстандарт / IEC |
| N-05 | ГОСТ IEC 62026-3-2015 | Сети промышленных устройств (DeviceNet / шины поля) | 2015 | Росстандарт / IEC |
| N-06 | ГОСТ Р МЭК 61131-1 | Программируемые контроллеры. Часть 1: Общие принципы | 2011 | Росстандарт / IEC |
| N-07 | ГОСТ Р МЭК 60870-5-104 | Дистанционное управление. Протокол передачи данных | 2013+ | Росстандарт / IEC |
| N-08 | IEEE 802.11ax | Wi-Fi 6/6E — Высокоэффективная WLAN | 2019 | IEEE |
| N-09 | IEEE 802.3 | Стандарт Ethernet | действующее | IEEE |
| N-10 | IEEE 1588-2019 (PTP v2.1) | Протокол точной синхронизации времени | 2019 | IEEE |
| N-11 | ГОСТ 7.32-2017 | Отчет НИР. Структура и формат | 2017 | Росстандарт |
| N-12 | ГОСТ 7.1-2003 | Библиография. Библиографическое описание | 2003 | Росстандарт |

### В-02. Прослеживаемость оборудование → ГОСТ (сводная таблица)

**Телекоммуникации (T-01 до T-38):** 38 связей между сетевым оборудованием и применимыми нормами, покрывающие промышленный Wi-Fi, частный LTE/5G, эфирный магистральный канал, промышленный Ethernet, беспроводную mesh-сеть, IoT Zigbee, точки доступа, промышленные коммутаторы, избыточные каналы, серверы связи, шлюзы протоколов, пограничные шлюзы, PTP, M2M и V2X/V2I.

**Оборудование (H-01 до H-40):** 40 связей между физическим оборудованием и нормами, покрывающие AGV/AMR, погрузочно-разгрузочные машины, ручные тележки, конвейеры, считыватели RFID, переносные терминалы, сканеры штрих-кодов, весы, датчики IoT, серверы, SAI, кондиционирование, принтеры, IP-камеры, ПЛК причалов/конвейеров/кондиционирования.

**Программное обеспечение (S-01 до S-16):** 16 связей между программными модулями и нормами, покрывающие M-01 WMS, M-02 Управление AGV, M-03 V2X/V2I, M-04 SCADA, M-05 Интеграция, M-06 UI, и документацию/библиографию.

### В-03. Сводка по ГОСТ — Количество охваченных элементов

| Код | Стандарт | Элементов охвачено | Категории |
|:---:|----------|:------------------:|-----------|
| N-01 | ГОСТ Р ИСО 15745-4-2010 | 15 элементов | Промышленная автоматизация, промышленный Ethernet, интеграция систем |
| N-02 | ГОСТ Р МЭК 61850-3 | 8 элементов | Доступность сети, суровые промышленные условия, бесперебойное питание |
| N-03 | ГОСТ Р 70982-2023 | 9 элементов | V2X/V2I, AGV, коммуникации транспортное средство-инфраструктура |
| N-04 | ГОСТ Р МЭК 62443-3-3-2016 | 23 элемента | Кибербезопасность всей цепочки IT/OT |
| N-05 | ГОСТ IEC 62026-3-2015 | 8 элементов | Полевые устройства IoT, RFID, датчики, промышленные шины |
| N-06 | ГОСТ Р МЭК 61131-1 | 13 элементов | ПЛК в AGV, погрузчиках, конвейерах, причалах, кондиционировании, датчиках |
| N-07 | ГОСТ Р МЭК 60870-5-104 | 3 элемента | Дистанционное управление ПЛК, SCADA, удаленное наблюдение причалов |
| N-08 | IEEE 802.11ax | 7 элементов | Wi-Fi 6/6E в точках доступа, AGV, терминалах, mesh, OBU V2X |
| N-09 | IEEE 802.3 | — | Магистральный Ethernet, коммутаторы, серверы |
| N-10 | IEEE 1588-2019 | — | Синхронизация PTP GM→BC→TC→OC |
| N-11 | ГОСТ 7.32-2017 | — | Структура итогового документа |
| N-12 | ГОСТ 7.1-2003 | — | Формат библиографии |

**Итого: 95 связей прослеживаемости** (38 телеком + 40 оборудование + 16 программное обеспечение + 1 документация)

---

## Приложение Г — Детальный бюджет

### Г-01. Базовая стоимость по категориям
**Источник:** `05_Фаза_4_Управление_Проектом/05_04_Ресурсы_Бюджет.md`

| Категория | Базовая стоимость (₽) | % от общего |
|-----------|----------------------|-------------|
| Персонал (работники, по реальным фазам) | 19,082,000 | 19.7% |
| Оборудование и материалы | 77,967,000 | 80.3% |
| **Базовая стоимость всего** | **97,049,000** | **100.0%** |
| Резерв рисков (30%) | 29,114,700 | 30.0% |
| **Общая цена проекта** | **126,163,700** | **130.0%** |

### Г-02. Цены: себестоимость и продажа

| Концепция | Сумма (₽) |
|-----------|-----------|
| Базовая стоимость проекта | 97,049,000 |
| Резерв рисков (30%) | 29,114,700 |
| **Цена себестоимости** | **126,163,700** |
| Коммерческая наценка (25%) | 31,540,925 |
| **Цена продажи** | **157,704,625** |

### Г-03. Ожидаемый денежный поток по фазам

| Фаза | Месяц | Накопительная стоимость (₽) | % от бюджета |
|------|-------|----------------------------|--------------|
| 1.1 Анализ | 1–3 | 1,000,000 | 1.0% |
| 1.2 Дизайн | 4–9 | 16,372,800 | 16.9% |
| 1.3 Разработка | 5–11 | 60,748,200 | 62.6% |
| 1.4 Монтаж | 10–16 | 9,055,840 | 9.3% |
| 1.5 Испытания | 14–17 | 640,080 | 0.7% |
| 1.6 Внедрение | 17–18 | 560,000 | 0.6% |
| **ИТОГО ВАРИАНТ СРЕДНИЙ** | **18 месяцев** | **97,049,000** | **100.0%** |

### Г-04. Резерв рисков по типам

| Тип риска | Выделенный резерв (₽) |
|-----------|---------------------|
| Технические риски (помехи, задержка) | 6,000,000 |
| Риски кибербезопасности (V2X, IoT, сеть) | 5,000,000 |
| Риски срока и бюджета | 5,500,000 |
| Финансовые риски (валютный курс, инфляция) | 4,000,000 |
| Регулятивные риски в Кубе | 3,500,000 |
| Риски поставщиков | 5,114,700 |
| **Общий резерв рисков** | **29,114,700** |

---

## Приложение Д — Матрица рисков

**Источник:** `05_Фаза_4_Управление_Проектом/05_05_Риски.md`

### Д-01. Реестр рисков (28 рисков в 6 категориях)

| ID | Риск | Категория | Вероят. | Воздейств. | Уровень |
|:--:|------|-----------|:-------:|:----------:|:-------:|
| R-01 | Помехи RF в промышленной среде | Технический | 4 | 4 | 16 — Высокий |
| R-02 | Задержка сети выше спецификации | Технический | 3 | 4 | 12 — Средний |
| R-03 | Недостаточное покрытие Wi-Fi в критических зонах | Технический | 3 | 3 | 9 — Средний |
| R-04 | Сбой синхронизации PTP (IEEE 1588) | Технический | 2 | 4 | 8 — Средний |
| R-05 | Деградация связей V2X/V2I | Технический | 3 | 5 | 15 — Высокий |
| R-06 | Сбой избыточности коммуникаций | Технический | 2 | 5 | 10 — Средний |
| R-07 | Несовместимость промышленных протоколов | Технический | 3 | 3 | 9 — Средний |
| R-08 | Недостаточная емкость пограничных вычислений | Технический | 2 | 3 | 6 — Низкий |
| R-09 | Компрометация сети V2X/V2I | Кибербезопасность | 2 | 5 | 10 — Средний |
| R-10 | Эксплуатация уязвимых устройств IoT (Zigbee/MQTT) | Кибербезопасность | 3 | 4 | 12 — Средний |
| R-11 | Несанкционированный доступ к сети OT/IT | Кибербезопасность | 2 | 5 | 10 — Средний |
| R-12 | Утечка операционных и клиентских данных | Кибербезопасность | 2 | 3 | 6 — Низкий |
| R-13 | Задержка оформления лицензий (Куба) | Срок/Бюджет | 4 | 4 | 16 — Высокий |
| R-14 | Задержка поставки импортированного оборудования | Срок/Бюджет | 3 | 4 | 12 — Средний |
| R-15 | Непредвиденное превышение сметы гражданских работ | Бюджет | 3 | 3 | 9 — Средний |
| R-16 | Отклонение в разработке ПО (WMS/SCADA/AGV) | Срок/Бюджет | 3 | 3 | 9 — Средний |
| R-17 | Волатильность курса ₽/USD / ₽/EUR | Финансовый | 3 | 4 | 12 — Средний |
| R-18 | Инфляция в материалах и рабочей силе (Куба) | Финансовый | 3 | 3 | 9 — Средний |
| R-19 | Неоплата или задержка оплаты клиентом | Финансовый | 2 | 4 | 8 — Средний |
| R-20 | Новые ограничения импорта телекоммуникационного оборудования | Регулятивный | 2 | 5 | 10 — Средний |
| R-21 | Обязательные требования кибербезопасности (Куба) | Регулятивный | 2 | 4 | 8 — Средний |
| R-22 | Трудовой и промышленный норматив безопасности | Регулятивный | 2 | 3 | 6 — Низкий |
| R-23 | Банкротство или неисполнение обязательств поставщиком AGV | Поставщик | 2 | 5 | 10 — Средний |
| R-24 | Низкое качество субподрядчика гражданских работ | Поставщик | 3 | 3 | 9 — Средний |
| R-25 | Нехватка квалифицированного персонала в Матаンサсе | Поставщик/Ресурсы | 3 | 3 | 9 — Средний |
| R-26 | Контрактный спор с субподрядчиком электротехники/HVAC | Поставщик | 2 | 3 | 6 — Низкий |
| R-27 | Устаревание компонентов в ходе проекта | Поставщик | 2 | 3 | 6 — Низкий |
| R-28 | Зависимость от одного поставщика SAI/UPS промышленных | Поставщик | 2 | 4 | 8 — Средний |

### Д-02. Уровни риска

| Уровень | Диапазон | Действие |
|---------|:--------:|----------|
| Низкий | 1–6 | Принять, пассивный мониторинг |
| Средний | 7–12 | Снизить, план действий назначен |
| Высокий | 13–19 | Приоритетное снижение, эскалация к руководству |
| Критический | 20–25 | Избежать или перенести, обязательный план contingence |

### Д-03. Количественный анализ критических рисков

| ID | Риск | Ожидаемые затраты (₽) | Ожидаемые дни | Выделенный резерв (₽) |
|:--:|------|:---------------------:|:-------------:|:---------------------:|
| R-01 | Помехи RF | 9,000,000 | 27 | 7,000,000 |
| R-05 | Деградация V2X/V2I | 15,000,000 | 36 | 5,000,000* |
| R-13 | Задержка лицензий | 9,600,000 | 48 | 6,000,000 |
| **Всего Высокий/Критический** | | **33,600,000** | — | **18,000,000** |

*\*R-05 делит резерв с кибербезопасностью (R-09–R-11).*

---

## Приложение Е — Полная WBS

**Источник:** `05_Фаза_4_Управление_Проектом/05_02_WBS_EDT.md`

### Е-01. Структура декомпозиции работы (уровни 1 и 2)

| Код | Название | Описание |
|-----|----------|----------|
| 1.0 | Проект ED Park | Реализация полной системы автоматизации и телекоммуникаций логистического центра ED Park (г. Матансас, Куба) |
| 1.1 | Анализ | Определение требований, изучение нормативы, выбор участка и обоснование |
| 1.2 | Дизайн | Архитектура, инженерия, планы этажей,_installations_ и технические спецификации |
| 1.3 | Разработка | Приобретение оборудования, разработка ПО WMS, настройка систем |
| 1.4 | Монтаж | Строительство корпусов, установка стеллажей, причалов и оборудования |
| 1.5 | Испытания | Ввод в эксплуатацию, испытания систем, испытания нагрузкой и приемка |
| 1.6 | Внедрение | Ввод в производство, обучение персонала, сдача и закрытие проекта |

### Е-02. Пакеты работ и задачи (уровни 3 и 4)

**Фаза 1.1 — Анализ:**
- 1.1.1 Изучение применимой нормативы (2 недели)
- 1.1.2 Выбор и приобретение участка (4 недели)
- 1.1.3 Технико-экономическое обоснование (3 недели)
- 1.1.4 Определение функциональных требований (2 недели)
- 1.1.5 Оценка воздействия на окружающую среду (3 недели)

**Фаза 1.2 — Дизайн:**
- 1.2.1 Архитектурный дизайн корпусов (4 недели)
- 1.2.2 Конструктивный дизайн (3 недели)
- 1.2.3 Дизайн инфраструктуры (электрика, HVAC, противопожарная) (3 недели)
- 1.2.4 Дизайн причалов и маневровой площадки (2 недели)
- 1.2.5 Дизайн стеллажей и хранения (2 недели)
- 1.2.6 Дизайн офисов и пульта управления (2 недели)
- 1.2.7 Меморандум безопасности и здоровья (2 недели)
- 1.2.8 Оформление лицензий и разрешений (6 недель)

**Фаза 1.3 — Разработка:**
- 1.3.1 Приобретение стеллажей и оборудования (4 недели)
- 1.3.2 Приобретение погрузчиков и AGV (5 недель)
- 1.3.3 Разработка и внедрение WMS (6 недель)
- 1.3.4 Установка сети и коммуникаций (3 недели)
- 1.3.5 Установка видеонаблюдения и контроля доступа (3 недели)
- 1.3.6 Покупка мебели и оборудования офисов (3 недели)

**Фаза 1.4 — Монтаж:**
- 1.4.1 Работы фундамента и конструкции (8 недель)
- 1.4.2 Установка покрытия и причалов (4 недели)
- 1.4.3 Монтаж технических коммуникаций (5 недель)
- 1.4.4 Монтаж стеллажей и зон хранения (3 недели)
- 1.4.5 Монтаж офисов и пульта управления (3 недели)
- 1.4.6 Монтаж зоны зарядки AGV (2 недели)

**Фаза 1.5 — Испытания:**
- 1.5.1 Испытания технических коммуникаций (2 недели)
- 1.5.2 Испытания стеллажей и несущей способности (1 неделя)
- 1.5.3 Испытания WMS и коммуникаций (2 недели)
- 1.5.4 Испытания AGV и зоны зарядки (1 неделя)
- 1.5.5 Испытания безопасности и эвакуации (1 неделя)
- 1.5.6 Ввод в эксплуатацию вхолостую (1 неделя)

**Фаза 1.6 — Внедрение:**
- 1.6.1 Обучение операционного персонала (2 недели)
- 1.6.2 Первичная загрузка товара (1 неделя)
- 1.6.3 Ввод в производство (1 неделя)
- 1.6.4 Сдача и закрытие проекта (2 недели)

**Общая продолжительность: 42 недели эффективной работы (18 месяцев с запасом на непредвиденные обстоятельства)**

---

## Приложение Ж — Полный Gantt

**Источник:** `05_Фаза_4_Управление_Проектом/05_03_Gantt.md`

### Ж-01. Фазы проекта (18 месяцев)

| Фаза | Код | Продолжительность | Период | Цель |
|------|-----|-------------------|--------|------|
| Анализ | 1.1 | ~3 месяца | Ноя 2026 – Янв 2027 | Требования, нормативы, участок и обоснование |
| Дизайн | 1.2 | ~6 месяцев | Янв 2027 – Июль 2027 | Архитектура, инженерия, лицензии |
| Разработка | 1.3 | ~7 месяцев | Мар 2027 – Сен 2027 | Закупки, WMS, системы |
| Монтаж | 1.4 | ~9 месяцев | Июль 2027 – Фев 2028 | Строительство и установка корпусов |
| Испытания | 1.5 | ~3 месяца | Янв 2028 – Мар 2028 | Техническая и операционная валидация |
| Внедрение | 1.6 | ~2 месяца | Фев 2028 – Апр 2028 | Обучение, производство и закрытие |

### Ж-02. Список задач с деталями

| ID | Название | Продолж. | Начало | Оконч. | Предшеств. | Этап |
|:--:|----------|:--------:|:------:|:------:|:----------:|:----:|
| 1.1.1 | Изучение применимой нормативы | 4 недели | 2026-11-02 | 2026-11-30 | — | — |
| 1.1.2 | Выбор и приобретение участка | 10 недель | 2026-11-02 | 2027-01-09 | — | M1: Участок приобретен |
| 1.1.3 | Технико-экономическое обоснование | 6 недель | 2026-12-02 | 2027-01-13 | 1.1.1 | — |
| 1.1.4 | Определение функциональных требований | 4 недели | 2026-12-02 | 2026-12-30 | 1.1.1 | — |
| 1.1.5 | Оценка воздействия на окружающую среду | 8 недель | 2026-12-02 | 2027-01-27 | 1.1.1 | — |
| 1.2.1 | Архитектурный дизайн корпусов | 6 недель | 2027-01-04 | 2027-02-14 | 1.1.4, 1.1.5 | — |
| 1.2.2 | Конструктивный дизайн | 5 недель | 2027-02-15 | 2027-03-22 | 1.2.1 | — |
| 1.2.3 | Дизайн инфраструктуры | 5 недель | 2027-02-15 | 2027-03-22 | 1.2.1 | — |
| 1.2.4 | Дизайн причалов и площадки | 3 недели | 2027-02-15 | 2027-03-08 | 1.2.1 | — |
| 1.2.5 | Дизайн стеллажей и хранения | 3 недели | 2027-02-15 | 2027-03-08 | 1.2.1 | — |
| 1.2.6 | Дизайн офисов и пульта управления | 3 недели | 2027-02-15 | 2027-03-08 | 1.2.1 | — |
| 1.2.7 | Меморандум безопасности | 3 недели | 2027-03-22 | 2027-04-12 | 1.2.2, 1.2.3 | — |
| 1.2.8 | Оформление лицензий и разрешений | 16 недель | 2027-03-22 | 2027-07-11 | 1.2.1, 1.2.7 | M2: Лицензия получена |
| 1.3.1 | Закупка стеллажей и оборудования | 8 недель | 2027-03-22 | 2027-05-17 | 1.2.5 | — |
| 1.3.2 | Закупка погрузчиков и AGV | 10 недель | 2027-03-22 | 2027-05-31 | 1.2.5 | — |
| 1.3.3 | Разработка и внедрение WMS | 12 недель | 2027-04-12 | 2027-07-04 | 1.1.4 | — |
| 1.3.4 | Установка сети и коммуникаций | 6 недель | 2027-07-05 | 2027-08-16 | 1.2.3 | — |
| 1.3.5 | Установка видеонаблюдения и доступа | 6 недель | 2027-07-05 | 2027-08-16 | 1.2.3 | — |
| 1.3.6 | Покупка мебели и оборудования офисов | 6 недель | 2027-07-05 | 2027-08-16 | 1.2.6 | — |
| 1.4.1 | Работы фундамента и конструкции | 20 недель | 2027-07-11 | 2027-11-28 | 1.2.8 | M3: Конструкция готова |
| 1.4.2 | Установка покрытия и причалов | 8 недель | 2027-11-01 | 2027-12-26 | 1.4.1 | — |
| 1.4.3 | Монтаж технических коммуникаций | 10 недель | 2027-11-01 | 2028-01-09 | 1.4.1 | — |
| 1.4.4 | Монтаж стеллажей и зон хранения | 6 недель | 2027-11-29 | 2028-01-09 | 1.4.1, 1.3.1 | — |
| 1.4.5 | Монтаж офисов и пульта управления | 6 недель | 2027-11-29 | 2028-01-09 | 1.4.1, 1.3.6 | — |
| 1.4.6 | Монтаж зоны зарядки AGV | 4 недели | 2028-01-10 | 2028-02-06 | 1.4.3, 1.3.2 | — |
| 1.5.1 | Испытания технических коммуникаций | 4 недели | 2028-01-10 | 2028-02-06 | 1.4.3 | — |
| 1.5.2 | Испытания стеллажей и несущей способности | 2 недели | 2028-01-10 | 2028-01-23 | 1.4.4 | — |
| 1.5.3 | Испытания WMS и коммуникаций | 4 недели | 2028-01-10 | 2028-02-06 | 1.4.3, 1.3.3 | — |
| 1.5.4 | Испытания AGV и зоны зарядки | 2 недели | 2028-02-07 | 2028-02-20 | 1.4.6, 1.5.3 | — |
| 1.5.5 | Испытания безопасности и эвакуации | 2 недели | 2028-02-07 | 2028-02-20 | 1.4.5, 1.2.7 | — |
| 1.5.6 | Ввод в эксплуатацию вхолостую | 2 недели | 2028-02-21 | 2028-03-06 | 1.5.1, 1.5.3, 1.5.4 | — |
| 1.6.1 | Обучение операционного персонала | 4 недели | 2028-02-21 | 2028-03-19 | 1.5.6 | — |
| 1.6.2 | Первичная загрузка товара | 2 недели | 2028-03-06 | 2028-03-19 | 1.5.6 | — |
| 1.6.3 | Ввод в производство | 1 неделя | 2028-03-20 | 2028-03-26 | 1.6.1, 1.6.2 | M4: Производство начато |
| 1.6.4 | Сдача и закрытие проекта | 4 недели | 2028-03-20 | 2028-04-16 | 1.6.3 | M5: Проект закрыт |

### Ж-03. Основные этапы

| Этап | ID задачи | Дата | Описание |
|------|-----------|------|----------|
| M1 | 1.1.2 | 2027-01-09 | Участок приобретен и доступен для строительства |
| M2 | 1.2.8 | 2027-07-11 | Строительная лицензия получена от муниципалитета |
| M3 | 1.4.1 | 2027-11-28 | Конструкция обоих корпусов завершена |
| M4 | 1.6.3 | 2028-03-26 | Ввод в производство: начало реальных операций |
| M5 | 1.6.4 | 2028-04-16 | Проект сдан и закрыт административно |

### Ж-04. Критический путь

```
1.1.1 Изучение нормативы → 1.1.4 Функциональные требования →
1.2.1 Архитектурный дизайн → 1.2.8 Лицензии и разрешения →
1.4.1 Фундамент и конструкция → 1.4.3 Технические коммуникации →
1.4.4 Монтаж стеллажей → 1.5.1 Испытания коммуникаций →
1.5.6 Ввод в эксплуатацию вхолостую → 1.6.1 Обучение персонала →
1.6.4 Сдача и закрытие
```

**Продолжительность критического пути:** приблизительно 17 месяцев.  
**Запас на непредвиденные обстоятельства:** ~1 месяц в рамках 18 месяцев, запланированных.

---

## Чеклист раздела 06_05 — Приложения

- [x] Приложение А: Диаграммы и схемы (10 диаграмм D-01 до D-10)
- [x] Приложение Б: Таблицы оборудования (AGV, погрузчики, тележки, конвейеры, RFID, весы, датчики, серверы, сеть)
- [x] Приложение В: Таблицы прослеживаемости ГОСТ (12 стандартов, 95 связей, сводка по стандарту)
- [x] Приложение Г: Детальный бюджет (базовая стоимость, цены себестоимости/продажи, денежный поток, резерв рисков)
- [x] Приложение Д: Матрица рисков (28 рисков, 6 категорий, количественный анализ, планы снижения)
- [x] Приложение Е: Полная WBS (6 фаз, 42 задачи, результаты, зависимости)
- [x] Приложение Ж: Полный Gantt (18 месяцев, список задач, этапы M1-M5, критический путь)
- [x] Чеклист раздела

---

*Приложения оформлены в соответствии с ГОСТ 7.32-2017 "Отчет о научно-исследовательской работе. Структура и правила оформления".*
