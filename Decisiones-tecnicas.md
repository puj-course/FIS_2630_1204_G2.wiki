# Decisiones técnicas

Las decisiones que dieron forma al proyecto, con el contexto en que se tomaron y lo que costaron. Esta página existe para que nadie tenga que adivinar por qué algo está hecho de cierta manera, ni repetir una discusión ya resuelta.

---

## JDBC en lugar de Spring Data JPA

**Decidido en el PR #172.**

El proyecto empezó con dos enfoques conviviendo: unos módulos usaban Spring Data JPA, con entidades anotadas e interfaces que extienden `JpaRepository`, y otros escribían SQL a mano con JDBC. Había que elegir uno.

Se escogió JDBC: más código que escribir, pero el SQL queda a la vista y es lo que el curso pide entender. Con Spring, el SQL lo genera el framework a partir del nombre del método y nunca se ve.

**Lo que costó.** Veinte clases quedaron escritas para Spring. En lugar de borrarlas —no eran trabajo propio— se excluyeron de la compilación en el `pom.xml` y salen de esa lista a medida que se migran. Es deuda técnica visible: hay clases en el repositorio que no se compilan.

---

## La receta de un plato en JSONB

Al modelar los productos, la receta se guardó como una columna JSONB dentro de `productos`, con la forma `[{"ingrediente_id": 1, "cantidad": 2}]`, en lugar de una tabla aparte.

La razón fue la velocidad de consulta: la receta siempre se lee completa, nunca por partes, y meterla en el mismo `SELECT` del producto evitaba un join en cada consulta del menú.

**Lo que costó.** En JSONB no hay integridad referencial: nada impide que la receta apunte a un ingrediente que ya no existe, y la base no lo detecta. Además apareció después `plato_insumo`, la versión normalizada, y hoy la receta está en dos lugares que nada sincroniza. Está abierto como pendiente.

---

## Contraseñas con SHA-256 y salt por usuario

Las contraseñas se guardan como `sha256$<salt>$<hash>`, donde el hash es SHA-256 de la concatenación del salt y la contraseña. El salt es distinto por usuario, de modo que dos personas con la misma contraseña no comparten hash.

Se eligió por el alcance del proyecto y por no agregar una dependencia externa.

**Lo que costó, y hay que decirlo.** SHA-256 no es un algoritmo pensado para contraseñas: está diseñado para ser rápido, y en contraseñas eso juega en contra, porque permite probar muchas por segundo. Lo correcto sería bcrypt o Argon2, que tienen un costo configurable.

El formato lleva el prefijo del algoritmo justamente para poder migrar: el código mira el prefijo y sabe qué algoritmo aplicar, así que se puede cambiar sin tocar las filas existentes.

---

## La comparación de contraseñas en tiempo constante

La verificación usa `MessageDigest.isEqual` y no `equals`. Un `equals` normal corta en el primer carácter distinto, y midiendo cuánto tarda la comparación se puede ir adivinando el hash carácter por carácter.

Por la misma razón, un usuario inexistente y una contraseña equivocada devuelven el mismo resultado: si fueran distintos, cualquiera podría averiguar qué códigos de empleado existen.

---

## El cálculo de disponibilidad en funciones almacenadas

Las cuatro funciones que deciden si un plato se puede preparar viven en PostgreSQL, no en Java.

Recalcular todo el catálogo desde Java significaría traer todos los productos y todos los ingredientes a memoria y recorrerlos. En la base es una sola sentencia que no mueve datos por la red. Además, cualquier cliente que se conecte después obtiene la misma regla sin reimplementarla.

**Lo que costó.** La lógica de negocio queda repartida entre dos lenguajes, es más difícil de probar y se versiona aparte del código. Es una decisión discutible.

---

## Pruebas de integración en lugar de unitarias con objetos simulados

Las pruebas del módulo de mesas corren contra una base PostgreSQL real, no contra objetos simulados.

Buena parte de las reglas del módulo —la capacidad frente a los comensales, el catálogo de estados— vive en el SQL y no en Java. Un objeto simulado devuelve lo que se le indique, así que no demostraría nada.

Lo validó un caso concreto: el defecto de que una mesa ocupada aceptaba una segunda asignación estaba en la cláusula `WHERE` de un `UPDATE`. Con un objeto simulado no habría salido nunca, porque un simulador no tiene `WHERE`.

Las pruebas que necesitan base se omiten solas cuando no hay una disponible, en lugar de fallar, para que quien compile sin base no vea el build en rojo.

---

## Estados como `CHECK` en unas tablas y como catálogo en otras

Es una inconsistencia reconocida, no una decisión deliberada. `productos.estado` usa una restricción `CHECK`; `estados_mesa` es una tabla de catálogo. Las dos formas funcionan y conviven porque no se acordó una convención al empezar.

El criterio que conviene aplicar de aquí en adelante: `CHECK` cuando el conjunto de valores es cerrado y lo decide el código; tabla de catálogo cuando el administrador puede agregar valores.

---

## Excluir clases de la compilación en lugar de borrarlas

Cuando `develop` dejó de compilar, veinte clases de Spring impedían la construcción. Se excluyeron en el `pom.xml` en vez de eliminarlas, porque no eran trabajo propio y borrarlas habría sido una decisión que no correspondía tomar de forma unilateral.

**Lo que costó.** El proyecto parece más completo de lo que está: hay clases en el repositorio que nadie compila.