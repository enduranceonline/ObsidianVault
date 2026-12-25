---
asignatura: Criptografía (11GCIB)
tipo: clase
sesion: 7
fecha: 2026-11-26
profesor: Amorina González Armayor
email: agonzalezar@professor.universidadviu.com
material: ["[[CRIPTOGRAFIA_ASIMETRICA.pdf]]", "[[PROTOCOLO_DIFFIE_HELLMAN.pdf]]", "[[CRIPTOGRAFIA_CURVA_ELIPTICA.pdf]]", "[[ALGORITMO_SHA.pdf]]", "[[CHECKSUM.pdf]]"]
tema: 4
tags: [criptografia, clase, tema4, asimetrica, diffie-hellman, rsa, curvas-elipticas, hash, firma-digital, checksum, primos, actualidad]
---

# Clase 07 · Clave pública, hash, firma digital y primos

> [!info] Material y fecha
> No hay diapositivas de esta sesión en el proyecto. La nota sale de tus apuntes, las capturas, los textos pegados, los PDF y los enlaces, contrastados con las fichas del proyecto.
> **La fecha (26-11-2026) está deducida**: las noticias que se comentaron son del 24 al 26 de noviembre (El Periódico, 26-11; INCIBE, 24-25 de noviembre). Ojo: la **Guía docente** anota dos sesiones del Tema 4, el **23-11** (sesión 7, 18:00–22:00) y el **26-11** (sesión 8, 20:00–22:00). Tu numeración empieza en la tutoría inicial = 1, así que esta sería la **8.ª de la Guía**. Confirma la fecha y si te falta nota de la sesión del 23-11.

## Qué se vio

### Actualidad
La profesora «se ve con la obligación moral» de volver a arrancar con las **alertas de INCIBE** ([avisos](https://www.incibe.es/incibe-cert/alerta-temprana/avisos)). Detalle, cifras y fuentes → [[ARTEX y ciberataques asistidos por IA]].
- **Avisos INCIBE**: Broadcom (23 vulnerabilidades, crítica), Tenable Enclave Security (21, crítica) e inyección SQL en CabinPaq de Don Hierro (alta).
- **1Password**: ataque a través de la cuenta de GitHub de un empleado. Lo importante (bóvedas) estaba **cifrado**; el atacante no tenía las contraseñas de los usuarios.
- **Academia de la UE (Comisión Europea)** y **ARTEX**: ciberataque asistido por IA. ARTEX es una app de **código abierto que automatiza ciberataques** (**FBI FLASH-20261113-001**).
- **CNI**: **228** ciberataques críticos atajados en lo que va de año, **61** de espionaje.
- **Guía de INCIBE** de ciberataques para usuarios.

### Cifrado asimétrico
Detalle → [[Cripto-Tema-4-Clave-publica]].
- **Dos claves**: **pública** (se reparte) y **privada** (se guarda). Lo que cifra una lo abre la otra de la misma pareja.
- Resuelve el problema de **cómo compartir la clave** del cifrado simétrico. Se usa **junto** con AES (**esquema híbrido**).
- **Funciones unidireccionales**: la analogía de **mezclar pintura** y su versión matemática, $3^{29} \bmod 17 = 12$ (fácil) frente a $3^{?} \bmod 17 = 12$ (difícil).
- **Diffie-Hellman**: acuerdo de una clave sobre un canal público. Vídeo de clase y [artículo](https://ciberseguridad.com/guias/recursos/intercambio-claves-diffie-hellman/) → [[Cripto-Tema-4-Clave-publica]] §4.3.
- **RSA** = estándar de clave pública; **curva elíptica** = alternativa con claves más cortas: ECC de **256 bits ≈ RSA de 3072**; 384 ≈ 7680. Propuesta por **Koblitz y Miller en 1985**. Se usa en **Bitcoin**.
- **Poscuántica en el navegador**: con **F12** → **Seguridad** se ve el algoritmo de una página (**X25519MLKEM768**, algoritmo **poscuántico híbrido**, sobre **TLS 1.3**). Se verá en la **criptografía cuántica** (Tema 6). Artículo de [RedesZone](https://www.redeszone.net/noticias/seguridad/comprobar-navegador-web-soporta-criptografia-poscuantica/).
- Quedaban por explicar **curva elíptica** y **firma digital**: la curva elíptica ya está en el tema; la firma se enlaza con el hash.

> [!warning] Correcciones a lo anotado
> - Las curvas elípticas en **Bitcoin** sirven para **firmar** las transacciones (ECDSA con secp256k1, y Schnorr desde Taproot). **No «encriptan» a los usuarios**: la cadena es pública.
> - **ECC** no cifra datos directamente: se usa para **acordar claves** (ECDH) y **firmar** (ECDSA). El cifrado va con AES.
> - «RSA es el estándar» es cierto en **firmas y certificados**; en el **intercambio de claves de TLS 1.3** ya domina (EC)DHE.

### Hash y firma digital
Detalle → [[Cripto-Tema-5-Hash-y-firma-digital]] (**adelantado**, el tema se da el 3 y 10 de diciembre).
- La **firma digital** (texto de la **FNMT**): Ana calcula el **hash** del mensaje, lo **cifra con su clave privada** y envía mensaje + firma. Bernardo **descifra con la pública**, calcula el hash del mensaje y **compara**. Da **autenticación, integridad y no repudio**.
- **Por qué se firma el hash**: si se firma el mensaje (10 MB) con un algoritmo de cifrado, la **firma pesa lo mismo** que el mensaje.
- **Propiedades del hash**: determinista, unidireccional, resistente a colisiones, **sensibilidad a cambios mínimos** (1 bit es el cambio mínimo; no debe notarse «a ojo»).
- **Colisiones**: hay infinitas entradas y finitos hashes; cuanto **más largo el hash**, más difícil encontrar una.
- **MD5**: 32 dígitos hex = **128 bits** ($2^{128}$ combinaciones). Colisiones encontradas → **obsoleto**.
- **SHA-0** (160 bits, diseño con fallo, obsoleto) → **SHA-1** (160 bits, mejorado, también obsoleto) → **SHA-2** (SHA-224/256/384/512; SHA-256 es de esta familia, **muchas más combinaciones que MD5**) → **SHA-3**.
- **Usos**: **contraseñas** guardadas como hash (enlazado con 1Password), **direcciones de cartera, transacciones y minería** en blockchain, integridad de archivos.
- **Marketing**: correos *hasheados* (ROQAD). El hash **sigue siendo dato personal** (seudonimización, no anonimato) → [[Hash y datos personales]].
- **Samsung Health Data SDK**: verificación de la app mediante la **huella SHA-256** de su certificado.

> [!warning] Matiz sobre Samsung
> La guía de Samsung pide el **nombre de paquete** y la **huella SHA-256 del certificado de firma** de la app. No es que «la app use SHA-256» para sus datos.

### Suma de verificación (*checksum*)
- Ejemplo de pizarra: divisor 16, datos $25,11,12,7,13,4$ → suma $72$ → resto $8$ → se envía $\ldots,4,\mathbf{8}$. Si llega 24 en vez de 25, la suma es 71 y su resto es 7 ≠ 8 → **error detectado**.
- **Pregunta de la profesora**: ¿ventaja de usar módulos? → las divisiones dan **decimales** (errores de redondeo); el **resto es entero** y exacto.
- El **DNI** también es un checksum (el resto de dividir entre 23 da la letra) → [[Cripto-clase02]].
- No es seguridad criptográfica: detecta errores **accidentales**.

### Números primos
Detalle → [[Test de primalidad y Miller-Rabin]].
- Comprobar un primo: **división por tanteo** (43 es primo), **Fermat** ($2^{16}=3855\cdot 17+1$), **exponenciación rápida** y el **test de Miller** (561 no es primo: $561=3\cdot 11\cdot 17$, con $a=100$ como testigo).
- «Is prime with **99,99990463256836 %** de confianza» = $1-2^{-20}$.
- **Densidad**: probabilidad de que un número de $d$ cifras sea primo $\approx 1/(2{,}3\,d)$. Con 1000 cifras, 1 de cada 2300 aproximadamente.
- Vídeo: *How to find massive primes in seconds*.

## Avisos
- **No hay avisos nuevos de evaluación** en tus apuntes. Recuerda la regla de la Guía: portafolio (60 %: 54 % actividades + 6 % autoevaluaciones) y examen (40 %), con **mínimo de 5 en cada parte**; **entrega del portafolio y examen el 02-02-2027**.
- Pendiente si aún no está hecha: la **Actividad 5** → [[Cripto-Ejercicios-Actividad5-Copyright]].
- Próximas sesiones (Guía): **3 y 10 de diciembre**, **Tema 5**; **17 de diciembre y 7 de enero**, **Tema 6** (cuántica).

## Por ampliar

**Temas**
- [[Cripto-Tema-4-Clave-publica]]: ampliar con el **cifrado RSA** con relleno (OAEP), ElGamal y más sobre certificados (la profesora puede darlos en el 3 de diciembre).
- [[Cripto-Tema-5-Hash-y-firma-digital]] (**adelantado**): completar con lo que explique la profesora de **firmas**, **MAC/HMAC** y **protocolos**.
- Revisar [[Cripto-Tema-2-Fundamentos-matematicos]] §2.8 (RSA) a la luz de esta clase.
- Sustituir los marcadores `[[Aritmética modular]]`, `[[Cuerpos finitos]]` y `[[Cifrar vs hashear vs codificar]]` por tus notas de **Álgebra** y por la nota de la sesión 1.

**Ejercicios**
- [ ] Calcular a mano $3^{x} \bmod 17$ para $x=1\ldots 5$ y comprobar la tabla del tema.
- [ ] Hacer un DH con $p=17,\ g=3,\ a=4,\ b=9$ y comprobar con `pow`.
- [ ] Sumar dos puntos de $y^2=x^3-x+1$ (la recta $y=1$) y comprobar que el resultado está en la curva.
- [ ] Calcular el checksum (divisor 16) de un mensaje tuyo y provocar un error.
- [ ] Ejecutar `hashlib` con `hola` y `holc` y contar los bits que cambian.
- [ ] Reproducir el test de Miller con $n=561$, $a=100$ y probar con otras bases (¿cuántas son testigo?).
- [ ] Comprobar el algoritmo de tu navegador con **F12** en dos webs y compararlas.
- [ ] Pendiente de la sesión 4: nota de [[WriteUp-Enigma.pdf]] y resumen de los avisos técnicos de INCIBE-CERT (en parte cubierto en [[ARTEX y ciberataques asistidos por IA]]).

## Enlaces
- [[Cripto-Tema-4-Clave-publica]] · [[Cripto-Tema-5-Hash-y-firma-digital]] · [[ARTEX y ciberataques asistidos por IA]] · [[Hash y datos personales]] · [[Test de primalidad y Miller-Rabin]]
- Anteriores: [[Cripto-clase06]] · [[Cripto-clase05]] · [[Cripto-clase02]] · [[HTTPS y certificados]] · [[Envejecimiento de los algoritmos]]
- Material: [[CRIPTOGRAFIA_ASIMETRICA.pdf]] · [[PROTOCOLO_DIFFIE_HELLMAN.pdf]] · [[ALGORITMO_RSA.pdf]] · [[CRIPTOGRAFIA_CURVA_ELIPTICA.pdf]] · [[ALGORITMO_SHA.pdf]] · [[CHECKSUM.pdf]] · [[261113.pdf]] · [[osi-guia-ciberataques.pdf]] · [[estudio-hash-anonimidad.pdf]]

**Actualidad**
- [INCIBE-CERT, avisos](https://www.incibe.es/incibe-cert/alerta-temprana/avisos) · [FBI FLASH](https://www.ic3.gov/CSA/2026/261113.pdf) · [EFE, ARTEX](https://efe.com/ciencia-y-tecnologia/2026-11-21/artex-ciberataques-inteligencia-artificial-ia-alarma-fbi/) · [Guía INCIBE de ciberataques](https://www.incibe.es/sites/default/files/docs/guia-ciberataques/osi-guia-ciberataques.pdf)

**Asimétrica**
- [IBM](https://www.ibm.com/es-es/think/topics/asymmetric-encryption) · [Diffie-Hellman](https://ciberseguridad.com/guias/recursos/intercambio-claves-diffie-hellman/) · [Vídeo DH](https://www.youtube.com/watch?v=YEBfamv-_do) · [Curvas elípticas (Computerphile)](https://www.youtube.com/watch?v=NF1pwjL9-DE) · [DigiCert ECC](https://www.digicert.com/faq/cryptography/what-is-elliptic-curve-cryptography) · [RedesZone PQC](https://www.redeszone.net/noticias/seguridad/comprobar-navegador-web-soporta-criptografia-poscuantica/)

**Hash y checksum**
- [Vídeo de hash](https://www.youtube.com/watch?v=NUEOvdZujP0) · [Vídeo del checksum](https://www.youtube.com/watch?v=RFOGDY2e0mQ) · [Samsung Health Data SDK](https://developer.samsung.com/health/data/guide/app-verification.html)
