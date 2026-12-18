---
asignatura: algebra
tipo: ejercicios
actividad: Actividad 3 (C1)
coleccion: UC3
temas: [T4]
estado: resuelta
enunciados: "[[alg-act3-c1]]"
tags: [algebra, entregas, matrices, determinantes, rango, rouche-frobenius, sistemas]
---

# Actividad 3 (C1): resolución

> [!warning] Peso en el examen
> **Matrices y sistemas de ecuaciones = 30 % de la nota del examen.** Esta actividad cubre los tres procedimientos que más se repiten: **determinante con parámetro → regularidad**, **rango con parámetros** y **discusión y resolución de un sistema (Rouché–Frobenius)**.

> [!tip] Cómo está organizada esta nota
> - Enunciados: [[alg-act3-c1]]
> - Teoría: [[Algebra-Tema-4.1-Sistemas-de-ecuaciones]] y [[Algebra-Tema-4.2-Matrices]] *(estas notas aún no existen en el vault; los nombres siguen tu convención y quedan como enlaces pendientes)*
> - Diapositivas: [[Sesión 8 Sistemas de ecuaciones y matrices.pdf]], [[Sesión 9 Matriz inversa y resolución de sistemas.pdf]]
> - Manual: [[Algebra_Ciberseguridad.pdf#page=64|§4.2.1 determinante (p. 64)]], [[Algebra_Ciberseguridad.pdf#page=66|menores y rango (p. 66–68)]], [[Algebra_Ciberseguridad.pdf#page=71|§4.2.2 Rouché–Frobenius (p. 71)]]
> - Ejercicios parecidos: `ejs_tema3` (UC3), ejercicio 1 (discutir y resolver sistemas)

## Resumen de respuestas

| Pregunta | Respuesta | Idea clave |
|---|---|---|
| P1 | **Falso** | $\det(A)=61(b-12)$: es regular para todo $b\neq12$ |
| P2 | **Verdadero** | Tiene inversa para todo $b\neq12$, es decir, para infinitos valores |
| P3 | **$12$** | Con $b=12$, $\det=0$ y hay un menor $2\times2$ no nulo |
| P4 | **Falso** | Una matriz $3\times4$ tiene rango $\le3$; nunca puede ser 4 |
| P5 | **Verdadero** | La columna 4 es $-2\cdot$(columna 3) |
| P6 | **$-1$** | Menores $3\times3$: $-c(b+1)$ y $2c(b+1)$ |
| P7 | **Falso** | Con $c=0$ y $b\neq-1$ el rango es 2 |
| P8 | **Falso** | $\text{rank}(A)=3=n$ siempre: o SCD o SI, nunca SCI |
| P9 | **$-10$** | $\det(A\mid B)=17(c+10)$ |
| P10 | **$0$** | Solución $(x,y,z)=(-1,0,1)$ |

---

# Herramientas (método de la Sesión 9)

> [!definition] Determinante por desarrollo ([[Sesión 9 Matriz inversa y resolución de sistemas.pdf#page=4|S9 p. 4–8]], [[Algebra_Ciberseguridad.pdf#page=64|manual p. 64–65]])
> Para $A\in\mathbb{R}^{n\times n}$ se puede desarrollar **por cualquier fila $i$ o columna $j$**:
> $$\det(A)=\sum_{j=1}^{n}(-1)^{i+j}a_{i,j}\det(A_{i,j})\qquad\text{o}\qquad\det(A)=\sum_{i=1}^{n}(-1)^{i+j}a_{i,j}\det(A_{i,j}),$$
> donde $A_{i,j}$ es la matriz que queda al quitar la fila $i$ y la columna $j$. Para $2\times2$: $\det\begin{pmatrix}a&b\\c&d\end{pmatrix}=ad-bc$.
>
> **Truco:** desarrollar por la fila o columna con **más ceros**, porque esos términos desaparecen.
>
> Signos $(-1)^{i+j}$ en $3\times3$: $\begin{pmatrix}+&-&+\\-&+&-\\+&-&+\end{pmatrix}$

> [!theorem] Regularidad, determinante y rango ([[Sesión 9 Matriz inversa y resolución de sistemas.pdf#page=17|S9 p. 17]], [[Algebra_Ciberseguridad.pdf#page=68|manual p. 68]])
> Para $A\in\mathbb{R}^{n\times n}$ son equivalentes: $A$ es **regular** (tiene inversa) $\iff\det(A)\neq0\iff\text{rank}(A)=n$.

> [!definition] Rango ([[Sesión 9 Matriz inversa y resolución de sistemas.pdf#page=13|S9 p. 12–13]], [[Algebra_Ciberseguridad.pdf#page=67|manual p. 67]])
> $\text{rank}(A)$ es el **mayor $k$** para el que existe algún **menor $k\times k$ con determinante no nulo**. Siempre $\text{rank}(A)\le\min(m,n)$.
>
> **Método del profesor para rangos con parámetros** ([[Sesión 9 Matriz inversa y resolución de sistemas.pdf#page=16|S9 p. 16, ejercicio 3]]):
> 1. Calcular los menores de **tamaño máximo** en función del parámetro.
> 2. Igualarlos a 0 y resolver: así se obtienen los **valores críticos**.
> 3. Fuera de los valores críticos, el rango es máximo. En cada valor crítico se baja un tamaño y se busca un menor no nulo.
> 4. Resumir con una llave: $\text{rank}(A)=\begin{cases}\dots&\text{si }k=\dots\\\dots&\text{si }k\neq\dots\end{cases}$

---

# Bloque 1: Matriz $3\times3$ con parámetro $b$ (P1–P3)

$$
A=\begin{pmatrix}7&4&-5\\23&b&1\\1&0&8\end{pmatrix}
$$

## Cálculo del determinante (común a P1–P3)

**Elección:** la columna 2, $(4,\ b,\ 0)^T$, tiene un 0 y contiene el parámetro, así que $b$ aparece una sola vez.

$$
\begin{aligned}
\det(A)&=(-1)^{1+2}\cdot4\cdot\det\begin{pmatrix}23&1\\1&8\end{pmatrix}+(-1)^{2+2}\cdot b\cdot\det\begin{pmatrix}7&-5\\1&8\end{pmatrix}+(-1)^{3+2}\cdot0\cdot(\dots)\\
&=-4\cdot(23\cdot8-1\cdot1)+b\cdot\big(7\cdot8-(-5)\cdot1\big)+0\\
&=-4\cdot183+61\,b\\
&=61b-732=\boxed{61\,(b-12)}.
\end{aligned}
$$

> [!tip] Comprobación desarrollando por la fila 3, $(1,\ 0,\ 8)$
> $$\det(A)=(+1)\cdot1\cdot\det\begin{pmatrix}4&-5\\b&1\end{pmatrix}-0+(+1)\cdot8\cdot\det\begin{pmatrix}7&4\\23&b\end{pmatrix}=(4+5b)+8(7b-92)=61b-732\ \checkmark$$
> Calcularlo por dos caminos es la mejor forma de detectar errores de signo en el examen.

**Valor crítico:** $\det(A)=0\iff 61(b-12)=0\iff b=12$.

## P1 · «La matriz no es regular para ningún valor de $b$»

Por el teorema, $A$ es regular $\iff\det(A)\neq0\iff b\neq12$. Para **cualquier** $b\neq12$ es regular. Por ejemplo, con $b=0$: $\det(A)=-732\neq0$. La afirmación «para ningún $b$» es falsa.

> [!example] Respuesta P1
> **Falso**

## P2 · «Existe más de un valor de $b$ para el que la matriz tiene inversa»

Tener inversa es lo mismo que ser regular, y eso ocurre para todo $b\in\mathbb{R}\setminus\{12\}$: **infinitos valores**. Basta con dos, por ejemplo $b=0$ y $b=1$.

> [!example] Respuesta P2
> **Verdadero**

## P3 · ¿Para qué valor de $b$ tiene la matriz rango 2?

1. Si $b\neq12$: $\det(A)\neq0$, así que $\text{rank}(A)=3$.
2. Si $b=12$: $\det(A)=0$, así que $\text{rank}(A)<3$. Buscamos un menor $2\times2$ no nulo. Quitando la fila 2 y la columna 2:
$$\det\begin{pmatrix}7&-5\\1&8\end{pmatrix}=56+5=61\neq0\ \Rightarrow\ \text{rank}(A)=2.$$
*(Este menor no depende de $b$, así que el rango nunca baja de 2.)*

$$
\text{rank}(A)=\begin{cases}2&\text{si }b=12\\3&\text{si }b\neq12\end{cases}
$$

> [!example] Respuesta P3
> **$b=12$**

---

# Bloque 2: Matriz $3\times4$ con parámetros $b$ y $c$ (P4–P7)

$$
A=\begin{pmatrix}1&0&-1&2\\b&0&1&-2\\-2&c&2&-4\end{pmatrix}\in\mathbb{R}^{3\times4}
$$

> [!tip] Observación antes de calcular
> Si se miran las columnas 3 y 4: $C_3=\begin{pmatrix}-1\\1\\2\end{pmatrix}$ y $C_4=\begin{pmatrix}2\\-2\\-4\end{pmatrix}=-2\,C_3$. **La columna 4 es proporcional a la columna 3.** Esto explica P5 y simplifica todo el bloque.

## Paso 1: menores de tamaño máximo ($3\times3$)

Como $A$ tiene 3 filas y 4 columnas, un menor $3\times3$ se obtiene quitando una columna: hay $\binom{4}{3}=4$.

**Columnas $\{1,2,3\}$** (se quita la 4). Desarrollo por la columna 2, $(0,0,c)^T$:
$$
\det\begin{pmatrix}1&0&-1\\b&0&1\\-2&c&2\end{pmatrix}=(-1)^{3+2}\cdot c\cdot\det\begin{pmatrix}1&-1\\b&1\end{pmatrix}=-c\,(1+b).
$$

**Columnas $\{1,2,4\}$** (se quita la 3). Mismo desarrollo:
$$
\det\begin{pmatrix}1&0&2\\b&0&-2\\-2&c&-4\end{pmatrix}=(-1)^{3+2}\cdot c\cdot\det\begin{pmatrix}1&2\\b&-2\end{pmatrix}=-c\,(-2-2b)=2c\,(1+b).
$$

**Columnas $\{1,3,4\}$** (se quita la 2). Desarrollo por la fila 1:
$$
\begin{aligned}
\det\begin{pmatrix}1&-1&2\\b&1&-2\\-2&2&-4\end{pmatrix}&=1\cdot(1\cdot(-4)-(-2)\cdot2)-(-1)\cdot(b\cdot(-4)-(-2)(-2))+2\cdot(b\cdot2-1\cdot(-2))\\
&=1\cdot0+(-4b-4)+(4b+4)=0.
\end{aligned}
$$

**Columnas $\{2,3,4\}$** (se quita la 1). Desarrollo por la columna 1, $(0,0,c)^T$:
$$
\det\begin{pmatrix}0&-1&2\\0&1&-2\\c&2&-4\end{pmatrix}=(-1)^{3+1}\cdot c\cdot\det\begin{pmatrix}-1&2\\1&-2\end{pmatrix}=c\,(2-2)=0.
$$

**Resumen:** los únicos menores $3\times3$ que pueden ser no nulos valen $-c(b+1)$ y $2c(b+1)$. Los dos se anulan exactamente cuando $c=0$ o $b=-1$. **Valores críticos: $c=0$ y $b=-1$.**

## Paso 2: estudiar cada caso

| Caso | Menores $3\times3$ | Menor $2\times2$ no nulo | Rango |
|---|---|---|---|
| $c\neq0$, $b\neq-1$ | $-c(b+1)\neq0$ | (no hace falta) | **3** |
| $c\neq0$, $b=-1$ | todos 0 | filas $\{1,3\}$, cols $\{1,2\}$: $\det\begin{pmatrix}1&0\\-2&c\end{pmatrix}=c\neq0$ | **2** |
| $c=0$, $b\neq-1$ | todos 0 | filas $\{1,2\}$, cols $\{1,3\}$: $\det\begin{pmatrix}1&-1\\b&1\end{pmatrix}=1+b\neq0$ | **2** |
| $c=0$, $b=-1$ | todos 0 | ninguno (ver abajo) | **1** |

**Caso $c=0$, $b=-1$:**
$$
A=\begin{pmatrix}1&0&-1&2\\-1&0&1&-2\\-2&0&2&-4\end{pmatrix},\qquad F_2=-F_1,\quad F_3=-2F_1.
$$
Todas las filas son múltiplos de la primera, así que todos los menores $2\times2$ son nulos. Como hay entradas no nulas (el $1$ de la posición $(1,1)$ es un menor $1\times1$ no nulo), $\text{rank}(A)=1$.

$$
\text{rank}(A)=\begin{cases}3&\text{si }c\neq0\ \text{y}\ b\neq-1\\2&\text{si }(c\neq0,\ b=-1)\ \text{o}\ (c=0,\ b\neq-1)\\1&\text{si }c=0\ \text{y}\ b=-1\end{cases}
$$

## P4 · «El rango puede ser 1, 2, 3 o 4»

Para $A\in\mathbb{R}^{m\times n}$ siempre se cumple $\text{rank}(A)\le\min(m,n)$ ([[Algebra_Ciberseguridad.pdf#page=67|definición de rango máximo, manual p. 67]]): no existen menores $4\times4$ en una matriz de 3 filas. Aquí $\min(3,4)=3$, así que **el rango 4 es imposible**. *(Los rangos 1, 2 y 3 sí se alcanzan, según la tabla, pero basta con que falle el 4.)*

> [!example] Respuesta P4
> **Falso**

## P5 · «Cualquier menor de orden 3 que contenga las dos últimas columnas tiene determinante 0»

Los menores $3\times3$ que contienen las columnas 3 y 4 son los de columnas $\{1,3,4\}$ y $\{2,3,4\}$. En el paso 1 los dos dan **0** para cualquier $b$ y $c$.

**Por qué:** en ambos hay dos columnas proporcionales ($C_4=-2C_3$). Un determinante con dos columnas (o filas) proporcionales vale siempre 0 *(propiedad añadida: el manual no la enuncia, pero se comprueba con el cálculo anterior)*. Con el lenguaje de [[Algebra_Ciberseguridad.pdf#page=88|manual §5.1.3, p. 88]]: las columnas son linealmente dependientes.

> [!example] Respuesta P5
> **Verdadero**

## P6 · «Para que $A$ tenga rango 3, es necesario que $c\neq0$ y que $b$ sea distinto de…»

Por el paso 1, $\text{rank}(A)=3\iff$ algún menor $3\times3$ es no nulo $\iff c(b+1)\neq0\iff c\neq0\ \text{y}\ b\neq-1$.

> [!example] Respuesta P6
> **$-1$**

## P7 · «Para que $A$ tenga rango 2, es necesario que $c\neq0$»

«Es necesario» significa: rango 2 $\Rightarrow c\neq0$. Para refutarlo basta un caso con rango 2 y $c=0$. Por la tabla, con $c=0$ y $b\neq-1$ el rango es 2. Contraejemplo concreto, $b=0$, $c=0$:
$$
A=\begin{pmatrix}1&0&-1&2\\0&0&1&-2\\-2&0&2&-4\end{pmatrix}:\quad\text{todos los menores }3\times3=0,\quad\det\begin{pmatrix}1&-1\\0&1\end{pmatrix}=1\neq0\ \Rightarrow\ \text{rank}=2.
$$

> [!warning] Trampa
> Rango 2 se da con $c\neq0$ (si $b=-1$) **y también** con $c=0$ (si $b\neq-1$). La condición $c\neq0$ es necesaria para el rango **3**, no para el 2.

> [!example] Respuesta P7
> **Falso**

---

# Bloque 3: Sistema $4\times3$ con parámetro $c$ (P8–P10)

$$
\begin{cases}
x-y+2z=1\\
4x-3z=-7\\
-2x+y+3z=5\\
7x-7y-3z=c
\end{cases}
\qquad
A=\begin{pmatrix}1&-1&2\\4&0&-3\\-2&1&3\\7&-7&-3\end{pmatrix},\quad
B=\begin{pmatrix}1\\-7\\5\\c\end{pmatrix}
$$

$m=4$ ecuaciones, $n=3$ incógnitas.

> [!theorem] Rouché–Frobenius ([[Sesión 9 Matriz inversa y resolución de sistemas.pdf#page=25|S9 p. 25]], [[Algebra_Ciberseguridad.pdf#page=71|manual p. 71]])
> - $\text{rank}(A)=\text{rank}(A\mid B)=k$ ⇒ **compatible**: determinado (SCD) si $k=n$; indeterminado (SCI) si $k<n$.
> - $\text{rank}(A)\neq\text{rank}(A\mid B)$ ⇒ **incompatible** (SI).
>
> Formato del profesor ([[Sesión 9 Matriz inversa y resolución de sistemas.pdf#page=34|S9 p. 33–34, ejercicio 4]]): **• Discusión** (rangos y conclusión) y **• Resolución**.

## Discusión

**Rango de $A$** ($4\times3$, rango $\le3$). Menor de las filas 1–3:
$$
\begin{aligned}
\det\begin{pmatrix}1&-1&2\\4&0&-3\\-2&1&3\end{pmatrix}&=1\cdot\big(0\cdot3-(-3)\cdot1\big)-(-1)\cdot\big(4\cdot3-(-3)(-2)\big)+2\cdot\big(4\cdot1-0\cdot(-2)\big)\\
&=1\cdot3+1\cdot6+2\cdot4=17\neq0.
\end{aligned}
$$
Por tanto $\text{rank}(A)=3$ **para todo $c$**, porque $c$ no aparece en $A$. Coincide con lo que dice el enunciado de P9.

**Rango de $A\mid B$** ($4\times4$). Su único menor $4\times4$ es la propia matriz. Desarrollo por la **columna 4**, que contiene a $c$:
$$
A\mid B=\begin{pmatrix}1&-1&2&1\\4&0&-3&-7\\-2&1&3&5\\7&-7&-3&c\end{pmatrix},\qquad
\det(A\mid B)=\sum_{i=1}^{4}(-1)^{i+4}\,b_i\,\det(M_i),
$$
donde $M_i$ es la matriz $3\times3$ de coeficientes **sin la fila $i$**:

- $M_1$ (sin fila 1): $\det\begin{pmatrix}4&0&-3\\-2&1&3\\7&-7&-3\end{pmatrix}=4\cdot(-3+21)-0+(-3)\cdot(14-7)=72-21=51$
- $M_2$ (sin fila 2): $\det\begin{pmatrix}1&-1&2\\-2&1&3\\7&-7&-3\end{pmatrix}=1\cdot(-3+21)+1\cdot(6-21)+2\cdot(14-7)=18-15+14=17$
- $M_3$ (sin fila 3): $\det\begin{pmatrix}1&-1&2\\4&0&-3\\7&-7&-3\end{pmatrix}=1\cdot(0-21)+1\cdot(-12+21)+2\cdot(-28-0)=-21+9-56=-68$
- $M_4$ (sin fila 4): $=17$ (calculado arriba)

$$
\begin{aligned}
\det(A\mid B)&=(-1)^{5}\cdot1\cdot51+(-1)^{6}\cdot(-7)\cdot17+(-1)^{7}\cdot5\cdot(-68)+(-1)^{8}\cdot c\cdot17\\
&=-51-119+340+17c=\boxed{17\,(c+10)}.
\end{aligned}
$$

**Conclusión de la discusión:**
- $c\neq-10$: $\text{rank}(A\mid B)=4\neq3=\text{rank}(A)$ → **sistema incompatible**.
- $c=-10$: $\det(A\mid B)=0$, así que $\text{rank}(A\mid B)<4$. Como contiene el menor de valor 17, $\text{rank}(A\mid B)=3=\text{rank}(A)=n$ → **SCD**.

> [!tip] Interpretación: la 4.ª ecuación es redundante solo si $c=-10$
> Los coeficientes de la ecuación 4 son combinación de los de las otras tres: $(7,-7,-3)=3\,(1,-1,2)-1\,(4,0,-3)-4\,(-2,1,3)$. La misma combinación de los términos independientes da $3\cdot1-(-7)-4\cdot5=-10$. Si $c=-10$, la ecuación 4 es «la suma» de las otras y no aporta nada. Si $c\neq-10$, contradice a las otras tres y no hay solución.

## P8 · «Según $c$, el sistema puede ser SCD, SCI o SI»

Para ser **SCI** haría falta $\text{rank}(A)<n=3$, pero $\text{rank}(A)=3$ siempre. Solo son posibles **SCD** ($c=-10$) o **SI** ($c\neq-10$).

> [!example] Respuesta P8
> **Falso**

## P9 · ¿Para qué $c$ coinciden $\text{rank}(A)$ y $\text{rank}(A\mid B)$?

$\det(A\mid B)=17(c+10)=0\iff c=-10$.

> [!example] Respuesta P9
> **$c=-10$**

## P10 · Valor de $y$ en la única solución

**Resolución (método de la S9 para $m>n$** ([[Sesión 9 Matriz inversa y resolución de sistemas.pdf#page=27|S9 p. 27]], [[Algebra_Ciberseguridad.pdf#page=72|manual p. 72]])**:** se toma el menor no nulo (filas 1–3) y se **elimina la ecuación 4**, que es redundante. Queda $A_*X=B_*$ con
$$
A_*=\begin{pmatrix}1&-1&2\\4&0&-3\\-2&1&3\end{pmatrix},\qquad B_*=\begin{pmatrix}1\\-7\\5\end{pmatrix},\qquad \det(A_*)=17,
$$
y $X=A_*^{-1}B_*$.

**Inversa por la adjunta** ([[Sesión 9 Matriz inversa y resolución de sistemas.pdf#page=18|S9 p. 18–19]]): $A_*^{-1}=\frac{1}{\det(A_*)}\text{adj}(A_*)$, con $\text{adj}(A_*)=C'$ y $C(i,j)=(-1)^{i+j}\det(A_{i,j})$.

| | $j=1$ | $j=2$ | $j=3$ |
|---|---|---|---|
| $i=1$ | $\det\begin{pmatrix}0&-3\\1&3\end{pmatrix}=3$ | $\det\begin{pmatrix}4&-3\\-2&3\end{pmatrix}=6$ | $\det\begin{pmatrix}4&0\\-2&1\end{pmatrix}=4$ |
| $i=2$ | $\det\begin{pmatrix}-1&2\\1&3\end{pmatrix}=-5$ | $\det\begin{pmatrix}1&2\\-2&3\end{pmatrix}=7$ | $\det\begin{pmatrix}1&-1\\-2&1\end{pmatrix}=-1$ |
| $i=3$ | $\det\begin{pmatrix}-1&2\\0&-3\end{pmatrix}=3$ | $\det\begin{pmatrix}1&2\\4&-3\end{pmatrix}=-11$ | $\det\begin{pmatrix}1&-1\\4&0\end{pmatrix}=4$ |

Aplicando los signos $(-1)^{i+j}$:
$$
C=\begin{pmatrix}3&-6&4\\5&7&1\\3&11&4\end{pmatrix}\ \Rightarrow\ \text{adj}(A_*)=C'=\begin{pmatrix}3&5&3\\-6&7&11\\4&1&4\end{pmatrix}\ \Rightarrow\ A_*^{-1}=\frac{1}{17}\begin{pmatrix}3&5&3\\-6&7&11\\4&1&4\end{pmatrix}.
$$

$$
X=A_*^{-1}B_*=\frac{1}{17}\begin{pmatrix}3\cdot1+5\cdot(-7)+3\cdot5\\-6\cdot1+7\cdot(-7)+11\cdot5\\4\cdot1+1\cdot(-7)+4\cdot5\end{pmatrix}=\frac{1}{17}\begin{pmatrix}-17\\0\\17\end{pmatrix}=\begin{pmatrix}-1\\0\\1\end{pmatrix}.
$$

> [!tip] Atajo si solo piden una incógnita: regla de Cramer ([[Algebra_Ciberseguridad.pdf#page=105|glosario del manual, p. 105]])
> $y=\dfrac{\det(A_y)}{\det(A_*)}$, donde $A_y$ es $A_*$ con la **columna 2 sustituida por $B_*$**:
> $$\det\begin{pmatrix}1&1&2\\4&-7&-3\\-2&5&3\end{pmatrix}=1\cdot(-21+15)-1\cdot(12-6)+2\cdot(20-14)=-6-6+12=0\ \Rightarrow\ y=\frac{0}{17}=0.$$

**Comprobación en las 4 ecuaciones** con $(x,y,z)=(-1,0,1)$ y $c=-10$:
$$
\begin{aligned}
-1-0+2&=1\ \checkmark\\
-4-3&=-7\ \checkmark\\
2+0+3&=5\ \checkmark\\
-7-0-3&=-10=c\ \checkmark
\end{aligned}
$$

> [!example] Respuesta P10
> **$y=0$**. La solución completa es $(x,y,z)=(-1,0,1)$.

> [!tip] Comprobación con Octave / wxMaxima (los que recomienda el manual)
> ```octave
> A = [7 4 -5; 23 12 1; 1 0 8]; det(A), rank(A)        % 0, 2
> S = [1 -1 2; 4 0 -3; -2 1 3; 7 -7 -3]; B = [1; -7; 5; -10];
> rank(S), rank([S B])                                  % 3, 3  → SCD
> S(1:3,:) \ B(1:3)                                     % [-1; 0; 1]
> ```
> ```maxima
> determinant(matrix([7,4,-5],[23,b,1],[1,0,8]));      /* 61*b-732 */
> M: matrix([1,-1,2,1],[4,0,-3,-7],[-2,1,3,5],[7,-7,-3,c]);
> factor(determinant(M));                               /* 17*(c+10) */
> ```

---

## Para el examen

> [!tip] Lo que hay que dominar de esta actividad (30 % del examen)
> 1. **Determinante con parámetro:** desarrollar por la fila o columna con más ceros, factorizar el resultado y comprobarlo por otro desarrollo.
> 2. **Regular ⇔ $\det\neq0$ ⇔ rango máximo ⇔ tiene inversa.** Las preguntas «para ningún $b$» o «más de un $b$» se responden con el conjunto $\{b:\det\neq0\}$.
> 3. **Rango con parámetros:** menores de tamaño máximo, valores críticos, cada caso por separado y resumen con llave. Recordar que $\text{rank}\le\min(m,n)$.
> 4. **Columnas o filas proporcionales** ⇒ los menores que las contienen valen 0. Detectarlo antes ahorra cálculos.
> 5. **Rouché–Frobenius con $m>n$:** si $\text{rank}(A)=n$ fijo, solo puede ser SCD o SI. El parámetro se obtiene de $\det(A\mid B)=0$. Después se elimina la ecuación redundante y se resuelve con $A_*^{-1}B_*$ (o con Cramer si solo piden una incógnita).
> 6. **Comprobar siempre la solución en todas las ecuaciones**, incluida la que se eliminó.

**Conexiones**
- **Estadística e investigación operativa:** los sistemas lineales y los rangos son la base de la programación lineal. El ejemplo «Zombis vs. estudiantes» de [[Sesión 8 Sistemas de ecuaciones y matrices.pdf#page=28|S8 p. 28–31]] es una cadena de Markov, con matrices de transición.
- **Criptografía:** la invertibilidad de una matriz ($\det\neq0$) es la condición que debe cumplir la clave del cifrado de Hill. En $\mathbb{Z}_n$ se exige además que $\det$ sea invertible módulo $n$ (enlaza con la A2).
