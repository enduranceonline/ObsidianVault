---
tipo: concepto
asignatura: Lógica y Matemática Discreta
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
origen: "[[LMD-S01 - Tutoría inicial]]"
tags: [concepto, aritmetica, divisibilidad]
---

# Múltiplos y divisibilidad

> **Por qué está aquí:** ejemplos de la S1 como «Todo múltiplo de 4 es múltiplo de 2», «Si tomamos un múltiplo de 2, también es múltiplo de 4» y «Existe algún impar múltiplo de 2». También es base para Criptografía (aritmética modular).

## Definiciones

- $a$ es **múltiplo** de $b$ si existe un entero $k$ tal que $a = b \cdot k$. Se escribe $b \mid a$ («$b$ divide a $a$»).
- **Par**: múltiplo de 2, es decir, $n = 2k$.
- **Impar**: $n = 2k + 1$.

## Los ejemplos de clase, demostrados

**1. Todo múltiplo de 4 es múltiplo de 2** (tautológica)
Si $n = 4k$, entonces $n = 2 \cdot (2k)$, y como $2k$ es entero, $n$ es múltiplo de 2. ∎
Es un caso de la **transitividad**: si $2 \mid 4$ y $4 \mid n$, entonces $2 \mid n$.

**2. Si tomamos un múltiplo de 2, también es múltiplo de 4** (contingente)
- $4 = 2 \cdot 2 = 4 \cdot 1$: V
- $6 = 2 \cdot 3$, pero $6 / 4 = 1{,}5$ no es entero: F

Depende del número. Concretamente, $n = 2k$ es múltiplo de 4 **si y solo si $k$ es par**.

**3. Existe algún número impar que es múltiplo de 2** (contradictoria)
Supongamos que $n = 2k + 1$ (impar) y que a la vez $n = 2m$. Entonces $2m = 2k + 1$, es decir, $1 = 2(m - k)$. Pero 1 no es múltiplo de 2. Contradicción, así que no existe tal número. ∎
(Esto es una **demostración por reducción al absurdo**.)

## Múltiplo de 6 ⟺ múltiplo de 2 y de 3 (sesión 2)

Ejemplo de la profesora para el bicondicional ([[LMD-S02 - Lógica proposicional|clase]]). Hay que probar las dos implicaciones.

- **($\to$)** Si $n = 6x$, entonces $n = 2(3x)$ y $n = 3(2x)$.
- **($\leftarrow$)** Si $n = 2a$ y $n = 3b$, entonces $n = 3n - 2n = 3(2a) - 2(3b) = 6(a - b)$.

Esta equivalencia **no vale para cualquier pareja**. Funciona porque 2 y 3 no tienen factores en común. Casos para practicar en [[LMD-Ejercicios-Deberes-S02]] (apartados A1 y A2).

## Datos útiles

- El 0 es múltiplo de cualquier número ($0 = b \cdot 0$), y es **par**.
- Criterio del 4: un número es múltiplo de 4 si lo son sus **dos últimas cifras** (por ejemplo 1316, porque 16 = 4·4).
- Criterio del 2: la última cifra es par.

Relacionado: [[Implicación, recíproco y contraejemplo]] · [[LMD-T1 - Lógica proposicional]]
