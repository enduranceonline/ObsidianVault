---
asignatura: algebra
tipo: ejercicios
actividad: Actividad 3 (C1)
coleccion: ejs_tema3 (UC3)
temas: [T4]
entrega: 2027-01-31
puntuacion: 10 preguntas · 1 punto cada una
---

# Actividad 3 (C1): Matrices, rango y sistemas

> [!tip] Colección asociada
> `ejs_tema3` (UC3) = [[T4 Sistemas de ecuaciones lineales y matrices]]
> Reparto: **§4.2.1 Matrices (determinante, inversa, rango) → 7 preguntas (P1–P7)** · **§4.2.2 Discusión de sistemas → 2 preguntas (P8–P9)** · **§4.1 Resolución de sistemas → 1 pregunta (P10)**

## Bloque 1: matriz $3\times3$ con parámetro $b$ (P1–P3)

$$
A=\begin{pmatrix}7 & 4 & -5\\ 23 & b & 1\\ 1 & 0 & 8\end{pmatrix}
$$

### P1 · Regularidad
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T4 Sistemas de ecuaciones lineales y matrices]] §4.2.1 (determinante y matriz regular)

La matriz $A$ no es regular para ningún valor de $b$.

- Verdadero
- Falso

### P2 · Existencia de inversa
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T4 Sistemas de ecuaciones lineales y matrices]] §4.2.1 (determinante e inversa)

Existe más de un valor de $b$ para el que la matriz $A$ tiene inversa.

- Verdadero
- Falso

### P3 · Rango 2
- **Tipo:** respuesta numérica · 1 punto
- **Tema:** [[T4 Sistemas de ecuaciones lineales y matrices]] §4.2.1 (rango)

¿Para qué valor de $b$ tiene la matriz $A$ rango 2?

## Bloque 2: matriz $3\times4$ con parámetros $b$ y $c$ (P4–P7)

$$
A=\begin{pmatrix}1 & 0 & -1 & 2\\ b & 0 & 1 & -2\\ -2 & c & 2 & -4\end{pmatrix}
$$

### P4 · Posibles rangos
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T4 Sistemas de ecuaciones lineales y matrices]] §4.2.1 (rango)

El rango de la matriz $A$ puede ser 1, 2, 3 o 4, según los valores de $b$ y $c$.

- Verdadero
- Falso

### P5 · Menores con las dos últimas columnas
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T4 Sistemas de ecuaciones lineales y matrices]] §4.2.1 (menores y determinantes)

Cualquier menor de orden 3 que contenga las dos últimas columnas de $A$ tendrá determinante igual a 0.

- Verdadero
- Falso

### P6 · Condición para rango 3
- **Tipo:** respuesta numérica · 1 punto
- **Tema:** [[T4 Sistemas de ecuaciones lineales y matrices]] §4.2.1 (rango con parámetros)

Para que $A$ tenga rango 3, es necesario que $c\neq0$ y que $b$ sea distinto de...

### P7 · Condición para rango 2
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T4 Sistemas de ecuaciones lineales y matrices]] §4.2.1 (rango con parámetros)

Para que $A$ tenga rango 2, es necesario que $c\neq0$.

- Verdadero
- Falso

## Bloque 3: sistema $4\times3$ con parámetro $c$ (P8–P10)

$$
\begin{cases}
x - y + 2z = 1\\
4x - 3z = -7\\
-2x + y + 3z = 5\\
7x - 7y - 3z = c
\end{cases}
$$

### P8 · Tipos posibles del sistema
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T4 Sistemas de ecuaciones lineales y matrices]] §4.2.2 Discusión de sistemas con matrices (Rouché–Frobenius)

Según el valor de $c$, el sistema puede ser compatible determinado, compatible indeterminado o incompatible.

- Verdadero
- Falso

### P9 · Compatibilidad
- **Tipo:** respuesta numérica · 1 punto
- **Tema:** [[T4 Sistemas de ecuaciones lineales y matrices]] §4.2.2 Discusión de sistemas con matrices

Fíjate en que el rango de la matriz asociada del sistema es siempre 3 (no depende de $c$). ¿Para qué valor de $c$ el rango de la matriz asociada es igual al rango de la matriz ampliada?

### P10 · Resolución
- **Tipo:** respuesta numérica · 1 punto
- **Tema:** [[T4 Sistemas de ecuaciones lineales y matrices]] §4.1 Sistemas de ecuaciones lineales

Para el único caso en que el sistema tiene solución, ¿cuál es el valor de $y$ en la solución?
