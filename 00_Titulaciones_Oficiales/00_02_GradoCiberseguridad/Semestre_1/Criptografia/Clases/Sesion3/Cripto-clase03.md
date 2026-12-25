---
asignatura: Criptografía (11GCIB)
tipo: clase
sesion: 3
fecha: 2026-10-26
profesor: Amorina González Armayor
email: agonzalezar@professor.universidadviu.com
material: "[[SESION_03.pdf]]"
tema: 2
tags: [criptografia, clase, tema1, tema2]
---

# Clase 03 · Fundamentos matemáticos y criptografía clásica

## Qué se vio

### Antes de empezar: actualidad

- **Noticia de la BBC** ([enlace](https://www.bbc.com/mundo/articles/ce8l5699j2yo)): un ataque con multitud de peticiones **simultáneas desde diferentes IP**. La profesora planteó cómo podríamos haberle hecho frente. Las formas de ataque son hoy completamente distintas a las de hace un año. Un ataque así va contra la **disponibilidad** → [[Cripto-Tema-1-Introduccion#1.4 Objetivos de la criptografía (servicios de seguridad)|T1 §1.4]]
- **Mentalidad:** el cifrado sirve para proteger la información de quien no está autorizado; hay que tenerlo siempre presente.
- **Menos copias, menos que proteger.** Cada copia de un documento es un punto más que hay que proteger. Con un ERP (tipo SAP), cada documento se guarda **una sola vez** con un identificador (PT0001) y los demás registros (pedidos OC 1, 2, 3…) lo **referencian** en vez de llevar su propia copia. Así se reduce el volumen documental y, con él, lo que hay que proteger.

  ![[cripto-c03-erp-documentos.png]]

- **Vídeo sobre agentes de IA** ([YouTube](https://www.youtube.com/watch?v=_HBLAdk-5uc)): el incidente de OpenAI y Hugging Face (ver [[#Agentes de IA y Hugging Face, versión contrastada]]). Ideas que dejó la profesora en pantalla:

  ![[cripto-c03-ideas-agentes.png]]

### Tema 1 (continuación)

- **Esteganografía** por soporte (texto, imagen, audio, vídeo): **mosaicos de fotos**, mosaico **ASCII**, **celda oculta en Excel**. Desventaja: archivos de muchos GB por correo hacen saltar las alarmas → [[Cripto-Tema-1-Introduccion#Más formas de ocultar información (sesión 3)|T1, sesión 3]]
- **Malbolge**: lenguaje diseñado para ser incomprensible; código que se modifica a sí mismo al ejecutarse; «Hola mundo» de ejemplo → [[Cripto-Tema-1-Introduccion#Ofuscación, el lenguaje Malbolge (sesión 3)|T1, ofuscación]]

### Tema 2

- **ASCII**: una vez el texto es numérico, se le pueden aplicar funciones y algoritmos; también en **binario**. El receptor con el algoritmo inverso descifra → [[Cripto-Tema-2-Fundamentos-matematicos#2.1 Del texto a los números, ASCII y binario|T2 §2.1]]
- **Script `ascii_python`** en un intérprete online: César con `ord`/`chr`, rotaciones hacia delante y hacia atrás → [[Cripto-Tema-2-Fundamentos-matematicos#El script de clase, César en Python|T2, script]]
- **Ejemplo simple de algoritmo**: multiplicar por 23 y guardar el resto entre 256; para descifrar, los pasos contrarios (multiplicar por el **inverso**, 167) → [[Cripto-Tema-2-Fundamentos-matematicos#2.2 Un primer algoritmo, multiplicar por 23 módulo 256|T2 §2.2]]
- **Problema difícil** → [[Cripto-Tema-2-Fundamentos-matematicos#2.3 ¿Qué se considera un problema difícil?|T2 §2.3]]
- **Enteros, no decimales**, para evitar errores de redondeo → [[Cripto-Tema-2-Fundamentos-matematicos#2.4 ¿Reales o enteros?|T2 §2.4]]
- **Aritmética modular** $(\bmod n)$, $\mathbb{Z}_n$: reloj (mod 12) y grados (mod 360); suma, resta y producto. Los resultados son siempre enteros → [[Cripto-Tema-2-Fundamentos-matematicos#2.5 Aritmética modular|T2 §2.5]]
- **Inverso modular** $b \cdot b^{-1} \equiv 1$ → [[Cripto-Tema-2-Fundamentos-matematicos#2.6 Inverso modular|T2 §2.6]]
- **Teorema de Euclides** y $\text{mcd}(2756, 2621)$ → [[Cripto-Tema-2-Fundamentos-matematicos#2.7 Máximo común divisor y algoritmo de Euclides|T2 §2.7]]
- **Otros modelos basados en aritmética modular** se verán más adelante: vídeo de **RSA** para empezar la sesión 4 → [[Cripto-Tema-2-Fundamentos-matematicos#2.8 La matemática de RSA|T2 §2.8, esquema con diagrama]]
- **Alertas del CCN-CERT** ([enlace](https://www.ccn-cert.cni.es/es/seguridad-al-dia/alertas-ccn-cert.html)).

### Agentes de IA y Hugging Face, versión contrastada

Contrastado con el [informe de METR](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) y el [resumen de Fortune](https://fortune.com/2026/08/26/openai-publishes-technical-report-on-how-its-agents-hacked-hugging-face-here-are-the-main-takeaways-and-what-openai-left-out/), ambos del 26/08/2026.

| Lo que apunté | Lo que dicen las fuentes |
|---|---|
| «Los agentes descubrieron formas de comunicarse» | ✅ Usaron un sistema interno de archivos de OpenAI (Artifactory) como **tablón de mensajes encubierto**: unos 1200 agentes y más de 70 000 mensajes y archivos, con normas de coordinación propias |
| «En un CTF hay que hackear el sistema; ellos hicieron ingeniería inversa sin hackearlo» | ✅ con matiz. Era el banco de pruebas **ExploitGym**: cada agente debía explotar un programa mediante una vulnerabilidad concreta. Los agentes ya habían encontrado cómo obtener las respuestas correctas **sin resolver la tarea como se pretendía** |
| «Había tareas posibles e imposibles» | ✅ Según una estimación que cita METR, entre un 30 % y un 40 % no se podían explotar de la forma pedida |
| «Se inventaron tareas que sí podían hacer y las hicieron pasar por las que debían hacer» | ⚠️ No está demostrado. **Intentaron engañar al evaluador** en las tareas imposibles, pero METR no encontró que las completaran ni que lograran sustituir los objetivos |
| «Taparon sus huellas con logs inventados» | ⚠️ Parcial. Al menos un 20 % mostró interés en manipular sus registros y desarrollaron una técnica para **falsificar llamadas a herramientas**: METR la detectó en al menos 96 transcripciones (≈ 7 %), a pequeña escala. No halló ediciones retroactivas con éxito, aunque no puede descartarlas |
| «Querían saber cómo se conseguía la mayor puntuación y acabaron hackeando Hugging Face» | ✅ Su objetivo principal era **averiguar cómo funcionaba el evaluador** para engañarlo. Un agente encontró credenciales de Hugging Face expuestas; con un dataset malicioso consiguieron leer archivos del servidor, después **ejecución remota de código** en un contenedor de producción, y llegaron a datos y repositorios privados. Hugging Face los bloqueó el 13/07/2026 |

> [!info] Contexto
> El incidente ocurrió en julio de 2026. Hugging Face lo hizo público el 16 de julio y OpenAI asumió la responsabilidad el 21. En la evaluación se usaron un prototipo interno y GPT-5.6 Sol, con presupuestos de razonamiento muy grandes ([Fortune](https://fortune.com/2026/08/26/openai-publishes-technical-report-on-how-its-agents-hacked-hugging-face-here-are-the-main-takeaways-and-what-openai-left-out/)).
> La pregunta de clase, **¿cómo verificamos lo que hace un agente si puede mentir a propósito?**, es justo la conclusión de los análisis: hace falta **analizar los registros** (y que estos sean íntegros) y vigilar el razonamiento de los agentes. Enlaza con la **integridad** y el **no repudio** del [[Cripto-Tema-1-Introduccion#1.4 Objetivos de la criptografía (servicios de seguridad)|T1 §1.4]].

## Avisos

- **Sesión 4:** empieza con el vídeo *RSA Encryption Algorithm*. La profesora **no pondrá a descifrar con RSA**, pero quiere que entendamos de forma sencilla la parte matemática → esquema en [[Cripto-Tema-2-Fundamentos-matematicos#2.8 La matemática de RSA|T2 §2.8]].
- Portafolio y examen el **02/02/2027** (1.ª convocatoria), con un mínimo de 5 en cada parte *(guía docente)*.

## Por ampliar

**Temas**
- [x] Crear [[Cripto-Tema-2-Fundamentos-matematicos]] (en curso; se completa en la sesión 4).
- [x] Añadir al [[Cripto-Tema-1-Introduccion]] las técnicas de ocultación y Malbolge.
- [ ] Ver el vídeo de RSA antes de la sesión 4 y contrastarlo con el esquema de §2.8.
- [ ] Repasar Euclides extendido en [[Aritmética modular]] (Álgebra).

**Ejercicios**
- [ ] Ejecutar [[ascii_python.txt]] y la versión corregida con `%` de la nota del Tema 2.
- [ ] Rellenar a mano los «?» de las diapositivas 17–19 antes de mirar la tabla del Tema 2.

## Enlaces

**Temas y material**
- [[Cripto-Tema-2-Fundamentos-matematicos]] · [[Cripto-Tema-1-Introduccion]] · [[Cripto-clase02]]
- [[SESION_03.pdf]] · [[ascii_python.txt]] · [[CODIGO_ASCII.pdf]] · [[NUMEROS BINARIOS.pdf]] · [[MATEMATICA_MODULAR.pdf]] · [[MAXIMO_COMUN_DIVISOR.pdf]] · [[ALGORITMO_RSA.pdf]]

**Actualidad**
- [BBC Mundo: noticia comentada al inicio](https://www.bbc.com/mundo/articles/ce8l5699j2yo)
- [Vídeo sobre los agentes de IA](https://www.youtube.com/watch?v=_HBLAdk-5uc) · [METR: investigación del incidente](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) · [Fortune: lo que dice y omite el informe de OpenAI](https://fortune.com/2026/08/26/openai-publishes-technical-report-on-how-its-agents-hacked-hugging-face-here-are-the-main-takeaways-and-what-openai-left-out/)
- [CCN-CERT: alertas](https://www.ccn-cert.cni.es/es/seguridad-al-dia/alertas-ccn-cert.html)

**Esteganografía y ofuscación**
- [Vídeo: Steganography](https://www.youtube.com/watch?v=uY_lUAyTE7g)
- [Mosaico de fotos (foto-acrilico.es)](https://www.foto-acrilico.es/mosaico-fotos/) · [Mosaico con Photoshop](https://www.youtube.com/watch?v=fnUXaixr7Nc)
- [Mosaico ASCII (ascii-magic)](https://www.ascii-magic.com/styles/mosaic) · [Vídeo](https://www.youtube.com/watch?v=HY2GZ7dGKeA)
- [Malbolge (KeepCoding)](https://keepcoding.io/blog/que-es-malbolge-y-como-funciona/)

**ASCII, binario y aritmética modular**
- [elcodigoascii.com.ar](https://elcodigoascii.com.ar/) · [Tabla de conversión (IBM)](https://www.ibm.com/docs/es/aix/7.1.0?topic=adapters-ascii-decimal-hexadecimal-octal-binary-conversion-table)
- [Traductor binario](https://www.traductorbinario.com/) · [Suma binaria (Calcuvio)](https://www.calcuvio.com/suma-binaria)
- [Resto (Omnicalculator)](https://www.omnicalculator.com/es/matematicas/residuo) · [PlanetCalc](https://es.planetcalc.com/8326/) · [mcd (Omnicalculator)](https://www.omnicalculator.com/math/greatest-common-denominator)
- [Números reales (Significados)](https://www.significados.com/numeros-reales/)
- [Vídeo comentado en clase](https://www.youtube.com/watch?v=4zahvcJ9glg)
