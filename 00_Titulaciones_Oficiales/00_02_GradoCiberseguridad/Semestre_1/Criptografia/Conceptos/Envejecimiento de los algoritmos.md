---
asignatura: Criptografía (11GCIB)
tipo: concepto
origen: "[[Cripto-clase06]]"
tags: [criptografia, conceptos, vernam, cuantica, envejecimiento]
---

# Envejecimiento de los algoritmos

## Intuición
Una cerradura se queda vieja porque las **ganzúas mejoran**. Un algoritmo criptográfico también: mejoran los **ordenadores** y los **ataques**. Lo que hoy tarda millones de años, mañana puede tardar menos.

## Ideas del artículo de Telefónica Tech
Fuente: [Criptografía eterna](https://telefonicatech.com/blog/criptografia-eterna-como-cifrar-datos-hasta-final-tiempos) (4-2-2020).
- La potencia de cálculo crece, así que las **claves de hoy** pueden quedar cortas.
- Solo hay un cifrado con seguridad **demostrablemente perfecta**: **Vernam** ([[Cripto-Tema-3-Clave-privada#3.7 Cifrado de flujo, Vernam y ChaCha20]]), pero necesita una clave **tan larga como el mensaje** y de un solo uso.
- La computación cuántica amenaza la criptografía de clave pública ([[Cripto-clase04]]).

> [!warning] Matices y erratas del artículo
> - Dice que DES se aprobó en **1976** y AES lo sustituyó en **2002**. El manual da **1977** para DES y **2001** para AES ([[CRIPTOGRAFIA_SIMETRICA.pdf]]). *(Posible diferencia de criterio: 2002 es la entrada en vigor de AES.)*
> - Afirma que el cifrado Vernam «nunca se utiliza»: es **exagerado**; se usa en casos muy puntuales y existe interés en generarlo con aleatoriedad cuántica *(ampliación)*.
> - Una «2n» del texto es seguramente $2^n$ con el superíndice perdido al copiar.
> - Sobre el efecto cuántico *(ampliación)*: el algoritmo de **Shor** rompe RSA y la criptografía de curvas elípticas; el de **Grover** reduce a la **mitad** los bits efectivos de una clave simétrica (AES-256 sigue siendo robusto).

## Ejemplo numérico
Una clave de 128 bits tiene $2^{128}\approx3{,}4\cdot10^{38}$ posibilidades; una de 256 bits, $2^{256}\approx1{,}2\cdot10^{77}$. Con Grover, 256 bits dejan unos $2^{128}$ pasos efectivos: sigue siendo inviable.

## Enlaces
- [[Cripto-clase06]] · [[Cripto-Tema-3-Clave-privada]] · [[Números aleatorios]]
