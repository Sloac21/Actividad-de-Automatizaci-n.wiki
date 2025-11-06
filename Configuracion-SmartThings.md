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
Publicador de datos en ThingSpeak para sensor de distancia con Arduino
-----------------------------------------------------------------------
Este script se encarga de leer los valores de distancia que el Arduino
envía por el puerto serial y de publicarlos en la plataforma ThingSpeak.

Requisitos:
    pip install pyserial requests

Cómo usarlo:
    1. Cargar el programa correspondiente en el Arduino UNO.
    2. Conectar el Arduino al computador mediante cable USB.
    3. Cambiar la variable COM_PORT para que coincida con el puerto usado.
    4. Ejecutar el script: python thingspeak_publisher.py
"""

import serial
import requests
import time
import sys

# ==================== CONFIGURACIÓN ====================
# Configuración del puerto serial (depende del sistema operativo)
COM_PORT = 'COM3'   # En Windows puede ser 'COM3', en Linux/Mac '/dev/ttyUSB0' o '/dev/ttyACM0'
BAUD_RATE = 9600
TIMEOUT = 2

# Configuración de la conexión con ThingSpeak
CHANNEL_ID = '3134651'
WRITE_API_KEY = 'RKN0TMUOGRIXFX7Z'
THINGSPEAK_URL = 'https://api.thingspeak.com/update'

# ==================== FUNCIÓN: Publicar datos ====================
def publish_to_thingspeak(distance):
    """
    Envía el valor de la distancia a un canal de ThingSpeak.
    Devuelve True si el envío fue exitoso, False si ocurrió algún error.
    """
    try:
        payload = {
            'api_key': WRITE_API_KEY,
            'field1': distance
        }
        
        response = requests.get(THINGSPEAK_URL, params=payload, timeout=10)
        
        if response.status_code == 200:
            entry_id = response.text
            if entry_id != '0':
                print(f"Publicado en ThingSpeak - ID de entrada: {entry_id}")
                return True
            else:
                print("ThingSpeak no aceptó la publicación (posible límite de tiempo o error)")
                return False
        else:
            print(f"Error HTTP: {response.status_code}")
            return False
            
    except requests.exceptions.RequestException as e:
        print(f"Error de red: {e}")
        return False
    except Exception as e:
        print(f"Error inesperado: {e}")
        return False


# ==================== FUNCIÓN: Interpretar datos de Arduino ====================
def parse_arduino_data(line):
    """
    Recibe una línea del puerto serial y busca un valor de distancia con el formato:
    DISTANCE:<valor>
    Si el formato es correcto, devuelve el valor numérico; en caso contrario, devuelve None.
    """
    line = line.strip()
    
    if line.startswith('DISTANCE:'):
        try:
            distance_str = line.split(':')[1]
            distance = float(distance_str)
            return distance
        except (IndexError, ValueError) as e:
            print(f"Error al procesar el dato: {e}")
            return None
    return None


# ==================== FUNCIÓN PRINCIPAL ====================
def main():
    """
    Se encarga de establecer la conexión serial con el Arduino,
    leer continuamente los datos enviados y publicarlos en ThingSpeak.
    """
    print("=" * 60)
    print("Publicador de datos en ThingSpeak para sensor de distancia")
    print("=" * 60)
    print(f"Canal: {CHANNEL_ID}")
    print(f"Puerto serial: {COM_PORT}")
    print(f"Velocidad: {BAUD_RATE} baudios")
    print("=" * 60)
    
    # Conectar con el Arduino
    try:
        print(f"\nConectando al Arduino en {COM_PORT}...")
        ser = serial.Serial(COM_PORT, BAUD_RATE, timeout=TIMEOUT)
        time.sleep(2)  # Esperar a que el Arduino reinicie tras la conexión
        print("Conexión establecida con éxito.\n")
        print("Esperando datos... (Presiona Ctrl+C para detener)\n")
        
    except serial.SerialException as e:
        print(f"No se pudo abrir el puerto serial {COM_PORT}")
        print(f"Error: {e}")
        print("\nVerifica los siguientes puntos:")
        print("1. Que el Arduino esté conectado.")
        print("2. Que el puerto COM sea el correcto.")
        print("3. Cierra el monitor serial del IDE si está abierto.")
        print("4. En Linux/Mac, puede requerir permisos: sudo chmod 666 /dev/ttyUSB0")
        sys.exit(1)
    
    # Bucle principal
    try:
        while True:
            if ser.in_waiting > 0:
                line = ser.readline().decode('utf-8', errors='ignore')
                
                # Mostrar todo lo recibido del Arduino
                print(f"Arduino: {line.strip()}")
                
                # Procesar si es un dato de distancia
                distance = parse_arduino_data(line)
                
                if distance is not None:
                    print(f"\nDistancia medida: {distance} cm")
                    
                    # Publicar en ThingSpeak
                    success = publish_to_thingspeak(distance)
                    
                    if success:
                        print(f"Datos enviados correctamente a ThingSpeak")
                        print(f"Ver en: https://thingspeak.com/channels/{CHANNEL_ID}\n")
                    else:
                        print("Error al enviar los datos a ThingSpeak\n")
                    
                    # Pequeña pausa antes de leer el siguiente dato
                    time.sleep(1)
    
    except KeyboardInterrupt:
        print("\nPrograma detenido por el usuario.")
        
    except Exception as e:
        print(f"\nError inesperado: {e}")
        
    finally:
        if 'ser' in locals() and ser.is_open:
            ser.close()
            print("Conexión serial cerrada.")
        print("Programa finalizado.")


# ==================== EJECUCIÓN ====================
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
