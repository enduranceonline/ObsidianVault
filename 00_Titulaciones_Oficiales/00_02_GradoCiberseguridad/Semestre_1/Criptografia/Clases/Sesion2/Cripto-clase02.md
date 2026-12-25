---
asignatura: Criptografía (11GCIB)
tipo: clase
sesion: 2
fecha: 2026-10-22
profesor: Amorina González Armayor
email: agonzalezar@professor.universidadviu.com
material: "[[SESION_02.pdf]]"
tema: 1
tags: [criptografia, clase, tema1]
---

# Clase 02 · Introducción a la criptografía

## Qué se vio

- **Contexto profesional: Reglamento de Máquinas.** Enlace para quien trabaje en el sector. La criptografía cobra cada vez más importancia en la seguridad de las máquinas conectadas (ver [[#Reglamento de Máquinas]]).
- **Técnicas de ocultación vs modificación del mensaje.** Siguiendo las diapositivas: ocultar que el mensaje existe (persianas; ejemplo de la serie *Elementary*) o modificarlo → [[Cripto-Tema-1-Introduccion#1.1 ¿Por qué surge?|T1 §1.1]]
- **Esteganografía** en todas sus variantes, situando cada una en su momento histórico:
  - Tablillas de cera, cabeza rapada, tinta invisible, huevo.
  - Acróstico de *La Celestina* (primeras letras de cada verso).
  - Textiles: exposición *Hiding in the Light*. Por analogía, ropa con estampados que engañan a las cámaras de vigilancia.
  - Microfilm y microficha, cuya ventaja es el **tamaño**.
  - **Constelación EURion** en los billetes.
  
  → [[Cripto-Tema-1-Introduccion#1.2 Esteganografía|T1 §1.2]]
- **Esteganografía digital** en JPEG: bloques de **8×8**, **coeficientes DCT**, cambio de los bits menos significativos que pasa por ruido. **JSteg** y su detección estadística. La IA acelera encontrar los patrones → [[Cripto-Tema-1-Introduccion#En imágenes JPEG, coeficientes DCT y JSteg|T1, JPEG]]
- **Mensajes subliminales**: Freud, CIA, prohibición, estudios de 1996 y 2006 → [[Cripto-Tema-1-Introduccion#Mensajes subliminales|T1, subliminales]]
- **Criptografía**: texto legible + cifrado → **criptograma** → [[Cripto-Tema-1-Introduccion#1.3 Criptografía, vocabulario básico|T1 §1.3]]
- **Objetivos**: **confidencialidad**, **integridad** (*checksum*, dígito de control del DNI), **autenticidad**, **disponibilidad** y **no repudio** (en origen y en destino) → [[Cripto-Tema-1-Introduccion#1.4 Objetivos de la criptografía (servicios de seguridad)|T1 §1.4]]
- **Criptología** = criptografía + **criptoanálisis** (lo practica el **criptoanalista**) → [[Cripto-Tema-1-Introduccion#1.5 Criptología, criptografía y criptoanálisis|T1 §1.5]]
- **Técnicas**: transposición (**anagramas** y webs para generarlos; importa el idioma), **regla del riel** y **sustitución** → [[Cripto-Tema-1-Introduccion#1.6 Técnicas clásicas, transposición y sustitución|T1 §1.6]]
- **Cifrar vs codificar**: codificar cambia el formato y el código es público; cifrar protege la confidencialidad. Morse, Braille, señales y códigos de barras son **códigos**, no cifrados → [[Cripto-Tema-1-Introduccion#1.7 Cifrar no es codificar|T1 §1.7]] · [[Cifrar vs hashear vs codificar]]
- **Códigos QR**: Masahiro Hara, versiones (máximo 177×177, ~3 KB), franjas de temporización y de formato, bits de modo, riesgo de fraude → [[Cripto-Tema-1-Introduccion#Códigos QR|T1, QR]]

### Reglamento de Máquinas

| Pieza | Qué es |
|---|---|
| **Reglamento (UE) 2023/1230** | Sustituye a la Directiva 2006/42/CE de máquinas. Es **obligatorio desde el 20 de enero de 2027** |
| **EN 50742** (*Seguridad de las máquinas. Protección contra la corrupción*) | Norma de ciberseguridad para máquinas: protege hardware, software, datos e interfaces (incluido el acceso remoto) frente a manipulaciones que anulen sus funciones de seguridad. Desarrolla el requisito de **protección contra la corrupción** del reglamento (anexo III, 1.1.9). En AENOR figura como proyecto (PNE-prEN 50742:2025) |

> [!warning] Matiz sobre «norma que vino a partir de una directiva»
> El origen inmediato es un **reglamento**, no una directiva. El Reglamento 2023/1230 **sustituye** a la antigua directiva de máquinas. La diferencia importa: una directiva obliga a cada país a trasponerla con su propia ley, mientras que un reglamento se aplica **directamente** en toda la UE. La norma EN 50742 es la herramienta técnica para demostrar que se cumple un requisito de ese reglamento.

## Avisos

- **Sesión 3: habrá un cuestionario para el examen.**
- **Portafolio** (60 %: actividades 54 % + autoevaluaciones 6 %) y **examen** (40 %). Hace falta **un 5 en cada parte** para hacer media *(guía docente)*.
- **Fechas límite**, 1.ª convocatoria: portafolio el **02/02/2027 a las 23:59**; examen el **02/02/2027 de 20:00 a 22:00**. 2.ª convocatoria: **08/06/2027**, mismos horarios. Las entregas fuera de plazo no se corrigen *(guía docente)*.
- El examen online tiene **proctoring** (supervisión remota) *(guía docente)*.
- **Uso de IA** en actividades: permitido, pero con un apartado **«Declaración del uso de IA»** en cada entrega *(guía docente; matiza lo apuntado en la [[S01 - Tutoría inicial|S01]])*.

## Por ampliar

**Temas**
- [x] Integrar estos apuntes en [[Cripto-Tema-1-Introduccion]].
- [ ] Comprobar en Hernández Encinas (2016) la tabla de sustitución (g/k e i/m parecen tener el mismo símbolo) → [[Cripto-Tema-1-Introduccion#Sustitución|posible errata]].
- [ ] Conectar el *checksum* con las funciones hash del Tema 5 ([[ALGORITMO_SHA.pdf]]).

**Ejercicios**
- No hay hoja de ejercicios para esta sesión.
- [ ] Practicar regla del riel y sustitución con CyberChef (*Rail Fence Cipher Decode*, *Substitute*).
- [ ] Probar a ocultar y extraer un texto en una imagen con una herramienta de esteganografía (por ejemplo, *steghide*) y comparar el original con el resultado.

## Enlaces

**Tema y conceptos**
- [[Cripto-Tema-1-Introduccion]] · [[Cifrar vs hashear vs codificar]] · [[S01 - Tutoría inicial]]
- Material: [[SESION_02.pdf]] · [[LA_CRIPTOGRAFIA.pdf]] · [[ESTEGANOGRAFIA.pdf]] · [[CHECKSUM.pdf]] · [[CODIGO_ASCII.pdf]]

**Reglamento de Máquinas**
- [TÜV SÜD: mayores retos en la aplicación del Reglamento de Máquinas](https://www.tuvsud.com/es-es/centro-recursos/articulos-de-opinion/mayores-retos-aplicacion-reglamento-maquinas)
- [AENOR: UNE PNE-prEN 50742:2025](https://tienda.aenor.com/p/norma-une-pne-pren-50742-2025-p0063110)
- [Ministerio de Industria: Reglamento (UE) 2023/1230](https://industria.gob.es/Calidad-Industrial/seguridadindustrial/productosindustriales/Seguridad-Maquinas/Paginas/reglamento-ue-20131230.aspx)
- [Bureau Veritas: webinar Reglamento de Máquinas 2027](https://www.bureauveritas.es/recursos/webinars/reglamento-maquinas-2027) (ya celebrado)

**Esteganografía**
- [RAE: esteganografía](https://dle.rae.es/esteganograf%C3%ADa?m=form)
- [El poema acróstico (escritores.org)](https://www.escritores.org/recursos-para-escritores/recursos-2/articulos-de-interes/23879-el-poema-acrostico)
- [Early evidence of steganography (GeeksforGeeks)](https://www.geeksforgeeks.org/computer-networks/early-evidence-of-steganography/)
- [Hiding in the Light (Textile Arts Center)](https://textileartscenter.com/feature/hiding-in-the-light/)
- [Vídeo: esteganografía digital](https://www.youtube.com/watch?v=TWEXCYQKyDc)
- [Vídeo: ¿qué son los mensajes subliminales?](https://www.youtube.com/watch?v=m7m6Mq00mc4)
- [Short: microfilm](https://www.youtube.com/shorts/Z5KnEw4MsYU) · [Microfiche Overview For Digitization Beginners](https://www.youtube.com/watch?v=dTu1xowfFZQ)
- [BBC: los códigos secretos de los billetes británicos](https://www.bbc.com/future/article/20150624-the-secret-codes-of-british-banknotes)

**Objetivos de la criptografía**
- [Vídeo: What is Checksum?](https://www.youtube.com/watch?v=WaPwqazon9Q)
- [Interior: cálculo del dígito de control del NIF/NIE](https://www.interior.gob.es/opencms/es/servicios-al-ciudadano/tramites-y-gestiones/dni/calculo-del-digito-de-control-del-nif-nie/)
- [Revista AENOR: normas de ciberseguridad en español](https://revista.aenor.com/392/normas-de-ciberseguridad-en-espanol.html)
- [FNMT: qué significa no repudio o irrenunciabilidad](https://www.sede.fnmt.gob.es/preguntas-frecuentes/otras-preguntas/-/asset_publisher/1RphW9IeUoAH/content/1034-que-significa-no-repudio-o-irrenunciabilidad-)

**Técnicas y códigos**
- Anagramas: [Anagramador](https://www.anagramador.com/anagramas/anagramador) · [Shuffle letters](https://onlinetools.com/random/shuffle-letters) · [Word descrambler](https://wordfinder.yourdictionary.com/word-descrambler/)
- Morse: [traductor](https://www.gspau.es/traductor-morse/) · [BBC Bitesize](https://www.bbc.co.uk/bitesize/articles/z4bm9ty#z9gxkhv)
- Braille: [Ciencia Cognitiva](https://www.cienciacognitiva.org/?p=1857)
- Señales: [DGT, señales más falladas](https://revista.dgt.es/es/noticias/nacional/2020/07JULIO/0728Senales-mas-falladas.shtml) · [Transportes, señales de peligro marítimas](https://www.transportes.gob.es/marina-mercante/nautica-de-recreo/normas-de-seguridad-y-recomendaciones/sen%CC%83ales-de-peligro)
- Códigos de barras y QR: [AECOC, tipos de códigos de barras](https://www.aecoc.es/web-blog/tipos-codigos-barras/) · [Vídeo: construí un código QR con mis propias manos](https://www.youtube.com/watch?v=4XTkiudd-_E)
