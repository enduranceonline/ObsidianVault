---
asignatura: Criptografía (11GCIB)
tipo: ejercicios
tema: 2
sesion: "[[Cripto-clase04]]"
material: "[[ROSICRUCIAN.jpg]]"
tags: [criptografia, ejercicios, tema2, rosicrucian, pigpen, vigenere, ctf]
---

# Ejercicio · Reto Rosicrucian + Vigenère

## Enunciado

Reto propuesto en la [[Cripto-clase04|sesión 4]]: descifrar el mensaje de la imagen. Primero hay que pasar los símbolos a letras con el **descifrador Rosicrucian** y después aplicar el **cifrado de Vigenère**.

![[cripto-ej-rosicrucian.jpg]]

Teoría: [[Cripto-Tema-2-Fundamentos-matematicos#2.10 Rosicrucian, sustitución con símbolos|T2 §2.10, Rosicrucian]] y [[Cripto-Tema-2-Fundamentos-matematicos#2.9 Cifrado de Vigenère|T2 §2.9, Vigenère]].

## Resolución razonada

El reto tiene **dos capas**, y se deshacen en orden inverso al que se pusieron:

```mermaid
flowchart LR
  A["Texto claro"] -->|"1. Vigenère (con clave)"| B["Texto cifrado en letras"]
  B -->|"2. Rosicrucian (rejilla pública)"| C["Imagen con símbolos"]
  C -->|"deshacer 2: leer símbolos"| B
  B -->|"deshacer 1: restar la clave"| A
```

La primera capa (Rosicrucian) es pública: cualquiera con la rejilla la lee. La seguridad real está en la segunda, que necesita la **clave**.

### Paso 1. Leer los símbolos

Rejilla (la misma de [[Cripto-Tema-2-Fundamentos-matematicos#2.10 Rosicrucian, sustitución con símbolos|T2 §2.10]]):

| | Izquierda | Centro | Derecha |
|---|---|---|---|
| **Arriba** | ABC (`┘`) | DEF (`⊔`) | GHI (`└`) |
| **Medio** | JKL (`⊐`) | MNO (`□`) | PQR (`⊏`) |
| **Abajo** | STU (`┐`) | VWX (`⊓`) | YZ (`┌`) |

Para cada símbolo: **forma → celda**, **punto → letra** (izquierda 1.ª, centro 2.ª, derecha 3.ª).

> [!tip]- Pista 1
> El primer símbolo es un cuadrado cerrado con el punto en el centro. ¿Qué celda es y qué letra le toca?

> [!tip]- Pista 2
> La primera fila completa es `N O Q P G O S U`. Comprueba tú la segunda.

> [!solution]- Solución del paso 1
> | Fila | Símbolos (forma, punto) | Letras |
> |---|---|---|
> | 1 | □ c · □ d · ⊏ c · ⊏ i · └ i · □ d · ┐ i · ┐ d | N O Q P G O S U |
> | 2 | ┌ d · ┌ d · ⊓ c · ⊐ c · ⊔ d · □ d · □ c · └ d | Z Z W K F O N I |
> | 3 | ⊓ d · ⊏ d · ┐ d · ┘ i · ┘ d · ┐ d · └ i · ⊐ d | X R U A C U G L |
> | 4 | ⊏ i · ┘ i · ⊐ d · □ d · ⊏ i | P A L O P |
>
> (i = izquierda, c = centro, d = derecha)
>
> Texto intermedio: **NOQPGOSUZZWKFONIXRUACUGLPALOP** (29 letras). No se lee: falta la capa de Vigenère.

### Paso 2. Deshacer Vigenère

$$M_i = (C_i - K_{i \bmod m}) \bmod 26$$

Aquí se usa el alfabeto **inglés** ($N = 26$), el mismo de la rejilla.

> [!tip]- Pista 3
> Sin clave no se puede descifrar directamente. Con 29 letras hay muy pocas repeticiones, así que el método de Kasiski no sirve. Toca hacer lo del vídeo de John Hammond: **fuerza bruta con un diccionario de palabras como claves**, quedándose con el resultado que tenga sentido en español.

> [!tip]- Pista 4
> Piensa en el contexto de los retos de INCIBE de la asignatura: un instituto y su periódico, «El noticiero». La clave es una palabra de 7 letras relacionada con eso.

> [!solution]- Clave
> **COLEGIO**

> [!solution]- Solución del paso 2
> Clave repetida: `COLEGIOCOLEGIOCOLEGIOCOLEGIOC`
>
> Las primeras letras, a mano:
>
> | $C$ | N | O | Q | P | G | O | S | U |
> |---|---|---|---|---|---|---|---|---|
> | Valor | 13 | 14 | 16 | 15 | 6 | 14 | 18 | 20 |
> | Clave | C (2) | O (14) | L (11) | E (4) | G (6) | I (8) | O (14) | C (2) |
> | Resta mod 26 | 11 | 0 | 5 | 11 | 0 | 6 | 4 | 18 |
> | $M$ | **L** | **A** | **F** | **L** | **A** | **G** | **E** | **S** |
>
> Mensaje completo: **LA FLAG ES LOS EX ALUMNOS OS SALUDAN**

> [!warning] Detalle de la rejilla
> En este reto, el símbolo `┌` (última celda) con el punto a la **derecha** es la **Z**. Con la clave correcta, las posiciones 9 y 10 dan «LO» solo si se leen como Z Z. Si las lees como Y Y, sale «KN» y el mensaje se rompe ahí.

### Comprobación en Python

```python
A = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
c = "NOQPGOSUZZWKFONIXRUACUGLPALOP"
k = "COLEGIO"
print(''.join(A[(A.index(x) - A.index(k[i % len(k)])) % 26] for i, x in enumerate(c)))
# LAFLAGESLOSEXALUMNOSOSSALUDAN
```

> [!info] Cómo encontré la clave
> Probé como clave cada palabra de una lista de unas 40 000 palabras frecuentes (librería `wordfreq` de Python). Para cada una, descifré y puntué el resultado según cuántas palabras reales del español contenía. «COLEGIO» quedó la primera con mucha ventaja. Es la misma idea que el vídeo de John Hammond.

## Ampliación

> [!question] ¿Por qué el reto usa dos capas?
> > [!solution]- Respuesta
> > El Rosicrucian solo **oculta la forma** (es una codificación con rejilla pública). Vigenère aporta el **secreto** (la clave). Por sí solo, cualquiera de los dos se rompe fácil: el primero con la rejilla, el segundo con frecuencias si el texto es largo. Juntos obligan a identificar las dos técnicas, que es el objetivo didáctico del reto.

> [!question] Si el mensaje fuera mucho más largo, ¿cómo atacarías el Vigenère sin diccionario?
> > [!solution]- Respuesta
> > Con Kasiski: buscar trozos repetidos, medir sus distancias y calcular el mcd para obtener la longitud de la clave. Después, separar el texto en tantos grupos como letras tenga la clave y romper cada grupo como un César con análisis de frecuencias.

## Enlaces

- Teoría: [[Cripto-Tema-2-Fundamentos-matematicos]]
- Clase: [[Cripto-clase04]]
- Material: [[ROSICRUCIAN.jpg]] · [[CIFRADO_VIGENERE.pdf]]
- Vídeo: [Brute-forcing Vigenère Cipher, John Hammond](https://www.youtube.com/watch?v=jSUfz67w-ZA)
