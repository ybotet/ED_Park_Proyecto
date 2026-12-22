# 05_03 - Cronograma Gantt - Proyecto ED Park

## Objetivo de la sección

Definir el cronograma maestro del proyecto ED Park mediante un diagrama de Gantt que visualice la secuencia temporal de todas las tareas, sus duraciones, dependencias, hitos y la ruta crítica. Establece un plazo total de 445 días (02.11.2026 – 14.07.2028) como referencia de planificación y control del proyecto. Coherente con el WBS (05_02) y el Pasaporte del Proyecto (05_01).

---

## 1. Fases del proyecto (445 días)

| Fase       | Código | Duración | Periodo estimado       | Costo (₽)    | Objetivo                                  |
| ---------- | ------ | -------- | ---------------------- | ------------ | ----------------------------------------- |
| Análisis   | 1.1    | 60 días   | 02.11.2026 – 22.01.2027 | 950,080      | Requisitos, normativa, suelo y viabilidad |
| Diseño     | 1.2    | 150 días  | 25.01.2027 – 20.08.2027 | 16,372,800   | Arquitectura, ingeniería, licencias       |
| Desarrollo | 1.3    | 115 días  | 28.12.2026 – 04.06.2027 | 60,748,200   | Adquisiciones, WMS, sistemas              |
| Montaje    | 1.4    | 170 días  | 23.08.2027 – 14.04.2028 | 9,055,840    | Construcción e instalación de naves       |
| Pruebas    | 1.5    | 60 días   | 21.02.2028 – 12.05.2028 | 640,080      | Validación técnica y operativa            |
| Despliegue | 1.6    | 45 días   | 15.05.2028 – 14.07.2028 | 560,000      | Formación, producción y cierre            |
| **Total**  |        | **445 días** | **02.11.2026 – 14.07.2028** | **97,049,000** | |

> **Plazo total planificado:** 445 días (02.11.2026 – 14.07.2028), incluyendo margen de contingencia.

---

## 2. Diagrama de Gantt (Mermaid)

```mermaid
gantt
    title Proyecto ED Park - Cronograma 445 días (02.11.2026 - 14.07.2028)
    dateFormat  YYYY-MM-DD
    axisFormat  %m/%Y
    todayMarker stroke-width:2,stroke:red
    excludes    weekends

    section Análisis
    Normativa            :a1, 2026-11-02, 20d
    Suelo                :a2, 2026-11-02, 50d
    Viabilidad           :a3, after a1, 30d
    Requisitos           :a4, after a1, 20d
    Impacto ambiental    :a5, after a1, 40d

    section Diseño
    Arquitectura         :d1, after a4 a5, 30d
    Estructural          :d2, after d1, 25d
    Instalaciones        :d3, after d1, 25d
    Muelles/patio        :d4, after d1, 15d
    Estanterías          :d5, after d1, 15d
    Oficinas/control     :d6, after d1, 15d
    Seguridad            :d7, after d2 d3, 15d
    Licencias            :crit, d8, after d1 d7, 80d

    section Desarrollo
    Estanterías          :dev1, after d5, 40d
    Carretillas/AGV      :dev2, after d5, 50d
    WMS                  :dev3, after a4, 60d
    Red/comunicaciones   :dev4, after d3, 30d
    Video/accesos        :dev5, after d3, 30d
    Mobiliario           :dev6, after d6, 30d

    section Montaje
    Cimentación          :crit, m1, after d8, 100d
    Pavimentos/muelles   :m2, after m1, 40d
    Inst. técnicas       :crit, m3, after m1, 50d
    Estanterías montaje  :crit, m4, after m1 dev1, 30d
    Oficinas montaje     :m5, after m1 dev6, 30d
    Zona carga AGV       :m6, after m3 dev2, 20d

    section Pruebas
    Inst. técnicas       :crit, p1, after m3, 20d
    Estanterías cap.     :p2, after m4, 10d
    WMS/comunicac.       :crit, p3, after m3 dev3, 20d
    AGV/zona carga       :p4, after m6 p3, 10d
    Seguridad/evac.      :p5, after m5 d7, 10d
    Marcha vacío         :crit, p6, after p1 p3 p4, 10d

    section Despliegue
    Formación            :crit, dp1, after p6, 20d
    Carga inicial        :dp2, after p6, 10d
    Producción           :crit, milestone, dp3, after dp1 dp2, 5d
    Cierre proyecto      :crit, milestone, dp4, after dp3, 20d

    %% Hitos
    M1 Terreno           :milestone, m1_ms, 2027-01-08, 0d
    M2 Licencia          :milestone, m2_ms, 2027-08-20, 0d
    M3 Estructura        :milestone, m3_ms, 2028-01-07, 0d
    M4 Producción        :milestone, m4_ms, 2028-06-16, 0d
    M5 Cierre            :milestone, m5_ms, 2028-07-14, 0d
```

---

## 3. Lista de tareas con detalle

| ID    | Nombre                                           | Duración | Inicio       | Fin          | Predecesoras        | Recursos                              | Hito                            |
| ----- | ------------------------------------------------ | -------- | ------------ | ------------ | ------------------- | ------------------------------------- | ------------------------------- |
| 1.1.1 | Estudio de normativa aplicable                   | 20 días  | 2026-11-02   | 2026-11-27   | —                   | Arquitecto, Gestor administrativo     |                                 |
| 1.1.2 | Selección y adquisición de suelo                 | 50 días  | 2026-11-02   | 2027-01-08   | —                   | Gestor administrativo                 | M1: Terreno adquirido           |
| 1.1.3 | Estudio de viabilidad técnica y económica        | 30 días  | 2026-11-30   | 2027-01-08   | 1.1.1               | Gestor administrativo                 |                                 |
| 1.1.4 | Definición de requisitos funcionales             | 20 días  | 2026-11-30   | 2026-12-25   | 1.1.1               | Gestor administrativo                 |                                 |
| 1.1.5 | Estudio de impacto ambiental                     | 40 días  | 2026-11-30   | 2027-01-22   | 1.1.1               | Gestor administrativo                 |                                 |
| 1.2.1 | Diseño arquitectónico de naves                   | 30 días  | 2027-01-25   | 2027-03-05   | 1.1.4, 1.1.5        | Arquitecto                            |                                 |
| 1.2.2 | Diseño estructural                               | 25 días  | 2027-03-08   | 2027-04-09   | 1.2.1               | Ingeniero estructural                 |                                 |
| 1.2.3 | Diseño de instalaciones                          | 25 días  | 2027-03-08   | 2027-04-09   | 1.2.1               | Ingeniero de instalaciones            |                                 |
| 1.2.4 | Diseño de muelles y patio                        | 15 días  | 2027-03-08   | 2027-03-26   | 1.2.1               | Ingeniero civil                       |                                 |
| 1.2.5 | Diseño de estanterías y almacenamiento           | 15 días  | 2027-03-08   | 2027-03-26   | 1.2.1               | Ingeniero logístico                   |                                 |
| 1.2.6 | Diseño de oficinas y sala de control             | 15 días  | 2027-03-08   | 2027-03-26   | 1.2.1               | Arquitecto                            |                                 |
| 1.2.7 | Memoria de seguridad y salud                     | 15 días  | 2027-04-12   | 2027-04-30   | 1.2.2, 1.2.3        | Coordinador de seguridad              |                                 |
| 1.2.8 | Tramitación de licencias y permisos              | 80 días  | 2027-05-03   | 2027-08-20   | 1.2.1, 1.2.7        | Gestor administrativo                 | M2: Licencia concedida          |
| 1.3.1 | Adquisición de estanterías y equipos             | 40 días  | 2027-03-29   | 2027-05-21   | 1.2.5               | Compras, Ingeniero logístico          |                                 |
| 1.3.2 | Adquisición de carretillas y AGV                 | 50 días  | 2027-03-29   | 2027-06-04   | 1.2.5               | Compras, Ingeniero logístico          |                                 |
| 1.3.3 | Desarrollo e implementación de WMS               | 60 días  | 2026-12-28   | 2027-03-19   | 1.1.4               | Desarrollador software, Consultor WMS |                                 |
| 1.3.4 | Instalación de red y comunicaciones              | 30 días  | 2027-04-12   | 2027-05-21   | 1.2.3               | Ingeniero de sistemas                 |                                 |
| 1.3.5 | Instalación de videovigilancia y accesos         | 30 días  | 2027-04-12   | 2027-05-21   | 1.2.3               | Proveedor seguridad                   |                                 |
| 1.3.6 | Compra de mobiliario y equipamiento oficinas     | 30 días  | 2027-03-29   | 2027-05-07   | 1.2.6               | Compras, RRHH                         |                                 |
| 1.4.1 | Obras de cimentación y estructura                | 100 días | 2027-08-23   | 2028-01-07   | 1.2.8               | Constructor, Ingeniero estructural    | M3: Estructura terminada        |
| 1.4.2 | Instalación de pavimentos y muelles              | 40 días  | 2028-01-10   | 2028-03-03   | 1.4.1               | Constructor, Ingeniero civil          |                                 |
| 1.4.3 | Montaje de instalaciones técnicas                | 50 días  | 2028-01-10   | 2028-03-17   | 1.4.1               | Instalador autorizado                 |                                 |
| 1.4.4 | Montaje de estanterías y zonas de almacenamiento | 30 días  | 2028-01-10   | 2028-02-18   | 1.4.1, 1.3.1        | Montador de estanterías               |                                 |
| 1.4.5 | Montaje de oficinas y sala de control            | 30 días  | 2028-01-10   | 2028-02-18   | 1.4.1, 1.3.6        | Constructor                           |                                 |
| 1.4.6 | Montaje de zona de carga AGV                     | 20 días  | 2028-03-20   | 2028-04-14   | 1.4.3, 1.3.2        | Ingeniero logístico, Electricista     |                                 |
| 1.5.1 | Pruebas de instalaciones técnicas                | 20 días  | 2028-03-20   | 2028-04-14   | 1.4.3               | Ingeniero de instalaciones            |                                 |
| 1.5.2 | Pruebas de estanterías y capacidad de carga      | 10 días  | 2028-02-21   | 2028-03-03   | 1.4.4               | Ingeniero estructural                 |                                 |
| 1.5.3 | Pruebas de WMS y comunicaciones                  | 20 días  | 2028-03-20   | 2028-04-14   | 1.4.3, 1.3.3        | Consultor WMS                         |                                 |
| 1.5.4 | Pruebas de AGV y zona de carga                   | 10 días  | 2028-04-17   | 2028-04-28   | 1.4.6, 1.5.3        | Proveedor AGV                         |                                 |
| 1.5.5 | Pruebas de seguridad y evacuación                | 10 días  | 2028-02-21   | 2028-03-03   | 1.4.5, 1.2.7        | Coordinador de seguridad              |                                 |
| 1.5.6 | Puesta en marcha en vacío                        | 10 días  | 2028-05-01   | 2028-05-12   | 1.5.1, 1.5.3, 1.5.4 | Formador, RRHH                        |                                 |
| 1.6.1 | Formación de personal operativo                  | 20 días  | 2028-05-15   | 2028-06-09   | 1.5.6               | Formador, RRHH                        |                                 |
| 1.6.2 | Carga inicial de mercancía                       | 10 días  | 2028-05-15   | 2028-05-26   | 1.5.6               | Formador, RRHH                        |                                 |
| 1.6.3 | Puesta en producción                             | 5 días   | 2028-06-12   | 2028-06-16   | 1.6.1, 1.6.2        | Director de operaciones               | M4: Producción iniciada         |
| 1.6.4 | Entrega y cierre del proyecto                    | 20 días  | 2028-06-19   | 2028-07-14   | 1.6.3               | Project Manager                       | M5: Proyecto cerrado            |

---

## 4. Hitos principales

| Hito | ID asociado | Fecha estimada | Descripción                                        |
| ---- | ----------- | -------------- | -------------------------------------------------- |
| M1   | 1.1.2       | 2027-01-08     | Terreno adquirido y disponible para obra           |
| M2   | 1.2.8       | 2027-08-20     | Licencia de obras concedida por el ayuntamiento    |
| M3   | 1.4.1       | 2028-01-07     | Estructura de ambas naves terminada                |
| M4   | 1.6.3       | 2028-06-16     | Puesta en producción: inicio de operaciones reales |
| M5   | 1.6.4       | 2028-07-14     | Proyecto entregado y cerrado administrativamente   |

---

## 5. Ruta crítica identificada

La ruta crítica es la secuencia de tareas que determina la duración mínima del proyecto (sin holgura). Cualquier retraso en estas tareas retrasa directamente la fecha de entrega final.

**Ruta crítica:**
```
1.1.1 Estudio normativa → 1.1.4 Requisitos funcionales → 
1.2.1 Diseño arquitectónico → 1.2.8 Licencias y permisos →
1.4.1 Cimentación y estructura → 1.4.3 Instalaciones técnicas →
1.4.4 Montaje estanterías → 1.5.1 Pruebas instalaciones →
1.5.6 Puesta en marcha en vacío → 1.6.1 Formación personal →
1.6.4 Entrega y cierre
```

**Duración de la ruta crítica:** aproximadamente 445 días.  
**Margen de contingencia:** incluido dentro de los 445 días planificados.

Tareas en ruta crítica (marcadas con `crit` en el diagrama): 1.1.2, 1.1.4, 1.2.1, 1.2.8, 1.4.1, 1.4.3, 1.4.4, 1.5.1, 1.5.6, 1.6.1, 1.6.3, 1.6.4.

---

## 6. Checklist de la sección

- [x] Objetivo de la sección definido y alineado con el WBS (05_02)
- [x] Diagrama de Gantt completo en Mermaid con las 6 fases
- [x] Lista de tareas con ID, nombre, duración, inicio, fin, predecesoras, recursos y hito
- [x] Todas las tareas del WBS (1.1.x a 1.6.x) reflejadas en el cronograma
- [x] Ruta crítica identificada y señalada en el diagrama y en el texto
- [x] Hitos principales definidos (M1 a M5) con fechas estimadas actualizadas
- [x] Plazo total de 445 días respetado con margen de contingencia
- [x] Dependencias entre tareas coherentes con el WBS
- [x] Recursos asignados a cada tarea
- [x] Medidas coherentes con el ED Park (5,000 m², 4 muelles, 6 AGV)
- [x] Documento revisado por el Project Manager

---

*Documento generado como parte del expediente de gestión de proyecto del proyecto ED Park - Fase 5: Gestión de Proyecto*
