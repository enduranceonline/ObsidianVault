---
asignatura: Álgebra
tipo: ejercicios
tema: 2
apartado: "2.2"
sesiones: [3]
---

# Ejercicios — Combinatoria

Ejercicios de [[Algebra-clase03]]. Teoría en [[Algebra-Tema-2-Combinatoria]].

Estrategia general: antes de calcular, responde a las tres preguntas del árbol de decisión.
1. ¿**Importa el orden**?
2. ¿**Intervienen todos** los elementos (solo se reordenan) o se eligen $k$ de $n$?
3. ¿Se **repiten**?

Con $n$ = elementos entre los que elegir (o posiciones, en permutaciones) y $k$ = número de selecciones. Glosario de símbolos en [[Algebra-Tema-2-Combinatoria]].

---

# Ejercicios de clase

## Ejercicio 1 — Tokens
Un sistema genera tokens de longitud 5, cada uno tomado de un alfabeto de 32 símbolos que pueden repetirse. ¿Cuántos tokens se pueden generar?

**Resolución.**
- **Orden:** importa (el token $abcde$ no es el $edcba$).
- **Elementos:** se eligen $k = 5$ de $n = 32$.
- **Repetición:** sí, los símbolos pueden repetirse.

Es una **variación con repetición**: $VR_{32,5} = 32^5$.

Se razona por posiciones: hay 32 opciones para cada una de las 5 posiciones, independientes entre sí, luego $32 \cdot 32 \cdot 32 \cdot 32 \cdot 32$.
$$32^5 = (2^5)^5 = 2^{25} = 33\,554\,432.$$

## Ejercicio 2 — Equipo con roles
Elegimos 3 estudiantes diferentes de una clase de 10 para formar un equipo con roles: responsable de red, responsable de servidor y responsable de firewall. ¿Cuántos equipos se pueden crear?

**Resolución.**
- **Orden:** importa, porque los roles son distintos (que Ana sea de red y Luis de servidor no es lo mismo que al revés).
- **Elementos:** se eligen $k = 3$ de $n = 10$.
- **Repetición:** no, una persona no puede ocupar dos roles.

Es una **variación sin repetición**:
$$V_{10,3} = 10 \cdot 9 \cdot 8 = \frac{10!}{7!} = 720.$$

Se razona por roles: 10 candidatos para el de red, 9 para el de servidor (ya se usó uno) y 8 para el de firewall.

## Permutaciones sin repetición
¿De cuántas formas se pueden ordenar los elementos de $A = \{a, b, c, d\}$?

**Resolución.** Importa el orden, intervienen todos y no se repiten: $P_4 = 4! = 4 \cdot 3 \cdot 2 \cdot 1 = 24$. (Por ejemplo, $abcd$, $bdca$ y $dabc$ son tres de ellas.)

## Ejercicio 3 — Clave numérica
Una clave numérica está formada por los dígitos $0, 1, 2, 3, 4$. ¿Cuántas claves pueden existir si cada dígito se usa **una vez**?

**Resolución.**
- **Orden:** importa (la clave $01234$ no es la $43210$).
- **Elementos:** intervienen todos los dígitos (solo se reordenan).
- **Repetición:** no, cada dígito se usa una vez.

Es una **permutación sin repetición** de 5 elementos:
$$P_5 = 5! = 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = 120.$$

## Ejercicio 4 — Clave de 7 dígitos
Una clave de 7 dígitos debe contener: (i) dos "!", (ii) dos "#", (iii) dos "@" y (iv) la letra "b".
1. ¿Cuántas combinaciones hay en el espacio de búsqueda de un ataque de fuerza bruta?
2. ¿Y si la letra puede ser cualquiera de las 27 del abecedario?

**Resolución.**
1. Se ordenan 7 símbolos con elementos repetidos: $!$ dos veces, $\#$ dos veces, $@$ dos veces y $b$ una vez. Es una **permutación con repetición** con $n = 7$ posiciones, $r = 4$ tipos y $n_1 = n_2 = n_3 = 2$, $n_4 = 1$:
$$P_7^{2,2,2,1} = \frac{7!}{2!\,2!\,2!\,1!} = \frac{5040}{8} = 630.$$
2. Primero se elige la letra (27 opciones) y después se ordenan los 7 símbolos (630 formas). Por el principio de la multiplicación:
$$27 \cdot 630 = 17\,010.$$

## Ejercicio 5 — Vulnerabilidades a priorizar
En un programa hay 12 vulnerabilidades y quieres escoger 5 para priorizar, sin importar el orden de elección. ¿De cuántas maneras puedes hacerlo?

**Resolución.**
- **Orden:** no importa (solo cuál se prioriza, no en qué orden se eligió).
- **Elementos:** se eligen $k = 5$ de $n = 12$.
- **Repetición:** no, una elección no tiene sentido si repite una vulnerabilidad.

Es una **combinación sin repetición**:
$$C_{12,5} = \binom{12}{5} = \frac{12!}{5!\,(12-5)!} = \frac{12 \cdot 11 \cdot 10 \cdot 9 \cdot 8}{5 \cdot 4 \cdot 3 \cdot 2 \cdot 1} = \frac{95\,040}{120} = 792.$$

## Ejercicio 6 — Pack de herramientas
De un total de 8 herramientas de hacking se quiere formar un pack de 6 donde se permiten repeticiones (versiones o configuraciones duplicadas). ¿Cuántos packs se pueden formar?

**Resolución.**
- **Orden:** no importa (un pack es un conjunto de herramientas).
- **Elementos:** se eligen $k = 6$ de $n = 8$.
- **Repetición:** sí (versiones distintas de la misma herramienta).

Es una **combinación con repetición**:
$$CR_{8,6} = \binom{8 + 6 - 1}{6} = \binom{13}{6} = \frac{13!}{6!\,7!} = 1716.$$

---

## Permutaciones y combinaciones: de $V$ a $C$
**Relación (planteada por el profesor).** Una combinación sin repetición es una variación sin repetición en la que **no importa el orden**. Cada grupo de $k$ elementos aparece en las variaciones $k!$ veces (una por cada ordenación del grupo), así que:
$$C_{n,k} = \frac{V_{n,k}}{k!}.$$

Con $n = 4$, $k = 2$: $V_{4,2} = 12$ y $C_{4,2} = \dfrac{12}{2!} = 6$.

Para $\{a,b,c,d\}$, las variaciones de 2 son $ab, ba, ac, ca, ad, da, bc, cb, bd, db, cd, dc$ (12), y las combinaciones $\{a,b\}, \{a,c\}, \{a,d\}, \{b,c\}, \{b,d\}, \{c,d\}$ (6): cada combinación sale de $2! = 2$ variaciones.

---

# Ejercicios de ampliación

## Ampliación 1 — PIN
Un PIN tiene 4 dígitos, tomados de $\{0, 1, \ldots, 9\}$.
1. ¿Cuántos PIN hay si los dígitos pueden repetirse?
2. ¿Y si no puede repetirse ninguno?

> [!solution]- Solución
> 1. Importa el orden y pueden repetirse: variación con repetición, $VR_{10,4} = 10^4 = 10\,000$.
> 2. Importa el orden y no se repite: variación sin repetición, $V_{10,4} = 10 \cdot 9 \cdot 8 \cdot 7 = \dfrac{10!}{6!} = 5\,040$.

## Ampliación 2 — Podio
En una carrera participan 8 corredores. ¿De cuántas formas pueden repartirse las medallas de oro, plata y bronce?

> [!solution]- Solución
> Importa el orden (oro, plata y bronce son distintos) y un corredor no puede ganar dos medallas: variación sin repetición.
> $$V_{8,3} = 8 \cdot 7 \cdot 6 = \frac{8!}{5!} = 336.$$

## Ampliación 3 — Ordenar libros
1. ¿De cuántas formas se pueden colocar 6 libros distintos en una estantería?
2. ¿Y si dos libros concretos deben quedar siempre juntos?

> [!solution]- Solución
> 1. Permutación sin repetición: $P_6 = 6! = 720$.
> 2. Se trata el par de libros que van juntos como **un solo bloque**. Entonces hay 5 objetos (el bloque y los otros 4 libros): $5! = 120$ ordenaciones. Dentro del bloque, los dos libros se pueden poner en 2 órdenes. Por el principio de la multiplicación: $5! \cdot 2 = 240$.

## Ampliación 4 — Tiempo de un ataque de fuerza bruta
Un atacante prueba $10^6$ tokens por segundo.
1. ¿Cuánto tarda en probar todos los tokens del Ejercicio 1 ($32^5$)?
2. ¿Y si los tokens fueran de longitud 8 con el mismo alfabeto?

> [!solution]- Solución
> 1. $32^5 = 33\,554\,432$ tokens. $\dfrac{33\,554\,432}{10^6} \approx 33{,}6$ segundos.
> 2. $32^8 = 2^{40} = 1\,099\,511\,627\,776 \approx 1{,}1 \cdot 10^{12}$ tokens. $\dfrac{1{,}1 \cdot 10^{12}}{10^6} \approx 1{,}1 \cdot 10^6$ segundos, es decir, unos $12{,}7$ días.
>
> Añadir solo 3 símbolos de longitud multiplica el esfuerzo por $32^3 = 32\,768$.

## Ampliación 5 — Contar aplicaciones
Sean $A$ un conjunto de $k$ elementos y $B$ un conjunto de $n$ elementos.
1. ¿Cuántas aplicaciones $f : A \to B$ hay?
2. ¿Cuántas son inyectivas?
3. Comprueba los resultados con $A = \{1,2\}$ y $B = \{a,b,c\}$.

> [!solution]- Solución
> 1. Para cada uno de los $k$ elementos de $A$ se elige su imagen entre los $n$ de $B$, pudiendo repetir: variación con repetición, $n^k$.
> 2. Si es inyectiva, no puede repetir imágenes y el orden de los elementos de $A$ importa: variación sin repetición, $V_{n,k} = \dfrac{n!}{(n-k)!}$. (Si $k > n$ no hay ninguna, como dice el teorema de cardinales.)
> 3. Con $k = 2$, $n = 3$: hay $3^2 = 9$ aplicaciones y $V_{3,2} = 3 \cdot 2 = 6$ inyectivas. Coincide con la [[Algebra-Ejercicios-Aplicaciones]] (Ampliación 6).
>
> Las permutaciones de $n$ posiciones son las aplicaciones inyectivas de $\{1,\ldots,n\}$ en sí mismo (biyecciones): $V_{n,n} = n! = P_n$.

## Ampliación 6 — Equipos sin roles
Elegimos 3 estudiantes de una clase de 10 para formar un equipo **sin roles** (solo importa quién está). ¿Cuántos equipos hay? Compara con el Ejercicio 2.

> [!solution]- Solución
> No importa el orden y no se repite: combinación sin repetición.
> $$C_{10,3} = \binom{10}{3} = \frac{10!}{3!\,7!} = \frac{10 \cdot 9 \cdot 8}{3 \cdot 2 \cdot 1} = 120.$$
> Con roles eran $V_{10,3} = 720$. La relación es $V_{10,3} = C_{10,3} \cdot 3!$ ($120 \cdot 6 = 720$): cada equipo de 3 personas se puede repartir en $3! = 6$ formas entre los tres roles.

## Ampliación 7 — Anagramas
¿Cuántas ordenaciones distintas tiene la palabra $CASA$?

> [!solution]- Solución
> Hay 4 letras con la $A$ repetida dos veces: permutación con repetición, $n = 4$, $n_A = 2$, $n_C = 1$, $n_S = 1$.
> $$P_4^{2,1,1} = \frac{4!}{2!\,1!\,1!} = \frac{24}{2} = 12.$$

## Ampliación 8 — Grupos de letras
¿Cuántos grupos de 3 letras se pueden formar con $\{a, b, c, d\}$ si el orden no importa y las letras pueden repetirse?

> [!solution]- Solución
> Combinación con repetición, $n = 4$, $k = 3$:
> $$CR_{4,3} = \binom{4 + 3 - 1}{3} = \binom{6}{3} = 20.$$
> Coincide con el ejemplo de las diapositivas. Sin repetir serían $C_{4,3} = 4$.

## Ampliación 9 — Packs con y sin repetición
De 8 herramientas se forma un pack de 6. ¿Cuántos packs hay si **no** se permiten repeticiones? Compara con el Ejercicio 6.

> [!solution]- Solución
> Sin repetición y sin orden: $C_{8,6} = \dbinom{8}{6} = \dfrac{8!}{6!\,2!} = 28$. Con repetición eran $CR_{8,6} = 1716$. Permitir repetir multiplica los packs posibles por más de 60.
> Observa que $\dbinom{8}{6} = \dbinom{8}{2}$: elegir 6 para incluir es lo mismo que elegir 2 para dejar fuera.

## Ampliación 10 — Cadenas de bits
¿Cuántas cadenas de 10 bits tienen exactamente 4 unos? Resuélvelo de **dos formas**: con combinaciones y con permutaciones con repetición.

> [!solution]- Solución
> - **Combinaciones:** se eligen las 4 posiciones (de 10) donde van los unos; el orden no importa: $C_{10,4} = \dbinom{10}{4} = \dfrac{10 \cdot 9 \cdot 8 \cdot 7}{4!} = 210$.
> - **Permutaciones con repetición:** se ordenan 10 símbolos de 2 tipos (4 unos y 6 ceros): $P_{10}^{4,6} = \dfrac{10!}{4!\,6!} = 210$.
>
> Dan lo mismo: con solo dos tipos, $P_n^{k,\,n-k} = \dbinom{n}{k}$.

## Ampliación 11 — Anagramas con letras repetidas
¿Cuántas palabras (con o sin sentido) se pueden formar reordenando las letras de $MISSISSIPPI$?

> [!solution]- Solución
> 11 letras: $M$ una vez, $I$ cuatro, $S$ cuatro y $P$ dos. Es una permutación con repetición:
> $$P_{11}^{1,4,4,2} = \frac{11!}{1!\,4!\,4!\,2!} = \frac{39\,916\,800}{1\,152} = 34\,650.$$

## Ampliación 12 — Repartir bolas en cajas
¿De cuántas formas se pueden repartir 5 bolas **idénticas** en 3 cajas distintas? (Equivale a contar las soluciones enteras no negativas de $x_1 + x_2 + x_3 = 5$.)

> [!solution]- Solución
> Es lo mismo que elegir $k = 5$ cajas entre $n = 3$ pudiendo repetir y sin importar el orden: combinación con repetición.
> $$CR_{3,5} = \binom{3 + 5 - 1}{5} = \binom{7}{5} = 21.$$
> Con la idea de "bolas y separadores": se ordenan 5 bolas y $3 - 1 = 2$ separadores, es decir, $\dfrac{7!}{5!\,2!} = 21$.

---

## Enlaces
- [[Algebra-clase03]]
- [[Algebra-Tema-2-Combinatoria]]
- [[Algebra-Ejercicios-Aplicaciones]]
- [[Algebra-Ejercicios-UC1]]
