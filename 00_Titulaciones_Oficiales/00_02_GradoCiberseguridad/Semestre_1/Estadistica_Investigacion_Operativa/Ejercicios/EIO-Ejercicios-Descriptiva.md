---
tags: [EIO, ejercicios, estadistica-descriptiva]
actividad: Ejercicios propuestos sesión 6 (11/11/2026): 1.1, 1.4, 1.7, 1.10, 1.11, 1.12
fuente: 03GCIB_Sesión_6-11_11_26_OpenBoard.pdf (últimas diapositivas)
---

# Ejercicios propuestos de estadística descriptiva (clase 6)

> Enunciados: [[03GCIB_Sesión_6-11_11_26_OpenBoard.pdf]] (fotografías de un libro en inglés; los traduzco). Teoría: [[EIO-Tema-3.2-EstadisticaDescriptiva]]. Clase: [[EIO-clase06]].
> Cómo usar la nota: intenta cada ejercicio en Samsung Notes, exporta el PDF y compáralo con esta resolución. Anota el error en una línea.

## Mapa: ejercicio → tema → apartado

| Ejercicio | Qué se pide | 📖 Apartado del tema |
|---|---|---|
| 1.1 | Media, mediana y moda | [[EIO-Tema-3.2-EstadisticaDescriptiva#5.1 Media aritmética]], [[EIO-Tema-3.2-EstadisticaDescriptiva#5.2 Moda]], [[EIO-Tema-3.2-EstadisticaDescriptiva#5.3 Mediana]] |
| 1.4 | Rango, varianza y desviación típica | [[EIO-Tema-3.2-EstadisticaDescriptiva#6. Parámetros de dispersión: "cuánto varían"]] |
| 1.7 | Ordenar, mediana, cuartiles, RIC | idem + [[EIO-Tema-3.2-EstadisticaDescriptiva#5.3 Mediana]] |
| 1.10 | Marca de clase, media y desviación con datos agrupados | [[EIO-Tema-3.2-EstadisticaDescriptiva#3.1 Datos continuos: se agrupan en intervalos (clases)]] |
| 1.11 | Tabla acumulada, clase mediana, mediana por interpolación | [[EIO-Tema-3.2-EstadisticaDescriptiva#3. Tablas de frecuencias]] y §5.3 |
| 1.12 | Histograma | [[EIO-Tema-3.2-EstadisticaDescriptiva#4. Gráficos]] |

> [!tip] Convenciones del curso: varianza dividiendo entre $n$; intervalos $[a,b)$; la mediana de datos agrupados se aproxima con la marca de la clase mediana (la interpolación del 1.11.3 es opcional).

---

## Ejercicio 1.1 — Notas de 10 estudiantes
*Enunciado:* notas $12,8,15,9,11,13,7,10,12,14$. Calcula la nota media, la mediana y la moda.

**Tema:** medidas de centralización (datos sin agrupar). **Paso previo:** ordenar.
Ordenados: $7,\ 8,\ 9,\ 10,\ 11,\ 12,\ 12,\ 13,\ 14,\ 15$ ($n=10$).

- **Media:** $\bar x=\dfrac{\sum x_i}{n}=\dfrac{12+8+15+9+11+13+7+10+12+14}{10}=\dfrac{111}{10}=\mathbf{11.1}$.
- **Mediana:** $n=10$ es par ⇒ media de las posiciones $5$ y $6$: $\dfrac{11+12}{2}=\mathbf{11.5}$.
- **Moda:** el 12 aparece 2 veces, el resto 1 ⇒ $\mathbf{12}$.

*Comprobación:* $\sum x_i=111$ (suma por parejas: $12+8=20$, $15+9=24$, $11+13=24$, $7+10=17$, $12+14=26$; $20+24+24+17+26=111$ ✔).

## Ejercicio 1.4 — Misma serie: rango y varianza
*Enunciado:* (1) rango; (2) varianza $V$ y desviación típica $\sigma$.

**Tema:** medidas de dispersión.
1. **Rango** $=\max-\min=15-7=\mathbf8$.
2. **Varianza** (se divide entre $n$): usamos $V=\overline{x^2}-\bar x^2$.
   - $\sum x_i^2=144+64+225+81+121+169+49+100+144+196=1293$.
   - $\overline{x^2}=\dfrac{1293}{10}=129.3$; $\bar x^2=11.1^2=123.21$.
   - $V=129.3-123.21=\mathbf{6.09}$.
3. **Desviación típica:** $\sigma=\sqrt{6.09}=\mathbf{2.47}$.

*Comprobación con la definición:* desviaciones $(x_i-11.1)$: $0.9,-3.1,3.9,-2.1,-0.1,1.9,-4.1,-1.1,0.9,2.9$; cuadrados $0.81+9.61+15.21+4.41+0.01+3.61+16.81+1.21+0.81+8.41=60.9$; $60.9/10=6.09$ ✔.
> [!warning] Con $n-1$ saldría $60.9/9=6.77$ ($s=2.60$); no es el criterio del curso.

## Ejercicio 1.7 — Tiempos de 15 corredores (minutos)
*Enunciado:* serie $25,32,28,45,31,29,36,38,41,30,33,37,26,34,39$. (1) Ordena; (2) mediana, primer cuartil $Q_1$ y tercer cuartil $Q_3$; (3) rango intercuartílico.

**Tema:** posición (mediana, cuartiles) y RIC.
1. **Ordenada** ($n=15$): $25,26,28,29,30,31,32,\ \mathbf{33},\ 34,36,37,38,39,41,45$.
2. **Mediana:** $n$ impar ⇒ posición $\frac{15+1}2=8$ ⇒ $M_e=\mathbf{33}$.
   **Cuartiles** *(método "mediana de cada mitad" sin el dato central, añadido: el curso no fija el método)*:
   - mitad inferior $25,26,28,29,30,31,32$ ⇒ $Q_1=\mathbf{29}$ (el 4.º dato);
   - mitad superior $34,36,37,38,39,41,45$ ⇒ $Q_3=\mathbf{38}$ (el 4.º dato).
3. **RIC** $=Q_3-Q_1=38-29=\mathbf9$.

> [!warning] Cuartiles y programas *(añadido)*
> `numpy.percentile` interpola y daría $Q_1=29.5$, $Q_3=37.5$ (RIC 8). Con el método de posiciones $\frac{n+1}4$ y $\frac{3(n+1)}4$ sale $29$ y $38$, igual que el método de las mitades. Si el profesor define otro método, ajusta.

*Interpretación:* el 50 % central de los corredores tardó entre 29 y 38 minutos; la mediana, 33, queda casi centrada (la media es 33.6).

## Ejercicio 1.10 — Edades de 50 socios (datos agrupados)
*Enunciado:* tabla de edades. (1) ¿Qué valor usas para representar cada clase? (2) Estima la edad media y la desviación típica.

| Clase | $[10,20)$ | $[20,30)$ | $[30,40)$ | $[40,50)$ | $[50,60)$ |
|---|---|---|---|---|---|
| $f_i$ | 8 | 15 | 12 | 10 | 5 |

**Tema:** datos agrupados ([[EIO-Tema-3.2-EstadisticaDescriptiva#3.1 Datos continuos: se agrupan en intervalos (clases)]]).
1. **Valor representativo:** la **marca de clase** (punto medio) $c_i=\frac{a+b}2$: $15,25,35,45,55$. Se supone que los datos de la clase están repartidos "alrededor del centro", por eso el resultado es una **estimación**.
2. **Tabla de cálculo:**

| $c_i$ | $f_i$ | $c_if_i$ | $c_i^2f_i$ |
|---|---|---|---|
| 15 | 8 | 120 | 1800 |
| 25 | 15 | 375 | 9375 |
| 35 | 12 | 420 | 14700 |
| 45 | 10 | 450 | 20250 |
| 55 | 5 | 275 | 15125 |
| | **50** | **1640** | **61250** |

   - Media: $\bar x=\frac{1640}{50}=\mathbf{32.8}$ años.
   - $\overline{x^2}=\frac{61250}{50}=1225$ ⇒ $V=1225-32.8^2=1225-1075.84=149.16$.
   - $\sigma=\sqrt{149.16}=\mathbf{12.21}$ años.

## Ejercicio 1.11 — Tabla acumulada y mediana (mismos datos)
*Enunciado:* (1) tabla de frecuencias acumuladas; (2) clase mediana; (3) mediana por interpolación lineal (opcional).

1. **Tabla:**

| Clase | $f_i$ | $F_i$ | $h_i$ | $H_i$ |
|---|---|---|---|---|
| $[10,20)$ | 8 | 8 | 0.16 | 0.16 |
| $[20,30)$ | 15 | 23 | 0.30 | 0.46 |
| $[30,40)$ | 12 | 35 | 0.24 | 0.70 |
| $[40,50)$ | 10 | 45 | 0.20 | 0.90 |
| $[50,60)$ | 5 | 50 | 0.10 | 1.00 |

2. **Clase mediana:** $\frac N2=25$. Primer $F_i\ge25$: $F=35$ ⇒ clase **$[30,40)$**. (Aún no se llega a 25 en $F=23$.)
3. **Mediana por interpolación** *(opcional; fórmula añadida, no se ve en el curso)*: dentro de la clase se reparten los 12 datos de forma uniforme; faltan $25-23=2$ datos para llegar a la mitad:
$$M_e=L+\frac{N/2-F_{i-1}}{f_i}\cdot a=30+\frac{25-23}{12}\cdot10=\mathbf{31.67}$$
con $L=30$ (límite inferior), $F_{i-1}=23$, $f_i=12$, $a=10$ (amplitud).
   *Aproximación del curso:* marca de clase $=35$. La interpolación da un valor más preciso porque 25 está cerca del comienzo de la clase.

## Ejercicio 1.12 — Histograma
*Enunciado:* dibuja el histograma de frecuencias de la serie del 1.10. Como todas las clases tienen el mismo ancho (10), la **altura** de cada rectángulo es la frecuencia.

**Pasos:** eje $x$ = edad con los límites $10,20,\dots,60$; eje $y$ = frecuencia; un rectángulo **pegado** a su vecino por clase, de base 10 y alturas $8,15,12,10,5$.

```graph
bounds: [5, 17, 65, -2]
elements:
  - type: point
    def: [10, 0]
    att:
      name: ""
      size: 1
  - type: point
    def: [10, 8]
    att:
      name: ""
      size: 1
  - type: point
    def: [20, 8]
    att:
      name: ""
      size: 1
  - type: point
    def: [20, 0]
    att:
      name: ""
      size: 1
  - type: polygon
    def: ["e0", "e1", "e2", "e3"]
  - type: point
    def: [20, 15]
    att:
      name: ""
      size: 1
  - type: point
    def: [30, 15]
    att:
      name: ""
      size: 1
  - type: point
    def: [30, 0]
    att:
      name: ""
      size: 1
  - type: polygon
    def: ["e3", "e5", "e6", "e7"]
  - type: point
    def: [30, 12]
    att:
      name: ""
      size: 1
  - type: point
    def: [40, 12]
    att:
      name: ""
      size: 1
  - type: point
    def: [40, 0]
    att:
      name: ""
      size: 1
  - type: polygon
    def: ["e7", "e9", "e10", "e11"]
  - type: point
    def: [40, 10]
    att:
      name: ""
      size: 1
  - type: point
    def: [50, 10]
    att:
      name: ""
      size: 1
  - type: point
    def: [50, 0]
    att:
      name: ""
      size: 1
  - type: polygon
    def: ["e11", "e13", "e14", "e15"]
  - type: point
    def: [50, 5]
    att:
      name: ""
      size: 1
  - type: point
    def: [60, 5]
    att:
      name: ""
      size: 1
  - type: point
    def: [60, 0]
    att:
      name: ""
      size: 1
  - type: polygon
    def: ["e15", "e17", "e18", "e19"]
```
Lectura esperada: cinco rectángulos contiguos entre las edades 10 y 60, con alturas 8, 15, 12, 10 y 5; el más alto es el de $[20,30)$ (clase modal) y la distribución es algo asimétrica a la derecha. *(Si el plugin da error, pega el mensaje y lo corrijo; la alternativa es dibujarlo a mano.)*

---

## Resumen de resultados

| Ej. | Resultado |
|---|---|
| 1.1 | $\bar x=11.1$; $M_e=11.5$; moda 12 |
| 1.4 | rango 8; $V=6.09$; $\sigma=2.47$ |
| 1.7 | $M_e=33$; $Q_1=29$; $Q_3=38$; RIC $=9$ |
| 1.10 | marcas 15…55; $\bar x=32.8$; $\sigma=12.21$ |
| 1.11 | clase mediana $[30,40)$; $M_e\approx31.67$ (o 35 por la marca) |
| 1.12 | histograma de alturas 8, 15, 12, 10, 5 |

## Errores frecuentes
- Calcular la mediana sin **ordenar** los datos.
- Con $n$ par, olvidar promediar las dos posiciones centrales.
- Usar el extremo del intervalo en vez de la **marca de clase**.
- Dividir entre $n-1$ en la varianza.
- Calcular los cuartiles con otro método sin avisar.
- En el histograma, separar las barras o usar alturas distintas de $f_i$ cuando los anchos son iguales.

## Verificación (Python)
```python
import numpy as np
x = np.array([12,8,15,9,11,13,7,10,12,14])
print(x.mean(), np.median(x), x.var(), x.std())          # 11.1 11.5 6.09 2.47
r = np.array([25,32,28,45,31,29,36,38,41,30,33,37,26,34,39])
print(np.median(r), r.mean())                            # 33.0 33.6
c = np.array([15,25,35,45,55]); f = np.array([8,15,12,10,5]); n = f.sum()
m = (c*f).sum()/n; v = (f*c**2).sum()/n - m**2
print(m, v, v**.5, 30 + (25-23)/12*10)                   # 32.8 149.16 12.21 31.67
```

## Para practicar
1. Con las notas del 1.1, añade un dato extra 30. ¿Cuánto cambian la media y la mediana? ¿Por qué?
2. Tabla de edades: calcula $Q_1$ y $Q_3$ aproximando con marcas de clase (¿en qué clases caen $N/4=12.5$ y $3N/4=37.5$?).
3. Calcula el ángulo de cada clase en un diagrama de sectores. *(57.6°, 108°, 86.4°, 72°, 36°)*
