---
asignatura: Criptografía (11GCIB)
tipo: clase
sesion: 6
fecha: 2026-11-19
profesor: Amorina González Armayor
email: agonzalezar@professor.universidadviu.com
material: "[[Cripto-Ejercicios-Actividad5-Copyright]]"
tema: 3
tags: [criptografia, clase, tema3, cifrado-flujo, vernam, chacha20, actualidad, copyright, ia, prompts]
---

# Clase 06 · Cifrado de flujo, IA, copyright y actualidad

> [!info] Material y fecha
> No hay diapositivas de esta sesión en el proyecto. La nota sale de tus apuntes, las capturas, los textos pegados y los enlaces, contrastados con las fuentes que se citan.
> **La fecha (19-11-2026) está deducida**: es jueves, el artículo de Euronews sobre el ciberataque a la Comisión es del 19-11 y el de copyright habla de «este jueves y viernes». Confírmala.

## Qué se vio

### Actividad 5 · debate sobre copyright e IA
Detalle y borrador del PDF → [[Cripto-Ejercicios-Actividad5-Copyright]].
- **Dos intentos**.
- Entrega: **PDF de máximo 1 página** con tu opinión, **ventajas y desventajas** y los **enlaces** a las fuentes.
- Puede ser **privada** (solo la lee la profesora) o **compartida** en la sección **DEBATES**. Para que sea **anónima**, no hay que poner el nombre en el texto. Tú has decidido **no** hacerla anónima.
- **−0,1 puntos por cada falta** de ortografía o gramática. **Máximo 0,5**. Pasa por **SafeAssign**: más de un **20 % de copia → 0 puntos**.
- Pregunta del debate: ¿la IA debe usar todo el material de la red para entrenarse, o debe **pagar** el que tiene derechos de autor?

### Actualidad

**Ciberataque a la Comisión Europea** ([Euronews, 19-11-2026](https://es.euronews.com/2026/11/19/la-comision-europea-sufre-un-gran-ciberataque-y-se-desconoce-si-hubo-filtracion-de-datos)). Un ataque «grande» dejó **Sysper** (la plataforma interna de RR. HH.) inaccesible varios días; el seguro médico **JSIS** seguía caído el jueves. **No se sabe** si hubo filtración (nombres, salarios, direcciones…). Lo investiga **CERT-EU**. No se ha identificado al atacante.

**Alertas de INCIBE.** Salieron más avisos con **software** y también de **hardware** (criptografía en el procesamiento de los procesadores). «Hay de todo para elegir… no hay informáticos aburridos.»

> [!todo] Sin verificar
> No he podido ver cuáles eran los avisos concretos. Si quieres, pega los títulos de la página de [avisos de INCIBE-CERT](https://www.incibe.es/incibe-cert/alerta-temprana/avisos) y los resumo.

**«Be Ready» y las 72 horas.** La profesora comentó la campaña británica para que los hogares aguanten **72 horas** sin luz, agua ni comunicaciones. Es un conjunto de problemas **a la vez**: conflictos geopolíticos, inflación, ciberataques, clima.

![[cripto-c06-bbc-be-ready.png]]

- [BBC: por qué se dijo al Reino Unido que fuera «honesto» sobre las amenazas](https://www.youtube.com/watch?v=P-mXmigU7pw) (captura).
- La campaña pide a los hogares de Inglaterra y Gales poder valerse solos 72 horas ([Al Jazeera, 14-11-2026](https://www.aljazeera.com/features/2026/11/14/paranoid-or-practical-britains-be-ready-citizen)).
- La **Estrategia de la Unión de Preparación** de la Comisión Europea (**marzo de 2025**) recomienda lo mismo: poder arreglárselas solos **al menos 72 horas**.

**El fallo de Microsoft (12-13 de noviembre).** Un cambio de código que Microsoft metió en **julio** no se activó hasta noviembre. [Vídeo de la clase](https://www.youtube.com/watch?v=TAvuKsr62oE).
- Cronología: Outlook, Exchange Online, Teams y Copilot cayeron durante **casi 24 horas** (12 y 13 de noviembre) y Downdetector registró cerca de **130 000** reportes ([TweakTown](https://tweaktown.com/news/114887/microsoft-invokes-code-red-after-global-outlook-and-microsoft-365-outage/index.html)).
- Causa: un **defecto latente** en una actualización de los servidores pasarela, que saltó con **mucha carga** y **menos capacidad** de la habitual ([Office Watch](https://office-watch.com/?p=78199), [ABC11](https://abc11.com/story/microsoft-identifies-issues-leading-global-outlook-outage/20044647/)). Microsoft dijo que **no** hubo actividad maliciosa.
- Solución: **volver al código anterior** y reiniciar los servidores por lotes.
- La reflexión de la profesora: si Microsoft se equivoca así, **qué les queda a las empresas pequeñas**.

> [!warning] Matiz a mis apuntes
> Anoté que «las pruebas se hicieron con otros servidores y con los oficiales surgieron problemas». Según Microsoft, el cambio **sí pasó el despliegue por fases** y funcionó más de tres meses; el fallo solo apareció con una **combinación de carga alta y servidores nuevos con muchos núcleos**. Es decir, no fue «no probar», sino una **condición que las pruebas no cubrieron**.

### Copyright e IA
- Noticia de la clase: [Alemania y otros 10 países piden nuevas normas de copyright frente a la IA](https://es.euronews.com/2026/11/17/alemania-10-paises-ue-piden-nuevas-normas-copyright-inteligencia-artificial) (Euronews, 17-11-2026).
  - Firmantes: **Alemania, España, Polonia, Austria, Chipre, Croacia, Dinamarca, Estonia, Portugal, Eslovaquia y Eslovenia**. Piden a la Comisión una **propuesta legislativa** antes de la reunión de ministros de Cultura (jueves y viernes).
  - **Tecnológicas**: limitar el acceso a obras protegidas dejaría a Europa más rezagada que EE. UU. y China. **Industrias creativas**: es un **robo masivo**.
  - La UE ya tiene la **Directiva de derechos de autor**, que deja a los creadores **excluir** sus obras del entrenamiento (*opt-out*); piden que sea **más fácil de aplicar**.
  - La Comisión prevé un paquete legislativo (transformación digital, simplificación y derechos de autor) para el **segundo trimestre de 2027**.
  - La profesora cree que acabará habiendo una **solución intermedia**.
- Slide de la profesora: ejemplo del **New York Times**, con acceso «**queriendo**» y «**sin querer**».

![[cripto-c06-nyt-diagrama.png]]

> [!example] Lectura de la diapositiva *(interpretación mía)*
> - Entrar a la web **sin pagar** → noticias **bloqueadas**.
> - Entrar **pagando** la suscripción → acceso a las noticias.
> - **API** → captura datos de la web.
> «Queriendo» sería usar el chatbot para saltarse el muro de pago; «sin querer», que el contenido haya acabado dentro del modelo al entrenarlo. Es el argumento del NYT contra OpenAI.

- **Thomson Reuters contra Ross.** La captura de JD Supra muestra que el tribunal consideró que Ross infringió **2 243** notas de Westlaw.

![[cripto-c06-ross-headnotes.png]]

  - El **29-9-2026** el Tribunal de Apelaciones del 3.er Circuito **confirmó**: entrenar una IA **competidora** con los resúmenes de Westlaw **no es uso legítimo** (*fair use*) ([Akin Gump](https://www.akingump.com/en/insights/ai-law-and-regulation-tracker/third-circuit-finds-ai-training-use-of-westlaw-headnotes-is-not-fair-use-thomson-reuters-enterprise-centre-gmbh-v-ross-intelligence-inc)).
  - Es la **primera** sentencia de apelación federal sobre este asunto, pero se trata de una IA **no generativa**; los casos de IA generativa siguen en primera instancia ([Ballard Spahr](https://www.ballardspahr.com/insights/alerts-and-articles/2026/10/third-circuit-addresses-fair-use-in-ai-training-but-leaves-generative-ai-questions-unresolved)).
  - Ross dice que recurrirá al Tribunal Supremo ([Courthouse News](https://courthousenews.com/articles/ai-training-of-copyrighted-material-not-fair-use-third-circuit)).
  - [Vídeo «GRAN fallo sobre derechos de autor de IA»](https://www.youtube.com/watch?v=SJCw54PUdXg): *no he podido abrirlo*; por la captura, parece tratar de este caso.
- **Patentes** ([vídeo](https://www.youtube.com/watch?v=qIgGMWH8O9c) · [artículo sobre patentar con IA](https://eurekate.es/patentar-creaciones-inteligencia-artificial/)).
  - Los criterios de patentabilidad **cambian en cada país** (oficinas, descripciones de lo que se puede o no).
  - En el caso del vídeo, quienes disputan la patente usaron IA para redactarla y **esos prompts pueden pedirse en el juicio**. **No** quedan cubiertos por la confidencialidad abogado-cliente.
  - Si desarrollas una app con IA, mira **antes** los criterios de la oficina de patentes. Si no, te podrían pedir los prompts, como hace el NYT con OpenAI.

### Dos noticias opuestas (había que explicarlas)
| | [OpenAI: «solución de Navier-Stokes»](https://openai.com/es-ES/index/navier-stokes-solution/) | [Emerald Book: opinión del 11-9-2026](https://emeraldbook.org/news/sep-1126-3/) |
|---|---|---|
| Qué dice | El **8-9-2026** OpenAI afirma que un sistema interno de agentes encontró una prueba (con formalización en **Lean**) de que un fluido puede desarrollar una **singularidad** en tiempo finito: resolvería el problema del milenio | Usa ese anuncio para **acusar**: el matemático Tristan Buckmaster dice que su trabajo no publicado, compartido con la herramienta Codex **con el entrenamiento desactivado**, pudo contribuir |
| Tono | Triunfo de la IA | Alarma por la **privacidad** de lo que metes en un chat |
| Verificación | La página enlaza la formalización, pero **no menciona revisión independiente** ni aceptación del Instituto Clay | Es una **opinión basada en acusaciones**; no he podido confirmarlas |

> [!tip] Cómo explicarlo
> Misma noticia, dos lecturas: «la IA hace ciencia» frente a «la IA se alimenta de lo que le das aunque digas que no». Conecta con el debate de copyright y con el de confidencialidad de abajo. **Ninguna de las dos está contrastada de forma independiente**.

### ¿Están cifrados los prompts?
Pregunta de la profesora. Desarrollado en [[IA y confidencialidad de los prompts]].
- **Una parte sí**: viajan por **TLS** y se guardan cifrados en disco.
- Pero para que la IA **procese** el texto, el servicio lo tiene que **descifrar**. El modelo no puede calcular sobre datos cifrados.
- Lecturas: [Beesensible: por qué el cifrado no protege tu prompt](https://beesensible.eu/resources/blog/encryption-does-not-protect-your-prompt/) y el artículo de Access Now *Artificial Insecurity: how AI tools compromise confidentiality* *(texto pegado; no tengo el enlace exacto)*.
- Vídeo de IBM [«AI Is Exposing Your Data»](https://www.youtube.com/watch?v=kyJ1vd7yEPc) (Jeff Crume).

![[cripto-c06-ibm-datos-ia.png]]
![[cripto-c06-ibm-linaje.png]]

### Vídeos sobre IA, terapia y datos
- [«AI therapy is a TERRIBLE idea»](https://www.youtube.com/watch?v=ARIt2684fiM). La noticia que cita: [WIRED, *ChatGPT Spit Out Sensitive Data When Told to Repeat «Poem» Forever*](https://www.wired.com/story/chatgpt-poem-forever-security-roundup/) *(no he podido abrir el artículo, está tras muro de pago; el resumen es ampliación)*: investigadores lograron que el modelo **soltara datos de su entrenamiento** con un prompt de repetición.
- **Consejo de prompts**: indica **cómo quieres recibir la respuesta**. Ejemplo: «10 preguntas tipo examen para estudiantes de ciberseguridad de criptografía sobre cifrado César». Cuanta más información, más se ajusta el resultado.

### Cifrado de flujo: Vernam y ChaCha20
Desarrollado en [[Cripto-Tema-3-Clave-privada#3.7 Cifrado de flujo, Vernam y ChaCha20]].
- **Cifrado de flujo**: se genera una **secuencia de clave** y se combina con XOR con el mensaje.
- **Vernam** (libreta de un solo uso): clave **verdaderamente aleatoria**, **tan larga como el mensaje** y **de un solo uso** → **seguridad perfecta**, pero impráctico. Lectura: [Telefónica Tech: Criptografía eterna](https://telefonicatech.com/blog/criptografia-eterna-como-cifrar-datos-hasta-final-tiempos). Vídeo: [Cifrado Vernam (AQA)](https://www.youtube.com/watch?v=kGuBPCk3Sn4).

![[cripto-c06-vernam-xor.png]]

- **ChaCha20**: cifrado de flujo **simétrico** moderno, usado en **VPN** (WireGuard), TLS, SSH, donde no hay **aceleración por hardware de AES**. [Proton](https://proton.me/es-es/learn/encryption/glossary/chacha20) · [Computerphile: *ChaCha*](https://www.youtube.com/watch?v=UeIpq-C-GSA).
- Cómo funciona, según el vídeo: un **generador de secuencia de clave** (*ksg*) toma la **clave de 256 bits**, el **número usado una vez** (*nonce*) y el **número de bloque**, y los **mezcla** (como una función hash) para producir bloques de **512 bits**; eso se une con XOR a los datos.

![[cripto-c06-chacha-ksg.png]]
![[cripto-c06-chacha-matriz.png]]
![[cripto-c06-chacha-quarter-round.png]]

> [!warning] Correcciones a mis apuntes
> - Anoté «flujo de bits aleatorios de **156** bits»: la clave es de **256 bits** y cada bloque de salida es de **512 bits** (16 palabras de 32 bits). *(La página de Proton tiene un «256aaaa» por error tipográfico.)*
> - «Utiliza una función hash para mezclar»: es una **función de mezcla** hecha solo con **sumas, XOR y rotaciones** (ARX), parecida en idea a un hash, pero **no es un hash criptográfico estándar** *(ampliación)*.
> - «Se usa donde el AES necesita otro sistema de procesamiento»: más exacto, donde el procesador **no tiene instrucciones de AES** y ChaCha20 es **más rápido por software**.
> - Y la profesora repitió: **usamos números pseudoaleatorios**, y eso condiciona estos cifrados (lo explico en el Tema 3).

## Avisos
- **Actividad 5**: dos intentos. PDF de 1 página, con ventajas y desventajas y enlaces; −0,1 por falta; máximo 0,5; SafeAssign (> 20 % → 0).
- Indicar al entregar si la entrega es **privada** o **compartida**.
- Cuestionarios C1–C4 y actividades: fechas de la [[Cripto-clase05]].

## Por ampliar

**Temas**
- [x] Cifrado de flujo en [[Cripto-Tema-3-Clave-privada]].
- [x] [[IA y confidencialidad de los prompts]] y [[Envejecimiento de los algoritmos]].
- [ ] Ver el vídeo de Computerphile sobre ChaCha y el de AES completos (no he podido abrirlos).
- [ ] Resumen de los avisos técnicos de INCIBE-CERT (también pendiente de la [[Cripto-clase04]]).

**Ejercicios**
- [ ] Revisar y entregar [[Cripto-Ejercicios-Actividad5-Copyright]] (añade tu nombre si no quieres anonimato).
- [ ] Comprobar a mano el cifrado Vernam con tu propia palabra y clave.
- [ ] Ejecutar el código de ChaCha20 del Tema 3 y cambiar el *nonce* para ver el flujo distinto.
- [ ] Pendiente de la sesión 4: nota de [[WriteUp-Enigma.pdf]].

## Enlaces
- [[Cripto-Tema-3-Clave-privada]] · [[Cripto-Ejercicios-Actividad5-Copyright]] · [[IA y confidencialidad de los prompts]] · [[Envejecimiento de los algoritmos]]
- Anteriores: [[Cripto-clase05]] · [[Números aleatorios]] · [[HTTPS y certificados]]
- Material: [[FUNCIONES_XOR_XNOR.pdf]] · [[NUMEROS_ALEATORIOS.pdf]] · [[CRIPTOGRAFIA_SIMETRICA.pdf]]

**Actualidad**
- [Euronews: ciberataque a la Comisión](https://es.euronews.com/2026/11/19/la-comision-europea-sufre-un-gran-ciberataque-y-se-desconoce-si-hubo-filtracion-de-datos) · [Euronews: copyright e IA](https://es.euronews.com/2026/11/17/alemania-10-paises-ue-piden-nuevas-normas-copyright-inteligencia-artificial)
- [Vídeo del fallo de Outlook](https://www.youtube.com/watch?v=TAvuKsr62oE) · [Office Watch](https://office-watch.com/?p=78199)
- [BBC: Be Ready (vídeo)](https://www.youtube.com/watch?v=P-mXmigU7pw) · [Al Jazeera: Be Ready](https://www.aljazeera.com/features/2026/11/14/paranoid-or-practical-britains-be-ready-citizen)

**IA, privacidad y patentes**
- [Beesensible](https://beesensible.eu/resources/blog/encryption-does-not-protect-your-prompt/) · [IBM: AI Is Exposing Your Data](https://www.youtube.com/watch?v=kyJ1vd7yEPc) · [AI therapy is a TERRIBLE idea](https://www.youtube.com/watch?v=ARIt2684fiM) · [WIRED](https://www.wired.com/story/chatgpt-poem-forever-security-roundup/)
- [Patente y prompts (vídeo)](https://www.youtube.com/watch?v=qIgGMWH8O9c) · [Patentar con IA](https://eurekate.es/patentar-creaciones-inteligencia-artificial/) · [Fallo de copyright (vídeo)](https://www.youtube.com/watch?v=SJCw54PUdXg)
- [OpenAI: Navier-Stokes](https://openai.com/es-ES/index/navier-stokes-solution/) · [Emerald Book](https://emeraldbook.org/news/sep-1126-3/)

**Cifrado de flujo**
- [Telefónica Tech](https://telefonicatech.com/blog/criptografia-eterna-como-cifrar-datos-hasta-final-tiempos) · [Vernam (AQA)](https://www.youtube.com/watch?v=kGuBPCk3Sn4) · [Proton: ChaCha20](https://proton.me/es-es/learn/encryption/glossary/chacha20) · [Computerphile: ChaCha](https://www.youtube.com/watch?v=UeIpq-C-GSA)
