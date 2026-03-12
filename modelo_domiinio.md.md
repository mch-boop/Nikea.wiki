# MODELO DE DOMINIO

##  SUSTANTIVOS

|         |         |              |            |
|-------------------|------------------|------------------------|---------------------|
| Cliente           | Servicio         | Consulta               | Construcción        |
| Reparación        | Envío            | Transporte             | Mueble              |
| Almacén           | Dormitorio       | Cocina                 | Baño                |
| Terraza           | Salón            | Comedor                | Exterior            |
| Empleado          | Fecha de envío   | Fecha de Garantía      | Devolución          |
| Compra            | Carrito de la compra | Venta               | Montaje             |
| Tamaño            | Descripción      | Cajero                 | Color               |
| Material          | Fecha de compra  | Usuario                | Precio              |
| Stock             | Tapicería        | Domicilio              | Constructor         |
| Reparador         | Transportista    | Destino                | Ticket              |
| ID usuario        | Descuento        | Factura                | Salario             |
| Importe           | Pago             | Activo                 | Registro cliente    |
| Baja producto     | ID trabajador    | DNI                    | Teléfono            |
| Catálogo          | Zona             | Envío                  | Producto            |
| Persona           | LíneaVenta       | Categoría              | Nombre              |
| Coste km          | IDProducto       | Nombre prod.           | IDServicio          |
| Observaciones     | Horas Estimadas  | Garantía               | Tipo reparación     |
| Herramientas especiales | Precio LíneaVenta | Distancia          | Cantidad            |

**Descartados**: Consulta, Envío, Compra, Montaje, Cajero, Ticket, Salario, Zona, Envío

**Acciones**: Registro cliente, Baja producto

## CLASES
|  |  |  |  |
|-------------------|------------------|------------------|------------------|
| Persona           | Cliente          | Empleado         | Cajero           |
| Transportista     | Montador         | Reparador        | Almacén          |
| Carrito           | Producto         | Mueble           | Tapicería        |
| Catálogo          | Categoría        | Cocina           | Baño             |
| Dormitorio        | Salón            | Comedor          | Terraza          |
| Exterior          | Servicio         | Montaje          | Reparación       |
| Transporte        | Venta            | Pago             | Factura          |
| LíneaVenta        | Devolución       |                  |                  |

**Clases principales:** Cliente, Empleado, Almacén, Carrito, Producto, Catálogo, Categoría , Servicio, Venta, Pago, Factura, LíneaVenta, Devolución

## Atributos
| Atributos           | Atributos           | Atributos               | Atributos           |
|--------------------|-------------------|------------------------|-------------------|
| DNI                | Nombre            | Teléfono               | Domicilio         |
| IDCliente          | IDEmpleado        | IDProducto             | Descripción/nombre producto |
| Precio             | Stock             | Color                  | Material           |
| Tamaño             | Fecha garantía    | IDServicio             | Fecha             |
| Precio             | Estado            | Observaciones          | Horas Estimadas    |
| Garantía           | Tipo rep.         | Herramientas especiales| Destino           |
| Coste km           | Distancia         | Cantidad               | Precio LíneaVenta  |
| Activo             |                   |                        |                   |

## MODELO DEL DOMINIO
### Jerarquía de herencia
* Persona
     * Empleado
         * Cajero
         * Transportista
         * Montador
         * Reparador
     * Cliente
* Servicio
     * Montaje
     * Reparación
     * Transporte
* Producto
     * Mueble
     * Tapicería
* Categoría
     * Cocina
     * Baño
     * Dormitorio
     * Salón
     * Comedor
     * Terraza
     * Exterior
* Catálogo
* Almacén
* Carrito
* Venta
* Pago
* Factura
* LíneaVenta

### **VERSIÓN DECIDIDA EL VIERNES 20 DE FEBRERO:**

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

