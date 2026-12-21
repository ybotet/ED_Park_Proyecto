# Capítulo 1 — Descripción del ED Park (objeto virtual) (Español)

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

## 1.6. Checklist del capítulo

- [x] Identificación del objeto (nombre, ubicación, tipo, superficie, estructura)
- [x] Distribución física por zonas (tabla de 7 zonas)
- [x] Flujos operativos diarios (recepción, almacenamiento, picking, expedición)
- [x] Experiencia del cliente (portal, app, integración ERP/TMS)
- [x] Restricciones y supuestos del objeto
- [x] Coherencia con Fase 2 (03_Fase_2_Diseno_Tecnico/03_01 y 03_02)

---

*Capítulo elaborado conforme a ГОСТ 7.32-2017 "Отчет о научно-исследовательской работе. Структура и правила оформления".*
