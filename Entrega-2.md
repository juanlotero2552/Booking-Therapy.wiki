# Actualización de Diagramas — Booking Therapy


## 1. Diagrama General de Arquitectura (AWS + Nginx + Flask + Broker)

```mermaid
flowchart TB
    USER[Usuario / Cliente Web]

    subgraph AWS[AWS EC2 - Docker Compose]

        FRONT[Frontend React + Vite]

        NGINX[Nginx API Gateway]

        DJANGO[Django Monolito API v1]

        subgraph MICROSERVICES[Microservicios Flask]
            PAYMENTS[Payments Service Flask API v2]
            AGENDA[Agenda Service Flask API v2]
        end

        subgraph ASYNC[Comunicación Asíncrona]
            REDIS[(Redis Broker)]
            CELERY[Celery Worker]
            PAYMENTS_CONSUMER[Payments Consumer]
            AGENDA_CONSUMER[Agenda Consumer]
        end

        subgraph DATABASES[Bases de Datos PostgreSQL]
            DB_MAIN[(vis_vitalis_db)]
            DB_PAY[(vis_payments_db)]
            DB_AGENDA[(vis_agenda_db)]
        end
    end

    USER --> FRONT
    FRONT --> NGINX

    NGINX --> DJANGO
    NGINX --> PAYMENTS
    NGINX --> AGENDA

    DJANGO --> DB_MAIN

    PAYMENTS --> DB_PAY
    AGENDA --> DB_AGENDA

    DJANGO --> REDIS
    REDIS --> CELERY
    REDIS --> PAYMENTS_CONSUMER
    REDIS --> AGENDA_CONSUMER

    AGENDA --> PAYMENTS
```

---

# 2. Diagrama del Strangler Pattern

```mermaid
flowchart LR

    CLIENTE[Cliente / Frontend]

    NGINX[Nginx Gateway]

    MONOLITO[Django Monolito]

    MS1[Flask Payments Service]
    MS2[Flask Agenda Service]

    CLIENTE --> NGINX

    NGINX -->|API v1| MONOLITO

    NGINX -->|API v2 Payments| MS1
    NGINX -->|API v2 Agenda| MS2

    MONOLITO -. Migración gradual .-> MS1
    MONOLITO -. Migración gradual .-> MS2
```

---

# 3. Diagrama de Comunicación Asíncrona

```mermaid
sequenceDiagram
    participant Django as Django Backend
    participant Redis as Redis Broker
    participant Consumer as Flask Consumers
    participant Worker as Celery Worker
    participant DB as PostgreSQL

    Django->>Redis: Publica evento
    Redis->>Consumer: Distribuye evento
    Consumer->>DB: Actualiza información

    Django->>Redis: Tarea asíncrona
    Redis->>Worker: Cola Celery
    Worker->>DB: Genera reportes/notificaciones
```

---

# 4. Diagrama de Infraestructura AWS

```mermaid
flowchart TB

    INTERNET[Internet]

    subgraph AWS[AWS Academy]

        EC2[EC2 Instance Ubuntu]

        subgraph DOCKER[Docker Compose]
            FRONTEND[Frontend React]
            NGINX2[Nginx Gateway]
            DJANGO2[Django Backend]
            FLASK1[Payments Flask]
            FLASK2[Agenda Flask]
            REDIS2[Redis Broker]
            CELERY2[Celery Worker]
            POSTGRES[(PostgreSQL Databases)]
        end
    end

    INTERNET --> EC2

    EC2 --> FRONTEND
    EC2 --> NGINX2

    NGINX2 --> DJANGO2
    NGINX2 --> FLASK1
    NGINX2 --> FLASK2

    DJANGO2 --> POSTGRES
    FLASK1 --> POSTGRES
    FLASK2 --> POSTGRES

    DJANGO2 --> REDIS2
    REDIS2 --> CELERY2
```

---

# 5. Explicación Arquitectónica

## Arquitectura híbrida

El sistema implementa una arquitectura híbrida basada en:

* Monolito Django para funcionalidades heredadas.
* Microservicios Flask para módulos independientes.
* Nginx como API Gateway.
* Redis como Message Broker.
* Celery para tareas asíncronas.
* PostgreSQL bajo el patrón Database per Service.
* Docker Compose para orquestación.
* AWS EC2 como infraestructura cloud.

---

## Aplicación del Strangler Pattern

La arquitectura usa el patrón Strangler para migrar gradualmente funcionalidades del monolito Django hacia microservicios Flask independientes.

Actualmente:

* Django mantiene funcionalidades centrales.
* Payments Service maneja pagos.
* Agenda Service maneja reservas y agenda.
* Nginx enruta tráfico entre API v1 y API v2.

---

## API Gateway con Nginx

Nginx centraliza:

* Ruteo de solicitudes.
* Balance lógico entre servicios.
* Exposición de endpoints.
* Encapsulamiento de microservicios.
* Punto único de acceso.

---

## Comunicación Asíncrona

Redis funciona como broker de eventos y colas.

Los consumidores Flask y Celery permiten:

* Procesamiento desacoplado.
* Resiliencia.
* Tareas en segundo plano.
* Manejo de eventos.
* Escalabilidad.

---

## Beneficios de la arquitectura

* Escalabilidad independiente.
* Alta mantenibilidad.
* Desacoplamiento de módulos.
* Mayor resiliencia.
* Mejor despliegue cloud.
* Migración progresiva del monolito.
* Preparación para arquitectura empresarial.