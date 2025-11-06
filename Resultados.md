## 🧪 Pruebas y Resultados

Durante las pruebas del sistema, se verificó la correcta comunicación entre los dos Arduinos mediante el protocolo **I2C**, así como la transmisión de datos hacia el script en **Python** a través del puerto serial.  
El sensor ultrasónico **HC-SR04** midió distancias con precisión aceptable en un rango de **2 cm a 50 cm**, y los valores obtenidos se enviaron exitosamente a la plataforma **ThingSpeak** para su visualización en tiempo real.

En el dashboard se observaron los siguientes resultados:
- El gráfico de distancia mostró variaciones coherentes según el movimiento del objeto frente al sensor.  
- El indicador de alerta se activó correctamente cuando la distancia fue menor a **20 cm**.  
- Los datos se actualizaron en ThingSpeak con un intervalo promedio de **15 segundos**, sin pérdida significativa de información.

### ✅ Conclusión

El sistema demostró un funcionamiento estable y confiable, cumpliendo con el objetivo de **medir y monitorear distancias en tiempo real** mediante comunicación I2C y visualización en la nube. Esto valida la integración entre hardware (Arduinos y sensor) y software (Python + ThingSpeak) como una solución efectiva para aplicaciones de monitoreo remoto.
