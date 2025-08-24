# Escenarios de Calidad y Priorización

## Seguridad

### Escenario 1: Emisión y Firma de JWT

| Atributo           | Descripción                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| Fuente             | Cliente (Hospital / Laboratorio)                                                                           |
| Estímulo           | Hacer login              |
| Artefacto          | Sistema                                                                                    |
| Ambiente          | Operación normal                                                       |
| Respuesta          | El sistema valida la autenticidad del usuario y genera un JWT              |
| Medida de la respuesta | Todos los tokens deben generarse en ≤1 segundo, estar firmados y expirar en un máximo de 15 minutos para reducir el riesgo de uso indebido.             |

#### Historias de Usuario asociadas

- [MED-54 - HUA - Autenticación básica segura](https://uniandes-team-2025.atlassian.net/browse/MED-54)
<br>
    - [MED-204 - HU - Seguridad: Validación de credenciales con hashing/salting](https://uniandes-team-2025.atlassian.net/browse/MED-204)
    - [MED-205 - HU - Seguridad: Manejo de errores y disponibilidad en login](https://uniandes-team-2025.atlassian.net/browse/MED-205)
    - [MED-206 - HU - Seguridad: Registro de intentos de login](https://uniandes-team-2025.atlassian.net/browse/MED-206)
    - [MED-208 - HU - Seguridad:  Bloqueo de cuenta tras múltiples intentos fallidos](https://uniandes-team-2025.atlassian.net/browse/MED-208)

<br>

[MED-56 - HUA - Registro seguro y validado](https://uniandes-team-2025.atlassian.net/browse/MED-56)

[MED-58 - HUA - Pruebas automatizadas de login y registro](https://uniandes-team-2025.atlassian.net/browse/MED-58)

[MED-64 - HUA - Seguridad y Autenticación](https://uniandes-team-2025.atlassian.net/browse/MED-64)

[MED-80 - HUA - Seguridad y privacidad en recomendaciones y video](https://uniandes-team-2025.atlassian.net/browse/MED-80)

[MED-90 - HUA - Seguridad y control de acceso en pedidos sensibles](https://uniandes-team-2025.atlassian.net/browse/MED-90)

### Escenario 2: Control de acceso al sistema basado en roles

| Atributo           | Descripción                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| Fuente             | Cliente (Hospital o Laboratorio)                                                                        |
| Estímulo           | Usuario intenta acceder a un recurso protegido.|
| Artefacto          | Sistema                                          |
| Ambiente           | Operación normal                                                      |
| Respuesta          |  El sistema valida el JWT recibido y aplica control de acceso basado en roles y permisos sobre el recurso solicitado. |
| Medida de la respuesta | Accesos validados con JWT: sin token → 401; sin permisos → 403; con permisos → 2xx. Todos los endpoints protegidos y accesos denegados auditados  |

#### Historias de Usuario asociadas

[HUA - Acceso administrativo con control de roles](https://uniandes-team-2025.atlassian.net/browse/MED-57)

<hr>
<br>

## Disponibilidad

### Escenario 1: Disponibilidad en tiempo real de productos en inventario

|       Atributo         | Descripción |
|------------------------|-------------|
| Fuente                 | Gerente de cuenta |
| Estímulo               | Consultar disponibilidad de productos en tiempo real |
| Artefacto              | Sistema |
| Ambiente               | En operación normal |
| Respuesta              | El sistema debe verificar en tiempo real la existencia de los productos y mostrar su disponibilidad |
| Medida de la respuesta | Debe funcionar El 99.95% de las veces |

#### Historias de Usuario asociadas
[HUA - Autenticidad de inventario en tiempo real](https://uniandes-team-2025.atlassian.net/browse/MED-65)

[HUA - Alta disponibilidad del sistema de inventario](https://uniandes-team-2025.atlassian.net/browse/MED-66)

[HUA - Creación confiable de pedidos](https://uniandes-team-2025.atlassian.net/browse/MED-84)

### Escenario 2: Consultar estado de un pedido durante eventos sanitarios

|       Escenario 2      | Versión 1 |
|------------------------|---|
| Fuente                 | Cliente (Hospital o Laboratorio) |
| Estímulo               | Consultar el estado de un pedido |
| Artefacto              | Sistema |
| Ambiente               | Durante evento sanitario |
| Respuesta              | El sistema debe verificar en tiempo real el estado del pedido y mostrar su estado |
| Medida de la respuesta | Debe funcionar El 99.95% de las veces |

#### Historias de Usuario asociadas
[HUA - Historial de pedidos trazable](https://uniandes-team-2025.atlassian.net/browse/MED-88)

[HUA - Tracking en tiempo real de envíos](https://uniandes-team-2025.atlassian.net/browse/MED-94)


[Escenarios de Integración](https://github.com/AndersenCastanedaUniAndes/proyecto-1/wiki/Escenarios:-Integración)

[Escenarios de Confidencialidad](https://github.com/AndersenCastanedaUniAndes/proyecto-1/wiki/Escenarios-de-Confidencialidad)

[Escenarios de Escalabilidad](https://github.com/AndersenCastanedaUniAndes/proyecto-1/wiki/Escenarios-de-Escalabilidad)

<hr>
<br>

## Escalabilidad

### Escenario 1: Manejo de Picos de Usuarios Concurrentes

| Atributo           | Descripción                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| Fuente             | Gerente de TI                                                                                   |
| Estímulo           | Incremento en el número de usuarios concurrentes durante una campaña sanitaria                  |
| Artefacto          | Sistema                                                                                         |
| Ambiente          | Durante una campaña de vacunación o emergencia sanitaria                                       |
| Respuesta          | El sistema debe manejar hasta 400 usuarios concurrentes por minuto sin degradar el rendimiento             |
| Medida de la respuesta | El sistema escala para procesar hasta 400 requests por minuto            |


#### Historias de Usuario asociadas
[HUA - Consultar inventario de un producto](https://uniandes-team-2025.atlassian.net/browse/MED-132)

### Escenario 2: Aumento en Volumen de Transacciones

| Atributo           | Descripción                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| Fuente             | Director de Operaciones                                                                         |
| Estímulo           | Incremento en el volumen de transacciones de pedidos                                           |
| Artefacto          | Sistema                                                                                         |
| Ambiente          | Durante eventos de alta demanda, como brotes epidémicos                                         |
| Respuesta          | El sistema debe procesar hasta 400 pedidos por minuto sin fallos                                |
| Medida de la respuesta | El sistema escala para procesar hasta 400 pedidos por minuto                                |


#### Historias de Usuario asociadas

[HUA - Registro proveedores](https://uniandes-team-2025.atlassian.net/browse/MED-60)

[HUA - Carga de Productos - Individual y Masiva](https://uniandes-team-2025.atlassian.net/browse/MED-61)

[HUA - Trazabilidad de datos de ventas históricas](https://uniandes-team-2025.atlassian.net/browse/MED-76)

<hr>
<br>

## Latencia

### Escenario 1: Respuesta en tiempo real de productos en inventario

|       Atributo         | Descripción |
|------------------------|-------------|
| Fuente                 | Gerente de cuenta |
| Estímulo               | Consultar el inventario de un producto en tiempo real |
| Artefacto              | Sistema |
| Ambiente               | En operación normal |
| Respuesta              | El sistema debe verificar en tiempo real la existencia del producto y mostrar su disponibilidad |
| Medida de la respuesta | Debe responder en ≤2 segundos |

#### Historias de Usuario asociadas

[HUA - Alta disponibilidad del sistema de inventario](https://uniandes-team-2025.atlassian.net/browse/MED-66)

### Escenario 2: Consultar el estado de un pedido

|       Escenario 2      | Versión 1 |
|------------------------|---|
| Fuente                 | Cliente (ospital o Laboratorio) |
| Estímulo               | Consultar el estado de un pedido |
| Artefacto              | Sistema |
| Ambiente               | Durante evento sanitario |
| Respuesta              | El sistema debe verificar en tiempo real el estado de un pedido |
| Medida de la respuesta | Debe responder en ≤1 segundos |

#### Historias de Usuario asociadas

[HUA - Historial de pedidos trazable](https://uniandes-team-2025.atlassian.net/browse/MED-88)

[HUA - Priorización inteligente de pedidos](https://uniandes-team-2025.atlassian.net/browse/MED-86)

[HUA - Acceso administrativo con control de roles](https://uniandes-team-2025.atlassian.net/browse/MED-84)

<hr>
<br>

## Historias de Usuario priorizadas
[Enlace a Jira](https://uniandes-team-2025.atlassian.net/jira/core/projects/MED/board?filter=type%20%3D%20%22Historia%22%20AND%20status%20%3D%20%22Historias%20Priorizadas%22&groupBy=status)

<hr>
<br>

## Estrategia de Pruebas
<span style='red'>Enlace a Documento</font>


<hr>
<br>

## Definición de frameworks y ambientes

### Framework para Pruebas
- Cypress
- Jest
- Pytest
- flutter_driver

### Framework para Web
- React
- React-i18next

### Framework para Móvil
- flutter
- flutter_i18n

### Ambiente Cloud
- GCP
- Kubernetes
- Docker
- PostgreSQL
- JMeter

### Desarrollo
- Python (backend)
- Typescript (web)
- Dart (móvil)
- Git
- Github Actions (CI/CD)

### Accesibilidad
- i18n

<hr>
<br>

## Tablero de trabajo
[Seguimiendo del proyecto](https://uniandes-team-2025.atlassian.net/jira/core/projects/MTG1/board?filter=&groupBy=status)

<hr>
<br>

## Vídeo con evidencias
<font color="red">Enlace a VoiceThread</font>
