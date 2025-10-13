# Configuración del ambiente de trabajo DevOps

## Parametrización de integración continua / despliegue continuo
[Github Actions](https://github.com/AndersenCastanedaUniAndes/proyecto-1/actions)

## Sprint Backlog y asignación por integrante
[Enlace al tablero del sprint](https://uniandes-team-2025.atlassian.net/jira/software/projects/MS/boards/100/backlog)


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

---

<hr>
<br>

# Evidencias de avance semanal

## Calendario
![Calendario](https://github.com/user-attachments/assets/24bf3d81-a3b8-4141-a95c-1499f186f29b)

## Resumen
![Resumen](https://github.com/user-attachments/assets/f6bdf78b-1747-486b-9212-9d24dc47e09a)



## Burndown chart

<img width="1535" height="507" alt="image" src="https://github.com/user-attachments/assets/af502656-7398-438f-a0c9-b7f84cae71ac" />

[Link](https://uniandes-my.sharepoint.com/:x:/r/personal/p_diazp_uniandes_edu_co/Documents/proyectoIntegrador2/[Book.xlsx](https://uniandes-my.sharepoint.com/:x:/r/personal/p_diazp_uniandes_edu_co/Documents/proyectoIntegrador2/Book.xlsx?d=w7ecff9ed4d324c3a9b172397fad2132d&csf=1&web=1&e=GwqurC)?d=w7ecff9ed4d324c3a9b172397fad2132d&csf=1&web=1&e=GwqurC)

## Velocity chart

<img width="1466" height="552" alt="image" src="https://github.com/user-attachments/assets/5b592d5d-5622-4e1a-955e-73cb5ace9a03" />


[Link](https://uniandes-my.sharepoint.com/:x:/r/personal/p_diazp_uniandes_edu_co/Documents/proyectoIntegrador2/[Book.xlsx](https://uniandes-my.sharepoint.com/:x:/r/personal/p_diazp_uniandes_edu_co/Documents/proyectoIntegrador2/Book.xlsx?d=w7ecff9ed4d324c3a9b172397fad2132d&csf=1&web=1&e=GwqurC)?d=w7ecff9ed4d324c3a9b172397fad2132d&csf=1&web=1&e=GwqurC)

## Value chart

[Link](https://uniandes-my.sharepoint.com/:x:/r/personal/p_diazp_uniandes_edu_co/Documents/proyectoIntegrador2/[Book.xlsx](https://uniandes-my.sharepoint.com/:x:/r/personal/p_diazp_uniandes_edu_co/Documents/proyectoIntegrador2/Book.xlsx?d=w7ecff9ed4d324c3a9b172397fad2132d&csf=1&web=1&e=GwqurC)?d=w7ecff9ed4d324c3a9b172397fad2132d&csf=1&web=1&e=GwqurC)

<hr>
<br>

# Tablero del Proyecto
[Enlace al tablero en Jira](https://uniandes-team-2025.atlassian.net/jira/core/projects/MTG1/board?filter=&groupBy=status)

<hr>
<br>

# Video con evidencias
[Enlace al video en VoirceThread]()