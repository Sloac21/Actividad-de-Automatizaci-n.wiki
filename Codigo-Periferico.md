## 🔧 Código del Arduino Esclavo (Sensor HC-SR04 + I2C)

### 📋 Descripción general
El **Arduino Esclavo** tiene la función de leer la distancia medida por el sensor **ultrasónico HC-SR04** y transmitirla al **Arduino Maestro** mediante comunicación **I2C** cuando este la solicita.  
Este módulo es el encargado de adquirir los datos físicos del entorno y servir como nodo sensor dentro del sistema distribuido.

---

### ⚙️ Componentes y Conexiones
| Componente | Función | Conexión |
|-------------|----------|----------|
| Arduino UNO R3 | Nodo esclavo I2C | — |
| HC-SR04 | Sensor ultrasónico para medición de distancia | TRIG → Pin 9 / ECHO → Pin 10 |
| Comunicación I2C | Enlace maestro-esclavo | SDA → A4 / SCL → A5 |
| GND común | Referencia eléctrica compartida | Ambos Arduinos |

---

### 🧩 Lógica del Sistema
El **esclavo** ejecuta un ciclo de lectura continua del sensor ultrasónico y mantiene actualizada la variable `distance`.  
Cada vez que el **maestro I2C** solicita información, el esclavo envía el valor actual de la distancia codificada en **4 bytes (float)**.

**Estados principales (FSM):**
1. **STATE_READ_SENSOR:** Mide la distancia con el HC-SR04 cada 100 ms.  
2. **Request Event:** Envía la distancia por I2C al maestro cuando se recibe la solicitud.  

---

### 🧾 Código Fuente – Arduino Esclavo

```cpp
/**
 * Arduino Secundario - Esclavo I2C con Sensor HC-SR04
 * -----------------------------------------------------------
 * Este Arduino lee el sensor ultrasónico y envía la distancia
 * por I2C al Arduino principal cuando este la solicita.
 * 
 * Hardware: Arduino UNO R3, HC-SR04 Ultrasonic Sensor
 * Comunicación: I2C Slave (dirección 0x08)
 * Conexiones I2C:
 *   - SDA -> Pin A4
 *   - SCL -> Pin A5
 *   - GND -> GND común entre ambos Arduinos
 */

#include <Wire.h>

// ==================== CONFIGURACIÓN I2C ====================
#define I2C_SLAVE_ADDRESS 0x08  // Dirección I2C del esclavo

// ==================== CONFIGURACIÓN GPIO ====================
const int TRIG_PIN = 9;     // HC-SR04 Trigger pin
const int ECHO_PIN = 10;    // HC-SR04 Echo pin

// ==================== VARIABLES ====================
float distance = 0;  // Distancia en centímetros

// ==================== FSM STATES ====================
enum State {
  STATE_READ_SENSOR
};

State currentState = STATE_READ_SENSOR;
unsigned long previousMillis = 0;
const long interval = 100;  // Leer sensor cada 100ms

// ==================== FUNCIONES ====================

/**
 * Mide la distancia usando el sensor HC-SR04
 * Retorna distancia en centímetros
 */
float measureDistance() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  
  long duration = pulseIn(ECHO_PIN, HIGH, 30000);
  
  if (duration == 0) {
    return -1;  // Timeout - sin objeto detectado
  }
  
  float dist = duration * 0.034 / 2;
  return dist;
}

/**
 * Callback cuando el maestro solicita datos por I2C
 * Envía 4 bytes (float) con la distancia
 */
void requestEvent() {
  byte* distanceBytes = (byte*)&distance;
  Wire.write(distanceBytes, 4);
  
  Serial.print("I2C: Sent distance = ");
  Serial.print(distance);
  Serial.println(" cm");
}

// ==================== SETUP ====================
void setup() {
  Serial.begin(9600);
  
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  
  Wire.begin(I2C_SLAVE_ADDRESS);
  Wire.onRequest(requestEvent);
  
  Serial.println("SYSTEM: Arduino Slave I2C Started");
  Serial.print("SYSTEM: I2C Address = 0x");
  Serial.println(I2C_SLAVE_ADDRESS, HEX);
  Serial.println("SYSTEM: Reading sensor continuously...");
  
  delay(1000);
}

// ==================== LOOP ====================
void loop() {
  switch (currentState) {
    case STATE_READ_SENSOR:
      if (millis() - previousMillis >= interval) {
        previousMillis = millis();
        
        distance = measureDistance();
        
        if (distance < 0) {
          Serial.println("ERROR: No object detected");
          distance = 0;
        } else {
          Serial.print("Sensor: ");
          Serial.print(distance);
          Serial.println(" cm");
        }
      }
      break;
  }
}
