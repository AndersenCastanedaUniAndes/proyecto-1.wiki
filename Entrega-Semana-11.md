# Evidencias de avances DevOps (55 puntos)

## Commits / Pull Request
[Commits](https://github.com/AndersenCastanedaUniAndes/proyecto-1/graphs/commit-activity)

[PR](https://github.com/AndersenCastanedaUniAndes/proyecto-1/pulls?q=is%3Apr+is%3Aopen%26%26closed+)

## Parametrización de integración continua / despliegue continuo 

# Tablero del Proyecto

## Sprint Backlog y asignación por integrante 
[Enlace al tablero en Jira](https://uniandes-team-2025.atlassian.net/jira/core/projects/MTG1/board?filter=&groupBy=status)

## Avances en funcionalidades
[Funcionalidades web](https://uniandes-my.sharepoint.com/:v:/r/personal/p_diazp_uniandes_edu_co/Documents/Grabaciones/Avances%20Sprint%202-20251026_171038-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=N3aJxX)


## 📊 **RESUMEN DE SERVICIOS**
Servicio | Puerto | URL | Descripción
-- | -- | -- | --
Frontend | 3000 | http://localhost:3000 | MediSupply Web (React)
Seguridad | 8000 | http://localhost:8000 | Autenticación JWT + RBAC
Productos | 8001 | http://localhost:8001 | CRUD de productos
Proveedores | 8002 | http://localhost:8002 | CRUD de proveedores/usuarios
Inventario| 8003 | http://localhost:8003 | CRUD de invetario/usuarios
PostgreSQL | 5432 | localhost:5432 | Base de datos
Redis | 6379 | localhost:6379 | Cache y sesiones


## 📦 Servicio de Productos
Paso | Comando / Acción | Descripción
-- | -- | --
1 | cd productos | Ir al directorio del servicio de productos
2 | python -m venv venv | Crear el entorno virtual
3 | venv\Scripts\activate (Windows)source venv/bin/activate (Linux/Mac) | Activar el entorno virtual
4 | pip install -r requirements.txt | Instalar las dependencias del proyecto
5 | (crear archivo .env) | Configurar las variables de entorno:DATABASE_URL=postgresql://postgres:postgres@136.112.245.46:5432/productsJWT_SECRET=super-secret-change-me
6 | uvicorn app.main:app --reload --host 0.0.0.0 --port 8001 | Levantar el servicio de productos


## 🧾 Servicio de Proveedores
Paso | Comando / Acción | Descripción
-- | -- | --
1 | cd proveedores | Ir al directorio del servicio de proveedores
2 | python -m venv venv | Crear el entorno virtual
3 | venv\Scripts\activate (Windows)source venv/bin/activate (Linux/Mac) | Activar el entorno virtual
4 | pip install -r requirements.txt | Instalar las dependencias del proyecto
5 | (crear archivo .env) | Configurar las variables de entorno:DATABASE_URL=postgresql://postgres:postgres@136.112.245.46:5432/proveedoresJWT_SECRET=super-secret-change-me
6 | uvicorn app.main:app --reload --host 0.0.0.0 --port 8002 | Levantar el servicio de proveedores


## 🌐 Levantar servicio web (Frontend)

| **Paso** | **Comando / Acción** | **Descripción** |
|:----------|:---------------------|:----------------|
| **1** | `cd "MediSupply Web"` | Ir al directorio del proyecto frontend |
| **2** | `npm install` | Instalar las dependencias del proyecto |
| **3** | `VITE_API_BASE_URL=http://localhost:8000` | Configurar variable de entorno en el archivo `.env` |
| **4** | `npm run dev` | Levantar el servidor de desarrollo del frontend |


## Ejecución de pruebas  (10 puntos) 

### Pruebas automatizadas en cypress

<img src="https://github.com/user-attachments/assets/043bdd85-b949-49e0-882a-71f0de2d2e39" />

<br>

| **Comando**        | **Descripción**    | 
|:------------------:|:------------------:|
| cd "MediSupply Web"|  Navegar al directorio del frontend |
| npx cypress open   |  Abrir Cypress por primera vez (esto crea la estructura de carpetas) |
| npx cypress run    |  O ejecutar en modo headless |


#### Autenticación

| **Frontend**       |  **Estado**       | 
|:------------------:|:-----------------:|
|LoginForm |    Completo| 

#### Proveedores

| **Frontend**       |  **Estado**       | 
|:------------------:|:-----------------:|
|ProveedoresView|    Parcial| 

#### Pedidos

| **Frontend**       |  **Estado**       | 
|:------------------:|:-----------------:|
|PedidosView|    Parcial| 

## Burndown chart (5 puntos) 
## Velocity chart (5 puntos)
## Value chart (5 puntos) 



<hr>
<br>

# Video con evidencias
[Enlace al video en VoirceThread](https://voicethread.com/myvoice/thread/31802588/179994933)