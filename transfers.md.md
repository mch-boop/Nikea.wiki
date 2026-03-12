# Transfers

- **TCliente:** Transportar el estado del cliente `dni, nombre, apellido, telefono, activo`
- **TEmpleado / TVendedor / TMontador:** `idEmpleado, nombre, sueldoBruto,` y los específicos `numeroVentas/especialidad`
- **TFactura:** Contiene los datos básicos `idFactura, fecha, importe.` _Importante_: Para gestionar la relación M:N, el TFactura debe contener una lista de **TLineaFactura**.

- **TLineaFactura:** Contiene `idServicio, cantidad, precioEnVenta`
- **TServicio / TArticulo / TMontaje:** `idServicio, descripcion, stock, precioActual, tiempoEstimado`
- **TDescuento:** `idDescuento, nombre, porcentaje, activo`
- **TMarca:** `idMarca, artículos (listado productos)`