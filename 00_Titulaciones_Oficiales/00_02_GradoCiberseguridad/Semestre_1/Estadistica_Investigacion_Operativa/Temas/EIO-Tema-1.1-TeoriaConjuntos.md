---
bloque: "Bloque 1 · Conjuntos y combinatoria"
orden: "1.1"
asignatura: Estadística e investigación operativa
tipo: tema
tema: Teoría de conjuntos
fuentes: "[[03GCIB-sesión_1.pdf]] (diap. 17-25); [[03GCIB_Sesión_2-21-10-2026_OpenBoard.pdf]] (pp. 2-21)"
clases: "[[EIO-clase01]], [[EIO-clase02]]"
referencias: "[[Algebra-Tema-1.1-Conjuntos]]"
estado: sesiones 1 y 2 cubiertas; falta cardinal de la unión e intersección
---

# Teoría de conjuntos

> [!note] Convención de esta nota
> Todo lo que viene de la presentación lleva la referencia (diap. N). Lo marcado como *(añadido)* es ampliación mía que no está en el material del curso.

## 1. Intuición

Un conjunto es una **bolsa sin orden ni duplicados** donde solo importa una cosa: si un objeto está dentro o no. Con eso basta para hablar de "el conjunto de equipos infectados", "los puertos abiertos" o "las claves posibles" *(añadido)*.

Dos preguntas guían todo el tema:
1. ¿Cómo **describo** un conjunto? → extensión o comprensión.
2. ¿Cómo **mido** su tamaño? → cardinal.

## 2. Formalización

> [!definition] Conjunto según Cantor (diap. 17)
> Colección de objetos **definidos y bien diferenciados** (distintos, distinguibles), **concebidos como un todo**. Los objetos se llaman **elementos** y decimos que el conjunto los contiene.

> [!definition] Conjunto y pertenencia (diap. 19)
> Un conjunto es una colección de objetos físicos o abstractos; cada objeto es un **elemento**. Si $A$ es un conjunto:
> - $a\in A$: "$a$ es un elemento de $A$" o "$a$ pertenece a $A$".
> - $a\notin A$: $a$ no pertenece a $A$.
>
> Un conjunto se escribe entre llaves, con los elementos separados por comas.

> [!tip] Concepto primitivo *(añadido)*
> "Conjunto" y "pertenencia" no se definen a partir de otros conceptos, se aceptan como punto de partida. La definición de Cantor es una descripción intuitiva, no una definición formal.

### 2.1 Por extensión y por comprensión (diap. 19-23)

| | Por **extensión** | Por **comprensión** |
|---|---|---|
| Idea | Listar los elementos | Dar la propiedad que los define |
| Forma | $V=\{a,e,i,o,u\}$ | $A=\{x\mid \varphi(x)\}$ |
| Útil cuando | El conjunto es pequeño | El conjunto es grande o infinito |

> [!definition] Comprensión
> $A=\{x\mid\varphi(x)\}$, donde $\mid$ se lee "tal que" y $\varphi(x)$ es la **propiedad** que cumplen los elementos de $A$ **y solo ellos**.
> Es decir: $x\in A \iff \varphi(x)$ es verdadera.

> [!example] Ejemplos de clase (diap. 19-22)
> - $P=\{x\mid x \text{ es un planeta del sistema solar}\}$. Aquí $\varphi(x)$ = "$x$ es un planeta del sistema solar".
> - $V=\{x\mid x \text{ es vocal de nuestro alfabeto}\}=\{a,e,i,o,u\}$.
> - Impares: $I=\{k\in\mathbb{N}\mid k=2n-1,\ n\in\mathbb{N}\}=\{1,3,5,7,\dots\}$.
>
> Comprobar una pertenencia (diap. 22): ¿$4\in I$?
> $4=2n-1\iff 5=2n\iff n=\tfrac52\notin\mathbb{N}$, luego $4\notin I$.

> [!tip] Cómo pasar de comprensión a extensión *(añadido)*
> Sustituye $n=1,2,3,\dots$ en la regla. En $I$: $n=1\to1,\ n=2\to3,\ n=3\to5\dots$ Con $\mathbb{N}=\{1,2,3,\dots\}$ el primer impar es 1.

### 2.2 Cardinal (diap. 24)

> [!definition] Cardinal
> El **cardinal** de un conjunto $A$ es su número de elementos, y se denota $|A|$.
> $\mathbb{N}_0:=\{0,1,2,\dots\}$ es el conjunto de los cardinales finitos, y $\mathbb{N}:=\{1,2,3,\dots\}$.
> Si $A$ tiene infinitos elementos, se escribe $|A|\notin\mathbb{N}_0$.

> [!warning] Notación del curso
> Aquí $\mathbb{N}$ **no incluye el 0**; $\mathbb{N}_0$ sí. En otras asignaturas (Álgebra, Lógica y matemática discreta) puede variar. Sigue siempre la de esta asignatura.

> [!example] Ejemplos (diap. 24)
> - $A$ = planetas del sistema solar: $|A|=9$ (la lista de la diapositiva incluye Plutón).
> - $B$ = naturales impares: $|B|\notin\mathbb{N}_0$.
> - *(añadido)* $|\{a,b,c,d\}|=4$.

### 2.3 Sin repeticiones y conjunto vacío (diap. 25)

> [!warning] Sin repetidos
> Los elementos de un conjunto son todos distintos por definición. $\{a,b,c,c,d,a\}$ está mal escrito; lo correcto es $\{a,b,c,d\}$.

> [!definition] Conjunto vacío
> Conjunto sin elementos, denotado $\varnothing$. Ej.: $A$ = satélites de Venus, $A=\varnothing$, ya que Venus no tiene satélites.
> *(añadido)* $|\varnothing|=0$.

> [!warning] *(añadido)* $\varnothing\neq\{\varnothing\}$
> $\{\varnothing\}$ tiene un elemento (el conjunto vacío), así que $|\{\varnothing\}|=1$, mientras que $|\varnothing|=0$.

### 2.4 Pertenencia frente a contención

| | Relaciona | Ejemplo |
|---|---|---|
| $\in$ (pertenece) | un **elemento** con un **conjunto** | $2\in\{1,2,3\}$ |
| $\subseteq$ (contenido en) | un **conjunto** con otro **conjunto** | $\{2\}\subseteq\{1,2,3\}$ |

> [!warning] Los elementos de un conjunto pueden ser conjuntos *(añadido, de [[Algebra-Tema-1.1-Conjuntos]])*
> En $A=\{\{a,b\},c\}$: $\{a,b\}\in A$, pero $a\notin A$. Y $\{c\}\subseteq A$, pero $\{c\}\notin A$.

### 2.5 Inclusión, vacío e igualdad (S2: pp. 6-10)

> [!definition] Inclusión (S2, p. 6)
> $A$ está **incluido en** $B$ (o es **subconjunto** de $B$), $A\subseteq B$, si todo elemento de $A$ pertenece también a $B$:
> $$A\subseteq B \iff \forall x\in A,\ x\in B.$$
> En caso contrario, $A\not\subseteq B$.

> [!example] Ejemplos (S2, p. 7)
> - $A=\{a,b,c\}\subseteq B=\{a,b,c,d\}$, pero $B\not\subseteq A$ porque $d\in B$ y $d\notin A$.
> - $A=\{1,3,4\}$ y $B=\{1,2,4\}$: no hay inclusión en ningún sentido ($3\in A$, $3\notin B$; $2\in B$, $2\notin A$).

> [!definition] El vacío está incluido en todo conjunto (S2, p. 7-8)
> $\varnothing\subseteq A$ para todo conjunto $A$.
> **Demostración por contradicción** (pizarra, p. 8): supón que $\varnothing\not\subseteq A$. Entonces existiría $x\in\varnothing$ con $x\notin A$. Pero $\varnothing$ no tiene elementos, así que **no existe** tal $x$. Por tanto $\varnothing\subseteq A$.
> Versión intuitiva: $\varnothing$ no tiene ningún elemento que pueda quedarse fuera de $A$.

> [!definition] Igualdad (S2, p. 9)
> $A=B$ si $A\subseteq B$ y $B\subseteq A$. Se prueba con **dos inclusiones**.
> Ejemplo: $\{a,b,c\}=\{b,c,a\}$ (el orden no importa); $\{a,b,c\}\neq\{a,b,c,d\}$.

> [!tip] Relaciones frente a operaciones (pizarra, pp. 10 y 19)
> - La **igualdad** es reflexiva ($A=A$), simétrica ($A=B\Rightarrow B=A$) y transitiva ($A=B$ y $B=C\Rightarrow A=C$).
> - La inclusión $\subseteq$ **no es simétrica**: $A\subseteq B\not\Rightarrow B\subseteq A$ (si $A$ es subconjunto propio de $B$, es decir $A\subseteq B$ y $A\neq B$).
> - $=$ y $\subseteq$ son **relaciones** entre conjuntos (dan verdadero o falso). $\cup$, $\cap$ y $\setminus$ son **operaciones** (construyen un conjunto nuevo).
> - Dados dos conjuntos **no** tiene por qué cumplirse $A\subseteq B$ ni $B\subseteq A$.

> [!example] Población y muestra
> La muestra es un subconjunto propio de la población (ver [[EIO-Tema-3.1-IntroduccionEstadistica]]).

### 2.6 Operaciones (S2: pp. 11-17)

Con $A,B$ conjuntos:

| Operación | Definición | Ejemplo |
|---|---|---|
| **Intersección** $A\cap B$ | $\{x\mid x\in A\wedge x\in B\}$: los elementos comunes. Si no hay, $A\cap B=\varnothing$ y son **disjuntos** (p. 11) | $\{a,b,c\}\cap\{c,d,e\}=\{c\}$ |
| **Unión** $A\cup B$ | $\{x\mid x\in A\vee x\in B\}$: todos los elementos de ambos, sin repetir (p. 14) | $\{1,3,5\}\cup\{2,4,6\}=\{1,2,3,4,5,6\}$ |
| **Complementario de $A$ sobre $B$** $B\setminus A$ | $\{x\mid x\in B\wedge x\notin A\}$ (p. 16) | $B=\{b,c,e,f,g,j\}$, $A=\{a,b,c,f\}$: $B\setminus A=\{e,g,j\}$ |

> [!warning] Cuidado con el "o" y con el orden
> - El "o" matemático ($\vee$) es **inclusivo**: incluye el caso en que el elemento está en los dos.
> - $B\setminus A\neq A\setminus B$ en general: la diferencia no es conmutativa.
> - Si $A\subseteq B$ entonces $A\cap B=A$, $A\cup B=B$ y $A\setminus B=\varnothing$.

> [!tip] Nombre en Álgebra *(añadido)*
> Lo que aquí se llama "complementario de $A$ sobre $B$" es la **diferencia** $B\setminus A$ de [[Algebra-Tema-1.1-Conjuntos]]. "Complementario" a secas ($A^c=U\setminus A$) se usa cuando hay un conjunto universal $U$.

**Intervalos** (pizarra, p. 13). Para $a,b\in\mathbb{R}$:
- $(a,b)=\{x\in\mathbb{R}\mid a<x<b\}$, $[a,b]=\{x\mid a\le x\le b\}$, $(a,b]=\{x\mid a<x\le b\}$, $[a,b)=\{x\mid a\le x<b\}$.
- **Notación del curso:** se usan los paréntesis $[a,b)$; el profesor reconoce que algunos escriben $[a,b[$ (la que usa Álgebra).
- El infinito va siempre abierto: $[0,\infty)$.

> [!example] Ejemplo con intervalos *(calculado, comprueba con la diap. de la S2)*
> $A=(-1,1]$ y $B=[0,2]$: $A\cap B=[0,1]$; $B\setminus A=(1,2]$; $A\setminus B=(-1,0)$.

### 2.7 Partes de un conjunto (S2: pp. 18-21)

> [!definition] Conjunto de las partes
> $\mathcal{P}(A)=\{B\mid B\subseteq A\}$: el conjunto formado por **todos** los subconjuntos de $A$ (incluidos $\varnothing$ y $A$).
> $\mathcal{P}(\{a,b\})=\{\varnothing,\{a\},\{b\},\{a,b\}\}$.

> [!theorem] Cardinal de las partes
> Si $A$ es finito con $\lvert A\rvert=n$, entonces $\lvert\mathcal{P}(A)\rvert=2^n$.

| $A$ | $\lvert A\rvert$ | $\lvert\mathcal{P}(A)\rvert$ |
|---|---|---|
| $\varnothing$ | 0 | $1=2^0$ |
| $\{a\}$ | 1 | $2=2^1$ |
| $\{a,b\}$ | 2 | $4=2^2$ |
| $\{a,b,c\}$ | 3 | $8=2^3$ |

> [!warning] No mezclar los tres objetos *(añadido)*
> $A$ es un conjunto, $\lvert A\rvert$ es un **número** y $\mathcal{P}(A)$ es un conjunto **de conjuntos**. Por eso $\lvert\mathcal{P}(A)\rvert$ también es un número.

> [!tip] Por qué $2^n$ *(añadido)*
> Cada elemento de $A$ se puede incluir o no en un subconjunto: 2 opciones por elemento, $n$ elementos, $2\cdot2\cdots2=2^n$ subconjuntos.

### 2.8 Convención del curso frente a Álgebra

| Tema | EIO | Álgebra |
|---|---|---|
| Cardinal infinito | $\lvert A\rvert\notin\mathbb{N}_0$ | $\lvert A\rvert=\infty$ |
| Intervalos | $[a,b)$ | $[a,b[$ |
| $B\setminus A$ | "complementario de $A$ sobre $B$" | "diferencia" |

### 2.9 Complemento, De Morgan, átomos y partición

*(Ampliación tras la hoja del 02/11.)*

**Complementario respecto de $\Omega$.** $\bar A=\Omega\setminus A=\{x\in\Omega\mid x\notin A\}$. Sólo tiene sentido fijado un conjunto "universo" $\Omega$. Propiedades: $\bar{\bar A}=A$, $A\cup\bar A=\Omega$, $A\cap\bar A=\emptyset$.

> [!theorem] Leyes de De Morgan
> $$\overline{A\cup B}=\bar A\cap\bar B\qquad\overline{A\cap B}=\bar A\cup\bar B$$
> Intuición: "no está en ninguno" = "no está en $A$ **y** no está en $B$"; "no está en los dos a la vez" = "falta en $A$ **o** falta en $B$".

**Diferencia en términos de complemento:** $A\setminus D=A\cap\bar D$ (están en $A$ y no en $D$).

> [!tip] Método de la tabla de pertenencia
> Escribe $\Omega$ en filas y una columna por conjunto (1 si pertenece, 0 si no). Cualquier combinación (∩, ∪, complemento) se lee fila a fila. Ver [[EIO-Ejercicios-ConjuntosCombinatoria]].

**Átomos.** Con $n$ conjuntos hay $2^n$ combinaciones de "pertenece / no pertenece" a cada uno (para $A,B,C$: 8 átomos como $A\cap\bar B\cap C$). Cada elemento de $\Omega$ cae en **exactamente uno**, por eso los átomos son disjuntos y su unión es $\Omega$.

> [!definition] Partición (hoja del profesor, 02/11)
> Sea $A\neq\emptyset$. $\mathcal P=\{A_1,\dots,A_m\}$ de subconjuntos **no vacíos** es partición de $A$ si 1) $A_i\cap A_j=\emptyset$ para $i\neq j$ y 2) $A=\bigcup_i A_i$.

> [!warning] Los átomos pueden ser vacíos. Hay que descartar los vacíos antes de decir que forman una partición. Se usa en probabilidad (partición para total y Bayes: [[EIO-Tema-2.1-Probabilidad#4. Probabilidad total y Bayes]]).

## 3. Aplicación a ciberseguridad *(añadido)*

- Un log con 10 000 peticiones desde 40 IP distintas: el **conjunto** de IP tiene cardinal 40, no 10 000. Al contar elementos de un conjunto se cuentan los distintos.
- Si no hay equipos infectados, el conjunto de equipos infectados es $\varnothing$.
- Un espacio de claves es un conjunto finito y su cardinal da el coste de la fuerza bruta (conexión con Criptografía).

```python
# Comprobación rápida con Python
ips = ["10.0.0.1", "10.0.0.2", "10.0.0.1", "10.0.0.3", "10.0.0.2"]
S = set(ips)                  # elimina repetidos, igual que un conjunto
print(S, len(S))              # |S| = 3

I = {2*n - 1 for n in range(1, 8)}   # comprensión: {1,3,5,...,13}
print(sorted(I), 4 in I)             # 4 no pertenece a I
print(len(set()))                    # conjunto vacío: 0
```

## 4. Conexiones

- **Estadística:** población = conjunto, muestra = subconjunto (ver [[EIO-Tema-3.1-IntroduccionEstadistica]]). Ver el apartado 2.5.
- **Álgebra y Lógica y matemática discreta:** mismas definiciones, distinta notación según la asignatura.
- **Siguiente en esta asignatura:** combinatoria y probabilidades (ver [[EIO-clase02]]).

## 5. Pendiente de ampliar

- [x] Subconjuntos, igualdad de conjuntos y operaciones (sesión 2).
- [ ] Cardinal de la unión e intersección (principio de inclusión-exclusión): cuando se vea; ver [[Algebra-Tema-2-Combinatoria]].
- [ ] Combinatoria y álgebras de Boole (PDF de la sesión 2, pp. 32-42): sesión siguiente.
- [ ] Recordatorio de tipos de números ($\mathbb{N}$, $\mathbb{Z}$, $\mathbb{Q}$, $\mathbb{R}$) fuera de clase.
- [ ] Ejercicios cuando el profesor suba colecciones: [[EIO-Ejercicios-Conjuntos]].

## Glosario

| Símbolo | Se lee | Significado |
|---|---|---|
| $\in$ | pertenece a | $a\in A$: $a$ es elemento de $A$ |
| $\notin$ | no pertenece a | $a\notin A$ |
| $\mid$ | tal que | separa variable y propiedad |
| $\varphi(x)$ | fi de $x$ | propiedad que cumplen los elementos |
| $\{\ \}$ | llaves | delimitan los elementos del conjunto |
| $\varnothing$ | vacío | conjunto sin elementos |
| $\subseteq$ | incluido en | $A\subseteq B$: todo elemento de $A$ está en $B$ |
| $\cap$, $\cup$ | intersección, unión | elementos comunes; elementos de alguno |
| $B\setminus A$ | $B$ menos $A$ | elementos de $B$ que no están en $A$ |
| $\mathcal{P}(A)$ | partes de $A$ | conjunto de todos los subconjuntos de $A$ |
| $\wedge$, $\vee$ | y, o | $\vee$ es inclusivo |
| $\forall$, $\exists$ | para todo, existe | cuantificadores |
| $\lvert A\rvert$ | cardinal de $A$ | número de elementos |
| $\mathbb{N},\ \mathbb{N}_0$ | naturales sin/con 0 | $\{1,2,\dots\}$ y $\{0,1,2,\dots\}$ |
