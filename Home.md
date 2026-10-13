# GastroFlow

Sistema de gestión para restaurantes. Centraliza el inventario, la administración del menú, la toma de pedidos y el cobro de cuentas, con el objetivo de reducir errores y dar visibilidad sobre la operación.

Proyecto del curso Fundamentos de Ingeniería de Software (FIS 2630), Pontificia Universidad Javeriana.

## Estado actual

| | |
|---|---|
| Módulos funcionales | 6 — mesas, menú y pedidos, cocina, pagos, inventario y acceso |
| Tablas en la base de datos | 25 |
| Paquetes de código | 11, con 91 archivos Java |
| Pruebas automatizadas | 19 |

## Navegación

| Página | Qué contiene |
|---|---|
| [Arquitectura](Arquitectura) | Tecnologías, capas y organización del código |
| [Base de datos](Base-de-datos) | Modelo de datos y decisiones de modelado |
| [Decisiones técnicas](Decisiones-tecnicas) | Por qué el proyecto está hecho así |
| [Glosario](Glosario) | Qué significa cada término del dominio |
| [Guía de uso](Guia-de-uso) | Qué puede hacer cada rol |
| [Equipo y proceso](Equipo-y-proceso) | Quién hace qué y cómo trabajamos |
| [Historias de usuario](Historias-de-usuario) | Formato y backlog |
| [Historial de sprints](Historial-de-sprints) | Qué se entregó en cada uno |
| [Problemas frecuentes](Problemas-frecuentes) | Qué hacer cuando algo falla |

Para instalar y ejecutar el proyecto, el [README del repositorio](../blob/develop/README.md) tiene las instrucciones.

## Dónde está cada cosa

La documentación que cambia junto con el código vive en el repositorio, no en este wiki, para que se revise en el mismo pull request que el cambio:

- `docs/architecture.md` y `docs/Diagramas.md` — arquitectura y diagramas
- `db/ddl/README.md` — esquema de base de datos y orden de instalación
- `docs/pruebas/` — casos de prueba y resultados
- `CONTRIBUTING.md` — reglas de colaboración

Este wiki contiene lo que no depende del código: decisiones, glosario, proceso e historial.