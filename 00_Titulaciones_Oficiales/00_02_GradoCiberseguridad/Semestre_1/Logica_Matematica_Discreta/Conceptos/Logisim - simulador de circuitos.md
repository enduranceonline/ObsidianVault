---
tipo: herramienta
asignatura: Lógica y Matemática Discreta
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
origen: "[[LMD-S01 - Tutoría inicial]]"
enlace: https://logisim.app/
temas: [T1]
tags: [herramienta, logisim, circuitos-logicos, algebra-de-boole, LMD]
---

# Logisim — simulador de circuitos lógicos

> **Enlace (en `Material_Docente` del campus):** https://logisim.app/
> Es un software educativo gratuito para **diseñar, simular y visualizar circuitos lógicos digitales** de forma gráfica. La versión web ejecuta el Logisim clásico (2.7.2) directamente en el navegador, sin instalación ni registro. Es de código abierto (licencia GPL v2).
> **Dónde encaja:** Tema 1, sobre todo en tablas de verdad (1.3), leyes lógicas (1.4), álgebra de Boole (1.5), puertas lógicas (1.6) y circuitos (1.7), es decir, en las sesiones S2–S4 y la **Evidencia 1**.

## Para qué lo vamos a usar

No sustituye a hacer los ejercicios a mano (en el examen no habrá Logisim). Lo usaremos para **comprobar** y **visualizar**:

| Uso | Qué compruebo | Tipo de ejercicio ([[LMD - Material de exalumnos\|guía de exalumnos]]) |
|---|---|---|
| Fórmula → circuito → tabla | Que mi tabla de verdad está bien y la clasificación (tautología, contradicción o contingencia) | Tipo 1 |
| Circuito → función | Que he leído bien el circuito del enunciado | Tipo 3 |
| Dos circuitos, misma tabla | Que dos fórmulas son **equivalentes** (De Morgan, $p \to q \equiv \lnot p \lor q$…) | Tipo 2 |
| Tabla → expresión mínima | Que mi simplificación por álgebra de Boole es correcta | 1.5 |
| Solo NAND / solo NOR | Que entiendo la universalidad de NAND y NOR | 1.6–1.7 |

## Traducción lógica ↔ Logisim

| Lógica (T1) | Boole (1.5) | Logisim |
|---|---|---|
| V / F | 1 / 0 | 1 (verde claro) / 0 (verde oscuro) |
| $\lnot p$ | $\overline{p}$ | puerta **NOT** · en expresiones: `~p` o `!p` |
| $p \land q$ | $p \cdot q$ | puerta **AND** · `p q` o `p & q` |
| $p \lor q$ | $p + q$ | puerta **OR** · `p + q` o `p \| q` |
| $p \oplus q$ | $p \oplus q$ | puerta **XOR** · `p ^ q` |
| $\lnot(p \land q)$ | $\overline{p \cdot q}$ | puerta **NAND** |
| $\lnot(p \lor q)$ | $\overline{p + q}$ | puerta **NOR** |
| $\lnot(p \oplus q)$ (equivale a $p \leftrightarrow q$) | $\overline{p \oplus q}$ | puerta **XNOR** |
| $p \to q$ | $\overline{p} + q$ | no hay puerta propia: **NOT + OR** |

> [!tip] Implicación y bicondicional en un circuito
> No existe la puerta «→». Se construye con la equivalencia $p \to q \equiv \lnot p \lor q$, es decir, un NOT en $p$ y luego un OR con $q$. El bicondicional es exactamente la **XNOR**.

## Interfaz básica

- **Herramienta mano (Poke)**: hace clic en las entradas para cambiar 0 ↔ 1 y ver cómo se propaga la señal.
- **Herramienta flecha (Edit)**: coloca, mueve y conecta componentes.
- **Herramienta texto (A)**: pone etiquetas.
- **Biblioteca `Gates`**: NOT, AND, OR, NAND, NOR, XOR, XNOR… En sus atributos se elige el número de entradas.
- **Biblioteca `Wiring`**: *Pin*. Un pin **cuadrado es una entrada** y un pin **redondo es una salida**.
- Los cables se dibujan arrastrando desde un punto de conexión a otro.

> [!important] Etiqueta siempre los pines
> Pon a los pines de entrada la etiqueta `p`, `q`, `r` y a la salida algo como `F`. Así, el análisis de circuitos usa tus nombres y la tabla sale con la misma notación que en clase.

## Flujos de trabajo

### A. Comprobar una tabla de verdad o clasificar una fórmula (Tipo 1)

1. Haz primero la tabla **a mano**.
2. En Logisim, monta el circuito de la fórmula: un pin por variable y una puerta por conector, de dentro hacia fuera.
3. Ve a **Project → Analyze Circuit** y abre la pestaña **Table**.
4. Compara la columna de salida con la tuya:
   - toda la columna a 1 → **tautología**;
   - toda a 0 → **contradicción**;
   - mezcla → **contingencia**.

*Ejemplo:* $p \lor \lnot p$ (NOT en $p$ y OR con $p$) da la salida siempre a 1, así que es tautología. Es la «Tal vez llueva o tal vez no» de [[LMD-T1 - Lógica proposicional]].

### B. Obtener la función de un circuito dado (Tipo 3)

1. Copia el circuito del enunciado en Logisim.
2. Resuélvelo **a mano**: de izquierda a derecha, pon nombre a la salida de cada puerta (A, B, C…) y combínalas.
3. **Project → Analyze Circuit → pestaña Expression** y compara con tu resultado.

### C. Comprobar una equivalencia (De Morgan, Tipo 2)

Monta las dos fórmulas como **dos salidas** del mismo circuito, con las mismas entradas. Por ejemplo, `F1` = NOT(AND(p, q)) y `F2` = OR(NOT p, NOT q). En la pestaña **Table**, si las dos columnas coinciden fila a fila, las fórmulas son **equivalentes**.

### D. De tabla o expresión a circuito simplificado (1.5–1.7)

1. **Window → Combinational Analysis** (o desde *Analyze Circuit*).
2. Define las entradas y salidas, y rellena la **Table** o escribe la fórmula en **Expression**.
3. La pestaña **Minimized** muestra la expresión mínima (suma de productos o producto de sumas) y el mapa de Karnaugh.
4. **Build Circuit** genera el circuito. Tiene opciones como «solo puertas de 2 entradas» y «solo NAND».

> [!warning] Usa la minimización como corrector, no como atajo
> En el examen hay que **justificar** la simplificación con las leyes del álgebra de Boole (De Morgan, absorción, distributiva…). Logisim solo te dice si has llegado al resultado correcto, no cómo.

## Primer ejercicio sugerido (conjunción, S1)

1. Coloca dos pines de entrada `p` y `q`, una puerta AND y un pin de salida `F`.
2. Con la mano, prueba las 4 combinaciones. Solo `p=1, q=1` enciende `F`, como en la tabla de [[LMD-T1 - Lógica proposicional#1.2.1 Conjunción|la conjunción]].
3. Cambia AND por OR, NAND, NOR y XOR, y anota sus tablas. Así tendrás adelantado el 1.6.

## Guardar el trabajo

Los circuitos son archivos `.circ`. Guárdalos en `Clases/SesionX/adjuntos/` o en `Ejercicios/` con un nombre descriptivo (por ejemplo `T1_DeMorgan.circ`) y enlázalos desde la nota del ejercicio. En la versión web, comprueba la primera vez que **File → Save** descarga el archivo correctamente antes de dedicarle mucho tiempo a un circuito.

## Limitaciones

- Solo sirve para el **Tema 1**: lógica proposicional, Boole y circuitos. No ayuda con predicados (T2), inducción (T3) ni grafos (T4).
- Trabaja con 0/1 y puertas. Para $\to$ y $\leftrightarrow$ hay que traducir antes (ver la tabla de arriba).

Relacionado: [[LMD - Metodología de estudio]] · [[Propiedades conmutativa, asociativa y distributiva]] · [[LMD-T1 - Lógica proposicional]]
