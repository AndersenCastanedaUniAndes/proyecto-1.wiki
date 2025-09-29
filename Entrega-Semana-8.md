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
4. Ventas: Incrementar la satisfacción del cliente y garantizar el cumplimiento de ETA en ≥95% de los pedidos.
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
5. Soporte para canales web y móvil con BFF dedicados.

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

<hr>
<br>

## Historias de usuario detalladas del Sprint 1 del Proyecto 2 

Sprint 1 (8–21 oct 2025) – 2 semanas – Capacidad: ~35 pts
Objetivo: Funcionalidades críticas (Highest).

Historias de usuario detalladas: <br>

HU Highest:

- [MED-54](https://uniandes-team-2025.atlassian.net/browse/MED-54)
- [MED-61](https://uniandes-team-2025.atlassian.net/browse/MED-61)
- [MED-66](https://uniandes-team-2025.atlassian.net/browse/MED-66)
- [MED-67](https://uniandes-team-2025.atlassian.net/browse/MED-67)
- [MED-90](https://uniandes-team-2025.atlassian.net/browse/MED-90)
- [MED-142](https://uniandes-team-2025.atlassian.net/browse/MED-142)
- [MED-176](https://uniandes-team-2025.atlassian.net/browse/MED-176)
- [MED-177](https://uniandes-team-2025.atlassian.net/browse/MED-177)
- [MED-188](https://uniandes-team-2025.atlassian.net/browse/MED-188).

## Versión final del prototipo Web y Móvil

### Versión final prototipo Web 
- [Figma Versión Web](https://www.figma.com/make/NgcXkFFVN2eZMDDUZ1Qsrl/MediSupply--Web-?node-id=0-1&p=f&t=gPlClahbz2WtVhDR-0&fullscreen=1)

### Versión final prototipo móvil 
- [Figma Versión Mobil](https://www.figma.com/make/r2WNbHQ5oZVt5sUhx6bUcL/MediSupply--Movil-?node-id=0-1&p=f&fullscreen=1)

## Documentación técnica

### 🎨 Paleta de Colores
- **Primario (Acciones principales):**
  - Azul: `4682b4` (botones principales).
- **Secundario (Acciones alternativas):**
  - Verde: `#00c951` (confirmaciones, stock disponible).
  - Naranja: `#f54a00` (advertencias, stock en reservas).
  - Rojo: `#e7000b` (errores, stock agotado).
- **Neutros (fondo y texto):**
  - Blanco: `#ffffff` (fondo principal).
  - Gris claro: `#f3f4f6` (tablas, secciones).
  - Gris medio: `#6a7282` (texto secundario).
  - Negro: `#000000` (texto principal).

---

### 🖋 Tipografía
- **Fuente base:** `Apple Color Emoji, Segoe UI Emoji`.
- **Jerarquía de títulos:**
  - `h1`: 2rem – títulos principales.
  - `h2`: 1.5rem – títulos de sección.
  - `h3`: 1.25rem – subtítulos y encabezados de tabla.
  - `p`: 1rem – texto de párrafo y formularios.
- **Peso:**
  - `bold (700)` para títulos y botones.
  - `regular (400)` para párrafos.

---

### 📦 Componentes de UI

#### 1. **Botones**
- **Primario:** azul con texto blanco → acciones principales.
- **Secundario:** gris o verde → acciones de soporte.
- **Destructivo:** rojo → eliminar registros.
- Estilo: `rounded`, `px-4 py-2`, `hover:opacity-90`.

#### 2. **Inputs y Formularios**
- Bordes redondeados (`border rounded`).
- Espaciado uniforme (`p-2`).
- Placeholder gris medio.
- Estados:
  - **Normal:** borde gris claro.
  - **En foco:** borde azul.
  - **Error:** borde rojo + mensaje pequeño debajo.

#### 3. **Tablas**
- Fondo gris claro en cabecera.
- Bordes visibles (`border-collapse`).
- Filas alternadas en gris muy suave (`hover:bg-gray-50`).
- Columna de **acciones** con botones pequeños (`Inactivar`, `Eliminar`).

###$ 4. **Alertas / Mensajes**
- Verde → éxito (`Pedido creado exitosamente ✅`).
- Rojo → error (`Error al crear pedido ❌`).
- Amarillo → advertencia.

###$ 5. **Modal**
- Fondo semi-transparente negro.
- Caja blanca centrada con esquinas redondeadas.
- Botón de cierre en la esquina superior derecha.

---

### 🧩 Patrones de Diseño
- **Layout:**
  - `Header` fijo arriba.
  - `Sidebar` o menú (según necesidades).
- **Accesibilidad:**
  - Texto alternativo en imágenes.
  - Contraste alto en botones importantes.

---

### 📱 Responsividad
- **Mobile first.**
- `grid-cols-1` en pantallas pequeñas → todo en una columna.
- `md:grid-cols-2` o `lg:grid-cols-3` en escritorio.
- Botones y formularios ocupan `100%` en móvil.

---

### 📊 Iconografía
- Usar **Icons** (`https://lucide.dev/icons/`).

---

### 📑 Buenas Prácticas
1. Mantener consistencia en colores y tamaños.
2. Reutilizar componentes (`Clientes`, `CrearProducto`, `CrearPedido`).
3. Documentar nuevos componentes en este Design System.
4. Usar `Tailwind` o `MUI` para mantener uniformidad.

### Referencias
#### Web
![Web](https://github.com/user-attachments/assets/927abcdb-a613-4c02-99f9-3fe311423e42)

#### Móvil
![Móvil](https://github.com/user-attachments/assets/b1dd2800-e045-4971-8dd9-a79d835759fa)

<hr>
<br>

## Lecciones aprendidas Proyecto I 

* La iteración constante en los diseños fortaleció nuestro entendimiento del problema. Cada semana logramos refinar los artefactos, la visión de arquitectura, la estrategia de pruebas y, sobre todo, la definición y estimación de las historias de usuario.

* El prototipado de la aplicación fue la actividad que más aportó a la mejora de las historias de usuario, ya que permitió visualizar los flujos esperados, las entradas y salidas, y su impacto directo en las vistas funcionales y de datos. Además, nos ayudó a afinar las estimaciones.

* Los experimentos fueron fundamentales para reducir la incertidumbre en torno a las estrategias de implementación que necesitaremos en el Proyecto 2. Sin ellos, los sprints del próximo semestre estarían en riesgo, comprometiendo la posibilidad de cumplir con los atributos de arquitectura solicitados. Estos ejercicios también nos dieron confianza, ya que confirmaron que varias de nuestras decisiones son adecuadas para alcanzar el resultado esperado.

* Estamos convencidos de que el éxito del próximo semestre dependerá en gran medida de nuestra capacidad para trabajar en equipo, apoyándonos mutuamente y aprovechando las fortalezas individuales de cada integrante. La complementariedad de habilidades es nuestra mayor ventaja, y al unir esfuerzos podremos superar los retos y cumplir con las metas propuestas de manera más sólida y efectiva.

* La resiliencia y el enfoque en el propósito común fueron claves para afrontar la desintegración inicial del equipo. Aunque tomar decisiones difíciles representó un reto complejo, priorizar el avance permitió superar la situación y convertirla en una oportunidad de crecimiento y éxito

* Finalmente, identificamos que la semana de receso se debe aprovechar para adelantar tareas operativas que consumen tiempo y son indispensables para mantener la cadencia del proyecto. En particular, el aprovisionamiento de infraestructura y la configuración de los pipelines de integración y despliegue deben quedar listos para no retrasar las entregas.

## Video retrospectiva

[Retrospectiva](https://voicethread.com/myvoice/thread/31689237.)

<hr>
<br>

## Plan de trabajo y tablero
- [Seguimiento del proyecto](https://uniandes-team-2025.atlassian.net/jira/core/projects/MTG1/board?filter=&groupBy=status)

<br>

## Historias de Usuario Detalladas
- [Enlace al Backlog en Jira](https://uniandes-team-2025.atlassian.net/jira/core/projects/MED/board?filter=type%20%3D%20%22Historia%22%20AND%20status%20%3D%20%22Historias%20Seleccionadas%22&groupBy=priority)

<br>

### Plan de pruebas

- [Plan de pruebas](https://github.com/AndersenCastanedaUniAndes/proyecto-1/wiki/Plan-de-pruebas)

## Video con evidencias
- [Enlace a VoiceThread]()






