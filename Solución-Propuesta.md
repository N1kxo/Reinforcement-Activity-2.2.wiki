# Restricciones de Diseño

### Técnicas
Uso de un **ESP32**, sensores de inclinación, humedad, vibración y lluvia; servidor web embebido; interrupciones para captura de datos.

### Regulatorias
Acceso restringido exclusivamente a la **WLAN de la Alcaldía** (sin uso de internet ni nube externa).

### Económicas
Hardware accesible y software libre (**Arduino IDE**, simuladores como **Wokwi** y **Cisco Packet Tracer**).

### Escalabilidad
Posibilidad de integrar más sensores o expandir a múltiples taludes conectados en red.

### Tiempo y Espacio
Montaje compacto y validación en entorno simulado antes del despliegue físico.

---

# Arquitectura IoT Propuesta

La arquitectura combina dispositivos IoT, red y aplicación en cuatro capas:

1. **Capa de Percepción:** Sensores de inclinación, humedad, vibración y lluvia.  
2. **Capa de Procesamiento (Edge):** ESP32 con servidor web embebido y lógica de fusión.  
3. **Capa de Red:** WLAN (Wi-Fi de la Alcaldía).  
4. **Capa de Aplicación:** Tablero de control accesible desde navegador en PC o móvil autorizado.  

<p align="center">  
  <img width="740" height="706" alt="Arquitectura IoT" src="https://github.com/user-attachments/assets/bd4dc012-bab0-4969-9b51-d94fbdb09bcf" />  
</p>  

---

## Diseño Modular

- **Módulo de Sensado:** adquisición de datos vía interrupciones (ISR).  
- **Módulo de Procesamiento:** lógica de fusión → combinación de al menos 3 señales para activar alerta.  
- **Módulo de Conectividad:** conexión Wi-Fi y servidor HTTP embebido.  
- **Módulo de Notificación Local:** sirena + LED para alertas inmediatas.  
- **Módulo de Tablero Web:** interfaz web para datos en tiempo real e históricos.  

<p align="center">  
  <img width="543" height="561" alt="Componentes Software" src="https://github.com/user-attachments/assets/455dfeca-1031-47cb-9dad-5763d52e9f54" />  
</p>  

---

## Flujo de Actividad del Sistema

El ciclo de operación sigue esta secuencia:

1. Captura de datos por ISR.  
2. Procesamiento con lógica de fusión.  
3. Decisión: si las señales superan los umbrales → activar sirena y LED; de lo contrario, continuar monitoreo.  
4. Envío de datos al servidor web.  
5. Visualización en el tablero con actualización del historial.  

<p align="center">  
  <img width="543" height="561" alt="Flujo de Actividad" src="https://github.com/user-attachments/assets/f121165e-3cf1-4d88-8b87-931cebc4163c" />  
</p>  

---

## Protocolos de Red

- **Wi-Fi (WLAN):** conexión local sin internet.  
- **HTTP/REST:** comunicación entre ESP32 y tablero de control.  
- **MQTT (justificación académica):** Aunque no se implementa por restricción del reto, se reconoce que sería ideal en IoT distribuido por su bajo consumo de ancho de banda y modelo de publicación/suscripción.  
