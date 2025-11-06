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
 * Arduino Secundario – Esclavo I2C con Sensor Ultrasónico HC-SR04
 * -------------------------------------------------------------------
 * Este programa se ejecuta en el Arduino secundario. Su función principal
 * es medir la distancia con el sensor ultrasónico HC-SR04 y enviar ese valor 
 * al Arduino maestro a través de la comunicación I2C cuando este se lo solicite.
 * 
 * Hardware utilizado:
 *  - Arduino UNO R3 (esclavo)
 *  - Sensor ultrasónico HC-SR04
 * 
 * Comunicación:
 *  - I2C en modo esclavo (dirección 0x08)
 * 
 * Conexiones I2C:
 *  - SDA -> Pin A4
 *  - SCL -> Pin A5
 *  - GND compartido entre ambos Arduinos
 */

#include <Wire.h>

// ==================== CONFIGURACIÓN I2C ====================
// Dirección que identifica al esclavo en la red I2C
#define I2C_SLAVE_ADDRESS 0x08  

// ==================== CONFIGURACIÓN DE PINES ====================
// Pines del sensor ultrasónico HC-SR04
const int TRIG_PIN = 9;     
const int ECHO_PIN = 10;    

// ==================== VARIABLES GLOBALES ====================
// Variable donde se guarda la distancia medida (en cm)
float distance = 0;  

// ==================== DEFINICIÓN DE ESTADOS ====================
// En este caso solo hay un estado: leer el sensor de forma continua
enum State {
  STATE_READ_SENSOR
};

State currentState = STATE_READ_SENSOR;  // Estado inicial
unsigned long previousMillis = 0;        // Para controlar el tiempo de muestreo
const long interval = 100;               // Intervalo de lectura: cada 100 ms

// ==================== FUNCIÓN: Medición con HC-SR04 ====================
// Envía un pulso al sensor y mide el tiempo que tarda en regresar.
// A partir de ese tiempo calcula la distancia en centímetros.
float measureDistance() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  
  // Mide el tiempo del eco. Si tarda demasiado, devuelve -1
  long duration = pulseIn(ECHO_PIN, HIGH, 30000);
  
  if (duration == 0) {
    return -1;  // No se detectó un objeto
  }
  
  // Conversión del tiempo medido a distancia (cm)
  float dist = duration * 0.034 / 2;
  return dist;
}

// ==================== FUNCIÓN: Envío por I2C ====================
// Se ejecuta automáticamente cuando el maestro solicita datos.
// Convierte el valor de distancia a bytes y los envía.
void requestEvent() {
  byte* distanceBytes = (byte*)&distance;
  Wire.write(distanceBytes, 4);
  
  Serial.print("I2C -> Enviada distancia: ");
  Serial.print(distance);
  Serial.println(" cm");
}

// ==================== CONFIGURACIÓN INICIAL ====================
// Se ejecuta una sola vez al iniciar el Arduino.
// Configura los pines, el modo esclavo I2C y activa el callback de envío.
void setup() {
  Serial.begin(9600);
  
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  
  Wire.begin(I2C_SLAVE_ADDRESS);
  Wire.onRequest(requestEvent);
  
  Serial.println("Sistema iniciado: Arduino Esclavo en modo I2C");
  Serial.print("Dirección asignada: 0x");
  Serial.println(I2C_SLAVE_ADDRESS, HEX);
  Serial.println("Midiendo distancia continuamente...");
  
  delay(1000);
}

// ==================== BUCLE PRINCIPAL ====================
// Lee el sensor cada cierto tiempo y actualiza la variable “distance”.
// Este valor se mantiene disponible para cuando el maestro lo solicite.
void loop() {
  switch (currentState) {
    case STATE_READ_SENSOR:
      if (millis() - previousMillis >= interval) {
        previousMillis = millis();
        
        distance = measureDistance();
        
        if (distance < 0) {
          Serial.println("ERROR: No se detectó objeto");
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
