---
asignatura: Álgebra
tipo: ejercicios
tema: 3
apartado: "3.1"
sesiones: [4]
material: "[[Sesion 4.pdf]]"
---

# Ejercicios — Aritmética entera (Sesión 4)

> [!info] Contexto
> Ejercicios de clase resueltos, más ampliación. Teoría en [[Algebra-Tema-3.1-Aritmetica-entera]]; resumen de la sesión en [[Algebra-clase04]]. Intenta cada ampliación antes de abrir la solución.

## Ejercicios de clase

### 1. Regla del 9: $14x9y2$
> [!question] Enunciado
> ¿Para qué cifras $x, y$ es $14x9y2$ múltiplo de 9? ¿Cuál es el menor?

> [!solution]- Solución
> Suma de cifras: $1 + 4 + x + 9 + y + 2 = 16 + x + y$. Debe ser múltiplo de 9 y $0 \leq x + y \leq 18$:
> - $16 + x + y = 18 \Rightarrow x + y = 2$: $(0,2), (1,1), (2,0)$ dan $140922$, $141912$, $142902$.
> - $16 + x + y = 27 \Rightarrow x + y = 11$: por ejemplo $(2,9)$ da $142992$, todos mayores.
>
> El menor es $x = 0$, $y = 2$: **$140922$**. Comprobación: $140922 = 9 \cdot 15658$.

### 2. mcd y mcm por factorización
> [!question] Enunciado
> $m = 2^9 \cdot 5^{24} \cdot 11^7 \cdot 17^{12}$, $n = 2^3 \cdot 7^{22} \cdot 11^{211} \cdot 13 \cdot 17^9 \cdot 19^2$. Calcula $\mathrm{mcd}(m,n)$ y $\mathrm{mcm}(m,n)$, comprueba $\mathrm{mcd}\cdot\mathrm{mcm} = mn$ y justifica que vale siempre.

> [!solution]- Solución
> | primo | en $m$ | en $n$ | mín | máx |
> |---|---|---|---|---|
> | 2 | 9 | 3 | 3 | 9 |
> | 5 | 24 | 0 | 0 | 24 |
> | 7 | 0 | 22 | 0 | 22 |
> | 11 | 7 | 211 | 7 | 211 |
> | 13 | 0 | 1 | 0 | 1 |
> | 17 | 12 | 9 | 9 | 12 |
> | 19 | 0 | 2 | 0 | 2 |
>
> $$\mathrm{mcd} = 2^3 \cdot 11^7 \cdot 17^9, \qquad \mathrm{mcm} = 2^9 \cdot 5^{24} \cdot 7^{22} \cdot 11^{211} \cdot 13 \cdot 17^{12} \cdot 19^2.$$
> **Producto:** sumando exponentes por primo: $2: 3+9 = 12 = 9+3$; $5: 0+24$; $7: 0+22$; $11: 7+211 = 218 = 7+211$; $13: 0+1$; $17: 9+12 = 21 = 12+9$; $19: 0+2$. Coinciden con los exponentes de $mn$.
>
> **General:** para cada primo $p$, con exponentes $\alpha$ en $m$ y $\beta$ en $n$, el mcd aporta $\min(\alpha,\beta)$ y el mcm $\max(\alpha,\beta)$. Como $\min + \max = \alpha + \beta$, el exponente de $p$ en $\mathrm{mcd}\cdot\mathrm{mcm}$ es el de $mn$. Por el TFA (unicidad), los números coinciden.

### 3. Baldosas
> [!question] Enunciado
> ¿Cuál es el lado máximo de unas baldosas cuadradas que cubran exactamente un suelo de $174 \times 96$?

> [!solution]- Solución
> El lado debe dividir a $174$ y a $96$, y se quiere el mayor: $\mathrm{mcd}(174, 96)$.
> $174 = 2 \cdot 3 \cdot 29$, $96 = 2^5 \cdot 3$, por lo que $\mathrm{mcd} = 2 \cdot 3 = 6$.
> **Lado de 6** (cabrán $29 \cdot 16 = 464$ baldosas).

### 4. Procesos periódicos
> [!question] Enunciado
> Escaneo de puertos cada 12 min, de malware cada 18 min y de integridad cada 30 min, todos arrancando a las 09:00. ¿Cuándo vuelven a coincidir?

> [!solution]- Solución
> $12 = 2^2\cdot 3$, $18 = 2 \cdot 3^2$, $30 = 2 \cdot 3 \cdot 5$ → $\mathrm{mcm} = 2^2 \cdot 3^2 \cdot 5 = 180$ min $= 3$ h. Coinciden a las **12:00**.

### 5. Hackear Turing 1.0
> [!question] Enunciado
> Con $\hat m_1 = 3963161962131493509968417$ y $\hat m_2 = 312365415876536976723786787$ (misma clave $k$ prima), halla $k$ y los mensajes.

> [!solution]- Solución
> $k = \mathrm{mcd}(\hat m_1, \hat m_2) = 770907130157$ (opción correcta del test).
> $m_1 = \hat m_1 / k = 5140907130181 \to 05\,14\,09\,07\,13\,01 \to$ **ENIGMA** (el $81$ final es relleno).
> $m_2 = \hat m_2 / k = 405192018152591 \to 04\,05\,19\,20\,18\,15\,25 \to$ **DESTROY** (el $91$ final es relleno).
> ```python
> import math
> k = math.gcd(m1_hat, m2_hat)
> m1, m2 = m1_hat // k, m2_hat // k
> ```
> Verificado que $m_1/\!k$ y $m_2/\!k$ son primos y coprimos, por eso funciona el hack.

## Ampliación

### A1. Criterios
a) ¿Es $7\,654\,321$ múltiplo de 9? ¿Qué resto da?
b) ¿Es $918\,082$ múltiplo de 11?

> [!solution]- Solución
> a) Suma $= 28$, no es múltiplo de 9. Resto: $28 = 3 \cdot 9 + 1 \Rightarrow$ **resto 1**.
> b) $2 - 8 + 0 - 8 + 1 - 9 = -22 = 11 \cdot (-2)$: **sí**, $918082 = 11 \cdot 83462$.

### A2. Factorización, mcd y mcm
Factoriza $3960$ y $1050$. Calcula su mcd y mcm y comprueba el producto.

> [!solution]- Solución
> $3960 = 2^3 \cdot 3^2 \cdot 5 \cdot 11$ y $1050 = 2 \cdot 3 \cdot 5^2 \cdot 7$.
> $\mathrm{mcd} = 2 \cdot 3 \cdot 5 = 30$; $\mathrm{mcm} = 2^3 \cdot 3^2 \cdot 5^2 \cdot 7 \cdot 11 = 138600$.
> Comprobación: $30 \cdot 138600 = 4\,158\,000 = 3960 \cdot 1050$. ✓

### A3. Propiedades
Demuestra: si $a \mid b$ y $a \mid c$, entonces $a \mid (b + c)$ y $a \mid (b - c)$. Y: si $a \mid b$ y $b \mid c$, entonces $a \mid c$.

> [!solution]- Solución
> $b = a b'$, $c = a c'$ ⟹ $b \pm c = a(b' \pm c')$.
> Si $b = a b'$ y $c = b c'$ ⟹ $c = a(b' c')$, luego $a \mid c$.

### A4. Primos y Euclides
a) ¿Es $91$ primo?
b) Calcula $2\cdot3\cdot5\cdot7+1$ y $2\cdot3\cdot5\cdot7\cdot11\cdot13+1$. ¿Son primos? ¿Contradice a Euclides?

> [!solution]- Solución
> a) $91 = 7 \cdot 13$: **no**. Basta probar primos hasta $\sqrt{91} < 10$.
> b) $211$ es primo. $30031 = 59 \cdot 509$ no es primo, y no contradice nada: Euclides solo afirma que sus factores primos **no están** en la lista $\{2,3,5,7,11,13\}$ (y $59$, $509$ no lo están).

### A5. Turing 1.0 a pequeña escala
Con $k = 7$, se envían $\hat m_1 = 77$ y $\hat m_2 = 91$. a) Halla $k$ sin factorizar. b) ¿Qué pasaría si se enviara dos veces el mismo mensaje cifrado con la misma clave?

> [!solution]- Solución
> a) $\mathrm{mcd}(77, 91) = 7$ (ya que $77 = 7 \cdot 11$, $91 = 7 \cdot 13$). Entonces $m_1 = 11$ y $m_2 = 13$.
> b) El mcd sería $\hat m$ entero y **no** revelaría $k$. Pero el espía sabría que el mensaje se repite, lo que ya es información.

### A6. Pensar
a) ¿Por qué el mcd de tres números cumple $\mathrm{mcd}(a,b,c) \cdot \mathrm{mcm}(a,b,c) \neq abc$ en general? Contraejemplo con $12, 18, 30$.
b) Si $\mathrm{mcd}(a,b) = 1$, ¿cuánto vale $\mathrm{mcm}(a,b)$?

> [!solution]- Solución
> a) $\mathrm{mcd} = 6$, $\mathrm{mcm} = 180$; $6 \cdot 180 = 1080 \neq 12 \cdot 18 \cdot 30 = 6480$. Con tres números, $\min + \max \neq \alpha + \beta + \gamma$ (falta el exponente intermedio).
> b) $\mathrm{mcm}(a,b) = ab$.

> [!tip] Comprobar con herramientas
> En SageMath: `factor(3960)`, `gcd(3960,1050)`, `lcm(3960,1050)`, `is_prime(30031)`.

## Enlaces
- [[Algebra-Tema-3.1-Aritmetica-entera]]
- [[Algebra-clase04]]
- [[Algebra-Ejercicios-UC1]]
