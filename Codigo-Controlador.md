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
 * Arduino Principal – Control Maestro I2C con Máquina de Estados (FSM)
 * -------------------------------------------------------------------
 * Este programa se ejecuta en el Arduino principal. Su función es recibir la 
 * medición de distancia que envía el Arduino secundario (esclavo) a través de I2C, 
 * procesarla dentro de una máquina de estados, encender un LED si el objeto está 
 * demasiado cerca y enviar la información por el puerto serial hacia un script 
 * en Python, que luego la publica en ThingSpeak.
 * 
 * Hardware utilizado:
 *  - Arduino UNO R3 (maestro)
 *  - LED integrado en el pin 13
 * 
 * Comunicación:
 *  - I2C como maestro (dirección del esclavo: 0x08)
 *  - Comunicación Serial hacia Python
 * 
 * Conexiones I2C:
 *  - SDA -> Pin A4
 *  - SCL -> Pin A5
 *  - GND compartido entre ambos Arduinos
 */

#include <Wire.h>

// ==================== CONFIGURACIÓN I2C ====================
// Dirección I2C del Arduino esclavo que envía la distancia medida
#define I2C_SLAVE_ADDRESS 0x08  

// ==================== CONFIGURACIÓN DE PINES ====================
// LED que actúa como indicador visual cuando hay una alerta
const int LED_PIN = 13;     

// ==================== VARIABLES GLOBALES ====================
// Variable para guardar la distancia recibida desde el esclavo
float distance = 0;  

// ==================== DEFINICIÓN DE ESTADOS ====================
// La máquina de estados maneja el flujo principal del programa
enum State {
  STATE_READ_I2C,      // Lee la distancia desde el esclavo
  STATE_CHECK_ALERT,   // Verifica si hay una alerta de proximidad
  STATE_SEND_SERIAL,   // Envía los datos por Serial a Python
  STATE_IDLE           // Espera antes de iniciar un nuevo ciclo
};

State currentState = STATE_READ_I2C;  // Estado inicial del sistema
unsigned long previousMillis = 0;     // Marca de tiempo para el intervalo
const long interval = 15000;          // Tiempo de espera (15 s) antes del siguiente ciclo

// ==================== FUNCIÓN: Lectura por I2C ====================
// Solicita 4 bytes al esclavo y los interpreta como un número tipo float.
// Si la lectura falla, devuelve -1 como indicador de error.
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
    Serial.println("ERROR: No se pudo comunicar con el esclavo por I2C");
    return -1;
  }
}

// ==================== CONFIGURACIÓN INICIAL ====================
// Se ejecuta una sola vez al encender el Arduino.
// Inicializa la comunicación Serial e I2C, y configura el LED.
void setup() {
  Serial.begin(9600);
  pinMode(LED_PIN, OUTPUT);
  Wire.begin();
  
  Serial.println("Sistema iniciado: Arduino Maestro en modo I2C");
  Serial.println("Esperando mediciones desde el esclavo...");
  delay(2000);
}

// ==================== BUCLE PRINCIPAL (FSM) ====================
// Implementa la lógica del sistema usando una máquina de estados.
// Cada estado cumple una función específica y cambia al siguiente.
void loop() {
  switch (currentState) {

    case STATE_READ_I2C:
      Serial.println("STATE: READ_I2C");
      distance = readDistanceI2C();
      if (distance < 0) {
        Serial.println("ERROR: Falló la lectura desde el esclavo");
        distance = 0;
      } else {
        Serial.print("Distancia recibida: ");
        Serial.print(distance);
        Serial.println(" cm");
      }
      currentState = STATE_CHECK_ALERT;
      break;

    case STATE_CHECK_ALERT:
      Serial.println("STATE: CHECK_ALERT");
      if (distance > 0 && distance < 20) {
        digitalWrite(LED_PIN, HIGH);
        Serial.println("ALERTA: Objeto demasiado cerca");
      } else {
        digitalWrite(LED_PIN, LOW);
      }
      currentState = STATE_SEND_SERIAL;
      break;

    case STATE_SEND_SERIAL:
      Serial.println("STATE: SEND_SERIAL");
      Serial.print("DISTANCE:");
      Serial.println(distance);
      Serial.println("Datos enviados a Python para publicación en ThingSpeak");
      previousMillis = millis();
      currentState = STATE_IDLE;
      break;

    case STATE_IDLE:
      if (millis() - previousMillis >= interval) {
        Serial.println("STATE: IDLE -> Iniciando nuevo ciclo de medición");
        Serial.println("-----------------------------------");
        currentState = STATE_READ_I2C;
      }
      break;
  }
}

