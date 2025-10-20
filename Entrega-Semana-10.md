# Evidencias de avances DevOps

## Commits / Pull Request
[Commits](https://github.com/AndersenCastanedaUniAndes/proyecto-1/graphs/commit-activity)

[PR](https://github.com/AndersenCastanedaUniAndes/proyecto-1/pulls?q=is%3Apr+is%3Aopen%26%26closed+)

## Flujo de trabajo y estrategia de versionamiento 

### Flujo de Trabajo GitFlow:

| RAMA | DESCRIPCIÓN | USO |
|------|-------------|-----|
| master | Esta es la rama de producción. Contiene versiones estables, releases y listas para ser lanzadas de la aplicación móvil. | Solo se hace merge en esta rama de las funcionalidades completas después de haber sido probadas y revisadas. Cada commit en esta rama debe corresponder a una nueva versión de la aplicación que se puede liberar al público. Se recomienda proteger esta rama para evitar cambios accidentales. Esto puede incluir requerir revisiones de código antes de realizar merges. |
| develop | Esta rama es la cola de integración y desarrollo. Aquí se integran todas las funcionalidades en desarrollo y se preparan para su lanzamiento en la próxima versión. | Todas las ramas de características (feature/{ID_TAREA}) se mergean en esta rama una vez que están completas y probadas. Se realizan pruebas de integración en esta rama para asegurar que las nuevas funcionalidades funcionan bien juntas. Se debe mantener esta rama actualizada y las características deben ser fusionadas frecuentemente para evitar conflictos.|
| feature/{nombre-del-feature} | Estas son las ramas de características específicas. Cada nueva funcionalidad o tarea se desarrolla en su propia rama, nombrada con el prefijo feature/ seguido de un identificador de tarea. | Una vez que la funcionalidad esté completa, se realiza un pull request (PR) hacia la rama dev para su revisión e integración. Es importante mantener estas ramas actualizadas con dev para evitar conflictos antes de fusionar.|

```
- master
   |___develop
         |______featureX
         |______featureY
```

Los features se integran por:
- Feature PR a develop (corre el pipeline del feature): Una vez que el pipeline pasa, se hace review y merge.
- PR de develop a master (corre el pipeline): Una vez que el pipeline pasa, se hace merge.

Como estrategia de versionamiento se usan tags y release

## Ejecución de pruebas

### Web App
#### Unit Test
[Enlace](https://github.com/AndersenCastanedaUniAndes/proyecto-1/tree/develop/MediSupply%20Web/src/tests)

#### Coverage
![Web App Coverage](https://github.com/user-attachments/assets/0f6839ba-bc01-400f-8abf-db3c97a507f2)


#### Unit Test Productos
[Enlace](https://github.com/AndersenCastanedaUniAndes/proyecto-1/tree/develop/productos/tests)

#### Coverage

<img width="1447" height="330" alt="image" src="https://github.com/user-attachments/assets/c6044537-0578-4fea-bc66-4f45fe257120" />


#### Unit Test Autenticación
[Enlace](https://github.com/AndersenCastanedaUniAndes/proyecto-1/tree/develop/user_service/tests)

#### Coverage

<img width="1466" height="737" alt="image" src="https://github.com/user-attachments/assets/fb5b6f0a-dcff-4b37-b109-61d500e43c98" />


#### Unit Test Inventario
[Enlace](https://github.com/AndersenCastanedaUniAndes/proyecto-1/tree/feature/inventario/productos/tests)

#### Coverage

<img width="1466" height="737" alt="image" src="https://github.com/user-attachments/assets/fb5b6f0a-dcff-4b37-b109-61d500e43c98" />

--

### Avances Cypress

<img width="1477" height="988" alt="Cypress" src="https://github.com/user-attachments/assets/49514d6e-d0df-4899-94f2-e0d417abb218" />

<img width="1480" height="987" alt="Cypress2" src="https://github.com/user-attachments/assets/ab22638b-a45b-4d89-9826-c904f310801c" />

<img width="1915" height="967" alt="Cypress3" src="https://github.com/user-attachments/assets/edf78bf5-f241-4148-9b5f-d39e038dd4f3" />

<img width="1917" height="952" alt="Cypress4" src="https://github.com/user-attachments/assets/936741b8-58fa-4862-a42e-3d32283335e3" />

<img width="1908" height="1000" alt="Cypress5" src="https://github.com/user-attachments/assets/0d22a5cd-f802-4162-99f4-fb662940da6b" />

<img width="1897" height="972" alt="Cypress6" src="https://github.com/user-attachments/assets/e3cec28f-52e7-4a4b-a77b-8657e265ca72" />


## Evidencias cierre de sprint

Enpoint realizados de autenticación

<img width="1841" height="892" alt="image" src="https://github.com/user-attachments/assets/a82e7e14-aea7-4697-aa4b-a6492c184f57" />

Enpoint realizados de productos

<img width="1731" height="890" alt="image" src="https://github.com/user-attachments/assets/cdb8eaf6-6e2a-44b5-adf7-cc9d086ae204" />

Enpoint realizados para inventario

<img width="1341" height="846" alt="image" src="https://github.com/user-attachments/assets/47c06d45-bb3f-456c-8139-b3636cf8d026" />



## Parametrización de integración continua / despliegue continuo
[Github Actions](https://github.com/AndersenCastanedaUniAndes/proyecto-1/actions)

## Sprint Backlog y asignación por integrante
[Enlace al tablero del sprint](https://uniandes-team-2025.atlassian.net/jira/software/projects/MS/boards/100/backlog)

---

<hr>
<br>

# Evidencias de avance semanal

## Calendario
![Calendario](https://github.com/user-attachments/assets/24bf3d81-a3b8-4141-a95c-1499f186f29b)

## Resumen

<img width="1500" height="782" alt="image" src="https://github.com/user-attachments/assets/f969fb6d-cecd-4289-b149-679498aaf879" />


## Burndown chart

<img width="1697" height="488" alt="image" src="https://github.com/user-attachments/assets/2afabd81-e5cf-4b25-8de6-9567ee853fe5" />

## Velocity chart

<img width="1156" height="441" alt="image (1)" src="https://github.com/user-attachments/assets/2466ed18-b1d6-49ea-946b-3e247e470ccc" />


## Release Burndown  chart

<img width="980" height="613" alt="image (2)" src="https://github.com/user-attachments/assets/9253b99a-17de-48d3-9da9-eaa58502db11" />

## Code Coverage chart
<img width="981" height="621" alt="image (3)" src="https://github.com/user-attachments/assets/9d290fa8-2344-4e1d-aa14-761020861e84" />


## Value chart

<img width="935" height="425" alt="image" src="https://github.com/user-attachments/assets/f0798d04-fdfb-4675-a7b3-fa0ecfa86199" />

<img width="901" height="407" alt="image" src="https://github.com/user-attachments/assets/9522b286-fc3d-4f7e-9f53-9a359ab232ec" />

| HU      | Puntos de Historia | Valor de Negocio |
|---------|-------------------|------------------|
| MED-138 | 3 | 1 |
| MED-135 | 3 | 1 |
| MED-147 | 8 | 1 |
| MED-140 | 5 | 1 |
| MED-216 | 5 | 1 |
| MED-215 | 5 | 1 |
| MED-136 | 3 | 1 |
| MED-132 | 3 | 1 |
| MED-149 | 13 | 1 |
| MED-148 | 3 | 1 |
| MED-133 | 3 | 1 |
| MED-76 | 3 | 1 |
| MED-150 | 5 | 1 |
| MED-137 | 5 | 1 |
| MED-61 | 3 | 1 |
| MED-65 | 5 | 2 |
| MED-139 | 13 | 1 |
| MED-134 | 5 | 1 |
| MED-60 | 13 | 1 |
| MED-217 | 8 | 2 |
| MED-80 | 3 | 2 |
| MED-198 | 5 | 1 |
| MED-199 | 13 | 1 |
| MED-212 | 8 | 1 |
| MED-197 | 8 | 1 |
| MED-119 | 5 | 1 |
| MED-116 | 5 | 2 |
| MED-220 | 8 | 1 |
| MED-222 | 3 | 1 |
| MED-204 | 3 | 1 |
| MED-219 | 13 | 2 |
| MED-56 | 3 | 1 |
| MED-208 | 8 | 1 |
| MED-202 | 8 | 2 |
| MED-205 | 8 | 1 |
| MED-121 | 3 | 1 |
| MED-122 | 13 | 1 |
| MED-130 | 3 | 1 |
| MED-129 | 13 | 1 |
| MED-123 | 3 | 2 |
| MED-126 | 8 | 1 |
| MED-118 | 8 | 1 |
| MED-86 | 5 | 1 |
| MED-120 | 3 | 1 |
| MED-124 | 3 | 1 |
| MED-221 | 5 | 1 |
| MED-84 | 8 | 1 |
| MED-58 | 3 | 1 |
| MED-64 | 5 | 1 |
| MED-57 | 3 | 1 |
| MED-218 | 13 | 2 |
| MED-142 | 8 | 1 |
| MED-143 | 13 | 1 |
| MED-146 | 8 | 1 |
| MED-145 | 5 | 1 |
| MED-144 | 8 | 1 |
| MED-131 | 8 | 2 |
| MED-128 | 5 | 2 |
| MED-125 | 8 | 1 |
| MED-127 | 3 | 1 |
| MED-101 | 5 | 1 |
| MED-88 | 5 | 2 |
| MED-90 | 5 | 2 |
| MED-54 | 13 | 1 |
| MED-66 | 13 | 1 |
| MED-94 | 8 | 2 |
| MED-78 | 5 | 1 |
| MED-174 | 8 | 1 |
| MED-185 | 3 | 1 |
| MED-175 | 5 | 1 |
| MED-179 | 3 | 1 |
| MED-141 | 8 | 1 |
| MED-187 | 13 | 2 |
| MED-184 | 8 | 2 |
| MED-186 | 3 | 1 |
| MED-181 | 5 | 1 |
| MED-177 | 8 | 1 |
| MED-183 | 5 | 1 |
| MED-171 | 13 | 1 |
| MED-178 | 13 | 2 |
| MED-176 | 13 | 1 |
| MED-173 | 5 | 1 |
| MED-172 | 8 | 1 |
| MED-180 | 5 | 1 |


<hr>
<br>


#  Retrospectiva – Sprint 1

## Resumen general  
El equipo completó **84 puntos de historia** enfocados en **seguridad, autenticación y alta disponibilidad**.  
Se fortaleció la **colaboración técnica**, se consolidaron prácticas de **CI/CD** y se alcanzaron entregables claves de **arquitectura**.

---

##  Lo que salió bien  
- Comunicación constante entre **desarrolladores, QA y Product Owner**.  
- Implementación exitosa del **login seguro** y validación de credenciales.  
- Mejora notable en **tiempos de despliegue continuo (CI/CD)**.  
- Avance significativo en la **arquitectura de alta disponibilidad** (Inventario y Productos).  
- Integración fluida de **nuevas historias** sin bloqueos críticos.

---

##  Lo que no salió bien  
- **Sobrecarga de tareas paralelas** y tickets clonados dificultaron la trazabilidad.  
- Faltaron **pruebas unitarias** y métricas de cobertura en algunos módulos.  
- **Retrasos por dependencias externas** en configuración de pipelines.  
- Falta de **alineación entre QA y backend** durante la ejecución.

---

##  Acciones de mejora  

| Acción | Responsable | Sprint objetivo |
|--------|--------------|----------------|
| Consolidar backlog y eliminar duplicados | PO / Equipo Técnico | Sprint 2 |
| Establecer cobertura mínima del 70 % y reportarla en CI/CD | DevOps / QA | Sprint 2 |
| Implementar dashboard de métricas de rendimiento | Arquitectura | Sprint 2 |
| Balancear esfuerzo técnico y funcional durante la planificación | Scrum Master | Sprint 2 |
| Documentar flujo de despliegue y versionamiento | DevOps | Sprint 2 |

---

##  Próximos pasos  
- Planificación del **Sprint 2** con foco en **observabilidad y calidad**.  
- Activar **métricas de cobertura y disponibilidad automáticas**.  
- Integrar **dashboard de monitoreo y alertas**.  
- Realizar **cierre formal del Sprint 1** con informe de valor entregado.


# Tablero del Proyecto
[Enlace al tablero en Jira](https://uniandes-team-2025.atlassian.net/jira/core/projects/MTG1/board?filter=&groupBy=status)

<hr>
<br>

# Video con evidencias
[Enlace al video en VoirceThread](https://voicethread.com/myvoice/thread/31802588/179994933)