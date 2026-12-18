---
asignatura: Lógica y Matemática Discreta
codigo: 02GCIB
tipo: ejercicios
tema: 1
sesion: 2
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
fuente: "[[TEMA1corto_LMD.pdf]] (diapositiva del bicondicional, «DEBERES: ¿son equivalentes?»)"
estado: resuelto (propuesta; falta pasarlo a mano)
tags: [LMD, ejercicios, deberes, bicondicional, demostraciones]
---

# Deberes de la sesión 2 — ¿Son equivalentes?

> [!warning] Cómo usar esta nota
> Es una **propuesta de resolución** para que compruebes tu trabajo, no para copiarla. La profesora evalúa el **procedimiento** que enseña ella ([[LMD - Material de exalumnos]]). Resuélvelo primero a mano en Samsung Notes y compáralo después. Si usas esta nota como apoyo en una entrega, hay que declararlo ([[LMD - Declaración del uso de IA]]).

## Enunciado

Los tres enunciados de la diapositiva son bicondicionales ($p \leftrightarrow q$). La profesora escribió «¿son equivalentes?» con una flecha **→** y otra **←**: hay que comprobar **las dos implicaciones**.

1. El resultado de una suma de enteros es impar si y solo si uno de los sumandos es impar y el otro par.
2. El resultado de un producto de enteros es par si y solo si alguno de los dos factores es par.
3. El Sol saldrá por el este si y solo si el sentido de rotación de la Tierra sigue siendo el mismo.

## Método

Un bicondicional $p \leftrightarrow q$ es V cuando son V **las dos** implicaciones ([[LMD-S02 - Lógica proposicional#Qué se vio|tabla de la clase]]). Se prueba cada una por separado:

- **Directa**: se supone $p$ y se llega a $q$.
- **Contraposición**: se prueba $\lnot q \to \lnot p$, que es equivalente a $p \to q$ (teorema del contrarrecíproco de [[LMD-T1 - Lógica proposicional#1.4 Leyes lógicas fundamentales|1.4]]).

Notación: un entero **par** es $2k$ y un entero **impar** es $2k + 1$, con $k$ entero.

---

## Ejercicio 1 — Suma impar

$p$: «$a + b$ es impar» · $q$: «uno de los sumandos es impar y el otro par» ($a, b \in \mathbb{Z}$).

**($q \to p$) · método directo.** Como la suma es conmutativa, podemos suponer $a = 2m$ (par) y $b = 2n + 1$ (impar):
$$a + b = 2m + 2n + 1 = 2(m + n) + 1,$$
que es impar. V.

**($p \to q$) · método contraposición.** Probamos $\lnot q \to \lnot p$. La negación de $q$ es «**los dos tienen la misma paridad**» (ambos pares o ambos impares).

| Caso | Cuenta | Resultado |
|---|---|---|
| Ambos pares: $2m$ y $2n$ | $2m + 2n = 2(m + n)$ | par |
| Ambos impares: $2m+1$ y $2n+1$ | $(2m+1) + (2n+1) = 2(m + n + 1)$ | par |

En los dos casos la suma es par, es decir, $\lnot p$. V.

**Conclusión:** las dos implicaciones se cumplen → son **equivalentes**.

---

## Ejercicio 2 — Producto par

$p$: «$ab$ es par» · $q$: «alguno de los dos factores es par» (puede ser uno o los dos).

**($q \to p$) · método directo.** Si $a = 2m$, entonces $ab = 2(mb)$, y $mb$ es entero, así que $ab$ es par. Si es $b$ el par, es igual por la conmutatividad. V.

**($p \to q$) · método contraposición.** Probamos $\lnot q \to \lnot p$. La negación de «alguno es par» es «**ninguno es par**», es decir, **los dos son impares** (ley de De Morgan: $\lnot(A \lor B) = \lnot A \land \lnot B$). Sean $a = 2m + 1$ y $b = 2n + 1$:
$$ab = (2m+1)(2n+1) = 4mn + 2m + 2n + 1 = 2(2mn + m + n) + 1,$$
que es impar, es decir, $\lnot p$. V.

**Conclusión:** son **equivalentes**.

> [!tip] Aprovecha lo anterior
> Negar los dos lados del ejercicio 2 da otro resultado: «$ab$ es impar si y solo si **los dos** factores son impares». Aparece en la ampliación de más abajo.

---

## Ejercicio 3 — El Sol y la rotación de la Tierra

$p$: «el Sol saldrá por el este» · $q$: «el sentido de rotación de la Tierra sigue siendo el mismo (de oeste a este)».

Este enunciado **no es matemático** sino físico. Hay dos formas de verlo:

1. **Por la tabla.** Hoy $p$ es V y $q$ es V. La fila V–V de la tabla del bicondicional da **V**.
2. **Por las dos implicaciones**, con la explicación física:
   - ($q \to p$): si la Tierra sigue girando como ahora, el Sol sale por el este. V.
   - ($p \to q$), por contraposición: si el sentido de giro cambiara ($\lnot q$), el Sol saldría por el oeste ($\lnot p$). V.

**Conclusión:** el bicondicional es **verdadero**. *(Añadido)* La V depende de las leyes de la física que damos por ciertas, a diferencia de los ejercicios 1 y 2, que se demuestran.

---

## Resumen

| # | Enunciado | $q \to p$ | $p \to q$ | ¿Equivalentes? | Método |
|:-:|---|:-:|:-:|:-:|---|
| 1 | Suma impar ⟺ un sumando impar y otro par | V | V | **Sí** | directa + contraposición |
| 2 | Producto par ⟺ algún factor par | V | V | **Sí** | directa + contraposición |
| 3 | Sol sale por el este ⟺ la rotación no cambia | V | V | **Sí** | tabla (V–V) o razonamiento físico |

---

## Ampliación (casos nuevos para practicar)

Decide si cada afirmación es un «si y solo si» verdadero. Primero hazlo tú.

**A1.** Un entero es múltiplo de 10 si y solo si es múltiplo de 2 y de 5.

> [!solution]- Solución
> **Verdadero.**
> - ($\to$) Si $n = 10k$, entonces $n = 2(5k) = 5(2k)$.
> - ($\leftarrow$) Si $n = 2a = 5b$, entonces $n = 5n - 4n = 5(2a) - 4(5b) = 10a - 20b = 10(a - 2b)$, múltiplo de 10.
>
> Es el mismo truco que en el ejemplo de clase del 6 ($n = 3n - 2n$): se busca una combinación de $n$ que dé el múltiplo buscado.

**A2.** Un entero es múltiplo de 8 si y solo si es múltiplo de 2 y de 4.

> [!solution]- Solución
> **Falso.** Solo se cumple una implicación.
> - ($\to$) V: $n = 8k = 2(4k) = 4(2k)$.
> - ($\leftarrow$) **F**. Contraejemplo: 4 es múltiplo de 2 y de 4, pero no es múltiplo de 8.
>
> Diferencia con A1: 2 y 5 no tienen ningún factor en común; 2 y 4 sí (el 2). Fíjate en cómo cambia la respuesta según los números.

**A3.** El producto de dos enteros es impar si y solo si los dos factores son impares.

> [!solution]- Solución
> **Verdadero.** Se obtiene negando los dos lados del ejercicio 2.
> - Ejercicio 2: $ab$ par ⟺ ($a$ par $\lor$ $b$ par).
> - Negando ambos lados: $\lnot(ab \text{ par}) \iff \lnot(a \text{ par} \lor b \text{ par})$.
> - Aplicando De Morgan: $ab$ impar ⟺ ($a$ impar $\land$ $b$ impar), porque en $\mathbb{Z}$ «no par» es «impar».
>
> Si los dos son impares: $(2m+1)(2n+1) = 2(2mn + m + n) + 1$ es impar.

> [!todo] Para entregar o archivar
> Exporta tu resolución a mano a PDF y enlázala aquí con `![[nombre-del-pdf.pdf]]`.

## Enlaces

- Clase: [[LMD-S02 - Lógica proposicional]]
- Tema: [[LMD-T1 - Lógica proposicional]]
- Conceptos: [[Múltiplos y divisibilidad]] · [[Condición necesaria y suficiente]] · [[Implicación, recíproco y contraejemplo]]
- Método y normas: [[LMD - Material de exalumnos]] · [[LMD - Declaración del uso de IA]]
