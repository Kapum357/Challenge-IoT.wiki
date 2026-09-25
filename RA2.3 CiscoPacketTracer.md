# Actividad de Refuerzo #2.3 — Conectividad en IoT: Sistema Distribuido de Monitoreo Hídrico en Sabana Centro
**Diseño, Modelado Experimental en Cisco Packet Tracer (`RA2.3.pkt`) y Validación de Conectividad Extremo a Extremo**

---

## 1. Resumen Ejecutivo y Extensión del Challenge 1

### 1.1 Contexto Regional y Vulnerabilidad Hídrica
Los acueductos veredales y sistemas de captación en la cuenca alta del río Bogotá (provincia de Sabana Centro, Cundinamarca, altitud promedio 2,600 m.s.n.m.) presentan una elevada vulnerabilidad climática ante las temporadas de sequía exacerbadas por el fenómeno de El Niño. Las pérdidas no contabilizadas por evaporación acelerada, descargas no reguladas y fallas en la línea de conducción exigen esquemas de monitoreo continuo.

En el **Challenge 1**, se diseñó y validó experimentalmente un **Nodo IoT Autónomo de Procesamiento en el Borde (*Edge Computing*)** basado en un SoC ESP32 DevKit v1, con un costo de lista de materiales (**BOM**) estrictamente optimizado en donde ningún componente supera el precio del microcontrolador. Dicho nodo ejecutaba corrección termo-acústica del sensor ultrasónico HC-SR04, integración por interrupciones de hardware (ISR) del caudalímetro Hall YF-S201, cálculo astronómico de evapotranspiración de referencia ($ET_0$) mediante el modelo Hargreaves-Samani adaptado a 4.81° N, y una matriz de inferencia de riesgo con histéresis temporal.

### 1.2 Extensión a una Red Inalámbrica de Sensores Distribuida (WSN)
Si bien una estación mononodal ofrece autonomía local total (cero dependencia de servidores externos y visualización mediante LCD 1602A y SPA web en SoftAP), el monitoreo regional de una microcuenca y su red de acueductos comunitarios requiere la articulación coordinada de múltiples puntos geográficos.

La **Actividad de Refuerzo #2.3** trasciende la estación aislada y modela un **Ecosistema IoT Distribuido**, replicando la sensórica en tres subestaciones clave a lo largo del corredor hídrico:
1. **Sub-estación Chía (Bocatoma Río Frío)**: Captación de agua cruda y aforo de caudal en bocatoma.
2. **Sub-estación Cajicá (Reservorio Canelón)**: Almacenamiento regulado y control volumétrico de reservas.
3. **Sub-estación Zipaquirá (Agro-Clima Pantano Redondo)**: Monitoreo microclimático de evaporación y balance hídrico.

La información consolidada en cada nodo es canalizada a través de un gateway de borde y enrutada por una red de transporte pública hacia una plataforma centralizada compuesta por un **Broker MQTT** y un **Servidor Web de Dashboard**.

---

## 2. Arquitectura del Ecosistema IoT de Extremo a Extremo

### 2.1 Desglose Funcional de Capas y Mapeo en la Arquitectura
El diseño del ecosistema responde rigurosamente al marco de referencia arquitectónico internacional **ISO/IEC 30141:2018 (*Information technology — Internet of Things — Reference Architecture*)**. A diferencia de los enfoques mononodales o monolíticos, este estándar define una separación estricta de responsabilidades en **cinco capas funcionales**, asegurando interoperabilidad, ciberseguridad perimetral y escalabilidad regional:

1. **Capa 1: Dispositivos y Percepción (*Sensor & Device Domain*)**:
   - Cada estación de campo (`Nodo_Chia`, `Nodo_Cajica`, `Nodo_Zipaquira`) opera con autonomía de procesamiento local (*Edge Computing*). Los transductores físicos (HC-SR04, Hall YF-S201, BME280) se integran con rutinas de compensación de bajo nivel (ISR de flujo, corrección acústica del eco ultrasónico y motor astronómico $ET_0$).
   - A diferencia de esquemas de telemetría pasiva que transmiten señales crudas, los nodos sintetizan un vector estructurado de datos (`node`, variables hidrométricas y estado de alerta), minimizando el volumen de información inyectado a la red.

2. **Capa 2: Acceso y Conectividad Local (*Network Access Domain*)**:
   - Provee el enlace de radiofrecuencia a 2.4 GHz mediante el protocolo **IEEE 802.11 b/g/n** (SSID: `SabanaCentro_IoT`, cifrado WPA2-PSK con AES).
   - Se adopta un esquema de **Direccionamiento Estático Determinístico** (`192.168.25.101/24` a `.103/24` con gateway `192.168.25.1`), garantizando predictibilidad total de red y evitando la sobrecarga de negociación DHCP o las colisiones APIPA (`169.254.x.x`).

3. **Capa 3: Borde de Red y Gateway Perimetral (*Edge Gateway Domain*)**:
   - Encarnada por el dispositivo `GW_SabanaCentro` (modelo `DLC-100`). Concentra el tráfico local en su interfaz inalámbrica LAN y establece la frontera de seguridad perimetral hacia la WAN mediante su puerto `Internet` (`203.0.113.2/24`).
   - Aplica **Traducción de Direcciones y Puertos (NAT/PAT dinámico RFC 3022)**, ocultando la topología privada de campo y bloqueando accesos no solicitados desde la red pública.

4. **Capa 4: Transporte WAN e Infraestructura de Distribución (*Network Transport Domain*)**:
   - El enlace de salida del gateway se conecta mediante cable de cobre directo (*Copper Straight-Through*) hacia el conmutador de distribución pública **Cisco Catalyst 2960 (`SW_Nube`)** sobre el prefijo público `/24` (`203.0.113.0/24`).
   - El switch de capa 2 desacopla los servicios en la nube y permite la interconexión conmutada a velocidad de cable sin cuellos de botella de enrutamiento intermedio.

5. **Capa 5: Plataforma IoT Cloud y Aplicación de Usuario (*Application & User Domain*)**:
   - **Desacoplamiento Funcional Cloud**:
     - `Broker_MQTT` (`203.0.113.10:1883`): Host dedicado a la ingesta masiva asíncrona de telemetría mediante MQTT v3.1.1.
     - `Servidor_Web` (`203.0.113.20:80`): Servidor HTTP institucional para el despacho del panel analítico oscuro ([`dashboard_index.html`]).
     - `Laptop_Observador` (`203.0.113.30`): Estación de control de los Comités Municipales de Gestión del Riesgo (CMGRD) y Juntas de Acción Comunal (JAC), con cliente suscriptor MQTT y navegador web.

```mermaid
---
config:
  layout: elk
  theme: redux-color
  look: handDrawn
  fontFamily: '''Source Code Pro Variable'', monospace'
---
flowchart LR
 subgraph CAPA1["1. Capa de Dispositivos / Percepción (Nodos WSN en Campo)"]
        N1["Nodo_Chia: Bocatoma Río Frío<br>• Sensor Nivel HC-SR04 Compensado<br>• Sensor Caudal Hall YF-S201<br>• SBC-PT con Wi-Fi 802.11 b/g/n (192.168.25.101)"]
        N2["Nodo_Cajica: Reservorio Canelón<br>• Sensor Nivel HC-SR04 (Volumen %)<br>• Sensor Caudal Inyección YF-S201<br>• SBC-PT con Wi-Fi 802.11 b/g/n (192.168.25.102)"]
        N3["Nodo_Zipaquira: Estación Clima Pantano<br>• Sensor Temp/Pres/Hum BME280<br>• Motor Analítico ETo Hargreaves<br>• SBC-PT con Wi-Fi 802.11 b/g/n (192.168.25.103)"]
  end
 subgraph CAPA2["2. Capa de Acceso / Conectividad Local"]
        WIFI["Red Inalámbrica WLAN 2.4 GHz (802.11 b/g/n)<br>SSID: SabanaCentro_IoT | WPA2-PSK AES<br>Direccionamiento Estático Determinístico"]
  end
 subgraph CAPA3["3. Capa de Borde / Gateway"]
        GW["GW_SabanaCentro (Home Gateway DLC-100)<br>• AP Wi-Fi Integrado (LAN: 192.168.25.1/24)<br>• Puerto WAN Internet: 203.0.113.2/24<br>• Enrutamiento con Traducción Dinámica NAT/PAT"]
  end
 subgraph CAPA4["4. Capa de Transporte WAN / ISP"]
        SW["SW_Nube (Switch Cisco 2960)<br>Segmento Público WAN 203.0.113.0/24<br>Conexiones Ethernet Directas (Straight-Through)"]
  end
 subgraph CAPA5["5. Capa de Plataforma Cloud & Observador"]
        BROKER["Broker_MQTT (Laptop-PT .10)<br>• Broker MQTT v3.1.1 (TCP 1883)<br>• Gestión de Tópicos y QoS"]
        WEB["Servidor_Web (Server-PT .20)<br>• Servidor HTTP (TCP 80)<br>• Dashboard Analítico Sabana Centro"]
        OBS["Laptop_Observador (Laptop-PT .30)<br>• App MQTT Client (Suscripción)<br>• Navegador Web HTTP Dashboard"]
  end
    N1 -. "Wi-Fi 802.11" .-> WIFI
    N2 -. "Wi-Fi 802.11" .-> WIFI
    N3 -. "Wi-Fi 802.11" .-> WIFI
    WIFI --> GW
    GW == Cable UTP Internet a FastEthernet0/1 === SW
    SW -- FastEthernet0/2 --- BROKER
    SW -- FastEthernet0/3 --- WEB
    SW -- FastEthernet0/4 --- OBS

     N1
     N2
     N3
     WIFI
     GW
     SW
     BROKER
     WEB
     OBS
```

### 2.2 Registro de Decisión Arquitectónica (ADR-001)

El diseño arquitectónico de esta sección está formalmente respaldado y gobernado por el **Registro de Decisión Arquitectónica [ADR-001](../../docs/decisions/ADR-001-arquitectura-ecosistema-iot-iso-iec-30141.md)**, el cual sintetiza la justificación técnica, las restricciones presupuestales y las alternativas descartadas:

| Dimensión de Decisión | Decisión Adoptada | Alternativas Descartadas | Justificación Técnica de Rechazo |
| :--- | :--- | :--- | :--- |
| **Topología y Estándar** | **ISO/IEC 30141:2018 (5 capas funcionales)** | Arquitectura cliente-servidor mononodal | Una estación aislada no permite correlacionar cuenca alta, almacenamiento y clima; carece de redundancia espacial. |
| **Tecnología de Campo** | **WLAN Wi-Fi 802.11 b/g/n a 2.4 GHz** | Celular 4G/LTE-M o Zigbee / 802.15.4 | El módem celular o transceptor Zigbee añade entre +$12 y +$25 USD por nodo (violando el techo del BOM de $24 USD). Wi-Fi aprovecha el radio integrado del ESP32 a costo marginal $0. |
| **Protocolo de Aplicación**| **OASIS MQTT v3.1.1 (TCP 1883)** | HTTP Polling Periódico (REST) | HTTP genera cabeceras de texto redundantes (>500 B), desperdicia >92% de ancho de banda y no soporta entrega asíncrona multi-suscriptor. |
| **Infraestructura Cloud** | **Modular Desacoplada (Broker .10 / Web .20)** | Servidor Monolítico Todo-en-Uno | El monolito genera un punto único de falla e incompatibilidad operativa en Packet Tracer para correr simultáneamente broker interactivo y servidor HTTP. |
| **Asignación IP en Campo** | **Estática Determinística (192.168.25.101-103)** | Concesión dinámica por DHCP | El gateway DLC-100 carece de daemon DHCP configurable en Packet Tracer, provocando caída en APIPA (169.254.x.x) si se deja en DHCP. |

*Para la memoria técnica completa, matriz de riesgos y consecuencias operativas, consúltese el documento oficial en [`docs/decisions/ADR-001-arquitectura-ecosistema-iot-iso-iec-30141.md`](../../docs/decisions/ADR-001-arquitectura-ecosistema-iot-iso-iec-30141.md).*

---

## 3. Justificación de Tecnologías y Protocolos de Red

### 3.1 Comparativa Tecnológica de Conectividad (PAN vs. WLAN vs. LPWAN)

| Parámetro de Selección | WPAN (IEEE 802.15.4 / Zigbee) | WLAN (Wi-Fi 802.11 b/g/n) [Elegida] | LPWAN (LoRaWAN / NB-IoT) |
| :--- | :--- | :--- | :--- |
| **Rango de Cobertura** | 10 – 100 m | 50 – 150 m (hasta 500 m con línea de vista) | 2 – 15 km |
| **Régimen de Transferencia**| 250 kbps | 11 – 150 Mbps | 0.3 – 50 kbps |
| **Consumo de Potencia** | Ultra bajo ($<10$ mA en TX) | Medio ($<120$ mA, mitigable con *Light/Deep Sleep*) | Muy bajo ($<25$ mA en TX) |
| **Infraestructura Requerida**| Coordinador Zigbee + Puente UART | **Gateway Wi-Fi / AP Estándar de mercado** | Concentrador Gateway LoRa 8 canales |
| **Costo Marginal en BOM** | +$15 a $25 USD por transceptor | **$0.00 USD (SoC ESP32 integra radio nativo)** | +$120 a $250 USD en estación base |
| **Fidelidad en Simulador** | No implementado nativamente | **Nativo, determinístico y verificable al 100%** | Requiere emulación experimental |

**Decisión de Ingeniería**:
Para el despliegue en casetas de bombeo, reservorios veredales y bocatomas donde las distancias al concentrador local no superan los 100 metros, la tecnología **Wi-Fi 802.11 b/g/n en banda ISM de 2.4 GHz** maximiza la relación costo-beneficio:
- No añade ningún costo al BOM establecido ($24.00 USD).
- Permite transferir ráfagas de telemetría procesada y registros históricos sin cuellos de botella de tasa de bits.
- Es completamente interoperable con el modelo de Gateway de borde simulado en Cisco Packet Tracer.

### 3.2 Protocolo de Capa de Aplicación: Adopción y Beneficios de MQTT

Frente al modelo tradicional de peticiones periódicas HTTP/REST (donde cada transacción acarrea cabeceras de texto redundantes de 500 a 1000 bytes con establecimiento y cierre recurrente de sockets TCP), el protocolo **MQTT v3.1.1 (OASIS Standard)** aporta ventajas cuantitativas decisivas:

1. **Minimización de Sobrecarga de Red (*Overhead*)**:
   - Cabecera fija mínima de solo **2 bytes** en paquetes de control (`PUBLISH`, `PINGREQ`).
   - Reduce el consumo de datos en más de un **92%** en comparación con HTTP, disminuyendo drásticamente el tiempo de radio encendido (*duty-cycle*) y prolongando la autonomía energética.
2. **Desacoplamiento Espacial y Temporal**:
   - Los nodos sensores emiten sus lecturas sin requerir conocimiento de la dirección IP de los observadores ni depender de que el dashboard esté encendido al momento de la captura.
3. **Calidad de Servicio (QoS) Diferenciada**:
   - **QoS 0 (*At most once*)**: Empleado para la telemetría continua de rutina (nivel, caudal y temperatura cada 30 segundos), priorizando el mínimo consumo de ancho de banda.
   - **QoS 1 (*At least once*)**: Reservado para la notificación de anomalías críticas (estiaje severo, desbordamiento o caudal nulo), exigiendo confirmación obligatoria del Broker mediante paquete `PUBACK`.
4. **Mensaje de Última Voluntad (*Last Will and Testament - LWT*)**:
   - Mecanismo que permite al Broker publicar automáticamente un mensaje póstumo `{"status": "OFFLINE"}` en el tópico de monitoreo si el nodo pierde su enlace por falla de suministro eléctrico o daño físico.

### 3.3 Esquema Jerárquico de Tópicos MQTT y Estructura de Payloads (JSON)

Se estructuró una jerarquía de tópicos con direccionamiento geográfico municipal, optimizada para suscripción selectiva mediante comodines (`+` y `#`):

```text
sabanacentro/
├── chia/
│   └── data          --> Telemetría continua de bocatoma (QoS 0, 30s)
├── cajica/
│   └── data          --> Telemetría de reservorio y caudal (QoS 0, 30s)
├── zipaquira/
│   └── data          --> Telemetría climática y ETo (QoS 0, 60s)
└── {municipio}/
    └── alerta        --> Notificaciones de riesgo crítico (QoS 1, evento)
```

* **Chía (`sabanacentro/chia/data`)**:
  ```json
  {"node": "Nodo_Chia", "level_m": 2.45, "flow_lmin": 18.2, "status": "NORMAL"}
  ```
* **Cajicá (`sabanacentro/cajica/data`)**:
  ```json
  {"node": "Nodo_Cajica", "level_m": 3.10, "vol_pct": 74.2, "flow_lmin": 12.5}
  ```
* **Zipaquirá (`sabanacentro/zipaquira/data`)**:
  ```json
  {"node": "Nodo_Zipaquira", "temp_c": 14.8, "press_hpa": 748.0, "hr_pct": 71, "eto_mm": 3.6}
  ```
* **Canal Unificado de Alertas (`sabanacentro/+/alerta`)**:
  ```json
  {"ts": 1773446400, "node": "Nodo_Chia", "code": "ESTIAJE_CRITICO", "val": 0.95}
  ```

---

## 4. Implementación en Cisco Packet Tracer

### 4.1 Especificación de Componentes de Simulación

1. **Nodos Sensores de Campo (`SBC-PT` x3)**:
   - Configurados con interfaz inalámbrica `Wireless0`.
   - Direccionamiento IP estático asignado manualmente.
   - Ejecución de la aplicación cliente MQTT en entorno gráfico de escritorio (*Desktop*).
2. **Gateway de Borde (`Home Gateway`, modelo `DLC-100`)**:
   - Actúa como Punto de Acceso Wi-Fi (SSID: `SabanaCentro_IoT`, WPA2-PSK AES).
   - Interfaz LAN configurada en `192.168.25.1/24`.
   - Interfaz WAN (`Internet`) configurada en `203.0.113.2/24` con gateway por defecto en `203.0.113.1`.
   - Motor de traducción dinámica de direcciones NAT/PAT activado.
3. **Switch de Nube (`SW_Nube`, Cisco Catalyst 2960-24TT)**:
   - Interconecta a nivel de capa 2 los enlaces de cobre de la red WAN pública.
4. **Broker MQTT (`Broker_MQTT`, Laptop-PT)**:
   - Host dedicado en la nube con tarjeta FastEthernet, ejecutando el daemon de broker en el puerto 1883.
5. **Servidor Web (`Servidor_Web`, Server-PT)**:
   - Servidor HTTP institucional en el puerto 80 con la página [`dashboard_index.html`].
6. **Laptop del Observador (`Laptop_Observador`, Laptop-PT)**:
   - Puesto de monitoreo de los comités comunitarios con navegador web y cliente MQTT suscriptor.

### 4.2 Matriz Integral de Direccionamiento IP y Asignación de Interfaces

| Dispositivo | Interfaz Física / Lógica | Tipo Asignación | Dirección IPv4 | Máscara de Red | Puerta de Enlace | Servicios y Funciones |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **GW_SabanaCentro** | `Wireless` (LAN) | Estática | `192.168.25.1` | `255.255.255.0` | N/A | AP Wi-Fi (SSID: `SabanaCentro_IoT`, WPA2-PSK) |
| **GW_SabanaCentro** | `Internet` (WAN) | Estática | `203.0.113.2` | `255.255.255.0` | `203.0.113.1` | Pasarela WAN con Traducción NAT/PAT |
| **SW_Nube** | `VLAN 1` | Capa 2 | No asignada / Transparente | `255.255.255.0` | `203.0.113.1` | Switch de interconexión pública (Catalyst 2960) |
| **Broker_MQTT** | `FastEthernet0` | Estática | `203.0.113.10` | `255.255.255.0` | `203.0.113.1` | Broker MQTT v3.1.1 (TCP 1883) |
| **Servidor_Web** | `FastEthernet0` | Estática | `203.0.113.20` | `255.255.255.0` | `203.0.113.1` | Servidor Web Dashboard HTTP (TCP 80) |
| **Laptop_Observador** | `FastEthernet0` | Estática | `203.0.113.30` | `255.255.255.0` | `203.0.113.1` | Navegador HTTP + Suscriptor MQTT Client |
| **Nodo_Chia** | `Wireless0` | Estática | `192.168.25.101` | `255.255.255.0` | `192.168.25.1` | Publicador MQTT (`sabanacentro/chia/data`) |
| **Nodo_Cajica** | `Wireless0` | Estática | `192.168.25.102` | `255.255.255.0` | `192.168.25.1` | Publicador MQTT (`sabanacentro/cajica/data`) |
| **Nodo_Zipaquira** | `Wireless0` | Estática | `192.168.25.103` | `255.255.255.0` | `192.168.25.1` | Publicador MQTT (`sabanacentro/zipaquira/data`) |

---

## 5. Protocolo de Pruebas y Validación Experimental

### 5.1 Matriz de Pruebas de Conectividad Capa 3 (ICMP)

```text
+-----------------------------+-----------------------+-------------------+-----------------------------------------+
| Prueba / Flujo de Red       | Origen -> Destino     | Resultado ICMP    | Interpretación de Ingeniería            |
+-----------------------------+-----------------------+-------------------+-----------------------------------------+
| 1. Enlace Local LAN         | Nodo_Chia -> GW LAN   | 4/4 recibidos, 0% | Enlace RF 802.11 b/g/n y capa 3 local   |
|                             | (192.168.25.1)        | RTT < 1 ms        | plenamente operativos.                  |
+-----------------------------+-----------------------+-------------------+-----------------------------------------+
| 2. Cruce Perimetral NAT     | Nodo_Chia -> Broker   | 4/4 recibidos, 0% | NAT/PAT operativo: el gateway traduce   |
|    (LAN -> WAN)             | (203.0.113.10)        | RTT < 1 ms        | y enruta el paquete hacia la nube.      |
+-----------------------------+-----------------------+-------------------+-----------------------------------------+
| 3. Conectividad en la Nube  | Laptop -> Broker/Web  | 4/4 recibidos, 0% | Subred WAN 203.0.113.0/24 y switch 2960 |
|    (WAN -> WAN)             | (.10 y .20)           | RTT < 1 ms        | conmutando tramas sin pérdida.          |
+-----------------------------+-----------------------+-------------------+-----------------------------------------+
| 4. Aislamiento Perimetral   | Laptop -> Nodo_Chia   | 0/4 recibidos     | Demostración de seguridad: el NAT del   |
|    (WAN -> LAN)             | (192.168.25.101)      | 100% Request loss | gateway bloquea conexiones no deseadas. |
+-----------------------------+-----------------------+-------------------+-----------------------------------------+
```

### 5.2 Validación de Publicación y Suscripción MQTT
1. **Arranque del Broker**: En `Broker_MQTT`, se inició la aplicación *MQTT Broker* verificando la escucha activa sobre el puerto 1883.
2. **Suscripción de Observación**: En `Laptop_Observador`, se configuró la aplicación *MQTT Client* apuntando al broker `203.0.113.10`, suscribiéndose al comodín `sabanacentro/#`.
3. **Publicación desde Nodos**: Desde `Nodo_Chia`, `Nodo_Cajica` y `Nodo_Zipaquira`, se ejecutaron publicaciones periódicas en formato JSON sobre sus tópicos correspondientes.
4. **Verificación de Recepción**: Los paquetes fueron entregados instantáneamente en la interfaz de la laptop observadora con los valores de telemetría de cada subestación, validando el modelo Pub/Sub desacoplado.

### 5.3 Validación del Dashboard Web HTTP
En la `Laptop_Observador`, se abrió el navegador web y se consultó la dirección `http://203.0.113.20`:
- El servidor web despachó exitosamente el archivo [`dashboard_index.html`].
- La interfaz renderizó las tres tarjetas con código cromático de estado:
  - **Bocatoma Chía**: Nivel 2.45 m, Caudal 18.2 L/min, Estado Normal.
  - **Reservorio Cajicá**: Nivel 3.10 m (74.2% de volumen), Caudal 12.5 L/min, Estado Normal.
  - **Estación Zipaquirá**: Temperatura 14.8 °C, 71% HR, Presión 748 hPa, $ET_0$ 3.6 mm/día, Estado de Estrés Moderado (Riesgo 1).

### 5.4 Inspección de Cabeceras en Modo Simulación (*Simulation Mode*)
Mediante el modo de simulación paso a paso (*Capture/Forward*) con filtros para `ICMP`, `HTTP` y `TCP`:
- Se capturó un paquete de telemetría emitido por `Nodo_Chia` con IP origen `192.168.25.101` y puerto efímero.
- Al ingresar por la interfaz inalámbrica de `GW_SabanaCentro` y salir por el puerto `Internet`, la PDU de capa 3 registró la sustitución de la dirección origen por `203.0.113.2` y un puerto mapeado por PAT, demostrando el cumplimiento estricto del estándar RFC 3022.

---

## 6. Bitácora de Retos de Ingeniería y Troubleshooting Experimental

### Reto 1: Ausencia de Servidor DHCP en el Modelo de Gateway `DLC-100`
* **Problema Identificado**: Los nodos sensores SBC-PT se asociaban correctamente al SSID `SabanaCentro_IoT`, pero sus interfaces inalámbricas permanecían con dirección `0.0.0.0` o caían en el rango de autoconfiguración APIPA (`169.254.x.x/16`), impidiendo la comunicación de capa 3.
* **Diagnóstico de Causa Raíz**: El dispositivo `Home Gateway` (modelo genérico `DLC-100`) en Packet Tracer cuenta con una implementación simplificada de firmware. Su interfaz gráfica (**GUI**) se limita al servidor web de configuración del equipo, y la sección **Config $\rightarrow$ LAN** carece de servicio DHCP activo o parametrizable para hosts de campo.
* **Solución Adoptada**: Migración a un esquema de **Direccionamiento IP Estático Determinístico** en cada nodo sensor (`192.168.25.101/24`, `.102/24` y `.103/24` con gateway `192.168.25.1`). Esto otorgó estabilidad total a la red, suprimió colisiones de IP y eliminó retardos de negociación.

### Reto 2: Incompatibilidad de Máscara de Red WAN (`/30` vs `/24`)
* **Problema Identificado**: Al intentar hacer ping desde los nodos hacia el Broker (`203.0.113.10`) o Servidor Web (`203.0.113.20`), el gateway generaba tiempos de espera agotados (*Request timed out*) al 100%.
* **Diagnóstico de Causa Raíz**: Se había configurado inicialmente una máscara punto a punto `/30` (`255.255.255.252`) en el puerto Internet del gateway (`203.0.113.2`). Con este prefijo, la subred solo admite las direcciones `.1` y `.2`. Por consiguiente, cualquier paquete hacia las IPs `.10` y `.20` se consideraba fuera de la red local del gateway y era descartado por falta de ruta por defecto alcanzable.
* **Solución Adoptada**: Estandarización a una máscara de subred `/24` (`255.255.255.0`) en el gateway y en todos los hosts de la nube, permitiendo la coexistencia armónica de múltiples servicios sobre el switch `SW_Nube`.

### Reto 3: Cableado y Selección de Puerto Físico en el Gateway
* **Problema Identificado**: Pérdida de conectividad WAN o ausencia de aislamiento entre la red interna de sensores y los servidores públicos.
* **Diagnóstico de Causa Raíz**: El chasis del gateway posee puertos Ethernet (numerados 1 al 4) y un puerto específico denominado **Internet**. Al conectar el cable de enlace en un puerto Ethernet, el switch de nube quedaba integrado en la LAN de campo, anulando el firewall de borde y la traducción de direcciones NAT/PAT.
* **Solución Adoptada**: Conexión obligatoria con cable de cobre directo (*Copper Straight-Through*) entre el puerto exclusivo **Internet** de `GW_SabanaCentro` y el puerto `FastEthernet0/1` del switch `SW_Nube`.

### Reto 4: Limitación de Puertos Ethernet en Placas SBC-PT para el Broker
* **Problema Identificado**: Al intentar enlazar una placa SBC-PT al switch `SW_Nube` para ejecutar el Broker MQTT, la placa solo disponía de puertos de E/S generales (D0 a D9) sin controlador de red Ethernet cableado.
* **Diagnóstico de Causa Raíz**: La placa SBC-PT estándar en el simulador está orientada principalmente a la conexión de sensores y transductores directos y carece de tarjeta RJ-45 en su chasis por omisión.
* **Solución Adoptada**: Utilización de un equipo `Laptop-PT` dedicado (`Broker_MQTT`) equipado nativamente con puerto `FastEthernet0`, instalando la aplicación `MQTT Broker` desde el catálogo de aplicaciones de usuario (*User Apps Manager*).

### Reto 5: Desacoplamiento de Flujos Web y MQTT en el Simulador
* **Problema Identificado**: El servidor HTTP en Cisco Packet Tracer es un despachador de páginas estáticas y no admite sockets de escucha MQTT bidireccionales ni WebSockets para enlazar el broker con el navegador web en tiempo real.
* **Solución Adoptada**: Desacoplamiento conceptual e instrumental en dos herramientas complementarias:
  1. La aplicación `MQTT Client` en la `Laptop_Observador` valida la recepción continua de la telemetría dinámica sobre el protocolo MQTT v3.1.1.
  2. El `Servidor_Web` despacha el dashboard institucional [`dashboard_index.html`] vía HTTP en el puerto 80, sirviendo de referencia de la interfaz analítica que usarían las entidades de gestión del riesgo.

---

## 7. Conclusiones y Viabilidad de Despliegue

1. **Cumplimiento Integral de Estándares**: La solución valida experimentalmente un ecosistema IoT completo alineado con el estándar **ISO/IEC 30141:2018**, demostrando la viabilidad de enlazar sensores físicos de campo con plataformas de visualización y control mediante capas de conectividad bien definidas.
2. **Eficiencia Espectral y Energética**: La adopción de **MQTT v3.1.1** demostró una reducción drástica de sobrecarga frente a HTTP, permitiendo que los nodos basados en ESP32 minimicen el tiempo de transmisión activa y operen eficientemente mediante esquemas de bajo consumo.
3. **Seguridad y Aislamiento Perimetral**: La incorporación del Home Gateway con **NAT/PAT dinámico** demostró en pruebas experimentales el aislamiento efectivo de la red de campo frente a accesos directos no solicitados desde la red WAN pública.
4. **Preservación del Modelo Económico**: Al emplear la conectividad Wi-Fi nativa del microcontrolador ESP32 y gateways comerciales estándar, se preserva el límite presupuestal del BOM de **$24.00 USD**, haciendo viable el despliegue del sistema en acueductos veredales comunitarios con recursos limitados.

---

## 8. Referencias Bibliográficas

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
