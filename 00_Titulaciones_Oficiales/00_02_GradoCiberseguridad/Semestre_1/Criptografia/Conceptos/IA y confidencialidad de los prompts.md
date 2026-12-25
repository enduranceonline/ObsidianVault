---
asignatura: Criptografía (11GCIB)
tipo: concepto
origen: "[[Cripto-clase06]]"
tags: [criptografia, conceptos, ia, privacidad, prompts, e2ee]
---

# IA y confidencialidad de los prompts

## Intuición
Escribir un prompt a un chatbot es como **dar una carta abierta a un traductor**: la envías en un sobre cerrado (cifrado en tránsito), pero el traductor **tiene que abrirla para leerla** y poder responder. El sobre protege del cartero, **no del traductor**.

## Qué está cifrado y qué no

| Tramo | ¿Cifrado? | Protege de |
|---|---|---|
| Tu dispositivo → servidor del servicio | **Sí**, con TLS ([[HTTPS y certificados]]) | Quien espía la red |
| Disco del servidor (*at rest*) | **Sí**, normalmente | Quien roba un disco |
| **Dentro** del modelo, al calcular la respuesta | **No**: el texto debe estar en claro | **No protege** del proveedor |
| Historial guardado, registros, revisión humana | Depende de la política del servicio | Depende |

> [!definition] Cifrado de extremo a extremo (E2EE)
> Solo los **extremos** (emisor y receptor) pueden leer el mensaje. En un chat entre dos personas, uno de los extremos es la otra persona. En un asistente de IA, **el otro extremo es el propio servicio**, que sí lee el mensaje. Por eso el E2EE, tal como lo conocemos, **no encaja** con un asistente que responde ([Beesensible](https://beesensible.eu/resources/blog/encryption-does-not-protect-your-prompt/)).

Esto responde a la pregunta de la profesora: «¿creéis que los prompts están encriptados?» → **en el camino, sí; en el procesamiento, no**.

## Alternativas (más allá de la clase, *ampliación*)
- **Cifrado homomórfico**: permite calcular sobre datos cifrados, pero hoy es **demasiado lento** para modelos grandes.
- **Entornos de ejecución seguros** (*enclaves*): protegen el procesamiento del propio operador de la máquina, pero **no son E2EE**: te fías del hardware y del fabricante.
- **Modelo local**: lo que escribes no sale de tu equipo.

## Riesgos que salieron en clase

| Riesgo | Ejemplo | Idea clave |
|---|---|---|
| El prompt puede ser **prueba legal** | Caso de patentes ([vídeo](https://www.youtube.com/watch?v=qIgGMWH8O9c)); el NYT contra OpenAI | **No** hay secreto profesional como con tu abogado |
| La IA **memoriza** y puede soltar datos | Ataque de repetición de «poem» ([WIRED](https://www.wired.com/story/chatgpt-poem-forever-security-roundup/)) | Lo que entra al entrenamiento puede salir |
| Los **agentes** con acceso a tus datos | Texto de Access Now: *Artificial Insecurity* | Un agente con datos privados, contenido no fiable y capacidad de enviar datos fuera forma la «**tríada letal**» (inyección de prompts) |
| Escaneo en el dispositivo (*client-side scanning*) | Mismo texto | Rompe en la práctica el E2EE |
| Gobernanza de datos | [IBM: AI Is Exposing Your Data](https://www.youtube.com/watch?v=kyJ1vd7yEPc) | Saber **qué datos** usa la IA, de **dónde** vienen (linaje) y quién puede verlos |

![[cripto-c06-ibm-datos-ia.png]]
![[cripto-c06-ibm-linaje.png]]

> [!warning] Matiz
> Que un proveedor diga «no entrenamos con tus datos» **no** equivale a «no los leemos ni los guardamos». Es lo que enfrenta a las dos noticias de OpenAI y Emerald Book de [[Cripto-clase06]].

> [!tip] Buenas prácticas
> - No pegues **contraseñas, claves, datos personales o secretos de empresa** en un chat.
> - Revisa si el servicio guarda el historial y cómo se desactiva.
> - Si una idea es **patentable**, no la desarrolles en abierto con IA sin mirar antes los criterios de la oficina de patentes.
> - Para estudiar: indica **cómo quieres la respuesta** («10 preguntas tipo examen sobre el cifrado César»).

## Comprueba que lo has entendido
1. ¿Por qué un asistente de IA no puede ofrecer E2EE «de verdad»?
2. ¿Por qué un prompt no está protegido como una conversación con tu abogado?

> [!solution]- Respuestas
> 1. Porque el servicio es **uno de los extremos**: necesita leer el texto en claro para generar la respuesta.
> 2. Porque la confidencialidad abogado-cliente cubre la **comunicación con el abogado**, no lo que escribes a una empresa de IA, que puede ser requerido en un proceso.

## Enlaces
- [[Cripto-clase06]] · [[Cripto-Tema-3-Clave-privada]] · [[HTTPS y certificados]] · [[Alice y Bob]]
- [[Cripto-Ejercicios-Actividad5-Copyright]]
- [Beesensible](https://beesensible.eu/resources/blog/encryption-does-not-protect-your-prompt/) · [IBM](https://www.youtube.com/watch?v=kyJ1vd7yEPc)
