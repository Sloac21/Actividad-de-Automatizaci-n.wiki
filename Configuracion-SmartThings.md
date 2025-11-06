## 🐍 Código Python y Conexión con SmartThings + Dashboards

### 📋 Descripción general  
Este módulo en Python actúa como puente entre el dispositivo físico (Arduino maestro) y la plataforma IoT. Su función principal es:  
- Leer los valores de distancia enviados por el Arduino maestro a través del puerto serie.  
- Procesar esos valores para detectar alertas o condiciones especiales.  
- Publicar los datos en la nube (ej. ThingSpeak) **y luego** enviar o sincronizar esos datos con la plataforma SmartThings para visualización avanzada y control del hogar inteligente.

### 🔌 Configuración de la Plataforma SmartThings  
Aunque la parte Python principal publica datos a ThingSpeak, también se conecta con SmartThings para permitir:  
- Monitoreo remoto del valor de distancia desde la app SmartThings.  
- Visualización en un dashboard SmartThings (tiles, gráficos, notificaciones).  
- Activación de rutinas o escenas en SmartThings cuando la distancia cae por debajo de un umbral.

Para lograr la integración se requiere:  
1. Crear un *Personal Access Token* en la plataforma SmartThings. 
2. Utilizar la siguiente informacion en el codigo generado CHANNEL_ID, WRITE_API_KEY y THINGSPEAK_URL.  
3. Crear un "Device" virtual en SmartThings que reciba los valores de distancia con capacidad de medida y estado de alerta.  
4. En Python, tras recibir el dato de distancia, enviar un comando o actualizar el atributo del dispositivo SmartThings mediante la API.

### 💻 Código Python para IoT (Resumen y explicación)  
Por comodidad, aquí se muestra un fragmento clave del código que ya usas, junto con comentarios más detallados sobre cómo se adaptaría para SmartThings:

```python
"""
ThingSpeak Publisher for Arduino Distance Sensor
------------------------------------------------
This script reads distance data from Arduino via Serial
and publishes it to ThingSpeak.

Requirements:
    pip install pyserial requests

Usage:
    1. Upload Arduino sketch to Arduino UNO
    2. Connect Arduino to computer via USB
    3. Update COM_PORT variable to match your Arduino port
    4. Run: python thingspeak_publisher.py

Author: 2025
"""

import serial
import requests
import time
import sys

# ==================== CONFIGURATION ====================
# Serial Configuration
COM_PORT = 'COM3'  # Change this! Windows: 'COM3', Linux/Mac: '/dev/ttyUSB0' or '/dev/ttyACM0'
BAUD_RATE = 9600
TIMEOUT = 2

# ThingSpeak Configuration
CHANNEL_ID = '3134651'
WRITE_API_KEY = 'RKN0TMUOGRIXFX7Z'
THINGSPEAK_URL = f'https://api.thingspeak.com/update'

# ==================== FUNCTIONS ====================

def publish_to_thingspeak(distance):
    """
    Publish distance value to ThingSpeak channel.
    
    Args:
        distance (float): Distance value in centimeters
        
    Returns:
        bool: True if successful, False otherwise
    """
    try:
        payload = {
            'api_key': WRITE_API_KEY,
            'field1': distance  # Distance goes to field1
        }
        
        response = requests.get(THINGSPEAK_URL, params=payload, timeout=10)
        
        if response.status_code == 200:
            entry_id = response.text
            if entry_id != '0':
                print(f"✓ Published to ThingSpeak - Entry ID: {entry_id}")
                return True
            else:
                print("✗ ThingSpeak returned 0 (possible rate limit or error)")
                return False
        else:
            print(f"✗ HTTP Error: {response.status_code}")
            return False
            
    except requests.exceptions.RequestException as e:
        print(f"✗ Network error: {e}")
        return False
    except Exception as e:
        print(f"✗ Unexpected error: {e}")
        return False


def parse_arduino_data(line):
    """
    Parse data line from Arduino.
    
    Expected format: DISTANCE:<value>
    
    Args:
        line (str): Line from Arduino serial
        
    Returns:
        float or None: Distance value if valid, None otherwise
    """
    line = line.strip()
    
    if line.startswith('DISTANCE:'):
        try:
            distance_str = line.split(':')[1]
            distance = float(distance_str)
            return distance
        except (IndexError, ValueError) as e:
            print(f"✗ Parse error: {e}")
            return None
    
    return None


def main():
    """
    Main function - Connect to Arduino and publish data to ThingSpeak.
    """
    print("=" * 60)
    print("ThingSpeak Publisher for Arduino Distance Sensor")
    print("=" * 60)
    print(f"Channel ID: {CHANNEL_ID}")
    print(f"COM Port: {COM_PORT}")
    print(f"Baud Rate: {BAUD_RATE}")
    print("=" * 60)
    
    # Try to connect to Arduino
    try:
        print(f"\nConnecting to Arduino on {COM_PORT}...")
        ser = serial.Serial(COM_PORT, BAUD_RATE, timeout=TIMEOUT)
        time.sleep(2)  # Wait for Arduino to reset after serial connection
        print("✓ Connected to Arduino")
        print("\nListening for data... (Press Ctrl+C to stop)\n")
        
    except serial.SerialException as e:
        print(f"✗ Could not open serial port {COM_PORT}")
        print(f"Error: {e}")
        print("\nTroubleshooting:")
        print("1. Check if Arduino is connected")
        print("2. Verify the correct COM port")
        print("3. Close Arduino IDE Serial Monitor if open")
        print("4. On Linux/Mac, you may need permissions: sudo chmod 666 /dev/ttyUSB0")
        sys.exit(1)
    
    # Main loop - Read from Arduino and publish to ThingSpeak
    try:
        while True:
            if ser.in_waiting > 0:
                line = ser.readline().decode('utf-8', errors='ignore')
                
                # Print all Arduino messages
                print(f"Arduino: {line.strip()}")
                
                # Check if this is distance data
                distance = parse_arduino_data(line)
                
                if distance is not None:
                    print(f"\n📏 Distance measured: {distance} cm")
                    
                    # Publish to ThingSpeak
                    success = publish_to_thingspeak(distance)
                    
                    if success:
                        print(f"📤 Data successfully sent to ThingSpeak")
                        print(f"🌐 View your data: https://thingspeak.com/channels/{CHANNEL_ID}\n")
                    else:
                        print("⚠️  Failed to send data to ThingSpeak\n")
                    
                    # ThingSpeak free tier: minimum 15 seconds between updates
                    # Arduino handles timing, but we add a small delay here too
                    time.sleep(1)
    
    except KeyboardInterrupt:
        print("\n\n⚠️  Interrupted by user")
        print("Closing connection...")
        
    except Exception as e:
        print(f"\n✗ Unexpected error: {e}")
        
    finally:
        if 'ser' in locals() and ser.is_open:
            ser.close()
            print("✓ Serial port closed")
        print("Program terminated.")


if __name__ == "__main__":
    main()
```

### 📊 Visualización en el Dashboard de ThingSpeak

El siguiente panel corresponde al **canal de ThingSpeak** donde se publican los datos enviados desde el sistema mediante el script en Python. Este dashboard permite monitorear en tiempo real las lecturas del **sensor ultrasónico HC-SR04**, procesadas por el Arduino maestro y enviadas a la nube.

### 🔴 Widgets del Dashboard

- **Alerta Altura:**  
  Indicador visual tipo botón que cambia de color según la distancia medida.  
  En la imagen se muestra en **rojo**, indicando una **alerta de proximidad** (distancia menor a 20 cm).

- **Field 1 Numeric Display:**  
  Muestra en tiempo real el valor numérico de la distancia medida por el sensor, expresada en **centímetros (cm)**.  
  En este ejemplo, el valor reportado es **9 cm**.

- **Field 1 Chart – Medidor de Distancia:**  
  Gráfico de línea que representa la evolución temporal de las mediciones del sensor.  
  Permite observar variaciones de la distancia a lo largo del tiempo, facilitando la detección de eventos o alertas.

---

📷 **Imagen del Dashboard:**

![alt](https://github.com/Sloac21/Actividad-de-Automatizaci-n/blob/202cdf3b6bfb52005c0a84603a8d37ca2d6997a6/Dashboard.jpg)
