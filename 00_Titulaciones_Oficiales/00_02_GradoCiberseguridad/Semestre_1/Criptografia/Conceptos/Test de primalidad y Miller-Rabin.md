---
asignatura: Criptografía (11GCIB)
tipo: concepto
origen: "[[Cripto-clase07]]"
tags: [criptografia, conceptos, primos, fermat, miller-rabin, rsa, aritmetica-modular]
---

# Test de primalidad y Miller-Rabin

> [!info] Para qué sirve
> RSA ([[Cripto-Tema-4-Clave-publica]] §4.4) necesita **primos de cientos de cifras**. Hay que poder **comprobar** que un número enorme es primo sin factorizarlo. La clase de la [[Cripto-clase07]] fue de lo simple a lo que se usa de verdad. Base: [[Aritmética modular]] y [[Cripto-Tema-2-Fundamentos-matematicos]] §2.5–2.11.

## Intuición
Probar si 43 es primo es fácil: se mira si algún número lo divide. Para un número de 600 cifras eso es imposible. Hace falta una **prueba indirecta**: una propiedad que **todos los primos cumplen** y que casi ningún compuesto cumple. Es como un control de aduana: no abre todas las maletas, pero deja pasar solo lo que cumple una regla.

## 1. División por tanteo (*trial division*)
Se prueba a dividir $n$ entre $2,3,4,\ldots$ y se **para al llegar a $\sqrt n$**, porque si $n=a\cdot b$ uno de los dos factores es $\le\sqrt n$.

![[cripto-c07-primo-43.png]]
*43/6, 43/7, 43/8: los cocientes ya son menores que el divisor, y no hay divisor exacto → «43 es primo».*

**Comprobado:** $\sqrt{43}\approx 6{,}56$; basta probar $2,3,4,5,6$ y ninguno divide a 43 → **primo**.
Es **exponencial en el número de cifras**, inútil para números grandes.

## 2. Test de Fermat

> [!theorem] Pequeño teorema de Fermat
> Si $p$ es primo y $p\nmid a$, entonces
> $$a^{p-1}\equiv 1 \pmod p$$
> *Lectura*: al elevar $a$ a $p-1$ y dividir entre $p$, **el resto es 1**.

![[cripto-c07-fermat-resto.png]]

**Ejemplo (verificado).** $p=17$, $a=2$: $2^{16}=65536=3855\cdot 17+1$ → resto **1** ✓ (el «65536/17 = 3855 + 1/17» de la diapositiva).

**Como test.** Para saber si $n$ es primo, se elige $a$ y se calcula $a^{n-1} \bmod n$:
- Si **no** da 1 → $n$ es **compuesto** seguro.
- Si da 1 → $n$ **podría** ser primo («probable primo»).

Se calcula con la **exponenciación rápida** ([[Cripto-Tema-4-Clave-publica]] §4.8): ![[cripto-c07-exponenciacion-rapida.png]]

### El fallo, el número 561 (Carmichael)
![[cripto-c07-561-supera-fermat.png]]

$561=3\cdot 11\cdot 17$ **no es primo**, pero con $a=100$:

$$100^{560}\equiv 1 \pmod{561}$$

![[cripto-c07-561-fermat-congruencia.png]]

Los números como 561 («de **Carmichael**») engañan al test de Fermat para (casi) cualquier $a$. Hace falta algo más fino.

## 3. Test de Miller-Rabin

**Idea.** Si $n$ es primo, las únicas raíces cuadradas de 1 módulo $n$ son $+1$ y $-1$. Si en la cadena de cuadrados aparece **otra raíz de 1**, $n$ es compuesto.

**Algoritmo** (para $n$ impar):
1. Escribir $n-1=2^{s}\cdot d$ con $d$ impar.
2. Elegir una base $a$ y calcular $a^{d},\ a^{2d},\ a^{4d},\ \ldots,\ a^{2^{s}d}=a^{n-1}$ (cada término es el **cuadrado** del anterior, módulo $n$).
3. Si $a^{d}\equiv\pm1$, o algún $a^{2^r d}\equiv -1$ ($r<s$), $n$ **pasa** el test con esa base.
4. Si no, $a$ es un **testigo** de que $n$ es **compuesto**.

**Ejemplo, $n=561$, $a=100$ (verificado con Python).**
$560=2^{4}\cdot 35$ ($s=4$, $d=35$).

| Potencia | Valor mod 561 |
|---|---|
| $100^{35}$ | 298 |
| $100^{70}$ | 166 |
| $100^{140}$ | **67** |
| $100^{280}$ | 1 |
| $100^{560}$ | 1 |

![[cripto-c07-miller-test.png]]

Se llega a 1 desde **67**, que no es $\pm1$ (560). Es decir, $67^2=4489=8\cdot 561+1\equiv 1$: **67 es una raíz cuadrada de 1 «no trivial»**. Eso es imposible si 561 fuera primo → **561 es compuesto**, y $a=100$ es un **testigo**.

![[cripto-c07-testigo-100.png]]

> [!tip] Lo que ves aquí
> Fermat solo miraba la **última** fila ($=1$) y se dejaba engañar. Miller-Rabin mira **cómo se llegó** a 1.

### Probabilidad de error
Un compuesto engaña a **como máximo 1/4** de las bases. Con $k$ bases elegidas al azar, el error es $\le 4^{-k}$. Con $k=10$: $4^{-10}=2^{-20}\approx 9{,}5\cdot 10^{-7}$, es decir, una confianza de $1-2^{-20}=0{,}99999904\ldots$, que es el **99,99990463256836 %** de la captura.

![[cripto-c07-primo-confianza.png]]

*(El «99.9999 %» no es una prueba: es un test **probabilístico**. Suficiente en la práctica; se repite hasta que el error sea despreciable. Existen pruebas deterministas, como AKS, *ampliación*, mucho más lentas.)*

## 4. ¿Cuántos primos hay? ¿Se encuentran fácil?
El teorema de los números primos dice que la probabilidad de que un número $N$ elegido al azar sea primo es aproximadamente

$$\frac{1}{\ln N}$$

Un número de $d$ cifras es $\approx 10^{d}$, y $\ln 10^{d}=d\ln 10\approx 2{,}3\,d$, así que la probabilidad es $\approx\dfrac{1}{2{,}3\,d}$. Para $d=1000$: $\approx 1/2300$ (valor exacto $1/2303$).

![[cripto-c07-probabilidad-primo.png]]

```graph
bounds: [0, 0.5, 100, -0.05]
elements:
  - type: functiongraph
    def: ["f:1/(2.3*x)", 1, 100]
```

> [!tip] Lectura esperada
> Una curva que **baja rápido y se aplana**: con 1 cifra ≈ 43 %, con 10 cifras ≈ 4 %, con 100 cifras ≈ 0,4 %. Baja despacio: incluso con 1000 cifras es 1 entre ~2300. **Quedan muchos primos**: probando unos cuantos miles de candidatos (y solo impares) se encuentra uno.

**Receta de RSA:** generar un número aleatorio impar de 1024 bits → pasar Miller-Rabin → si falla, siguiente candidato. Vídeo de la clase: *How to find massive primes in seconds*.

## Resumen

| Método | Qué comprueba | Veredicto |
|---|---|---|
| División por tanteo | Divisores hasta $\sqrt n$ | Exacto pero inviable con muchas cifras |
| Fermat | $a^{n-1}\equiv 1$ | Rápido; **engañan los de Carmichael** (561) |
| Miller-Rabin | Cadena de cuadrados | Rápido y **probabilístico**; es el que se usa |

> [!tip] Probarlo
> ```python
> def miller_rabin(n, a):
>     d, s = n - 1, 0
>     while d % 2 == 0:
>         d //= 2; s += 1
>     x = pow(a, d, n)
>     if x in (1, n - 1):
>         return True            # pasa el test: probable primo
>     for _ in range(s - 1):
>         x = x * x % n
>         if x == n - 1:
>             return True
>     return False               # a es testigo: compuesto
>
> print(miller_rabin(561, 100))   # False -> compuesto
> print(miller_rabin(43, 2))      # True
> ```
> En SageMath: `is_prime(561)` y `is_pseudoprime(561)`.

## Enlaces
- [[Cripto-clase07]] · [[Cripto-Tema-4-Clave-publica]] · [[Cripto-Tema-5-Hash-y-firma-digital]] · [[Cripto-Tema-2-Fundamentos-matematicos]] · [[Números aleatorios]]
- Álgebra: [[Aritmética modular]]
- Material: [[ALGORITMO_RSA.pdf]] · [[MATEMATICA_MODULAR.pdf]]
