# Uso rápido

1. Abrir el proyecto en Arduino IDE (Archivo → Abrir → seleccionar `esp32_camera_brazo.ino`).
2. Seleccionar placa: `AI Thinker ESP32-CAM` o `ESP32 Wrover Module` (activar PSRAM si aplica).
3. Instalar/confirmar dependencias:
   - Asegúrate de tener el ESP32 Arduino core instalado.
   - El código requiere los ficheros de inferencia de Edge Impulse (normalmente añadidos al proyecto cuando exportas desde Edge Impulse).
4. Configurar el modelo Edge Impulse:
   - Exporta el modelo desde Edge Impulse para Arduino y añade los archivos generados al mismo directorio del sketch.
5. Conectar el hardware:
   - Cámara: integrada en la placa (AI-Thinker).
   - Servo: conectar señal al pin `SERVO_PIN` (GPIO 13 por defecto), VCC a 5V (fuente externa recomendada), GND a GND de la placa.
6. Compilar y subir:
   - Compilar en Arduino IDE y subir al módulo. Usa un adaptador FTDI/USB-to-Serial si tu placa lo requiere para boot/flash.
7. Monitor serie:
   - Abrir Monitor Serie a 115200 baudios para ver logs e inferencias.

Salida esperada:
- Mensajes de inicialización de cámara.
- Por cada inferencia: tiempos de procesamiento y probabilidades por etiqueta.
- Mensaje sobre movimiento del servo: `Servo -> <label> (<conf>) => <angle>`.

Consejos y solución de problemas:
- Si la cámara no inicializa, revisa que la macro del modelo de cámara esté correctamente definida al inicio del archivo.
- Problemas con PSRAM: activa PSRAM en las opciones de placa si usas modelos/frames grandes.
- Si el servo no se mueve, confirma la alimentación del servo y que `SERVO_PIN` coincide con la conexión física.
