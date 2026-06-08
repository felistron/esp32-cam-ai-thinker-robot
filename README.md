# esp32_camera_brazo

Proyecto de ejemplo para ESP32-CAM que realiza inferencia de imágenes con un modelo exportado desde Edge Impulse y mueve un servomotor según la etiqueta detectada (por ejemplo: `pila`, `papel`, `desconocido`).

**Resumen**
- **Hardware:** ESP32 con cámara (AI-Thinker / ESP-EYE), servomotor.  
- **Función:** Captura imagen, ejecuta modelo de clasificación/objetos con Edge Impulse SDK, mueve servo según la etiqueta con suficiente confianza.  
- **Uso típico:** Clasificación en dispositivo para acciones físicas (separación de objetos, demo robótica simple).

**Requisitos**
- Arduino IDE o PlatformIO con soporte ESP32.
- ESP32 Arduino Core (recomendado: 2.0.x o 3.x, el sketch maneja compatibilidad con ambas APIs LEDC).
- Librería `esp32-camera` (incluida en el core ESP32).
- Ficheros de inferencia generados por Edge Impulse (model/, ei_classifier_inferencing_categories, run_classifier, etc.).

**Archivos clave**
- [esp32_camera_brazo.ino](esp32_camera_brazo.ino): Código principal del proyecto.
- [USAGE.md](USAGE.md): Instrucciones detalladas de uso y carga.

**Notas de hardware**
- El servomotor se conecta al pin definido por `SERVO_PIN` (GPIO 13 por defecto). Use una fuente de 5V separada si el servo consume más corriente.
- Seleccione el modelo de cámara correcto comentando/descomentando la macro correspondiente al inicio del archivo (`CAMERA_MODEL_AI_THINKER` está activa por defecto).
