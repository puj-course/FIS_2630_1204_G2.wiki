# 🏗️ Arquitectura

---

## 🧱 Tecnologías

| Capa | Tecnología |
|---|---|
| Interfaz | JavaFX 21 (FXML + CSS) |
| Lógica | Java 21 |
| Persistencia | JDBC sobre PostgreSQL |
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

Tres capas, sin framework de por medio.

**Vista** — Archivos FXML con su controlador. Cada módulo se abre en su propia ventana desde el menú principal.

**Acceso a datos** — Clases DAO que hablan con PostgreSQL por JDBC. Toda consulta usa parámetros, nunca concatenación de texto.

**Base de datos** — Además de guardar, hace cumplir reglas de negocio con restricciones e índices. Un pago no puede registrar un total que no cuadre con la fórmula, y un pedido no puede cobrarse dos veces.

La lógica de disponibilidad de platos vive en **funciones almacenadas** de PostgreSQL, versionadas en `db/functions/`. La aplicación solo las invoca.

Las consultas pesadas corren en un hilo aparte para que la ventana no se congele, y la conexión tiene tiempos límite para no quedarse esperando indefinidamente si la base no responde.

---

## ⚙️ Configuración

La conexión se lee de variables de entorno:

| Variable | Valor por defecto |
|---|---|
| `GASTROFLOW_DB_URL` | `jdbc:postgresql://localhost:5432/gastroflow` |
| `GASTROFLOW_DB_USER` | `postgres` |
| `GASTROFLOW_DB_PASSWORD` | `postgres` |