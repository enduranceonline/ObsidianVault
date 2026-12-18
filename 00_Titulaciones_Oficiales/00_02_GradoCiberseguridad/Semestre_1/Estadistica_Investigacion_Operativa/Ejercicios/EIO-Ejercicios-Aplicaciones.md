---
asignatura: Estadística e investigación operativa
tipo: ejercicios
tema: "[[EIO-Tema-1.2-Aplicaciones]]"
origen: práctica propia basada en los ejemplos de la sesión 2 (el profesor aún no ha subido colección de ejercicios)
clase: "[[EIO-clase02]]"
pdf: "[[EIO-Ejercicios-Aplicaciones.pdf]]"
estado: pendientes de resolver
---

# Ejercicios — Aplicaciones

> [!note] Cómo usar esta nota
> No son una colección oficial. Cada ejercicio indica la teoría que usa y trae **pistas graduales** plegadas: abre solo la primera, intenta, y pasa a la siguiente si te atascas. Cuando los resuelvas a mano, pega el PDF o pídeme que lo revise.

## Mi resolución

![[EIO-Ejercicios-Aplicaciones.pdf]]

*(Exportar desde Samsung Notes con ese nombre y guardarlo junto a la nota.)*

---

## Ejercicios

### 1. ¿Es aplicación?
Sean $A=\{1,2,3\}$ y $B=\{a,b,c\}$. Decide si cada una es aplicación de $A$ en $B$ y justifica:
- $f_1=\{(1,a),(2,a),(3,c)\}$
- $f_2=\{(1,a),(1,b),(2,c),(3,c)\}$
- $f_3=\{(1,a),(3,b)\}$

Teoría: [[EIO-Tema-1.2-Aplicaciones#3. Ejemplos de la clase (diap. 23-25)]]

> [!tip]- Pista 1
> Mira solo el dominio. ¿Cuántas flechas salen de cada elemento de $A$?
> [!tip]- Pista 2
> Debe ser exactamente una en **todos**. Si hay dos, falla la unicidad; si hay cero, falla la existencia.

### 2. Dominio, imagen y preimagen
Para la que sea aplicación del ejercicio 1, indica $\mathrm{Dom}$, $\mathrm{Cod}$, $\mathrm{Im}$ y calcula $f^{-1}(\{a\})$, $f^{-1}(\{b\})$ y $f^{-1}(\{a,b\})$.

Teoría: [[EIO-Tema-1.2-Aplicaciones#2. Formalización]]

> [!tip]- Pista 1
> La imagen son los valores que realmente se alcanzan, no todo el codominio.
> [!tip]- Pista 2
> Para cada $C$, recorre los elementos de $A$ y quédate con los que su imagen cae en $C$. Una preimagen puede ser vacía.

### 3. Inyectiva, sobreyectiva, biyectiva (finitos)
Clasifica cada una:
- $u:\{1,2,3\}\to\{a,b,c\}$, $u(1)=b,\ u(2)=c,\ u(3)=a$.
- $v:\{1,2,3\}\to\{a,b,c,d\}$, $v(1)=a,\ v(2)=b,\ v(3)=c$.
- $w:\{1,2,3,4\}\to\{a,b,c\}$, $w(1)=a,\ w(2)=b,\ w(3)=c,\ w(4)=a$.

Teoría: [[EIO-Tema-1.2-Aplicaciones#4. Inyectiva, sobreyectiva y biyectiva (pizarra, p. 26)]]

> [!tip]- Pista 1
> Compara los cardinales de dominio y codominio antes de dibujar nada. ¿Qué te dice $\lvert A\rvert$ frente a $\lvert B\rvert$?
> [!tip]- Pista 2
> Para refutar inyectividad busca dos elementos distintos con la misma imagen. Para refutar sobreyectividad busca un elemento del codominio sin flecha.

### 4. Con fórmulas
Estudia inyectividad y sobreyectividad de:
- (a) $f:\mathbb{R}\to\mathbb{R}$, $f(x)=2x+1$
- (b) $f:\mathbb{R}\to\mathbb{R}$, $f(x)=\lvert x\rvert$
- (c) $f:\mathbb{R}\to[0,\infty)$, $f(x)=\lvert x\rvert$
- (d) $f:[0,\infty)\to[0,\infty)$, $f(x)=\lvert x\rvert$

Teoría: [[EIO-Tema-1.2-Aplicaciones#5. Ejemplos con fórmulas (pizarra, pp. 27-29)]]

> [!tip]- Pista 1
> Es la misma fórmula en (b), (c) y (d) con distintos dominios y codominios, como en el ejemplo de $x^2$.
> [!tip]- Pista 2
> Dibuja la gráfica y traza rectas horizontales: una recta que corta dos veces rompe la inyectividad; una recta del codominio que no corta rompe la sobreyectividad.
> [!tip]- Pista 3
> Para (a) demuestra con elementos genéricos: si $2x_1+1=2x_2+1$, ¿qué sale? Y dado $y$, despeja $x$ y comprueba que $x\in\mathbb{R}$.

### 5. Dominio por defecto
Si no se indican dominio y codominio, ¿cuál es el mayor dominio real de cada fórmula?
- (a) $f(x)=\dfrac{1}{x-2}$
- (b) $f(x)=\sqrt{x-1}$
- (c) $f(x)=x^3-4x$

Teoría: [[EIO-Tema-1.2-Aplicaciones#5. Ejemplos con fórmulas (pizarra, pp. 27-29)]]

> [!tip]- Pista 1
> Busca qué valores de $x$ **rompen** la fórmula (dividir entre cero, raíz de un negativo).
> [!tip]- Pista 2
> Un polinomio no rompe nunca. Para los otros dos plantea la condición como inecuación o ecuación y quita esos valores.

### 6. Ni inyectiva ni sobreyectiva por cardinales
Sea $\lvert A\rvert=5$ y $\lvert B\rvert=3$ y $f:A\to B$. ¿Puede ser inyectiva? ¿Puede ser sobreyectiva? ¿Biyectiva?

> [!tip]- Pista 1
> Si es inyectiva, elementos distintos van a imágenes distintas. ¿Cuántas imágenes distintas necesitas?
> [!tip]- Pista 2
> Si es sobreyectiva, $f(A)=B$. ¿Cuántos elementos de $A$ necesitas como mínimo?

### 7. Demostración: $h$ es biyectiva
Demuestra que $h:(-\infty,0]\to[0,\infty)$, $h(x)=x^2$ es biyectiva.

> [!tip]- Pista 1
> Divide en dos partes: inyectiva y sobreyectiva.
> [!tip]- Pista 2
> Inyectiva: parte de $x_1^2=x_2^2$ y usa que ambos son $\leq 0$. Sobreyectiva: dado $y\geq0$, propón un $x$ del dominio con $x^2=y$ y comprueba que está en $(-\infty,0]$.

### 8. Extra: cuántas aplicaciones hay *(tras ver combinatoria)*
Sean $A=\{1,2,3\}$ y $B=\{a,b\}$.
- (a) ¿Cuántas aplicaciones $A\to B$ hay?
- (b) Con $\lvert B\rvert=4$ y $\lvert A\rvert=3$, ¿cuántas son **inyectivas**?

Teoría: [[Algebra-Tema-2-Combinatoria]]

> [!tip]- Pista 1
> Para cada elemento de $A$ elige su imagen. ¿Cuántas opciones tiene cada uno? ¿Se pueden repetir imágenes?
> [!tip]- Pista 2
> Sin repetir imágenes, la primera tiene 4 opciones, la segunda una menos... Compara con variaciones con y sin repetición.

---

## Comprobación con Python

```python
from itertools import product, permutations

A, B = [1, 2, 3], ["a", "b"]
aplicaciones = list(product(B, repeat=len(A)))   # una tupla = imágenes de 1,2,3
print(len(aplicaciones))                         # compara con tu respuesta al 8(a)

B4 = ["a", "b", "c", "d"]
iny = list(permutations(B4, len(A)))             # imágenes distintas
print(len(iny))                                  # compara con 8(b)
```

## Errores frecuentes a vigilar

> [!warning] Mirar el codominio en vez del dominio
> Para saber si algo es **función**, cuenta flechas **salientes** de cada elemento del dominio. Que sobren elementos en $B$ no importa.

> [!warning] Cambiar el codominio cambia la sobreyectividad
> Con la misma fórmula, $\mathbb{R}\to\mathbb{R}$ y $\mathbb{R}\to[0,\infty)$ dan resultados distintos. Escribe siempre el dominio y el codominio que usas.

> [!warning] Probar con un ejemplo
> Un ejemplo solo **refuta** (inyectividad: dos elementos distintos con la misma imagen). Para **probar** hay que usar elementos genéricos.

## Enlaces
- Tema: [[EIO-Tema-1.2-Aplicaciones]]
- Clase: [[EIO-clase02]]
- Ejercicios anteriores: [[EIO-Ejercicios-Conjuntos]]
