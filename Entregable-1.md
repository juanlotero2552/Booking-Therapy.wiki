# Entregable 1

## Justificación de la Estructura de Carpetas

### Arquitectura por Capas y Módulos

Hemos adoptado una arquitectura limpia (Clean Architecture) con separación en:

#### 1. Domain Layer (/domain)
- Contiene las entidades del negocio y reglas fundamentales
- Independiente de frameworks y bases de datos
- Incluye: entities.py, repositories.py, builders.py

#### 2. Application Layer (/application)
- Orquesta los casos de uso del sistema
- Implementa servicios y factories
- Depende solo de la capa de dominio

#### 3. Infrastructure Layer (/infrastructure)
- Implementa repositorios concretos
- Maneja comunicación con bases de datos y servicios externos

#### 4. Presentation Layer (/presentation)
- API endpoints (DRF)
- Serializers para transformación de datos

### Beneficios
- **Mantenibilidad**: Cambios en una capa no afectan las demás
- **Testeabilidad**: Cada capa puede probarse de forma aislada
- **Escalabilidad**: Facilita la evolución del sistema

---

## Diagrama de Secuencia: Agendamiento de Cita

**Funcionalidad más compleja implementada**: Reserva de cita con terapeuta

```mermaid
sequenceDiagram
    participant C as Cliente (Frontend)
    participant V as APIView (presentation/views.py)
    participant S as Serializer (presentation/serializers.py)
    participant SRV as Service (application/services.py)
    participant B as Builder (domain/builders.py)
    participant R as Repository (infrastructure/repositories.py)
    participant DB as Base de Datos

    C->>V: POST /api/agenda/appointments/
    V->>S: validate(data)
    S-->>V: datos validados
    
    V->>SRV: create_appointment(client_id, slot_id)
    
    SRV->>R: get_slot_by_id(slot_id)
    R->>DB: SELECT * FROM slots WHERE id = ?
    DB-->>R: slot_data
    R-->>SRV: AvailabilitySlot(entity)
    
    SRV->>SRV: validar disponibilidad (slot.is_booked)
    
    alt Slot disponible
        SRV->>B: construir Appointment entity
        B->>SRV: Appointment(entity)
        
        SRV->>R: save_appointment(appointment)
        R->>DB: INSERT INTO appointments
        DB-->>R: confirmación
        
        SRV->>R: mark_slot_as_booked(slot_id)
        R->>DB: UPDATE slots SET is_booked=true
        DB-->>R: éxito
        
        R-->>SRV: appointment_id
        SRV-->>V: AppointmentResponse
        
        V-->>C: 201 Created (cita creada)
    else Slot no disponible
        SRV-->>V: raise ConflictError
        V-->>C: 409 Conflict (slot ya reservado)
    end
```
---

## Estrategia de API Gateway: Visión de Escalabilidad

El sistema está preparado para integrarse con un API Gateway que centralice:

| Función | Beneficio |
|---------|-----------|
| **Autenticación centralizada** | El gateway valida tokens JWT antes de llegar a nuestros servicios |
| **Rate limiting** | Protección contra abusos (ej: 5 intentos de signup/minuto) |
| **Enrutamiento** | `api/agenda/*` → Agenda Service, `api/auth/*` → Auth Service |
| **Transformación de protocolos** | WebSocket para notificaciones en tiempo real |

### ¿Por qué nuestra arquitectura facilita esto?
- Cada módulo tiene boundaries claros (carpetas separadas)
- Usamos inyección de dependencias (factories)
- Las URLs están prefijadas (`/api/agenda/`, `/api/auth/`)

### Ejemplo de configuración futura con Kong
```yaml
routes:
  - path: /api/agenda/appointments/
    rate_limit: 100/minute
    auth: jwt_required
  
  - path: /api/auth/signup/
    rate_limit: 5/minute  # Prevenir spam
    auth: none