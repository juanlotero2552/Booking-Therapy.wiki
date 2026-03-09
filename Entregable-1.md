# Justificación de la Estructura de Carpetas

## Arquitectura por Capas y Módulos
Hemos adoptado una arquitectura limpia (Clean Architecture) con separación en:

### 1. **Domain Layer** (`/domain`)
- Contiene las entidades del negocio y reglas fundamentales
- Independiente de frameworks y bases de datos
- Incluye: entities.py, repositories.py, builders.py

### 2. **Application Layer** (`/application`)
- Orquesta los casos de uso del sistema
- Implementa servicios y factories
- Depende solo de la capa de dominio

### 3. **Infrastructure Layer** (`/infrastructure`)
- Implementa repositorios concretos
- Maneja comunicación con bases de datos y servicios externos

### 4. **Presentation Layer** (`/presentation`)
- API endpoints (DRF)
- Serializers para transformación de datos

## Beneficios
- **Mantenibilidad**: Cambios en una capa no afectan las demás
- **Testeabilidad**: Cada capa puede probarse de forma aislada
- **Escalabilidad**: Facilita la evolución del sistema