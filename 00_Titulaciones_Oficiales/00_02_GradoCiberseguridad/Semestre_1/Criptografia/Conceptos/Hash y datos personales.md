---
asignatura: Criptografía (11GCIB)
tipo: concepto
origen: "[[Cripto-clase07]]"
tags: [criptografia, conceptos, hash, rgpd, aepd, seudonimizacion, privacidad, marketing]
---

# Hash y datos personales

> [!info] Fuentes
> [[estudio-hash-anonimidad.pdf]]: AEPD, *Introducción al hash como técnica de seudonimización de datos personales* (octubre de 2019, 31 páginas), y el artículo de ROQAD sobre correos *hasheados* (captura de clase). Lo que no está ahí va marcado **(ampliación)**.
> **Aviso**: es un estudio de **2019**; la normativa y la jurisprudencia pueden haber cambiado. Esta nota explica la idea técnica, no es asesoramiento legal.

## Intuición
Dices: «No guardo el correo de mis clientes, solo su hash, así que no tengo datos personales». Es como decir que, si guardas la **huella dactilar** de una persona en lugar de su foto, ya no puedes identificarla. Si alguien tiene una **lista de candidatos** y sus huellas, la encuentra enseguida. Con el hash pasa igual: **no se puede invertir**, pero sí **adivinar y comparar**.

## El caso de marketing, correos *hasheados*
Las empresas cruzan listas de clientes sin intercambiar los correos: cada una **hashea** los suyos y se comparan los hashes (en el sector se les llama *HEM*, *hashed email*). Los hashes iguales indican un cliente común.

![[cripto-c07-roqad-hash-emails.png]]

**El problema con la protección de datos** (lo que planteó la profesora):
1. El **correo** de una persona es un dato personal, y su hash **también lo es**: sigue identificando a esa persona de forma única.
2. Si conoces la **longitud** del hash y de qué trata (correos), puedes **inferir** el contenido: el espacio de posibilidades es limitado (nombres + dominios conocidos).
3. Por tanto, el hash es una buena **medida de seguridad** (higiene), pero se debe **tratar como dato privado**, no como dato anónimo.

## Por qué no es anonimización: el argumento de la AEPD
- El hash es **determinista**: el mismo correo da siempre el mismo hash. Eso lo hace útil como **identificador único**, y precisamente por eso **permite seguir a una persona** entre bases de datos.
- Lo que cuenta no es el **tamaño de los datos**, sino su **entropía** (información real que contienen).

### Ejemplo del estudio, el teléfono móvil
Un teléfono se guarda como 12 símbolos de 1 byte = **96 bits** de datos. Pero la información real es mucho menor, según el estudio:

| Razonamiento | Combinaciones | Bits aprox. |
|---|---|---|
| 11 dígitos numéricos + el «+» | ~2 billones | ~41 |
| Todos son españoles (+34 fijo), 9 dígitos | $10^{9}$ | ~30 |
| Móviles: empiezan por 6 o 7 | $2\cdot 10^{8}$ | ~28 |
| Líneas móviles reales (< 60 M) | $<6\cdot 10^{7}$ | ~26 |
| Si se sabe el operador (< 20 M) | $<2\cdot 10^{7}$ | ~**20** |

*Lectura*: un hash de 64 bits «protege» 96 bits, pero solo hay **20 bits de información**. Un atacante calcula los hashes de **todos** los teléfonos posibles (unos 20 millones: segundos) y los compara.

> [!warning] Con los correos pasa algo parecido
> Los correos suelen seguir patrones (`nombre.apellido@dominio`) y hay **listas filtradas** de correos reales. Probar millones de candidatos es barato. *(ampliación)*

## Qué mejora el hash (y qué no)
Según el estudio y la teoría del tema:

| Medida | Efecto |
|---|---|
| **Sal** (*salt*, aleatoria y por registro) | Evita las **tablas arcoíris** y que dos registros iguales den el mismo hash. |
| **Hash con clave** (HMAC, la clave la guarda solo el responsable) | El atacante no puede calcular hashes sin la clave. Es la técnica más fuerte de las citadas. |
| **Funciones lentas** (Argon2, bcrypt, *ampliación*) | Encarecen la fuerza bruta. |
| **Reducir la información** (agrupar, truncar) | Menos identificable, más colisiones intencionadas. |

Pese a todo, el responsable **sigue tratando datos personales**: la **seudonimización** reduce el riesgo, pero **no** convierte los datos en anónimos. Está recogida en el RGPD como medida de seguridad, no como salida del reglamento.

> [!tip] Idea para recordar
> **Hash = seudónimo, no anonimato.** Si con información adicional (una lista de candidatos, una clave, otra base de datos) se puede volver a identificar, sigue siendo dato personal.

## Conexiones
- Hash, propiedades y algoritmos → [[Cripto-Tema-5-Hash-y-firma-digital]].
- Contraseñas guardadas como hash (y el caso 1Password) → [[ARTEX y ciberataques asistidos por IA]].
- Otras ideas del mismo bloque sobre privacidad: [[IA y confidencialidad de los prompts]].
- Distinción cifrar / hashear / codificar → [[Cifrar vs hashear vs codificar]].

## Enlaces
- [[Cripto-clase07]] · [[Cripto-Tema-5-Hash-y-firma-digital]] · [[ARTEX y ciberataques asistidos por IA]] · [[IA y confidencialidad de los prompts]]
- Material: [[estudio-hash-anonimidad.pdf]] · [[ALGORITMO_SHA.pdf]]
