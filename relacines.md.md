# RELACIONES

* Relación **Cliente - Factura**:
     * Tipo: Asociación N a 1 (Un cliente puede tener múltiples facturas).
     * Cardinalidad: Factura (0..*) <---> (1) Cliente.
* Relación **Vendedor - Factura**:
     * Tipo: Asociación 1 a N (Un vendedor genera muchas facturas).
     * Cardinalidad: Vendedor (1) <---> (0..*) Factura.
* Relación **M a N con Atributos: Línea de Factura**
* Relación Factura - Servicio:
     * Tipo: Asociación M a N.
     * Clase Asociación: Línea de factura.
     * Cardinalidad: Factura (1..*) <--- Línea de factura ---> (1..*) Servicio.
* Relación **M a N sin Atributos: Trabajo de Montaje**
* Relación **Montador - Montaje**:
     * Tipo: Asociación M a N pura (Un montador hace varios montajes, un montaje puede requerir varios montadores).
     * Cardinalidad: Montador (*) <---> (*) Montaje.
* Relación **Factura - Descuento**:
     * Tipo: Asociación N a 1. En particular, asociación navegada o dirigida. 
     * Cardinalidad: Factura (*) ---> (1) Descuento.



- M a N con atributos: Venta - Producto
- M a N sin atributos: Empleados - Servicio
- 1 a N: 
     - Almacén - Producto
     - Catálogo - Producto
     - Categoría - Producto
     - Cliente - Carrito
     - Carrito - Producto
     - Cliente - Servicio
     - Cliente - Venta
     - Cajero - Venta
     - Venta - Servicio
     - Venta - Pago
     - Venta - Factura (1 a 1)
     - Venta - LíneaVenta
     - Producto - LíneaVenta
     - Empleado - Factura
     - Cliente - Factura
     - Venta - Devolución (1 a 1)

RELACIONES DELICADAS: 
* Solo se puede dar de baja una marca si no quedan productos de esa marca en el stock. (llevar un contador en los atributos de marca)
* Asumimos que siempre va a haber empleados suficientes para realizar los servicios (en caso de que no hubiera un montador para un montaje por ejemplo, se avisaría que no se puede hacer el montaje. No va a pasar.) 
* Si se da de baja un descuento/vendedor/cliente, las facturas que ya se hayan hecho donde figuren éstos, no se ven afectadas. 

