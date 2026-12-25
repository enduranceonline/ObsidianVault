---
asignatura: Criptografía (11GCIB)
tipo: clase
sesion: 5
fecha: 2026-11-12
profesor: Amorina González Armayor
email: agonzalezar@professor.universidadviu.com
material: "[[140sp2092.pdf]]"
tema: 3
tags: [criptografia, clase, tema3, simetrica, cuestionarios, https, certificados, aes, aleatorios]
---

# Clase 05 · Cuestionarios, tipos de cifrado y criptografía simétrica

> [!info] Material y fecha
> No hay diapositivas de esta sesión en el proyecto. La nota sale de tus apuntes, las capturas, los enlaces y el PDF [[140sp2092.pdf]], contrastados con [[CRIPTOGRAFIA_SIMETRICA.pdf]], [[ALGORITMO_AES.pdf]], [[ALGORITMO_DES.pdf]], [[ALGORITMO_TRIPLE_DES.pdf]], [[FUNCIONES_XOR_XNOR.pdf]], [[NUMEROS_ALEATORIOS.pdf]] y [[PROTOCOLO_TLS.pdf]].
> **La fecha (12-11-2026) está deducida**: en la captura de SSL Labs el certificado caduca «en 27 días» (9-12-2026). Confírmala y corrígela si hace falta.

## Qué se vio

### Evaluación, actividades y cuestionarios
- Las **actividades formativas** y los **cuestionarios** suman para la nota del **portafolio**.
- Los **cuestionarios** (C1–C4) tienen **intentos ilimitados**; en cada intento salen **las mismas preguntas en distinto orden**.
- **Las preguntas de los cuestionarios pueden caer en el examen.** Hay que **entender** la pregunta, no memorizar la posición de la respuesta, o se falla al cambiarla.
- Estudiando los cuestionarios se debería llegar a un **5 como mínimo** en el examen.
- Lo que entra en las **actividades** no entra directamente en el examen.
- **Examen práctico**: te dan una **tabla** y debes decir **qué técnica** se usa. Nada de descifrar textos largos, como mucho **palabras cortas**. Podrás tener papel para escribir y **no hace falta entregarlo** ni subir foto.
- Los cuestionarios sirven para generar **simulacros** (mezclando, modificando o inventando preguntas relacionadas) → [[Cripto-Ejercicios-Cuestionarios]].

![[cripto-c05-moodle-cuestionarios.png]]

### Cuestionario C1 · transposición, sustitución y primeros sistemas
Resuelto completo en clase → soluciones razonadas en [[Cripto-Ejercicios-Cuestionarios#C1 · Clásica, transposición y sustitución]].
- **Anagrama** (P3): cada ordenación de las letras de una palabra. Con [dCode, generador de anagramas](https://www.dcode.fr/generador-anagramas) y «HOLA» salen *olah*, *loha*… **No tienen por qué tener sentido**, basta con que sean letras reordenadas.
- **¿Cuántas ordenaciones tiene una palabra de 4 letras?** (P4, GALO) → **factorial**: $4! = 4\cdot3\cdot2\cdot1 = 24$ si las letras son distintas.
- **Sustitución monoalfabética** (P5): un único alfabeto de sustitución; recuerda el **César**, siempre la **misma rotación** para todas las letras → [[Cripto-Tema-2-Fundamentos-matematicos]].
- **P6** (RPORMAAGTIC): la profesora usó el generador y buscó la **única** ordenación con sentido en español: **CRIPTOGRAMA**.
- **Escítala espartana**: [vídeo](https://www.youtube.com/watch?v=FMMut3OXcrg) · [National Geographic](https://historia.nationalgeographic.com.es/a/este-fue-uno-primeros-sistemas-cifrado-antiguedad-tan-sencillo-como-genial_24608).
- **P10**: un criptograma **no es legible** hasta que se descifra → *comprensión lectora*.

> [!warning] Matiz sobre «cuántas ordenaciones»
> $n!$ solo vale si **todas las letras son distintas**. Con letras repetidas hay menos: $\frac{n!}{r_1!\,r_2!\cdots}$. En CRIPTOGRAMA (11 letras, con R×2 y A×2) hay $\frac{11!}{2!\,2!}=9\,979\,200$ ordenaciones: por eso se usa un generador y no se buscan a mano. *(ampliación)*

### Cuestionario C2 · seguridad, números aleatorios y AES
Soluciones en [[Cripto-Ejercicios-Cuestionarios#C2 · Seguridad, FIPS y AES]].
- **P1–P2**: la **política de seguridad** de un módulo criptográfico (el PDF [[140sp2092.pdf]]) detalla los algoritmos que usa y es la base para **comprobar** si cumple lo exigido → [[FIPS 140-2 y CMVP]].
- **P3**: para que AES sea seguro hay que lograr **confusión y difusión**. La profesora pide **entender por qué** y buscar un **ejemplo práctico** → [[Cripto-Tema-3-Clave-privada#3.3 Confusión y difusión]].
- **P4** (unir con flechas): privacidad, integridad, autenticación y no repudio con su definición. En la captura las columnas **no están alineadas**; une por el significado.
- **P5 y P8**: anagramas (BORLA → ÁRBOL; ARBOLEDA → ADORABLE).
- **P6**: los ordenadores son deterministas → números **pseudoaleatorios** → [[Números aleatorios]].
- **Modos de operación** (vídeo [Computerphile](https://www.youtube.com/watch?v=Rk0NIQfEXBA)): **ECB, CBC y CTR** → [[Cripto-Tema-3-Clave-privada#3.6 Modos de operación]].
- **P9**: AES es un cifrador **de bloque**. **P10**: un QR cifrado protege el contenido frente a quien no tiene la clave.

![[cripto-c05-ecb-cbc.png]]
![[cripto-c05-ctr.png]]

> [!tip] Lo importante del vídeo de modos de operación
> AES solo cifra **un bloque de 128 bits**. Para un mensaje largo hay que decidir **cómo encadenar los bloques**:
> - **ECB**: cada bloque por separado ($C_i = E_k(M_i)$) → bloques iguales dan cifrados iguales y **se ven patrones**.
> - **CBC**: antes de cifrar, se hace XOR con el cifrado anterior → el resultado depende de todo lo anterior.
> - **CTR**: se cifra un **contador** (`nonce+1`, `nonce+2`, …) y su salida de 128 bits se combina con XOR con el mensaje → se comporta como un **cifrado de flujo**.

### Tipos de cifrado: simétrico y asimétrico
Fuentes: [INCIBE (OSI, 10-07-2019)](https://www.incibe.es/ciudadania/blog/sabias-que-existen-distintos-tipos-de-cifrado-para-proteger-la-privacidad) y [IBM](https://www.ibm.com/es-es/think/topics/symmetric-encryption). Desarrollado en [[Cripto-Tema-3-Clave-privada#3.1 Tipos de cifrado, simétrico y asimétrico]].
- **Simétrico**: una **única clave** para cifrar y descifrar; ambos deben conocerla antes.
- **Asimétrico**: **clave pública** (se difunde) y **clave privada** (nunca se revela); permite **firmar**.
- Comparación por **velocidad**, **seguridad** (distribución de la clave) y **número de claves**.

![[cripto-c05-incibe-tipos.png]]

> [!warning] Correcciones a las fuentes
> - INCIBE dice que, al firmar, «se verifica la identidad del **receptor** con la pública». Lo correcto: el receptor usa la pública **del firmante** para verificar **al emisor**.
> - INCIBE afirma que en HTTPS la clave pública y la privada «encriptan los datos». En realidad la asimétrica solo sirve para **autenticar y acordar la clave**; los datos van con **cifrado simétrico** (captura de DevTools: `AES_256_GCM`). Es el **esquema híbrido** de IBM.
> - IBM llama al simétrico «menos seguro»: el problema es **cómo se reparte la clave**, no la fortaleza del algoritmo.

### HTTP, HTTPS, certificados y cómo comprobarlos
Desarrollado en [[HTTPS y certificados]].
- **HTTP**: texto plano, sin cifrar. **HTTPS**: HTTP dentro de una sesión **TLS**. Hay que comprobar que usamos webs HTTPS.
- El servidor envía su **certificado** (con su clave pública) y se hace un **saludo** o *handshake*.
- Cuatro formas de comprobarlo con [incibe.es](https://www.incibe.es): **candado → «Connection is secure» → certificado**; **[Censys](https://platform.censys.io/search?q=cert.fingerprint_sha256%3A+*)** buscando la huella del certificado; **[SSL Labs](https://www.ssllabs.com/ssltest/)**; y la pestaña **Security** de las herramientas de desarrollo.

![[cripto-c05-incibe-candado.png]]
![[cripto-c05-certificado.png]]
![[cripto-c05-censys.png]]
![[cripto-c05-ssllabs.png]]
![[cripto-c05-devtools-seguridad.png]]

### Cifrado simétrico: usos y cronología
- Usos: seguridad **en la nube**, datos en reposo, bases de datos, discos, HTTPS/TLS, hardware…
- Cronología: **DES → 3DES → AES**, y alternativas **Twofish** y **Blowfish**. [GeeksforGeeks: DES](https://www.geeksforgeeks.org/computer-networks/data-encryption-standard-des-set-1/) · [Blowfish](https://www.geeksforgeeks.org/java/blowfish-algorithm-with-examples/).
- **AES**: vídeos [«AES: How to Design Secure Encryption»](https://www.youtube.com/watch?v=C4ATDMIz5wc) (concurso de 1997) y [«AES Explained» (Computerphile)](https://www.youtube.com/watch?v=O4xNJsjtN6E).
- Twofish y Blowfish: cifradores de **bloque** de clave simétrica, rápidos y seguros. **Nos pondrá la información más relevante en las preguntas.**

![[cripto-c05-aes-general.png]]
![[cripto-c05-aes-ronda.png]]

> [!warning] Matiz sobre 3DES
> NIST **prohíbe cifrar** con 3DES desde el **31-12-2023** (descifrar datos antiguos sigue permitido) y retiró SP 800-67 el 1-1-2024. El manual solo dice que desde 2017 se recomendaba retirarlo; aquí se usa la fuente de NIST. *(ampliación)*

### XOR y XNOR
- Vídeo: [puertas XOR y XNOR](https://www.youtube.com/watch?v=juxv9bK6RQo). **No preguntarán por los símbolos**, pero sí **ejercicios cortos** con condiciones: «¿cuál es el resultado?». Repasar → [[Cripto-Tema-3-Clave-privada#3.2 Cifradores de bloque y de flujo, y la operación XOR]].
- Ejemplo del vídeo de confusión: $1010 \oplus 1100 = 0110$.

![[cripto-c05-confusion-xor.png]]

### Validación de módulos criptográficos (FIPS 140-2)
- [Certificado CMVP #1985](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/1985): módulo de **Samsung** para móvil y tablet. Para qué sirve y cómo se lee → [[FIPS 140-2 y CMVP]].

> [!warning] Matiz: #1985 no es el PDF del proyecto
> El PDF [[140sp2092.pdf]] es la política del certificado **#2092** (versión posterior del mismo módulo: Galaxy Note II y S4, Android 4.1/4.2). El **#1985** (Galaxy S3, Android 4.0) enlaza a otro PDF (`140sp1985.pdf`). Son dos validaciones hermanas.

### Números aleatorios
Vídeo: [«El azar es imposible (al menos en los ordenadores)»](https://www.youtube.com/watch?v=RzEjqJHW-NU). Desarrollado en [[Números aleatorios]].
- Importa generar aleatorios: lo mejor son **sistemas cuánticos**; los ordenadores generan **pseudoaleatorios**, más baratos.
- **LFSR**: fácil de hacer en hardware con **operaciones lógicas**.
- Kolmogórov: una sucesión es aleatoria si **no existe una descripción más corta que ella misma**.

> [!warning] Dos matices
> - Un **LFSR no evita la repetición**: es **periódico** (periodo máximo $2^n-1$) y **lineal**, así que por sí solo **no es seguro** para cifrar.
> - Kolmogórov, bien dicho: ninguna descripción de la sucesión es **más corta que la propia sucesión**.

### Cuestionario C3 · tarjetas, cajeros, CCN y contraseñas
Soluciones en [[Cripto-Ejercicios-Cuestionarios#C3 · Frecuencias, CVV, cajeros, CCN y contraseñas]]. Enlaza con la [[Cripto-clase04]] (CVV, cajeros) y con el análisis de frecuencias del Tema 2.

## Avisos
- **Cuestionarios C1–C4**: 0,1 puntos cada uno, sin fecha de entrega, intentos ilimitados.
- **Actividades**: **un único intento**, individuales.
- Puntos de cuestionarios y actividades se contabilizan el **03/02/2027** (1.ª convocatoria, entregas hasta las 23:59 del **02/02/2027**) y el **09/06/2027** (2.ª, hasta las 23:59 del **08/06/2027**) *(captura de la plataforma)*.
- Examen: parte práctica con tabla → identificar la técnica; palabras cortas.

## Por ampliar

**Temas**
- [ ] Revisar y completar [[Cripto-Tema-3-Clave-privada]] cuando la profesora explique DES/AES con las diapositivas (`estado: parcial`).
- [ ] Repasar [[CRIPTOGRAFIA_SIMETRICA.pdf]], [[ALGORITMO_DES.pdf]], [[ALGORITMO_TRIPLE_DES.pdf]] y [[ALGORITMO_AES.pdf]].
- [ ] Enlazar con mi nota de Álgebra: [[Aritmética modular]] y [[Cuerpos finitos]] (AES).
- [ ] Ver el vídeo de Computerphile *AES Explained* entero: no he podido abrirlo desde aquí.

**Ejercicios**
- [ ] Rehacer C1, C2 y C3 **sin mirar** y luego con el orden cambiado → [[Cripto-Ejercicios-Cuestionarios]].
- [ ] Hacer los ejercicios XOR/XNOR de la nota de Tema 3.
- [ ] Ejecutar el experimento de **difusión** con Python (en el Tema 3).
- [ ] Pendiente de la sesión 4: nota de [[WriteUp-Enigma.pdf]].

## Enlaces
- [[Cripto-Tema-3-Clave-privada]] · [[HTTPS y certificados]] · [[FIPS 140-2 y CMVP]] · [[Números aleatorios]] · [[Cripto-Ejercicios-Cuestionarios]]
- Anteriores: [[Cripto-clase04]] · [[Cripto-Tema-2-Fundamentos-matematicos]] · [[Alice y Bob]]
- Material: [[140sp2092.pdf]] · [[CRIPTOGRAFIA_SIMETRICA.pdf]] · [[ALGORITMO_AES.pdf]] · [[ALGORITMO_DES.pdf]] · [[ALGORITMO_TRIPLE_DES.pdf]] · [[FUNCIONES_XOR_XNOR.pdf]] · [[NUMEROS_ALEATORIOS.pdf]] · [[PROTOCOLO_TLS.pdf]]

**Cuestionarios y evaluación**
- [dCode: generador de anagramas](https://www.dcode.fr/generador-anagramas)

**Cifrado simétrico**
- [INCIBE: tipos de cifrado](https://www.incibe.es/ciudadania/blog/sabias-que-existen-distintos-tipos-de-cifrado-para-proteger-la-privacidad) · [IBM: cifrado simétrico](https://www.ibm.com/es-es/think/topics/symmetric-encryption)
- [AES: How to Design Secure Encryption](https://www.youtube.com/watch?v=C4ATDMIz5wc) · [AES Explained (Computerphile)](https://www.youtube.com/watch?v=O4xNJsjtN6E) · [Modes of Operation (Computerphile)](https://www.youtube.com/watch?v=Rk0NIQfEXBA) · [Puertas XOR y XNOR](https://www.youtube.com/watch?v=juxv9bK6RQo)

**Certificados y FIPS**
- [Censys](https://platform.censys.io/search?q=cert.fingerprint_sha256%3A+*) · [SSL Labs](https://www.ssllabs.com/ssltest/) · [CMVP #1985](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/1985)

**Aleatorios**
- [El azar es imposible (vídeo)](https://www.youtube.com/watch?v=RzEjqJHW-NU)
