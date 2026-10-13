# Arquitectura

GastroFlow es una aplicación de escritorio que se conecta a una base de datos compartida. Varias estaciones de trabajo —la del mesero, la de cocina, la del cajero— se conectan a la misma base.

## Tecnologías

| Componente | Tecnología |
|---|---|
| Interfaz | JavaFX 21, con vistas en FXML y hojas de estilo CSS |
| Lógica | Java 21 |
| Acceso a datos | JDBC directo, sin framework de persistencia |
| Base de datos | PostgreSQL 16 |
| Construcción | Maven |
| Pruebas | JUnit 5 |
| Control de versiones | Git y GitHub |

## Capas

El código está organizado en cinco capas, y cada una solo habla con la siguiente:

| Capa | Paquete | Responsabilidad |
|---|---|---|
| Vista | `resources/views`, `resources/css` | Qué se ve. Sin lógica. |
| Controlador | `controller` | Recoge la interacción y actualiza la vista. |
| Servicio | `service` | Las reglas de negocio. |
| Repositorio | `repository`, `dao` | Las consultas SQL. Es el único que habla con la base. |
| Modelo | `entity`, `dto` | Los datos. |

Toda conexión a la base de datos pasa por `ConexionBD`. Ningún otro punto del código abre una conexión por su cuenta.

## Organización del código

```
src/main/java/
├── Main.java            punto de entrada y navegación por rol
├── ConexionBD/          conexión única a la base de datos
├── controller/          8 controladores, uno por pantalla
├── service/             11 servicios con las reglas de negocio
├── repository/          23 repositorios con las consultas SQL
├── dao/                 3 clases de acceso a datos
├── entity/              25 entidades del dominio
├── dto/                 4 objetos de transferencia
├── enums/               5 enumeraciones
├── exceptions/          9 excepciones propias
├── session/             sesión del usuario autenticado
└── util/                utilidades

src/main/resources/
├── views/               6 vistas en FXML
└── css/                 hojas de estilo

db/
├── ddl/                 definición de las 25 tablas
├── functions/           funciones almacenadas y datos de prueba
└── migrations/          cambios sobre bases ya creadas

scripts/setup.sh         instalación de la base desde cero
docs/                    documentación técnica y diagramas
```

## Módulos

| Módulo | Pantalla | Rol |
|---|---|---|
| Acceso al sistema | `login.fxml` | Todos |
| Mapa de salón | `MapaSalon.fxml` | Mesero |
| Menú y pedidos | `menu-mesero.fxml` | Mesero |
| Tablero de comandas | `cocina-view.fxml` | Cocina |
| Pago de cuentas | `cajero-pago-view.fxml` | Cajero |
| Disponibilidad e inventario | `admin-disponibilidad.fxml` | Administrador |

Al iniciar sesión, el sistema muestra únicamente los módulos del rol del usuario.

## Principios de diseño

**Modular.** Cada módulo se abre como una ventana independiente, de modo que agregar uno no obliga a tocar los demás.

**La base de datos valida.** Las reglas que pueden expresarse como restricción —capacidad de una mesa, coherencia de un total, estados admitidos— viven en el esquema y no solo en Java. Así se cumplen aunque el dato llegue por otro camino.

**Una sola puerta a los datos.** Las consultas SQL están en los repositorios y la conexión en un único punto, para que un cambio en la base no se tenga que rastrear por todo el código.

Los diagramas de arquitectura están en [`docs/Diagramas.md`](../blob/develop/docs/Diagramas.md).