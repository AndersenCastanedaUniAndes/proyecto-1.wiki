# Configuración del ambiente de trabajo DevOps (55 puntos) 


## Parametrización de integración continua / despliegue continuo (10 puntos)
[Enlaces a Github actions yml]

## Sprint Backlog y asignación por integrante (10 puntos) 
[Enlace al tablero](https://uniandes-team-2025.atlassian.net/jira/software/projects/MS/boards/100/backlog)

## Commits / pullrequest (15 puntos)
[Commits](https://github.com/AndersenCastanedaUniAndes/proyecto-1/graphs/commit-activity)

[PR](https://github.com/AndersenCastanedaUniAndes/proyecto-1/pulls?q=is%3Apr+is%3Aopen%26%26closed+)

## Flujo de trabajo y estrategia de versionamiento (10 puntos)

### Flujo de Trabajo GitFlow:

| RAMA | DESCRIPCIÓN | USO |
|------|-------------|-----|
| master | Esta es la rama de producción. Contiene versiones estables, releases y listas para ser lanzadas de la aplicación móvil. | Solo se hace merge en esta rama de las funcionalidades completas después de haber sido probadas y revisadas. Cada commit en esta rama debe corresponder a una nueva versión de la aplicación que se puede liberar al público. Se recomienda proteger esta rama para evitar cambios accidentales. Esto puede incluir requerir revisiones de código antes de realizar merges. |
| develop | Esta rama es la cola de integración y desarrollo. Aquí se integran todas las funcionalidades en desarrollo y se preparan para su lanzamiento en la próxima versión. | Todas las ramas de características (feature/{ID_TAREA}) se mergean en esta rama una vez que están completas y probadas. Se realizan pruebas de integración en esta rama para asegurar que las nuevas funcionalidades funcionan bien juntas. Se debe mantener esta rama actualizada y las características deben ser fusionadas frecuentemente para evitar conflictos.|
| feature/{ID_TAREA} | Estas son las ramas de características específicas. Cada nueva funcionalidad o tarea se desarrolla en su propia rama, nombrada con el prefijo feature/ seguido de un identificador de tarea. | Una vez que la funcionalidad esté completa, se realiza un pull request (PR) hacia la rama dev para su revisión e integración. Es importante mantener estas ramas actualizadas con dev para evitar conflictos antes de fusionar.|



Como flujo de trabajo usamos GitFlow, con las ramas:
```
- master
   |___develop
         |______featureX
         |______featureY
```

Como estrategia de versionamiento se usan tags y release

## Ejecución de pruebas  (10 puntos)
[]()

<hr>
<br>

# Evidencias de avance semanal (15 puntos) 

## Burndown chart (5 puntos)


## Velocity chart (5 puntos) 


## Value chart (5 puntos) 

<hr>
<br>

# Tablero del Proyecto (15 puntos) 
[Enlace al tablero en Jira](https://uniandes-team-2025.atlassian.net/jira/core/projects/MTG1/board?filter=&groupBy=status)

<hr>
<br>

# Video con evidencias (15 puntos)
[Enlace al video en VoirceThread]()