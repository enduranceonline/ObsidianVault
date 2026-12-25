---
asignatura: Criptografía (11GCIB)
tipo: tema
tema: 1
apartado: "1 Introducción a la criptografía"
sesiones: ["[[Cripto-clase02]]", "[[Cripto-clase03]]"]
material: ["[[SESION_02.pdf]]", "[[LA_CRIPTOGRAFIA.pdf]]", "[[ESTEGANOGRAFIA.pdf]]", "[[CHECKSUM.pdf]]", "[[CODIGO_ASCII.pdf]]"]
tags: [criptografia, tema1, esteganografia, servicios-seguridad, transposicion, sustitucion, codificacion]
---

# Tema 1 · Introducción a la criptografía

> [!info] Fuentes y numeración
> - Diapositivas de la [[Cripto-clase02|sesión 2]] ([[SESION_02.pdf]]) y apuntes tomados en clase. Las figuras de transposición y sustitución vienen de Hernández Encinas, L. (2016), *La criptografía*, CSIC (bibliografía de la [[Guia docente.pdf|guía docente]], disponible en eLibro).
> - Fichas de apoyo del proyecto: [[LA_CRIPTOGRAFIA.pdf]], [[ESTEGANOGRAFIA.pdf]], [[CHECKSUM.pdf]], [[CODIGO_ASCII.pdf]].
> - En el proyecto no hay manual con índice, así que **la numeración 1.1–1.7 es provisional** y sigue el orden de las diapositivas.
> - Lo que añado yo y no está en el material va marcado con *(ampliación)*.

```mermaid
flowchart TD
  A[Guardar un secreto] --> B["I. Ocultar que existe<br/>ESTEGANOGRAFÍA"]
  A --> C["II. Modificar el mensaje<br/>CRIPTOGRAFÍA"]
  C --> D[Transposición]
  C --> E[Sustitución]
  C --> F["Cifrado<br/>(≠ codificación)"]
  G[CRIPTOLOGÍA] --> C
  G --> H[CRIPTOANÁLISIS]
```

## 1.1 ¿Por qué surge?

La necesidad de **guardar secretos**: que unos puedan acceder a la información y otros no. Hay dos formas de conseguirlo:

1. **Ocultar la existencia del mensaje** → esteganografía (como una persiana: no ves lo que hay detrás).
2. **Modificar el mensaje** para que, aunque se vea, no se entienda → criptografía. La nota «COMPRAR NARANJAS» se ve, pero si estuviera cifrada no se podría leer.

## 1.2 Esteganografía

> [!definition] Esteganografía
> **RAE:** del griego *steganós* 'cubierto, opaco' + *-grafía*. Técnica criptográfica que consiste en ocultar mensajes en archivos digitales.
> **[[ESTEGANOGRAFIA.pdf]]:** disciplina que estudia cómo **ocultar la existencia misma** de un mensaje para que pase inadvertido. La criptografía protege el **contenido**; la esteganografía protege la **apariencia de comunicación**.

> [!warning] Matiz de vocabulario
> La RAE la llama «técnica criptográfica», pero el material de la asignatura la presenta como **distinta** de la criptografía: una hace el mensaje *ilegible*, la otra lo hace *invisible*. En el examen, quédate con la distinción del material.

### Ejemplos vistos en clase

La profesora fue situando cada variante en su momento histórico ([early evidence of steganography, GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/early-evidence-of-steganography/)).

| Ejemplo | Cómo oculta el mensaje |
|---|---|
| Persianas | En un capítulo de la serie *Elementary* se usa la posición de las persianas de varias ventanas (subidas, bajadas, giradas) como señal. Quien no conoce el código solo ve ventanas |
| Tablillas de cera | Se escribe sobre la madera y se cubre con cera; la tablilla parece en blanco (Heródoto) |
| Cabeza rapada | Se tatúa el mensaje en el cuero cabelludo de un mensajero y se espera a que crezca el pelo (Heródoto) |
| Textiles | El mensaje va en un tejido o bordado que parece decorativo. Exposición [*Hiding in the Light*](https://textileartscenter.com/feature/hiding-in-the-light/) (Textile Arts Center) |
| Tinta invisible | Solo aparece con calor o un reactivo |
| Huevo | *(ampliación)* Técnica atribuida a Giovanni Battista della Porta (s. XVI): se escribe en la cáscara con una tinta de alumbre que la atraviesa y queda marcada en la clara al cocer el huevo |
| Poema acróstico | El mensaje se lee con las iniciales de cada verso (*La Celestina*, ver abajo) |
| Mensajes subliminales | Un mensaje dentro de otro (publicidad, cine): ver [[#Mensajes subliminales]] |
| Microfilm y microficha | Se reduce un documento a un tamaño diminuto. **Ventaja: el tamaño**; cabe en un punto, un sello o el forro de una prenda ([short sobre microfilm](https://www.youtube.com/shorts/Z5KnEw4MsYU), [*Microfiche Overview For Digitization Beginners*](https://www.youtube.com/watch?v=dTu1xowfFZQ)) |
| Billetes: constelación EURion | Patrón de **5 círculos** repartido por el billete. Las fotocopiadoras lo reconocen y, si lo detectan, **no dejan copiar** dinero en curso ([BBC](https://www.bbc.com/future/article/20150624-the-secret-codes-of-british-banknotes)) |

**Limitaciones** de la esteganografía clásica (diapositiva 9): el **tiempo** (esperar a que crezca el pelo) y el **medio físico** (hace falta un portador: una tablilla, una persona, un huevo).

> [!tip] Lo mismo, pero al revés: ropa contra las cámaras
> Las cámaras de videovigilancia de las ciudades identifican a las personas buscando **patrones**, y no damos un consentimiento explícito cada vez que salimos a la calle. Existen diseños textiles cuyos estampados engañan a esos algoritmos, de forma que dejan de etiquetarte como persona. *(Ampliación: en investigación se llaman **patrones adversarios**; un ejemplo conocido es el parche impreso de KU Leuven, 2019, que «ocultaba» personas al detector YOLO.)*
> Es la idea de la esteganografía aplicada a la persona: no se oculta lo que eres, sino **que estás ahí**.

> [!example] Acróstico de *La Celestina*
> ![[cripto-t1-acrostico.png]]
> Leyendo la primera letra de cada verso:
> - 1.ª estrofa: E·R·F·E·R·N·A·N
> - 2.ª estrofa: D·O·D·E·R·O·Y·A
> - 3.ª estrofa: S·A·C·A·B·O·L·A
>
> → «…ER **FERNANDO DE ROYAS ACABÓ LA**…», un fragmento de «El bachiller Fernando de Rojas acabó la comedia de Calisto y Melibea…». El autor firmó la obra escondiendo su nombre. *(ampliación: identificación de la obra)*
> Los números 15, 17, 18 que aparecen pegados a algunas palabras son llamadas a nota del texto original, no forman parte del mensaje.

### Más formas de ocultar información (sesión 3)

Según el soporte, se habla de esteganografía en **texto/documentos, imágenes, audio y vídeo** (diapositiva 3 de [[SESION_03.pdf]], vídeo [*Steganography*](https://www.youtube.com/watch?v=uY_lUAyTE7g)).

| Técnica | Cómo oculta | Enlace |
|---|---|---|
| **Mosaico de fotos** | Una imagen grande formada por muchas fotos pequeñas. De lejos se ve la imagen general; con zoom aparecen las fotos, que pueden ser caras de personas o texto importante | [foto-acrilico.es](https://www.foto-acrilico.es/mosaico-fotos/) · [tutorial de Photoshop](https://www.youtube.com/watch?v=fnUXaixr7Nc) |
| **Mosaico ASCII** | La imagen se compone con caracteres ASCII de colores; los propios caracteres pueden llevar el mensaje | [ascii-magic.com](https://www.ascii-magic.com/styles/mosaic) · [vídeo](https://www.youtube.com/watch?v=HY2GZ7dGKeA) |
| **Celda oculta en Excel** | Ejemplo de la profesora: información en una celda, fila o columna ocultas, o en letra del mismo color que el fondo. A simple vista la hoja parece normal | — |

> [!warning] Desventaja: el tamaño
> Un mosaico de alta resolución, o una imagen que esconde mucha información, puede pesar **muchos GB**. Enviar archivos así por correo **hace saltar las alarmas** de los sistemas de control de la empresa *(ampliación: herramientas DLP, de prevención de fuga de datos)*. Paradójicamente, lo que hace segura a la esteganografía, pasar desapercibida, se pierde.

### Esteganografía digital

Según [[ESTEGANOGRAFIA.pdf]]: modificar los **bits menos significativos** (LSB) de imágenes o audio, insertar datos en frecuencias concretas, alterar archivos comprimidos o esconder datos en los metadatos.

> [!example] LSB en un píxel *(ampliación: ejemplo numérico)*
> Un canal de color vale $180 = 10110100_2$. Para esconder el bit $1$, se cambia el último bit: $10110101_2 = 181$.
> El color pasa de 180 a 181 sobre 255: el ojo no lo distingue. Con 3 canales por píxel, una imagen de $1000 \times 1000$ píxeles esconde hasta $3 \cdot 10^6$ bits ≈ 375 KB.

#### En imágenes JPEG, coeficientes DCT y JSteg

Vídeo de clase: [esteganografía y su aplicación digital](https://www.youtube.com/watch?v=TWEXCYQKyDc).

- JPEG no guarda los píxeles tal cual: divide la imagen en **bloques de 8×8** y transforma cada bloque con la **DCT** (transformada discreta del coseno). Lo que se guarda son los **coeficientes DCT** cuantizados.
- La esteganografía en JPEG modifica de forma imperceptible esos coeficientes, cambiando el bit menos significativo (un 0 por un 1 o al revés). El cambio puede pasar por **ruido digital** de la imagen.
- Si no existe la imagen original para comparar, es muy difícil saber que hay un mensaje dentro.
- **Emisor y receptor deben conocer la técnica** y el método para extraer el mensaje.

> [!warning] Corrección de los apuntes de clase: JSteg
> En los apuntes quedó «JSteg, cuando se inventó, era un ataque visual muy robusto». Lo correcto es: **JSteg** es una **herramienta de esteganografía** (no un ataque) que oculta datos en los LSB de los coeficientes DCT de un JPEG. Era muy **robusta frente a ataques visuales**: mirando la imagen, o incluso sus bits, no se notaba nada. Hubo que buscar otra forma de detectarla, y se encontró en la **estadística**: los coeficientes DCT cambian ligeramente y su histograma deja de tener la forma natural. *(Ampliación: el ataque clásico es la prueba chi-cuadrado de Westfeld y Pfitzmann, 1999.)*

> [!tip] Ciclo técnica → detección
> Cuando aparece una técnica nueva, se tarda en encontrar cómo detectarla. Pero todas siguen **patrones** (por ejemplo, el análisis por bloques de 8×8), y la potencia de cálculo y la IA aceleran encontrarlos. Al análisis que busca mensajes ocultos se le llama **estegoanálisis** *(término: ampliación)*. Es el equivalente esteganográfico del criptoanálisis.

> [!info] Conexión
> Los bits y bytes de este apartado se repasan en [[NUMEROS BINARIOS.pdf]].

> [!tip] Seguridad
> La esteganografía es segura solo **mientras no se detecte**. Si se descubre, el mensaje queda expuesto. Por eso se combinan: **primero se cifra y después se oculta** ([[ESTEGANOGRAFIA.pdf]]).

### Mensajes subliminales

Vídeo de clase: [¿Qué son los mensajes subliminales?](https://www.youtube.com/watch?v=m7m6Mq00mc4) (explainers.tv).

- **Qué son:** imágenes o clips muy breves (del orden de un fotograma o menos de un segundo) dentro de una película o anuncio, pensados para que te apetezca consumir o comprar algo sin que lo percibas conscientemente.
- **Origen de la idea:** se relaciona con la teoría de Freud sobre el inconsciente (*La interpretación de los sueños*).
- **Historia que contó el vídeo:** la CIA llegó a estudiar la percepción subliminal; la publicidad subliminal se prohibió; un estudio de 1996 concluía que no funciona; en 2006, investigadores de Utrecht mostraron que **sí puede funcionar si las condiciones son favorables**.

> [!info] Precisiones *(ampliación)*
> - El famoso experimento de James Vicary (1957), con los mensajes «Eat popcorn» y «Drink Coca-Cola» en un cine, fue **inventado**: él mismo lo admitió en 1962.
> - El estudio de 2006 es el de Karremans, Stroebe y Claus (Nijmegen y Utrecht). El mensaje subliminal de una marca de bebida solo influía en personas **que ya tenían sed**: puede reforzar una necesidad que ya existe, pero no crearla.
> - En España la publicidad subliminal es **ilícita** según la Ley 34/1988, General de Publicidad.

> [!warning] «Canal subliminal» en criptografía *(ampliación)*
> En la diapositiva se usa en el sentido de la publicidad. En criptografía el término tiene un significado técnico (Simmons, 1983): un canal oculto **dentro de un protocolo**, por ejemplo bits escondidos en una firma digital válida. Si aparece en un test, mira el contexto.

## 1.3 Criptografía, vocabulario básico

> [!definition] Criptografía
> Disciplina que estudia los métodos para proteger la información mediante transformaciones matemáticas que garantizan su confidencialidad, integridad y autenticidad ([[LA_CRIPTOGRAFIA.pdf]]).
> Esquema de la diapositiva: **texto claro** → **mensaje cifrado (criptograma)**.

| Término | Significado |
|---|---|
| Texto claro ($M$) | El mensaje original, legible |
| Criptograma ($C$) | El mensaje cifrado |
| Clave ($k$) | El dato secreto que controla la transformación |
| Cifrar | Pasar de texto claro a criptograma usando la clave |
| Descifrar | Pasar del criptograma al texto claro **con** la clave (usuario legítimo) |
| Criptoanálisis | Recuperar el texto claro (o la clave) **sin** conocer la clave |
| Criptoanalista | Quien practica el criptoanálisis |
| Criptología | Criptografía + criptoanálisis (§1.5) |

Notación habitual *(ampliación, la fijaremos con el material de los temas siguientes)*:

$$C = E_k(M) \qquad M = D_k(C)$$

En palabras: el criptograma es el resultado de **cifrar** ($E$, *encrypt*) el mensaje con la clave, y el mensaje se recupera **descifrando** ($D$, *decrypt*) el criptograma con la clave.

## 1.4 Objetivos de la criptografía (servicios de seguridad)

| Servicio | Pregunta que responde | Ejemplo de la diapositiva | Mecanismo típico *(ampliación)* |
|---|---|---|---|
| **Confidencialidad** | ¿Quién puede leerlo? | Móvil y portátil: datos que solo debe ver el usuario | Cifrado |
| **Integridad** | ¿Ha cambiado? | *Checksum*, letra del DNI | *Checksum*, hash, MAC |
| **Autenticidad** | ¿Quién es el otro? | Un perro delante del ordenador | Contraseñas, firmas, certificados |
| **Disponibilidad** | ¿Puedo acceder cuando lo necesito? | — | No es propiamente criptográfica (redundancia, protección anti-DoS) |
| **No repudio** | ¿Puede negar que lo envió o que lo recibió? | — | Firma digital |

> [!warning] Discrepancia entre materiales
> [[LA_CRIPTOGRAFIA.pdf]] da **cuatro** objetivos: confidencialidad, integridad, autenticidad y no repudio. Las diapositivas añaden **disponibilidad**, que es un objetivo de la seguridad de la información en general (tríada CIA: *Confidentiality, Integrity, Availability*), pero que la criptografía por sí sola no garantiza. Si un test pregunta por los objetivos **de la criptografía**, la respuesta segura son los cuatro de la ficha.

> [!definition] No repudio (irrenunciabilidad)
> Ni el emisor ni el receptor pueden negar que la comunicación tuvo lugar ([FNMT, «¿Qué significa no repudio o irrenunciabilidad?»](https://www.sede.fnmt.gob.es/preguntas-frecuentes/otras-preguntas/-/asset_publisher/1RphW9IeUoAH/content/1034-que-significa-no-repudio-o-irrenunciabilidad-)):
> - **No repudio en origen:** el **emisor** no puede negar que envió el mensaje.
> - **No repudio en destino:** el **receptor** no puede negar que lo recibió.
>
> Ejemplo *(ampliación)*: presentas un trámite en una sede electrónica firmándolo con tu certificado de la FNMT. Tu firma impide que luego digas que no lo presentaste (origen), y el **justificante de registro** firmado por la Administración impide que esta diga que no lo recibió (destino).

Normas de ciberseguridad traducidas al español: [revista AENOR, n.º 392](https://revista.aenor.com/392/normas-de-ciberseguridad-en-espanol.html).

> [!tip] El perro *(ampliación)*
> La imagen de autenticidad alude a la viñeta de Peter Steiner en *The New Yorker* (1993): «En Internet nadie sabe que eres un perro». Al otro lado de la conexión no ves quién hay: eso es lo que resuelve la autenticación.

### Integridad 1: suma de verificación (*checksum*)

Según [[CHECKSUM.pdf]], un *checksum* es un valor calculado a partir de los datos que se envía junto a ellos; el receptor lo recalcula y compara.

$$s = \left(\sum_{i} b_i\right) \bmod 256$$

En palabras: se suman los códigos de todos los bytes y se guarda el resto de dividir entre 256 (para que quepa en un byte).

| Símbolo | Lectura |
|---|---|
| $b_i$ | código del byte $i$ (por ejemplo, su valor [[CODIGO_ASCII.pdf\|ASCII]]) |
| $\sum_i$ | «suma para todos los $i$» |
| $\bmod 256$ | «resto de dividir entre 256» |

> [!example] *Checksum* de «HOLA»
> ASCII: H = 72, O = 79, L = 76, A = 65.
> $72 + 79 + 76 + 65 = 292$, y $292 \bmod 256 = 292 - 256 = 36$.
> **Limitación:** «OHLA» da también $36$: la suma no ve el orden. Y un atacante que conozca el algoritmo puede modificar los datos y **recalcular** el *checksum*. Por eso detecta errores **accidentales**, pero no da seguridad criptográfica ([[CHECKSUM.pdf]]). Para eso están los hashes: [[Cifrar vs hashear vs codificar]].

### Integridad 2: la letra del DNI

![[cripto-t1-dni.png]]

$$\text{letra} = T\left[\,N \bmod 23\,\right]$$

En palabras: se divide el número del DNI entre 23 y el **resto** indica la posición de la letra en esta tabla:

| Resto | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Letra | T | R | W | A | G | M | Y | F | P | D | X | B |

| Resto | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Letra | N | J | Z | S | Q | V | H | L | C | K | E |

> [!example] DNI 12345678
> $23 \cdot 536\,768 = 12\,345\,664$ y $12\,345\,678 - 12\,345\,664 = 14$ → resto 14 → **Z**. DNI completo: 12345678Z.

> [!tip] ¿Por qué 23? *(ampliación)*
> Si te equivocas en **una cifra**, el número cambia en $d \cdot 10^p$, con $d \in \{\pm1, \dots, \pm9\}$. Como 23 es **primo**, no divide a $d$ (es menor que 23) ni a $10^p$ (sus únicos factores primos son 2 y 5), así que no divide a su producto: el resto cambia y la letra no cuadra. **Cualquier error en una sola cifra se detecta.** Pasa lo mismo si intercambias dos cifras contiguas distintas: la diferencia es $9 \cdot (a-b) \cdot 10^p$ y 23 tampoco la divide.
> Esto es aritmética modular pura: [[Aritmética modular]] (Álgebra, y [[MATEMATICA_MODULAR.pdf]] para el Tema 2).
> Igual que el *checksum*: protege frente a **errores**, no frente a un falsificador, que puede calcular la letra correcta.

## 1.5 Criptología, criptografía y criptoanálisis

$$\text{Criptología} = \text{Criptografía} + \text{Criptoanálisis}$$

- **Criptografía:** diseñar métodos para proteger la información.
- **Criptoanálisis:** romperlos sin conocer la clave. Lo practica el **criptoanalista**.

Ejemplo de criptoanálisis ya visto: el análisis de frecuencias de *El escarabajo de oro* en la [[S01 - Tutoría inicial|sesión 1]].

> [!warning] Errata
> En la diapositiva 26 pone «CRITPOANÁLISIS»; es **criptoanálisis**.

## 1.6 Técnicas clásicas, transposición y sustitución

Las diapositivas dividen la transformación del mensaje en tres ideas: **transposición** (→ anagrama), **sustitución** y **cifrado**. Las dos primeras parten de un *mensaje original* y lo convierten en un *MENSAJE TRANSFORMADO* mediante unas *claves*.

| | Transposición | Sustitución |
|---|---|---|
| ¿Qué cambia? | El **orden** de las letras | Las **letras** (por otros símbolos) |
| ¿Qué se conserva? | Las letras y sus frecuencias | El orden y el patrón de frecuencias |
| Resultado | Un **anagrama** del original | Un texto con otros símbolos |
| Ejemplos de la S01 | Ruta en espiral | Atbash, César, Gold-Bug |

> [!example] Anagramas
> Una transposición produce un **anagrama**: las mismas letras en otro orden («ROMA» → «AMOR»). Hay webs que los generan y deshacen, pensadas sobre todo para juegos:
> - [Anagramador](https://www.anagramador.com/anagramas/anagramador)
> - [Shuffle letters (onlinetools)](https://onlinetools.com/random/shuffle-letters)
> - [Word descrambler (YourDictionary)](https://wordfinder.yourdictionary.com/word-descrambler/)
>
> Sirven para entrenar la agilidad mental, aunque no son técnicas de uso diario.

> [!tip] Importa el idioma
> Para deshacer una transposición hay que saber **en qué idioma** está el mensaje: buscas una reordenación que dé palabras válidas de *ese* idioma. Es la misma idea de la [[S01 - Tutoría inicial|sesión 1]] con el análisis de frecuencias.

### Transposición: regla del riel

![[cripto-t1-riel.png]]

**Generación de clave.** La clave es el número de filas $k$ (en la diapositiva, $k = 3$).

**Cifrado.** Se escribe el mensaje en diagonal, bajando fila a fila y volviendo arriba cada $k$ letras, y después se leen las filas de izquierda a derecha y se concatenan. La letra de la posición $j$ (contando desde 0) va a la fila:

$$\text{fila}(j) = j \bmod k$$

En palabras: las letras se reparten entre las filas como las cartas entre $k$ jugadores, una a cada uno por turnos.

**Descifrado.** Con $n$ letras, la fila $i$ (desde 0) tiene

$$L_i = \left\lceil \frac{n - i}{k} \right\rceil$$

letras. Se corta el criptograma en trozos de esas longitudes y se vuelve a leer en diagonal (columna a columna).

| Símbolo | Lectura |
|---|---|
| $n$ | longitud del mensaje |
| $k$ | número de filas (clave) |
| $j$ | posición de una letra, empezando en 0 |
| $\lceil x \rceil$ | «techo de $x$»: redondeo hacia arriba |

> [!example] Descifrado del ejemplo de la diapositiva
> Criptograma: `CSOPIDNSGIEITISOESEOEVTAOSEICNJURRIEICNCNFA`, con $n = 43$ y $k = 3$.
> $L_0 = \lceil 43/3 \rceil = 15$, $L_1 = \lceil 42/3 \rceil = 14$, $L_2 = \lceil 41/3 \rceil = 14$ (y $15 + 14 + 14 = 43$ ✓).
> - Fila 0: `CSOPIDNSGIEITIS`
> - Fila 1: `OESEOEVTAOSEIC`
> - Fila 2: `NJURRIEICNCNFA`
>
> Leyendo por columnas (C-O-N, S-E-J, O-S-U…): **CONSEJO SUPERIOR DE INVESTIGACIONES CIENTÍFICAS**, la editorial del libro de referencia.

> [!example] Cifrado de «HOLAMUNDO» con $k = 3$
> | $j$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
> |---|---|---|---|---|---|---|---|---|---|
> | Letra | H | O | L | A | M | U | N | D | O |
> | $j \bmod 3$ | 0 | 1 | 2 | 0 | 1 | 2 | 0 | 1 | 2 |
>
> Fila 0: HAN · Fila 1: OMD · Fila 2: LUO → **`HANOMDLUO`**

**Fundamento.** Es una **permutación** de posiciones: ninguna letra cambia, solo su sitio.

**Seguridad.**
- Las frecuencias de las letras son **las del idioma** (son las mismas letras). Si un criptograma tiene frecuencias de español normales pero no se lee, es probablemente una transposición.
- Hay muy pocas claves ($k$ entre 2 y $n-1$): se prueban todas.

> [!warning] Variante en zigzag *(ampliación)*
> La «valla» clásica (*rail fence*) baja y **sube** en zigzag (filas 0, 1, 2, 1, 0, 1…), en vez de volver arriba como en la diapositiva. Si en un ejercicio no cuadra una versión, prueba la otra.

### Sustitución

![[cripto-t1-sustitucion.png]]

**Generación de clave.** La clave es la **tabla** que asigna a cada letra su símbolo.

**Cifrado.** Se cambia cada letra por su símbolo: c → `$`, r → `1`, i → `)`…

**Descifrado.** Se usa la tabla al revés.

> [!example] Criptograma de la diapositiva
> `$1)}3*-*()\`
>
> | `$` | `1` | `)` | `}` | `3` | `*` | `-` | `*` | `(` | `)` | `\` |
> |---|---|---|---|---|---|---|---|---|---|---|
> | c | r | i | p | t | o | l | o | g | i | a |
>
> → **criptologia** (sin tilde: la tabla no tiene vocales acentuadas). En el criptograma de la diapositiva la `o` aparece como ★ en lugar de `*`.

> [!warning] Posible errata en la tabla
> En la imagen, **g** y **k** tienen el mismo símbolo `(`, e **i** y **m** el mismo `)`. Si fuera así, la tabla no sería **biyectiva** (dos letras con el mismo símbolo) y el descifrado sería ambiguo: `(` podría ser g o k. Aquí el contexto lo resuelve (*criptologia*), pero una buena clave de sustitución debe asignar símbolos **distintos** a letras distintas. Lo más probable es que en el libro k y m lleven `[` y `]` y la imagen tenga poca resolución. Pendiente de comprobar en Hernández Encinas (2016).

**Fundamento.** Una sustitución monoalfabética es una **biyección** del alfabeto en un conjunto de símbolos.

**Seguridad.** El número de claves posibles es enorme:

$$26! = 403\,291\,461\,126\,605\,635\,584\,000\,000 \approx 4{,}03 \cdot 10^{26}$$

En palabras: hay tantas tablas como formas de ordenar 26 símbolos. Probarlas todas es inviable, **pero** el cifrado se rompe con **análisis de frecuencias**, porque la letra más frecuente del idioma sigue siendo el símbolo más frecuente del criptograma (Gold-Bug, [[S01 - Tutoría inicial|S01]]). Lección: **muchas claves no implican seguridad**.

> [!tip] Conexión con lo que viene
> César es una sustitución en la que la tabla se obtiene desplazando el alfabeto: $C = (P + k) \bmod 26$ ([[CIFRADO_CESAR.pdf]]). Solo tiene 25 claves útiles. Se formaliza en el Tema 2 con la [[Aritmética modular]].

## 1.7 Cifrar no es codificar

La diferencia está en el **propósito**:

> [!definition] Codificar vs cifrar
> - **Codificar:** cambiar el **formato** de la información, **dando publicidad** al código que se aplica. Cualquiera que conozca el código la lee.
> - **Cifrar:** transformarla **sin** hacer público cómo recuperarla, porque se quiere proteger la **confidencialidad**.
>
> Más detalle (y la diferencia con hashear): [[Cifrar vs hashear vs codificar]].

Los cuatro ejemplos de las diapositivas son **códigos, no cifrados**:

| Código | Representa letras o datos con… | Comentario de clase |
|---|---|---|
| **Morse** | Puntos y rayas (sonido, luz) | Es un código, no un cifrado. Fácil de implementar, pero hoy poco habitual. En clase se vio un vídeo que identifica morse en notas musicales. Ejemplo: SOS = `··· −−− ···` ([traductor](https://www.gspau.es/traductor-morse/), [BBC Bitesize](https://www.bbc.co.uk/bitesize/articles/z4bm9ty#z9gxkhv)) |
| **Braille** | Celdas de 6 puntos en relieve ($2^6 - 1 = 63$ combinaciones con algún punto) | [Ciencia Cognitiva](https://www.cienciacognitiva.org/?p=1857) |
| **Señales** | Formas, colores y pictogramas | Tráfico ([señales más falladas, DGT](https://revista.dgt.es/es/noticias/nacional/2020/07JULIO/0728Senales-mas-falladas.shtml)) y señales de peligro marítimas ([Ministerio de Transportes](https://www.transportes.gob.es/marina-mercante/nautica-de-recreo/normas-de-seguridad-y-recomendaciones/sen%CC%83ales-de-peligro)) |
| **Códigos de barras y QR** | Barras o una matriz de módulos blancos y negros | Ver abajo ([tipos de códigos de barras, AECOC](https://www.aecoc.es/web-blog/tipos-codigos-barras/)) |

### Códigos de barras: dígito de control

Igual que la letra del DNI, los códigos de barras llevan un **algoritmo verificador** para detectar que se ha borrado o leído mal una parte.

> [!example] El EAN-13 de la diapositiva
> `0 123456 789012`: el **último dígito** (2) es el de control. Se multiplican los 12 primeros dígitos por $1, 3, 1, 3, \dots$ y se suman:
> $(0+2+4+6+8+0)\cdot 1 + (1+3+5+7+9+1)\cdot 3 = 20 + 78 = 98$
> El dígito de control es lo que falta para llegar a la siguiente decena: $100 - 98 = 2$ ✓.
> En fórmula: $c = \left(10 - (S \bmod 10)\right) \bmod 10$, donde $S$ es la suma ponderada. *(Ampliación: cálculo.)*

### Códigos QR

Los códigos de barras evolucionaron para **almacenar más información**: de una fila de barras a una **matriz en blanco y negro**. El QR lo inventó **Masahiro Hara** *(ampliación: en Denso Wave, 1994)*.

- **Ventaja:** no necesitas un lector específico; basta la cámara del móvil.
- **Riesgo:** fraudes (*quishing*, ampliación). Un QR puede llevar a una web falsa, así que hay que **verificar el enlace antes de entrar**.

Vídeo de clase: *Construí un código QR con mis propias manos para ver cómo funciona* ([YouTube](https://www.youtube.com/watch?v=4XTkiudd-_E)).

**Cómo se lee un QR (según el vídeo):**

| Parte | Para qué sirve |
|---|---|
| Tres cuadrados en las esquinas | Localizar y orientar el código *(ampliación: patrones de búsqueda)* |
| **Franjas alternadas** blanco/negro entre esos cuadrados | Marcan la cuadrícula de módulos; de ahí se deduce el tamaño, es decir, la **versión**, y **cuánta información esperar** |
| **Franjas de formato**, junto a los cuadrados | Indican **cómo escanear el código**: nivel de corrección de errores y máscara aplicada |
| 4 bits de la **esquina inferior derecha** | **Modo** de codificación de los datos (ver tabla) |

| Bits de modo | Modo |
|---|---|
| `0001` | Numérico |
| `0010` | Alfanumérico |
| `0100` | Binario (bytes) |
| `1000` | Kanji (japonés) |

En modo **bytes**, cada carácter se guarda con su código [[CODIGO_ASCII.pdf|ASCII]] en **binario**: «H» = $72 = 01001000_2$. *(Ampliación: el estándar fija ISO-8859-1, que coincide con ASCII en los 128 primeros códigos; en la práctica se usa mucho UTF-8.)*

**Tamaño y capacidad.** La versión más grande (versión 40) mide **177×177 módulos** y almacena unos **3 KB**.

> [!info] Precisiones *(ampliación)*
> - El lado crece 4 módulos por versión: $\text{lado} = 17 + 4v$. Versión 1: $21 \times 21$; versión 40: $17 + 160 = 177$ ✓.
> - Capacidad exacta de la versión 40 con corrección mínima: 2953 bytes, 4296 caracteres alfanuméricos o 7089 dígitos.
> - La comparación con el **Apolo 11**: ~3 KB es del orden de la memoria RAM del ordenador de guiado (2048 palabras ≈ 4 KB). El programa completo ocupaba bastante más (≈ 72 KB en memoria de solo lectura).
> - Además de detectar errores, el QR los **corrige** (códigos Reed-Solomon): según el nivel, recupera entre ~7 % y ~30 % del código dañado. Por eso sigue leyéndose con un logotipo encima.

### Ofuscación, el lenguaje Malbolge (sesión 3)

**Malbolge** es un lenguaje de programación diseñado para ser **incomprensible**, y en la práctica no sirve para programar nada útil. Su rasgo más llamativo: el **código se modifica a sí mismo** a medida que se ejecuta ([KeepCoding](https://keepcoding.io/blog/que-es-malbolge-y-como-funciona/)).

> [!example] «Hola mundo» en Malbolge (diapositiva 6)
> ```text
> (=<`$9]7<5YXz7wT.3,+O/o'K%$H"'~D|#z@b=`{^Lx8%$Xmrkpohm-kNi;gsedcba`_^]\[ZYXWVUTSRQPONMLKJIHGFEDCBA@?>=<;:9876543s+O<oLm
> ```
> Este programa imprime «Hello World!». Ilustra lo lejos que puede estar un código de su significado.

> [!info] Precisiones *(ampliación)*
> - Lo creó Ben Olmstead en 1998 y su nombre viene de *Malebolge*, el octavo círculo del Infierno de Dante.
> - Tras ejecutar cada instrucción, esta se **sustituye** según una tabla fija: el código «se cifra» solo mientras corre.
> - El primer «Hello World» no lo escribió una persona: se obtuvo con un programa de búsqueda automática, años después de crearse el lenguaje.

> [!tip] Relación con la criptografía
> Malbolge es **ofuscación**: oculta el significado haciéndolo difícil de leer, pero **sin clave**. Las reglas son públicas y quien tenga paciencia y herramientas puede seguirlo. No es cifrado: su «seguridad» depende de la complejidad, no de un secreto. Va en contra del principio de Kerckhoffs ([[Cifrar vs hashear vs codificar#Cifrar|Conceptos]]).

## Autoevaluación

> [!question] 1. Clasifica: (a) mensaje tatuado bajo el pelo; (b) «COMPRAR NARANJAS» → `$*)}1\1 {\1\{=\2` con la tabla de §1.6; (c) SOS en Morse.
> > [!tip]- Respuesta
> > (a) Esteganografía: oculta que hay mensaje. (b) Criptografía (sustitución): el mensaje se ve pero no se entiende sin la tabla. (c) Codificación: la tabla es pública y no hay secreto.

> [!question] 2. Un criptograma tiene la E como letra más frecuente, seguida de A y O, pero no se puede leer. ¿Transposición o sustitución?
> > [!tip]- Respuesta
> > Transposición: las frecuencias coinciden con las del español, así que las letras son las originales y solo han cambiado de orden.

> [!question] 3. Cifra «CRIPTO» con la regla del riel y $k = 2$.
> > [!tip]- Respuesta
> > Posiciones pares (fila 0): C, I, T. Impares (fila 1): R, P, O. → `CITRPO`.

> [!question] 4. ¿Garantiza la letra del DNI la integridad frente a alguien que quiere falsificar un número?
> > [!tip]- Respuesta
> > No. Detecta errores accidentales (una cifra mal, dos cifras intercambiadas), pero el algoritmo es público: quien cambie el número puede calcular la letra nueva. Lo mismo pasa con el *checksum*.

> [!question] 5. ¿Por qué tener $26!$ claves no hace segura una sustitución monoalfabética?
> > [!tip]- Respuesta
> > Porque no hace falta probarlas todas: el análisis de frecuencias deduce la tabla letra a letra.

> [!question] 6. Una tienda online dice que nunca recibió tu pedido, pero tienes un acuse de recibo firmado por ella. ¿Qué servicio te protege?
> > [!tip]- Respuesta
> > El **no repudio en destino**: el receptor no puede negar que recibió el mensaje.

> [!question] 7. Los 4 bits de la esquina inferior derecha de un QR son `0100`. ¿Qué significa?
> > [!tip]- Respuesta
> > Que los datos están en **modo binario (bytes)**: cada carácter va como un byte, por ejemplo con su código ASCII.

> [!question] 8. ¿Por qué JSteg resistía los ataques visuales y aun así se pudo detectar?
> > [!tip]- Respuesta
> > Porque los cambios en los LSB de los coeficientes DCT son imperceptibles a la vista, pero alteran la **estadística** (el histograma) de esos coeficientes. Un análisis estadístico, no visual, delata el mensaje.

## Enlaces

- Clase: [[Cripto-clase02]]
- Sesión anterior: [[S01 - Tutoría inicial]] (análisis de frecuencias, Atbash, César, ruta, book cipher)
- Concepto: [[Cifrar vs hashear vs codificar]]
- Material: [[SESION_02.pdf]] · [[LA_CRIPTOGRAFIA.pdf]] · [[ESTEGANOGRAFIA.pdf]] · [[CHECKSUM.pdf]] · [[CODIGO_ASCII.pdf]] · [[CIFRADO_CESAR.pdf]]
- Álgebra: [[Aritmética modular]]
- Siguiente tema: Tema 2, Fundamentos matemáticos y criptografía clásica ([[MATEMATICA_MODULAR.pdf]], [[MAXIMO_COMUN_DIVISOR.pdf]])
