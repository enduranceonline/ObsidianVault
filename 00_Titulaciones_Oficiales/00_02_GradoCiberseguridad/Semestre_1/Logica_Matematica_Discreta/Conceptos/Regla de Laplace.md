---
tipo: concepto
asignatura: Lógica y Matemática Discreta
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
origen: "[[LMD-S01 - Tutoría inicial]]"
tags: [concepto, probabilidad]
---

# Regla de Laplace (probabilidad básica)

> **Por qué está aquí:** «Si lanzamos un dado, saldrá un número par» es una proposición **contingente**: a veces es V y a veces F. La probabilidad mide **con qué frecuencia** será V, pero no la convierte en tautológica ni en contradictoria.

## Regla

Si todos los resultados posibles son **igual de probables** (dado o moneda sin trucar):
$$P(A) = \frac{\text{casos favorables}}{\text{casos posibles}}$$

## Ejemplo de clase

Espacio muestral: $\Omega = \{1, 2, 3, 4, 5, 6\}$. Suceso «par»: $A = \{2, 4, 6\}$.
$$P(\text{par}) = \frac{3}{6} = \frac{1}{2} = 50\,\%$$

## Relación con la clasificación lógica

| Probabilidad del suceso | Proposición «ocurrirá A» |
|---|---|
| $P = 1$ (suceso seguro: «saldrá un número entre 1 y 6») | Tautológica |
| $0 < P < 1$ («saldrá par») | **Contingente** |
| $P = 0$ (suceso imposible: «saldrá un 7») | Contradictoria |

> [!note] Por eso se suponía una moneda normal
> En clase se aclaró «suponiendo que la moneda no tiene nada extraño». Una moneda con dos caras haría que «saldrá cara» tuviera $P = 1$, y la proposición pasaría a ser tautológica.

Relacionado: [[LMD-T1 - Lógica proposicional]]
