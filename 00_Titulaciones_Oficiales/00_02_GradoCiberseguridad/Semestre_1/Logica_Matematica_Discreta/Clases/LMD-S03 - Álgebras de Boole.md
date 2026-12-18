---
asignatura: Lógica y Matemática Discreta
codigo: 02GCIB
tipo: clase
sesion: 3
fecha: 2026-11-10
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
material: "[[TEMA1corto_LMD.pdf]]"
tema: 1
tags: [LMD, clase, conectores, leyes-logicas, algebra-de-boole, funciones-booleanas]
---

# LMD · Sesión 3 — Leyes lógicas y álgebra de Boole

> [!info] Datos de la sesión
> **Profesora:** Inma Garcés Andrés · igarcesa@professor.universidadviu.com
> **Fecha:** tomada del [[LMD-S01 - Tutoría inicial#4. Calendario de sesiones síncronas|calendario]] (S3 = 10/11/2026). Cámbiala si fue otro día.
> **Material:** [[TEMA1corto_LMD.pdf]] y sus anotaciones a mano en [[T1_LMD_2627_apuntes3.pdf]] (las páginas que cito son las de apuntes5, que las incluye). **Tema:** [[LMD-T1 - Lógica proposicional]]

> [!tip] Cómo leer esta nota
> Las **correcciones** van en `[!warning]`. Lo que añado yo y no dijo la profesora lleva la marca *(añadido)*. La teoría ordenada está en [[LMD-T1 - Lógica proposicional]]; aquí queda lo que pasó en clase.

## Qué se vio

**1. Repaso de conectores (Wordwall).** [Repaso de conectores lógicos](https://wordwall.net/resource/123573503/repaso-de-conectores-l%C3%B3gicos). Hay que emparejar 24 nombres con su definición o fórmula, en 3 pantallas. Salían leyes que aún no habíamos visto (**absorción**, **idempotencia**): la profesora quería probarnos. Las 24 parejas coinciden con [[LMD-T1 - Lógica proposicional#1.4 Leyes lógicas fundamentales|1.4]].
- En el juego, **De Morgan 1** es $\lnot(p \land q) = \lnot p \lor \lnot q$ y **De Morgan 2** es $\lnot(p \lor q) = \lnot p \land \lnot q$, el orden de la diapositiva de lógica. En la de Boole el orden es el contrario.

**2. Equivalencia y contrarrecíproco.** Apuntaste: «ser equivalentes significa que $p \to q$ es igual que $\lnot q \to \lnot p$».
> [!warning] Matiz
> «Equivalentes» significa que dos enunciados tienen el **mismo valor en todas las filas** de la tabla. $p \to q$ y $\lnot q \to \lnot p$ **son** equivalentes, y esa equivalencia se llama **contrarrecíproco**. Es un caso, no la definición. Ejemplo de clase: «múltiplo de 6 → par» equivale a «no par → no múltiplo de 6». → [[Implicación, recíproco y contraejemplo]]

**3. Propiedades de los conectores** (diapositiva «Proposición», leyes 1–8). Se vio cómo actúa cada una con $\land$ y con $\lor$: **conmutativa**, **asociativa**, **distributiva**. Anotaciones de la profesora: tradujo la **absorción** a Boole ($x\cdot(x+y)=x$ y $x+(x\cdot y)=x$), marcó la **doble negación** y, en **De Morgan**, escribió la regla «$\lnot\land\ =\ \lor$, $\lnot\lor\ =\ \land$» y dejó de **deberes** la tabla de verdad. → [[LMD-T1 - Lógica proposicional#1.4 Leyes lógicas fundamentales|1.4]] · [[Propiedades conmutativa, asociativa y distributiva]]
> [!warning] Matiz: «combina suma y multiplicación»
> En **lógica** la distributiva combina $\land$ y $\lor$, y vale en **los dos sentidos**. «Suma» y «multiplicación» aparecen al pasar a Boole ($\lor \to +$, $\land \to \cdot$). En números, solo el producto distribuye sobre la suma.

**4. Ejemplo de simplificación (pág. 107).** Simplificar $(p \to q) \to (p \land \lnot q)$. Su **objetivo es eliminar la $\to$** con la propiedad $p \to q \equiv \lnot p \lor q$.
> [!warning] Corrección
> En esa página no se *demuestra* la propiedad: se **usa**, dos veces (en la $\to$ exterior y en la interior). Después viene De Morgan, doble negación e idempotencia ($p \lor p = p$), y al final «**+ Tabla**»: comprobar el resultado con una tabla de verdad. La demostración de la propiedad es la tabla de la diapositiva «Teorema» ([[LMD-T1 - Lógica proposicional#1.3 Tablas de verdad|1.3]]). Pasos completos en [[LMD-T1 - Lógica proposicional#1.4 Leyes lógicas fundamentales|1.4]].

**5. Del álgebra lógica al álgebra de Boole.** Se traslada lo ya sabido. → [[LMD-T1 - Lógica proposicional#1.5 Álgebra de Boole|1.5]]
- $\lor \to +$ y $\land \to \cdot$. $0$ = falso, $1$ = verdadero. $\bar{x}$ es «no $x$» (ejemplo: $x$ = «llueve», $\bar{x}$ = «no llueve»).
- **Neutros:** $x + 0 = x$, $x \cdot 1 = x$. **Complementario:** $x + \bar{x} = 1$ (siempre verdad), $x \cdot \bar{x} = 0$ (siempre falso).
- En $\mathbb{B}=\{0,1\}$: $1+1=1$. La profesora lo señala: es la **disyunción inclusiva**.
- **Conjunto binario $\mathbb{B}^n$:** cada operación se aplica **componente a componente**, posición por posición.
- **Propiedades:** idempotencia, dominación, absorción, cancelativa, doble complementario y De Morgan. Cada una se ilustró con valores de $\mathbb{B}$.
- *(Añadido)* Esto es lo que hace Criptografía con las operaciones **bit a bit**.

**6. Funciones booleanas.** Definición $f:\mathbb{B}^n \to \mathbb{B}$ y el conjunto $\mathcal{F}_n$. Ejemplos 1–4 evaluados en todos los puntos de $\mathbb{B}$ o $\mathbb{B}^2$; los rotuló **NOT**, **OR** y **AND**. El 5, $f(x,y,z)=\bar{x}\cdot z+y$, tiene $2^3 = 8$ entradas y queda de **deberes**. → [[LMD-T1 - Lógica proposicional#Funciones booleanas|1.5]]

## Avisos

- **Deberes de la clase:** ① tabla de verdad de las leyes de De Morgan (es el ejercicio 1 de [[Ejs_Tema_1.pdf]]); ② absorción en $\mathbb{B}$ (ella escribió el caso $x=0,\ y=1$ bajo «DEBERES»; comprueba también los otros tres); ③ evaluar $f(x,y,z)=\bar{x}\cdot z+y$ en las 8 entradas (su resolución está en la pizarra de [[T1_LMD_2627_apuntes3.pdf]], pág. 130: hazlo a mano antes de mirar).
- **Evidencia 1** (Ejercicios del Tema 1, 10 %): fecha recomendada **25/11/2026**, ya pasada. Comprueba en el campus el plazo real.

## Por ampliar

- **En Temas:** [[LMD-T1 - Lógica proposicional]] 1.4 y 1.5 completados con esta sesión. Faltan 1.6 y 1.7 (puertas y circuitos, S4).
- **En Ejercicios:** hoja UC1: sigue igual que tras S2. Los ejercicios 3 y Ampliación 4 (circuitos) esperan a las puertas lógicas de S4.
- [ ] Hacer a mano los tres deberes de arriba y exportarlos a PDF.
- [ ] Practicar el Wordwall hasta acertar las 24 parejas sin mirar.
- [ ] Confirmar con Inma si el Tema 1 termina en S3 o sigue en S4 con puertas y circuitos.

## Enlaces

- Tema: [[LMD-T1 - Lógica proposicional]]
- Clase anterior: [[LMD-S02 - Lógica proposicional]]
- Conceptos: [[Propiedades conmutativa, asociativa y distributiva]] · [[Implicación, recíproco y contraejemplo]]
- Ejercicios: hoja [[Ejs_Tema_1.pdf]]
- Herramientas y método: [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos]] · [[LMD - Metodología de estudio]]
