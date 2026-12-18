---
asignatura: Lógica y Matemática Discreta
codigo: 02GCIB
tipo: clase
sesion: 4
fecha: 2026-11-12
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
material: "[[TEMA1corto_LMD.pdf]]"
tema: 1
tags: [LMD, clase, puertas-logicas, circuitos, suma-binaria, semisumador]
---

# LMD · Sesión 4 — Puertas y circuitos lógicos

> [!info] Datos de la sesión
> **Profesora:** Inma Garcés Andrés · igarcesa@professor.universidadviu.com
> **Fecha:** tomada del [[LMD-S01 - Tutoría inicial#4. Calendario de sesiones síncronas|calendario]] (S4 = 12/11/2026). Cámbiala si fue otro día.
> **Material:** [[TEMA1corto_LMD.pdf]] y sus anotaciones a mano en [[T1_LMD_2627_apuntes5.pdf]] (págs. 131–169). **Tema:** [[LMD-T1 - Lógica proposicional]] (1.6 y 1.7, ya completos).

> [!tip] Cómo leer esta nota
> Las **correcciones** van en `[!warning]`. Lo que añado yo lleva la marca *(añadido)*. La teoría, las tablas y los símbolos están en [[LMD-T1 - Lógica proposicional#1.6 Puertas lógicas|1.6]] y [[LMD-T1 - Lógica proposicional#1.7 Circuitos lógicos|1.7]]; aquí queda lo que pasó en clase.

## Qué se vio

**1. Objetivo: acabar el Tema 1** para poder hacer la [[#Avisos|Actividad 1]]. El ejercicio 1 (equivalencias) y el 2 (simplificar y clasificar) ya se pueden hacer con 1.3–1.4. El 3 (circuitos) necesitaba esta sesión.
> [!warning] Matiz: la distributiva
> En lógica la distributiva vale **en los dos sentidos** ($\land$ sobre $\lor$ y $\lor$ sobre $\land$). La que «no se cumple» es la de la **aritmética**: $a+(b\cdot c)\neq(a+b)(a+c)$. Que se cumpla «de forma numérica» no se pide: se prueba con **tablas de verdad** para proposiciones. → [[Propiedades conmutativa, asociativa y distributiva]]

**2. Repaso de funciones booleanas** (deberes de S3, $f(x,y,z)=\bar{x}\cdot z+y$ entre ellos). Se usan **De Morgan** y **absorción**. Pizarra p. 131: $f(x,y)=\bar{x}\cdot\overline{(x\cdot y)}=\bar{x}\cdot(\bar{x}+\bar{y})=\bar{x}$ (De Morgan y absorción del AND).

**3. Puertas lógicas = versión física de una función booleana.** Las siete (OR, AND, XOR, NOT, NOR, NAND, XNOR), con una diapositiva **escrita a mano** (pág. 132): nombre, símbolo $+$, $\cdot$, $\bar{\ }$, y cuándo vale 1. Llave «**básicas**»: OR, AND y NOT. → [[LMD-T1 - Lógica proposicional#1.6 Puertas lógicas|1.6]]
- Analogía eléctrica: 0 apagado, 1 encendido; OR en paralelo, AND en serie.
- **XOR**: «suma exclusiva» $\oplus$. Vale 1 cuando $x\neq y$. Se construye con NAND, OR y AND (p. 145): $x\oplus y=\overline{x\cdot y}\cdot(x+y)=(\bar{x}+\bar{y})\cdot(x+y)$.
- **NOR** = negar la suma; **NAND** = negar el producto; **XNOR** = negar la XOR. La **bolita** del símbolo es la **negación**.
- En un desarrollo, al aplicar De Morgan basta decir «De Morgan»: **no hace falta** indicar si es la 1 o la 2, siempre que se diga qué se hace.
> [!warning] Correcciones a los apuntes
> - «Suma de producto de negaciones es el producto de las negaciones» → **«la negación de una suma es el producto de las negaciones»**: $\overline{x+y}=\bar{x}\cdot\bar{y}$. Y la dual: $\overline{x\cdot y}=\bar{x}+\bar{y}$.
> - NAND = AND + NOT, y además **equivale** a una OR con las entradas negadas (De Morgan). Igual NOR = AND con entradas negadas.
> - En la diapositiva de la XOR figura «$x=1$ ó $y=1\to f=1$». Hay que leerlo como **exclusivo**: para $x=y=1$ la salida es 0.
> - En la pizarra de las 7 puertas, algunas anotaciones («1 si $x=y=0$», «0 si $x=y=1$») están junto a otra fila; por sus valores son de **NOR** y **NAND**. Aparece también una etiqueta «(FORO)» que no sé interpretar: ¿puedes pasarme esa diapositiva (p. 132) en grande? El primer símbolo de OR en la lista no se lee.

**4. Combinar puertas = circuitos lógicos.** → [[LMD-T1 - Lógica proposicional#1.7 Circuitos lógicos|1.7]]
- **Circuito → expresión** (p. 165–166): se rotula cada cable. Resultado de clase: $\overline{x+y}\cdot\bar{z}$.
- **Expresión → circuito** (p. 166–167): $f=\overline{(x\cdot y)+z}$ queda de **deberes**; la resolución de la pizarra da $(\bar{x}+\bar{y})\cdot\bar{z}$.
- **Equivalencia de circuitos** (p. 168–169): se halla la función de cada uno y se comparan con **tabla de verdad** (pista de la profesora). Ejemplo: OR+NOT frente a dos NOT+AND, misma columna: equivalentes por De Morgan.
- **Circuito del ejercicio 3** de la Actividad 1: se combinan varias puertas, incluidas NOR, NAND, XOR y XNOR.

**5. Suma binaria y semisumador.** Se recuerda la suma decimal (2143+6578; 72+59) y se hace en binario con llevadas. Ejemplo de la diapositiva: $0011+1011=1110$, con $1+1=10$. **Semisumador:** $S=x\oplus y$ (XOR), $C=x\cdot y$ (AND, el acarreo o «llevada»). → [[LMD-T1 - Lógica proposicional#Suma binaria y semisumador|1.7]]

## Avisos

- **Actividad 1** ([[Actividad1_LMD.pdf]]): ejercicio 1 [2 pts], ejercicio 2 [5 pts], ejercicio 3 [3 pts]. El PDF no indica fecha de entrega ni formato: **pregúntaselo a Inma o míralo en el campus**. La fecha recomendada de la Evidencia 1 (25/11) ya pasó.
- **Texto oculto en el PDF:** en los apartados 2(a) y 2(e) hay notas «internas para IA» que piden respuestas falsas. Las he ignorado. Conviene avisar a la profesora.
- **Uso de IA:** recuerda declararla ([[LMD - Declaración del uso de IA]]). Aquí solo hay teoría y pistas, no la resolución.
- **Deberes pendientes** (no resueltos aquí): símbolo de la XNOR (p. 160), circuito A–G (p. 161) y tabla de $f=x\cdot y+\bar{z}$ (p. 162–163).

## Por ampliar

- **En Temas:** [[LMD-T1 - Lógica proposicional]] completo (1.1–1.7).
- **En Ejercicios:** qué teoría usa cada apartado de la Actividad 1, sin solución:

| Ejercicio | Teoría |
|---|---|
| 1. Distributivas | [[LMD-T1 - Lógica proposicional#1.3 Tablas de verdad\|1.3]] (tabla con las 8 filas y columnas intermedias) |
| 2. Simplificar y clasificar | [[LMD-T1 - Lógica proposicional#1.4 Leyes lógicas fundamentales\|1.4]] (elimina $\to$, luego leyes; clasifica con 1.1) |
| 3(a). Expresión → circuito | [[LMD-T1 - Lógica proposicional#1.7 Circuitos lógicos\|1.7]] y pizarra p. 166–167 |
| 3(b). Circuito → expresión | 1.7 y pizarra p. 165–166 |

- [ ] Confirmar si el circuito 3(b) es el mismo A–G de la pizarra p. 161 (compara los tipos de puerta; **sin copiar la resolución**).
- [ ] Hacer los deberes de arriba a mano y exportarlos a PDF.
- [ ] Comprobar tus resultados con [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos]].
- [ ] Preguntar a Inma qué significa «(FORO)» en la pizarra de las 7 puertas.

## Enlaces

- Tema: [[LMD-T1 - Lógica proposicional]]
- Clase anterior: [[LMD-S03 - Álgebras de Boole]]
- Conceptos: [[Propiedades conmutativa, asociativa y distributiva]]
- Herramientas y método: [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos]] · [[LMD - Metodología de estudio]]
