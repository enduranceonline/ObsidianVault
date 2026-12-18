---
asignatura: Álgebra
tipo: tema
tema: 2
apartado: "2"
sesiones: [3]
estado: parcial
material: "[[Algebra_Ciberseguridad.pdf]]"
---

# Tema 2 · Introducción a la combinatoria

> [!info] Estado de la nota
> - **Visto en clase (Sesión 3, [[Algebra-clase03]]):** todo el apartado 2.2 (variaciones, permutaciones y combinaciones, con y sin repetición) y el árbol de decisión.
> - **Adelantado del libro:** los principios de cardinalidad (2.1), que no se han visto todavía.
> - La **próxima sesión** empieza Teoría de números.
>
> Fuentes: Tema 2 de [[Algebra_Ciberseguridad.pdf]] y [[Sesión 3 - Combinatoria.pdf]]. Conecta con [[Algebra-Tema-1.1-Conjuntos]] (partes de un conjunto). Ejercicios en [[Algebra-Ejercicios-Combinatoria]] y [[Algebra-Ejercicios-UC1]].

## 2.1 Principios de cardinalidad

### 2.1.1 Principio de la adición
Si $A$ y $B$ son **disjuntos** ($A \cap B = \emptyset$), entonces $|A \cup B| = |A| + |B|$. Se generaliza a $n$ conjuntos disjuntos dos a dos: $|A_1 \cup \cdots \cup A_n| = |A_1| + \cdots + |A_n|$.

> [!warning] Errata del libro
> El libro escribe la condición como $A \cap B \neq \emptyset$; debe ser $A \cap B = \emptyset$ (disjuntos).

- Ejemplo: 34 aprobados y 15 suspensos (nadie puede estar en ambos) $\Rightarrow$ $34 + 15 = 49$ presentados.

### 2.1.2 Principio de Dirichlet (palomar)
Si se reparten $m$ elementos en $n$ cajas y $m > n$, alguna caja contiene **al menos 2** elementos.

- Ejemplo: en una reunión de 8 personas, al menos dos nacieron el mismo día de la semana (7 días).
- Aplicaciones en informática: es imposible un hash sin colisiones, y un compresor sin pérdida que acorte algunos archivos debe alargar otros.

### 2.1.3 Principio de inclusión-exclusión
$$|A \cup B| = |A| + |B| - |A \cap B|.$$
Para tres conjuntos:
$$|A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|.$$

- Ejemplo: 15 estudian matemáticas, 10 física y 3 ambas $\Rightarrow$ $15 + 10 - 3 = 22$.

### 2.1.4 Principio de la multiplicación
$$|A \times B| = |A| \cdot |B|, \qquad |A_1 \times \cdots \times A_n| = |A_1| \cdots |A_n|.$$

- Ejemplo: 2 tipos de disco (HDD, SSD) y 3 sistemas operativos $\Rightarrow$ $2 \cdot 3 = 6$ configuraciones.

## 2.2 Permutaciones, combinaciones y variaciones

### Glosario de símbolos de combinatoria
Las letras cambian de significado según la fórmula; esta tabla evita confundirlas.

| Símbolo | Se lee | Significa | Se usa en |
| --- | --- | --- | --- |
| $n$ | "n" | Número de elementos **disponibles** de los que elegir (variaciones y combinaciones) | $V$, $VR$, $C$, $CR$ |
| $k$ | "k" | Número de **selecciones**: cuántos elementos se eligen | $V$, $VR$, $C$, $CR$ |
| $n$ (en permutaciones) | "n" | Número **total de elementos a ordenar**, es decir, de posiciones | $P_n$, $P_n^{n_1,\ldots,n_r}$ |
| $r$ | "r" | Número de **tipos distintos** de elementos | permutaciones con repetición |
| $n_i$ | "n sub i" | Cuántos elementos hay del **tipo $i$** (cuántas copias). No es "algo que escoger" | permutaciones con repetición |
| $n!$ | "n factorial" | $n \cdot (n-1) \cdots 2 \cdot 1$. Por convenio, $0! = 1$ | todas |
| $\dbinom{n}{k}$ | "n sobre k" | Número combinatorio, $\dfrac{n!}{k!\,(n-k)!}$ | $C$, $CR$ |
| $\underbrace{n \cdots n}_{k \text{ veces}}$ | | El producto de $n$ por sí mismo $k$ veces | $VR$ |

> [!warning] Cuidado con la $n$
> En **variaciones y combinaciones**, $n$ es lo que hay para elegir y $k$ lo que se elige. En **permutaciones**, no se elige nada (se usan **todos**), y $n$ es el total de elementos, que siempre cumple $n_1 + n_2 + \cdots + n_r = n$.

### Guía para elegir la fórmula
Responde a estas tres preguntas:

1. ¿**Importa el orden**? (¿cambiar el orden da un resultado distinto?)
2. ¿Se **pueden repetir** elementos?
3. ¿Se usan **todos** los elementos del conjunto (solo se reordenan) o se **elige una parte**?

| ¿Orden? | ¿Repetición? | ¿Todos los elementos? | Nombre | Fórmula |
| --- | --- | --- | --- | --- |
| Sí | No | Sí | Permutaciones sin repetición | $P_n = n!$ |
| Sí | Sí (elementos repetidos en el origen) | Sí | Permutaciones con repetición | $P_n^{n_1,\ldots,n_r} = \dfrac{n!}{n_1!\,n_2!\cdots n_r!}$ |
| No | No | No ($k$ de $n$) | Combinaciones sin repetición | $C_{n,k} = \dbinom{n}{k} = \dfrac{n!}{k!\,(n-k)!}$ |
| No | Sí | No ($k$ de $n$) | Combinaciones con repetición | $CR_{n,k} = \dbinom{n+k-1}{k}$ |
| Sí | No | No ($k$ de $n$) | Variaciones sin repetición | $V_{n,k} = \dfrac{n!}{(n-k)!}$ |
| Sí | Sí | No ($k$ de $n$) | Variaciones con repetición | $VR_{n,k} = n^k$ |

### Árbol de decisión (Sesión 3)
Es el esquema de la diapositiva: tres preguntas encadenadas.

```mermaid
flowchart LR
  A{¿Importa el orden?}
  A -- Sí --> B{¿Intervienen todos los elementos?}
  A -- No --> E{¿Intervienen todos los elementos?}
  B -- No --> C{¿Se repiten?}
  B -- Sí --> D{¿Se repiten?}
  C -- No --> V1[Variaciones ordinarias]
  C -- Sí --> V2[Variaciones con repetición]
  D -- No --> P1[Permutaciones ordinarias]
  D -- Sí --> P2[Permutaciones con repetición]
  E -- No --> F{¿Se repiten?}
  F -- No --> C1[Combinaciones ordinarias]
  F -- Sí --> C2[Combinaciones con repetición]
```

> [!tip] Cómo usar el árbol
> 1. **¿Importa el orden?** ¿$abc$ y $cba$ son resultados distintos? Si sí, es variación o permutación; si no, combinación.
> 2. **¿Intervienen todos?** Si se usan los $n$ elementos y solo se reordenan, es permutación; si se eligen $k$ de $n$, es variación (o combinación).
> 3. **¿Se repiten?** Si un mismo elemento puede aparecer más de una vez, es "con repetición".
>
> En permutaciones, "con repetición" significa que **hay elementos repetidos en el conjunto de partida** (como las dos $a$ de $aabbbc$).

### 2.2.1 Permutaciones sin repetición (visto en clase)
Cualquier **ordenación** de un conjunto $A$ de $n$ elementos distintos, **importando el orden**: $P_n = n \cdot (n-1) \cdot (n-2) \cdots 3 \cdot 2 \cdot 1 = n!$.
- Ejemplo: con $A = \{a,b,c,d\}$ hay $4! = 24$ ordenaciones (por ejemplo $abcd$, $bdca$ y $dabc$).
- Se cuentan por decisiones sucesivas: 4 opciones para la primera posición, 3 para la segunda, 2 para la tercera y 1 para la última.
- Con $n$ posiciones, las permutaciones de **posiciones** son las biyecciones de $\{1,\ldots,n\}$ en sí mismo ([[Algebra-Tema-1.3-Aplicaciones]]): para $n = 3$ hay $3! = 6$.

### 2.2.2 Permutaciones con repetición (visto en clase)
Dados $n$ elementos de $r$ tipos diferentes, con $n_i$ el número de elementos de tipo $i$ ($1 \leq i \leq r$), una **permutación con repetición** es una reordenación cualquiera de estos elementos. El total es
$$P_n^{n_1, n_2, \ldots, n_r} = \frac{n!}{n_1!\,n_2!\cdots n_r!}.$$

**Cómo leer la fórmula** (la notación es lo que más confunde):
- $n$ es el **número total de elementos que se ordenan** (las posiciones). Aquí se usan **todos**, así que no hay $k$.
- $r$ es cuántos **tipos distintos** hay.
- $n_i$ es **cuántas copias** hay del tipo $i$. No es "lo que se escoge": las copias de un mismo tipo no se distinguen entre sí.
- Los $n_i$ suman $n$.
- **Qué hace la fórmula:** $n!$ cuenta todas las ordenaciones **como si todos los elementos fueran distintos**. Pero intercambiar entre sí las copias de un mismo tipo no cambia el resultado, así que cada ordenación real se ha contado $n_1!\,n_2!\cdots n_r!$ veces, y se divide.
- Ejemplo de la diapositiva: reordenaciones de $aabbbc$. Hay $r = 3$ tipos ($a$, $b$, $c$) con $n_1 = 2$, $n_2 = 3$, $n_3 = 1$ y $n = 6$: $P_6^{2,3,1} = \dfrac{6!}{2!\,3!\,1!} = 60$.
- Ejemplo del libro: los dígitos de $112223$: $n = 6$, con $n_1 = 2$ (unos), $n_2 = 3$ (doses), $n_3 = 1$ (tres): $\dfrac{6!}{2!\,3!\,1!} = 60$. Es el mismo caso.
- **Por qué se divide** (ejemplo de la diapositiva con $aab$): $n = 3$ posiciones, $r = 2$ elementos distintos, $n_1 = 2$ (las dos $a$) y $n_2 = 1$ (la $b$). Si se distinguen las dos $a$ como $a_1, a_2$ hay $3! = 6$ ordenaciones, pero $a_1 a_2 b$ y $a_2 a_1 b$ dan el mismo resultado $aab$. Cada resultado distinto se ha contado $2! = 2$ veces. Hay $\dfrac{3!}{2!\,1!} = 3$: $aab$, $aba$, $baa$.

> [!warning] Errata del libro
> El libro da $120$ como resultado de este ejemplo, pero $\dfrac{720}{2 \cdot 6 \cdot 1} = 60$. El valor correcto es $60$.

### 2.2.3 Combinaciones sin repetición (visto en clase)
Tomar $k$ elementos de un conjunto de $n$ y contar las elecciones, **sin elegir un elemento más de una vez** y, además, **sin que importe el orden**:
$$C_{n,k} = \binom{n}{k} = \frac{n!}{k!\,(n-k)!}.$$

**De variaciones a combinaciones** (planteamiento del profesor): una combinación sin repetición es una variación sin repetición donde no importa el orden. Cada grupo de $k$ elementos aparece $k!$ veces entre las variaciones (una por ordenación), así que se divide:
$$C_{n,k} = \frac{V_{n,k}}{k!}.$$
Ejemplo: $C_{4,2} = \dfrac{V_{4,2}}{2!} = \dfrac{12}{2} = 6$.
- Ejemplo de la diapositiva: grupos de 3 letras de $\{a,b,c,d\}$: $C_{4,3} = \dfrac{4!}{3!\,(4-3)!} = 4$ (abc, abd, acd, bcd).
- Ejemplo de clase: de 12 vulnerabilidades escoger 5 para priorizar, sin importar el orden: $C_{12,5} = \dfrac{12!}{5!\,7!} = 792$.
- **Es el número de subconjuntos de $k$ elementos de un conjunto de $n$.** Es el que justifica los $6$ subconjuntos de 2 elementos de la [[Algebra-clase01]]: $\dbinom{4}{2} = 6$.

### 2.2.4 Combinaciones con repetición (visto en clase)
Tomar $k$ elementos de un conjunto de $n$ y contar las elecciones, **pudiendo elegir el mismo elemento más de una vez** y **sin que importe el orden**:
$$CR_{n,k} = \binom{n + k - 1}{k} = \frac{(n + k - 1)!}{k!\,(n - 1)!}.$$

**Imagen del profesor:** $k$ **bolas de helado** entre $n$ **sabores**; se puede repetir sabor y el orden de las bolas no importa.

- Ejemplo de la diapositiva: grupos de 3 letras de $\{a,b,c,d\}$ admitiendo repetición: $CR_{4,3} = \dbinom{6}{3} = \dfrac{6!}{3!\,3!} = 20$ (por ejemplo $aaa$, $aab$, $abd$…). Sin repetir serían $C_{4,3} = 4$.
- Ejemplo de clase: de 8 herramientas formar un pack de 6 admitiendo repeticiones (versiones o configuraciones duplicadas): $CR_{8,6} = \dbinom{13}{6} = 1716$.

> [!tip] De dónde sale $n + k - 1$ ("bolas y separadores")
> Elegir $k$ bolas entre $n$ sabores equivale a repartir $k$ bolas en $n$ cajas (una por sabor). Se colocan las $k$ bolas ($\star$) y $n - 1$ separadores ($\mid$) en fila, y cada fila distinta es una elección distinta. Con $n = 4$ sabores y $k = 3$ bolas, $\star\star\mid\star\mid\mid$ significa 2 de sabor 1, 1 de sabor 2 y ninguna de los sabores 3 y 4.
>
> Hay $n + k - 1$ posiciones y hay que elegir cuáles ocupan las $k$ bolas: $\dbinom{n+k-1}{k}$. Es también una **permutación con repetición** de $k$ bolas y $n - 1$ separadores: $\dfrac{(n+k-1)!}{k!\,(n-1)!}$.

### 2.2.5 Variaciones sin repetición (visto en clase)
Tomar $k$ elementos de un conjunto de $n$ y contar las elecciones, **sin elegir un elemento más de una vez** y **importando el orden**: $V_{n,k} = n(n-1)(n-2)\cdots(n-k+1) = \dfrac{n!}{(n-k)!}$.
- Ejemplo: números de 2 cifras distintas con $\{1,2,3,4\}$: $V_{4,2} = \dfrac{4!}{2!} = 12$. Se ve en un árbol: 4 opciones para la primera cifra y, para cada una, 3 para la segunda.
- Ejemplo de clase: elegir 3 estudiantes distintos de 10 para tres roles (red, servidor, firewall): $V_{10,3} = 10 \cdot 9 \cdot 8 = \dfrac{10!}{7!} = 720$. Es **sin repetición** porque quien es responsable de red no puede serlo también del firewall, y **importa el orden** porque los roles son distintos.

### 2.2.6 Variaciones con repetición (visto en clase)
Tomar $k$ elementos de un conjunto de $n$ **pudiendo elegir el mismo más de una vez** e **importando el orden**: $VR_{n,k} = \underbrace{n \cdot n \cdots n}_{k \text{ veces}} = n^k$.
- Ejemplo: números de 2 cifras con $\{1,2,3,4\}$ (pueden repetirse): $VR_{4,2} = 4^2 = 16$.
- Ejemplo de clase: tokens de longitud 5 con un alfabeto de 32 símbolos que pueden repetirse: $VR_{32,5} = 32^5 = 33\,554\,432$.

> [!tip] Variación con o sin repetición
> Pregunta clave: **¿puede volver a salir el mismo elemento?** En el token, el mismo símbolo puede aparecer varias veces ($n^k$). En el equipo con roles, la misma persona no puede ocupar dos roles ($n(n-1)\cdots$).

## Propiedades útiles del número combinatorio
(No están en el libro, pero se usan en los ejercicios de ampliación.)

- $\dbinom{n}{0} = \dbinom{n}{n} = 1$ y $\dbinom{n}{1} = n$.
- Simetría: $\dbinom{n}{k} = \dbinom{n}{n-k}$.
- **Conexión con las partes de un conjunto**: el número de subconjuntos de $k$ elementos de un $A$ con $|A| = n$ es $\dbinom{n}{k}$. Como $|\mathcal{P}(A)| = 2^n$ es la suma de los subconjuntos de todos los tamaños $k = 0, \ldots, n$, se obtiene
$$\sum_{k=0}^{n} \binom{n}{k} = 2^n.$$
- Ejemplo con $n = 4$: $1 + 4 + 6 + 4 + 1 = 16 = 2^4$ (los cardinales de la [[Algebra-Ejercicios-Conjuntos]]).

## Potencias de 2 y archivos (contexto informático)
- Un byte son 8 bits, y cada bit tiene 2 valores. Un byte distingue $2^8 = 256$ valores, y una cadena de $m$ bytes, $256^m$ valores. Es una variación con repetición: $n^k$ con $n = 256$.

## Enlaces
- [[Algebra-clase03]]
- [[Algebra-Ejercicios-Combinatoria]]
- [[Algebra-Tema-1.1-Conjuntos]]
- [[Algebra-Tema-1.3-Aplicaciones]]
- [[Algebra-Ejercicios-UC1]]
