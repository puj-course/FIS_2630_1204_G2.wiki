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
FIS_2630_1204_G2/
├── .github/
│   ├── workflows/
│   │   └── ci.yml
│   └── pull_request_template.md
├── .mvn/
│   └── wrapper/
├── db/
│   ├── ddl/
│   ├── functions/
│   └── migrations/
├── docs/
│   ├── Imagenes/
│   ├── database/
│   └── pruebas/
├── scripts/
│   └── setup.sh
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   ├── ConexionBD/
│   │   │   ├── controller/
│   │   │   ├── dao/
│   │   │   ├── dto/
│   │   │   ├── entity/
│   │   │   ├── enums/
│   │   │   ├── exceptions/
│   │   │   ├── repository/
│   │   │   ├── service/
│   │   │   ├── session/
│   │   │   ├── util/
│   │   │   └── Main.java
│   │   └── resources/
│   │       ├── css/
│   │       └── views/
│   └── test/
│       └── java/
│           ├── dto/
│           ├── repository/
│           └── util/
├── .gitattributes
├── .gitignore
├── BOILERPLATE_template.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── mvnw
├── mvnw.cmd
└── pom.xml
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