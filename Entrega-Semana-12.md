# Evidencias de avances DevOps 

## Parametrización de integración continua / despliegue continuo

### Actions
 
[Actions](https://github.com/AndersenCastanedaUniAndes/proyecto-1/actions)

## Commits / Pull Request

[Commits](https://github.com/AndersenCastanedaUniAndes/proyecto-1/graphs/commit-activity)

[PR](https://github.com/AndersenCastanedaUniAndes/proyecto-1/pulls?q=is%3Apr+is%3Aopen%26%26closed+)

## Ejecución de pruebas

### Parte backend/forontend

[Tests](https://uniandes-my.sharepoint.com/:v:/r/personal/p_diazp_uniandes_edu_co/Documents/Grabaciones/Avances%20coverage-20251101_124510-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=ANwvNY)


# Evidencias de cierre sprint

[Nuevas Funcionalidades](https://uniandes-my.sharepoint.com/:v:/r/personal/p_diazp_uniandes_edu_co/Documents/Grabaciones/Avances%20funcionalidades%20nuevas-20251101_123130-Grabaci%C3%B3n%20de%20la%20reuni%C3%B3n.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=zJvCby)

# Tablero del Proyecto

## Sprint Backlog y asignación por integrante 
[Enlace al tablero en Jira](https://uniandes-team-2025.atlassian.net/jira/core/projects/MTG1/board?filter=&groupBy=status)

## Avances en funcionalidades
[Funcionalidades web](https://uniandes-my.sharepoint.com/:v:/g/personal/p_diazp_uniandes_edu_co/EbC_rY9GEK9DipJAxuVOqbcBPGNIRlr5e0i04PytfuvYqw)

https://github.com/user-attachments/assets/15499290-a8bb-431a-ab97-12f70eb6afd3

## Avances en cobertura
### Web
![Image](https://github.com/user-attachments/assets/b3cf845f-60be-4e63-862d-a5741ada67e3)

### Autenticación
![Image](https://github.com/user-attachments/assets/c599cb16-edee-454e-bf97-b1aa13e1b3a0)

### Productos
![Image](https://github.com/user-attachments/assets/3b84b490-5f21-43cf-9975-bf8fdc0cb173)

### Proveedores
![Image](https://github.com/user-attachments/assets/97dca942-f0c3-4701-9195-4ff993c3f14f)


## API collections
[Inventario](https://uniandes-my.sharepoint.com/personal/p_diazp_uniandes_edu_co/_layouts/15/download.aspx?UniqueId=c7aa4934a58d4d8db69eb86b22bad75e&e=u3ivVw)

[Productos](https://uniandes-my.sharepoint.com/personal/p_diazp_uniandes_edu_co/_layouts/15/download.aspx?UniqueId=638eeeef9cda4d5cae5350e1a10868f7&e=TmvnLP)

[Users](https://uniandes-my.sharepoint.com/personal/p_diazp_uniandes_edu_co/_layouts/15/download.aspx?UniqueId=00c4140cf07c49098da6efd2924e6d7f&e=15Kswy)

## 📊 RESUMEN DE SERVICIOS
| Servicio | Puerto | URL | Descripción |
|----------|--------|-----|-------------|
| Frontend | 3000 | http://localhost:3000 | MediSupply Web (React) |
| Seguridad | 8001 | http://localhost:8000 | Autenticación JWT + RBAC |
| Productos | 8000 | http://localhost:8001 | CRUD de productos |
| Proveedores | 8003 | http://localhost:8002 | CRUD de proveedores/usuarios |
| Inventario| 8002 | http://localhost:8003 | CRUD de invetario/usuarios |
| PostgreSQL | 5432 | localhost:5432 | Base de datos |


## 📦 Servicio de Productos
| Paso | Comando / Acción | Descripción |
|------|------------------|-------------|
| 1 | `cd productos` | Ir al directorio del servicio de productos |
| 2 | `python -m venv venv` | Crear el entorno virtual |
| 3 | `venv\Scripts\activate` (Windows) <br> `source venv/bin/activate` (Linux/Mac) | Activar el entorno virtual |
| 4 | `pip install -r requirements.txt` | Instalar las dependencias del proyecto |
| 5 | (crear archivo .env) | Configurar las variables de entorno:DATABASE_URL=postgresql://postgres:postgres@IP:5432/products |
| 6 | `uvicorn app.main:app --reload --host 0.0.0.0 --port 8000` | Levantar el servicio de productos |


## 🧾 Servicio de Proveedores
| Paso | Comando / Acción | Descripción |
|------|------------------|-------------|
| 1 | `cd proveedores` | Ir al directorio del servicio de proveedores |
| 2 | `python -m venv venv` | Crear el entorno virtual |
| 3 | `venv\Scripts\activate` (Windows) <br> `source venv/bin/activate` (Linux/Mac) | Activar el entorno virtual |
| 4 | `pip install -r requirements.txt` | Instalar las dependencias del proyecto |
| 5 | (crear archivo .env) | Configurar las variables de entorno:DATABASE_URL=postgresql://postgres:postgres@IP:5432/proveedores |
| 6 | `uvicorn app.main:app --reload --host 0.0.0.0 --port 8003` | Levantar el servicio de proveedores |


## 🌐 Levantar servicio web (Frontend)

| Paso | Comando / Acción | Descripción |
|:----------|:---------------------|:----------------|
| 1 | `cd "MediSupply Web"` | Ir al directorio del proyecto frontend |
| 2 | `npm install` | Instalar las dependencias del proyecto |
| 3 | `VITE_API_BASE_URL=http://localhost:8000` | Configurar variable de entorno en el archivo `.env` |
| 4 | `VITE_API_BASE_LOGIN_URL =http://localhost:8001,` | Configurar variable de entorno en el archivo `.env` |
| 5 | `VITE_API_BASE_PROVEEDORES_URL =http://localhost:8003,` | Configurar variable de entorno en el archivo `.env` |
| 6 | `npm run dev` | Levantar el servidor de desarrollo del frontend |


## Ejecución de pruebas  (10 puntos) 

### Pruebas automatizadas en cypress

![Image](https://github.com/user-attachments/assets/043bdd85-b949-49e0-882a-71f0de2d2e39)

<br>

| Comando        | Descripción    | 
|----------------|----------------|
| cd "MediSupply Web"|  Navegar al directorio del frontend |
| npx cypress open   |  Abrir Cypress por primera vez (esto crea la estructura de carpetas) |
| npx cypress run    |  O ejecutar en modo headless |


#### Autenticación

| Frontend       |  Estado       |
|----------------|---------------|
|    LoginForm   |    Completo   |

#### Proveedores

|   Frontend     |    Estado     |
|----------------|---------------|
|ProveedoresView |    Parcial    | 

#### Pedidos

| Frontend       |  Estado       |
|----------------|---------------|
|   PedidosView  |    Parcial    |

## Resumen de actividades
![Image](https://github.com/user-attachments/assets/00869719-98d9-4126-a72b-81b87f01e0a3)

## Burndown chart (5 puntos)
![Image](https://github.com/user-attachments/assets/d4ffb248-76dc-4b97-b91d-8ecbcc3e2bd3)

![Image](https://github.com/user-attachments/assets/8e0cd580-f85f-4ade-a5ed-855fad9274a2)

![Image](https://github.com/user-attachments/assets/68da5139-3f8e-45a6-9013-bcaafadaaa72)

## Velocity chart (5 puntos)
![Image](https://github.com/user-attachments/assets/f1176b0b-29a8-44fc-b5b3-2adb2a80eee7)

## Value chart (5 puntos)
<img width="720" height="475" alt="image" src="https://github.com/user-attachments/assets/0b661bc4-cbaf-40e2-99d6-e115ea88523d" />


|   HU    | Puntos de Historia | Valor de Negocio  |
|---------|--------------------|-------------------|
|   56    |          3         |         1         |
|   63    |          5         |         1         |
|   64    |          5         |         1         |
|   116   |          5         |         2         |
|   132   |          3         |         1         |
|   143   |          13        |         1         |
|   179   |          3         |         1         |
|   180   |          5         |         1         |
|   181   |          5         |         1         |
|   197   |          8         |         1         |
|   204   |          3         |         1         |
|   205   |          8         |         1         |


<hr>
<br>

# Video con evidencias
[Enlace al video en VoirceThread](https://voicethread.com/myvoice/thread/31833221)