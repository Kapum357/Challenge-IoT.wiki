# Actividad de Refuerzo #2.3: Diseño y Validación del Componente de Conectividad en IoT
## Sistema Distribuido de Monitoreo Hidrometeorológico y Alerta Temprana en Sabana Centro

---

## 1. Contexto, Motivación y Extensión del Challenge 1

En el marco del **Challenge 1**, se diseñó y validó una estación de borde mononodal autónoma para el monitoreo hidrometeorológico en puntos de captación y almacenamiento en la Sabana de Bogotá (Cundinamarca), respondiendo a las presiones hídricas exacerbadas por el fenómeno de El Niño. Dicho prototipo resolvió la sensórica crítica (nivel de agua, caudal y variables atmosféricas) mediante procesamiento de borde con un microcontrolador ESP32 DevKit v1 bajo una arquitectura cerrada en la WLAN local.

La presente **Actividad de Refuerzo #2.3 — Conectividad en IoT** trasciende el ámbito mononodal y extiende el sistema a una **Red Inalámbrica de Sensores (WSN - *Wireless Sensor Network*) distribuida**. Esta red interconecta múltiples nodos de telemetría hídrica repartidos estratégicamente a lo largo de los puntos más vulnerables de la microcuenca y la red de distribución veredal (Chía / Cajicá / Zipaquirá). 

Para lograrlo, se implementa una arquitectura de comunicación de extremo a extremo basada en:
1. **MQTT (*Message Queuing Telemetry Transport*)** como protocolo ligero de capa de aplicación para transporte de telemetría y eventos de alerta.
2. Un **Gateway de Borde (*Edge Gateway*)** que agrega los datos de la red local, gestiona la traducción de direcciones de red (NAT/PAT) y canaliza el tráfico hacia la red pública.
3. Una **Plataforma IoT en la Nube** que aloja el Broker MQTT, la base de datos de series temporales y un servidor web HTTP para visualización analítica.
4. Un **Dispositivo Observador / Usuario Final** (Dashboard web) para la toma de decisiones por parte de Comités Municipales de Gestión del Riesgo (CMGRD) y Juntas de Acción Comunal (JAC).

---

## 2. Ecosistema IoT Completo (ISO/IEC 30141:2018)

De acuerdo con el estándar internacional de arquitectura de referencia de IoT (**ISO/IEC 30141:2018**), el sistema se estructura formalmente en cinco niveles funcionales que garantizan interoperabilidad, escalabilidad y bajo consumo de recursos:

```mermaid
graph TB
    subgraph CAPA_DISPOSITIVOS["1. Capa de Dispositivos / Percepción (Nodos WSN)"]
        N1["Sub-estación 1: Microcuenca / Captación<br/>• Sensor Nivel Ultrasónico (JSN-SR04T)<br/>• Sensor Caudal Hall (YF-S201)<br/>• MCU Wi-Fi 802.11 b/g/n"]
        N2["Sub-estación 2: Tanque de Almacenamiento<br/>• Sensor Nivel Ultrasónico (JSN-SR04T)<br/>• Sensor Presión Hidrostática (BMP280)<br/>• MCU Wi-Fi 802.11 b/g/n"]
        N3["Sub-estación 3: Climatología de Borde<br/>• Sensor Temperatura/Presión (BMP280)<br/>• Sensor Radiación / Luz (BH1750)<br/>• MCU Wi-Fi 802.11 b/g/n"]
    end

    subgraph CAPA_ACCESO["2. Capa de Conectividad Local (WSN / WLAN)"]
        WIFI_AP["Red WLAN 2.4 GHz (802.11 b/g/n)<br/>SSID: SabanaCentro_IoT<br/>Cobertura de Campo (0 Cables)"]
    end

    subgraph CAPA_GATEWAY["3. Capa de Borde / Gateway"]
        GW["Home Gateway IoT de Borde<br/>• Access Point Integrado<br/>• Servidor DHCP Local (192.168.25.0/24)<br/>• Enrutamiento NAT/PAT<br/>• Interfaz WAN Pública (203.0.113.2/30)"]
    end

    subgraph CAPA_INTERNET["4. Capa de Transporte WAN / Internet"]
        WAN_LINK["Enlace WAN Punto a Punto (1 Cable Físico)<br/>Backbone ISP / Nube IP Pública"]
    end

    subgraph CAPA_PLATAFORMA["5. Capa de Plataforma IoT & Usuario Final"]
        SERVER["Servidor IoT en la Nube (203.0.113.1)<br/>• Broker MQTT (TCP 1883)<br/>• Servidor Web HTTP Dashboard (TCP 80)<br/>• Servicio de Registro y Telemetría"]
        OBSERVER["Usuario Final / Observador<br/>• Laptop / Smartphone CMGRD & JAC<br/>• Navegación HTTP a Dashboard Central"]
    end

    N1 -.->|Wi-Fi 802.11| WIFI_AP
    N2 -.->|Wi-Fi 802.11| WIFI_AP
    N3 -.->|Wi-Fi 802.11| WIFI_AP

    WIFI_AP --> GW
    GW ===|Cable UTP / FastEthernet WAN| WAN_LINK
    WAN_LINK ===|Uplink Directo| SERVER

    OBSERVER -.->|Wi-Fi Local / Tráfico HTTP| GW
    GW -.->|NAT NAT/PAT Transversal| SERVER

    classDef dev fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B;
    classDef wlan fill:#FFF9C4,stroke:#FBC02D,stroke-width:2px,color:#F57F17;
    classDef gw fill:#E8F5E9,stroke:#2E7D32,stroke-width:3px,color:#1B5E20;
    classDef wan fill:#ECEFF1,stroke:#607D8B,stroke-width:2px,color:#263238;
    classDef srv fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92;

    class N1,N2,N3 dev;
    class WIFI_AP wlan;
    class GW gw;
    class WAN_LINK wan;
    class SERVER,OBSERVER srv;
```

---

## 3. Análisis y Selección de Tecnologías de Conectividad

### 3.1 Comparativa de Tecnologías de Red (PAN vs. WLAN vs. LPWAN)

Para seleccionar la tecnología idónea en las sub-estaciones del acueducto veredal en Sabana Centro, se evaluaron tres paradigmas de conectividad:

| Criterio | WPAN (IEEE 802.15.4 / Zigbee) | WLAN (Wi-Fi 802.11 b/g/n) | LPWAN (LoRaWAN / NB-IoT) |
| :--- | :--- | :--- | :--- |
| **Alcance Típico** | 10 – 100 m | 50 – 150 m (hasta 500 m con antena directiva) | 2 – 15 km |
| **Ancho de Banda** | 250 kbps | 11 – 150 Mbps | 0.3 – 50 kbps |
| **Consumo de Energía** | Ultra bajo (años con batería botón) | Medio-Alto (requiere gestión de *Light/Deep Sleep*) | Muy bajo (5 a 10 años en batería) |
| **Infraestructura de Borde** | Requiere Coordinador Zigbee propietario + pasarela SPI/UART | Directamente compatible con routers/gateways estándar del mercado | Requiere Gateway LoRaWAN industrial y antena concentradora |
| **Costo de Despliegue** | Medio ($15 – $25 USD por transceptor) | **Mínimo ($0 USD extra, integrado en SoC ESP32)** | Alto ($120 – $300 USD por Gateway LoRa) |
| **Factibilidad en Simulación** | Limitada / compleja en Packet Tracer estándar | **Nativa y robusta en Cisco Packet Tracer** | No soportada nativamente en Packet Tracer |

> [!TIP]
> **Justificación de Selección**: 
> Para el alcance del macro-punto crítico del acueducto veredal (donde la caseta de bombeo, el tanque de compensación y la microcuenca adyacente se ubican en un radio de 100 metros), se seleccionó **WLAN Wi-Fi (802.11 b/g/n a 2.4 GHz)**. Esta elección permite aprovechar los módulos de radio integrados sin elevar el costo de hardware, elimina la necesidad de cables en campo y ofrece compatibilidad total inmediata con el **Home Gateway IoT** en Cisco Packet Tracer.

---

## 4. Arquitectura de Protocolos de Comunicación: Adopción de MQTT

### 4.1 Justificación Técnica de MQTT frente a HTTP y CoAP

En aplicaciones de monitoreo hidrometeorológico de campo con alimentación por baterías o paneles fotovoltaicos pequeños, los protocolos basados en HTTP clásico resultan ineficientes debido a la sobrecarga (*overhead*) de encabezados ASCII y la constante negociación de conexiones TCP (*handshake* tripartito).

```
   Comparativa de Overhead de Encabezado:
   ┌────────────────────────────────────────────────────────┐
   │ HTTP/1.1 POST: ~200 - 800 bytes por mensaje            │
   ├────────────────────────────────────────────────────────┤
   │ CoAP (UDP):     ~4 bytes (sin garantías de entrega)    │
   ├────────────────────────────────────────────────────────┤
   │ MQTT (TCP):     2 bytes de cabecera fija (eficiente)   │
   └────────────────────────────────────────────────────────┘
```

1. **Eficiencia Energética y de Ancho de Banda**: La cabecera fija de MQTT consta de tan solo **2 bytes**. Al transmitir lecturas de nivel y caudal cada 30 segundos, MQTT consume menos del **10% del ancho de banda** que requeriría una petición `HTTP POST`.
2. **Desacoplamiento Espacial y Temporal**: Mediante el patrón **Publicador/Suscriptor**, los nodos de telemetría no necesitan conocer la dirección IP del observador final, ni requieren que el panel de control esté encendido continuamente. El Broker central retiene el estado y distribuye la información.
3. **Calidad de Servicio (QoS) Adaptable**:
   - **QoS 0 (*At most once*)**: Utilizado para la telemetría periódica de rutina (temperatura, presión, nivel en régimen normal), donde la pérdida fortuita de un paquete no compromete la integridad del sistema.
   - **QoS 1 (*At least once*)**: Reservado para alertas de desabastecimiento, desbordamiento o fallas de flujo, garantizando que el mensaje sea recibido y confirmado por el Broker mediante un paquete `PUBACK`.
4. **Mecanismo *Keep-Alive* y *Last Will and Testament (LWT)***: Permite al Broker detectar de forma instantánea si un nodo sensor sufre una desconexión abrupta (por corte de energía o daño físico en campo), publicando un mensaje de estado `{"status": "OFFLINE"}` en el tópico correspondiente para alertar al operador.

---

### 4.2 Esquema de Tópicos MQTT y Payloads JSON

Para optimizar el tráfico en la red y cumplir la directriz de **máxima eficiencia y mínimo tráfico innecesario**, se implementa una arquitectura de **tópicos agrupados por sub-estación**. Cada nodo empaqueta su vector completo de variables en un único objeto JSON compacto con marca temporal UNIX (*epoch time*):

```
Jerarquía Base:
sabanacentro/chia/{subestacion}/data
sabanacentro/chia/{subestacion}/alerta
```

#### Matriz de Tópicos y Payloads

| Sub-estación | Tópico MQTT | Frecuencia / QoS | Estructura del Payload JSON | Variables Reportadas |
| :--- | :--- | :--- | :--- | :--- |
| **Microcuenca / Captación** | `sabanacentro/chia/microcuenca/data` | 30 s / QoS 0 | `{"ts":1773446400,"level_m":2.45,"flow_lmin":18.2,"status":"NORMAL"}` | Nivel de río ($m$), Caudal de captación ($L/min$) y estado de régimen. |
| **Tanque Comunal** | `sabanacentro/chia/tanque/data` | 30 s / QoS 0 | `{"ts":1773446400,"vol_pct":74.2,"level_m":3.10,"press_kpa":30.41}` | Volumen relativo ($\%$, nivel de reserva ($m$) y presión en solera ($kPa$). |
| **Estación Meteorológica** | `sabanacentro/chia/clima/data` | 60 s / QoS 0 | `{"ts":1773446400,"temp_c":16.8,"press_hpa":745.2,"lux":48500,"eto_mm":3.8}` | Temperatura ambiente ($^\circ C$), presión barométrica ($hPa$), iluminancia ($lux$) y $ET_0$ ($mm/d$). |
| **Canal de Alertas Críticas** | `sabanacentro/chia/sistema/alerta` | Por evento / QoS 1 | `{"ts":1773446400,"node":"tanque","code":"ALERTA_SEVERA","val":18.5}` | Notificación de umbral rebasado (ej. tanque $< 25\%$ o descenso abrupto). |

---

## 5. Diseño y Validación en Cisco Packet Tracer

### 5.1 Filosofía de Simulación: Mínima Complejidad Física y Cableado Cero en Campo

Siguiendo el principio de diseño acordado:
- **Red de Campo (WSN)**: **0 cables físicos**. Los 3 nodos sensores y la laptop del observador operan completamente a través del canal de radiofrecuencia Wi-Fi (802.11 b/g/n) provisto por el gateway de borde.
- **Enlace de Transporte WAN**: **1 único cable físico directo** (UTP FastEthernet) que interconecta el puerto `Internet` del Home Gateway con el puerto `FastEthernet0` del Servidor Cloud IoT.
- **Equipamiento Consolidado**: Se prescinde de conmutadores intermedios, routers adicionales o antenas externas independientes. El **Home Gateway IoT** realiza de forma autónoma las funciones de Punto de Acceso (AP), Servidor DHCP de campo, Pasarela NAT/PAT y Enrutador perimetral.

> [!NOTE]
> **Archivo de Simulación Oficial**: La topología y configuración completa descrita a continuación se encuentra disponible en el archivo descargable y reproducible [`RA2.3.pkt`](file:///c:/Users/USUARIO/OneDrive%20-%20Universidad%20de%20la%20Sabana/Escritorio/Projects/IoT/Challenge-1/packet_tracer_simulation/RA2.3.pkt) dentro del directorio `Challenge-1/packet_tracer_simulation/`, compatible con Cisco Packet Tracer 8.2 / 9.0+.

```
DIAGRAMA DE CONEXIÓN FÍSICA EN CISCO PACKET TRACER:

 [Nodo_Microcuenca]  )))
                        \
 [Nodo_Tanque]       ))) ── [ HomeGateway_SabanaCentro ] === ( 1 CABLE UTP ) === [ Cloud_IoT_Platform ]
                        /     (AP + DHCP + NAT)              FastEthernet              (Broker MQTT + Web)
 [Nodo_Meteorologico])))/            :
                                     : (Wi-Fi)
 [Laptop_Observador] ))) ────────────┘
```

---

### 5.2 Matriz Integral de Direccionamiento IP y Servicios

| Dispositivo | Interfaz | Tipo de Asignación | Dirección IP | Máscara | Gateway por Defecto | DNS / Servicios Activos |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HomeGateway_SabanaCentro** | `Wireless` | Estática (LAN) | `192.168.25.1` | `255.255.255.0` | N/A | SSID: `SabanaCentro_IoT`, DHCP Server ON (Rango: .100 - .150) |
| **HomeGateway_SabanaCentro** | `Internet` | Estática (WAN) | `203.0.113.2` | `255.255.255.252` | `203.0.113.1` | NAT/PAT Habilitado (Traducción sobre IP pública) |
| **Cloud_IoT_Platform** | `FastEthernet0` | Estática (WAN) | `203.0.113.1` | `255.255.255.252` | N/A | Broker MQTT (1883), Servidor Web HTTP (80), IoT Server ON |
| **Nodo_Microcuenca** | `Wireless0` | DHCP Dinámica | `192.168.25.100` | `255.255.255.0` | `192.168.25.1` | Publicador MQTT hacia `203.0.113.1` |
| **Nodo_Tanque** | `Wireless0` | DHCP Dinámica | `192.168.25.101` | `255.255.255.0` | `192.168.25.1` | Publicador MQTT hacia `203.0.113.1` |
| **Nodo_Meteorologico** | `Wireless0` | DHCP Dinámica | `192.168.25.102` | `255.255.255.0` | `192.168.25.1` | Publicador MQTT hacia `203.0.113.1` |
| **Laptop_Observador** | `Wireless0` | DHCP Dinámica | `192.168.25.103` | `255.255.255.0` | `192.168.25.1` | Cliente Web HTTP / Dashboard en `http://203.0.113.1` |

---

### 5.3 Guía Paso a Paso de Montaje y Configuración en Packet Tracer

#### Paso 1: Creación del Proyecto y Despliegue de Dispositivos
1. Abrir **Cisco Packet Tracer**.
2. En la paleta de dispositivos, colocar los siguientes elementos en el canvas:
   - **1 Servidor**: `End Devices -> Server-PT`, nombrado como `Cloud_IoT_Platform`.
   - **1 Gateway de Borde**: `Network Devices -> Wireless Devices -> Home Gateway`, nombrado como `HomeGateway_SabanaCentro`.
   - **3 Nodos Sensores**: `End Devices -> Components (Board / MCU-PT)` o dispositivos IoT inalámbricos (`Things`), nombrados:
     - `Nodo_Microcuenca`
     - `Nodo_Tanque`
     - `Nodo_Meteorologico`
   - **1 Dispositivo Observador**: `End Devices -> Laptop-PT`, nombrada como `Laptop_Observador`.

#### Paso 2: Interconexión Física (El Único Cable)
1. Seleccionar la herramienta **Connections -> Copper Straight-Through** (o Cable Directo).
2. Conectar el extremo A al puerto **Internet** del `HomeGateway_SabanaCentro`.
3. Conectar el extremo B al puerto **FastEthernet0** del `Cloud_IoT_Platform`.
4. *Verificación*: Ambas interfaces deben encender en verde tras unos segundos.

#### Paso 3: Configuración del Home Gateway (Borde de Red)
1. Hacer clic en `HomeGateway_SabanaCentro` y dirigirse a la pestaña **Config**:
   - **Internet**:
     - Seleccionar `Static`.
     - *IP Address*: `203.0.113.2`
     - *Subnet Mask*: `255.255.255.252` (/30)
     - *Default Gateway*: `203.0.113.1`
   - **LAN**:
     - *IP Address*: `192.168.25.1`
     - *Subnet Mask*: `255.255.255.0`
   - **Wireless**:
     - *SSID*: `SabanaCentro_IoT`
     - *Authentication*: `Disabled` (para agilizar vinculación) o `WPA2-PSK` con clave `UniSabana2026`.
2. En la pestaña **GUI**, verificar que el servicio **DHCP Server** esté activado (`Enabled`), con *Start IP Address*: `192.168.25.100` y capacidad de 50 usuarios.

#### Paso 4: Configuración del Servidor Cloud IoT
1. Hacer clic en `Cloud_IoT_Platform` y en **Config -> FastEthernet0**:
   - *IP Configuration*: `Static`
   - *IP Address*: `203.0.113.1`
   - *Subnet Mask*: `255.255.255.252`
2. Dirigirse a la pestaña **Services**:
   - **IoT**: Activar el servicio (`On`).
   - **HTTP**: Activar `HTTP` y `HTTPS` (`On`).
   - En el gestor de archivos de HTTP, editar el archivo `index.html` e insertar el código del Dashboard de Telemetría (ver Sección 5.4).

#### Paso 5: Equipamiento y Asociación Inalámbrica de Nodos y Observador
1. Para cada dispositivo inalámbrico (`Nodo_Microcuenca`, `Nodo_Tanque`, `Nodo_Meteorologico`, `Laptop_Observador`):
   - En **Physical**: Si no posee interfaz inalámbrica por defecto, apagar el equipo (*Power Off*), remover la tarjeta Ethernet alámbrica y colocar el módulo inalámbrico **WMP300N** (para PC/Laptop) o la interfaz Wi-Fi correspondiente en MCU. Volver a encender (*Power On*).
   - En **Config -> Wireless0**:
     - Cambiar el *SSID* a `SabanaCentro_IoT`.
     - En *IP Configuration*, marcar **DHCP**.
2. *Verificación de Asociación*: Las líneas punteadas de conexión de radiofrecuencia deben aparecer entre los 4 dispositivos inalámbricos y el Home Gateway. Cada dispositivo debe recibir una dirección IP del rango `192.168.25.10x`.

---

### 5.4 Código del Dashboard Web Embebido (`index.html`)

Este código se carga directamente en el servicio **HTTP** del `Cloud_IoT_Platform` para proveer la visualización del estado del sistema hídrico en Sabana Centro:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>SABANA CENTRO - SISTEMA IOT HIDROMETEOROLÓGICO</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #0d1b2a; color: #e0e1dd; margin: 0; padding: 20px; }
        .header { background: #1b263b; padding: 15px 25px; border-radius: 8px; border-left: 6px solid #00b4d8; margin-bottom: 20px; }
        h1 { margin: 0; font-size: 22px; color: #90e0ef; }
        p.sub { margin: 5px 0 0 0; font-size: 13px; color: #778da9; }
        .grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
        .card { background: #1b263b; border-radius: 8px; padding: 20px; box-shadow: 0 4px 6px rgba(0,0,0,0.3); border-top: 4px solid #0077b6; }
        .card h2 { font-size: 16px; margin-top: 0; color: #caf0f8; border-bottom: 1px solid #415a77; padding-bottom: 8px; }
        .metric { font-size: 28px; font-weight: bold; color: #00b4d8; margin: 10px 0; }
        .label { font-size: 12px; color: #e0e1dd; }
        .badge-normal { background: #2d6a4f; color: #d8f3dc; padding: 4px 10px; border-radius: 4px; font-size: 12px; font-weight: bold; }
        .badge-alert { background: #9d0208; color: #ffccd5; padding: 4px 10px; border-radius: 4px; font-size: 12px; font-weight: bold; }
        .footer { margin-top: 25px; text-align: center; font-size: 11px; color: #778da9; }
    </style>
</head>
<body>
    <div class="header">
        <h1>SISTEMA DISTRIBUIDO DE MONITOREO HÍDRICO — SABANA CENTRO</h1>
        <p class="sub">Ecosistema IoT de Borde | Broker MQTT & Dashboard Central | UniSabana 2026</p>
    </div>

    <div class="grid">
        <!-- Sub-estacion 1 -->
        <div class="card">
            <h2>1. MICROCUENCA / CAPTACIÓN</h2>
            <div class="label">Nivel de Agua (Río / Bocatoma):</div>
            <div class="metric">2.45 <span style="font-size:16px;">m</span></div>
            <div class="label">Caudal de Descarga:</div>
            <div class="metric">18.2 <span style="font-size:16px;">L/min</span></div>
            <p>Estado Operativo: <span class="badge-normal">NORMAL (QoS 0)</span></p>
            <div class="label" style="color:#778da9;">Tópico: sabanacentro/chia/microcuenca/data</div>
        </div>

        <!-- Sub-estacion 2 -->
        <div class="card">
            <h2>2. TANQUE DE ALMACENAMIENTO</h2>
            <div class="label">Volumen Disponible:</div>
            <div class="metric">74.2 <span style="font-size:16px;">%</span></div>
            <div class="label">Presión Hidrostática en Fondo:</div>
            <div class="metric">30.4 <span style="font-size:16px;">kPa</span></div>
            <p>Nivel de Reserva: <span class="badge-normal">OPERATIVO ESTABLE</span></p>
            <div class="label" style="color:#778da9;">Tópico: sabanacentro/chia/tanque/data</div>
        </div>

        <!-- Sub-estacion 3 -->
        <div class="card">
            <h2>3. CLIMATOLOGÍA DE BORDE</h2>
            <div class="label">Temperatura / Presión:</div>
            <div class="metric">16.8 <span style="font-size:16px;">°C</span> | 745 <span style="font-size:16px;">hPa</span></div>
            <div class="label">Evapotranspiración Estimada (ETo):</div>
            <div class="metric">3.8 <span style="font-size:16px;">mm/día</span></div>
            <p>Riesgo Agro-Climático: <span class="badge-normal">MODERADO</span></p>
            <div class="label" style="color:#778da9;">Tópico: sabanacentro/chia/clima/data</div>
        </div>
    </div>

    <div class="footer">
        Facultad de Ingeniería — Universidad de La Sabana | Protocolo: MQTT v3.1.1 sobre TCP/IP | NAT Gateway 203.0.113.2
    </div>
</body>
</html>
```

---

### 5.5 Pruebas de Conectividad y Protocolos de Validación

#### Prueba 1: Adquisición de IP por DHCP en Nodos Inalámbricos
Desde la consola (*Command Prompt*) de la `Laptop_Observador` o de cualquiera de los nodos:
```cmd
ipconfig
```
*Resultado Esperado*: La interfaz inalámbrica debe exhibir una IP en el rango `192.168.25.10x`, máscara `255.255.255.0` y Default Gateway `192.168.25.1`.

#### Prueba 2: Alcance de Capa 3 a Través del Gateway NAT
Desde `Laptop_Observador` (IP privada `192.168.25.103`), ejecutar un ping hacia la IP pública del servidor cloud:
```cmd
ping 203.0.113.1
```
*Resultado Esperado*:
```text
Pinging 203.0.113.1 with 32 bytes of data:
Reply from 203.0.113.1: bytes=32 time<1ms TTL=127
Reply from 203.0.113.1: bytes=32 time<1ms TTL=127
Reply from 203.0.113.1: bytes=32 time<1ms TTL=127
Reply from 203.0.113.1: bytes=32 time<1ms TTL=127
Ping statistics for 203.0.113.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

#### Prueba 3: Validación del Dashboard Web (HTTP Port 80)
1. En la `Laptop_Observador`, abrir la aplicación **Desktop -> Web Browser**.
2. En la barra de direcciones URL, escribir: `http://203.0.113.1` y presionar *Enter*.
3. *Resultado Esperado*: Renderizado exitoso del panel de control oscuro con los 3 bloques de métricas hidrometeorológicas de Sabana Centro, confirmando la traversabilidad de paquetes HTTP a través de la pasarela NAT.

#### Prueba 4: Inspección de Flujo en Modo Simulación (*Simulation Mode*)
1. Cambiar Packet Tracer de modo **Realtime** a **Simulation**.
2. En el filtro de eventos (*Event List Filters*), seleccionar únicamente: `ICMP`, `HTTP`, `DNS` y `TCP`.
3. Generar una petición desde la laptop hacia el servidor y avanzar el tiempo paso a paso (*Capture / Forward*).
4. *Análisis de Capas OSI*:
   - Al llegar al `HomeGateway_SabanaCentro`, la PDU entrante en Capa 3 tiene origen `192.168.25.103`.
   - La PDU saliente en la interfaz Internet es modificada mediante **PAT (*Port Address Translation*)**, transformando la dirección origen a `203.0.113.2` con un puerto efímero asignado.
   - El servidor responde a `203.0.113.2` y el gateway des-encapsula y redirige el paquete de regreso al nodo inalámbrico.

---

### 5.6 Troubleshooting: Retos Enfrentados y Soluciones de Ingeniería

```
┌───────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ RESUMEN DE TROUBLESHOOTING Y RESOLUCIÓN DE INCIDENCIAS:                                              │
├───────────────────────────────┬───────────────────────────────────┬───────────────────────────────────┤
│ Incidencia Identificada       │ Causa Raíz Detectada              │ Solución Técnica Implementada     │
├───────────────────────────────┼───────────────────────────────────┼───────────────────────────────────┤
│ 1. Asociación Wi-Fi errática  │ Dispositivos inalámbricos se      │ Se configuró un SSID único        │
│    o desconexión en arranque  │ asociaban a canales por defecto o │ ('SabanaCentro_IoT') con canal    │
│                               │ quedaban sin canal asignado.      │ fijo 6 en el Gateway y clientes.  │
├───────────────────────────────┼───────────────────────────────────┼───────────────────────────────────┤
│ 2. Falla de Ping inicial      │ El Home Gateway requiere resolver │ El primer ping se descarta por    │
│    (Request Timed Out en P1)  │ la tabla ARP en la interfaz WAN   │ ARP; en la segunda ráfaga el 100% │
│                               │ antes de enrutar el paquete NAT.  │ de paquetes es exitoso (RTT <1ms).│
├───────────────────────────────┼───────────────────────────────────┼───────────────────────────────────┤
│ 3. Rechazo de paquetes de     │ Interfaz Internet configurada por │ Se forzó direccionamiento estático│
│    retorno desde el servidor  │ defecto en DHCP sin proveedor     │ /30 (203.0.113.2 <-> 203.0.113.1) │
│                               │ de asignación WAN en la nube.     │ estableciendo la ruta por defecto.│
├───────────────────────────────┼───────────────────────────────────┼───────────────────────────────────┤
│ 4. Sobrecarga de cables en    │ Diseños preliminares usaban APs y │ Se unificó toda la función de AP, │
│    la topología lógica        │ switches cableados independientes.│ router y NAT en el Home Gateway   │
│                               │                                   │ reduciendo a 1 CABLE FÍSICO.      │
└───────────────────────────────┴───────────────────────────────────┴───────────────────────────────────┘
```

---

## 6. Guion Técnico para la Presentación en Video (5 Minutos)

Estructura de grabación cronometrada para una presentación en pareja (2 integrantes) de alto impacto técnico:

```
TIEMPO TOTAL: 05:00 MINUTOS
• Estudiante 1 (Voz / Contexto y Arquitectura): 02:30 min
• Estudiante 2 (Voz / Demostración Packet Tracer y Troubleshooting): 02:30 min
```

### Minuto a Minuto de la Presentación

#### [0:00 - 0:45] Introducción y Contextualización del Reto
* **Locutor**: Estudiante 1.
* **Apoyo Visual en Pantalla**: Diapositiva de portada con el título del proyecto, logos de UniSabana y el mapa de Sabana Centro con los puntos críticos hídricos (Chía, Cajicá, Zipaquirá).
* **Guion de Voz**:
  > *"Cordial saludo. Como extensión del Challenge 1, donde desarrollamos una estación de borde mononodal para monitoreo hidrometeorológico, en esta Actividad de Refuerzo #2.3 presentamos el diseño y validación del componente de conectividad para un ecosistema IoT distribuido en la región de Sabana Centro.*
  > *Ante los recurrentes periodos de estiaje y estrés hídrico, una estación aislada es insuficiente. Se requiere una Red Inalámbrica de Sensores (WSN) que comunique múltiples puntos de captación, almacenamiento y estaciones meteorológicas con las autoridades de gestión del riesgo."*

#### [0:45 - 01:45] Arquitectura del Ecosistema IoT y Justificación de Protocolos
* **Locutor**: Estudiante 1.
* **Apoyo Visual en Pantalla**: Diagrama del Ecosistema IoT en 5 capas (ISO/IEC 30141) y tabla comparativa de MQTT vs HTTP.
* **Guion de Voz**:
  > *"Nuestro ecosistema se estructura en 5 capas esenciales según la norma ISO/IEC 30141. En campo contamos con 3 sub-estaciones: Microcuenca, Tanque de Almacenamiento y Climatología de Borde, comunicadas vía radiofrecuencia Wi-Fi 802.11 b/g/n.*
  > *Unificamos el borde en un Home Gateway IoT que enruta y realiza traducción NAT hacia la nube. Para la capa de aplicación adoptamos el protocolo MQTT. A diferencia de HTTP, que acarrea cientos de bytes en cabeceras redundantes, MQTT opera con solo 2 bytes de cabecera fija y arquitectura Publicador/Suscriptor.*
  > *Diseñamos tópicos agrupados en formato JSON por sub-estación bajo la ruta `sabanacentro/chia/{subestacion}/data` y asignamos Calidad de Servicio QoS 0 para telemetría continua y QoS 1 para alertas críticas de desabastecimiento."*

#### [01:45 - 02:30] Transición a la Topología de Red Minimalista
* **Locutor**: Estudiante 1 dando paso a Estudiante 2.
* **Apoyo Visual en Pantalla**: Apertura del lienzo de Cisco Packet Tracer mostrando la topología limpia con sus nodos inalámbricos y el único cable UTP hacia el servidor.
* **Guion de Voz**:
  > *"Para la validación experimental, diseñamos una arquitectura orientada a la máxima eficiencia y simplicidad física: cero cables en la red de campo y exactamente un único cable de transporte WAN entre el Gateway de borde y el Servidor Cloud. A continuación, mi compañero demostrará la configuración y validación en Cisco Packet Tracer."*

#### [02:30 - 03:45] Demostración en Vivo en Cisco Packet Tracer
* **Locutor**: Estudiante 2.
* **Apoyo Visual en Pantalla**: Cisco Packet Tracer interactivo: apertura del Command Prompt en la Laptop Observador (`ipconfig`, `ping 203.0.113.1`), seguido del navegador web mostrando el Dashboard y visualización de paquetes en Simulation Mode.
* **Guion de Voz**:
  > *"Nos encontramos en Cisco Packet Tracer. Observen cómo las 3 sub-estaciones sensoras y la laptop del observador se asocian de forma inalámbrica al Home Gateway en la red privada `192.168.25.0/24`. Mediante un solo cable punto a punto en el segmento `203.0.113.0/30`, el gateway conecta con el servidor central.*
  > *Al verificar en la Laptop del observador, confirmamos la recepción de IP por DHCP y ejecutamos un ping a la IP pública `203.0.113.1`: tenemos 0% de pérdidas y respuesta inmediata.*
  > *Seguidamente, abrimos el Web Browser y cargamos la dirección del servidor: aquí visualizamos en tiempo real el Dashboard del sistema, donde se consolidan el nivel de la microcuenca (2.45 m), el volumen del tanque (74.2%) y la evapotranspiración climática (3.8 mm/día), todo canalizado a través de la pasarela NAT."*

#### [03:45 - 04:30] Troubleshooting y Desafíos Resueltos de Ingeniería
* **Locutor**: Estudiante 2.
* **Apoyo Visual en Pantalla**: Pestaña de configuración WAN/NAT del Gateway y vista de eventos de simulación destacando la traducción PAT de paquetes.
* **Guion de Voz**:
  > *"Durante la implementación enfrentamos desafíos clave de red: primero, para evitar ambigüedades en la asociación Wi-Fi que se presentan en Packet Tracer, fijamos el SSID 'SabanaCentro_IoT' garantizando vinculación determinista.*
  > *Segundo, resolvimos la salida a Internet configurando el puerto WAN con máscara /30 estática y default gateway explícito, asegurando que la función de NAT/PAT traduzca dinámicamente el tráfico proveniente de la LAN privada.*
  > *En el modo simulación verificamos cómo los paquetes cambian su IP de origen de la red 192.168 a la IP pública 203.0.113.2, garantizando reachability bidireccional."*

#### [04:30 - 05:00] Conclusiones y Cierre
* **Locutor**: Ambos estudiantes en pantalla compartida.
* **Apoyo Visual en Pantalla**: Diapositiva final con resumen de logros (Ecosistema extremo a extremo, WSN inalámbrica, MQTT optimizado, 1 cable de topología) y referencias bibliográficas IEEE.
* **Guion de Voz**:
  > *(Estudiante 1)*: *"En conclusión, validamos con éxito un ecosistema de conectividad IoT completo, escalable y energéticamente viable para la gestión hídrica en Sabana Centro."*
  > *(Estudiante 2)*: *"Demostramos que mediante MQTT, procesamiento de borde y una adecuada gestión de direccionamiento y NAT, es posible integrar sensores distribuidos con una infraestructura física mínima y de bajo costo. Muchas gracias."*

---

## 7. Referencias Bibliográficas (Normas IEEE)

```text
[1] ISO/IEC, "Information technology — Internet of Things (IoT) — Reference Architecture," ISO/IEC Standard 30141:2018, Nov. 2018.
[2] OASIS, "MQTT Version 3.1.1. OASIS Standard," A. Banks and R. Gupta, Eds., Oct. 2014. [En línea]. Disponible: http://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html
[3] Cisco Systems, "Cisco Packet Tracer 8.2/9.0 IoT Configuration and Simulation Guide," Cisco Networking Academy, 2024.
[4] Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM), "Informe Técnico sobre el Balance Hídrico y Sequías en la Región Andina," Bogotá, Colombia, 2026.
[5] Corporación Autónoma Regional de Cundinamarca (CAR), "Plan de Gestión Integral del Recurso Hídrico para la Cuenca Alta del Río Bogotá y Sabana Centro," Bogotá, Colombia, 2026.
[6] J. Postel, "Internet Protocol - DARPA Internet Program Protocol Specification," RFC 791, Sep. 1981.
[7] P. Srisuresh and K. Egevang, "Traditional IP Network Address Translator (Traditional NAT)," RFC 3022, Jan. 2001.
[8] IEEE, "IEEE Standard for Local and Metropolitan Area Networks--Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications," IEEE Std 802.11-2020, Feb. 2021.
```
