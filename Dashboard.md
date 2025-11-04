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
1. Crear un *Personal Access Token* en la plataforma SmartThings. :contentReference[oaicite:2]{index=2}  
2. Utilizar la librería `python-smartthings` (o realizar llamadas directas a la API REST de SmartThings). :contentReference[oaicite:3]{index=3}  
3. Crear un "Device" virtual en SmartThings que reciba los valores de distancia con capacidad de medida y estado de alerta.  
4. En Python, tras recibir el dato de distancia, enviar un comando o actualizar el atributo del dispositivo SmartThings mediante la API.

### 💻 Código Python para IoT (Resumen y explicación)  
Por comodidad, aquí se muestra un fragmento clave del código que ya usas, junto con comentarios más detallados sobre cómo se adaptaría para SmartThings:

```python
import serial
import requests
import time
import sys
# Para SmartThings podrías usar:
# from smartthings import SmartThings

# ==================== CONFIGURATION ====================
COM_PORT = 'COM3'  # Cambiar por tu puerto
BAUD_RATE = 9600
TIMEOUT = 2

# ThingSpeak Configuration
CHANNEL_ID = '3134651'
WRITE_API_KEY = 'RKN0TMUOGRIXFX7Z'
THINGSPEAK_URL = f'https://api.thingspeak.com/update'

# SmartThings Configuration (ejemplo)
SMARTTHINGS_TOKEN = 'TU_TOKEN_SMARTTHINGS'
SMARTTHINGS_DEVICE_ID = 'TU_DEVICE_ID'
SMARTTHINGS_API_URL = 'https://api.smartthings.com/v1/devices/{deviceId}/commands'

def publish_to_thingspeak(distance):
    payload = {
        'api_key': WRITE_API_KEY,
        'field1': distance
    }
    response = requests.get(THINGSPEAK_URL, params=payload, timeout=10)
    if response.status_code == 200 and response.text != '0':
        print(f"✓ Published to ThingSpeak - Entry ID: {response.text}")
        return True
    else:
        print(f"✗ ThingSpeak error: {response.status_code}")
        return False

def update_smartthings(distance):
    # Enviar comando o actualizar atributo del dispositivo virtual en SmartThings
    headers = {
        'Authorization': f'Bearer {SMARTTHINGS_TOKEN}',
        'Content-Type': 'application/json'
    }
    body = {
        "commands": [
            {
                "component": "main",
                "capability": "measurement.distance",
                "command": "setDistance",
                "arguments": [distance]
            },
            {
                "component": "main",
                "capability": "alarm",
                "command": "setAlarm",
                "arguments": [distance < 20]
            }
        ]
    }
    url = SMARTTHINGS_API_URL.format(deviceId=SMARTTHINGS_DEVICE_ID)
    resp = requests.post(url, json=body, headers=headers, timeout=10)
    if resp.status_code == 200 or resp.status_code == 202:
        print("✓ SmartThings updated")
        return True
    else:
        print(f"✗ SmartThings error: {resp.status_code}")
        return False

def parse_arduino_data(line):
    line = line.strip()
    if line.startswith('DISTANCE:'):
        try:
            return float(line.split(':')[1])
        except (IndexError, ValueError) as e:
            print(f"✗ Parse error: {e}")
            return None
    return None

def main():
    print("=" * 60)
    print("SmartThings & ThingSpeak Publisher for Distance Sensor")
    print("=" * 60)
    print(f"COM Port: {COM_PORT}")
    
    try:
        ser = serial.Serial(COM_PORT, BAUD_RATE, timeout=TIMEOUT)
        time.sleep(2)
        print("✓ Connected to Arduino")

    except serial.SerialException as e:
        print(f"✗ Could not open serial port {COM_PORT}: {e}")
        sys.exit(1)

    try:
        while True:
            if ser.in_waiting > 0:
                line = ser.readline().decode('utf-8', errors='ignore')
                print(f"Arduino: {line.strip()}")
                distance = parse_arduino_data(line)
                if distance is not None:
                    print(f"📏 Distance measured: {distance} cm")
                    
                    if publish_to_thingspeak(distance):
                        print("📤 Data sent to ThingSpeak")
                    
                    if update_smartthings(distance):
                        print("📲 SmartThings dashboard updated")
                    
                    time.sleep(1)

    except KeyboardInterrupt:
        print("\n\n⚠️  Interrupted by user")
    finally:
        if 'ser' in locals() and ser.is_open:
            ser.close()
            print("✓ Serial port closed")
        print("Program terminated.")
