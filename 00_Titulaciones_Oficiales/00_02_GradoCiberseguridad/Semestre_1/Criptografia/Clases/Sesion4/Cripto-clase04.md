---
asignatura: Criptografía (11GCIB)
tipo: clase
sesion: 4
fecha: 2026-11-05
profesor: Amorina González Armayor
email: agonzalezar@professor.universidadviu.com
material: "[[ROSICRUCIAN.jpg]]"
tema: 2
tags: [criptografia, clase, tema2, actualidad]
---

# Clase 04 · Actualidad, Vigenère y números primos

> [!info] Material
> No hay diapositivas de esta sesión en el proyecto. La nota sale de los apuntes de clase, las capturas y los enlaces, contrastados con las fuentes que se citan.

## Qué se vio

### Actualidad

- **Brecha en Amadeus** (proveedor español de sistemas de reservas): datos de reservas de aerolíneas asiáticas expuestos → [[#Amadeus]]
- **Ataques a los frigoríficos de supermercados**: sistemas de refrigeración conectados manipulados a distancia en Francia y después en otros países → [[#Frigoríficos de supermercados]]
- **Oleada de falsas amenazas de bomba** en vuelos europeos → [[#Amenazas de bomba en vuelos]]
- **Avisos de INCIBE y alertas del CCN-CERT** → [[#Avisos y alertas oficiales]]
- **Computación cuántica contra RSA**: estimación de Alice & Bob, 22 593 qúbits durante unos 3 días para RSA-2048 → [[Cripto-Tema-2-Fundamentos-matematicos#La amenaza cuántica, el algoritmo de Shor|T2, Shor]]
- **Alice y Bob**: los nombres de los personajes de los ejercicios → [[Alice y Bob]]
- **Tarjetas**: el **CVV/CVC**, los supuestos robos con **datáfono** y la seguridad en **cajeros** → [[#Tarjetas, datáfonos y cajeros]]
- **Llaves de coche**: código fijo → **ataque de repetición**; código variable → **RollJam** (Samy Kamkar). Y el **Flipper Zero** → [[Llaves de coche y Flipper Zero]]

### Tema 2

- **RSA, vídeo 2 de 2** (generar las claves): mezcla de clave pública y privada → [[Cripto-Tema-2-Fundamentos-matematicos#2.8 La matemática de RSA|T2 §2.8]]
- **Vigenère**: el César es **monoalfabético**; Vigenère es **polialfabético**. La palabra clave indica las rotaciones. Excel de la profesora con LIMÓN y BUENAS NOCHES; fuerza bruta en Python (reto «Vinegar») → [[Cripto-Tema-2-Fundamentos-matematicos#2.9 Cifrado de Vigenère|T2 §2.9]]
- **Rosicrucian**: reto que combina Rosicrucian y Vigenère → [[Cripto-Tema-2-Fundamentos-matematicos#2.10 Rosicrucian, sustitución con símbolos|T2 §2.10]] · [[Cripto-Ejercicios-Rosicrucian]]
- **¿Cuántos primos hay?** Demostración de Euclides → [[Cripto-Tema-2-Fundamentos-matematicos#2.11 ¿Cuántos números primos hay?|T2 §2.11]]

### Amadeus

Noticia de [EFE, 4/11/2026](https://efe.com/economia/2026-11-04/reservas-aerolineas-asia-afectadas-brecha-seguridad-amadeus/).

- Un tercero no autorizado usó las **credenciales de una cuenta de sistema** de Amadeus para acceder a datos de reservas ([NST](https://www.nst.com.my/amp/business/corporate/2026/11/1569011/amadeus-fixes-booking-system-vulnerability-amid-airline-data)). Según EFE, la vulnerabilidad estaba en el **entorno de visualización de reservas**, y no hay pruebas de acceso a datos financieros.
- Afectadas, entre otras: Japan Airlines (unos **92 000** pasajeros, contando JAL y Japan Transocean Air), ANA (unos **37 000**), Cathay Pacific (**53 000** reservas), Singapore Airlines, Korean Air, Asiana y Malaysia Airlines. Qantas lo estaba investigando ([EFE vía revistaeyn](https://www.revistaeyn.com/empresasymanagement/reservas-en-aerolineas-de-asia-son-afectadas-por-una-brecha-de-seguridad-AA32540176); [airtraveler.club](https://www.airtraveler.club/news/amadeus-breach-exposes-53000-cathay-pacific-bookings/)).

> [!warning] Corrección de los apuntes
> Apuntaste que «desde 2023 se encontraron incidencias que se corrigieron». Lo que dicen las fuentes es otra cosa: el **acceso no autorizado duró desde agosto de 2023 hasta septiembre de 2026**, cuando se contuvo. Amadeus avisó a las aerolíneas a finales de octubre de 2026 ([PhocusWire](https://www.phocuswire.com/news/online/amadeus-data-breach-affects-multiple-airline-partners)). Es decir, **más de tres años sin detectarse**.

> [!tip] Qué enseña
> - **Cadena de suministro**: las aerolíneas no fueron atacadas directamente; lo fue su **proveedor**.
> - **Credenciales**: una cuenta de sistema bastó. Enlaza con la autenticación de [[Cripto-Tema-1-Introduccion#1.4 Objetivos de la criptografía (servicios de seguridad)|T1 §1.4]].
> - **Monitorización**: tres años de acceso indican que nadie vigilaba ese uso.

### Frigoríficos de supermercados

- **Primera oleada**: la noche del **11 al 12 de octubre de 2026**, en **Francia**. Los atacantes accedieron a distancia a los controladores de refrigeración del fabricante danés **Danfoss** y activaron el ciclo de **descongelación**, con temperaturas de hasta 50 °C. Hubo que tirar toneladas de producto ([Emol/AFP](https://www.emol.com/noticias/Internacional/2026/10/12/1213941/ciberataque-francia-productos-supermercados.html); [Genbeta](https://genbeta.com/seguridad/ciberataque-golpea-a-supermercados-franceses-pone-sus-sistemas-refrigeracion-a-50-grados)).
- Cadenas afectadas, según AFP: al menos 300 tiendas de **Intermarché/Netto**, menos de un centenar de **Coopérative U**, 80 de **Carrefour**, unas 30 de **Monoprix** y «varias» de **E.Leclerc**.
- Vía de entrada: **controladores antiguos sin actualizaciones de seguridad** y **expuestos a Internet**. Un investigador encontró 2752 sistemas Danfoss accesibles en línea, 1590 de ellos en Francia ([BleepingComputer](https://www.bleepingcomputer.com/news/security/cyberattack-shuts-down-refrigerators-at-french-supermarkets/amp/)).
- **Segunda oleada**: el **2 de noviembre**, en ocho países: Bélgica, Luxemburgo, Países Bajos, Irlanda, Suecia, Estonia, Finlandia e **Italia** (supermercados Coop en Sicilia) ([techprincess](https://techprincess.it/supermercati-europei-attacchi-informatici-frigoriferi/?noamp=mobile); [Meteora Web](https://meteoraweb.com/es/news/danfoss-e-attacchi-ai-frigoriferi-nuova-ondata-colpisce-supermercati-in-europa)).
- No se sabe quién está detrás ni por qué.

> [!warning] Corrección
> Apuntaste «Francia, Italia, Rumanía». Italia está confirmada en la segunda oleada. **Rumanía no aparece** en las fuentes que he encontrado; puede que se mencionara en clase o en el vídeo, pero no lo he podido comprobar.

**La reflexión de la profesora:** las mejoras para asegurar la **cadena de frío** (automatización, sensores, gestión remota) son justo lo que ha permitido el ataque. Un frigorífico antiguo era menos fiable, pero nadie podía manipularlo desde Internet. Estamos pagando el coste de **no haber protegido** esos sistemas. Pasa lo mismo con el **IoT doméstico**: cámaras, enchufes y electrodomésticos conectados. Y si se pueden atacar neveras de supermercados, también bancos de sangre u hospitales.

Medidas que proponía el experto entrevistado en *La Razón*:

![[cripto-c04-larazon-medidas.png]]

| Medida | Servicio que protege |
|---|---|
| **Segmentación de redes** (separar sistemas industriales de la red corporativa) | Limita hasta dónde llega el atacante |
| **Control de accesos** (MFA, permisos mínimos) | Autenticidad |
| **Actualizaciones y sustitución** de equipos al final de su vida útil | Elimina vulnerabilidades conocidas |
| **Monitorización continua** | Detección temprana |
| **Revisar a los proveedores** con acceso a los sistemas | Cadena de suministro (como en Amadeus) |
| **Planes de continuidad** | **Disponibilidad** |

> [!tip] Conexión con la sesión 2
> Es exactamente el problema del **Reglamento de Máquinas** y la norma **EN 50742**, «protección contra la corrupción»: que nadie pueda alterar a distancia el funcionamiento seguro de una máquina ([[Cripto-clase02#Reglamento de Máquinas|clase 02]]).

### Amenazas de bomba en vuelos

Noticia de [RTVE, 5/11/2026](https://www.rtve.es/noticias/20261105/alertas-bomba-vuelos-europeos/17300954.shtml).

- Hubo oleadas de **falsas** amenazas de bomba el **3 y el 5 de noviembre**: al menos 25 vuelos de 14 países el día 5, con aterrizajes de emergencia, desvíos y escoltas de cazas en Francia, Italia y Bulgaria. No se encontró ningún explosivo ([teleSUR](https://www.telesurtv.net/oleada-falsas-amenazas-bomba-afecta-vuelos-paises-europeos/); [Emol](https://www.emol.com/noticias/Internacional/2026/11/05/1216178/alertas-bomba-vuelos-europa.html)).
- La Comisión Europea activó un mecanismo de intercambio de información entre Estados. Irlanda habló de una «probable campaña coordinada», que también alcanzó a medios como Sky News y TF1 ([Primicias](https://www.primicias.ec/internacional/europa-falsas-amenazas-bomba-vuelos-praga-roma-paris-rusia-ataques-136577/)).
- **Hipótesis** comentadas en clase y en prensa: algunos analistas lo encuadran en las **amenazas híbridas** contra Europa ([El Nuevo Día](https://www.elnuevodia.com/noticias/seguridad/notas/aumentan-las-falsas-amenazas-de-bomba-dirigidas-contra-vuelos-en-europa-lo-que-debes-saber/)). No hay una autoría confirmada.

> [!tip] Qué enseña
> Un ataque a la **disponibilidad** no necesita tecnología: un mensaje falso obliga a activar todos los protocolos. Y los ataques coinciden en el tiempo con los de los frigoríficos y Amadeus: la seguridad de infraestructuras críticas ya no es solo informática.

### Avisos y alertas oficiales

La profesora mostró las páginas de avisos. Hay de dos tipos: para la **ciudadanía** y **técnicos**, para administradores de sistemas.

**INCIBE, avisos a la ciudadanía** ([enlace](https://www.incibe.es/ciudadania/avisos)), hasta la fecha de la sesión:

| Fecha | Aviso | Técnica |
|---|---|---|
| 21/10/2026 | Falso concurso de baile para robar cuentas de WhatsApp | Secuestro de cuenta |
| 14/10/2026 | Cuentas de WhatsApp en iPhone sin actualizar usadas para pedir dinero | Malware + software sin actualizar |
| 28/09/2026 | Correos y SMS que suplantan a la DGT con falsas multas | *Phishing* / *smishing* |
| 19/08/2026 | SMS que suplantan a la Seguridad Social | *Smishing* |
| 31/07/2026 | Falsos hoteles que piden «confirmar la reserva» | Suplantación |
| 10/07/2026 | Correos que suplantan a Policía, Guardia Civil e INCIBE (extorsión) | *Phishing* |

Predomina la **suplantación de entidades** (6 de los 9 avisos publicados en el año). Lo útil para la asignatura: casi todos atacan la **autenticidad** (te hacen creer que el mensaje viene de quien no es) y explotan software **sin actualizar**.

**CCN-CERT, alertas técnicas** ([enlace](https://www.ccn-cert.cni.es/es/seguridad-al-dia/alertas-ccn-cert.html)), las más recientes antes de la sesión:

| Fecha | Alerta |
|---|---|
| 21/10/2026 | AL 11/26: vulnerabilidad crítica en **PHP** (actualización inmediata) |
| 14/10/2026 | AL 10/26: explotación activa en **Ivanti Connect Secure** |
| 28/09/2026 | AL 09/26: dos vulnerabilidades críticas en **Citrix NetScaler** |
| 15/09/2026 | AL 08/26: inyección SQL en **Cisco Secure Email Gateway** |
| 22/07/2026 | AL 07/26: ejecución remota de código en **Microsoft SharePoint** |
| 19/06/2026 | AL 04/26: campaña «FortiBleed», robo masivo de credenciales en **VPN de Fortinet** |

Patrón: la mayoría afectan a **VPN, pasarelas y servidores expuestos a Internet**, las puertas de entrada de las organizaciones, igual que los controladores Danfoss. Después de la sesión, el 10/12/2026, salió la AL 12/26 (Microsoft .NET Framework).

> [!todo] Pendiente
> La página de avisos técnicos de INCIBE-CERT ([alerta temprana](https://www.incibe.es/incibe-cert/alerta-temprana/avisos)) no se pudo leer al preparar la nota. Añadir un resumen.

### Tarjetas, datáfonos y cajeros

**CVV/CVC** ([BBVA](https://www.bbva.com/es/salud-financiera/que-es-el-ccv-o-cvc-en-las-tarjetas-de-credito/)): código de 3 o 4 dígitos impreso en la tarjeta. Sirve para comprobar, en compras online o por teléfono, que quien paga **tiene la tarjeta física** y no solo su número. Algunos bancos usan un CVV **dinámico** que cambia cada pocos minutos y solo se ve en la app.

> [!warning] Corrección de los apuntes
> Apuntaste que en las compras online «normalmente no tenemos una plataforma con 2FA ni te piden el CVV». En la UE es al revés: el CVV se pide en las compras a distancia y la normativa **PSD2** exige **autenticación reforzada**, normalmente confirmando en la app del banco ([BBVA](https://www.bbva.com/es/salud-financiera/que-es-el-ccv-o-cvc-en-las-tarjetas-de-credito/)). Hay excepciones *(ampliación)*: importes pequeños, pagos recurrentes o tarjetas guardadas en algunas tiendas, que a veces no piden el CVV de nuevo.

**Robos con datáfono contactless.** El vídeo de clase avisaba de que alguien podría cobrarte acercando un datáfono a tu bolsillo. El enlace de RTVE va en sentido contrario: la Policía Nacional y la Guardia Civil **no tienen constancia** de casos en España ([Maldita](https://maldita.es/malditobulo/que-sabemos-sobre-la-supuesta-alerta-de-robos-con-datafono)). Motivos:
- El datáfono está **ligado a un comercio y a una cuenta bancaria**: el cobro deja rastro.
- La lectura funciona a muy pocos centímetros y el importe se teclea justo antes.
- Sin PIN, el límite en España es de **50 €** por operación ([El Español](https://www.elespanol.com/omicrono/20261012/toni-reboredo-experto-no-lleves-cartera-bolsillo-bolso-cualquier-sitio-pueden-robar-dinero/1003744411475_0.html)).

Conclusión: **técnicamente posible, pero no documentado**. Lo prudente es revisar los movimientos y activar las alertas.

**Cajeros automáticos** ([Banco de España](https://clientebancario.bde.es/pcb/es/blog/consejos-para-el-uso-seguro-de-los-cajeros-automaticos.html)): según la profesora, un caso parecido al de los frigoríficos, porque es un dispositivo físico con mucho que proteger.

![[cripto-c04-cajeros-bde.png]]

| Qué se ataca | Cómo | Defensa |
|---|---|---|
| Lector de tarjetas | **Clonación**: dispositivo en la ranura y cámara oculta para el PIN | Revisar el cajero; **tapar el teclado** |
| Dispensador | **Trampa** que retiene el dinero y simula un error | Llamar al banco, no a quien se ofrezca a ayudar |
| La persona | **Ingeniería social**: distraerte u «ofrecerte ayuda» | Desconfiar; cancelar si el cajero pide datos inusuales |

Medidas del banco: **alertas de transacciones**, **límites diarios** de retirada y preferir cajeros dentro de oficinas o en zonas iluminadas.

## Avisos

- **Próxima sesión (5):** empiezan los **algoritmos** (Tema 3, criptografía de clave privada).
- La profesora **anima a ir haciendo los ejercicios** de la plataforma: actividades y autoevaluaciones.
- Portafolio y examen el **02/02/2027** (1.ª convocatoria), con un mínimo de 5 en cada parte *(guía docente)*.

## Por ampliar

**Temas**
- [x] Completar [[Cripto-Tema-2-Fundamentos-matematicos]]: RSA 2/2, Shor, Vigenère, Rosicrucian y primos.
- [x] Crear [[Alice y Bob]] y [[Llaves de coche y Flipper Zero]].
- [ ] Resumen de los avisos técnicos de INCIBE-CERT.
- [ ] Repasar la ficha [[FUNCIONES_XOR_XNOR.pdf]] antes de la sesión 5: XOR es la base de la libreta de un solo uso y de los cifrados simétricos.

**Ejercicios**
- [x] Reto Rosicrucian + Vigenère → [[Cripto-Ejercicios-Rosicrucian]]
- [ ] Hacer en el Excel de la profesora otro ejemplo de Vigenère y comprobarlo con [PlanetCalc](https://es.planetcalc.com/2468/).
- [ ] En el proyecto hay un write-up nuevo, [[WriteUp-Enigma.pdf]] (reto Enigma de INCIBE), que no se trató en clase. Pendiente de nota.

## Enlaces

**Temas, conceptos y ejercicios**
- [[Cripto-Tema-2-Fundamentos-matematicos]] · [[Alice y Bob]] · [[Llaves de coche y Flipper Zero]] · [[Cripto-Ejercicios-Rosicrucian]] · [[Cripto-clase03]]
- Material: [[ROSICRUCIAN.jpg]] · [[CIFRADO_VIGENERE.pdf]] · [[ALGORITMO_RSA.pdf]]

**Actualidad**
- [EFE: brecha de Amadeus](https://efe.com/economia/2026-11-04/reservas-aerolineas-asia-afectadas-brecha-seguridad-amadeus/)
- [Vídeo: ataques a los frigoríficos](https://www.youtube.com/watch?v=tH-IxBvYPoE)
- [RTVE: alertas de bomba en vuelos europeos](https://www.rtve.es/noticias/20261105/alertas-bomba-vuelos-europeos/17300954.shtml)
- [INCIBE: avisos a la ciudadanía](https://www.incibe.es/ciudadania/avisos) · [INCIBE-CERT: avisos técnicos](https://www.incibe.es/incibe-cert/alerta-temprana/avisos) · [CCN-CERT: alertas](https://www.ccn-cert.cni.es/es/seguridad-al-dia/alertas-ccn-cert.html)
- [Alice & Bob: 22 593 qúbits para RSA-2048](https://alice-bob.com/blog/compiling-shors-algorithm-on-cat-qubits-22-593-qubits-to-break-rsa-2048-in-3-14-days/)

**Alice y Bob**
- [La historia detrás del nombre](https://alice-bob.com/blog/who-are-alice-and-bob-the-story-behind-our-name/) · [Wikipedia](https://es.wikipedia.org/wiki/Alice_y_Bob)

**Tarjetas y cajeros**
- [BBVA: qué es el CVV o CVC](https://www.bbva.com/es/salud-financiera/que-es-el-ccv-o-cvc-en-las-tarjetas-de-credito/)
- [RTVE: robos con datáfono](https://www.rtve.es/noticias/20250228/robos-con-datafono-tarjetas-contactless-no-constancia-espana/16471225.shtml) · [Vídeo: así te pueden robar con un datáfono](https://www.youtube.com/watch?v=xz4ANjqAiw0)
- [Banco de España: uso seguro de cajeros](https://clientebancario.bde.es/pcb/es/blog/consejos-para-el-uso-seguro-de-los-cajeros-automaticos.html)

**Coches y Flipper Zero**
- [Vídeo: clonar la llave de un coche](https://www.youtube.com/watch?v=5CsD8I396wo)

**RSA, Vigenère y primos**
- [RSA 2/2: generar las claves](https://www.youtube.com/watch?v=oOcTVTpUsPQ)
- [Vigenère (Junta de Andalucía)](https://edea.juntadeandalucia.es/bancorecursos/file/861144ef-7413-4512-9eea-7fe25098db20/1/CDI_1BAC_REA02_V01.zip/42_cifrado_de_vigenre.html) · [PlanetCalc](https://es.planetcalc.com/2468/) · [Fuerza bruta a Vigenère (John Hammond)](https://www.youtube.com/watch?v=jSUfz67w-ZA)
- [Demostración de Euclides](https://www.youtube.com/watch?v=r3TLz2V36W4)
