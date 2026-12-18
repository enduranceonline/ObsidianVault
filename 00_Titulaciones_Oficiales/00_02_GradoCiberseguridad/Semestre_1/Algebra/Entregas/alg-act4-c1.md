---
asignatura: algebra
tipo: ejercicios
actividad: Actividad 4 (C1)
coleccion: ejs_tema4 (UC4)
temas: [T5]
entrega: 2027-01-31
puntuacion: 8 preguntas · 1,25 puntos cada una
---

# Actividad 4 (C1): Espacios vectoriales, aplicaciones lineales y diagonalización

> [!tip] Colección asociada
> `ejs_tema4` (UC4) = [[T5 Espacios vectoriales, aplicaciones lineales y diagonalización]]
> Reparto: **§5.1 Espacios vectoriales → 3 preguntas (P1–P3)** · **§5.2 Aplicaciones lineales → 3 preguntas (P4–P6)** · **§5.3 Diagonalización → 2 preguntas (P7–P8)**
> Apoyos de otros temas: rango ([[T4 Sistemas de ecuaciones lineales y matrices]] §4.2.1) en P1–P3 y P6; composición ([[T1 Conjuntos, relaciones y aplicaciones]] §1.3.2) en P4 y P6.

## Bloque 1: conjunto de vectores (P1–P3)

$$
S=\{(-1,0,1),\ (0,4,-2),\ (2,a,0),\ (b,0,0)\}
$$

### P1 · Base
- **Tipo:** verdadero/falso · 1,25 puntos
- **Tema:** [[T5 Espacios vectoriales, aplicaciones lineales y diagonalización]] §5.1.3 Sistemas libres, sistemas generadores y bases (y §5.1.1 Dependencia lineal)

El conjunto $S$ puede ser una base de $\mathbb{R}^3$ para algunos valores de $a$ y $b$.

- Verdadero
- Falso

### P2 · Sistema generador
- **Tipo:** verdadero/falso · 1,25 puntos
- **Tema:** [[T5 Espacios vectoriales, aplicaciones lineales y diagonalización]] §5.1.3

El conjunto $S$ es un sistema generador de $\mathbb{R}^3$ $\forall b\neq0$.

- Verdadero
- Falso

> [!warning] En la captura pone «ℝ³ b≠0» y parece que falta el cuantificador. Lo he interpretado como $\forall b\neq0$.

### P3 · Valores de $a$ para que genere
- **Tipo:** respuesta múltiple (hasta 4) · 1,25 puntos
- **Tema:** [[T5 Espacios vectoriales, aplicaciones lineales y diagonalización]] §5.1.3

Selecciona todas las afirmaciones correctas sobre el conjunto $S$:

- A. Es generador para $a\neq4$.
- B. Es generador para $a=-4$.
- C. Es generador para $a\neq-4$.
- D. Es generador para $a=b=4$.

## Bloque 2: aplicaciones lineales (P4–P6)

Sean $f:\mathbb{R}^3\to\mathbb{R}^4$ y $g:\mathbb{R}^4\to\mathbb{R}^2$ las aplicaciones lineales dadas por:

$$
\begin{aligned}
f(x,y,z) &= (3x-y,\ y+2z,\ x-y+z,\ 2x)\\
g(x,y,z,t) &= (x+y-2t,\ x-y+z-t)
\end{aligned}
$$

### P4 · Composición $g\circ f$
- **Tipo:** respuesta única · 1,25 puntos
- **Tema:** [[T5 Espacios vectoriales, aplicaciones lineales y diagonalización]] §5.2 Aplicaciones lineales + [[T1 Conjuntos, relaciones y aplicaciones]] §1.3.2 Composición de aplicaciones

¿Cuál o cuáles de las siguientes opciones sobre la composición $g\circ f$ son correctas?

- A. $g(f(x,y,z))=(-x+2z,\ 2x-3y-z)$
- B. No es posible calcular la composición $g\circ f$.
- C. $g(f(x,y,z))=(-x-2z,\ 2x+3y-z)$
- D. $g\circ f=f\circ g$

### P5 · Matriz de $f$ en la base canónica
- **Tipo:** respuesta única · 1,25 puntos
- **Tema:** [[T5 Espacios vectoriales, aplicaciones lineales y diagonalización]] §5.2.1 Representación matricial

¿Cuál de las siguientes matrices representa a $f$ en la base canónica?

- A. $\begin{pmatrix}3 & -1 & 0\\ 0 & 1 & 2\\ 1 & -1 & 1\\ 2 & 0 & 0\end{pmatrix}$
- B. $\begin{pmatrix}3 & 1 & 0\\ 0 & 1 & 2\\ 1 & -1 & 1\\ 2 & 0 & 0\end{pmatrix}$
- C. $\begin{pmatrix}3 & 0 & 1 & 2\\ -1 & 1 & -1 & 0\\ 0 & 2 & 1 & 0\end{pmatrix}$
- D. $\begin{pmatrix}3 & 0 & 1 & 2\\ 1 & 1 & -1 & 0\\ 0 & 2 & 1 & 0\end{pmatrix}$

### P6 · Matrices de la composición y rangos
- **Tipo:** respuesta múltiple (hasta 5) · 1,25 puntos
- **Tema:** [[T5 Espacios vectoriales, aplicaciones lineales y diagonalización]] §5.2.1 Representación matricial (con rango de [[T4 Sistemas de ecuaciones lineales y matrices]] §4.2.1)

Sean $A$ la matriz de $f$ y $B$ la matriz de $g$ en las bases canónicas. Selecciona todas las respuestas correctas:

- A. La matriz de la composición $g\circ f$ es $BA$.
- B. La matriz de la composición $f\circ g$ es $AB$.
- C. La matriz de $g\circ f$ tiene tamaño $2\times3$.
- D. $\operatorname{rank}(A)=3$.
- E. $\operatorname{rank}(B)=2$.

## Bloque 3: diagonalización (P7–P8)

### P7 · Multiplicidades y diagonalizabilidad
- **Tipo:** verdadero/falso · 1,25 puntos
- **Tema:** [[T5 Espacios vectoriales, aplicaciones lineales y diagonalización]] §5.2.2 Vectores propios y valores propios + §5.3 Diagonalización

Para la matriz

$$
\begin{pmatrix}1 & 2\\ 2 & -1\end{pmatrix}
$$

las multiplicidades algebraica y geométrica son diferentes y, por tanto, no es diagonalizable en $\mathbb{R}$.

- Verdadero
- Falso

### P8 · Elegir la diagonalización correcta
- **Tipo:** respuesta única · 1,25 puntos
- **Tema:** [[T5 Espacios vectoriales, aplicaciones lineales y diagonalización]] §5.3 Diagonalización

¿Cuál de las siguientes opciones representa la diagonalización de la matriz

$$
A=\begin{pmatrix}-1 & 0 & 5\\ 1 & 0 & 2\\ -2 & 0 & 1\end{pmatrix}?
$$

- A. $P_1=\begin{pmatrix}1&0&1\\0&1&0\\0&0&1\end{pmatrix},\quad D_1=\begin{pmatrix}-1&0&0\\0&2&0\\0&0&3\end{pmatrix}$
- B. $P_2=\begin{pmatrix}1&1&0\\0&1&1\\1&0&1\end{pmatrix},\quad D_2=\begin{pmatrix}-1&0&0\\0&1&0\\0&0&2\end{pmatrix}$
- C. $P_3=\begin{pmatrix}0&1&0\\1&0&0\\0&0&1\end{pmatrix},\quad D_3=\begin{pmatrix}0&0&0\\0&1&0\\0&0&-1\end{pmatrix}$
- D. Ninguna de las anteriores
