# 📋 Historias de usuario

Backlog del proyecto en el [tablero de la organización](https://github.com/orgs/puj-course/projects). Cada historia tiene su issue, su rama y sus commits.

---

## ✅ Implementadas

### HU-04 — Modelo de datos de ingredientes
Catálogo de insumos con stock, costo, proveedor y vencimiento, más una tabla de unidades de medida para que no convivan «kg», «Kg» y «kilogramo» como tres cosas distintas.

📁 `db/ddl/ingredientes.ddl` · `db/ddl/unidades_medida.ddl`

### HU-05 — Modelo de datos de productos
Catálogo del menú con sus entidades asociadas: categorías administrables e historial de precios.

📁 `db/ddl/productos.ddl` · `db/ddl/categorias.ddl` · `db/ddl/precios_producto.ddl`

### HU-07 — Base de datos de pedidos
Estructura del pedido: mesa, mesero, estado, totales y datos de cancelación.

📁 `db/ddl/pedidos.ddl`

### HU-014 — Movimientos de inventario
Kardex de entradas y salidas. Cada movimiento queda asociado a un producto o a un ingrediente, y registra quién fue el responsable.

📁 `db/ddl/movimientos_inventario.ddl`

### HU-28 — Bloqueo automático de platos agotados
El sistema valida los ingredientes de cada receta y marca el plato como agotado cuando no alcanzan. Vuelve a disponible solo cuando hay stock. El mesero ve cuáles están agotados y no puede agregarlos.

📁 `db/functions/hu28_disponibilidad.sql` · `controller/DisponibilidadAdminController.java`

### HU-35 — Propinas y descuentos
El cajero registra propina voluntaria y descuentos con motivo obligatorio. El total se recalcula solo y queda registrado al cerrar el pago.

📁 `db/ddl/pagos.ddl` · `dao/PagoDAO.java` · `controller/CajeroPagoController.java`

### HU-39 — Menú digital por categorías
Menú organizado por categorías en el orden que define el administrador, con buscador por nombre y descripción que ignora tildes, filtro por categoría y opción de ocultar los agotados.

📁 `controller/MenuMeseroController.java` · `util/TextoBusqueda.java`

---

## 🧪 Pruebas

19 pruebas unitarias con JUnit 5 sobre el cálculo del total, las líneas del pedido y el buscador del menú.

```bash
cd GastroFlow
mvn test
```

📁 `GastroFlow/src/test/java/com/gastroflow/`

---

## 🔜 Pendientes

| | |
|---|---|
| Autenticación | Pantalla de login real; hoy la sesión de caja se pasa por propiedad del sistema |
| Registro de pedidos | El mesero arma el pedido y valida el inventario, pero todavía no lo guarda |
| Comandas a cocina | Sin empezar |
| Reportes | Sin empezar |