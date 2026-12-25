---
asignatura: Criptografía (11GCIB)
tipo: concepto
origen: "[[Cripto-clase05]]"
tags: [criptografia, conceptos, https, tls, certificados, handshake]
---

# HTTPS y certificados

## Intuición
- **HTTP** es una **postal**: el cartero (la red) puede leerla.
- **HTTPS** es una **carta lacrada**: dentro del mismo sobre HTTP, pero cifrado con **TLS**.
- El **certificado** es el **carné** del servidor: dice «soy `incibe.es`» y lo firma una autoridad que el navegador ya conoce.

## HTTP frente a HTTPS

| | HTTP | HTTPS |
|---|---|---|
| Datos | **Texto plano**, legibles para quien capture el tráfico | **Cifrados** con TLS |
| Autenticación del servidor | No | Sí, con el certificado |
| Integridad | No | Sí (códigos de autenticación) |
| URL | `http://…` | `https://…` |

> [!warning] Qué hacer
> Comprueba que las webs donde metes datos (contraseñas, tarjetas) usan **HTTPS**. Pero un candado **no** dice que la web sea de fiar: solo que la conexión va cifrada y que el certificado es válido para ese dominio.

## El saludo (*handshake*)
Pasos simplificados, según [[PROTOCOLO_TLS.pdf]] y las fuentes de la clase:

```mermaid
sequenceDiagram
    participant N as Navegador (cliente)
    participant S as Servidor
    N->>S: Hola: versiones y algoritmos que admito
    S->>N: Elijo versión y algoritmos, y envío mi certificado (con mi clave pública)
    N->>N: Verifico el certificado (CA de confianza, dominio, fechas)
    N->>S: Acordamos un secreto (asimétrico: RSA o Diffie-Hellman)
    Note over N,S: Ambos derivan la misma clave de sesión simétrica
    N->>S: Datos cifrados con la clave simétrica
    S->>N: Datos cifrados con la clave simétrica
```

**Idea clave:** lo lento (asimétrico) se usa **solo al principio**; lo rápido (simétrico) para **todos los datos** → [[Cripto-Tema-3-Clave-privada#3.1 Tipos de cifrado, simétrico y asimétrico]].

> [!warning] Corrección a INCIBE
> INCIBE dice que en HTTPS «una clave pública y una privada se emplean para encriptar los datos». Es una simplificación: **los datos van con la clave simétrica de sesión**. Y el servidor no envía «solo la clave pública»: envía su **certificado**, que **contiene** la clave pública y está **firmado por una CA**.

### La suite de la captura de DevTools
La pestaña **Security** de las herramientas de desarrollo de incibe.es mostró:

`TLS 1.2, ECDHE_RSA with P-384, and AES_256_GCM`

| Trozo | Qué es | Papel |
|---|---|---|
| **TLS 1.2** | Versión del protocolo | Sucesor de SSL; la 1.3 es la más moderna ([[PROTOCOLO_TLS.pdf]]) |
| **ECDHE** | Diffie-Hellman con curvas elípticas, con claves **efímeras** | **Acordar** la clave de sesión *(ampliación: da «secreto hacia adelante»)* |
| **RSA** | Firma con la clave del certificado | **Autenticar** al servidor |
| **P-384** | Curva elíptica usada | Parámetros del ECDHE |
| **AES_256_GCM** | AES con clave de 256 bits en modo **GCM** | **Cifrar y autenticar** los datos |

Relaciona: RSA → [[Cripto-Tema-2-Fundamentos-matematicos]]; AES y modos → [[Cripto-Tema-3-Clave-privada]].

## SSL y TLS
**SSL** es el protocolo antiguo; **TLS** es su sucesor y lo que se usa hoy. Se sigue diciendo «certificado SSL» por costumbre. Las versiones TLS 1.0 y 1.1 están obsoletas ([[PROTOCOLO_TLS.pdf]]).

## Cómo ver si una página es segura
Aparte de ver `https://`, hay cuatro comprobaciones (todas con la web de INCIBE en clase).

### 1) Candado → certificado
Clic en el icono junto a la URL → **Connection is secure** → *Show connection details* → ver certificado.

![[cripto-c05-incibe-candado.png]]

### 2) Qué dice cada campo del certificado

![[cripto-c05-certificado.png]]

| Campo | Valor visto | Qué significa |
|---|---|---|
| **Issued To** · Common Name (CN) | `incibe.es` | El dominio para el que vale |
| Organization (O) | S.M.E. Instituto Nacional de Ciberseguridad de España M.P., S.A. | Quién es el titular (un certificado **EV** valida a la organización) |
| **Issued By** · CN | `Sectigo Public Server Authentication CA EV R36` | La **autoridad de certificación (CA)** que lo firma |
| Organization | Sectigo Limited | Empresa de la CA |
| **Validity Period** | 9-6-2026 → 10-12-2026 (hora local) | Fechas en las que vale |
| **SHA-256 Fingerprint · Certificate** | `1c47f81f…75f6e4e2` | **Huella**: hash SHA-256 de todo el certificado |
| **Public Key** (huella) | `40f87a09…b7b10041` | Hash de la clave pública del certificado |

**Huella (*fingerprint*).** Es un **hash** (no se cifra ni se codifica → [[Cifrar vs hashear vs codificar]]). SHA-256 produce 256 bits = **64 cifras hexadecimales**; la huella del certificado tiene 64 ✓. Sirve para **identificar** un certificado sin dudas: si cambia un solo bit, cambia la huella.

> [!example] Comprobación cruzada de la huella de la clave pública
> SSL Labs muestra el *Pin SHA256* de la clave en **base64**: `QPh6CTVVlvSedtgTLoRuM+IZZrQEJN86VzqqFLexAEE=`. Decodificado a hexadecimal da `40f87a09355596f49e76d8132e846e33e21966b40424df3a573aaa14b7b10041`: es la **misma huella** que muestra el navegador, escrita en otra base. *(Comprobado con Python.)*

> [!example] Comprobación de las fechas
> El visor del navegador (hora local, UTC+2 en junio) muestra «9 junio 2026, 2:00:00 AM» y SSL Labs (UTC) «09 Jun 2026 00:00:00»: son la misma hora. Igual el final: «10 dic 12:59:59 AM» local (UTC+1) = 00:59:59 = «09 Dec 23:59:59 UTC» + 1 h ✓.

> [!info] Hoy
> Ese certificado caducaba el 9-12-2026. Hoy (21-12-2026) la web habrá renovado el suyo; la captura es un ejemplo de la clase.

### 3) Censys
Buscador de certificados y equipos de Internet. Se busca por huella: `cert.fingerprint_sha256:"1c47f8…"`.

![[cripto-c05-censys.png]]

Resultado: **1 certificado**, *Browser Trust: Trusted*, válido del 9-6 al 10-12-2026, emisor Sectigo, nombres `incibe.es` y `www.incibe.es`. Etiquetas: `ct` (aparece en logs de transparencia), `ev` (validación extendida), `ever-trusted`, `google-ct`, `leaf` (certificado final, no de CA), `trusted`, `unexpired`.

### 4) SSL Labs
[ssllabs.com/ssltest](https://www.ssllabs.com/ssltest/): analiza la **configuración TLS** del servidor y da una nota. En la captura:

![[cripto-c05-ssllabs.png]]

| Dato | Valor | Lectura |
|---|---|---|
| Key | **RSA 2048 bits**, $e = 65537$ | Clave pública del certificado (como en [[Cripto-Tema-2-Fundamentos-matematicos]], pero con $e$ y $n$ enormes) |
| Signature algorithm | **SHA256withRSA** | La CA calcula SHA-256 del certificado y lo **firma con su clave RSA** |
| Extended Validation | Sí | Se verificó la organización |
| Certificate Transparency | Sí | Registrado en logs públicos |
| Revocation | CRL, OCSP → *Good (not revoked)* | Se puede comprobar si lo han revocado |
| DNS CAA | Sí | El dominio lista qué CA pueden emitir certificados |
| Avisos amarillos | Sin **TLS 1.3**; sin intercambio de claves **post-cuántico (PQC)** | Mejoras pendientes. Relaciona con **Shor** y RSA → [[Cripto-Tema-2-Fundamentos-matematicos]] |

### 5) Herramientas del navegador
Pestaña **Security** (*This page is secure (valid HTTPS)*): certificado válido, conexión (la suite de arriba) y recursos todos servidos de forma segura.

![[cripto-c05-devtools-seguridad.png]]

## Comprueba que lo has entendido
1. ¿Qué dos cosas garantiza un certificado válido y cuál **no** garantiza?
2. ¿Por qué la huella no es «cifrar el certificado»?
3. En `ECDHE_RSA … AES_256_GCM`, ¿qué parte autentica, cuál acuerda la clave y cuál cifra?

> [!solution]- Respuestas
> 1. Garantiza que la **clave pertenece a ese dominio** (firmada por una CA de confianza) y que está **vigente**; la conexión va cifrada. **No** garantiza que la web sea honesta o no sea phishing.
> 2. Porque un **hash** no se revierte y no hay clave: es una **huella** de longitud fija, no un cifrado.
> 3. RSA autentica, ECDHE acuerda la clave de sesión, AES-256-GCM cifra los datos.

## Enlaces
- [[Cripto-clase05]] · [[Cripto-Tema-3-Clave-privada]] · [[Cripto-Tema-2-Fundamentos-matematicos]] · [[Cifrar vs hashear vs codificar]]
- Material: [[PROTOCOLO_TLS.pdf]] · [[CRIPTOGRAFIA_ASIMETRICA.pdf]]
- [INCIBE: tipos de cifrado (10-07-2019)](https://www.incibe.es/ciudadania/blog/sabias-que-existen-distintos-tipos-de-cifrado-para-proteger-la-privacidad) · [Censys](https://platform.censys.io) · [SSL Labs](https://www.ssllabs.com/ssltest/)
