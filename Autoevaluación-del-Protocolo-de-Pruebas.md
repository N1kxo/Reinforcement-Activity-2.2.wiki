La validación del prototipo se realizó siguiendo un protocolo de pruebas estructurado, que permitió comprobar el cumplimiento de los requisitos planteados en el reto. A continuación, se presenta la autoevaluación de los principales aspectos evaluados:  

- **Pruebas funcionales:**  
  Se ejecutaron variaciones controladas en los parámetros de **humedad y vibración**, verificando que el sistema únicamente activara las alertas cuando se cumplían las condiciones establecidas por la lógica de fusión (mínimo tres señales críticas en umbral). Este comportamiento confirmó la efectividad del diseño para minimizar falsos positivos.  

- **Pruebas de conectividad:**  
  Se comprobó que el acceso al tablero web estuviera correctamente restringido a dispositivos conectados a la **WLAN de la Alcaldía**. Intentos de conexión externos fueron rechazados, lo que evidenció que la configuración de seguridad implementada es coherente con los lineamientos técnicos del reto.  

- **Pruebas de latencia y rendimiento:**  
  Se midió el tiempo de actualización de las variables en el tablero web, obteniendo un retardo **menor a 200 ms** en las simulaciones. Este resultado es adecuado para un sistema de **alerta temprana**, ya que garantiza notificaciones prácticamente en tiempo real.  

- **Lecciones aprendidas:**  
  Durante el proceso se identificó la **limitación de los simuladores** para representar fielmente algunos sensores físicos (ej. pluviómetro e inclinómetro). Este reto se resolvió mediante aproximaciones de señal y validación conceptual. Además, se concluyó que el uso de rutinas de **interrupción ISR** es indispensable para capturar eventos súbitos sin pérdida de datos.  

En general, el protocolo de pruebas permitió confirmar que el prototipo es **funcional, seguro y confiable** en un entorno simulado, y estableció la base para una validación futura en condiciones de campo.  
