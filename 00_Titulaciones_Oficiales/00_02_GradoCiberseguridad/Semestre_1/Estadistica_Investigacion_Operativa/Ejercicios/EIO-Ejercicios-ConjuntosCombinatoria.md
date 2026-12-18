---
tags: [EIO, ejercicios, conjuntos, combinatoria]
actividad: Ejercicios para practicar (hoja del profesor, 02/11/2026)
fuente: 03GCIB-eje_practicar-conjuntoscombinatoria.pdf
---

# Ejercicios para practicar — Conjuntos y combinatoria (resolución detallada)

> Hoja: [[03GCIB-eje_practicar-conjuntoscombinatoria.pdf]]. Clases: [[EIO-clase02]], [[EIO-clase03]], [[EIO-clase04]].
> Cómo usar esta nota: 1) intenta el ejercicio; 2) abre el enlace "📖 Teoría" y repasa el apartado; 3) compara tu desarrollo con el de aquí; 4) anota tu error en una línea.

## Mapa: ejercicio → tema → apartado

| Ejercicio | Tema | 📖 Apartado |
|---|---|---|
| 1 a) | Conjuntos por extensión, múltiplos | [[EIO-Tema-1.1-TeoriaConjuntos#2.1 Por extensión y por comprensión (diap. 19-23)]] |
| 1 b), 1 c), 2 b) | Operaciones, complemento, De Morgan, diferencia | [[EIO-Tema-1.1-TeoriaConjuntos#2.6 Operaciones (S2: pp. 11-17)]] y [[EIO-Tema-1.1-TeoriaConjuntos#2.9 Complemento, De Morgan, átomos y partición]] |
| 1 d), 2 a), 2 c) | Átomos y partición | [[EIO-Tema-1.1-TeoriaConjuntos#2.9 Complemento, De Morgan, átomos y partición]] |
| 2.1 | Permutaciones | [[EIO-Tema-1.3-Combinatoria#4. Permutaciones]] |
| 2.2 | Variaciones | [[EIO-Tema-1.3-Combinatoria#5. Variaciones]] y [[EIO-Tema-1.3-Combinatoria#2. Principio del producto]] |
| 2.3 | Combinaciones, partes y estrellas y barras | [[EIO-Tema-1.3-Combinatoria#6. Combinaciones]], [[EIO-Tema-1.3-Combinatoria#7. Combinaciones con repetición (estrellas y barras)]] |

---

# Parte 1. Teoría de conjuntos

$\Omega=\{1,\dots,12\}$; $A$ = múltiplos de 2; $B$ = de 3; $C$ = de 5.

> [!warning] Dos erratas probables en la hoja *(añadido)*
> 1) En 1 b) el cuarto conjunto aparece como $\bar A\cup\bar D$, pero 1 d) dice que los **cuatro** de b) forman partición: eso sólo ocurre con $\bar A\cap\bar D$. Resuelvo con $\bar A\cap\bar D$ y calculo también la unión.
> 2) En 2 c) la definición exige subconjuntos no vacíos y dos de los ocho son vacíos.

## Herramienta clave: tabla de pertenencia
Una fila por elemento; 1 si pertenece a $A$, $B$ o $C$. Todo lo demás se **lee** de la tabla.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $A$ (pares) | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 |
| $B$ (÷3) | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 |
| $C$ (÷5) | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| código $ABC$ | 000 | 100 | 010 | 100 | 001 | 110 | 000 | 100 | 010 | 101 | 000 | 110 |

## Ejercicio 1
$D$ = múltiplos de 3 **o** de 5 $=B\cup C$ (la "o" es unión: basta cumplir una).

### a) Determinar $A$, $D$, $\bar A$, $\bar D$
- $A=\{2,4,6,8,10,12\}$.
- $D=B\cup C=\{3,6,9,12\}\cup\{5,10\}=\{3,5,6,9,10,12\}$.
- $\bar A=\Omega\setminus A$ = los impares $=\{1,3,5,7,9,11\}$.
- $\bar D=\Omega\setminus D=\{1,2,4,7,8,11\}$ (los que no son múltiplos de 3 ni de 5).

*Comprobación:* $|A|+|\bar A|=6+6=12$ ✔; $|D|+|\bar D|=6+6=12$ ✔.

### b) Intersecciones
Intersección = "cumple las dos condiciones". Se leen de la tabla combinando $A$ y $D$ (con $D=1$ si es múltiplo de 3 o 5).

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $A$ | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 |
| $D$ | 0 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 1 |

- $A\cap D$ ($A=1$ y $D=1$): $\{6,10,12\}$.
- $A\cap\bar D$ ($A=1$, $D=0$): $\{2,4,8\}$.
- $\bar A\cap D$ ($A=0$, $D=1$): $\{3,5,9\}$.
- $\bar A\cap\bar D$ ($A=0$, $D=0$): $\{1,7,11\}$.
- Si el cuarto fuera $\bar A\cup\bar D$ ("falta en $A$ **o** falta en $D$"): $\{1,2,3,4,5,7,8,9,11\}$. Por De Morgan es $\overline{A\cap D}$ ✔ (todo menos $\{6,10,12\}$).

### c) Uniones, complementos, diferencias
- $A\cup D=\{2,3,4,5,6,8,9,10,12\}$ (los que cumplen $A$ **o** $D$; el 6, 10 y 12 no se repiten).
- $\overline{A\cup D}=\{1,7,11\}$ (el resto de $\Omega$).
- $\bar A\cap\bar D=\{1,7,11\}$: **coincide con el anterior** por la 1.ª ley de De Morgan, $\overline{A\cup D}=\bar A\cap\bar D$.
- $\overline{A\cap D}=\{1,2,3,4,5,7,8,9,11\}$ (si el tercero fuera ese; 2.ª ley de De Morgan).
- $A\setminus D=A\cap\bar D=\{2,4,8\}$ (pares que no son múltiplos de 3 ni de 5).
- $D\setminus A=D\cap\bar A=\{3,5,9\}$ (múltiplos de 3 o 5 que no son pares).

> [!warning] $A\setminus D\neq D\setminus A$: la diferencia no es conmutativa.

### d) Comprobar que $\mathcal P$ es partición
$\mathcal P=\{\{6,10,12\},\{2,4,8\},\{3,5,9\},\{1,7,11\}\}$. Hay que comprobar la Definición 1 más la condición de no vacío:
1. **No vacíos:** los cuatro tienen 3 elementos ✔.
2. **Disjuntos dos a dos:** en la tabla cada columna (cada $n$) cae en **una sola** combinación $(A,D)$ ✔.
3. **Unión $=\Omega$:** $3+3+3+3=12=|\Omega|$ y no hay solapamientos ✔.

**Razón de fondo:** $A$ y $D$ dividen $\Omega$ según "$\in/\notin$" cada uno: $2^2=4$ combinaciones ⇒ 4 átomos. Ver [[EIO-Tema-1.1-TeoriaConjuntos#2.9 Complemento, De Morgan, átomos y partición]].

## Ejercicio 2
**Explícitos:** $B=\{3,6,9,12\}$, $C=\{5,10\}$.
$\bar B=\{1,2,4,5,7,8,10,11\}$, $\bar C=\{1,2,3,4,6,7,8,9,11,12\}$.
*Comprobación:* $|B|+|\bar B|=4+8=12$; $|C|+|\bar C|=2+10=12$ ✔.

### a) Los 8 átomos
Con 3 conjuntos hay $2^3=8$ combinaciones de pertenencia. Se leen del "código $ABC$" de la tabla (1 = pertenece, 0 = en el complemento):

| Código $ABC$ | Átomo | Elementos | $\lvert\cdot\rvert$ |
|---|---|---|---|
| 111 | $A\cap B\cap C$ | ∅ (haría falta un múltiplo de 30) | 0 |
| 011 | $\bar A\cap B\cap C$ | ∅ (impar y múltiplo de 15) | 0 |
| 101 | $A\cap\bar B\cap C$ | $\{10\}$ | 1 |
| 110 | $A\cap B\cap\bar C$ | $\{6,12\}$ | 2 |
| 100 | $A\cap\bar B\cap\bar C$ | $\{2,4,8\}$ | 3 |
| 010 | $\bar A\cap B\cap\bar C$ | $\{3,9\}$ | 2 |
| 001 | $\bar A\cap\bar B\cap C$ | $\{5\}$ | 1 |
| 000 | $\bar A\cap\bar B\cap\bar C$ | $\{1,7,11\}$ | 3 |

*Comprobación:* $0+0+1+2+3+2+1+3=12=|\Omega|$ ✔.

### b) Conjuntos con complemento de una unión
Usa De Morgan: $\overline{B\cup C}=\bar B\cap\bar C$.
- $A\cap\overline{B\cup C}=A\cap\bar B\cap\bar C=\{2,4,8\}$ (pares que no son múltiplos de 3 ni de 5).
- $B\cap\overline{A\cup C}=\bar A\cap B\cap\bar C=\{3,9\}$ (múltiplos de 3 impares que no son de 5).
- $C\cap\overline{A\cup B}=\bar A\cap\bar B\cap C=\{5\}$ (el 10 es par, queda fuera).

Cada uno es "**sólo** en ese conjunto": coinciden con los átomos 100, 010 y 001.

### c) ¿Partición?
Por la lógica de los átomos: **disjuntos** (un elemento tiene un único código) y **unión $=\Omega$** (todo elemento tiene código). Pero la Definición 1 exige **no vacíos**: $A\cap B\cap C=\emptyset$ y $\bar A\cap B\cap C=\emptyset$. Por tanto los **8** no son partición en sentido estricto; los **6 no vacíos** sí.

---

# Parte 2. Combinatoria

> [!tip] Antes de calcular, responde siempre: ¿importa el orden? ¿ordeno todos o relleno $k$ puestos? ¿hay repetición? → [[EIO-Tema-1.3-Combinatoria#3. Las 3 preguntas]].

## 2.1 Permutaciones

**1. Ordenar 7 libros distintos.**
- *Tema:* permutaciones simples ([[EIO-Tema-1.3-Combinatoria#4. Permutaciones]]).
- *Razonamiento:* 7 opciones para el primer lugar, 6 para el segundo… (principio del producto).
- $P_7=7\cdot6\cdots1=7!=\mathbf{5040}$.

**2. Anagramas de MATEMATICAS.**
- *Tema:* permutaciones con repetición ([[EIO-Tema-1.3-Combinatoria#Permutaciones con repetición]]).
- *Paso 1, contar letras:* M-A-T-E-M-A-T-I-C-A-S ⇒ **11** letras: M×2, A×3, T×2, y E, I, C, S una vez cada una.
- *Paso 2, fórmula:* $\dfrac{11!}{2!\,3!\,2!}=\dfrac{39916800}{24}=\mathbf{1663200}$.
- *Error típico:* contar 10 letras (da 151 200).

> [!warning] Discrepancia con el Resumen *(añadido)*
> `Resumen_Estadística.pdf` (tema 2) usa MATEMATICAS como ejemplo con "10 letras" y divide $10!$ entre $3!\,2!\,2!$. La palabra tiene 11 letras (comprobado con Python abajo), así que el cálculo correcto es $11!/(2!\,3!\,2!)=1663200$. Si en el test sale esta palabra, cuenta tú las letras.

**3. Números de 7 cifras que empiezan por 1 con los dígitos 1,2,2,3,3,3,5.**
- *Tema:* permutaciones con repetición + posición fija.
- *Razonamiento:* el primer 1 está fijo; se ordenan los 6 restantes: 2,2,3,3,3,5.
- $\dfrac{6!}{2!\,3!}=\dfrac{720}{12}=\mathbf{60}$.
- *Error típico:* permutar los 7 dígitos (daría $7!/(2!3!)=420$, que cuenta también los que no empiezan por 1).

## 2.2 Variaciones

**1. Presidente, vicepresidente, secretario entre 10.** ([[EIO-Tema-1.3-Combinatoria#5. Variaciones]])
- Orden importa (cargos distintos) y nadie repite cargo.
- $10\cdot9\cdot8=V_{10,3}=\dfrac{10!}{7!}=\mathbf{720}$.

**2. Contraseñas de 4 caracteres con dígitos 0-9.**
- Los dígitos pueden repetirse y el orden importa ⇒ $VR$.
- $10\cdot10\cdot10\cdot10=10^4=\mathbf{10000}$.

**3. Números de 4 cifras.** ([[EIO-Tema-1.3-Combinatoria#2. Principio del producto]])
- Un número de 4 cifras no puede empezar por 0.
- $9\cdot10\cdot10\cdot10=\mathbf{9000}$.
- *Comprobación:* de 1000 a 9999 hay $9999-1000+1=9000$ ✔.

**4. Banderas de 3 franjas, 9 colores.**
- a) Colores distintos, el orden importa (la bandera cambia): $9\cdot8\cdot7=V_{9,3}=\mathbf{504}$.
- b) Colores repetibles: $9\cdot9\cdot9=9^3=\mathbf{729}$.
- *Control:* $729-504=225$ banderas con algún color repetido.

## 2.3 Combinaciones

**1. Grupos de 3 personas entre 10.** ([[EIO-Tema-1.3-Combinatoria#6. Combinaciones]])
- El orden no importa (grupo). Variaciones $720$ cuentan cada grupo $3!=6$ veces.
- $\dbinom{10}3=\dfrac{10\cdot9\cdot8}{3!}=\dfrac{720}{6}=\mathbf{120}$.

**2. Subconjuntos de $k$ elementos de un conjunto de 5.**
- Para cada $k$: $\binom5k$.

| $k$ | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| $\binom5k$ | 5 | 10 | 10 | 5 | 1 |

- Total ($k=1..5$): $5+10+10+5+1=\mathbf{31}$.
- *Conexión con partes:* con $k=0$ (el vacío) suman $32=2^5=|\mathcal P(A)|$, así que 31 son los **no vacíos** ([[EIO-Tema-1.1-TeoriaConjuntos#2.7 Partes de un conjunto (S2: pp. 18-21)]]).
- *Simetría:* $\binom51=\binom54$, $\binom52=\binom53$ ✔.

**3. Recibir 3 virus en 8 ordenadores.** ([[EIO-Tema-1.3-Combinatoria#7. Combinaciones con repetición (estrellas y barras)]])
- *Modelo:* 3 virus idénticos (★) repartidos entre 8 ordenadores (7 barras); un ordenador puede recibir varios.
- $CR_{8,3}=\dbinom{8+3-1}{3}=\dbinom{10}3=\mathbf{120}$.
- *Si los virus fueran distinguibles:* cada virus elige ordenador, $8^3=512$ *(añadido)*. Como la hoja está en la sección de combinaciones con repetición, la lectura buscada es 120.

**4. 4 malware de entre 7 tipos (pueden repetirse tipo).**
- $CR_{7,4}=\dbinom{7+4-1}4=\dbinom{10}4=\dfrac{10\cdot9\cdot8\cdot7}{24}=\mathbf{210}$.

**5. $12=x_1+x_2+x_3$ (los $x_i$ pueden coincidir).**
- *Modelo:* repartir 12 unidades entre 3 variables ⇒ estrellas y barras con $n=3$, $k=12$.
- Enteros $\ge0$: $CR_{3,12}=\dbinom{14}{12}=\dbinom{14}2=\mathbf{91}$.
- Enteros $\ge1$ (el $\mathbb N$ del curso empieza en 1): $y_i=x_i-1\ge0$ suman 9 ⇒ $CR_{3,9}=\dbinom{11}9=\dbinom{11}2=\mathbf{55}$.
- La hoja no precisa si los sumandos pueden ser 0: pregunta o indica ambas.

---

## Errores frecuentes
- Contar mal las letras de la palabra (MATEMATICAS: 11, no 10).
- Permutar todos los dígitos cuando uno va fijo (2.1.3).
- Poner $10^4$ en "números de 4 cifras" (olvidar el primer dígito ≠ 0).
- Confundir variación y combinación: ¿al intercambiar cambia el resultado?
- En $CR$ confundir $n$ (tipos) con $k$ (objetos): $\binom{n+k-1}k$.
- En conjuntos: tomar $A\cup\bar D$ por $A\cap\bar D$, o olvidar que los átomos pueden ser vacíos.

## Verificación (Python)
```python
from math import comb, perm, factorial as f
from itertools import product
print(len("MATEMATICAS"), f(11)//(f(2)*f(3)*f(2)))   # 11 1663200
print(f(6)//(f(2)*f(3)), perm(10,3), 9*10**3, perm(9,3), 9**3)
print(comb(10,3), [comb(5,k) for k in range(1,6)], comb(10,3), comb(10,4))
print(sum(1 for x in product(range(13),repeat=3) if sum(x)==12))                  # 91
print(sum(1 for x in product(range(1,13),repeat=3) if sum(x)==12))                # 55
```

## Para practicar
1. $\Omega=\{1,\dots,20\}$, $A$ pares, $B$ múltiplos de 3, $C$ múltiplos de 5: construye la tabla de pertenencia, calcula los 8 átomos y di cuántos son no vacíos.
2. Anagramas de CIBERSEGURIDAD: cuenta letras primero. ¿Probabilidad de que empiece por C?
3. PIN de 6 dígitos: ¿cuántos sin repetir dígito? ¿cuántos con al menos una repetición? ($10^6-V_{10,6}$)
