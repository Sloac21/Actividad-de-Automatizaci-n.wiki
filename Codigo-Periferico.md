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
 Arduino Secundario, esclavo I2C con sensor de distancia HC-SR04 
 (dirección 0x08)
 Para I2C:
  SDA -> Pin A4
  SCL -> Pin A5

 */

#include <Wire.h>

// Dirección del esclavo en la red I2C
#define I2C_SLAVE_ADDRESS 0x08  

// Pines para la lectura del sensor
const int TRIG_PIN = 9;     
const int ECHO_PIN = 10;    

// guarda la distancia medida (cm)
float distance = 0;  

enum State {
  STATE_READ_SENSOR // leer el sensor
};

State currentState = STATE_READ_SENSOR;  
unsigned long previousMillis = 0;        // para controlar cada cuanto se realiza una lectura
const long interval = 100;               // intervalo entre las lecturas de 100ms

// ==================== Medición ===============
// envia un pulso al sensor y mide el tiempo que tarda en regresar y con ese tiempo calcula la distancia en centímetros.
float measureDistance() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);
  
  // si el tiempo es muy alto devuelve -1 osea un error
  long duration = pulseIn(ECHO_PIN, HIGH, 30000);
  
  if (duration == 0) {
    return -1;  // no se detecto nada
  }
  
  // se pasa a centimetros
  float dist = duration * 0.034 / 2;
  return dist;
}

// ================== Enviar por I2C ====================
// Apenas el maestro pida datos se va a correr esta funcion para entregar la medicion
void requestEvent() {
  byte* distanceBytes = (byte*)&distance;
  Wire.write(distanceBytes, 4);
  
  Serial.print("I2C -> Enviada distancia: ");
  Serial.print(distance);
  Serial.println(" cm");
}

// ==================== CONFIGURACIÓN INICIAL ====================
// configuracion inicial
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

// ================ CICLO PRINCIPAL===========
// se va leyendo el sensor cada cierto tiempo y actualiza la variable “distance”.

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
