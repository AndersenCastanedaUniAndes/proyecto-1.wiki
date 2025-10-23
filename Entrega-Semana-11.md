# Evidencias de avances DevOps (55 puntos)

## Parametrización de integración continua / despliegue continuo (10 puntos)
## Sprint Backlog y asignación por integrante  (10 puntos)
## Commits / pullrequest (15 puntos) 
## Flujo de trabajo y estrategia de versionamiento (10 puntos) 


## 🧱 Levantar servicio de seguridad

| **Paso** | **Comando / Acción** | **Descripción** |
|:----------|:---------------------|:----------------|
| **1** | `cd ExperimentoSeguridad` | Ir al directorio del servicio de seguridad |
| **2** | `python -m venv venv` | Crear el entorno virtual |
| **3** | `venv\Scripts\activate` (Windows) <br> `source venv/bin/activate` (Linux/Mac) | Activar el entorno virtual |
| **4** | `pip install -r requirements.txt` | Instalar las dependencias del proyecto |
| **5** | `DATABASE_URL=postgresql://postgres:postgres123@localhost:5432/experimento_seguridad` <br> `REDIS_URL=redis://localhost:6379/0` | Configurar variables de entorno |
| **6** | `python create_admin_user.py` | Crear el usuario administrador (solo la primera vez) |
| **7** | `uvicorn app.main:app --reload --host 0.0.0.0 --port 8000` | Levantar el servicio de seguridad |


## 📦 Levantar servicio de productos

| **Paso** | **Comando / Acción** | **Descripción** |
|:----------|:---------------------|:----------------|
| **1** | `cd productos` | Ir al directorio del servicio de productos |
| **2** | `python -m venv venv` | Crear el entorno virtual |
| **3** | `venv\Scripts\activate` (Windows) <br> `source venv/bin/activate` (Linux/Mac) | Activar el entorno virtual |
| **4** | `pip install -r requirements.txt` | Instalar las dependencias del proyecto |
| **5** | `DATABASE_URL=postgresql://postgres:postgres@localhost:5432/products` <br> `JWT_SECRET=super-secret-change-me` <br> `JWT_ALGORITHM=HS256` <br> `ACCESS_TOKEN_EXPIRE_MINUTES=1440` | Configurar variables de entorno |
| **6** | `uvicorn app.main:app --reload --host 0.0.0.0 --port 8001` | Levantar el servicio de productos |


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


# Tablero del Proyecto (15 puntos) 
# Video con evidencias (15 puntos)