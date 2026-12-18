---
asignatura: Álgebra
tipo: clase
sesion: 3
fecha:
profesor: Dr. Guillem Cobos
material: "[[Sesión 3 - Combinatoria.pdf]]"
email: gcobos@professor.universidadviu.com
---

# Clase 03 — Recapitulación, equipotencia y combinatoria

## Qué se vio
- **Recapitulación: aplicaciones inyectivas, sobreyectivas y biyectivas** → [[Algebra-Tema-1.3-Aplicaciones]]
  - El profesor destaca la importancia de las **biyectivas**, porque introducen los **conjuntos equipotentes**.
  - Cinco diagramas de flechas: ¿es aplicación? Si lo es, ¿inyectiva, sobreyectiva, biyectiva? Resolución en [[Algebra-Ejercicios-Aplicaciones]].
    1. **No es aplicación**: un elemento del dominio apunta a la vez a dos elementos del conjunto de llegada. Se rompe la regla principal.
    2. **Sí es aplicación.** No inyectiva: $a_1$ y $a_2$ van al mismo elemento. No sobreyectiva: $b_2$ y $b_3$ no reciben flecha. Por tanto, tampoco biyectiva (es la unión de las dos anteriores y ambas fallan).
    3. **Sí es aplicación.** No inyectiva (dos elementos llegan al mismo), pero **sí sobreyectiva** (todo elemento de llegada recibe al menos una flecha). No biyectiva: falla una de las dos.
    4. **Sí es aplicación.** Inyectiva, no sobreyectiva, no biyectiva.
    5. **Sí es aplicación.** Inyectiva, sobreyectiva y biyectiva.
  - Observación personal: falta un caso más de "no aplicación": que un elemento del dominio **no tenga flecha de salida**. Es correcto; el diagrama 1 solo muestra el caso de las dos flechas.
- **Permutaciones**: son aplicaciones **biyectivas del conjunto de posiciones** → [[Algebra-Tema-1.3-Aplicaciones]]
  - Ejemplo: aplicar $\pi$ a los bits del número $N = 110$ y comprobar que $\pi^{-1}(\pi(N)) = N$.
  - **Aplicación inversa**: solo se aplica a biyecciones, porque solo tiene sentido en relaciones 1 a 1. La **permutación inversa** devuelve cada bit a su posición inicial.
  - ¿Cuántas "desorganizaciones" como $\pi$ hay en 3 elementos? Se responde con el factorial: $3! = 6$.
- **Conjuntos equipotentes** → [[Algebra-Tema-1.3-Aplicaciones]] (sección 1.3.4)
  - Dos conjuntos $A$ y $B$ son **equipotentes**, $A \cong B$, cuando existe una aplicación **biyectiva** $f : A \to B$, es decir, una relación 1 a 1 entre sus elementos.
  - Si $A$ y $B$ son finitos y $A \cong B$, entonces $\lvert A \rvert = \lvert B \rvert$.
  - La equipotencia se usa para **generalizar "tener el mismo número de elementos"** a conjuntos infinitos.
  - Ejemplo: ¿existe una biyección $f : \mathbb{Z} \to \{\text{pares}\}$? Sí: $n \mapsto 2n$.
  - Ejemplos con conjuntos finitos e infinitos:
    - (i) $\{1,2,3,4,5\} \cong \{a, e, i, o, u\}$.
    - (ii) $\mathbb{Z} \cong \{\text{impares}\}$, con $f(n) = 2n + 1$.
    - (iii) $]0,1[ \;\cong\; \mathbb{R}$, con $f(x) = \dfrac{2x - 1}{x^2 - x}$ (hay tantos reales en el intervalo abierto $]0,1[$ como en toda la recta).
  - **Ejemplo 1: $\mathbb{N} \cong \mathbb{Q}$.** Se consigue una lista de los racionales con el **método diagonal** (tabla de fracciones recorrida en zigzag). Aunque $\mathbb{N} \subsetneq \mathbb{Q}$, **no hay más racionales que naturales**.
  - **Ejemplo 2: $\mathbb{N} \not\cong\ ]0,1[$.** Se supone que existe una lista de todos los números de $]0,1[$ y se construye uno que no está en ella (**argumento diagonal de Cantor**, por contradicción). Aunque ambos son infinitos, $\lvert \mathbb{N} \rvert < \lvert\, ]0,1[\, \rvert$.
  - **Panorama:** un conjunto $X$ es **numerable** si $X \cong \mathbb{N}$ (sus elementos se pueden listar $x_1, x_2, x_3, \ldots$).
    - Numerables: $\mathbb{N} \cong \mathbb{Z} \cong \mathbb{Q} \cong 2\mathbb{Z}$ (y $\mathbb{N} \times \mathbb{N}$, "el cuadrado").
    - No numerables: $\mathbb{R} \cong\ ]0,1[$ (y $\{0,1\}^{\mathbb{N}}$, las sucesiones binarias).
  - Referencia del profesor: vídeo sobre el argumento diagonal de Cantor (enlace en la diapositiva).
- **Combinatoria** → [[Algebra-Tema-2-Combinatoria]]
  - $n$ es el número total de elementos entre los que elegir y $k$ es el número de selecciones.
  - **Árbol de decisión** con tres preguntas: ¿importa el orden?, ¿intervienen todos los elementos?, ¿se repiten? Da seis casos: variaciones ordinarias, variaciones con repetición, permutaciones ordinarias, permutaciones con repetición, combinaciones ordinarias y combinaciones con repetición.
  - **Variaciones sin repetición** (ordinarias): tomar $k$ elementos de un conjunto de $n$ y contar las elecciones posibles, con el orden importando. $V_{n,k} = \dfrac{n!}{(n-k)!}$.
  - **Variaciones con repetición**: $VR_{n,k} = n^k$.
  - Ejercicio 1: un sistema genera tokens de longitud 5 con un alfabeto de 32 símbolos que pueden repetirse. ¿Cuántos tokens hay? Variaciones con repetición: $32^5$. → [[Algebra-Ejercicios-Combinatoria]]
  - Ejercicio 2: elegimos 3 estudiantes distintos de una clase de 10 para tres roles (responsable de red, de servidor y de firewall). ¿Cuántos equipos? Variación **sin** repetición, porque quien es responsable de red no puede serlo también del firewall: $V_{10,3} = 10 \cdot 9 \cdot 8 = \dfrac{10!}{7!}$.
  - **Permutación sin repetición** de un conjunto $A$ de $n$ elementos distintos: cualquier ordenación, con el orden importando. $P_n = n(n-1)\cdots 3 \cdot 2 \cdot 1 = n!$ (maneras de ordenar $n$ elementos).
  - **Permutación con repetición**: dados $n$ elementos de $r$ tipos diferentes, con $n_i$ el número de elementos de tipo $i$ ($1 \leq i \leq r$), es una reordenación cualquiera de ellos. El total es $P_n^{n_1,\ldots,n_r} = \dfrac{n!}{n_1!\,n_2!\cdots n_r!}$. Ejemplo: reordenaciones de $aab$: $\dfrac{3!}{2!\,1!} = 3$.
  - Ejercicio 3: clave numérica con los dígitos $0,1,2,3,4$, cada uno una vez. Permutación sin repetición: $P_5 = 5! = 120$.
  - Ejercicio 4: clave de 7 símbolos que debe contener dos "!", dos "#", dos "@" y la letra "b". (1) Espacio de fuerza bruta: $P_7^{2,2,2,1} = \dfrac{7!}{2!\,2!\,2!\,1!} = \dfrac{7!}{8} = 630$. (2) Si la letra puede ser cualquiera de las 27 del abecedario: $27 \cdot 630 = 17\,010$.
  - **Combinación sin repetición**: tomar $k$ elementos de un conjunto de $n$, sin elegir un mismo elemento más de una vez y sin que importe el orden. $C_{n,k} = \dbinom{n}{k} = \dfrac{n!}{k!\,(n-k)!}$.
  - **De variaciones a combinaciones** (relación que plantea el profesor): una combinación sin repetición es una variación sin repetición donde no importa el orden. Se divide por las permutaciones de los $k$ elementos: $C_{n,k} = \dfrac{V_{n,k}}{k!}$. Ejemplo: $C_{4,2} = \dfrac{V_{4,2}}{2!} = \dfrac{12}{2} = 6$.
  - **Combinación con repetición**: imagen de $k$ **bolas** entre $4$ **sabores de helado**; se pueden repetir sabores y el orden sigue sin importar. $CR_{n,k} = \dbinom{n+k-1}{k}$.
  - Ejercicio 5: en un programa hay 12 vulnerabilidades y quieres escoger 5 para priorizar, sin importar el orden. No tiene sentido repetir vulnerabilidades: combinación sin repetición, $C_{12,5} = \dfrac{12!}{5!\,7!} = 792$.
  - Ejercicio 6: de 8 herramientas de hacking formar un pack de 6 donde se permiten repeticiones (versiones o configuraciones duplicadas). $n = 8$, $k = 6$: $CR_{8,6} = \dbinom{13}{6} = \dfrac{13!}{6!\,7!} = 1716$.
  - Resoluciones de los ejercicios 1 a 6 → [[Algebra-Ejercicios-Combinatoria]]
- **Dudas y aclaraciones:**
  - **La notación de la permutación con repetición.** Antes $n$ era el número de elementos a escoger; ahora $n$ es el total de elementos que se **ordenan** (las posiciones) y no se escoge nada. $r$ es el número de tipos distintos y $n_i$ es cuántas **copias** hay del tipo $i$ (no "cosas a escoger"). La fórmula divide $n!$ por $n_i!$ porque intercambiar copias iguales no cambia la ordenación. Ver el glosario de símbolos en [[Algebra-Tema-2-Combinatoria]].
  - Equipotencia y diagonal de Cantor → [[Algebra-Tema-1.3-Aplicaciones]].

## Avisos
- Sin avisos nuevos registrados en esta sesión.
- **La próxima sesión empieza Teoría de números.** El PDF de la Sesión 4 ([[Sesion_4.pdf]]) ya está en el proyecto: divisibilidad, números primos, MCD y MCM, y "Código de Turing 1.0".

## Por ampliar (en Temas y Ejercicios)
- Diagonal de los racionales y de Cantor, desarrollada paso a paso → [[Algebra-Tema-1.3-Aplicaciones]].
- Principios de cardinalidad (adición, Dirichlet, inclusión-exclusión, multiplicación), apartado 2.1 del libro: aún no visto → [[Algebra-Tema-2-Combinatoria]].
- Relaciones y relaciones de equivalencia (1.2.1 y 1.2.2) → [[Algebra-Tema-1.2-Relaciones]].
- Números combinatorios y $2^n$ subconjuntos: la suma de todos los $\dbinom{n}{k}$ da $\lvert \mathcal{P}(A) \rvert$, que conecta con la Sesión 1 → [[Algebra-Tema-2-Combinatoria]].

## Enlaces
- [[Algebra-Tema-1.3-Aplicaciones]]
- [[Algebra-Tema-2-Combinatoria]]
- [[Algebra-Ejercicios-Aplicaciones]]
- [[Algebra-Ejercicios-Combinatoria]]
- [[Algebra-Ejercicios-UC1]]
- [[Algebra-clase02]]
- [[Sesión 3 - Combinatoria.pdf]]
