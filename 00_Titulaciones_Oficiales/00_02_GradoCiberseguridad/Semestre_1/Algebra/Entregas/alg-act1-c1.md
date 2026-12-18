---
asignatura: algebra
tipo: ejercicios
actividad: Actividad 1 (C1)
coleccion: ejs_tema1 (UC1)
temas: [T1, T2]
entrega: 2027-01-31
puntuacion: 10 preguntas · 1 punto cada una
---

# Actividad 1 (C1): Conjuntos, aplicaciones y combinatoria

> [!tip] Colección asociada
> `ejs_tema1` (UC1) = [[T1 Conjuntos, relaciones y aplicaciones]] + [[T2 Introducción a la combinatoria]]
> Reparto: **T1 → 4 preguntas (P7–P10)** · **T2 → 6 preguntas (P1–P6)**

## P1 · Permutaciones con repetición
- **Tipo:** respuesta única · 1 punto
- **Tema:** [[T2 Introducción a la combinatoria]] §2.2.2 Permutaciones con repetición

¿Cuántos valores diferentes podemos obtener reordenando de todas las formas posibles los dígitos del número 34243321?

- A. $1680$
- B. $840$
- C. $3360$
- D. $34243321$

## P2 · Variaciones sin repetición
- **Tipo:** respuesta múltiple (hasta 4) · 1 punto
- **Tema:** [[T2 Introducción a la combinatoria]] §2.2.5 Variaciones sin repetición

Un sistema genera códigos de 3 dígitos usando números del 0 al 9, pero no permite repetir ningún dígito. ¿Cuántos códigos diferentes hay?

- A. $10^3$
- B. Es un problema de contar variaciones
- C. $3!$
- D. $10\cdot 9\cdot 8$

## P3 · Variaciones con repetición
- **Tipo:** respuesta múltiple (hasta 4) · 1 punto
- **Tema:** [[T2 Introducción a la combinatoria]] §2.2.6 Variaciones con repetición

¿Cuántas palabras de 4 letras podemos formar con las 27 letras del abecedario?

- A. $531441$
- B. $27^4$
- C. $\binom{27}{4}$
- D. $\dfrac{27!}{4!}$

## P4 · Combinaciones sin repetición
- **Tipo:** respuesta única · 1 punto
- **Tema:** [[T2 Introducción a la combinatoria]] §2.2.3 Combinaciones sin repetición (enlace con [[T1 Conjuntos, relaciones y aplicaciones]] §1.1.3 Partes de un conjunto)

¿Cuántos subconjuntos de 6 elementos tiene en total un conjunto formado por 8 elementos?

- A. $\binom{6}{8}$
- B. $28$
- C. $8^2$
- D. Estamos contando permutaciones sin repetición
- E. Estamos contando combinaciones con repetición

> [!warning] En la captura la opción C se lee «82». Lo he transcrito como $8^2$, por analogía con el exponente de la opción A de P2. Compruébalo en el cuestionario.

## P5 · Permutaciones sin repetición
- **Tipo:** respuesta única · 1 punto
- **Tema:** [[T2 Introducción a la combinatoria]] §2.2.1 Permutaciones sin repetición

Una empresa registra 7 usuarios en un sistema. Si se quiere ordenar a los usuarios según su prioridad de acceso, ¿cuántos órdenes posibles existen?

- A. $7!$
- B. $\binom{7}{7}$
- C. $7\cdot 6\cdot 5$
- D. Es un problema de contar permutaciones con repetición

## P6 · Combinaciones con repetición
- **Tipo:** respuesta múltiple (hasta 4) · 1 punto
- **Tema:** [[T2 Introducción a la combinatoria]] §2.2.4 Combinaciones con repetición

Un algoritmo permite generar una clave seleccionando 3 símbolos distintos o iguales entre 5 posibles, sin importar el orden en que se seleccionen. ¿Cuántas claves diferentes se pueden generar?

- A. $\binom{7}{5}$
- B. $\binom{7}{3}$
- C. $\binom{5}{3}$
- D. $\binom{3}{5}$

## P7 · Aplicaciones entre conjuntos finitos
- **Tipo:** respuesta múltiple (hasta 4) · 1 punto
- **Tema:** [[T1 Conjuntos, relaciones y aplicaciones]] §1.3.1 Aplicaciones inyectivas, sobreyectivas y biyectivas

Consideramos una función $f: A\to B$ tal que el codominio es un subconjunto del dominio, es decir, $B\subseteq A$. Supongamos que $A$ es **finito** y el codominio está estrictamente contenido en el dominio, $B\subsetneq A$.

- A. $f$ debe ser sobreyectiva
- B. $f$ no puede ser inyectiva
- C. $f$ puede ser biyectiva
- D. $f$ no puede ser biyectiva

## P8 · Aplicaciones entre conjuntos infinitos
- **Tipo:** respuesta única · 1 punto
- **Tema:** [[T1 Conjuntos, relaciones y aplicaciones]] §1.3.1 + §1.3.4 Numerabilidad

El mismo enunciado que P7, pero ahora $A$ es **infinito** y $B\subsetneq A$.

- A. $f$ debe ser sobreyectiva
- B. $f$ no puede ser inyectiva
- C. $f$ puede ser biyectiva
- D. $f$ no puede ser biyectiva

## P9 · Biyecciones y numerabilidad
- **Tipo:** respuesta múltiple (hasta 4) · 1 punto
- **Tema:** [[T1 Conjuntos, relaciones y aplicaciones]] §1.3.1 + §1.3.4 Numerabilidad

Selecciona todas las opciones correctas:

- A. $f(x)=2x$ es una biyección entre $A=\mathbb{Z}$ y $B=\{\text{enteros pares}\}$
- B. Si $A=\mathbb{R}$ y $B=\mathbb{Z}$, existe alguna función $f:A\to B$ inyectiva
- C. $f(x)=\lfloor x\rfloor$ es una sobreyección entre $A=\mathbb{R}$ y $B=\mathbb{Z}$
- D. Si $A=\mathbb{Q}$ y $B=\mathbb{Z}$, existe alguna función $f:A\to B$ biyectiva

## P10 · Equipotencia
- **Tipo:** verdadero/falso · 1 punto
- **Tema:** [[T1 Conjuntos, relaciones y aplicaciones]] §1.3.4 Numerabilidad

Hay *más* números enteros que números enteros pares, es decir, el conjunto de los enteros *no* es equipotente al de los enteros pares.

- Verdadero
- Falso
