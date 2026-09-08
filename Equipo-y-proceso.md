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

## 💬 Commits

Los mensajes describen qué se hizo y referencian el número del issue al que corresponden, para que el trabajo quede enlazado con la historia que lo motivó.

---

## ✅ Definición de terminado

Una historia se considera terminada cuando cumple sus criterios de aceptación, el trabajo está integrado en el repositorio y la documentación correspondiente está al día.