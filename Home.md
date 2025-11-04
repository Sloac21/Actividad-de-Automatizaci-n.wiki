# 🌐 Proyecto de Automatización – Two Levels Controller (IoT Ecosystem)

## 🎯 Objetivo del Proyecto  
### Objetivo General  
Diseñar, desarrollar e implementar un sistema de control de dos niveles para el monitoreo de distancia mediante un sensor ultrasónico **HC-SR04**, integrando comunicación **I2C** entre microcontroladores y conexión a la nube a través de **ThingSpeak** para visualización remota de los datos.

### Objetivos Específicos  
1. **Diseño del sistema de control:** Implementar una arquitectura maestro-esclavo basada en I2C donde el periférico capture la distancia con el sensor HC-SR04 y el controlador procese la información.  
2. **Control de actuador:** Encender un LED de alerta cuando la distancia sea menor al umbral establecido (por ejemplo, 10 cm).  
3. **Integración IoT:** Configurar y enviar los datos medidos en tiempo real al servicio **ThingSpeak**, permitiendo la visualización y registro histórico.  
4. **Dashboard remoto:** Crear un tablero con indicadores de distancia actual, alertas de proximidad y gráfica histórica del comportamiento del sistema.  
5. **Validación experimental:** Probar el sistema físicamente, documentar los resultados de desempeño y demostrar su funcionamiento en video.  
---

## 📘 Introducción y Contexto  
El presente proyecto se desarrolla en el marco del módulo de **Automatización y Control de Procesos**, con el propósito de integrar conceptos de control distribuido, comunicación entre microcontroladores y monitoreo remoto mediante IoT.

El sistema está compuesto por **dos microcontroladores** Arduino Uno conectados mediante **I2C**, donde uno cumple el rol de **periférico (slave)** encargado de realizar mediciones de distancia usando un sensor **HC-SR04**, mientras que el otro actúa como **controlador (master)** que evalúa las lecturas, activa un LED cuando la distancia medida está por debajo del umbral establecido y envía la información a la nube mediante conexión WiFi.

El valor agregado del proyecto radica en su **integración con plataformas IoT**, lo que permite supervisar el comportamiento del sistema en tiempo real desde cualquier dispositivo con conexión a internet. Esto representa un prototipo funcional aplicable a contextos de **hogares inteligentes**, **seguridad perimetral** o **detección de obstáculos** en robótica.

---

## ⚙️ Explicación Preliminar de la Solución  
La solución propuesta implementa un sistema jerárquico de dos capas:

- **Capa 1 – Periférico (I2C Slave):** Captura la distancia con el sensor ultrasónico HC-SR04 y envía los valores al controlador cada segundo mediante comunicación I2C.  
- **Capa 2 – Controlador (I2C Master):** Recibe los datos del periférico, ejecuta la lógica de decisión (encendido del LED si la distancia < 10 cm), y transmite los resultados a la plataforma ThingSpeak.

Esta estructura modular separa la adquisición de datos del control y la comunicación IoT, permitiendo una arquitectura escalable, flexible y confiable.  

El sistema opera de la siguiente forma:
1. El periférico mide la distancia con el HC-SR04.  
2. Envía el valor al controlador usando el protocolo I2C.  
3. El controlador compara el valor con el umbral de seguridad.  
4. Si la distancia es menor, enciende un LED y genera una alerta.  
5. Los datos son enviados a **ThingSpeak** para ser graficados y analizados en tiempo real.  

---

## 📂 Contenido de la Wiki    
- [Diagrama de Actividad](Actividad)  
- [Código del Periférico (I2C Slave)](Codigo-Periferico)  
- [Código del Controlador (I2C Master)](Codigo-Controlador)  
- [Configuración del Dashboard en ThingSpeak](Dashboard)  
- [Pruebas y Resultados](Resultados)  
- [Video Demostrativo](Video)  
- [Conclusiones](Conclusiones)  

---

## ✍️ Autores  
**Universidad de La Sabana – Facultad de Ingeniería**  
Proyecto desarrollado para el curso *Automatización y Control de Procesos (ACP)*  
**Equipo:**  
- 👤 *Nombre Integrante 1* –   
- 👤 *Nombre Integrante 2* –  
- 👤 *Nombre Integrante 3* -  

---


