### **2.1 Matriz de Restricciones de Diseño y Poda Presupuestal**

Para garantizar que el **ESP32 DevKit v1 ($4.50 USD)** sea el elemento más costoso del proyecto, se ejecutó una poda rigurosa sobre los componentes sobredimensionados:

| Componente Excluido | Costo Original | Causa de Exclusión | Reemplazo de Ingeniería Optimizada | Nuevo Costo |
| :---- | :---- | :---- | :---- | :---- |
| **Panel Solar 20W Monocristalino** | $24.00 USD | Costo excesivo, excede al ESP32. | Alimentación directa 5\\text{V} DC de caseta de bombeo (o cargador USB). | **$2.00 USD** |
| **Batería LiFePO4 12V 7Ah** | $22.00 USD | Costo prohibitivo. | Eliminado: Operación directa 5\\text{V} (con opción a *powerbank* USB). | **$0.00 USD** |
| **Gabinete ABS Industrial IP67** | $8.50 USD | Costo elevado. | Caja de paso eléctrica estanca PVC/ABS IP65 con prensaestopas. | **$2.00 USD** |
| **Sensor Ultrasónico JSN-SR04T** | $6.80 USD | Excede el costo del ESP32 ($4.50). | Sensor ultrasónico HC-SR04 con recubrimiento de laca antihumedad [\[5\]](#bookmark=id.d7xvlsp7irln). | **$2.20 USD** |
| **Regulador de Carga Solar PWM** | $6.50 USD | Innecesario sin panel solar de 12V. | Regulación directa vía micro-USB / pin 5\\text{V} del ESP32. | **$0.00 USD** |
| **Pantalla LCD 2004 (20x4)** | $5.50 USD | Excede el costo del ESP32. | Display LCD 1602 I2C (16\\times 2\) con adaptador PCF8574. | **$2.50 USD** |
| **ESP32-WROOM-32 DevKit v1** | **$4.50 USD** | **Se preserva como la UNIDAD CENTRAL Y COMPONENTE MÁS CARO.** | **Procesamiento de borde, FPU, ISR y HMI local.** | **$4.50 USD (18.75% del BOM)** |

### **2.2 Arquitectura Propuesta del Sistema**

#### **Diagrama de Arquitectura por Capas Funcionales (ISO/IEC 30141:2018)**

```mermaid
graph TB  
    subgraph CAPA1  
        S_US["Nivel de Agua<br/>HC-SR04 Tropicalizado (2.20)"]  
        S_FL["Caudal de Descarga<br/>Mini Caudalimetro Hall 1/2 pulg (3.50)"]  
        S_BME["Parametros Clima<br/>BME280 Temp/Hum/Pres I2C (2.80)"]  
        S_RAD["Irradiancia Solar<br/>BH1750 Optico I2C (1.80)"]  
    end

    subgraph CAPA2  
        DIV_ECHO["Divisor Resistivo Echo: 5V -> 3.33V<br/>R1=1.0k / R2=2.0k"]  
        DIV_FLOW["Pull-Up 10k + Divisor Pulsos Flujo<br/>R3=1.0k / R4=2.0k"]  
        PULL_I2C["Resistencias Pull-Up Bus I2C (4.7k a 3.3V)"]  
    end

    subgraph CAPA3  
        subgraph CORE0  
            ISR_HALL["ISR Conteo Pulsos de Flujo (GPIO 14)"]  
            PULSE_ECHO["Captura de Duracion Eco Ultrasónico (GPIO 19)"]  
        end  
        subgraph CORE1  
            MOD_ACOUSTIC["Correccion Termo-Acustica v(T)"]  
            MOD_ETo["Hargreaves-Samani ETo en Borde"]  
            MOD_FUSION["Matriz de Fusion Multisensorial"]  
        end  
    end

    subgraph CAPA4  
        HMI_LCD["Display LCD 1602 I2C (2.50)"]  
        HMI_RGB["Indicador LED RGB Difuso (0.60)"]  
        HMI_BUZ["Buzzer Activo 85 dB (0.60)"]  
    end

    subgraph CAPA5  
        PWR_5V["Fuente 5V 2A USB / Caseta de Bombeo (2.00)"]  
        BOX_IP65["Caja de Paso Electrica IP65 (2.00)"]  
    end

    S_US --> DIV_ECHO --> PULSE_ECHO  
    S_FL --> DIV_FLOW --> ISR_HALL  
    S_BME --> PULL_I2C --> MOD_ACOUSTIC  
    S_BME --> PULL_I2C --> MOD_ETo  
    S_RAD --> PULL_I2C --> MOD_FUSION

    PULSE_ECHO --> MOD_ACOUSTIC --> MOD_FUSION  
    ISR_HALL --> MOD_FUSION  
    MOD_ETo --> MOD_FUSION

    MOD_FUSION -->|Estado de Riesgo 0-3| HMI_LCD  
    MOD_FUSION -->|Código Cromático| HMI_RGB  
    MOD_FUSION -->|Patrón Tonal| HMI_BUZ

    PWR_5V --> CAPA3  
    PWR_5V --> CAPA4  
    PWR_5V --> CAPA1

    classDef sens fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B;  
    classDef acond fill:#FFF9C4,stroke:#FBC02D,stroke-width:2px,color:#F57F17;  
    classDef mcu fill:#E8F5E9,stroke:#2E7D32,stroke-width:3px,color:#1B5E20;  
    classDef hmi fill:#FFF3E0,stroke:#F57C00,stroke-width:2px,color:#E65100;  
    classDef pwr fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92;

    class S_US,S_FL,S_BME,S_RAD sens;  
    class DIV_ECHO,DIV_FLOW,PULL_I2C acond;  
    class ISR_HALL,PULSE_ECHO,MOD_ACOUSTIC,MOD_ETo,MOD_FUSION mcu;  
    class HMI_LCD,HMI_RGB,HMI_BUZ hmi;  
    class PWR_5V,BOX_IP65 pwr;
```

### **2.3 Firmware Completo C++ para ESP32**

```c++
#include <Wire.h>  
#include <Adafruit_Sensor.h>  
#include <Adafruit_BME280.h>  
#include <BH1750.h>  
#include <LiquidCrystal_I2C.h>  
#include <math.h>

// Mapeo de Pines de Hardware en ESP32 DevKit v1  
#define PIN_TRIG        18  
#define PIN_ECHO        19  
#define PIN_FLOW_HALL   14  
#define PIN_BUZZER      27  
#define PIN_LED_RED     25  
#define PIN_LED_GREEN   26  
#define PIN_LED_BLUE    33

// Constantes Físicas y de Calibración  
const float TANK_HEIGHT_CM = 300.0; // Altura del reservorio  
const float LATITUDE_RAD = 0.08395; // Latitud Sabana Centro (4.81 N en radianes)  
const float FLOW_FACTOR = 7.5;     // Constante nominal YF-S201: F(Hz) = 7.5 * Q(L/min)

// Instancias de Módulos I2C  
Adafruit_BME280 bme;  
BH1750 lightMeter;  
LiquidCrystal_I2C lcd(0x27, 16, 2); // Display LCD 1602 optimizado

// Variables Globales de Interrupción y Monitoreo  
volatile unsigned long pulseCounter = 0;  
float currentFlow_Lmin = 0.0;  
float waterLevel_cm = 0.0;  
float previousLevel_cm = 0.0;  
float tempMax_24h = -10.0;  
float tempMin_24h = 50.0;  
float calculatedETo = 0.0;  
unsigned long lastSamplingTime = 0;  
int systemRiskState = 0; // 0: Normal, 1: Estrés, 2: Alerta, 3: Emergencia

// Rutina de Servicio de Interrupción (ISR) - Core 0  
void IRAM_ATTR flowPulseISR() {  
  pulseCounter++;  
}

// Medición Ultrasónica con Compensación Termo-Acústica Dinámica  
float measureCorrectedLevel(float ambientTemp) {  
  digitalWrite(PIN_TRIG, LOW);  
  delayMicroseconds(2);  
  digitalWrite(PIN_TRIG, HIGH);  
  delayMicroseconds(10);  
  digitalWrite(PIN_TRIG, LOW);

  long durationUs = pulseIn(PIN_ECHO, HIGH, 30000); // Timeout 30ms (~5 metros)  
  if (durationUs == 0) return previousLevel_cm;

  // Ecuación de gas ideal: v = 331.3 + 0.606 * Temp (m/s)  
  float speedOfSound_cm_us = (331.3 + 0.606 * ambientTemp) * 100.0 / 1000000.0;  
  float distance_cm = (durationUs * speedOfSound_cm_us) / 2.0;

  float level_cm = TANK_HEIGHT_CM - distance_cm;  
  if (level_cm < 0.0) level_cm = 0.0;  
  if (level_cm > TANK_HEIGHT_CM) level_cm = TANK_HEIGHT_CM;

  return level_cm;  
}

// Algoritmo Astronómico de Hargreaves-Samani en Punto Flotante  
float calculateHargreavesETo(int dayOfYear, float tMin, float tMax) {  
  float tMean = (tMin + tMax) / 2.0;  
  if (tMax <= tMin) return 0.0;

  float dr = 1.0 + 0.033 * cos((2.0 * M_PI / 365.0) * dayOfYear);  
  float delta = 0.409 * sin((2.0 * M_PI / 365.0) * dayOfYear - 1.39);  
  float ws = acos(-tan(LATITUDE_RAD) * tan(delta));

  float Ra = (24.0 * 60.0 / M_PI) * 0.0820 * dr *  
             (ws * sin(LATITUDE_RAD) * sin(delta) + cos(LATITUDE_RAD) * cos(delta) * sin(ws));

  return 0.0023 * 0.408 * Ra * (tMean + 17.8) * sqrt(tMax - tMin);  
}

// Matriz de Fusión Multisensorial de Borde  
int evaluateMultivariableRisk(float levelRel, float dropRate_cm_h, float ETo_mm_day, float flow_Lmin) {  
  if (levelRel < 25.0 || dropRate_cm_h >= 10.0) {  
    return 3; // Emergencia Crítica  
  } else if ((levelRel >= 25.0 && levelRel < 50.0) || (dropRate_cm_h >= 5.0 && ETo_mm_day > 5.0)) {  
    return 2; // Alerta Severa  
  } else if ((levelRel >= 50.0 && levelRel < 70.0) || ETo_mm_day >= 4.5) {  
    return 1; // Estrés Moderado  
  }  
  return 0; // Normal  
}

// Control de Señalización Óptico-Acústica In-Situ  
void applyInSituOutputs(int riskState) {  
  switch (riskState) {  
    case 0: // Normal (Verde)  
      digitalWrite(PIN_LED_RED, LOW);  
      digitalWrite(PIN_LED_GREEN, HIGH);  
      digitalWrite(PIN_LED_BLUE, LOW);  
      noTone(PIN_BUZZER);  
      break;  
    case 1: // Estrés Moderado (Amarillo)  
      digitalWrite(PIN_LED_RED, HIGH);  
      digitalWrite(PIN_LED_GREEN, HIGH);  
      digitalWrite(PIN_LED_BLUE, LOW);  
      noTone(PIN_BUZZER);  
      break;  
    case 2: // Alerta Severa (Naranja Intermitente)  
      digitalWrite(PIN_LED_RED, HIGH);  
      digitalWrite(PIN_LED_GREEN, LOW);  
      digitalWrite(PIN_LED_BLUE, LOW);  
      tone(PIN_BUZZER, 1200, 100);  
      break;  
    case 3: // Emergencia Crítica (Rojo Estroboscópico)  
      digitalWrite(PIN_LED_RED, (millis() / 150) % 2);  
      digitalWrite(PIN_LED_GREEN, LOW);  
      digitalWrite(PIN_LED_BLUE, LOW);  
      tone(PIN_BUZZER, 2800); // Sirena continua 85 dB  
      break;  
  }  
}

void setup() {  
  pinMode(PIN_TRIG, OUTPUT);  
  pinMode(PIN_ECHO, INPUT);  
  pinMode(PIN_FLOW_HALL, INPUT_PULLUP);  
  pinMode(PIN_BUZZER, OUTPUT);  
  pinMode(PIN_LED_RED, OUTPUT);  
  pinMode(PIN_LED_GREEN, OUTPUT);  
  pinMode(PIN_LED_BLUE, OUTPUT);

  attachInterrupt(digitalPinToInterrupt(PIN_FLOW_HALL), flowPulseISR, FALLING);

  Wire.begin(21, 22);  
  bme.begin(0x76);  
  lightMeter.begin();

  lcd.init();  
  lcd.backlight();  
  lcd.setCursor(0, 0);  
  lcd.print("MONITOREO HIDRICO");  
  lcd.setCursor(0, 1);  
  lcd.print("SABANA CENTRO IoT");  
  delay(1500);  
  lcd.clear();  
}

void loop() {  
  unsigned long currentMillis = millis();

  if (currentMillis - lastSamplingTime >= 2000) {  
    float elapsedTimeSec = (currentMillis - lastSamplingTime) / 1000.0;  
    lastSamplingTime = currentMillis;

    // 1. Obtener caudal instantáneo desde ISR  
    noInterrupts();  
    unsigned long pulses = pulseCounter;  
    pulseCounter = 0;  
    interrupts();

    float pulseFreq = pulses / elapsedTimeSec;  
    currentFlow_Lmin = pulseFreq / FLOW_FACTOR;

    // 2. Adquirir variables meteorológicas  
    float tempC = bme.readTemperature();  
    if (tempC > tempMax_24h) tempMax_24h = tempC;  
    if (tempC < tempMin_24h) tempMin_24h = tempC;

    // 3. Medir nivel corregido acústicamente  
    waterLevel_cm = measureCorrectedLevel(tempC);  
    float dropRate_cm_h = (previousLevel_cm - waterLevel_cm) * (3600.0 / elapsedTimeSec);  
    if (dropRate_cm_h < 0.0) dropRate_cm_h = 0.0;  
    previousLevel_cm = waterLevel_cm;

    float levelPercent = (waterLevel_cm / TANK_HEIGHT_CM) * 100.0;

    // 4. Calcular Evapotranspiración en el Borde  
    calculatedETo = calculateHargreavesETo(180, tempMin_24h, tempMax_24h);

    // 5. Evaluar Matriz de Decisión Lógica  
    systemRiskState = evaluateMultivariableRisk(levelPercent, dropRate_cm_h, calculatedETo, currentFlow_Lmin);

    // 6. Activar actuadores locales  
    applyInSituOutputs(systemRiskState);

    // 7. Renderizar en Display LCD 1602  
    lcd.setCursor(0, 0);  
    lcd.printf("Niv:%3.0f%% Q:%3.1fL", levelPercent, currentFlow_Lmin);  
    lcd.setCursor(0, 1);  
    switch (systemRiskState) {  
      case 0: lcd.print("EST: NORMAL     "); break;  
      case 1: lcd.print("EST: ESTRES MOD "); break;  
      case 2: lcd.print("EST: ALERTA SEV "); break;  
      case 3: lcd.print("EST: EMERGENCIA!"); break;  
    }  
  }  
}
```

### **2.4 Esquemático de Hardware, Acondicionamiento Pasivo y Mapeo de Pines**

```mermaid
flowchart TB  
    subgraph ALIMENTACION_5V["Alimentacion Directa 5V DC (2.00 USD)"]  
        ADAPT["Adaptador de Red 5V 2A USB / Jack DC"]  
        BOX_PVC["Caja de Paso Electrica IP65 (2.00 USD)"]  
    end

    subgraph ESP32_HERO["ESP32 DevKit v1 (Componente Principal: 4.50 USD)"]  
        P_18["GPIO 18 (Trigger HC-SR04)"]  
        P_19["GPIO 19 (Echo HC-SR04)"]  
        P_14["GPIO 14 (Flow Hall Pulses)"]  
        P_21["GPIO 21 (I2C SDA)"]  
        P_22["GPIO 22 (I2C SCL)"]  
        P_27["GPIO 27 (PWM Buzzer)"]  
        P_25["GPIO 25 (LED Rojo)"]  
        P_26["GPIO 26 (LED Verde)"]  
        P_33["GPIO 33 (LED Azul)"]  
    end

    subgraph ACOND_PASIVO["Acondicionamiento de Senal Pasivo"]  
        DIV_1["Divisor Resistivo Echo:<br/>R1=1.0k / R2=2.0k (5V -> 3.33V)"]  
        DIV_2["Pull-Up 10k + Divisor Pulsos Flujo:<br/>R3=1.0k / R4=2.0k (5V -> 3.33V)"]  
        PULL_I2C["Resistencias Pull-Up I2C:<br/>2x 4.7k conectadas a 3.3V"]  
        DRV_BUZ["Transistor NPN 2N2222 + Diodo 1N4007"]  
        RES_RGB["Resistencias Limitadoras:<br/>3x 220 Ohm"]  
    end

    subgraph SENSORES_ACTUADORES["Sensores de Bajo Costo y Actuadores"]  
        D_US["Sensor Ultrasónico HC-SR04 (2.20)"]  
        D_FL["Mini Caudalimetro Hall 1/2 (3.50)"]  
        D_BME["Sensor BME280 I2C (2.80)"]  
        D_BH["Sensor BH1750 I2C (1.80)"]  
        D_LCD["Display LCD 1602 I2C (2.50)"]  
        D_BUZ["Buzzer Activo 85 dB (0.60)"]  
        D_RGB["LED RGB Difuso (0.60)"]  
    end

    ADAPT --> ESP32_HERO  
    ADAPT --> D_US  
    ADAPT --> D_FL  
    ADAPT --> D_LCD  
    ADAPT --> D_BUZ

    P_18 --> D_US  
    D_US -->|Echo 5V Pulse| DIV_1 --> P_19  
    D_FL -->|Hall 5V Pulse| DIV_2 --> P_14

    P_21 <--> PULL_I2C <--> D_BME  
    P_21 <--> PULL_I2C <--> D_BH  
    P_21 <--> PULL_I2C <--> D_LCD

    P_22 <--> PULL_I2C <--> D_BME  
    P_22 <--> PULL_I2C <--> D_BH  
    P_22 <--> PULL_I2C <--> D_LCD

    P_27 --> DRV_BUZ --> D_BUZ  
    P_25 --> RES_RGB --> D_RGB  
    P_26 --> RES_RGB --> D_RGB  
    P_33 --> RES_RGB --> D_RGB

    classDef pwr fill:#EDE7F6,stroke:#512DA8,stroke-width:2px,color:#311B92;  
    classDef esp fill:#E8F5E9,stroke:#2E7D32,stroke-width:3px,color:#1B5E20;  
    classDef cnd fill:#FFF9C4,stroke:#F57F17,stroke-width:2px,color:#F57F17;  
    classDef dev fill:#E1F5FE,stroke:#0288D1,stroke-width:2px,color:#01579B;

    class ADAPT,BOX_PVC pwr;  
    class ESP32_HERO,P_18,P_19,P_14,P_21,P_22,P_27,P_25,P_26,P_33 esp;  
    class DIV_1,DIV_2,PULL_I2C,DRV_BUZ,RES_RGB cnd;  
    class D_US,D_FL,D_BME,D_BH,D_LCD,D_BUZ,D_RGB dev;
```

#### **Tabla Maestra de Mapeo de Pines**

| Dispositivo / Sensor | Pin Físico | Pin Asignado ESP32 | Tipo de Señal | Nivel Lógico | Acondicionamiento Requerido |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **HC-SR04** (Nivel) | Trigger | **GPIO 18** | Salida Digital | 3.3\\text{V} CMOS | Conexión directa desde ESP32. |
| **HC-SR04** (Nivel) | Echo | **GPIO 19** | Entrada Digital | 5.0\\text{V} \\rightarrow 3.3\\text{V} | Divisor resistivo: R\_1=1.0\\text{ k}\\Omega, R\_2=2.0\\text{ k}\\Omega (V\_{out} \= 3.33\\text{V}) [\[5\]](#bookmark=id.d7xvlsp7irln). |
| **Mini Flow Sensor** (Caudal) | Señal Hall | **GPIO 14** | Interrupción Externa (ISR) | 5.0\\text{V} \\rightarrow 3.3\\text{V} | *Pull-Up* 10\\text{ k}\\Omega a 5\\text{V} \+ Divisor R\_3=1.0\\text{ k}\\Omega, R\_4=2.0\\text{ k}\\Omega [\[6\]](#bookmark=id.d7xvlsp7irln), [\[8\]](#bookmark=id.d7xvlsp7irln). |
| **BME280** (Clima) | SDA / SCL | **GPIO 21 / 22** | Bus Serie I2C (0x76) | 3.3\\text{V} I2C | Bus compartido con *pull-up* 4.7\\text{ k}\\Omega a 3.3V. |
| **BH1750** (Radiación) | SDA / SCL | **GPIO 21 / 22** | Bus Serie I2C (0x23) | 3.3\\text{V} I2C | Conexión en paralelo sobre bus I2C [\[11\]](#bookmark=id.d7xvlsp7irln). |
| **LCD 1602 (PCF8574)** | SDA / SCL | **GPIO 21 / 22** | Bus Serie I2C (0x27) | 3.3\\text{V} I2C / 5V VCC | Interfaz alfanumérica 16\\times 2\. |
| **Buzzer Activo** | Ánodo (+) | **GPIO 27** | Salida PWM / Digital | 5.0\\text{V} Carga | Conmutación por transistor NPN 2N2222 y diodo 1N4007. |
| **LED RGB** | R, G, B | **GPIO 25, 26, 33** | Salidas Digitales | 3.3\\text{V} Push-Pull | Resistencias limitadoras de 220\\text{ }\\Omega por canal. |

### **2.5 Estándares de Diseño de Ingeniería Aplicados**

> 1. [**ISO/IEC 30141:2018**](https://www.iso.org/standard/65695.html)**:** Arquitectura de Referencia IoT modular en 4 capas.  
> 2. [**IEEE 1451**](https://standards.ieee.org/ieee/1451/1049/)**:** Estandarización en el procesamiento de transductores inteligentes y conversión a unidades SI.  
> 3. [**IEC 60529 (IP65)**](https://www.iec.ch/)**:** Envolvente estanca de PVC para protección contra polvo y lluvia en caseta de bombeo.  
> 4. [**RETIE**](https://www.minenergia.gov.co/)**:** Cumplimiento de especificaciones de seguridad eléctrica en instalaciones rurales de baja tensión (5\\text{V} / 110\\text{V}).
