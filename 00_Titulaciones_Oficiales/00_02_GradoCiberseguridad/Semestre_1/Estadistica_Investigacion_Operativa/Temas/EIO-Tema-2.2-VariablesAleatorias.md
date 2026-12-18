---
bloque: "Bloque 2 · Probabilidad y variables aleatorias"
orden: "2.2"
tags: [EIO, tema, variables-aleatorias]
fuentes: [S7 18/11, S8 23/11, S9 25/11]
---

# Variables aleatorias

> Fuentes: [[03GCIB_Sesión_8-18_11_26_OpenBoard.pdf]], [[03GCIB_Sesión_8-23_11_26_OpenBoard.pdf]], [[GCIB-sesión_9-25-11-26.pdf]]. Lo marcado *(añadido)* no está en el material.
> Clases: [[EIO-clase07]], [[EIO-clase08]], [[EIO-clase09]]. Previos: [[EIO-Tema-1.2-Aplicaciones]] (función y preimagen), [[EIO-Tema-2.1-Probabilidad]] (espacio de probabilidad). Siguiente: [[EIO-Tema-2.3-Distribuciones]].

---

## 1. Intuición
Los resultados de un experimento no siempre son números ("cara", "cruz", "bola azul"). Una **variable aleatoria** (v.a.) les pone un número para poder sumar, promediar y calcular. Ejemplo: lanzar 3 monedas y contar caras.

> [!definition] Variable aleatoria
> Una v.a. es una **función** $X:\Omega\to\mathbb R$ que asigna un número a cada resultado del experimento.
> Es una función (no una "variable" en el sentido del álgebra): su valor depende del resultado que salga.

### Cómo se calcula su probabilidad
Para un conjunto de números $A\subseteq\mathbb R$:
$$P_X(A)=P(X\in A)=P\big(X^{-1}(A)\big)=P(\{\omega\in\Omega\mid X(\omega)\in A\})$$
Se mira **qué resultados** $\omega$ producen un valor dentro de $A$ (la **preimagen**, ver [[EIO-Tema-1.2-Aplicaciones]]) y se mide su probabilidad en $\Omega$. No hace falta que $X$ sea inyectiva: varios resultados pueden dar el mismo valor.

> [!example] 3 monedas, $X$ = nº de caras
> $\Omega=\{CCC,CCX,CXC,XCC,CXX,XCX,XXC,XXX\}$ (8 resultados equiprobables, $\frac18$ cada uno).
> $X(CCC)=3$, $X(CCX)=2$, $X(XXX)=0$…
> $P(X=2)=P(\{CCX,CXC,XCC\})=\frac38$.

Se distinguen dos casos según el conjunto de valores que toma $X$.

---

## 2. Variable aleatoria discreta
Toma un conjunto **numerable** de valores (finito o infinito "enumerable": 0,1,2,…).

### 2.1 Función de masa (probabilidad puntual)
$$f(x)=P(X=x)\quad\text{con}\quad f(x)\ge0,\qquad\sum_xf(x)=1$$

### 2.2 Función de distribución (probabilidad acumulada)
$$F(x)=P(X\le x)=\sum_{t\le x}f(t)$$
Es una función **escalonada**: sube sólo en los valores que toma $X$ y es constante entre ellos.

### 2.3 Ejemplo completo: 3 monedas
| $x$ | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| $f(x)=P(X=x)$ | $\frac18$ | $\frac38$ | $\frac38$ | $\frac18$ |
| $F(x)=P(X\le x)$ | $\frac18$ | $\frac48$ | $\frac78$ | $1$ |

- Comprobación: $\frac18+\frac38+\frac38+\frac18=1$ ✔.
- $F(x)$ por tramos: $0$ si $x<0$; $\frac18$ si $0\le x<1$; $\frac12$ si $1\le x<2$; $\frac78$ si $2\le x<3$; $1$ si $x\ge3$.
- **(S7)** $P(1<X\le3.5)=F(3.5)-F(1)=1-\frac12=\frac12$ (equivale a sumar $f(2)+f(3)=\frac38+\frac18=\frac12$).

> [!tip] Regla general: $P(a<X\le b)=F(b)-F(a)$. Cuidado con los extremos en discretas: $<$ y $\le$ **no** dan lo mismo ($P(X<2)=f(0)+f(1)$, pero $P(X\le2)$ incluye $f(2)$).

### 2.4 Otros ejemplos de clase
- **Un dado:** $f(k)=\frac16$ para $k=1,\dots,6$ (equiprobable).
- **Moneda hasta la primera cara** ($X$ = nº de lanzamientos): $f(n)=\left(\frac12\right)^n$, $n=1,2,\dots$ (hay que sacar $n-1$ cruces y luego cara). Suma: $\sum_{n\ge1}\frac1{2^n}=1$ (serie geométrica $\frac{1/2}{1-1/2}=1$) ✔. Aquí $X$ toma infinitos valores, pero numerables ⇒ discreta.

---

## 3. Variable aleatoria continua
Toma valores en un intervalo (todos los reales de un rango).

### 3.1 Función de densidad
Una función $f\ge0$ tal que las probabilidades son **áreas**:
$$P(a\le X\le b)=\int_a^bf(x)\,dx,\qquad\int_{-\infty}^\infty f(x)\,dx=1$$
> [!warning] $f(x)$ **no** es una probabilidad (puede ser mayor que 1); sólo el **área** bajo $f$ lo es.

### 3.2 Por qué $P(X=x_0)=0$
$P(X=x_0)=\int_{x_0}^{x_0}f(x)dx=0$ (un intervalo de longitud cero tiene área cero). Consecuencia práctica: en continuas $<$ y $\le$ **dan lo mismo**: $P(X<b)=P(X\le b)$. (Contrasta con las discretas, donde sí importa.)

### 3.3 Función de distribución
$$F(x)=P(X\le x)=\int_{-\infty}^xf(t)\,dt,\qquad P(a<X\le b)=F(b)-F(a)$$
Siempre es continua, no decreciente, con $F(-\infty)=0$ y $F(+\infty)=1$. Y $f(x)=F'(x)$ (donde exista).

### 3.4 Ejemplo: uniforme en $[0,1]$ (S7)
$f(x)=1$ si $0\le x\le1$ y $0$ fuera. $F(x)=0$ ($x<0$), $x$ ($0\le x\le1$), $1$ ($x>1$). Así $P(0.2<X<0.7)=0.5$. Caso general y deducción: [[EIO-Tema-2.3-Distribuciones#3. Uniforme (variable continua)]].

---

## 4. Esperanza matemática (media teórica)

### 4.1 Idea
El valor "promedio" que obtendríamos al repetir el experimento muchísimas veces, **ponderando cada valor por su probabilidad**.
$$E[X]=\sum_xx\,f(x)\ \ (\text{discreta}),\qquad E[X]=\int_{-\infty}^\infty x\,f(x)\,dx\ \ (\text{continua})$$
También se escribe $\mu=E[X]$.

### 4.2 Propiedades
- **Linealidad:** $E[aX+b]=aE[X]+b$ y $E[X+Y]=E[X]+E[Y]$.
- Esperanza de una función: $E[g(X)]=\sum g(x)f(x)$ (en particular $E[X^2]=\sum x^2f(x)$).

### 4.3 Ejemplos
- **3 monedas:** $E[X]=0\cdot\frac18+1\cdot\frac38+2\cdot\frac38+3\cdot\frac18=\frac{12}8=1.5$ (coincide con $np=3\cdot\frac12$).
- **Un dado:** $E[X]=\frac{1+2+\dots+6}6=3.5$ (el dado nunca da 3.5: la esperanza no tiene por qué ser un valor posible).
- **Rifa (S8):** $E[X]=-0.5$ significa que, de media, se pierden 0.5 € por boleto. *(Reconstrucción compatible con los resultados de clase, añadida:* 1000 boletos de 1 €, un premio de 500 €; ganancia neta $499$ con prob. $\frac1{1000}$ y $-1$ con prob. $\frac{999}{1000}$: $E=0.499-0.999=-0.5$.)
- **Uniforme en $[0,1]$:** $E[X]=\int_0^1x\,dx=\frac12$.

---

## 5. Varianza y desviación típica

### 5.1 Idea
Mide cuánto se **dispersan** los valores respecto a la media: $\operatorname{Var}(X)=E\big[(X-\mu)^2\big]$ (promedio de las desviaciones al cuadrado). Fórmula de cálculo:
$$\operatorname{Var}(X)=E[X^2]-\big(E[X]\big)^2,\qquad\sigma=\sqrt{\operatorname{Var}(X)}$$
**Por qué:** $E[(X-\mu)^2]=E[X^2-2\mu X+\mu^2]=E[X^2]-2\mu E[X]+\mu^2=E[X^2]-\mu^2$.

### 5.2 Propiedades
- $\operatorname{Var}(aX)=a^2\operatorname{Var}(X)$ (escalar multiplica por $a^2$).
- $\operatorname{Var}(X+a)=\operatorname{Var}(X)$ (desplazar no cambia la dispersión).
- Si $X,Y$ **independientes**: $\operatorname{Var}(X+Y)=\operatorname{Var}(X)+\operatorname{Var}(Y)$.

### 5.3 Ejemplos
- **3 monedas:** $E[X^2]=0+\frac38+4\cdot\frac38+9\cdot\frac18=\frac{3+12+9}8=3$. $\operatorname{Var}=3-1.5^2=0.75=npq=3\cdot\frac14$ ✔.
- **Un dado:** $E[X^2]=\frac{91}6$; $\operatorname{Var}=\frac{91}6-3.5^2=\frac{35}{12}\approx2.92$ *(añadido)*.
- **Rifa (S8):** $E[X^2]=\frac{499^2}{1000}+\frac{999}{1000}=250$; $\operatorname{Var}=250-0.25=249.75$.
- **Uniforme $[0,1]$:** $E[X^2]=\int_0^1x^2dx=\frac13$, $\operatorname{Var}=\frac13-\frac14=\frac1{12}$.

---

## 6. Resumen: qué cambia entre discreta y continua

| | Discreta | Continua |
|---|---|---|
| Describe con | función de masa $f(x)=P(X=x)$ | densidad $f(x)$ (áreas) |
| $P(X=x)$ | puede ser $>0$ | siempre 0 |
| $P(a<X\le b)$ | $F(b)-F(a)$ | $F(b)-F(a)=\int_a^bf$ |
| $F$ | escalonada | continua |
| $E[X]$ | $\sum xf(x)$ | $\int xf(x)dx$ |
| Ejemplos | dado, binomial | uniforme, normal |

## 7. Errores típicos
- Confundir densidad con probabilidad (decir "$f(2)=0.3$ es la probabilidad de 2").
- Olvidar comprobar que $\sum f=1$.
- En discretas, tratar $<$ y $\le$ como iguales.
- Calcular $\operatorname{Var}(aX+b)=a\operatorname{Var}(X)+b$ (es $a^2\operatorname{Var}(X)$).
- Dividir entre $n$ vs $n-1$: en $E$/Var teóricas se pondera por $f$, no se divide.

## 8. Comprueba que lo has entendido
1. 2 dados, $X$ = suma. ¿$f(7)$? *($\frac6{36}=\frac16$)*
2. $X$ discreta con $f(1)=0.2,f(2)=0.5,f(3)=0.3$: calcula $F(2.5)$, $E$ y $\operatorname{Var}$. *(0.7; 2.1; $4.9-4.41=0.49$)*
3. $\operatorname{Var}(X)=4$: $\operatorname{Var}(3X-2)$. *(36)*
4. ¿Por qué $P(X=0.5)=0$ en la uniforme $[0,1]$ y sin embargo $0.5$ es un valor posible?
5. Comprueba que $f(x)=2x$ en $[0,1]$ es una densidad. Calcula $E[X]$. *(área 1; $\frac23$)*

## 9. Python *(añadido)*
```python
import numpy as np
x = np.array([0,1,2,3]); f = np.array([1,3,3,1])/8
E = (x*f).sum(); V = (x**2*f).sum() - E**2
print(E, V, np.cumsum(f))        # 1.5 0.75 [0.125 0.5 0.875 1.]
```
