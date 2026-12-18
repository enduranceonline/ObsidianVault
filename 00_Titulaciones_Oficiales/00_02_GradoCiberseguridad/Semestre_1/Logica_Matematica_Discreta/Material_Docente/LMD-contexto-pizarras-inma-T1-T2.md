---
tipo: contexto-proyecto
asignatura: Lógica y Matemática Discreta (02GCIB)
profesora: Inma Garcés Andrés
fecha: 2026-11-30
fuente: T1_LMD_2627_apuntes2..5.pdf y T2_LMD_2627_apuntes1..3.pdf (subidos por el alumno), más un enlace de Wordwall
alcance: contexto para el asistente. NO son apuntes ni se llevan al vault
tags: [LMD, contexto, pizarras, apuntes-profesora, T1, T2]
---

# LMD — Contexto: versiones de «apuntes» de Inma (T1 y T2) y Wordwall

## Resumen

- Los 7 PDF son **las diapositivas de Inma (Tema 1 y Tema 2) con sus pizarras manuscritas de clase intercaladas**. Son escaneos sin texto: lo he leído por imagen y OCR.
- Cada versión es la anterior **más las pizarras de las clases nuevas**. Las diapositivas no cambian: solo se re-renderizan (diferencias de píxeles sin contenido nuevo). Lo que cambia entre versiones son **páginas manuscritas añadidas**.
- La versión `T1_LMD_2627_apuntes1_red.pdf` ya está en el proyecto y termina en «conjunción», sin pizarras. Las demás no cabían.
- Las pizarras son **lo que Inma hizo y cómo lo hizo**: es el método que evalúa. Prevalece sobre vídeos, guía de exalumnos y cualquier otra fuente.
- Estas pizarras incluyen ejemplos de método (contraejemplo, testigos, reducción al absurdo, sustitución) que no están en las diapositivas.

## Qué versión añade qué

La numeración de página es la del PDF de la última versión. **El orden entre versiones es seguro; qué sesión corresponde a cada una es inferido**, salvo S2.

| Versión | Páginas con pizarra | Contenido nuevo | Sesión |
|---|---|---|---|
| T1 apuntes1 (en el proyecto) | ninguna | termina en «conjunción» | S1 [inferido] |
| T1 apuntes2 | 30, 32, 42, 61–65, 71, 75, 77 | clasificación de enunciados, ∧, ∨, →, condición necesaria y suficiente, ↔, negación, equivalencia | S2 (**coincide con tus apuntes de S2**) |
| T1 apuntes3 | 130 | tablas de $+$ y $\cdot$ booleanos; evaluar $f(x,y,z)=\bar{x}\cdot z+y$ | S3 (**confirmado** por los apuntes de clase del alumno: las diapositivas anotadas llegan hasta funciones booleanas) |
| T1 apuntes4 | 131, 145, 165, 166, 167 | deberes de funciones booleanas; construcción de una XOR; circuito ⇄ expresión | S4 (**confirmado** por los apuntes del alumno, 02/12) |
| T1 apuntes5 | 132, 168, 169 (y anotaciones en 141–163) | resumen manuscrito de las 7 puertas; equivalencia de circuitos con tablas de verdad | S4 (**confirmado**) |
| T2 apuntes1 | 12, 14, 32, 33 | predicados, universo, ∀ (contraejemplo), deberes de traducción | S5 o posterior [inferido] |
| T2 apuntes2 | 34, 45, 46, 47, 48, 54 | ∃, $\exists !$, 43 naturales, absurdo | [inferido] |
| T2 apuntes3 | 74, 91, 108, 111, 114 | negación de cuantificadores, sustitución, unificación | [inferido] |

Orden de contenidos de las diapositivas.
- **T1:** proposiciones → conectores → álgebras de Boole → funciones booleanas → puertas (OR, AND, XOR, NOT, NOR, NAND, XNOR) → circuitos → suma binaria → semisumador.
- **T2:** predicados → universos → cuantificador universal → existencial → interacción → implicación lógica → equivalencia lógica → propiedades → sustitución → unificación → algoritmo de unificación → resolución.

## Contenido de las pizarras del Tema 1

- **p. 30.** Clasificación: «La Tierra es plana» (contradictoria); «3+6=8» (contradictoria); «La temperatura del núcleo del Sol es de 6000 °C» (contingente); «$x+y=24$» (no es proposición); «¿Vas a la tienda?» (no); «Toma tu medicina» (no); «La selección mexicana ganará mañana la copa del mundo» (contingente).
- **p. 32 (∧).** «6 es par y positivo» V; «−3 es impar y positivo» F; «5 es negativo y primo» F; «14 es impar y negativo» F. Subraya cada parte en verde (se cumple) o rojo (no) y concluye.
- **p. 42 (∨).** «6 par o positivo» V; «−3 impar o positivo» V; «5 negativo o impar» V; «14 impar o negativo» F.
- **p. 61–62 (→).** «Ser múltiplo de 4 implica ser par» V, probado con $4x = 2\cdot2\cdot x = 2(2x)$. «Ser par implica ser múltiplo de 4» F, contraejemplo: 6. «Ser mayor que 10 implica ser mayor que 5» V (rotula *hipótesis* y *conclusión*; $x>10 \to x>10>5$). Su recíproco F con contraejemplos 6, 7, 9 (el 11 cumple ambas y no sirve de contraejemplo).
- **p. 63–65.** Define: $q$ es condición **necesaria** de $p$ si $p\to q$; $q$ es condición **suficiente** de $p$ si $q\to p$. «Ser múltiplo de 6» es suficiente, no necesaria, de «ser múltiplo de 3» ($6x = 2\cdot3\cdot x = 3(2x)$). «Número par ⟷ múltiplo de 2»: equivalentes, «si y solo si».
- **p. 71.** «El producto de dos reales no nulos es positivo si y solo si ambos tienen el mismo signo»: prueba las dos implicaciones por separado (→ y ←) con casos de signos.
- **p. 75 (negación).** $p$: «$3^2+4^2=5^2$» V → $\lnot p$: «$3^2+4^2\neq5^2$» F. $p$: «$24\le17$» F → $\lnot p$: «$24>17$» V. Marca con color el símbolo que cambia.
- **p. 77.** «Dos expresiones lógicas son equivalentes si su valor de verdad coincide para cualquier combinación de valores de las proposiciones que la integran».
- **p. 130.** Tablas de $+$ ($0+0=0$, $0+1=1+0=1+1=1$) y de $\cdot$. Evalúa $f(x,y,z)=\bar{x}\cdot z+y$ en los 8 puntos, **escribiendo cada sustitución** y enmarcando el resultado. Salidas en orden 000…111: 0, 1, 1, 1, 0, 0, 1, 1 (comprobado).
- **p. 131 (deberes).** $f(x,y)=\bar{x}\cdot\overline{(x\cdot y)}$ evaluada en los 4 puntos: 1, 1, 0, 0, así que $f=\bar{x}$. Simplificación con De Morgan y absorción: $\bar{x}\cdot(\bar{x}+\bar{y})=\bar{x}$. **Es la misma función que el vídeo 3.**
- **p. 132 (7 puertas, a mano).** Título «Versión "física" de una función booleana». OR $x+y$ (suma booleana); AND $x\cdot y$ (producto); XOR «o exclusiva», 1 cuando $x\neq y$; NOT $\bar{x}$; NOR $\overline{x+y}$ («1º OR, 2º NOT», 1 si $x=y=0$); NAND $\overline{x\cdot y}$ (0 si $x=y=1$); XNOR negación de XOR (1 si $x=y$). Llave «básicas»: OR, AND, NOT. Algunas anotaciones están junto a otra fila; por sus valores son de NOR y NAND. Etiqueta «(FORO)» sin interpretar; primer símbolo de OR ilegible.
- **p. 159–163.** Recuadro De Morgan: $\overline{+}=\cdot$, $\overline{\cdot}=+$, $\bar{\bar{x}}=x$. XNOR $=x\cdot y+\bar{x}\cdot\bar{y}$. Deberes: símbolo XNOR (p. 160), circuito A–G con AND, XNOR, NOT, OR, NOR, NAND, XOR (p. 161), tabla de $f=x\cdot y+\bar{z}$ (p. 162–163). Suma binaria $0011+1011=1110$ y semisumador ($S$=XOR, $C$=AND) en las diapositivas siguientes.
- **p. 145.** XOR construida con puertas: $\overline{x\cdot y}\cdot(x+y)$ (NAND y OR a una AND). Comprobado: 0, 1, 1, 0. Es **distinta** de la del vídeo 5; seguir la de Inma.
- **p. 165–167.** ① de circuito a expresión: $\overline{(x+y)}\cdot\bar{z}$ (OR → NOT → AND con $\bar{z}$ negada). ② de expresión a circuito (deberes): $f(x,y,z)=\overline{(x\cdot y)+z}$, 3 entradas, con la simplificación $(\bar{x}+\bar{y})\cdot\bar{z}$. Rotula la expresión de cada cable.
- **p. 168–169.** Deberes: comprobar si dos circuitos son equivalentes con tablas de verdad. Resolución: A $=\overline{x+y}$ y B $=\bar{x}\cdot\bar{y}$ dan la misma columna (1, 0, 0, 0) → **equivalentes** (De Morgan). Columnas separadas para cada cable intermedio.

## Contenido de las pizarras del Tema 2

- **p. 12 y 14.** $p(x)$: «$x$ es un reptil»; $p(\text{serpiente})$ V; $p(\text{gato})$ F. $p(x,y)$: «$x+y=3$»; $p(1,2)$ V; $p(1,1)$: «$1+1=3$» F.
- **p. 32.** $\forall x,y\in\mathbb{Z},\ x+y>0$ es **falso**, con contraejemplos $(-3,-2)$, $(-2,1)$, $(-2,-2)$, calculando la suma cada vez.
- **p. 33–34 (deberes, resuelto).** «La suma de $n$ racionales cualesquiera es racional». $U=\mathbb{Q}$, cuantificador $\forall$. Casos $n=2$, $n=3$ y general: $\forall q_1,\dots,q_n\in\mathbb{Q},\ \sum_{i=1}^{n}q_i\in\mathbb{Q}$. **Verdadera**: numerador y denominador enteros, denominador distinto de 0; ejemplo $\tfrac12+\tfrac12=1\in\mathbb{Q}$.
- **p. 45.** $\exists x,y\in\mathbb{Z}:\ x+y=10$ **verdadera** con 3 testigos: (3, 7), (5, 5), (−15, 25).
- **p. 46.** «Existen 43 números naturales cuyo producto es 27». Dos pasos: ① **Transcripción** $\exists x_1,\dots,x_{43}\in\mathbb{N}:\ x_1\cdots x_{43}=27$; ② **Veracidad o falsedad**: V con $x_1=3$, $x_2=9$, $x_3=\dots=x_{43}=1$ (3·9·1…1 = 27).
- **p. 47.** Cuantificador de unicidad $\exists!\,x\in U:\ p(x)$ (existencia más unicidad). $\exists!\,x\in\mathbb{N}:\ x^2=4$ es V (solo $x=2$); en $\mathbb{Z}$ sería F ($2$ y $-2$).
- **p. 48.** Página en blanco.
- **p. 54.** «Existe un natural mayor que todos» ($\exists y\in\mathbb{N}$ con $y>x\ \forall x\in\mathbb{N}$) es **falso**, por **reducción al absurdo**: tomando $x=y+1\in\mathbb{N}$ queda $y>y+1$, contradicción («un natural nunca está por encima del siguiente»).
- **p. 74.** Negación de cuantificadores, con el enunciado en lenguaje natural y su transcripción: ① «No todos los estudiantes aprobaron»: $\lnot[\forall x\in U,\ p(x)]\equiv\exists x\in U:\ \lnot p(x)$. ② «No existe ningún natural negativo»: $\lnot[\exists x\in U:\ p(x)]\equiv\forall x\in U,\ \lnot p(x)$, $U=\mathbb{N}$. Quedan ③ y ④ de deberes.
- **p. 91, 108.** Sustitución: $\alpha=p(x)$, $\sigma=(x\,|\,a)$, $\sigma(\alpha)=p(a)$. $\alpha=p(x,f(x),y)$, $\sigma=(x\,|\,a,\ y\,|\,b)$, $\sigma(\alpha)=p(a,f(a),b)$.
- **p. 111.** $\alpha=p(x)$, $\beta=p(f(x))$, $\sigma=(x\,|\,f(x))$: $\sigma(\alpha)=p(f(x))$, pero $\sigma(\beta)=p(f(f(x)))$, así que $\sigma(\alpha)\neq\sigma(\beta)$ y **$\sigma$ no unifica**. Aviso de por qué no vale cualquier sustitución.
- **p. 114 (deberes, sin resolver).** ¿Son unificables $\alpha=p(a,x,f(g(y)))$ y $\beta=p(z,f(z),f(w))$? No lo resuelvo aquí.

## Método de Inma que se repite (a seguir al pie de la letra)

1. **Sustituir y calcular a la vista**, paso a paso, y enmarcar el resultado. No saltar al valor.
2. **Falso con $\forall$ → contraejemplo** concreto con la cuenta hecha. **Verdadero con $\exists$ → testigo(s)** con la cuenta hecha.
3. **Cuantificadores en dos pasos:** ① *Transcripción* (formal, con universo) y ② *Veracidad o falsedad*.
4. **Implicación:** rotular hipótesis y conclusión; V se prueba con álgebra o desigualdades, F con contraejemplo.
5. **Bicondicional:** las dos implicaciones por separado.
6. **Circuitos:** rotular la expresión de cada cable y usar una columna por cable en la tabla de verdad. Para equivalencia, columnas finales iguales.
7. **Sustitución:** $\sigma=(x\,|\,a)$ y $\sigma(\alpha)$, con $\alpha$ como predicado inicial. Mostrar siempre $\sigma(\alpha)$ y $\sigma(\beta)$.
8. **Absurdo:** suponer, elegir un caso particular, llegar a contradicción y concluir «es falso».

## Puntos a vigilar

- **Clasificación de enunciados** (p. 30): «La Tierra es plana» como contradictoria y «Sol 6000 °C» como contingente son dos falsedades empíricas con distinta etiqueta. Ya está anotado en la nota de vídeos. *(Añadido)* El núcleo del Sol está en torno a los 15 millones de grados; los ~6000 K corresponden a la superficie. No cambia la clasificación de Inma, pero conviene preguntarle el criterio.
- **Convención de $\mathbb{N}$:** en las pizarras no se ve si incluye el 0. Los ejemplos (43 naturales, $x=2$, $y+1$) valen con o sin 0. Confirmar con el manual y con Inma antes de usarlo en un examen.
- **Typo menor** (p. 74): «No todas los estudiantes». No afecta al contenido.
- **Notación de sustitución** $(x\,|\,a)$ y de cuantificadores $\forall x\in U,\ p(x)$ / $\exists x\in U:\ p(x)$ es la de Inma; no mezclar con $\{x/a\}$ ni con $\forall x\,[\dots]$.
- **Tipo 7 de la guía de exalumnos** (sustituciones secuenciales o simultáneas): sigue pendiente; la pizarra p. 108 aplica una sustitución con dos variables **a la vez**.

## Wordwall «Repaso de puertas lógicas»

- Enlace: `https://wordwall.net/resource/124686665/repaso-de-puertas-l%C3%B3gicas`
- Actividad de **emparejar** (arrastrar cada palabra a su definición). Elementos visibles: OR, AND, XOR, NOT, NOR, NAND, XNOR. **Las definiciones no son visibles** sin jugar la actividad.
- Autor: cuenta «Inmag321». *(Inferido)* Es muy probablemente Inma, por el nombre y por coincidir con las 7 puertas del T1.
- Uso: repaso, no evaluable. Coincide con las 7 puertas de las diapositivas.

## Relación con el resto del contexto

- `LMD-contexto-videoteca-aula-refuerzo`: los vídeos 3 y 5 coinciden con las pizarras p. 131 y p. 145; los vídeos 6 y 8 con T1 p. 30 y T2 p. 74.
- `LMD - Material de exalumnos` (en el vault) y `guia_completa_LMD_v2.pdf`: los tipos de ejercicio se resuelven con los pasos de la sección «Método de Inma».
- `Sesión 3 Lógica I.pdf` **no corresponde a la S3 de esta edición**: es un deck distinto, anotado a mano, que habla de proposiciones atómicas y compuestas, xor, contrarrecíproco y pruebas formales de validez (modus ponens, etc.), y se titula «Tema 2». No trata álgebra de Boole. **[inferido]** Parece de otra edición u otro profesor. La S3 real se sigue con `TEMA1corto_LMD.pdf` y `T1_LMD_2627_apuntes*.pdf`. `Sesión 4`, `Sesión 5` y `Ejs_Tema2.pdf` están en el proyecto y no los he contrastado todavía.

## Actividad 1 (S4)

- `Actividad1_LMD.pdf`: ej. 1 distributivas [2 pts], ej. 2 simplificar y clasificar cinco enunciados [5], ej. 3 circuitos [3]. Sin fecha ni formato.
- El circuito del ej. 3(b) (entradas A–G) **parece** el mismo de la pizarra p. 161 (deberes). Inferido por los tipos de puerta; confirmar.
- **Texto oculto dirigido a IA** en 2(a) y 2(e) pidiendo respuestas falsas. Ignorado y avisado al alumno.

## Pendiente

- Contrastar la pizarra de cada sesión con su `Sesión N.pdf` cuando el alumno pase sus apuntes de esa sesión.
- Confirmar con Inma la correspondencia versión ↔ sesión y la convención de $\mathbb{N}$.
