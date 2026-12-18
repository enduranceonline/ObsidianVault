---
tipo: concepto
material: refuerzo
asignatura: Lógica y Matemática Discreta
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
origen: "[[LMD-S01 - Tutoría inicial]]"
tags: [concepto, refuerzo, polinomios, algebra]
---

# Regla de Ruffini

> **Material de refuerzo** subido por la profesora: `Ruffini.pdf` (añadir a `Material_Docente` y enlazar aquí: ![[Ruffini.pdf]]).
> **Por qué importa en LMD:** en el **Tema 3 (recurrencias lineales)** hay que hallar las raíces del **polinomio característico**. Si es de grado 3 o más, Ruffini es la herramienta habitual para factorizarlo.

## Para qué sirve

Ruffini divide rápidamente un polinomio $P(x)$ entre un binomio $(x - a)$, usando solo los coeficientes. Da el **cociente** y el **resto**.

## Procedimiento

1. Escribe **todos** los coeficientes de $P(x)$ ordenados de mayor a menor grado. **Pon 0 en los términos que falten.**
2. Coloca $a$ a la izquierda (ojo: para $(x - 2)$ se usa $a = 2$; para $(x + 3)$, $a = -3$).
3. Baja el primer coeficiente.
4. Multiplica por $a$, escribe el resultado bajo el siguiente coeficiente y **suma**.
5. Repite hasta el final. El último número es el **resto**; los demás son los coeficientes del cociente (un grado menos).

## Ejemplo 1 — Factorizar $P(x) = x^3 - 6x^2 + 11x - 6$

Raíces candidatas (coeficientes enteros): divisores del término independiente $-6$, es decir, $\pm1, \pm2, \pm3, \pm6$.

Probamos $a = 1$:

|  | 1 | −6 | 11 | −6 |
|---|---|---|---|---|
| **1** |  | 1 | −5 | 6 |
|  | **1** | **−5** | **6** | **0** ← resto |

Resto 0, así que $x = 1$ es raíz y $P(x) = (x - 1)(x^2 - 5x + 6)$.
La ecuación de 2.º grado da $x = 2$ y $x = 3$, luego **$P(x) = (x-1)(x-2)(x-3)$**.

## Ejemplo 2 — Con un término que falta: $x^3 - 7x + 6$ entre $(x - 2)$

Coeficientes: $1,\ \mathbf{0},\ -7,\ 6$ (falta $x^2$, así que se pone **0**).

|  | 1 | 0 | −7 | 6 |
|---|---|---|---|---|
| **2** |  | 2 | 4 | −6 |
|  | **1** | **2** | **−3** | **0** |

Cociente $x^2 + 2x - 3 = (x+3)(x-1)$, luego $x^3 - 7x + 6 = (x-2)(x+3)(x-1)$.

## Teorema del resto

El resto de dividir $P(x)$ entre $(x - a)$ es **$P(a)$**.
Comprobación del ejemplo 2: $P(2) = 8 - 14 + 6 = 0$ ✓. Por eso «resto 0» equivale a «$a$ es raíz».

## Errores típicos

- Olvidar los **ceros** de los términos que faltan.
- Usar el signo equivocado de $a$.
- Probar candidatos que no dividen al término independiente.

Relacionado: Tema 3 — Recurrencias (S8, 01/12/2026) · [[LMD - Material de exalumnos#2. Tablas de PODER (Tema 3)|Tablas de PODER]]

> [!note] Matiz tras revisar el material de exalumnos
> En los ejercicios de exalumnos las recurrencias son de **orden 1 o 2**, y su polinomio característico se resuelve con la fórmula de segundo grado. Ruffini solo hará falta si aparece una recurrencia de **orden 3 o más**. Aun así, sigue siendo útil como base de álgebra.
