## 🔄 Diagrama de Flujo General del Sistema

El siguiente diagrama **describe el flujo completo de operación del sistema de dos niveles (Two-Level Controller)**, que integra tres componentes principales:

1. **Arduino Secundario (I2C Slave):** Encargado de la adquisición de datos mediante el sensor ultrasónico **HC-SR04**.  
2. **Arduino Principal (I2C Master):** Responsable de la lógica de control (encendido del LED y envío de datos por Serial).  
3. **Script Python:** Recibe la información del controlador principal y la envía a la nube mediante **ThingSpeak** para su visualización en el dashboard IoT.

---

### 🧩 Descripción del Flujo

#### 🟦 1. Inicialización del Sistema
Al iniciar, los tres módulos se configuran simultáneamente:
- El **Arduino Secundario** configura su dirección I2C (`0x08`) y prepara el sensor **HC-SR04**.  
- El **Arduino Principal** inicializa la comunicación I2C como maestro.  
- El **Script Python** abre el puerto **Serial COM3** para recibir datos provenientes del maestro.  

---

#### ⚙️ 2. Captura de Datos (Arduino Secundario)
1. El periférico realiza una medición de distancia usando el **HC-SR04** cada cierto intervalo.  
2. El valor de la distancia se almacena en una variable local.  
3. El dispositivo entra en un estado de espera (`Wait for I2C request`) hasta que el maestro solicite el dato.  
4. Cuando el maestro envía una petición, el esclavo responde con el valor actual de distancia por I2C.  

---

#### 🟧 3. Procesamiento y Control (Arduino Principal)
1. El maestro solicita datos al esclavo cada **15 segundos** (configurable).  
2. Al recibir la distancia, verifica si el dato es válido.  
3. Si la distancia es **menor a 20 cm**, el sistema enciende el **LED de alerta** y envía un mensaje `"DISTANCE:<valor>"` por el puerto Serial.  
4. Si la distancia supera el umbral, el LED permanece apagado.  
5. El sistema entra en estado `IDLE` hasta el siguiente ciclo.  

---

#### 🟩 4. Envío y Publicación de Datos (Python + ThingSpeak)
1. El script Python escucha continuamente el puerto **Serial**.  
2. Cuando recibe una línea en el formato `"DISTANCE:value"`, extrae el valor numérico.  
3. Se prepara un **payload HTTP GET** con el **API Key** y el valor leído (`field1`).  
4. El script envía la solicitud al servidor de **ThingSpeak** a través de la URL:  
5. ThingSpeak devuelve un código **HTTP 200 OK** y un **Entry ID**, confirmando la publicación.  
6. Si ocurre un error (por ejemplo, límite de tasa o problema de red), el script muestra un mensaje y continúa escuchando nuevas mediciones.  

---

#### 🖥️ 5. Visualización en el Dashboard IoT
En **ThingSpeak**, el canal configurado muestra:
- 📈 **Gráfica histórica** de distancia en el tiempo.  
- 🚨 **Alertas visuales** cuando se detectan valores críticos (<20 cm).  
- 🔁 Actualización automática cada vez que Python publica un nuevo dato.  

---

### 📊 Diagrama de Flujo Mermaid

```mermaid
flowchart TB
 Start([System Start]) --> InitSlave[Arduino Secundario: Initialize I2C Slave 0x08]
 Start --> InitMaster[Arduino Principal: Initialize I2C Master]
 Start --> InitPython[Python: Connect to Serial COM3]
 
 InitSlave --> ReadSensor[Arduino Secundario: Read HC-SR04 Sensor]
 ReadSensor --> StoreDist[Store distance value in memory]
 StoreDist --> WaitRequest{Wait for I2C request}
 
 InitMaster --> Wait15s{Wait 15 seconds interval?}
 Wait15s -->|Yes| StateReadI2C[STATE: READ_I2C<br/>Request data via I2C]
 Wait15s -->|No| Wait15s
 
 WaitRequest -->|Master requests| SendI2C[Send distance via I2C]
 SendI2C --> ReadSensor
 
 StateReadI2C --> ReceiveI2C[Receive distance from slave]
 ReceiveI2C --> ValidData{Valid data?}
 ValidData -->|No| ErrorI2C[Set distance = 0]
 ValidData -->|Yes| StateCheckAlert[STATE: CHECK_ALERT<br/>Evaluate distance threshold]
 ErrorI2C --> StateCheckAlert
 
 StateCheckAlert --> Threshold{Distance < 20 cm?}
 Threshold -->|Yes| LEDOn[Turn LED ON<br/>Print ALERT]
 Threshold -->|No| LEDOff[Turn LED OFF]
 
 LEDOn --> StateSendSerial[STATE: SEND_SERIAL<br/>Format: DISTANCE:value]
 LEDOff --> StateSendSerial
 
 StateSendSerial --> SendSerial[Send via Serial to Python]
 SendSerial --> StateIdle[STATE: IDLE<br/>Wait for next cycle]
 StateIdle --> Wait15s
 
 InitPython --> ListenSerial{Listen Serial Port}
 ListenSerial --> ReceiveData{Data available?}
 ReceiveData -->|No| ListenSerial
 ReceiveData -->|Yes| ParseData[Parse line from Arduino]
 
 ParseData --> CheckFormat{Format: DISTANCE:value?}
 CheckFormat -->|No| PrintDebug[Print debug message]
 CheckFormat -->|Yes| ExtractDist[Extract distance value]
 PrintDebug --> ListenSerial
 
 ExtractDist --> PreparePayload[Prepare ThingSpeak payload<br/>API Key + Field1]
 PreparePayload --> SendHTTP[Send HTTP GET to ThingSpeak API]
 
 SendHTTP --> CheckResponse{HTTP 200 OK?}
 CheckResponse -->|No| ErrorHTTP[Print error message]
 CheckResponse -->|Yes| CheckEntry{Entry ID != 0?}
 ErrorHTTP --> ListenSerial
 
 CheckEntry -->|No| RateLimit[ThingSpeak rate limit]
 CheckEntry -->|Yes| Success[✓ Data published successfully<br/>Print Entry ID and URL]
 RateLimit --> ListenSerial
 Success --> ListenSerial
 
 style InitSlave fill:#e1f5ff
 style InitMaster fill:#fff4e1
 style InitPython fill:#e8f5e9
 style ReadSensor fill:#e1f5ff
 style StateReadI2C fill:#fff4e1
 style StateCheckAlert fill:#fff4e1
 style StateSendSerial fill:#fff4e1
 style StateIdle fill:#fff4e1
 style LEDOn fill:#ffebee
 style Success fill:#c8e6c9
 style ErrorI2C fill:#ffcdd2
 style ErrorHTTP fill:#ffcdd2
 style RateLimit fill:#fff9c4
