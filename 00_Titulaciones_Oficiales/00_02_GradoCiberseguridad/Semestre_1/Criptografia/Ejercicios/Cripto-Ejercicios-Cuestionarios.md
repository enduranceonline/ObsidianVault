---
asignatura: Criptografía (11GCIB)
tipo: ejercicios
origen: "[[Cripto-clase05]]"
tema: "1 a 4"
tags: [criptografia, ejercicios, cuestionarios, autoevaluacion, examen]
---

# Cuestionarios C1, C2 y C3 (autoevaluación)

> [!info] Cómo usar esta nota
> Los cuestionarios tienen **intentos ilimitados** y **sus preguntas pueden caer en el examen**. En cada intento el **orden cambia**, así que lo útil es **entender por qué**, no recordar la posición.
> Cada pregunta lleva el enunciado y la **solución desplegable**. **Tápala y responde primero.** Las respuestas son las que se marcaron en la clase, razonadas y contrastadas con el material.
> C4 aún no se ha visto en clase.

## C1 · Clásica, transposición y sustitución
*(10 preguntas de verdadero/falso, 0,01 puntos cada una.)*

**P1.** «Se puede considerar que Julio César fue el primer personaje histórico en emplear una cifra de sustitución para propósitos militares.»
> [!solution]- Solución: Verdadero
> Es el **cifrado César**: cada letra se desplaza $k$ posiciones, $C=(P+k)\bmod 26$ ([[Cripto-Tema-2-Fundamentos-matematicos]]). Ojo con el matiz: el sistema militar **más antiguo** es la escítala (P8), pero esa es **transposición**, no sustitución.

**P2.** «La esteganografía es la disciplina que versa sobre el estudio y aplicación de las técnicas que permiten ocultar mensajes dentro de otro objeto.»
> [!solution]- Solución: Verdadero
> Esteganografía = **ocultar que existe el mensaje** (LSB, JPEG…). Criptografía = **hacerlo ilegible** → [[Cripto-Tema-1-Introduccion]], [[Cifrar vs hashear vs codificar]].

**P3.** «Un anagrama es cada una de las formas obtenidas por transposición de las letras de una palabra.»
> [!solution]- Solución: Verdadero
> No tiene por qué tener sentido (*HOLA* → *olah*, *loha*), basta con reordenar las mismas letras.

**P4.** «Escribe todas las transposiciones de la palabra GALO. ¿Es cierto que son 24? Todas las letras aparecen una única vez en cada transposición.»
> [!solution]- Solución: Verdadero
> 4 letras distintas → $4!=4\cdot3\cdot2\cdot1=24$.
> Por posiciones: 4 opciones para la 1.ª letra, 3 para la 2.ª, 2 para la 3.ª y 1 para la última.
> Si hubiera letras repetidas, habría menos: $\frac{n!}{r_1!\,r_2!\cdots}$ (p. ej. *ALAMA* → $\frac{5!}{3!}=20$, porque la A está 3 veces).

**P5.** «Una cifra de sustitución monoalfabética emplea un único alfabeto de sustitución a lo largo de todo el mensaje.»
> [!solution]- Solución: Verdadero
> Como el César: **misma rotación para todas las letras**. Frente a ella, la **polialfabética** (Vigenère) cambia de alfabeto según la letra de la clave.

**P6.** «El anagrama RPORMAAGTIC tiene una única transposición que tiene sentido en español y es CRIPTOGRAMA.»
> [!solution]- Solución: Verdadero
> RPORMAAGTIC y CRIPTOGRAMA usan las mismas 11 letras (R×2, A×2, y C, G, I, M, O, P, T). Hay $\frac{11!}{2!\,2!}=9\,979\,200$ ordenaciones; solo una es una palabra española. La profesora lo hizo con el generador de dCode.

**P7.** «Los anagramas son una forma clásica de transposición donde se reordenan las letras de un mensaje para ocultar su significado, manteniendo las mismas letras con la misma frecuencia pero en diferente orden. Actúan como una forma temprana de seguridad, alterando el orden natural de palabras o letras para crear mensajes ininteligibles.»
> [!solution]- Solución: Verdadero
> Transposición = **cambiar la posición**, no las letras. Consecuencia: las **frecuencias de las letras se conservan**. Si la tabla de frecuencias del criptograma coincide con la del idioma, es señal de **transposición** (y no de sustitución).

**P8.** «Se puede considerar que el primer sistema criptográfico militar de la historia fue la escítala espartana, utilizada en el siglo V a. C.»
> [!solution]- Solución: Verdadero
> Escítala: tira enrollada en un bastón; al desenrollarla las letras quedan desordenadas (**transposición**). [Vídeo](https://www.youtube.com/watch?v=FMMut3OXcrg) · [National Geographic](https://historia.nationalgeographic.com.es/a/este-fue-uno-primeros-sistemas-cifrado-antiguedad-tan-sencillo-como-genial_24608).

**P9.** «ATBASH es un cifrado tradicional hebreo, en el que la última letra del alfabeto hebreo reemplaza a la primera, la penúltima a la segunda y así sucesivamente. Al aplicarlo al abecedario internacional, la A pasa a ser la Z, la B la Y y así sucesivamente.»
> [!solution]- Solución: Verdadero
> Es un **espejo**: con $A=0,\dots,Z=25$, $C = 25-P$. Ejemplo: **HOLA** → **SLOZ** (H→S, O→L, L→O, A→Z). Es su propia inversa: aplicarlo dos veces devuelve el mensaje.

**P10.** «Un criptograma es un mensaje cifrado cuyo significado resulta legible hasta que se descifre.»
> [!solution]- Solución: Falso
> Es **ilegible** hasta que se descifra. Es una pregunta de *comprensión lectora*.

## C2 · Seguridad, FIPS y AES
*(10 preguntas, 0,01 puntos cada una; P4 es de unir, P5 y P8 de elegir.)*

**P1.** «En la documentación sobre las políticas de seguridad del móvil podemos encontrar detalles sobre los algoritmos de cifrado y descifrado que utiliza.»
> [!solution]- Solución: Verdadero
> La **política de seguridad** de un módulo (en la clase, [[140sp2092.pdf]]) lista los algoritmos **aprobados** (AES, SHA, RSA, 3DES, HMAC…) y **no aprobados** (DES, RC4, Blowfish…) y sus modos → [[FIPS 140-2 y CMVP]].

**P2.** «Las políticas de seguridad del móvil son necesarias para que se pueda comprobar si el módulo criptográfico cumple con las condiciones establecidas en dicha documentación.»
> [!solution]- Solución: Verdadero
> La política es el documento con el que el laboratorio y el usuario **comprueban** que el módulo cumple lo declarado; sin ella no hay validación.

**P3.** «Para que el cifrado AES sea seguro, debemos conseguir generar CONFUSIÓN y DIFUSIÓN.»
> [!solution]- Solución: Verdadero
> **Confusión**: ocultar la relación entre la clave y el cifrado. **Difusión**: que un bit del claro cambie muchos bits del cifrado. Ejemplo práctico: 1 bit cambiado con AES-128 → 74 de 128 bits distintos; con XOR → 1 de 4 → [[Cripto-Tema-3-Clave-privada#3.3 Confusión y difusión]].

**P4.** «Un sistema criptográfico debe cumplir cuatro requisitos u objetivos básicos. Seleccionar la respuesta que corresponde a cada objetivo.»
> [!solution]- Solución
> | Objetivo | Definición |
> |---|---|
> | **Privacidad o confidencialidad** | **Solo pueden acceder** a la información las personas **autorizadas** a obtenerla |
> | **Integridad** | El receptor debe poder **comprobar que el mensaje no ha sido modificado** durante su envío |
> | **Autenticación** | Cada interlocutor debe poder **verificar la identidad** de la otra parte de manera irrefutable |
> | **No repudio** | **Ninguno** de los interlocutores debe poder **negar** que ha realizado cierta acción o transmitido cierta información |
>
> En la captura las columnas salían **desalineadas**: las flechas se hacen por el significado, no por la posición.

**P5.** «La palabra "BORLA" es un anagrama de ______.» Opciones: A) ÁRBOL · B) BOLA · C) No sabe · D) POMPÓN · E) PELOTA.
> [!solution]- Solución: A) ÁRBOL
> BORLA = B, O, R, L, A; ÁRBOL = A, R, B, O, L (misma cinco letras; la tilde no cuenta). BOLA tiene una letra menos; POMPÓN y PELOTA tienen otras letras.

**P6.** «Los ordenadores, al ser máquinas deterministas, no generan números realmente aleatorios, sino números pseudoaleatorios mediante algoritmos.»
> [!solution]- Solución: Verdadero
> → [[Números aleatorios]].

**P7.** «…una sustitución a nivel de sílabas, palabras o frases.» *(el principio del enunciado quedó tapado por la barra de herramientas)*
> [!solution]- Solución marcada: Verdadero
> No he podido leer el enunciado entero. Por la frase, parece hablar de un **código** (sustitución de unidades **mayores que una letra**), frente a una **cifra** (sustitución letra a letra). **Pendiente: copiar el enunciado completo la próxima vez que lo hagas.**

**P8.** «La palabra "ARBOLEDA" es un anagrama de ______.» Opciones: A) ADORABLE · B) BOSQUE · C) ARBOLADO · D) No sabe · E) ALAMEDA.
> [!solution]- Solución: A) ADORABLE
> ARBOLEDA: A×2, R, B, O, L, E, D. ADORABLE: A×2, D, O, R, B, L, E ✓ (mismo recuento).
> ARBOLADO tiene **dos O y ninguna E** ✗; ALAMEDA tiene M ✗; BOSQUE tiene otras letras ✗.

**P9.** «Se dice que el algoritmo Advanced Encryption Standard (AES) es de Block cipher, y ya que el cifrado es por bloques.»
> [!solution]- Solución: Verdadero
> AES cifra **bloques de 128 bits** ([[ALGORITMO_AES.pdf]]). *Block cipher* = cifrador de bloque.

**P10.** «A diferencia de un QR estándar, legible por cualquier cámara, el QR cifrado protege los datos confidenciales contra el acceso no autorizado.»
> [!solution]- Solución: Verdadero
> Cualquier cámara lee el QR y ve el **contenido**; en el cifrado, el contenido va **cifrado**, y solo quien tiene la clave lo descifra. → [[Cripto-Tema-3-Clave-privada]].

## C3 · Frecuencias, CVV, cajeros, CCN y contraseñas
*(10 preguntas de verdadero/falso, 0,01 puntos cada una.)*

**P1.** «La tabla de frecuencias de la imagen es del idioma español.»

![[cripto-c05-c3-p01-frecuencias.png]]

> [!solution]- Solución: Verdadero
> Pistas: lleva la **Ñ** (0,29 %) y **K** y **W** casi nulas (0,01 %), como en español; las más frecuentes son **E** (16,78 %), **A** (11,96 %), **O** (8,69 %), **L** (8,37 %) y **S** (7,88 %). La suma de la tabla es 99,91 % (redondeo). Esto es lo que se usa para el análisis de frecuencias de la sustitución monoalfabética.
> Transcripción:
>
> | Letra | % | Letra | % | Letra | % |
> |---|---|---|---|---|---|
> | A | 11,96 | J | 0,30 | S | 7,88 |
> | B | 0,92 | K | 0,01 | T | 3,31 |
> | C | 2,92 | L | 8,37 | U | 4,80 |
> | D | 6,87 | M | 2,12 | V | 0,39 |
> | E | 16,78 | N | 7,01 | W | 0,01 |
> | F | 0,52 | Ñ | 0,29 | X | 0,06 |
> | G | 0,73 | O | 8,69 | Y | 1,54 |
> | H | 0,89 | P | 2,77 | Z | 0,15 |
> | I | 4,15 | Q | 1,53 | | |
> | | | R | 4,94 | | |

**P2.** «Los dos tipos principales de cifrados simétricos son: cifrados de bloque y cifrados de flujo.»
> [!solution]- Solución: Verdadero
> [[CRIPTOGRAFIA_SIMETRICA.pdf]] → [[Cripto-Tema-3-Clave-privada#3.2 Cifradores de bloque y de flujo, y la operación XOR]].

**P3.** «El cifrado simétrico es un método de cifrado que utiliza una única clave para cifrar y descifrar datos. Aunque es menos seguro que el cifrado asimétrico, a menudo se considera más eficiente porque requiere menos potencia de procesamiento.»
> [!solution]- Solución: Verdadero
> Es la frase de IBM. La parte de «menos seguro» se refiere a **repartir la clave**, no al algoritmo; la eficiencia es la ventaja real → [[Cripto-Tema-3-Clave-privada#3.1 Tipos de cifrado, simétrico y asimétrico]].

**P4.** «El CVV dinámico refuerza la seguridad tanto en su versión digital como en la física, ya que al no disponer de estos datos se previene un posible uso fraudulento de los mismos.»
> [!solution]- Solución: Verdadero
> Un CVV que **cambia cada cierto tiempo** (en una tarjeta con pantalla o en la app) hace inútil el CVV robado → [[Cripto-clase04]].

**P5.** «El cifrado en cajeros automáticos (ATMs) es un componente crítico de seguridad que protege los datos financieros sensibles durante la transacción. Cifrado del PIN: cuando ingresas tu PIN, este se cifra instantáneamente dentro del teclado numérico mediante una clave criptográfica secreta antes de ser enviado a la computadora del cajero.»
> [!solution]- Solución: Verdadero
> El teclado es un módulo seguro que cifra el PIN **en origen** (*ampliación*: con 3DES o AES, y lo manda como «bloque de PIN» cifrado hacia el banco). Así ni siquiera el ordenador del cajero ve el PIN en claro → [[Cripto-clase04]].

**P6.** «CCN son las siglas de Centro Criptológico Nacional.»
> [!solution]- Solución: Verdadero
> **Centro Criptológico Nacional**, del CNI; publica las alertas del CCN-CERT que vimos en la sesión 4.

**P7.** «La contraseña **123456** es una de las más inseguras del mundo.»
> [!solution]- Solución: Verdadero
> Está en todas las listas de contraseñas más usadas y se prueba la primera en un ataque de diccionario.

**P8.** «Se pueden crear contraseñas más robustas cuidando de no utilizar patrones sencillos (por ejemplo, hacer que la primera letra esté en mayúscula seguida de 4 o 5 en minúscula o usar uno o dos números y finalizar con un carácter especial como un punto o signo de exclamación: Perro26!).»
> [!solution]- Solución: Verdadero
> El ejemplo `Perro26!` es el patrón que **hay que evitar**: palabra de diccionario + 2 cifras + símbolo. Aunque tenga mayúscula, número y símbolo, los atacantes prueban esos patrones primero. Mejor: **frase larga** o gestor de contraseñas.

**P9.** «Se pueden crear contraseñas más robustas combinando caracteres (procura que esté compuesta por mayúsculas, minúsculas, números y caracteres especiales).»
> [!solution]- Solución: Verdadero
> Más tipos de caracteres → alfabeto mayor: la entropía es $H = L\log_2 N$ para $L$ caracteres elegidos al azar de $N$ símbolos. 8 caracteres de 94 → $8\cdot\log_2 94\approx52{,}4$ bits; solo minúsculas ($N=26$) → $37{,}6$ bits. *(ampliación)* **Y la longitud pesa más**.

**P10.** «La contraseña **liverpool** es una de las más inseguras del mundo.» *(el principio del enunciado quedó tapado por la barra de herramientas; se lee «…liverpool es una de las más inseguras del mundo»)*
> [!solution]- Solución marcada: Verdadero
> Es una palabra de diccionario / nombre muy común, y se prueba pronto en un ataque de diccionario. Es el mismo caso que `123456`.

## Cómo hacer simulacros
- **Mezclar** las preguntas de C1–C4 y cambiar el orden de las opciones.
- **Invertir** el enunciado: «Un criptograma es ilegible hasta que se descifra» (V).
- **Cambiar los datos**: otra palabra para anagramas (cuenta con el factorial), otro desplazamiento César, otra clave XOR.
- **Pedir el porqué**: para cada V/F, escribe **una frase** que lo justifique.
- Parte práctica: dada una **tabla**, di la **técnica** (frecuencias → monoalfabética; tabla de Vigenère → polialfabética; mismas letras en otro orden → transposición).

## Enlaces
- [[Cripto-clase05]] · [[Cripto-Tema-3-Clave-privada]] · [[FIPS 140-2 y CMVP]] · [[Números aleatorios]]
- [[Cripto-Tema-1-Introduccion]] · [[Cripto-Tema-2-Fundamentos-matematicos]] · [[Cripto-clase04]]
- Material: [[140sp2092.pdf]] · [[CRIPTOGRAFIA_SIMETRICA.pdf]] · [[ALGORITMO_AES.pdf]]
- [dCode: generador de anagramas](https://www.dcode.fr/generador-anagramas)
