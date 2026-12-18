---
asignatura: algebra
tipo: ejercicios
actividad: Actividad 4 (C1)
coleccion: UC4
temas: [T5]
estado: resuelta
enunciados: "[[alg-act4-c1]]"
tags: [algebra, entregas, espacios-vectoriales, bases, aplicaciones-lineales, diagonalizacion]
---

# Actividad 4 (C1): resolución

> [!warning] Qué entra en el examen
> **Subespacios no entra; el concepto de base sí.** Este bloque usa base y sistema generador (P1–P3), matriz de una aplicación lineal (P4–P6) y diagonalización (P7–P8). Todo se reduce a **calcular rangos y determinantes**, como en la [[alg-act3-c1-resuelta|A3]].

> [!tip] Cómo está organizada esta nota
> - Enunciados: [[alg-act4-c1]]
> - Teoría: [[Algebra-Tema-5.1-Espacios-vectoriales]], [[Algebra-Tema-5.2-Aplicaciones-lineales]] y [[Algebra-Tema-5.3-Diagonalizacion]] *(estas notas aún no existen en el vault; quedan como enlaces pendientes)*
> - Diapositivas: [[Álgebra Markdown.pdf]] (Sesión 10, espacios vectoriales). **Las aplicaciones lineales y la diagonalización no están en las diapositivas del proyecto:** esa parte se basa en el manual.
> - Manual: [[Algebra_Ciberseguridad.pdf#page=88|§5.1.3 bases (p. 88–89)]], [[Algebra_Ciberseguridad.pdf#page=90|§5.2 aplicaciones lineales (p. 90–91)]], [[Algebra_Ciberseguridad.pdf#page=91|§5.2.2 valores propios (p. 91–93)]], [[Algebra_Ciberseguridad.pdf#page=93|§5.3 diagonalización (p. 93–100)]]
> - Ejercicios parecidos: `ejs_tema4` (UC4), ej. 1–4

## Resumen de respuestas

| Pregunta | Respuesta | Idea clave |
|---|---|---|
| P1 | **Falso** | 4 vectores en $\mathbb{R}^3$ nunca son libres; una base de $\mathbb{R}^3$ tiene exactamente 3 |
| P2 | **Verdadero** | El menor de las columnas $\{1,2,4\}$ vale $-4b\neq0$ |
| P3 | **C, D** | Generador $\iff a\neq-4$ o $b\neq0$ |
| P4 | **A** | $g\circ f(x,y,z)=(-x+2z,\ 2x-3y-z)$ |
| P5 | **A** | Las columnas son $f(e_1),f(e_2),f(e_3)$: matriz $4\times3$ |
| P6 | **A, C, D, E** | $M_{g\circ f}=BA$ ($2\times3$); $AB$ no existe |
| P7 | **Falso** | $\lambda=\pm\sqrt5$ simples ⇒ diagonalizable |
| P8 | **D** | $\det(A-\lambda I)=-\lambda(\lambda^2+9)$: solo un valor propio real |

---

# Bloque 1: Sistemas libres, generadores y bases (P1–P3)

> [!theorem] Teorema clave: todo con un rango ([[Álgebra Markdown.pdf#page=29|S10 p. 29]], [[Algebra_Ciberseguridad.pdf#page=84|manual p. 84–89]])
> Sea $S=\{v_1,\dots,v_k\}\subseteq\mathbb{R}^n$ y $A\in\mathbb{R}^{n\times k}$ la matriz con **los vectores de $S$ por columnas**. Entonces:
> - $S$ es **sistema libre** (linealmente independiente) $\iff\text{rank}(A)=k$ (número de vectores).
> - $S$ es **sistema generador** de $\mathbb{R}^n$ $\iff\text{rank}(A)=n$ (número de componentes).
> - $S$ es **base** $\iff\text{rank}(A)=k=n$.
>
> Además $\dim\langle S\rangle=\text{rank}(A)$, y todas las bases de $\mathbb{R}^n$ tienen $n$ vectores: $\dim(\mathbb{R}^n)=n$ ([[Álgebra Markdown.pdf#page=28|S10 p. 28]]).

> [!tip] Resumen del profesor ([[Álgebra Markdown.pdf#page=32|S10 p. 32]])
> **libre:** rango = número de vectores · **generador:** rango = número de componentes · **base:** libre y generador, rango = $k=n$.

**La matriz del conjunto** $S=\{(-1,0,1),(0,4,-2),(2,a,0),(b,0,0)\}$, con un vector por columna:
$$
A=\begin{pmatrix}-1&0&2&b\\0&4&a&0\\1&-2&0&0\end{pmatrix}\in\mathbb{R}^{3\times4},\qquad k=4\ \text{vectores},\quad n=3\ \text{componentes}.
$$

**Menores $3\times3$** (hay $\binom43=4$, uno por cada columna que se quita):

- **Columnas $\{1,2,3\}$.** Desarrollo por la fila 1:
$$\det\begin{pmatrix}-1&0&2\\0&4&a\\1&-2&0\end{pmatrix}=-1\cdot(4\cdot0-a\cdot(-2))-0+2\cdot(0\cdot(-2)-4\cdot1)=-2a-8=\boxed{-2(a+4)}$$
- **Columnas $\{1,2,4\}$.** Desarrollo por la fila 2, $(0,4,0)$:
$$\det\begin{pmatrix}-1&0&b\\0&4&0\\1&-2&0\end{pmatrix}=(-1)^{2+2}\cdot4\cdot\det\begin{pmatrix}-1&b\\1&0\end{pmatrix}=4\,(0-b)=\boxed{-4b}$$
- **Columnas $\{1,3,4\}$.** Desarrollo por la fila 2, $(0,a,0)$:
$$\det\begin{pmatrix}-1&2&b\\0&a&0\\1&0&0\end{pmatrix}=(-1)^{2+2}\cdot a\cdot\det\begin{pmatrix}-1&b\\1&0\end{pmatrix}=\boxed{-ab}$$
- **Columnas $\{2,3,4\}$.** Desarrollo por la fila 3, $(-2,0,0)$:
$$\det\begin{pmatrix}0&2&b\\4&a&0\\-2&0&0\end{pmatrix}=(-1)^{3+1}\cdot(-2)\cdot\det\begin{pmatrix}2&b\\a&0\end{pmatrix}=-2\,(0-ab)=\boxed{2ab}$$

**Conclusión.** $\text{rank}(A)=3$ en cuanto **algún** menor $3\times3$ es no nulo:
$$
\text{rank}(A)=3\iff a\neq-4\ \ \text{o}\ \ b\neq0.
$$
Solo en el caso $a=-4$ y $b=0$ se anulan los cuatro, y entonces el rango es 2 (por ejemplo, $\det\begin{pmatrix}-1&0\\0&4\end{pmatrix}=-4\neq0$).

## P1 · «Puede ser una base de $\mathbb{R}^3$ para algunos valores de $a$ y $b$»

Hay **dos argumentos**, y cualquiera basta:
1. **Por dimensión:** $\dim(\mathbb{R}^3)=3$, así que toda base de $\mathbb{R}^3$ tiene exactamente **3** vectores ([[Álgebra Markdown.pdf#page=28|S10 p. 28]]). $S$ tiene 4.
2. **Por rango:** para ser libre haría falta $\text{rank}(A)=k=4$, pero $A$ tiene 3 filas, así que $\text{rank}(A)\le3<4$. **Nunca es libre**, sean cuales sean $a$ y $b$.

Es el último apartado del ejercicio de [[Álgebra Markdown.pdf#page=15|S10 p. 15]]: «un conjunto de más de 3 vectores de $\mathbb{R}^3$ será siempre linealmente dependiente», porque el rango es menor que el número de vectores.

> [!example] Respuesta P1
> **Falso**. Puede ser **generador** (P2, P3), pero nunca **base**.

## P2 · «Es un sistema generador de $\mathbb{R}^3$ $\forall b\neq0$»

Si $b\neq0$, el menor de las columnas $\{1,2,4\}$ vale $-4b\neq0$, **sea cual sea $a$**. Luego $\text{rank}(A)=3=n$ y $S$ es generador.

> [!example] Respuesta P2
> **Verdadero**

## P3 · ¿Para qué valores de $a$ es generador?

$S$ es generador $\iff\text{rank}(A)=3\iff a\neq-4$ o $b\neq0$. Leemos cada opción como «**siempre** que se cumpla la condición, $S$ es generador» (con $b$ libre):

- **A. Generador para $a\neq4$** ❌ Contraejemplo: $a=-4$ (que es $\neq4$) y $b=0$ da rango 2. *(Es una trampa de signo: lo correcto es $-4$.)*
- **B. Generador para $a=-4$** ❌ Con $a=-4$ depende de $b$: si $b=0$, no genera. *(Solo sería cierto añadiendo $b\neq0$, que es el caso de P2.)*
- **C. Generador para $a\neq-4$** ✅ El menor $\{1,2,3\}$ vale $-2(a+4)\neq0$, sin importar $b$.
- **D. Generador para $a=b=4$** ✅ Con $a=4$: $-2(4+4)=-16\neq0$. *(También $b=4\neq0$.)*

> [!example] Respuesta P3
> **C y D**

> [!warning] Por qué A y B fallan
> Si una opción no fija $b$, hay que comprobarla **para todo $b$**. La única condición que garantiza el rango 3 sin mirar $b$ es $a\neq-4$, gracias al menor $\{1,2,3\}$, que no contiene a $b$.

---

# Bloque 2: Aplicaciones lineales y su matriz (P4–P6)

$$
f:\mathbb{R}^3\to\mathbb{R}^4,\ \ f(x,y,z)=(3x-y,\ y+2z,\ x-y+z,\ 2x);\qquad
g:\mathbb{R}^4\to\mathbb{R}^2,\ \ g(x,y,z,t)=(x+y-2t,\ x-y+z-t).
$$

> [!definition] Composición ([[Algebra-Tema-1.3-Aplicaciones#1.3.2 Composición de aplicaciones (visto en clase)|T1.3 · 1.3.2]], [[Algebra_Ciberseguridad.pdf#page=21|manual §1.3.2]])
> $g\circ f$ significa «**primero $f$, después $g$**»: $(g\circ f)(v)=g(f(v))$. Solo existe si **el conjunto de llegada de $f$ es el de salida de $g$**: $f:A\to B$, $g:B\to C\Rightarrow g\circ f:A\to C$.

## P4 · La composición $g\circ f$

**¿Existe?** $f:\mathbb{R}^3\to\mathbb{R}^4$ y $g:\mathbb{R}^4\to\mathbb{R}^2$. La llegada de $f$ ($\mathbb{R}^4$) es la salida de $g$ ✓, así que $g\circ f:\mathbb{R}^3\to\mathbb{R}^2$ existe.

**Cálculo.** Llamamos $(X,Y,Z,T)=f(x,y,z)=(3x-y,\ y+2z,\ x-y+z,\ 2x)$ y lo sustituimos en $g$:
$$
\begin{aligned}
\text{1.ª comp.:}\ X+Y-2T&=(3x-y)+(y+2z)-2(2x)=3x-y+y+2z-4x=\boxed{-x+2z}\\
\text{2.ª comp.:}\ X-Y+Z-T&=(3x-y)-(y+2z)+(x-y+z)-2x\\
&=3x-y-y-2z+x-y+z-2x=\boxed{2x-3y-z}
\end{aligned}
$$
$$
(g\circ f)(x,y,z)=(-x+2z,\ 2x-3y-z).
$$

**Opciones**
- **A. $(-x+2z,\ 2x-3y-z)$** ✅
- **B. No es posible calcular $g\circ f$** ❌ Los espacios encajan ($\mathbb{R}^4$).
- **C. $(-x-2z,\ 2x+3y-z)$** ❌ Signos cambiados en $2z$ y en $3y$. Es el error típico de no poner paréntesis al sustituir $-(y+2z)$.
- **D. $g\circ f=f\circ g$** ❌ $f\circ g$ ni siquiera existe: $g$ llega a $\mathbb{R}^2$ y $f$ sale de $\mathbb{R}^3$. En general la composición **no es conmutativa** (ampliación 6 de UC1).

> [!example] Respuesta P4
> **A**

## P5 · Matriz de $f$ en la base canónica

> [!theorem] Representación matricial ([[Algebra_Ciberseguridad.pdf#page=91|manual §5.2.1, p. 91]])
> Toda aplicación lineal $f:\mathbb{R}^n\to\mathbb{R}^m$ tiene una única matriz $A\in\mathbb{R}^{m\times n}$ con $f(v)=A\cdot v$ (vectores en columna).
> - **Tamaño:** $m\times n$ = (dimensión de **llegada**) × (dimensión de **salida**).
> - **Construcción:** la fila $i$ contiene los coeficientes de $x,y,z$ en la componente $i$ de $f$. Equivalentemente, **la columna $j$ es $f(e_j)$**.

$f:\mathbb{R}^3\to\mathbb{R}^4$, así que $A\in\mathbb{R}^{4\times3}$:
$$
\begin{array}{l|ccc}
\text{componente}&x&y&z\\\hline
3x-y&3&-1&0\\
y+2z&0&1&2\\
x-y+z&1&-1&1\\
2x&2&0&0
\end{array}
\qquad\Longrightarrow\qquad
A=\begin{pmatrix}3&-1&0\\0&1&2\\1&-1&1\\2&0&0\end{pmatrix}.
$$
Comprobación por columnas: $f(e_1)=f(1,0,0)=(3,0,1,2)$ es la primera columna ✓.

**Opciones**
- **A.** ✅ Es exactamente $A$.
- **B.** ❌ Tiene $+1$ en la posición $(1,2)$, pero el coeficiente de $y$ en $3x-y$ es $-1$.
- **C.** ❌ Es $A'$, la **traspuesta** ($3\times4$): pone los coeficientes por columnas en lugar de por filas. $C\cdot v$ ni siquiera se puede calcular con $v\in\mathbb{R}^3$.
- **D.** ❌ Traspuesta y además con un signo cambiado.

> [!example] Respuesta P5
> **A**

## P6 · Matrices de la composición y rangos

Sean $A\in\mathbb{R}^{4\times3}$ la matriz de $f$ (P5) y $B\in\mathbb{R}^{2\times4}$ la de $g$:
$$
B=\begin{pmatrix}1&1&0&-2\\1&-1&1&-1\end{pmatrix}.
$$

> [!theorem] Matriz de una composición *(añadido: el manual no lo enuncia)*
> $(g\circ f)(v)=g(f(v))=B\,(A\,v)=(BA)\,v$, por la propiedad asociativa del producto de matrices. Por la unicidad de la matriz que representa una aplicación lineal (manual §5.2.1), **la matriz de $g\circ f$ es $BA$**: la matriz de la aplicación que actúa **primero** va a la **derecha**.

**A. «La matriz de $g\circ f$ es $BA$»** ✅ Comprobación:
$$
BA=\begin{pmatrix}1&1&0&-2\\1&-1&1&-1\end{pmatrix}\begin{pmatrix}3&-1&0\\0&1&2\\1&-1&1\\2&0&0\end{pmatrix}
=\begin{pmatrix}3+0+0-4&-1+1+0+0&0+2+0+0\\3-0+1-2&-1-1-1+0&0-2+1+0\end{pmatrix}
=\begin{pmatrix}-1&0&2\\2&-3&-1\end{pmatrix},
$$
que son los coeficientes de $(-x+2z,\ 2x-3y-z)$ (P4) ✓.

**B. «La matriz de $f\circ g$ es $AB$»** ❌ $A\cdot B$ sería $(4\times3)\cdot(2\times4)$: las columnas de $A$ (3) no coinciden con las filas de $B$ (2), así que **el producto no existe** ([[Algebra_Ciberseguridad.pdf#page=62|nota del manual, p. 62]]). Coherente con P4‑D: $f\circ g$ no existe.

**C. «La matriz de $g\circ f$ tiene tamaño $2\times3$»** ✅ $g\circ f:\mathbb{R}^3\to\mathbb{R}^2$ da (llegada × salida) $=2\times3$. También $(2\times4)\cdot(4\times3)=2\times3$.

**D. «$\text{rank}(A)=3$»** ✅ $A$ es $4\times3$, así que su rango es $\le3$. Menor de las filas $\{1,2,4\}$, desarrollando por la fila 3 del menor, $(2,0,0)$:
$$
\det\begin{pmatrix}3&-1&0\\0&1&2\\2&0&0\end{pmatrix}=(-1)^{3+1}\cdot2\cdot\det\begin{pmatrix}-1&0\\1&2\end{pmatrix}=2\cdot(-2-0)=-4\neq0\ \Rightarrow\ \text{rank}(A)=3.
$$

**E. «$\text{rank}(B)=2$»** ✅ $B$ es $2\times4$, así que su rango es $\le2$. Menor de las columnas $\{1,2\}$: $\det\begin{pmatrix}1&1\\1&-1\end{pmatrix}=-1-1=-2\neq0\Rightarrow\text{rank}(B)=2$.

> [!example] Respuesta P6
> **A, C, D y E**

---

# Bloque 3: Diagonalización (P7–P8)

> [!definition] Procedimiento ([[Algebra-Tema-5.3-Diagonalizacion]], [[Algebra_Ciberseguridad.pdf#page=91|manual §5.2.2–5.3, p. 91–100]])
> 1. **Polinomio característico** $\det(A-\lambda I_n)$ y sus **raíces reales** = valores propios.
> 2. Para cada $\lambda$:
>    - **multiplicidad algebraica** (el manual la llama *dimensión algebraica*): cuántas veces se repite $\lambda$ como raíz;
>    - **multiplicidad geométrica** (*dimensión geométrica*): $\dim V_\lambda=n-\text{rank}(A-\lambda I_n)$.
> 3. **Teorema** (manual p. 93): $A$ es diagonalizable en $\mathbb{R}$ $\iff$ las multiplicidades algebraicas **suman $n$** (hay $n$ raíces reales contando repeticiones) **y** en cada $\lambda$ coinciden algebraica y geométrica.
> 4. En ese caso, $D$ = valores propios en la diagonal y $P$ = vectores propios por columnas, en el mismo orden, con $P^{-1}AP=D$.
>
> **Atajo** (nota del manual, p. 93): si hay **$n$ valores propios reales distintos**, todas las multiplicidades valen 1 y $A$ es diagonalizable.
>
> **Dos formas de no ser diagonalizable** (manual, ejemplos 3 y 4, p. 99–100): **faltan raíces reales**, o las **multiplicidades no coinciden**.

## P7 · $\begin{pmatrix}1&2\\2&-1\end{pmatrix}$: «multiplicidades distintas, luego no es diagonalizable»

**Polinomio característico:**
$$
\det\begin{pmatrix}1-\lambda&2\\2&-1-\lambda\end{pmatrix}=(1-\lambda)(-1-\lambda)-2\cdot2=-(1-\lambda^2)-4=\lambda^2-5.
$$
$\lambda^2-5=0\iff\lambda=\pm\sqrt5$: **dos raíces reales distintas**.

**Multiplicidades:** cada valor propio es raíz simple, así que su multiplicidad algebraica es 1. Como $1\le\dim V_\lambda\le$ multiplicidad algebraica, la geométrica también es 1. **Coinciden** y suman $2=n$ ⇒ **diagonalizable** (atajo de los $n$ valores distintos).

Para verlo completo: $V_{\sqrt5}$ resuelve $(1-\sqrt5)x+2y=0$, con vector propio $(2,\ \sqrt5-1)$; $V_{-\sqrt5}$ resuelve $(1+\sqrt5)x+2y=0$, con vector propio $(2,\ -1-\sqrt5)$.
$$
D=\begin{pmatrix}\sqrt5&0\\0&-\sqrt5\end{pmatrix},\qquad P=\begin{pmatrix}2&2\\\sqrt5-1&-1-\sqrt5\end{pmatrix}.
$$

> [!example] Respuesta P7
> **Falso**. Las dos partes de la afirmación fallan: las multiplicidades **coinciden** y la matriz **sí** es diagonalizable.
> *(Añadido: es una matriz **simétrica**, $A=A'$, y las matrices reales simétricas siempre son diagonalizables. No está en el manual, pero sirve como comprobación rápida.)*

## P8 · ¿Qué opción diagonaliza $A=\begin{pmatrix}-1&0&5\\1&0&2\\-2&0&1\end{pmatrix}$?

**Polinomio característico.** Desarrollamos por la **columna 2**, $(0,-\lambda,0)^T$, que solo tiene un término no nulo:
$$
\begin{aligned}
\det(A-\lambda I_3)&=\det\begin{pmatrix}-1-\lambda&0&5\\1&-\lambda&2\\-2&0&1-\lambda\end{pmatrix}
=(-1)^{2+2}(-\lambda)\cdot\det\begin{pmatrix}-1-\lambda&5\\-2&1-\lambda\end{pmatrix}\\
&=-\lambda\,\big[(-1-\lambda)(1-\lambda)-5\cdot(-2)\big]
=-\lambda\,\big[(\lambda^2-1)+10\big]
=\boxed{-\lambda\,(\lambda^2+9)}.
\end{aligned}
$$
*(Detalle: $(-1-\lambda)(1-\lambda)=-(1+\lambda)(1-\lambda)=-(1-\lambda^2)=\lambda^2-1$.)*

**Raíces reales:** $\lambda=0$. Y $\lambda^2+9=0$ **no tiene soluciones reales** ($\lambda=\pm3i$). Solo hay **1** raíz real y harían falta 3, así que **$A$ no es diagonalizable en $\mathbb{R}$**. Es el mismo caso que el ejemplo 3 del manual ($\lambda^2+1$, p. 99).

**Comprobación de cada opción** (si $P^{-1}AP=D$, cada columna $p_i$ de $P$ cumple $Ap_i=\lambda_ip_i$):
- **A.** $p_1=(1,0,0)$, $\lambda_1=-1$: $Ap_1=(-1,1,-2)\neq(-1,0,0)$ ❌
- **B.** $p_1=(1,0,1)$, $\lambda_1=-1$: $Ap_1=(4,3,-1)\neq(-1,0,-1)$ ❌
- **C.** $p_1=(0,1,0)$, $\lambda_1=0$: $Ap_1=(0,0,0)=0\cdot p_1$ ✓, pero $p_2=(1,0,0)$, $\lambda_2=1$: $Ap_2=(-1,1,-2)\neq(1,0,0)$ ❌
- **D. Ninguna de las anteriores** ✅

> [!warning] Trampa de la opción C
> C acierta en el valor propio 0: la columna 2 de $A$ es nula, así que $Ae_2=0$ y además $\det(A)=0$. *(Añadido: también coincide la traza, $-1+0+1=0=0+1-1$.)* Esas comprobaciones rápidas **no bastan**. Hay que mirar el polinomio característico completo: el de $D_3$ sería $-\lambda(\lambda^2-1)$, no $-\lambda(\lambda^2+9)$.

> [!example] Respuesta P8
> **D. Ninguna de las anteriores**

> [!tip] Comprobación con Octave / SageMath
> ```octave
> A = [-1 0 5; 1 0 2; -2 0 1]; poly(A)   % [1 0 9 0] → λ³ + 9λ
> eig(A)                                  % 0, ±3i → no diagonalizable en ℝ
> [P, D] = eig([1 2; 2 -1])               % D = diag(-√5, √5)
> B = [1 1 0 -2; 1 -1 1 -1]; F = [3 -1 0; 0 1 2; 1 -1 1; 2 0 0];
> B*F, rank(F), rank(B)                   % [-1 0 2; 2 -3 -1], 3, 2
> ```
> ```python
> # SageMath
> var('a b')
> S = matrix([[-1,0,2,b],[0,4,a,0],[1,-2,0,0]])
> [S.matrix_from_columns(c).det().factor() for c in Subsets(range(4),3)]
> matrix(QQ,[[-1,0,5],[1,0,2],[-2,0,1]]).charpoly().factor()   # x·(x² + 9)
> ```

---

## Para el examen

> [!tip] Lo que hay que dominar de esta actividad
> 1. **Libre / generador / base = un rango.** Vectores por columnas: libre si rango = $k$; generador si rango = $n$; base si $k=n$ = rango. **Más de $n$ vectores en $\mathbb{R}^n$ nunca son base.**
> 2. **Parámetros:** menores de tamaño máximo; una opción sin el otro parámetro hay que comprobarla para todos sus valores.
> 3. **Matriz de $f:\mathbb{R}^n\to\mathbb{R}^m$:** tamaño $m\times n$, coeficientes por filas (o $f(e_j)$ por columnas). No confundirla con su traspuesta.
> 4. **Composición:** $g\circ f$ = primero $f$; su matriz es $BA$, de tamaño (llegada de $g$) × (salida de $f$). Usar paréntesis al sustituir para no equivocarse de signo.
> 5. **Diagonalización:** polinomio característico, raíces **reales**, multiplicidades. Dos razones para no ser diagonalizable: faltan raíces reales o algebraica ≠ geométrica. Para descartar opciones de $P$ y $D$, comprobar $Ap_i=\lambda_ip_i$ columna a columna.

**Conexiones**
- **A3:** todo este bloque es cálculo de rangos y determinantes con parámetros, la misma técnica que vale el 30 % del examen.
- **Criptografía:** las aplicaciones lineales invertibles (matriz regular) son la base de los cifrados lineales, como Hill; la composición de cifrados equivale a multiplicar sus matrices.
- **Estadística e investigación operativa:** la diagonalización permite calcular $A^k=PD^kP^{-1}$, que es como se estudia el comportamiento a largo plazo de una cadena de Markov (ejemplo Zombis vs. estudiantes, [[Sesión 8 Sistemas de ecuaciones y matrices.pdf#page=28|S8 p. 28–31]]).
