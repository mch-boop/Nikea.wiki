# DAOs
Los DAOs se sitúan en la capa de **Integración** y su responsabilidad es leer y escribir en los archivos **JSON**. Cada subsistema debe tener su propio DAO.

1. **`DAOCliente`**: Gestiona `clientes.json`. Se encarga de las **bajas del lado 1.**
2. **`DAOEmpleado`**: Gestiona `empleados.json`. 
3. **`DAOFactura`**: Gestiona `facturas.json`. 
4. **`DAOServicio`**: Gestiona `servicios.json` (incluyendo artículos y montajes).
5. **`DAODescuento`**: Gestiona `descuentos.json.`
6. **`DAOMarca`**: Gestiona `marca.json`.
7. **`DAOMontador-Montaje`**:  Gestiona idMontador, idMontaje 
8. **`DAOLineaFactura`**: Gestiona `lineaFactura.json`.
