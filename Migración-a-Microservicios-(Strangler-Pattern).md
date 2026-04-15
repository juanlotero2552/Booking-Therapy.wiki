# Migración a Microservicios (Strangler Pattern)

## Módulo Estrangulado: Pagos

---

## Matriz de Decisión

| Módulo         | Consumo de Recursos | Frecuencia de Cambio | Acoplamiento | Decisión |
|----------------|--------------------|----------------------|--------------|---------|
| Autenticación  | Bajo (validaciones simples de usuarios) | Bajo (cambios poco frecuentes) | Alto (depende de usuarios y sesiones) | Mantener en Django |
| Reservas       | Medio (gestión de citas y disponibilidad) | Medio (ajustes en lógica de negocio) | Medio (relación con usuarios y servicios) | Mantener en Django |
| Pagos          | Alto (procesamiento de transacciones) | Alto (cambios en métodos de pago y validaciones) | Bajo (puede aislarse fácilmente) | Estrangular a Flask |

---

## Justificación

El módulo de pagos fue seleccionado como candidato para migrarse a un microservicio debido a su alto consumo de recursos y su alta frecuencia de cambio. Este módulo puede afectar el rendimiento del sistema monolítico, especialmente durante el procesamiento de transacciones.

Además, presenta un bajo acoplamiento con otros componentes del sistema, lo que permite separarlo sin impactar significativamente el resto de la aplicación.

---

## Separación Técnica

Para implementar el Strangler Pattern se realizaron los siguientes cambios:

- Se creó un microservicio independiente en Flask (`payments-service`) encargado de la lógica de pagos  
- Se definieron nuevas rutas `/api/v2/payments` para el microservicio  
- El sistema principal en Django mantiene las rutas `/api/v1/`  
- Se configuró Nginx como proxy inverso para enrutar las solicitudes según la URL  
- Se utilizó Docker y docker-compose para ejecutar Django, Flask, Nginx y la base de datos de forma integrada  

---

## Flujo de Peticiones

1. El cliente realiza una solicitud HTTP  
2. Nginx recibe la petición  
3. Si la ruta inicia con `/api/v1/` → se redirige a Django  
4. Si la ruta inicia con `/api/v2/` → se redirige a Flask  
5. El servicio correspondiente procesa la solicitud y responde en formato JSON  

---

## Configuración de Nginx (Snippet)

```nginx
server {
    listen 80;

    location /api/v1/ {
        proxy_pass http://django_backend:8000;
    }

    location /api/v2/ {
        proxy_pass http://flask_payments:5000;
    }
}
```

---

## 📊 Diagrama de Arquitectura

```mermaid
flowchart LR
    Cliente --> Nginx
    Nginx -->|/api/v1| Django
    Nginx -->|/api/v2| Flask
    Django --> DB[(Base de Datos)]
    Flask --> DB
```

---

## Impacto de la Migración

- Se reduce la carga del monolito Django  
- Se mejora la escalabilidad del módulo de pagos  
- Se permite evolucionar el sistema de forma gradual  
- Se incrementa la resiliencia ante fallos  