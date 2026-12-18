---
bloque: "Bloque 4 · Investigación operativa"
orden: "4.2"
tags: [EIO, tema, programacion-lineal]
fuentes: [S11 09/12]
---

# Programación lineal (método gráfico, 2 variables)

> Fuente: [[GCIB-sesión_11-09-12-26.pdf]] (definición, propiedades de los vértices, 3 problemas resueltos a mano en pizarra). Lo marcado *(añadido)* no está en el material. Clase: [[EIO-clase11]]. Conexiones: Álgebra (rectas, sistemas de ecuaciones 2×2, desigualdades). Herramientas del curso: PuLP o el Solver de Excel (la comprobación en Python está al final).

---

## 1. Intuición
Una empresa tiene recursos limitados (horas, material, dinero) y quiere decidir **cuánto producir** para ganar lo máximo (o gastar lo mínimo). Si todo lo que interviene es **lineal** (el beneficio es proporcional a las unidades, el consumo de recursos también), el problema es de **programación lineal** (PL). Con dos productos se puede resolver **dibujando**.

## 2. Definiciones (S11)

> [!definition] Programación lineal
> Técnicas para **optimizar** (maximizar o minimizar) una función lineal de varias variables, llamada **función objetivo**, sujeta a **restricciones lineales**.

| Término | Significado |
|---|---|
| **Variables** $x,y$ | Lo que decidimos (unidades de A y de B) |
| **Función objetivo** $f(x,y)=cx+dy$ | Lo que queremos maximizar o minimizar |
| **Restricciones** | Desigualdades $ax+by\le k$ (o $\ge$) por los recursos; además $x\ge0,\ y\ge0$ |
| **Región factible** | Conjunto de puntos que cumplen **todas** las restricciones (puede ser vacío) |
| **Solución factible** | Cualquier punto de la región factible |
| **Solución óptima** | Solución factible que optimiza la función objetivo |
| **Vértice** | Esquina de la región factible: intersección de dos rectas frontera |

> [!theorem] Propiedades (S11)
> 1. Si hay **una única** solución óptima, se alcanza en un **vértice** de la región factible.
> 2. Si hay **más de una**, se alcanza en **al menos dos vértices** (y en todo el segmento que los une *(añadido)*).
> 3. Si **no hay** solución óptima, o la región factible es **vacía** o es **no acotada**.
> 4. Si la región es **no acotada**, puede tener solución óptima (única o no) o no tenerla.

**Por qué el óptimo está en un vértice** *(añadido, intuición):* las líneas $cx+dy=k$ (con $k$ constante) son rectas paralelas. Al aumentar $k$ la recta se desplaza; el último punto de la región que toca antes de salir es un vértice (o todo un lado si la recta es paralela a ese lado).

---

## 3. Método paso a paso (esquema del profesor)

```mermaid
graph LR
  A[Enunciado literal] --> B[Tabla con la información]
  B --> C[Variables, f y restricciones]
  C --> D[Región factible y vértices]
  D --> E[Evaluar f en los vértices]
  E --> F[Solución óptima]
```

### 3.1 Dibujar una restricción $ax+by\le k$ (ejemplo del profesor: $3x-2y\le1$)
1. **Convertir a recta:** $3x-2y=1\Rightarrow y=\frac32x-\frac12$ (ecuación explícita $y=mx+n$).
2. **Dos puntos** (por dos puntos pasa una única recta): $x=0\Rightarrow y=-\frac12$, punto $(0,-\frac12)$; $x=1\Rightarrow y=1$, punto $(1,1)$.
3. **Elegir el semiplano:** probar un punto que no esté en la recta, p. ej. $(0,0)$: $3\cdot0-2\cdot0=0\le1$ ✔ ⇒ se queda el lado que contiene al origen.
4. La región factible es la **intersección** de todos los semiplanos, con $x\ge0$, $y\ge0$ (primer cuadrante).

> [!tip] Si la recta pasa por el origen, no sirve probar $(0,0)$: usa otro punto (p. ej. $(1,0)$).

---

## 4. Problema 1: lámparas (maximizar)
*Enunciado (S11):* una fábrica produce lámparas A y B. A necesita 2 h de chapa y 1 h de pintura; B, 1 h de chapa y 2 h de pintura. Cada semana hay 80 h de chapa y 100 h de pintura. A se vende a 75 € y B a 80 €. ¿Cuántas de cada modelo para **maximizar el beneficio**?

**1.º Tabla**

| | A | B | Disponible |
|---|---|---|---|
| Chapa (h) | 2 | 1 | 80 |
| Pintura (h) | 1 | 2 | 100 |
| Beneficio (€) | 75 | 80 | |

**2.º Planteamiento**
- Variables: $x$ = nº de lámparas A, $y$ = nº de lámparas B.
- Objetivo: **maximizar** $f(x,y)=75x+80y$.
- Restricciones: $2x+y\le80$ (chapa); $x+2y\le100$ (pintura); $x\ge0$, $y\ge0$.

**3.º Región factible**
- Chapa: $2x+y=80$ ⇒ $y=-2x+80$, puntos $(0,80)$ y $(40,0)$. Probar $(0,0)$: $0\le80$ ✔ ⇒ lado del origen.
- Pintura: $x+2y=100$ ⇒ $y=-\frac x2+50$, puntos $(0,50)$ y $(100,0)$. $(0,0)$: $0\le100$ ✔.

**4.º Vértices** (la región es un cuadrilátero):
- $A=(0,0)$ (origen).
- $B=(0,50)$: la recta de pintura corta el eje $y$ (más abajo que la de chapa, que lo corta en 80).
- $D=(40,0)$: la recta de chapa corta el eje $x$ (antes que la de pintura, que lo hace en 100).
- $C$: intersección de las dos rectas:
$$\begin{cases}2x+y=80\\x+2y=100\end{cases}\ \Rightarrow\ y=80-2x;\ x+2(80-2x)=100\Rightarrow-3x=-60\Rightarrow x=20,\ y=40$$
$C=(20,40)$. Comprobación: $2\cdot20+40=80$ ✔, $20+2\cdot40=100$ ✔.

```graph
bounds: [-10, 90, 110, -10]
elements:
  - type: point
    def: [0, 0]
    att:
      name: "A(0,0)"
  - type: point
    def: [0, 50]
    att:
      name: "B(0,50)"
  - type: point
    def: [20, 40]
    att:
      name: "C(20,40)"
  - type: point
    def: [40, 0]
    att:
      name: "D(40,0)"
  - type: polygon
    def: ["e0", "e1", "e2", "e3"]
    att:
      fillColor: "#f0a050"
      fillOpacity: 0.3
  - type: line
    def: [[0, 80], [40, 0]]
  - type: line
    def: [[0, 50], [100, 0]]
```
Lectura: el cuadrilátero $ABCD$ es la región factible. La recta que baja más empinada es $2x+y=80$ (chapa) y la más suave $x+2y=100$ (pintura); se cortan en $C(20,40)$.

**5.º Evaluar $f$ en los vértices**

| Vértice | $f=75x+80y$ |
|---|---|
| $A(0,0)$ | 0 |
| $B(0,50)$ | $4000$ |
| $C(20,40)$ | $75\cdot20+80\cdot40=1500+3200=\mathbf{4700}$ |
| $D(40,0)$ | $3000$ |

**Respuesta:** fabricar **20 lámparas A y 40 B**, beneficio máximo **4700 €**.
*Comprobación de recursos:* chapa $2\cdot20+40=80$ (agotada), pintura $20+2\cdot40=100$ (agotada).

---

## 5. Problema 2: minimizar con óptimo múltiple
*Minimizar $f(x,y)=x-y$* sujeto a $4x+2y\le16$ (equivale a $2x+y\le8$), $x-y\ge1$, $x,y\ge0$.

1. **Recta 1:** $2x+y=8$: puntos $(0,8)$ y $(4,0)$; $(0,0)$: $0\le8$ ✔ ⇒ lado del origen.
2. **Recta 2:** $x-y=1\Rightarrow y=x-1$: puntos $(1,0)$ y $(0,-1)$. Probar $(0,0)$: $0\ge1$ ✘ ⇒ la región queda en el **otro** lado (abajo/derecha de la recta).
3. **Vértices:** $(1,0)$ (recta 2 con eje $x$); $(4,0)$ (recta 1 con eje $x$); y la intersección de las dos: $x-y=1\Rightarrow y=x-1$; $2x+(x-1)=8\Rightarrow x=3,\ y=2$ ⇒ $C=(3,2)$.
4. **Evaluar** $f=x-y$:

| Vértice | $f$ |
|---|---|
| $(1,0)$ | 1 |
| $(4,0)$ | 4 |
| $(3,2)$ | 1 |

**Mínimo = 1**, alcanzado en $(1,0)$ **y** en $(3,2)$ ⇒ **infinitas soluciones óptimas** (todo el segmento que los une). *Por qué:* ese lado es la recta $x-y=1$, que es justo una curva de nivel de $f$ ($f=1$ en todos sus puntos). Es el caso 2 de las propiedades. (El máximo, 4, es único en $(4,0)$.)

---

## 6. Problema 3: región no acotada
*Maximizar $f(x,y)=x+y$* con $x+4y\ge18$, $3x-2y\le12$, $-x-y\le-6$ (es decir $x+y\ge6$), $x,y\ge0$.

1. **Recta 1** $x+4y=18$: puntos $(18,0)$ y $(0,4.5)$. $(0,0)$: $0\ge18$ ✘ ⇒ región **arriba** de la recta.
2. **Recta 2** $3x-2y=12$: puntos $(4,0)$ y $(0,-6)$. $(0,0)$: $0\le12$ ✔ ⇒ lado del origen (arriba/izquierda).
3. **Recta 3** $x+y=6$: puntos $(6,0)$ y $(0,6)$. $(0,0)$: $0\ge6$ ✘ ⇒ región arriba.
4. **Vértices:**
   - $A=(2,4)$: de $x+y=6$ y $x+4y=18$: restando, $3y=12\Rightarrow y=4$, $x=2$.
   - $B=(6,3)$: de $3x-2y=12$ y $x+4y=18$: $6x-4y=24$ y $x+4y=18$ ⇒ $7x=42$, $x=6$, $y=3$.
   - $E=(0,6)$ *(añadido; no aparece en las notas de pizarra)*: $x=0$ con $x+y=6$. Cumple las demás restricciones ($0+24\ge18$, $-12\le12$), por tanto es vértice.
5. **Región no acotada:** se extiende hacia arriba y a la derecha. En esa dirección $x+y$ crece sin límite ⇒ **no hay máximo** (no hay solución óptima; caso 3).

> [!example] Si en lugar de maximizar se **minimiza** $x+y$ *(S11: "si en lugar de maximizar minimizar")*
> $f(2,4)=6$, $f(6,3)=9$, $f(0,6)=6$. **El mínimo es 6**, y se alcanza en $(2,4)$ **y también en $(0,6)$** (todo el segmento entre ambos, pues está sobre la recta $x+y=6$). En clase se dio $(2,4)$ como solución; el vértice $(0,6)$ da el mismo valor. *(Comprobado con `scipy`: mínimo 6; máximo "no acotado".)*

---

## 7. Casos especiales (resumen)

| Caso | Cómo se reconoce |
|---|---|
| Óptimo **único** | un solo vértice con el mejor valor |
| Óptimo **múltiple** | dos vértices con el mismo mejor valor (el lado que los une es paralelo a la curva de nivel) |
| **No acotado** | región no acotada y $f$ mejora indefinidamente |
| **Infactible** | las restricciones no tienen puntos en común (región vacía) *(añadido)* |

## 8. Errores típicos
- Elegir el semiplano equivocado (probar siempre un punto de comprobación).
- Olvidar $x\ge0,y\ge0$.
- Evaluar $f$ en puntos que no son vértices, o en vértices que **no** son factibles (comprobar que cumplen **todas** las restricciones).
- Minimizar buscando "el mayor" (o al revés).
- Dar sólo $f$ y no las cantidades $x,y$ (o al revés).
- En regiones no acotadas, evaluar los vértices y decir "máximo" sin comprobar que $f$ no crece indefinidamente.

## 9. Comprueba que lo has entendido
1. En el Problema 1, ¿qué ocurre si el beneficio de B baja a 40 €? *(Evalúa: A=0, B(0,50)=2000, C=75·20+40·40=3100, D=3000 ⇒ óptimo en C(20,40), 3100; comprueba cómo cambia la pendiente de $f$.)*
2. Dibuja la región $x+y\le4$, $x\le3$, $x,y\ge0$ y maximiza $2x+y$. *(Vértices (0,0), (3,0), (3,1), (0,4): máximo $f(3,1)=7$.)*
3. Si ves una región no acotada y quieres **minimizar** con coeficientes positivos, ¿puede haber óptimo? ¿y al maximizar?
4. ¿Por qué si hay dos óptimos hay infinitos?
5. *(Pendiente de clase)* Las diapositivas "Determinar restricciones" y "Problema inverso" se mencionan sólo con el título; si el profesor las desarrolla, lo añadimos.

## 10. Python / PuLP *(añadido)*
```python
# SciPy
from scipy.optimize import linprog
r = linprog([-75,-80], A_ub=[[2,1],[1,2]], b_ub=[80,100])   # maximizar = minimizar -f
print(r.x, -r.fun)                                           # [20. 40.] 4700.0

# PuLP (herramienta del curso)
import pulp
m = pulp.LpProblem("lamparas", pulp.LpMaximize)
x = pulp.LpVariable("x", 0); y = pulp.LpVariable("y", 0)
m += 75*x + 80*y
m += 2*x + y <= 80
m += x + 2*y <= 100
m.solve(); print(x.value(), y.value(), pulp.value(m.objective))
```
