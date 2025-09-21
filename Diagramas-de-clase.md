## Diagramas de clase 

### Inventario

<img width="458" height="586" alt="image" src="https://github.com/user-attachments/assets/901aecc7-29ec-43ea-b823-4841d9894e3b" />

- Explicación

> Inventario: Representa la vista global (totales, métricas). <br>
> Producto: Contiene los detalles como SKU, nombre, lote, stock, categoría, valor unitario y estado.<br>
> EstadoProducto: Enum para indicar si está Disponible, Con existencias bajas o Agotado.<br>
> Proveedor: Relación de cada producto con su proveedor.<br>
> Bodega: Un producto puede estar en múltiples bodegas, por eso la relación es de muchos a muchos.<br>

### Proveedor

<img width="473" height="316" alt="image" src="https://github.com/user-attachments/assets/d90e6942-ce8a-4e38-96d4-2caa602bc9eb" />

- Explicación

> Proveedor: Contiene idProveedor, nombre, correoElectronico, fechaRegistro y estado.<br>
> EstadoProveedor: Enum con estados posibles (Activo o Inactivo).<br>
> Relaciones:<br>
> Un Proveedor puede abastecer múltiples Productos.<br>
> Puede estar relacionado con uno o varios Inventarios, dependiendo de la gestión de stock.<br>

### Vendedor

<img width="399" height="316" alt="image" src="https://github.com/user-attachments/assets/11c0fa8e-0b40-46bf-bf9d-2d6e6f8274b7" />

- Explicación

> Vendedor: Contiene los atributos visibles en la interfaz: idVendedor, nombre, correoElectronico, fechaRegistro, estado.<br>
> EstadoVendedor: Enumeración con los estados posibles (Activo, Inactivo).<br>
> Venta: Representa las ventas que puede realizar un vendedor, lo cual es una relación lógica en un sistema de distribución.<br>
> Un Vendedor puede estar relacionado con muchas Ventas.<br>

### Planes de Venta

<img width="349" height="332" alt="image" src="https://github.com/user-attachments/assets/7882bd0b-9cbd-416e-99f3-8c7078956ffc" />

- Explicación

> PlanDeVenta: Representa el plan con atributos como idPlan, nombre, periodo (mensual, trimestral, etc.), fechaCreacion, valorObjetivo y estado.<br>
> EstadoPlan: Enumeración que refleja el estado del plan (Activo, Completado, Inactivo).<br>
> Vendedor: Entidad que puede estar asignada a un plan.<br>
> Un PlanDeVenta puede tener varios Vendedores asignados.<br>

### Informes de Ventas

<img width="518" height="588" alt="image" src="https://github.com/user-attachments/assets/946ea198-953b-487f-abbf-242e00fcbd8b" />

InformeVentas: Representa el reporte generado. Incluye filtros (fechaInicial, fechaFinal, vendedor) y métricas (totalVentas, valorTotal, comisiones, promedioVenta, clientesUnicos, productosVendidos). <br>

- Explicación:
> Vendedor: Asociado al informe, ya que los reportes pueden generarse por vendedor.<br>
> Venta: Cada transacción incluida en el informe.<br>
> Cliente: Relacionado con la venta (para calcular clientes únicos).<br>
> Producto: Relacionado con cada venta (para calcular unidades y valor total).<br>

### Programación de Rutas

<img width="592" height="414" alt="image" src="https://github.com/user-attachments/assets/3e631d85-9524-4c05-b071-71e30d4b023d" />

- Explicación:

> RutaEntrega: Representa cada ruta registrada. Incluye estado (Planificada, En Progreso, Completada), distancia total, tiempo, fecha de inicio y creación. <br>
> Conductor: Persona asignada a la ruta. <br>
> Vehículo: Asociado a la ruta con su tipo, placa y capacidad. <br>
> Entrega: Representa las entregas dentro de una ruta. <br>
