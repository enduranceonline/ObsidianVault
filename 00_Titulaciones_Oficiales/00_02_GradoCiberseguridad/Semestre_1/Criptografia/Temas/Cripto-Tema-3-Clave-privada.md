---
asignatura: Criptografía (11GCIB)
tipo: tema
tema: 3
apartado: "3 Criptografía de clave privada"
sesiones: ["[[Cripto-clase05]]", "[[Cripto-clase06]]"]
material: ["[[CRIPTOGRAFIA_SIMETRICA.pdf]]", "[[ALGORITMO_DES.pdf]]", "[[ALGORITMO_TRIPLE_DES.pdf]]", "[[ALGORITMO_AES.pdf]]", "[[FUNCIONES_XOR_XNOR.pdf]]", "[[NUMEROS_ALEATORIOS.pdf]]", "[[140sp2092.pdf]]"]
estado: parcial
tags: [criptografia, tema3, simetrica, xor, aes, des, modos-operacion, confusion-difusion, cifrado-flujo, vernam, chacha20]
---

# Tema 3 · Criptografía de clave privada

> [!info] Fuentes y estado
> **Estado: parcial.** La sesión 5 abrió el tema (tipos de cifrado, AES, modos, XOR) y la sesión 6 añadió el **cifrado de flujo** (§3.7). Se completará con las siguientes sesiones.
> Fuentes: el manual (fichas del proyecto, citadas en cada apartado), la clase 5, [INCIBE](https://www.incibe.es/ciudadania/blog/sabias-que-existen-distintos-tipos-de-cifrado-para-proteger-la-privacidad) e [IBM](https://www.ibm.com/es-es/think/topics/symmetric-encryption).
> Lo que no está en el material va marcado **(ampliación)**. La numeración 3.x es provisional, hasta ver el plan de estudios.

## 3.1 Tipos de cifrado, simétrico y asimétrico

**Intuición.** Dos formas de proteger una carta:
- **Simétrico** = una cerradura con **una sola llave**, que Alice y Bob se copian. Todo se basa en que nadie más tenga esa llave.
- **Asimétrico** = un **buzón**: cualquiera puede meter una carta por la ranura (**clave pública**), pero solo el dueño la abre con su llave (**clave privada**).

**Formalización.** Con $M$ el mensaje, $C$ el cifrado y $k$ la clave:

$$\text{Simétrico: } C = E_k(M), \qquad M = D_k(C)$$

$$\text{Asimétrico: } C = E_{pk_B}(M), \qquad M = D_{sk_B}(C)$$

| Símbolo | Se lee |
|---|---|
| $E_k$ | «cifrar con la clave $k$» |
| $D_k$ | «descifrar con la clave $k$» |
| $pk_B$, $sk_B$ | clave pública y clave privada de Bob |

En el asimétrico además se puede **firmar**: Alice firma con **su privada** y cualquiera verifica con **su pública**. Así se garantizan integridad, autenticación y no repudio.

![[cripto-c05-incibe-tipos.png]]

> [!warning] Errata en INCIBE
> INCIBE escribe que se certifica al emisor firmando con la clave privada «y verificando la identidad **del receptor** con la pública». Lo correcto es que **el receptor usa la pública del emisor** para verificar al emisor.

### Ventajas y desventajas (INCIBE)

| Criterio | Simétrico | Asimétrico |
|---|---|---|
| **Velocidad** | Mucho más rápido y ágil: ideal para grandes cantidades de datos | Mucho más lento: mala opción si importa el rendimiento |
| **Seguridad** | Comunicar la clave es la gran vulnerabilidad: hacen falta medios seguros para repartirla | Se puede entregar la clave pública sin riesgo; la privada no sale del usuario |
| **Número de claves** | Crece con el número de usuarios | Un par de claves por usuario |

> [!warning] «Menos seguro» no significa «algoritmo débil»
> IBM dice que el simétrico «es menos seguro», pero el problema es **distribuir y gestionar la clave** (quien la intercepte lo lee todo). El manual lo plantea igual: la seguridad depende **del secreto de la clave, no del algoritmo** ([[CRIPTOGRAFIA_SIMETRICA.pdf]], «Principio de funcionamiento»).

### Cuántas claves hacen falta

Si $n$ usuarios quieren hablar **de dos en dos** en privado con cifrado simétrico, cada pareja necesita su clave:

$$\binom{n}{2} = \frac{n(n-1)}{2} \quad\text{claves simétricas}, \qquad 2n \quad\text{claves asimétricas } (n \text{ pares}).$$

| $n$ | Simétricas $\frac{n(n-1)}{2}$ | Asimétricas $2n$ |
|---|---|---|
| 3 | 3 | 6 |
| 5 | 10 | 10 |
| 10 | 45 | 20 |
| 100 | 4 950 | 200 |
| 1 000 | 499 500 | 2 000 |

A partir de $n>5$ gana el asimétrico (comprobado: $\frac{n(n-1)}{2} > 2n \iff n>5$). Y de las $2n$ claves asimétricas, solo $n$ son **secretas**. *(La fórmula es ampliación: INCIBE solo lo dice con palabras.)*

### Ejemplo con lo aprendido: un esquema híbrido de juguete

Alice quiere mandar a Bob `HOLA` cifrado. Lo rápido es un **simétrico**; la clave se reparte con un **asimétrico**. Juego con números pequeños, **solo para ver la mecánica**:

1. Bob tiene el RSA de juguete del [[Cripto-Tema-2-Fundamentos-matematicos]]: $n=14$, $e=5$, $d=11$ (clave pública $(14,5)$, privada $d=11$).
2. Alice elige la **clave de sesión** $k=3$ (un desplazamiento del César) y la cifra con la pública de Bob:
$$c = k^e \bmod n = 3^5 \bmod 14 = 243 \bmod 14 = 5$$
3. Bob recupera la clave con su privada:
$$k = c^d \bmod n = 5^{11} \bmod 14 = 3$$
4. Con $k=3$ ya comparten clave simétrica: César de desplazamiento 3, `HOLA` → `KROD`.

(Comprobado: $243 = 17\cdot14 + 5$ y $5^{11} \equiv 3 \pmod{14}$.) Es el mismo esquema que usa **TLS**: asimétrico para acordar la clave y simétrico para los datos → [[HTTPS y certificados]].

> [!tip] Híbrido
> «La clave simétrica se intercambia con un mecanismo de clave pública y luego se emplea para cifrar el resto de la comunicación» ([[CRIPTOGRAFIA_SIMETRICA.pdf]], «Desafíos»). Ejemplos de IBM: navegadores y servidores, o *streaming* en directo.

## 3.2 Cifradores de bloque y de flujo, y la operación XOR

### Dos familias
Según el manual ([[CRIPTOGRAFIA_SIMETRICA.pdf]], «Tipos de cifradores simétricos»):

| | Bloque | Flujo |
|---|---|---|
| Qué hace | Procesa **bloques de tamaño fijo** (p. ej. 128 bits) | Cifra **bit a bit o byte a byte** combinando con una secuencia pseudoaleatoria |
| Ejemplos | AES, DES, 3DES, Twofish, Blowfish | RC4 (IBM) |
| Adecuado para | Grandes volúmenes de datos | Flujos continuos (tiempo real) |

*(ampliación)*: RC4 está hoy prohibido en TLS por inseguro; un flujo moderno es ChaCha20.

### XOR (OR exclusiva)
**Fórmula** ([[FUNCIONES_XOR_XNOR.pdf]]): XOR da 1 si los bits son **distintos** y 0 si son **iguales**; equivale a la **suma módulo 2**:

$$a \oplus b = (a+b) \bmod 2$$

**En palabras:** «sale 1 cuando hay diferencia». Propiedades que se usan en criptografía:
- Conmutativa y asociativa.
- **Elemento neutro**: $a\oplus 0 = a$.
- **Auto-inversa**: $a\oplus a = 0$, luego $(a \oplus k)\oplus k = a$.

| $a$ | $b$ | XOR $a\oplus b$ | XNOR (igualdad) |
|---|---|---|---|
| 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

**XNOR** es el complemento de XOR: da 1 cuando los bits son **iguales** (equivalencia lógica). Conexión con Lógica: $a\oplus b = (a\lor b)\land\lnot(a\land b)$.

### Cifrado XOR (generación de claves, cifrado, descifrado)

| Fase | Qué se hace |
|---|---|
| **Clave** | Una cadena de bits $K$ (secreta, compartida) |
| **Cifrar** | $C = M \oplus K$ |
| **Descifrar** | $M = C \oplus K$, por la propiedad auto-inversa |
| **Fundamento** | XOR es la suma en $\mathbb{Z}_2$; invertible y muy rápida |
| **Seguridad** | Depende de la clave: ver abajo |

**Ejemplo de 4 bits (el del vídeo):**

| | bits |
|---|---|
| Texto claro $M$ | `1010` |
| Clave $K$ | `1100` |
| Cifrado $C = M\oplus K$ | `0110` |
| Descifrado $C\oplus K$ | `1010` ✓ |

![[cripto-c05-confusion-xor.png]]

**Ejemplo con una letra (ASCII, [[Cripto-Tema-2-Fundamentos-matematicos]]):** `H` = `0x48` = `01001000`. Con $K=$ `0x5A` = `01011010`:

$$01001000 \oplus 01011010 = 00010010 = \texttt{0x12}$$

y al descifrar, `0x12` $\oplus$ `0x5A` = `0x48` = `H` ✓.

> [!warning] Seguridad del cifrado XOR
> - Si la clave es **corta y se repite**, es un Vigenère binario y se rompe igual (→ [[Cripto-Tema-2-Fundamentos-matematicos]]).
> - Si conoces un trozo de texto claro y su cifrado, **la clave sale directamente**: $K = M\oplus C$.
> - Si la clave es **aleatoria, tan larga como el mensaje y se usa una sola vez**, es la **libreta de un solo uso** (*one-time pad*): seguridad perfecta. Pero repartir esa clave es el problema.
> - Con $K$ = todo ceros no se cifra nada ($a\oplus 0=a$).

> [!todo] Ejercicios cortos tipo examen (XOR/XNOR)
> La profesora no preguntará por los símbolos, pero sí por resultados de ejercicios cortos. Practica así:
> 1. $1101 \oplus 1011$ y el XNOR de los mismos bits.
> 2. Si $C = 0110$ y $K = 1100$, ¿cuánto vale $M$?
> 3. ¿Qué vale $(1010 \oplus 0110)\oplus 0110$?
>
> > [!solution]- Soluciones
> > 1. XOR $=0110$; XNOR = el complemento bit a bit $=1001$.
> > 2. $M = C\oplus K = 0110\oplus1100 = 1010$.
> > 3. $1010$ (la clave se cancela, auto-inversa).

## 3.3 Confusión y difusión

**Intuición.** Imagina batir un batido: **confusión** = que no se pueda deducir la **receta** (la clave) del resultado; **difusión** = que un solo ingrediente cambiado (un bit del mensaje) altere **todo** el batido.

**Definiciones** *(las ideas son de Shannon, 1949, ampliación; el manual solo dice que AES ofrece «alta difusión y confusión»)*:

| Propiedad | Qué exige | Contra qué protege |
|---|---|---|
| **Confusión** | La relación entre la **clave** y el cifrado debe ser lo más **compleja** posible (cada bit del cifrado depende de muchos bits de la clave, de forma no lineal) | Deducir la clave a partir de textos claro/cifrado |
| **Difusión** | Cada bit del **texto claro** debe influir en **muchos bits del cifrado** (*efecto avalancha*): se «reparten» las estadísticas del mensaje | El análisis de frecuencias |

**Ejemplo con el XOR** (el del vídeo de la clase): en $1010\oplus1100=0110$ **cada bit del cifrado depende de un único bit de la clave** y de un único bit del texto → **poca confusión y nada de difusión**. Comprobación: cambiar un bit del claro (`1010` → `1011`) cambia **un solo** bit del cifrado (`0110` → `0111`).

| Sistema | Confusión | Difusión |
|---|---|---|
| Transposición (anagramas, escítala) *(ampliación)* | no (las letras no cambian) | solo mueve posiciones |
| Sustitución monoalfabética (César) | algo | **ninguna**: una letra cambia solo una letra; se mantienen las frecuencias |
| XOR con clave corta | poca | ninguna |
| **AES** | **SubBytes** | **ShiftRows + MixColumns** *(ampliación: reparto por operaciones)* |

**Experimento (Python, pycryptodome).** Cambiamos **1 bit** del claro con AES-128 y contamos cuántos bits cambian del cifrado de 128:

```python
from Crypto.Cipher import AES
key = bytes(range(16))
p1 = bytearray(b"HOLA MUNDO 12345")
c1 = AES.new(key, AES.MODE_ECB).encrypt(bytes(p1))
p1[0] ^= 1                      # cambiamos 1 bit del claro
c2 = AES.new(key, AES.MODE_ECB).encrypt(bytes(p1))
print(bin(int.from_bytes(c1,'big') ^ int.from_bytes(c2,'big')).count("1"))
```

Resultado: **74 de 128 bits** distintos (lo esperable es ≈ 64, la mitad). **Comprobado** al ejecutarlo.

> [!tip] Pregunta de cuestionario (C2 P3)
> «Para que el cifrado AES sea seguro, debemos conseguir generar **confusión y difusión**» → **Verdadero**. → [[Cripto-Ejercicios-Cuestionarios#C2 · Seguridad, FIPS y AES]].

## 3.4 Cronología de los algoritmos simétricos

| Algoritmo | Año / origen | Bloque | Clave | Estructura | Estado |
|---|---|---|---|---|---|
| **DES** | años 70; estándar de EE. UU. en **1977** | 64 bits | **56** efectivos (64 con paridad) | Feistel, 16 rondas | Roto por fuerza bruta (**1998**); sustituido |
| **3DES** | años 90, solución transitoria | 64 bits | 2 o 3 claves DES (**168** nominales, menos efectivos) | DES aplicado 3 veces (EDE) | Cifrar prohibido por NIST desde 31-12-2023 |
| **AES** (Rijndael) | concurso desde **1997**; estándar en **2001** | **128** bits | **128, 192, 256** | Red de sustitución-permutación, 10/12/14 rondas | Estándar actual |
| **Twofish** | finalista del concurso AES (Schneier) | 128 bits | 128, 192, 256 | Feistel, 16 rondas | Seguro, poco usado |
| **Blowfish** | Schneier *(ampliación: 1993)* | **64** bits | de 32 a **448** | Feistel, 16 rondas | Sustituido por AES/Twofish |

Fuentes: [[ALGORITMO_DES.pdf]], [[ALGORITMO_TRIPLE_DES.pdf]], [[ALGORITMO_AES.pdf]]; Twofish y Blowfish, IBM y GeeksforGeeks (texto de la clase). La fecha del concurso AES viene de la descripción del vídeo de la clase.

**Estructura de Feistel** ([[ALGORITMO_DES.pdf]]): se parte el bloque en dos mitades $L,R$; en cada ronda $L_{i+1}=R_i$ y $R_{i+1}=L_i\oplus F(R_i,k_i)$. Ventaja: **descifrar es lo mismo** con las subclaves **al revés**.

> [!warning] Matices y erratas
> - **3DES**: el manual dice que en 2017 NIST empezó a recomendar retirarlo. NIST lo declaró **no permitido para cifrar desde el 31-12-2023** y retiró la norma SP 800-67 el 1-1-2024 (descifrar sigue valiendo). *(ampliación, fuente NIST)*
> - **Bloques de 64 bits** (DES, 3DES, Blowfish): tras cifrar unos $2^{32}$ bloques (≈ 32 GB) empiezan a coincidir cifrados y se puede atacar (*Sweet32*). Por eso AES usa 128. *(ampliación)*
> - **Erratas en los textos de la clase**: el artículo de GeeksforGeeks (Twofish) termina con una frase confusa sobre «Cabinet Systems Act», cuando el diseño es de Bruce Schneier y su equipo en *Counterpane Systems* (lo dice el propio texto al principio). IBM escribe «Advanced Standard» en vez de *Advanced Encryption Standard*.

## 3.5 AES

> [!definition] AES
> **Advanced Encryption Standard**: cifrador **simétrico de bloque** de **128 bits**, con clave de **128, 192 o 256 bits**, basado en el algoritmo **Rijndael** (Daemen y Rijmen); estándar del gobierno de EE. UU. desde **2001** ([[ALGORITMO_AES.pdf]]).

![[cripto-c05-aes-general.png]]

| Fase | Qué se hace |
|---|---|
| **Generación de claves** | Un algoritmo de **expansión de clave** produce las subclaves $K_0, K_1,\dots,K_{N_r}$: una para la etapa inicial y una por ronda, es decir $N_r+1$ subclaves de 128 bits |
| **Cifrado** | El bloque se organiza en una **matriz 4×4 de bytes**. Etapa inicial: `AddRoundKey` con $K_0$. Después, $N_r-1$ rondas completas y una **última ronda sin MixColumns** |
| **Descifrado** | Las operaciones inversas en orden inverso, con las subclaves al revés |
| **Fundamento matemático** | Operaciones sobre bytes en un **cuerpo finito** $GF(2^8)$ → [[Cuerpos finitos]] y [[Aritmética modular]] |
| **Seguridad** | Sin ataques prácticos conocidos con claves completas; la fuerza bruta es inviable |

**Rondas según la clave:**

| Clave | Rondas $N_r$ | Subclaves de 128 bits ($N_r+1$) |
|---|---|---|
| 128 | 10 | 11 |
| 192 | 12 | 13 |
| 256 | 14 | 15 |

**Una ronda** (imagen de la clase):

![[cripto-c05-aes-ronda.png]]

| Operación | Qué hace | Aporta |
|---|---|---|
| `SubBytes` | Sustituye cada byte con una tabla fija (**S-box**), no lineal | **Confusión** |
| `ShiftRows` | Desplaza cíclicamente las filas de la matriz | **Difusión** |
| `MixColumns` | Combina linealmente los 4 bytes de cada columna | **Difusión** |
| `AddRoundKey` | XOR del bloque con la subclave de la ronda | **Entra la clave** |

*(El reparto confusión/difusión por operación es ampliación; el manual solo dice que la base matemática da «alta difusión y confusión».)*

> [!example] Lo único que se puede hacer a mano: `AddRoundKey`
> Es un XOR byte a byte. Con un byte del estado `0x48` y de la subclave `0x5A`: $0x48\oplus0x5A=0x12$ (el cálculo de 3.2). El resto del AES se comprueba con código.

**Seguridad.**
- Probar todas las claves de 128 bits son $2^{128}$ intentos.
- Un ordenador **cuántico** podría reducir la seguridad efectiva; alargar la clave (**AES-256**) lo compensa ([[ALGORITMO_AES.pdf]], «Consideraciones futuras»).
- Más peligrosa que el algoritmo es la **mala implementación** y la **gestión de claves**.

> [!tip] Herramienta
> CyberChef (*AES Encrypt* / *AES Decrypt*) o Python:
> ```python
> from Crypto.Cipher import AES
> from Crypto.Random import get_random_bytes
> k = get_random_bytes(16)                 # clave de 128 bits
> c = AES.new(k, AES.MODE_CBC).encrypt(b"HOLA MUNDO 12345!")  # 16 bytes
> ```

## 3.6 Modos de operación

**El problema.** AES cifra **un** bloque de 128 bits. Un archivo tiene miles. El **modo de operación** define **cómo se encadenan los bloques**.

**Fórmulas** ($M_i$ bloque $i$ de texto claro, $C_i$ el cifrado, $E_k$ el cifrador de bloque, $IV$ vector de inicialización):

| Modo | Cifrado | Descifrado |
|---|---|---|
| **ECB** | $C_i = E_k(M_i)$ | $M_i = D_k(C_i)$ |
| **CBC** | $C_i = E_k(M_i \oplus C_{i-1})$, con $C_0 = IV$ | $M_i = D_k(C_i)\oplus C_{i-1}$ |
| **CTR** | $C_i = M_i \oplus E_k(\text{nonce}+i)$ | $M_i = C_i \oplus E_k(\text{nonce}+i)$ |

**En palabras.** ECB cifra cada bloque por su cuenta. CBC mezcla cada bloque con el cifrado anterior. CTR no cifra el mensaje: cifra un **contador** y usa el resultado como **clave de flujo**; por eso el descifrado es **la misma operación** y no necesita $D_k$.

![[cripto-c05-ecb-cbc.png]]
![[cripto-c05-ctr.png]]

Los otros dos modos del PDF de Samsung son **CFB** y **OFB** ([[140sp2092.pdf]], §2.2); funcionan también como cifrado de flujo *(el detalle es ampliación)*.

### Ejemplo numérico (verificado a mano y con código)

Cifrador de bloque **de juguete** de 4 bits, $E_k(x)=(3x+5) \bmod 16$ con $k=5$ (descifra con $D_k(y)=11\,(y-5)\bmod 16$, porque $3\cdot 11=33\equiv1 \pmod{16}$). **No es seguro, solo sirve para ver la mecánica.** Mensaje de 4 bloques, con el primero **repetido**:

| | $M_1$ | $M_2$ | $M_3$ | $M_4$ |
|---|---|---|---|---|
| Claro (decimal) | 10 | 10 | 7 | 10 |
| Claro (binario) | `1010` | `1010` | `0111` | `1010` |

**ECB:** $E(10)=35\bmod16=3$, $E(7)=26\bmod16=10$ → cifrado **3, 3, 10, 3**. *Los bloques iguales dan cifrados iguales: se ve el patrón.*

**CBC** con $IV=6$:
- $C_1=E(10\oplus6)=E(12)=41\bmod16=9$
- $C_2=E(10\oplus9)=E(3)=14$
- $C_3=E(7\oplus14)=E(9)=32\bmod16=0$
- $C_4=E(10\oplus0)=E(10)=3$

→ cifrado **9, 14, 0, 3**: los dos primeros bloques iguales **ya no coinciden**.

**CTR** con $\text{nonce}=4$ (contadores $5,6,7,8$):
- Claves de flujo: $E(5)=4$, $E(6)=7$, $E(7)=10$, $E(8)=13$.
- $C=10\oplus4,\ 10\oplus7,\ 7\oplus10,\ 10\oplus13 = $ **14, 13, 13, 7**.
- Descifrar: repetir el XOR con el mismo flujo → 10, 10, 7, 10 ✓.

### Comparación y seguridad

| | ECB | CBC | CTR |
|---|---|---|---|
| Bloques iguales → cifrados iguales | **Sí** | No | No |
| Hace falta | clave | clave + **IV** | clave + **nonce** |
| Se puede paralelizar | sí | cifrar no, descifrar sí | **sí** |
| Relleno (*padding*) | sí | sí | **no** |
| Descifrado = operación inversa | $D_k$ | $D_k$ | **igual que cifrar** |

> [!warning] Seguridad
> - **ECB filtra patrones**: es el famoso «pingüino cifrado» *(ampliación)*. **No usar** para datos reales.
> - **CBC**: el IV debe ser **impredecible**; no hace falta que sea secreto. *(ampliación)*
> - **CTR**: **nunca repetir el nonce con la misma clave**. Si se repite, $C_1\oplus C_2 = M_1\oplus M_2$ y se filtra el texto *(ampliación)*.
> - Estos modos dan **confidencialidad, no integridad**: en CTR, cambiar un bit del cifrado cambia ese mismo bit del claro. Por eso en la práctica se usa **GCM** (CTR + autenticación): es el `AES_256_GCM` de la captura de HTTPS → [[HTTPS y certificados]]. *(ampliación)*

> [!todo] Imagen
> Busca «ECB penguin Tux encrypted» y guárdala como `cripto-t3-ecb-pinguino.png`.

## 3.7 Cifrado de flujo, Vernam y ChaCha20

**Intuición.** El cifrado de bloque trocea el mensaje. El de **flujo** se parece a **envolver con una tira de papel de regalo que mide justo lo que el mensaje**: se fabrica una **secuencia de clave** (*keystream*) y se **suma bit a bit** (XOR) con el mensaje. Quien tenga la misma tira, la «quita» con otro XOR.

**Formalización.** Con $s_i$ el $i$-ésimo bit (o byte) de la secuencia de clave:

$$C_i = M_i \oplus s_i, \qquad M_i = C_i \oplus s_i$$

En palabras: cifrar y descifrar es **la misma operación**, porque $(M\oplus s)\oplus s = M$ ([[FUNCIONES_XOR_XNOR.pdf]]). Lo que distingue unos cifrados de flujo de otros es **cómo se fabrica $s$**.

| Símbolo | Se lee |
|---|---|
| $M_i$, $C_i$ | bit (o byte) $i$ del mensaje y del cifrado |
| $s_i$ | bit (o byte) $i$ de la secuencia de clave |
| $\oplus$ | XOR (suma módulo 2) |

Según el manual, los cifradores de flujo «generan una secuencia **pseudoaleatoria** que se combina con el texto en claro» y sirven para **flujos continuos** ([[CRIPTOGRAFIA_SIMETRICA.pdf]]).

### Vernam o libreta de un solo uso (*one-time pad*)

| Fase | Qué se hace |
|---|---|
| **Clave** | Bits **verdaderamente aleatorios**, **tan largos como el mensaje**, secretos y compartidos de antemano |
| **Cifrar** | $C = M \oplus K$ |
| **Descifrar** | $M = C \oplus K$ |
| **Fundamento** | El XOR con una clave uniforme e independiente hace que **todo texto claro del mismo tamaño sea igual de probable** dado $C$ |
| **Seguridad** | **Secreto perfecto**: ni con potencia infinita se obtiene información, **si la clave se usa una sola vez** |

**Ejemplo del vídeo (AQA):** palabra `Dave`, libreta `#9[G`. Se pasa cada carácter a ASCII ([[CODIGO_ASCII.pdf]]) y se hace XOR bit a bit:

| Carácter | ASCII (binario) | Libreta | ASCII (binario) | XOR | Resultado |
|---|---|---|---|---|---|
| `D` | `01000100` | `#` | `00100011` | `01100111` | `g` |
| `a` | `01100001` | `9` | `00111001` | `01011000` | `X` |
| `v` | `01110110` | `[` | `01011011` | `00101101` | `-` |
| `e` | `01100101` | `G` | `01000111` | `00100010` | `"` |

Cifrado: **`gX-"`**. Al hacer XOR con `#9[G` se recupera `Dave` (**comprobado con Python**).

![[cripto-c06-vernam-xor.png]]

**¿Por qué «nunca se usa»?** Telefónica Tech señala dos inconvenientes:
1. **Generar** la clave: hay que recurrir a procesos **físicos** aleatorios (hoy ganan tracción los generadores cuánticos) → [[Números aleatorios]].
2. **Repartir** la clave: es **tan larga como el mensaje**; si no puedes llevársela de forma segura al destinatario, no sirve. Y guardar un secreto para siempre exige guardar la clave para siempre.

> [!warning] Usarla dos veces la destruye
> Si cifras dos mensajes con la **misma** libreta, $C_1 \oplus C_2 = M_1 \oplus M_2$: **la clave desaparece de la ecuación** y se filtra información.
> Ejemplo (con `ATACAR` y `RETIRO`, libreta de 6 bytes): $C_1\oplus C_2 = $ `13 11 15 0a 13 1d`, que es **igual** a `ATACAR` $\oplus$ `RETIRO`. Si el atacante **adivina** que el primer mensaje es `ATACAR`, obtiene `RETIRO` con un XOR. *(Comprobado con Python.)*

### ¿Qué cambia al usar pseudoaleatorios?
La profesora insistió: los ordenadores generan números **pseudoaleatorios**. Consecuencias:
- En la práctica la clave son **256 bits** que se **estiran** con un algoritmo hasta producir gigabytes de $s_i$. Por eso **no** hay secreto perfecto: hay seguridad **computacional** (romperlo es inviable, no imposible).
- **Si el generador es predecible o la semilla se adivina, se rompe todo** ([[NUMEROS_ALEATORIOS.pdf]]).
- Hay que **no repetir nunca** el par (clave, *nonce*): sería el error de la libreta usada dos veces.

### ChaCha20

> [!definition] ChaCha20
> Cifrador de flujo **simétrico**, diseñado por **Daniel J. Bernstein** como mejora de **Salsa20**. Clave de **256 bits**, *nonce* (número usado una vez) y **contador de bloque**; produce bloques de **512 bits** de secuencia de clave con **sumas, XOR y rotaciones** en **20 rondas** ([Proton](https://proton.me/es-es/learn/encryption/glossary/chacha20)).

| Fase | Qué se hace |
|---|---|
| **Generación de claves** | Se elige una clave de **256 bits** (secreta) y un **nonce** distinto para cada mensaje |
| **Cifrado** | Para el bloque $j$ se calcula un bloque de **64 bytes** de secuencia de clave a partir de (clave, nonce, $j$) y se hace XOR con 64 bytes del mensaje |
| **Descifrado** | Igual: mismo XOR con la misma secuencia |
| **Fundamento** | Operaciones **ARX**: **A**dd (suma módulo $2^{32}$), **R**otate, **X**OR. Sin tablas de sustitución |
| **Seguridad** | Sin ataques prácticos conocidos si el *nonce* **no se repite** |

![[cripto-c06-chacha-ksg.png]]

**El bloque de 512 bits.** El estado es una **matriz de 4×4 palabras de 32 bits** ($16\cdot32=512$ bits). Según el estándar (RFC 8439, *ampliación*) contiene: 4 constantes (`expand 32-byte k`), 8 palabras de clave, 1 de contador y 3 de *nonce*. El vídeo lo presenta con un contador y un *nonce* de otro tamaño: existen variantes.

![[cripto-c06-chacha-matriz.png]]

**Una ronda de ChaCha** se compone de «cuartos de ronda» (*quarter rounds*) sobre cuatro palabras $a,b,c,d$. Con $\lll$ = rotar a la izquierda:

$$\begin{aligned}
a &\leftarrow a+b, & d &\leftarrow (d\oplus a)\lll 16,\
c &\leftarrow c+d, & b &\leftarrow (b\oplus c)\lll 12,\
a &\leftarrow a+b, & d &\leftarrow (d\oplus a)\lll 8,\
c &\leftarrow c+d, & b &\leftarrow (b\oplus c)\lll 7.
\end{aligned}$$

Las rotaciones **16, 12, 8, 7** son las del diagrama del vídeo:

![[cripto-c06-chacha-quarter-round.png]]

Las 20 rondas son **10 pares**: una sobre las **columnas** de la matriz y otra sobre las **diagonales**. Al final se **suma** el estado inicial al resultado para obtener el bloque de secuencia.

> [!example] Verificación (lo único razonable de hacer con código)
> Con $a=\texttt{0x11111111}$, $b=\texttt{0x01020304}$, $c=\texttt{0x9b8d6f43}$, $d=\texttt{0x01234567}$, un cuarto de ronda da $a=\texttt{0xea2a92f4}$, $b=\texttt{0xcb1cf8ce}$, $c=\texttt{0x4581472e}$, $d=\texttt{0x5881c4bb}$: son los valores del estándar RFC 8439 (§2.1.1). Mi implementación en Python **coincide con ellos** y cifra igual que `pycryptodome` en un mensaje de 95 bytes.

> [!tip] Herramienta
> ```python
> from Crypto.Cipher import ChaCha20
> from Crypto.Random import get_random_bytes
> key = get_random_bytes(32)                # 256 bits
> c = ChaCha20.new(key=key)                 # genera un nonce
> ct, nonce = c.encrypt(b"HOLA"), c.nonce
> print(ChaCha20.new(key=key, nonce=nonce).decrypt(ct))   # b'HOLA'
> ```
> Cambia el `nonce` al descifrar y saldrá basura.

**ChaCha20 frente a AES** (Proton):

| | ChaCha20 | AES |
|---|---|---|
| Tipo | **Flujo** | **Bloque** (128 bits) |
| Operaciones | Sumas, XOR, rotaciones | Sustitución y permutación |
| Clave | 256 bits | 128, 192, 256 |
| CPU **sin** aceleración AES | Muy rápido | Más lento |
| CPU **con** aceleración AES (AES-NI) | Suele perder | Muy rápido |
| Modo autenticado típico | **ChaCha20-Poly1305** | AES-GCM |
| Usos | Móviles y dispositivos pequeños, **WireGuard**, TLS 1.3, SSH | TLS, discos, empresa |

> [!warning] Relación con lo anterior
> - **CTR** (§3.6) convierte un cifrador de bloque en uno de flujo: cifra un contador y hace XOR. ChaCha20 hace lo mismo, pero su «cifrador del contador» está diseñado desde cero para este fin (**no es un cifrado de bloque**, como dice el subtítulo del vídeo).
> - El *nonce* de ChaCha20 y el de CTR tienen **la misma regla de oro**: no repetirlo con la misma clave.
> - El manual cita el flujo como RC4. Hoy se descarta RC4 y se prefiere ChaCha20 *(ampliación)*.

### Resumen: Vernam frente a ChaCha20

| | Vernam | ChaCha20 |
|---|---|---|
| Clave | Tan larga como el mensaje | 256 bits (+ nonce) |
| Aleatoriedad | **Verdadera** | **Pseudoaleatoria** |
| Seguridad | **Perfecta** | **Computacional** |
| Práctica | Casi nunca | Muy usada |

Más sobre por qué envejecen los algoritmos → [[Envejecimiento de los algoritmos]].

## 3.8 Números aleatorios
Las claves, los IV, los nonce y las secuencias de clave necesitan **aleatoriedad de calidad**: un fallo ahí «puede invalidar por completo la seguridad» aunque el algoritmo sea sólido ([[NUMEROS_ALEATORIOS.pdf]]). Detalle en [[Números aleatorios]].

## 3.9 Validación de módulos criptográficos
Cómo se certifica que un módulo implementa bien AES, SHA, RSA, etc. (FIPS 140-2, CMVP) → [[FIPS 140-2 y CMVP]].

## 3.10 Comprueba que lo has entendido

1. ¿Por qué el cifrado simétrico **no** basta por sí solo en Internet y qué se hace para repartir la clave?
2. Con 20 personas que quieren comunicarse de dos en dos, ¿cuántas claves simétricas hacen falta?
3. En $C=M\oplus K$, ¿qué ocurre si cifras dos mensajes distintos con la **misma** $K$ y los restas?
4. ¿Qué propiedad falla en ECB y por qué se ve en una imagen?
5. En CTR, ¿por qué no hace falta la función de **descifrado** del cifrador de bloque?
6. ¿Por qué Vernam tiene secreto perfecto y ChaCha20 no, aunque ambos hacen XOR con una secuencia?
7. Con `ATACAR` y `RETIRO` cifrados con la misma libreta, ¿qué obtiene un atacante al hacer XOR de los dos cifrados?

> [!solution]- Respuestas
> 1. Porque ambos deben conocer la clave de antemano. Se usa **cifrado asimétrico** (RSA, Diffie-Hellman) para acordarla y después simétrico para los datos.
> 2. $\frac{20\cdot19}{2}=190$ (frente a 40 claves asimétricas).
> 3. $C_1\oplus C_2 = M_1\oplus M_2$: la clave se cancela y se filtra información del texto.
> 4. La **difusión** entre bloques: bloques iguales producen cifrados iguales y se conservan las formas de la imagen.
> 5. Porque solo se **cifra** el contador; el mensaje se combina con XOR, que es su propia inversa.
> 6. Vernam usa una clave **verdaderamente aleatoria, tan larga como el mensaje y de un solo uso**; ChaCha20 **estira** 256 bits con un generador pseudoaleatorio, así que su seguridad es **computacional**.
> 7. $M_1\oplus M_2$: la clave se cancela. Con una palabra probable de uno, sale la del otro.

## Enlaces
- [[Cripto-clase05]] · [[Cripto-clase06]] · [[HTTPS y certificados]] · [[FIPS 140-2 y CMVP]] · [[Números aleatorios]] · [[Envejecimiento de los algoritmos]] · [[Cripto-Ejercicios-Cuestionarios]]
- Relacionados: [[Cripto-Tema-2-Fundamentos-matematicos]] (Vigenère, RSA de juguete, ASCII) · [[Cripto-Tema-1-Introduccion]] · [[Alice y Bob]] · [[Cifrar vs hashear vs codificar]]
- Álgebra y Lógica: [[Aritmética modular]] · [[Cuerpos finitos]]
- Material: [[CRIPTOGRAFIA_SIMETRICA.pdf]] · [[ALGORITMO_DES.pdf]] · [[ALGORITMO_TRIPLE_DES.pdf]] · [[ALGORITMO_AES.pdf]] · [[FUNCIONES_XOR_XNOR.pdf]] · [[140sp2092.pdf]]
