## Aplicación Bajo Pruebas

- Nombre Aplicación: **MedySupply**
- Versión: 1.0 
- Entorno Web y móvil : (React, Flutter, Python, PostgreSQL).


### Descripción
La Plataforma MediSupply, disponible en versión web y móvil, está diseñada para soportar de manera integral los procesos de compras, inventarios, logística, ventas y gestión de clientes dentro de un entorno de alta disponibilidad (7x24x365), con tiempos de respuesta ágiles (≤ 2 segundos en operaciones críticas), altos estándares de seguridad y la capacidad de evolucionar tecnológicamente conforme a las necesidades del negocio.  

Actualmente, MediSupply enfrenta retos importantes en la administración de su cadena de suministro médico, tales como la falta de integración entre inventarios y la demanda proyectada, pérdidas recurrentes por vencimiento de productos y la desconexión entre las áreas de ventas, compras y logística. Estas limitaciones impactan directamente en la eficiencia operativa, incrementan los costos y ponen en riesgo el cumplimiento de los objetivos estratégicos de la compañía.


### Funcionalidades Core
- Compras:
    - Registro de proveedores y productos.
    - Optimización de compras mediante algoritmos.
    - Gestión de certificaciones sanitarias y condiciones tributarias.

- Inventarios:
    - Consulta en tiempo real de inventario.
    - Gestión de lotes y fechas de vencimiento.
    - Alertas automáticas para productos próximos a vencer.

- Logística:
    - Generación de rutas óptimas para entregas.
    - Seguimiento en tiempo real de envíos.
    - Validación de cadena de frío.

- Ventas:
    - Creación y seguimiento de pedidos.
    - Recomendaciones de productos basadas en datos históricos.
    - Gestión de clientes institucionales.

- Gestión de Clientes: 
    - Registro y autenticación de clientes.
    - Historial de pedidos y preferencias.
    - Notificaciones y alertas personalizadas.

<hr>
<br>

## Diagramas

### Diagrama de Contexto
![MediSupply - Diagrama de contexto](https://github.com/user-attachments/assets/3125d5da-e486-4816-bb59-e23d9b6ebf87)

### Diagrama de Arquitectura
![Diagrama Arquitectura](https://github.com/user-attachments/assets/b4c78e7e-91af-4b50-a03f-ef672d202819)

### Modelo de Datos
![Modelo Datos](https://github.com/user-attachments/assets/6c5c1ee8-ae62-44cc-b14a-a079e4874a4b)

<hr>
<br>

### Diagrama de clases

[Diagramas de clase](https://github.com/AndersenCastanedaUniAndes/proyecto-1/wiki/Diagramas-de-clase)

## Contexto de la estrategia de pruebas

### Objetivos
| ID | Objetivo |
|----|----------|
| OB1 | Validar que el sistema maneje 400 usuarios concurrentes sin degradar el rendimiento (tiempo de respuesta ≤ 2 segundos en el 99% de las transacciones). |
| OB2 | Asegurar que el sistema procese 400 pedidos por minuto durante picos de demanda sin fallos. |
| OB3 | Verificar que las alertas de cadena de frío se generen y envíen en menos de 2 segundos. |
| OB4 | Garantizar que el sistema cumpla con los estándares de seguridad, incluyendo autenticación multifactor y cifrado de datos sensibles. |
| OB5 | Validar la integración con sistemas externos (pagos, geolocalización, IoT) sin errores. |
| OB6 | Asegurar que el sistema mantenga una disponibilidad de ≥99,95% durante el periodo de pruebas. |
| OB7 | Confirmar que las rutas logísticas se generen en menos de 3 segundos para 200 vehículos concurrentes. |
| OB8 | Verificar que el sistema permita la creación masiva de productos (10,000 productos/hora) sin errores. |
| OB9 | Validar que el 100% de los endpoints/pantallas administrativas exijan permisos explícitos y que accesos sin permiso reciban 403 en el 100% de los casos, medido en la suite de pruebas de aceptación. |
| OB10 | Validar que el 100% de los logs de auditoría sean inmutables y solo accesibles por usuarios con privilegios autorizados. |


### Duración de la iteración de pruebas:
- Fecha de inicio:  1/Octubre/2025 
- Fecha de fin:  30/Noviembre/2025 
- Horas planeadas: 90 horas (4 semanas, 12 horas/semana)


### Presupuesto de pruebas
| Concepto | Costo Total USD |
|----------|-----------------|
| Recursos Humanos | 18000 |
| Herramientas y Licencias | 2700 |
| Servicios Externos | 3000 |
| Total | 23700 |


### Recursos Humanos
| Rol | Cantidad | Experiencia Relevante | Tiempo Disponible (horas/semana) |
|-----|----------|-----------------------|----------------------------------|
| Líder de Pruebas | 1 | 1 año en pruebas de software, experiencia en pruebas de rendimiento y seguridad. | 80 |
| Analista de Pruebas Funcionales | 2 | 1 año en pruebas funcionales, experiencia en herramientas como Selenium y JIRA. | 80 |
| Analista de Pruebas de Rendimiento | 1 | 1 año en pruebas de rendimiento, experiencia con JMeter y LoadRunner. | 80 |
| Analista de Seguridad | 1 | 1 año en pruebas de seguridad, experiencia en OWASP ZAP y Burp Suite. | 80 |


### Recursos Computacionales
- Equipos de Desarrollo y Pruebas
    - Computadoras para Desarrollo y Pruebas:
        - Especificaciones:
            - Procesador: Intel Core i5 / AMD Ryzen 7 o superior.
            - Memoria RAM: 16 GB mínimo (32 GB recomendado para pruebas de rendimiento).
            - Almacenamiento: 512 GB SSD o superior.
            - Sistema Operativo: Windows 10 / macOS / Linux (Ubuntu 20.04 o superior).
        - Cantidad: 4 equipos (2 para desarrollo backend, 2 para desarrollo móvil, 2 para pruebas automatizadas).
    - Dispositivos Móviles para Pruebas: 
        - Modelos: Dispositivos Android (Samsung Galaxy S22, Google Pixel 6) e iOS (iPhone 13, iPad Air). 
        - Cantidad: 4 dispositivos (2 Android, 2 iOS).

<hr>
<br>

## Tecnologías a Utilizar

<img width="571" height="804" alt="DependenciasYTecnologias" src="https://github.com/user-attachments/assets/b520d16e-0944-4df7-b8d2-a08916721ed8" />


## Herramientas de Pruebas
- Frameworks para Pruebas:
    - Cypress: Para pruebas end-to-end en aplicaciones web.
    - Jest: Para pruebas unitarias y de integración en JavaScript (React).
    - Pytest: Para pruebas unitarias y de integración en Python (backend).
    - Flutter driver: Para pruebas de integración en aplicaciones móviles desarrolladas con Flutter.
- Herramientas de Rendimiento:
    - JMeter: Para pruebas de carga y estrés en APIs y servicios backend.
- Herramientas de Accesibilidad:
    - i18n: Para pruebas de internacionalización y accesibilidad en aplicaciones web y móviles.

<hr>
<br>

## Entorno de Desarrollo

- Lenguajes de Programación:
    - Python: Para el desarrollo del backend.
    - Dart: Para el desarrollo de aplicaciones móviles con Flutter.
    - Typescript: Para el desarrollo de aplicaciones front-end con React
- Control de Versiones:
    - Git: Para el control de versiones del código fuente.
    - GitHub Actions: Para la integración y despliegue continuo (CI/CD).

<hr>
<br>

## Infraestructura en la Nube
- Google Cloud Platform (GCP):  
    Kubernetes: Para la orquestación de contenedores en entornos de producción y pruebas. 
    Docker: Para la creación y gestión de contenedores de aplicaciones. 
    PostgreSQL: Base de datos relacional para almacenar la información del sistema. 

<hr>
<br>

## Frameworks de Desarrollo 
- Web:
    - React: Framework para el desarrollo de la interfaz de usuario web.
    - React-i18next: Para la internacionalización de la aplicación web.
- Móvil:
    - Flutter: Framework para el desarrollo de aplicaciones móviles multiplataforma.
    - flutter_i18n: Para la internacionalización de la aplicación móvil.

<hr>
<br>

## Recursos Adicionales 
- Herramientas de Colaboración: 
    - Slack / Microsoft Teams: Para la comunicación del equipo. 
    - Jira : Para la gestión de tareas y seguimiento de proyectos.  

<hr>
<br>

## TNT (Técnicas, Niveles y Tipos) de pruebas:
| Nivel | Tipo | Técnica | Objetivo (ID) |
|-------|------|---------|---------------|
| Pruebas Unitarias | Funcionales | Pruebas automatizadas con pytest | OB1, OB2 |
| Pruebas de Integración | Funcionales | Pruebas de APIs con Postman | OB5 |
| Pruebas de Sistema | Rendimiento | Pruebas de carga con JMeter | OB1, OB2 |
| Pruebas de Sistema | Seguridad | Pruebas de penetración con OWASP ZAP | OB4, OB9 |
| Pruebas de Sistema | Usabilidad | Pruebas con usuarios reales | OB6 |
| Pruebas de Aceptación | Funcionales | Pruebas manuales con clientes | OB3, OB7 |
| Pruebas de Regresión | Funcionales | Automatizadas con Cypress | OB8 |
| Pruebas de Sistema | Seguridad / Auditoría | Validación de logs con scripts automáticos + revisión manual | OB10 |


<hr>
<br>

## Distribución de Esfuerzo 
| Actividad | Responsable | Fecha Inicio | Fecha Fin | Esfuerzo (horas) |
|-----------|-------------|--------------|-----------|------------------|
| Diseño de casos de prueba | Líder de Pruebas | 01/10/2025 | 10/10/2025 | 20 |
| Ejecución de pruebas unitarias | Analista Funcional 1 | 11/10/2025 | 20/10/2025 | 30 |
| Pruebas de integración | Analista Funcional 2 | 21/10/2025 | 30/10/2025 | 25 |
| Pruebas de rendimiento | Analista de Rendimiento | 02/11/2025 | 11/11/2025 | 40 |
| Pruebas de seguridad | Analista de Seguridad | 12/11/2025 | 20/11/2025 | 30 |
| Pruebas de usabilidad 
| Líder de Pruebas | 21/11/2025 | 25/11/2025 | 20 |
| Pruebas de aceptación con clientes | Analista Funcional 1 | 26/11/2025 | 30/11/2025 | 25 |

<br>

Las pruebas unitarias se ejecutan de manera cíclica durante los 3 sprints del proyecto. Aunque se asigna un bloque específico de tiempo en el cronograma para su ejecución inicial, estas pruebas se repiten e iteran en cada sprint durante el desarrollo de las historias de usuario para asegurar la calidad continua del código y validar que las nuevas funcionalidades implementadas se despliegan correctamente.