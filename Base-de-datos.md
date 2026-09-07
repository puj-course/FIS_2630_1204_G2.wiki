# 🗄️ Base de datos

PostgreSQL 16. Cada tabla vive en su propio archivo dentro de [`db/ddl/`](../blob/develop/db/ddl), con su documentación detallada en el [README del esquema](../blob/develop/db/ddl/README.md).

---

## 📚 Las tablas

### Catálogo

| Tabla | Para qué |
|---|---|
| `unidades_medida` | Kilogramo, litro, unidad… con código, abreviatura y tipo |
| `ingredientes` | Insumos: stock, costo, proveedor, vencimiento |
| `categorias` | Categorías del menú, con el orden que define el administrador |
| `productos` | Platos y bebidas: precio, receta y estado |
| `precios_producto` | Historial de precios, con vigencia y motivo |

### Operación

| Tabla | Para qué |
|---|---|
| `pedidos` | Mesa, mesero, estado, totales y propina |
| `detalle_pedido` | Líneas del pedido |
| `movimientos_inventario` | Kardex de entradas y salidas, con el usuario responsable |
| `alerta_inventario` | Avisos por stock bajo |
| `pagos` | Cobro: descuento con motivo, propina y total pagado |

### Personas y espacio

| Tabla | Para qué |
|---|---|
| `usuarios` | Empleados, con rol, turno y estado |
| `roles` | `ADMIN`, `MESERO`, `CAJERO` |
| `tipos_documento` | Catálogo de tipos de documento |
| `clientes` | Clientes del restaurante |
| `mesas` | Número, capacidad, zona y código QR |
| `zonas` | Zonas del local |
| `estados_mesa` | Catálogo de estados de una mesa |

---

## ▶️ Cómo crear el esquema

```bash
createdb -U postgres gastroflow
cd db/ddl
```

El orden importa, porque hay llaves foráneas entre las tablas. Está detallado en el [README del esquema](../blob/develop/db/ddl/README.md).

Sobre una base **ya creada** no se ejecutan los `.ddl`: se aplican los scripts de [`db/migrations/`](../blob/develop/db/migrations) en orden numérico.

---

## 🛡️ Reglas que hace cumplir la base

No están en el código Java, están en el esquema, así que se cumplen escriba quien escriba:

- Un movimiento de inventario afecta **o** un producto **o** un ingrediente, nunca los dos ni ninguno.
- Si un pago lleva descuento, el motivo es **obligatorio**.
- `total_pagado` tiene que ser exactamente `subtotal + impuestos + propina − descuento`.
- Un pedido **no puede cobrarse dos veces**.
- Un producto no puede tener dos precios vigentes al mismo tiempo.
- Un ingrediente no puede quedarse sin unidad de medida, ni un producto sin categoría.

---

## 🔄 Estados de un producto

```
DISPONIBLE ⇄ AGOTADO      ← lo calcula el sistema según el stock de la receta

INACTIVO                  ← decisión del administrador; el sistema nunca lo toca
```

Un producto inactivo **no vuelve al menú** porque haya llegado mercancía. Esa es la diferencia con *agotado*.

Lo calculan las funciones de [`db/functions/hu28_disponibilidad.sql`](../blob/develop/db/functions/hu28_disponibilidad.sql).