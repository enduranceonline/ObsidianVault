---
asignatura: algebra
tipo: ejercicios
actividad: Actividad 1 (C1)
coleccion: UC1
temas: [T1, T2]
estado: resuelta
enunciados: "[[alg-act1-c1]]"
tags: [algebra, entregas, combinatoria, aplicaciones, numerabilidad]
---

# Actividad 1 (C1): resolución

> [!tip] Cómo está organizada esta nota
> Cada pregunta sigue el mismo orden: **enunciado → qué se pregunta → método de clase → cálculo → revisión de las opciones una a una → respuesta**.
> - Enunciados originales: [[alg-act1-c1]]
> - Teoría: [[Algebra-Tema-1.3-Aplicaciones]], [[Algebra-Tema-2-Combinatoria]], [[Algebra-Tema-1.1-Conjuntos]]
> - Ejercicios parecidos de la colección: [[Algebra-Ejercicios-Combinatoria]], [[Algebra-Ejercicios-Aplicaciones]]
> - Diapositivas: [[Sesión 3 - Combinatoria.pdf]], [[04GCIB - Sesión 2 - Aplicaciones.pdf]]
> - Manual: [[Algebra_Ciberseguridad.pdf#page=19|§1.3.1]], [[Algebra_Ciberseguridad.pdf#page=22|§1.3.4]], [[Algebra_Ciberseguridad.pdf#page=28|§2.2]]

## Resumen de respuestas

| Pregunta | Respuesta | Idea clave |
|---|---|---|
| P1 | **A** · $1680$ | Permutación con repetición $P_8^{3,2,2,1}$ |
| P2 | **B, D** | Variación sin repetición $V_{10,3}=10\cdot9\cdot8$ |
| P3 | **A, B** | Variación con repetición $VR_{27,4}=27^4=531441$ |
| P4 | **B** · $28$ | Combinación sin repetición $C_{8,6}=\binom{8}{6}$ |
| P5 | **A** · $7!$ | Permutación sin repetición $P_7$ |
| P6 | **B** · $\binom{7}{3}$ | Combinación con repetición $CR_{5,3}=\binom{5+3-1}{3}$ |
| P7 | **B, D** | Finito: $B\subsetneq A\Rightarrow |B|<|A|\Rightarrow$ no inyectiva |
| P8 | **C** | Infinito: un conjunto puede ser equipotente a una parte propia |
| P9 | **A, C, D** | $\mathbb{Z}\cong 2\mathbb{Z}$, $\lfloor x\rfloor$ sobreyectiva, $\mathbb{Q}\cong\mathbb{Z}$; $\mathbb{R}$ no numerable |
| P10 | **Falso** | $n\mapsto 2n$ es biyección $\mathbb{Z}\to 2\mathbb{Z}$ |

---

# Bloque 1: Combinatoria (P1–P6)

> [!definition] Método de clase: el árbol de decisión
> Antes de usar ninguna fórmula, el profesor responde **tres preguntas** sobre el problema ([[Sesión 3 - Combinatoria.pdf#page=14|diapositiva del árbol, S3 p. 14]]):
> 1. **¿Importa el orden?** ¿Cambia el resultado si reordeno los elementos elegidos?
> 2. **¿Intervienen todos los elementos?** ¿Uso los $n$ elementos o solo elijo $k$ de ellos?
> 3. **¿Se repiten los elementos?** ¿Puedo elegir el mismo elemento más de una vez?
>
> ```mermaid
> flowchart LR
>   O{¿Importa el orden?} -->|Sí| T1{¿Intervienen todos?}
>   O -->|No| R3{¿Se repiten?}
>   T1 -->|No| R1{¿Se repiten?}
>   T1 -->|Sí| R2{¿Se repiten?}
>   R1 -->|No| V["V<sub>n,k</sub> = n!/(n−k)!"]
>   R1 -->|Sí| VR["VR<sub>n,k</sub> = n<sup>k</sup>"]
>   R2 -->|No| P["P<sub>n</sub> = n!"]
>   R2 -->|Sí| PR["P<sub>n</sub><sup>n₁,…,nᵣ</sup> = n!/(n₁!⋯nᵣ!)"]
>   R3 -->|No| C["C<sub>n,k</sub> = (n sobre k)"]
>   R3 -->|Sí| CR["CR<sub>n,k</sub> = (n+k−1 sobre k)"]
> ```
>
> Después escribe los **datos** ($n$, $k$ y, si hace falta, las repeticiones $n_i$), luego la **fórmula** y por último el **cálculo**. En esta nota cada pregunta sigue ese orden.

> [!warning] Notación del manual
> Se usa $V_{n,k}$, $VR_{n,k}$, $P_n$, $P_n^{n_1,\dots,n_r}$, $C_{n,k}=\binom{n}{k}$ y $CR_{n,k}$, con $n$ = número de elementos disponibles y $k$ = número de elementos que se eligen. **El orden de los índices importa:** $\binom{n}{k}$ lleva arriba el total y abajo lo que se elige. Varias opciones de esta actividad son trampas que dan la vuelta a los índices.

## P1 · Reordenar los dígitos de 34243321

> ¿Cuántos valores diferentes podemos obtener reordenando de todas las formas posibles los dígitos del número 34243321?
> A. $1680$ · B. $840$ · C. $3360$ · D. $34243321$

**Árbol de decisión**
1. ¿Importa el orden? **Sí**: 34243321 y 12233344 son números distintos.
2. ¿Intervienen todos? **Sí**: «reordenando los dígitos» significa usar los 8 dígitos cada vez.
3. ¿Se repiten? **Sí**: hay dígitos repetidos.

⇒ **Permutación con repetición** ([[Algebra-Tema-2-Combinatoria]], [[Algebra_Ciberseguridad.pdf#page=29|manual §2.2.2]], [[Sesión 3 - Combinatoria.pdf#page=22|S3 p. 22]]).

**Datos.** Contamos cuántas veces sale cada dígito en 3‑4‑2‑4‑3‑3‑2‑1:

| Dígito | 1 | 2 | 3 | 4 | Total |
|---|---|---|---|---|---|
| Veces | $n_1=1$ | $n_2=2$ | $n_3=3$ | $n_4=2$ | $n=8$ |

> [!tip] Comprobación rápida
> La suma de las repeticiones debe dar el total de posiciones: $1+2+3+2=8$ ✓. Si no cuadra, falta o sobra algún dígito.

**Fórmula y cálculo**
$$
P_8^{1,2,3,2}=\frac{8!}{1!\cdot 2!\cdot 3!\cdot 2!}=\frac{40320}{1\cdot 2\cdot 6\cdot 2}=\frac{40320}{24}=1680.
$$

**Por qué se divide.** $8!$ cuenta las ordenaciones como si los 8 dígitos fueran distintos. Si intercambio los dos «2» entre sí, el número no cambia, así que cada número real se ha contado $2!$ veces por los «2», $3!$ por los «3» y $2!$ por los «4». Dividiendo se elimina ese recuento de más. Es lo que el profesor dibuja con *aab* en [[Sesión 3 - Combinatoria.pdf#page=23|S3 p. 23]]: $\frac{3!}{2!\,1!}=3$ ordenaciones (*aab, aba, baa*).

**Opciones**
- **A. $1680$** ✅ Es el resultado.
- **B. $840$** ❌ Es la mitad: sale si se divide por un $2!$ de más.
- **C. $3360$** ❌ Es el doble: sale si se olvida dividir por alguno de los $2!$.
- **D. $34243321$** ❌ Es el propio número, no un recuento.

> [!example] Respuesta P1
> **A. $1680$**
> Ejercicio análogo en la colección: UC1 ej. 9 (dígitos de 956004556 → 15120), en [[Algebra-Ejercicios-Combinatoria]].

## P2 · Códigos de 3 dígitos sin repetir

> Un sistema genera códigos de 3 dígitos usando números del 0 al 9, pero no permite repetir ningún dígito. ¿Cuántos códigos diferentes hay? *(respuesta múltiple)*
> A. $10^3$ · B. Es un problema de contar variaciones · C. $3!$ · D. $10\cdot9\cdot8$

**Árbol de decisión**
1. ¿Importa el orden? **Sí**: 123 y 321 son códigos distintos.
2. ¿Intervienen todos? **No**: hay 10 dígitos y solo se usan 3.
3. ¿Se repiten? **No**: lo prohíbe el enunciado.

⇒ **Variación sin repetición** ([[Algebra_Ciberseguridad.pdf#page=30|manual §2.2.5]], [[Sesión 3 - Combinatoria.pdf#page=15|S3 p. 15–16]]).

**Datos.** $n=10$ dígitos disponibles; $k=3$ posiciones.

**Fórmula y cálculo**
$$
V_{10,3}=\frac{10!}{(10-3)!}=\frac{10!}{7!}=10\cdot 9\cdot 8=720.
$$

**Intuición (casillas, como en S3 p. 16).** Primera casilla: 10 opciones. Segunda: 9, porque ya no puedo repetir la primera. Tercera: 8. Por el principio de la multiplicación ([[Algebra_Ciberseguridad.pdf#page=28|manual §2.1.4]]): $10\cdot 9\cdot 8$.

**Opciones**
- **A. $10^3$** ❌ Es $VR_{10,3}$: contaría códigos con repetición, como 112.
- **B. «Es un problema de contar variaciones»** ✅ Importa el orden y no se usan todos los elementos, así que es una variación.
- **C. $3!$** ❌ Es $P_3$: solo cuenta las formas de ordenar 3 dígitos *ya elegidos*.
- **D. $10\cdot 9\cdot 8$** ✅ Es $V_{10,3}=720$.

> [!example] Respuesta P2
> **B y D**
> Ejercicio análogo: UC1 ej. 8 ($V_{10,4}=5040$) y ejercicio 2 de la sesión (responsables de red, servidor y firewall, $V_{10,3}$, [[Sesión 3 - Combinatoria.pdf#page=20|S3 p. 20]]).

## P3 · Palabras de 4 letras con 27 letras

> ¿Cuántas palabras de 4 letras podemos formar con las 27 letras del abecedario? *(respuesta múltiple)*
> A. $531441$ · B. $27^4$ · C. $\binom{27}{4}$ · D. $\frac{27!}{4!}$

**Árbol de decisión**
1. ¿Importa el orden? **Sí**: «ROMA» ≠ «AMOR».
2. ¿Intervienen todos? **No**: se usan 4 de las 27 letras.
3. ¿Se repiten? **Sí**: el enunciado no lo prohíbe y «palabra» admite letras repetidas («CASA»).

⇒ **Variación con repetición** ([[Algebra_Ciberseguridad.pdf#page=31|manual §2.2.6]], [[Sesión 3 - Combinatoria.pdf#page=17|S3 p. 17–18]]).

> [!warning] Criterio del curso
> Si el enunciado **no prohíbe** repetir, se admite la repetición. Cuando quiere prohibirla lo dice expresamente, como en P2 («no permite repetir») o en el ej. 8 de la colección («letras diferentes»).

**Datos.** $n=27$ letras; $k=4$ posiciones.

**Fórmula y cálculo**
$$
VR_{27,4}=27^4=(27^2)^2=729^2=531441.
$$

**Intuición.** Cada una de las 4 casillas tiene 27 opciones, independientes entre sí: $27\cdot27\cdot27\cdot27$.

**Opciones**
- **A. $531441$** ✅ Es $27^4$ calculado.
- **B. $27^4$** ✅ Es la fórmula $VR_{27,4}$.
- **C. $\binom{27}{4}$** ❌ Es $C_{27,4}=17550$: no tiene en cuenta el orden ni permite repetir.
- **D. $\frac{27!}{4!}$** ❌ No es ninguna de las fórmulas. La variación sin repetición sería $V_{27,4}=\frac{27!}{23!}$: el denominador es $(n-k)!$, no $k!$.

> [!example] Respuesta P3
> **A y B**
> Conexión con **Criptografía**: $VR_{n,k}=n^k$ es el tamaño del **espacio de claves** de una contraseña de $k$ símbolos sobre un alfabeto de $n$, es decir, el número de intentos de un ataque de fuerza bruta. Es el ejercicio 1 de la sesión (tokens de longitud 5 sobre 32 símbolos, $VR_{32,5}=32^5$, [[Sesión 3 - Combinatoria.pdf#page=20|S3 p. 20]]).

## P4 · Subconjuntos de 6 elementos de un conjunto de 8

> ¿Cuántos subconjuntos de 6 elementos tiene en total un conjunto formado por 8 elementos? *(respuesta única)*
> A. $\binom{6}{8}$ · B. $28$ · C. $8^2$ · D. Permutaciones sin repetición · E. Combinaciones con repetición

**Árbol de decisión**
1. ¿Importa el orden? **No**: en un conjunto el orden no importa, $\{a,b\}=\{b,a\}$ ([[Algebra-Tema-1.1-Conjuntos]]).
2. ¿Se repiten? **No**: en un conjunto cada elemento aparece una sola vez ([[Algebra_Ciberseguridad.pdf#page=8|manual §1.1]]).

⇒ **Combinación sin repetición** ([[Algebra_Ciberseguridad.pdf#page=29|manual §2.2.3]], [[Sesión 3 - Combinatoria.pdf#page=26|S3 p. 26–27]]).

**Datos.** $n=8$ elementos; $k=6$ elegidos.

**Fórmula y cálculo**
$$
C_{8,6}=\binom{8}{6}=\frac{8!}{6!\,(8-6)!}=\frac{8!}{6!\,2!}=\frac{8\cdot 7}{2}=28.
$$

> [!tip] Atajo: simetría del número combinatorio
> $\binom{8}{6}=\binom{8}{2}$: elegir los 6 que entran equivale a elegir los 2 que se quedan fuera. Siempre conviene hacer la cuenta con el $k$ más pequeño.

**Relación con $C$ y $V$** ([[Sesión 3 - Combinatoria.pdf#page=27|S3 p. 27]]): $C_{n,k}=\frac{V_{n,k}}{k!}$. La variación cuenta cada grupo $k!$ veces, una por cada orden posible, y la combinación lo cuenta una sola vez.

**Opciones**
- **A. $\binom{6}{8}$** ❌ Índices al revés: no se pueden elegir 8 elementos de 6.
- **B. $28$** ✅ Es $\binom{8}{6}$.
- **C. $8^2$** ❌ $=64$, que no coincide con 28 *(en la captura se leía «82»; tampoco es 28)*.
- **D. Permutaciones sin repetición** ❌ Una permutación usa todos los elementos y tiene en cuenta el orden.
- **E. Combinaciones con repetición** ❌ En un subconjunto no hay elementos repetidos.

> [!example] Respuesta P4
> **B. $28$**
> **Relación con $\mathcal{P}(A)$** ([[Algebra-Tema-1.1-Conjuntos]], [[Algebra_Ciberseguridad.pdf#page=13|manual §1.1.3]]): si $|A|=8$, sumando los subconjuntos de cada tamaño se obtienen todos, $\sum_{k=0}^{8}\binom{8}{k}=2^8=|\mathcal{P}(A)|$. Es el ejercicio de ampliación 10 de la colección.
> Ejercicio análogo: UC1 ej. 7 (manos de guiñote, $\binom{40}{6}=3838380$).

## P5 · Ordenar 7 usuarios por prioridad

> Una empresa registra 7 usuarios en un sistema. Si se quiere ordenar a los usuarios según su prioridad de acceso, ¿cuántos órdenes posibles existen? *(respuesta única)*
> A. $7!$ · B. $\binom{7}{7}$ · C. $7\cdot6\cdot5$ · D. Permutaciones con repetición

**Árbol de decisión**
1. ¿Importa el orden? **Sí**: es una lista de prioridades.
2. ¿Intervienen todos? **Sí**: se ordenan los 7 usuarios.
3. ¿Se repiten? **No**: cada usuario aparece una sola vez.

⇒ **Permutación sin repetición** ([[Algebra_Ciberseguridad.pdf#page=28|manual §2.2.1]], [[Sesión 3 - Combinatoria.pdf#page=21|S3 p. 21]]).

**Cálculo**
$$
P_7=7!=7\cdot6\cdot5\cdot4\cdot3\cdot2\cdot1=5040.
$$

> [!tip] Relación con las variaciones
> Una permutación es una variación que usa todos los elementos: $P_n=V_{n,n}=\frac{n!}{0!}=n!$.

**Opciones**
- **A. $7!$** ✅
- **B. $\binom{7}{7}$** ❌ $=1$: hay una sola forma de *elegir* a los 7 si no importa el orden.
- **C. $7\cdot6\cdot5$** ❌ Es $V_{7,3}=210$: solo los 3 primeros puestos del ranking.
- **D. Permutaciones con repetición** ❌ No hay usuarios repetidos.

> [!example] Respuesta P5
> **A. $7!$**
> Ejercicio análogo: UC1 ej. 6 ($P_5=120$) y ejercicio 3 de la sesión (clave con los dígitos 0–4, $P_5=120$, [[Sesión 3 - Combinatoria.pdf#page=25|S3 p. 25]]). Conexión con [[Algebra-Tema-1.3-Aplicaciones]]: una permutación es una **biyección** de un conjunto en sí mismo, como en el ejemplo de permutación de bits de [[04GCIB - Sesión 2 - Aplicaciones.pdf#page=40|S2 p. 40–41]].

## P6 · Claves de 3 símbolos entre 5, con repetición y sin orden

> Un algoritmo permite generar una clave seleccionando 3 símbolos distintos o iguales entre 5 posibles, sin importar el orden en que se seleccionen. ¿Cuántas claves diferentes se pueden generar? *(respuesta múltiple)*
> A. $\binom{7}{5}$ · B. $\binom{7}{3}$ · C. $\binom{5}{3}$ · D. $\binom{3}{5}$

**Árbol de decisión**
1. ¿Importa el orden? **No**: lo dice el enunciado («sin importar el orden»).
2. ¿Se repiten? **Sí**: «distintos o iguales».

⇒ **Combinación con repetición** ([[Algebra_Ciberseguridad.pdf#page=30|manual §2.2.4]], [[Sesión 3 - Combinatoria.pdf#page=28|S3 p. 28–30]]).

**Datos.** $n=5$ símbolos disponibles; $k=3$ elegidos.

**Fórmula y cálculo**
$$
CR_{5,3}=\binom{n+k-1}{k}=\binom{5+3-1}{3}=\binom{7}{3}=\frac{7!}{3!\,4!}=\frac{7\cdot6\cdot5}{3\cdot2\cdot1}=35.
$$

**De dónde sale la fórmula: cajitas y palitos** ([[Sesión 3 - Combinatoria.pdf#page=29|S3 p. 29–30]]). Una elección se representa con:
- $k=3$ **cajitas** □, una por cada símbolo elegido;
- $n-1=4$ **palitos** |, que separan los 5 tipos de símbolo.

Por ejemplo, la clave $\{s_1,s_1,s_4\}$ es `□□|||□|`: dos cajitas en el tipo 1, ninguna en los tipos 2 y 3, una en el tipo 4 y ninguna en el tipo 5. Cada clave corresponde a una única fila de $k+n-1=7$ posiciones, y la fila queda determinada al elegir **qué 3 posiciones son cajitas**:
$$
\binom{7}{3}=35.
$$

**Opciones**
- **A. $\binom{7}{5}$** ❌ $=\binom{7}{2}=21$. El total (7) es correcto, pero abajo va $k=3$ (las cajitas) o $n-1=4$ (los palitos), nunca $n=5$.
- **B. $\binom{7}{3}$** ✅ $=35$.
- **C. $\binom{5}{3}$** ❌ $=10$: es $C_{5,3}$ y no admite repetir símbolos.
- **D. $\binom{3}{5}$** ❌ Índices al revés: no se pueden elegir 5 de 3.

> [!example] Respuesta P6
> **B. $\binom{7}{3}$**
> **Error típico:** $\binom{7}{3}=\binom{7}{4}$ por simetría, así que si hubiera aparecido $\binom{7}{4}$ también sería correcta. En cambio, $\binom{7}{5}$ no es igual a $\binom{7}{3}$.
> Ejercicio análogo: UC1 ej. 11 (urna de 10 bolas, 5 extracciones con reemplazo, $CR_{10,5}=\binom{14}{5}=2002$) y ejercicio 6 de la sesión (pack de 6 herramientas entre 8, $CR_{8,6}=1716$, [[Sesión 3 - Combinatoria.pdf#page=32|S3 p. 32]]).

> [!tip] Comprobación con Python
> ```python
> from math import factorial as f, comb
> from itertools import combinations_with_replacement as cr
> print(f(8)//(f(1)*f(2)*f(3)*f(2)))      # P1 → 1680
> print(27**4, comb(8,6), f(7))            # P3, P4, P5 → 531441 28 5040
> print(comb(7,3), len(list(cr(range(5),3))))  # P6 → 35 35 (fórmula y recuento directo)
> ```

---

# Bloque 2: Aplicaciones y numerabilidad (P7–P10)

> [!definition] Lo que hace falta ([[Algebra-Tema-1.3-Aplicaciones#1.3.1 Inyectiva, sobreyectiva y biyectiva|T1.3 · 1.3.1]])
> Sea $f:A\to B$ una aplicación ([[04GCIB - Sesión 2 - Aplicaciones.pdf#page=13|S2 p. 13–21]], [[Algebra_Ciberseguridad.pdf#page=19|manual §1.3.1]]).
> - **Inyectiva:** $f(a)=f(b)\Rightarrow a=b$. Elementos distintos van a imágenes distintas.
> - **Sobreyectiva:** $\forall b\in B\ \exists a\in A:\ f(a)=b$. Todo elemento de $B$ recibe al menos una flecha.
> - **Biyectiva:** inyectiva y sobreyectiva. Correspondencia 1:1.
>
> **Teorema (A, B finitos)** ([[04GCIB - Sesión 2 - Aplicaciones.pdf#page=27|S2 p. 27–28]]):
> 1. $f$ inyectiva $\Rightarrow |A|\le|B|$
> 2. $f$ sobreyectiva $\Rightarrow |A|\ge|B|$
> 3. $f$ biyectiva $\Rightarrow |A|=|B|$
>
> **Los recíprocos son falsos** ([[04GCIB - Sesión 2 - Aplicaciones.pdf#page=30|S2 p. 29–30]]): que $|A|\le|B|$ **no** obliga a que $f$ sea inyectiva, y lo mismo con los otros dos.

> [!definition] Equipotencia y numerabilidad ([[Algebra-Tema-1.3-Aplicaciones#1.3.4 Numerabilidad (adelantado)|T1.3 · 1.3.4]], [[Sesión 3 - Combinatoria.pdf#page=8|S3 p. 7–13]], [[Algebra_Ciberseguridad.pdf#page=22|manual §1.3.4]])
> - $A\cong B$ (**equipotentes**) si existe una biyección $f:A\to B$. Es la forma de decir «tienen el mismo número de elementos» cuando los conjuntos son infinitos.
> - $X$ es **numerable** si $X\cong\mathbb{N}$, es decir, si sus elementos se pueden listar $x_1,x_2,x_3,\dots$
> - **Panorama del profesor** ([[Sesión 3 - Combinatoria.pdf#page=13|S3 p. 13]]):
> $$\underbrace{\mathbb{N}\cong\mathbb{Z}\cong\mathbb{Q}\cong 2\mathbb{Z}}_{\text{numerables}}\quad\not\cong\quad\underbrace{\mathbb{R}\cong(0,1)}_{\text{no numerables}}$$
> - $\mathbb{N}\cong\mathbb{Q}$: el **método diagonal** lista todas las fracciones ([[Sesión 3 - Combinatoria.pdf#page=10|S3 p. 10]]).
> - $\mathbb{N}\not\cong(0,1)$: el **argumento diagonal de Cantor** demuestra que ninguna lista contiene todos los números de $(0,1)$ ([[Sesión 3 - Combinatoria.pdf#page=11|S3 p. 11]]).

> [!tip] Cómo leer «debe», «no puede» y «puede» (conexión con Lógica y matemática discreta)
> - «$f$ **debe** ser X» significa: **para toda** $f$ posible, $f$ es X ($\forall$). Para refutarlo basta **un contraejemplo**.
> - «$f$ **no puede** ser X» significa: **ninguna** $f$ es X, o sea, $\forall f$, $f$ no es X. Para refutarlo basta **un ejemplo** de $f$ que sí sea X.
> - «$f$ **puede** ser X» significa: **existe** alguna $f$ que es X ($\exists$). Para probarlo basta **un testigo**.
>
> Es el mismo método de contraejemplos y testigos con $\forall$ y $\exists$ que se usa en LMD (Tema 2).

## P7 · $f:A\to B$ con $B\subsetneq A$ y $A$ finito

> Consideramos una función $f:A\to B$ tal que el codominio es un subconjunto del dominio, $B\subseteq A$. Supongamos que $A$ es **finito** y el codominio está estrictamente contenido en el dominio, $B\subsetneq A$. *(respuesta múltiple)*
> A. $f$ debe ser sobreyectiva · B. $f$ no puede ser inyectiva · C. $f$ puede ser biyectiva · D. $f$ no puede ser biyectiva

**Paso 1: comparar cardinales.** Como $B\subseteq A$, todo elemento de $B$ está en $A$. Como además $B\neq A$, hay al menos un elemento de $A$ que no está en $B$. Siendo $A$ finito:
$$
B\subsetneq A,\ A\text{ finito}\ \Longrightarrow\ |B|<|A|.
$$

**Paso 2: aplicar el teorema de los cardinales.** Por el punto 1 del teorema, si $f$ fuera inyectiva tendríamos $|A|\le|B|$, en contradicción con $|B|<|A|$. Luego:
$$
|A|>|B|\ \Longrightarrow\ f\ \text{no es inyectiva}\quad(\text{contrarrecíproco del teorema}).
$$
Y como toda biyectiva es inyectiva, **tampoco puede ser biyectiva**.

> [!tip] Conexión: principio del palomar (Dirichlet)
> Es el **principio de Dirichlet** ([[Algebra-Tema-2-Combinatoria]], [[Algebra_Ciberseguridad.pdf#page=26|manual §2.1.2]]): si hay más palomas ($|A|$) que nidos ($|B|$), al menos dos palomas comparten nido, es decir, $f(a)=f(a')$ con $a\neq a'$. El manual lo aplica a las funciones *hash*: al haber más mensajes que resúmenes posibles, las **colisiones** son inevitables (Criptografía).

**Paso 3: revisar las opciones una a una.**
- **A. «Debe ser sobreyectiva»** ❌ Es un «para toda $f$», así que basta un contraejemplo. Sean $A=\{1,2,3\}$, $B=\{1,2\}\subsetneq A$ y $f$ constante: $f(1)=f(2)=f(3)=1$. El elemento $2\in B$ no recibe ninguna flecha, luego $f$ no es sobreyectiva.
  Es justo la trampa del «recíproco falso» de [[04GCIB - Sesión 2 - Aplicaciones.pdf#page=30|S2 p. 30]]: que $|A|\ge|B|$ no obliga a que $f$ sea sobreyectiva. *(Puede serlo, por ejemplo con $f(1)=1$, $f(2)=2$, $f(3)=1$, pero no tiene por qué.)*
- **B. «No puede ser inyectiva»** ✅ Paso 2.
- **C. «Puede ser biyectiva»** ❌ Una biyección exigiría $|A|=|B|$.
- **D. «No puede ser biyectiva»** ✅ Consecuencia de B.

```mermaid
flowchart LR
  subgraph A["A = {1,2,3}"]
    a1((1)); a2((2)); a3((3))
  end
  subgraph B["B = {1,2} ⊊ A"]
    b1((1)); b2((2))
  end
  a1 --> b1
  a2 --> b2
  a3 --> b1
```
*Lectura del diagrama:* $f(1)=1$, $f(2)=2$, $f(3)=1$. Es sobreyectiva, pero 1 y 3 comparten imagen: ninguna $f$ de 3 elementos en 2 puede evitar esa colisión.

> [!example] Respuesta P7
> **B y D**

## P8 · El mismo caso con $A$ infinito

> Mismo enunciado, pero ahora $A$ es **infinito** y $B\subsetneq A$. *(respuesta única)*
> A. $f$ debe ser sobreyectiva · B. $f$ no puede ser inyectiva · C. $f$ puede ser biyectiva · D. $f$ no puede ser biyectiva

**Qué cambia.** El razonamiento de P7 dependía de que $|B|<|A|$. Con conjuntos infinitos, «quitar elementos» **no** garantiza tener menos: un conjunto infinito puede ser equipotente a una parte propia suya. Es lo que muestra el profesor en [[Sesión 3 - Combinatoria.pdf#page=7|S3 p. 7]] (ver también [[Algebra-Tema-1.3-Aplicaciones#Biyectiva (visto en clase)|T1.3 · Biyectiva]], la biyección entre $]0,1[$ y $\mathbb{R}$).

**Testigo.** Sean $A=\mathbb{Z}$ y $B=2\mathbb{Z}=\{\text{pares}\}\subsetneq\mathbb{Z}$, con $f(n)=2n$.
- **Inyectiva:** $f(n)=f(m)\Rightarrow 2n=2m\Rightarrow n=m$.
- **Sobreyectiva:** si $m\in 2\mathbb{Z}$, entonces $m=2n$ para algún $n\in\mathbb{Z}$, y $f(n)=m$.

Es la misma demostración que hace el manual con $2\mathbb{N}$ ([[Algebra_Ciberseguridad.pdf#page=23|§1.3.4, ej. 2]]). Por tanto $f$ es **biyectiva** aunque $B\subsetneq A$.

**Opciones**
- **A. «Debe ser sobreyectiva»** ❌ Contraejemplo: en el mismo caso, $f:\mathbb{Z}\to 2\mathbb{Z}$, $f(n)=0$ (constante). El 2 no tiene preimagen.
- **B. «No puede ser inyectiva»** ❌ El testigo $f(n)=2n$ es inyectiva.
- **C. «Puede ser biyectiva»** ✅ El testigo $f(n)=2n$ es biyectiva.
- **D. «No puede ser biyectiva»** ❌ Es la negación de C.

> [!warning] Matiz *(añadido)*
> «Puede» significa que **existe algún caso**, no que se cumpla para cualquier $B$. Si $A$ es infinito y $B$ es finito (por ejemplo $B=\{0\}$), o si $A=\mathbb{R}$ y $B=\mathbb{Z}$, no hay biyección posible. La pregunta pide la opción que es cierta en general, y solo C lo es: A, B y D quedan refutadas con el ejemplo $\mathbb{Z}\to 2\mathbb{Z}$.
> *(Ampliación fuera del temario: esta propiedad, ser equipotente a una parte propia, sirve de definición de «conjunto infinito» según Dedekind. Es el conocido «hotel de Hilbert».)*

> [!example] Respuesta P8
> **C. $f$ puede ser biyectiva**

## P9 · Selecciona las afirmaciones correctas

> A. $f(x)=2x$ es una biyección entre $A=\mathbb{Z}$ y $B=\{\text{enteros pares}\}$
> B. Si $A=\mathbb{R}$ y $B=\mathbb{Z}$, existe alguna $f:A\to B$ inyectiva
> C. $f(x)=\lfloor x\rfloor$ es una sobreyección entre $A=\mathbb{R}$ y $B=\mathbb{Z}$
> D. Si $A=\mathbb{Q}$ y $B=\mathbb{Z}$, existe alguna $f:A\to B$ biyectiva

### A ✅
Es el testigo de P8, con inyectividad y sobreyectividad comprobadas. También es el ejemplo de [[Sesión 3 - Combinatoria.pdf#page=7|S3 p. 7]] ($n\mapsto 2n$, «es biyectiva ✓»).

### B ❌
Si existiera $f:\mathbb{R}\to\mathbb{Z}$ inyectiva, cada real tendría una «etiqueta» entera distinta. Ordenando los reales según su etiqueta, y usando que $\mathbb{Z}\cong\mathbb{N}$, obtendríamos una lista que contiene todos los reales. Eso contradice que $\mathbb{R}$ **no es numerable** ([[Algebra_Ciberseguridad.pdf#page=23|manual §1.3.4, ej. 5]]; argumento de Cantor en [[Sesión 3 - Combinatoria.pdf#page=11|S3 p. 11]]).
En el lenguaje del teorema de cardinales: una inyección $A\to B$ significa que «$A$ cabe dentro de $B$». $\mathbb{R}$ no cabe dentro de $\mathbb{Z}$ porque es estrictamente más grande. *(La formalización con cardinales infinitos está fuera del temario; aquí basta el panorama del profesor.)*

### C ✅
> [!definition] Parte entera *(añadido: no aparece en el material)*
> $\lfloor x\rfloor$ = el mayor entero que es $\le x$. Ejemplos: $\lfloor 2{,}7\rfloor=2$, $\lfloor 3\rfloor=3$, $\lfloor -0{,}5\rfloor=-1$.

- **Sobreyectiva:** dado cualquier $n\in\mathbb{Z}$, tomamos $x=n\in\mathbb{R}$ y $\lfloor n\rfloor=n$. Todo entero tiene preimagen.
- **No inyectiva** (no se pregunta, pero ayuda a entenderlo): $\lfloor 0{,}2\rfloor=\lfloor 0{,}7\rfloor=0$.

Con el método gráfico del profesor de las rectas horizontales ([[Algebra-Tema-1.3-Aplicaciones#Sobreyectiva (visto en clase)|T1.3 · Sobreyectiva]], [[04GCIB - Sesión 2 - Aplicaciones.pdf#page=20|S2 p. 19–20]]): **toda** recta horizontal $y=n$ con $n$ entero corta la gráfica, así que es sobreyectiva; y la corta en **infinitos** puntos (un tramo entero), así que no es inyectiva.

```graph
bounds: [-2.5, 3.5, 3.5, -2.5]
elements:
  - type: functiongraph
    def: ["f:0*x-2", -2, -1]
  - type: functiongraph
    def: ["f:0*x-1", -1, 0]
  - type: functiongraph
    def: ["f:0*x+0", 0, 1]
  - type: functiongraph
    def: ["f:0*x+1", 1, 2]
  - type: functiongraph
    def: ["f:0*x+2", 2, 3]
  - type: point
    def: [-2, -2]
    att:
      name: ""
  - type: point
    def: [-1, -1]
    att:
      name: ""
  - type: point
    def: [0, 0]
    att:
      name: ""
  - type: point
    def: [1, 1]
    att:
      name: ""
  - type: point
    def: [2, 2]
    att:
      name: ""
  - type: line
    def: [[-2.5, 1], [3.5, 1]]
    att:
      strokeColor: "red"
```
*Qué se debe ver:* una «escalera». Cada peldaño es un tramo horizontal $[n, n+1)$ a altura $n$, cerrado por la izquierda (punto) y abierto por la derecha. La recta roja $y=1$ corta la gráfica en todo el tramo $[1,2)$: hay preimagen (sobreyectiva), pero no única (no inyectiva).

### D ✅
Por el panorama, $\mathbb{Q}\cong\mathbb{N}$ (método diagonal, [[Sesión 3 - Combinatoria.pdf#page=10|S3 p. 10]]) y $\mathbb{N}\cong\mathbb{Z}$ ([[Algebra_Ciberseguridad.pdf#page=23|manual §1.3.4, ej. 3]]). Si $g:\mathbb{N}\to\mathbb{Q}$ y $h:\mathbb{N}\to\mathbb{Z}$ son biyecciones, entonces
$$
f=h\circ g^{-1}:\ \mathbb{Q}\to\mathbb{Z}
$$
es biyectiva, porque la inversa de una biyección es biyectiva ([[Algebra-Tema-1.3-Aplicaciones#1.3.3 Aplicación inversa (visto en clase)|T1.3 · 1.3.3]]) y la composición de biyecciones también lo es ([[Algebra-Tema-1.3-Aplicaciones#1.3.2 Composición de aplicaciones (visto en clase)|T1.3 · 1.3.2]], [[04GCIB - Sesión 2 - Aplicaciones.pdf#page=37|S2 p. 37]]).

> [!warning] La intuición engaña
> Que $\mathbb{Z}\subsetneq\mathbb{Q}$ y que entre dos racionales siempre haya otro **no** significa que haya «más» racionales. El profesor lo subraya en S3 p. 10: «aunque $\mathbb{N}\subsetneq\mathbb{Q}$, no hay más racionales que naturales».

> [!example] Respuesta P9
> **A, C y D**

## P10 · ¿Hay más enteros que enteros pares?

> Hay *más* números enteros que números enteros pares, es decir, el conjunto de los enteros *no* es equipotente al de los enteros pares. *(V/F)*

**Razonamiento.** Para conjuntos infinitos, «tener más elementos» se mide con la **equipotencia**: dos conjuntos tienen «el mismo número de elementos» si existe una biyección entre ellos ([[Sesión 3 - Combinatoria.pdf#page=8|S3 p. 8]]). Esa biyección existe: $f:\mathbb{Z}\to 2\mathbb{Z}$, $f(n)=2n$ (P8 y P9‑A). Por tanto $\mathbb{Z}\cong 2\mathbb{Z}$ y la afirmación es falsa. El panorama del profesor lo recoge: $\mathbb{Z}\cong 2\mathbb{Z}$.

**La trampa.** $2\mathbb{Z}\subsetneq\mathbb{Z}$: los pares son una parte propia de los enteros. En conjuntos **finitos** eso implicaría tener menos elementos (P7); en infinitos **no** (P8). P7, P8 y P10 forman una secuencia pensada para ver ese contraste.

> [!example] Respuesta P10
> **Falso**
> Ejercicio análogo: ampliación 7 de la colección (impares, $\{5,6,7,\dots\}$ y negativos son numerables, con biyecciones $2n-1$, $n+4$ y $-n$), en [[Algebra-Ejercicios-Aplicaciones]]. Y [[Sesión 3 - Combinatoria.pdf#page=9|S3 p. 9]]: $\mathbb{Z}\cong\{\text{impares}\}$ con $f(n)=2n+1$.

---

## Para el examen

> [!tip] Lo que hay que dominar de esta actividad
> 1. **Combinatoria:** recorrer el árbol de tres preguntas **antes** de elegir fórmula y escribir los datos ($n$, $k$, $n_i$). Vigilar los índices de $\binom{n}{k}$ y la diferencia entre $(n-k)!$ y $k!$.
> 2. **$CR_{n,k}=\binom{n+k-1}{k}$** y su justificación con cajitas y palitos. Es la fórmula que más se confunde.
> 3. **Finitos:** teorema de cardinales, su contrarrecíproco y por qué los recíprocos son falsos.
> 4. **Infinitos:** equipotencia, el panorama $\mathbb{N}\cong\mathbb{Z}\cong\mathbb{Q}\cong 2\mathbb{Z}\not\cong\mathbb{R}$ y el contraste finito/infinito al quitar elementos.
> 5. **Lógica de las opciones:** «debe/no puede» se refutan con un ejemplo; «puede» se prueba con un testigo.

**Conexiones con otras asignaturas**
- **Estadística:** la regla de Laplace ($P=\frac{\text{casos favorables}}{\text{casos posibles}}$) se calcula contando con estas mismas fórmulas.
- **Criptografía:** $VR_{n,k}=n^k$ es el tamaño del espacio de claves; el principio del palomar explica por qué las funciones *hash* tienen colisiones.
- **LMD:** cuantificadores $\forall/\exists$, contraejemplos y testigos.
