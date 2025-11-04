## 🧠 Código del Arduino Maestro (I2C + FSM + Serial a ThingSpeak)

### 📋 Descripción general
El **Arduino Maestro** es el encargado de recibir los datos de distancia desde el **Arduino Esclavo** mediante comunicación **I2C**, procesar dicha información a través de una **Máquina de Estados Finitos (FSM)**, activar un **LED indicador de alerta** y enviar la lectura de distancia por **Serial** hacia un script en **Python**, el cual publica los datos en **ThingSpeak**.

---

### ⚙️ Componentes y Conexiones
| Componente | Función | Conexión |
|-------------|----------|----------|
| Arduino UNO R3 | Control maestro del sistema | — |
| LED (built-in o externo) | Indicador de proximidad (alerta) | Pin 13 |
| Comunicación I2C | Recepción de datos del esclavo | SDA → A4, SCL → A5 |
| Comunicación Serial | Envío de datos a Python | TX/RX (USB) |
| GND común | Referencia eléctrica compartida | Ambos Arduinos |

---

### 🧩 Lógica del Sistema (FSM)
La **FSM (Finite State Machine)** implementa cuatro estados principales:
1. **READ_I2C:** Solicita la distancia al esclavo vía I2C.  
2. **CHECK_ALERT:** Evalúa si la distancia está por debajo del umbral (20 cm).  
3. **SEND_SERIAL:** Envía la distancia al puerto Serial en formato legible por Python.  
4. **IDLE:** Espera 15 segundos antes de iniciar un nuevo ciclo (límite de actualización de ThingSpeak).

---

### 🧾 Código Fuente – Arduino Maestro

```cpp
/**
 * Arduino Principal - Maestro I2C con FSM y Serial a ThingSpeak
 * -----------------------------------------------------------
 * Este Arduino recibe datos del sensor vía I2C desde el Arduino secundario,
 * ejecuta la FSM completa, controla el LED y envía datos por Serial a Python.
 * 
 * Hardware: Arduino UNO R3, LED
 * Comunicación: 
 *   - I2C Master (recibe de esclavo 0x08)
 *   - Serial a Python para ThingSpeak
 * Conexiones I2C:
 *   - SDA -> Pin A4
 *   - SCL -> Pin A5
 *   - GND -> GND común entre ambos Arduinos
 */

#include <Wire.h>

// ==================== CONFIGURACIÓN I2C ====================
#define I2C_SLAVE_ADDRESS 0x08  // Dirección del Arduino esclavo

// ==================== CONFIGURACIÓN GPIO ====================
const int LED_PIN = 13;     // LED actuador (built-in LED)

// ==================== VARIABLES ====================
float distance = 0;  // Distancia recibida por I2C

// ==================== FSM STATES ====================
enum State {
  STATE_READ_I2C,
  STATE_CHECK_ALERT,
  STATE_SEND_SERIAL,
  STATE_IDLE
};

State currentState = STATE_READ_I2C;
unsigned long previousMillis = 0;
const long interval = 15000;  // 15 segundos (límite ThingSpeak free tier)

// ==================== FUNCIONES ====================
float readDistanceI2C() {
  Wire.requestFrom(I2C_SLAVE_ADDRESS, 4);
  
  if (Wire.available() == 4) {
    byte distanceBytes[4];
    for (int i = 0; i < 4; i++) {
      distanceBytes[i] = Wire.read();
    }
    float* distancePtr = (float*)distanceBytes;
    return *distancePtr;
  } else {
    Serial.println("ERROR: I2C communication failed");
    return -1;
  }
}

// ==================== SETUP ====================
void setup() {
  Serial.begin(9600);
  pinMode(LED_PIN, OUTPUT);
  Wire.begin();
  
  Serial.println("SYSTEM: Arduino Master I2C Started");
  Serial.println("SYSTEM: Waiting for measurements...");
  delay(2000);
}

// ==================== LOOP CON FSM ====================
void loop() {
  switch (currentState) {
    case STATE_READ_I2C:
      Serial.println("STATE: READ_I2C");
      distance = readDistanceI2C();
      if (distance < 0) {
        Serial.println("ERROR: Could not read from I2C slave");
        distance = 0;
      } else {
        Serial.print("DATA: Distance received = ");
        Serial.print(distance);
        Serial.println(" cm");
      }
      currentState = STATE_CHECK_ALERT;
      break;

    case STATE_CHECK_ALERT:
      Serial.println("STATE: CHECK_ALERT");
      if (distance > 0 && distance < 20) {
        digitalWrite(LED_PIN, HIGH);
        Serial.println("ALERT: Object too close!");
      } else {
        digitalWrite(LED_PIN, LOW);
      }
      currentState = STATE_SEND_SERIAL;
      break;

    case STATE_SEND_SERIAL:
      Serial.println("STATE: SEND_SERIAL");
      Serial.print("DISTANCE:");
      Serial.println(distance);
      Serial.println("STATUS: Data sent to Python");
      previousMillis = millis();
      currentState = STATE_IDLE;
      break;

    case STATE_IDLE:
      if (millis() - previousMillis >= interval) {
        Serial.println("STATE: IDLE -> Starting new cycle");
        Serial.println("-----------------------------------");
        currentState = STATE_READ_I2C;
      }
      break;
  }
}
