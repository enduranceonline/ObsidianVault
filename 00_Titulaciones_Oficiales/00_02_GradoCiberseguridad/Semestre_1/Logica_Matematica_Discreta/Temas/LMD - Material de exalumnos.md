---
tipo: material-apoyo
origen: exalumnos (no oficial)
asignatura: Lógica y Matemática Discreta
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
archivos: ["[[guia_completa_LMD_v2.pdf]]", "[[Tablas de PODER Tema 3.pdf]]"]
revisado: 2026-10-25
tags: [LMD, material-apoyo, exalumnos, ejercicios]
---

# LMD — Material de exalumnos (revisado)

> [!warning] Material no oficial
> Lo han compartido exalumnos y, según ellos, les ayudó mucho. Lo he revisado ejercicio por ejemplo (resultados abajo) y es **fiable en general**, pero:
> - es de una **edición anterior**, así que la notación o el temario pueden haber cambiado;
> - ante cualquier diferencia, mandan las diapositivas de la profesora y la [[02GCIB_GdE.pdf|Guía de estudio]];
> - si lo usas para una evidencia del portafolio, **reelabora con tus palabras** (ver [[LMD - Declaración del uso de IA]] y las normas de plagio).

## 1. Guía completa: 17 tipos de ejercicio

Archivo: [[guia_completa_LMD_v2.pdf]]

Es un **recetario de examen**: para cada tipo de ejercicio da el algoritmo paso a paso, las fórmulas clave, un ejemplo resuelto y las trampas frecuentes. Ojo con la numeración: el T4 va 16 → 14 → 15, y hay un «13b».

| Tema | Tipo | Ejercicio | Sesión | Herramienta extra |
|---|---|---|---|---|
| **T1** | 1 | Tablas de verdad y clasificación | S2 | [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos\|Logisim]] (flujo A) |
| | 2 | Leyes de De Morgan, negación de la implicación | S2–S3 | Logisim (flujo C) |
| | 3 | Función booleana de un circuito | S4 | Logisim (flujo B) |
| **T2** | 4 | Formalizar enunciados con cuantificadores | S5–S6 | |
| | 5 | Comparar enunciados (distribución de ∀ y ∃) | S6 | |
| | 6 | Negar cuantificadores | S6 | |
| | 7 | Sustituciones | S7 | |
| | 8 | Unificación | S7 | |
| **T3** | 9 | Recurrencia con una raíz ($x_n = P\,x_{n-1}$) | S8 | [[Tablas de PODER Tema 3.pdf\|Tablas de PODER]] |
| | 10 | Recurrencia con dos raíces distintas | S8 | Tablas de PODER |
| | 11 | Recurrencia con raíz doble | S8 | Tablas de PODER |
| | 12 | Inducción sobre sumas | S9 | Tablas de PODER |
| | 13 | Inducción sobre recurrencias (fuerte) | S10 | Tablas de PODER |
| | 13b | Inducción sobre divisibilidad | S9 | [[Múltiplos y divisibilidad]] |
| **T4** | 16 | Matriz de adyacencia | S11 | |
| | 14 | Caminos y ciclos eulerianos | S11 | |
| | 15 | Algoritmo de Dijkstra | S12 | |

### Verificación de los ejemplos resueltos

He recalculado todos los ejemplos numéricos: **todos son correctos**. Destaco las comprobaciones de los de T3, que son los más propensos a errores:

| Tipo | Ejemplo | Comprobación |
|---|---|---|
| 10 | $x_0=0,\ x_1=6,\ x_n = x_{n-1} + 2x_{n-2}$ → $x_n = 2\cdot2^n - 2(-1)^n$ | $x_2 = 6 + 0 = 6$; fórmula: $8 - 2 = 6$ ✓ |
| 11 | $x_0=2,\ x_1=8,\ x_n = 6x_{n-1} - 9x_{n-2}$ → $x_n = (2 + \tfrac{2}{3}n)\,3^n$ | $x_2 = 48 - 18 = 30$; fórmula: $\tfrac{10}{3}\cdot 9 = 30$ ✓ |
| 13b | $(2n+1)^2 - 1$ es divisible por 8 | $(2m+3)^2 - 1 = [(2m+1)^2 - 1] + 8(m+1)$ ✓ |
| 8 | Unificación de $p(a,x,f(g(y)))$ y $p(z,f(z),f(u))$ | $\sigma = (z\mid a;\ x\mid f(a);\ u\mid g(y))$ ✓ |

### Puntos a vigilar (correcciones y matices)

> [!check] 1. Notación confusa en el Tipo 10
> Usa $a$ y $b$ para **tres cosas**: los coeficientes de la recurrencia, las constantes de la solución y los coeficientes de la fórmula de segundo grado. Es fácil equivocarse. Recomiendo la notación de las Tablas de PODER:
> - recurrencia $x_n = P\,x_{n-1} + Q\,x_{n-2}$;
> - polinomio característico $r^2 - Pr - Q = 0$, con $D = P^2 + 4Q$ y $r = \frac{P \pm \sqrt{D}}{2}$;
> - solución $x_n = A\,r_1^n + B\,r_2^n$, o bien $x_n = (A + Bn)\,r^n$ si la raíz es doble.

> [!check] 2. Sustituciones «encadenadas» (Tipo 7)
> El documento dice que, «según tu profesora», las sustituciones se aplican **una tras otra**. En el ejemplo da igual, pero **no siempre** coincide con aplicarlas a la vez. Con $\sigma = (x\mid y;\ y\mid a)$ sobre $p(x, y)$:
> - una tras otra: $p(y, y)$ y luego $p(a, a)$;
> - a la vez: $p(y, a)$.
> **Pendiente: comprobar el criterio en las diapositivas del T2 (S7)** o preguntarlo en el foro.

> [!check] 3. Grado de un vértice (Tipo 14)
> Hay una frase contradictoria: en un sitio dice «las repetidas cuentan doble» y en otro que cada arista suma 1. Lo correcto es:
> - cada **arista múltiple** suma **1** al grado de cada extremo;
> - un **bucle** (arista de un vértice a sí mismo) suma **2**.

> [!check] 4. Falta una condición en el teorema de Euler (Tipo 14)
> El criterio de «0 vértices impares → ciclo; 2 impares → camino» exige que el grafo sea **conexo** (sin contar vértices aislados). Un grafo con dos triángulos separados tiene 0 impares y, sin embargo, no tiene ciclo euleriano.

> [!check] 5. Dijkstra exige pesos no negativos (Tipo 15)
> El algoritmo solo es correcto si **todos los pesos son ≥ 0**. Conviene decirlo al justificarlo.

### Huecos (no cubiertos, hay que completarlos con el material oficial)

- **T1:** simplificación con las leyes del **álgebra de Boole** (absorción, idempotencia…), formas normales y obtener una función a partir de su tabla (minitérminos), y la puerta **XNOR**. Para comprobar todo esto sirve Logisim (flujo D).
- **T2:** **resolución** (el temario habla de unificación y resolución) y el universo o dominio de los predicados.
- **T4:** tipos de grafos, árboles y árbol generador (apartados 4.1–4.3 de la Guía de estudio).

## 2. Tablas de PODER (Tema 3)

Archivo: [[Tablas de PODER Tema 3.pdf]] — chuleta de una página.

Son tres tablas de «qué necesito / qué hago» para el T3:

1. **Recurrencias lineales de orden 2**, $x_n = P\,x_{n-1} + Q\,x_{n-2}$. Se calcula $D = P^2 + 4Q$ y hay dos columnas: dos raíces distintas o raíz doble ($D = 0$, $r = P/2$). Para el orden 1, $x_n = x_0\,P^n$.
2. **Inducción sobre sumas**, llamando **A** al sumando (con $k$) y **B** a la fórmula del resultado (con $n$):
   - caso base: $n=1$ en B y $k=1$ en A;
   - hipótesis: $n=m$ en B;
   - destino: $n=m+1$ en B;
   - último término: $k=m+1$ en A;
   - demostración: **hipótesis + último término = destino**.
3. **Inducción fuerte** sobre recurrencias:
   - caso base: $n = 0$ y $n = 1$ en la fórmula;
   - hipótesis: $m-1$ y $m-2$;
   - se sustituye la hipótesis dentro de la recurrencia y se simplifica hasta llegar al destino.

**Verificación:** fórmulas correctas. El ejemplo $\sum_{k=1}^{n}(5k+2) = \frac{n(5n+9)}{2}$ es cierto: $5\cdot\frac{n(n+1)}{2} + 2n = \frac{5n^2 + 9n}{2}$ ✓.

> [!tip] Lo mejor de este documento
> El método «A / B» convierte la inducción en algo mecánico. Úsalo como **guion**, pero en el examen escribe la demostración completa con palabras («Por hipótesis de inducción…»).

## 3. Cómo integrarlo

- Cuando empecemos cada tema, cada **Tipo** de la guía se convertirá en una nota de `Ejercicios/` con el algoritmo, un ejemplo de la guía, ejercicios de las diapositivas y la comprobación (con Logisim en T1).
- Las Tablas de PODER se integrarán en la nota del Tema 3 cuando lleguemos (S8, 01/12/2026).
- Visión general del método: [[LMD - Metodología de estudio]].
