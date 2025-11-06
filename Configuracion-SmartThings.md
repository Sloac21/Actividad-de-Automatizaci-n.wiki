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
Aqui lo que se va a realizar es que se van a publicar los datos que se reciben por medio de comunicacion serial desde el arduino maestro
"""
import serial
import requests
import time
import sys

# ==================CONFIGURACION =============
COM_PORT = 'COM3'   # aqui se conecta el arduino para la comunicacion serial
BAUD_RATE = 9600
TIMEOUT = 2

# Configuracion de la conexion con ThingSpeak
CHANNEL_ID = '3134651'
WRITE_API_KEY = 'RKN0TMUOGRIXFX7Z'
THINGSPEAK_URL = 'https://api.thingspeak.com/update'

# ============== publicion de los datos =======================
def publish_to_thingspeak(distance):
    """
    aqui es donde se envia el valor de la distancia a un canal de Thingspeak.
    true si funciono o False no funciono.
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
                print(f"Publicado en ThingSpeak con ID de entrada: {entry_id}")
                return True
            else:
                print("Error en el envio")
                return False
        else:
            print("error")
            return False
           
    except Exception as e:
        print(f"error: {e}")
        return False


# ================== tomar los datos de Arduino ====================
def parse_arduino_data(line):
    """
    aqui lo que sucede es que se recibe una línea del puerto serial y busca un valor de distancia con el formato:
    DISTANCE:<valor>
    Si el formato es correcto nos da el valor pero sino nos devuelve "none".
    """
    line = line.strip()
    
    if line.startswith('DISTANCE:'):
        try:
            distance_str = line.split(':')[1]
            distance = float(distance_str)
            return distance
        except (IndexError, ValueError) as e:
            print(f"Error  en el dato: {e}")
            return None
    return None


# ==================== FUNCIoN PRINCIPAL ====================
def main():
    """
    se hace la conexión serial con el Arduino se
    leen los datos enviados y se suben en thingspeak.
    """
  
  
    print(f"Canal: {CHANNEL_ID}")
    print(f"Puerto serial: {COM_PORT}")
    
    # Conectar con el Arduino
    try:
        print(f"\nConectando al Arduino en {COM_PORT}...")
        ser = serial.Serial(COM_PORT, BAUD_RATE, timeout=TIMEOUT)
        time.sleep(2)  #se espera a que el Arduino reinicie tras la conexion
        print("se conecto con el arduino.\n")
        print("Leyendo datos\n")
        
    except serial.SerialException as e:
        print(f"No se pudo abrir el puerto serial {COM_PORT}")
        print(f"Error: {e}")
        sys.exit(1)
    
    # ciclo principal
    try:
        while True:
            if ser.in_waiting > 0:
                line = ser.readline().decode('utf-8', errors='ignore')
                
                # mostrar todo lo recibido del Arduino
                print(f"Arduino: {line.strip()}")
                
                # Procesar si es un dato de distancia
                distance = parse_arduino_data(line)
                
                if distance is not None:
                    print(f"\nDistancia medida: {distance} cm")
                    
                    # subir en ThingSpeak
                    success = publish_to_thingspeak(distance)
                    
                    if success:
                        print(f"Datos enviados correctamente a ThingSpeak")
                        print(f"datos se encuentran en https://thingspeak.com/channels/{CHANNEL_ID}\n")
                    else:
                        print("Error\n")
                    
                    # se espera antes de seguir leyendo
                    time.sleep(1)
    
        
    except Exception as e:
        print(f"\nerror: {e}")
        
    finally:
        if 'ser' in locals() and ser.is_open:
            ser.close()
            print("Conexion cerrada")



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
