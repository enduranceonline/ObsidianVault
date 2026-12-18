---
tipo: concepto
asignatura: Lógica y Matemática Discreta
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
origen: "[[LMD-S01 - Tutoría inicial]]"
tags: [concepto, analisis, funciones, derivadas]
---

# Continuidad y derivabilidad de funciones

> **Por qué está aquí:** varios ejemplos del [[LMD-T1 - Lógica proposicional|Tema 1]] usan funciones («Toda función derivable es continua», «Hay funciones no continuas que son derivables», «$|x|$ es continua y diferenciable»). Para clasificar bien esas proposiciones hay que tener claro qué significa cada concepto.

## La idea en una frase

> [!abstract] Teorema
> **Derivable ⇒ continua**, pero **continua ⇏ derivable**.
> Derivable es «un grado más» que continua: continua **y además** suave, sin picos ni tangentes verticales.

```mermaid
flowchart LR
  A["Funciones derivables<br/>(sin saltos y sin picos)"] -->|"siempre son"| B["Funciones continuas<br/>(sin saltos)"]
  B -.->|"no siempre son"| A
```

Visto como conjuntos: **derivables ⊂ continuas ⊂ todas las funciones**.

---

## 1. Continuidad

**Intuición:** una función es continua si su gráfica se puede dibujar **sin levantar el lápiz**.

**Definición:** $f$ es continua en $x = a$ si se cumplen las tres condiciones:
1. $f(a)$ existe (el punto está en el dominio).
2. $\lim_{x \to a} f(x)$ existe, es decir, los límites laterales coinciden: $\lim_{x \to a^-} f(x) = \lim_{x \to a^+} f(x)$.
3. $\lim_{x \to a} f(x) = f(a)$.

### Tipos de discontinuidad

| Tipo | Qué ocurre | Ejemplo |
|---|---|---|
| **Evitable** | El límite existe, pero no coincide con $f(a)$ o $f(a)$ no existe: un «agujero». | $f(x) = \dfrac{x^2-1}{x-1}$ en $x = 1$ |
| **De salto (finito)** | Los límites laterales existen pero son distintos. Típico de las **funciones a trozos**. | $f(x) = 0$ si $x<0$; $f(x) = 1$ si $x \ge 0$ |
| **Infinita** | Algún límite lateral vale $\pm\infty$ (asíntota vertical). | $f(x) = 1/x^2$ en $x = 0$ |
| **Esencial** | Algún límite lateral no existe (oscila). | $f(x) = \sin(1/x)$ en $x = 0$ |

---

## 2. Derivabilidad

**Definición:** $f$ es derivable en $x = a$ si existe y es **finito** el límite
$$f'(a) = \lim_{h \to 0} \frac{f(a+h) - f(a)}{h}$$

### Interpretación geométrica (corrección a mis apuntes)

> [!check] La derivada es la pendiente de la **recta tangente**
> Mi idea en clase era «la derivada es la pendiente de la curva». Casi: una curva no tiene una única pendiente, porque va cambiando de un punto a otro. La derivada **en un punto** es la **pendiente de la recta tangente** a la curva en ese punto.
> El cociente $\frac{f(a+h)-f(a)}{h}$ es la pendiente de una **recta secante** que pasa por dos puntos de la curva. Al hacer $h \to 0$, la secante se acerca a la tangente.

![](https://www.youtube.com/watch?v=9BiQb9t24UI)

**Por qué un pico no tiene derivada:** en un pico, las secantes por la izquierda tienden a una recta y las de la derecha a **otra distinta**. Las **derivadas laterales** existen, pero no coinciden, así que **no hay una única recta tangente**.

Ejemplo clave: $f(x) = |x|$ en $x = 0$.
- Por la izquierda: $\lim_{h \to 0^-} \frac{|h|}{h} = -1$.
- Por la derecha: $\lim_{h \to 0^+} \frac{|h|}{h} = +1$.
- Como $-1 \ne +1$, **no es derivable en 0**, aunque **sí es continua**.

### Casos en que una función continua NO es derivable

| Caso | Aspecto | Ejemplo | ¿Es un «pico»? |
|---|---|---|---|
| **Punto anguloso** | Vértice: derivadas laterales finitas y distintas. | $\lvert x \rvert$ en 0 | Sí |
| **Punto cuspidal** | Pico muy afilado: las derivadas laterales valen $-\infty$ y $+\infty$. | $x^{2/3}$ en 0 | Sí |
| **Tangente vertical** | La curva es suave, pero la tangente es vertical (pendiente infinita). | $\sqrt[3]{x}$ en 0 | **No**: parece suave y aun así no es derivable |
| **Oscilación** | La curva oscila cada vez más rápido cerca del punto. | $x \sin(1/x)$ en 0 (definida como 0 en 0) | No |

> [!warning] «Sin picos» no basta
> La regla «si no hay picos, es derivable» es una **buena intuición**, pero no es exacta: $\sqrt[3]{x}$ no tiene picos y no es derivable en 0. La condición precisa es que **exista una única recta tangente y no sea vertical**.

### Máximo no es lo mismo que pico (corrección a mis apuntes)

> [!check] Un máximo o mínimo **suave** sí es derivable
> En clase se asoció «máximo (pico)» con no derivable. Hay que distinguir:
> - **Máximo suave**: $f(x) = -x^2$ en $x = 0$. Es derivable, con $f'(0) = 0$ y **tangente horizontal**. Es el caso habitual (teorema de Fermat: si $f$ es derivable y tiene un extremo en $a$, entonces $f'(a) = 0$).
> - **Máximo en pico**: $f(x) = -|x|$ en $x = 0$. **No** es derivable.
> Lo que impide derivar es la **forma angulosa**, no el hecho de ser máximo.

---

## 3. Por qué derivable implica continua

Si $f'(a)$ existe, entonces para $h \ne 0$:
$$f(a+h) - f(a) = \underbrace{\frac{f(a+h) - f(a)}{h}}_{\to\, f'(a)} \cdot \underbrace{h}_{\to\, 0} \;\longrightarrow\; f'(a) \cdot 0 = 0$$
Por tanto $\lim_{h \to 0} f(a+h) = f(a)$, que es justo la definición de continuidad.

**Contrarrecíproco** (equivalente, ver [[Implicación, recíproco y contraejemplo]]): **si $f$ no es continua en $a$, entonces no es derivable en $a$.**

> [!check] Corrección: un salto NUNCA es derivable
> En mis apuntes escribí que una función a trozos con un salto «sí es derivable porque no tiene ningún pico». **Es falso.** En el punto del salto no hay continuidad y, por el contrarrecíproco, tampoco derivabilidad.
> Ejemplo: $f(x) = 0$ si $x<0$, $f(x) = 1$ si $x \ge 0$. En $x=0$, por la izquierda: $\frac{f(h)-f(0)}{h} = \frac{0-1}{h} = -\frac{1}{h} \to +\infty$. El límite no es finito, así que no es derivable.
> Lo que **sí** es cierto: cada trozo puede ser derivable **en su interior**. La función es derivable en todos los puntos **menos en el salto**.
> Por eso «Hay funciones no continuas que son derivables» es **contradictoria**.

![](https://www.youtube.com/watch?v=Nk-tvz_0mmQ)

==«Si una función es derivable, es necesariamente continua»==
==«Si no es continua, no es derivable»==
==«Si la función es continua para todos los reales, debemos estudiar su derivabilidad con detalle»==

> [!tip] Complemento a la tercera regla: dónde mirar con detalle
> Que una función sea continua en todo $\mathbb{R}$ no garantiza que sea derivable. Los puntos sospechosos que hay que estudiar uno a uno son:
> - **Funciones a trozos**: los puntos donde se unen los trozos. Se calculan las derivadas laterales y se comprueba si coinciden.
> - **Valores absolutos** $|g(x)|$: los puntos donde $g(x) = 0$ (por ejemplo $|x|$ en 0).
> - **Raíces** $\sqrt[n]{g(x)}$: los puntos donde $g(x) = 0$, porque pueden dar tangente vertical (por ejemplo $\sqrt[3]{x}$ en 0).
>
> En el resto de puntos, los polinomios, exponenciales, senos y cosenos son derivables.

### Una posible fuente de confusión: el dominio

$f(x) = 1/x$ suele describirse como «discontinua en 0», pero $0$ **no pertenece a su dominio**. En todos los puntos donde está definida, $1/x$ es continua y derivable ($f'(x) = -1/x^2$). Por eso se dice que «es derivable en todo su dominio» sin contradecir el teorema: continuidad y derivabilidad se estudian **en puntos del dominio**.

---

## 4. Resumen para clasificar proposiciones

| Enunciado | Tipo | Clave |
|---|---|---|
| Toda función derivable es continua. | Tautológica | Teorema (§3) |
| Toda función continua es derivable. | Contradictoria | Contraejemplo: $\lvert x \rvert$ |
| Hay funciones continuas que no son derivables. | Tautológica | Ejemplo: $\lvert x \rvert$ |
| Si una función es continua, entonces es derivable. | Contingente | $x^2$ sí, $\lvert x \rvert$ no |
| Hay funciones no continuas que son derivables. | Contradictoria | Contrarrecíproco (§3) |
| $x^2$ es continua **y** derivable. | V | Las dos condiciones se cumplen |
| $\lvert x \rvert$ es continua **y** derivable. | F | Falla «derivable» en 0 |

Ver también: [[LMD-T1 - Lógica proposicional#Casuísticas: cómo decidir el tipo]]

## Glosario rápido

- **Límite lateral**: valor al que tiende $f(x)$ al acercarse a $a$ solo por la izquierda ($a^-$) o solo por la derecha ($a^+$).
- **Recta secante**: recta que corta la curva en dos puntos.
- **Recta tangente**: recta que «roza» la curva en un punto y tiene su misma dirección allí. Su pendiente es $f'(a)$, y su ecuación es $y - f(a) = f'(a)(x - a)$.
- **Diferenciable**: en funciones de una variable, sinónimo de derivable.
- **Función a trozos**: función definida con fórmulas distintas en distintos intervalos.
