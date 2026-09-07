# 🏗️ Arquitectura

---

## 🧱 Tecnologías

| Capa | Tecnología |
|---|---|
| Interfaz | JavaFX 21 (FXML + CSS) |
| Lógica | Java 21 |
| Persistencia | JDBC directo sobre PostgreSQL |
| Base de datos | PostgreSQL 16 |
| Construcción | Maven |
| Pruebas | JUnit 5 |

---

## 📁 Estructura del repositorio

```text
FIS_2630_1204_G2/
├── GastroFlow/          Aplicación de escritorio
│   └── src/main/java/com/gastroflow/
│       ├── Main.java        Menú principal
│       ├── controller/      Controladores de las vistas
│       ├── dao/             Acceso a datos
│       ├── model/           Modelos de dominio
│       ├── database/        Conexión a PostgreSQL
│       └── util/            Utilidades
│
└── db/
    ├── ddl/             Una tabla por archivo
    ├── functions/       Funciones almacenadas
    └── migrations/      Cambios sobre bases ya creadas
```

---

## 🧩 Cómo está organizada la aplicación

Tres capas, sin framework de por medio:

**Vista** — Archivos FXML con su controlador. Cada módulo abre en su propia ventana desde el menú principal.

**Acceso a datos** — Clases DAO que hablan con PostgreSQL por JDBC. Toda consulta usa parámetros, nunca concatenación.

**Base de datos** — Además de guardar, hace cumplir reglas de negocio con restricciones e índices. Por ejemplo, un pago no puede registrar un total que no cuadre con la fórmula, y un pedido no puede cobrarse dos veces.

La lógica de disponibilidad de platos (HU-28) vive en **funciones almacenadas** de PostgreSQL, versionadas en `db/functions/`. El Java solo las invoca.

---

## ⚙️ Configuración

La conexión se lee de variables de entorno:

| Variable | Valor por defecto |
|---|---|
| `GASTROFLOW_DB_URL` | `jdbc:postgresql://localhost:5432/gastroflow` |
| `GASTROFLOW_DB_USER` | `postgres` |
| `GASTROFLOW_DB_PASSWORD` | `postgres` |

---

## 🔀 Decisiones pendientes

Estas quedaron abiertas y hay que resolverlas en reunión de equipo antes de integrar a `develop`:

| Decisión | Situación |
|---|---|
| **Stack único** | Hay implementaciones en JavaFX + JDBC y en Spring Boot + JPA, con tres versiones de Java (17, 21, 25). Hay que escoger una |
| **Líneas del pedido** | Una rama las guarda en `pedidos.productos` (JSONB) y otra en una tabla `detalle_pedido`. Solo puede quedar una |
| **Convención de nombres** | Conviven `producto_id` con `id_usuario`, y `fecha_creacion` con `created_at` |
| **Dónde vive la lógica** | En funciones de PostgreSQL o en clases de servicio en Java |

Al resolverlas, anotar aquí qué se decidió y por qué.