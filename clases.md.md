# Clases

**VERSIÓN DECIDIDA EL VIERNES 20 DE FEBRERO:**

1. Jerarquía de Herencia: _Empleado_
     * **Clase: Empleado (Superclase)**
        * Atributos: `idEmpleado,nombre,sueldoBruto,activo  `
     * **Clase: Vendedor (Subclase)**
        * Atributos: `numeroVentas`
     * **Clase: Montador (Subclase)**
        * Atributos: (...)

2. Jerarquía de Herencia: Servicio
     * **Clase: Servicio (Superclase)**
        * Atributos: `idServicio,descripcion,activo`
     * **Clase: Articulo (Subclase)**
        * Atributos: `stock, precio`
     * **Clase: Montaje (Subclase)**
        * Atributos: `tiempoEstimado.`

3. Otras clases
     * **Clase: Cliente**
        * Atributos: `dni, nombre, apellido, teléfono,activo`
     * **Clase: Factura**
        * Atributos: `idFactura, fecha,importe`
     * **Clase: Descuento**
        * Atributos: `idDescuento, tipo/motivo, porcentaje`
