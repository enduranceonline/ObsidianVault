---
bloque: "Bloque 2 · Probabilidad y variables aleatorias"
orden: "2.3"
tags: [EIO, tema, distribuciones, normal, binomial]
fuentes: [S8 23/11, S9 25/11, S10 02/12, tabla-normal.pdf]
---

# Distribuciones: Bernoulli, binomial, uniforme, normal y aproximación

> Fuentes: [[03GCIB_Sesión_8-23_11_26_OpenBoard.pdf]], [[GCIB-sesión_9-25-11-26.pdf]], [[GCIB-sesión_10-02-12-26.pdf]], `tabla-normal.pdf`. Lo marcado *(añadido)* no está en el material.
> Clases: [[EIO-clase08]], [[EIO-clase09]], [[EIO-clase10]]. Previos: [[EIO-Tema-2.2-VariablesAleatorias]] (qué es $X$, $f$, $F$, $E$, Var) y [[EIO-Tema-2.1-Probabilidad]].
> Ejercicios: [[EIO-Ejercicios-Test2]].

**Idea general:** una *distribución* es un "molde" para repartir la probabilidad. Aprender cuatro moldes (Bernoulli, binomial, uniforme, normal) permite resolver muchos problemas sólo identificando cuál aplica y sus parámetros.

---

## 1. Bernoulli $Be(p)$ — un solo intento

**Situación:** un experimento con **dos** resultados: éxito (con probabilidad $p$) o fracaso ($q=1-p$). Ej.: lanzar una moneda y que salga cara; que un tornillo sea defectuoso.

$X$ = 1 si hay éxito, 0 si fracaso:

| $x$ | 0 | 1 |
|---|---|---|
| $P(X=x)$ | $q$ | $p$ |

- $E[X]=0\cdot q+1\cdot p=p$.
- $E[X^2]=p$ (porque $0^2=0$, $1^2=1$) ⇒ $\operatorname{Var}(X)=p-p^2=p(1-p)=pq$.

---

## 2. Binomial $Bin(n,p)$ — $n$ intentos

### 2.1 Cuándo se usa (las 4 condiciones)
1. Se repite **$n$ veces** el mismo experimento.
2. Cada vez, **éxito/fracaso**.
3. $p$ es **constante** en todos los intentos.
4. Los intentos son **independientes**.
$X$ = número de éxitos en los $n$ intentos. Se escribe $X\sim Bin(n,p)$ (en las diapositivas también $B(n,p)$).

### 2.2 Fórmula y por qué
$$P(X=k)=\binom nk\,p^k\,q^{n-k},\qquad k=0,1,\dots,n$$
**Deducción:** una secuencia concreta con $k$ éxitos y $n-k$ fracasos (p. ej. ÉÉFÉF…) tiene probabilidad $p^kq^{n-k}$ (independencia: se multiplican). Pero las posiciones de los $k$ éxitos pueden elegirse de $\binom nk$ maneras distintas ([[EIO-Tema-1.3-Combinatoria#6. Combinaciones]]), todas con esa misma probabilidad y todas incompatibles entre sí: se suman, o sea, se multiplica por $\binom nk$.

> [!example] Tres monedas ($n=3$, $p=\frac12$), $X$ = nº de caras
> | $k$ | 0 | 1 | 2 | 3 |
> |---|---|---|---|---|
> | $\binom3k(\frac12)^3$ | $\frac18$ | $\frac38$ | $\frac38$ | $\frac18$ |
> La suma es 1 ✔. $P(X\ge2)=\frac38+\frac18=\frac12$.

> [!example] (S8) Dado: $P(\text{exactamente 3 cincos en 10 tiradas})$
> Éxito = sacar 5, $p=\frac16$, $q=\frac56$, $n=10$:
> $\binom{10}3\left(\frac16\right)^3\left(\frac56\right)^7=120\cdot\frac{5^7}{6^{10}}=\frac{390625}{2519424}\approx0.155$.

### 2.3 Media y varianza
$X=X_1+\dots+X_n$ con $X_i\sim Be(p)$ independientes ⇒ (esperanza lineal, varianzas suman por independencia):
$$E[X]=np,\qquad\operatorname{Var}(X)=npq,\qquad\sigma=\sqrt{npq}$$

### 2.4 Cómo calcular "hasta $k$" o "entre $a$ y $b$"
Es **suma** de probabilidades puntuales: $P(X\le k)=\sum_{j=0}^kP(X=j)$. Con $n$ grande es impráctico a mano: $\binom{2000}{50}$ se desborda. De ahí §6.

---

## 3. Uniforme (variable continua)

### 3.1 Idea
Todos los valores del intervalo $[a,b]$ son "igual de probables". Es la versión continua de la equiprobabilidad discreta (dado). Como $P(X=x)=0$ para un punto, la probabilidad es **área**: la densidad es una altura constante $h$.

### 3.2 Deducción (ejercicio guiado de S9)
1. Altura $h$ constante en $[a,b]$ y 0 fuera. El área total debe ser 1: $1=\int_a^bh\,dx=h(b-a)\Rightarrow h=\frac1{b-a}$.
2. **Densidad:** $f(x)=\frac1{b-a}$ si $x\in[a,b]$, $0$ si no.
3. **Función de distribución** $F(x)=P(X\le x)=\int_{-\infty}^xf(t)\,dt$, por casos:
   - $x<a$: no hay masa a la izquierda ⇒ $F=0$.
   - $a\le x\le b$: $F=\int_a^x\frac1{b-a}dt=\frac{x-a}{b-a}$.
   - $x\ge b$: ya se acumuló todo ⇒ $F=1$.
4. **Esperanza** (punto medio): $E[X]=\int_a^bx\frac1{b-a}dx=\frac1{b-a}\cdot\frac{b^2-a^2}2=\frac{(b-a)(b+a)}{2(b-a)}=\frac{a+b}2$.
5. **Varianza:** $E[X^2]=\frac1{b-a}\cdot\frac{b^3-a^3}3=\frac{b^2+ab+a^2}3$ (usando $b^3-a^3=(b-a)(b^2+ab+a^2)$). $\operatorname{Var}=E[X^2]-\mu^2=\frac{b^2+ab+a^2}3-\frac{(a+b)^2}4=\frac{4b^2+4ab+4a^2-3a^2-6ab-3b^2}{12}=\frac{(b-a)^2}{12}$.
6. $\sigma=\frac{b-a}{2\sqrt3}=\frac{(b-a)\sqrt3}6$.

> [!theorem] Resumen $X\sim Unif[a,b]$
> $E[X]=\dfrac{a+b}2,\quad\operatorname{Var}(X)=\dfrac{(b-a)^2}{12},\quad\sigma=\dfrac{b-a}{2\sqrt3}$.

```graph
bounds: [-1, 0.8, 6, -0.2]
elements:
  - type: line
    def: [[2, 0.25], [5, 0.25]]
  - type: point
    def: [2, 0.25]
    att:
      name: "(a, 1/(b-a))"
  - type: point
    def: [5, 0.25]
    att:
      name: "b"
```
Lectura: la densidad es una barra horizontal de altura $\frac1{b-a}$ entre $a=2$ y $b=5$ (aquí $\frac13$; en el dibujo la altura es esquemática). El área bajo ella vale 1.

> [!example] $X\sim Unif[0,10]$: $P(X>7)=\frac{10-7}{10}=0.3$; $E=5$; $\operatorname{Var}=\frac{100}{12}=8.33$ *(añadido)*.

---

## 4. Normal $N(\mu,\sigma)$

### 4.1 Forma y parámetros
Curva en forma de campana, **simétrica** respecto a $\mu$:
$$f(x)=\frac1{\sqrt{2\pi\sigma^2}}\,e^{-(x-\mu)^2/(2\sigma^2)}\qquad E[X]=\mu,\quad\operatorname{Var}(X)=\sigma^2$$
- $\mu$ = **centro** (media = mediana = moda).
- $\sigma$ = **dispersión**: mayor $\sigma$ ⇒ campana más ancha y baja.
- $f(x)>0$ para todo $x$; $\lim_{x\to\pm\infty}f(x)=0$; área total $=1$.
- En el curso se escribe con $\sigma$ (desviación típica), no con $\sigma^2$: $N(175,10)$ significa $\mu=175$, $\sigma=10$.

> [!warning] No hay primitiva elemental: **no se puede** calcular $\int_a^bf(x)dx$ "a mano" (S9: "no hay *scotch*"). Se usa una **tabla** para la normal estándar.

### 4.2 Tipificación (estandarizar)
> [!theorem] Si $X\sim N(\mu,\sigma)$, entonces $Z=\dfrac{X-\mu}{\sigma}\sim N(0,1)$.

**Intuición:** $Z$ cuenta **cuántas desviaciones típicas** se aleja $x$ de la media. Restar $\mu$ centra en 0; dividir entre $\sigma$ pone la escala en 1. Así **un solo** conjunto de valores (la tabla de $N(0,1)$) sirve para cualquier normal. $N(0,1)$ se llama normal tipificada.

### 4.3 La tabla de la normal estándar ($\Phi(z)=P(Z\le z)$)
La tabla da $\Phi(z)$ para $z\ge0$ con **2 decimales**: la **fila** da la parte entera y el primer decimal; la **columna** el segundo decimal.

> [!example] Leer $\Phi(0.88)$
> Fila **0.8**, columna **0.08** ⇒ $\Phi(0.88)=0.8106$.

Valores útiles (comprobados con la tabla y con `scipy`): $\Phi(0)=0.5$, $\Phi(0.08)=0.5319$, $\Phi(0.5)=0.6915$, $\Phi(0.65)=0.7422$, $\Phi(0.88)=0.8106$, $\Phi(0.9)=0.8159$, $\Phi(1)=0.8413$, $\Phi(1.38)=0.9162$, $\Phi(1.5)=0.9332$, $\Phi(1.52)=0.9357$, $\Phi(1.68)=0.9535$, $\Phi(1.96)=0.9750$, $\Phi(2)=0.9772$.

**Reglas para cualquier intervalo** (porque el área total es 1 y la curva es simétrica):

| Quiero | Cómo se calcula |
|---|---|
| $P(Z\le z)$, $z\ge0$ | tabla directa |
| $P(Z>z)$ | $1-\Phi(z)$ |
| $P(Z\le-z)$ | $1-\Phi(z)$ (simetría) |
| $P(Z>-z)$ | $\Phi(z)$ |
| $P(a\le Z\le b)$ | $\Phi(b)-\Phi(a)$ |

Como $Z$ es continua, $<$ y $\le$ dan lo mismo: $P(Z\le z)=P(Z<z)$.

> [!example] Alturas (S9): $X\sim N(175,10)$, $P(X>185)$
> 1. Tipificar: $z=\frac{185-175}{10}=1$.
> 2. $P(X>185)=P(Z>1)=1-\Phi(1)=1-0.8413=\mathbf{0.1587}$.

> [!example] $P(165<X<185)$ con la misma $X$ *(añadido)*
> $z_1=-1$, $z_2=1$: $\Phi(1)-\Phi(-1)=0.8413-(1-0.8413)=0.6826$. Es la regla "68 %": ≈68 % de los valores están en $\mu\pm\sigma$ (≈95 % en $\mu\pm2\sigma$, ≈99.7 % en $\mu\pm3\sigma$) *(añadido)*.

> [!warning] Errores típicos
> - Usar $\sigma^2$ en vez de $\sigma$ al dividir.
> - Mirar la tabla con $z$ **negativo** sin aplicar simetría.
> - Redondear $z$ a 1 decimal (el test pide 2).
> - Olvidar el complemento en "$P(Z>z)$".

---

## 5. Teorema Central del Límite (TCL) y Ley de Grandes Números

### 5.1 TCL
Sean $X_1,X_2,\dots$ variables **independientes, con la misma distribución** (i.i.d.), con media $\mu$ y varianza $\sigma^2$. Sea $S_n=\sum_{i=1}^nX_i$.
$$E[S_n]=n\mu,\qquad\operatorname{Var}(S_n)=n\sigma^2,\qquad\sigma_{S_n}=\sigma\sqrt n$$
> [!theorem] TCL
> $$Z_n=\frac{S_n-n\mu}{\sigma\sqrt n}\ \xrightarrow[n\to\infty]{}\ N(0,1)$$
> En particular, para la media muestral: $\bar X_n\approx N\!\left(\mu,\frac\sigma{\sqrt n}\right)$ para $n$ grande.

**Lectura:** la **suma** (o media) de muchas variables independientes, **sea cual sea** su distribución, se parece a una normal. Es la razón por la que la normal aparece en todas partes.

> [!example] (S9) Moneda 400 veces: $P(S_{400}<210)$
> $X_i\sim Be(0.5)$ ($\mu=0.5$, $\sigma=0.5$). $S_{400}=\sum X_i$ = nº de caras. $E=400\cdot0.5=200$, $\sigma_S=\sqrt{400}\cdot0.5=10$.
> $P(S<210)=P(S\le209)\approx P\!\left(Z\le\frac{209-200}{10}\right)=P(Z\le0.9)=\Phi(0.9)=0.8159\approx82\,\%$.
> *(Añadido:* con corrección de continuidad (§6) usaríamos 209.5 ⇒ $z=0.95$, $\Phi=0.8289$, que coincide con el valor exacto $0.8289$.)

### 5.2 Ley de Grandes Números
Para $\bar X_n=\frac1n\sum X_i$ (i.i.d., media $\mu$): $\displaystyle\lim_{n\to\infty}P(|\bar X_n-\mu|<\varepsilon)=1$ para todo $\varepsilon>0$.
**Lectura:** al repetir muchas veces, la media observada se acerca a la media teórica. Ej. (S9): moneda equilibrada, $p=\mu=\frac12$; con $n=400$ la proporción de caras se acerca a $\frac12$. Es la justificación de la interpretación frecuentista de [[EIO-Tema-2.1-Probabilidad#3.2 Interpretación frecuentista]].

---

## 6. Aproximación normal de la binomial (De Moivre–Laplace)

### 6.1 Por qué
Calcular $P(X\le k)$ con $n$ grande exige muchas sumas con $\binom nk$ enormes. Un histograma de la binomial se parece mucho a una campana, así que se aproxima por una normal con la **misma media y desviación**.

> [!theorem] De Moivre–Laplace
> Si $X\sim Bin(n,p)$, entonces $X\approx Y\sim N(np,\sqrt{npq})$, con $\mu=np$, $\sigma=\sqrt{npq}$, $q=1-p$.
> **La aproximación es buena** (error despreciable) si $\boxed{n\cdot\min\{p,q\}\ge5}$.

Ej. de la condición: $Bin(2000,0.02)$: $\min\{p,q\}=0.02$, $n\cdot0.02=40\ge5$ ✔.

### 6.2 Corrección de continuidad (Yates)
**Problema:** $X$ es discreta (toma valores 0,1,2,…) e $Y$ continua. Para $X=k$ exacto, $P(Y=k)=0$: hay que asignar al valor $k$ el **intervalo de la barra**: la barra de $k$ ocupa $[k-0.5,\,k+0.5]$ en el histograma.

| Discreta (binomial) | Continua (normal) | Razonamiento |
|---|---|---|
| $P(X=k)$ | $P(k-0.5<Y<k+0.5)$ | barra de $k$ |
| $P(X\le k)$ | $P(Y<k+0.5)$ | incluye la barra de $k$ completa |
| $P(X<k)$ | $P(Y<k-0.5)$ | llega hasta $k-1$, cuya barra termina en $k-0.5$ |
| $P(X\ge k)$ | $P(Y>k-0.5)$ | empieza en la barra de $k$ |
| $P(X>k)$ | $P(Y>k+0.5)$ | empieza en $k+1$, cuya barra empieza en $k+0.5$ |
| $P(k_1\le X\le k_2)$ | $P(k_1-0.5<Y<k_2+0.5)$ | ambas barras incluidas |
| $P(k_1<X<k_2)$ | $P(k_1+0.5<Y<k_2-0.5)$ | ambas barras excluidas |

> [!tip] Regla para no memorizar: dibuja las barras y **incluye completa** la barra de cada extremo que **cuente**; si el extremo **no cuenta**, empieza/termina en el borde de su barra.
> Se aplica **siempre antes de tipificar** (S10).

### 6.3 Checklist (S10)
1. Identificar $X$ y su $Bin(n,p)$.
2. Verificar $n\min\{p,q\}\ge5$.
3. Definir $Y\sim N(\mu,\sigma)$, $\mu=np$, $\sigma=\sqrt{npq}$.
4. Hacer Yates.
5. Tipificar: $Z=\frac{Y-\mu}\sigma$ (2 decimales).
6. Tabla (y complemento/simetría si hace falta).
7. Responder en contexto.

### 6.4 Ejemplo completo (S10): tornillos
*"El 2 % de los tornillos son defectuosos. En un lote de 2000: (1) $P(\text{menos de 50 defectuosos})$; (2) $P(30\le X\le40)$."*
**1. Definir:** $X$ = nº de defectuosos, $X\sim Bin(2000,0.02)$.
**2. Condición:** $n\min\{p,q\}=2000\cdot0.02=40\ge5$ ✔.
**3. Parámetros:** $\mu=np=40$; $\sigma=\sqrt{2000\cdot0.02\cdot0.98}=\sqrt{39.2}=6.26$.
**(1)** $P(X<50)\approx P(Y<49.5)$. $z=\frac{49.5-40}{6.26}=1.52$. $\Phi(1.52)=0.9357$ ⇒ **93.57 %** (exacta: 0.9317).
**(2)** $P(30\le X\le40)\approx P(29.5<Y<40.5)$. $z_1=\frac{29.5-40}{6.26}=-1.68$, $z_2=\frac{40.5-40}{6.26}=0.08$.
$P=\Phi(0.08)-\Phi(-1.68)=0.5319-(1-0.9535)=0.5319-0.0465=\mathbf{0.4854}$ (exacta: 0.5002).
**Ejercicio propuesto de clase:** $P(X=50)\approx P(49.5<Y<50.5)$: $z_1=1.52$, $z_2=1.68$ ⇒ $0.9535-0.9357=0.0178$ (exacta 0.0175).

### 6.5 Otro ejemplo *(añadido)*: $X\sim Bin(1000,0.05)$
$n\min=50\ge5$ ✔; $\mu=50$; $\sigma=\sqrt{1000\cdot0.05\cdot0.95}=6.89$.
- $P(X\ge60)\approx P(Y>59.5)$: $z=\frac{9.5}{6.89}=1.38$ ⇒ $1-\Phi(1.38)=1-0.9162=\mathbf{0.0838}$ (exacta 0.0867).
- $P(40<X<55)\approx P(40.5<Y<54.5)$: $z_1=-1.38$, $z_2=0.65$ ⇒ $0.7422-0.0838=\mathbf{0.6584}$ (exacta 0.6665).

> [!warning] Errores típicos en la aproximación
> - Olvidar Yates o aplicarlo al revés (con $\le$ se **suma** 0.5, con $<$ se **resta**).
> - Usar $\sigma^2=npq$ como si fuera $\sigma$.
> - No comprobar la condición $n\min\{p,q\}\ge5$.
> - Tipificar **antes** de hacer Yates.

---

## 7. Comprueba que lo has entendido
1. $X\sim Bin(5,0.2)$: calcula $P(X=3)$. *(0.0512, Test 2 P10)*
2. $Bin(2000,0.02)$: ¿cuál es $\mu$ y $\sigma$? ¿Vale la aproximación normal? *(40; 6.26; sí)*
3. Traduce con Yates: $P(X\ge45)$, $P(X>45)$, $P(X\le45)$, $P(X=45)$. *(Y>44.5; Y>45.5; Y<45.5; 44.5<Y<45.5)*
4. $X\sim N(100,15)$: calcula $P(X<85)$. *(z=-1; 0.1587)*
5. $X\sim Unif[0,4]$: $F(3)$, $E$, $\operatorname{Var}$. *(0.75; 2; 4/3)*
6. ¿Qué dice el TCL de la suma de 400 lanzamientos? ¿Por qué la usamos con una variable discreta (Bernoulli)?

## 8. Python *(añadido)*
```python
from scipy.stats import binom, norm
n, p = 2000, .02
mu, s = n*p, (n*p*(1-p))**.5           # 40, 6.26
print(binom.cdf(49, n, p), norm.cdf((49.5-mu)/s))          # exacta vs aproximada
print(binom.cdf(40,n,p)-binom.cdf(29,n,p),
      norm.cdf((40.5-mu)/s)-norm.cdf((29.5-mu)/s))
print(norm.cdf(.88), 1-norm.cdf(1))                          # tabla: 0.8106, 0.1587
```
