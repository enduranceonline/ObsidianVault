---
asignatura: Criptografía (11GCIB)
tipo: concepto
origen: "[[Cripto-clase05]]"
tags: [criptografia, conceptos, fips, cmvp, nist, validacion, samsung]
---

# FIPS 140-2 y CMVP

## Intuición
Un algoritmo puede ser perfecto y su **implementación** estar mal hecha. Es como una cerradura buena en una puerta mal instalada. **FIPS 140-2** es la norma de EE. UU. que dice **cómo debe ser un módulo criptográfico** (software o hardware) y el **CMVP** (*Cryptographic Module Validation Program*, de NIST) es el programa que **lo comprueba** y publica un **certificado**.

> [!definition] Palabras clave
> - **Módulo criptográfico**: el conjunto de software/hardware que implementa algoritmos y gestiona claves.
> - **Política de seguridad** (*Security Policy*): documento del fabricante, validado por un laboratorio, que dice qué algoritmos, modos, roles y servicios tiene el módulo → es el PDF [[140sp2092.pdf]].
> - **CAVP**: programa que valida **cada algoritmo** por separado y le da un número de certificado (*Cert #*). *(ampliación: es el programa hermano del CMVP)*.
> - **Modo FIPS**: el módulo solo cumple cuando se opera en él.

## Cómo se lee el certificado #1985 (el de la clase)

| Campo | Valor | Qué significa |
|---|---|---|
| Module Name | Samsung FIPS BC for Mobile Phone and Tablet | «BC» = *Bouncy Castle*, la biblioteca criptográfica (se ve en la política) |
| Standard | **FIPS 140-2** | La norma contra la que se probó |
| Status | **Historical** | **No** debe incluirse en **compras nuevas** de agencias federales; pueden seguir usándolo si valoran el riesgo |
| Historical Reason | RNG SP800-131A Revision 1 Transition | Se retiró porque el **generador de aleatorios** (ANSI X9.31) dejó de estar aprobado |
| Overall Level | **1** | Nivel de seguridad global (1 a 4); 1 es el básico |
| Caveat | «When operated in FIPS mode…» | Solo vale **en modo FIPS**; la fuerza de las claves depende de la **entropía** disponible |
| Level exceptions | EMI/EMC 3 · Design Assurance 3 | Apartados concretos con nivel distinto |
| Module Type | Software | No es hardware |
| Embodiment | Multi-chip standalone | Cómo se «encarna» el módulo |
| Description | Servicios criptográficos a las apps del móvil, para proteger datos **en tránsito** | Para qué sirve |
| Tested configuration | Android 4.0 (Ice Cream Sandwich), Galaxy S3 | Dónde se probó |
| Approved Algorithms | AES, DSA, HMAC, RNG, RSA, SHS, Triple-DES (con números de cert. CAVP) | Lo que se puede usar **en modo aprobado** |
| Other Algorithms | MD2, MD4, MD5, DES, Blowfish, Twofish, RC2/4/5/6, IDEA, ElGamal… | Implementados pero **no aprobados** |
| Validation History | 23-7-2013, inicial, laboratorio atsec | Fecha y laboratorio |

**Para qué sirve (y para qué podríamos usarlo):**
- **Elegir productos**: un organismo (EE. UU.) puede exigir módulos validados. Se busca el certificado y se comprueba **versión, modo, nivel y estado**.
- **Auditar al fabricante**: la política es el documento donde ver **qué algoritmos y qué modos** se usan de verdad.
- **Aprender**: es un ejemplo real de qué cifrados se consideran aprobados y cuáles no (cuestionario C2, P1–P2 → [[Cripto-Ejercicios-Cuestionarios#C2 · Seguridad, FIPS y AES]]).
- **Vale también para tablet**: el nombre dice «Mobile Phone **and Tablet**»; el módulo es el mismo software.

## ¡Ojo! El PDF del proyecto no es el #1985
La política que está en el proyecto, [[140sp2092.pdf]], es la del certificado **#2092**: versión posterior del **mismo módulo**.

| | **#1985** (clase) | **#2092** (PDF del proyecto) |
|---|---|---|
| Versiones software | SBC1.45_1.1 | SBC1.45_2.0 y 2.1 |
| Dispositivos | Galaxy S3 | Galaxy Note II y Galaxy S4 |
| Android | 4.0 (Ice Cream Sandwich) | 4.1 y 4.2 (Jelly Bean) |
| Validación inicial | 23-7-2013 | 26-2-2014 |
| Estado hoy | Historical | Historical (mismo motivo) |

Fuentes: CMVP #1985 (pegado de la clase) y [CMVP #2092](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/2092); política v1.6 de 11-2-2014. La política de **#1985** es `140sp1985.pdf` y **no está** en el proyecto.

## Lo que dice la política (#2092)

**Modo aprobado** ([[140sp2092.pdf]], §2.2):

| Aprobado | Modos / detalles |
|---|---|
| **AES** | ECB, CBC, CFB, OFB; claves de 128, 192, 256 |
| **Triple-DES** | ECB, CBC, CFB, OFB; 2 y 3 claves |
| **SHA** | SHA-1, 224, 256, 384, 512 |
| **HMAC** | con esas SHA |
| **RSA** | claves de 2048 a 4096 bits para firmar; verificación desde 1024 |
| **DSA** | solo verificación (1024 bits) |
| **RNG ANSI X9.31** | para generar claves |

**No aprobados**, no se pueden usar en modo FIPS: **DES**, **RC4**, **Blowfish**, **Twofish**, **IDEA**, RC2/5/6, Camellia, CAST, GOST, TEA, Serpent, Rijndael (esta implementación no validada), etc.

> [!warning] El módulo arranca en modo **no FIPS**
> Según la política, tras los autotests el módulo entra por defecto en **modo no FIPS**; hay que llamar a `setFIPSMode(true)` para pasar al modo FIPS. Tener un móvil con un módulo certificado **no significa** que cada app lo use de forma conforme.

> [!info] Aleatorios y `/dev/random`
> El RNG ANSI X9.31 se **siembra con `/dev/random`**, que recoge **ruido del entorno** (entropía) y bloquea si no hay suficiente. Y hace un **test continuo** para que dos números seguidos no se repitan → [[Números aleatorios]].

> [!info] Transición de las claves (SP 800-131A)
> Desde el **1-1-2014** quedan prohibidas las claves con menos de **112 bits** de seguridad. Por eso RSA de 1024 bits ya no sirve para firmar en modo aprobado.

## Niveles de seguridad *(ampliación)*
1. **Nivel 1**: requisitos básicos, sin exigencias físicas (el de este módulo software).
2. **Nivel 2**: evidencia de manipulación.
3. **Nivel 3**: resistencia a la manipulación y autenticación por identidad.
4. **Nivel 4**: protección frente a ataques ambientales; el más exigente.

## FIPS 140-2 y 140-3
NIST fijó el **21-9-2026** como fecha en la que **todos los certificados FIPS 140-2 pasan a «Historical»** (se sustituyen por FIPS 140-3). Los certificados **no se revocan**: se puede seguir usando en sistemas existentes, pero no en compras nuevas. *(ampliación, fuente NIST)*

## Comprueba que lo has entendido
1. ¿Qué diferencia hay entre que AES esté **aprobado** y que el módulo esté **validado**?
2. ¿Por qué el certificado #1985 es *Historical*?
3. Según la política, ¿se puede usar DES o Blowfish en modo FIPS?

> [!solution]- Respuestas
> 1. Aprobado = el algoritmo está en la lista de NIST; validado = **esa implementación concreta** (versión, plataforma, modo) pasó las pruebas del CMVP.
> 2. Por la transición del **RNG** (SP 800-131A Rev. 1): el generador de aleatorios dejó de estar aprobado.
> 3. No: están en la lista de algoritmos **no aprobados**.

## Enlaces
- [[Cripto-clase05]] · [[Cripto-Tema-3-Clave-privada]] · [[Números aleatorios]] · [[Cripto-Ejercicios-Cuestionarios]]
- Material: [[140sp2092.pdf]]
- [CMVP #1985](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/1985) · [CMVP #2092](https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/2092)
