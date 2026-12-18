---
asignatura: Estadística e investigación operativa
tipo: clase
sesion: 2
fecha: 2026-10-21
profesor: Amílcar J. Pérez A.
email: amilcar.perez@professor.universidadviu.com
material: "[[03GCIB_Sesión_2-21-10-2026_OpenBoard.pdf]]"
---

# Clase 02 — Teoría de conjuntos (continuación) y aplicaciones

> [!info] Referencia
> Gran parte de la sesión repite [[Algebra-clase01]] y [[Algebra-Tema-1.1-Conjuntos]]. Las anotaciones a mano del profesor están en el PDF (pp. 8, 10, 13, 19, 21 y 26-29).

## Qué se vio
- Definición de conjunto según Cantor (diap. 2). El profesor la recalca como base de la teoría; hoy un conjunto es una noción primitiva. → [[EIO-Tema-1.1-TeoriaConjuntos]]
- **Pertenencia y contención**: $\in$ relaciona un elemento con un conjunto; $\subseteq$ relaciona dos conjuntos. Población = conjunto; muestra = subconjunto propio.
- **Inclusión** $A\subseteq B$ y **vacío**: $\varnothing\subseteq A$ para todo $A$. Demostración en pizarra (p. 8): si $\varnothing\not\subseteq A$, existiría $x\in\varnothing$ con $x\notin A$, y es imposible porque $\varnothing$ no tiene elementos.
- **Igualdad** $A=B$ si $A\subseteq B$ y $B\subseteq A$. La igualdad es reflexiva, simétrica y transitiva; $\subseteq$ no es simétrica (p. 10). $=$ y $\subseteq$ son relaciones; $\cup$, $\cap$ y $\setminus$ son operaciones (p. 19).
- **Intervalos** (p. 13): usaremos $[a,b)$ y no $[a,b[$.
- **Operaciones**: intersección, unión y complementario/diferencia, con ejemplos de conjuntos finitos e intervalos. Repetición de Álgebra.
- **Partes de un conjunto**: $\mathcal{P}(A)$ y $|\mathcal{P}(A)|=2^n$. Tabla comparando $A$, $|A|$ y $|\mathcal{P}(A)|$ (p. 21).
- **Teoría de conjuntos (parte II): aplicaciones** → [[EIO-Tema-1.2-Aplicaciones]]
  - Definición: $\forall a\in A,\ \exists!\,b\in B:\ f(a)=b$. Dominio, codominio, imagen y preimagen.
  - Ejemplo 1: sí es aplicación; $f^{-1}(\{3\})=\{1,3\}$. Ejemplo 2: no es aplicación (de un elemento salen dos flechas). Ejemplo 3: no es aplicación (de un elemento no sale ninguna).
  - Inyectiva, sobreyectiva y biyectiva (pizarra, p. 26).
  - Ejemplos con $x^2$ y distintos dominios y codominios (pp. 27-29): $f:\mathbb{R}\to\mathbb{R}$ no es inyectiva ni sobreyectiva; $g:\mathbb{R}\to[0,\infty)$ es sobreyectiva y no inyectiva; $h:(-\infty,0]\to[0,\infty)$ es biyectiva.
  - Una fórmula por sí sola no define una función: hace falta dominio y codominio. Si no se indican, se toma el mayor conjunto de $\mathbb{R}$ donde la fórmula tenga sentido.

## Avisos
- Sin avisos nuevos.
- El PDF incluye diapositivas de combinatoria y álgebras de Boole (pp. 32-42) que no se llegaron a ver. El cierre de la sesión (p. 31) dice "Próxima clase (lo que sigue)".

## Por ampliar (en Temas, Conceptos y Ejercicios)
**→ [[EIO-Tema-1.1-TeoriaConjuntos]]**
- [ ] Incorporar inclusión, igualdad, operaciones y partes. Rescatar la explicación de [[Algebra-Tema-1.1-Conjuntos]].
- [ ] Demostración de $\varnothing\subseteq A$.
- [ ] Tabla $A$, $|A|$, $|\mathcal{P}(A)|$.
- [ ] Contrastar la notación con Álgebra (cardinal infinito, intervalos, diferencia).

**→ [[EIO-Tema-1.2-Aplicaciones]]**
- [ ] Aclarar la definición de aplicación: $a\mapsto b=f(a)$ con $b$ único; significado de $\exists!$.
- [ ] Ejemplo 1 con la notación $f^{-1}(\{3\})=\{1,3\}$.
- [ ] Ejemplos 2 y 3: por qué no son aplicaciones.
- [ ] Inyectiva, sobreyectiva, biyectiva con los ejemplos 1-3 y los de $x^2$.
- [ ] Cómo hacer los gráficos para argumentar. Ver [[Algebra-Tema-1.3-Aplicaciones]].

**→ Conceptos**
- [ ] [[EIO-Concepto-PertenenciaVsContencion]]
- [ ] [[EIO-Concepto-Cuantificadores]] ($\forall$, $\exists$, $\exists!$)
- [ ] [[EIO-Concepto-PreimagenVsInversa]]
- [ ] [[EIO-Concepto-FormulaVsFuncion]]

## Enlaces
- Presentación: [[03GCIB_Sesión_2-21-10-2026_OpenBoard.pdf]]
- Anterior: [[EIO-clase01]]
- Referencias de Álgebra: [[Algebra-Tema-1.1-Conjuntos]], [[Algebra-Tema-1.3-Aplicaciones]]
- Conexiones: Álgebra (conjuntos y aplicaciones); Estadística (población y muestra, espacio de probabilidad); Lógica y matemática discreta (cuantificadores, álgebras de Boole).
