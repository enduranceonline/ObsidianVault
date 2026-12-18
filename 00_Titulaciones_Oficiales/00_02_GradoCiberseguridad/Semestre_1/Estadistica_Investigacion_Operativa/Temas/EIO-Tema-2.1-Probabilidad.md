---
bloque: "Bloque 2 · Probabilidad y variables aleatorias"
orden: "2.1"
tags: [EIO, tema, probabilidad]
fuentes: [S3 28/10, S4 02/11, S5 04/11, S6 11/11, S10 02/12, Resumen_Estadística tema 3]
---

# Probabilidad

> Fuentes: [[03GCIB_Sesión_4-02_11_26_OpenBoard.pdf]] y [[03GCIB_Sesión_5-04_11_26_OpenBoard.pdf]] (axiomas, Venn, probabilidad total), [[03GCIB_Sesión_6-11_11_26_OpenBoard.pdf]] (Bayes, test médico), [[GCIB-sesión_10-02-12-26.pdf]] (condicionada, árboles, Bayes), `Resumen_Estadística.pdf` (tema 3). Lo marcado *(añadido)* no está en el material; lo hay para explicar el porqué.
> Clases: [[EIO-clase03]], [[EIO-clase04]], [[EIO-clase05]], [[EIO-clase06]], [[EIO-clase10]]. Previos: [[EIO-Tema-1.1-TeoriaConjuntos]] (conjuntos, complemento, De Morgan, partición) y [[EIO-Tema-1.3-Combinatoria]] (contar casos).
> Ejercicios que usan este tema: [[EIO-Ejercicios-Test1]], [[EIO-Ejercicios-Test2]].

---

## 1. Intuición: qué mide una probabilidad

La probabilidad es un número entre 0 y 1 que mide **cuánto esperamos que ocurra algo incierto**. 0 = imposible, 1 = seguro. Para poder calcularla hace falta ponerse de acuerdo en tres cosas: qué experimento hacemos, qué resultados pueden salir y qué conjuntos de resultados nos interesan.

### Vocabulario (todo se define en lenguaje de conjuntos)

| Palabra | Qué es | Ejemplo (tirar un dado) |
|---|---|---|
| **Experimento aleatorio** | Acción cuyo resultado no se puede predecir con certeza, pero sí se pueden listar los posibles | Tirar un dado |
| **Espacio muestral** $\Omega$ | Conjunto de **todos** los resultados posibles | $\Omega=\{1,2,3,4,5,6\}$ |
| **Suceso elemental** | Un resultado concreto | $\{3\}$ |
| **Suceso** $A$ | Un subconjunto de $\Omega$ ("lo que nos interesa") | $A=\{2,4,6\}$ = "sale par" |
| **Suceso seguro** | $\Omega$ (siempre ocurre) | "sale un número del 1 al 6" |
| **Suceso imposible** | $\emptyset$ (nunca ocurre) | "sale un 7" |

**Un suceso "ocurre" si el resultado del experimento pertenece a ese subconjunto.** Si sale 4, ocurre $A=\{2,4,6\}$.

### Traducción entre el lenguaje del problema y los conjuntos

| En palabras | En conjuntos | Se lee |
|---|---|---|
| "ocurre $A$ **o** $B$ (al menos uno)" | $A\cup B$ | unión |
| "ocurren $A$ **y** $B$" | $A\cap B$ | intersección |
| "**no** ocurre $A$" | $\bar A=\Omega\setminus A$ | complemento |
| "ocurre $A$ pero no $B$" | $A\setminus B=A\cap\bar B$ | diferencia |
| "no ocurre ninguno" | $\overline{A\cup B}=\bar A\cap\bar B$ | De Morgan |
| "no ocurren los dos a la vez" | $\overline{A\cap B}=\bar A\cup\bar B$ | De Morgan |
| "ocurre **sólo** uno de los dos" | $(A\cap\bar B)\cup(\bar A\cap B)$ | diferencia simétrica |

> [!definition] Sucesos incompatibles (o disjuntos)
> $A$ y $B$ son incompatibles si $A\cap B=\emptyset$: no pueden ocurrir a la vez. Ej.: "sale par" y "sale 5".

Leyes de De Morgan y átomos: [[EIO-Tema-1.1-TeoriaConjuntos#2.9 Complemento, De Morgan, átomos y partición]].

---

## 2. El álgebra de sucesos $\mathcal B$

**Problema:** ¿a qué subconjuntos de $\Omega$ les asignamos probabilidad? Si $\Omega$ es finito, a **todos**: $\mathcal B=\mathcal P(\Omega)$ (conjunto de partes; $|\mathcal B|=2^{|\Omega|}$; para un dado $2^6=64$ sucesos). En el curso se pide que $\mathcal B$ sea un **álgebra de Boole**:

> [!definition] Álgebra de Boole $\mathcal B$ sobre $\Omega$
> 1. $\Omega\in\mathcal B$.
> 2. Si $A\in\mathcal B$ entonces $\bar A\in\mathcal B$ (cerrada por complemento).
> 3. Si $A,B\in\mathcal B$ entonces $A\cap B\in\mathcal B$ y $A\cup B\in\mathcal B$ (cerrada por intersección y unión).

Sirve para garantizar que si podemos medir $A$ y $B$, también podemos medir "$A$ o $B$", "$A$ y $B$" y "no $A$". La unión sale de las otras dos por De Morgan: $A\cup B=\overline{\bar A\cap\bar B}$.

- **La más grande** que contiene a $A$ es $\mathcal P(\Omega)$.
- **La más pequeña** que contiene a $A$ es $\{\emptyset,A,\bar A,\Omega\}$.
(Test 1, P2 y P3: [[EIO-Ejercicios-Test1]].)

> [!definition] Espacio de probabilidad
> La terna $(\Omega,\mathcal B,P)$: universo, sucesos medibles y la función $P:\mathcal B\to[0,1]$ que cumple los axiomas de §3.

---

## 3. Qué es $P$: Laplace, frecuencias y axiomas

### 3.1 Regla de Laplace (interpretación "a priori")
Si los $|\Omega|$ resultados son **igualmente probables**:
$$P(A)=\frac{|A|}{|\Omega|}=\frac{\text{casos favorables}}{\text{casos posibles}}$$
> [!example] Dado equilibrado: $P(\text{par})=\frac{|\{2,4,6\}|}{6}=\frac12$.
Los casos se cuentan con [[EIO-Tema-1.3-Combinatoria]]. Ej. Test 1, P5: $\frac{420}{30240}=\frac1{72}$.

> [!warning] Laplace sólo vale si hay **equiprobabilidad**. Con un dado trucado, o con "suma de dos dados" (cuyos resultados 2,…,12 no son equiprobables) no se puede usar tal cual.

### 3.2 Interpretación frecuentista
Si repites el experimento $N$ veces y $A$ ocurre $n_A$ veces, la frecuencia relativa $n_A/N$ se estabiliza alrededor de $P(A)$ cuando $N$ crece. Es la idea detrás de la ley de grandes números ([[EIO-Tema-2.3-Distribuciones#5. Teorema Central del Límite (TCL) y Ley de Grandes Números]]).

### 3.3 Axiomas de Kolmogorov
Lo que **tiene que cumplir** cualquier asignación de probabilidades, sea cual sea su origen:

> [!theorem] Axiomas
> 1. $P(A)\ge0$ para todo $A\in\mathcal B$.
> 2. $P(\Omega)=1$.
> 3. Si $A\cap B=\emptyset$ entonces $P(A\cup B)=P(A)+P(B)$.

Todo lo demás se **deduce** de estos tres:

### 3.4 Propiedades (con demostración)

**(P1) $P(\bar A)=1-P(A)$.**
$A$ y $\bar A$ son disjuntos y $A\cup\bar A=\Omega$. Axioma 3: $P(A)+P(\bar A)=P(\Omega)=1$ (axioma 2). Despejando sale (P1).

**(P2) $P(\emptyset)=0$.** $\emptyset=\bar\Omega$, así que $P(\emptyset)=1-P(\Omega)=0$.

**(P3) Probabilidad de una diferencia.** $B=(B\setminus A)\cup(A\cap B)$ con las dos partes disjuntas ⇒ $P(B)=P(B\setminus A)+P(A\cap B)$, es decir
$$P(B\setminus A)=P(B)-P(A\cap B)$$

**(P4) Monotonía.** Si $A\subseteq B$ entonces $A\cap B=A$ y (P3) da $P(B\setminus A)=P(B)-P(A)\ge0$ ⇒ $P(A)\le P(B)$. Consecuencia: $0\le P(A)\le1$.

**(P5) Unión de dos sucesos cualesquiera.**
$$P(A\cup B)=P(A)+P(B)-P(A\cap B)$$
Idea: al sumar $P(A)+P(B)$, la zona $A\cap B$ se cuenta **dos veces**; hay que restarla una. Demostración: $A\cup B=A\cup(B\setminus A)$ disjuntos ⇒ $P(A\cup B)=P(A)+P(B\setminus A)=P(A)+P(B)-P(A\cap B)$ por (P3).

**(P6) Unión de tres sucesos *(añadido)*** (aparece con los periódicos A, B, C):
$$P(A\cup B\cup C)=P(A)+P(B)+P(C)-P(A\cap B)-P(A\cap C)-P(B\cap C)+P(A\cap B\cap C)$$
(se restan las dobles contadas dos veces y se vuelve a sumar la triple que se restó tres veces).

> [!warning] Los dos errores más típicos
> - Sumar $P(A)+P(B)$ para "A o B" **sin** restar la intersección cuando no son incompatibles.
> - Olvidar que "$A$ pero no $B$" es $P(A)-P(A\cap B)$, no $P(A)-P(B)$.

---

## 4. Probabilidad condicionada

### 4.1 Intuición
A veces sabemos algo del resultado y la probabilidad cambia. Ej.: en un dado, $P(3)=\frac16$, pero si sabemos que **salió impar**, los resultados posibles son $\{1,3,5\}$ y la probabilidad de 3 es $\frac13$. Es "reducir el universo": el suceso conocido pasa a ser el nuevo $\Omega$.

### 4.2 Definición
> [!definition] Probabilidad condicionada
> Para $P(B)>0$:
> $$P(A|B)=\frac{P(A\cap B)}{P(B)}$$
> "probabilidad de $A$ **sabiendo que** $B$ ha ocurrido". Se divide entre $P(B)$ porque $B$ es ahora el universo; el numerador son los casos de $A$ que están **dentro** de $B$.

*Ejemplo del dado:* $P(3|\text{impar})=\frac{P(\{3\})}{P(\{1,3,5\})}=\frac{1/6}{3/6}=\frac13$ ✔.

### 4.3 Regla del producto (despejando)
$$P(A\cap B)=P(A|B)\,P(B)=P(B|A)\,P(A)$$
Es lo que permite calcular **probabilidades de caminos en un árbol**: "probabilidad del primer paso × probabilidad del segundo dado el primero".
Para tres sucesos *(añadido)*: $P(A\cap B\cap C)=P(A)\,P(B|A)\,P(C|A\cap B)$.

> [!warning] $P(A|B)\neq P(B|A)$ en general. Ej.: $P(\text{positivo}|\text{enfermo})=0.99$ no es $P(\text{enfermo}|\text{positivo})$ (ver §7, Bayes).

### 4.4 Ejemplo resuelto: dado trucado (S10, ej. 1)
*Enunciado:* un dado trucado cumple que $P(k)$ es **proporcional** a $k$. Calcular (1.1) $P(3|\text{impar})$ y (1.2) $P(A|B)$ con $A=\{2,4,6\}$, $B=\{4,5,6\}$.

1. **Calcular las probabilidades.** Proporcional significa $P(k)=C\cdot k$ con $C$ constante. Los axiomas obligan: $1=P(\Omega)=\sum_{k=1}^6Ck=C(1+2+\dots+6)=21C$ ⇒ $C=\frac1{21}$, es decir $P(k)=\frac{k}{21}$.
   (Suma $\sum_{k=1}^nk=\frac{n(n+1)}2$.)
2. **1.1** $I=\{1,3,5\}$: $P(I)=\frac{1+3+5}{21}=\frac9{21}$; $P(3\cap I)=P(3)=\frac3{21}$. $P(3|I)=\frac{3/21}{9/21}=\frac13$.
3. **1.2** $A\cap B=\{4,6\}$: $P(A\cap B)=\frac{4+6}{21}=\frac{10}{21}$; $P(B)=\frac{4+5+6}{21}=\frac{15}{21}$. $P(A|B)=\frac{10}{15}=\frac23$.

---

## 5. Independencia

### 5.1 Intuición
$A$ y $B$ son independientes si **saber que ocurre uno no cambia la probabilidad del otro**.

> [!definition] Independencia
> $A$ y $B$ son independientes si $P(A\cap B)=P(A)\,P(B)$. Equivalente (si $P(B)>0$): $P(A|B)=P(A)$.

Si $A,B$ independientes, también lo son $A$ y $\bar B$, $\bar A$ y $B$, $\bar A$ y $\bar B$ *(añadido)*.

### 5.2 Independiente ≠ incompatible

| | Incompatibles | Independientes |
|---|---|---|
| Condición | $A\cap B=\emptyset$ | $P(A\cap B)=P(A)P(B)$ |
| Significado | no pueden ocurrir juntos | no se influyen |
| $P(A\cap B)$ | $0$ | $P(A)P(B)$ |

> [!warning] Si $P(A)>0$, $P(B)>0$ e incompatibles, **no** pueden ser independientes: $P(A\cap B)=0\neq P(A)P(B)>0$. De hecho saber que ocurre $A$ implica que **no** ocurre $B$, justo lo contrario de "no influir".

### 5.3 Comprobar independencia (ejemplos de clase)
- **Ordenadores R/V (S5):** $P(R)=0.06$, $P(V)=0.08$, $P(R\cap V)=0.04$. Producto: $0.06\cdot0.08=0.0048\neq0.04$ ⇒ **no independientes**. Más cálculos: $P(R\cup V)=0.06+0.08-0.04=0.10$; $P(\overline{R\cup V})=0.90$; sólo $R$: $0.06-0.04=0.02$; $P(\bar V)=0.92$; $P(R|V)=\frac{0.04}{0.08}=0.5$ *(cálculo propio de la nota, no está en la diapositiva)*.
- **Emails PR/PV (Test 1, P10):** $0.6\cdot0.3=0.18=P(R\cap V)$ ⇒ independientes.
- **P8 Test 1:** independientes ⇒ $0.7=0.4+p-0.4p$.

---

## 6. Partición, probabilidad total y Bayes

### 6.1 Partición
> [!definition] $\{A_1,\dots,A_m\}$ es partición de $\Omega$ si
> 1) son **disjuntos** dos a dos, 2) su **unión** es $\Omega$, y 3) (en el curso) **no vacíos**, con $P(A_i)>0$.
Idea: $\Omega$ queda "troceado" en casos exhaustivos y sin solape (ej.: "viene de la fábrica 1, 2, 3 o 4"). Ver [[EIO-Tema-1.1-TeoriaConjuntos#2.9 Complemento, De Morgan, átomos y partición]].

### 6.2 Teorema de la probabilidad total
> [!theorem] Probabilidad total
> Si $\{A_i\}$ es partición de $\Omega$ y $B$ es cualquier suceso:
> $$P(B)=\sum_{i=1}^mP(B|A_i)\,P(A_i)$$

**Por qué:** $B=\bigcup_i(B\cap A_i)$ (cada elemento de $B$ cae en un único $A_i$), las piezas $B\cap A_i$ son disjuntas, así que por el axioma 3 $P(B)=\sum P(B\cap A_i)$ y por la regla del producto $P(B\cap A_i)=P(B|A_i)P(A_i)$. (Es la demostración de S5.)
**Lectura:** la probabilidad de $B$ es la media de $P(B|A_i)$ **ponderada** por lo probable que es cada caso $A_i$.

### 6.3 Teorema de Bayes
> [!theorem] Bayes
> $$P(A_j|B)=\frac{P(B|A_j)\,P(A_j)}{P(B)}=\frac{P(B|A_j)\,P(A_j)}{\sum_iP(B|A_i)P(A_i)}$$

**Por qué:** $P(A_j\cap B)=P(B|A_j)P(A_j)=P(A_j|B)P(B)$ (regla del producto dos veces); despejas $P(A_j|B)$ y en el denominador usas la probabilidad total.
**Lectura:** invierte el condicionamiento. Los datos suelen darse como $P(\text{efecto}|\text{causa})$ (el test da positivo si hay virus) y Bayes da $P(\text{causa}|\text{efecto})$ (hay virus si el test dio positivo).

### 6.4 Árboles: la forma más segura de hacerlo
1. Cada **rama** lleva una probabilidad **condicionada** al camino anterior.
2. La probabilidad de un **camino** = producto de sus ramas.
3. **Total** $P(B)$ = suma de los caminos que **acaban en $B$**.
4. **Bayes** $P(A_j|B)$ = (camino por $A_j$ que acaba en $B$) ÷ (suma de todos los caminos que acaban en $B$).
5. Las ramas que salen de un mismo nodo suman 1.

```mermaid
graph LR
  O((inicio)) -->|0.2| E[Ingeniero]
  O -->|0.2| A[Economista]
  O -->|0.6| B[Otros]
  E -->|0.75| D1[Directivo]
  E -->|0.25| N1[No directivo]
  A -->|0.5| D2[Directivo]
  A -->|0.5| N2[No directivo]
  B -->|0.2| D3[Directivo]
  B -->|0.8| N3[No directivo]
```
(Ejemplo S10 "Bayes – ejercicio 1", resuelto en §8.)

### 6.5 Con o sin devolución
- **Con devolución:** el estado no cambia ⇒ extracciones **independientes**.
- **Sin devolución:** las probabilidades de la 2.ª extracción **dependen** de la 1.ª ⇒ hay que condicionar ("dependientes = sin devolución", S10).

---

## 7. Cómo atacar un problema (método)
1. **Define los sucesos** con letras ($V$ = "tiene virus", $+$ = "positivo"…). En el curso se hace siempre antes de calcular.
2. **Escribe los datos como probabilidades** y fíjate en cuáles son condicionadas ("de los ingenieros, el 75 %…" → $P(D|E)=0.75$).
3. **Escribe lo que se pide** ("probabilidad de ser ingeniero **sabiendo** que es directivo" → $P(E|D)$).
4. Elige herramienta: ¿suma/complemento? ¿producto? ¿árbol (total)? ¿Bayes?
5. Calcula, comprueba que $0\le P\le1$ y que lo que tiene que sumar 1 suma 1.

> [!tip] Pistas del enunciado
> "sabiendo que", "si se sabe que", "dado que" → condicionada. "Al menos uno" → unión o complemento de "ninguno". "Se sabe el resultado y se pregunta por la causa" → Bayes.

### Estrategia para tres sucesos con Venn (S5, periódicos A, B, C)
Rellena el diagrama **de dentro hacia fuera**: 1) $P(A\cap B\cap C)$; 2) las dobles restándole la triple (p. ej. $P(A\cap B\cap\bar C)=P(A\cap B)-P(A\cap B\cap C)$); 3) las simples sólo-$A$, sólo-$B$, sólo-$C$; 4) al final, $P(\overline{A\cup B\cup C})=1-P(A\cup B\cup C)$. Con la tabla de átomos de [[EIO-Ejercicios-ConjuntosCombinatoria]] se ve igual.
*Resultados de clase (n=1000):* sólo $A$ = 0.17; $P(A\cup B\cup C)=0.47$; ninguno = 0.53; $B\cup C$ sin $A$ = 0.17; $P(A|B\cup C)=\frac{0.13}{0.30}\approx0.43$ (los datos del enunciado están en la sesión 5).

---

## 8. Problemas resueltos paso a paso

### 8.1 Test médico (S6): Bayes con prevalencia baja
*Sucesos:* $E$ = "enfermo", $T$ = "test positivo". Datos: $P(E)=0.01$, falso positivo $P(T|\bar E)=0.01$, falso negativo $P(\bar T|E)=0.01$.
1. $P(T|E)=1-P(\bar T|E)=0.99$.
2. Total: $P(T)=P(T|E)P(E)+P(T|\bar E)P(\bar E)=0.99\cdot0.01+0.01\cdot0.99=0.0198$.
3. Bayes: $P(E|T)=\frac{0.99\cdot0.01}{0.0198}=\mathbf{0.5}$.
**Lectura:** aunque el test "acierta el 99 %", sólo la mitad de los positivos están enfermos, porque hay muchos más sanos que enfermos y el 1 % de falsos positivos entre los sanos pesa tanto como los enfermos detectados.

### 8.2 Fábricas (S10): probabilidad total
Cuatro fábricas con $P(F_i)=0.4,\,0.3,\,0.2,\,0.1$ y defectuosos $P(M|F_i)=0.01,\,0.02,\,0.07,\,0.04$.
$$P(M)=0.4\cdot0.01+0.3\cdot0.02+0.2\cdot0.07+0.1\cdot0.04=0.004+0.006+0.014+0.004=\mathbf{0.028}$$
Pregunta de clase: $P(B)=1-0.028=0.972$ (bien = complemento).

### 8.3 Bombillas (S10)
Tres cajas equiprobables ($\frac13$ cada una): fallan $\frac4{10}$, $\frac16$ y $\frac38$.
$$P(F)=\tfrac13\!\left(\tfrac4{10}+\tfrac16+\tfrac38\right)=\tfrac13\cdot\tfrac{48+20+45}{120}=\tfrac{113}{360}=0.3139$$
(Denominador común: $10=2\cdot5$, $6=2\cdot3$, $8=2^3$ ⇒ 120.)

### 8.4 Bayes, ejercicio 1 (S10)
$E$ ingeniero (0.2), $A$ economista (0.2), $B$ otros (0.6). $P(D|E)=0.75$, $P(D|A)=0.5$, $P(D|B)=0.2$. Se pide $P(E|D)$.
1. $P(D)=0.75\cdot0.2+0.5\cdot0.2+0.2\cdot0.6=0.15+0.10+0.12=0.37$.
2. $P(E|D)=\frac{0.15}{0.37}=\mathbf{0.405}$.

### 8.5 Bayes, ejercicio 2 (S10): examen tipo test
$S$ = "sabe la respuesta" ($0.75$), $\bar S$ ($0.25$). $B$ = "responde bien". Si sabe: $P(B|S)=1$. Si no sabe y adivina entre 5 opciones: $P(B|\bar S)=0.2$.
1. $P(B)=1\cdot0.75+0.2\cdot0.25=0.8$.
2. $P(S|B)=\frac{1\cdot0.75}{0.8}=\mathbf{0.9375}$.

### 8.6 Bolas sin devolución (S10)
Caja con 3 azules y 2 verdes; se sacan dos **sin devolver**.
- $P(AA)=\frac35\cdot\frac24=\frac3{10}$ (tras sacar una azul quedan 2 azules de 4).
- $P(VV)=\frac25\cdot\frac14=\frac1{10}$.
- Mismo color: $\frac3{10}+\frac1{10}=\frac25$.
- Una de cada: $P(AV)+P(VA)=\frac35\cdot\frac24+\frac25\cdot\frac34=\frac3{10}+\frac3{10}=\frac35$ (también $1-\frac25$).

### 8.7 Motos (S10): independientes
$P(F_1)=0.97$, $P(F_2)=0.92$ (funciona). Compra si $P(\text{alguna no funciona})\ge0.10$. Suponiendo independencia *(añadido)*: $P(\text{ninguna falla})=0.97\cdot0.92=0.8924$ ⇒ $P(\text{alguna falla})=0.1076\ge0.10$ ⇒ **sí la comprará**.

### 8.8 Emails con virus (Test 1, P9)
Ver [[EIO-Ejercicios-Test1]]: $P(+|V)=0.99$, $P(+)=0.059$, $P(V|+)=0.839$.

---

## 9. Errores típicos (resumen)
- Confundir $P(A|B)$ con $P(B|A)$.
- Usar $P(\bar A)=1-P(A)$ con condicionadas: $P(\bar A|B)=1-P(A|B)$, pero $P(A|\bar B)\neq1-P(A|B)$.
- Dar por independientes sucesos sin comprobarlo.
- Olvidar la partición completa en probabilidad total (faltar un caso).
- Sumar probabilidades de caminos que no son disjuntos, o multiplicar en vez de sumar entre caminos distintos.

## 10. Comprueba que lo has entendido
1. $P(A)=0.3$, $P(B)=0.5$, $P(A\cap B)=0.1$. Calcula $P(A\cup B)$, $P(A|B)$, $P(\overline{A\cup B})$ y di si son independientes. *(0.7; 0.2; 0.3; no, $0.15\neq0.1$)*
2. En §8.1, ¿qué pasa con $P(E|T)$ si la prevalencia baja a 0.001? *(sale ≈ 0.09: apenas 1 de cada 11 positivos está enfermo)*
3. ¿Por qué en 8.6 las dos extracciones no son independientes?
4. Una urna con 4 rojas y 6 blancas; sacas 2 con devolución: $P(\text{las dos rojas})$. ¿Y sin devolución? *(0.16; $\frac4{10}\cdot\frac39=0.133$)*

## 11. Python *(añadido)*
```python
# Bayes del test médico
pE, fp, fn = .01, .01, .01
pT = (1-fn)*pE + fp*(1-pE)
print((1-fn)*pE/pT)             # 0.5

# Simulación Monte Carlo del mismo problema
import numpy as np
rng = np.random.default_rng(0); N = 2_000_000
enf = rng.random(N) < pE
pos = np.where(enf, rng.random(N) > fn, rng.random(N) < fp)
print(enf[pos].mean())          # ≈ 0.5
```
Un resultado simulado cercano al calculado es una buena comprobación de que has planteado bien el problema.
