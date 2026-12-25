---
asignatura: Criptografía (11GCIB)
tipo: concepto
origen: "[[Cripto-clase05]]"
tags: [criptografia, conceptos, aleatorios, prng, trng, lfsr, kolmogorov]
---

# Números aleatorios

## Intuición
Una **moneda al aire** es aleatoria: nadie puede predecir la siguiente tirada. Un **ordenador** hace lo que le dices, siempre igual: si le das el mismo punto de partida, repite **exactamente** los mismos «azares». Por eso, **sin ayuda del mundo físico, un ordenador no puede ser realmente aleatorio** (vídeo de la clase: [El azar es imposible](https://www.youtube.com/watch?v=RzEjqJHW-NU)).

## Definiciones ([[NUMEROS_ALEATORIOS.pdf]])

| Tipo | Cómo se genera | Reproducible | Uso |
|---|---|---|---|
| **PRNG** (pseudoaleatorio) | **Algoritmo determinista** a partir de una **semilla** | **Sí**, con la misma semilla | Simulaciones y uso general |
| **TRNG** (verdaderamente aleatorio) | **Fenómeno físico** impredecible: ruido térmico, radiación, fluctuaciones electrónicas | No | Criptografía |
| **CSPRNG** | PRNG **criptográficamente seguro**: eficiente y muy imprevisible | Solo con la semilla secreta | Lo habitual en criptografía |

- Dos ideas de aleatoriedad: **estadística** (sin patrones detectables) e **imprevisibilidad** (no se puede adivinar el siguiente). **En criptografía manda la imprevisibilidad.**
- Propiedades deseables: uniformidad, independencia, **periodo largo** (PRNG) y resistencia a la predicción.
- Se usan para: **claves**, **IV/nonce**, números **primos** grandes (RSA), *tokens* y contraseñas temporales y protocolos de autenticación.
- Un fallo aquí «puede invalidar por completo la seguridad» aunque el algoritmo sea sólido.

En la clase se dijo que lo mejor son los **sistemas cuánticos** como fuente de aleatoriedad, y que el pseudoaleatorio es **más barato**. En la práctica, los sistemas operativos recogen **ruido del entorno** (`/dev/random`) y con ello **siembran** un CSPRNG (como el módulo del certificado → [[FIPS 140-2 y CMVP]]).

> [!tip] Pregunta de cuestionario (C2 P6)
> «Los ordenadores, al ser máquinas deterministas, no generan números realmente aleatorios, sino pseudoaleatorios mediante algoritmos» → **Verdadero** → [[Cripto-Ejercicios-Cuestionarios#C2 · Seguridad, FIPS y AES]].

## LFSR (registro de desplazamiento con realimentación lineal)

**Qué es.** Un registro de $n$ bits que en cada paso **se desplaza** y mete por un extremo un bit nuevo, calculado con **XOR** de algunos bits (las «tomas»). Es fácil de hacer en **hardware** con puertas lógicas → [[Cripto-Tema-3-Clave-privada#3.2 Cifradores de bloque y de flujo, y la operación XOR]].

**Ejemplo de 4 bits** (polinomio $x^4+x^3+1$; nuevo bit $=s_4\oplus s_3$; estado inicial `0001`; bits $s_1s_2s_3s_4$):

| Paso | Estado | Bit de salida ($s_4$) |
|---|---|---|
| 0 | `0001` | 1 |
| 1 | `1000` | 0 |
| 2 | `0100` | 0 |
| 3 | `0010` | 0 |
| 4 | `1001` | 1 |
| 5 | `1100` | 0 |
| 6 | `0110` | 0 |
| 7 | `1011` | 1 |
| 8 | `0101` | 1 |
| 9 | `1010` | 0 |
| 10 | `1101` | 1 |
| 11 | `1110` | 0 |
| 12 | `1111` | 1 |
| 13 | `0111` | 1 |
| 14 | `0011` | 1 |
| 15 | `0001` | → vuelve al principio |

Salida: `1 0 0 0 1 0 0 1 1 0 1 0 1 1 1` y se repite. **Periodo = 15 = $2^4-1$**: pasa por los 15 estados no nulos (el `0000` se evita porque se quedaría parado). *(Verificado con Python.)*

> [!warning] Corrección a mis apuntes
> Apunté que el LFSR «evita el problema de la repetición». **No**: todo LFSR **se repite** (aquí cada 15 pasos). Lo que consigue es un **periodo largo** ($2^n-1$ si el polinomio es el adecuado) con muy poco hardware. Y como es **lineal**, conociendo $2n$ bits de salida se reconstruye todo con el algoritmo de Berlekamp-Massey *(ampliación)*, así que **solo no vale para cifrar**; se usa combinado con elementos no lineales (por ejemplo, en cifrados de flujo antiguos).

**Con XOR se convierte en cifrado de flujo:** $C_i = M_i\oplus s_i$, donde $s_i$ es la salida del LFSR y la **clave** es el estado inicial.

## Kolmogórov
> «Una sucesión es aleatoria si es igual o más corta que cualquier descripción de ella.» *(tal como la anoté)*

Mejor dicho: una sucesión es aleatoria si **no existe una descripción más corta que la propia sucesión** (no se puede **comprimir**). Ejemplos:
- $0101010101\ldots$ ($10^6$ veces) se describe con «repite 01»: **no** es aleatoria.
- Los dígitos de $\pi$ parecen aleatorios pero un programa pequeño los genera: tampoco *(ampliación)*.

Esa es la medida de la **complejidad de Kolmogórov** *(el nombre formal es ampliación)*.

## Comprueba que lo has entendido
1. ¿Por qué un PRNG con la misma semilla es un problema si se usa para generar claves?
2. ¿Qué diferencia hay entre «parece aleatorio» e «imprevisible»?
3. ¿Cuántos estados no nulos tiene un LFSR de 8 bits y cuál es su periodo máximo?

> [!solution]- Respuestas
> 1. Si el atacante conoce o adivina la semilla, **reproduce las mismas claves**.
> 2. Lo estadístico se puede superar con pruebas; la imprevisibilidad exige que **nadie pueda anticipar el siguiente valor**, aunque conozca los anteriores.
> 3. $2^8-1=255$ estados no nulos; periodo máximo **255**.

## Enlaces
- [[Cripto-clase05]] · [[Cripto-Tema-3-Clave-privada]] · [[FIPS 140-2 y CMVP]] · [[Cripto-Ejercicios-Cuestionarios]]
- Material: [[NUMEROS_ALEATORIOS.pdf]] · [[FUNCIONES_XOR_XNOR.pdf]]
- [Vídeo: El azar es imposible](https://www.youtube.com/watch?v=RzEjqJHW-NU)
