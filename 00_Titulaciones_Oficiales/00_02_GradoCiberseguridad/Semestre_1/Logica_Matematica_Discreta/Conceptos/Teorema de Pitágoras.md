---
tipo: concepto
asignatura: Lógica y Matemática Discreta
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
origen: "[[LMD-S01 - Tutoría inicial]]"
tags: [concepto, geometria]
---

# Teorema de Pitágoras

> **Por qué está aquí:** en la S1, «El cuadrado de la hipotenusa de un triángulo **rectángulo** es la suma de los cuadrados de los catetos» es **tautológica**. Si quitamos «rectángulo», pasa a ser **contingente**. Una sola palabra cambia el tipo de proposición.

## Enunciado

En un triángulo **rectángulo** (con un ángulo de 90°), con catetos $a$, $b$ e hipotenusa $c$ (el lado opuesto al ángulo recto, que es el más largo):
$$c^2 = a^2 + b^2$$

Ejemplo: catetos 3 y 4, entonces $c^2 = 9 + 16 = 25$, luego $c = 5$.

## El recíproco también es cierto

Si en un triángulo se cumple $a^2 + b^2 = c^2$, entonces el triángulo es rectángulo. Por eso se trata de un **bicondicional**:
$$\text{rectángulo} \iff a^2 + b^2 = c^2$$
→ [[Implicación, recíproco y contraejemplo]]

## ¿Qué pasa en un triángulo cualquiera?

El **teorema del coseno** generaliza Pitágoras. Si $\gamma$ es el ángulo opuesto al lado $c$:
$$c^2 = a^2 + b^2 - 2ab\cos\gamma$$

| Ángulo $\gamma$ | $\cos\gamma$ | Relación |
|---|---|---|
| Agudo (< 90°) | > 0 | $c^2 < a^2 + b^2$ |
| **Recto (= 90°)** | **0** | $c^2 = a^2 + b^2$ (Pitágoras) |
| Obtuso (> 90°) | < 0 | $c^2 > a^2 + b^2$ |

Así se ve por qué la versión sin «rectángulo» es **contingente**: solo se cumple cuando el ángulo es exactamente 90°. Contraejemplo: el triángulo equilátero de lado 1 cumple $1^2 \ne 1^2 + 1^2$.

> [!note] Detalle de lenguaje
> «Hipotenusa» y «catetos» solo existen, en sentido estricto, en triángulos rectángulos. En la versión contingente hay que entenderlo como «el lado mayor» y «los otros dos lados».

Relacionado: [[LMD-T1 - Lógica proposicional]]
