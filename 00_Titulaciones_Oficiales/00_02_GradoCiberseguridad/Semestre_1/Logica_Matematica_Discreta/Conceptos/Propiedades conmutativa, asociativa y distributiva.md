---
tipo: concepto
material: refuerzo
asignatura: Lógica y Matemática Discreta
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
origen: "[[LMD-S01 - Tutoría inicial]]"
fuente: https://www.spanishged365.com/propiedad-conmutativa-asociativa-y-distributiva/
tags: [concepto, refuerzo, aritmetica, algebra-de-boole]
---

# Propiedades conmutativa, asociativa y distributiva

> **Material de refuerzo** subido por la profesora: [Spanish GED 365 — Propiedad conmutativa, asociativa y distributiva](https://www.spanishged365.com/propiedad-conmutativa-asociativa-y-distributiva/). El artículo explica estas propiedades (y el elemento neutro) para la suma y el producto, con ejemplos numéricos y una tanda de ejercicios de práctica al final.
> **Por qué importa en LMD:** las mismas leyes reaparecen en las **leyes lógicas** (1.4) y en el **álgebra de Boole** (1.5), con $\land$ / $\lor$ en lugar de $\cdot$ / $+$.

## En aritmética (suma y producto)

| Propiedad | Suma | Producto | Ejemplo |
|---|---|---|---|
| **Elemento neutro** | $a + 0 = a$ | $a \cdot 1 = a$ | $4 + 0 = 4$; $6 \cdot 1 = 6$ |
| **Conmutativa** (el orden no importa) | $a + b = b + a$ | $a \cdot b = b \cdot a$ | $4 + 5 = 5 + 4$; $5 \cdot 6 = 6 \cdot 5$ |
| **Asociativa** (la agrupación no importa) | $(a+b)+c = a+(b+c)$ | $(ab)c = a(bc)$ | $(3+4)+5 = 3+(4+5) = 12$ |
| **Distributiva** (producto sobre suma) | — | $a(b + c) = ab + ac$ | $3(5+4) = 15 + 12 = 27$ |

> [!warning] Qué NO cumple estas propiedades
> - La **resta** y la **división** no son conmutativas ni asociativas: $5 - 3 \ne 3 - 5$; $(8-4)-2 \ne 8-(4-2)$; $8 / 2 \ne 2 / 8$.
> - La suma **no** es distributiva sobre el producto: $a + (b \cdot c) \ne (a+b)(a+c)$. Por ejemplo, $1 + 2 \cdot 3 = 7$, mientras que $(1+2)(1+3) = 12$.
> - La distributiva y la asociativa **no son lo mismo**: la asociativa trabaja con una sola operación, y la distributiva relaciona dos (producto y suma).

## Cómo se traslada a la lógica

| Propiedad | Con $\land$ («y») | Con $\lor$ («o») |
|---|---|---|
| Conmutativa | $p \land q \equiv q \land p$ | $p \lor q \equiv q \lor p$ |
| Asociativa | $(p \land q) \land r \equiv p \land (q \land r)$ | $(p \lor q) \lor r \equiv p \lor (q \lor r)$ |
| Distributiva | $p \land (q \lor r) \equiv (p \land q) \lor (p \land r)$ | $p \lor (q \land r) \equiv (p \lor q) \land (p \lor r)$ |
| Neutro | $p \land V \equiv p$ | $p \lor F \equiv p$ |

> [!tip] La gran diferencia con la aritmética
> En lógica **las dos distributivas funcionan**: $\land$ sobre $\lor$ **y** $\lor$ sobre $\land$. En aritmética solo funciona la del producto sobre la suma. Esto será clave para **simplificar circuitos lógicos** (S3–S4).

En notación de Boole ($\cdot$ = AND, $+$ = OR) se cumple incluso $x + y \cdot z = (x + y)\cdot(x + z)$, que en números «normales» es falso.

Relacionado: [[LMD-T1 - Lógica proposicional#1.4 Leyes lógicas fundamentales]] · [[LMD-T1 - Lógica proposicional#1.5 Álgebra de Boole]]
