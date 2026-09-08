# 🏗️ Arquitectura

---

## 🧱 Tecnologías

| Capa | Tecnología |
|---|---|
| Interfaz | JavaFX (FXML + CSS) |
| Lógica | Java |
| Persistencia | JDBC sobre PostgreSQL |
| Base de datos | PostgreSQL |
| Construcción | Maven |
| Pruebas | JUnit |

---

## 📁 Estructura del repositorio

```text
FIS_2630_1204_G2/
├── app/
│   ├── index.js              Punto de entrada principal de la aplicación
│   ├── package.json          Dependencias, scripts y configuración
│   ├── routes/               Rutas o endpoints principales
│   ├── controllers/          Lógica que procesa las solicitudes
│   └── services/             Lógica de negocio y servicios reutilizables
│
├── conf/
│   ├── config.json           Parámetros generales de configuración
│   └── database.js           Configuración de la conexión con la base de datos
│
├── docs/
│   ├── architecture.md       Arquitectura general del sistema
│   ├── api.md                Endpoints, parámetros y respuestas
│   ├── installation.md       Cómo instalar y configurar el proyecto
│   └── user_guide.md         Guía básica de uso
│
├── scripts/
│   ├── setup.sh              Instalación y configuración inicial
│   ├── start.sh              Inicio de la aplicación
│   ├── test.sh               Ejecución de las pruebas
│   └── deploy.sh             Tareas de despliegue
│
├── src/
│   ├── models/               Estructuras y modelos de datos
│   ├── utils/                Funciones auxiliares reutilizables
│   ├── middleware/           Funciones previas o posteriores a una solicitud
│   └── tests/                Pruebas unitarias y de integración
│
├── temp/                     Archivos temporales generados en ejecución
│
├── BOILERPLATE_template.md   Explicación de la estructura base
├── LICENSE                   Licencia del proyecto
└── README.md                 Descripción, instalación y uso
```

---

## 🧩 Cómo está organizada la aplicación

Tres capas, sin framework de por medio.

**Vista** — Archivos FXML con su controlador. Cada módulo se abre en su propia ventana desde el menú principal.

**Acceso a datos** — Clases DAO que hablan con PostgreSQL por JDBC. Toda consulta usa parámetros, nunca concatenación de texto.

**Base de datos** — Además de guardar, hace cumplir reglas de negocio con restricciones e índices. Un pago no puede registrar un total que no cuadre con la fórmula, y un pedido no puede cobrarse dos veces.

Las consultas pesadas corren en un hilo aparte para que la ventana no se congele, y la conexión tiene tiempos límite para no quedarse esperando indefinidamente si la base no responde.