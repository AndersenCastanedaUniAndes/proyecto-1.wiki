# Modelos de arquitectura

## Vista funcional 

### Modelo de Arquitectura 

#### (C4: Contexto + Contenedor + Componentes) - PNG/SVG, leyenda, puertos y protocolos, dependencias externas, supuestos; consistente con despliegue. Debe tener: Actores externos; límites; servicios (Auth, Users, Pedidos); protocolos (HTTP/TLS, JWT, DB); eventos si los hay. 

## Vista despliegue

### Modelo de despliegue

#### Modelo de Datos (ER lógico + decisiones de partición) ER con PK/FK/índices; tabla de “accesos calientes”; política de retenciónDebe tener:réplicas, LB, health checks, variables sensibles fuera de la imagen, puertos, observabilidad (Prometheus/ELK).


## Vista de información 

### Modelo de Datos 

#### Modelo de despliegue (nodos, réplicas, LB, broker, stores)Debe tener ER con índices (email único), particionamiento (por rango fecha o hash tenant), retención (GDPR/privacidad si aplica).

# Diseño detallado de arquitectura

##  Darle Zoom a los diagramas, conectores, respetar UML Validar que patrones vamos a incluir dependendiendo de las tácticas. Frontend (Maestro detalle) - Backend (Singleton, Facade, Dao)

# Diseño del experimento de arquitectura

## E1 Replicación (Escalabilidad) 

### como vamos a hacerlo, Andersen estaba validando replicación y se decidio lo de replicación.  (Experimento 1 - Escalabilidad)

## E2 Seguridad (JWT/roles/refresh/revocación)

### Objetivo

####  Demostrar que solo tokens válidos, no revocados y con rol adecuado acceden a endpoints sensibles, con manejo correcto de expiración y refresh.

### Hipótesis

#### Implementando RS256 con kid (rotación), roles en claims, blacklist por jti, y refresh separado, la tasa de accesos indebidos cae a 0% en pruebas y la validación añade < 5 ms p95.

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