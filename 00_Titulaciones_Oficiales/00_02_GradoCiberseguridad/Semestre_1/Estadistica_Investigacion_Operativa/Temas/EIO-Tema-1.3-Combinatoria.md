---
bloque: "Bloque 1 · Conjuntos y combinatoria"
orden: "1.3"
tags: [EIO, tema, combinatoria]
fuentes: [S3 28/10, Resumen_Estadística tema 2, hoja de ejercicios 02/11]
---

# Combinatoria

> Fuentes: [[03GCIB_Sesión_3-28_10_26_OpenBoard.pdf]] (combinaciones con repetición, estrellas y barras), `Resumen_Estadística.pdf` (tema 2, "tres preguntas"), [[03GCIB-eje_practicar-conjuntoscombinatoria.pdf]]. Clase: [[EIO-clase03]]. Conexiones: [[EIO-Tema-1.1-TeoriaConjuntos]] (partes), [[EIO-Tema-2.1-Probabilidad]] (Laplace), Álgebra y Criptografía (espacio de claves). Lo marcado *(añadido)* no está en el material.

## 1. Intuición
Combinatoria = **contar sin enumerar**. Hay un único principio de fondo; todas las fórmulas son atajos de él.

## 2. Principio del producto
> [!theorem] Regla del producto
> Si una elección se hace en $k$ pasos y el paso $i$ tiene $n_i$ opciones (sin importar lo elegido antes), hay $n_1\cdot n_2\cdots n_k$ resultados.

> [!example] PIN de 4 dígitos: $10\cdot10\cdot10\cdot10=10^4$. Número de 4 cifras: la primera tiene 9 opciones (no 0) ⇒ $9\cdot10^3$.

## 3. Las 3 preguntas
1. **¿Importa el orden?** Intercambia dos elementos: si cambia el resultado, importa.
2. **Si importa:** ¿ordenas **todos** los elementos (permutación) o rellenas $k$ puestos entre $n$ (variación)?
3. **¿Hay repetición?** En una permutación, las copias ya están en la colección. En variaciones y combinaciones, ¿puedes volver a elegir la misma opción?

| ¿Todos? | ¿Orden? | ¿Repetición? | Nombre | Fórmula |
|---|---|---|---|---|
| Sí | Sí | No | Permutaciones $P_n$ | $n!$ |
| Sí | Sí | (copias en la colección) | Perm. con repetición | $\dfrac{n!}{n_1!\cdots n_r!}$ |
| No | Sí | No | Variaciones $V_{n,k}$ | $\dfrac{n!}{(n-k)!}$ |
| No | Sí | Sí | Var. con repetición $VR_{n,k}$ | $n^k$ |
| No | No | No | Combinaciones $C_{n,k}$ | $\binom nk$ |
| No | No | Sí | Comb. con repetición $CR_{n,k}$ | $\binom{n+k-1}k$ |

## 4. Permutaciones

### Permutaciones simples
Ordenar $n$ objetos distintos: $n$ opciones para el primer lugar, $n-1$ para el segundo… ⇒ $P_n=n!$. (7 libros: $7!=5040$.)

### Permutaciones con repetición
**Idea:** si hubiera $n$ objetos distintos habría $n!$ ordenaciones; pero intercambiar copias iguales no cambia la palabra. Cada ordenación "real" se ha contado $n_1!\,n_2!\cdots$ veces, así que se divide:
$$\frac{n!}{n_1!\,n_2!\cdots n_r!}$$
> [!example] MATEMATICAS: $n=11$; M×2, A×3, T×2 (E, I, C, S una vez) ⇒ $\dfrac{11!}{2!\,3!\,2!}=1663200$. Procedimiento: 1) contar letras; 2) listar repeticiones; 3) dividir.

> [!tip] Posición fija: si una letra (o varias) va en un sitio concreto, se fija y se permutan **las que quedan** (con sus repeticiones restantes).

## 5. Variaciones
**Sin repetición.** Rellenar $k$ puestos distintos con $n$ candidatos, sin repetir: $n(n-1)\cdots(n-k+1)=\dfrac{n!}{(n-k)!}$. Presidente/vicepresidente/secretario entre 10: $10\cdot9\cdot8=720$.
**Con repetición.** Cada puesto tiene $n$ opciones: $n^k$ (contraseñas, PIN, banderas con colores repetibles).

> [!warning] El truco es el **orden** + que los puestos **sean distintos**. Si cargos distintos → variación; si sólo importa "quién entra" → combinación.

## 6. Combinaciones
**Idea:** parte de las variaciones y quita el orden. Cada grupo de $k$ elementos se ha contado $k!$ veces (sus ordenaciones):
$$C_{n,k}=\frac{V_{n,k}}{k!}=\binom nk=\frac{n!}{k!(n-k)!}$$
- **Simetría:** $\binom nk=\binom n{n-k}$ (elegir los $k$ que entran = elegir los $n-k$ que se quedan fuera). Útil: "6 de 8" = "2 de 8".
- **Suma:** $\sum_{k=0}^n\binom nk=2^n=|\mathcal P(A)|$ para $|A|=n$ (ver [[EIO-Tema-1.1-TeoriaConjuntos#2.7 Partes de un conjunto (S2: pp. 18-21)]]).

## 7. Combinaciones con repetición (estrellas y barras)
> [!definition] (S3) Repartición de $k$ objetos, posiblemente indistinguibles, entre $n$ tipos.
> $$CR_{n,k}=\binom{n+k-1}k=\binom{n+k-1}{n-1}$$

**Idea (estrellas y barras):** los $k$ objetos son estrellas ★ y se separan los $n$ tipos con $n-1$ barras |. Cada reparto es una fila de $n+k-1$ símbolos donde se eligen las $k$ posiciones de las estrellas (o las $n-1$ de las barras).

> [!example] (S3) $CR_{3,2}$: palabras de 2 letras de $\{a,b,c\}$ sin importar el orden.
> ★★‖ → (2,0,0)=aa; ★|★| → (1,1,0)=ab; …; total $\binom42=6$.
> $CR_{4,3}=\binom63=20$: grupos de 3 letras de $\{a,b,c,d\}$ con repetición.

**Equivalencia útil:** soluciones enteras $\ge0$ de $x_1+\dots+x_n=k$ ⇒ $CR_{n,k}$. Si se exige $x_i\ge1$, se sustituye $y_i=x_i-1$ y la suma pasa a $k-n$ ⇒ $CR_{n,k-n}$.

## 8. Cómo plantear un problema (método)
1. Escribe qué eliges y en qué orden.
2. Decide: ¿orden? ¿todos o $k$? ¿repetición? (tabla §3).
3. Si hay restricción (primera cifra ≠ 0, posición fija), aplica el **principio del producto** colocando primero lo restringido.
4. Calcula y comprueba con un caso pequeño (enumerando a mano).

## 9. Combinatoria y probabilidad
Con sucesos equiprobables, [[EIO-Tema-2.1-Probabilidad|Laplace]]: $P=\dfrac{\text{casos favorables}}{\text{casos posibles}}$, y ambos se cuentan con este tema. Ej.: anagramas de SALVAVIDA que empiezan por SI: $\dfrac{7!/(3!2!)}{9!/(3!2!)}=\dfrac1{72}$.

## 10. Conexión con Criptografía *(añadido)*
El **espacio de claves** es un recuento: PIN de 4 dígitos $10^4$; contraseña de 8 caracteres de 62 símbolos $62^8$. Sin repetición: $V_{10,4}=5040$ (mucho menos).

## 11. Comprueba que lo has entendido
1. ¿$C_{n,k}$ o $V_{n,k}$ para elegir un comité de 3 de 10? ¿Y para presidente/secretario/tesorero?
2. ¿Por qué se divide entre $k!$ al pasar de variaciones a combinaciones?
3. Reparte 5 detecciones entre 3 tipos de malware: ¿qué fórmula y cuánto vale? ($CR_{3,5}=\binom75=21$)

> [!tip] Python *(añadido)*
> ```python
> from math import comb, perm, factorial as f
> perm(10,3), comb(10,3), comb(10+3-1,3)   # 720 120 220
> ```
