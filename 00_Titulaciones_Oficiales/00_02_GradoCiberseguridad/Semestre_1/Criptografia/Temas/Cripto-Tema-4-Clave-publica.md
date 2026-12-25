---
asignatura: Criptografía (11GCIB)
tipo: tema
tema: 4
apartado: "4 Criptografía de clave pública"
sesiones: ["[[Cripto-clase07]]"]
material: ["[[CRIPTOGRAFIA_ASIMETRICA.pdf]]", "[[PROTOCOLO_DIFFIE_HELLMAN.pdf]]", "[[ALGORITMO_RSA.pdf]]", "[[CRIPTOGRAFIA_CURVA_ELIPTICA.pdf]]", "[[MATEMATICA_MODULAR.pdf]]"]
estado: parcial
tags: [criptografia, tema4, asimetrica, diffie-hellman, rsa, curvas-elipticas, ecc, ecdsa, poscuantica]
---

# Tema 4 · Criptografía de clave pública

> [!info] Fuentes y estado
> **Estado: parcial.** La [[Cripto-clase07]] abrió el tema: cifrado asimétrico, Diffie-Hellman, RSA frente a curvas elípticas y criptografía poscuántica en el navegador. Se completará con las siguientes sesiones.
> Fuentes: las fichas del proyecto ([[CRIPTOGRAFIA_ASIMETRICA.pdf]], [[PROTOCOLO_DIFFIE_HELLMAN.pdf]], [[ALGORITMO_RSA.pdf]], [[CRIPTOGRAFIA_CURVA_ELIPTICA.pdf]]), el artículo de [IBM](https://www.ibm.com/es-es/think/topics/asymmetric-encryption) y el de [ciberseguridad.com sobre Diffie-Hellman](https://ciberseguridad.com/guias/recursos/intercambio-claves-diffie-hellman/).
> Lo que no está en el material va marcado **(ampliación)**. La numeración 4.x es provisional, hasta ver el plan de estudios.
> **Las matemáticas básicas no se repiten aquí**: restos y congruencias → [[Aritmética modular]] · inversos y Euclides → [[Cripto-Tema-2-Fundamentos-matematicos]] (§2.5–2.7) · RSA con números pequeños → §2.8 del mismo tema · cuerpos finitos → [[Cuerpos finitos]].

## 4.1 Intuición, el problema de la clave compartida

En el [[Cripto-Tema-3-Clave-privada]] los dos extremos usaban **la misma clave**. Eso es rápido (AES), pero deja una pregunta incómoda: **¿cómo se pasan esa clave** dos personas que nunca se han visto y solo hablan por un canal que todo el mundo puede escuchar?

> [!example] Analogía del buzón
> Un buzón de correos tiene una **ranura pública**: cualquiera echa una carta. Pero solo el cartero con **la llave** (privada) abre el buzón y saca las cartas. La ranura es la clave pública; la llave del cartero, la privada. Saber cómo es la ranura no te da la llave.

La **criptografía asimétrica** (de **clave pública**) resuelve el problema: cada persona tiene un **par de claves** relacionadas matemáticamente.

| | Clave **pública** | Clave **privada** |
|---|---|---|
| Quién la conoce | Todo el mundo | Solo su dueño |
| Para qué sirve (cifrar) | **Cifrar** un mensaje para su dueño | **Descifrarlo** |
| Para qué sirve (firmar) | **Verificar** una firma | **Firmar** |

> [!definition] Cifrado asimétrico
> Sistema con dos claves $(K_{pub}, K_{priv})$, donde $K_{priv}$ no se puede deducir de $K_{pub}$ en un tiempo razonable. Si Alice quiere escribir a Bob: $C = E_{K_{pub}^{Bob}}(M)$ y $M = D_{K_{priv}^{Bob}}(C)$. Fuente: [[CRIPTOGRAFIA_ASIMETRICA.pdf]].
> *Lectura*: lo que cifra la clave pública solo lo abre la privada de la **misma pareja**.

```mermaid
sequenceDiagram
    participant A as Alice
    participant B as Bob
    B->>A: clave pública de Bob (canal abierto)
    A->>B: C = cifrar(M, pública de Bob)
    Note over B: M = descifrar(C, privada de Bob)
```

### Lo que ofrece y lo que cuesta
La ficha del proyecto resume tres **funciones**: **intercambio seguro de claves**, **firma digital** y **autenticación**. A cambio: es **más lenta** que la simétrica y necesita **claves más largas**. Por eso en la práctica se usan **juntas** (esquema **híbrido**):

```mermaid
flowchart LR
    A["Asimétrica<br/>(RSA, ECDH...)"] -->|"acuerda"| K["Clave de sesión<br/>(simétrica)"]
    K -->|"cifra rápido"| D["Datos<br/>(AES)"]
```

Es lo que hace **HTTPS/TLS** → [[HTTPS y certificados]].

> [!warning] Cifrar con la pública no autentica
> Cualquiera conoce tu clave pública, así que cualquiera puede **escribirte** cifrado. Cifrar no demuestra **quién** envía. Para eso está la **firma** (§4.6 y [[Cripto-Tema-5-Hash-y-firma-digital]]).

## 4.2 Funciones unidireccionales

Toda la seguridad se apoya en una idea: operaciones **fáciles en un sentido y prácticamente imposibles en el contrario**.

> [!definition] Función unidireccional (*one-way*)
> $f$ es unidireccional si calcular $y=f(x)$ es **fácil** pero, dado $y$, encontrar $x$ es **inviable** con los medios actuales. (Una variante, la de **trampa**, es difícil de invertir salvo que se conozca un secreto: es lo que usa RSA.)

**Analogía de clase (mezclar pintura).** Mezclar dos colores es fácil; **separar** la mezcla en los colores originales, imposible. Diffie-Hellman usa exactamente esa idea: cada uno mezcla su color **secreto** con el color **público**, se intercambian las mezclas y cada uno añade su secreto.

![[cripto-c07-funcion-unidireccional-pintura.png]]
*Diapositiva de clase: mezclar es FÁCIL, separar es DIFÍCIL.*

**Versión matemática (la de la diapositiva).** Con módulo 17 y base 3:

$$3^{29} \bmod 17 = 12 \quad(\text{fácil})\qquad 3^{?} \bmod 17 = 12 \quad(\text{difícil})$$

![[cripto-c07-funcion-unidireccional-modular.png]]

- Calcular $3^{29} \bmod 17$ se hace con la **exponenciación rápida** (§4.8) en pocos pasos.
- Al revés, hay que **probar exponentes** hasta que salga 12. Es el **logaritmo discreto**.

Tabla de $3^x \bmod 17$ (calculada con Python):

| $x$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $3^x \bmod 17$ | 3 | 9 | 10 | 13 | 5 | 15 | 11 | 16 | 14 | 8 | 7 | 4 | 12 | 2 | 6 | 1 |

Para $x=29$: como $3^{16}\equiv 1$, $3^{29}=3^{16}\cdot 3^{13}\equiv 3^{13}=12$ ✓. Y el exponente que da 12 es $x=13$ (o $13+16k$).

```graph
bounds: [0, 18, 17, -1]
elements:
  - type: point
    def: [1, 3]
  - type: point
    def: [2, 9]
  - type: point
    def: [3, 10]
  - type: point
    def: [4, 13]
  - type: point
    def: [5, 5]
  - type: point
    def: [6, 15]
  - type: point
    def: [7, 11]
  - type: point
    def: [8, 16]
  - type: point
    def: [9, 14]
  - type: point
    def: [10, 8]
  - type: point
    def: [11, 7]
  - type: point
    def: [12, 4]
  - type: point
    def: [13, 12]
    att:
      name: "x=13 → 12"
  - type: point
    def: [14, 2]
  - type: point
    def: [15, 6]
  - type: point
    def: [16, 1]
```

> [!tip] Lectura esperada
> Dieciséis puntos $(x,\ 3^x \bmod 17)$ **sin patrón visible**: suben y bajan sin orden aparente, y toman **todos** los valores de 1 a 16 una sola vez (3 es una **raíz primitiva** módulo 17). Con módulo 17 se invierte probando; con un primo de 2048 bits no hay forma práctica. Si el gráfico no se renderiza, usa la tabla de arriba.

> [!info] Tres problemas difíciles, tres familias
> | Problema | Sistemas |
> |---|---|
> | **Factorización** de enteros grandes | RSA |
> | **Logaritmo discreto** en $\mathbb{Z}_p^*$ | Diffie-Hellman, ElGamal, DSA |
> | **Logaritmo discreto en curvas elípticas** (ECDLP) | ECDH, ECDSA |
>
> Los tres caen ante un ordenador cuántico suficientemente potente (algoritmo de **Shor**) → [[Cripto-Tema-2-Fundamentos-matematicos]] (§2.8) y §4.9.

## 4.3 Intercambio de claves Diffie-Hellman

> [!definition] Diffie-Hellman (DH, 1976)
> Protocolo que permite a dos partes **acordar una clave secreta compartida** a través de un canal público, **sin haberse visto antes**. Lo propusieron Whitfield **Diffie** y Martin **Hellman** en 1976 y se considera el nacimiento de la criptografía de clave pública. Fuente: [[PROTOCOLO_DIFFIE_HELLMAN.pdf]].
> Importante: DH **no cifra mensajes**; solo **fabrica una clave** que luego usará AES u otro simétrico.

### Generación de claves (parámetros y secretos)
1. Se acuerdan **públicamente** un primo $p$ y una base $g$ (un *generador*).
2. Alice elige un secreto $a$; Bob, un secreto $b$. **Nunca** se envían.
3. Alice calcula $A = g^{a} \bmod p$ y Bob $B = g^{b} \bmod p$, y se los **intercambian**.

### Cifrado / obtención de la clave compartida
- Alice: $s = B^{a} \bmod p$.  Bob: $s = A^{b} \bmod p$.
- Coinciden porque $B^a = (g^b)^a = g^{ab} = (g^a)^b = A^b$ (módulo $p$).

### Descifrado
No hay descifrado propiamente dicho: el resultado $s$ **es** la clave (o se deriva de ella) para el cifrado simétrico posterior.

### Fundamento matemático
Calcular $g^a \bmod p$ es fácil; recuperar $a$ conociendo $g$, $p$ y $g^a$ es el **logaritmo discreto**, difícil para $p$ grande. Un espía ve $p, g, A, B$, pero para obtener $g^{ab}$ necesitaría $a$ o $b$.

### Ejemplo numérico 1, el del artículo de clase
Con $p=17$, $g=4$, $a=3$, $b=6$:

| Paso | Alice | Bob |
|---|---|---|
| Público | $p=17,\ g=4$ | $p=17,\ g=4$ |
| Secreto | $a=3$ | $b=6$ |
| Envía | $A=4^3 \bmod 17=64 \bmod 17=13$ | $B=4^6 \bmod 17=4096 \bmod 17=16$ |
| Calcula | $s=16^3 \bmod 17 = 4096 \bmod 17=16$ | $s=13^6 \bmod 17 = 4826809 \bmod 17=16$ |

Clave compartida: $s=16$. *(Comprobado con Python.)*

> [!warning] Coincidencia de números pequeños
> Aquí $B=s=16$. Es **casualidad** del ejemplo: $4$ tiene orden 4 módulo 17 (sus potencias son $4,16,13,1$), así que casi todo se repite. No ocurre en general. Mejor mirar el ejemplo 2.

### Ejemplo numérico 2 *(ampliación, otro caso para practicar)*
$p=17$, $g=3$ (raíz primitiva, ver tabla de §4.2), $a=5$, $b=11$:
- $A=3^5 \bmod 17=243 \bmod 17=5$ (en la tabla: $x=5$ → 5 ✓).
- $B=3^{11} \bmod 17=7$ (tabla: $x=11$ → 7 ✓).
- Alice: $7^5 \bmod 17=11$. Bob: $5^{11} \bmod 17=11$. **Clave: 11** ✓.

### Seguridad y ataques
- **Hombre en el medio (MITM)**: Mallory se interpone y hace un DH con Alice y otro con Bob. Ninguno lo nota. DH **solo** da una clave; **no dice con quién**. Solución: **autenticar** (certificados, firmas) → [[HTTPS y certificados]].
- **Primo mal elegido o pequeño** (*Logjam*, 2015 *(ampliación)*): se pueden precalcular logaritmos para primos comunes de 512 bits.
- Variantes del material: **DHE** (*efímero*: claves nuevas en cada sesión, da **secreto hacia adelante**, *forward secrecy*) y **ECDH** (sobre curvas elípticas, §4.5).
- Aplicaciones: TLS, VPN, mensajería segura.

> [!tip] Verlo con Python
> ```python
> p, g = 17, 4
> a, b = 3, 6
> A, B = pow(g, a, p), pow(g, b, p)
> print(A, B, pow(B, a, p), pow(A, b, p))   # 13 16 16 16
> ```
> `pow(base, exp, mod)` es la exponenciación modular rápida de §4.8.

## 4.4 RSA, el estándar de clave pública

> [!definition] RSA
> Sistema de clave pública cuya seguridad se basa en que **multiplicar** dos primos es fácil y **factorizar** el producto es difícil. Es el sistema de clave pública más extendido y sirve para **cifrar** y para **firmar**. Fuente: [[ALGORITMO_RSA.pdf]].

La **mecánica completa** (generación de $n$, $\varphi(n)$, $e$, $d$) ya está en [[Cripto-Tema-2-Fundamentos-matematicos]] §2.8. Aquí se resume con la estructura pedida.

| Fase | Qué se hace |
|---|---|
| **Generación de claves** | Elegir primos $p,q$; $n=pq$; $\varphi(n)=(p-1)(q-1)$; elegir $e$ con $\gcd(e,\varphi)=1$; $d=e^{-1} \bmod \varphi(n)$. **Pública**: $(n,e)$. **Privada**: $d$. |
| **Cifrado** | $C = M^{e} \bmod n$ |
| **Descifrado** | $M = C^{d} \bmod n$ |
| **Fundamento** | Euler: $M^{ed}\equiv M \pmod n$ porque $ed\equiv 1 \pmod{\varphi(n)}$. Difícil: obtener $d$ sin factorizar $n$. |
| **Seguridad** | Factorización; claves de **2048–3072 bits**; relleno (*padding*, OAEP) obligatorio; ataques por canal lateral; Shor. |

### Ejemplo numérico *(ampliación, caso distinto al del Tema 2)*
$p=5,\ q=11$ → $n=55$, $\varphi=40$. $e=7$ → $d=23$ (porque $7\cdot 23=161=4\cdot 40+1$ ✓).
- Cifrar $M=9$: $C = 9^7 \bmod 55 = 4$.
- Descifrar: $4^{23} \bmod 55 = 9$ ✓.

### RSA frente a curvas elípticas, lo que dijo la profesora
> [!info] Resumen de la clase
> - **RSA** es el **estándar** histórico de clave pública y el que más se ha usado para **cifrar** y **firmar**.
> - Las **curvas elípticas** se usan cada vez más para **intercambio de claves y firma**, y plataformas como **Bitcoin** las emplean.

> [!warning] Dos matices sobre lo anotado
> 1. **ECC no «cifra» directamente** como RSA. Lo habitual es usarla para **acordar claves** (ECDH) o **firmar** (ECDSA); el cifrado de datos lo hace luego un simétrico. Existen esquemas de cifrado con curvas (ECIES, *ampliación*), pero son híbridos.
> 2. En **Bitcoin** las curvas elípticas **firman** las transacciones (ECDSA con la curva **secp256k1**, y firmas Schnorr desde Taproot); **no** cifran los datos de los usuarios, que son públicos en la cadena. El **SHA-256** (hash) protege la minería y las direcciones → [[Cripto-Tema-5-Hash-y-firma-digital]].
>
> Además, «RSA es el estándar» hay que matizarlo: en **TLS 1.3** el intercambio de claves ya se hace con **(EC)DHE** (el cifrado de la clave con RSA se eliminó); RSA sigue muy presente en **certificados y firmas**.

## 4.5 Criptografía de curva elíptica (ECC)

> [!definition] ECC
> Criptografía de clave pública basada en las **curvas elípticas definidas sobre cuerpos finitos**. Ofrece la misma seguridad que RSA con **claves mucho más cortas**. Propuesta de forma independiente por Neal **Koblitz** y Victor **Miller** en **1985**. Fuente: [[CRIPTOGRAFIA_CURVA_ELIPTICA.pdf]].

### Intuición
Imagina una **mesa de billar** con forma de curva. Dados dos puntos de la curva, existe una forma de «sumarlos» para obtener un **tercer punto de la misma curva**. Si sumas un punto $G$ consigo mismo muchas veces, llegas a un punto $kG$. Calcular $kG$ es rápido; **averiguar $k$** sabiendo $G$ y $kG$ es imposible en la práctica. Es el mismo patrón de «fácil / difícil» de §4.2, pero con **puntos** en vez de **números**.

### Formalización
Una curva elíptica en forma de Weierstrass:

$$y^2 = x^3 + ax + b \qquad (4a^3+27b^2 \neq 0)$$

*Lectura*: todos los puntos $(x,y)$ que cumplen la ecuación, más un punto especial $\mathcal{O}$ («en el infinito») que hace de elemento neutro. La condición evita curvas con picos o cruces.

> [!definition] Suma de puntos (regla geométrica)
> Para sumar $P+Q$: se traza la **recta** que pasa por $P$ y $Q$; corta la curva en un **tercer punto** $R'$; $P+Q$ es el **simétrico** de $R'$ respecto al eje $x$, es decir, $(x_{R'},\ -y_{R'})$.
> Para $P+P=2P$: se usa la **tangente** en $P$.
> Con esta operación los puntos forman un **grupo abeliano** (lo dice la ficha del proyecto).

### Ejemplo sobre los reales, hecho a mano
Curva $y^2 = x^3 - x + 1$ ($a=-1$, $b=1$).
1. $P=(-1,1)$: $1^2=1$ y $(-1)^3-(-1)+1=1$ ✓. $Q=(0,1)$: $1=0-0+1$ ✓.
2. La recta por $P$ y $Q$ es $y=1$ (horizontal).
3. Cortes con la curva: $1 = x^3-x+1 \Rightarrow x^3-x=0 \Rightarrow x(x-1)(x+1)=0 \Rightarrow x=-1,\,0,\,1$. El tercer punto es $R'=(1,1)$.
4. $P+Q$ = simétrico de $R'$ = $(1,-1)$. Comprobación: $(-1)^2=1$ y $1-1+1=1$ ✓.

```graph
bounds: [-3, 5, 3.5, -5]
elements:
  - type: functiongraph
    def: ["f:sqrt(x**3-x+1)", -1.3247, 2.5]
  - type: functiongraph
    def: ["f:-sqrt(x**3-x+1)", -1.3247, 2.5]
  - type: line
    def: [[-3, 1], [3.5, 1]]
  - type: line
    def: [[1, -5], [1, 5]]
  - type: point
    def: [-1, 1]
    att:
      name: "P(-1, 1)"
  - type: point
    def: [0, 1]
    att:
      name: "Q(0, 1)"
  - type: point
    def: [1, 1]
    att:
      name: "R'(1, 1)"
  - type: point
    def: [1, -1]
    att:
      name: "P+Q (1, -1)"
```

> [!tip] Lectura esperada
> Una curva con un **bucle abierto a la derecha** (rama superior e inferior simétricas respecto al eje $x$, que empieza en $x\approx -1{,}32$, donde $x^3-x+1=0$). La **recta horizontal** $y=1$ corta la curva en tres puntos: $P(-1,1)$, $Q(0,1)$ y $R'(1,1)$. La **recta vertical** $x=1$ baja de $R'$ a su simétrico $P+Q=(1,-1)$, que también está en la curva. Si no se dibuja, la tabla del paso a paso lo explica igual.

### ECC en criptografía, sobre un cuerpo finito
Los gráficos de arriba son para **entender**. En criptografía la curva se define módulo un primo $p$:

$$y^2 \equiv x^3 + ax + b \pmod p$$

y los puntos pasan a ser **puntos sueltos** (sin curva continua). La suma se calcula con las mismas fórmulas, tomando restos. Para $P=(x_1,y_1)$, $Q=(x_2,y_2)$:

$$\lambda = \frac{y_2-y_1}{x_2-x_1}\ \ (P\neq Q),\qquad \lambda = \frac{3x_1^2+a}{2y_1}\ \ (P=Q)$$

$$x_3=\lambda^2-x_1-x_2,\qquad y_3=\lambda(x_1-x_3)-y_1 \quad (\bmod p)$$

*Lectura*: $\lambda$ es la **pendiente** de la recta y las dos últimas fórmulas dan el punto simétrico. Las divisiones se hacen con el **inverso modular** → [[Cripto-Tema-2-Fundamentos-matematicos]] §2.6.

**Ejemplo (verificado con Python).** Curva $y^2 = x^3 + 2x + 2 \pmod{17}$, punto base $G=(5,1)$.
- Tiene **18 puntos** + el punto del infinito = **19**, y $G$ genera todo el grupo: su **orden es 19**.
- Múltiplos de $G$:

| $k$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| $kG$ | (5,1) | (6,3) | (10,6) | (3,1) | (9,16) | (16,13) | (0,6) | (13,7) | (7,6) |

| $k$ | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 |
|---|---|---|---|---|---|---|---|---|---|
| $kG$ | (7,11) | (13,10) | (0,11) | (16,4) | (9,1) | (3,16) | (10,11) | (6,14) | (5,16) |

- Comprobación de $2G$ a mano (fórmula de la tangente, $a=2$): $\lambda=\dfrac{3\cdot 5^2+2}{2\cdot 1}=\dfrac{77}{2}$. Se **reduce primero**: $77\equiv 9 \pmod{17}$, y $2^{-1}\equiv 9$ (porque $2\cdot 9=18\equiv 1$). Entonces $\lambda\equiv 9\cdot 9=81\equiv 13$. Después $x_3=13^2-2\cdot 5=159\equiv 6$ y $y_3=13\,(5-6)-1=-14\equiv 3$. Resultado: $2G=(6,3)$ ✓ (coincide con la tabla).

### ECDH, Diffie-Hellman con curvas
Es DH cambiando «potencia» por «múltiplo de un punto».

| Fase | Qué se hace |
|---|---|
| **Generación de claves** | Parámetros públicos: curva y punto $G$ de orden $n$. Alice elige $a$ y publica $A=aG$. Bob elige $b$ y publica $B=bG$. |
| **Acuerdo** | Alice calcula $aB=abG$. Bob calcula $bA=abG$. Mismo punto. |
| **Clave** | Se usa (p. ej. la coordenada $x$) para derivar la clave simétrica. |
| **Fundamento** | ECDLP: dado $G$ y $kG$, hallar $k$ es inviable en curvas bien elegidas. |

**Ejemplo con la curva anterior** ($G=(5,1)$, orden 19): $a=3$ → $A=3G=(10,6)$; $b=7$ → $B=7G=(0,6)$. Alice: $3\cdot(0,6)=21G=2G=(6,3)$ (porque $21\equiv 2 \bmod 19$). Bob: $7\cdot(10,6)=21G=(6,3)$ ✓. **Secreto compartido: $(6,3)$.**

```graph
bounds: [-1, 18, 18, -1]
elements:
  - type: point
    def: [5, 1]
    att:
      name: "G"
  - type: point
    def: [6, 3]
    att:
      name: "2G"
  - type: point
    def: [10, 6]
    att:
      name: "A=3G"
  - type: point
    def: [3, 1]
  - type: point
    def: [9, 16]
  - type: point
    def: [16, 13]
  - type: point
    def: [0, 6]
    att:
      name: "B=7G"
  - type: point
    def: [13, 7]
  - type: point
    def: [7, 6]
  - type: point
    def: [7, 11]
  - type: point
    def: [13, 10]
  - type: point
    def: [0, 11]
  - type: point
    def: [16, 4]
  - type: point
    def: [9, 1]
  - type: point
    def: [3, 16]
  - type: point
    def: [10, 11]
  - type: point
    def: [6, 14]
  - type: point
    def: [5, 16]
```

> [!tip] Lectura esperada
> **18 puntos sueltos** en la cuadrícula $0\le x,y\le 16$, **simétricos respecto a $y=8{,}5$** (si $(x,y)$ está, $(x,17-y)$ también: es el «simétrico» de la suma, ahora módulo 17). No hay curva continua. Marcados: $G=(5,1)$, $2G=(6,3)$ (el secreto compartido), $A=3G=(10,6)$ y $B=7G=(0,6)$. El hecho de que los puntos parezcan **desordenados** es justo lo que oculta $k$.

### Seguridad y comparación de tamaños
- Se necesita una **curva bien escogida** (NIST P-256, Curve25519, secp256k1…), un buen generador aleatorio ([[Números aleatorios]]) y que **nunca se repita** el valor aleatorio en una firma ECDSA (si se repite, se filtra la clave privada).
- **Tamaños** (equivalencia de seguridad clásica; del [FAQ de DigiCert](https://www.digicert.com/faq/cryptography/what-is-elliptic-curve-cryptography) y de la ficha del proyecto):

| Seguridad (bits) | ECC | RSA |
|---|---|---|
| 128 | **256** bits | **3072** bits |
| 192 | **384** bits | **7680** bits |

*Lectura*: una clave ECC de 256 bits protege tanto como una RSA de 3072. Menos bytes que enviar y menos cómputo → **móviles, tarjetas, IoT**.

```graph
bounds: [0, 8500, 600, -500]
elements:
  - type: line
    def: [[0, 0], [256, 3072]]
  - type: line
    def: [[256, 3072], [384, 7680]]
  - type: point
    def: [256, 3072]
    att:
      name: "ECC 256 ≈ RSA 3072"
  - type: point
    def: [384, 7680]
    att:
      name: "ECC 384 ≈ RSA 7680"
```

> [!tip] Lectura esperada
> Eje $x$: bits de la clave ECC; eje $y$: bits de la RSA equivalente. Dos puntos unidos por una línea **muy empinada**: para **doblar** la seguridad hay que duplicar un poco la clave ECC (256→384), mientras que RSA necesita **más del doble** (3072→7680). *(Los tramos son una simplificación: la relación real no es una recta.)*

## 4.6 Firma digital, primera mirada

> [!definition] Firma digital con clave pública
> Se **invierte** el uso de las claves: el emisor **firma con su clave privada** y cualquiera **verifica con la pública**. Fuente: [[CRIPTOGRAFIA_ASIMETRICA.pdf]].
> En la práctica **no se firma el mensaje entero, sino su hash**. Ese es el tema de [[Cripto-Tema-5-Hash-y-firma-digital]].

Con RSA (mismo ejemplo $n=55$, $e=7$, $d=23$) y un «hash» de juguete $h=9$: firma $s=h^{d} \bmod n=9^{23} \bmod 55=14$; verificación $s^{e} \bmod n=14^7 \bmod 55=9=h$ ✓.

Firmas con curvas: **ECDSA** (Bitcoin, TLS, tarjetas) y **EdDSA / Ed25519** *(ampliación)*.

## 4.7 Criptografía poscuántica, lo que se ve en el navegador

La profesora mostró cómo **comprobar qué algoritmo usa una página**: en el navegador, **F12** (herramientas de desarrollador) → pestaña **Seguridad**.

![[cripto-c07-devtools-x25519mlkem768.png]]
*Chrome DevTools sobre google.com: protocolo QUIC, intercambio de claves **X25519MLKEM768**, cifrado **AES_128_GCM**, certificado emitido por «WE2».*

| Campo | Qué es |
|---|---|
| **QUIC** | Protocolo de transporte moderno que lleva TLS 1.3 integrado. |
| **X25519MLKEM768** | Intercambio de claves **híbrido**: **X25519** (curva elíptica, ECDH) **+ ML-KEM-768** (algoritmo **poscuántico**, estándar FIPS 203 *(ampliación)*). |
| **AES_128_GCM** | Cifrado simétrico de los datos. |
| **Certificado** | Identifica al servidor (autenticación; evita el MITM de §4.3). |

> [!info] ¿Por qué un híbrido?
> Si el ordenador cuántico llega, X25519 caerá; si ML-KEM tiene un fallo no descubierto, aún protegerá X25519. **Se necesitan romper los dos.** Además, hay un riesgo **«guardar ahora, descifrar después»** (*harvest now, decrypt later*): alguien puede grabar hoy tráfico cifrado y romperlo en el futuro. El tema cuántico se verá en el Tema 6.

![[cripto-c07-redeszone-navegadores-pqc.png]]
*Artículo de [RedesZone](https://www.redeszone.net/noticias/seguridad/comprobar-navegador-web-soporta-criptografia-poscuantica/): cómo comprobar si tu navegador soporta criptografía poscuántica.*

Idea clave: la parte **asimétrica** (acordar la clave) es lo que amenaza la cuántica; el **AES-128/256** de los datos se ve mucho menos afectado (Grover) *(ampliación)*.

## 4.8 Herramienta, exponenciación modular rápida

Para calcular $a^b \bmod n$ con $b$ enorme no se multiplica $b$ veces. Se usa **cuadrados repetidos** (*square-and-multiply*):

$$a^b \bmod n=\begin{cases}1 & b=0\\ (a^2)^{b/2} \bmod n & b\ \text{par}\\ a\cdot a^{b-1} \bmod n & b\ \text{impar}\end{cases}$$

*Lectura*: si el exponente es par, se eleva al cuadrado la base y se **divide** el exponente entre 2; si es impar, se saca un factor $a$. Así el número de pasos es del orden de $\log_2 b$.

![[cripto-c07-exponenciacion-rapida.png]]
*Algoritmo `a_to_the_b_mod_n` de la clase, que sigue esta recursión.*

**Ejemplo: $3^{29} \bmod 17$.** $29$ impar → $3\cdot 3^{28}$; $3^{28}=(9)^{14}$; $9^{14}=(81 \bmod 17=13)^{7}=13^7$; … al final sale **12** ✓ (verificado).

```python
def exp_mod(a, b, n):
    if b == 0:
        return 1
    if b % 2 == 0:
        return exp_mod(a * a % n, b // 2, n)
    return a * exp_mod(a, b - 1, n) % n

print(exp_mod(3, 29, 17))   # 12
```

## 4.9 Qué nos llevamos
- **Asimétrica** = par de claves + problema matemático difícil. Se usa para **acordar claves, firmar y autenticar**; los datos van con simétrica.
- **DH** acuerda una clave; **no autentica** (MITM) → se combina con certificados.
- **RSA** (factorización) es el estándar clásico; **ECC** (ECDLP) da lo mismo con claves mucho más cortas. Bitcoin usa ECC para **firmar**.
- Todo lo basado en factorización o logaritmo discreto **cae con Shor** → poscuántica ya desplegada (X25519MLKEM768).

## Autoevaluación
> [!question] 1. ¿Por qué DH, solo, es vulnerable a un hombre en el medio?

> [!question] 2. Con $p=17,\ g=3,\ a=4,\ b=9$, calcula la clave compartida.

> [!question] 3. ¿Qué dos cosas se hacen con ECC en Bitcoin y qué otra cosa (que no es ECC) protege la minería?

> [!question] 4. ¿Por qué se firma el hash y no el mensaje?

> [!solution]- Respuestas
> 1. Porque DH no identifica a los participantes: Mallory puede hacer un DH con cada uno y retransmitir. Hace falta **autenticación** (certificados, firmas).
> 2. $A=3^4=81 \bmod 17=13$; $B=3^9 \bmod 17=14$ (tabla); $s=B^a=14^4 \bmod 17$: $14^2=196\equiv 9$, $9^2=81\equiv 13$ → **13**. Comprobación: $A^b=13^9 \bmod 17=13$ también (porque $13=3^4$ y $3^{36}=3^{36 \bmod 16}=3^4$).
> 3. Generación de claves y **firma** de transacciones (ECDSA sobre secp256k1; Schnorr en Taproot). La minería y las direcciones usan **hash** (SHA-256, RIPEMD-160).
> 4. Porque la firma tendría el tamaño del mensaje, y las operaciones asimétricas son lentas. El hash es corto y de **tamaño fijo** → [[Cripto-Tema-5-Hash-y-firma-digital]].

## Enlaces
- [[Cripto-clase07]] · [[Cripto-Tema-5-Hash-y-firma-digital]] · [[Cripto-Tema-3-Clave-privada]] · [[Cripto-Tema-2-Fundamentos-matematicos]] · [[HTTPS y certificados]] · [[Alice y Bob]] · [[Números aleatorios]] · [[Test de primalidad y Miller-Rabin]]
- Álgebra y Lógica: [[Aritmética modular]] · [[Cuerpos finitos]]
- Material: [[CRIPTOGRAFIA_ASIMETRICA.pdf]] · [[PROTOCOLO_DIFFIE_HELLMAN.pdf]] · [[ALGORITMO_RSA.pdf]] · [[CRIPTOGRAFIA_CURVA_ELIPTICA.pdf]]
- Externos: [IBM, cifrado asimétrico](https://www.ibm.com/es-es/think/topics/asymmetric-encryption) · [Diffie-Hellman (ciberseguridad.com)](https://ciberseguridad.com/guias/recursos/intercambio-claves-diffie-hellman/) · [Vídeo Diffie-Hellman](https://www.youtube.com/watch?v=YEBfamv-_do) · [Vídeo curvas elípticas (Computerphile)](https://www.youtube.com/watch?v=NF1pwjL9-DE) · [DigiCert, ECC](https://www.digicert.com/faq/cryptography/what-is-elliptic-curve-cryptography) · [RedesZone, navegador poscuántico](https://www.redeszone.net/noticias/seguridad/comprobar-navegador-web-soporta-criptografia-poscuantica/)
