# 🍽️ GastroFlow — Wiki del Proyecto

Bienvenido a la Wiki de **GastroFlow**, un sistema de escritorio para la gestión integral de restaurantes: inventario, menú digital, pedidos y caja. Proyecto de la asignatura **Fundamentos de Ingeniería de Software** de la Pontificia Universidad Javeriana.

Aquí encontrarás la documentación general del proyecto: arquitectura, modelo de datos, historias de usuario y organización del equipo.

---

## 🧭 Navegación rápida

| Página | Qué encontrarás |
|---|---|
| [🏗️ Arquitectura](Arquitectura) | Tecnologías, estructura del repositorio y decisiones de diseño |
| [🗄️ Base de datos](Base-de-datos) | Las tablas del sistema, cómo crearlas y las reglas que hace cumplir |
| [📋 Historias de usuario](Historias-de-usuario) | Qué se implementó de cada historia y dónde está en el código |
| [👥 Equipo y proceso](Equipo-y-proceso) | Roles, flujo de trabajo con Git y convenciones |
| [📖 Glosario](Glosario) | El vocabulario del dominio |

---

## 🚀 Inicio rápido

Para clonar, compilar y ejecutar el proyecto, la guía completa está en el repositorio:

👉 [**Instrucciones de instalación y ejecución en el README**](../blob/develop/README.md)

En resumen:

```bash
git clone https://github.com/puj-course/FIS_2630_1204_G2.git
cd FIS_2630_1204_G2/GastroFlow
mvn clean compile
mvn javafx:run
```

Requiere **JDK 21**, **Maven 3.9+** y **PostgreSQL 16** con el esquema cargado.

---

## 📊 Estado actual

| | |
|---|---|
| Historias implementadas | 7 — HU-04, HU-05, HU-07, HU-014, HU-28, HU-35, HU-39 |
| Módulos funcionando | Disponibilidad de platos · Menú del mesero · Caja |
| Tablas modeladas | 17 |
| Pruebas automatizadas | 19 |
| Integración a `develop` | ⚠️ pendiente |

> El trabajo del equipo está repartido en varias ramas sin integrar. Ver [Arquitectura](Arquitectura) para las decisiones que faltan antes de fusionar.

---

## 👥 Equipo

| Integrante | Rol | GitHub |
|---|---|---|
| Mariana Niño | Scrum Master / Sprint Planner | [@mariananvv16](https://github.com/mariananvv16) |
| Gabriel Quiroga | Product Owner | [@Quirogaaaa](https://github.com/Quirogaaaa) |
| Samuel Zeudec | Configuration Manager | [@szml-PUJ](https://github.com/szml-PUJ) |
| Julian Parra | QA Lead | [@JulianLeal12](https://github.com/JulianLeal12) |
| Nassin Suz | DevOps Engineer | [@zeuznnss](https://github.com/zeuznnss) |

**Docente:** Luis Gabriel Moreno Sandoval, PhD
