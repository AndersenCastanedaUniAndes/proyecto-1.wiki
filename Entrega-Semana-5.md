
# Diseño del experimento 2 de arquitectura

## Seguridad de acceso (JWT + RBAC + Refresh + Revocación)

| Título del experimento | Disponibilidad bajo carga |
|------------------------|---------------------------|
| Propósito del experimento | Demostrar que solo tokens válidos, no revocados y con rol adecuado acceden a endpoints sensibles, con manejo correcto de expiración y refresh. |
| Hipótesis | Demostrar que solo tokens válidos, no revocados y con rol adecuado acceden a endpoints sensibles, con manejo correcto de expiración y refresh. Implementando RS256 con kid (rotación), roles en claims, blacklist por jti, y refresh separado, la tasa de accesos indebidos cae a 0% en pruebas y la validación añade < 5 ms p95.|
| Resultados esperados |100% de bloqueos correctos (401/403) en casos negativos. |
| |p95 de validación JWT < 5 ms; p99 < 8 ms. |
| |Rotación de claves sin indisponibilidad (gracia ≤ 60 s). |
| |Sin fuga de secretos (no se loguean claves ni tokens completos). |
| |Auditoría completa de intentos (éxito/fallo). |
| Recursos requeridos | Python + FastAPI, Uvicorn |
|  | PyJWT (o equivalente) RS256, bcrypt |
|  | Redis (para blacklist) o tabla SQL de respaldo |
|  | pytest + httpx (tests), Postman/Swagger (demo) |
|  | Docker (opcional para reproducibilidad) |
| Elementos de arquitectura involucrados | Autenticación (emisión de tokens), Autorización (RBAC por roles/scopes), Middleware de validación, Auditoría mínima. |
| Puntos de sensibilidad a probar |Validación criptográfica RS256 por kid, expiración con clock skew, revocación por jti, verificación de roles/scopes, latencia del middleware. |
| Esfuerzo estimado |24 horas. |

### Stack Tecnológico

| Caso                               | Descripción                                                                                     |
|------------------------------------|-------------------------------------------------------------------------------------------------|
| Backend                            | FastAPI 0.111.0 (Python asíncrono)                                                              |
| Autenticación                      |  JWT con python-jose[cryptography] 3.3.0                                                        |
| Hashing                            |  bcrypt 4.0.1 + passlib 1.7.4                                                                   |
| Base de Datos                      |   SQLite con SQLAlchemy 1.4.23                                                                  |
| Token firma inválida               | (clave equivocada) → 401.                                                                       |
| Validación                         |  Pydantic 2.8.2                                                                                 |
| Servidor                           |  Uvicorn 0.30.1                                                                                 |

### Tareas especificas

| Integrante | Tareas a realizar | Esfuerzo Estimado |
|------------|-------------------|-------------------|
| Margarita Forero | **Migrar a RS256**: Implementar algoritmo asimétrico con soporte para kid   | 1.5 horas |
| Margarita Forero | **Refresh Tokens**: Crear endpoint /auth/refresh con tokens de larga duración    | 1 hora |
| Margarita Forero | **Blacklist de Revocación**: Implementar jti en tokens y blacklist en Redis/SQL    | 1.5 horas |
| Margarita Forero | **Clock Skew**: Configurar tolerancia de ±60 segundos                  | 3 horas |
| Andersen Castañeda | **Métricas de Latencia**: Implementar medición de p95/p99 en validación                  | 1 horas |
| Andersen Castañeda | **Auditoría Detallada**: Logs estructurados de todos los intentos de acceso           | 1 hora |
| Andersen Castañeda | **Tests Automatizados**: pytest + httpx para validar todos los casos        | 1 hora |
| Andersen Castañeda | **Documentación**: Swagger/OpenAPI actualizado con nuevos endpoints        | 1 hora |

### Casos a probar

| Caso                               | Descripción                                                                                     |
|------------------------------------|-------------------------------------------------------------------------------------------------|
| Login OK                           | /auth/login → access_token (exp=15m), refresh_token.                                            |
| Acceso con rol                     | GET /users/{id} con role=admin → 200.                                                           |
| Rol insuficiente                   | role=user → 403.                                                                                |
| Token expirado                     |  401                                                                                            |
| Token firma inválida               | (clave equivocada) → 401.                                                                       |
| Token revocado (jti en blacklist)  |  401                                                                                            |
| Refresh OK                         |  /auth/refresh → nuevo access válido.                                                           |
| Refresh inválido/expirado          |  400/401.                                                                                       |
| Clock skew ±60 s                   |  tolerancia configurable.                                                                       |

