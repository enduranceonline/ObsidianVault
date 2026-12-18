---
tags: [EIO, ejercicios, test]
actividad: EIO TEST_1 (Conjuntos y Probabilidades, 20 % de la cartera)
fuente: PDF de compañeros "Estadística_ejercicio1.pdf" (respuestas no oficiales; recalculadas aquí)
---

# Test 1 — resolución completa enlazada

> Teoría: [[EIO-Tema-1.1-TeoriaConjuntos]], [[EIO-Tema-1.3-Combinatoria]], [[EIO-Tema-2.1-Probabilidad]]. Clases: [[EIO-clase02]], [[EIO-clase03]], [[EIO-clase04]], [[EIO-clase05]], [[EIO-clase06]].
> Método: define sucesos → escribe la fórmula → sustituye → comprueba. Hazlo tú primero y compara.

## Resumen

| P | Respuesta | Tema |
|---|---|---|
| 1 | c) 16 | [[EIO-Tema-1.1-TeoriaConjuntos]] |
| 2 | d) $\mathcal P(\Omega)$ | [[EIO-Tema-2.1-Probabilidad]] §2 |
| 3 | d) | Probabilidad §2 |
| 4 | 30240 | [[EIO-Tema-1.3-Combinatoria]] |
| 5 | 0,014 | Combinatoria + Laplace |
| 6 | 5040 | Combinatoria |
| 7 | 10 | Laplace |
| 8 | c) 0,5 | Probabilidad §2 |
| 9.1 | d) 0,99 | Probabilidad §4 |
| 9.2 | c) 0,839 | Probabilidad §4 (Bayes) |
| 10.1 | 28 | Probabilidad §2 |
| 10.2 | 42 (ver aviso) | Probabilidad §2 |
| 10.3 | 0,30 | Probabilidad §3 |
| 10.4 | 0,54 (ver aviso) | Probabilidad §2 |

---

## P1 — Partes de $\Omega=\{1,2,3,4\}$
**Idea:** un subconjunto decide, elemento a elemento, "está o no está".
**Fórmula:** $|\mathcal P(\Omega)|=2^{|\Omega|}$.
**Cálculo:** $|\Omega|=4\Rightarrow 2^4=16$.
**Comprobación:** $1+4+6+4+1=\binom40+\binom41+\binom42+\binom43+\binom44=16$.
**Respuesta: c).**

## P2 — Álgebra de Boole más grande que contiene a $A$
**Definición** ([[EIO-Tema-2.1-Probabilidad]] §2): $\mathcal B\subseteq\mathcal P(\Omega)$, con $\Omega\in\mathcal B$, cerrada por complemento y unión finita.
**Razonamiento:**
1. Toda álgebra sobre $\Omega$ es un subconjunto de $\mathcal P(\Omega)$.
2. $\mathcal P(\Omega)$ es álgebra y contiene a $A$.
3. Por tanto es la más grande posible.

**Descarte:**
- a) $\{\emptyset,A,\Omega\}$ no contiene a $\bar A=\{1,3,5\}$ ⇒ no es álgebra.
- b) $\{\Omega,\emptyset\}$ no contiene a $A$.
- c) $\{\emptyset,A,\bar A,\Omega\}$ es álgebra válida pero es la **más pequeña** que contiene a $A$.

**Respuesta: d).**

## P3 — Propiedades de $\mathcal B$
**Definición:** (1) $\Omega\in\mathcal B$; (2) $A\in\mathcal B\Rightarrow\bar A\in\mathcal B$; (3) $A,B\in\mathcal B\Rightarrow A\cap B\in\mathcal B$ (y $A\cup B$).
**De Morgan:** $A\cup B=\overline{\bar A\cap\bar B}$, así la unión sale de las otras dos.
**Descarte:** b) y c) dicen $\Omega\notin\mathcal B$ (falso). a) dice "sólo" unión e intersección: falta el complemento.
**Respuesta: d).**

## P4 — Anagramas de SALVAVIDA
**Letras:** S, A, L, V, A, V, I, D, A ⇒ 9 letras; A×3, V×2, S, L, I, D una vez.
**Fórmula** (permutaciones con repetición, [[EIO-Tema-1.3-Combinatoria]]): $\dfrac{n!}{a!\,b!\cdots}$.
**Cálculo:**
$$\frac{9!}{3!\,2!}=\frac{362880}{6\cdot2}=30240$$
**Por qué dividir:** intercambiar las A entre sí ($3!$) o las V ($2!$) da la misma palabra.
**Respuesta: 30240.**

## P5 — Probabilidad de que empiece por "SI"
**Suceso:** $E$ = "el anagrama empieza por SI". Todos los anagramas son equiprobables ⇒ **Laplace**: $P(E)=\dfrac{\text{favorables}}{\text{posibles}}$.
**Posibles:** 30240 (P4).
**Favorables:** S e I fijas; se ordenan A, A, A, V, V, L, D:
$$\frac{7!}{3!\,2!}=\frac{5040}{12}=420$$
**Cálculo:** $P=\dfrac{420}{30240}=\dfrac1{72}=0{,}01389\approx\mathbf{0{,}014}$ (3 decimales, coma).

## P6 — Presidente, vicepresidente, secretario y vocal entre 10
**Preguntas:** ¿se usan todos? no (4 de 10). ¿importa el orden? sí (cargos distintos). ¿se repite? no (una persona, un cargo) ⇒ **variaciones**.
$$V_{10,4}=\frac{10!}{6!}=10\cdot9\cdot8\cdot7=5040$$
**Respuesta: 5040.**

## P7 — Pedro presidente
**Suceso:** $E$ = "Pedro es presidente". Laplace.
**Posibles:** 5040 (P6). **Favorables:** presidente fijo; los otros tres cargos salen de las 9 personas restantes: $9\cdot8\cdot7=504$.
$$P(E)=\frac{504}{5040}=0{,}1=\mathbf{10\,\%}$$
**Comprobación intuitiva:** las 10 personas tienen la misma probabilidad ⇒ $1/10$.

## P8 — Independientes, $P(A)=0.4$, $P(A\cup B)=0.7$
**Fórmulas:** $P(A\cup B)=P(A)+P(B)-P(A\cap B)$ y, por independencia, $P(A\cap B)=P(A)P(B)$.
**Sea** $p=P(B)$:
$$0.7=0.4+p-0.4p\;\Rightarrow\;0.3=0.6p\;\Rightarrow\;p=0.5$$
**Comprobación:** $0.4+0.5-0.2=0.7$ ✔.
**Respuesta: c).**

## P9 — Test de virus
**Sucesos:** $V$ = "el email tiene virus", $+$ = "el test da positivo", $-$ = "negativo".
**Datos:** $P(V)=0.05$, $P(\bar V)=0.95$. Falso positivo: $P(+|\bar V)=0.01$. Falso negativo: $P(-|V)=0.01$.

### 9.1 — $P(+|V)$
Dado $V$, el test sólo puede dar $+$ o $-$ ⇒ $P(+|V)=1-P(-|V)=1-0.01=\mathbf{0.99}$. (El 5 % no hace falta.) **d).**

### 9.2 — $P(V|+)$ (Bayes, [[EIO-Tema-2.1-Probabilidad]] §4)
1. Probabilidad total: $P(+)=P(+|V)P(V)+P(+|\bar V)P(\bar V)=0.99\cdot0.05+0.01\cdot0.95=0.0495+0.0095=0.059$.
2. Bayes: $P(V|+)=\dfrac{P(+|V)P(V)}{P(+)}=\dfrac{0.0495}{0.059}=\mathbf{0.839}$. **c).**

**Lectura:** aunque el test acierta el 99 %, ~16 % de los positivos son falsas alarmas porque el virus es poco frecuente. Mismo patrón que el test médico de [[EIO-clase06]].

```mermaid
graph LR
  O((email)) -->|0.05| V[Virus]
  O -->|0.95| N[Sin virus]
  V -->|0.99| P1[+]
  V -->|0.01| M1[-]
  N -->|0.01| P2[+]
  N -->|0.99| M2[-]
```

## P10 — Malware y países PR, PV
**Sucesos:** $R$ = "email con malware procedente de PR", $V$ = "… de PV". El malware llega de **al menos uno** de los dos países ⇒ "hay malware" $=R\cup V$.
**Datos (lectura del PDF):** $P(R)=0.60$, $P(V)=0.30$, $P(R\cap V)=0.18$.
**Independencia:** $P(R)P(V)=0.6\cdot0.3=0.18=P(R\cap V)$ ⇒ $R$ y $V$ independientes.

### 10.1 — Sin malware
$P(R\cup V)=0.60+0.30-0.18=0.72$ ⇒ $P(\overline{R\cup V})=1-0.72=0.28$ ⇒ **28**.

### 10.2 — Sólo de PR
"Sólo PR" $=R\cap\bar V$. $P(R\cap\bar V)=P(R)-P(R\cap V)=0.60-0.18=0.42$ ⇒ **42**.

### 10.3 — $P(V|R)$
$$P(V|R)=\frac{P(R\cap V)}{P(R)}=\frac{0.18}{0.60}=\mathbf{0.30}$$
Coincide con $P(V)$: confirma la independencia.

### 10.4 — Sólo uno de los dos
Diferencia simétrica: sólo PR $=0.42$, sólo PV $=0.30-0.18=0.12$ ⇒ $0.42+0.12=\mathbf{0.54}$ (o $0.72-0.18$).

> [!warning] Aviso sobre 10.2 y 10.4 *(añadido)*
> El PDF calcula sobre **todos** los emails. Pero los enunciados preguntan por "emails **con malware**". Si se condiciona a malware: $10.2=\dfrac{0.42}{0.72}=58{,}3\,\%$ y $10.4=\dfrac{0.54}{0.72}=0{,}75$. La instrucción de 10.4 se contradice ("un decimal" y "dos decimales"). No puedo confirmar cuál es la oficial: compárala con la corrección del aula. En 10.1 y 10.3 ambas lecturas coinciden.

---

## Errores frecuentes
- P2: confundir "más grande" ($\mathcal P(\Omega)$) con "más pequeña" ($\{\emptyset,A,\bar A,\Omega\}$).
- P4: dividir sólo por una de las repeticiones, o contar mal las letras.
- P5: olvidar que, tras fijar "SI", se reduce el conjunto de letras (A×3, V×2, L, D).
- P6: usar combinaciones cuando los cargos son distintos.
- P8: despejar sin sustituir antes $P(A\cap B)=P(A)P(B)$.
- P9: dar $P(+|V)$ cuando se pide $P(V|+)$ (o al revés).
- P10: olvidar la intersección al sumar $P(R)+P(V)$.

## Verificación en Python
```python
from math import factorial as f
f(9)//(f(3)*f(2))                  # 30240
420/30240                          # 0.0139
.05*.99/(.05*.99+.95*.01)          # 0.839
(.7-.4)/.6                         # 0.5
.6+.3-.18, .6-.18, .18/.6          # 0.72, 0.42, 0.3
```

## Para practicar
1. Anagramas de ESTADISTICA: ¿cuántos hay? ¿Probabilidad de que empiece por T? *(pista: repiten S, T, A, I)*
2. $\Omega=\{1,\dots,5\}$, $A=\{1,2\}$, $B=\{2,3\}$: escribe la menor álgebra que contiene a $A$ y $B$ y cuenta sus elementos. *(pista: átomos)*
3. $P(A)=0.5$, $P(B)=0.2$ incompatibles: ¿independientes? Calcula $P(A\cup B)$.
4. Repite 9.2 con prevalencia 1 % y 0,1 %; comenta el resultado.
