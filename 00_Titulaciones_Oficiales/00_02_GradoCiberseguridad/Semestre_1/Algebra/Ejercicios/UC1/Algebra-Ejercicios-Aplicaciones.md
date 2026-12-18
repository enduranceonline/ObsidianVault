---
asignatura: Álgebra
tipo: ejercicios
tema: 1
apartado: "1.2-1.3"
sesiones: [2]
---

# Ejercicios — Producto cartesiano y aplicaciones

Ejercicios de [[Algebra-clase02]]. Teoría en [[Algebra-Tema-1.2-Relaciones]] y [[Algebra-Tema-1.3-Aplicaciones]].

Orden de la sesión: producto cartesiano, aplicaciones, inyectiva, sobreyectiva, biyectiva, teorema de cardinales, composición e inversa.

Estrategia general:
- **Producto cartesiano:** lista todas las combinaciones, fijando cada elemento de $A$ y emparejándolo con todos los de $B$. Comprueba que $|A \times B| = |A| \cdot |B|$.
- **¿Es aplicación?** De cada elemento del dominio debe salir **exactamente una** flecha.
- **Inyectiva:** busca dos elementos distintos con la misma imagen (contraejemplo) o demuéstralo con $f(a) = f(b) \to a = b$.
- **Sobreyectiva:** busca un elemento del conjunto de llegada sin flecha, o despeja $a$ en $f(a) = b$ para $b$ cualquiera.

---

# Ejercicios de clase

## Cardinal del producto cartesiano
Si $|A| = 6$ y $|B| = 5$, ¿cuántos elementos tiene $A \times B$?

**Resolución.** Cada uno de los $6$ elementos de $A$ se empareja con cada uno de los $5$ de $B$: $6 \cdot 5 = 30$ pares. En general, $|A \times B| = |A| \cdot |B|$ (principio de la multiplicación).

## Ejercicio 1
Calcula $\{0,1\}^2 = \{0,1\} \times \{0,1\}$.

**Resolución.** Se fija la primera coordenada y se recorre la segunda:
- con $0$: $(0,0)$, $(0,1)$
- con $1$: $(1,0)$, $(1,1)$

$$\{0,1\}^2 = \{(0,0), (0,1), (1,0), (1,1)\}$$

Los pares llevan paréntesis; el listado va entre llaves porque el resultado vuelve a ser un conjunto. Comprobación: $|\{0,1\}^2| = 2 \cdot 2 = 4$.

## Ejercicio 2
Dibuja $A = [0,1]^2$ y $B = \{(t, t^2) \mid 0 \leq t \leq 1\}$. ¿Hay alguna relación de inclusión?

**Resolución.**
- $A = [0,1] \times [0,1] = \{(x, y) \mid x \in [0,1] \wedge y \in [0,1]\}$. Tiene infinitos puntos, así que no se lista: es el **cuadrado** de vértices $(0,0)$, $(1,0)$, $(1,1)$ y $(0,1)$ (relleno).
- $B$ **no es un producto cartesiano**: la segunda coordenada depende de la primera. Con $x = t$ e $y = t^2$ es la curva $y = x^2$ entre $(0,0)$ y $(1,1)$, **creciente**.

Cuadrado $A$:
```graph
bounds: [-0.5, 1.5, 1.5, -0.5]
elements:
  - type: point
    def: [0, 0]
    att:
      name: "(0,0)"
  - type: point
    def: [1, 0]
    att:
      name: "(1,0)"
  - type: point
    def: [1, 1]
    att:
      name: "(1,1)"
  - type: point
    def: [0, 1]
    att:
      name: "(0,1)"
  - type: polygon
    def: ["e0", "e1", "e2", "e3"]
    att:
      fillColor: "#00aa00"
      fillOpacity: 0.3
```

Curva $B$:
```graph
bounds: [-0.5, 1.5, 1.5, -0.5]
elements:
  - type: functiongraph
    def: ["f:x**2", 0, 1]
  - type: point
    def: [0, 0]
    att:
      name: "(0,0)"
  - type: point
    def: [1, 1]
    att:
      name: "(1,1)"
```

Ambos juntos, para ver la inclusión:
```graph
bounds: [-0.5, 1.5, 1.5, -0.5]
elements:
  - type: point
    def: [0, 0]
  - type: point
    def: [1, 0]
  - type: point
    def: [1, 1]
  - type: point
    def: [0, 1]
  - type: polygon
    def: ["e0", "e1", "e2", "e3"]
    att:
      fillColor: "#00aa00"
      fillOpacity: 0.3
  - type: functiongraph
    def: ["f:x**2", 0, 1]
```

**Inclusión: $B \subseteq A$.** Sea $(x, y) \in B$, es decir, $x = t$ e $y = t^2$ con $t \in [0,1]$. Entonces $x = t \in [0,1]$, y como $0 \leq t \leq 1$ se tiene $0 \leq t^2 \leq t \leq 1$, luego $y = t^2 \in [0,1]$. Así $(x, y) \in [0,1] \times [0,1] = A$.

La inclusión es **propia**: $(1, 0) \in A$ pero $(1,0) \notin B$, porque $B$ obliga a $y = 1^2 = 1$.

## ¿Es aplicación?
Decide y justifica:

1. $M$: personas $\to$ personas, $x \mapsto$ madre biológica de $x$.
2. $T$: personas $\to$ personas, $x \mapsto$ hermano de $x$.
3. $C$: países $\to$ ciudades, $x \mapsto$ capital de $x$.
4. $P$: países $\to$ poblaciones, $x \mapsto$ población de $x$ con $\geq$ 100 000 habitantes.

**Resolución.**
1. **Sí**: toda persona tiene una y solo una madre biológica.
2. **No**: una persona sin hermanos se queda sin flecha, y una con varios tiene varias flechas.
3. **Sí**: cada país tiene una única capital.
4. **No**: España tendría varias imágenes (Madrid, Barcelona, Bilbao…) y un país pequeño podría no tener ninguna.

## Inyectividad y sobreyectividad de las aplicaciones anteriores
**$M$ y $C$:**
- $M$ **no es inyectiva**: dos hermanos distintos tienen la misma madre, así que dos elementos distintos llegan al mismo.
- $C$ **es inyectiva**: dos países distintos no comparten capital.

## Funciones reales: inyectiva y sobreyectiva
Estudia con el test de la recta horizontal, con $f : \mathbb{R} \to \mathbb{R}$ (salvo $\log$, con dominio $]0, +\infty[$):

| Función | ¿Inyectiva? | ¿Sobreyectiva? | Justificación |
| --- | --- | --- | --- |
| $x^2$ | No | No | $f(2) = f(-2) = 4$; la recta $y = -1$ no corta la gráfica |
| $x^3$ | Sí | Sí | Toda horizontal corta una vez; $y = 8$ viene de $x = 2$ |
| $\log x$ | Sí | Sí | Toda horizontal corta una vez |
| $c$ | No | No | Todos los $x$ van a $c$; solo se alcanza $c$ |

**Cambiando el conjunto de llegada:** $f(x) = x^2$ con $f : \mathbb{R} \to [0, +\infty[$ **sí** es sobreyectiva, porque la imagen es exactamente $[0, +\infty[$. La fórmula es la misma; lo que cambia es el conjunto de llegada.

---

## Ejercicio 3 — ¿Cuándo es $f(x) = x^2$ biyectiva?
Decide si es biyectiva en cada caso:
- (i) $f : \mathbb{R} \to [0, \infty[$
- (ii) $f : [0, \infty[ \to \mathbb{R}$
- (iii) $f : [0, \infty[ \to [0, \infty[$

**Resolución.** Se estudian las dos condiciones con el test de la recta horizontal.

- **(i)** **No inyectiva**: la horizontal $y = 1$ corta en $x = -1$ y en $x = 1$ (dos puntos distintos con la misma imagen). Es sobreyectiva (toda horizontal con $y \geq 0$ corta). Como falla una condición, **no es biyectiva**.
- **(ii)** Es inyectiva (al quedarse solo con $x \geq 0$, cada horizontal corta como máximo una vez). **No sobreyectiva**: la horizontal $y = -1$ no corta la gráfica, así que el $-1$ del conjunto de llegada no recibe flecha. **No es biyectiva.**
- **(iii)** Inyectiva y sobreyectiva: toda horizontal con $y \geq 0$ corta exactamente una vez. **Es biyectiva.**

Caso (i): dos puntos con la misma imagen.
```graph
bounds: [-3, 6, 3, -2]
elements:
  - type: functiongraph
    def: ["f:x**2"]
  - type: point
    def: [-1, 1]
    att:
      name: "(-1, 1)"
  - type: point
    def: [1, 1]
    att:
      name: "(1, 1)"
  - type: line
    def: [[-3, 1], [3, 1]]
```

Casos (ii) y (iii): dominio $[0, \infty[$. La horizontal $y = -1$ no corta; la $y = 2$ corta una vez.
```graph
bounds: [-1, 6, 3, -2]
elements:
  - type: functiongraph
    def: ["f:x**2", 0, 2.4]
  - type: line
    def: [[-1, -1], [3, -1]]
  - type: line
    def: [[-1, 2], [3, 2]]
  - type: point
    def: [1.414, 2]
    att:
      name: "(1.41, 2)"
```

**Conclusión:** la fórmula no basta. Una aplicación necesita **regla, conjunto de salida y conjunto de llegada**. Con (iii) existe la inversa: $f^{-1}(y) = \sqrt{y}$.

## Ejercicio 4 — ¿Existe una función biyectiva entre $]0,1[$ y $\mathbb{R}$?
Dibuja una.

**Resolución.** Sí existe. Una es
$$f : ]0,1[ \to \mathbb{R}, \qquad f(x) = \frac{2x - 1}{x^2 - x}.$$

**Lectura de la gráfica.** Es decreciente. Cerca de $0$ se dispara hacia $+\infty$, cruza el eje en $x = \tfrac{1}{2}$ (donde $f = 0$) y cerca de $1$ cae hacia $-\infty$. Cada horizontal la corta **exactamente una vez**.

```graph
bounds: [-0.5, 6, 1.5, -6]
elements:
  - type: functiongraph
    def: ["f:(2*x-1)/(x**2-x)", 0.03, 0.97]
  - type: line
    def: [[0, -6], [0, 6]]
  - type: line
    def: [[1, -6], [1, 6]]
  - type: line
    def: [[-0.5, 2], [1.5, 2]]
  - type: point
    def: [0.5, 0]
    att:
      name: "(1/2, 0)"
```

**Demostración algebraica.** Hay que ver que, para cada $y \in \mathbb{R}$, existe un único $x \in ]0,1[$ con $f(x) = y$. Como $x^2 - x \neq 0$ en $]0,1[$:
$$\frac{2x-1}{x^2-x} = y \iff y\,x^2 - (y+2)\,x + 1 = 0.$$
Sea $q(x) = y\,x^2 - (y+2)\,x + 1$. Se tiene $q(0) = 1 > 0$ y $q(1) = y - y - 2 + 1 = -1 < 0$.
- Si $y = 0$: $q(x) = -2x + 1$, con única raíz $x = \tfrac{1}{2} \in ]0,1[$.
- Si $y \neq 0$: $q$ cambia de signo entre $0$ y $1$, así que tiene una raíz en $]0,1[$. Un polinomio de grado 2 no puede tener dos raíces en $]0,1[$ y a la vez signos opuestos en los extremos, luego es **única**.

Por tanto $f$ es inyectiva (una sola $x$) y sobreyectiva (siempre hay una $x$): **biyectiva**.

> [!info] Observación
> $]0,1[ \subseteq \mathbb{R}$ y aun así hay una biyección. Con conjuntos **infinitos**, el teorema de cardinales (que es para finitos) no se aplica.

## Ejercicio 5 — ¿Son ciertos los recíprocos del teorema?
Con $f : A \to B$ aplicación entre conjuntos finitos:
1. "Si $\lvert A \rvert \leq \lvert B \rvert$, entonces $f$ es inyectiva."
2. "Si $\lvert A \rvert \geq \lvert B \rvert$, entonces $f$ es sobreyectiva."
3. "Si $\lvert A \rvert = \lvert B \rvert$, entonces $f$ es biyectiva."

**Resolución.** Los tres son **falsos**; basta un contraejemplo de cada uno.
1. $A = \{1,2\}$, $B = \{a,b,c\}$, $f(1) = f(2) = a$. Aquí $\lvert A \rvert = 2 \leq 3 = \lvert B \rvert$, pero $f$ no es inyectiva (dos elementos distintos con la misma imagen).
2. $A = \{1,2,3\}$, $B = \{a,b\}$, $f(1) = f(2) = f(3) = a$. Aquí $\lvert A \rvert = 3 \geq 2 = \lvert B \rvert$, pero $f$ no es sobreyectiva ($b$ no recibe flecha).
3. $A = \{1,2\}$, $B = \{a,b\}$, $f(1) = f(2) = a$. Aquí $\lvert A \rvert = \lvert B \rvert$, pero $f$ ni es inyectiva ni sobreyectiva.

**Qué sí es cierto** (finitos y $\lvert A \rvert = \lvert B \rvert$): $f$ es inyectiva $\iff$ $f$ es sobreyectiva $\iff$ $f$ es biyectiva. Es decir, con el mismo cardinal basta comprobar **una** de las dos condiciones.

## Ejercicio 6 — Composición
**Del diagrama.** $A = \{\alpha, \beta, \gamma, \delta\}$, $B = \{-1, 0, 1, 2\}$, $C = \{\rho, \sigma, \tau\}$, con $f(\alpha) = -1$, $f(\beta) = 0$, $f(\gamma) = 0$, $f(\delta) = 1$ y $g(-1) = \sigma$, $g(0) = \rho$, $g(1) = \sigma$, $g(2) = \tau$. Calcula $g \circ f$.

**Resolución.** Se sigue cada elemento del dominio:
- $(g \circ f)(\alpha) = g(f(\alpha)) = g(-1) = \sigma$
- $(g \circ f)(\beta) = g(0) = \rho$
- $(g \circ f)(\gamma) = g(0) = \rho$
- $(g \circ f)(\delta) = g(1) = \sigma$

Observa que $g(2) = \tau$ **no se usa** porque $f$ nunca llega a $2$: $\mathrm{Im}(f) = \{-1, 0, 1\} \subsetneq B$. Y $g \circ f$ no es inyectiva ($\alpha$ y $\delta$ van a $\sigma$) ni sobreyectiva ($\tau$ no recibe flecha).

### Ejemplo 1: $f(x) = x^2$ y $g(x) = \sqrt{x}$
1. Calcula $(g \circ f)(2)$ y $(g \circ f)(-3)$.
2. ¿Cuánto vale $(g \circ f)(x)$?

**Resolución.**
1. $(g \circ f)(2) = g(2^2) = g(4) = \sqrt{4} = 2$. $(g \circ f)(-3) = g((-3)^2) = g(9) = \sqrt{9} = 3$.
2. $(g \circ f)(x) = g(x^2) = \sqrt{x^2} = \lvert x \rvert$. **No es $x$**: el valor absoluto elimina el signo.

$f$ y $g$ son una la inversa de la otra **solo restringidas a $[0, \infty[$**, donde $f$ es biyectiva (caso (iii) del Ejercicio 3). Ahí $\sqrt{x^2} = x$.

### Ejercicio para practicar: $f(x) = \dfrac{1}{x}$ y $g(x) = 2x$
1. Calcula $(g \circ f)(2)$ y $(f \circ g)(2)$.
2. ¿Qué es $(g \circ f)(x)$?

> [!solution]- Solución
> 1. $(g \circ f)(2) = g(f(2)) = g\!\left(\tfrac{1}{2}\right) = 2 \cdot \tfrac{1}{2} = 1$.
>    $(f \circ g)(2) = f(g(2)) = f(4) = \tfrac{1}{4}$.
>    Son distintas: la composición **no es conmutativa**.
> 2. $(g \circ f)(x) = g\!\left(\tfrac{1}{x}\right) = \dfrac{2}{x}$, definida para $x \neq 0$ (porque $f$ requiere $x \neq 0$, es decir, $f : \mathbb{R} \setminus \{0\} \to \mathbb{R}$).
>    Para comparar: $(f \circ g)(x) = f(2x) = \dfrac{1}{2x}$, que no coincide con $\dfrac{2}{x}$.

## Ejercicio 7 — Aplicación inversa
**Teoría.** Solo parte de una **biyectiva**; el dominio de una pasa a ser el conjunto de llegada de la otra. En un diagrama de flechas, $f^{-1}$ se obtiene **invirtiendo las flechas**.

**Ejemplo con conjuntos finitos (PDF).** $f(\alpha) = \tau$, $f(\beta) = \sigma$, $f(\gamma) = \rho$ es biyectiva. Entonces $f^{-1}(\tau) = \alpha$, $f^{-1}(\sigma) = \beta$ y $f^{-1}(\rho) = \gamma$.

### Ejemplo 2 — Permutaciones de 4 bits
Sea $\pi = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 2 & 4 & 1 & 3 \end{pmatrix}$, es decir, el bit de la posición $i$ pasa a la posición $\pi(i)$.
1. Permuta $1010$ según $\pi$.
2. Calcula $\pi^{-1}$ y aplícala al resultado.

**Resolución.**
1. Posiciones $p_1 p_2 p_3 p_4 = 1\,0\,1\,0$. Cada bit se mueve:
   - $p_1 = 1$ va a la posición $\pi(1) = 2$.
   - $p_2 = 0$ va a la posición $\pi(2) = 4$.
   - $p_3 = 1$ va a la posición $\pi(3) = 1$.
   - $p_4 = 0$ va a la posición $\pi(4) = 3$.

   Resultado: posición 1 $= 1$, posición 2 $= 1$, posición 3 $= 0$, posición 4 $= 0$, es decir, $\pi(1010) = 1100$.
2. $\pi^{-1}$ invierte las flechas: $\pi(3) = 1$ da $\pi^{-1}(1) = 3$; $\pi(1) = 2$ da $\pi^{-1}(2) = 1$; $\pi(4) = 3$ da $\pi^{-1}(3) = 4$; $\pi(2) = 4$ da $\pi^{-1}(4) = 2$:
$$\pi^{-1} = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 3 & 1 & 4 & 2 \end{pmatrix}.$$
   Aplicada a $1100$: $p_1 = 1 \to 3$, $p_2 = 1 \to 1$, $p_3 = 0 \to 4$, $p_4 = 0 \to 2$. Resultado: posiciones $1,2,3,4$ con $1, 0, 1, 0$, es decir, $\pi^{-1}(1100) = 1010$, el valor de partida.

---

# Ejercicios de ampliación

## Ampliación 1 — Producto cartesiano
Sean $A = \{a, b\}$ y $B = \{1, 2, 3\}$. Escribe $A \times B$ y $B \times A$, da sus cardinales y decide si son iguales.

> [!solution]- Solución
> - $A \times B = \{(a,1), (a,2), (a,3), (b,1), (b,2), (b,3)\}$, con $|A \times B| = 2 \cdot 3 = 6$.
> - $B \times A = \{(1,a), (2,a), (3,a), (1,b), (2,b), (3,b)\}$, con $|B \times A| = 3 \cdot 2 = 6$.
> - **No son iguales**, aunque tengan el mismo cardinal: $(a, 1) \in A \times B$ pero $(a,1) \notin B \times A$, porque en un par ordenado importa el orden. El producto cartesiano no es conmutativo.

## Ampliación 2 — Dibujar y comparar
Dibuja $R = [0,2] \times [1,3]$ y $C = \{(x, x+1) \mid 0 \leq x \leq 2\}$. ¿Hay inclusión?

> [!solution]- Solución
> - $R$ es el **rectángulo** de vértices $(0,1)$, $(2,1)$, $(2,3)$ y $(0,3)$.
> - $C$ es el **segmento** de la recta $y = x + 1$ que va de $(0,1)$ a $(2,3)$. No es un producto cartesiano porque $y$ depende de $x$.
> - **$C \subseteq R$:** si $x \in [0,2]$, entonces $y = x + 1 \in [1,3]$. Por tanto $(x, y) \in [0,2] \times [1,3] = R$.
> - Es propia: $(2, 1) \in R$ pero $(2,1) \notin C$, porque $2 + 1 = 3 \neq 1$.
> - El segmento $C$ es justo una de las diagonales del rectángulo.
>
> ```graph
> bounds: [-1, 4, 4, -1]
> elements:
>   - type: point
>     def: [0, 1]
>   - type: point
>     def: [2, 1]
>   - type: point
>     def: [2, 3]
>   - type: point
>     def: [0, 3]
>   - type: polygon
>     def: ["e0", "e1", "e2", "e3"]
>     att:
>       fillColor: "#00aa00"
>       fillOpacity: 0.3
>   - type: functiongraph
>     def: ["f:x+1", 0, 2]
> ```

## Ampliación 3 — Aplicaciones entre conjuntos finitos
1. $f : \{1,2,3,4\} \to \{a,b,c\}$ con $f(1) = a$, $f(2) = a$, $f(3) = c$, $f(4) = b$. ¿Es aplicación? Calcula $\mathrm{Im}(f)$ y decide si es inyectiva y sobreyectiva.
2. $g : \{1,2,3\} \to \{a,b,c,d\}$ con $g(1) = b$, $g(2) = c$, $g(3) = d$. Decide lo mismo.

> [!solution]- Solución
> 1. **Es aplicación**: cada elemento de $\{1,2,3,4\}$ tiene exactamente una imagen. $\mathrm{Im}(f) = \{a, b, c\}$.
>    - **No inyectiva**: $f(1) = f(2) = a$ con $1 \neq 2$. (Con cardinales: $|A| = 4 > 3 = |B|$, no puede ser inyectiva.)
>    - **Sobreyectiva**: la imagen es todo el conjunto de llegada, $\mathrm{Im}(f) = \{a,b,c\} = B$.
> 2. **Es aplicación**, con $\mathrm{Im}(g) = \{b, c, d\}$.
>    - **Inyectiva**: las tres imágenes $b, c, d$ son distintas.
>    - **No sobreyectiva**: $a \in B$ no recibe ninguna flecha. (Con cardinales: $|A| = 3 < 4 = |B|$, no puede ser sobreyectiva.)

## Ampliación 4 — Funciones de $\mathbb{R}$ en $\mathbb{R}$
Estudia la inyectividad y la sobreyectividad de:

1. $f(x) = 2x + 1$
2. $f(x) = |x|$
3. $f(x) = e^x$ (valores siempre positivos)

> [!solution]- Solución
> 1. $f(x) = 2x + 1$:
>    - **Inyectiva**: si $2a + 1 = 2b + 1$, entonces $a = b$.
>    - **Sobreyectiva**: dado $y \in \mathbb{R}$, $x = \dfrac{y - 1}{2} \in \mathbb{R}$ cumple $f(x) = y$.
> 2. $f(x) = |x|$:
>    - **No inyectiva**: $f(-1) = f(1) = 1$.
>    - **No sobreyectiva**: $-1$ no tiene preimagen, porque $|x| \geq 0$.
> 3. $f(x) = e^x$:
>    - **Inyectiva**: toda horizontal la corta como máximo una vez.
>    - **No sobreyectiva** con $f : \mathbb{R} \to \mathbb{R}$: ningún $x$ da $f(x) = 0$ ni valores negativos.
>    - Con $f : \mathbb{R} \to ]0, +\infty[$ sí sería sobreyectiva (y por tanto biyectiva).

## Ampliación 5 — Hacer biyectiva una función
Para $f(x) = x^2$, da un dominio y un conjunto de llegada que la hagan biyectiva.

> [!solution]- Solución
> Se necesita quitar lo que la hace no inyectiva y no sobreyectiva:
> - **Inyectividad:** el problema es que $x$ y $-x$ dan lo mismo. Se restringe el dominio a $[0, +\infty[$.
> - **Sobreyectividad:** la imagen es $[0, +\infty[$, así que se toma ese como conjunto de llegada.
>
> Entonces $f : [0, +\infty[ \to [0, +\infty[$, $f(x) = x^2$ es biyectiva. Comprobación: dado $y \geq 0$, el único $x \geq 0$ con $x^2 = y$ es $x = \sqrt{y}$.

## Ampliación 6 — Contar aplicaciones
Sean $A = \{1,2\}$ y $B = \{a,b,c\}$.
1. ¿Cuántas aplicaciones $f : A \to B$ hay?
2. ¿Cuántas son inyectivas?
3. ¿Cuántas son sobreyectivas?

> [!solution]- Solución
> 1. Para cada elemento de $A$ se elige su imagen entre los $3$ de $B$: $3 \cdot 3 = 3^2 = 9$. (En general hay $|B|^{|A|}$.)
> 2. Para $1$ se elige entre $3$ opciones y para $2$ entre las $2$ restantes (no puede repetir): $3 \cdot 2 = 6$.
> 3. **Ninguna**: $|A| = 2 < 3 = |B|$, así que dos elementos no pueden cubrir tres.
>
> Este tipo de conteo es el de la combinatoria ([[Algebra-Tema-2-Combinatoria]]).

## Ampliación 7 — Una función de probabilidad
Sea $\Omega = \{\text{cara}, \text{cruz}\}$ y $P : \mathcal{P}(\Omega) \to [0,1]$ con $P(\emptyset) = 0$, $P(\{\text{cara}\}) = \tfrac{1}{2}$, $P(\{\text{cruz}\}) = \tfrac{1}{2}$ y $P(\Omega) = 1$. ¿Cuál es su dominio? Calcula su imagen y decide si es inyectiva o sobreyectiva.

> [!solution]- Solución
> - **Dominio:** $\mathcal{P}(\Omega) = \{\emptyset, \{\text{cara}\}, \{\text{cruz}\}, \Omega\}$, con $2^2 = 4$ elementos.
> - **Imagen:** $\mathrm{Im}(P) = \{0, \tfrac{1}{2}, 1\}$.
> - **No inyectiva**: $P(\{\text{cara}\}) = P(\{\text{cruz}\}) = \tfrac{1}{2}$ con $\{\text{cara}\} \neq \{\text{cruz}\}$.
> - **No sobreyectiva**: por ejemplo $\tfrac{1}{4} \in [0,1]$ no recibe ninguna flecha; la imagen tiene solo 3 valores de los infinitos del conjunto de llegada.

## Ampliación 8 — Calcular inversas
Calcula la inversa de:
1. $f : \mathbb{R} \to \mathbb{R}$, $f(x) = 3x - 2$.
2. $f : [0, \infty[ \to [0, \infty[$, $f(x) = x^2$.
3. $f : \mathbb{R} \to \mathbb{R}$, $f(x) = x^2$. ¿Existe?

> [!solution]- Solución
> 1. Es biyectiva. Se escribe $y = 3x - 2$ y se despeja: $x = \dfrac{y + 2}{3}$. Luego $f^{-1}(y) = \dfrac{y + 2}{3}$. **Comprobación:** $f(f^{-1}(y)) = 3 \cdot \dfrac{y+2}{3} - 2 = y$.
> 2. Es biyectiva (Ejercicio 3, caso iii). De $y = x^2$ con $x \geq 0$ se obtiene $x = \sqrt{y}$. Luego $f^{-1}(y) = \sqrt{y}$, con $f^{-1} : [0, \infty[ \to [0, \infty[$.
> 3. **No existe**: no es inyectiva ($f(-1) = f(1) = 1$) ni sobreyectiva (el $-1$ no tiene origen). Con $y = 4$, $x$ podría ser $2$ o $-2$, y la inversa no sabría a cuál ir.

## Ampliación 9 — Otra permutación de 4 bits
Sea $\sigma = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 3 & 4 & 2 & 1 \end{pmatrix}$.
1. Aplica $\sigma$ a $1011$.
2. Calcula $\sigma^{-1}$ y recupera el valor original.
3. ¿Cuántas permutaciones de 4 posiciones hay?

> [!solution]- Solución
> 1. $p_1 = 1 \to$ posición $3$; $p_2 = 0 \to$ posición $4$; $p_3 = 1 \to$ posición $2$; $p_4 = 1 \to$ posición $1$. Resultado: posiciones $1,2,3,4$ con $1, 1, 1, 0$, es decir, $\sigma(1011) = 1110$.
> 2. Invirtiendo flechas: $\sigma(4) = 1$, $\sigma(3) = 2$, $\sigma(1) = 3$, $\sigma(2) = 4$. Entonces $\sigma^{-1} = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 4 & 3 & 1 & 2 \end{pmatrix}$. Aplicada a $1110$: $p_1 = 1 \to 4$, $p_2 = 1 \to 3$, $p_3 = 1 \to 1$, $p_4 = 0 \to 2$. Resultado: $1, 0, 1, 1$, es decir, $1011$, el valor de partida.
> 3. Son las ordenaciones de 4 elementos: $4! = 24$ (permutaciones sin repetición, [[Algebra-Tema-2-Combinatoria]]).

## Ampliación 10 — Composición, inyectividad y sobreyectividad
Sean $f : A \to B$ y $g : B \to C$ aplicaciones.
1. Demuestra que si $g \circ f$ es inyectiva, entonces $f$ es inyectiva. ¿Tiene por qué serlo $g$?
2. Demuestra que si $g \circ f$ es sobreyectiva, entonces $g$ es sobreyectiva. ¿Tiene por qué serlo $f$?

> [!solution]- Solución
> 1. Sean $a, a' \in A$ con $f(a) = f(a')$. Aplicando $g$: $g(f(a)) = g(f(a'))$, es decir, $(g \circ f)(a) = (g \circ f)(a')$. Como $g \circ f$ es inyectiva, $a = a'$. Luego $f$ es inyectiva.
>    **$g$ no tiene por qué serlo.** Contraejemplo: $A = \{1\}$, $B = \{a, b\}$, $C = \{x\}$, $f(1) = a$, $g(a) = g(b) = x$. Aquí $g \circ f$ es inyectiva (solo hay un elemento) y $g$ no ($g(a) = g(b)$).
> 2. Sea $c \in C$. Como $g \circ f$ es sobreyectiva, existe $a \in A$ con $g(f(a)) = c$. Entonces $b = f(a) \in B$ cumple $g(b) = c$. Luego $g$ es sobreyectiva.
>    **$f$ no tiene por qué serlo.** Con el mismo contraejemplo: $g \circ f : \{1\} \to \{x\}$ es sobreyectiva, y $f$ no (el $b$ no recibe flecha).

---

## Enlaces
- [[Algebra-clase02]]
- [[Algebra-Tema-1.2-Relaciones]]
- [[Algebra-Tema-1.3-Aplicaciones]]
- [[Algebra-Ejercicios-Conjuntos]]
- [[Algebra-Ejercicios-UC1]]
