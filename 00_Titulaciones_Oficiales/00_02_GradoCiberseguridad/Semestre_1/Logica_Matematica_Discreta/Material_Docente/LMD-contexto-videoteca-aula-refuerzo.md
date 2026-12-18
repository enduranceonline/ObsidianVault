---
tipo: contexto-proyecto
asignatura: Lógica y Matemática Discreta (02GCIB)
profesora: Inma Garcés Andrés
fecha: 2026-11-30
fuente: 9 capturas de la Videoteca del campus, aportadas por el alumno
alcance: contexto para el asistente. NO son apuntes ni se llevan al vault
tags: [LMD, contexto, videoteca, aula-refuerzo, refuerzo, T1, T2]
---

# LMD — Contexto: vídeos de la Videoteca («Aula Refuerzo»)

## Resumen

- La profesora ha publicado en la Videoteca del campus **8 vídeos cortos de refuerzo** (47 min 14 s en total) sobre conectores, álgebra de Boole, funciones booleanas, puertas, circuitos, enunciados lógicos, predicados y universos, y cuantificadores. Cubren el **Tema 1 y el Tema 2**.
- Son vídeos **de 2020**: la Videoteca muestra la fecha 28/07/2020, el ponente figura como «Aula Refuerzo» (no es Inma) y llevan la etiqueta «ESCT» (no sé qué significa). Es material reaprovechado de otra edición: la notación y alguna formalización difieren de las de Inma.
- **Solo conozco un fotograma por vídeo.** El alumno aportó capturas, no los enlaces ni el audio. Todo lo de abajo es lo visible en esos fotogramas. Lo marcado **[inferido]** es deducción mía; los cálculos están comprobados.
- Son **refuerzo**. Manda siempre lo de Inma: diapositivas (`TEMA1corto_LMD.pdf`, `TEMA2corto_LMD.pdf`), guía de estudio y su procedimiento.

## Cómo usar este contexto

- El alumno pidió el 30/11/2026 **no hacer apuntes** de estos vídeos: no crear notas de Obsidian sobre ellos salvo petición expresa.
- Al apoyarse en un vídeo, citar título y minuto del fotograma, y decir que solo se conoce ese fotograma.
- Si la notación o el criterio del vídeo difieren de los de Inma, usar los de Inma y avisar.
- No resolver aquí ejercicios de la hoja `Ejs_Tema_1.pdf`; solo se anota qué vídeo se parece a qué apartado.

## Inventario

| # | Vídeo | Duración | Fotograma | Tema · sesión afín |
|:-:|---|:-:|:-:|---|
| 1 | Ejemplos de conectores lógicos | 4:47 | 0:36 | T1 · S2 |
| 2 | Álgebra de Boole | 9:12 | 2:58 | T1 · S3 |
| 3 | Funciones booleanas | 5:40 | 3:59 | T1 · S3–S4 |
| 4 | Puertas lógicas | 7:12 | 5:45 | T1 · S4 |
| 5 | Circuitos lógicos | 5:07 | 4:56 | T1 · S4 |
| 6 | Enunciados lógicos y valores de verdad | 4:11 | 2:27 | T1 · S1–S2 |
| 7 | Predicados y universos | 5:57 | 5:29 | T2 · S5 |
| 8 | Cuantificadores | 5:08 | 3:17 y 4:55 | T2 · S5–S6 |

Las dos capturas de «Cuantificadores» son **el mismo vídeo** (mismo título, duración y fecha) en dos instantes distintos.

## Qué se ve en cada fotograma

**1. Ejemplos de conectores lógicos (0:36).** Diapositiva con «$P \to Q$» y una tabla por rellenar: filas VV, VF, FV, FF y columnas $P$, $Q$, $P \land Q$ (AND), $P \lor Q$ (OR) y $(P \land Q) \to (P \lor Q)$. Está vacía; el vídeo empieza a rellenarla. Usa mayúsculas. La última columna es el mismo enunciado que el apartado 2a de ampliación de `Ejs_Tema_1.pdf` (no se resuelve aquí).

**2. Álgebra de Boole (2:58).** Tabla manuscrita 3×3 con cabeceras 0 y 1 y un símbolo en la esquina que parece «∨». Filas: 0 → (0, 1); 1 → (1, 1). **[inferido]** Es la tabla de la suma booleana (OR). Usa 0/1 en vez de V/F (V = 1, F = 0).

**3. Funciones booleanas (3:59).** «Sea $f: \mathbb{B}^2 \to \mathbb{B}$, $f(x,y) = \bar{x} \cdot \overline{(x \cdot y)}$». Evalúa en los cuatro puntos: $f(0,0) = 1$, $f(0,1) = 1$, $f(1,0) = 0$, $f(1,1) = 0$. Una llave roja indica que la salida coincide con $\bar{x}$. Comprobado. Algebraicamente: $\bar{x} \cdot (\bar{x} + \bar{y}) = \bar{x}$ (De Morgan y absorción; añadido). Método: evaluar en cada punto de $\mathbb{B}^2$ y leer la tabla.

**4. Puertas lógicas (5:45).** XOR de **tres entradas**, 8 filas: 000→0, 001→1, 010→1, 011→0, 100→1, 101→0, 110→0, 111→1. Comprobado: la salida es 1 cuando el **número de unos es impar** (paridad). Con tres entradas no significa «exactamente una». *(Añadido)* La paridad es la base del XOR bit a bit de Criptografía.

**5. Circuitos lógicos (4:56).** Circuito con entradas A y B, dos NOT, dos AND y una OR, con los valores 0/1 anotados en cada cable. Tabla final (filas A, columnas B): 00→0, 01→1, 10→1, 11→0. **[inferido]** Lectura del dibujo: $(\lnot A \land B) \lor (A \land \lnot B)$, es decir, una XOR construida con NOT, AND y OR. Coincide con la tabla (comprobado). Método: propagar los valores cable a cable.

**6. Enunciados lógicos y valores de verdad (2:27).** Diapositiva «Contradictoria» con cuatro ejemplos: «Todos los meses tienen 31 días» (subrayado «31 días»), «El agua es agria o amarga» (subrayados «agria» y «amarga»), «Gandalf es un mago y no tiene barba» y «Yo mido 1,90 m y mi amigo 1,80 m, ergo él es más alto que yo». **[inferido]** Los subrayados marcan la parte que hace falsa la afirmación. Solo se ve el apartado «Contradictoria»; el vídeo probablemente trata también tautológica y contingente, pero no es visible.

**7. Predicados y universos (5:29).** Enunciado: «Teniendo el algoritmo dentro del universo $U = \mathbb{Z}$ tal que $x, y \in U$ y los siguientes predicados que forman nuestro algoritmo:
1. Si $Y > X$ resolver $Y = X$, si no $X = Y + 1$.
2. $X = 2y$, entonces $Y = Y - X$, si no $X = X - Y$.
3. Si $X = 0$ o $Y = 1$, $X = 3$, si no $Y = Y + 2$.
4. Asignar $X = Y + 3$, e $Y = X - 2$.»

Tabla $(x, y)$: (2, 1), (2, 1), (2, −1), (2, 1), (4, 0). **[inferido]** Es la traza del estado inicial y de cada paso. Reproducida paso a paso: cuadra exactamente.

**8. Cuantificadores (3:17 y 4:55).**
- *Existencial o particular:* «Algunos X viven en los árboles», «Existen más de 10 Y» (subrayados «Algunos», «Existen»).
- *Universal o referencial:* «Todos son X», «Siempre hay una Y» (subrayados «Todos», «Siempre»).
- *Predicado compuesto:* «Hay elefantes en África», con $P(x)$ = ser elefante y $Q(x)$ = estar en África, se escribe $P(x)$ AND $Q(x)$. «Siempre llueve los martes», con $P(x)$ = haber lluvia y $Q(x)$ = ser martes, se escribe $P(x) \to Q(x)$.
- *Negados:* «Todo x cumple P y Q, no cumple R» → $P(x)$ AND $Q(x) \to \lnot R(x)$; «Algún x que cumple P o no cumple Q» → $P(x)$ OR $\lnot Q(x)$.
- *Combinados:* «Cualquier número natural se suma con otro número natural, dará un número natural» (sin formalizar en el fotograma). *(Añadido)* Forma probable: $\forall x, y \in \mathbb{N},\ x + y \in \mathbb{N}$.
- En los fotogramas no se ven los símbolos $\forall$ ni $\exists$ delante de las fórmulas.

## Puntos a vigilar (erratas y matices)

1. **Errata probable, vídeo 8 (3:17):** «Siempre llueve los martes» se formaliza como $P(x) \to Q(x)$ con $P$ = haber lluvia y $Q$ = ser martes. Eso se lee «si llueve, es martes», que es la dirección contraria. Lo correcto es $\forall x\,[Q(x) \to P(x)]$ («todo martes llueve»), salvo que $P$ y $Q$ estén intercambiados en la definición. *(Añadido)* Regla práctica: «hay… que son…» va con $\exists$ y $\land$; «todo… es…» va con $\forall$ y $\to$.
2. **«Cuantificadores negados», vídeo 8 (4:55):** el fotograma muestra negaciones **dentro** del predicado, no la negación de un cuantificador. La regla de Inma está en `TEMA2corto_LMD.pdf` (apartado «Propiedades», De Morgan generalizadas): $\lnot[\forall x, p(x)] \equiv \exists x : \lnot p(x)$ y $\lnot[\exists x : p(x)] \equiv \forall x, \lnot p(x)$.
3. **Ejemplos de «Contradictoria», vídeo 6:** son falsos por hechos del mundo (calendario, sabor del agua), por la descripción de un personaje de ficción o por una deducción errónea, no por su forma lógica ($p \land \lnot p$). Con el criterio de Inma («siempre falsa, independientemente de la situación o el contexto») su clasificación es menos clara que en el vídeo. En el examen, ceñirse a los ejemplos y al criterio de Inma, y ante la duda preguntar en el foro. Ver la nota «Matiz de rigor» del Tema 1 en el vault.
4. **Asignación simultánea, vídeo 7:** la tabla solo cuadra si en «Asignar $X = Y + 3$, e $Y = X - 2$» las dos asignaciones usan los valores **anteriores** de $X$ e $Y$: da $(4, 0)$. Una asignación secuencial daría $(4, 2)$. No confundir con la duda pendiente de sustituciones en unificación (Tipo 7 de la guía de exalumnos), aunque ambas tratan de aplicar cambios a la vez o uno tras otro.
5. **Enfoque distinto al de Inma, vídeo 7:** presenta los «predicados» como condiciones de un algoritmo. `TEMA2corto_LMD.pdf` los define como afirmaciones con variables que se evalúan en un universo. El vídeo sirve solo para la intuición de universo ($U = \mathbb{Z}$).
6. **Notación:** los vídeos usan $P$, $Q$ en mayúsculas, AND/OR, y en Boole el punto y la barra ($\cdot$, $\bar{x}$). Inma usa $p$, $q$, $\land$, $\lor$, $\lnot$ y $\forall x, p(x)$ / $\exists x : p(x)$.

## Relación con el material del proyecto

| Vídeo | Dónde encaja |
|---|---|
| 1, 6 | `TEMA1corto_LMD.pdf`, conectores y tipos de proposición; `Ejs_Tema_1.pdf` |
| 2, 3, 4, 5 | `TEMA1corto_LMD.pdf`, álgebras de Boole; apartados 1.5–1.7 de la guía de estudio; Tipo 3 de `guia_completa_LMD_v2.pdf`; ejercicio 3 y ampliación 4 de `Ejs_Tema_1.pdf` (circuitos → función booleana) |
| 7 | `TEMA2corto_LMD.pdf`, «Universos». Cubre el hueco «universo o dominio de los predicados» que la guía de exalumnos no trata |
| 8 | `TEMA2corto_LMD.pdf`: cuantificador universal y existencial, interacción (el orden importa), propiedades, De Morgan generalizadas |

## Pendiente

- No tengo las URL de los vídeos. Si el alumno las pega, o pega los subtítulos o la transcripción, conviene ampliar este documento con el contenido completo.
- Confirmar con Inma (foro o tutoría) la errata del vídeo 8 y el criterio de clasificación de los ejemplos «Contradictoria».
