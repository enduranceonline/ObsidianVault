---
tipo: concepto
asignatura: Lógica y Matemática Discreta
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
origen: "[[LMD-S02 - Lógica proposicional]]"
temas: [T1]
tags: [concepto, logica, implicacion, condicion-necesaria, condicion-suficiente]
---

# Condición necesaria y condición suficiente

> **Por qué está aquí:** en la [[LMD-S02 - Lógica proposicional|sesión 2]] la profesora definió las condiciones necesaria y suficiente con los múltiplos de 6 y de 3, y pidió «explicarlo con más ejemplos matemáticos bien detallados». Es la lectura en palabras de $p \to q$ y de $p \leftrightarrow q$ ([[LMD-T1 - Lógica proposicional#1.2.4 Implicación|1.2.4]] y [[LMD-T1 - Lógica proposicional#1.2.5 Bicondicional|1.2.5]]).

## La idea en una frase

> [!definition] Definición (diapositivas de la profesora)
> Sean $p$ y $q$ dos proposiciones lógicas.
> - $q$ es **condición necesaria** de $p$ si se cumple $p \to q$.
> - $q$ es **condición suficiente** de $p$ si se cumple $q \to p$.

> [!tip] La versión sin enredos
> En una implicación $p \to q$:
> - **$p$ es suficiente para $q$**: *basta* con que se dé $p$ para que se dé $q$.
> - **$q$ es necesaria para $p$**: *sin $q$ no puede darse $p$* (es imprescindible).
>
> Equivalente por el contrarrecíproco: $q$ necesaria para $p$ significa $\lnot q \to \lnot p$, es decir, «si no se da $q$, tampoco $p$».

La definición de la diapositiva intercambia los papeles de $p$ y $q$ de una frase a otra, y eso confunde. Conviene fijar **una sola flecha** y leerla en los dos sentidos:

| Lectura de $A \to B$ | Se dice | Significa |
|---|---|---|
| $A$ → $B$ | $A$ es **suficiente** para $B$ | Basta $A$ para tener $B$ |
| $A$ → $B$ | $B$ es **necesaria** para $A$ | Sin $B$ no hay $A$ |

## Las cuatro posibilidades

Para saber qué relación hay entre $A$ y $B$ se comprueban **las dos flechas**, cada una con su argumento general o su contraejemplo:

| $A \to B$ | $B \to A$ | Conclusión sobre $A$ respecto de $B$ |
|:-:|:-:|---|
| V | F | $A$ es **suficiente pero no necesaria** |
| F | V | $A$ es **necesaria pero no suficiente** |
| V | V | $A$ es **necesaria y suficiente** (equivalen: $A \leftrightarrow B$) |
| F | F | **Ni necesaria ni suficiente** |

## Visto con conjuntos

$A \to B$ equivale a que **el conjunto de casos de $A$ está dentro del de $B$**. Lo que está *dentro* (más restrictivo) es **suficiente**; lo que *contiene* (más general) es **necesario**.

```mermaid
flowchart LR
  M12["Múltiplos de 12"] -->|"están dentro de"| M6["Múltiplos de 6"]
  M6 -->|"están dentro de"| M3["Múltiplos de 3"]
  M3 -->|"están dentro de"| Z["Enteros"]
```

Ser múltiplo de 12 **basta** para ser múltiplo de 6 (suficiente). Ser múltiplo de 3 es **imprescindible** para ser múltiplo de 6 (necesario).

## El ejemplo de clase, con los cuatro enunciados

$A$ = «ser múltiplo de 6», $B$ = «ser múltiplo de 3».

- **$A \to B$ es V.** Si $n = 6x$, entonces $n = 3(2x)$, que es múltiplo de 3.
- **$B \to A$ es F.** Contraejemplo: 9 es múltiplo de 3 y $9 = 6 \cdot 1{,}5$ no es múltiplo de 6. (También 3, 15, 21…)

| Enunciado | ¿V o F? | Por qué |
|---|:-:|---|
| Ser múltiplo de 6 es condición **suficiente** de ser múltiplo de 3 | **V** | $A \to B$ |
| Ser múltiplo de 6 **no** es condición **necesaria** de ser múltiplo de 3 | **V** | $B \to A$ es falsa (9) |
| Ser múltiplo de 3 es condición **necesaria** de ser múltiplo de 6 | **V** | $A \to B$ |
| Ser múltiplo de 3 **no** es condición **suficiente** de ser múltiplo de 6 | **V** | $B \to A$ es falsa (9) |

Los cuatro enunciados dicen **lo mismo** dos veces, visto desde cada lado. Si se juntan las dos flechas, la profesora lo expresó con el bicondicional: «ser múltiplo de 2 **y** de 3» es **necesaria y suficiente** para ser múltiplo de 6 (ver [[LMD-S02 - Lógica proposicional|la clase]]).

## Más ejemplos, comprobados a mano

En cada caso aparece $A \to B$, $B \to A$ y la conclusión. Un contraejemplo basta para dar por F una flecha.

| # | $A$ | $B$ | $A \to B$ | $B \to A$ | Conclusión sobre $A$ |
|---|---|---|---|---|---|
| 1 | $x > 10$ | $x > 5$ | **V** ($x > 10 > 5$) | **F** (6) | Suficiente, no necesaria |
| 2 | $n$ múltiplo de 4 | $n$ par | **V** ($4k = 2 \cdot 2k$) | **F** (6) | Suficiente, no necesaria |
| 3 | $x = 3$ | $x^2 = 9$ | **V** ($3^2 = 9$) | **F** ($x = -3$) | Suficiente, no necesaria |
| 4 | $n$ termina en 0 | $n$ múltiplo de 5 | **V** ($10k = 5 \cdot 2k$) | **F** (15) | Suficiente, no necesaria |
| 5 | $f$ derivable en $a$ | $f$ continua en $a$ | **V** (teorema) | **F** ($\lvert x \rvert$ en 0) | Suficiente, no necesaria |
| 6 | Cuadrilátero es un cuadrado | Cuadrilátero tiene 4 ángulos rectos | **V** | **F** (rectángulo de $2 \times 1$) | Suficiente, no necesaria |
| 7 | $x \ge 0$ | $x^2 = x$ | **F** ($x = 2$: $4 \neq 2$) | **V** ($x^2 = x$ solo si $x = 0$ o $x = 1$) | **Necesaria, no suficiente** |
| 8 | $n^2$ par | $n$ par | **V** | **V** | **Necesaria y suficiente** |
| 9 | $a \cdot b = 0$ (en $\mathbb{R}$) | $a = 0$ o $b = 0$ | **V** | **V** | **Necesaria y suficiente** |
| 10 | $n$ termina en 0 o en 5 | $n$ múltiplo de 5 | **V** | **V** | **Necesaria y suficiente** |
| 11 | La suma de cifras de $n$ es múltiplo de 3 | $n$ múltiplo de 3 | **V** | **V** | **Necesaria y suficiente** |

**Demostraciones de los casos «V» menos evidentes**

- **Caso 8** ($n^2$ par ⟺ $n$ par):
  - ($\Leftarrow$) Si $n = 2k$, entonces $n^2 = 4k^2 = 2(2k^2)$, par.
  - ($\Rightarrow$) **Por contraposición**: si $n$ es impar, $n = 2k+1$ y $n^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$, impar.
- **Caso 9** ($ab = 0$ ⟺ $a = 0$ o $b = 0$):
  - ($\Leftarrow$) Si $a = 0$ o $b = 0$, el producto es 0.
  - ($\Rightarrow$) Si $ab = 0$ y $a \neq 0$, se divide entre $a$ y queda $b = 0$.
- **Caso 11** (criterio del 3): ejemplo $123$: $1 + 2 + 3 = 6$ es múltiplo de 3 y $123 = 3 \cdot 41$. Es un criterio conocido; aquí lo uso solo como ejemplo.

> [!warning] Cuidado con el caso 7
> «$x \ge 0$» es **necesaria** para $x^2 = x$ (todo $x$ que cumple $x^2 = x$ es $\ge 0$), pero **no basta** (el 2 es $\ge 0$ y $2^2 \ne 2$). Aquí **$A$ es la condición más general**, por eso es necesaria. Es el caso contrario a los casos 1–6.

### Representación: $x > 10$ frente a $x > 5$ (caso 1)

```graph
bounds: [3, 3, 13, -1]
elements:
  - type: functiongraph
    def: ["f:0*x+2", 5, 13]
    att:
      strokeColor: "#2980b9"
  - type: functiongraph
    def: ["f:0*x+1", 10, 13]
    att:
      strokeColor: "#c0392b"
  - type: point
    def: [6, 2]
    att:
      name: "6"
  - type: point
    def: [7, 2]
    att:
      name: "7"
  - type: point
    def: [9, 2]
    att:
      name: "9"
  - type: point
    def: [11, 1]
    att:
      name: "11"
```

> [!example] Lectura esperada del gráfico
> El segmento **azul superior** representa $x > 5$ y el **rojo inferior** representa $x > 10$ (los extremos 5 y 10 no están incluidos, porque la desigualdad es estricta). El rojo queda **completamente dentro** del azul: todo $x > 10$ cumple $x > 5$ (suficiente), pero no al revés. Los puntos **6, 7 y 9** están en el azul y no en el rojo: son los **contraejemplos** de «$x > 5 \to x > 10$». El punto 11 está en los dos.

## Un ejemplo de ciberseguridad *(añadido, ilustrativo; no es del curso)*

«Conocer la contraseña» es **necesaria** para entrar en una cuenta protegida, pero si hay verificación en dos pasos **no es suficiente**: hace falta además el segundo factor. «Conocer la contraseña y tener el segundo factor» es necesaria y suficiente.

## Conexión con Álgebra y Criptografía *(añadido)*

El caso 9 ($ab = 0 \Rightarrow a = 0$ o $b = 0$) **solo vale en $\mathbb{R}$**. En aritmética modular falla: en $\mathbb{Z}_6$, $2 \cdot 3 \equiv 0 \pmod 6$ y ni el 2 ni el 3 son 0. La implicación contraria ($a = 0$ o $b = 0 \Rightarrow ab = 0$) se cumple siempre. Ahí se ve que **una condición puede ser necesaria en un conjunto y dejar de serlo en otro**.

## Errores típicos

| Error | Corrección |
|---|---|
| Intercambiar «necesaria» y «suficiente» | Escribe la flecha ($A \to B$) y léela: $A$ **basta** para $B$ (suficiente); $B$ es **imprescindible** para $A$ (necesaria). |
| Probar una flecha con ejemplos | Para **refutar** vale un contraejemplo; para **demostrar** hace falta un argumento general. |
| Dar por válida la flecha contraria | $A \to B$ **no** garantiza $B \to A$. Se comprueba cada una por separado. |
| Olvidar el universo | Cambia el conjunto de números (caso 9) y puede cambiar la respuesta. |

## Practica (casos nuevos, sin relación con la hoja UC1)

Indica si $A$ es necesaria, suficiente, ambas o ninguna respecto de $B$. Primero hazlo a mano.

1. $A$: «$n$ es múltiplo de 10» · $B$: «$n$ es múltiplo de 5».
2. $A$: «$x > 2$» · $B$: «$x^2 > 4$».
3. $A$: «$\lvert x \rvert < 1$» · $B$: «$-1 < x < 1$».
4. $A$: «$n$ es par» · $B$: «$n$ es múltiplo de 6».

> [!solution]- Solución
> 1. $A \to B$ es V ($10k = 5 \cdot 2k$) y $B \to A$ es F (15). **Suficiente, no necesaria.**
> 2. $A \to B$ es V (si $x > 2$, entonces $x^2 > 4$) y $B \to A$ es F ($x = -3$: $9 > 4$ pero $-3 \not> 2$). **Suficiente, no necesaria.**
> 3. $\lvert x \rvert < 1$ significa justamente $-1 < x < 1$: las dos flechas son V. **Necesaria y suficiente.**
> 4. $A \to B$ es F (2 es par y no es múltiplo de 6) y $B \to A$ es V ($6k = 2 \cdot 3k$). **Necesaria, no suficiente.**

## Enlaces

- Clase: [[LMD-S02 - Lógica proposicional]]
- Tema: [[LMD-T1 - Lógica proposicional#1.2.4 Implicación|1.2.4 Implicación]] · [[LMD-T1 - Lógica proposicional#1.2.5 Bicondicional|1.2.5 Bicondicional]]
- Conceptos: [[Implicación, recíproco y contraejemplo]] · [[Múltiplos y divisibilidad]] · [[Continuidad y derivabilidad]] · [[Teorema de Pitágoras]]
- Ejercicios: [[LMD-Ejercicios-Deberes-S02]]
