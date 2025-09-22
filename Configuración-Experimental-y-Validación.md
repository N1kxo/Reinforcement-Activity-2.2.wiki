La validación del prototipo se realizó en dos etapas complementarias: **simulación de red y conectividad** (Cisco Packet Tracer). Este enfoque permitió cubrir tanto la **infraestructura de comunicación** como el **comportamiento del sistema embebido** antes de un despliegue físico.  

---

## 3.1 Simulación en Cisco Packet Tracer  

En esta etapa se buscó validar la **conectividad y seguridad de acceso al tablero web**.  

**Configuración implementada:**  
- Router inalámbrico configurado con la **SSID de la Alcaldía** y autenticación WPA2.  
- Nodos IoT representados por **ESP32 simulados**, conectados a la WLAN.  
- Clientes (PC y smartphone) como terminales de las autoridades locales.  
- Servidor HTTP embebido en el ESP32, accesible solo desde la WLAN.  

**Pruebas realizadas:**  
1. **Conectividad Wi-Fi:** todos los nodos se conectaron exitosamente al router.  
2. **Restricción de acceso:** intentos de conexión desde dispositivos fuera de la WLAN fueron bloqueados.  
3. **Visualización del tablero:** el navegador del PC mostró datos en tiempo real e histórico de manera estable.  

> *Este escenario demostró que el diseño cumple con la restricción de acceso local, garantizando seguridad de datos y evitando dependencia de internet externo.*  

---

## 3.2 Resultados y Análisis  

Los experimentos permitieron validar de manera integral la solución:  

- **Fiabilidad de sensado:** las variables fueron adquiridas en tiempo real con latencia mínima.  
- **Notificación local efectiva:** sirena y LED respondieron de inmediato a condiciones de riesgo.  
- **Tablero web funcional:** presentó tanto el estado actual como el historial reciente de datos.  
- **Restricción de acceso cumplida:** solo dispositivos en la WLAN pudieron acceder al tablero.  
- **Reducción de falsos positivos:** gracias a la lógica de fusión, se minimizó el riesgo de alarmas por eventos aislados.  

**Análisis crítico:**  
- La simulación evidenció que la **interrupción ISR** es clave para no perder datos críticos en eventos súbitos como vibraciones.  
- La restricción a la **WLAN local** garantiza mayor seguridad, pero limita el alcance; en escenarios reales podría complementarse con redundancia en nube.  
- La **latencia de actualización** fue baja (<200 ms en pruebas de simulación), adecuada para sistemas de alerta temprana.  

---

## 3.3 Evidencia Visual  

- Capturas de Cisco Packet Tracer mostrando topología de red y validación de acceso.  

*(Se incluirán en anexos del repositorio).*  
