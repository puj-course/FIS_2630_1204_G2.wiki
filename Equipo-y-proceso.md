# 👥 Equipo y proceso

---

## 🧑‍💻 Roles

| Integrante | Rol | Responsabilidad |
|---|---|---|
| Mariana Niño | Scrum Master / Sprint Planner | Ceremonias del sprint y seguimiento del backlog |
| Gabriel Quiroga | Product Owner | Priorización de historias y criterios de aceptación |
| Samuel Zeudec | Configuration Manager | Control de versiones, ramas y estándares |
| Julian Parra | QA Lead | Pruebas y criterios de calidad |
| Nassin Suz | DevOps Engineer | Entornos y despliegue |

---

## 🔄 Metodología

El equipo trabaja con **Scrum**. El backlog se gestiona en issues de GitHub, agrupados por sprint, y cada historia de usuario tiene sus criterios de aceptación definidos antes de empezar a desarrollarla.

Las ceremonias del sprint —planeación, seguimiento diario, revisión y retrospectiva— quedan documentadas como issues, de manera que el avance del equipo sea consultable.

---

## 🌿 Manejo de ramas

```
main       versión estable
 └── develop      integración del trabajo del equipo
      └── feature/…    una rama por historia de usuario
```

Cada historia se desarrolla en su propia rama, que nace de `develop` y se fusiona ahí cuando está terminada. `main` guarda solo las versiones estables.

---

## 💬 Commits y pull requests

Los mensajes de commit describen qué se hizo y referencian el número del issue al que corresponden, de modo que el trabajo quede enlazado con la historia que lo motivó.

Los cambios entran a `develop` por pull request, revisado por un integrante distinto del autor. Antes de abrirlo, el código debe compilar y las pruebas deben pasar.

Los archivos generados —compilados, configuración de editores, dependencias descargadas— no se versionan.

---

## ✅ Definición de terminado

Una historia se considera terminada cuando cumple sus criterios de aceptación, el código está fusionado, la documentación correspondiente está actualizada y el QA Lead lo valida.

```
main            versión estable
 └── develop    integración del trabajo del equipo
      └── feature/…   una rama por historia de usuario
```

Cada historia nace de `develop` en su propia rama y muere al fusionarse:

```
feature/28-disponibilidad-platos
fix/72-menu-no-carga
```

Formato: `feature/` o `fix/`, número del issue, y tres o cuatro palabras.

---

## 💬 Commits

En español, describiendo qué se hizo. Uno por cambio con sentido propio, no uno gigante al final del día. Si cierra un issue, se agrega `Closes #NN` en el cuerpo y GitHub lo cierra solo al llegar a `main`.

```
Se hizo la creacion de la tabla pagos del issue HU-35

Closes #72
```

**Nunca se commitean:** archivos compilados (`target/`, `*.class`), carpetas de IDE (`.idea/`, `.vscode/`) ni `node_modules/`. Para eso está el `.gitignore`.

---

## 🔁 Pull requests

1. Traer `develop` y resolver los conflictos en tu rama, no en la de todos.
2. Que compile y que las pruebas pasen.
3. En la descripción: qué historia cierra, qué se hizo y cómo probarlo.
4. Lo revisa **otro integrante**, no el autor.
5. Fusionar y borrar la rama.

Un pull request de 30 archivos no lo revisa nadie de verdad. Mejor cinco de seis archivos.

---

## 📐 Convenciones

**Base de datos**

- Tablas en plural y minúscula: `movimientos_inventario`
- Llave primaria: `<tabla en singular>_id`
- Restricciones con nombre: `pk_`, `uq_`, `fk_`, `ck_`; índices con `ix_`
- Dinero en `NUMERIC(12,2)`, cantidades en `NUMERIC(12,4)` — la **misma** precisión en todas las tablas
- Estados como texto en mayúsculas validado con `CHECK`, nunca números

**Java**

- Una sola versión de Java y un solo paquete raíz en todo el repositorio
- `try-with-resources` para conexiones y consultas
- Consultas siempre con parámetros, nunca concatenando texto
- Nada de acceso a base de datos en el hilo de la interfaz

**Documentación**

- En el repositorio: lo que describe el código, al lado del código
- En la wiki: lo que el código no puede contar — decisiones, acuerdos, estado

Sin duplicar entre los dos, para que no se desincronicen.