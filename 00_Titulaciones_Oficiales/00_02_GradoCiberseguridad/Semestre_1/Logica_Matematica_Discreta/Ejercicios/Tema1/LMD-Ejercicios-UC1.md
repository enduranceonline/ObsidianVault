---
asignatura: Lógica y Matemática Discreta
codigo: 02GCIB
tipo: ejercicios
tema: 1
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
fuente: "[[Ejs_Tema_1.pdf]]"
estado: guía (sin resolver)
tags: [LMD, ejercicios, UC1, autoevaluables]
---

# Ejercicios UC1 (autoevaluables) — guía de trabajo

> [!warning] Cómo usar esta nota
> Es una **pauta**: no resuelve nada. Resuelve a mano (Samsung Notes) con el método de Inma y revisa después. La profesora evalúa el **procedimiento**, no solo el resultado. Si usas ayuda de IA, decláralo ([[LMD - Declaración del uso de IA]]).

## Bloques y teoría

| Bloque                      | Ejercicios              | Teoría                                                                                                                                                                             | Tipo de la guía de exalumnos | Estado          |
| --------------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------- | --------------- |
| A. Leyes de De Morgan       | Rec. 1 a–b              | [[LMD-T1 - Lógica proposicional#1.3 Tablas de verdad\|1.3]]                                                                                                                        | 2                            | ✅               |
| B. Simplificar y clasificar | Rec. 2 a–i · Amp. 2 a–e | [[LMD-T1 - Lógica proposicional#1.4 Leyes lógicas fundamentales\|1.4]] y [[LMD-T1 - Lógica proposicional#Clasificación: tautológica, contingente y contradictoria\|clasificación]] | 1                            | ✅               |
| C. Circuito → función       | Rec. 3 a–d · Amp. 4 a–b | [[LMD-T1 - Lógica proposicional#1.6 Puertas lógicas\|1.6]] y [[LMD-T1 - Lógica proposicional#1.7 Circuitos lógicos\|1.7]]                                                          | 3                            | ✅ (desde S4)    |
| D. Distributivas            | Amp. 1 a–b              | 1.3 (tabla de 8 filas)                                                                                                                                                             | 1                            | ✅               |
| E. Programa de múltiplos    | Amp. 3                  | [[Condición necesaria y suficiente]]                                                                                                                                               | —                            | ✅ (pide MATLAB) |
|                             |                         |                                                                                                                                                                                    |                              |                 |

## Lista de ejercicios

**Recomendados**
- [x] 1a. $\lnot(p\land q)=\lnot p\lor\lnot q$ ✅ 2026-12-02
- [x] 1b. $\lnot(p\lor q)=\lnot p\land\lnot q$ ✅ 2026-12-03
- [x] 2a–2d. $p\to p$, $p\to\lnot p$, $p\leftrightarrow p$, $p\leftrightarrow\lnot p$ ✅ 2026-12-03
- [x] 2e. $\lnot(p\to q)$ ✅ 2026-12-03
- [ ] 2f–2i. $p\to(p\land q)$, $p\to(p\lor q)$, $(p\land q)\to p$, $(p\lor q)\to p$
- [ ] 3a–3d. Función booleana de cuatro circuitos de 3 entradas

**Ampliación**
- [ ] 1a–1b. Distributivas con tablas de verdad
- [ ] 2a–2e. Simplificar y clasificar
- [ ] 3. Programa de múltiplos de $a$ y $b$ (4 casos y preguntas)
- [ ] 4a–4b. Función booleana de dos circuitos de 6 y 7 entradas

## Orden sugerido

1. **A**, que ya es tu deber de S3.
2. **B** (Rec. 2): primero el grupo a–d (una variable), luego e y f–i.
3. **C** (Rec. 3), de menos a más puertas.
4. **D** y **B** (Amp.).
5. **C** (Amp. 4), con 6 y 7 entradas: no hagas la tabla completa.
6. **E**, al final.

> [!warning] Ampliación 1 y 2 = Actividad 1
> Los ejercicios 1 y 2 de la **Actividad 1** (entregable) son **idénticos** a Ampliación 1 y 2 de esta hoja. Resuélvelos como una entrega: a mano, con tu procedimiento y con la declaración de IA si has usado ayuda.

## Pautas por bloque

- **A y D.** Tabla con una columna por cada subexpresión. «$=$» significa que las dos columnas finales coinciden en todas las filas. $2^2=4$ filas con dos variables y $2^3=8$ con tres.
- **B.** Elimina la $\to$ con $p\to q\equiv\lnot p\lor q$ y aplica las leyes de [[LMD-T1 - Lógica proposicional#1.4 Leyes lógicas fundamentales|1.4]], citando cada una (método de la pág. 107). Clasifica con el resultado final y comprueba con tabla.
- **C.** Rotula **cada cable** con su expresión, de izquierda a derecha. Fíjate en las **bolitas** (negación) y en el **doble arco** de la XOR. Comprueba con [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Ejercicios/Tema1/Logisim - simulador de circuitos#B. Obtener la función de un circuito dado (Tipo 3)|Logisim, flujo B]].
- **E.** Lista los resultados de cada caso y compáralos con $a\cdot b$. En el apartado d, fíjate en la relación entre $4$ y $6$ (¿tienen divisores comunes?).

## Erratas

- Amp. 3: falta la comilla de cierre en «…implica ser múltiplo de $a$ y de $b$?». No cambia nada.
- El enunciado pide **MATLAB**. Pregunta a Inma si vale otro lenguaje (p. ej. Python) y si hay que entregarlo.

## Enlaces

- Tema: [[LMD-T1 - Lógica proposicional]]
- Clases: [[LMD-S03 - Álgebras de Boole]] · [[LMD-S04 - Puertas y circuitos lógicos]]
- Hoja: [[Ejs_Tema_1.pdf]] · Método: [[LMD - Material de exalumnos]]
- Herramientas: [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Ejercicios/Tema1/Logisim - simulador de circuitos]]
