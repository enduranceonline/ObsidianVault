---
bloque: "Bloque 3 · Estadística e inferencia"
orden: "3.2"
tags: [EIO, tema, estadistica-descriptiva]
fuentes: [S6 11/11 (incluye pp. 35-39 del archivo "7"), Resumen_Estadística tema 1]
---

# Estadística descriptiva

> Fuentes: [[03GCIB_Sesión_6-11_11_26_OpenBoard.pdf]], [[03GCIB_Sesión_7-11_11_26_OpenBoard.pdf]] (misma clase del 11/11 con 5 páginas extra), `Resumen_Estadística.pdf` (tema 1). Introducción general: [[EIO-Tema-3.1-IntroduccionEstadistica]]. Clase: [[EIO-clase06]]. Lo marcado *(añadido)* no está en el material.
> Relacionado: [[EIO-Tema-2.2-VariablesAleatorias]] (la media y la varianza teóricas $E$ y Var son el equivalente "de población ideal" de estas), [[EIO-Ejercicios-Test2]] (preguntas 1-4).

---

## 1. Intuición: para qué sirve
Tenemos **muchos datos** y queremos resumirlos: ¿cuál es el valor típico? ¿cuánto varían? ¿qué forma tienen? La estadística descriptiva responde con **tablas, gráficos y números** (parámetros). No saca conclusiones sobre algo más grande: eso es la inferencia (otra parte del curso).

## 2. Vocabulario (todo definido)

| Término | Significado | Ejemplo |
|---|---|---|
| **Población** | Conjunto de todos los individuos que interesan | Todos los estudiantes de la VIU |
| **Individuo** | Cada elemento de la población | Un estudiante |
| **Muestra** | Subconjunto de la población que realmente observamos | 30 estudiantes |
| **Tamaño muestral** $n$ (o $N$) | Número de datos | $n=30$ |
| **Carácter** (variable) | Lo que se observa en cada individuo | Peso, color de ojos |
| **Modalidades** | Posibles valores del carácter | "azul", "marrón"… |

### Tipos de carácter
- **Cualitativo:** categorías, no numérico (color, tipo de malware).
- **Cuantitativo discreto:** números "sueltos" (nº de hermanos: 0, 1, 2…).
- **Cuantitativo continuo:** cualquier valor de un intervalo (peso, altura, tiempo).

> [!tip] Test rápido: ¿tiene sentido un valor intermedio (2.5 hermanos)? No ⇒ discreto. ¿Sí (2.5 kg)? ⇒ continuo.

---

## 3. Tablas de frecuencias

Para **cada valor** $x_i$ (o cada intervalo) se calcula:

| Símbolo | Nombre | Cómo se obtiene |
|---|---|---|
| $f_i$ | frecuencia **absoluta** | cuántas veces aparece |
| $h_i=\dfrac{f_i}{n}$ | frecuencia **relativa** | proporción (suma 1) |
| $F_i$ | absoluta **acumulada** | $f_1+\dots+f_i$ (la última es $n$) |
| $H_i$ | relativa acumulada | $h_1+\dots+h_i$ (la última es 1) |

### 3.1 Datos continuos: se agrupan en intervalos (clases)
Notación del curso: $[a,b)$ incluye $a$ y no $b$ (en algunos apuntes del profesor aparece $[a,b[$, es lo mismo). Para operar se usa la **marca de clase** $c_i$ = punto medio del intervalo: $c_i=\frac{a+b}2$.

> [!example] Edades (S6, ejercicio: clases de 10 años), $n=50$
> | Clase $[a,b)$ | $c_i$ | $f_i$ | $h_i$ | $F_i$ | $H_i$ | ángulo $h_i\cdot360^\circ$ |
> |---|---|---|---|---|---|---|
> | $[10,20)$ | 15 | 8 | 0.16 | 8 | 0.16 | 57.6° |
> | $[20,30)$ | 25 | 15 | 0.30 | 23 | 0.46 | 108° |
> | $[30,40)$ | 35 | 12 | 0.24 | 35 | 0.70 | 86.4° |
> | $[40,50)$ | 45 | 10 | 0.20 | 45 | 0.90 | 72° |
> | $[50,60)$ | 55 | 5 | 0.10 | 50 | 1.00 | 36° |
> | Total | | 50 | 1 | | | 360° |

---

## 4. Gráficos
- **Diagrama de barras** (discreto o cualitativo): una barra por valor, altura $f_i$ (o $h_i$). Las barras están separadas.
- **Histograma** (continuo): rectángulos **pegados**, uno por clase. **El área = base × altura** representa la frecuencia. Si todas las clases tienen el **mismo ancho** (como en los ejercicios 1.10-1.12), basta usar como altura la frecuencia $f_i$.
- **Diagrama de sectores:** cada categoría ocupa un ángulo $h_i\cdot360^\circ$ (ver última columna de arriba).

---

## 5. Parámetros de centralización: "el valor típico"

### 5.1 Media aritmética
$$\bar x=\frac{\sum_i x_i\,f_i}{n}$$
Datos sueltos: $\bar x=\frac{\sum x_i}n$. En intervalos se usa $c_i$ en lugar de $x_i$.
**Idea:** punto de equilibrio de los datos. **Sensible a valores extremos.**

> [!example] Edades: $\sum c_if_i=15\cdot8+25\cdot15+35\cdot12+45\cdot10+55\cdot5=120+375+420+450+275=1640$ ⇒ $\bar x=\frac{1640}{50}=32.8$ años.

> [!example] (S7) Peso de 30 alumnos agrupados: $\sum c_if_i=2320$, $\bar x=\frac{2320}{30}=77.33$ kg.

### 5.2 Moda
Valor (o **clase modal**) con mayor frecuencia. Puede haber varias. Edades: clase modal $[20,30)$ ($f=15$).

### 5.3 Mediana
Valor que deja **la mitad de los datos a cada lado** (datos ordenados).
- **Datos sueltos, $N$ impar:** el dato en la posición $\frac{N+1}2$.
- **$N$ par:** media de los datos en las posiciones $\frac N2$ y $\frac N2+1$.
- **En tabla:** calcula $\frac N2$ y busca la primera fila con $F_i\ge\frac N2$. Si $F_i$ es **exactamente** $\frac N2$, la mediana es la media de ese valor y el siguiente.
- **Intervalos:** la fila con $F_i\ge N/2$ es la **clase mediana**; el curso la aproxima por su marca de clase (hay una fórmula de interpolación que no se ve en el curso).

> [!example] (S7) Serie de 15 datos: $4,3,2,1,2,5,3,2,1,3,5,3,4,2,5$
> | $x_i$ | $f_i$ | $F_i$ |
> |---|---|---|
> | 1 | 2 | 2 |
> | 2 | 4 | 6 |
> | 3 | 4 | 10 |
> | 4 | 2 | 12 |
> | 5 | 3 | 15 |
> $N=15$, $\frac N2=7.5$; primer $F_i\ge7.5$ es 10 ⇒ **$M_e=3$**.
> Media: $\sum x_if_i=2+8+12+8+15=45$ ⇒ $\bar x=3$. Moda: 2 y 3 (ambas $f=4$).

> [!example] (S7) $N=14$: $\frac N2=7$. Con $F=7$ exacto en $x=2$, el siguiente valor es 3 ⇒ $M_e=\frac{2+3}2=2.5$.

> [!warning] Discrepancia en las diapositivas *(añadido)*
> La tabla del peso de 30 alumnos aparece con $f=(3,2,4,6,8,5,2)$ en el ejemplo de la media y con $f=(3,2,4,7,7,5,2)$ ($F=3,5,9,16,23,28,30$) en el de la mediana. Con la segunda tabla la clase mediana es $[70,80)$ y $M_e\approx75$. Son dos ejemplos con datos distintos; no los mezcles.

---

## 6. Parámetros de dispersión: "cuánto varían"

- **Rango (recorrido):** $\max-\min$.
- **Varianza** (criterio del curso: **se divide entre $n$**):
$$V=\frac1n\sum_if_i(x_i-\bar x)^2=\overline{x^2}-\bar x^2$$
donde $\overline{x^2}=\frac{\sum x_i^2f_i}n$. La segunda forma (media de cuadrados menos cuadrado de la media) es más cómoda para calcular.
- **Desviación típica:** $\sigma=\sqrt V$ (mismas unidades que los datos).
- **Cuartiles** $Q_1,Q_3$: dejan el 25 % y el 75 % de los datos por debajo. **RIC** (rango intercuartílico) $=Q_3-Q_1$: dispersión del 50 % central, **no afectada por extremos**.

> [!warning] Cuasivarianza *(añadido)*
> Dividir entre $n-1$ (cuasivarianza $s^2$) sólo se usa si se pide expresamente; en el curso y en el Test 2 se divide entre $n$ (así lo indica `Resumen_Estadística.pdf`, que menciona ambas). `numpy` usa $n$ por defecto (`ddof=0`).

### 6.1 Ejemplo completo: notas (S6, ejercicio 1.1)
Datos: $12,8,15,9,11,13,7,10,12,14$ ($n=10$). Ordenados: $7,8,9,10,11,12,12,13,14,15$.
1. **Media:** $\frac{111}{10}=11.1$.
2. **Moda:** 12 (aparece dos veces).
3. **Mediana:** $n$ par ⇒ posiciones 5 y 6: $\frac{11+12}2=11.5$.
4. **Rango:** $15-7=8$.
5. **Varianza:** $\sum x^2=144+64+225+81+121+169+49+100+144+196=1293$. $V=\frac{1293}{10}-11.1^2=129.3-123.21=6.09$.
6. **Desviación típica:** $\sigma=\sqrt{6.09}=2.47$.
7. **Cuartiles** *(método "mediana de cada mitad", añadido: el curso no fija el método)*: mitad inferior $7,8,9,10,11$ ⇒ $Q_1=9$; mitad superior $12,12,13,14,15$ ⇒ $Q_3=13$; RIC $=4$.
*(Con $n-1$: $s^2=\frac{60.9}{9}=6.77$, $s=2.60$: no se usa en el curso.)*

### 6.2 Ejemplo agrupado: edades
$\sum f_ic_i^2=8\cdot225+15\cdot625+12\cdot1225+10\cdot2025+5\cdot3025=61250$.
$V=\frac{61250}{50}-32.8^2=1225-1075.84=149.16$; $\sigma=12.21$ años.

---

## 7. Cómo elegir el parámetro
| Situación | Mejor resumen |
|---|---|
| Datos simétricos, sin atípicos | media y $\sigma$ |
| Hay valores extremos | mediana y RIC |
| Categorías (cualitativo) | moda |

> [!tip] Interpretación (Test 2, P4: máquina de café): una máquina está **bien calibrada** si la media está **cerca del objetivo** (exactitud) **y** la desviación típica es **pequeña** (precisión). Con media 250 y $\sigma=1.73$ ⇒ bien calibrada.

---

## 8. Ejercicios propuestos en la clase 6
1.1, 1.4, 1.7, 1.10, 1.11, 1.12 (histograma de la serie del 1.10). Resueltos en [[EIO-Ejercicios-Descriptiva]].

## 9. Comprueba que lo has entendido
1. Datos $2,4,4,6,9$: media, mediana, moda y varianza. *(5; 4; 4; $\frac{153}{5}-25=5.6$)*
2. Si añades el dato 100, ¿cambian más la media o la mediana? ¿Por qué?
3. En una tabla con $n=40$, ¿qué valor de $F_i$ buscas para la mediana? *(el primero $\ge20$)*
4. ¿Qué ángulo le corresponde en un diagrama de sectores a una categoría con $h_i=0.25$? *(90°)*

## 10. Python *(añadido)*
```python
import numpy as np
x = np.array([12,8,15,9,11,13,7,10,12,14])
print(x.mean(), np.median(x), x.var(), x.std())   # 11.1 11.5 6.09 2.47  (ddof=0 = criterio del curso)

c = np.array([15,25,35,45,55]); f = np.array([8,15,12,10,5]); n = f.sum()
m = (c*f).sum()/n; v = (f*c**2).sum()/n - m**2
print(m, v, v**.5)                                # 32.8 149.16 12.21
```
