---
asignatura: Álgebra
tipo: tema
tema: 1
apartado: "1.3"
sesiones: [2]
estado: parcial
material: "[[Algebra_Ciberseguridad.pdf]]"
---

# 1.3 Aplicaciones

> [!info] Estado de la nota
> - **Visto en clase (Sesión 2, [[Algebra-clase02]]):** aplicación, dominio e imagen, funciones habituales, inyectiva, sobreyectiva, biyectiva, teorema de cardinales, composición e inversa.
> - **Adelantado (aún no visto):** numerabilidad (1.3.4), que está en el libro y no en las diapositivas de la sesión.
>
> Fuentes: apartado 1.3 de [[Algebra_Ciberseguridad.pdf]] y [[04GCIB - Sesión 2 - Aplicaciones.pdf]]. Ejercicios en [[Algebra-Ejercicios-Aplicaciones]] y [[Algebra-Ejercicios-UC1]].
>
> Convención del libro: $\mathbb{N} = \{1, 2, 3, \ldots\}$ (el $0$ no está en $\mathbb{N}$).

## Aplicación (o función)
Una relación $f$ de $A$ en $B$ es una **aplicación** (o función; el profesor las usa como sinónimos) si
$$\forall a \in A,\ \exists!\, b \in B \text{ tal que } f(a) = b,$$
es decir, **cada** elemento de $A$ tiene **exactamente un** elemento de $B$ asociado. Se escribe $f : A \to B$.

### Glosario de nombres
| Nombre | Símbolo | Qué es |
| --- | --- | --- |
| **Dominio** | $\mathrm{Dom}(f) = A$ | Conjunto de salida: de aquí salen las flechas |
| **Conjunto de llegada** | $B$ | Conjunto al que apuntan las flechas (el "target"). Puede tener elementos sin flecha |
| **Imagen** (recorrido) | $\mathrm{Im}(f) = f(A) = \{f(a) \mid a \in A\}$ | Los elementos de $B$ que **sí reciben** alguna flecha. Siempre $\mathrm{Im}(f) \subseteq B$ |

> [!warning] Cuidado con la palabra "codominio"
> En las diapositivas del curso, $f(A)$ se llama "**codominio, recorrido o imagen**". En muchos otros libros, "codominio" es el conjunto de llegada $B$. Para no confundirse, en estas notas se usa **conjunto de llegada** para $B$ e **imagen** para $f(A)$.

> [!warning] Dos formas de que NO sea aplicación
> 1. Un elemento de $A$ con **dos** imágenes (por ejemplo $f(1) = 1$ y $f(1) = 3$).
> 2. Un elemento de $A$ **sin** imagen.
>
> Que un elemento de $B$ no reciba flechas no impide ser aplicación; solo impide ser sobreyectiva.

> [!tip] Comprobación rápida con diagramas de flechas
> Dibuja $A$ a la izquierda y $B$ a la derecha. Es aplicación si **de cada punto de $A$ sale exactamente una flecha**. A cada punto de $B$ pueden llegar 0, 1 o varias.

### Ejemplos con conjuntos finitos (diapositivas)
Sea $A = \{1, 2, 3\}$ y $B = \{1, 3, 5, 8\}$.

1. $f(1) = 3$, $f(2) = 5$, $f(3) = 3$: **es aplicación**, con $\mathrm{Dom}(f) = \{1,2,3\}$ e $\mathrm{Im}(f) = \{3, 5\} \subseteq B$.
2. $f(1) = 1$, $f(1) = 3$, $f(2) = 5$, $f(3) = 8$: **no es aplicación**, porque $1 \in A$ tiene dos valores asignados.
3. $f(1) = 5$ y $f(3) = 8$: **no es aplicación**, porque $2 \in A$ no tiene ningún valor asignado.

### Ejemplos de la vida cotidiana (clase)
| Correspondencia | ¿Aplicación? | Motivo |
| --- | --- | --- |
| $M$: personas $\to$ personas, $x \mapsto$ madre biológica de $x$ | **Sí** | Cada persona tiene una y solo una madre biológica |
| $T$: personas $\to$ personas, $x \mapsto$ hermano de $x$ | **No** | Hay personas sin hermanos y personas con varios |
| $C$: países $\to$ ciudades, $x \mapsto$ capital de $x$ | **Sí** | Cada país tiene una capital |
| $P$: países $\to$ poblaciones, $x \mapsto$ población de $x$ con $\geq$ 100 000 hab. | **No** | España tendría varias; un país pequeño podría no tener ninguna |
| Edad: personas $\to$ $\{0, \ldots, 120\}$ | **Sí** | Una persona no puede tener más de una edad |

El mismo conjunto (personas) aparece dos veces porque juega **dos papeles**: valores de salida y valores de llegada.

## Funciones habituales: dominio e imagen
El **dominio** son los valores del eje horizontal para los que la función está definida, y la **imagen**, las coordenadas $y$ de los puntos de la gráfica. Se expresan como intervalos o unión de intervalos (ver notación en [[Algebra-Tema-1.1-Conjuntos]]).

| Función | Nombre | Dominio | Imagen |
| --- | --- | --- | --- |
| $f(x) = x^2$ | cuadrática | $\mathbb{R}$ | $[0, +\infty[$ |
| $f(x) = x^3$ | cúbica | $\mathbb{R}$ | $\mathbb{R}$ |
| $f(x) = \sqrt{x}$ | radical | $[0, +\infty[$ | $[0, +\infty[$ |
| $f(x) = \log x$ | logarítmica | $]0, +\infty[$ | $\mathbb{R}$ |
| $f(x) = c$ | constante | $\mathbb{R}$ | $\{c\}$ |

Aquí $\log$ es el logaritmo neperiano (en base $e$).

> [!tip] Sobre la logarítmica
> Aunque la gráfica parezca estancarse, **crece indefinidamente**: no hay asíntota horizontal. Es solo muy lenta: para llegar a $y = 10$ hace falta $x = e^{10} \approx 22\,026$.

**Funciones de probabilidad.** Su dominio son las **partes** $\mathcal{P}(\Omega)$ del conjunto $\Omega$ de resultados de un experimento aleatorio, y asignan un número a cada subconjunto de resultados posibles (la probabilidad de ese suceso).

### Gráficas (plugin Graphs)
Cuadrática $f(x) = x^2$ y dos puntos con la misma imagen (recta $y = 4$):
```graph
bounds: [-4, 6, 4, -2]
elements:
  - type: functiongraph
    def: ["f:x**2"]
  - type: point
    def: [2, 4]
    att:
      name: "(2, 4)"
  - type: point
    def: [-2, 4]
    att:
      name: "(-2, 4)"
  - type: line
    def: [[-4, 4], [4, 4]]
```

Cúbica $f(x) = x^3$ (la recta $y = 8$ corta una sola vez):
```graph
bounds: [-3, 9, 3, -9]
elements:
  - type: functiongraph
    def: ["f:x**3"]
  - type: point
    def: [2, 8]
    att:
      name: "(2, 8)"
  - type: line
    def: [[-3, 8], [3, 8]]
```

Radical $f(x) = \sqrt{x}$:
```graph
bounds: [-2, 4, 10, -1]
elements:
  - type: functiongraph
    def: ["f:sqrt(x)"]
```

Logarítmica $f(x) = \log x$ (la recta $y = 1$ corta en $x = e \approx 2{,}72$):
```graph
bounds: [-1, 4, 10, -4]
elements:
  - type: functiongraph
    def: ["f:log(x)"]
  - type: point
    def: [2.718, 1]
    att:
      name: "(e, 1)"
  - type: line
    def: [[-1, 1], [10, 1]]
```

Constante $f(x) = 3$:
```graph
bounds: [-5, 6, 5, -2]
elements:
  - type: functiongraph
    def: ["f:0*x+3"]
```

## 1.3.1 Inyectiva, sobreyectiva y biyectiva

### Inyectiva (visto en clase)
$f$ es **inyectiva** si $\forall a, b \in A,\ f(a) = f(b) \to a = b$. Es decir, $f$ **lleva elementos distintos de $A$ a elementos distintos de $B$**: no hay dos flechas que lleguen al mismo punto.

- **Para probarla**: supón $f(a) = f(b)$ y deduce $a = b$.
- **Para refutarla**: da dos elementos **distintos** con la misma imagen (contraejemplo).
- **Test de la recta horizontal** (funciones de $\mathbb{R}$ con gráfica): es inyectiva si **toda recta horizontal corta la gráfica como máximo una vez**.
- Ejemplo de las diapositivas: $A = \{1,2,3\}$, $B = \{1,3,5,8\}$, $f(1) = 1$, $f(2) = 3$, $f(3) = 8$ es inyectiva.

| Aplicación | ¿Inyectiva? | Motivo |
| --- | --- | --- |
| $M$ (madre biológica) | **No** | Dos hermanos distintos tienen la misma madre |
| $C$ (capital de un país) | **Sí** | Países distintos tienen capitales distintas |
| $x^2$ | **No** | $f(2) = f(-2) = 4$ (dos flechas llegan al $4$) |
| $x^3$ | **Sí** | Toda horizontal la corta una vez |
| $\log x$ | **Sí** | Toda horizontal la corta una vez |
| $c$ | **No** | Infinitos valores de $x$ apuntan a $c$ |

- Propiedad (finitos): si $f$ es inyectiva, $|A| \leq |B|$.

### Sobreyectiva (visto en clase)
$f$ es **sobreyectiva** (o suprayectiva) si $f(A) = B$, es decir, $\forall b \in B\ \exists a \in A$ con $f(a) = b$. **Todo elemento del conjunto de llegada recibe al menos una flecha.**

- **Para probarla**: dado $b \in B$ cualquiera, despeja $a$ en $f(a) = b$ y **comprueba que ese $a$ está en $A$**.
- **Para refutarla**: encuentra un $b \in B$ sin ningún $a$ que cumpla $f(a) = b$.
- **Test de la recta horizontal**: es sobreyectiva si **toda recta horizontal (dentro del conjunto de llegada) corta la gráfica al menos una vez**.
  - Inyectiva: *como máximo una vez*. Sobreyectiva: *al menos una vez*.
- Apunte del profesor: aunque todos los elementos de $A$ tengan flecha y algún elemento de $B$ reciba dos, si **queda uno sin flecha** no es sobreyectiva.
- Ejemplo de las diapositivas: $A = \{\alpha, \beta, \gamma, \delta\}$, $B = \{-1, 0, 1\}$, $f(\alpha) = -1$, $f(\beta) = 1$, $f(\gamma) = 1$, $f(\delta) = 0$ es sobreyectiva (la imagen $\{-1,0,1\}$ es todo $B$).
- Propiedad (finitos): si $f$ es sobreyectiva, $|A| \geq |B|$.

| Con $f : \mathbb{R} \to \mathbb{R}$ | ¿Sobreyectiva? | Motivo |
| --- | --- | --- |
| $x^2$ | **No** | Rectas $y = -1$ no cortan la gráfica (la imagen es $[0, +\infty[$) |
| $x^3$ | **Sí** | Para $y = 8$ sirve $x = 2$ porque $2^3 = 8$ |
| $\log x$ | **Sí** | Toda horizontal la corta |
| $c$ | **No** | Solo se alcanza el valor $c$ |

> [!warning] La sobreyectividad depende del conjunto de llegada escrito
> - $f(x) = x^2$ con $f : \mathbb{R} \to \mathbb{R}$ **no** es sobreyectiva, pero con $f : \mathbb{R} \to [0, +\infty[$ **sí** lo es (el test solo se hace con horizontales entre $0$ y $+\infty$).
> - $f(x) = 2x$ con $f : \mathbb{Z} \to \mathbb{Z}$ **no** es sobreyectiva (el $1$ no recibe flecha), pero con $f : \mathbb{Z} \to 2\mathbb{Z}$ **sí**.
>
> Una misma expresión puede cambiar de inyectiva a no inyectiva, o de no sobreyectiva a sobreyectiva, según cómo se defina. Para definir una función hacen falta **tres cosas**: la regla, el conjunto de salida y el conjunto de llegada.

> [!warning] El logaritmo y su dominio
> Con $\log x$ el dominio es $]0, +\infty[$ (no existe $\log$ de un número $\leq 0$), así que se escribe $f : ]0, +\infty[ \to \mathbb{R}$.

### Biyectiva (visto en clase)
$f$ es **biyectiva** si es inyectiva **y** sobreyectiva: $\forall b \in B\ \exists!\, a \in A$ con $f(a) = b$. Es una correspondencia 1 a 1.

- Ejemplo de las diapositivas: $A = \{\alpha, \beta, \gamma\}$, $B = \{-1, 0, 1\}$, $f(\alpha) = 0$, $f(\beta) = -1$, $f(\gamma) = 1$.
- **Teorema** (conjuntos finitos y $f : A \to B$ aplicación):
  1. Si $f$ es inyectiva, $|A| \leq |B|$.
  2. Si $f$ es sobreyectiva, $|A| \geq |B|$.
  3. Si $f$ es biyectiva, $|A| = |B|$.

#### Cuándo es $f(x) = x^2$ biyectiva (clase)
La misma fórmula puede ser o no biyectiva según los conjuntos:

| Aplicación | ¿Inyectiva? | ¿Sobreyectiva? | ¿Biyectiva? | Motivo |
| --- | --- | --- | --- | --- |
| (i) $f : \mathbb{R} \to [0, \infty[$ | No | Sí | **No** | $f(-1) = f(1) = 1$ |
| (ii) $f : [0, \infty[ \to \mathbb{R}$ | Sí | No | **No** | El $-1$ no recibe flecha |
| (iii) $f : [0, \infty[ \to [0, \infty[$ | Sí | Sí | **Sí** | Toda horizontal con $y \geq 0$ la corta una vez |

Gráficas y desarrollo en [[Algebra-Ejercicios-Aplicaciones]].

#### Una biyección entre $]0,1[$ y $\mathbb{R}$ (clase)
Sí existe: $f : ]0,1[ \to \mathbb{R}$, $f(x) = \dfrac{2x - 1}{x^2 - x}$. Su gráfica baja de $+\infty$ (cerca de $0$) a $-\infty$ (cerca de $1$) y **toda recta horizontal la corta exactamente una vez**. Demostración y dibujo en [[Algebra-Ejercicios-Aplicaciones]].

> [!warning] El teorema de cardinales es solo para conjuntos finitos
> $]0,1[$ está incluido en $\mathbb{R}$ y aun así hay una biyección entre ambos. Con conjuntos infinitos, "caber dentro" no obliga a tener menos elementos.

> [!tip] Atajo con cardinales (solo conjuntos finitos)
> - Si $|A| > |B|$, **no puede ser inyectiva**.
> - Si $|A| < |B|$, **no puede ser sobreyectiva**.
> - Si $|A| \neq |B|$, **no puede ser biyectiva**.
>
> Si $|A| = |B|$ hay que comprobarlo: en conjuntos finitos, una aplicación entre conjuntos del mismo cardinal es inyectiva si y solo si es sobreyectiva.

> [!question] ¿Son ciertos los recíprocos? (planteado en clase)
> Con $f : A \to B$ y conjuntos finitos:
> 1. "Si $\lvert A \rvert \leq \lvert B \rvert$, entonces $f$ es inyectiva." **Falso.**
> 2. "Si $\lvert A \rvert \geq \lvert B \rvert$, entonces $f$ es sobreyectiva." **Falso.**
> 3. "Si $\lvert A \rvert = \lvert B \rvert$, entonces $f$ es biyectiva." **Falso.**
>
> Basta una aplicación constante como contraejemplo. Los cardinales dan **condiciones necesarias** (sirven para descartar), no suficientes. Contraejemplos en [[Algebra-Ejercicios-Aplicaciones]].

> [!example] Ejemplos de método (no son de la hoja de ejercicios)
> **$h : \mathbb{Z} \to \mathbb{Z}$, $h(n) = 2n$.**
> - Inyectiva: si $2n = 2m$, entonces $n = m$.
> - No sobreyectiva: no existe $n \in \mathbb{Z}$ con $2n = 1$.
>
> **$k : \mathbb{Z} \to \mathbb{Z}$, $k(n) = n + 5$.**
> - Inyectiva: si $n + 5 = m + 5$, entonces $n = m$.
> - Sobreyectiva: dado $y \in \mathbb{Z}$, tomando $n = y - 5 \in \mathbb{Z}$ se tiene $k(n) = y$.
> - Es biyectiva.
>
> **Restringiendo $f(x) = x^2$:** $f : [0, +\infty[ \to [0, +\infty[$ es inyectiva (se descartan los negativos) y sobreyectiva (se descartan los valores negativos de llegada), luego es biyectiva.

## 1.3.2 Composición de aplicaciones (visto en clase)
Si $f : A \to B$ y $g : B \to C$, la composición $g \circ f : A \to C$ es
$$(g \circ f)(a) = g(f(a)).$$

- Se **lee de derecha a izquierda**: primero actúa $f$, luego $g$.
- Para que tenga sentido, la imagen de $f$ debe estar dentro del dominio de $g$.
- Ejemplo de las diapositivas: $A = \{\alpha, \beta, \gamma, \delta\}$, $B = \{-1, 0, 1, 2\}$, $C = \{\rho, \sigma, \tau\}$, con $f(\alpha) = -1$, $f(\beta) = 0$, $f(\gamma) = 0$, $f(\delta) = 1$ y $g(-1) = \sigma$, $g(0) = \rho$, $g(1) = \sigma$, $g(2) = \tau$. Entonces $(g \circ f)(\alpha) = \sigma$, $(g \circ f)(\beta) = \rho$, $(g \circ f)(\gamma) = \rho$ y $(g \circ f)(\delta) = \sigma$.
- Ejemplo del diagrama (clase): $(g \circ f)(\alpha) = g(f(\alpha)) = g(-1) = \sigma$, $(g \circ f)(\beta) = g(0) = \rho$, $(g \circ f)(\gamma) = g(0) = \rho$ y $(g \circ f)(\delta) = g(1) = \sigma$. Se sigue cada elemento de $A$ por la flecha de $f$ y luego por la de $g$; la flecha directa de $A$ a $C$ es $g \circ f$.
- **Ejemplo 1 (clase): $f(x) = x^2$ y $g(x) = \sqrt{x}$.**
  - $(g \circ f)(2) = g(2^2) = g(4) = \sqrt{4} = 2$.
  - $(g \circ f)(-3) = g((-3)^2) = g(9) = \sqrt{9} = 3$.
  - En general $(g \circ f)(x) = g(x^2) = \sqrt{x^2} = \lvert x \rvert$: **no devuelve $x$** cuando $x < 0$.
  - Relación con la inversa: $g \circ f = \mathrm{Id}$ solo si $x \geq 0$, que es justo donde $f$ es biyectiva (caso (iii) de $x^2$). Ahí $g = \sqrt{x}$ es la inversa de $f$.
- **Propiedades**:
  1. $f$ y $g$ inyectivas $\Rightarrow$ $g \circ f$ inyectiva.
  2. $f$ y $g$ sobreyectivas $\Rightarrow$ $g \circ f$ sobreyectiva.
  3. $f$ y $g$ biyectivas $\Rightarrow$ $g \circ f$ biyectiva.
- **No es conmutativa** en general: $g \circ f \neq f \circ g$.

> [!example] Ejemplo de método (distinto al de la hoja)
> $f, g : \mathbb{R} \to \mathbb{R}$ con $f(x) = 2x$ y $g(x) = x + 3$.
> - $(g \circ f)(x) = g(2x) = 2x + 3$.
> - $(f \circ g)(x) = f(x + 3) = 2x + 6$.
> - Son distintas: por ejemplo en $x = 0$ valen $3$ y $6$.

> [!tip] Composición con conjuntos finitos
> Calcula la imagen **de cada elemento del dominio** por separado: $(g \circ f)(a) = g(f(a))$ para cada $a$.

## 1.3.3 Aplicación inversa (visto en clase)
- **Identidad**: $\mathrm{Id}_A : A \to A$, $\mathrm{Id}_A(a) = a$ para todo $a \in A$.
- **Teorema.** $f : A \to B$ es biyectiva si y solo si existe una **única** $g : B \to A$ con $g \circ f = \mathrm{Id}_A$ y $f \circ g = \mathrm{Id}_B$. Esa $g$ es la **inversa**, $f^{-1}$.
- **Solo existe si $f$ es biyectiva.** Si no lo es, no hay forma de invertir las flechas: una no inyectiva dejaría un elemento de llegada con dos orígenes, y una no sobreyectiva, un elemento sin origen.
- **El dominio de una pasa a ser el conjunto de llegada de la otra:** $f : A \to B$ y $f^{-1} : B \to A$.
- Ejemplo de las diapositivas: $f(\alpha) = \tau$, $f(\beta) = \sigma$, $f(\gamma) = \rho$ tiene inversa con $f^{-1}(\rho) = \gamma$, $f^{-1}(\sigma) = \beta$ y $f^{-1}(\tau) = \alpha$.

> [!example] Ejemplo 2 (clase): permutaciones de 4 bits
> Una **permutación** es una aplicación biyectiva de un conjunto en sí mismo. Aquí actúa sobre las **posiciones** $\{1,2,3,4\}$ de una cadena de 4 bits: el bit de la posición $i$ pasa a la posición $\pi(i)$.
>
> $$\pi = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 2 & 4 & 1 & 3 \end{pmatrix}, \quad \text{es decir } \pi(1) = 2,\ \pi(2) = 4,\ \pi(3) = 1,\ \pi(4) = 3.$$
>
> - **Aplicar $\pi$ a $1010$:** el bit $1$ de la posición 1 va a la 2, el $0$ de la 2 va a la 4, el $1$ de la 3 va a la 1 y el $0$ de la 4 va a la 3. Resultado: $1100$.
> - **Inversa:** se invierten las flechas. Como $\pi(3) = 1$, $\pi(1) = 2$, $\pi(4) = 3$ y $\pi(2) = 4$:
>
> $$\pi^{-1} = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 3 & 1 & 4 & 2 \end{pmatrix}.$$
>
> - **Aplicar $\pi^{-1}$ a $1100$:** da $1010$, el valor original. Se cumple $\pi^{-1}(\pi(x)) = x$.
>
> Las permutaciones de bits se usan en los cifrados de bloque, donde descifrar es aplicar la permutación inversa.

> [!tip] Cómo calcular la inversa
> - **Conjuntos finitos**: invierte las flechas. Si $f(a) = b$, entonces $f^{-1}(b) = a$.
> - **Con fórmula**: escribe $y = f(x)$, despeja $x$ en función de $y$ y cambia los papeles. **El dominio de $f^{-1}$ es el conjunto de llegada de $f$.**
> - Ejemplo: $k(n) = n + 5$ da $k^{-1}(y) = y - 5$.

## 1.3.4 Numerabilidad (adelantado)
Una biyección entre conjuntos finitos obliga a igualdad de cardinal. Para infinitos se usa $\mathbb{N}$ como referencia.

- **Definición.** Un conjunto **infinito** $A$ es **numerable** si existe $f : \mathbb{N} \to A$ biyectiva (se pueden "listar" todos sus elementos, sin repetir ni dejar ninguno).
- **Numerables**: $\mathbb{N}$, los pares $2\mathbb{N}$, $\mathbb{Z}$ y $\mathbb{Q}$.
- **No numerable**: $\mathbb{R}$ (argumento de la diagonal de Cantor, 1891).

> [!tip] Cómo demostrar que un conjunto $A$ es numerable
> 1. **Propón** una fórmula $f : \mathbb{N} \to A$ que recorra $A$ en orden. Comprueba con $n = 1, 2, 3, \ldots$ que sale la lista de $A$.
> 2. **Inyectiva**: $f(n) = f(m) \Rightarrow n = m$.
> 3. **Sobreyectiva**: dado $a \in A$, encuentra $n \in \mathbb{N}$ con $f(n) = a$ (y comprueba que $n \geq 1$).
> 4. Concluye: $f$ es biyectiva, luego $A$ es numerable.

> [!example] Ejemplos
> - **Pares** $2\mathbb{N}$ (libro): $f(n) = 2n$. Inyectiva: $2n = 2n' \Rightarrow n = n'$. Sobreyectiva: si $m$ es par, $m = 2n$ para algún $n \in \mathbb{N}$.
> - **$\mathbb{Z}$** (libro): $f(n) = \dfrac{n}{2}$ si $n$ es par y $f(n) = -\dfrac{n-1}{2}$ si $n$ es impar, que para $n = 1, 2, 3, 4, 5, \ldots$ da $0, 1, -1, 2, -2, \ldots$ (alterna no positivos y positivos).
> - **Otro ejemplo** (no es de la hoja): $\{3, 5, 7, 9, \ldots\}$ con $f(n) = 2n + 1$. Da $3, 5, 7, \ldots$ para $n = 1, 2, 3, \ldots$

## Cómo dibujar con el plugin Graphs
El plugin **Graphs** (dylanhojnoski, v1.9.3) dibuja con un bloque de código de lenguaje `graph` y YAML. Plantilla mínima:

````
```graph
bounds: [xMin, yMax, xMax, yMin]
elements:
  - type: functiongraph
    def: ["f:expresión"]
```
````

> [!tip] Escribe los elementos en formato de lista (un `- type:` por elemento)
> Es el formato que acepta cualquier lector de YAML. El formato compacto con llaves `{type: ..., def: [...]}` y sangrado con **tabuladores** puede dar error de lectura. Si copias un bloque, usa **espacios** (2 por nivel), nunca tabuladores.

- **`bounds`** va en el orden `[xMin, yMax, xMax, yMin]`, es decir, esquina superior izquierda e inferior derecha. Se exige `xMin < xMax` e `yMin < yMax`.
- **Funciones**: se escriben como texto con prefijo `f:` y **sin espacio** después, entre comillas. El exponente es `**` (por ejemplo `"f:x**2"`), y valen las funciones de JavaScript sin escribir `Math.` (por ejemplo `sin(x)`, `sqrt(x)`, `log(x)` para el neperiano, `exp(x)`, `abs(x)`).
- **Dominio restringido**: añade los extremos, como `def: ["f:x**2", 0, 1]` para $0 \leq x \leq 1$.
- **Elementos útiles**: `point` (`def: [x, y]`), `line` (`def: [[x1,y1],[x2,y2]]`, por dos puntos) y `polygon`. El plugin acepta cualquier elemento de JSXGraph.
- **Componer elementos**: un elemento puede usar otros ya definidos citando su posición desde 0 con `e0`, `e1`… (por ejemplo, un `polygon` con `def: [e0, e1, e2, e3]` a partir de cuatro puntos).
- **Atributos** opcionales con `att`: `name`, `fillColor`, `fillOpacity`, `strokeColor`.

## Enlaces
- [[Algebra-clase02]]
- [[Algebra-Tema-1.2-Relaciones]]
- [[Algebra-Tema-2-Combinatoria]]
- [[Algebra-Ejercicios-Aplicaciones]]
- [[Algebra-Ejercicios-UC1]]
