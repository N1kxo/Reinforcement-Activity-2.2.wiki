La validación del prototipo se realizó mediante **simulación de red y conectividad en Cisco Packet Tracer**. Este entorno permitió recrear la infraestructura de comunicación propuesta y verificar que el sistema cumpla con las restricciones técnicas del reto antes de su despliegue físico.  

---

## Simulación en Cisco Packet Tracer  

En esta etapa se buscó validar la **conectividad, seguridad y accesibilidad del tablero web**.  

**Configuración implementada:**  
- Router inalámbrico configurado con la **SSID de la Alcaldía**, autenticación WPA2 y direccionamiento IP dinámico.  
- Nodos IoT representados por **ESP32 simulados**, conectados a la WLAN local.  
- Clientes (PC y smartphone) actuando como terminales de las autoridades locales.  
- **Servidor HTTP embebido** en el ESP32 para alojar el tablero de control.  

**Pruebas realizadas:**  
1. **Conectividad Wi-Fi:** todos los nodos se conectaron exitosamente al router y recibieron dirección IP válida.  
2. **Restricción de acceso:** intentos de conexión desde dispositivos externos a la WLAN fueron bloqueados.  
3. **Visualización del tablero:** navegadores en PC y smartphone mostraron los datos de las variables sensadas en tiempo real y con histórico reciente.  
4. **Prueba de fallos controlados:** al desconectar un cliente de la WLAN, se confirmó que no puede acceder al tablero, reforzando la seguridad del sistema.  

> *Este escenario evidenció que el diseño garantiza conectividad local segura, cumplimiento de las restricciones del reto y disponibilidad de información crítica en la red de la Alcaldía.*  

---

## Resultados y Análisis  

Los experimentos permitieron validar de manera integral la solución:  

- **Fiabilidad de sensado y comunicación:** las variables fueron transmitidas y visualizadas sin pérdida de información.  
- **Notificación local efectiva:** la activación de sirena y LED se integró de manera coherente con la lógica de fusión.  
- **Tablero web funcional:** mostró datos en vivo y mantuvo un registro histórico accesible.  
- **Restricción de acceso validada:** solo dispositivos conectados a la WLAN pudieron visualizar la información.  
- **Minimización de falsos positivos:** la lógica de fusión redujo el riesgo de activaciones innecesarias.  

**Análisis crítico:**  
- El uso de **ISR en el ESP32** es clave para garantizar respuesta inmediata ante eventos súbitos (ej. vibraciones o lluvias intensas).  
- La **limitación a WLAN local** refuerza la seguridad de los datos, aunque en un despliegue real se podría considerar redundancia en nube para respaldo.  
- La **latencia observada** fue baja (<200 ms en simulación), suficiente para un sistema de alerta temprana.  
- El diseño es **escalable**: la topología en Packet Tracer permite añadir más nodos IoT sin comprometer la conectividad básica.  

---

## Evidencia Visual  

- Capturas de **Cisco Packet Tracer** mostrando la topología de red, configuración de nodos y validación del acceso al tablero.  

<img width="1112" height="442" alt="imagen_2025-09-22_223308482" src="https://github.com/user-attachments/assets/9aeaeaec-3edb-4bf9-bb6d-fbc750a332a9" />

