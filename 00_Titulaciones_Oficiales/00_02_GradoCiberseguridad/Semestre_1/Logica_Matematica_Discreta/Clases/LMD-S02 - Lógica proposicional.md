---
asignatura: Lógica y Matemática Discreta
codigo: 02GCIB
tipo: clase
sesion: 2
fecha: 2026-11-03
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
material: "[[TEMA1corto_LMD.pdf]]"
tema: 1
tags: [LMD, clase, logica-proposicional, conectores, equivalencias]
---

# LMD · Sesión 2 — Conectores lógicos y equivalencias

> [!info] Datos de la sesión
> **Profesora:** Inma Garcés Andrés · igarcesa@professor.universidadviu.com
> **Material:** [[TEMA1corto_LMD.pdf]] (conectores lógicos) · **Tema:** [[LMD-T1 - Lógica proposicional]]
> **Fecha:** tomada del [[LMD-S01 - Tutoría inicial#4. Calendario de sesiones síncronas|calendario]] (S2 = 03/11/2026). Cámbiala si fue otro día.

> [!tip] Cómo leer esta nota
> He contrastado tus apuntes con las diapositivas. Las **correcciones** van en callouts `[!warning]`. Lo que añado yo y **no** lo dijo la profesora lleva la marca *(añadido)*. La teoría ordenada (definiciones, tablas, leyes) está en [[LMD-T1 - Lógica proposicional]]; aquí queda lo que pasó en clase.

---

## Qué se vio

### 1. Cuestionario de repaso (inicio de clase)

La profesora empezó con un test para repasar [[LMD-T1 - Lógica proposicional#1.1 Proposiciones lógicas|1.1]] y la conjunción y disyunción. Apuntaste las opciones pero no cuál era la correcta; las respuestas están **deducidas de las definiciones** del Tema 1.

| Pregunta | Respuesta | Por qué las otras no |
|---|---|---|
| ¿Qué es una proposición lógica? | **Afirmación a la que se le puede asignar V/F** | «Frase con incógnita abierta» es un predicado; «orden, ruego o pregunta» no afirma nada; la paradoja no admite ningún valor coherente. |
| Una tautología es… | **Siempre verdadera** | «Siempre falsa» es la contradicción; «a veces falsa» es contingente. |
| Una proposición contingente… | **Puede variar** (según el contexto) | «Siempre verdadera / falsa» son tautología / contradicción. |
| Una proposición contradictoria es… | **Siempre falsa** | La «doble negación» es una ley, no un tipo. |
| ¿Cuándo es verdadera $p \land q$? | **Ambas verdaderas** | Con una sola verdadera ya es F. |
| ¿Cuándo es falsa $p \lor q$? | **Ambas falsas** | Con una sola verdadera ya es V. |

### 2. Conjunción $\land$ y disyunción $\lor$

- **Conjunción** («y»): verdadera **solo si ambas** lo son. → [[LMD-T1 - Lógica proposicional#1.2.1 Conjunción|1.2.1]]
- **Disyunción** («o»): verdadera si **alguna** lo es, **o ambas** (o inclusivo). → [[LMD-T1 - Lógica proposicional#1.2.2 Disyunción|1.2.2]]
- El método para cada ejemplo: **separar el enunciado en sus dos partes**, valorar cada una y aplicar la tabla.

| Enunciado | $p$ | $q$ | $p \land q$ | $p \lor q$ |
|---|:-:|:-:|:-:|:-:|
| 6 es par ($p$) y positivo ($q$) | V | V | **V** | V |
| −3 es impar ($p$) y positivo ($q$) | V | F | F | V |
| 5 es negativo ($p$) y primo ($q$) | F | V | F | V |
| 14 es impar ($p$) y negativo ($q$) | F | F | F | F |
| $f(x)=x^2$ es continua ($p$) y diferenciable ($q$) | V | V | **V** | V |
| $f(x)=\lvert x \rvert$ es continua ($p$) y diferenciable ($q$) | V | F | F | **V** |
| 6 es par ($p$) y 9 es primo ($q$) | V | F | F | V |
| El Sol gira alrededor de la Tierra ($p$) y $1 < 0$ ($q$) | F | F | F | **F** |

> [!warning] Dos correcciones a tus apuntes
> - «−3 es impar y positivo»: escribiste «solo una de las partes: positivo». Es al revés: **«impar» es la parte verdadera** y **«positivo» es la falsa** (−3 no es positivo). Resultado F, que era lo que tenías.
> - «6 es par y positivo»: «ambas positivas» debería ser **«ambas verdaderas»**. Positivo/negativo es una propiedad del número; V/F es el valor de verdad de la afirmación.

Las dos funciones del ejemplo:

```graph
bounds: [-3, 5, 4, -2]
elements:
  - type: functiongraph
    def: ["f:x**2"]
  - type: point
    def: [1, 1]
    att:
      name: "(1, 1)"
  - type: line
    def: [[0, -1], [2, 3]]
    att:
      strokeColor: "#e74c3c"
```

> [!example] Lectura esperada del gráfico
> La parábola $x^2$ es una curva suave, sin saltos ni picos. La recta roja es la **tangente en $(1,1)$**, de pendiente $f'(1) = 2$ (ecuación $y = 2x - 1$). Como en cualquier punto existe una única tangente, $x^2$ es **continua y diferenciable** → $p \land q$ es V.

```graph
bounds: [-4, 4, 4, -2]
elements:
  - type: functiongraph
    def: ["f:abs(x)"]
  - type: line
    def: [[-3, -3], [3, 3]]
    att:
      strokeColor: "#999999"
  - type: line
    def: [[-3, 3], [3, -3]]
    att:
      strokeColor: "#999999"
  - type: point
    def: [0, 0]
    att:
      name: "(0, 0)"
```

> [!example] Lectura esperada del gráfico
> $\lvert x \rvert$ es la **V** formada por la parte superior de las dos rectas grises: $y = -x$ a la izquierda (pendiente $-1$) y $y = x$ a la derecha (pendiente $+1$). Se une sin saltos en $(0,0)$ (continua), pero las dos pendientes laterales **no coinciden**, así que en 0 no hay una única tangente (no diferenciable) → $p \land q$ es F y $p \lor q$ es V.

> [!warning] Matices sobre tu explicación de $\lvert x \rvert$
> - No se convierte «en una recta»: son **dos semirrectas** que forman una V. Y no es que el valor absoluto «vuelva positiva cualquier función»: la hace **no negativa** (el 0 se queda en 0).
> - No es no derivable «por no ser curvo»: **una recta sí es derivable**. El problema es el **pico en $x=0$**, donde las pendientes laterales ($-1$ y $+1$) difieren.
> - Para $x^2$, «no tiene nada puntiagudo» vale como intuición. La comprobación formal es que $f'(x) = 2x$ existe para todo $x$.
> Detalle completo: [[Continuidad y derivabilidad]].

### 3. Implicación $\to$

- **«p implica q»**: si ocurre $p$, entonces ocurre $q$. $q$ es la **consecuencia** de $p$. Solo es **F** en el caso **V → F**. → [[LMD-T1 - Lógica proposicional#1.2.4 Implicación|1.2.4]]
- **Hipótesis (premisa)** = $p$ · **Conclusión** = $q$.

Las cuatro filas con el ejemplo de la lluvia ($p$ = «llueve», $q$ = «cae agua»):

| $p$ | $q$ | Situación | $p \to q$ |
|:-:|:-:|---|:-:|
| V | V | Llueve y cae agua: se cumple lo que se afirmaba | **V** |
| V | F | Llueve y no cae agua: se rompe lo que se afirmaba | **F** |
| F | V | No llueve, pero cae agua (riego, manguera…): **otra causa** | **V** |
| F | F | No llueve y no cae agua: nada que reprochar | **V** |

> [!tip] La clave (la «gracia» que dijo la profesora)
> $p \to q$ funciona como una **promesa**: «si llueve, caerá agua». Solo se **incumple** si llueve y no cae agua. Si no llueve, la promesa no se ha puesto a prueba y no se puede romper, así que la implicación es V. Además, $q$ puede ser verdadera por **otra causa** distinta de $p$.
> *(Añadido)* Tus frases «Si no llueve entonces cae agua» describen **la situación** de cada fila. Formalmente, el enunciado que se evalúa es siempre el mismo ($p \to q$ con $p$ = «llueve») y lo que cambia es el valor de $p$ y de $q$.

Ejemplos de las diapositivas:

| Enunciado | $p$ | $q$ | $p \to q$ |
|---|:-:|:-:|:-:|
| Si $2+2=4$, entonces el Sol saldrá por el **este** | V | V | **V** |
| Si $2+2=4$, entonces el Sol saldrá por el **oeste** | V | F | **F** |
| Si los burros vuelan, entonces el Sol saldrá por el este | F | V | **V** |
| Si los burros vuelan, entonces el Sol saldrá por el oeste | F | F | **V** |

> [!warning] Errata en tus apuntes
> En el cuarto bloque de ejemplos copiaste dos veces «…el Sol saldrá por el **este**». El caso V → F de la diapositiva es «…por el **oeste**».

> [!info] *(Añadido)* ¿Causalidad?
> La diapositiva habla de «relación de causalidad», pero las filas con $p$ falsa muestran que en lógica **no hace falta una causa real**: «si los burros vuelan, el Sol sale por el este» es V. Lo único que importa es la tabla.

**Recíproco** — $p \to q$ **no** es equivalente a $q \to p$. «Pensar implica existir» no garantiza «existir implica pensar».

| Enunciado | ¿V o F? | Argumento |
|---|:-:|---|
| Ser múltiplo de 4 implica ser par | **V** | $4x = 2 \cdot 2x = 2(2x)$, y $2x$ es entero |
| Ser par implica ser múltiplo de 4 | **F** | Contraejemplo: 6 es par y $6 = 2 \cdot 3$ no es $4x$ |
| Ser mayor que 10 implica ser mayor que 5 | **V** | $x > 10 > 5$, luego $x > 5$ |
| Ser mayor que 5 implica ser mayor que 10 | **F** | Contraejemplos: 6, 7, 9 |

> [!tip] Para refutar basta **un contraejemplo**; para demostrar hace falta un argumento general
> Con 6 ya basta para refutar «par implica múltiplo de 4». En cambio, ver que 4, 8 y 12 cumplen «múltiplo de 4 ⟹ par» **no demuestra** nada: hay que escribir $4x = 2(2x)$. Más en [[Implicación, recíproco y contraejemplo]].

**Condición necesaria y suficiente** — definición de la profesora y ejemplos con múltiplos de 6 y de 3. Tu petición de explicarlo con más ejemplos matemáticos está desarrollada en [[Condición necesaria y suficiente]]. En una línea: en $p \to q$, **$p$ es suficiente** para $q$ y **$q$ es necesaria** para $p$.

### 4. Bicondicional (equivalencia) $\leftrightarrow$

- **«p si y solo si q»** o **implicación doble**: se cumple cuando $p$ y $q$ tienen **el mismo valor de verdad**. → [[LMD-T1 - Lógica proposicional#1.2.5 Bicondicional|1.2.5]]
- En la diapositiva la profesora añadió **dos columnas** a la derecha de la tabla, $p \to q$ y $q \to p$, para ver que el bicondicional es V exactamente cuando **las dos implicaciones** son V:

| $p$ | $q$ | $p \to q$ | $q \to p$ | $(p \to q) \land (q \to p)$ | $p \leftrightarrow q$ |
|:-:|:-:|:-:|:-:|:-:|:-:|
| V | V | V | V | V | **V** |
| V | F | **F** | V | F | **F** |
| F | V | V | **F** | F | **F** |
| F | F | V | V | V | **V** |

- Las dos filas con V (la 1.ª y la 4.ª) son las que la profesora recuadró.
- *(Añadido)* Ilustración con «ser par» ($p$) y «ser múltiplo de 2» ($q$), que son **lo mismo**:

| $p$ | $q$ | Enunciado | $p \leftrightarrow q$ |
|:-:|:-:|---|:-:|
| V | V | Ser par ↔ ser múltiplo de 2 | V |
| V | F | Ser par ↔ **no** ser múltiplo de 2 | F |
| F | V | **No** ser par ↔ ser múltiplo de 2 | F |
| F | F | **No** ser par ↔ **no** ser múltiplo de 2 | V |

> [!todo] Revisa tu captura
> El manuscrito del margen se lee mal. Compruébalo con la diapositiva por si la profesora usó otros ejemplos en cada fila.

> [!warning] La profesora insistió en los **múltiplos**
> Dijo que es importante entender lo de los múltiplos. Es muy posible que salga en el examen. Repasa [[Múltiplos y divisibilidad]].

**Ejemplo: «un número es múltiplo de 6 si y solo si es múltiplo de 2 y de 3».** Hay que probar las dos implicaciones.

- **(→)** Si $n = 6x$, entonces $n = 2(3x)$ y $n = 3(2x)$. V.
- **(←)** Si $n = 2a$ y $n = 3b$ a la vez, entonces
  $$n = 3n - 2n = 3(2a) - 2(3b) = 6a - 6b = 6(a - b),$$
  así que es múltiplo de 6. V.

> [!warning] Corrección al argumento de la implicación (←)
> En tus apuntes escribiste «$2a \cdot 3b = 2 \cdot 3 \cdot x = 6x$» y «4 no es múltiplo de 2 y 3 simultáneamente». Eso **no demuestra** la implicación:
> - $(2a)(3b)$ es el **producto** de dos números, no el número $n$ del que partimos. Que ese producto sea múltiplo de 6 no dice nada de $n$.
> - Que el 4 no cumpla la hipótesis es **un ejemplo**, y un ejemplo no demuestra una implicación general.
> La demostración es la de arriba: partir de $n = 2a = 3b$ y **llegar a $n = 6 \cdot (\text{algo entero})$**.

**Ejemplo: «el producto de dos reales no nulos es positivo si y solo si ambos tienen el mismo signo».**

| Signo de $x$ | Signo de $y$ | Signo de $xy$ | ¿Mismo signo? |
|:-:|:-:|:-:|:-:|
| + | + | **+** | sí |
| + | − | − | no |
| − | + | − | no |
| − | − | **+** | sí |

- **(→)** $xy > 0$ ocurre solo en las filas 1 y 4, y en ambas $x$ e $y$ tienen el mismo signo. V.
- **(←)** Si ambos son positivos, $xy > 0$. Si ambos son negativos, $xy = (-x)(-y)$ con $-x > 0$ y $-y > 0$, así que $xy > 0$. V.
- Por tanto, los dos enunciados son **equivalentes**.

> [!warning] Tus apuntes de este ejemplo
> La tercera línea («$x > 0, y > 0$ / $x < 0, y < 0$ / $x \cdot y > 0$ / no tienen mismo signo») quedó confusa. El esquema de arriba lo deja en limpio. El método es una **demostración por casos**.

**Deberes de la profesora** («¿son equivalentes?» con las flechas → y ←): resueltos en [[LMD-Ejercicios-Deberes-S02]].

### 5. Negación $\lnot$

- **Invierte el valor de verdad**: si $p$ es V, $\lnot p$ es F. → [[LMD-T1 - Lógica proposicional#1.2.3 Negación|1.2.3]]
- **Juego de la profesora**: te dice $p$ y hay que decir primero si es V o F, y después cuál es $\lnot p$.

| $p$ | ¿V o F? | $\lnot p$ | ¿V o F? |
|---|:-:|---|:-:|
| $3^2 + 4^2 = 5^2$ | **V** ($9 + 16 = 25$) | $3^2 + 4^2 \neq 5^2$ | F |
| $24 \le 17$ | **F** | $24 > 17$ | **V** |

> [!warning] Cuidado con las «negaciones» de la diapositiva
> «La puerta está abierta» → «está cerrada», y «par» → «impar», **solo son negaciones si no hay más opciones**. Una puerta puede estar entreabierta, y en $\mathbb{R}$ el número $2{,}5$ no es par ni impar. La negación **siempre** es «**no** es par» o «**no** está abierta»; en $\mathbb{Z}$ resulta que «no par» = «impar».

### 6. Equivalencia de enunciados

> [!definition] Definición
> Dos expresiones lógicas son **equivalentes** si tienen el **mismo valor de verdad para cualquier combinación** de valores de las proposiciones que las forman.

**Teorema** — $p \to q$ equivale a $\lnot p \lor q$. → [[LMD-T1 - Lógica proposicional#1.4 Leyes lógicas fundamentales|1.4]]

| $p$ | $q$ | $p \to q$ | $\lnot p$ | $\lnot p \lor q$ |
|:-:|:-:|:-:|:-:|:-:|
| V | V | **V** | F | **V** |
| V | F | **F** | F | **F** |
| F | V | **V** | V | **V** |
| F | F | **V** | V | **V** |

Las dos columnas (amarillas en la diapositiva) **coinciden en las cuatro filas** → son equivalentes.

> [!question] Tu duda: ¿qué advierte la profesora con «para la misma posibilidad que estamos considerando»?
> Cada **fila** de la tabla es **una situación posible** (una combinación de valores de $p$ y $q$). Dos expresiones son equivalentes si, **en cada situación**, dan el **mismo** valor. Por eso se comparan las columnas **fila a fila**, no «en conjunto»:
> - **No vale** comparar la V de una fila con la F de otra: son situaciones distintas.
> - **No basta** con que las dos columnas tengan «las mismas V y F contadas».
> - **Una sola fila distinta** ya basta para decir que **no** son equivalentes (funciona como un contraejemplo).
> - Las filas deben ir **en el mismo orden** en las dos tablas.
>
> Ejemplo: $p \to q$ frente a $q \to p$, las dos columnas que la profesora añadió en el bicondicional:
>
> | $p$ | $q$ | $p \to q$ | $q \to p$ | ¿coinciden? |
> |:-:|:-:|:-:|:-:|:-:|
> | V | V | V | V | sí |
> | V | F | **F** | V | **no** |
> | F | V | V | **F** | **no** |
> | F | F | V | V | sí |
>
> Las dos columnas tienen **tres V y una F**, pero la F cae en **filas distintas** (la 2 y la 3). Por eso **no son equivalentes**. Es lo que se ve en las F rojas de tu captura.

**Método para decidir si dos enunciados son equivalentes**

1. Haz la **tabla de verdad con todas las combinaciones** de las proposiciones que aparecen ($2^n$ filas).
2. Calcula **la columna de cada enunciado** (paso a paso, de dentro hacia fuera).
3. Compara **fila a fila**. Si coinciden en todas → equivalentes. Si falla alguna → no lo son.

La profesora dijo que retomará esto en la siguiente sesión y luego pasará a las **álgebras de Boole**.

---

## Avisos

- **Evidencia 1** (ejercicios del Tema 1): entrega **recomendada** 25/11/2026 para garantizar el feedback. Límite del portafolio, 1.ª convocatoria: 21/01/2027, 23:59. Detalles en [[LMD-S01 - Tutoría inicial#5. Sistema de evaluación|el sistema de evaluación]].
- **Material nuevo en el proyecto:** [[Ejs_Tema_1.pdf]] (hoja «Ejercicios UC1 (autoevaluables)») y [[TEMA2corto_LMD.pdf]] (Tema 2).
- Los deberes de clase no son de entrega. Hazlos igualmente a mano: la profesora evalúa el **procedimiento** (ver [[LMD - Material de exalumnos]]).

- [ ] Evidencia 1 — entrega recomendada (feedback garantizado) 📅 2026-11-25

## Por ampliar

**En Temas**
- [[LMD-T1 - Lógica proposicional]]: apartados 1.2.2 a 1.2.5, 1.3 y 1.4 completados con esta sesión.
- [[Condición necesaria y suficiente]]: nota nueva con muchos ejemplos.

**En Ejercicios**
- [[LMD-Ejercicios-Deberes-S02]]: los tres deberes resueltos y casos nuevos para practicar.

**Hoja UC1 ([[Ejs_Tema_1.pdf]]): qué se puede hacer con lo visto hasta ahora.** No he resuelto nada de la hoja.

| Ejercicio | ¿Se puede ya? | Qué hace falta |
|---|:-:|---|
| 1 · Leyes de Morgan con tablas | ✅ | Tablas de verdad (S2) |
| 2 · a–i, simplificar y clasificar | ✅ | Tablas, $p \to q \equiv \lnot p \lor q$ y leyes de [[LMD-T1 - Lógica proposicional#1.4 Leyes lógicas fundamentales|1.4]] |
| 3 · Función booleana de circuitos | 🟡 | Álgebras de Boole y puertas (S3–S4) |
| Ampliación 1 · Distributivas con tablas | ✅ | Tablas con 3 variables (8 filas) |
| Ampliación 2 · a–e | ✅ | Igual que el 2 |
| Ampliación 3 · Programa de múltiplos | ✅ | Teoría de [[Múltiplos y divisibilidad]]; el programa se hace en MATLAB (o Octave) |
| Ampliación 4 · Circuitos | 🟡 | Álgebras de Boole y puertas (S3–S4) |

- [ ] Resolver a mano los 3 deberes (Samsung Notes) y exportarlos a PDF
- [ ] Hacer a mano los ejercicios 1 y 2 de la hoja UC1
- [ ] Comprobar $p \to q \equiv \lnot p \lor q$ en Logisim: [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos#C. Comprobar una equivalencia (De Morgan, Tipo 2)|flujo C]]
- [ ] Preguntar en el foro: ¿la Evidencia 1 coincide con la hoja «Ejercicios UC1 (autoevaluables)»?
- [ ] Preguntar en el foro la duda de la paradoja: [[LMD-T1 - Lógica proposicional#¿Y las paradojas?]]

## Enlaces

- Tema: [[LMD-T1 - Lógica proposicional]]
- Clase anterior: [[LMD-S01 - Tutoría inicial]]
- Conceptos: [[Condición necesaria y suficiente]] · [[Implicación, recíproco y contraejemplo]] · [[Múltiplos y divisibilidad]] · [[Continuidad y derivabilidad]]
- Ejercicios: [[LMD-Ejercicios-Deberes-S02]]
- Herramientas y método: [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos]] · [[LMD - Metodología de estudio]] · [[LMD - Declaración del uso de IA]]
