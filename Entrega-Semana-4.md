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

### Complementar el dummy con seguridad. (Experimento 2) Experimentar el token y validarlo en JWT ver que tengas los roles

