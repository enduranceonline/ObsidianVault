---
asignatura: Lógica y Matemática Discreta
codigo: 02GCIB
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
tema: 1
estado: en curso
sesiones: [S1, S2, S3, S4]
tags: [LMD, tema, logica-proposicional]
---

# Tema 1 — Lógica proposicional

> **Profesora:** Inma Garcés Andrés · igarcesa@professor.universidadviu.com
> **Fuentes:** [[TEMA1corto_LMD.pdf]] · [[T1_LMD_2627_apuntes1_red.pdf]] · [[02GCIB_GdE.pdf|Guía de estudio, págs. 3–10]]
> **Clases:** [[LMD-S01 - Tutoría inicial]] · [[LMD-S02 - Lógica proposicional]] · [[LMD-S03 - Álgebras de Boole]] · [[LMD-S04 - Puertas y circuitos lógicos]]
> **Evaluación:** Evidencia 1 del portafolio, entrega recomendada **25/11/2026**
> **Práctica:** [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos|Logisim]] para comprobar tablas, equivalencias y circuitos · [[LMD - Material de exalumnos|guía de exalumnos]], Tipos 1–3 · [[LMD - Metodología de estudio]]

## Índice del tema (Guía de estudio)

- [x] 1.1 Proposiciones lógicas *(S1)*
- [x] 1.2 Conectores lógicos: conjunción *(S1)* · disyunción · negación · implicación · bicondicional *(S2)*
- [x] 1.3 Tablas de verdad y equivalencia de enunciados *(S2)*
- [x] 1.4 Leyes lógicas fundamentales *(S2–S3)*
- [x] 1.5 Álgebra de Boole: definiciones y propiedades, y funciones booleanas *(S3)*
- [x] 1.6 Puertas lógicas (OR, AND, XOR, NOT, NOR, NAND, XNOR) *(S4)*
- [x] 1.7 Circuitos lógicos y funciones booleanas *(S4; las funciones booleanas, en 1.5)*

**¿Para qué sirve?** La lógica proposicional permite analizar afirmaciones, decidir si son verdaderas o falsas y combinarlas mediante operadores lógicos. Es la base del pensamiento formal y algorítmico y del diseño de circuitos digitales.

---

## 1.1 Proposiciones lógicas

> [!abstract] Definición
> Un **enunciado lógico** o **proposición lógica** es cualquier afirmación a la que se le pueda asignar un **valor de verdad**: verdadero (V) o falso (F).

Lo que importa es su **valor de verdad**, no la forma lingüística. Ejemplos de las diapositivas: «El Sol es más grande que la Tierra» (V), «2 + 2 = 4» (V), «Mañana lloverá», «Si lanzamos una moneda, saldrá cara» (suponiendo una moneda normal), «10 es un número impar» (F), «5 < 4» (F).

> [!tip] Afirmación rotunda frente a predicción
> «Mañana lloverá» **sí** es una proposición, aunque hoy no sepamos su valor: mañana será V o F. Lo que importa es que *se le pueda asignar* un valor de verdad, no que lo conozcamos ya.

### Qué NO es una proposición

| Enunciado | Por qué no es proposición |
|---|---|
| «¿Vas a la tienda?» | Interrogativa: no afirma nada. |
| «Toma tu medicina.» | Imperativa: es una orden, no es ni V ni F. |
| «$x + y = 24$» | Tiene **variables libres**: su valor depende de $x$ e $y$. Para $x=20, y=4$ es V; para $x=1, y=1$ es F. Aunque fijemos $x$, sigue libre $y$. Solo al dar valor a **todas** las variables obtenemos una proposición. |
| «Esta frase es falsa.» | **Paradoja**: si fuera V, sería F, y viceversa. No admite ningún valor de verdad coherente. |

> [!example] Puente con el Tema 2
> «$x + y = 24$» es un **predicado** $q(x, y)$, lo que la Guía de estudio llama un enunciado abierto. Hay dos formas de convertirlo en proposición:
> - **Sustituir valores**: $q(20, 4)$ es V y $q(1, 1)$ es F.
> - **Cuantificar**: $\exists x\,\exists y : x + y = 24$ es V (en $\mathbb{R}$); $\forall x\,\forall y : x + y = 24$ es F.
> Esto se verá en el T2 (S5–S6).

---

### Clasificación: tautológica, contingente y contradictoria

| Tipo | Definición (diapositivas) | Forma lógica típica |
|---|---|---|
| **Tautológica** | Siempre verdadera, sea cual sea la situación o el contexto. | $p \lor \lnot p$ |
| **Contingente** | Puede ser V o F según la situación o el contexto. | $p \land q$ (depende de $p$ y $q$) |
| **Contradictoria** | Siempre falsa, sea cual sea la situación o el contexto. | $p \land \lnot p$ |

#### Ejemplos de clase analizados

**Tautológicas**

| Enunciado | Por qué es siempre V |
|---|---|
| Toda función derivable es continua. | Es un teorema: derivable implica continua. Lo contrario no se cumple. → [[Continuidad y derivabilidad]] |
| Tal vez mañana llueva, o tal vez no. | Tiene la forma $p \lor \lnot p$ (ley del tercero excluido). Es V por su **forma**, sin mirar el tiempo. |
| Todo múltiplo de 4 es también múltiplo de 2. | $4k = 2 \cdot (2k)$. → [[Múltiplos y divisibilidad]] |
| El cuadrado de la hipotenusa de un triángulo **rectángulo** es la suma de los cuadrados de los catetos. | Teorema de Pitágoras. Solo vale para triángulos rectángulos (ángulo de 90°). → [[Teorema de Pitágoras]] |
| Pienso, luego existo. | Para pensar hay que existir, así que se acepta como verdad necesaria (Descartes). |

**Contingentes**

| Enunciado | Por qué depende del caso |
|---|---|
| Mañana estará soleado. | Depende del tiempo que haga. |
| Si lanzamos un dado, saldrá un número par. | $\{1,…,6\}$: 3 pares y 3 impares, $P = 3/6 = 1/2$. Unas veces V, otras F. → [[Regla de Laplace]] |
| Si tomamos un múltiplo de 2, entonces también es múltiplo de 4. | $4 = 2 \cdot 2 = 4 \cdot 1$ (V); $6 = 2 \cdot 3$ no es $4k$ (F). Depende del número que tomemos. Es la **recíproca** de la tautología anterior. |
| El cuadrado de la hipotenusa de un triángulo es la suma de los cuadrados de los catetos. | Falta «rectángulo»: para un triángulo cualquiera a veces se cumple y a veces no. |
| Existo, luego pienso. | Recíproca de «pienso, luego existo»: existir no garantiza pensar (una piedra existe). |

**Contradictorias**

| Enunciado | Por qué es siempre F |
|---|---|
| $2 + 2 = 5$. | Aritméticamente falso. |
| Juan tenía ayer 22 años y hoy tiene 25. | En un día solo se puede cumplir un año. |
| Existe algún número impar que es múltiplo de 2. | Impar significa $2k+1$; si además fuera $2m$, tendríamos $1 = 2(m-k)$, que es imposible. → [[Múltiplos y divisibilidad]] |
| Hay funciones no continuas que son derivables. | Contrarrecíproco del teorema: no continua implica no derivable. → [[Continuidad y derivabilidad]] |
| El siguiente enunciado es verdadero: el enunciado anterior es falso. | Ver la sección [[#¿Y las paradojas?]] |

> [!note] Patrón de las diapositivas
> Muchos ejemplos aparecen **por parejas**: una implicación verdadera (tautológica) y su **recíproca** (contingente), o su **contrarrecíproca negada** (contradictoria). Entender esto resuelve la mayoría de ejercicios de clasificación. → [[Implicación, recíproco y contraejemplo]]

---

### Casuísticas: cómo decidir el tipo

Con el criterio del curso, un **enunciado matemático fijo** casi siempre es tautológico o contradictorio, porque o es un teorema o es falso. La contingencia aparece cuando el enunciado habla de un **caso arbitrario** («si tomamos un…») o de algo que depende del mundo (el tiempo, un dado).

| Forma del enunciado                                         | Tautológica si…                   | Contradictoria si…                 | Contingente si…                     |
| ----------------------------------------------------------- | --------------------------------- | ---------------------------------- | ----------------------------------- |
| **Universal**: «Todo X es Y»                                | no hay ningún contraejemplo       | hay al menos un contraejemplo      | (no aplica: es un enunciado fijo)   |
| **Existencial**: «Existe un X que es Y» / «Hay X que son Y» | hay al menos un ejemplo           | no hay ningún ejemplo              | (no aplica)                         |
| **Caso arbitrario**: «Si tomamos un X, entonces es Y»       | todos los X son Y                 | ningún X es Y                      | unos X sí y otros no                |
| **Sobre el mundo**: «Mañana…», «Si lanzamos…»               | V por su forma ($p \lor \lnot p$) | F por su forma ($p \land \lnot p$) | lo normal: depende de lo que ocurra |

Aplicado al bloque de funciones (ver [[Continuidad y derivabilidad]]):

| Enunciado                                                                    | Tipo            | Justificación                                                                                                                           |
| ---------------------------------------------------------------------------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Toda función derivable es continua.                                          | Tautológica     | Teorema.                                                                                                                                |
| Toda función continua es derivable.                                          | Contradictoria  | Universal con contraejemplo: $\lvert x \rvert$.                                                                                         |
| Hay funciones continuas que no son derivables.                               | **Tautológica** | Existencial con ejemplo: $\lvert x \rvert$. *(En clase lo anoté como contingente; ver la corrección en [[LMD-S01 - Tutoría inicial]].)* |
| Si una función es continua, entonces es derivable.                           | Contingente     | Caso arbitrario: V para $x^2$, F para $\lvert x \rvert$.                                                                                |
| Hay funciones no continuas que son derivables.                               | Contradictoria  | Existencial sin ningún ejemplo posible.                                                                                                 |
| Si una función no es continua (en un punto), no es derivable (en ese punto). | Tautológica     | Contrarrecíproco del teorema.                                                                                                           |

> [!warning] Matiz de rigor: sentido amplio y sentido estricto
> En **lógica formal estricta**, una *tautología* es una fórmula verdadera **por su forma**, para cualquier valor de sus variables ($p \lor \lnot p$). De la lista de clase, la única tautología en ese sentido es «Tal vez llueva o tal vez no».
> Los teoremas («todo múltiplo de 4 es múltiplo de 2») son verdades **matemáticas**: son necesariamente verdaderos, pero por el contenido, no por la forma. El curso los llama tautológicos en un **sentido amplio** («siempre verdadero»). Para el examen, usa el criterio de la profesora. Esta distinción ayuda cuando lleguemos a tablas de verdad, donde «tautología» significará *columna final llena de V*.

### ¿Y las paradojas?

En las diapositivas, «El siguiente enunciado es verdadero: el enunciado anterior es falso» aparece entre las **contradictorias**. En cambio, la [[02GCIB_GdE.pdf|Guía de estudio]] dice que las **paradojas no son proposiciones** («Esta frase es falsa»).

Si llamamos A = «B es verdadero» y B = «A es falso»:
- Si A es V, entonces B es V, luego A es F. Contradicción.
- Si A es F, entonces B es F, luego A no es falso, es decir, A es V. Contradicción.

No hay **ninguna** asignación coherente. Una contradicción sí tiene valor (siempre F); una paradoja no admite ninguno. Por eso encaja mejor como «no proposición». **Pendiente: preguntarlo en el foro.**

---

## 1.2 Conectores lógicos

Los conectores (operadores lógicos) **combinan proposiciones** para formar una nueva fórmula lógica. Su significado se define con **tablas de verdad**.

### 1.2.1 Conjunción
«y», AND, $\land$

> [!abstract] Definición
> Dados dos enunciados lógicos $p$ y $q$, su **conjunción** es un nuevo enunciado, denotado $p \land q$ y leído **«p y q»**, que es verdadero **si y solo si ambos enunciados son verdaderos a la vez**.

| $p$ | $q$ | $p \land q$ |
|:-:|:-:|:-:|
| V | V | **V** |
| V | F | F |
| F | V | F |
| F | F | F |

- **Notación:** el «piquito» $\land$ (igual que en álgebra). En [[#1.5 Álgebra de Boole]] se escribirá $p \cdot q$, y en programación `&&` / `and`.
- **Truco:** basta un F para que todo sea F. Solo hay una fila con V.
- **Antesala de los circuitos lógicos:** la puerta **AND** equivale a dos interruptores **en serie**: la luz se enciende solo si los dos están cerrados.
- **Pruébalo en Logisim:** [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos#Primer ejercicio sugerido (conjunción, S1)|primer ejercicio sugerido]].

Ejemplos (diapositivas):

| Enunciado | Valor | Por qué |
|---|:-:|---|
| $f(x) = x^2$ es continua **y** diferenciable. | V | Las dos partes son V. |
| $f(x) = \lvert x \rvert$ es continua **y** diferenciable. | F | Es continua, pero no es derivable en 0 (pico). → [[Continuidad y derivabilidad]] |
| 6 es par **y** 9 es primo. | F | $9 = 3 \cdot 3$ no es primo. |
| El Sol gira alrededor de la Tierra **y** $1 < 0$. | F | Las dos partes son F. |

Más ejemplos con números ([[LMD-S02 - Lógica proposicional|S2]]):

| Enunciado | Parte 1 | Parte 2 | Valor |
|---|:-:|:-:|:-:|
| 6 es par **y** positivo. | V | V | **V** |
| −3 es impar **y** positivo. | V | F | F |
| 5 es negativo **y** primo. | F | V | F |
| 14 es impar **y** negativo. | F | F | F |

### 1.2.2 Disyunción
«o», OR, $\lor$

> [!definition] Disyunción
> Dados dos enunciados lógicos $p$ y $q$, su **disyunción** es un nuevo enunciado, denotado $p \lor q$ y leído **«p o q»**, que es verdadero **siempre que alguno de los dos enunciados (o ambos) lo sea**.

| $p$ | $q$ | $p \lor q$ |
|:-:|:-:|:-:|
| V | V | V |
| V | F | V |
| F | V | V |
| F | F | **F** |

- **Truco:** basta un V para que todo sea V. Solo hay una fila con F (cuando **ambas** son F).
- **«o» inclusivo:** incluye el caso «ambas». La diapositiva lo dice así: «alguno de los dos enunciados (o ambos)».
- **Circuito:** la puerta **OR** equivale a dos interruptores **en paralelo**: la luz se enciende si **al menos uno** está cerrado.
- *(Añadido)* El «o **exclusivo**» (uno **u** otro, pero no ambos) es otro conector, la puerta **XOR** de [[#1.6 Puertas lógicas]]. Reaparece en Criptografía como la operación XOR bit a bit.

Ejemplos (diapositivas):

| Enunciado | Parte 1 | Parte 2 | Valor |
|---|:-:|:-:|:-:|
| $f(x) = x^2$ es continua **o bien** diferenciable. | V | V | **V** |
| $f(x) = \lvert x \rvert$ es continua **o bien** diferenciable. | V | F | **V** |
| 6 es par **o bien** 9 es primo. | V | F | **V** |
| El Sol gira alrededor de la Tierra **o bien** $1 < 0$. | F | F | **F** |

### 1.2.3 Negación
$\lnot$

> [!definition] Negación
> Dado un enunciado lógico $p$, su **negación** es el resultado de **invertir el valor de verdad** del enunciado original. Se denota $\lnot p$ y se lee **«no p»**.

| $p$ | $\lnot p$ |
|:-:|:-:|
| V | F |
| F | V |

- Si $p$ es V, $\lnot p$ es F, y al revés. Negar dos veces devuelve el original: $\lnot(\lnot p) = p$.
- **Circuito:** la puerta **NOT** (inversor).

Ejemplos:

| $p$ | ¿V o F? | $\lnot p$ | ¿V o F? |
|---|:-:|---|:-:|
| $3^2 + 4^2 = 5^2$ | V ($9 + 16 = 25$) | $3^2 + 4^2 \neq 5^2$ | F |
| $24 \le 17$ | F | $24 > 17$ | V |
| La puerta está abierta | depende | La puerta **no** está abierta | lo contrario de $p$ |
| $n$ es par (en $\mathbb{Z}$) | depende de $n$ | $n$ **no** es par, es decir, $n$ es impar | lo contrario de $p$ |

> [!warning] «Abierta/cerrada» y «par/impar» solo son negaciones si no hay más opciones
> La diapositiva escribe «la puerta está abierta» → «la puerta está cerrada» y «par» → «impar» («en los números enteros»). Una puerta entreabierta no está abierta **ni** cerrada; en $\mathbb{R}$, $2{,}5$ no es par ni impar. La negación segura es siempre «**no** es…». Para negar enunciados con $\land$ o $\lor$ hace falta la ley de De Morgan ([[#1.4 Leyes lógicas fundamentales]]).

### 1.2.4 Implicación
$\to$ · detalle de recíproco y contraejemplo en [[Implicación, recíproco y contraejemplo]]

> [!definition] Implicación
> Dados dos enunciados lógicos $p$ y $q$, la **implicación** $p \to q$, leída **«p implica q»**, es falsa **solo** cuando $p$ es verdadera y $q$ es falsa. Su valor de verdad está en consonancia con el hecho de que, si se da $p$, entonces necesariamente ha de darse también $q$.

| $p$ | $q$ | $p \to q$ |
|:-:|:-:|:-:|
| V | V | V |
| V | F | **F** |
| F | V | V |
| F | F | V |

- **Vocabulario:** $p$ es la **hipótesis** (premisa, antecedente); $q$ es la **conclusión** (consecuente).
- **Cómo se lee:** «si $p$, entonces $q$» · «$p$ implica $q$» · «$p$ es **suficiente** para $q$» · «$q$ es **necesaria** para $p$» ([[Condición necesaria y suficiente]]). *(Añadido)* También «$p$ **solo si** $q$».
- **Intuición de la promesa:** «si llueve, caerá agua» solo se **incumple** cuando llueve y no cae agua. Si no llueve, la promesa no se pone a prueba y no se puede romper: la implicación es V. Además, $q$ puede ser verdadera por **otra causa** distinta de $p$.

> [!info] *(Añadido)* ¿Y la «relación de causalidad»?
> La diapositiva menciona una relación de causalidad, pero las filas con $p$ falsa muestran que **no hace falta una causa real**: «si los burros vuelan, el Sol saldrá por el oeste» es V. Para la lógica solo cuenta la tabla.

Ejemplos (diapositivas):

| Enunciado | $p$ | $q$ | $p \to q$ |
|---|:-:|:-:|:-:|
| Si $2+2=4$, entonces el Sol saldrá por el este. | V | V | **V** |
| Si $2+2=4$, entonces el Sol saldrá por el oeste. | V | F | **F** |
| Si los burros vuelan, entonces el Sol saldrá por el este. | F | V | **V** |
| Si los burros vuelan, entonces el Sol saldrá por el oeste. | F | F | **V** |

Ejemplos matemáticos de clase:

| Enunciado | ¿V o F? | Argumento |
|---|:-:|---|
| Ser múltiplo de 4 implica ser par. | **V** | $4x = 2(2x)$ |
| Ser par implica ser múltiplo de 4. | **F** | Contraejemplo: 6 |
| Ser mayor que 10 implica ser mayor que 5. | **V** | $x > 10 > 5$ |
| Ser mayor que 5 implica ser mayor que 10. | **F** | Contraejemplos: 6, 7, 9 |

> [!warning] $p \to q$ **no** es equivalente a su recíproco $q \to p$
> «Pensar implica existir» no garantiza que «existir implique pensar». Para refutar una implicación basta **un contraejemplo**; para demostrarla hay que argumentar en general.

### 1.2.5 Bicondicional
$\leftrightarrow$

> [!definition] Equivalencia, bicondicional o implicación doble
> Dados dos enunciados lógicos $p$ y $q$, la **equivalencia** $p \leftrightarrow q$, leída **«p si y solo si q»**, es verdadera cuando $p$ y $q$ tienen **el mismo valor de verdad**: si se da $p$, ha de darse $q$ y, viceversa, si se da $q$, ha de darse $p$.

| $p$ | $q$ | $p \leftrightarrow q$ |
|:-:|:-:|:-:|
| V | V | **V** |
| V | F | F |
| F | V | F |
| F | F | **V** |

- **Es un «ida y vuelta»:** $p \leftrightarrow q$ es V exactamente cuando son V **las dos** implicaciones, $p \to q$ y $q \to p$:

| $p$ | $q$ | $p \to q$ | $q \to p$ | $(p \to q) \land (q \to p)$ | $p \leftrightarrow q$ |
|:-:|:-:|:-:|:-:|:-:|:-:|
| V | V | V | V | V | V |
| V | F | F | V | F | F |
| F | V | V | F | F | F |
| F | F | V | V | V | V |

- *(Añadido)* **De ahí el nombre:** «$p$ si $q$» es $q \to p$ y «$p$ solo si $q$» es $p \to q$; «$p$ **si y solo si** $q$» las junta.
- **Circuito:** es la puerta **XNOR** ($\lnot(p \oplus q)$); ver [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos]].
- **Cómo se demuestra** un «si y solo si»: se prueban **las dos implicaciones** por separado ([[LMD-Ejercicios-Deberes-S02]]).

Ejemplos (diapositiva):

- Un número es múltiplo de 6 si y solo si es múltiplo de 2 y de 3. (V)
- El resultado de una suma de enteros es impar si y solo si uno de los sumandos es impar y el otro par. (V)
- El resultado de un producto de enteros es par si y solo si alguno de los dos factores es par. (V)
- El Sol saldrá por el este si y solo si el sentido de rotación de la Tierra sigue siendo el mismo. (V)

> [!tip] Demostración de «múltiplo de 6 ⟺ múltiplo de 2 y de 3»
> - ($\to$) Si $n = 6x$, entonces $n = 2(3x) = 3(2x)$.
> - ($\leftarrow$) Si $n = 2a = 3b$, entonces $n = 3n - 2n = 6a - 6b = 6(a - b)$.
> Más casos en [[Múltiplos y divisibilidad]].

## 1.3 Tablas de verdad

Método: [[LMD - Material de exalumnos|guía de exalumnos, Tipo 1]] · Comprobación: [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos#A. Comprobar una tabla de verdad o clasificar una fórmula (Tipo 1)|Logisim, flujo A]].

### Tabla resumen de los conectores

| $p$ | $q$ | $\lnot p$ | $p \land q$ | $p \lor q$ | $p \to q$ | $p \leftrightarrow q$ |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| V | V | F | V | V | V | V |
| V | F | F | F | V | F | F |
| F | V | V | F | V | V | F |
| F | F | V | F | F | V | V |

### Cómo se construye una tabla

1. **Filas:** con $n$ proposiciones distintas hay $2^n$ combinaciones (2 variables → 4 filas; 3 variables → 8 filas). Se escriben **siempre en el mismo orden**: V V, V F, F V, F F.
2. **Columnas:** una por cada subexpresión, **de dentro hacia fuera** (negaciones y paréntesis primero, el conector principal al final).
3. **Lectura de la última columna:**
   - todo V → **tautología**;
   - todo F → **contradicción**;
   - mezcla → **contingente**.

| $p$ | $\lnot p$ | $p \lor \lnot p$ | $p \land \lnot p$ |
|:-:|:-:|:-:|:-:|
| V | F | **V** | **F** |
| F | V | **V** | **F** |

$p \lor \lnot p$ es siempre V (tautología) y $p \land \lnot p$ es siempre F (contradicción).

### Equivalencia de enunciados

> [!definition] Equivalencia lógica
> Dos expresiones lógicas son **equivalentes** si su valor de verdad **coincide para cualquier combinación** de valores de las proposiciones lógicas que las integran.

Para decidirlo: se hace la tabla con **todas** las combinaciones y se comparan las dos columnas **fila a fila**.

> [!warning] «Para la misma posibilidad»
> Comparar «en conjunto» no vale. Dos columnas pueden tener **las mismas V y F contadas** y no ser equivalentes si la F cae en **filas distintas** (como $p \to q$ y $q \to p$). Una sola fila distinta basta para descartar la equivalencia. Explicación completa en [[LMD-S02 - Lógica proposicional#6. Equivalencia de enunciados|la nota de la clase]].

**Teorema.** $p \to q$ es equivalente a $\lnot p \lor q$.

| $p$ | $q$ | $p \to q$ | $\lnot p$ | $\lnot p \lor q$ |
| :-: | :-: | :-------: | :-------: | :--------------: |
|  V  |  V  |   **V**   |     F     |      **V**       |
|  V  |  F  |   **F**   |     F     |      **F**       |
|  F  |  V  |   **V**   |     V     |      **V**       |
|  F  |  F  |   **V**   |     V     |      **V**       |

Las dos columnas resaltadas coinciden en las cuatro filas.

**Otro ejemplo** *(añadido; el método es el mismo)*: ley de absorción, $p \land (p \lor q) = p$.

| $p$ | $q$ | $p \lor q$ | $p \land (p \lor q)$ | $p$ |
|:-:|:-:|:-:|:-:|:-:|
| V | V | V | **V** | **V** |
| V | F | V | **V** | **V** |
| F | V | V | **F** | **F** |
| F | F | F | **F** | **F** |

La columna $p \land (p \lor q)$ coincide con la de $p$ en todas las filas, así que son equivalentes.

## 1.4 Leyes lógicas fundamentales

De Morgan y negación de la implicación: guía de exalumnos, Tipo 2. Comprobación: [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos#C. Comprobar una equivalencia (De Morgan, Tipo 2)|Logisim, flujo C]]. Relacionado: [[Propiedades conmutativa, asociativa y distributiva]] (las mismas propiedades que en aritmética, con $\land$ y $\lor$).

> [!info] Anotaciones de la profesora ([[LMD-S03 - Álgebras de Boole|S3]])
> **Absorción** (ley 6): la tradujo a Boole, $x\cdot(x+y)=x$ y $x+(x\cdot y)=x$. 
> **Doble negación** (ley 7): la marcó. 
> **De Morgan** (ley 8): regla «$\lnot\land\ =\ \lor$, $\lnot\lor\ =\ \land$» 
> y, de deberes, la tabla de verdad.

### Dos teoremas de la sesión 2

1. $p \to q$ es equivalente a $\lnot p \lor q$ (tabla de arriba).
2. $p \to q$ es equivalente a $\lnot q \to \lnot p$, el **contrarrecíproco**. Ejemplo: «si llueve, cae agua» equivale a «si no cae agua, no llueve». Con él se demuestra por **contraposición** ([[LMD-Ejercicios-Deberes-S02]]).

### Proposición (diapositiva)

|  #  | Ley            | Con $\land$                                         | Con $\lor$                                         |
| :-: | -------------- | --------------------------------------------------- | -------------------------------------------------- |
|  1  | Asociativa     | $p \land (q \land r) = (p \land q) \land r$         | $p \lor (q \lor r) = (p \lor q) \lor r$            |
|  2  | Conmutativa    | $p \land q = q \land p$                             | $p \lor q = q \lor p$                              |
|  3  | Distributiva   | $p \land (q \lor r) = (p \land q) \lor (p \land r)$ | $p \lor (q \land r) = (p \lor q) \land (p \lor r)$ |
|  4  | Complemento    | $p \land \lnot p$ es una contradicción              | $p \lor \lnot p$ es una tautología                 |
|  5  | Idempotencia   | $p \land p = p$                                     | $p \lor p = p$                                     |
|  6  | Absorción      | $p \land (p \lor q) = p$                            | $p \lor (p \land q) = p$                           |
|  7  | Doble negación | $\lnot(\lnot p) = p$                                |                                                    |
|  8  | **De Morgan**  | $\lnot(p \land q) = \lnot p \lor \lnot q$           | $\lnot(p \lor q) = \lnot p \land \lnot q$          |

> [!info] Notación
> En las diapositivas, «=» entre dos enunciados significa «son equivalentes». Yo uso también $\equiv$.

**De Morgan en palabras.** «No es verdad que llueva **y** haga frío» equivale a «no llueve **o** no hace frío». «No es verdad que llueva **o** haga frío» equivale a «no llueve **y** no hace frío». Al negar, **la «y» pasa a «o» y la «o» pasa a «y»**. La comprobación con tablas es el ejercicio 1 de la hoja [[Ejs_Tema_1.pdf]]: hazla tú.

### Ejemplo de la diapositiva: simplificar con las leyes

Simplificar $(p \to q) \to (p \land \lnot q)$:

| Paso | Expresión | Ley usada |
|:-:|---|---|
| 1 | $(p \to q) \to (p \land \lnot q)$ | enunciado |
| 2 | $\lnot(p \to q) \lor (p \land \lnot q)$ | $A \to B \equiv \lnot A \lor B$, con $A = p \to q$ |
| 3 | $\lnot(\lnot p \lor q) \lor (p \land \lnot q)$ | $p \to q \equiv \lnot p \lor q$ |
| 4 | $(\lnot(\lnot p) \land \lnot q) \lor (p \land \lnot q)$ | De Morgan (ley 8) |
| 5 | $(p \land \lnot q) \lor (p \land \lnot q)$ | doble negación (ley 7) |
| 6 | $p \land \lnot q$ | idempotencia (ley 5) |

$p \land \lnot q$ es V **solo** cuando $p$ es V y $q$ es F, así que el enunciado es **contingente**.

> [!note] Anotación de la profesora
> El **objetivo** es **eliminar la $\to$** con $p \to q \equiv \lnot p \lor q$ (se aplica dos veces: pasos 2 y 3). Al final añade «**+ Tabla**»: comprobar el resultado con una tabla de verdad.

## 1.5 Álgebra de Boole

La guía de exalumnos no cubre la simplificación: se usa el material oficial. Comprobación: [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos#D. De tabla o expresión a circuito simplificado (1.5–1.7)|Logisim, flujo D (Minimized)]].

> [!abstract] Definición
> Un conjunto $B$ con dos operaciones internas $\lor$ y $\land$ es un **álgebra de Boole** si cumple: asociativa, conmutativa y distributiva (las dos distributivas), **neutros** $0, 1$ con $x \lor 0 = x$ y $x \land 1 = x$, y **complementario** $\bar{x}$ con $x \lor \bar{x} = 1$ y $x \land \bar{x} = 0$.

En palabras: es el mismo juego de leyes de 1.4, escrito con números. En adelante se escribe $+$ por $\lor$ y $\cdot$ por $\land$ (nota de la diapositiva).

| Lógica | Boole | Lectura |
|---|---|---|
| V / F | $1$ / $0$ | verdadero / falso |
| $p \lor q$ | $x + y$ | suma booleana |
| $p \land q$ | $x \cdot y$ | producto booleano |
| $\lnot p$ | $\bar{x}$ | complementario |
| $\lnot(\lnot p) = p$ | $\bar{\bar{x}} = x$ | doble complementario |
| $p \lor \lnot p$ (tautología) | $x + \bar{x} = 1$ | siempre verdad |
| $p \land \lnot p$ (contradicción) | $x \cdot \bar{x} = 0$ | siempre falso |
| $\lnot(p \lor q) = \lnot p \land \lnot q$ | $\overline{x+y} = \bar{x}\cdot\bar{y}$ | De Morgan |
| $\lnot(p \land q) = \lnot p \lor \lnot q$ | $\overline{x\cdot y} = \bar{x}+\bar{y}$ | De Morgan |

### Ejemplos de álgebra de Boole

**El conjunto binario** $\mathbb{B}=\{0,1\}$:

| $+$ | 0 | 1 |
|:-:|:-:|:-:|
| **0** | 0 | 1 |
| **1** | 1 | 1 |

| $\cdot$ | 0 | 1 |
|:-:|:-:|:-:|
| **0** | 0 | 0 |
| **1** | 0 | 1 |

Ojo: $1+1=1$. Es la **disyunción inclusiva** (el «o» que incluye «ambas»).

**El conjunto $\mathbb{B}^n$** $=\{(x_1,\dots,x_n) \mid x_i \in \mathbb{B}\}$. Las operaciones se aplican **componente a componente**. Neutros: $(0,\dots,0)$ para $+$ y $(1,\dots,1)$ para $\cdot$.

Ejemplo comprobado en $\mathbb{B}^4$: $(1,0,1,1)\cdot(1,1,0,1) = (1,0,0,1)$ y $(1,0,1,1)+(1,1,0,1) = (1,1,1,1)$. La profesora escribió $1000+0=1000$ y $1000\cdot1=1000$ usando $0$ y $1$ por $(0,0,0,0)$ y $(1,1,1,1)$.

### Propiedades que se deducen

| Propiedad | Fórmula | Ejemplo comprobado |
|---|---|---|
| Idempotencia | $x+x=x$, $x\cdot x=x$ | $1+1=1$, $0\cdot0=0$ |
| Dominación | $x+1=1$, $x\cdot0=0$ | $0+1=1$, $1\cdot0=0$ |
| Absorción | $x+(x\cdot y)=x$, $x\cdot(x+y)=x$ | $x=0,\ y=1$: $0+(0\cdot1)=0$ y $0\cdot(0+1)=0$ |
| Cancelativa | $x+y=x+z$ **y** $x\cdot y=x\cdot z$ $\Rightarrow$ $y=z$ | $x=0,\ y=z=1$ (el de clase) |
| Doble complementario | $\bar{\bar{x}}=x$ | $\bar{\bar{0}}=\bar{1}=0$ |
| De Morgan | $\overline{x+y}=\bar{x}\cdot\bar{y}$, $\overline{x\cdot y}=\bar{x}+\bar{y}$ | «No (llueve **o** hace frío)» = «no llueve **y** no hace frío» |

> [!warning] *(Añadido)* La cancelativa necesita **las dos** igualdades
> Con una sola no basta: para $x=1,\ y=0,\ z=1$ se cumple $x+y=x+z$ ($1=1$), pero $y\neq z$. Falla la segunda: $x\cdot y=0$ y $x\cdot z=1$.

*(Añadido)* En la diapositiva de Boole, De Morgan aparece con el $+$ primero; en la de lógica, con el $\land$ primero. El contenido es el mismo.

### Funciones booleanas

> [!abstract] Definición
> Una **función booleana** es una aplicación $f:\mathbb{B}^n \to \mathbb{B}$. Se denota $\mathcal{F}_n$ el conjunto de todas las funciones booleanas de $n$ variables: $\mathcal{F}_n=\{f:\mathbb{B}^n \to \mathbb{B} \mid f \text{ aplicación}\}$.

En palabras: una función booleana recibe $n$ bits y devuelve **un** bit.

```mermaid
flowchart LR
    A["entrada (x1, ..., xn) de B^n"] --> F["f"] --> S["salida f(x1, ..., xn) de B"]
```

Ejemplos de la diapositiva, evaluados por la profesora en todas las entradas:

| # | Función | Evaluación | Puerta |
|:-:|---|---|:-:|
| 1 | $f(x)=x$ | $f(0)=0$, $f(1)=1$ | |
| 2 | $f(x)=\bar{x}$ | $f(0)=1$, $f(1)=0$ (invierte el valor) | NOT |

| $x$ | $y$ | 3 · $x+y$ | 4 · $x\cdot y$ |
|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 |

Las columnas 3 y 4 son las puertas **OR** y **AND**. Con $n=2$ hay $2^2=4$ entradas. El ejemplo 5, $f(x,y,z)=\bar{x}\cdot z+y$ ($n=3$, $2^3=8$ entradas), es de deberes: evalúalo tú, sustituyendo y calculando en cada entrada como hace la profesora.

> [!info] Numeración
> La Guía de estudio lista las funciones booleanas en 1.7. Las diapositivas las dan aquí, tras el álgebra de Boole y antes de las puertas.

## 1.6 Puertas lógicas

> [!abstract] Definición
> Una **puerta lógica** es un operador que transforma uno o dos valores binarios $x, y$ en un valor binario de salida. Es un elemento de $\mathcal{F}_n$ ($n=1$ o $2$): la **versión física** de una función booleana. Hay **siete**: OR, AND, XOR, NOT, NOR, NAND, XNOR. Las **básicas** son OR, AND y NOT.

En palabras: cada puerta es una función booleana con su dibujo. La tabla recoge el resumen de la pizarra (pág. 132) y las diapositivas de cada puerta. Equivalencias conector ↔ puerta: [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos#Traducción lógica ↔ Logisim|tabla de traducción]].

| Puerta | Símbolo | Función booleana | Cuándo vale 1 | Salida para $(0,0),(0,1),(1,0),(1,1)$ |
|---|---|---|---|---|
| **OR** | ![[LMD-t1-puerta-or.svg\|110]] | $x+y$ | si alguna entrada es 1 | 0, 1, 1, 1 |
| **AND** | ![[LMD-t1-puerta-and.svg\|110]] | $x\cdot y$ | solo si $x=y=1$ | 0, 0, 0, 1 |
| **NOT** | ![[LMD-t1-puerta-not.svg\|110]] | $\bar{x}$ | invierte el valor | $x=0\to1$, $x=1\to0$ |
| **XOR** («o exclusiva») | ![[LMD-t1-puerta-xor.svg\|110]] | $x\oplus y=\overline{x\cdot y}\cdot(x+y)=(\bar{x}+\bar{y})\cdot(x+y)$ | cuando $x\neq y$ | 0, 1, 1, 0 |
| **NOR** | ![[LMD-t1-puerta-nor.svg\|110]] | $\overline{x+y}=\bar{x}\cdot\bar{y}$ | solo si $x=y=0$ (1º OR, 2º NOT) | 1, 0, 0, 0 |
| **NAND** | ![[LMD-t1-puerta-nand.svg\|110]] | $\overline{x\cdot y}=\bar{x}+\bar{y}$ | salvo si $x=y=1$ (1º AND, 2º NOT) | 1, 1, 1, 0 |
| **XNOR** | ![[LMD-t1-puerta-xnor.svg\|110]] | $\overline{x\oplus y}=x\cdot y+\bar{x}\cdot\bar{y}$ | cuando $x=y$ | 1, 0, 0, 1 |

- **La bolita** del símbolo es una **negación** (NOT, NOR, NAND, XNOR).
- **Circuito eléctrico** (0 apagado, 1 encendido): OR son dos interruptores **en paralelo** (basta uno encendido); AND, dos **en serie** (hacen falta los dos).
- **Símbolos equivalentes:** NOR = OR + NOT $\equiv$ AND con las entradas negadas; NAND = AND + NOT $\equiv$ OR con las entradas negadas; XNOR = XOR + NOT. Las dos primeras son De Morgan.
- **XOR construida con otras puertas** (pizarra p. 145): NAND y OR, y su salida a una AND: $\overline{x\cdot y}\cdot(x+y)$. Comprobado: 0, 1, 1, 0.
- XNOR es el **bicondicional** $p \leftrightarrow q$ de [[#1.2.5 Bicondicional]].

> [!tip] Chuleta de De Morgan
> Es una **regla fija**: no hay que memorizar dónde aplicarla. Cuando hay una **barra sobre una suma o un producto**, se cambia el operador y se niega cada término. La doble negación se cancela.
> $$\overline{x+y}=\bar{x}\cdot\bar{y}\qquad\qquad \overline{x\cdot y}=\bar{x}+\bar{y}$$
> Truco de la profesora: $\overline{+}=\cdot$, $\overline{\cdot}=+$, $\bar{\bar{x}}=x$.
> **Dónde aparece:**
>  ① puertas NOR y NAND; 
>  ② construir XOR y XNOR; 
>  ③ simplificar tras eliminar $\to$ ([[#1.4 Leyes lógicas fundamentales|1.4]]); 
>  ④ comprobar equivalencia de circuitos.
> **Ejemplo (XNOR):** $\overline{(\bar{x}+\bar{y})\cdot(x+y)}=\overline{\bar{x}+\bar{y}}+\overline{x+y}=x\cdot y+\bar{x}\cdot\bar{y}$.
> **En un desarrollo** basta escribir «De Morgan»: no hace falta decir si es la 1 o la 2.

## 1.7 Circuitos lógicos

> [!abstract] Definición
> Las puertas se combinan entre sí para formar **circuitos lógicos**, que son también elementos de $\mathcal{F}_n$. Un circuito de $n$ entradas calcula una función booleana de $n$ variables.

Método (Tipo 3 de la guía de exalumnos). Comprobación: [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos#B. Obtener la función de un circuito dado (Tipo 3)|Logisim, flujo B]].

| Dirección | Cómo se hace |
|---|---|
| ① Circuito → expresión | Rotular **cada cable** con su expresión, de izquierda a derecha, hasta la salida. |
| ② Expresión → circuito | Empezar por la operación más interior. Una puerta por operación; las variables son las entradas. |

- **Ejemplo ① de clase** (pizarra p. 165–166): OR de $x,y$, luego NOT, y AND con el NOT de $z$. Cables: $x+y$, $\overline{x+y}$, $\bar{z}$. Salida: $f(x,y,z)=\overline{x+y}\cdot\bar{z}$.
- *(Añadido)* **Ejemplo ②:** $f(x,y)=\bar{x}\cdot y+x\cdot\bar{y}$ necesita 2 NOT, 2 AND y 1 OR. Sale 0, 1, 1, 0: es una XOR.
- **Equivalencia de circuitos:** dos circuitos son equivalentes si dan la misma salida para todas las entradas. Se halla la $f$ de cada uno, se hace su **tabla de verdad** (una columna por cable intermedio) y se comparan las columnas finales. Ejemplo de clase (p. 168–169): A $=\overline{x+y}$ (OR y NOT) y B $=\bar{x}\cdot\bar{y}$ (dos NOT y AND) dan 1, 0, 0, 0 en las dos: son **equivalentes**, por De Morgan.

### Suma binaria y semisumador

Se suma igual que en decimal, de derecha a izquierda y con «llevadas». En $\mathbb{B}=\{0,1\}$: $0+0=0$, $0+1=1+0=1$ y $1+1=10$ (escribo 0 y llevo 1).

> [!example] Ejemplo de la diapositiva: $0011+1011$
> | Posición | Bits sumados | Suma | Escribo | Llevo |
> |:-:|:-:|:-:|:-:|:-:|
> | 0 (derecha) | $1+1$ | 10 | 0 | 1 |
> | 1 | $1+1+1$ (con la llevada) | 11 | 1 | 1 |
> | 2 | $0+0+1$ | 1 | 1 | 0 |
> | 3 | $0+1+0$ | 1 | 1 | 0 |
>
> Resultado: $1110$. Comprobación en decimal: $3+11=14=1110_2$.

El **semisumador** suma dos números de 1 bit, $x,y\in\mathbb{B}$, y tiene dos salidas: $S$ (el bit de **suma**) y $C$ (el **acarreo**, lo que se lleva).

| $x$ | $y$ | $S$ | $C$ |
|:-:|:-:|:-:|:-:|
| 0 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 1 |

$S$ coincide con la **XOR** ($S=x\oplus y$) y $C$ con la **AND** ($C=x\cdot y$). Comprobado: $1+1=10$ da $S=0$, $C=1$.

> [!info] *(Añadido)* No visto en clase
> El semisumador no admite acarreo de entrada. En la posición 1 del ejemplo hay tres bits ($x$, $y$ y la llevada). Para sumar números de varios bits se encadenan **sumadores completos**: dos semisumadores y una OR. Esta es la base de la suma en un procesador.

## Enlaces

- Clases: [[LMD-S01 - Tutoría inicial]] · [[LMD-S02 - Lógica proposicional]] · [[LMD-S03 - Álgebras de Boole]] · [[LMD-S04 - Puertas y circuitos lógicos]]
- Conceptos: [[Condición necesaria y suficiente]] · [[Implicación, recíproco y contraejemplo]] · [[Múltiplos y divisibilidad]] · [[Continuidad y derivabilidad]] · [[Propiedades conmutativa, asociativa y distributiva]]
- Ejercicios: [[LMD-Ejercicios-Deberes-S02]] · hoja [[Ejs_Tema_1.pdf]]
- Herramientas y método: [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos]] · [[LMD - Material de exalumnos]] · [[LMD - Metodología de estudio]]
