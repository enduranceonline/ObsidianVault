---
asignatura: algebra
tipo: ejercicios
actividad: Actividad 2 (C1)
coleccion: UC2
temas: [T3]
estado: resuelta
enunciados: "[[alg-act2-c1]]"
tags: [algebra, entregas, divisibilidad, mcd, bezout, aritmetica-modular]
---

# Actividad 2 (C1): resolución

> [!warning] Corrección del enunciado
> En P9 y P10 el anillo es **$\mathbb{Z}_{20}$**, no $\mathbb{Z}_{26}$ como se transcribió en [[alg-act2-c1]]. Se confirma ampliando la captura, y además cuadra con los datos: $\mathbb{Z}_{20}$ tiene exactamente 11 divisores de cero y 8 invertibles (la opción C de P10).

> [!tip] Cómo está organizada esta nota
> Mismo orden que en [[alg-act1-c1-resuelta]]: **enunciado → método de clase → razonamiento → respuesta**.
> - Enunciados: [[alg-act2-c1]]
> - Teoría: [[Algebra-Tema-3.1-Aritmetica-entera]] y [[Algebra-Tema-3.2-Aritmetica-modular]] *(esta última nota aún no existe en el vault; el enlace queda pendiente con el nombre que seguiría tu convención)*
> - Ejercicios parecidos: [[Algebra-Ejercicios-Aritmetica-Entera]] y `ejs_tema2` (UC2)
> - Diapositivas: [[Sesion 4.pdf]], [[Sesión 5 Divisibilidad y MCD.pdf]], [[Sesión 6 Aritmética Modular.pdf]], [[Sesión 7 RSA.pdf]]
> - Manual: [[Algebra_Ciberseguridad.pdf#page=34|§3.1.1]], [[Algebra_Ciberseguridad.pdf#page=41|§3.1.3]], [[Algebra_Ciberseguridad.pdf#page=46|§3.2.1]]

## Resumen de respuestas

| Pregunta | Respuesta | Idea clave |
|---|---|---|
| P1 | **Falso** | Contraejemplo $a=2,\ b=6,\ c=3$ |
| P2 | **Verdadero** | Lema de Gauss, demostrado con Bézout |
| P3 | **Verdadero** | Lema de Euclides: para $p$ primo, $p\nmid b\Rightarrow \text{mcd}(p,b)=1$ |
| P4 | **Verdadero** | $d\mid a,\ d\mid b\Rightarrow d\mid(sa+tb)=\text{mcd}(a,b)$ |
| P5 | **Falso** | Contraejemplo $a=b=1$: $\text{mcd}(2,2)=2\neq 1$ |
| P6 | **Verdadero** | $n=sa+tb$ y $\text{mcd}\mid a,\ \text{mcd}\mid b\Rightarrow\text{mcd}\mid n$ |
| P7 | **B, D** | $\text{mcd}(24,18)=6$: se consiguen los múltiplos de 6 |
| P8 | **B, D** | $\text{mcd}(45,75)=15$: se consiguen los múltiplos de 15 |
| P9 | **Verdadero** | $\text{mcd}(18,20)=2\neq1$; testigo $18\cdot10=0$ en $\mathbb{Z}_{20}$ |
| P10 | **C** · $8$ | Invertibles = coprimos con 20: $\{1,3,7,9,11,13,17,19\}$ |

---

# Herramientas que se usan en toda la actividad

> [!definition] Divisibilidad ([[Algebra_Ciberseguridad.pdf#page=34|manual §3.1.1]], [[Sesión 5 Divisibilidad y MCD.pdf#page=3|S5 p. 3]])
> $b\mid a$ si $\exists c\in\mathbb{Z}$ con $a=bc$. Propiedades que se usan aquí ([[Algebra_Ciberseguridad.pdf#page=35|manual, p. 35]]):
> - Si $c\mid a$ y $c\mid b$, entonces $c\mid(a+b)$ y $c\mid(a-b)$.
> - Si $c\mid a$, entonces $c\mid ka$ para todo $k\in\mathbb{Z}$, porque $a=cm\Rightarrow ka=c(km)$.
>
> Juntando las dos: **si $d$ divide a $a$ y a $b$, divide a cualquier combinación $sa+tb$.** Es la propiedad clave de esta actividad.

> [!theorem] Combinaciones lineales y mcd (identidad de Bézout) ([[Sesión 5 Divisibilidad y MCD.pdf#page=23|S5 p. 23–24]])
> 1. Cualquier combinación lineal $sa+tb$ con $s,t\in\mathbb{Z}$ es múltiplo de $\text{mcd}(a,b)$.
> 2. El $\text{mcd}(a,b)$ siempre se puede escribir como combinación lineal: $\exists s,t\in\mathbb{Z}$ con $sa+tb=\text{mcd}(a,b)$. Los coeficientes se obtienen con el **algoritmo extendido de Euclides** («Pulverizador», [[Sesión 5 Divisibilidad y MCD.pdf#page=29|S5 p. 29]]).
>
> **Conclusión del profesor:** $n\in\mathbb{Z}$ es combinación lineal de $a$ y $b$ $\iff$ $n$ es múltiplo de $\text{mcd}(a,b)$.
>
> *(El manual no enuncia este teorema; está en las diapositivas de la Sesión 5.)*

> [!definition] Método de clase para los «¿Cierto o falso?» ([[Sesión 5 Divisibilidad y MCD.pdf#page=16|S5 p. 16]])
> - **Falso** → un **contraejemplo** con números concretos y la cuenta hecha (en rojo en las diapositivas).
> - **Cierto** → **demostración** a partir de la definición y las propiedades (en verde).
>
> Antes de intentar demostrar algo, conviene probar con números pequeños. Si sale un contraejemplo, ya está.

---

# Bloque 1: Divisibilidad y mcd (P1–P6)

## P1 · Si $\text{mcd}(a,b)\neq1$ y $\text{mcd}(b,c)\neq1$, entonces $\text{mcd}(a,c)\neq1$

**Intuición.** Que $a$ y $b$ compartan un factor, y que $b$ y $c$ compartan otro, no obliga a que $a$ y $c$ compartan alguno: $b$ puede tener **dos factores primos distintos**, uno común con $a$ y otro común con $c$.

**Contraejemplo.** Tomamos $b=6=2\cdot3$, $a=2$ y $c=3$:
$$
\text{mcd}(2,6)=2\neq1,\qquad \text{mcd}(6,3)=3\neq1,\qquad \text{mcd}(2,3)=1.
$$
Se cumplen las dos hipótesis y falla la conclusión.

> [!tip] Relación con la diapositiva
> El profesor hizo el caso «complementario» en [[Sesión 5 Divisibilidad y MCD.pdf#page=16|S5 p. 16, ejercicio (iii)]]: «$\text{mcd}(a,b)=1$ y $\text{mcd}(b,c)=1\Rightarrow\text{mcd}(a,c)=1$» también es falso, con $\text{mcd}(4,5)=1$, $\text{mcd}(5,6)=1$ pero $\text{mcd}(4,6)=2$. **Ni «ser coprimos» ni «no serlo» son relaciones transitivas.**

> [!example] Respuesta P1
> **Falso**

## P2 · Si $a\mid bc$ y $\text{mcd}(a,b)=1$, entonces $a\mid c$

**Por qué hace falta la hipótesis $\text{mcd}(a,b)=1$.** Sin ella la propiedad falla. En [[Sesión 5 Divisibilidad y MCD.pdf#page=5|S5 p. 5, ejercicio 1.6]]: $4\mid(6\cdot2)=12$, pero $4\nmid6$ y $4\nmid2$. Ahí $\text{mcd}(4,6)=2\neq1$: el 4 «se reparte» entre el 6 y el 2.

**Demostración (Bézout).**
1. Como $\text{mcd}(a,b)=1$, existen $s,t\in\mathbb{Z}$ con $sa+tb=1$.
2. Multiplicamos por $c$: $\ sac+tbc=c$.
3. $a\mid sac$, porque $sac=a\cdot(sc)$.
4. $a\mid tbc$, porque $a\mid bc$ por hipótesis.
5. Entonces $a$ divide a la suma: $a\mid sac+tbc=c$. $\blacksquare$

**Ejemplo numérico.** $a=4$, $b=9$, $c=8$: $\text{mcd}(4,9)=1$ y $4\mid 72=9\cdot8$; efectivamente $4\mid8$.

> [!example] Respuesta P2
> **Verdadero**. Esta propiedad se conoce como *lema de Gauss* *(el nombre es añadido; el manual no lo usa)*.

## P3 · Sea $p$ primo. Si $p\mid bc$, entonces $p\mid b$ o $p\mid c$

**Es el caso particular de P2 cuando $a$ es primo.** Si $p\mid b$, ya está. Si $p\nmid b$:
1. Los únicos divisores naturales de $p$ son $1$ y $p$ ([[Algebra_Ciberseguridad.pdf#page=41|definición de primo, manual §3.1.3]]).
2. $\text{mcd}(p,b)$ divide a $p$, así que vale $1$ o $p$. No puede valer $p$, porque $p\nmid b$. Luego $\text{mcd}(p,b)=1$.
3. Por P2 ($p\mid bc$ y $\text{mcd}(p,b)=1$): $p\mid c$. $\blacksquare$

**Contraste con S5 p. 5.** «Si $a\mid bc$ entonces $a\mid b$ o $a\mid c$» es **falso en general** ($4\mid 6\cdot2$) y **cierto si $a$ es primo**. Los primos son justamente los números que no se pueden «repartir» entre dos factores.

> [!example] Respuesta P3
> **Verdadero**. Es el *lema de Euclides* *(nombre añadido)*. Es la pieza que garantiza la unicidad de la descomposición en primos del **teorema fundamental de la aritmética** ([[Sesion 4.pdf#page=10|S4 p. 10–11]], [[Algebra_Ciberseguridad.pdf#page=42|manual p. 42]]).

## P4 · Cualquier divisor común de $a$ y $b$ divide a $\text{mcd}(a,b)$

**Qué se pregunta exactamente.** Por definición, el $\text{mcd}$ es el **mayor** divisor común ([[Sesión 5 Divisibilidad y MCD.pdf#page=10|S5 p. 10]]), es decir, el mayor en tamaño. La pregunta es más fuerte: que todo divisor común no solo sea $\le\text{mcd}$, sino que lo **divida**.

**Demostración 1 (Bézout).** Sea $d$ con $d\mid a$ y $d\mid b$. Por Bézout, $\text{mcd}(a,b)=sa+tb$ para ciertos $s,t\in\mathbb{Z}$. Como $d$ divide a $a$ y a $b$, divide a su combinación: $d\mid sa+tb=\text{mcd}(a,b)$. $\blacksquare$

**Demostración 2 (factorización, método de la Sesión 4).** $\text{mcd}(a,b)$ = producto de los **factores primos comunes con el menor exponente** ([[Sesion 4.pdf#page=16|S4 p. 16]]). Si $d\mid a$ y $d\mid b$, cada primo de $d$ aparece en $a$ y en $b$ con exponente mayor o igual, así que su exponente en $d$ es $\le$ el mínimo. Luego $d\mid\text{mcd}(a,b)$.

**Ejemplo.** $a=12$, $b=30$, $\text{mcd}=6$. Los divisores comunes son $\{1,2,3,6\}$ ([[Sesión 5 Divisibilidad y MCD.pdf#page=11|S5 p. 11]]) y todos dividen a 6 ✓.

> [!example] Respuesta P4
> **Verdadero**

## P5 · $\text{mcd}(a+1,b+1)=\text{mcd}(a,b)$

**Contraejemplo (el más sencillo).** $a=b=1$:
$$
\text{mcd}(1+1,1+1)=\text{mcd}(2,2)=2\neq1=\text{mcd}(1,1).
$$
Otro: $a=2$, $b=4$: $\text{mcd}(3,5)=1\neq2=\text{mcd}(2,4)$.

**Por qué falla.** Sumar 1 cambia por completo la factorización: si $d\mid a$, en general $d\nmid a+1$ (de hecho $\text{mcd}(a,a+1)=1$ siempre). Lo que **sí** conserva el mcd es restar **múltiplos del otro número**:
$$
\text{mcd}(a,b)=\text{mcd}(b,\ a\bmod b)=\text{mcd}(a-kb,\ b),
$$
que es la base del **algoritmo de Euclides** ([[Sesión 5 Divisibilidad y MCD.pdf#page=17|S5 p. 17]]). Sumar la misma constante a los dos números no es una operación de ese tipo.

> [!tip] Relación con la diapositiva
> Es el mismo estilo que [[Sesión 5 Divisibilidad y MCD.pdf#page=16|S5 p. 16 (ii)]]: «$\text{mcd}(a,b)=\text{mcd}(5a,5b)$» es falso con $a=b=1$ ($\text{mcd}(1,1)=1\neq5=\text{mcd}(5,5)$). Probar primero con $a=b=1$ suele dar el contraejemplo al momento.

> [!example] Respuesta P5
> **Falso**

## P6 · Si $n$ es combinación lineal de $a$ y $b$, entonces $n$ es múltiplo de $\text{mcd}(a,b)$

**Demostración.** Sea $n=sa+tb$ con $s,t\in\mathbb{Z}$ y $d=\text{mcd}(a,b)$. Como $d\mid a$ y $d\mid b$, $d$ divide a la combinación: $d\mid sa+tb=n$. $\blacksquare$

Es el apartado (i) de [[Sesión 5 Divisibilidad y MCD.pdf#page=23|S5 p. 23]]. Ejemplo del profesor: $a=6$, $b=9$, $\text{mcd}=3$; $3\cdot6+(-1)\cdot9=9$ y $(-5)\cdot6+2\cdot9=-12$ son múltiplos de 3.

**El recíproco también es cierto** (apartado ii): todo múltiplo de $\text{mcd}(a,b)$ es combinación lineal de $a$ y $b$. Si $\text{mcd}=sa+tb$, entonces $k\cdot\text{mcd}=(ks)a+(kt)b$. De ahí la **conclusión con $\iff$** de [[Sesión 5 Divisibilidad y MCD.pdf#page=24|S5 p. 24]], que es la que se usa en P7 y P8.

> [!example] Respuesta P6
> **Verdadero**

---

# Bloque 2: Problema de las jarras (P7–P8)

> [!definition] Modelo de las jarras ([[Sesión 5 Divisibilidad y MCD.pdf#page=25|S5 p. 25–28]], «Jungla de Cristal»)
> Con jarras de $a$ y $b$ litros solo podemos **añadir** al receptáculo una jarra llena ($+a$ o $+b$) o **sacar** una jarra llena ($-a$ o $-b$). Tras varias operaciones, la cantidad del receptáculo es
> $$x\cdot a+y\cdot b,\qquad x,y\in\mathbb{Z}$$
> (con $x$ o $y$ negativos cuando se ha sacado agua). **Las cantidades alcanzables son las combinaciones lineales de $a$ y $b$**, que por la conclusión de P6 son exactamente los **múltiplos de $\text{mcd}(a,b)$**.
>
> Ejemplo de clase: con 5 L y 3 L se consiguen 4 L porque $2\cdot5+(-2)\cdot3=4$: se echa dos veces la de 5 y se sacan dos veces 3.

> [!definition] Método: algoritmo de Euclides y Pulverizador ([[Sesión 5 Divisibilidad y MCD.pdf#page=21|S5 p. 21–22]], [[Sesión 5 Divisibilidad y MCD.pdf#page=29|S5 p. 29]])
> 1. **Tabla de Euclides** $(a,\ b,\ a\bmod b)$, bajando cada fila, hasta resto 0. El último resto no nulo es el mcd.
> 2. **Pulverizador:** se escribe cada resto como combinación de $a$ y $b$, sustituyendo hacia abajo, para obtener $s$ y $t$ con $sa+tb=\text{mcd}$.

## P7 · Jarras de 24 L y 18 L

**Paso 1: mcd por Euclides**

| $a$ | $b$ | $a\bmod b$ |
|---|---|---|
| 24 | 18 | 6 |
| 18 | 6 | **0** |

$24=18\cdot1+6$ y $18=6\cdot3+0$, así que $\text{mcd}(24,18)=6$.

**Paso 2: Pulverizador**
$$
6=24-1\cdot18=1\cdot24+(-1)\cdot18.
$$
*Físicamente:* llenar la jarra de 24 y vaciarla en el receptáculo (24 L); después llenar la de 18 **con agua del receptáculo** y tirarla. Quedan 6 L.

**Paso 3: qué cantidades se consiguen.** Los múltiplos de 6 y solo ellos.

**Opciones**
- **A. 62 L** ❌ $62=6\cdot10+2$, no es múltiplo de 6.
- **B. Cualquier múltiplo de 12** ✅ Todo múltiplo de 12 es múltiplo de 6: $12k=6\cdot(2k)$. Por ejemplo, $12=2\cdot24+(-2)\cdot18$.
- **C. 1 L** ❌ $1$ no es múltiplo de 6. Haría falta $\text{mcd}=1$.
- **D. Cualquier múltiplo de 6** ✅ Es la conclusión: $6k=(k)\cdot24+(-k)\cdot18$.

> [!example] Respuesta P7
> **B y D**

## P8 · Jarras de 45 L y 75 L

**Paso 1: mcd por Euclides**

| $a$ | $b$ | $a\bmod b$ |
|---|---|---|
| 75 | 45 | 30 |
| 45 | 30 | 15 |
| 30 | 15 | **0** |

$\text{mcd}(45,75)=15$.

**Paso 2: Pulverizador**, en el formato de [[Sesión 5 Divisibilidad y MCD.pdf#page=29|S5 p. 29]] con $a=75$ y $b=45$:
$$
\begin{aligned}
30&=75-1\cdot45 &&= a-b\\
15&=45-1\cdot30 &&= b-(a-b)=-a+2b
\end{aligned}
$$
Por tanto $15=(-1)\cdot75+2\cdot45$. *Físicamente:* echar dos veces la jarra de 45 (90 L) y sacar una vez 75 L. Quedan 15 L.

**Paso 3:** se consiguen exactamente los múltiplos de 15.

**Opciones**
- **A. 115 L** ❌ $115=15\cdot7+10$, no es múltiplo de 15.
- **B. Cualquier múltiplo de 30** ✅ $30k=15\cdot(2k)$. Por ejemplo, $30=75-45$.
- **C. 1 L** ❌ $\text{mcd}=15\neq1$.
- **D. Cualquier múltiplo de 15** ✅

> [!example] Respuesta P8
> **B y D**

> [!tip] Patrón de P7 y P8
> Las dos preguntas tienen la misma estructura: una cantidad que **no** es múltiplo del mcd (A), un múltiplo del **doble** del mcd (B, verdadera), «1 L» (C, que solo valdría si el mcd fuera 1) y los múltiplos del mcd (D, verdadera). Ejercicios análogos en [[Sesión 5 Divisibilidad y MCD.pdf#page=28|S5 p. 28]] (por ejemplo, 5 L con jarras de 12 y 18: imposible porque $6\nmid5$) y el de los sensores de 24 y 36 µm de [[Sesión 5 Divisibilidad y MCD.pdf#page=30|S5 p. 30]].

---

# Bloque 3: Aritmética modular en $\mathbb{Z}_{20}$ (P9–P10)

> [!definition] Lo que hace falta ([[Algebra-Tema-3.2-Aritmetica-modular]], [[Algebra_Ciberseguridad.pdf#page=51|manual §3.2.1, p. 51]])
> En $\mathbb{Z}_n=\{0,1,\dots,n-1\}$ se suma y se multiplica tomando el resto entre $n$ ([[Sesión 6 Aritmética Modular.pdf#page=15|S6 p. 15]]).
> - $a\neq0$ es **divisor de cero** si $\exists b\neq0$ con $a\cdot b=0$ en $\mathbb{Z}_n$ ([[Sesión 6 Aritmética Modular.pdf#page=20|S6 p. 20]]).
> - $a$ es **invertible** si $\exists b$ con $a\cdot b=1$ en $\mathbb{Z}_n$ ([[Sesión 6 Aritmética Modular.pdf#page=21|S6 p. 21]]).
>
> **Teorema** ([[Sesión 6 Aritmética Modular.pdf#page=23|S6 p. 23]]): para $a\in\mathbb{Z}_n\setminus\{0\}$ son equivalentes
> 1. $a$ es invertible;
> 2. $a$ no es divisor de cero;
> 3. $\text{mcd}(a,n)=1$.
>
> **Consecuencia práctica:** cada elemento no nulo de $\mathbb{Z}_n$ es **o invertible o divisor de cero, nunca las dos cosas**. Se clasifican **sin hacer la tabla**, solo mirando el $\text{mcd}$ con $n$. Es el método de [[Sesión 7 RSA.pdf#page=8|S7 p. 8]] («clasifica los elementos de $\mathbb{Z}_8$ sin hacer la tabla»).

**Clasificación de $\mathbb{Z}_{20}$** con $20=2^2\cdot5$: $\text{mcd}(a,20)\neq1$ exactamente cuando $a$ es par o múltiplo de 5.

| $a$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $\text{mcd}(a,20)$ | 1 | 2 | 1 | 4 | 5 | 2 | 1 | 4 | 1 | 10 | 1 | 4 | 1 | 2 | 5 | 4 | 1 | 2 | 1 |
| Tipo | I | D | I | D | D | D | I | D | I | D | I | D | I | D | D | D | I | D | I |

- **Invertibles (I):** $\{1,3,7,9,11,13,17,19\}$, 8 elementos.
- **Divisores de cero (D):** $\{2,4,5,6,8,10,12,14,15,16,18\}$, 11 elementos.
- Comprobación: $8+11=19=|\mathbb{Z}_{20}\setminus\{0\}|$ ✓.

## P9 · «El elemento 18 es uno de los 11 divisores de cero de $\mathbb{Z}_{20}$»

La afirmación tiene **dos partes**, y las dos deben ser ciertas:
1. **¿18 es divisor de cero?** $\text{mcd}(18,20)=2\neq1$, así que sí (teorema).
   **Testigo** explícito: si $d=\text{mcd}(a,n)$, basta tomar $b=n/d$. Aquí $b=20/2=10\neq0$ y
   $$18\cdot10=180=9\cdot20+0\ \Rightarrow\ 18\cdot10=0\ \text{en }\mathbb{Z}_{20}.$$
2. **¿Hay exactamente 11?** Sí, según la tabla.

> [!example] Respuesta P9
> **Verdadero**

## P10 · ¿Cuántos elementos invertibles hay en $\mathbb{Z}_{20}$?

Por el teorema, son los coprimos con 20: $\{1,3,7,9,11,13,17,19\}$, **8 elementos**.

Algunos inversos, para comprobarlo: $3\cdot7=21=1$, $9\cdot9=81=4\cdot20+1=1$, $11\cdot11=121=6\cdot20+1=1$, $13\cdot17=221=11\cdot20+1=1$, $19\cdot19=361=18\cdot20+1=1$.

> [!theorem] Función $\varphi$ de Euler ([[Sesión 7 RSA.pdf#page=11|S7 p. 11–12]])
> $\varphi(n)=|\{x\in\mathbb{N}:\ 1\le x\le n,\ \text{mcd}(x,n)=1\}|$, es decir, **el número de invertibles de $\mathbb{Z}_n$**. Por tanto $\varphi(20)=8$.
>
> > [!warning] Trampa
> > La fórmula $\varphi(pq)=(p-1)(q-1)$ solo vale si $p$ y $q$ son **primos distintos**. $20=4\cdot5$ y $4$ no es primo: $(4-1)(5-1)=12\neq8$. Tampoco $20=2\cdot10$ ($1\cdot9=9$). En este caso se cuenta por la definición, como en el ejemplo de $\varphi(10)$ de [[Sesión 7 RSA.pdf#page=12|S7 p. 12]].

**Opciones:** A. 19 ❌ (serían todos los no nulos, como si 20 fuera primo) · B. 3 ❌ · **C. 8 ✅** · D. 7 ❌ (sale si se olvida el 1).

> [!example] Respuesta P10
> **C. 8**

> [!tip] Conexión con Criptografía: $\mathbb{Z}_{20}$ en RSA
> En el ejemplo RSA de clase ([[Sesión 7 RSA.pdf#page=21|S7 p. 21]]), con $p=3$, $q=11$: $n=33$ y $\varphi(33)=2\cdot10=20$. El exponente público $e$ debe ser **invertible en $\mathbb{Z}_{20}$**, y la clave privada $d$ es su inverso. En clase, $e=3$ y $d=7$ porque $3\cdot7=21=1$ en $\mathbb{Z}_{20}$. **Las 8 unidades de P10 son los 8 exponentes válidos** para ese RSA, y los 11 divisores de cero de P9 son los que no sirven.

> [!tip] Comprobación con SageMath / Python
> ```python
> # SageMath
> gcd(24,18), gcd(45,75)          # 6, 15
> xgcd(75,45)                     # (15, -1, 2) → 15 = -1·75 + 2·45
> R = Zmod(20)
> [a for a in R if a.is_unit()]   # [1, 3, 7, 9, 11, 13, 17, 19]
> euler_phi(20)                   # 8
> ```
> ```python
> # Python puro
> from math import gcd
> print([a for a in range(1,20) if gcd(a,20)==1])   # invertibles
> print([a for a in range(1,20) if gcd(a,20)!=1])   # divisores de cero (11)
> print(pow(3,-1,20))                               # inverso de 3 en Z_20 → 7
> ```

---

## Para el examen

> [!tip] Lo que hay que dominar de esta actividad
> 1. **Propiedad clave:** si $d\mid a$ y $d\mid b$, entonces $d\mid sa+tb$. Resuelve P2, P4 y P6.
> 2. **Bézout** en las dos direcciones: combinación lineal ⇔ múltiplo del mcd. Resuelve las jarras.
> 3. **Euclides + Pulverizador** con la tabla del profesor. Es seguro que cae en el examen y lo usa el RSA para calcular $d$.
> 4. **V/F:** probar primero con números pequeños ($a=b=1$, $b=6$ con factores distintos…). Si sale contraejemplo, es falso.
> 5. **$\mathbb{Z}_n$ sin tabla:** invertible ⇔ $\text{mcd}(a,n)=1$; si no, es divisor de cero, con testigo $b=n/\text{mcd}(a,n)$. Número de invertibles = $\varphi(n)$.

**Conexiones**
- **Criptografía:** Bézout y el Pulverizador calculan inversos modulares (la $d$ de RSA). $\varphi(n)$ y los invertibles de $\mathbb{Z}_{\varphi(n)}$ son el núcleo de RSA. Lo mismo en el código de Turing 2.0 ([[Sesión 6 Aritmética Modular.pdf#page=24|S6 p. 24]]).
- **LMD:** «¿cierto o falso?» con contraejemplo o demostración; P2→P3 es un ejemplo de caso particular de un resultado general.
- **Ejercicios de la colección:** UC2 ej. 1 (Euclides), ej. 3 (tabla de $\mathbb{Z}_{10}$) y ej. 4 ($\mathbb{Z}_n$ sin tabla para $11\le n\le15$), en [[Algebra-Ejercicios-Aritmetica-Entera]].
