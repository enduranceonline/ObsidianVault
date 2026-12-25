---
asignatura: Criptografía (11GCIB)
tipo: tema
tema: 2
apartado: "2 Fundamentos matemáticos y criptografía clásica"
sesiones: ["[[Cripto-clase03]]", "[[Cripto-clase04]]"]
material: ["[[SESION_03.pdf]]", "[[MATEMATICA_MODULAR.pdf]]", "[[MAXIMO_COMUN_DIVISOR.pdf]]", "[[NUMEROS BINARIOS.pdf]]", "[[CODIGO_ASCII.pdf]]", "[[CIFRADO_CESAR.pdf]]", "[[CIFRADO_VIGENERE.pdf]]", "[[ALGORITMO_RSA.pdf]]", "[[ascii_python.txt]]"]
estado: completo
tags: [criptografia, tema2, ascii, binario, aritmetica-modular, inverso, mcd, euclides, rsa, vigenere, rosicrucian, primos]
---

# Tema 2 · Fundamentos matemáticos y criptografía clásica

> [!info] Fuentes y estado
> - Diapositivas de la [[Cripto-clase03|sesión 3]] ([[SESION_03.pdf]]), apuntes de clase y el script [[ascii_python.txt]].
> - Fichas: [[CODIGO_ASCII.pdf]], [[NUMEROS BINARIOS.pdf]], [[MATEMATICA_MODULAR.pdf]], [[MAXIMO_COMUN_DIVISOR.pdf]], [[ALGORITMO_RSA.pdf]].
> - Sesión 4 ([[Cripto-clase04]], sin diapositivas en el proyecto): vídeo de RSA 2/2, Vigenère con el Excel de la profesora, reto Rosicrucian y la demostración de Euclides de que hay infinitos primos. Ficha: [[CIFRADO_VIGENERE.pdf]].
> - En la sesión 5 empiezan los algoritmos (clave privada), así que el tema queda **completo**. La numeración 2.1–2.11 es provisional.
> - Lo que añado yo va marcado con *(ampliación)*.
> - Base de Álgebra: [[Aritmética modular]] (cambia el enlace por el nombre de tu nota).

```mermaid
flowchart LR
  A[Texto] -->|ASCII| B[Números enteros]
  B -->|binario| C[Bits]
  B --> D["Aritmética modular<br/>(mod n)"]
  D --> E["Inverso modular<br/>b·b⁻¹ ≡ 1"]
  F["mcd / Euclides"] -->|"mcd = 1 ⇒ existe inverso"| E
  E --> G["Cifrar y descifrar<br/>(×23 / ×167, RSA)"]
```

## 2.1 Del texto a los números, ASCII y binario

**Idea clave de la clase.** La ventaja de pasar un texto a ASCII es que, una vez convertido en números, se le pueden aplicar **funciones numéricas** o un **algoritmo**. También se puede pasar a binario y operar con bits. Si el receptor tiene el algoritmo inverso, recupera el texto.

> [!definition] Código ASCII
> Código de **7 bits**: $2^7 = 128$ caracteres (0–127). Del 0 al 31 y el 127 son de control; del 32 al 126, imprimibles ([[CODIGO_ASCII.pdf]]).
> Referencias: [elcodigoascii.com.ar](https://elcodigoascii.com.ar/), [tabla de conversión ASCII-decimal-hexadecimal-octal-binario (IBM)](https://www.ibm.com/docs/es/aix/7.1.0?topic=adapters-ascii-decimal-hexadecimal-octal-binary-conversion-table).

> [!example] La palabra de la diapositiva 10
> | Carácter | c | o | d | i | g | o |
> |---|---|---|---|---|---|---|
> | ASCII | 99 | 111 | 100 | 105 | 103 | 111 |

### Binario

> [!definition] Sistema binario
> Sistema posicional en base 2: cada bit vale una potencia de 2 según su posición ([[NUMEROS BINARIOS.pdf]]).
> $$b_k \dots b_1 b_0 \;(\text{base } 2) = \sum_{i=0}^{k} b_i \cdot 2^i$$
> En palabras: cada bit se multiplica por la potencia de 2 de su posición, empezando por $2^0$ a la derecha, y se suma todo.

> [!example] «C» en binario
> «C» = 67 = $64 + 2 + 1 = 2^6 + 2^1 + 2^0$ → $01000011_2$, que es la primera fila de la diapositiva 8.

> [!warning] ¿Por qué «Criptografía» da 13 bytes si tiene 12 letras?
> En la diapositiva 8 hay **13** filas de 8 bits. La «í» no está en ASCII: el traductor usa **UTF-8**, que la codifica con **dos** bytes, `11000011 10101101` (C3 AD en hexadecimal). Todas las demás letras ocupan un byte y coinciden con su código ASCII. *(Ampliación: explicación de UTF-8.)*

**Suma binaria** (diapositiva 9): $1100_2 + 10101_2 = ?$

| Posición | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|
| Acarreo | 1 | 1 | 1 | | | |
| | | 0 | 1 | 1 | 0 | 0 |
| + | | 1 | 0 | 1 | 0 | 1 |
| **Resultado** | **1** | **0** | **0** | **0** | **0** | **1** |

Regla: $1 + 1 = 10_2$ (se escribe 0 y se lleva 1). Resultado: $100001_2$.
Comprobación en decimal: $12 + 21 = 33 = 32 + 1$ ✓.

Herramientas: [traductor binario](https://www.traductorbinario.com/), [suma binaria (Calcuvio)](https://www.calcuvio.com/suma-binaria).

## 2.2 Un primer algoritmo, multiplicar por 23 módulo 256

Diapositiva 10: «Si multiplico por 23, luego divido por 256 y guardo el resto…».

$$C = 23 \cdot M \bmod 256$$

En palabras: cada código ASCII $M$ se multiplica por 23 y nos quedamos con el resto de dividir entre 256, que siempre cabe en un byte (0–255).

![[cripto-t2-mult23-mod256.png]]

| | c | o | d | i | g | o |
|---|---|---|---|---|---|---|
| $M$ | 99 | 111 | 100 | 105 | 103 | 111 |
| $23M$ | 2277 | 2553 | 2300 | 2415 | 2369 | 2553 |
| cociente entero $\lfloor 23M/256 \rfloor$ | 8 | 9 | 8 | 9 | 9 | 9 |
| $C$ = resto | **229** | **249** | **252** | **111** | **65** | **249** |

Ejemplo a mano: $2277 - 8 \cdot 256 = 2277 - 2048 = 229$ ✓.

> [!warning] Cuidado con la columna «/256» del Excel
> Muestra $8{,}89$, que está **redondeado**. Para obtener el resto hay que usar solo la **parte entera** del cociente: $2277 - 256 \cdot 8 = 229$. Si usas el decimal redondeado, $2277 - 256 \cdot 8{,}89 = 1{,}16$, y el resultado no sirve. Es justo el problema de §2.4: con decimales se pierde exactitud. En Excel, `=RESIDUO(A1*23;256)` da el resto directamente.

**Descifrado.** Se multiplica por **167**, porque $23 \cdot 167 = 3841 = 15 \cdot 256 + 1 \equiv 1 \pmod{256}$ (diapositiva 20, ver §2.6):

$$M = 167 \cdot C \bmod 256$$

Comprobación con la primera letra: $167 \cdot 229 = 38\,243 = 149 \cdot 256 + 99$ → $99$ = «c» ✓.

> [!tip] Lo que enseña este ejemplo
> - La «o» sale **las dos veces como 249**: el cifrado es determinista y conserva las frecuencias, igual que una sustitución monoalfabética ([[Cripto-Tema-1-Introduccion#Sustitución|T1, sustitución]]), así que se rompe con análisis de frecuencias.
> - Funciona porque 23 tiene inverso módulo 256, ya que $\text{mcd}(23, 256) = 1$ (§2.7). Con 2 no funcionaría: $2 \cdot 0 = 0$ y $2 \cdot 128 = 256 \equiv 0$, dos letras distintas con el mismo cifrado.
> - Se llama **cifrado multiplicativo**; junto con el César forma el **cifrado afín**, $C = (aM + b) \bmod n$ *(ampliación: nombres)*.

### El script de clase, César en Python

La profesora usó [[ascii_python.txt]] en un intérprete de Python online. Implementa el **César** sobre las minúsculas a–z (ASCII 97–122):

- `ord(char)` da el código ASCII; `chr(...)` hace lo contrario.
- Se suma el desplazamiento `n`. Si se pasa de 122 («z»), se restan 26 hasta volver al rango; si baja de 97 («a»), se suman 26.
- **Descifrar** es cifrar con `-key`: rotar hacia atrás.

Esos `while` hacen a mano la reducción **módulo 26**. Es la fórmula de [[CIFRADO_CESAR.pdf]]:

$$C = (P + k) \bmod 26 \qquad P = (C - k) \bmod 26$$

| Símbolo | Lectura |
|---|---|
| $P$ | posición de la letra clara (a = 0, …, z = 25), es decir, `ord(char) - 97` |
| $k$ | desplazamiento (clave) |
| $C$ | posición de la letra cifrada |

> [!example] Salida del script
> `todaywehaveclass` con `key = 7` → `avkhfdlohcljshzz` → con `-7` vuelve a `todaywehaveclass`.
> A mano: t (19) + 7 = 26 ≡ 0 → **a** ✓; y (24) + 7 = 31 ≡ 5 → **f** ✓.

> [!warning] Erratas y límites del script
> - **Comentario erróneo:** `print(shift('w',52))  #z`. Imprime **w**, no z: 52 es múltiplo de 26 y da la vuelta completa al alfabeto dos veces.
> - **Solo funciona con minúsculas sin espacios.** `encrypt('Hola mundo', 3)` da `erodqpxqgr`: el espacio (ASCII 32) y la «H» mayúscula se meten a la fuerza en el rango a–z. Por eso el ejemplo de clase va todo junto y en minúsculas.

Versión con `%` que respeta lo que no es minúscula *(ampliación)*:

```python
def shift(char, n):
    if not char.islower():          # espacios, mayúsculas, signos: se dejan igual
        return char
    return chr((ord(char) - 97 + n) % 26 + 97)

print(''.join(shift(c, 7) for c in 'todaywehaveclass'))   # avkhfdlohcljshzz
print(shift('w', 52))                                      # w
```

En Python, `%` siempre devuelve un resultado entre 0 y 25, también con `n` negativo, así que sirve igual para descifrar.

## 2.3 ¿Qué se considera un problema difícil?

La diapositiva 11 solo plantea la pregunta. La respuesta del material ([[MATEMATICA_MODULAR.pdf]], [[ALGORITMO_RSA.pdf]]): la seguridad de muchos sistemas se basa en problemas de aritmética modular **fáciles en un sentido y prácticamente imposibles en el contrario**, como la **factorización** de números grandes o el **logaritmo discreto**.

> [!example] Fácil frente a difícil *(ampliación: ejemplo)*
> - Fácil: $61 \cdot 53 = 3233$ (una multiplicación).
> - Difícil: «¿qué dos primos multiplicados dan 3233?». A mano hay que ir probando divisores. Con números de más de 600 cifras (RSA de 2048 bits), ningún ordenador actual lo consigue en un tiempo razonable.

## 2.4 ¿Reales o enteros?

![[cripto-t2-conjuntos-numeros.png]]

$$\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R}, \qquad \mathbb{R} = \mathbb{Q} \cup \mathbb{I}$$

En palabras: los naturales están dentro de los enteros, estos dentro de los racionales, y estos dentro de los reales; los reales son los racionales más los irracionales.

| Símbolo | Lectura | Ejemplos |
|---|---|---|
| $\mathbb{N}$ | naturales | 1, 9, 25 |
| $\mathbb{Z}$ | enteros | …, −3, −2, −1, 0, 1, 2, 3, … |
| $\mathbb{Q}$ | racionales (fracciones) | $4/3$, $-0{,}888\ldots$ |
| $\mathbb{I}$ | irracionales | $\pi$, $e$, $\sqrt 2$ |
| $\subset$ | «está contenido en» | |
| $\cup$ | «unión» | |

**En criptografía se trabaja con enteros.** No se usan decimales para **evitar errores de redondeo**: el ordenador guarda los decimales de forma aproximada, y descifrar exige recuperar **exactamente** el mensaje. Un solo bit de diferencia estropea el resultado.

> [!example] Un error de redondeo real *(ampliación)*
> En Python, `0.1 + 0.2` da `0.30000000000000004`. En una suma da igual; en un cifrado, devolvería un carácter equivocado. Con enteros, $1 + 2 = 3$ siempre.

## 2.5 Aritmética modular

> [!definition] Congruencia módulo $n$
> $$a \equiv b \pmod n \iff n \mid (a - b)$$
> En palabras: $a$ y $b$ son congruentes módulo $n$ si al dividirlos entre $n$ dejan el **mismo resto**, o, lo que es lo mismo, si su diferencia es múltiplo de $n$ ([[MATEMATICA_MODULAR.pdf]]).
> El conjunto de restos posibles es $\mathbb{Z}_n = \{0, 1, \dots, n-1\}$.

| Símbolo | Lectura |
|---|---|
| $\equiv$ | «es congruente con» |
| $\pmod n$ | «módulo $n$» |
| $n \mid x$ | «$n$ divide a $x$» |
| $\iff$ | «si y solo si» |
| $\mathbb{Z}_n$ | «zeta ene»: los enteros módulo $n$ |

**Por qué nos interesa:** definimos un módulo y hacemos todos los cálculos dentro de él. Los resultados son **siempre enteros** y además **acotados** entre 0 y $n-1$, por grande que sea la operación.

**Analogías de clase:** el **reloj** (módulo 12: después de las 11 vienen las 12, que son las 0) y los **grados** de un transportador (módulo 360: $370° \equiv 10°$).

![[cripto-t2-reloj-mod12.png]]

> [!warning] Notación: $\equiv$, no $=$
> En la pizarra pone «12 = 0 (mod12)». Lo correcto es $12 \equiv 0 \pmod{12}$: 12 y 0 **no son iguales**, son **congruentes**. Lo mismo con $13 \equiv 1$ y $14 \equiv 2 \pmod{12}$.

### Operaciones (diapositivas 17–19)

Se opera con normalidad y al final se reduce módulo $n$.

| Operación | Resultado | Por qué |
|---|---|---|
| $8 + 7 = 15 \pmod{12}$ | $\equiv 3$ | $15 - 12 = 3$ |
| $10 + 5 = 15 \pmod{13}$ | $\equiv 2$ | $15 - 13 = 2$ |
| $4 + 10 = 14 \pmod 7$ | $\equiv 0$ | $14 = 2 \cdot 7$ |
| $8 - 7 = 1 \pmod{12}$ | $\equiv 1$ | ya está entre 0 y 11 |
| $10 - 5 = 5 \pmod{13}$ | $\equiv 5$ | ya está entre 0 y 12 |
| $4 - 10 = -6 \pmod 7$ | $\equiv 1$ | negativo: se **suma** el módulo, $-6 + 7 = 1$ |
| $8 \cdot 7 = 56 \pmod{12}$ | $\equiv 8$ | $56 - 4 \cdot 12 = 8$ |
| $10 \cdot 5 = 50 \pmod{13}$ | $\equiv 11$ | $50 - 3 \cdot 13 = 11$ |
| $4 \cdot 10 = 40 \pmod 7$ | $\equiv 5$ | $40 - 5 \cdot 7 = 5$ |

> [!tip] Con negativos
> En el reloj, «4 menos 10 horas» es retroceder 10 posiciones desde el 4. Basta con sumar el módulo las veces necesarias hasta caer en $\{0, \dots, n-1\}$.

Calculadoras: [resto (Omnicalculator)](https://www.omnicalculator.com/es/matematicas/residuo), [aritmética modular (PlanetCalc)](https://es.planetcalc.com/8326/).

## 2.6 Inverso modular

> [!definition] Inverso módulo $n$
> $$b \cdot b^{-1} \equiv 1 \pmod n$$
> En palabras: el inverso de $b$ es el número que, multiplicado por $b$, da resto 1. Es lo que permite «dividir» en aritmética modular y, por tanto, **deshacer** una multiplicación (descifrar).
> **Existe si y solo si $\text{mcd}(b, n) = 1$** ([[MATEMATICA_MODULAR.pdf]]).

> [!example] Ejemplos de la diapositiva 20
> - $3 \cdot 5 = 15 = 2 \cdot 7 + 1 \equiv 1 \pmod 7$ → el inverso de 3 módulo 7 es 5.
> - $23 \cdot 167 = 3841 = 15 \cdot 256 + 1 \equiv 1 \pmod{256}$ → el inverso de 23 módulo 256 es 167. Es la «llave» que deshace el cifrado de §2.2.

Todos los inversos módulo 7 (como 7 es primo, todos menos el 0 tienen inverso):

| $b$ | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| $b^{-1}$ | 1 | 4 | 5 | 2 | 3 | 6 |
| Comprobación | $1$ | $8 \equiv 1$ | $15 \equiv 1$ | $8 \equiv 1$ | $15 \equiv 1$ | $36 \equiv 1$ |

## 2.7 Máximo común divisor y algoritmo de Euclides

> [!theorem] Teorema de Euclides (diapositiva 21)
> Sean $a, b, q, r \in \mathbb{Z}$ tales que $a = b \cdot q + r$. Entonces $\text{mcd}(a, b) = \text{mcd}(b, r)$.
> En palabras: el mcd de dos números es el mismo que el del menor y el resto de dividirlos. Repitiendo, los números bajan hasta que el resto es 0; **el último resto no nulo es el mcd**.

> [!example] $\text{mcd}(2756, 2621)$, diapositiva 22 completada
> | División | mcd |
> |---|---|
> | $2756 = 2621 \cdot 1 + 135$ | $\text{mcd}(2756, 2621) = 1$ |
> | $2621 = 135 \cdot 19 + 56$ | $\text{mcd}(2621, 135) = 1$ |
> | $135 = 56 \cdot 2 + 23$ | $\text{mcd}(135, 56) = 1$ |
> | $56 = 23 \cdot 2 + 10$ | $\text{mcd}(56, 23) = 1$ |
> | $23 = 10 \cdot 2 + 3$ | $\text{mcd}(23, 10) = 1$ |
> | $10 = 3 \cdot 3 + 1$ | $\text{mcd}(10, 3) = 1$ |
> | $3 = 1 \cdot 3 + 0$ | $\text{mcd}(3, 1) = 1$ |
>
> El último resto no nulo es **1**: 2756 y 2621 son **coprimos**. Por el teorema, todos los mcd de la columna son iguales, así que todos valen 1.
> Consecuencia: 2621 tiene inverso módulo 2756 *(ampliación: es 837)*.

> [!example] De dónde sale el 167: Euclides extendido *(ampliación, la ficha lo menciona sin desarrollarlo)*
> Divisiones: $256 = 23 \cdot 11 + 3$, $23 = 3 \cdot 7 + 2$, $3 = 2 \cdot 1 + 1$.
> Se despeja el 1 hacia atrás:
> $$1 = 3 - 2 = 3 - (23 - 3 \cdot 7) = 8 \cdot 3 - 23 = 8\,(256 - 23 \cdot 11) - 23 = 8 \cdot 256 - 89 \cdot 23$$
> Módulo 256 desaparece el término $8 \cdot 256$: $-89 \cdot 23 \equiv 1$. El inverso es $-89 \equiv -89 + 256 = 167$ ✓.

> [!warning] Imprecisión en [[MAXIMO_COMUN_DIVISOR.pdf]]
> Dice que el MCD se conoce «históricamente como máximo común denominador». Es un calco del inglés (*greatest common denominator*, que también aparece en la URL de la calculadora de clase). El nombre correcto es **máximo común divisor**: no tiene nada que ver con denominadores.

Calculadora: [mcd (Omnicalculator)](https://www.omnicalculator.com/math/greatest-common-denominator). Comprobación en Python: `math.gcd(2756, 2621)` → 1; `pow(23, -1, 256)` → 167.

## 2.8 La matemática de RSA

> [!info] Visto en la sesión 4
> Vídeos *The RSA Encryption Algorithm* (1 de 2, el cifrado; [2 de 2, generar las claves](https://www.youtube.com/watch?v=oOcTVTpUsPQ)). RSA mezcla una clave **pública** (para cifrar) y una **privada** (para descifrar). La profesora no pedirá cifrar ni descifrar con RSA, pero quiere que entendamos de forma simple la parte matemática. RSA se desarrolla en el **Tema 4**; aquí solo se conecta con §2.5–2.7. Estructura según [[ALGORITMO_RSA.pdf]].

```mermaid
flowchart TB
  subgraph B1["Receptor: genera las claves"]
    P["Elige primos p = 2, q = 7"] --> N["n = p·q = 14"]
    P --> F["φ(n) = (p−1)(q−1) = 6"]
    F --> E["e coprimo con 6 → e = 5"]
    E --> D["d inverso de e mod 6 → d = 11"]
  end
  E -.->|"publica el candado (e, n) = (5, 14)"| A1
  subgraph A["Emisor"]
    A1["M = 2 (letra B)"] --> A2["C = 2⁵ mod 14 = 4 (letra D)"]
  end
  A2 -->|criptograma C = 4| R1
  subgraph B2["Receptor: descifra con la llave privada (d, n) = (11, 14)"]
    R1["M = 4¹¹ mod 14 = 2 → B"]
  end
  D -.-> R1
```

**Generación de claves.**

| Paso | Fórmula | Ejemplo del vídeo | Se apoya en |
|---|---|---|---|
| 1. Dos primos | $p, q$ | $p = 2$, $q = 7$ | §2.3 (difícil de deshacer) |
| 2. Módulo | $n = p \cdot q$ | $n = 14$ | |
| 3. Función $\varphi$ | $\varphi(n) = (p-1)(q-1)$ | $\varphi(14) = 1 \cdot 6 = 6$ | |
| 4. Exponente público | $1 < e < \varphi(n)$, $\text{mcd}(e, \varphi(n)) = 1$ | $e = 5$ | §2.7 |
| 5. Exponente privado | $d \cdot e \equiv 1 \pmod{\varphi(n)}$ | $d = 11$, pues $55 = 9 \cdot 6 + 1$ | §2.6 |

- **Clave pública** (el «candado»): $(e, n) = (5, 14)$.
- **Clave privada** (la «llave»): $(d, n) = (11, 14)$, guardando en secreto también $p$ y $q$.

| Símbolo | Lectura |
|---|---|
| $\varphi(n)$ | «fi de $n$»: cuántos números entre 1 y $n$ son coprimos con $n$. Aquí: 1, 3, 5, 9, 11, 13 → 6 |
| $e$ | exponente de cifrado (*encryption*) |
| $d$ | exponente de descifrado (*decryption*) |

**Cifrado.** $C = M^e \bmod n$
En palabras: el mensaje (un número menor que $n$) se eleva a $e$ y se reduce módulo $n$.
Ejemplo: $M = 2$ («B», con A = 1). $2^5 = 32 = 2 \cdot 14 + 4$ → $C = 4$ («D»).

**Descifrado.** $M = C^d \bmod n$
Ejemplo: $4^{11} \bmod 14$. A mano, sin calcular $4^{11} = 4\,194\,304$, se van reduciendo potencias:
$4^2 = 16 \equiv 2$; $4^4 = (4^2)^2 \equiv 2^2 = 4$; $4^8 = (4^4)^2 \equiv 4^2 \equiv 2$.
$4^{11} = 4^8 \cdot 4^2 \cdot 4^1 \equiv 2 \cdot 2 \cdot 4 = 16 \equiv 2$ → $M = 2$ = «B» ✓.

> [!warning] Corrección de los apuntes sobre el vídeo
> Apuntaste: «texto claro a la quinta en mod 14 que da como resultado un módulo diferente en mod 14». Lo correcto: el texto claro (un **número**) se eleva a la quinta y se calcula el **resto módulo 14**. El resultado es **otro número de $\mathbb{Z}_{14}$**, no «un módulo diferente»: el módulo es siempre el mismo, $n = 14$, tanto para cifrar como para descifrar. Lo que cambia entre cifrar y descifrar es el **exponente** (5 frente a 11).

> [!tip] Curiosidad del ejemplo
> Con $\varphi = 6$, también $d = 5$ cumple $5 \cdot 5 = 25 \equiv 1 \pmod 6$. Si se usara, la llave privada sería **igual** que el candado público. Por eso el vídeo elige el siguiente valor válido, $d = 11$. Con primos reales (de cientos de cifras) esto no pasa.

**Fundamento.** Exponenciación modular: elevar a $e$ y luego a $d$ devuelve el número original porque $e \cdot d \equiv 1 \pmod{\varphi(n)}$ *(ampliación: es el teorema de Euler, se verá en el Tema 4)*.

**Seguridad.** Quien conozca $p$ y $q$ calcula $\varphi(n)$ y de ahí $d$. Con $n = 14$ es inmediato ($14 = 2 \cdot 7$), pero con $n$ de 2048 bits factorizar es inviable: el problema difícil de §2.3. Ver [[ALGORITMO_RSA.pdf]].

### La amenaza cuántica, el algoritmo de Shor

[[ALGORITMO_RSA.pdf]] avisa de que un ordenador cuántico suficientemente potente podría romper RSA, porque existen algoritmos cuánticos que **factorizan** números grandes de forma eficiente. Ese algoritmo es el de **Shor** (1994).

Noticia de clase: la empresa Alice & Bob [estima](https://alice-bob.com/blog/compiling-shors-algorithm-on-cat-qubits-22-593-qubits-to-break-rsa-2048-in-3-14-days/) que, con sus *cat qubits*, bastarían **22 593 qúbits físicos durante unos 3,14 días** para romper RSA-2048. En 2023 estimaba 350 000 y en 2024, menos de 100 000.

![[cripto-t2-shor-rsa2048.png]]

**Lectura de la gráfica.** Cada punto es una estimación publicada: en horizontal, los qúbits físicos necesarios; en vertical, el tiempo de cálculo. Los dos ejes son **logarítmicos** (cada marca multiplica por 10). Las estimaciones antiguas (Jones 2010, Fowler 2012) están abajo a la derecha, con cientos de millones de qúbits; las recientes se acercan a la esquina inferior izquierda, con menos qúbits y menos tiempo. La tendencia es clara: **cada año hace falta una máquina más pequeña**.

> [!warning] Matices
> - Son **estimaciones teóricas**. El cálculo de Alice & Bob supone qúbits cuyo error de tipo *bit-flip* dura unos 100 años, y los mejores resultados preliminares rondan una hora. La propia empresa dice que una máquina así **no estará disponible en varios años**.
> - Corrección de los apuntes: los ordenadores cuánticos **no buscan primos** más rápido. Encontrar primos grandes ya es fácil con un ordenador normal (§2.11). Lo que hace Shor es lo **difícil**: dado $n = p \cdot q$, recuperar $p$ y $q$. Por eso amenaza a RSA.
> - Por eso existe la criptografía **post-cuántica**, que se verá con el Tema 6 ([[CRIPTOGRAFIA_CUANTICA.pdf]]).

> [!example] Compruébalo en Python *(ampliación)*
> ```python
> n, e, d = 14, 5, 11
> print(pow(2, e, n))        # 4  (cifrar)
> print(pow(4, d, n))        # 2  (descifrar)
> print(all(pow(pow(m, e, n), d, n) == m for m in range(n)))   # True
> ```

## 2.9 Cifrado de Vigenère

**Intuición.** El César usa **una sola** rueda: todas las letras se desplazan lo mismo. Vigenère usa **varias ruedas que se van turnando**, y una palabra clave dice cuánto gira cada una. Por eso:

| | César | Vigenère |
|---|---|---|
| Tipo | **Monoalfabético**: un único alfabeto de sustitución | **Polialfabético**: tantos alfabetos como letras distintas tenga la clave |
| Una misma letra clara… | …siempre da la misma letra cifrada | …puede dar letras distintas según su posición |
| Clave | Un número $k$ | Una palabra |
| Análisis de frecuencias simple | Funciona | No funciona directamente |

Fuente: [[CIFRADO_VIGENERE.pdf]]. Lo importante, como dijo la profesora, es **tener la palabra clave**, porque indica las rotaciones que hay que dar.

### Generación de clave, cifrado y descifrado

1. **Clave:** una palabra, por ejemplo LIMÓN. Se repite hasta cubrir el mensaje.
2. **Cifrado:** cada letra se desplaza tantas posiciones como vale la letra de la clave que tiene debajo.
3. **Descifrado:** se resta el mismo desplazamiento.

$$C_i = (M_i + K_{i \bmod m}) \bmod N \qquad M_i = (C_i - K_{i \bmod m}) \bmod N$$

En palabras: la letra $i$ del mensaje se suma (o se resta, para descifrar) con la letra de la clave que le toca, y se reduce módulo el tamaño del alfabeto. Es un César distinto para cada posición.

| Símbolo | Lectura |
|---|---|
| $M_i$, $C_i$ | posición de la letra $i$ del mensaje claro y del cifrado (A = 0) |
| $K_j$ | posición de la letra $j$ de la clave |
| $m$ | longitud de la clave |
| $i \bmod m$ | qué letra de la clave toca: la clave «da la vuelta» cada $m$ letras |
| $N$ | tamaño del alfabeto: **27** en español (con Ñ), **26** en inglés |

Alfabeto español, posiciones:

| A | B | C | D | E | F | G | H | I | J | K | L | M | N | Ñ | O | P | Q | R | S | T | U | V | W | X | Y | Z |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 |

### El Excel de la profesora

![[cripto-t2-vigenere-excel-2.png]]

La tabla de la izquierda es la **tabla de Vigenère**: cada fila es el alfabeto desplazado una posición más. Para cifrar se busca la columna de la letra clara y la fila de la letra de la clave; la letra cifrada está en el cruce.

> [!example] BUENAS NOCHES con la clave LIMÓN (alfabeto español, $N = 27$)
> | | B | U | E | N | A | S | N | O | C | H | E | S |
> |---|---|---|---|---|---|---|---|---|---|---|---|---|
> | $M_i$ | 1 | 21 | 4 | 13 | 0 | 19 | 13 | 15 | 2 | 7 | 4 | 19 |
> | Clave | L | I | M | O | N | L | I | M | O | N | L | I |
> | $K$ | 11 | 8 | 12 | 15 | 13 | 11 | 8 | 12 | 15 | 13 | 11 | 8 |
> | Suma | 12 | 29 | 16 | 28 | 13 | 30 | 21 | 27 | 17 | 20 | 15 | 27 |
> | mod 27 | 12 | 2 | 16 | 1 | 13 | 3 | 21 | 0 | 17 | 20 | 15 | 0 |
> | $C$ | **M** | **C** | **P** | **B** | **N** | **D** | **U** | **A** | **Q** | **T** | **O** | **A** |
>
> Resultado: **MCPBNDUAQTOA**. Las tres primeras, M C P, coinciden con la fila «Mensaje cifrado» del Excel.
> Fíjate: las dos **E** dan **P** y **O**, y las dos **S** dan **D** y **A**. Eso es lo polialfabético.
> Descifrar la 8.ª letra: $A - M = 0 - 12 = -12 \equiv -12 + 27 = 15$ → **O** ✓.

> [!warning] Cuidado con el tamaño del alfabeto
> ![[cripto-t2-vigenere-excel-1.png]]
> En el Excel hay dos bloques de rotaciones para la misma clave: `11 8 12 15 13 11` y `11 8 12 14 13 11`. El primero usa las posiciones del **alfabeto español** (O = 15, porque la Ñ ocupa el 14); el segundo, las del **inglés** (O = 14). Con el alfabeto inglés el resultado es otro: **MCQBNDVAQUPA**. Emisor y receptor tienen que usar el mismo alfabeto, o el descifrado sale mal a partir de la primera O.

En Python *(ampliación)*. Programarlo es algo más complejo que usar el Excel, pero es la fórmula de arriba:

```python
A = "ABCDEFGHIJKLMNÑOPQRSTUVWXYZ"          # 27 letras

def vigenere(texto, clave, signo=+1):       # signo=+1 cifra, -1 descifra
    return ''.join(A[(A.index(c) + signo * A.index(clave[i % len(clave)])) % len(A)]
                   for i, c in enumerate(texto))

c = vigenere("BUENASNOCHES", "LIMON")
print(c, vigenere(c, "LIMON", -1))          # MCPBNDUAQTOA BUENASNOCHES
```

Herramientas: [PlanetCalc, cifrado de Vigenère](https://es.planetcalc.com/2468/) · [recurso de la Junta de Andalucía](https://edea.juntadeandalucia.es/bancorecursos/file/861144ef-7413-4512-9eea-7fe25098db20/1/CDI_1BAC_REA02_V01.zip/42_cifrado_de_vigenre.html).

### Fundamento y seguridad

**Fundamento.** Es suma módulo $N$ posición a posición: $m$ cifrados César intercalados.

**Seguridad.** Se consideró «indescifrable» (*le chiffre indéchiffrable*), pero tiene dos debilidades ([[CIFRADO_VIGENERE.pdf]]):

1. **La clave se repite.** Si un mismo trozo del mensaje cae en la misma posición de la clave, se cifra igual. Las **distancias** entre repeticiones del criptograma son múltiplos de la longitud de la clave, y su **mcd** (§2.7) da la longitud probable. *(Ampliación: es el método de Kasiski, 1863. Ejemplo: repeticiones a distancias 12, 18 y 30 → $\text{mcd} = 6$ → clave de 6 letras, o de 2 o 3.)*
2. **Análisis de frecuencias por bloques.** Conocida la longitud $m$, se separan las letras en $m$ grupos (las que usaron la 1.ª letra de la clave, la 2.ª…). Cada grupo es un César y se rompe por frecuencias.

> [!warning] Corrección: «cuantas más rotaciones, más difícil de descifrar»
> Lo que dificulta el ataque es una **clave larga que no se repita**, no el número de rotaciones en sí. Con una clave corta, los métodos anteriores la rompen aunque cada letra gire mucho.
> Caso extremo *(ampliación)*: si la clave es **aleatoria, tan larga como el mensaje y se usa una sola vez**, ya no hay repeticiones que explotar. Es la **libreta de un solo uso** (cifrado de Vernam), que tiene seguridad perfecta. Su versión en bits usa XOR ([[FUNCIONES_XOR_XNOR.pdf]]).

### Fuerza bruta en Python, el reto «Vinegar»

![[cripto-c04-vigenere-hammond.png]]

Vídeo de clase: John Hammond, [*Brute-forcing Vigenère Cipher | "Vinegar" TJCTF 2018*](https://www.youtube.com/watch?v=jSUfz67w-ZA). El nombre del reto es un juego de palabras: *vinegar* (vinagre) suena parecido a Vigenère, que es como se escribe.

- El alfabeto del reto son las minúsculas **más los dígitos**: `string.lowercase + string.digits`, 36 símbolos, así que se trabaja **módulo 36**.
- `itertools.cycle(key)` repite la clave indefinidamente; es el $K_{i \bmod m}$ de la fórmula.
- La fuerza bruta prueba claves candidatas y se queda con la que produce algo con sentido, por ejemplo el formato de la *flag*.
- El código es de **Python 2** (`string.lowercase`, `cycler.next()`). En Python 3 sería `string.ascii_lowercase` y `next(cycler)`.

## 2.10 Rosicrucian, sustitución con símbolos

Variante del cifrado **pigpen** («masónico»). Se usa una sola rejilla de 3×3 con **tres letras por celda**:

| | Izquierda | Centro | Derecha |
|---|---|---|---|
| **Arriba** | ABC (`┘`) | DEF (`⊔`) | GHI (`└`) |
| **Medio** | JKL (`⊐`) | MNO (`□`) | PQR (`⊏`) |
| **Abajo** | STU (`┐`) | VWX (`⊓`) | YZ (`┌`) |

- **La forma** dice la celda: se dibujan las líneas que rodean la celda en la rejilla. La del centro está cerrada (□); la de la esquina superior izquierda solo tiene línea a la derecha y abajo (┘).
- **El punto** dice la letra dentro de la celda: a la **izquierda** la 1.ª, en el **centro** la 2.ª, a la **derecha** la 3.ª. Ejemplo: □ con el punto a la derecha = O.
- **La última celda** solo tiene dos letras (26 = 8 · 3 + 2). En el reto de clase, la **Z** lleva el punto a la **derecha**: lo confirma que el mensaje descifrado tiene sentido.

> [!warning] No es la única rejilla
> Hay variantes: el pigpen clásico usa dos rejillas y dos aspas con o sin punto, y otras versiones ponen de 1 a 3 puntos en vez de cambiar su posición. Si una lectura no da nada coherente, prueba otra convención antes que otro cifrado.

**Seguridad.** Es una **sustitución monoalfabética**: cada letra siempre da el mismo símbolo, así que cae con análisis de frecuencias ([[S01 - Tutoría inicial|Gold-Bug, S01]]). Además, la rejilla es conocida, de modo que en la práctica funciona más como una **codificación** que como un cifrado ([[Cifrar vs hashear vs codificar]]).

Reto de clase (Rosicrucian + Vigenère), con pistas graduales: [[Cripto-Ejercicios-Rosicrucian]].

## 2.11 ¿Cuántos números primos hay?

RSA necesita primos grandes, así que la pregunta importa: ¿se pueden acabar? Vídeo de clase: [*How many prime numbers exist? (Euclid's proof)*](https://www.youtube.com/watch?v=r3TLz2V36W4).

> [!theorem] Teorema de Euclides (infinitud de los primos)
> Existen infinitos números primos.

**Demostración** (por reducción al absurdo):

1. Supongamos que hay un número finito de primos: $p_1, p_2, \dots, p_k$.
2. Construimos $N = p_1 \cdot p_2 \cdots p_k + 1$.
3. Al dividir $N$ entre cualquier $p_i$, el resto es 1: $N \equiv 1 \pmod{p_i}$ (§2.5). Así que **ningún** $p_i$ divide a $N$.
4. Pero $N > 1$, así que tiene al menos un factor primo. Ese primo no está en la lista: **contradicción**.

En palabras: cualquier lista finita de primos «se queda corta», porque el producto de todos más 1 tiene un factor primo nuevo.

> [!warning] Corrección: la fórmula no fabrica primos
> En los apuntes quedó que «este mismo ejercicio sirve para calcular otros primos». Solo en parte: $N$ tiene un factor primo **nuevo**, pero **$N$ no tiene por qué ser primo**.
>
> | Primos de la lista | $N = \text{producto} + 1$ | ¿Primo? |
> |---|---|---|
> | 2 | 3 | Sí |
> | 2, 3 | 7 | Sí |
> | 2, 3, 5 | 31 | Sí |
> | 2, 3, 5, 7 | 211 | Sí |
> | 2, 3, 5, 7, 11 | 2311 | Sí |
> | 2, 3, 5, 7, 11, 13 | 30 031 | **No**: $30\,031 = 59 \cdot 509$ |
>
> Los primos nuevos que aparecen (59 y 509) no estaban en la lista, como garantiza la demostración, pero el propio 30 031 es compuesto.

> [!info] Cómo se consiguen los primos de RSA *(ampliación)*
> Se elige un número impar grande **al azar** ([[NUMEROS_ALEATORIOS.pdf]]) y se comprueba si es primo con un **test de primalidad** (por ejemplo, Miller-Rabin), que es rápido. Hay muchos: cerca de $x$, aproximadamente 1 de cada $\ln x$ números es primo. Para números de 1024 bits, $\ln 2^{1024} \approx 710$, así que hay que probar unos 355 impares de media. **Encontrar primos es fácil; lo difícil es factorizar su producto** (§2.3, §2.8).

## Autoevaluación

> [!question] 1. Calcula $3 - 5 \pmod 7$ y $6 \cdot 6 \pmod 7$.
> > [!tip]- Respuesta
> > $3 - 5 = -2 \equiv -2 + 7 = 5$. $6 \cdot 6 = 36 = 5 \cdot 7 + 1 \equiv 1$, así que 6 es su propio inverso módulo 7.

> [!question] 2. ¿Tiene inverso 4 módulo 256? ¿Y 25?
> > [!tip]- Respuesta
> > 4 no: $\text{mcd}(4, 256) = 4 \neq 1$. 25 sí: es impar y 256 solo tiene el factor primo 2, así que $\text{mcd}(25, 256) = 1$.

> [!question] 3. Con el cifrado de §2.2, ¿qué número cifrado le corresponde a la letra «a» (97)?
> > [!tip]- Respuesta
> > $23 \cdot 97 = 2231 = 8 \cdot 256 + 183$ → $C = 183$.

> [!question] 4. Calcula $\text{mcd}(84, 36)$ con Euclides.
> > [!tip]- Respuesta
> > $84 = 36 \cdot 2 + 12$; $36 = 12 \cdot 3 + 0$ → mcd $= 12$.

> [!question] 5. Con la clave pública $(5, 14)$, cifra $M = 3$. Con la privada $(11, 14)$, comprueba que vuelves a 3.
> > [!tip]- Respuesta
> > $3^5 = 243 = 17 \cdot 14 + 5$ → $C = 5$.
> > $5^{11} \bmod 14$: $5^2 = 25 \equiv 11$; $5^4 \equiv 11^2 = 121 \equiv 9$; $5^8 \equiv 81 \equiv 11$. Entonces $5^{11} = 5^8 \cdot 5^2 \cdot 5 \equiv 11 \cdot 11 \cdot 5 = 605 = 43 \cdot 14 + 3$ → $M = 3$ ✓.

> [!question] 6. ¿Por qué en criptografía no se trabaja con números decimales?
> > [!tip]- Respuesta
> > Porque el ordenador los representa de forma aproximada y aparecen errores de redondeo. Para descifrar hay que recuperar el mensaje **exacto**; con enteros y aritmética modular los resultados son exactos y siempre están acotados.

> [!question] 7. Cifra «SOL» con Vigenère, clave «AB», alfabeto español.
> > [!tip]- Respuesta
> > Clave repetida: A B A → desplazamientos 0, 1, 0. S (19) + 0 = **S**; O (15) + 1 = 16 → **P**; L (11) + 0 = **L**. Resultado: **SPL**.

> [!question] 8. En un criptograma de Vigenère hay repeticiones a distancias 15, 25 y 35. ¿Qué longitud de clave es probable?
> > [!tip]- Respuesta
> > $\text{mcd}(15, 25, 35) = 5$: la clave tiene probablemente 5 letras (o 1, que sería un César).

> [!question] 9. ¿Qué letra es el símbolo ⊐ con el punto en el centro en el Rosicrucian?
> > [!tip]- Respuesta
> > ⊐ es la celda del medio a la izquierda (JKL). Punto en el centro → **K**.

> [!question] 10. ¿Por qué un ordenador cuántico amenaza a RSA, si encontrar primos ya es fácil?
> > [!tip]- Respuesta
> > Porque lo que protege RSA no es encontrar primos, sino que **factorizar** $n = p \cdot q$ es difícil. El algoritmo de Shor factoriza de forma eficiente; con $p$ y $q$ se calcula $\varphi(n)$ y la clave privada $d$.

## Enlaces

- Clases: [[Cripto-clase03]] · [[Cripto-clase04]]
- Ejercicios: [[Cripto-Ejercicios-Rosicrucian]]
- Conceptos: [[Alice y Bob]]
- Tema anterior: [[Cripto-Tema-1-Introduccion]] (sustitución, checksum, letra del DNI con módulo 23)
- Álgebra: [[Aritmética modular]]
- Material: [[SESION_03.pdf]] · [[CODIGO_ASCII.pdf]] · [[NUMEROS BINARIOS.pdf]] · [[MATEMATICA_MODULAR.pdf]] · [[MAXIMO_COMUN_DIVISOR.pdf]] · [[CIFRADO_CESAR.pdf]] · [[CIFRADO_VIGENERE.pdf]] · [[ALGORITMO_RSA.pdf]] · [[ascii_python.txt]]
- Vídeos: [RSA 2/2, generar las claves](https://www.youtube.com/watch?v=oOcTVTpUsPQ) · [Vigenère por fuerza bruta (John Hammond)](https://www.youtube.com/watch?v=jSUfz67w-ZA) · [Demostración de Euclides](https://www.youtube.com/watch?v=r3TLz2V36W4)
- Herramientas: [Omnicalculator, resto](https://www.omnicalculator.com/es/matematicas/residuo) · [PlanetCalc](https://es.planetcalc.com/8326/) · [Omnicalculator, mcd](https://www.omnicalculator.com/math/greatest-common-denominator) · [Traductor binario](https://www.traductorbinario.com/) · [Suma binaria](https://www.calcuvio.com/suma-binaria)
