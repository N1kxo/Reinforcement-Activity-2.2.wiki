# Diagrmas UML

1. Diagrama de bloques:

```
@startuml
title Arquitectura IoT – Monitoreo de Taludes

package "Capa de Percepción" {
  [Sensor Inclinación]
  [Sensor Humedad]
  [Sensor Vibración]
  [Sensor Lluvia]
  [Sirena]
  [LED]
}

package "Capa de Procesamiento (Edge)" {
  [ESP32]
  [Servidor Web Embebido]
  [Lógica de Fusión]
}

package "Capa de Red" {
  [Router WLAN Alcaldía]
}

package "Capa de Aplicación" {
  [Tablero Web en PC/Móvil]
  [Usuario Autoridad Local]
}

[Sensor Inclinación] --> [ESP32]
[Sensor Humedad] --> [ESP32]
[Sensor Vibración] --> [ESP32]
[Sensor Lluvia] --> [ESP32]
[ESP32] --> [Servidor Web Embebido]
[ESP32] --> [Lógica de Fusión]
[ESP32] --> [Router WLAN Alcaldía]
[Lógica de Fusión] --> [Sirena]
[Lógica de Fusión] --> [LED]
[Router WLAN Alcaldía] --> [Tablero Web en PC/Móvil]
[Usuario Autoridad Local] --> [Tablero Web en PC/Móvil]
@enduml
```

2. Diagrama de Componentes:

```
@startuml
title Componentes Software – Sistema IoT

component "Módulo de Sensado" {
  [Interrupciones ISR]
  [Lectura de sensores]
}

component "Módulo de Procesamiento" {
  [Lógica de Fusión]
  [Validación de alerta]
}

component "Módulo de Conectividad" {
  [Wi-Fi ESP32]
  [Servidor HTTP]
  [Comunicación HTTP GET/POST]
}

component "Módulo de Notificación Local" {
  [Sirena]
  [LED]
}

component "Módulo de Tablero Web" {
  [Interfaz Web]
  [Historial de datos]
  [Base de datos local]
}

[Lectura de sensores] --> [Lógica de Fusión]
[Lógica de Fusión] --> [Validación de alerta]
[Validación de alerta] --> [Sirena]
[Validación de alerta] --> [LED]
[Wi-Fi ESP32] --> [Servidor HTTP]
[Servidor HTTP] --> [Comunicación HTTP GET/POST]
[Comunicación HTTP GET/POST] --> [Interfaz Web]
[Interfaz Web] --> [Historial de datos]
[Historial de datos] --> [Base de datos local]
@enduml
```

3. Diagrama de Actividades:

```
@startuml
title Flujo de Actividad – Monitoreo de Taludes

start
:Captura de datos por ISR;
:Procesamiento con lógica de fusión;

if (¿Humedad + Vibración + Inclinación superan umbrales?) then (Sí)
  :Activar sirena y LED;
  :Registrar evento en historial;
else (No)
  :Continuar monitoreo;
endif

:Enviar datos al servidor web;
:Actualizar historial de datos;
:Visualización en tablero web;

stop
@enduml
```