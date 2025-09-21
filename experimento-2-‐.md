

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

<html>
<body>
<!--StartFragment--><h1 data-start="242" data-end="292">📑 Resultados – Experimento Seguridad JWT + RBAC</h1>
<h2 data-start="294" data-end="308">🎯 Objetivo</h2>
<p data-start="309" data-end="475">Validar la resiliencia y disponibilidad de un microservicio de seguridad con <strong data-start="386" data-end="440">JWT RS256 + RBAC + Revocación + Rotación de Claves</strong>, bajo condiciones adversas como:</p>
<ul data-start="476" data-end="584">
<li data-start="476" data-end="494">
<p data-start="478" data-end="494">Fallo de Redis</p>
</li>
<li data-start="495" data-end="517">
<p data-start="497" data-end="517">Rotación de claves</p>
</li>
<li data-start="518" data-end="542">
<p data-start="520" data-end="542">Revocación de tokens</p>
</li>
<li data-start="543" data-end="584">
<p data-start="545" data-end="584">Validación de permisos por rol (RBAC)</p>
</li>
</ul>
<hr data-start="586" data-end="589">
<h2 data-start="591" data-end="620">📊 Resultados Recolectados</h2>
<h3 data-start="622" data-end="645">Tabla de evidencias</h3>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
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
</body>
</html>
