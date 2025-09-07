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
[Enlace](https://github.com/AndersenCastanedaUniAndes/proyecto-1/tree/master/ExperimentoDisponibilidad)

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
Para la carga de trabajo esperada de 400r/m en picos durante eventos sanitarios durante 1 hora, el componente de inventario pasa la prueba de disponibilidad en ambas versiones:
- Event Driven + CQRS + UnitOfWork
- CQRS + Tabla única