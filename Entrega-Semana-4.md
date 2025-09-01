# Modelos de arquitectura

## Vista funcional
![Diagrama Funcional](https://github.com/user-attachments/assets/3dfabde4-ae35-4130-8922-8f042ca82b75)

<br>

## Vista despliegue
![MediSupply - Despliegue](https://github.com/user-attachments/assets/9960d224-1558-48fc-b268-57374cb6cceb)

<br>

## Vista de información 
### Modelo de Datos 

#### Modelo de despliegue (nodos, réplicas, LB, broker, stores). Debe tener ER con índices (email único), particionamiento (por rango fecha o hash tenant), retención (GDPR/privacidad si aplica).

<br>

# Diseño detallado de Arquitectura
##  Componente de Inventario
### Vista Funcional
![MediSupply - Vista Funcional Inventario](https://github.com/user-attachments/assets/3d1d904b-e22a-4d64-96bc-4bd6eae58e8b)

### Vista de Secuencia
![MediSupply - Vista de Secuencia Inventario](https://github.com/user-attachments/assets/cd83b13c-5f13-4a49-8c75-a9e10a980096)

# Diseño del Experimento 1 de arquitectura
## Componente de Inventario: Disponibilidad bajo carga

| Título del experimento | Disponibilidad bajo carga |
|------------------------|---------------------------|
| Propósito del experimento | Evaluar cómo responde el sistema ante niveles crecientes de carga concurrente, identificando puntos de falla, degradación de servicio y límites de disponibilidad. El objetivo es validar que los componentes críticos mantienen su operatividad. |
| Resultados esperados | El sistema mantiene disponibilidad ≥ 99% bajo carga esperada y picos definidos |
|                      | Los tiempos de respuesta se mantienen dentro de los SLA establecidos |
|                      | Se identifican cuellos de botella en componentes específicos (si existen: ej. base de datos, colas) |
|                      | Se generan métricas para ajustar escalabilidad horizontal o vertical |
| Recursos requeridos  | Python + FastAPI |
|                      | Docker |
|                      | Redis |
|                      | PostgreSQL |
|                      | k6 |
| Elementos de arquitectura involucrados  | Disponibilidad del componente de Inventario |
| Puntos de sensibilidad a probar         | Sincronización de tablas de escritura y lectura |
|                                         | Tiempos de respuesta |
|                                         | Estabilidad del componente |
| Esfuerzo estimado                       | 24 horas |

<br>

| Hipótesis de diseño | Si usamos CQRS + Redis Streams podemos asegurar la disponibilidad del sistema de inventario bajo una carga de trabajo alta |
|-|-|
| Puntos de sensibilidad | Latencia en el procesamiento de eventos |
| | Gestión de consumidores |
| | Consistencia eventual |
| | Carga canal de escritura |
| | Mecanismos de Backpressure |
| Historia de arquitectura asociada | [HUA - Inventario: Alta disponibilidad del sistema](https://uniandes-team-2025.atlassian.net/jira/core/projects/MED/board?filter=type%20%3D%20%22Historia%22%20AND%20status%20%3D%20%22Historias%20Seleccionadas%22&groupBy=priority&selectedIssue=MED-66&text=HUA)|
| Nivel de incertidumbre | Alto, poca experiencia usando Redis, idempotencia y atomicidad |

<br>

| Patrones de Arquitectua asociados al experimento | Descripción |
|--------------------------------------------------|-------------|
| Colas de mensajes | Arquitectura basada en eventos, completamente desacoplada |
| Clean architecture | Mecanismo de separación clara de responsabilidades entre comandos y consultas |
| Idempotencia | Garantizar consistencia eventual y correcta sincronización de la base de datos |
| Atomicidad | Integridad en las transacciones, resiliente a fallos |

<br>

| Tácticas de Arquitectura asociadas al experimento | Descripción |
|---------------------------------------------------|-------------|
| Redis Streams | Mecanismo de propagación de eventos para mantener la consistencia eventual entre la tabla de escritura y la de lectura |
| CQRS | Separación clara entre comandos y consultas (y sus respectivas tablas) para evitar bloqueos en la base de datos |
| Deduplicación de eventos | Trackeo de eventos y su ejecución, con backpressure y reintentos |
| Unit of Work | Consistencia transaccional para mantener atomicidad, evitar inconsistencia enviando mensajes en transacciones fallidas y soportar rollback |

<br>

| Microservicio | Propósito y comportamiento esperado | Tecnología Asociada |
|---------------|-------------------------------------|---------------------|
| Inventario | Gestiona el estado del inventario en tiempo real. Expone comandos para actualizar stock y consultas para verificar disponibilidad. Debe ser consistente y resiliente | Python (FastAPI), CQRS, PostgreSQL, Redis Streams |
| Redis Streams | Canal de eventos para desacoplar escritura y procesamiento. Garantiza orden, persistencia temporal y entrega confiable a múltiples consumidores | Redis Streams |
| Consumer | Procesa eventos del stream de forma asíncrona. Aplica lógica de negocio, actualiza proyecciones, y garantiza idempotencia y atomicidad en operaciones | Python async, asyncio, redis, PostgreSQL, Unit of Work |

<br>

| Conector | Comportamiento deseado en el experimento | Tecnología Asociada |
|----------|------------------------------------------|----------------------|
| Commands | Ejecuta múltiples comandos, realiza operaciones transaccionales UPDATE, INSERT, y publica eventos derivados en Redis Streams, con capacidad de rollback | Python async, UnitOfWork, aioredis, PostgreSQL |
| Queries | Expone consultas desacopladas sobre proyecciones optimizadas para lectura y ordenadas por criterios de negocio | FastAPI, PostgreSQL (vistas indexadas), async fetch |
| Event Publisher | Serializa y publica eventos resultantes de las transacciones en Redis Streams, asegurando trazabilidad, orden y persistencia temporal | UUID, Pydantic, aioredis, Redis Streams |
| Projection Reader | Expone consultas desacopladas sobre proyecciones como inventory_search, optimizadas para lectura y ordenadas por criterios de negocio | PostgreSQL (vistas indexadas), async fetch |
| Event Consumer | Consume eventos desde Redis Streams usando XREADGROUP y XAUTOCLAIM, actualiza proyecciones, maneja idempotencia, y registra eventos procesados | Python async, aioredis, PostgreSQL, Redis Streams |
| Retry Manager | Detecta errores en procesamiento, aplica reintentos con TTL, y redirige eventos fallidos a un Dead Letter Queue (DLQ) para análisis posterior | Redis (incr, expire), DLQ stream, logging |
| Heartbeat Monitor | Publica latidos periódicos para monitoreo de salud del consumidor, útil para dashboards y alertas | Redis (set con expiración), logging |

<br>

| Tecnología asociada con el experimento | Justificación |
|-----------------------------------------|---------------|
| Python (async) | Permite construir flujos asíncronos eficientes para consumidores, emisores y APIs sin bloquear el event loop. Ideal para procesamiento paralelo |
| FastAPI | Es un framework ligero y rápido para construir APIs RESTful. Soporta tipado estático, documentación automática y excelente integración con async |
| Uvicorn | Es un ASGI ultrarrápido que ejecuta aplicaciones FastAPI. Compatible con async, ideal para entornos productivos y contenedores |
| Redis Streams | Backbone de eventos. Garantiza orden, persistencia temporal, entrega a múltiples consumidores y soporte para grupos de consumo y reclamos |
| aioredis | Cliente Redis asíncrono que permite interactuar con Streams, DLQ, heartbeats y reintentos sin bloquear el sistema |
| asyncpg | Driver PostgreSQL asíncrono de alto rendimiento. Ideal para operaciones concurrentes en consumidores y APIs |
| PostgreSQL | Base de datos relacional robusta. Soporta transacciones, proyecciones, deduplicación (ON CONFLICT), y trazabilidad de eventos |
| Patrón UnitOfWork | Encapsula transacciones para garantizar atomicidad entre operaciones relacionadas (UPDATE + INSERT + emit). Mejora claridad y testabilidad |
| Docker | Facilita el despliegue reproducible de microservicios, consumidores y Redis. Aísla entornos y simplifica CI/CD |
| Pydantic | Validación y serialización de datos estructurados. Asegura que los eventos publicados tengan formato consistente y seguro |
| Grafana k6 | Simula tráfico realista y ayuda a medir el comportamiento del sistema bajo diferentes condiciones de carga |

<br>

| Integrante | Tareas a realizar | Esfuerzo Estimado |
|------------|-------------------|-------------------|
| Andersen Castañeda | Crear las Tablas de la DB                      | 1.5 horas |
| Andersen Castañeda | Crear los Modelos                              | 1 hora |
| Andersen Castañeda | Crear el Diagrama de secuencia                 | 1.5 horas |
| Andersen Castañeda | Crear la API de los comandos                   | 3 horas |
| Andersen Castañeda | Crear la API de las consultas                  | 1 horas |
| Andersen Castañeda | Crear las acciones para los eventos            | 1 hora |
| Andersen Castañeda | Crear los eventos en las transacciones         | 1 hora |
| Andersen Castañeda | Notificar eventos con idempotencia             | 3 hora |
| Andersen Castañeda | Aplicar patrón Unit of Work para consistencia  | 2 horas |
| Andersen Castañeda | Crear el consumer                              | 1 hora |
| Andersen Castañeda | Soportar reintentos en el consumer             | 1 hora |
| Andersen Castañeda | Soportar TTL en el consumer                    | 2 hora |
| Andersen Castañeda | Soportar DLQ y ACK en el consumer              | 2 hora |
| Andersen Castañeda | Soportar heartbeat en el consumer              | 1 hora |
| Andersen Castañeda | Implementar pruebas de carga con grafana k6    | 2 horas |

## Código Fuente
[Enlace](https://github.com/AndersenCastanedaUniAndes/proyecto-1/tree/master/ExperimentoDisponibilidad)

## Primeros Resultados
### Pruebas de Lectura
![Pruebas de Lectura](https://github.com/user-attachments/assets/a27c14a8-c8ad-4d2f-b5e8-0485003f2cf5)

<br>

### Pruebas de Escritura y Lectura (Sincronización)
![Pruebas de Escritura y Lectura](https://github.com/user-attachments/assets/4cbe2bdc-c540-4fde-9927-a32d50638cd9)

## Análisis de Resultados
_Todavía en proceso, el primer avance de esta semana se basó en construir el servicio para poder probarlo y unas pequeñas pruebas iniciales._

<br>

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

### Casos a probar (automatizados)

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

### Métricas

- p95 de validación del middleware JWT
- % de rechazos correctos
- Tiempo de rotación de claves (si simulan).

### Exito

- 100% de casos pasan; p95 validación < 5 ms.
- No se loguean secretos; headers de seguridad presentes.

### Artefactos

- Middleware JWT (verifica firma con clave pública, kid).
- Revocación simple: set redis o tabla revoked_tokens(jti, expira_en).
- Tests (unitarios + integración) y colección Postman.
- ADR: “Algoritmo y rotación de claves”.

# Refinamiento estrategia de pruebas

## Horas desempeñadas o más componentes a probar etc. Tipos (unit, int, carga, seguridad), horas, riesgos

# Plan de trabajo y tablero

# Video