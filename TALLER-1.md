**Módulo: Reserva de Sesiones Terapéuticas**

**Problema**
La creación de una reserva de sesión terapéutica implicaba varias responsabilidades que podían terminar mezcladas en la vista, como:
* Validar la disponibilidad del terapeuta
* Crear una sesión válida
* Procesar el pago de la reserva
Si esta lógica se maneja directamente en la vista, el código se vuelve difícil de entender, mantener y modificar, además de generar un alto acoplamiento entre componentes.

**Solución Arquitectónica**
Para resolver este problema, se aplicó una refactorización basada en arquitectura limpia, separando claramente las responsabilidades del sistema mediante el uso de una capa de servicios y patrones creacionales.

**1. Service Layer**
Se creó la clase ReservaService, la cual centraliza toda la lógica relacionada con la creación de una reserva.
Este servicio se encarga de:
* Orquestar el proceso completo de la reserva
* Coordinar la creación de la sesión
* Delegar el procesamiento del pago
La vista únicamente llama a este servicio, evitando que la lógica de negocio quede dispersa.

**2. Builder**
Se implementó SesionBuilder para construir una sesión de manera controlada.
El Builder permite:
* Crear la sesión paso a paso
* Validar que el terapeuta tenga disponibilidad
* Garantizar que la sesión solo se cree si cumple todas las condiciones necesarias
De esta forma, se evita la creación de sesiones inválidas o incompletas.

**3. Factory**
Se implementó una PagoFactory para manejar el procesamiento del pago.
La Factory decide qué tipo de pago utilizar según el entorno:
* En desarrollo, se utiliza un pago simulado
* En producción, se utilizaría un servicio de pago real
Esto permite cambiar el comportamiento del sistema sin modificar la lógica principal de la reserva.

**Diagrama de clases del módulo de reserva de sesiones :**

<p align="center">
  <img width="447" height="639" alt="Screenshot 2026-02-10 at 1 16 46 PM" src="https://github.com/user-attachments/assets/297b9955-3218-4d65-9c7f-4c80240aa207" />
</p>

