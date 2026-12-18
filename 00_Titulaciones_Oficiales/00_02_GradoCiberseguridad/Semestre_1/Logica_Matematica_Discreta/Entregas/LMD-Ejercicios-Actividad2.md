---
asignatura: Lógica y Matemática Discreta
codigo: 02GCIB
tipo: ejercicios
tema: 2
profesora: Inma Garcés Andrés
fuente: "[[Actividad2_LMD.pdf]]"
estado: resolución de referencia
tags: [LMD, ejercicios, actividad-2]
---

# Actividad 2 — resolución de referencia

> [!warning] Uso de esta nota
> Es una resolución de **referencia** para revisar y copiar a mano con tu procedimiento. Si la usas en la entrega, **declara el uso de IA** ([[LMD - Declaración del uso de IA]]). Comprobado por programa: los valores del ejercicio 1 y los dos algoritmos de unificación del ejercicio 5.

Método de Inma: `TEMA2corto_LMD.pdf` (universos, cuantificadores, De Morgan generalizadas, algoritmo de unificación). Hojas parecidas: `Ejs_Tema2.pdf`, ejercicios 2c y 5.

Reglas que se usan en los ejercicios 2–4:
- $\forall x,\,p(x)$ es **verdadera** si $p$ se cumple para **todos** los valores del universo. Una sola excepción (contraejemplo) la hace **falsa**.
- $\exists x:\,p(x)$ es **verdadera** si hay **al menos un** valor que la cumple (un testigo). Es **falsa** si ninguno la cumple.
- De Morgan generalizadas: $\lnot[\forall x,\,p(x)]\equiv\exists x:\lnot p(x)$ y $\lnot[\exists x:\,p(x)]\equiv\forall x,\lnot p(x)$.

## Ejercicio 1 — Valor de verdad de $p(x,y)$

$p(x,y)$: «$x+y$ es un cuadrado perfecto», es decir, $x+y=k^2$ con $k$ entero.

**Método:**
1. Sustituir $x$ e $y$ por los valores del apartado.
2. Sumar.
3. Decidir si el resultado es $k^2$: calculo la raíz aproximada, pruebo los enteros $k$ más cercanos y comparo $k^2$ con el número.

Cuadrados útiles: $0^2=0,\ 1^2=1,\ 2^2=4,\ 3^2=9,\ 4^2=16,\ 5^2=25,\ 6^2=36$.

### a) $p(1,1)$

1. **Sustituir:** $x=1$, $y=1$, luego $x+y=1+1$.
2. **Sumar:** $1+1=2$.
3. **Decidir:** $\sqrt2\approx1{,}41$, así que el único $k$ posible está entre $1$ y $2$. Calculo $1^2=1$ y $2^2=4$. Como $1<2<4$, el $2$ cae **entre dos cuadrados consecutivos** y no es igual a ninguno.

**$p(1,1)$ es falsa.**

### b) $p(1,3)$

1. **Sustituir:** $x=1$, $y=3$, luego $1+3$.
2. **Sumar:** $1+3=4$.
3. **Decidir:** $\sqrt4=2$. Compruebo: $2^2=2\cdot2=4$. Coincide con la suma.

**$p(1,3)$ es verdadera.**

### c) $p(385,615)$

1. **Sustituir:** $x=385$, $y=615$, luego $385+615$.
2. **Sumar** en columnas, de derecha a izquierda:
   - unidades: $5+5=10$, escribo $0$ y llevo $1$;
   - decenas: $8+1+1=10$, escribo $0$ y llevo $1$;
   - centenas: $3+6+1=10$, escribo $0$ y llevo $1$;
   - millares: llevo $1$.

   Resultado: $385+615=1000$.
3. **Decidir** si $1000=k^2$. Hay que encontrar entre qué dos cuadrados consecutivos cae:
   - **Acotar $k$ con números redondos:** $30^2=900<1000$ y $40^2=1600>1000$. Si $k$ existe, está entre $30$ y $40$.
   - **Probar desde $30$:** $31^2=961$ (menor que $1000$) y $32^2=1024$ (mayor que $1000$). Ya no hace falta seguir: los cuadrados siguientes son aún mayores.
   - **Cómo se calculan $31^2$ y $32^2$** (con $(30+a)^2=900+60a+a^2$):
     - $31^2=(30+1)^2=900+60+1=961$
     - $32^2=(30+2)^2=900+120+4=1024$

     Comprobación rápida: de $31^2$ a $32^2$ se suma $2\cdot31+1=63$, y $961+63=1024$.
   - **Conclusión:** $961<1000<1024$, es decir, $31^2<1000<32^2$. Entre $31^2$ y $32^2$ no hay ningún otro cuadrado, luego $1000$ **no es** cuadrado perfecto.

**$p(385,615)$ es falsa.**

### d) $p(0,0)$

1. **Sustituir:** $x=0$, $y=0$, luego $0+0$.
2. **Sumar:** $0+0=0$.
3. **Decidir:** $0^2=0\cdot0=0$. Coincide con la suma, con $k=0$.

**$p(0,0)$ es verdadera.**

> [!tip] Criterio en d)
> Se toma $0=0^2$ como cuadrado perfecto (el cuadrado de un entero). Es el caso que más se discute; si dudas, escríbelo en la respuesta.

| Apartado | Sustitución | $x+y$ | $k$ más cercanos | Valor |
|:-:|:-:|:-:|---|:-:|
| a) | $p(1,1)$ | $2$ | $1^2=1<2<4=2^2$ | **F** |
| b) | $p(1,3)$ | $4$ | $2^2=4$ | **V** |
| c) | $p(385,615)$ | $1000$ | $31^2=961<1000<1024=32^2$ | **F** |
| d) | $p(0,0)$ | $0$ | $0^2=0$ | **V** |

## Ejercicio 2 — $p(x):\ \forall y\in\mathbb{R},\ x\cdot y=0$

**Qué dice en palabras:** «$x$ multiplicado por **cualquier** real da $0$». Hay que averiguar para qué valores de $x$ es cierto.

**Estructura:** $x$ es la variable libre (la que se pide). $y$ está ligada por $\forall$. Para cada $x$ concreto, $p(x)$ es una proposición con valor V o F.

**Método:** para cada tipo de $x$ decido si la ecuación $x\cdot y=0$ se cumple **con todo $y$**. Si sí, $p(x)$ es V. Si encuentro un $y$ que falla, $p(x)$ es F.

### Paso 1. Probar con valores concretos

| $x$ | Pruebo con $y=1$ | ¿Basta para decidir? | $p(x)$ |
|:-:|---|---|:-:|
| $0$ | $0\cdot1=0$ | no: hay que ver que sale $0$ con **todos** los $y$ (paso 2) | ? |
| $2$ | $2\cdot1=2\neq0$ | sí: $y=1$ es una excepción | **F** |
| $-3$ | $-3\cdot1=-3\neq0$ | sí: es una excepción | **F** |
| $\tfrac12$ | $\tfrac12\cdot1=\tfrac12\neq0$ | sí: es una excepción | **F** |

De donde sale la idea: con un $x\neq0$ cualquiera, $x\cdot1=x$ ya es distinto de $0$.

### Paso 2. Caso $x=0$

Para **cualquier** real $y$, $0\cdot y=0$ (todo número multiplicado por $0$ da $0$). No depende de $y$, así que se cumple para todos. Por eso $p(0)$ es **verdadera**.

### Paso 3. Caso $x\neq0$

1. Niego el predicado con la De Morgan generalizada:
   $$\lnot p(x)\equiv\lnot[\forall y,\ x\cdot y=0]\equiv\exists y:\ x\cdot y\neq0.$$
2. Para demostrar $\lnot p(x)$ me basta un testigo $y$. Tomo $y=1$: $x\cdot1=x$, y $x\neq0$ por hipótesis. Luego $x\cdot1\neq0$.
3. Por tanto $\lnot p(x)$ es verdadera, es decir, $p(x)$ es **falsa**.

**Otra forma de verlo:** si $x\neq0$ y $x\cdot y=0$, entonces $y=0$ (un producto es $0$ solo si algún factor es $0$). Es decir, solo $y=0$ cumple la ecuación, y $p(x)$ exige que la cumplan **todos**.

### Respuesta

$p(x)$ se cumple **únicamente para $x=0$**. El conjunto de valores es $\{0\}$.

## Ejercicio 3 — $p(x):\ \exists y\in\mathbb{R}:\ x\cdot y=1$

**Qué dice en palabras:** «existe **algún** real que, multiplicado por $x$, da $1$». Es decir, $x$ tiene inverso multiplicativo en $\mathbb{R}$.

**Método:** para cada $x$ intento **construir** el testigo $y$ despejando la ecuación. Si lo encuentro (y es un real), $p(x)$ es V. Si demuestro que no puede existir, es F.

### Paso 1. Despejar $y$

Ecuación: $x\cdot y=1$. Para despejar $y$ divido los dos miembros entre $x$:
$$y=\frac1x.$$
Esta división **solo está permitida si $x\neq0$**. Por eso el caso $x=0$ hay que estudiarlo aparte.

### Paso 2. Probar con valores concretos

| $x$ | Testigo $y=1/x$ | Comprobación $x\cdot y$ | $p(x)$ |
|:-:|:-:|---|:-:|
| $2$ | $\tfrac12$ | $2\cdot\tfrac12=\tfrac22=1$ | **V** |
| $-4$ | $-\tfrac14$ | $-4\cdot\left(-\tfrac14\right)=\tfrac44=1$ | **V** |
| $\tfrac13$ | $\dfrac{1}{1/3}=3$ | $\tfrac13\cdot3=1$ | **V** |
| $0$ | no se puede calcular $1/0$ | ver paso 3 | ? |

### Paso 3. Caso general $x\neq0$

$y=\dfrac1x$ existe y es un número real, porque $x\neq0$. Y se cumple
$$x\cdot\frac1x=1.$$
Hay testigo, luego $p(x)$ es **verdadera**.

### Paso 4. Caso $x=0$

1. Niego el predicado: $\lnot p(0)\equiv\lnot[\exists y:\ 0\cdot y=1]\equiv\forall y,\ 0\cdot y\neq1$ (De Morgan generalizada).
2. Compruebo esta negación: para **cualquier** real $y$, $0\cdot y=0$, y $0\neq1$. Se cumple con todos los $y$.
3. Luego $\lnot p(0)$ es verdadera, es decir, $p(0)$ es **falsa**: ningún $y$ sirve.

### Respuesta

$p(x)$ se cumple para **todo $x\neq0$**. El conjunto de valores es $\mathbb{R}\setminus\{0\}$.

> [!info] Relación entre 2 y 3
> En el 2 el $\forall$ deja **solo** al $0$. En el 3 el $\exists$ deja a **todos menos** el $0$. Con $\forall$ hay que cumplirlo con cada $y$; con $\exists$ basta con encontrar uno.

## Ejercicio 4 — Dos afirmaciones con «existen»

Universo $\mathbb{Z}$. Método del Tipo 5 de la guía: formalizar cada enunciado, comparar la estructura y buscar testigos o contraejemplos.

### Paso 1. Formalizar

Sean $p(x):\ x>0$ y $q(x):\ x<0$.

**Enunciado A: «Existen enteros positivos y existen enteros negativos».**
- Son **dos** afirmaciones unidas por «y», cada una con su propio «existen». Cada «existen» lleva su variable.
- Formalización: $[\exists x\in\mathbb{Z}:\ x>0]\ \land\ [\exists y\in\mathbb{Z}:\ y<0]$.

**Enunciado B: «Existen enteros que son positivos y negativos».**
- Es **una** afirmación: hay un único «existen», y el entero que aparece debe cumplir las dos cosas a la vez.
- Formalización: $\exists x\in\mathbb{Z}:\ (x>0\ \land\ x<0)$.

### Paso 2. Valor de verdad de A

- Primera parte, $\exists x:\ x>0$: busco un testigo. $x=1$ cumple $1>0$. Es verdadera.
- Segunda parte, $\exists y:\ y<0$: testigo $y=-1$, porque $-1<0$. Es verdadera.
- Las dos partes son V, luego $\mathrm{V}\land\mathrm{V}=\mathrm{V}$.

**A es verdadera.** Los testigos son **dos números distintos** ($1$ y $-1$).

### Paso 3. Valor de verdad de B

Busco un $x$ con $x>0$ y $x<0$ a la vez. Pruebo algunos enteros:

| $x$ | $x>0$ | $x<0$ | $x>0\land x<0$ |
|:-:|:-:|:-:|:-:|
| $-1$ | F | V | F |
| $0$ | F | F | F |
| $1$ | V | F | F |

Y para **cualquier** entero es imposible. Razonamiento: si $x>0$ y $x<0$ a la vez, por transitividad $0<x<0$, o sea $0<0$, que es falso. No hay testigo, luego el $\exists$ es falso.

**B es falsa.**

### Paso 4. Comparar

| | Estructura | Variables | Valor |
|---|---|:-:|:-:|
| A | $[\exists x:\,p(x)]\land[\exists y:\,q(y)]$ | dos ($x$ e $y$) | **V** |
| B | $\exists x:\,[p(x)\land q(x)]$ | una ($x$) | **F** |

**Conclusión: no son equivalentes.** A es verdadera y B es falsa; para ser equivalentes tendrían que tener el mismo valor de verdad.

**Por qué:** el $\exists$ no se distribuye sobre $\land$. Solo se cumple una dirección:
$$\exists x:\,[p(x)\land q(x)]\ \Rightarrow\ [\exists x:\,p(x)]\land[\exists y:\,q(y)].$$
La contraria falla, y este ejercicio es el contraejemplo.

## Ejercicio 5 — Algoritmo de unificación

**Método de Inma** (`TEMA2corto_LMD.pdf`): $W_0=W$, $\sigma_0=()$. Mientras $|W_k|\neq1$:
1. **$D_k$** = conjunto de discordancia: los primeros elementos en que difieren las fórmulas, comparando los argumentos de izquierda a derecha.
2. **Parada:** si en $D_k$ no hay variable, o la variable aparece dentro del otro término, $W$ no es unificable.
3. **Si no:** $\tau_k=(v_k|t_k)$, $\sigma_{k+1}=(\sigma_k;\tau_k)$ y $W_{k+1}=\tau_k(W_k)$ (se aplica $\tau_k$ a **todas** las fórmulas de $W_k$).

Notación: $(v|t)$ significa «sustituir la variable $v$ por el término $t$». Solo se sustituyen **variables**, nunca constantes ni funciones.

### a) $W=\{p(x,z,f(x)),\ p(a,f(w),z)\}$, $a$ constante

Llamo $\alpha=p(x,z,f(x))$ y $\beta=p(a,f(w),z)$.

**Inicio:** $W_0=W$, $\sigma_0=()$. $|W_0|=2>1$, entro en el bucle.

#### [$k=0$]

1. **Comparo los argumentos**, uno a uno:

   | Posición | en $\alpha$ | en $\beta$ | ¿Iguales? |
   |:-:|:-:|:-:|:-:|
   | 1.ª | $x$ | $a$ | no |

   El primer desacuerdo está en la 1.ª posición: $D_0=\{x,a\}$.
2. **¿Se puede unificar?** En $D_0$ hay una variable, $x$, y el otro término es $a$, que no contiene $x$. Se sigue.
3. **Elijo la variable:** $a$ es constante y no se puede sustituir, luego la variable es $x$. $\tau_0=(x|a)$.
4. **Acumulo:** $\sigma_1=(\sigma_0;\tau_0)=(x|a)$.
5. **Aplico $\tau_0$ a las dos fórmulas**, sustituyendo cada $x$ por $a$:
   - en $\alpha$ hay $x$ en la 1.ª posición y dentro de $f(x)$: $p(x,z,f(x))\to p(a,z,f(a))$;
   - en $\beta$ no hay $x$: $p(a,f(w),z)$ no cambia.
6. $W_1=\{p(a,z,f(a)),\ p(a,f(w),z)\}$, con $|W_1|=2$: sigo.

#### [$k=1$]

1. **Comparo los argumentos:**

   | Posición | en $W_1$ (1.ª) | en $W_1$ (2.ª) | ¿Iguales? |
   |:-:|:-:|:-:|:-:|
   | 1.ª | $a$ | $a$ | sí |
   | 2.ª | $z$ | $f(w)$ | no |

   $D_1=\{z,f(w)\}$.
2. **¿Se puede unificar?** Variable $z$. ¿Aparece $z$ dentro de $f(w)$? No. Se sigue.
3. $\tau_1=(z|f(w))$.
4. $\sigma_2=(\sigma_1;\tau_1)=(x|a;\ z|f(w))$.
5. **Aplico $\tau_1$** (cada $z$ pasa a $f(w)$). Ojo: $z$ aparece en las dos fórmulas, en posiciones distintas:
   - 1.ª fórmula, 2.ª posición: $p(a,z,f(a))\to p(a,f(w),f(a))$;
   - 2.ª fórmula, 3.ª posición: $p(a,f(w),z)\to p(a,f(w),f(w))$.
6. $W_2=\{p(a,f(w),f(a)),\ p(a,f(w),f(w))\}$, con $|W_2|=2$: sigo.

#### [$k=2$]

1. **Comparo los argumentos:**

   | Posición | en la 1.ª | en la 2.ª | ¿Iguales? |
   |:-:|:-:|:-:|:-:|
   | 1.ª | $a$ | $a$ | sí |
   | 2.ª | $f(w)$ | $f(w)$ | sí |
   | 3.ª | $f(a)$ | $f(w)$ | no |

   En la 3.ª posición los dos términos empiezan por $f$, así que **bajo un nivel** y comparo lo que hay dentro: $a$ frente a $w$. $D_2=\{a,w\}$.
2. **¿Se puede unificar?** Variable $w$, y $a$ no la contiene. Se sigue.
3. $\tau_2=(w|a)$.
4. $\sigma_3=(\sigma_2;\tau_2)=(x|a;\ z|f(w);\ w|a)$.
5. **Aplico $\tau_2$** (cada $w$ pasa a $a$):
   - $p(a,f(w),f(a))\to p(a,f(a),f(a))$;
   - $p(a,f(w),f(w))\to p(a,f(a),f(a))$.
6. $W_3=\{p(a,f(a),f(a))\}$: las dos fórmulas son ahora **idénticas**, así que el conjunto tiene un solo elemento.

#### Salida

$|W_3|=1$, el bucle se detiene. **$W$ es unificable** y el unificador es
$$\sigma=\sigma_3=(x|a;\ z|f(w);\ w|a).$$

### b) $W=\{p(x,f(x)),\ p(f(w),w)\}$

Llamo $\alpha=p(x,f(x))$ y $\beta=p(f(w),w)$.

**Inicio:** $W_0=W$, $\sigma_0=()$. $|W_0|=2>1$, entro en el bucle.

#### [$k=0$]

1. **Comparo los argumentos:**

   | Posición | en $\alpha$ | en $\beta$ | ¿Iguales? |
   |:-:|:-:|:-:|:-:|
   | 1.ª | $x$ | $f(w)$ | no |

   $D_0=\{x,f(w)\}$.
2. **¿Se puede unificar?** La variable es $x$, y $f(w)$ no contiene $x$. Se sigue.
3. $\tau_0=(x|f(w))$.
4. $\sigma_1=(\sigma_0;\tau_0)=(x|f(w))$.
5. **Aplico $\tau_0$** (cada $x$ pasa a $f(w)$):
   - $\alpha$ tiene $x$ en la 1.ª posición y dentro de $f(x)$: $p(x,f(x))\to p(f(w),f(f(w)))$;
   - $\beta$ no tiene $x$: $p(f(w),w)$ no cambia.
6. $W_1=\{p(f(w),f(f(w))),\ p(f(w),w)\}$, con $|W_1|=2$: sigo.

#### [$k=1$]

1. **Comparo los argumentos:**

   | Posición | en la 1.ª | en la 2.ª | ¿Iguales? |
   |:-:|:-:|:-:|:-:|
   | 1.ª | $f(w)$ | $f(w)$ | sí |
   | 2.ª | $f(f(w))$ | $w$ | no |

   $D_1=\{f(f(w)),w\}$.
2. **¿Se puede unificar?** La única variable de $D_1$ es $w$. ¿Aparece $w$ dentro del otro término, $f(f(w))$? **Sí**: $f(f(w))$ contiene $w$.
3. Es el caso de parada: el bucle se rompe.

#### Salida

**$W$ no es unificable.**

> [!info] Por qué
> Unificar exigiría $x=f(w)$ (de $k=0$) y $w=f(x)$, de modo que $w=f(f(w))$: un término igual a otro que lo contiene. Ninguna sustitución finita lo resuelve, porque al sustituir $w$ por $f(f(w))$ vuelve a aparecer $w$. Es el mismo caso que $\{p(x),p(f(x))\}$ de las diapositivas.

## Enlaces

- Tema: [[LMD-T1 - Lógica proposicional]] (T2 de predicados aún sin nota de tema)
- Declaración: [[LMD - Declaración del uso de IA]]
- Actividad anterior: [[LMD-Ejercicios-Actividad1]]
- Enunciado: [[Actividad2_LMD.pdf]]
