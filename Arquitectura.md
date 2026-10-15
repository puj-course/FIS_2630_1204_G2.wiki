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

