---
tags: [EIO, ejercicios, test]
actividad: EIO TEST_2-1ªC (Probabilidades y Estadística, 20 % de la cartera)
---

# Test 2 — resolución enlazada

> [!success] Resultado: entregado el 13/12/2026 con **10/10**. Las respuestas de esta nota (incluida la P4 a) y la P5-P10) quedan confirmadas.

> Teoría: [[EIO-Tema-3.2-EstadisticaDescriptiva]], [[EIO-Tema-2.3-Distribuciones]], [[EIO-Tema-2.1-Probabilidad]]. Los enunciados completos de las preguntas 1-3 y 8 no están en el proyecto: pega aquí el texto para completarlos *(pendiente)*.

## Respuestas

| P | Respuesta | Tema | Idea clave |
|---|---|---|---|
| 1 | c) 250 | [[EIO-Tema-3.2-EstadisticaDescriptiva]] §3 | media o suma de datos |
| 2 | b) 3 | descriptiva §3 | mediana o moda |
| 3 | d) 1,73 | descriptiva §3 | $\sigma=\sqrt V$, varianza dividiendo entre $n$ |
| 4 | a) | [[EIO-Tema-3.2-EstadisticaDescriptiva]] §3 | calibrada = media cerca de 250 **y** $\sigma$ pequeña |
| 5 | d) Bin(2000; 0,02) | [[EIO-Tema-2.3-Distribuciones]] §1 | $n$ = ensayos, $p$ = prob. de éxito |
| 6 | c) 40 > 5 | Distribuciones §5 | $n\min\{p,q\}=2000\cdot0.02=40\ge5$ |
| 7 | c) μ=40, σ=6,26 | Distribuciones §5 | $\mu=np$, $\sigma=\sqrt{npq}=\sqrt{39.2}$ |
| 8 | 0,8106 | Distribuciones §3 | $z=0.88\Rightarrow\Phi(0.88)$ |
| 9 | 0,4854 | Distribuciones §5 (Yates) | $\Phi(0.08)-\Phi(-1.68)$ |
| 10 | a) 5 % | Distribuciones §1 | $\binom53 0.2^3 0.8^2$ |

## Resoluciones con detalle

### P4 — máquina empaquetadora de café
Enunciado: «¿Le parece que la máquina está bien calibrada?» a) sí: media muy próxima a 250 g y σ pequeña; b) no: media lejos; c) no: σ grande; d) no se puede determinar.
Con media 250 y $\sigma=1{,}73$ (P1 y P3; *supuesto: confirmar con los datos*): exactitud ✔ y precisión ✔ ($CV\approx0{,}7\,\%$, *(añadido)*) ⇒ **a)**.
Duda de los compañeros: «no se puede saber» porque no hay umbral. Se descarta porque b) y c) muestran que se evalúan las dos condiciones y a) es la única que las cumple.

### P5-P7 — definir primero
Éxito = tornillo defectuoso; $X$ = nº de defectuosos en 2000 ⇒ $X\sim Bin(2000,0.02)$ (P5). Condición: $n\cdot\min\{p,q\}=40>5$ (P6). $\mu=np=40$, $\sigma=\sqrt{2000\cdot0.02\cdot0.98}=6.26$ (P7).

### P9 — con corrección de Yates
$P(30\le X\le40)\approx P(29.5\le Y\le40.5)$ con $Y\sim N(40,6.26)$.
$z_1=\frac{29.5-40}{6.26}=-1.68$, $z_2=\frac{40.5-40}{6.26}=0.08$ (2 decimales, como pide el test; confirmado por la nota 10/10).
$$\Phi(0.08)-\Phi(-1.68)=0.5319-(1-0.9535)=0.5319-0.0465=0.4854$$

### P8
Tras tipificar y redondear $z=0.88$: $\Phi(0.88)=0.8106$ en `tabla-normal.pdf` (fila 0.8, columna 0.08).

### P10 — binomial exacta
$X\sim Bin(5,0.2)$ (moneda trucada, según el enunciado): $P(X=3)=\binom53(0.2)^3(0.8)^2=10\cdot0.008\cdot0.64=0.0512\approx5\,\%$.

## Verificación con Python (ejecutada)
```python
from scipy.stats import norm, binom
norm.cdf(.88)                      # 0.8106
norm.cdf(.08)-norm.cdf(-1.68)      # 0.4854
binom.pmf(3,5,.2)                  # 0.0512
(2000*.02*.98)**.5                 # 6.26
```
Nota: el valor exacto binomial de $P(30\le X\le40)$ es 0.5002; la aproximación normal da 0.4854 (el test pide la aproximación).

## Errores frecuentes
- Olvidar Yates o aplicarlo al revés (con $\le$ se suma 0.5, con $<$ se resta).
- Redondear $z$ a 1 decimal, o usar $\sigma^2$ en lugar de $\sigma$.
- Usar $n-1$ en la varianza: en este curso se divide entre $n$.

## Ejercicios para practicar (pistas graduales)
1. $X\sim Bin(1000,0.05)$: ¿es válida la aproximación normal? Calcula $P(X\ge60)$. *Pista: $n\min=50$; $P(X\ge60)\approx P(Y>59.5)$.*
2. Misma $X$: $P(40<X<55)$. *Pista: $P(40.5<Y<54.5)$.*
3. $X\sim Bin(2000,0.02)$: calcula $P(X=50)$ con la normal y compárala con la exacta (0.0175).
4. Con 400 lanzamientos de moneda: $P(S_{400}\le209)$ con y sin corrección de continuidad; compara con 0.8289 (exacta).
5. Árbol: motos del §5 de [[EIO-Tema-2.1-Probabilidad]] con $P(F_1)=0.95$ y $P(F_2)=0.90$.
