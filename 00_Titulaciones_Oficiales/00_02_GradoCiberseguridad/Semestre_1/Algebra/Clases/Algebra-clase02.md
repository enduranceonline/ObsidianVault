---
asignatura: Álgebra
tipo: clase
sesion: 2
fecha:
profesor: Dr. Guillem Cobos
material: "[[04GCIB - Sesión 2 - Aplicaciones.pdf]]"
email: gcobos@professor.universidadviu.com
---

# Clase 02 — Producto cartesiano y aplicaciones

## Qué se vio
- Refresco de **conjunto potencia** $\mathcal{P}(A)$: el conjunto de todos los subconjuntos posibles de $A$ → [[Algebra-Tema-1.1-Conjuntos]]
- **Producto cartesiano** (introducción) → [[Algebra-Tema-1.2-Relaciones]]
  - $A \times B$ es el conjunto de todos los **pares ordenados** $(a, b)$ con $a \in A$ en la primera posición y $b \in B$ en la segunda: $A \times B = \{(a, b) \mid a \in A \wedge b \in B\}$.
  - Ejemplo: $A = \{1,2,3\}$, $B = \{\alpha, \beta\}$ da $A \times B = \{(1,\alpha), (1,\beta), (2,\alpha), (2,\beta), (3,\alpha), (3,\beta)\}$ (todas las combinaciones).
  - Pregunta del profesor: si $|A| = 6$ y $|B| = 5$, ¿cuántos elementos tiene $A \times B$? Respuesta: $6 \cdot 5 = 30$, es decir, $|A \times B| = |A| \cdot |B|$.
  - Los pares ordenados llevan paréntesis; el listado va entre llaves porque el producto cartesiano vuelve a ser un conjunto.
  - Ejercicio 1: $\{0,1\}^2 = \{0,1\} \times \{0,1\} = \{(0,0), (0,1), (1,0), (1,1)\}$.
  - Ejercicio 2: dibujar $A = [0,1]^2$ y $B = \{(t, t^2) \mid 0 \leq t \leq 1\}$ → [[Algebra-Ejercicios-Aplicaciones]]
    - $A$ no se puede listar (hay infinitos puntos): es el **cuadrado** del plano, con $x \in [0,1]$ e $y \in [0,1]$.
    - $B$ **no** es un producto cartesiano: la segunda coordenada depende de la primera ($y = x^2$). Es el trazo de la parábola entre $(0,0)$ y $(1,1)$, creciente.
    - Relación de inclusión: $B \subseteq A$ (enlaza con la Sesión 1).
- **Aplicación (o función)**: ambos nombres son equivalentes → [[Algebra-Tema-1.3-Aplicaciones]]
  - Relaciona (mapea) cada elemento de $A$ con **un único** elemento de $B$, y se escribe $f(a) = b$.
  - Ejemplo de la edad: para cada persona existe un único número tal que su edad es ese número. Una persona no puede tener más de una edad.
  - **Dominio**: el conjunto de salida ($A$). **Conjunto de llegada**: $B$ (por ejemplo, las edades entre 0 y 120). **Imagen** (recorrido): los elementos de $B$ que **reciben alguna flecha**, $f(A) \subseteq B$.
  - Es normal que haya elementos de $B$ sin flecha (los que no se consideran). Lo que **no** puede ocurrir es que un elemento de $A$ se quede sin flecha, ni que salgan dos de él.
  - Duda de alumno: ¿los dos conjuntos de personas son distintos aunque tengan los mismos elementos? Respuesta del profesor: es el mismo conjunto, pero se dibuja dos veces porque juega dos papeles, valores de salida y valores de llegada (targets).
  - **¿Es aplicación?** Ejemplos abstractos:
    - $M$: personas $\to$ personas, $x \mapsto$ madre biológica de $x$. **Sí**: cada persona tiene una y solo una.
    - $T$: personas $\to$ personas, $x \mapsto$ hermano de $x$. **No**: hay personas sin hermanos y personas con varios.
    - $C$: países $\to$ ciudades, $x \mapsto$ capital de $x$. **Sí**: cada país tiene una capital.
    - $P$: países $\to$ poblaciones, $x \mapsto$ población de $x$ con $\geq$ 100 000 habitantes. **No**: España tendría varias (Madrid, Barcelona, Bilbao…) y un país pequeño podría no tener ninguna.
  - **Funciones habituales**: se analiza su dominio y su imagen (a veces como intervalos) a partir de la gráfica: el dominio son los valores del eje horizontal y la imagen, las coordenadas $y$ de los puntos de la gráfica.
    - Cuadrática, radical y logarítmica. En la logarítmica, aunque parezca que se estanca, **crece indefinidamente**: no tiene asíntota horizontal, solo crece muy lentamente.
    - Funciones de probabilidad: su conjunto de salida son las **partes** de $\Omega$ (el conjunto de resultados de un experimento aleatorio) y asignan un número a cada subconjunto de resultados posibles.
- **Adjetivos para aplicaciones**: inyectiva, sobreyectiva y biyectiva.
  - **Inyectiva**: lleva elementos **distintos** del dominio a elementos **distintos** del conjunto de llegada.
    - $M$ **no** es inyectiva: personas distintas (hermanos) comparten madre.
    - $C$ **sí** es inyectiva: países distintos tienen capitales distintas.
    - $f(x) = x^2$ **no** es inyectiva: $f(2) = f(-2) = 4$. Dibujado con círculos, salen dos flechas (de $2$ y de $-2$) al mismo elemento $4$.
    - $f(x) = x^3$ y $f(x) = \log x$ **sí** lo son. $f(x) = c$ (constante) es lo menos inyectivo posible: infinitos valores de $x$ apuntan a $c$.
    - **Test de la recta horizontal** (para funciones de $\mathbb{R}$ con gráfica): es inyectiva si toda recta horizontal corta la gráfica **como máximo una vez**.
  - **Sobreyectiva**: ningún elemento del conjunto de llegada $B$ se queda sin recibir flecha.
    - Apunte del profesor: aunque todos los elementos de $A$ estén asociados y alguno de $B$ reciba dos flechas, si queda un elemento de $B$ sin mapear, **no** es sobreyectiva.
    - **Test de la recta horizontal**: es sobreyectiva si toda recta horizontal (en el rango del conjunto de llegada) corta la gráfica **al menos una vez**. Inyectiva era *una vez como máximo*; sobreyectiva es *al menos una vez*.
    - Con $f : \mathbb{R} \to \mathbb{R}$: $x^2$ **no** es sobreyectiva; $x^3$ **sí** (por ejemplo, $8$ en $y$ viene de $2$ en $x$, porque $2^3 = 8$); $\log x$ **sí**; $c$ **no**.
    - Si el conjunto de llegada fuera $[0, +\infty[$, entonces $f(x) = x^2$ **sí** sería sobreyectiva, porque el test solo se hace con rectas entre $0$ y $+\infty$.
  - Una misma fórmula puede pasar de no sobreyectiva a sobreyectiva (o de no inyectiva a inyectiva) según cómo se defina la función. Para definirla hacen falta **tres cosas**:
    1. la regla (por ejemplo, $f(x) = x^2$),
    2. el conjunto de salida (dominio),
    3. el conjunto de llegada. Por ejemplo, $f : \mathbb{R} \to \mathbb{R}$.
- **Biyectiva**: inyectiva y sobreyectiva a la vez (cada elemento de llegada recibe **exactamente una** flecha) → [[Algebra-Tema-1.3-Aplicaciones]]
  - Ejercicio 1: ¿cuándo es $f(x) = x^2$ biyectiva?
    - (i) $f : \mathbb{R} \to [0, \infty[$: **no inyectiva** ($f(-1) = f(1) = 1$), luego no biyectiva.
    - (ii) $f : [0, \infty[ \to \mathbb{R}$: **no sobreyectiva** (el $-1$ no recibe flecha), luego no biyectiva.
    - (iii) $f : [0, \infty[ \to [0, \infty[$: **biyectiva**.
  - Ejercicio 2: ¿existe alguna función biyectiva entre $]0,1[$ y $\mathbb{R}$? Dibuja. Sí: $f(x) = \dfrac{2x - 1}{x^2 - x}$. Su gráfica baja de $+\infty$ (cerca de $0$) a $-\infty$ (cerca de $1$) y cada recta horizontal la corta una vez. → [[Algebra-Ejercicios-Aplicaciones]]
- **Teorema** (conjuntos finitos y $f : A \to B$ aplicación), con diagramas de flechas:
  1. Si $f$ es inyectiva, $\lvert A \rvert \leq \lvert B \rvert$.
  2. Si $f$ es sobreyectiva, $\lvert A \rvert \geq \lvert B \rvert$.
  3. Si $f$ es biyectiva, $\lvert A \rvert = \lvert B \rvert$.
  - Ejercicio planteado para pensar: **¿son ciertos los recíprocos?** (los tres enunciados con "entonces" al revés). Resolución propuesta: los tres son falsos, con una aplicación constante como contraejemplo → [[Algebra-Ejercicios-Aplicaciones]]
- **Composición de aplicaciones**: dadas $f : A \to B$ y $g : B \to C$, $(g \circ f)(a) = g(f(a))$.
  - Ejemplo del PDF con diagrama: $(g \circ f)(\alpha) = g(-1) = \sigma$, $(g \circ f)(\beta) = g(0) = \rho$, $(g \circ f)(\gamma) = g(0) = \rho$ y $(g \circ f)(\delta) = g(1) = \sigma$.
  - Ejemplo 1: $f(x) = x^2$ y $g(x) = \sqrt{x}$.
    - (i) $(g \circ f)(2) = g(4) = 2$ y $(g \circ f)(-3) = g(9) = 3$.
    - (ii) $(g \circ f)(x) = g(x^2) = \sqrt{x^2} = \lvert x \rvert$.
    - Observación: son una la inversa de la otra, pero solo donde $f$ es biyectiva ($x \geq 0$).
  - Ejercicio para practicar: $f(x) = \dfrac{1}{x}$ y $g(x) = 2x$. (i) Calcula $(g \circ f)(2)$ y $(f \circ g)(2)$. (ii) ¿Qué es $(g \circ f)(x)$?
- **Aplicación inversa**: solo parte de una aplicación **biyectiva**. Lo que era el dominio de una pasa a ser el conjunto de llegada de la otra ($f : A \to B$ y $f^{-1} : B \to A$). En un diagrama, se invierten las flechas.
  - Ejemplo 2: permutaciones de 4 bits, $\pi = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 2 & 4 & 1 & 3 \end{pmatrix}$.
    - (1) Permuta $1010$ según $\pi$: da $1100$.
    - (2) Aplica $\pi^{-1} = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 3 & 1 & 4 & 2 \end{pmatrix}$ al resultado: vuelve a $1010$.

## Avisos
- Sin avisos nuevos registrados en esta sesión.
- Esta sesión llegó hasta la **aplicación inversa**, que cierra las diapositivas del PDF. Los ejercicios 1, 2, el de los recíprocos y el de composición quedaron planteados; las resoluciones están en [[Algebra-Ejercicios-Aplicaciones]].

## Por ampliar (en Temas y Ejercicios)
- Numerabilidad (1.3.4): está en el libro, no en las diapositivas → [[Algebra-Tema-1.3-Aplicaciones]] (adelantado).
- Las permutaciones de bits conectan con la criptografía por bloques (asignatura de Criptografía) y con el conteo de permutaciones $n!$ → [[Algebra-Tema-2-Combinatoria]]
- Gráficos para cada función habitual con el plugin **Graphs** (sintaxis YAML) → [[Algebra-Tema-1.3-Aplicaciones]], sección "Cómo dibujar con el plugin Graphs".
- Relaciones y relaciones de equivalencia (1.2.1 y 1.2.2) → [[Algebra-Tema-1.2-Relaciones]]
- Combinatoria: el conteo de $|A \times B| = |A| \cdot |B|$ es el **principio de la multiplicación** → [[Algebra-Tema-2-Combinatoria]]

## Enlaces
- [[Algebra-Tema-1.2-Relaciones]]
- [[Algebra-Tema-1.3-Aplicaciones]]
- [[Algebra-Ejercicios-Aplicaciones]]
- [[Algebra-Ejercicios-UC1]]
- [[Algebra-clase01]]
- [[04GCIB - Sesión 2 - Aplicaciones.pdf]]
