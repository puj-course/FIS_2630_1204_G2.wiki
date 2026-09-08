# 📋 Historias de usuario

Lo que el sistema permite hacer, según quién lo use.

---

## 🧑‍🍳 Administrador del restaurante

**Gestión del catálogo**
Registra y organiza los productos del menú, sus categorías y sus precios, y define la receta de cada plato: qué ingredientes lleva y en qué cantidad.

**Control del inventario**
Mantiene el registro de los insumos con su stock, su costo y su unidad de medida, y lleva la trazabilidad de cada entrada y salida.

**Disponibilidad automática de platos**
El sistema identifica los platos que no se pueden preparar por falta de ingredientes y los marca como agotados, para que no se registren pedidos de algo que no hay. Cuando vuelve a haber insumos, el plato se habilita solo.

---

## 🙋 Mesero

**Consulta del menú**
Ve el menú organizado por categorías, con el nombre, el precio y la disponibilidad de cada producto, y puede buscar dentro de él para encontrar lo que necesita rápido.

**Toma de pedidos**
Selecciona productos y los agrega al pedido. Los platos agotados no se pueden seleccionar, y antes de confirmar el sistema verifica que haya inventario para todo el pedido.

---

## 💳 Cajero

**Cobro de cuentas**
Consulta la cuenta de un pedido y ve su detalle antes de cobrar.

**Propinas y descuentos**
Registra la propina voluntaria del cliente y aplica descuentos autorizados, siempre con el motivo correspondiente. El total se recalcula automáticamente y queda registrado al cerrar el pago.

---

## 🔜 Próximas historias

- Autenticación de usuarios
- Envío de comandas a cocina
- Notificación de platos listos
- Edición y cancelación de pedidos en curso
- Reportes de ventas e inventario