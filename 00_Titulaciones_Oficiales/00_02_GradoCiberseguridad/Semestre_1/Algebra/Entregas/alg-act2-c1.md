---
asignatura: algebra
tipo: ejercicios
actividad: Actividad 2 (C1)
coleccion: ejs_tema2 (UC2)
temas: [T3]
entrega: 2027-01-31
puntuacion: 10 preguntas · 1 punto cada una
---

# Actividad 2 (C1): Divisibilidad, mcd y $\mathbb{Z}_n$

> [!tip] Colección asociada
> `ejs_tema2` (UC2) = [[T3 Aritmética entera y modular. Cuerpos finitos]]
> Reparto: **§3.1 Aritmética entera → 8 preguntas (P1–P8)** · **§3.2 Aritmética modular → 2 preguntas (P9–P10)**

## P1 · mcd y factores comunes
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T3 Aritmética entera y modular. Cuerpos finitos]] §3.1.1 Divisibilidad

Si $\text{mcd}(a,b)\neq 1$ y $\text{mcd}(b,c)\neq 1$, entonces $\text{mcd}(a,c)\neq 1$.

- Verdadero
- Falso

## P2 · Lema de Gauss
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T3 Aritmética entera y modular. Cuerpos finitos]] §3.1.1 Divisibilidad

Si $a\mid bc$ y $\text{mcd}(a,b)=1$, entonces $a\mid c$.

- Verdadero
- Falso

## P3 · Lema de Euclides
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T3 Aritmética entera y modular. Cuerpos finitos]] §3.1.3 Números primos

Sea $p$ un número primo. Si $p\mid bc$, entonces $p\mid b$ o $p\mid c$.

- Verdadero
- Falso

## P4 · Divisores comunes y mcd
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T3 Aritmética entera y modular. Cuerpos finitos]] §3.1.1 Divisibilidad

Cualquier divisor común de $a$ y $b$ divide a $\text{mcd}(a,b)$.

- Verdadero
- Falso

## P5 · Propiedades del mcd
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T3 Aritmética entera y modular. Cuerpos finitos]] §3.1.1 Divisibilidad

$\text{mcd}(a+1,b+1)=\text{mcd}(a,b)$.

- Verdadero
- Falso

## P6 · Combinaciones lineales y mcd
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T3 Aritmética entera y modular. Cuerpos finitos]] §3.1.1 Divisibilidad (identidad de Bézout)

Si un entero $n$ es una combinación lineal de dos números $a$ y $b$, entonces $n$ es un múltiplo de $\text{mcd}(a,b)$.

- Verdadero
- Falso

## P7 · Problema de las jarras (24 L y 18 L)
- **Tipo:** respuesta múltiple (hasta 4) · 1 punto
- **Tema:** [[T3 Aritmética entera y modular. Cuerpos finitos]] §3.1.1 Divisibilidad (aplicación de Bézout)

Tienes dos jarras de capacidades 24 L y 18 L, y un receptáculo muy grande donde puedes volcar agua de alguna de las jarras o sustraer agua. Marca todas las respuestas correctas:

- A. Puedes conseguir 62 L.
- B. Puedes conseguir cualquier cantidad que sea múltiplo de 12 L.
- C. Puedes conseguir 1 L, y por tanto puedes conseguir cualquier número entero de litros.
- D. Puedes conseguir cualquier cantidad que sea múltiplo de 6 L.

## P8 · Problema de las jarras (45 L y 75 L)
- **Tipo:** respuesta múltiple (hasta 4) · 1 punto
- **Tema:** [[T3 Aritmética entera y modular. Cuerpos finitos]] §3.1.1 Divisibilidad (aplicación de Bézout)

Tienes dos jarras de capacidades 45 L y 75 L, y un receptáculo muy grande donde puedes volcar agua de alguna de las jarras o sustraer agua (el mismo escenario visto en clase, con otras capacidades). Marca todas las respuestas correctas:

- A. Puedes conseguir 115 L.
- B. Puedes conseguir cualquier cantidad que sea múltiplo de 30 L.
- C. Puedes conseguir 1 L, y por tanto puedes conseguir cualquier número entero de litros.
- D. Puedes conseguir cualquier cantidad que sea múltiplo de 15 L.

## P9 · Divisores de cero en $\mathbb{Z}_{26}$
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T3 Aritmética entera y modular. Cuerpos finitos]] §3.2.1 Los anillos $\mathbb{Z}_n$

El elemento 18 es uno de los 11 divisores de cero de $\mathbb{Z}_{26}$.

- Verdadero
- Falso

## P10 · Invertibles en $\mathbb{Z}_{26}$
- **Tipo:** respuesta única · 1 punto
- **Tema:** [[T3 Aritmética entera y modular. Cuerpos finitos]] §3.2.1 Los anillos $\mathbb{Z}_n$

¿Cuántos elementos invertibles hay en $\mathbb{Z}_{26}$?

- A. $19$
- B. $3$
- C. $8$
- D. $7$

> [!tip] Conexión con [[Criptografía]]
> $\mathbb{Z}_{26}$ es el anillo en el que trabajan los cifrados clásicos sobre el alfabeto inglés (afín, Hill). Sus invertibles son las claves multiplicativas válidas.
