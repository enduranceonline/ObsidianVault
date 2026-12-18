---
bloque: "Bloque 1 · Conjuntos y combinatoria"
orden: "1.2"
asignatura: Estadística e investigación operativa
tipo: tema
tema: Aplicaciones (funciones)
fuentes: "[[03GCIB_Sesión_2-21-10-2026_OpenBoard.pdf]] (diap. 22-25 y pizarra pp. 26-29)"
clases: "[[EIO-clase02]]"
referencias: "[[Algebra-Tema-1.3-Aplicaciones]]"
estado: sesión 2 cubierta; composición, inversa y numerabilidad no vistas en EIO
---

# Aplicaciones (funciones)

> [!note] Convención de esta nota
> Lo que viene del curso lleva la referencia (diap. N o p. N del PDF). Lo marcado como *(añadido)* es ampliación mía, y lo de Álgebra se indica como tal.

## 1. Intuición

Una aplicación es una **regla que a cada elemento de un conjunto le asigna exactamente un elemento de otro**. Piensa en un diagrama de flechas:

- De **cada** elemento de $A$ sale **una y solo una** flecha.
- A los elementos de $B$ pueden llegar 0, 1 o varias flechas.

Todo lo demás (inyectiva, sobreyectiva, preimagen) son preguntas sobre cómo llegan esas flechas a $B$.

## 2. Formalización

> [!definition] Aplicación o función (diap. 22)
> Sean $A,B$ conjuntos. Una regla $f:A\to B$ es una **aplicación** o **función** si relaciona cada elemento de $A$ con un **único** elemento de $B$:
> $$\forall a\in A,\ \exists!\,b\in B:\ f(a)=b.$$
> Se escribe $a\mapsto b=f(a)$, y $b$ es **único**.
> - $A$ es el **dominio**, $\mathrm{Dom}(f)$.
> - $B$ es el **codominio**.
> - $f(A)=\{f(a)\mid a\in A\}$ es el **recorrido** o **imagen** de $f$. Es un subconjunto de $B$.
> - Dado $C\subseteq B$, $f^{-1}(C)=\{x\in A\mid f(x)\in C\}$ es la **imagen inversa** o **preimagen** de $C$.

> [!tip] Qué significa $\exists!$ (lectura del símbolo)
> "Existe un único". Contiene dos exigencias:
> - **Existencia**: todo $a\in A$ tiene al menos una imagen (no puede quedar ningún elemento de $A$ sin flecha).
> - **Unicidad**: nunca tiene dos. Si $f(1)=1$ y $f(1)=3$, la regla es ambigua y no es función.

> [!warning] Imprecisión de la diapositiva
> La diap. 22 dice "preimagen de $B$ sobre $f$", pero la definición habla de $C\subseteq B$: es la preimagen **de $C$**. Además $f^{-1}(C)$ es un **conjunto de $A$** y existe aunque $f$ no sea biyectiva. No es la función inversa *(añadido)*.

## 3. Ejemplos de la clase (diap. 23-25)

Siempre con $A=\{1,2,3\}$ y $B=\{1,3,5,8\}$.

### Ejemplo 1: sí es aplicación (diap. 23)
$f(1)=3,\ f(2)=5,\ f(3)=3$.

```mermaid
flowchart LR
    subgraph A
      a1((1)); a2((2)); a3((3))
    end
    subgraph B
      b1((1)); b3((3)); b5((5)); b8((8))
    end
    a1 --> b3
    a2 --> b5
    a3 --> b3
```

- $\mathrm{Dom}(f)=\{1,2,3\}=A$ y $\mathrm{Cod}(f)=B$.
- $\mathrm{Im}(f)=\{3,5\}\subseteq B$. Los elementos 1 y 8 no reciben flechas, y eso **no** impide ser aplicación.

**Preimágenes** (pizarra, diap. 23):
- $f^{-1}(\{3\})=\{1,3\}$, porque $f(1)=3$ y $f(3)=3$.
- $C=\{1,5,8\}$: $f^{-1}(C)=\{2\}$, porque solo $f(2)=5\in C$.
- $D=\{1,8\}$: $f^{-1}(D)=\varnothing$, porque ninguna flecha llega a 1 ni a 8.

> [!tip] Cómo calcular una preimagen *(añadido)*
> Recorre **cada** elemento del dominio y pregúntate "¿su imagen cae en $C$?". Quédate con los que sí. Si ninguno, el resultado es $\varnothing$.

### Ejemplo 2: NO es aplicación (diap. 24)
$f(1)=1,\ f(1)=3,\ f(2)=5,\ f(3)=8$. Del elemento $1\in A$ salen **dos** flechas (a 1 y a 3). Falla la **unicidad**.

### Ejemplo 3: NO es aplicación (diap. 25)
$f(1)=5,\ f(3)=8$. Del elemento $2\in A$ **no sale ninguna** flecha. Falla la **existencia**.

> [!warning] Cómo decidir "¿es función?" *(añadido)*
> Mira **solo el dominio**. Cuenta las flechas que salen de cada elemento de $A$: tiene que ser exactamente 1 en todos. No importa cuántas lleguen a cada elemento de $B$.

## 4. Inyectiva, sobreyectiva y biyectiva (pizarra, p. 26)

Dada $f:A\to B$ una función, diremos que $f$ es:

> [!definition] Tres propiedades
> 1. **Inyectiva** si $\forall x_1,x_2\in A,\ x_1\neq x_2\Rightarrow f(x_1)\neq f(x_2)$. Elementos distintos tienen imágenes distintas.
> 2. **Sobreyectiva** si $f(A)=B$. La imagen es todo el codominio.
> 3. **Biyectiva** si es inyectiva y sobreyectiva.

> [!tip] Formulaciones equivalentes (Álgebra, [[Algebra-Tema-1.3-Aplicaciones]])
> - Inyectiva: $f(x_1)=f(x_2)\Rightarrow x_1=x_2$. Es la misma condición dicha al revés; suele ser más cómoda para **demostrar**.
> - Sobreyectiva: para todo $y\in B$ existe $x\in A$ con $f(x)=y$.
> - **Para demostrar** una propiedad hay que usar elementos genéricos. **Para refutarla** basta un contraejemplo.

**Aplicado al Ejemplo 1** (diap. 23):
- No es inyectiva: $1\neq3$ pero $f(1)=f(3)=3$.
- No es sobreyectiva: $f(A)=\{3,5\}\neq B$ (el 1 y el 8 no se alcanzan).

> [!tip] Atajo con cardinales (solo conjuntos finitos) *(añadido, de Álgebra)*
> Si $\lvert A\rvert>\lvert B\rvert$, no puede ser inyectiva. Si $\lvert A\rvert<\lvert B\rvert$, no puede ser sobreyectiva. Aquí $3<4$, así que ya sabías que no era sobreyectiva sin mirar las flechas.

## 5. Ejemplos con fórmulas (pizarra, pp. 27-29)

> [!definition] Una fórmula por sí sola no define una función
> La fórmula dice **cómo** asociar a cada $x$ su imagen. Pero hace falta además un **dominio** y un **codominio**. Si no se indican, el profesor los toma como el mayor subconjunto de $\mathbb{R}$ donde la fórmula tenga sentido (el dominio de un polinomio es todo $\mathbb{R}$).
> Se puede usar **la misma fórmula** para definir varias funciones distintas.

**Ejemplo 1: $f:\mathbb{R}\to\mathbb{R}$, $f(x)=x$ (identidad). Biyectiva.** (p. 27)
- Inyectiva: si $x_1\neq x_2$, entonces $f(x_1)=x_1\neq x_2=f(x_2)$.
- Sobreyectiva: dado $y\in\mathrm{Cod}(f)=\mathbb{R}$, se tiene $y=f(y)$.
- Grafo: $G(f)=\{(x,y)\in\mathbb{R}^2\mid y=f(x)\}$ (la recta $y=x$).

**Ejemplo 2: $f(x)=x^2$ con distintos dominios y codominios** (pp. 28-29)

| Función | ¿Inyectiva? | ¿Sobreyectiva? | Por qué |
|---|---|---|---|
| $f:\mathbb{R}\to\mathbb{R}$ | No | No | $-2\neq2$ pero $f(2)=f(-2)=4$. El $-4$ no es imagen de nadie, porque $x^2\geq0$ para todo $x\in\mathbb{R}$ |
| $g:\mathbb{R}\to[0,\infty)$ | No | **Sí** | $\mathrm{Cod}(g)=[0,\infty)=g(\mathbb{R})$. Sigue sin ser inyectiva: $g(2)=g(-2)$ |
| $h:(-\infty,0]\to[0,\infty)$ | **Sí** | **Sí** | Biyectiva: $h((-\infty,0])=[0,\infty)=\mathrm{Cod}(h)$ |
| $H:[0,\infty)\to[0,\infty)$ | **Sí** | **Sí** | Biyectiva (último ejemplo de la pizarra, p. 29) |

> [!example] Justificación de $h$ *(añadido; en clase solo se enuncia la conclusión)*
> - **Inyectiva**: si $x_1,x_2\leq0$ y $x_1^2=x_2^2$, entonces $\lvert x_1\rvert=\lvert x_2\rvert$, y como ambos son $\leq0$, $x_1=x_2$.
> - **Sobreyectiva**: dado $y\geq0$, tomando $x=-\sqrt{y}\leq0$ se tiene $h(x)=y$.
>
> Para $H$ es igual con $x=\sqrt{y}\geq0$.

> [!tip] Cómo hacer los gráficos para argumentar *(añadido, es lo que hace el profesor en la pizarra)*
> Dibuja la gráfica de $y=f(x)$ y traza **rectas horizontales** $y=c$:
> - **Inyectiva** si ninguna recta horizontal corta la gráfica más de una vez. Con $y=x^2$, la recta $y=4$ corta en $-2$ y $2$ y falla.
> - **Sobreyectiva** si toda recta horizontal con $c\in\mathrm{Cod}(f)$ corta la gráfica al menos una vez. La recta $y=-4$ no corta $y=x^2$, así que $f:\mathbb{R}\to\mathbb{R}$ falla.
> - Marca siempre en el dibujo el dominio y el codominio que estás usando, porque la gráfica sola no los fija.

## 6. Conexiones *(añadido)*

- **Álgebra:** mismas definiciones, más composición, inversa y numerabilidad en [[Algebra-Tema-1.3-Aplicaciones]]. EIO no las ha visto todavía.
- **Probabilidad (EIO):** una variable aleatoria es una función $X:\Omega\to\mathbb{R}$, y la medida de probabilidad es una función $P:\mathcal{B}\to[0,1]$ (diap. 42 del PDF de la sesión 2).
- **Criptografía:** un cifrado debe ser **inyectivo** para poder descifrar. Una función hash no puede serlo, porque hay más entradas posibles que salidas.
- **Combinatoria:** contar el número de aplicaciones de $A$ en $B$ da $\lvert B\rvert^{\lvert A\rvert}$ (variaciones con repetición). Se verá con la combinatoria.

```python
# Comprobación del Ejemplo 1 con Python
A = {1, 2, 3}
B = {1, 3, 5, 8}
f = {1: 3, 2: 5, 3: 3}            # un diccionario ya garantiza una sola imagen por clave

print(set(f) == A)                          # existencia: todo a en A tiene imagen -> True
print(set(f.values()))                      # imagen {3, 5}
pre = lambda C: {a for a in A if f[a] in C} # preimagen de C
print(pre({3}), pre({1, 5, 8}), pre({1, 8}))  # {1, 3} {2} set()
print(len(set(f.values())) == len(A))       # inyectiva -> False
print(set(f.values()) == B)                 # sobreyectiva -> False
```

## 7. Pendiente de ampliar

- [ ] Composición, inversa y numerabilidad: cuando el profesor las introduzca (ver Álgebra).
- [ ] Ejercicios: [[EIO-Ejercicios-Aplicaciones]].
- [ ] Notas de concepto: [[EIO-Concepto-Cuantificadores]], [[EIO-Concepto-PreimagenVsInversa]], [[EIO-Concepto-FormulaVsFuncion]].

## Glosario

| Símbolo | Se lee | Significado |
|---|---|---|
| $f:A\to B$ | $f$ de $A$ en $B$ | Aplicación con dominio $A$ y codominio $B$ |
| $a\mapsto b$ | $a$ va a $b$ | $b=f(a)$ |
| $\exists!$ | existe un único | Existencia y unicidad |
| $\mathrm{Dom}(f)$ | dominio | Conjunto de salida ($A$) |
| $\mathrm{Cod}(f)$ | codominio | Conjunto de llegada ($B$) |
| $f(A)$, $\mathrm{Im}(f)$ | imagen o recorrido | Valores que realmente alcanza $f$ |
| $f^{-1}(C)$ | preimagen de $C$ | $\{x\in A\mid f(x)\in C\}$ |
| $G(f)$ | grafo de $f$ | $\{(x,y)\mid y=f(x)\}$ |
