# 🏗️ Arquitectura

---

## 🧱 Tecnologías

| Capa | Tecnología |
|---|---|
| Interfaz | JavaFX |
| Lógica | Java |
| Base de datos | PostgreSQL |
| Construcción | Maven |
| Pruebas | JUnit |
| Control de versiones | Git y GitHub |

---

## 🧩 Organización del sistema

El sistema está dividido en tres capas, cada una con una responsabilidad clara:

**Interfaz** — Las pantallas con las que trabaja el personal del restaurante. Cada módulo se abre por separado desde un menú principal, según el rol de quien lo use.

**Lógica de la aplicación** — Recibe lo que el usuario hace en pantalla, aplica las reglas del negocio y consulta o modifica la información.

**Base de datos** — Guarda la información y también hace cumplir parte de las reglas del negocio, de modo que no dependan únicamente de la aplicación.

---

## 📁 Estructura del repositorio

```text
FIS_2630_1204_G2/
├── app/          Punto de entrada, rutas, controladores y servicios
├── conf/         Configuración general y conexión a la base de datos
├── docs/         Documentación técnica del proyecto
├── scripts/      Automatización de instalación, ejecución y despliegue
├── src/          Modelos, utilidades, middleware y pruebas
├── temp/         Archivos temporales
├── LICENSE
└── README.md
```

---

## 🎯 Principios de diseño

- **Modular:** cada módulo funciona por separado, para poder agregar funcionalidad sin afectar lo existente.
- **Escalable:** el modelo de datos está pensado para crecer con nuevas funcionalidades.
- **Trazable:** los cambios importantes quedan registrados con su responsable y su fecha.