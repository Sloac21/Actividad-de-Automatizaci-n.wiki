# 🌐 Proyecto de Automatización – Two Levels Controller (IoT Ecosystem)

## 🎯 Objetivo del Proyecto

### Objetivo General
**Diseñar, desarrollar e implementar un sistema de control de dos niveles** para el monitoreo de distancia mediante un sensor ultrasónico HC-SR04, integrando comunicación I2C entre microcontroladores y **conexión a la nube a través de ThingSpeak** mediante un script en Python para la visualización remota de los datos.

---

### Objetivos Específicos
* **Diseño del sistema de control:** Implementar una arquitectura **maestro–esclavo basada en I2C**, donde el periférico capture la distancia con el sensor HC-SR04 y el controlador procese la información.
* **Control de actuador:** Encender un **LED de alerta** cuando la distancia sea menor al umbral establecido (por ejemplo, **10 cm**).
* **Integración IoT:** Utilizar un programa en **Python** para leer los datos enviados por el Arduino maestro vía serial y **transmitirlos a ThingSpeak**, permitiendo el almacenamiento y visualización en tiempo real.
* **Dashboard remoto:** Configurar un panel en **ThingSpeak** con indicadores de distancia actual, alertas de proximidad y gráfica histórica del comportamiento del sistema.
* **Validación experimental:** Probar el sistema físicamente, documentar los resultados de desempeño y demostrar su funcionamiento en video.

---

## 📘 Introducción y Contexto

El presente proyecto se desarrolla en el marco del módulo de **Automatización y Control de Procesos**, con el propósito de integrar conceptos de control distribuido, comunicación entre microcontroladores y **monitoreo remoto mediante IoT**.

El sistema está compuesto por **dos microcontroladores Arduino Uno** conectados mediante I2C, donde uno cumple el rol de **periférico (esclavo)** encargado de realizar mediciones de distancia usando un sensor HC-SR04, mientras que el otro actúa como **controlador (maestro)** que evalúa las lecturas, activa un LED cuando la distancia medida está por debajo del umbral establecido y envía la información al computador a través del puerto serial.

El computador ejecuta un **script en Python** que se encarga de enviar los datos a la plataforma **ThingSpeak**, donde se almacenan y grafican automáticamente.

> El valor agregado del proyecto radica en su integración con plataformas IoT en la nube, permitiendo **supervisar el comportamiento del sistema en tiempo real** desde cualquier dispositivo con conexión a internet. Este enfoque es aplicable a contextos de hogares inteligentes, seguridad perimetral o detección de obstáculos en robótica.

---

## ⚙️ Explicación Preliminar de la Solución

La solución propuesta implementa un sistema **jerárquico de dos capas** y una tercera capa de visualización IoT:

### Arquitectura de Capas
1.  **Capa 1 – Periférico (I2C Slave):** Captura la distancia con el sensor ultrasónico **HC-SR04** y envía los valores al controlador mediante comunicación **I2C**.
2.  **Capa 2 – Controlador (I2C Master):** Recibe los datos del periférico, ejecuta la lógica de decisión (enciende un LED si la distancia es **menor a 10 cm**) y los transmite al computador por el **puerto serial**.
3.  **Capa 3 – Integración IoT (Python + ThingSpeak):** Un script en **Python** recibe los datos seriales del Arduino maestro y los envía al canal correspondiente en **ThingSpeak**, donde se grafican y almacenan automáticamente.

### Flujo del Sistema
* El periférico mide la distancia con el sensor HC-SR04.
* Envía el valor al controlador mediante I2C.
* El controlador compara la distancia con el umbral establecido.
* **Si la distancia es menor, activa un LED de alerta.**
* Envía los datos por serial al computador.
* El script Python lee el valor y lo publica en ThingSpeak.
* Los dashboards de ThingSpeak muestran los datos en tiempo real.
---

## 📂 Contenido de la Wiki     
- [Código del Periférico (I2C Slave)](Codigo-Periferico)  
- [Código del Controlador (I2C Master)](Codigo-Controlador)  
- [Configuración del Dashboard en ThingSpeak](Dashboard)  
- [Pruebas y Resultados](Resultados)  
- [🔁 Diagrama de Flujo del Sistema](Flujo-General-del-Sistema)
- [Video Demostrativo](Video)   

---

## ✍️ Autores  
**Universidad de La Sabana – Facultad de Ingeniería**  
Proyecto desarrollado para el curso *Automatización y Control de Procesos (ACP)*  
**Equipo:**  
- 👤 *Manuel Felipe Paredes* – COnfiguracion codigo python, smarthings dashboard y montaje circuito  
- 👤 *Samuel Lopez Acosta* – Configuracion I2C Master Slave y montaje circuito

---


