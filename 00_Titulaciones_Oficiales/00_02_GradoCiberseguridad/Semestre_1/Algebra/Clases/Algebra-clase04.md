---
asignatura: Álgebra
tipo: clase
sesion: 4
fecha:
profesor: Dr. Guillem Cobos
material: "[[Sesion 4.pdf]]"
email: gcobos@professor.universidadviu.com
---

# Clase 04 — Introducción a la teoría de números

## Qué se vio
- **Plan del bloque** (probablemente 4 sesiones): repaso de divisibilidad y enteros, MCD y MCM, introducción a la aritmética modular (con aplicaciones a criptografía) → [[Algebra-Tema-3.1-Aritmetica-entera]]
  - El profesor plantea **tres métodos criptográficos**, cada uno una mejora del anterior, y **hackeamos** los dos primeros:
    1. **Turing 1.0**: basado en divisibilidad de enteros. Demasiado hackeable (se hackea hoy).
    2. **Turing 2.0**: aritmética modular. También se hackea.
    3. **RSA**: aritmética modular y primos. Es el que se usa hoy (contraseñas, transacciones bancarias…).
  - Agenda de la sesión: 1. Divisibilidad · 2. Números primos · 3. MCD y MCM · 4. Código de Turing 1.0.
- **Divisibilidad** (repaso): $b \mid a$ si $\exists c \in \mathbb{Z}$ con $a = bc$ ($b \neq 0$). Ejemplos: $3 \mid 6$, $6 \mid (-24)$, $(-2) \mid 14$, $(-5) \mid (-45)$ y $7 \nmid 15$.
- **Regla de divisibilidad por 9** ("fun fact"): los múltiplos de 9 tienen suma de dígitos múltiplo de 9. Y **el recíproco también es cierto**.
  - Patrón: $9 \mid N \iff 9 \mid (\text{suma de dígitos de } N)$.
  - Clave: para cualquier $N$, $N = [\text{múltiplo de } 9] + [\text{suma de sus dígitos}]$.
  - Si $9 \mid N$: suma de dígitos $= N - [\text{múltiplo de 9}]$ es múltiplo de 9. Si $9 \mid$ suma de dígitos: $N = [\text{múltiplo de 9}] + [\text{suma}]$ es múltiplo de 9.
  - **Por qué:** se escribe $N$ con su expansión en base 10 y cada potencia $10^j$ se descompone como $[\text{múltiplo de 9}] + 1$ (por ejemplo, $10^3 = 999 + 1$). Se reagrupa. Ejemplo $N = 22815$. Desarrollo en [[Algebra-Tema-3.1-Aritmetica-entera]].
  - **Ejercicio:** ¿cuál es el múltiplo de 9 más pequeño de la forma $14x9y2$ con $x, y$ dígitos? Respuesta: $x = 0$, $y = 2$, es decir $140922$ (menor que, por ejemplo, $141912$). → [[Algebra-Ejercicios-Aritmetica-Entera]]
  - Pendiente (apuntes del profesor): explicar la regla con más ejemplos. En la diapositiva aparece también un criterio análogo para el 11, con la suma alternada de los dígitos.
- **Números primos** → [[Algebra-Tema-3.1-Aritmetica-entera]]
  - **Definición:** $p \in \mathbb{N}$ es primo si $p > 1$ y sus únicos divisores naturales son $1$ y $p$. Si no, es compuesto. $\mathbb{P} = \{2, 3, 5, 7, 11, \ldots\}$. ¿Primos pares? Solo el $2$.
  - **Teorema fundamental de la aritmética (TFA):** todo $n \in \mathbb{N}$, $n > 1$, se descompone de forma **única** como producto de potencias de primos, $n = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$.
  - **Observación sobre la unicidad:** da igual qué descomposición uses por el camino (árbol de factores); siempre se llega a la **misma** factorización. Ejemplo $24 = 8 \cdot 3 = 2 \cdot 12$ y en ambos casos $24 = 2^3 \cdot 3$.
  - La demostración es **por inducción** (el profesor no incide en ella): caso base $n = 2 = 2^1$; paso inductivo, si $n$ es primo ya está, y si es compuesto, $n = ab$ con $a, b < n$ y se aplica la hipótesis a $a$ y $b$.
  - Repaso de la descomposición factorial (tabla de divisiones): $126 = 2 \cdot 3^2 \cdot 7$.
  - **¿Se acaban los primos?** No: **hay infinitos primos** (argumento de **Euclides**, ~300 a. C.), por **contradicción**. Se supone una lista finita $p_1, \ldots, p_n$ y se construye $N = p_1 \cdots p_n + 1$, que lleva a contradicción.
- **MCD y MCM** (repaso) → [[Algebra-Tema-3.1-Aritmetica-entera]]
  - $\mathrm{mcd}(a,b) = \max\{n \mid n \mid a \wedge n \mid b\}$ y $\mathrm{mcm}(a,b) = \min\{m \mid a \mid m \wedge b \mid m\}$.
  - Ejemplo $a = 18$, $b = 12$: $18 \cdot 12 = 216$ y $\mathrm{mcd} \cdot \mathrm{mcm} = 6 \cdot 36 = 216$. ¿Casualidad? **No**.
  - **Cálculo alternativo por factores primos** (diapositiva): $\mathrm{mcd}(a,b)$ = factores primos **comunes** de $a$ y $b$ con el **exponente mínimo**; $\mathrm{mcm}(a,b)$ = **todos** los factores primos de $a$ y $b$ con el **exponente máximo**.
  - Ejemplo $a = 126 = 2 \cdot 3^2 \cdot 7$, $b = 270 = 2 \cdot 3^3 \cdot 5$: $\mathrm{mcd} = 2 \cdot 3^2 = 18$, $\mathrm{mcm} = 2 \cdot 3^3 \cdot 5 \cdot 7 = 1890$ y $\mathrm{mcd} \cdot \mathrm{mcm} = (2 \cdot 3^2)(2 \cdot 3^3 \cdot 5 \cdot 7) = a \cdot b$.
  - **Por qué mcd:** debe dividir a **ambos**, así que solo puede llevar primos presentes en los dos (el $7$ no puede estar porque no divide a $270$), y con el exponente **menor**, para dividir a los dos.
  - **Por qué mcm:** debe ser múltiplo de ambos, así que lleva **todos** los primos de $a$ y de $b$ con el exponente **mayor**. Garantiza que están todos los factores de $a$ **unión** $b$ **una sola vez**.
  - De ahí $\mathrm{mcd}(a,b) \cdot \mathrm{mcm}(a,b) = a \cdot b$: por cada primo, $\min + \max = \alpha + \beta$.
  - **Problema:** $m = 2^9 5^{24} 11^7 17^{12}$ y $n = 2^3 7^{22} 11^{211} 13 \cdot 17^9 19^2$. Calcular mcd y mcm, comprobar $\mathrm{mcd} \cdot \mathrm{mcm} = mn$ y dar un método general que lo pruebe para todo $m, n$ enteros positivos. → [[Algebra-Ejercicios-Aritmetica-Entera]]
  - **Aplicaciones:**
    1. ¿Tamaño máximo de baldosas cuadradas para cubrir un suelo de $174 \times 96$? $\mathrm{mcd}(174, 96) = 6$ (con $174 = 2 \cdot 3 \cdot 29$ y $96 = 2^5 \cdot 3$).
    2. Tres procesos de seguridad (escaneo de puertos cada 12 min, malware cada 18 min, integridad cada 30 min) que arrancan a las 09:00. $\mathrm{mcm}(12, 18, 30) = 2^2 \cdot 3^2 \cdot 5 = 180$ min, es decir, vuelven a coincidir a las **12:00**.
  - El profesor volverá sobre esto con el **algoritmo de Euclides**, que simplifica el cálculo del mcd.
- **Código de Turing 1.0** → [[Algebra-Tema-3.1-Aritmetica-entera]] (sección "Turing 1.0")
  - La criptografía se encarga de transmitir mensajes de modo que solo aquellos a quienes va destinado puedan leerlos.
  - **Codificación del mensaje:** se sustituye cada letra por dos dígitos ($A = 01$, $B = 02$, …, $Z = 26$) y se concatenan en un número enorme. Ejemplo: *victory* $\to$ $22\,09\,03\,20\,15\,18\,25$.
  - **El mensaje (como número) debe ser primo:** se consigue añadiendo algunos dígitos al final (aquí se añade $13$ y sale $2209032015182513$, que es primo).
  - **Clave secreta:** un número primo $k$ (en el ejemplo, $k = 22801763489$).
  - **Encriptación:** $\hat m = m \cdot k$.
  - **Desencriptación:** conociendo $\hat m$ y $k$, $m = \hat m / k$.
  - **Seguridad:** los alemanes (nazis) solo ven $\hat m$. Recuperar $m$ sin $k$ supondría **factorizar** $\hat m$, y **no se conoce ningún algoritmo eficiente de factorización**. Si $m$ y $k$ son suficientemente grandes, no hay suerte.
- **Hackeando Turing 1.0** → [[Algebra-Tema-3.1-Aritmetica-entera]]
  - Si el emisor envía un **segundo** mensaje con la **misma clave**: $\hat m_1 = m_1 k$ y $\hat m_2 = m_2 k$.
  - **No hace falta factorizar** (son números enormes, no es viable). Se busca el **factor primo común**: $k = \mathrm{mcd}(\hat m_1, \hat m_2)$. Ejemplo pequeño: $\mathrm{mcd}(14, 35) = 7$.
  - Calcular un mcd es **mucho menos costoso** que descomponer en factores números gigantes (la sesión siguiente lo hace con el algoritmo de Euclides).
  - **Pregunta tipo test** (Bletchley Park, años 1940): dados $\hat m_1 = 3963161962131493509968417$ y $\hat m_2 = 312365415876536976723786787$, ¿qué clave se ha usado? Respuesta correcta: $k = 770907130157$. Se resuelve en Python.
  - **Segunda parte:** ¿qué dicen los mensajes? $m_1$ = **ENIGMA** y $m_2$ = **DESTROY**.

## Avisos
- En la **Sesión 5** se siguen estos conceptos (divisibilidad, MCD, algoritmo de Euclides, combinaciones lineales). El PDF ya está en el proyecto ([[Sesión 5 Divisibilidad y MCD.pdf]]).
- Hay una pregunta tipo test de este contenido (Turing 1.0 y la clave $k$).

## Por ampliar (en Temas y Ejercicios)
- Regla del 9: más ejemplos y el criterio análogo del 11 → [[Algebra-Tema-3.1-Aritmetica-entera]].
- Demostraciones del TFA (existencia y unicidad) y de la infinitud de los primos, con ejemplo numérico.
- Algoritmo de Euclides, algoritmo de división y combinaciones lineales (Sesión 5).
- Turing 2.0 (aritmética modular) y RSA → [[Algebra-Tema-3.2-Aritmetica-modular]] (pendiente).
- Conexión con **Criptografía**: Turing 1.0 es un cifrado por multiplicación; se rompe porque el mcd es fácil y factorizar es difícil.

## Enlaces
- [[Algebra-Tema-3.1-Aritmetica-entera]]
- [[Algebra-Ejercicios-Aritmetica-Entera]]
- [[Algebra-clase03]]
- [[Sesion 4.pdf]]
