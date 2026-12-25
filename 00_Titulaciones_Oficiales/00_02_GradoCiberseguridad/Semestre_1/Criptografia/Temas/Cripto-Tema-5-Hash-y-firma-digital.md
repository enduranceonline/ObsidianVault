---
asignatura: Criptografía (11GCIB)
tipo: tema
tema: 5
apartado: "5 Otros protocolos y aplicaciones criptográficas"
sesiones: ["[[Cripto-clase07]]"]
material: ["[[ALGORITMO_SHA.pdf]]", "[[CHECKSUM.pdf]]", "[[CRIPTOGRAFIA_ASIMETRICA.pdf]]", "[[estudio-hash-anonimidad.pdf]]"]
estado: adelantado
tags: [criptografia, tema5, hash, sha, md5, firma-digital, checksum, blockchain, contrasenas, rgpd]
---

# Tema 5 · Hash, firma digital y suma de verificación

> [!info] Nota adelantada
> **Estado: adelantado.** Según la Guía docente, el **Tema 5** («Otros protocolos y aplicaciones criptográficas») se imparte el 3 y 10 de diciembre. La profesora introdujo el **hash** en la [[Cripto-clase07]] porque la **firma digital** lo necesita. Esta nota se **completará** cuando se dé el tema.
> Fuentes: [[ALGORITMO_SHA.pdf]], [[CHECKSUM.pdf]], [[CRIPTOGRAFIA_ASIMETRICA.pdf]], el estudio de la AEPD ([[estudio-hash-anonimidad.pdf]]), el artículo de Microsoft sobre *hashing*, el texto de la FNMT sobre firma electrónica y el vídeo de clase ([enlace](https://www.youtube.com/watch?v=NUEOvdZujP0)).
> Lo que no está en el material va marcado **(ampliación)**. La numeración 5.x es provisional.
> Diferencia con otros conceptos → [[Cifrar vs hashear vs codificar]].

## 5.1 Intuición, la huella dactilar de los datos

Un **hash** es la **huella dactilar** de un archivo: pequeña, de tamaño fijo y casi única. No puedes reconstruir a la persona a partir de la huella, pero sí **comprobar** si una persona concreta coincide con ella.

> [!definition] Función hash criptográfica
> Algoritmo que transforma una entrada de **cualquier tamaño** en una salida de **tamaño fijo** (el *hash*, *resumen* o *digest*): $h = H(m)$. Fuente: [[ALGORITMO_SHA.pdf]].
> *Lectura*: da igual que $m$ sea «hola» o una película; $h$ mide siempre lo mismo.

| Símbolo | Lectura |
|---|---|
| $m$ | mensaje o archivo de entrada |
| $H$ | función hash |
| $h = H(m)$ | resumen (hash) de $m$ |

**Ejemplo (MD5, comprobado con Python).**

| Entrada | MD5 |
|---|---|
| `hola` | `4d186321c1a7f0f354b297e8914ab240` |
| `holc` | `52f7b5a9c753ffc7a81a35e95ee932b1` |

![[cripto-c07-md5-hola-holc.png]]
*Propiedad «sensibilidad a cambios mínimos»: cambiar una letra cambia el hash entero.*

### Beneficios (diapositiva de clase)
![[cripto-c07-hash-ventajas.png]]
1. **No revela la longitud** de la entrada.
2. **Ocupa poco**: se guarda y compara una cadena pequeña.
3. **Más eficiente** de procesar que el dato original.

## 5.2 Propiedades

Según [[ALGORITMO_SHA.pdf]], una función hash criptográfica debe cumplir:

| # | Propiedad | En palabras |
|---|---|---|
| 1 | **Determinismo** | La misma entrada da **siempre** el mismo hash. |
| 2 | **Resistencia a la preimagen** | Dado $h$, es inviable hallar $m$ con $H(m)=h$. (**Unidireccional**.) |
| 3 | **Resistencia a la segunda preimagen** | Dado $m_1$, es inviable hallar otro $m_2\neq m_1$ con el mismo hash. |
| 4 | **Resistencia a colisiones** | Es inviable hallar **cualquier** par $m_1\neq m_2$ con $H(m_1)=H(m_2)$. |
| 5 | **Efecto avalancha** *(diapositiva «propiedad 3 de 5»)* | Un cambio mínimo en la entrada cambia **muchísimo** la salida. |

> [!tip] El cambio mínimo es 1 bit
> La profesora lo explicó así: el cambio más pequeño posible en la información es **un bit**; con un hash bueno, ese cambio no es «visible a ojo» en el resultado, sino que se reparte por todo el hash.
> Por ejemplo, el carácter `@` es `01000000` (8 bits = 1 byte). Cambiar un solo bit da otro carácter, y el hash cambia por completo.
> ![[cripto-c07-arroba-8bits.png]]
> **Medido con Python (ampliación):** de `hola` a `holc` (un carácter) cambian **62 de 128 bits** del MD5 y **123 de 256 bits** del SHA-256: **alrededor de la mitad**, que es lo que se espera de un hash ideal.

## 5.3 Colisiones y por qué son inevitables

> [!definition] Colisión
> Dos entradas distintas con el **mismo** hash.

**Principio del palomar.** Hay **infinitas entradas** posibles y un número **finito** de hashes, así que **las colisiones existen**. Lo que importa es que **encontrarlas sea inviable**.

![[cripto-c07-hash-longitud-fija.png]]
*Longitud fija ⇒ número limitado de hashes.*

### ¿Cuántos hashes hay? La cuenta de los bits
Con $n$ bits hay $2^{n}$ valores distintos.

![[cripto-c07-128-bits.png]]

$$2^{128} = 2\times 2\times\cdots\times 2\ \ (128\ \text{veces}) \approx 3{,}4\cdot 10^{38}$$

*Lectura*: cada bit **duplica** el número de combinaciones. Para $n=256$: $2^{256}\approx 1{,}2\cdot 10^{77}$.

| Algoritmo | Bits | Dígitos hexadecimales | Combinaciones $2^n$ |
|---|---|---|---|
| MD5 | 128 | 32 | $\approx 3{,}4\cdot 10^{38}$ |
| SHA-1 | 160 | 40 | $\approx 1{,}5\cdot 10^{48}$ |
| SHA-256 | 256 | 64 | $\approx 1{,}2\cdot 10^{77}$ |

Un dígito hexadecimal son 4 bits; por eso 32 dígitos hex $=128$ bits.

> [!info] La paradoja del cumpleaños *(ampliación)*
> Para hallar **alguna** colisión no hace falta probar $2^{n}$ hashes, sino unos $2^{n/2}$. Por eso un hash de $n$ bits ofrece solo $n/2$ bits de seguridad frente a colisiones: MD5 → $2^{64}\approx 1{,}8\cdot 10^{19}$, ya alcanzable. A más longitud, más difícil.

## 5.4 La familia de algoritmos

```mermaid
timeline
    title Algoritmos hash habituales
    1992 : MD5 (128 bits)
    1993-1995 : SHA-0 y SHA-1 (160 bits)
    2001 : SHA-2 (224/256/384/512)
    2015 : SHA-3 (Keccak)
```

| Algoritmo | Salida | Estado |
|---|---|---|
| **MD5** | 128 bits (32 hex) | **Obsoleto**: se han encontrado colisiones. No usar para seguridad. |
| **SHA-0** | 160 bits | Diseño con fallo; **retirado**. |
| **SHA-1** | 160 bits | Corrige SHA-0 (1995), pero también **obsoleto** (colisión real publicada en 2017, *SHAttered*, *ampliación*). |
| **SHA-2** | 224, 256, 384, 512 bits | **Seguro**. Más combinaciones y más cómputo que MD5. SHA-256 pertenece a esta familia. |
| **SHA-3** | 224, 256, 384, 512 bits | **Seguro**. Basado en **Keccak** (diseño distinto al de SHA-2). Estándar en 2015. |

> [!warning] «Obsoleto» no es lo mismo que «inútil»
> MD5 y SHA-1 siguen sirviendo como **suma de comprobación contra errores accidentales**, pero **no** frente a un atacante que fabrique colisiones. Ver §5.9 y [[Envejecimiento de los algoritmos]].

![[cripto-c07-sha2-familia.png]]
*SHA-2: SHA-224, SHA-256, SHA-384 y SHA-512.*

![[cripto-c07-sha3-familia.png]]
*SHA-3: SHA3-224, SHA3-256, SHA3-384 y SHA3-512.*

### Ejemplo con la palabra «hola» (comprobado con Python)

| Algoritmo | Hash |
|---|---|
| MD5 | `4d186321c1a7f0f354b297e8914ab240` |
| SHA-1 | `99800b85d3383e3a2fb45eb7d0066a4879a9dad0` |
| SHA-256 | `b221d9dbb083a7f33428d7c2a3c3198ae925614d70210e28716ccaa7cd4ddb79` |
| SHA3-256 | `8af13d9244618eee876d0431f3449aa4ff95274ca3e7e5c6541979499f5b85de` |

> [!tip] Comprobarlo en tu equipo
> ```python
> import hashlib
> for alg in ("md5", "sha1", "sha256", "sha3_256"):
>     print(alg, hashlib.new(alg, b"hola").hexdigest())
> ```
> También con **CyberChef** (operaciones *MD5*, *SHA2*, *SHA3*). Cuidado con mayúsculas: `Hola` y `hola` dan hashes distintos. El estudio de la AEPD usa `Hola`: SHA-256 = `E633F4FC79BADEA1DC5DB970CF397C8248BAC47CC3ACF9915BA60B5D76B0E88F` (coincide con el calculado).

## 5.5 Firma digital

### El problema y la solución
Cifrar con asimétrica sirve para la **confidencialidad**. Para **firmar** se invierte el uso de las claves → [[Cripto-Tema-4-Clave-publica]] §4.6. Pero firmar el mensaje entero no es práctico:

![[cripto-c07-firma-digital-hash.png]]
*Si se firma con un algoritmo de cifrado (no con un hash) un archivo de 10 MB, la firma ocupa también unos 10 MB.*

> [!warning] Matiz sobre la diapositiva
> La idea es correcta: la firma sería **tan grande como el dato (o más)** y las operaciones RSA/ECC con datos grandes son muy lentas. Técnicamente RSA no cifra un bloque tan grande de una vez (lo haría por trozos); la conclusión es la misma. Por eso se firma el **hash**, que mide siempre 256 bits (SHA-256), pese a que el archivo sea gigante.

### Proceso (texto de la FNMT, resumido)

```mermaid
sequenceDiagram
    participant A as Ana (firma)
    participant B as Bernardo (verifica)
    Note over A: h = H(mensaje)
    Note over A: firma = cifrar(h, clave PRIVADA de Ana)
    A->>B: mensaje + firma
    Note over B: h' = H(mensaje recibido)
    Note over B: h = descifrar(firma, clave PÚBLICA de Ana)
    Note over B: ¿h = h'? sí → válida
```

| Fase | Qué se hace |
|---|---|
| **Generación de claves** | Ana tiene su par $(K_{pub},K_{priv})$. La pública se publica (certificado). |
| **Firma** | $s = \text{Sign}_{K_{priv}}(H(m))$. Con RSA: $s=H(m)^d \bmod n$. |
| **Verificación** | Bernardo calcula $H(m')$ y comprueba que $\text{Verify}_{K_{pub}}(s)=H(m')$. Con RSA: $s^{e} \bmod n$. |
| **Fundamento** | Solo quien conoce $K_{priv}$ puede producir una $s$ que la pública verifique; el hash fija el contenido. |
| **Seguridad** | Resistencia del hash a colisiones; protección de la clave privada; certificados de confianza. |

**Ejemplo con RSA de juguete** ($n=55$, $e=7$, $d=23$; hash de juguete $h=9$): $s=9^{23} \bmod 55=14$. Bernardo: $14^{7} \bmod 55=9$ ✓. Si alguien cambia el mensaje, $h'\neq 9$ y la firma **no valida**.

> [!definition] Lo que garantiza una firma
> - **Autenticación**: lo firmó el dueño de la clave privada.
> - **Integridad**: el mensaje no se ha modificado.
> - **No repudio**: el firmante no puede negar después haber firmado. (Ver [[Cripto-Tema-1-Introduccion]] §1.4.)
> **No** da confidencialidad: el mensaje va en claro salvo que se cifre aparte.

## 5.6 Aplicaciones del hash

### Contraseñas
Un servicio no debería guardar tu contraseña, sino su **hash**. Al iniciar sesión, calcula el hash de lo que escribes y lo compara.

> [!example] Conexión con la noticia de 1Password
> La profesora lo enlazó con el ataque a 1Password ([[ARTEX y ciberataques asistidos por IA]]): aunque roben datos, lo que se guarda no son las contraseñas en claro.
> **Matiz**: un hash rápido como SHA-256 solo **no basta** para contraseñas. Se debe añadir **sal** (*salt*, valor aleatorio por usuario) y usar funciones **lentas** diseñadas para ello (**bcrypt, scrypt, Argon2**, *ampliación*). Si no, se atacan con **diccionarios** y **tablas arcoíris**.

### Integridad de archivos
Las webs publican el SHA-256 de una descarga. Calculas el tuyo y comparas.

### Blockchain y Bitcoin
- **SHA-256** une cada bloque con el anterior (el hash del bloque anterior va dentro del siguiente) y es el **trabajo** de la **minería** (buscar un hash que cumpla una condición).
- Las **direcciones** de cartera se derivan de la clave pública con hashes (SHA-256 + RIPEMD-160, *ampliación*).
- Las **transacciones** se firman con **ECDSA** → [[Cripto-Tema-4-Clave-publica]] §4.4.

### Firma y certificados
TLS firma el hash de los certificados → [[HTTPS y certificados]].

### Verificación de aplicaciones (Samsung Health Data SDK)
La profesora enseñó la [guía de verificación de apps](https://developer.samsung.com/health/data/guide/app-verification.html): para acceder a los datos de salud, la app debe **verificarse**. Esa guía pide registrar el **nombre de paquete** de la app y la **huella SHA-256 del certificado** con el que se firma.

> [!warning] Matiz
> Lo que se comprueba no es «que la app use SHA-256», sino que la **huella (hash) SHA-256 del certificado de firma** coincide con la registrada. Es el mismo patrón: un hash corto sirve de identificador fiable de algo grande.

### Marketing, correos *hasheados*
![[cripto-c07-roqad-hash-emails.png]]
*Esquema «Secure match» de ROQAD: dos empresas comparan correos **hasheados** para encontrar clientes comunes sin intercambiar los correos.*

Detalle y por qué esto **no es anónimo** → [[Hash y datos personales]].

## 5.7 Suma de verificación (*checksum*)

> [!definition] Checksum
> Valor calculado con un algoritmo sencillo (p. ej. suma módulo un divisor) que se envía junto con los datos para detectar **errores accidentales**. **No es seguridad criptográfica.** Fuente: [[CHECKSUM.pdf]].

![[cripto-c07-checksum-pizarra.png]]

### Ejemplo de la pizarra (verificado)
Divisor $=16$. Datos: $25,\ 11,\ 12,\ 7,\ 13,\ 4$.

1. Suma: $25+11+12+7+13+4=72$.
2. Resto: $72 \bmod 16 = 8$ (porque $72=4\cdot 16+8$). **Checksum = 8.**
3. Se envía: $25\ 11\ 12\ 7\ 13\ 4\ \mathbf{8}$.
4. Llega **$24$** en lugar de $25$: suma $=71$, $71 \bmod 16=7\neq 8$ → **error detectado**.

**Límites:** si llegan $24\ 12\ \ldots$ (un valor baja 1 y otro sube 1) la suma no cambia y el error **pasa desapercibido**. Tampoco protege frente a un atacante: puede modificar los datos y recalcular el checksum.

### ¿Por qué el resto y no la división?
**Pregunta de la profesora:** «¿Recordáis los módulos de RSA, qué ventaja tenían?»

> [!tip] Respuesta
> Las **divisiones dan decimales**, y con decimales aparecen **errores de redondeo**. El **resto** de una división entera **siempre es un entero** y exacto. Por eso la aritmética modular encaja con las máquinas y la criptografía → [[Aritmética modular]].

### El DNI es un checksum
La letra del DNI es el **resto de dividir el número entre 23**, convertido en letra con la tabla `TRWAGMYFPDXBNJZSQVHLCKE`. Ejemplo (comprobado): $12345678 \bmod 23=14$ → posición 14 → **Z**. Ya se vio en [[Cripto-clase02]].

### Diferencias con un hash criptográfico

| | Checksum | Hash criptográfico |
|---|---|---|
| Objetivo | Errores **accidentales** | **Manipulación** deliberada |
| Colisiones | Fáciles de fabricar | Inviables de fabricar |
| Ejemplos | Suma mod 16, dígito de control, CRC | SHA-256, SHA-3 |
| Si hay atacante | Insuficiente | Necesario (y un **MAC/HMAC** si hay clave) |

## 5.8 Números primos, de dónde salen los de RSA
La clase terminó con cómo **comprobar si un número es primo** (RSA necesita primos enormes). Está desarrollado en [[Test de primalidad y Miller-Rabin]].

## 5.9 Seguridad, resumen de ataques
- **Colisiones**: MD5 y SHA-1 rotos. Consecuencia: se pueden fabricar **dos documentos con la misma firma**.
- **Fuerza bruta / diccionario**: sobre entradas pequeñas o predecibles (contraseñas, teléfonos, correos). Defensa: sal, funciones lentas, entradas con más entropía.
- **Tablas arcoíris**: hashes precalculados. Defensa: sal.
- **Cuántica (Grover)**: reduce a la mitad los bits de seguridad de la preimagen; SHA-256 sigue siendo razonable *(ampliación)*.

## Autoevaluación
> [!question] 1. ¿Cuántos bits y dígitos hexadecimales tiene un hash SHA-256?

> [!question] 2. ¿Por qué existen colisiones si el hash es «único»?

> [!question] 3. Calcula el checksum (divisor 16) de $9,\ 14,\ 3,\ 6$.

> [!question] 4. ¿Qué tres cosas garantiza una firma digital y cuál no?

> [!question] 5. ¿Por qué no basta guardar SHA-256(contraseña)?

> [!solution]- Respuestas
> 1. 256 bits = 64 dígitos hex.
> 2. Hay infinitas entradas y finitos hashes (principio del palomar). «Único» es en la práctica, porque encontrar la colisión es inviable.
> 3. $9+14+3+6=32$; $32 \bmod 16=0$ → checksum **0**.
> 4. Autenticación, integridad y no repudio. **No** da confidencialidad.
> 5. Porque es rápido y las contraseñas son predecibles: se prueban millones por segundo. Hay que añadir sal y usar bcrypt/Argon2.

## Enlaces
- [[Cripto-clase07]] · [[Cripto-Tema-4-Clave-publica]] · [[Cripto-Tema-3-Clave-privada]] · [[Cripto-Tema-2-Fundamentos-matematicos]] · [[Cripto-Tema-1-Introduccion]] · [[Cripto-clase02]]
- Conceptos: [[Hash y datos personales]] · [[ARTEX y ciberataques asistidos por IA]] · [[Test de primalidad y Miller-Rabin]] · [[Envejecimiento de los algoritmos]] · [[HTTPS y certificados]] · [[Cifrar vs hashear vs codificar]]
- Álgebra y Lógica: [[Aritmética modular]]
- Material: [[ALGORITMO_SHA.pdf]] · [[CHECKSUM.pdf]] · [[CRIPTOGRAFIA_ASIMETRICA.pdf]] · [[estudio-hash-anonimidad.pdf]]
- Externos: [Vídeo de clase sobre hash](https://www.youtube.com/watch?v=NUEOvdZujP0) · [Vídeo sobre el checksum](https://www.youtube.com/watch?v=RFOGDY2e0mQ) · [Samsung Health Data SDK](https://developer.samsung.com/health/data/guide/app-verification.html)
