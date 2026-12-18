---
tipo: concepto
asignatura: Lógica y Matemática Discreta
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
origen: "[[LMD-S01 - Tutoría inicial]]"
tags: [concepto, logica, implicacion, demostracion]
---

# Implicación, recíproco y contraejemplo

> **Por qué está aquí:** casi todos los ejemplos de la S1 vienen en parejas: «pienso, luego existo» y «existo, luego pienso»; «todo múltiplo de 4 es múltiplo de 2» y «si es múltiplo de 2, es múltiplo de 4». La diferencia entre una implicación y su **recíproca** decide si un enunciado es tautológico o contingente. La implicación se verá formalmente en [[LMD-T1 - Lógica proposicional#1.2.4 Implicación|el apartado 1.2.4]].

## Las cuatro variantes de una implicación

Partimos de $p \to q$ («si $p$, entonces $q$»):

| Nombre | Forma | ¿Equivale a $p \to q$? |
|---|---|---|
| **Directa** | $p \to q$ | — |
| **Recíproca** | $q \to p$ | **No** (puede ser falsa aunque la directa sea verdadera) |
| **Contraria (inversa)** | $\lnot p \to \lnot q$ | **No** (equivale a la recíproca) |
| **Contrarrecíproca** | $\lnot q \to \lnot p$ | **Sí, siempre** |

> [!tip] Regla de oro
> Si una implicación es verdadera, su **contrarrecíproca también lo es**. Su **recíproca puede no serlo**. Cuando **ambas** direcciones son verdaderas, tenemos un **bicondicional** $p \leftrightarrow q$ («si y solo si»).

## Los ejemplos de clase bajo esta lupa

| Directa (V) | Recíproca | Contrarrecíproca (V) |
|---|---|---|
| derivable → continua | continua → derivable: **F en general** ($\lvert x \rvert$) | no continua → no derivable |
| múltiplo de 4 → múltiplo de 2 | múltiplo de 2 → múltiplo de 4: **F en general** (6) | no múltiplo de 2 → no múltiplo de 4 |
| pienso → existo | existo → pienso: **F en general** (una piedra) | no existo → no pienso |
| rectángulo → $a^2+b^2=c^2$ | $a^2+b^2=c^2$ → rectángulo: **V** (recíproco de Pitágoras) | — |

El último caso es especial: es un **bicondicional**. Un triángulo es rectángulo **si y solo si** $a^2 + b^2 = c^2$. → [[Teorema de Pitágoras]]

Fíjate en cómo encaja con la clasificación de clase:
- La directa es **tautológica**.
- La recíproca aplicada a un caso arbitrario es **contingente**.
- Negar la contrarrecíproca da una **contradictoria**: «hay funciones no continuas que son derivables» y «existe un impar múltiplo de 2».

## Condición necesaria y condición suficiente

En $p \to q$:
- $p$ es **condición suficiente** para $q$: basta con $p$ para tener $q$.
- $q$ es **condición necesaria** para $p$: sin $q$ no puede haber $p$.

Ejemplo: ser **derivable** es *suficiente* para ser continua; ser **continua** es *necesario* para ser derivable (pero no suficiente).

> Desarrollo completo, con la definición de la profesora y muchos ejemplos: [[Condición necesaria y suficiente]].

## Contraejemplo

> [!abstract] Idea clave
> Para **refutar** un enunciado universal («todo X es Y») basta **un solo contraejemplo**: un X que no sea Y.
> Para **demostrarlo**, en cambio, no bastan ejemplos: hace falta un argumento general (por ejemplo $4k = 2(2k)$, o la **inducción** del Tema 3).

| Enunciado universal | Contraejemplo |
|---|---|
| Toda función continua es derivable. | $f(x) = \lvert x \rvert$ en 0 |
| Todo múltiplo de 2 es múltiplo de 4. | 6 |
| En todo triángulo, $a^2 + b^2 = c^2$. | Triángulo equilátero de lado 1: $1 + 1 \ne 1$ |
| Existir implica pensar. | Una piedra |

Para un enunciado **existencial** («existe un X que es Y») funciona al revés: **un ejemplo lo demuestra**, y para refutarlo hay que probar que no existe ninguno.

Relacionado: [[Continuidad y derivabilidad]] · [[Múltiplos y divisibilidad]] · [[LMD-T1 - Lógica proposicional#Casuísticas: cómo decidir el tipo]]
