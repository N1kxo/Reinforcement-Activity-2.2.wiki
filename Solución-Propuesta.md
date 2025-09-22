# Restricciones de Diseño

- **Técnicas:** Uso de un **ESP32**, sensores de inclinación, humedad, vibración y lluvia; servidor web embebido; interrupciones para captura de datos.

- **Regulatorias:** Acceso restringido exclusivamente a la **WLAN de la Alcaldía** (no uso de internet ni nube externa).

- **Económicas:** Hardware accesible y software libre (Arduino IDE, simuladores como Wokwi y Cisco Packet Tracer).

- **Escalabilidad:** Posibilidad de integrar más sensores o expandir a múltiples taludes conectados en red.

- **Tiempo y espacio:** Montaje compacto y validación en un entorno simulado antes de despliegue físico.

## Arquitectura IoT Propuesta

La arquitectura combina dispositivos IoT, red y aplicación:

1. Capa de Percepción: Sensores de inclinación, humedad, vibración y lluvia.

2. Capa de Procesamiento (Edge): ESP32 con servidor web embebido y lógica de fusión.

3. Capa de Red: WLAN (Wi-Fi de la Alcaldía).

4. Capa de Aplicación: Tablero de control accesible desde navegador en PC o móvil autorizado.

<img width="740" height="706" alt="image" src="https://github.com/user-attachments/assets/bd4dc012-bab0-4969-9b51-d94fbdb09bcf" />

### Diseño modular

- **Módulo de Sensado:** adquisición de datos vía interrupciones (ISR).

- **Módulo de Procesamiento:** lógica de fusión → combinación de 3 señales mínimas para activar alerta.

- **Módulo de Conectividad:** conexión Wi-Fi, servidor HTTP embebido.

- **Módulo de Notificación Local:** sirena + LED para alertas inmediatas.

- **Módulo de Tablero Web:** interfaz web para datos en tiempo real e históricos.

<img width="543" height="561" alt="image" src="https://github.com/user-attachments/assets/455dfeca-1031-47cb-9dad-5763d52e9f54" />

### Flujo de Actividad del Sistema

Se describe el ciclo de operación desde la captura de datos hasta la visualización, incluyendo decisiones lógicas. Esto cumple con “Representación clara del flujo de datos y decisiones”.

<img width="543" height="561" alt="image" src="https://github.com/user-attachments/assets/f121165e-3cf1-4d88-8b87-931cebc4163c" />

### Protocolos de Red

- **Wi-Fi (WLAN)**: conexión local sin internet.

- **HTTP/REST:** comunicación entre ESP32 y tablero de control.

- **MQTT (justificación académica):** Aunque no se implementa por restricción del reto, se explica que MQTT sería ideal en IoT distribuido por su bajo consumo de ancho de banda y soporte de publicación/suscripción.