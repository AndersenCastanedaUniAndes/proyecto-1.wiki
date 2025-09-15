# Entrega Semana 6

# Modelos de arquitectura

## Vista funcional
![Diagrama Funcional](https://github.com/user-attachments/assets/512fd8c8-f600-41ef-9471-403ef707bb40)

<br>

## Vista despliegue
![MediSupply - Despliegue](https://github.com/user-attachments/assets/9960d224-1558-48fc-b268-57374cb6cceb)

<br>

# Diseño detallado de Arquitectura
##  Componente de Inventario
### Vista Funcional
![MediSupply - Vista Funcional Inventario](https://github.com/user-attachments/assets/3d1d904b-e22a-4d64-96bc-4bd6eae58e8b)

### Vista de Secuencia
![MediSupply - Vista de Secuencia Inventario](https://github.com/user-attachments/assets/cd83b13c-5f13-4a49-8c75-a9e10a980096)

## Componente de Ventas
![Diagrama Funcional - Ventas](https://github.com/user-attachments/assets/c3f12c44-eaf7-4965-b5b6-c54f6f69edb3)

## Componente de Envíos
![Diagrama Funcional - Envíos](https://github.com/user-attachments/assets/73e9ce44-e554-438c-af42-16e2accfb383)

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

| Hipótesis de diseño | El sistema de inventario basado en CQRS + Redis Streams puede sostener un volumen ≥ 20 transacciones por segundo manteniendo una tasa de éxito del 99,9% y una latencia de proyección inferior a 2000 ms en el 99% de los casos. |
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
[Enlace](https://github.com/AndersenCastanedaUniAndes/proyecto-1/tree/ExperimentoDisponibilidad)

<hr>
<br>

## Hipótesis vs Resultados
Pruebas in situ (red interna)

### Pruebas de Escritura
![Pruebas de Escritura](https://github.com/user-attachments/assets/f003ef5c-fff0-4732-b09c-88e1c2abed66)

**Tasa de éxito**
- Total de iteraciones: 139,667
- Checks exitosos (status is 200): 139,667 (100%)
- Errores (http_req_failed): 0%
- Conclusión: Cumple con la tasa de éxito ≥ 99.9%

**Rendimiento y volumen**
- Iteraciones por segundo: ≥ 400/segundos
- Duración pico de carga: 5 minutos
- Virtual Users (VUs): 50 constantes
- Conclusión: Supera el umbral de 20 transacciones por segundo

<br>

### Pruebas de Escritura y Lectura (Latencia de proyección)
![Pruebas de Escritura y Lectura](https://github.com/user-attachments/assets/80e2df7d-c375-4ab9-8c89-91741c4d788a)

**Tasa de éxito**
- Total de iteraciones: 139,667
- Checks exitosos (status is 200): 139,667 (100%)
- Errores (http_req_failed): 0%
- Conclusión: Cumple con la tasa de éxito ≥ 99.9%

**Rendimiento y volumen** (Actualizar producto y verificar proyección con 1 solo consumer)
- Iteraciones por segundo: 15.37/s
- Virtual Users: 50 constantes
- Conclusión: No alcanza el umbral de 20 transacciones por segundo)

<br>

### Pruebas de Lectura
![Pruebas de Lectura](https://github.com/user-attachments/assets/a27c14a8-c8ad-4d2f-b5e8-0485003f2cf5)

**Tasa de éxito**
- Total de iteraciones: 143,712
- Checks exitosos (status is 200): 143,712 (100%)
- Errores (http_req_failed): 0.00%
- Conclusión: Supera el umbral de 20 transacciones por segundo

**Rendimiento y volumen**
- Iteraciones por segundo: ≥ 400/segundos
- Duración pico de carga: 5 minutos
- Virtual Users (VUs): 50 constantes
- Conclusión: Supera el umbral de 20 transacciones por segundo

<hr>
<br>

## Posibles Decisiones de Arquitectura
### Opción 1
- Usar la tabla de lectura para consultas que toleren ≤1s de latencia en la proyección
- Usar la tabla de escritura para consultas que necesiten consistencia al 100%. ej. Validar la disponibilidad de un producto al momento de confirmar el envío y pagar.

### Opción 2
Usar tabla única con UnitOfWork, sin cola de mensajes para evitar latencia de proyección
![Inventario UoW](https://github.com/user-attachments/assets/996e68e7-aa66-4130-ae10-ccf61b1b8032)

### Código Fuente
[Enlace](https://github.com/AndersenCastanedaUniAndes/proyecto-1/tree/ExperimentoDisponibilidadSinEventos)

## Pruebas de Escritura y Lectura con tabla única (Opción 2)

![Pruebas de Escritura y Lectura con tabla única](https://github.com/user-attachments/assets/20f334a2-3f32-43dd-a53e-12d9df610b3a)

**Tasa de éxito**
- Total de iteraciones: 137,723
- Checks exitosos (status is 200): 137,723 → 100%
- Errores (http_req_failed): 0.00%
- Conclusión: Cumple con la tasa de éxito ≥ 99.9%

**Rendimiento y volumen**
- Iteraciones por segundo: 458/s
- Virtual Users: 50 constantes
- Conclusión: Supera el umbral de 20 transacciones por segundo

<br>

## Conclusiones finales
Para la carga de trabajo esperada de 400r/m en picos durante eventos sanitarios durante 1 hora, el componente de inventario pasa la prueba de disponibilidad en ambas versiones y se valida la hipótesis:
- Event Driven + CQRS + UnitOfWork
- CQRS + Tabla única

<hr>
<br>


# Diseño del experimento 2 de arquitectura

# Modelos de arquitectura

## Vista funcional
![Diagrama Funcional](https://github.com/user-attachments/assets/7f193047-78ae-4d6e-b59e-342a466c2b0a)

## Vista de secuencia

![Diagrama Funcionalde secuencia](https://github.com/user-attachments/assets/e35173af-7b25-42d6-a208-20fbf425420b)

## Vista de infromación

![Diagrama datos](https://github.com/user-attachments/assets/a02319fd-2b5c-4557-890d-dc47bba0405c)


<br>
<hr>



## Seguridad de acceso (JWT + RBAC + Refresh + Revocación)

| Título del experimento | Validación operativa de la ruta de acceso stateless (JWT + RBAC + Revocación + Rotación de claves) bajo carga ligera y fallas de soporte |
|------------------------|---------------------------|
| Propósito del experimento | No validamos el estándar JWT. Validamos nuestra integración operativa (middleware, política de roles, revocación por jti, rotación de claves por kid, observabilidad) frente a atributos de calidad: disponibilidad, latencia y continuidad ante fallas (p. ej., Redis caído). |
|Fuera de alcance | No se valida la criptografía de JWT como estándar. |
|| No se evalúan amenazas L7 avanzadas (CSRF, SSRF, etc.). |
|| No se prueba escalado horizontal ni caos de red (se deja como trabajo futuro). |
| Recursos requeridos | Python + FastAPI, Uvicorn |
|  | PyJWT (o equivalente) RS256, bcrypt |
|  | Redis (para blacklist) o tabla SQL de respaldo |
|  | pytest + httpx (tests), Postman/Swagger (demo) |
|  | Docker (opcional para reproducibilidad) |
| Elementos de arquitectura involucrados | Autenticación (emisión de tokens), Autorización (RBAC por roles/scopes), Middleware de validación, Auditoría mínima. |
| Puntos de sensibilidad a probar |Impacto de la rotación de claves RS256 con kid en latencia y disponibilidad|
||Tolerancia del sistema a desincronización de relojes ±60s|
||Disponibilidad del mecanismo de revocación (Redis caído, fallback activo|
||Eficiencia de la aplicación de RBAC en middleware bajo carga|
||Latencia del middleware|
| Esfuerzo estimado | 24 horas. |

<br>
<hr>

### Hipótesis de diseño

| Hipótesis de diseño                               |        Descripción                                                               |
|------------------------------------|-------------------------------------------------------------------------------------------------|
|Continuidad ante rotación:| con tráfico sostenido, la rotación de claves no interrumpe el servicio; errores espurios ≤ 0.5% durante la ventana de rotación. |
| Resiliencia sin Redis | si Redis (blacklist) falla, el fallback SQLite evita accesos indebidos (=0) con tokens revocados.|
| Desempeño del middleware | la validación (JWT + RBAC + revocación) cumple p95 ≤ 0.05 s y p99 ≤ 0.10 s |
|Historia de arquitectura asociada | MED-220 — HU Seguridad: Acceso administrativo          |
| | MED-198 — HU Seguridad: Validación de token en operaciones sensibles          |
| | MED-197 — HU Seguridad: Emisión de token JWT          |
| Nivel de incertidumbre : Medio    |   **RBAC por claims (MED-220):** riesgo de omisiones al mapear path → permisos. Mitigación: “policy-as-data” JSON + tests contractuales rol × acción.      |
|                    |   **Revocación/refresh (MED-197/198):** concurrencia y replay al refrescar. Mitigación: uso único por jti y marca de consumo.                                                      |



<br>
<hr>

### Patrones de arquitectura

#### ASR (Seguridad): Solo accesos con tokens válidos, no revocados y con rol adecuado; 0 fugas de secretos.

| Patrones de arquitectura asociadas al experimento| Descripción                                                                       |
|------------------------------------|-------------------------------------------------------------------------------------------------|
|Chain of Responsibility (pipeline de middleware) | Middleware JWT + RBAC - pasos encadenados y desacoplados: Extracción → Decodificación/RS256(kid) → Revocación(jti) → Guard de rol/scope → Continuar. Cada eslabón falla temprano (401/403) sin tocar la lógica de negocio.          |
|Strategy (algoritmo de firma y validaciones) | Encapsula el algoritmo (RS256 hoy, ES256 mañana) y la política de claims (qué iss/aud/nbf/exp exigir)    |
|Builder (o Factory) de JWT | Construye el payload de forma segura y consistente (sub, role, exp, iat, iss, aud, jti) y firma con la clave apuntada por kid  |
|Policy/Guard (RBAC) | Evita if role == "admin" dispersos. Define políticas por ruta/acción (can(DeleteUser), can(ReadUser)). |
|Repository + Hashing (bcrypt) | Protege credenciales y desacopla acceso a datos; jamás persistes contraseñas en claro. |
|DTO / Schema Validation (Pydantic) | Reduce superficies de ataque y normaliza qué expones. |

<br>
<hr>

####  ASR (Rendimiento) p95 <8 ms en validación

| Patrones de arquitectura asociadas al experimento| Descripción                                                                       |
|------------------------------------|-------------------------------------------------------------------------------------------------|
|Stateless access path | Para endpoints protegidos NO consultas BD; validas solo criptografía + claims + RBAC sobre el access token. |
|Claves en memoria del proceso: | Cargas al arranque las públicas/privadas por kid (archivo/env). No hace falta Redis ni disco en cada request.  |

<br>
<hr>

#### Listado de componentes (Microservicio) involucrados en el experimento

|Microservicio|Propósito y comportamiento esperado | Tecnología asociada|
|------------------------------------|--------------------------------------------|------------------------------------|
|Experimento Seguridad (Auth Service)| Generar token del usuario | Python - jwt -RBAC |

<br>
<hr>



| Conector         | Comportamiento deseado en el experimento                | Tecnología Asociada      |
|------------------|--------------------------------------------------------|--------------------------|
| API REST         | Autenticación y autorización de usuarios mediante JWT   | FastAPI, python-jose     |
| Base de datos    | Almacenamiento seguro de credenciales y registros      | Postgresql       |
| Cliente HTTP     | Consumo de endpoints para pruebas y validación         | Postman, requests        |
| Contenedor       | Despliegue aislado y reproducible del servicio  |Docker|

| Tecnología asociada con el experimento (Desarrollo, infraestructura, almacenamiento) | Justificación |
|-------------------------------------------------------------------------------------|--------------|
| **Lenguajes de programación**   | Python                                            | Permite desarrollo rápido, gran soporte para APIs y seguridad, integración con FastAPI y SQLAlchemy. |
| **Plataforma de despliegue**    | Docker, Kubernetes                                | Facilita la contenerización, despliegue reproducible y escalabilidad del microservicio. |
| **Bases de datos**              | PostgreSQL                                            | Suficiente para persistencia  en el experimento. |
| **Herramientas de análisis**    | Postman, pytest                                   | Postman para pruebas de endpoints y JWT, pytest para pruebas unitarias y de integración. |
| **Librerías**                   | FastAPI, SQLAlchemy, python-jose, passlib, bcrypt | FastAPI para APIs, SQLAlchemy para ORM, python-jose para JWT, passlib/bcrypt para hashing seguro de contraseñas. |
| **Frameworks de desarrollo**    | FastAPI                                           | Framework moderno y eficiente para


### Tareas especificas

| Integrante | Tareas a realizar | Esfuerzo Estimado |
|------------|-------------------|-------------------|
| Margarita Forero | Implementar emisión de JWT RS256 con kid estático   | 2 horas |
| Margarita Forero | Crear endpoint de login con generación de access token    | 1 hora |
| Margarita Forero | Middleware de validación JWT con roles (admin, user)    | 2 horas |
| Margarita Forero | Endpoint sensible protegido (DELETE /users/{id} solo admin)                 | 1.5 horas |
| Margarita Forero | Endpoint protegido simple (GET /users/{id} cualquier autenticado)                 | 1 horas |
| Margarita Forero | Tests básicos: token válido, expirado, firma inválida, rol insuficiente           | 2 horas |
| Margarita Forero | Diagramas simples (C4 nivel contenedor + secuencia login/validación)       | 2 horas |
| Margarita Forero | Configurar Prometheus middleware en FastAPI para latencia JWT        | 2 horas |
| Margarita Forero | Dashboard básico en Grafana con p95/p99 de validación        | 1.5 horas |
| Publio | Redacción de informe breve (hipótesis → resultados → conclusiones)        | 2 horas |
| Publio | Crear tabla users con rol y hash bcrypt        | 1 hora |
| Publio | Docker Compose con app + Prometheus + Grafana        | 2.5 horas |
| Publio | Semilla de usuarios (admin y user)       | 1 hora |

<br>
<hr>

### Casos funcionales (Sanity check)
(Se usan solo para validar el correcto funcionamiento básico de JWT + RBAC, no forman parte del experimento arquitectónico)

| Caso                               | Descripción                                                                                     |
|------------------------------------|-------------------------------------------------------------------------------------------------|
| Login OK                           | /auth/login → access_token (exp=15m), refresh_token.                                            |
| Acceso con rol                     | GET /users/{id} con role=admin → 200.                                                           |
| Rol insuficiente                   | role=user → 403.                                                                                |
| Token expirado                     |  401                                                                                            |
| Token firma inválida               | (clave equivocada) → 401.                                                                       |
| Token revocado (jti en blacklist)  |  401                                                                                            |
| Refresh OK                         |  /auth/refresh → nuevo acceso válido.                                                           |
| Refresh inválido/expirado          |  400/401.                                                                                       |
| Clock skew ±60 s                   |  tolerancia configurable.                                                                       |


### Casos de experimento arquitectónico
(Estos son los que evalúan atributos de calidad bajo condiciones adversas)

| Caso                               | Descripción                                 | Métrica clave                                     |
|------------------------------------|---------------------------------------------|---------------------------------------------------|
| Carga concurrente                  | 200–500 req/s sobre /users/{id}             |Latencia p95/p99, % errores                        |
| Rotación de clave RS256            | Cambio de kid en JWKS con tráfico en curso  |% errores espurios, continuidad                    |
| Redis caído                        | Inaccesibilidad de blacklist jti            |Accesos indebidos (=0), tiempo de recuperación     |
| Desfase de reloj                   | Cliente con ±60 s de diferencia             |% falsos 401                                       |
| JWKS no disponible                 | Endpoint de claves inaccesible temporalmente|Continuidad con claves cacheadas                                      |

###  Ejecución del experimento:

####  Contenedores:

![Contenedores](https://github.com/user-attachments/assets/fa40b243-5d31-4f4a-8955-82b24e381794)

####  Salud del microservicio:

![Postman](https://github.com/user-attachments/assets/e7d71934-e475-40f5-afc8-69bc30e86c79)

####  Metricas redis:

![Postman](https://github.com/user-attachments/assets/ecc2e869-7bd1-44e2-9327-ce3c35e38f6a)

####  Crear usuarios y logins (Admin y user):

##### Usuario Amdin

![Crear admin](https://github.com/user-attachments/assets/ed89e020-239a-4bd1-8a87-561957a93e26)

![Login admin](https://github.com/user-attachments/assets/952f035d-06d8-4b34-9d83-31607a978d0b)

##### Usuario Regular

![Crear usuario regular](https://github.com/user-attachments/assets/f46fd6bc-d26b-48ac-9041-3ddc8e9580a1)

![Login usuario regular](https://github.com/user-attachments/assets/eb5bcab9-c985-4a39-b372-e97539950045)

####  Prueba RBAC (fail-closed)

##### Admin lee su usuario

![Admin lee su usuario](https://github.com/user-attachments/assets/b8935f51-30b2-4974-a54c-25e6a455b88f)

##### User regular intenta borrar

![User intenta borrar](https://github.com/user-attachments/assets/d2f8d133-5e62-44e7-aa65-a4645877365a)

##### Admin borra

![Admin borra](https://github.com/user-attachments/assets/6a38ab00-03b7-4b5d-8422-fbb347558312)


#### Revocación de token (lista negra)

#### Access token vigente (admin o user) comprueba que funciona: GET /users/{id}

![Access token vigente](https://github.com/user-attachments/assets/5b5c593c-06bb-4f66-892e-0d1bd7866ffd)

#### Revoca el refresh token correspondiente

![Revocar token Admin](https://github.com/user-attachments/assets/35cca04c-f04c-4b9f-8f76-30b3de230c2d)

![Revocar token User](https://github.com/user-attachments/assets/66f2dd79-69ef-4a81-b37f-2d725fc429c5)

![Obtener usuario con token revocado](https://github.com/user-attachments/assets/f4b7ec53-5f91-4b18-8721-1161850251e3)


![Logs del contenedor](https://github.com/user-attachments/assets/6970890b-838f-4f35-80f1-0fc795aba80d)

![Token revocado](https://github.com/user-attachments/assets/7a8da1e5-155d-4422-b65c-a191c12286f1)

####  Conclusión parcial del experimento:

| Caso                               | Descripción                                                                                     |
|------------------------------------|-------------------------------------------------------------------------------------------------|
| RBAC fail-closed                   | Las rutas protegidas exigen Bearer; con rol insuficiente devuelven 403, con rol correcto 200. No hay “bypass” por ruta.                                |
| Revocación efectiva por jti        | El flujo POST /auth/revoke (con Authorization: Bearer <access> y body { "token": "<token_a_revocar>" }) invalida el token y los usos posteriores responden 401. |
| Observabilidad útil y segura.        | /metrics expone latencias y errores del middleware sin PII/secretos. Prometheus y Grafana levantan y consumen métricas.                                                                                |
| Despliegue reproducible        | docker compose levanta app + Postgres + Redis + Prometheus + Grafana + Nginx. El acceso vía http://localhost:<puerto> es correcto porque los puertos de los contenedores están mapeados al host.                                                                           |


####  Qué falta para cerrar la hipótesis completa:

| Caso                               | Descripción                                                                                     |
|------------------------------------|-------------------------------------------------------------------------------------------------|
| Resiliencia con Redis caído (fallback SQLite)                   | validar 0 accesos indebidos y revocación operativa sin Redis.                                |
| Revocación efectiva por jti        | El flujo POST /auth/revoke (con Authorization: Bearer <access> y body { "token": "<token_a_revocar>" }) invalida el token y los usos posteriores responden 401. |
| Rotación de claves bajo tráfico        | continuidad de servicio y errores espurios ≤ 0.5%.                                                                                |
| Rendimiento        | Medir p95 < 8 ms / p99 < 12 ms en 200–500 rps.                                                                           |
| Clock skew ±60 s| sin falsos 401 dentro de la tolerancia.                                                                        |


<br>
<br>

# Refinamiento estrategia de pruebas
## Aplicación Bajo Pruebas

- Nombre Aplicación: **MedySupply**
- Versión: 1.0 
- Entorno Web y móvil : (React, Flutter, Python, PostgreSQL).


### Descripción
La Plataforma MediSupply, disponible en versión web y móvil, está diseñada para soportar de manera integral los procesos de compras, inventarios, logística, ventas y gestión de clientes dentro de un entorno de alta disponibilidad (7x24x365), con tiempos de respuesta ágiles (≤ 2 segundos en operaciones críticas), altos estándares de seguridad y la capacidad de evolucionar tecnológicamente conforme a las necesidades del negocio.  

Actualmente, MediSupply enfrenta retos importantes en la administración de su cadena de suministro médico, tales como la falta de integración entre inventarios y la demanda proyectada, pérdidas recurrentes por vencimiento de productos y la desconexión entre las áreas de ventas, compras y logística. Estas limitaciones impactan directamente en la eficiencia operativa, incrementan los costos y ponen en riesgo el cumplimiento de los objetivos estratégicos de la compañía.


### Funcionalidades Core
- Compras:
    - Registro de proveedores y productos.
    - Optimización de compras mediante algoritmos.
    - Gestión de certificaciones sanitarias y condiciones tributarias.

- Inventarios:
    - Consulta en tiempo real de inventario.
    - Gestión de lotes y fechas de vencimiento.
    - Alertas automáticas para productos próximos a vencer.

- Logística:
    - Generación de rutas óptimas para entregas.
    - Seguimiento en tiempo real de envíos.
    - Validación de cadena de frío.

- Ventas:
    - Creación y seguimiento de pedidos.
    - Recomendaciones de productos basadas en datos históricos.
    - Gestión de clientes institucionales.

- Gestión de Clientes: 
    - Registro y autenticación de clientes.
    - Historial de pedidos y preferencias.
    - Notificaciones y alertas personalizadas.

<hr>
<br>

## Diagramas

### Diagrama de Contexto
![MediSupply - Diagrama de contexto](https://github.com/user-attachments/assets/3125d5da-e486-4816-bb59-e23d9b6ebf87)

### Diagrama de Arquitectura
![Diagrama de Arquitectura](https://github.com/user-attachments/assets/8d4f315c-54ae-4769-a4ca-7bd7fd134762)

### Modelo de Datos
![Modelo Datos](https://github.com/user-attachments/assets/6c5c1ee8-ae62-44cc-b14a-a079e4874a4b)

<hr>
<br>

## Contexto de la estrategia de pruebas

### Objetivos
| ID | Objetivo |
|----|----------|
| OB1 | Validar que el sistema maneje 400 usuarios concurrentes sin degradar el rendimiento (tiempo de respuesta ≤ 2 segundos en el 99% de las transacciones). |
| OB2 | Asegurar que el sistema procese 400 pedidos por minuto durante picos de demanda sin fallos. |
| OB3 | Verificar que las alertas de cadena de frío se generen y envíen en menos de 2 segundos. |
| OB4 | Garantizar que el sistema cumpla con los estándares de seguridad, incluyendo autenticación multifactor y cifrado de datos sensibles. |
| OB5 | Validar la integración con sistemas externos (pagos, geolocalización, IoT) sin errores. |
| OB6 | Asegurar que el sistema mantenga una disponibilidad de ≥99,95% durante el periodo de pruebas. |
| OB7 | Confirmar que las rutas logísticas se generen en menos de 3 segundos para 200 vehículos concurrentes. |
| OB8 | Verificar que el sistema permita la creación masiva de productos (10,000 productos/hora) sin errores. |
| OB9 | Validar que el 100% de los endpoints/pantallas administrativas exijan permisos explícitos y que accesos sin permiso reciban 403 en el 100% de los casos, medido en la suite de pruebas de aceptación. |
| OB10 | Validar que el 100% de los logs de auditoría sean inmutables y solo accesibles por usuarios con privilegios autorizados. |


### Duración de la iteración de pruebas:
- Fecha de inicio:  1/Octubre/2025 
- Fecha de fin:  30/Noviembre/2025 
- Horas planeadas: 90 horas (4 semanas, 12 horas/semana)


### Presupuesto de pruebas
| Concepto | Costo Total USD |
|----------|-----------------|
| Recursos Humanos | 18000 |
| Herramientas y Licencias | 2700 |
| Servicios Externos | 3000 |
| Total | 23700 |


### Recursos Humanos
| Rol | Cantidad | Experiencia Relevante | Tiempo Disponible (horas/semana) |
|-----|----------|-----------------------|----------------------------------|
| Líder de Pruebas | 1 | 1 año en pruebas de software, experiencia en pruebas de rendimiento y seguridad. | 80 |
| Analista de Pruebas Funcionales | 2 | 1 año en pruebas funcionales, experiencia en herramientas como Selenium y JIRA. | 80 |
| Analista de Pruebas de Rendimiento | 1 | 1 año en pruebas de rendimiento, experiencia con grafana k6 y LoadRunner. | 80 |
| Analista de Seguridad | 1 | 1 año en pruebas de seguridad, experiencia en OWASP ZAP y Burp Suite. | 80 |


### Recursos Computacionales
- Equipos de Desarrollo y Pruebas
    - Computadoras para Desarrollo y Pruebas:
        - Especificaciones:
            - Procesador: Intel Core i5 / AMD Ryzen 7 o superior.
            - Memoria RAM: 16 GB mínimo (32 GB recomendado para pruebas de rendimiento).
            - Almacenamiento: 512 GB SSD o superior.
            - Sistema Operativo: Windows 10 / macOS / Linux (Ubuntu 20.04 o superior).
        - Cantidad: 4 equipos (2 para desarrollo backend, 2 para desarrollo móvil, 2 para pruebas automatizadas).
    - Dispositivos Móviles para Pruebas: 
        - Modelos: Dispositivos Android (Samsung Galaxy S22, Google Pixel 6) e iOS (iPhone 13, iPad Air). 
        - Cantidad: 4 dispositivos (2 Android, 2 iOS).

<hr>
<br>

## Herramientas de Pruebas
- Frameworks para Pruebas:
    - Cypress: Para pruebas end-to-end en aplicaciones web.
    - Jest: Para pruebas unitarias y de integración en JavaScript (React).
    - Pytest: Para pruebas unitarias y de integración en Python (backend).
    - Flutter driver: Para pruebas de integración en aplicaciones móviles desarrolladas con Flutter.
- Herramientas de Rendimiento:
    - Grafana K6: Para pruebas de carga y estrés en APIs y servicios backend.
- Herramientas de Accesibilidad:
    - i18n: Para pruebas de internacionalización y accesibilidad en aplicaciones web y móviles.

<hr>
<br>

## Entorno de Desarrollo
- Lenguajes de Programación:
    - Python: Para el desarrollo del backend.
    - Dart: Para el desarrollo de aplicaciones móviles con Flutter.
    - Typescript: Para el desarrollo de aplicaciones front-end con React
- Control de Versiones:
    - Git: Para el control de versiones del código fuente.
    - GitHub Actions: Para la integración y despliegue continuo (CI/CD).

<hr>
<br>

## Infraestructura en la Nube
- Google Cloud Platform (GCP):  
    Kubernetes: Para la orquestación de contenedores en entornos de producción y pruebas. 
    Docker: Para la creación y gestión de contenedores de aplicaciones. 
    PostgreSQL: Base de datos relacional para almacenar la información del sistema. 

<hr>
<br>

## Frameworks de Desarrollo 
- Web:
    - React: Framework para el desarrollo de la interfaz de usuario web.
    - React-i18next: Para la internacionalización de la aplicación web.
- Móvil:
    - Flutter: Framework para el desarrollo de aplicaciones móviles multiplataforma.
    - flutter_i18n: Para la internacionalización de la aplicación móvil.

<hr>
<br>

## Recursos Adicionales 
- Herramientas de Colaboración: 
    - Slack / Microsoft Teams: Para la comunicación del equipo. 
    - Jira : Para la gestión de tareas y seguimiento de proyectos.  

<hr>
<br>

## TNT (Técnicas, Niveles y Tipos) de pruebas:
| Nivel | Tipo | Técnica | Objetivo (ID) |
|-------|------|---------|---------------|
| Pruebas Unitarias | Funcionales | Pruebas automatizadas con pytest | OB1, OB2 |
| Pruebas de Integración | Funcionales | Pruebas de APIs con Postman | OB5 |
| Pruebas de Sistema | Rendimiento | Pruebas de carga con Grafana K6 | OB1, OB2 |
| Pruebas de Sistema | Seguridad | Pruebas de penetración con OWASP ZAP | OB4, OB9 |
| Pruebas de Sistema | Usabilidad | Pruebas con usuarios reales | OB6 |
| Pruebas de Aceptación | Funcionales | Pruebas manuales con clientes | OB3, OB7 |
| Pruebas de Regresión | Funcionales | Automatizadas con Cypress | OB8 |
| Pruebas de Sistema | Seguridad / Auditoría | Validación de logs con scripts automáticos + revisión manual | OB10 |


<hr>
<br>

## Distribución de Esfuerzo 
| Actividad | Responsable | Fecha Inicio | Fecha Fin | Esfuerzo (horas) |
|-----------|-------------|--------------|-----------|------------------|
| Diseño de casos de prueba | Líder de Pruebas | 01/10/2025 | 10/10/2025 | 20 |
| Ejecución de pruebas unitarias | Analista Funcional 1 | 11/10/2025 | 20/10/2025 | 30 |
| Pruebas de integración | Analista Funcional 2 | 21/10/2025 | 30/10/2025 | 25 |
| Pruebas de rendimiento | Analista de Rendimiento | 02/11/2025 | 11/11/2025 | 40 |
| Pruebas de seguridad | Analista de Seguridad | 12/11/2025 | 20/11/2025 | 30 |
| Pruebas de usabilidad 
| Líder de Pruebas | 21/11/2025 | 25/11/2025 | 20 |
| Pruebas de aceptación con clientes | Analista Funcional 1 | 26/11/2025 | 30/11/2025 | 25 |

<br>

Las pruebas unitarias se ejecutan de manera cíclica durante los 3 sprints del proyecto. Aunque se asigna un bloque específico de tiempo en el cronograma para su ejecución inicial, estas pruebas se repiten e iteran en cada sprint durante el desarrollo de las historias de usuario para asegurar la calidad continua del código y validar que las nuevas funcionalidades implementadas se despliegan correctamente.

<hr>
<br>

# Historias de Usuario Detalladas
[Enlace al Backlog en Jira](https://uniandes-team-2025.atlassian.net/jira/core/projects/MED/board?filter=type%20%3D%20%22Historia%22%20AND%20status%20%3D%20%22Historias%20Seleccionadas%22&groupBy=priority)

<hr>
<br>

# Avance prototipo versión Movil

[Prototipo Movil](https://www.figma.com/proto/2114YnvlbQu5V9DModYqlC/Mockup-Mobile?t=XwS8ip7Mo9tjkbeQ-1)

# Avance prototipo versión web  

[Prototipo Web](https://www.figma.com/make/NgcXkFFVN2eZMDDUZ1Qsrl/MediSupply?node-id=0-1&p=f&t=AitGYbhpS5voZeHo-0&fullscreen=1)

# Mapa de navegación:

El flujo de navegación parte desde el **Login → Dashboard** y se organiza según las secciones del menú:

- **Login**
  - **Dashboard**
    - **Envíos**
      - Generar rutas de entrega
    - **Inventario**
      - Consultar y localizar productos en bodegas
    - **Proveedores**
      - Registrar proveedor
      - Cargar productos del proveedor
        - Carga Individual
        - Carga Masiva
    - **Vendedores**
      - Registrar vendedor
      - Crear planes de venta
      - Consultar reportes de vendedor


<img width="1889" height="328" alt="Mapa_Navegacion" src="https://github.com/user-attachments/assets/335c41f3-5374-470f-8c87-bd444df325b7" />

<br>

Design System Aplicacion Web [Design System](https://github.com/AndersenCastanedaUniAndes/proyecto-1/wiki/Design-System-Web)

# Tablero de trabajo
[Seguimiendo del proyecto](https://uniandes-team-2025.atlassian.net/jira/core/projects/MTG1/board?filter=&groupBy=status)

<hr>
<br>

# Vídeo con evidencias
[Enlace a VoiceThread](https://voicethread.com/myvoice/thread/31605971)
