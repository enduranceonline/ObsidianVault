---
asignatura: Criptografía (11GCIB)
tipo: concepto
origen: "[[Cripto-clase04]]"
tags: [criptografia, conceptos, alice-bob, notacion]
---

# Alice y Bob

En criptografía, en vez de decir «el emisor A envía un mensaje al receptor B», se usan **personajes con nombre**. Cada nombre indica un **papel**: quién envía, quién escucha, quién ataca. La profesora los irá usando en los ejercicios.

## Origen

- Antes se hablaba de «A» y «B». Ron Rivest usó por primera vez **Alice** y **Bob** en el artículo de 1978 que presentaba **RSA** (con Adi Shamir y Leonard Adleman), para explicar el escenario de comunicación de forma más clara ([Wikipedia](https://es.wikipedia.org/wiki/Alice_y_Bob); [Alice & Bob](https://alice-bob.com/blog/who-are-alice-and-bob-the-story-behind-our-name/)).
- Los físicos cuánticos los adoptaron después para el reparto cuántico de claves (BB84, Tema 6).
- **Alice & Bob**, la empresa francesa de computación cuántica de la noticia de clase, se llama así en homenaje a esta tradición. El «&» la distingue de los personajes ([[Cripto-Tema-2-Fundamentos-matematicos#La amenaza cuántica, el algoritmo de Shor|T2, Shor]]).

## Elenco

| Personaje | Papel | Tipo |
|---|---|---|
| **Alice** | Quien normalmente envía el mensaje | Participante |
| **Bob** | Quien normalmente lo recibe | Participante |
| **Carol / Charlie** | Tercer participante | Participante |
| **Dave** | Cuarto participante | Participante |
| **Eve** (Eva) | Espía (*eavesdropper*): **escucha** pero no modifica | Atacante **pasivo** |
| **Mallory** (o Trudy) | Atacante malicioso: **modifica, sustituye o reenvía** mensajes; el hombre en el medio | Atacante **activo** |
| **Oscar** | Oponente, como Mallory pero no necesariamente malicioso | Atacante |
| **Chuck** | Tercer participante, normalmente malintencionado | Atacante |
| **Craig** | Ladrón de contraseñas | Atacante |
| **Sybil** | Controla muchas identidades falsas (ataque Sybil) | Atacante |
| **Trent** | **Árbitro de confianza**: tercera parte neutral (por ejemplo, una autoridad de certificación) | Confianza |
| **Faythe** | Intermediario de confianza que guarda claves o secretos | Confianza |
| **Walter** | Guardián que vigila la comunicación | Otros |
| **Wendy** | Denunciante interna (*whistleblower*) | Otros |
| **Peggy** | Quien **demuestra** algo (*prover*) | Pruebas de conocimiento cero |
| **Victor** | Quien lo **verifica** (*verifier*) | Pruebas de conocimiento cero |

Fuente del elenco: [Wikipedia, Alice y Bob](https://es.wikipedia.org/wiki/Alice_y_Bob).

> [!tip] Truco para recordarlos
> Muchos nombres empiezan por la letra de su papel en inglés: **E**ve = *eavesdropper*, **M**allory = *malicious*, **T**rent = *trusted*, **P**eggy = *prover*, **V**ictor = *verifier*, **W**alter = *warden*.

## Cómo encaja con lo visto

| Escenario | Quién | Servicio que se rompe ([[Cripto-Tema-1-Introduccion#1.4 Objetivos de la criptografía (servicios de seguridad)\|T1 §1.4]]) | Defensa |
|---|---|---|---|
| Eve lee el mensaje de Alice a Bob | Pasivo | Confidencialidad | Cifrado |
| Mallory cambia el importe de una transferencia | Activo | Integridad | Hash, MAC, firma |
| Mallory se hace pasar por Bob | Activo | Autenticidad | Firma, certificados emitidos por Trent |
| Mallory graba la señal de la llave del coche y la reenvía | Activo | Autenticidad | Códigos variables ([[Llaves de coche y Flipper Zero]]) |

> [!example] RSA con personajes
> Bob genera sus claves y publica el candado $(e, n)$. Alice cifra con él y envía el criptograma. Eve lo ve pasar, pero sin la llave privada $d$ de Bob no puede descifrarlo ([[Cripto-Tema-2-Fundamentos-matematicos#2.8 La matemática de RSA|T2 §2.8]]).

## Enlaces

- [[Cripto-clase04]] · [[Cripto-Tema-2-Fundamentos-matematicos]] · [[Cripto-Tema-1-Introduccion]]
- [Wikipedia: Alice y Bob](https://es.wikipedia.org/wiki/Alice_y_Bob)
- [Alice & Bob: la historia detrás del nombre](https://alice-bob.com/blog/who-are-alice-and-bob-the-story-behind-our-name/)
