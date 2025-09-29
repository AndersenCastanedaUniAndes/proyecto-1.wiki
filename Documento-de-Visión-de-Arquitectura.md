# Visión de Arquitectura
## Problema de Negocio
MediSupply enfrenta retos críticos en la gestión integral de compras, inventarios, logística,
ventas y clientes en un entorno regional. Las operaciones actuales carecen de integración
en tiempo real, dificultando la trazabilidad de productos, el cumplimiento de regulaciones
y la optimización de recursos en picos de demanda. Esto genera pérdidas por caducidad,
sobrecostos logísticos, incumplimientos de SLA y disminución en la satisfacción del
cliente.

## Objetivos de los Stakeholders
1. Dirección General: Aumentar ingresos ≥10% anual y expandirse regionalmente con operaciones escalables.
2. Operaciones y Logística: Mejorar la eficiencia de rutas y disminuir costos operativos en ≥20%.
3. Compras: Garantizar disponibilidad de insumos críticos con procesos optimizados y trazables.
4. Ventas: Incrementar la satisfacción del cliente y garantizar cumplimiento de ETA en ≥95% de los pedidos.
5. Cumplimiento/Regulatorio: Mantener conformidad con normativas sanitarias y fiscales de cada país.
6. TI: Asegurar disponibilidad ≥99.95%, escalabilidad y mantenimiento eficiente del sistema.

## Riesgos Identificados
1. Calidad de datos insuficiente o dispersión de la información entre países.
2. Incapacidad de escalar en picos sanitarios (100→400 pedidos/min).
3. Latencia elevada en operaciones transfronterizas que afecte la promesa de entrega.
4. Integraciones regulatorias complejas y heterogéneas por país.
5. Vulnerabilidades de seguridad y cumplimiento de auditoría en tiempo real.
6. Resistencia al cambio y curva de adopción tecnológica en usuarios internos.

## Restricciones
### Restricciones de Negocio
1. Cumplimiento obligatorio de normativas sanitarias, fiscales y de trazabilidad en cada país.
2. Disponibilidad del servicio ≥99.95% para operaciones críticas.
3. Procesamiento de picos de demanda estacional sin degradar la experiencia del usuario.
4. Control de costos de infraestructura y licenciamiento para mantener rentabilidad.

### Restricciones de Tecnología
1. Uso de arquitectura modular basada en microservicios y APIs first.
2. Despliegue en nube pública con configuración multi-AZ y escalabilidad horizontal.
3. Cumplimiento de estándares de seguridad (MFA, cifrado TLS/KMS, RBAC).
4. Integración con sistemas IoT, pasarelas de pago y entes regulatorios.
5. Soporte para canales Web y Móvil con BFF dedicados.

## Esfuerzo Estimado para Construcción
El desarrollo completo de la solución se estima en 16 semanas, divididas en fases: 2 semanas para PoCs y arquitectura base, 4 semanas para MVP de dominios principales, 4 semanas para módulos de compras, logística y seguridad, 4 semanas para integraciones y recomendaciones, y 2 semanas para pruebas end-to-end, endurecimiento y despliegue productivo.

- Equipo estimado:
    - 1 Arquitecto
    - 4 Desarrolladores Backend
    - 2 Frontend
    - 2 Mobile,
    - 2 QA
    - 1 DevOps
    - 1 Analista de Negocio.

- Carga total aproximada: 280 horas-hombre.
- Carga total aproximada equipo: 840 horas (3 integrantes)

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
