---
tipo: metodologia
asignatura: Lógica y Matemática Discreta
codigo: 02GCIB
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
tags: [LMD, metodologia, planificacion]
---

# LMD — Metodología de estudio

> **Profesora:** Inma Garcés Andrés · igarcesa@professor.universidadviu.com
> Basada en los consejos de la profesora en la [[LMD-S01 - Tutoría inicial|S1]]: ir al día, estudiar de forma activa, hacer los ejercicios recomendados y plantear dudas en el foro. La asignatura son 6 ECTS ≈ 150 h, la mayoría autónomas.

## 1. Mapa de recursos

| Recurso | Tipo | Para qué | Temas |
|---|---|---|---|
| Diapositivas de clase ([[TEMA1corto_LMD.pdf]], [[T1_LMD_2627_apuntes1_red.pdf]]…) | Oficial | Definiciones y notación **de referencia** | Todos |
| [[02GCIB_GdE.pdf\|Guía de estudio]] | Oficial | Desarrollo por apartados y resolución de dudas | Todos |
| Bibliografía VIU (Villalpando; Tinoco; Gutiérrez) | Oficial | Ampliación y más ejercicios | T1–T3 / T4 |
| Material de refuerzo ([[Propiedades conmutativa, asociativa y distributiva]], [[Regla de Ruffini]]) | Oficial | Repasar la base | Base |
| [[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos\|Logisim]] | Oficial (herramienta) | **Simular y comprobar** circuitos, tablas y simplificaciones | **T1** |
| [[LMD - Material de exalumnos\|Guía de 17 tipos de ejercicio]] | Exalumnos (revisada) | Algoritmo paso a paso por tipo de ejercicio | Todos |
| [[LMD - Material de exalumnos#2. Tablas de PODER (Tema 3)\|Tablas de PODER]] | Exalumnos (revisada) | Guion mecánico para recurrencias e inducción | T3 |

> [!important] Jerarquía de fuentes
> Diapositivas de la profesora > Guía de estudio > bibliografía > material de exalumnos > IA.
> Si dos fuentes no coinciden, se apunta como duda y se pregunta en el **foro**.

## 2. Ciclo de trabajo por sesión

```mermaid
flowchart LR
  A["1. ANTES<br/>Leer el apartado en la<br/>Guía de estudio (20-30 min)"] --> B["2. CLASE<br/>Apuntes en bruto<br/>+ capturas en adjuntos"]
  B --> C["3. DESPUÉS (24-48 h)<br/>Nota de clase en Obsidian<br/>+ Tema + Conceptos"]
  C --> D["4. PRÁCTICA<br/>Ejercicios por tipo,<br/>a mano"]
  D --> E["5. COMPROBAR<br/>Logisim (T1) / solución /<br/>sustituir valores"]
  E --> F["6. DUDAS<br/>Al foro"]
  F --> A
```

1. **Antes**: leer en diagonal el apartado de la Guía de estudio que toca, según el [[LMD-S01 - Tutoría inicial#4. Calendario de sesiones síncronas|calendario]].
2. **Clase**: apuntes rápidos y capturas de diapositivas en `Clases/SesionX/adjuntos/`.
3. **Después**: nota de clase `LMD-SXX`, actualizar la nota del tema `LMD-TX` y crear notas en `Conceptos/` para la base que falte.
4. **Práctica**: por cada tipo de ejercicio visto, una nota en `Ejercicios/` (ver la plantilla más abajo). Siempre **a mano primero**.
5. **Comprobación**:
   - **T1** → Logisim: tabla de verdad, función de un circuito, equivalencias y simplificación ([[00_Titulaciones_Oficiales/00_02_GradoCiberseguridad/Semestre_1/Logica_Matematica_Discreta/Conceptos/Logisim - simulador de circuitos#Flujos de trabajo|flujos A–D]]).
   - **T3** → sustituir $n = 2, 3$ en la fórmula obtenida y compararlo con la recurrencia, como en la [[LMD - Material de exalumnos#Verificación de los ejemplos resueltos|verificación de los ejemplos]].
   - **T4** → repetir Dijkstra empezando desde otro vértice y comprobar que el resultado es coherente.
6. **Dudas** al foro, antes de que se acumulen.

## 3. Logisim dentro del Tema 1

| Sesión | Contenido | Práctica con Logisim |
|---|---|---|
| S1–S2 | Conectores y tablas de verdad | Una puerta por conector; tabla de cada una con la mano. Comprobar la clasificación de fórmulas (flujo A). |
| S2–S3 | Leyes lógicas y De Morgan | Dos salidas con las mismas entradas y comparar tablas (flujo C). |
| S3 | Álgebra de Boole | Simplificar a mano y comparar con **Minimized** (flujo D). |
| S4 | Puertas y circuitos | Copiar los circuitos de las diapositivas y sacar su función (flujo B). Construir con **solo NAND**. |
| Evidencia 1 | Ejercicios del T1 | Comprobar cada resultado antes de entregar. Guardar los `.circ` en `Ejercicios/`. |

> [!warning] En el examen no hay simulador
> Logisim se usa para **comprobar y entender**, nunca para sustituir el procedimiento escrito. Si una captura de Logisim aparece en una evidencia, se menciona como herramienta (no es IA, así que no entra en la declaración de IA, pero conviene citarla).

## 4. Plantilla de nota de ejercicio

```markdown
---
tipo: ejercicio
asignatura: Lógica y Matemática Discreta
profesora: Inma Garcés Andrés
correo: igarcesa@professor.universidadviu.com
tema: T1
tipo_ejercicio: "Tipo 1 — Tablas de verdad"
fuente: "[[TEMA1corto_LMD.pdf]] pág. X"
estado: pendiente | resuelto | comprobado
tags: [LMD, ejercicio]
---

# Enunciado

# Método
(enlace al algoritmo: [[LMD - Material de exalumnos]] / [[LMD-T1 - Lógica proposicional]])

# Resolución a mano

# Comprobación
(Logisim: ![[archivo.circ]] / captura / sustitución de valores)

# Errores cometidos y aprendizaje
```

## 5. Planificación hacia las evidencias

| Semana | Foco | Entregable |
|---|---|---|
| 20/10 – 09/11 | T1: conectores, tablas, De Morgan + Logisim | |
| 10/11 – 25/11 | T1: Boole y circuitos + **Evidencia 1** | **E1 → 25/11** |
| 24/11 – 04/12 | T2: predicados, cuantificadores, unificación + **Evidencia 2** | **E2 → 04/12** |
| 01/12 – 18/12 | T3: recurrencias e inducción (Tablas de PODER) + **Evidencia 3** | **E3 → 18/12** |
| 15/12 – 08/01 | T4: grafos y Dijkstra + **Evidencia 4** | **E4 → 08/01** |
| 08/01 – 28/01 | Repaso por tipos de ejercicio (S13: 12/01) | Examen **28/01, 18:00** |

> [!danger] La E2 se solapa con el T2
> La Evidencia 2 (recomendada el **04/12**) llega solo 8 días después de la última sesión del T2 (S7, 26/11). Conviene adelantar el T2 con la Guía de estudio y la guía de exalumnos (Tipos 4–8) en cuanto se entregue la E1.

Relacionado: [[LMD-S01 - Tutoría inicial]] · [[LMD-T1 - Lógica proposicional 1]] · [[LMD - Declaración del uso de IA]]
