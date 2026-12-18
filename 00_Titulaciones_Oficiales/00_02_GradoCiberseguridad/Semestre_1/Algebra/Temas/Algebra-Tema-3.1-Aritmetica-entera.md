---
asignatura: Álgebra
tipo: tema
tema: 3
apartado: "3.1"
sesiones: [4, 5]
estado: parcial
material: "[[Algebra_Ciberseguridad.pdf]]"
---

# 3.1 Aritmética entera

> [!info] Estado de la nota
> - **Visto en clase (Sesión 4, [[Algebra-clase04]]):** divisibilidad, regla del 9, números primos y TFA, infinitud de los primos, MCD y MCM (por definición y por factorización), Turing 1.0.
> - **Adelantado (Sesión 5, [[Sesión 5 Divisibilidad y MCD.pdf]]):** división euclídea, algoritmo de Euclides, combinaciones lineales. Marcado con 🔜.
> - **Añadido por mí (no está en las diapositivas):** criterio del 11, por qué $m$ debe ser primo en Turing 1.0 y cuándo falla el hack.
>
> Fuente: apartados 3.1.1 (divisibilidad), 3.1.2 (bases de numeración) y 3.1.3 (primos) de [[Algebra_Ciberseguridad.pdf]]. Continúa en [[Algebra-Tema-3.2-Aritmetica-modular]] (pendiente). Viene de [[Algebra-Tema-2-Combinatoria]].

## 1. Divisibilidad

> [!definition] Divisibilidad
> Sean $a, b \in \mathbb{Z}$ con $b \neq 0$. Se dice que $b$ **divide** a $a$ ($b \mid a$) si existe $c \in \mathbb{Z}$ tal que $a = b \cdot c$. También se dice que $a$ es **múltiplo** de $b$ o que $b$ es **divisor** de $a$.

**Intuición:** $b \mid a$ si $a$ se puede repartir exactamente en grupos de $b$, sin resto.

Ejemplos de las diapositivas:
- $3 \mid 6$, porque $6 = 3 \cdot 2$.
- $6 \mid (-24)$, porque $-24 = 6 \cdot (-4)$.
- $(-2) \mid 14$, porque $14 = (-2)(-7)$.
- $(-5) \mid (-45)$, porque $-45 = (-5) \cdot 9$.
- $7 \nmid 15$: no existe $c \in \mathbb{Z}$ con $15 = 7c$.

> [!warning] Cuidado
> - $b \mid a$ es una **afirmación** (verdadera o falsa), no un número. No confundir con la fracción $b/a$.
> - Todo $b \neq 0$ divide a $0$ ($0 = b \cdot 0$), pero $0$ no divide a nada salvo por convenio.
> - El signo no importa: $b \mid a \iff (-b) \mid a$.

> [!theorem] Propiedades básicas (las necesitarás en los ejercicios)
> 1. Si $a \mid b$ y $b \mid c$, entonces $a \mid c$ (transitividad).
> 2. Si $a \mid b$ y $a \mid c$, entonces $a \mid (xb + yc)$ para cualesquiera $x, y \in \mathbb{Z}$.
>
> *Prueba de 2:* $b = a b'$ y $c = a c'$, luego $xb + yc = a(xb' + yc')$.

### 1.1 Regla de divisibilidad por 9

> [!theorem] Criterio del 9
> $9 \mid N \iff 9 \mid (\text{suma de las cifras de } N)$.

**Idea clave:** todo número se descompone como

$$N = [\text{múltiplo de } 9] + [\text{suma de sus cifras}].$$

**Por qué.** Cada potencia de 10 es un múltiplo de 9 más 1:

$$10 = 9 + 1,\quad 10^2 = 99 + 1,\quad 10^3 = 999 + 1,\ \ldots,\quad 10^j = \underbrace{9\cdots9}_{j} + 1 = 9\cdot\underbrace{1\cdots1}_{j} + 1.$$

Si $N = c_k 10^k + \cdots + c_1 10 + c_0$ (las $c_i$ son las cifras), entonces

$$N = \sum_{j} c_j\,(9 \cdot R_j + 1) = 9\sum_j c_j R_j + \sum_j c_j, \qquad R_j = \underbrace{1\cdots1}_{j}\ (R_0 = 0).$$

> [!example] $N = 22815$
> $$22815 = 2(9999+1) + 2(999+1) + 8(99+1) + 1(9+1) + 5$$
> $$= 9(2\cdot1111 + 2\cdot111 + 8\cdot11 + 1\cdot1) + (2+2+8+1+5) = 9 \cdot 2533 + 18.$$
> Como $18 = 9 \cdot 2$, resulta $22815 = 9 \cdot 2535$. Es múltiplo de 9.

**Las dos implicaciones:**
- ($\Rightarrow$) Si $9 \mid N$: suma de cifras $= N - 9(\ldots)$ es diferencia de múltiplos de 9, luego es múltiplo de 9.
- ($\Leftarrow$) Si 9 divide a la suma de cifras: $N = 9(\ldots) + [\text{múltiplo de 9}]$ es múltiplo de 9.

> [!tip] Variante
> El resto de dividir $N$ entre 9 es el resto de dividir la suma de sus cifras entre 9. Por ejemplo, $7654321$ tiene suma $28 = 3 \cdot 9 + 1$, así que su resto entre 9 es $1$. Es el primer contacto con la **aritmética modular** → [[Algebra-Tema-3.2-Aritmetica-modular]].

### 1.2 Criterio del 11 (apunte de la diapositiva; desarrollo añadido por mí)

> [!theorem] Criterio del 11
> $11 \mid N \iff 11 \mid (c_0 - c_1 + c_2 - c_3 + \cdots)$ (suma alternada de cifras, empezando por la de las unidades).

*Por qué:* $10 = 11 - 1$, $10^2 = 99 + 1$, $10^3 = 1001 - 1 = 11\cdot 91 - 1$. En general $10^j = [\text{múltiplo de } 11] + (-1)^j$.

> [!example] $N = 918082$
> Suma alternada: $2 - 8 + 0 - 8 + 1 - 9 = -22$, que es múltiplo de 11. Efectivamente $918082 = 11 \cdot 83462$.
> Para $22815$: $5 - 1 + 8 - 2 + 2 = 12$, que da resto 1: no es múltiplo de 11.

## 2. Números primos

> [!definition] Número primo
> Un natural $p > 1$ es **primo** si sus únicos divisores positivos son $1$ y $p$. Si no, es **compuesto**.
> $\mathbb{P} = \{2, 3, 5, 7, 11, 13, \ldots\}$. El **2** es el único primo par.

> [!theorem] Teorema fundamental de la aritmética (TFA)
> Todo natural $n > 1$ se escribe de **una única forma** (salvo el orden) como producto de potencias de primos distintos:
> $$n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}, \qquad p_1 < \cdots < p_k \text{ primos},\ \alpha_i \geq 1.$$

**Intuición:** los primos son los "átomos" de los enteros y cada número tiene una única "fórmula molecular".

> [!example] Árboles de factores: distintos caminos, mismo resultado
> $24 = 2 \cdot 12 = 2 \cdot 2 \cdot 6 = 2 \cdot 2 \cdot 2 \cdot 3$ y también $24 = 8 \cdot 3 = 2\cdot4\cdot3$. En ambos casos $24 = 2^3 \cdot 3$.
> Otro: $126 = 2 \cdot 63 = 2 \cdot 3 \cdot 21 = 2 \cdot 3 \cdot 3 \cdot 7 = 2 \cdot 3^2 \cdot 7$.

```mermaid
graph TD
  A[126] --> B[2]
  A --> C[63]
  C --> D[3]
  C --> E[21]
  E --> F[3]
  E --> G[7]
```

**Prueba de la existencia (por inducción fuerte, esquema):**
- Base: $n = 2$ es primo.
- Paso: si $n$ es primo, ya está. Si es compuesto, $n = ab$ con $1 < a, b < n$; por hipótesis $a$ y $b$ son productos de primos y, juntándolos, $n$ también.
- La **unicidad** es la parte profunda: se apoya en que si un primo divide a un producto, divide a algún factor (lema de Euclides, que se ve con el algoritmo de Euclides 🔜).

> [!tip] Cómo factorizar a mano
> Divide entre $2, 3, 5, 7, \ldots$ por orden y para cuando el primo probado supere $\sqrt{n}$ (si $n$ no tiene divisor $\leq \sqrt n$, es primo). Comprueba con SageMath: `factor(126)` da `2 * 3^2 * 7`.

### 2.1 Infinitud de los primos (Euclides, ~300 a. C.)

> [!theorem] Hay infinitos primos
> **Prueba por contradicción.**
> 1. Supón que solo hay un número finito de primos: $p_1, p_2, \ldots, p_n$.
> 2. Define $N = p_1 p_2 \cdots p_n + 1$.
> 3. $N > 1$, así que tiene algún divisor primo $q$ (por el TFA). Como la lista contiene todos los primos, $q = p_i$ para algún $i$.
> 4. Entonces $q$ divide a $p_1 \cdots p_n$ y a $N$, luego divide a $N - p_1 \cdots p_n = 1$. Imposible.
> 5. Por tanto, la lista no puede ser finita. $\blacksquare$

> [!warning] Error típico
> El argumento **no** dice que $N$ sea primo, sino que sus factores primos **no están en la lista**.
> Ejemplo: $2 \cdot 3 \cdot 5 \cdot 7 + 1 = 211$ es primo, pero $2 \cdot 3 \cdot 5 \cdot 7 \cdot 11 \cdot 13 + 1 = 30031 = 59 \cdot 509$ no lo es. Sus factores $59$ y $509$ son primos nuevos.

## 3. MCD y MCM

> [!definition] Máximo común divisor y mínimo común múltiplo
> Para $a, b \in \mathbb{Z}$ no nulos:
> - $\mathrm{mcd}(a,b) = \max\{n \in \mathbb{N} \mid n \mid a \wedge n \mid b\}$.
> - $\mathrm{mcm}(a,b) = \min\{m \in \mathbb{N},\ m > 0 \mid a \mid m \wedge b \mid m\}$.

Ejemplo, $a = 18$, $b = 12$:
- Divisores de 18: $1, 2, 3, 6, 9, 18$. Divisores de 12: $1, 2, 3, 4, 6, 12$. Comunes: $1, 2, 3, 6$, luego $\mathrm{mcd} = 6$.
- Múltiplos de 18: $18, 36, \ldots$; de 12: $12, 24, 36, \ldots$. El primero común es $\mathrm{mcm} = 36$.
- Observa: $\mathrm{mcd} \cdot \mathrm{mcm} = 6 \cdot 36 = 216 = 18 \cdot 12$.

> [!warning] Errata del libro
> En 3.1.1 los ejemplos de mcd aparecen etiquetados como $\mathrm{mcm}(12, 30)$. Hay que leerlo como $\mathrm{mcd}$ cuando el resultado es el divisor común más grande.

### 3.1 Cálculo por factorización en primos

> [!theorem] Regla de los exponentes
> Si $a = \prod p_i^{\alpha_i}$ y $b = \prod p_i^{\beta_i}$ (con exponente $0$ cuando el primo no aparece), entonces
> $$\mathrm{mcd}(a,b) = \prod p_i^{\min(\alpha_i, \beta_i)}, \qquad \mathrm{mcm}(a,b) = \prod p_i^{\max(\alpha_i, \beta_i)}.$$

- **mcd:** factores primos **comunes**, con el exponente **mínimo**. Debe dividir a ambos, así que no puede llevar un primo que falte en uno de ellos ni un exponente mayor que el menor de los dos.
- **mcm:** **todos** los factores primos de $a$ y $b$, con el exponente **máximo**. Debe ser múltiplo de ambos, así que contiene a cada uno.

> [!example] $a = 126 = 2 \cdot 3^2 \cdot 7$ y $b = 270 = 2 \cdot 3^3 \cdot 5$
> | primo | exp. en $a$ | exp. en $b$ | mín | máx |
> |---|---|---|---|---|
> | 2 | 1 | 1 | 1 | 1 |
> | 3 | 2 | 3 | 2 | 3 |
> | 5 | 0 | 1 | 0 | 1 |
> | 7 | 1 | 0 | 0 | 1 |
>
> $\mathrm{mcd} = 2 \cdot 3^2 = 18$ y $\mathrm{mcm} = 2 \cdot 3^3 \cdot 5 \cdot 7 = 1890$.
> Comprobación: $18 \cdot 1890 = 34020 = 126 \cdot 270$.

> [!theorem] $\mathrm{mcd}(a,b) \cdot \mathrm{mcm}(a,b) = a \cdot b$
> Para cada primo $p_i$: $\min(\alpha_i, \beta_i) + \max(\alpha_i, \beta_i) = \alpha_i + \beta_i$ (uno de los dos es el mínimo y el otro el máximo). Multiplicando sobre todos los primos se obtiene el resultado. $\blacksquare$
>
> Consecuencia útil: $\mathrm{mcm}(a,b) = \dfrac{a \cdot b}{\mathrm{mcd}(a,b)}$.

> [!warning] Alcance
> Esa igualdad es para **dos** números. Con tres o más, $\mathrm{mcd}\cdot\mathrm{mcm} \neq abc$ en general (p. ej. $12, 18, 30$: $\mathrm{mcd} = 6$, $\mathrm{mcm} = 180$ y $6 \cdot 180 = 1080 \neq 6480$).

### 3.2 Aplicaciones típicas

- **Mcd = "el trozo más grande que cabe exacto"**: baldosas cuadradas de lado máximo para un suelo de $174 \times 96$ → $6$.
- **Mcm = "cuándo vuelven a coincidir"**: procesos periódicos cada $12$, $18$ y $30$ minutos → $180$ minutos.

Detalle en [[Algebra-Ejercicios-Aritmetica-Entera]].

### 3.3 Herramientas

```python
import math
math.gcd(126, 270)     # 18
math.lcm(126, 270)     # 1890
```
En SageMath: `gcd(126, 270)`, `lcm(126, 270)`, `factor(126)`, `is_prime(211)`.

## 4. 🔜 Lo que viene en la Sesión 5 (resumen adelantado)

- **División euclídea:** para $a \in \mathbb{Z}$ y $b > 0$ existen únicos $q, r$ con $a = bq + r$ y $0 \leq r < b$. Con negativos, el resto sigue siendo $\geq 0$: por ejemplo $-18 = 4 \cdot (-5) + 2$.
- **Clave del algoritmo de Euclides:** $\mathrm{mcd}(a, b) = \mathrm{mcd}(b, r)$, donde $r$ es el resto de dividir $a$ entre $b$. Se repite hasta que el resto sea $0$ y el último resto no nulo es el mcd (p. ej. $\mathrm{mcd}(60, 16) = 4$, $\mathrm{mcd}(259, 70) = 7$).
- **Combinaciones lineales:** los números de la forma $ax + by$ son exactamente los múltiplos de $\mathrm{mcd}(a,b)$ (identidad de Bézout; "pulverizador" = Euclides extendido).

## 5. Aplicación: Turing 1.0

> [!info] Contexto
> El profesor plantea tres cifrados: **Turing 1.0** (divisibilidad), **Turing 2.0** (aritmética modular) y **RSA**. Los dos primeros se pueden hackear.

### 5.1 Esquema

1. **Codificación:** cada letra se sustituye por dos cifras ($A = 01, \ldots, Z = 26$) y se concatenan. *victory* $\to 22\,09\,03\,20\,15\,18\,25$.
2. **El mensaje numérico $m$ debe ser primo.** Se consigue añadiendo cifras al final. Aquí se añade $13$ y $m = 2209032015182513$ es primo.
3. **Clave secreta:** un primo $k$ (compartido por emisor y receptor). Aquí $k = 22801763489$.
4. **Cifrado:** $\hat m = m \cdot k$ (en el ejemplo, $\hat m = 50369825549820718594667857$).
5. **Descifrado:** $m = \hat m / k$.

**Seguridad aparente:** un espía solo ve $\hat m$. Para recuperar $m$ debería **factorizar** $\hat m = m \cdot k$ y no se conoce algoritmo eficiente para números grandes.

> [!question] ¿Por qué $m$ y $k$ deben ser primos?
> *(Añadido por mí.)* Si $m$ tuviera factores pequeños, $\hat m$ tendría más factores y el espía podría probar divisiones sencillas. Con $m$ y $k$ primos, la factorización de $\hat m$ solo tiene **dos** factores, ambos grandes. Además, el hack de abajo necesita que $m_1$ y $m_2$ no compartan factores.

### 5.2 Hack: dos mensajes con la misma clave

Si el emisor reutiliza $k$:
$$\hat m_1 = m_1 k, \qquad \hat m_2 = m_2 k \quad\Longrightarrow\quad \mathrm{mcd}(\hat m_1, \hat m_2) = k \cdot \mathrm{mcd}(m_1, m_2).$$

Si $m_1 \neq m_2$ son primos, $\mathrm{mcd}(m_1, m_2) = 1$ y entonces **$\mathrm{mcd}(\hat m_1, \hat m_2) = k$**. Con $k$, se descifra: $m_i = \hat m_i / k$.

Idea con números pequeños: $k = 7$, $m_1 = 11$, $m_2 = 13$. Se transmiten $77$ y $91$ y $\mathrm{mcd}(77, 91) = 7$.

> [!warning] Cuándo falla
> *(Añadido por mí.)* Si los dos mensajes son iguales ($m_1 = m_2$), el mcd es $\hat m_1$ entero y no revela $k$. También si $m_1$ y $m_2$ comparten factores.

**Por qué es un hack real:** calcular un mcd es **barato** (el algoritmo de Euclides 🔜 tarda un número de pasos proporcional al número de cifras), mientras que factorizar es **inviable** a esos tamaños.

> [!example] Pregunta tipo test de clase
> $\hat m_1 = 3963161962131493509968417$, $\hat m_2 = 312365415876536976723786787$. La clave es $k = 770907130157$.
> ```python
> import math
> k = math.gcd(m1_hat, m2_hat)   # 770907130157
> m1_hat // k    # 5140907130181
> m2_hat // k    # 405192018152591
> ```
> Descodificando de dos en dos cifras (las del final sobran, son de relleno):
> - $5140907130181 \to 05\,14\,09\,07\,13\,01\,|81 \to$ **ENIGMA**.
> - $405192018152591 \to 04\,05\,19\,20\,18\,15\,25\,|91 \to$ **DESTROY**.

> [!tip] Conexión con Criptografía
> Turing 1.0 es un cifrado **simétrico** por multiplicación y no es seguro porque reutilizar la clave filtra información (igual que reutilizar un *one-time pad*). La asimetría entre "mcd fácil" y "factorizar difícil" es la intuición de fondo de **RSA** → [[Algebra-Tema-3.2-Aritmetica-modular]].

## Enlaces
- [[Algebra-clase04]]
- [[Algebra-Ejercicios-Aritmetica-Entera]]
- [[Algebra-Tema-2-Combinatoria]]
- [[Algebra-Tema-3.2-Aritmetica-modular]] (pendiente)
- [[Sesion 4.pdf]]
- [[Sesión 5 Divisibilidad y MCD.pdf]]
