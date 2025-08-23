## Seguridad

## Escenario 1: Emisión y Firma de JWT

| Atributo           | Descripción                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| Fuente             | Servicio de Autenticación                                                                            |
| Estímulo           | Usuario válido envía credenciales correctas para iniciar sesión              |
| Artefacto          | Servicio de Auth                                                                                    |
| Ambiente          | Operación normal                                                       |
| Respuesta          | Se emite un JWT firmado con algoritmo fuerte (p. ej. RS256/ES256) incluyendo sub, iat, exp, jti y claims mínimas; no se incluye información sensible en el payload                |
| Medida de la respuesta | Todos los tokens deben generarse en menos de 300 ms (** Por validar el valor que se debe colocar), estar firmados con claves seguras que se cambian cada 3 meses, y expirar en un máximo de 15 minutos para reducir el riesgo de uso indebido.             |

### Historias de Usuario asociadas
[HUA - Autenticación básica segura](https://uniandes-team-2025.atlassian.net/browse/MED-54)

[HUA - Registro seguro y validado](https://uniandes-team-2025.atlassian.net/browse/MED-56)

[HUA - Acceso administrativo con control de roles](https://uniandes-team-2025.atlassian.net/browse/MED-57)

[HUA - Pruebas automatizadas de login y registro](https://uniandes-team-2025.atlassian.net/browse/MED-58)

[HUA - Seguridad y Autenticación](https://uniandes-team-2025.atlassian.net/browse/MED-64)

[HUA - Seguridad y privacidad en recomendaciones y video](https://uniandes-team-2025.atlassian.net/browse/MED-80)

[HUA - Seguridad y control de acceso en pedidos sensibles](https://uniandes-team-2025.atlassian.net/browse/MED-90)

<br>
<br>

## Escenario 2: Recuperación/Reset de Contraseña Segura

| Atributo           | Descripción                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| Fuente             | Usuario final                                                                         |
| Estímulo           | Solicitud de restablecimiento de contraseña                                |
| Artefacto          | Servicio de Auth + Canal de verificación (email/SMS/App)                                                 |
| Ambiente           | Operación normal                                                      |
| Respuesta          | Generar token de un solo uso, corto (≤ 10 min), ligado a dispositivo/huella; requerir MFA si está habilitado; invalidar sesiones previas |
| Medida de la respuesta |100% de enlaces expiran y se invalidan tras uso; éxito de entrega ≥ 99%; cierre de sesiones previo al cambio|