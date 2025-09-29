# Entrega Semana 7

## Versión final del prototipo

### Versión web que incluye navegación a la funcionalidad definida 
- [Figma Versión Web](https://www.figma.com/make/NgcXkFFVN2eZMDDUZ1Qsrl/MediSupply--Web-?node-id=0-1&p=f&t=gPlClahbz2WtVhDR-0&fullscreen=1)

### Versión móvil que incluye navegación sobre la funcionalidad definida 
- [Figma Versión Mobil](https://www.figma.com/make/r2WNbHQ5oZVt5sUhx6bUcL/MediSupply--Movil-?node-id=0-1&p=f&fullscreen=1)

## Resultados finales de experimentación

# Ejecución del Experimento 1 de arquitectura
## Componente de Inventario: Disponibilidad bajo carga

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
- Se mantiene el diseño inicial.

<hr>
<br>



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

| Hipótesis de diseño                               |        Descripción                                                               | Criterio de aceptación|
|------------------------------------|-------------------------------------------------------------------------------------------------|-------------------------------------------------|
|Continuidad ante rotación:| Con tráfico sostenido, la rotación de claves no interrumpe el servicio. Los tokens emitidos antes de la rotación siguen siendo válidos. | Disponibilidad ≥ 99.5 % durante la ventana de rotación y errores espurios ≤ 0.5 %.|
| Resiliencia sin Redis | Si Redis (blacklist) falla, el sistema deniega o aplica fallback SQLite sin accesos indebidos.|Accesos indebidos = 0 con tokens revocados; redis_connection_status = 0 reflejado en métricas. |
| Desempeño del middleware | La validación (JWT + RBAC + revocación) mantiene latencia aceptable en dev con carga ligera. | p95 ≤ 1.0 s, p99 ≤ 2.0 s (medido con Runner de Postman y /metrics).|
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

# 📑 Resultados – Experimento Seguridad JWT + RBAC
## 🎯 Objetivo
### Validar la resiliencia y disponibilidad de un microservicio de seguridad con JWT RS256 + RBAC + Revocación + Rotación de Claves, bajo condiciones adversas como:

- Fallo de Redis
- Rotación de claves
- Revocación de tokens
- Validación de permisos por rol (RBAC)

## 📊 Resultados Recolectados</h2>
### Tabla de evidencias

Prueba | Disponibilidad | Tiempo Prom. | Estado | Evidencia
-- | -- | -- | -- | --
Rotación de Claves | 100% (4/4) | 0.3s | ✅ Exitosa | Tokens antiguos válidos tras rotación
Caída de Redis | 100% (4/4) | - | ✅ Exitosa | Métrica redis_connection_status=0 + fallback SQLite
Revocación de Tokens | 100% (2/2) | 0.2s | ✅ Exitosa | Token revocado → 401 Unauthorized
RBAC (Fail-closed) | 100% (6/6) | - | ✅ Exitosa | DELETE con rol user → 403 Forbidden ; rol admin → 200 OK

</div></div>
<hr data-start="1299" data-end="1302">
<h2 data-start="1304" data-end="1320">🔎 Evidencias</h2>
<h3 data-start="1322" data-end="1358">1. RBAC – Diferencia entre roles</h3>
<ul data-start="1359" data-end="1458">
<li data-start="1359" data-end="1399">
<p data-start="1361" data-end="1399">Usuario <strong data-start="1369" data-end="1378">admin</strong> eliminó → <code data-start="1389" data-end="1397">200 OK</code></p>
</li>
<li data-start="1400" data-end="1458">
<p data-start="1402" data-end="1458">Usuario <strong data-start="1410" data-end="1421">regular</strong> intentó eliminar → <code data-start="1441" data-end="1456">403 Forbidden</code></p>
</li>
</ul>
<p data-start="1460" data-end="1486">📷 <em data-start="1463" data-end="1484">Evidencia (Postman)</em></p>
<pre class="overflow-visible!" data-start="1487" data-end="1558"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span>
  </span><span><span class="hljs-attr">"detail"</span></span><span><span class="hljs-punctuation">:</span></span><span> </span><span><span class="hljs-string">"No tiene permisos para eliminar usuarios."</span></span><span>
</span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1560" data-end="1563">
<h3 data-start="1565" data-end="1590">2. Rotación de Claves</h3>
<ul data-start="1591" data-end="1720">
<li data-start="1591" data-end="1680">
<p data-start="1593" data-end="1680">Después de cambiar el <strong data-start="1615" data-end="1622">kid</strong>, los tokens emitidos previamente siguieron funcionando.</p>
</li>
<li data-start="1681" data-end="1720">
<p data-start="1683" data-end="1720">No se registraron errores espurios.</p>
</li>
</ul>
<p data-start="1722" data-end="1761">📷 <em data-start="1725" data-end="1759">Evidencia en métricas Prometheus</em></p>
<pre class="overflow-visible!" data-start="1762" data-end="1874"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span># HELP jwt_validation_success_total
jwt_validation_success_total{route_path="/users/{user_id}"} 12.0
</span></span></code></div></div></pre>
<hr data-start="1876" data-end="1879">
<h3 data-start="1881" data-end="1902">3. Caída de Redis</h3>
<ul data-start="1903" data-end="2031">
<li data-start="1903" data-end="1957">
<p data-start="1905" data-end="1957">Redis se desconectó → <code data-start="1927" data-end="1954">redis_connection_status=0</code>.</p>
</li>
<li data-start="1958" data-end="2031">
<p data-start="1960" data-end="2031">El sistema aplicó <strong data-start="1978" data-end="1999">fallback a SQLite</strong> y se mantuvo 100% disponible.</p>
</li>
</ul>
<p data-start="2033" data-end="2072">📷 <em data-start="2036" data-end="2070">Evidencia en métricas Prometheus</em></p>
<pre class="overflow-visible!" data-start="2073" data-end="2143"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span># HELP redis_connection_status
redis_connection_status 0.0
</span></span></code></div></div></pre>
<hr data-start="2145" data-end="2148">
<h3 data-start="2150" data-end="2177">4. Revocación de Tokens</h3>
<ul data-start="2178" data-end="2273">
<li data-start="2178" data-end="2214">
<p data-start="2180" data-end="2214">Token válido accedió → <code data-start="2203" data-end="2211">200 OK</code>.</p>
</li>
<li data-start="2215" data-end="2273">
<p data-start="2217" data-end="2273">Token revocado → acceso denegado (<code data-start="2251" data-end="2269">401 Unauthorized</code>).</p>
</li>
</ul>
<p data-start="2275" data-end="2314">📷 <em data-start="2278" data-end="2312">Evidencia en métricas Prometheus</em></p>
<pre class="overflow-visible!" data-start="2315" data-end="2451"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-text"><span><span># HELP jwt_validation_failures_total
jwt_validation_failures_total{reason="token_revoked",route_path="/users/{user_id}"} 1.0
</span></span></code></div></div></pre>
<hr data-start="2453" data-end="2456">
<h2 data-start="2458" data-end="2476">📌 Conclusiones</h2>
<ol data-start="2478" data-end="2940">
<li data-start="2478" data-end="2600">
<p data-start="2481" data-end="2600"><strong data-start="2481" data-end="2503">Rotación de Claves</strong><br data-start="2503" data-end="2506">
La disponibilidad se mantuvo en <strong data-start="2541" data-end="2549">100%</strong>. Los tokens existentes siguieron siendo válidos.</p>
</li>
<li data-start="2601" data-end="2719">
<p data-start="2604" data-end="2719"><strong data-start="2604" data-end="2622">Caída de Redis</strong><br data-start="2622" data-end="2625">
El sistema mantuvo <strong data-start="2647" data-end="2673">100% de disponibilidad</strong> con Redis caído gracias al fallback SQLite.</p>
</li>
<li data-start="2720" data-end="2830">
<p data-start="2723" data-end="2830"><strong data-start="2723" data-end="2747">Revocación de Tokens</strong><br data-start="2747" data-end="2750">
Fue efectiva en <strong data-start="2769" data-end="2790">100% de los casos</strong>. Tokens revocados no se reutilizaron.</p>
</li>
<li data-start="2831" data-end="2940">
<p data-start="2834" data-end="2940"><strong data-start="2834" data-end="2856">RBAC (Fail-closed)</strong><br data-start="2856" data-end="2859">
El sistema aplicó permisos correctamente, bloqueando accesos no autorizados.</p>
</li>
</ol>
<hr data-start="2942" data-end="2945">
<h2 data-start="2947" data-end="2970">🚀 Resumen Ejecutivo</h2>
<p data-start="2972" data-end="3100">El experimento de seguridad <strong data-start="3000" data-end="3014">JWT + RBAC</strong> demostró <strong data-start="3024" data-end="3064">100% de disponibilidad y efectividad</strong> en todos los escenarios probados:</p>
<ul data-start="3101" data-end="3199">
<li data-start="3101" data-end="3123">
<p data-start="3103" data-end="3123">Rotación de claves</p>
</li>
<li data-start="3124" data-end="3142">
<p data-start="3126" data-end="3142">Caída de Redis</p>
</li>
<li data-start="3143" data-end="3167">
<p data-start="3145" data-end="3167">Revocación de tokens</p>
</li>
<li data-start="3168" data-end="3199">
<p data-start="3170" data-end="3199">Validación de permisos RBAC</p>
</li>
</ul>
<p data-start="3201" data-end="3474">✅ El sistema respondió de manera segura y consistente bajo condiciones adversas.<br data-start="3281" data-end="3284">
✅ Cumplió con los atributos de calidad planteados: <strong data-start="3335" data-end="3378">disponibilidad, resiliencia y seguridad</strong>.<br data-start="3379" data-end="3382">
✅ Está listo para <strong data-start="3400" data-end="3414">producción</strong> y para ser validado como parte del experimento académico.</p>
<!--EndFragment-->


## Modelos de arquitectura y diseño ajustados conforme a los resultados de experimentación

## Diagrama de Contexto
![MediSupply - Diagrama de contexto](https://github.com/user-attachments/assets/3125d5da-e486-4816-bb59-e23d9b6ebf87)

## Diagrama de Arquitectura
![Diagrama de Arquitectura](https://github.com/user-attachments/assets/8d4f315c-54ae-4769-a4ca-7bd7fd134762)

![MediSupply - Vista Funcional Inventario](https://github.com/user-attachments/assets/3d1d904b-e22a-4d64-96bc-4bd6eae58e8b)

![Pedidos](https://github.com/user-attachments/assets/f4f01e14-fc3e-425d-a080-9890dfc88837)

![Ventas](https://github.com/user-attachments/assets/1e46db2a-80d1-4033-8afa-5f1b994a88ec)

![Envíos](https://github.com/user-attachments/assets/30d464d8-a9e8-4a44-9374-de5c6a750260)

## Vista despliegue
![WBS MediSupply - Despliegue](https://github.com/user-attachments/assets/e967c85f-f971-42b2-b972-6e3048cc2894)


## Modelo de Datos
![Modelo Datos](https://github.com/user-attachments/assets/6c5c1ee8-ae62-44cc-b14a-a079e4874a4b)

<hr>
<br>

## Versión inicial del plan de trabajo Proyecto Final 2

- Idea clara de lo que se va a realizar, Asignar historias de usuario
- Primer spring de 2 semanas, segundo spring de 2 semanas y tercer spring de 3 semanas.
- Versión inicial del plan de trabajo para los sprints 1, 2 y 3 de Proyecto Final 2 (10 puntos)
- Versión inicial del detalle de historias de usuario (funcional y arquitectura) refinadas para el Sprint 1 del Proyecto II 
 
## Plan de trabajo 

# Plan de Proyecto  – MediSupply

## Datos de capacidad
- **Equipo:** 3 desarrolladores × 12h/semana = **36h/semana**
- **Velocidad del equipo:** ~15 puntos de historia / semana
- **Total HU estimadas:** 96 HUs
- **Inicio:** 1 octubre 2025
- **Fin:** 30 noviembre 2025

---

## Cronograma por Sprint

### Sprint 0 (1–7 oct 2025) – 1 semana – Capacidad: 15 pts
**Objetivo:** Preparación de infraestructura.
- Configuración de ambientes en **GCP** (dev, test).
- Creación de **pipelines CI/CD**.
- Ajustes de seguridad en la nube.
- Refinamiento de Infraestructura y temas técnicos.

---

### Sprint 1 (8–21 oct 2025) – 2 semanas – Capacidad: ~35 pts
**Objetivo:** Funcionalidades críticas (Highest).
- HU Highest:
  - MED-54, MED-61, MED-66, MED-67, MED-90, MED-142, MED-176, MED-177, MED-188.
- Backend crítico de inventario, logística y pedidos.
- Integración inicial con frontend web.
- Módulo móvil Vendedor: clientes y pedidos básicos.
- Pruebas unitarias e integración inicial.

---

### Sprint 2 (22 oct–6 nov 2025) – 2 semanas – Capacidad: ~35 pts
**Objetivo:** Funcionalidades High.
- HU High:
  - MED-197, MED-204, MED-205, MED-56, MED-64, MED-65, MED-132, MED-143.
- Módulos Web: **Proveedores, Productos, Vendedores, Planes de venta, Reportes**.
- Módulo móvil Cliente: pedidos y entregas.
- Optimización de pipelines CI/CD.
- Despliegue en ambiente de pruebas (GCP).

---

### Sprint 3 (7–25 nov 2025) – 3 semanas – Capacidad: ~50 pts
**Objetivo:** Estabilización + valor agregado.
- HU High:
- MED-179, MED-180, MED-181, MED-190, MED-195, MED-92, MED-94, MED-63, MED-116, 
- HU Medium seleccionadas de mayor impacto (ej. informes, consultas adicionales, mejoras móviles).
- Pruebas funcionales, de rendimiento y carga.
- Seguridad, trazabilidad y monitoreo.
- Documentación técnica y de usuario.
- Preparación y entrega de demo final.

---

## Resumen de entregables por sprint

| Sprint   | Fechas             | Capacidad (pts) | HU incluidas | Otros entregables |
|----------|-------------------|-----------------|--------------|-------------------|
| Sprint 0 | 1–7 oct 2025      | ~15             | No aplica    | Pipelines, GCP, ambientes |
| Sprint 1 | 8–21 oct 2025     | ~35            | Highest      | Backend crítico, móvil vendedor básico |
| Sprint 2 | 22 oct–6 nov 2025 | ~35           | High         | Web: proveedores, productos, reportes; móvil cliente |
| Sprint 3 | 7–25 nov 2025     | ~50           | Medium       | Estabilización, pruebas, documentación, demo final |


## Tablero de trabajo Semanal
- [Seguimiendo del proyecto](https://uniandes-team-2025.atlassian.net/jira/core/projects/MTG1/board?filter=&groupBy=status)

<br>

## Historias de Usuario Detalladas
- [Enlace al Backlog en Jira](https://uniandes-team-2025.atlassian.net/jira/core/projects/MED/board?filter=type%20%3D%20%22Historia%22%20AND%20status%20%3D%20%22Historias%20Seleccionadas%22&groupBy=priority)

<br>

### Design System Aplicacion Web 

- [Design System](https://github.com/AndersenCastanedaUniAndes/proyecto-1/wiki/Design-System-Web)

<br>

### Plan de pruebas

- [Plan de pruebas](https://github.com/AndersenCastanedaUniAndes/proyecto-1/wiki/Plan-de-pruebas)

## Video con evidencias
- [Enlace a VoiceThread](https://voicethread.com/myvoice/thread/31670320)


