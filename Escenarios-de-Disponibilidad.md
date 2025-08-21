|       Escenario 1      | Versión 1 |
|------------------------|---|
| Fuente                 | Gerente de cuenta |
| Estímulo               | Consultar disponibilidad de productos en tiempo real |
| Artefacto              | Sistema |
| Ambiente               | En operación normal |
| Respuesta              | El sistema debe verificar en tiempo real la existencia de los productos y mostrar su disponibilidad |
| Medida de la respuesta | Debe funcionar El 99.95% de las veces |

|       Escenario 2      | Versión 1 |
|------------------------|---|
| Fuente                 | Cliente (Hospital o Laboratorio) |
| Estímulo               | Consultar el estado de un pedido |
| Artefacto              | Sistema |
| Ambiente               | Durante evento sanitario |
| Respuesta              | El sistema debe verificar en tiempo real el estado del pedido |
| Medida de la respuesta | Debe funcionar El 99.95% de las veces |


## Escalabilidad

### Escenario 1: Manejo de Picos de Usuarios Concurrentes

| Atributo           | Descripción                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| Fuente             | Gerente de TI                                                                                   |
| Estímulo           | Incremento en el número de usuarios concurrentes durante una campaña sanitaria                  |
| Artefacto          | Sistema                                                                                         |
| Ambiente          | Durante una campaña de vacunación o emergencia sanitaria                                       |
| Respuesta          | El sistema debe manejar hasta 400 usuarios concurrentes sin degradar el rendimiento             |
| Medida de la respuesta | El tiempo de respuesta no debe exceder los 2 segundos en el 95% de las transacciones            |

### Escenario 2: Aumento en Volumen de Transacciones

| Atributo           | Descripción                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| Fuente             | Director de Operaciones                                                                         |
| Estímulo           | Incremento en el volumen de transacciones de pedidos                                           |
| Artefacto          | Sistema                                                                                         |
| Ambiente          | Durante eventos de alta demanda, como brotes epidémicos                                         |
| Respuesta          | El sistema debe procesar hasta 400 pedidos por minuto sin fallos                                |
| Medida de la respuesta | El sistema debe mantener una disponibilidad del 99.9%                                          |

## Confidencialidad

### Escenario 1: Acceso a Información Sensible de Clientes

| Atributo           | Descripción                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| Fuente             | Gerente de Seguridad                                                                            |
| Estímulo           | Intento de acceso no autorizado a información sensible de clientes institucionales              |
| Artefacto          | Sistema                                                                                         |
| Ambiente          | Durante operaciones normales del sistema                                                       |
| Respuesta          | El sistema debe denegar el acceso y registrar el intento de acceso no autorizado                |
| Medida de la respuesta | El 100% de los intentos de acceso no autorizados deben ser bloqueados y registrados             |

### Escenario 2: Protección de Datos de Productos Controlados

| Atributo           | Descripción                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| Fuente             | Oficial de Cumplimiento                                                                         |
| Estímulo           | Intento de acceso no autorizado a datos de productos controlados                                |
| Artefacto          | Base de datos y módulo de gestión de inventario                                                 |
| Ambiente          | Durante operaciones normales del sistema                                                       |
| Respuesta          | El sistema debe cifrar los datos de productos controlados y permitir acceso solo a usuarios autorizados |
| Medida de la respuesta | El 100% de los datos de productos controlados deben estar cifrados y solo accesibles por usuarios autorizados |
