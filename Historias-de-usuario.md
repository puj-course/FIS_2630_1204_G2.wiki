# 📋 Historias de usuario

GastroFlow es un sistema de uso **interno**: lo opera el personal del restaurante. El cliente nunca interactúa con él, así que no existe un rol de cliente.

---

## 👤 Roles

| Rol | Alcance |
|---|---|
| **Administrador del restaurante** | Inventario, productos, ingredientes, recetas y configuración |
| **Mesero** | Mesas y pedidos |
| **Personal de cocina** | Comandas y preparación |
| **Cajero** | Precuentas, descuentos, pagos y cierre |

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

**Gestión de mesas**
Asocia cada pedido con su mesa y hace seguimiento del estado de la orden.

---

## 👨‍🍳 Personal de cocina

**Recepción de comandas**
Recibe los pedidos confirmados por el mesero y ve qué debe prepararse.

**Seguimiento de la preparación**
Marca el avance de cada plato y avisa cuando está listo para llevarlo a la mesa.

---

## 💳 Cajero

**Precuenta**
Consulta la cuenta de un pedido y revisa su detalle antes de cobrar.

**Propinas y descuentos**
Registra la propina voluntaria del cliente y aplica descuentos autorizados, siempre con el motivo correspondiente. El total se recalcula automáticamente.

**Cierre del pago**
Registra el valor final cobrado y cierra la cuenta del pedido.

---

## 🔜 Próximas historias

- Autenticación de usuarios
- Envío y recepción de comandas en cocina
- Notificación de platos listos
- Edición y cancelación de pedidos en curso
- Reportes de ventas e inventario