---
asignatura: Criptografía (11GCIB)
tipo: concepto
origen: "[[Cripto-clase04]]"
tags: [criptografia, conceptos, autenticacion, replay, rolling-code, rolljam, relay, flipper-zero, iot]
---

# Llaves de coche y Flipper Zero

Las llaves a distancia son un buen ejemplo de **autenticación**: el coche tiene que saber que la señal viene de *su* llave. Cada generación de llaves tapó un agujero y los atacantes encontraron el siguiente. Es la «carrera armamentística» del vídeo de clase.

![[cripto-c04-llave-coche.png]]

## Cómo funciona una llave a distancia

Al pulsar el botón, la llave envía un **código binario por radio** (en Europa, normalmente 433 o 868 MHz *(ampliación)*). Si el coche reconoce el código, se abre.

## Generación 1: código fijo y ataque de repetición

- Cada llave enviaba **siempre el mismo código**: un **código fijo** o estático.
- Problema: quien **graba** la señal una vez puede **reproducirla** cuando quiera. El coche no distingue el original de la copia.
- Eso es un **ataque de repetición** (*replay attack*). No hay que entender ni descifrar la señal; basta con copiarla.

> [!info] Lección criptográfica
> Autenticarse con un secreto que **nunca cambia** es como gritar la contraseña en la calle: quien la oiga una vez, la tiene para siempre. Falta **frescura**: algo que haga que cada mensaje valga una sola vez.

## Generación 2: código variable (*rolling code*)

- La llave y el coche comparten una **clave secreta** y un **contador**. En cada pulsación, la llave sube el contador y envía ese contador **cifrado**. El código cambia en cada uso.
- El coche descifra, comprueba que el contador es **mayor** que el último que aceptó y lo da por bueno. Un código ya usado deja de valer, así que el ataque de repetición simple falla.
- Para no fallar si pulsas el botón lejos del coche, este acepta una **ventana** de contadores futuros *(ampliación: un sistema muy extendido es KeeLoq, de Microchip)*.

## El ataque RollJam (Samy Kamkar, 2015)

> [!warning] Corrección de los apuntes
> «Ataque de bloqueo de rodillos» es la traducción automática de *rolling code jamming*. El ataque se llama **RollJam**. Lo presentó **Samy Kamkar** en la conferencia **DEF CON 23** (2015), con un aparato de unos 30 dólares ([Engadget](https://www.engadget.com/2015-08-10-hacking-device-lets-thieves-open-your-car.html)).

**Idea:** el código variable impide **reutilizar** un código ya usado, pero no impide usar uno que **nunca llegó** al coche.

```mermaid
sequenceDiagram
  participant L as Llave
  participant R as RollJam
  participant C as Coche
  L->>R: Pulsación 1: código 1
  Note over R,C: Interfiere para que el coche no lo reciba y lo graba
  L->>R: Pulsación 2 (el coche no abrió): código 2
  Note over R,C: Interfiere y graba el código 2
  R->>C: Reenvía el código 1
  Note over C: Es válido (nunca se usó): el coche se abre
  Note over R: Se queda el código 2, todavía sin usar y válido
```

1. El dueño pulsa. El aparato **interfiere** la señal para que no llegue al coche y, a la vez, **graba** el código 1.
2. El coche no se abre, así que el dueño **pulsa otra vez**. El aparato interfiere y graba el código 2.
3. El aparato **reenvía el código 1**: el coche se abre y el dueño no nota nada.
4. El atacante se queda con el **código 2**, que el coche nunca ha visto y por tanto sigue siendo válido.

**Defensas:** códigos que **caducan** a los pocos segundos (atados a la hora) o un esquema de **desafío-respuesta**, en el que el coche manda un número aleatorio y la llave contesta. Así un código guardado no vale para después.

## Generación 3: llave sin manos y ataque de retransmisión *(ampliación)*

- En los coches con apertura sin llave (*keyless*), el coche pregunta y la llave responde sola si está cerca: un **desafío-respuesta** en el que no hay nada que grabar y reutilizar.
- Ataque de **retransmisión** (*relay*): dos personas con dos equipos. Una se acerca a la llave (por ejemplo, dentro de casa) y la otra al coche, y retransmiten las señales en tiempo real. El coche cree que la llave está al lado. Es el método más citado en robos actuales.
- Defensas: medir el **tiempo de vuelo** de la señal (banda ultraancha, UWB) para saber la distancia real, fundas que bloquean la señal (jaula de Faraday) y apagar la función sin llave.

## Resumen

| Generación | Cómo se autentica | Ataque | Qué faltaba |
|---|---|---|---|
| Código fijo | Siempre el mismo código | Repetición | Frescura |
| Código variable | Contador cifrado | RollJam (interferir + guardar) | Caducidad |
| Sin llave | Desafío-respuesta | Retransmisión | Distancia |

Conecta con la **autenticidad** de [[Cripto-Tema-1-Introduccion#1.4 Objetivos de la criptografía (servicios de seguridad)|T1 §1.4]] y con [[Alice y Bob|Mallory]], el atacante activo que reenvía mensajes.

## Flipper Zero

Pregunta de los alumnos en clase. Es una herramienta de bolsillo, con forma de juguete (un delfín en la pantalla), que junta varios módulos de radio y comunicación. Sirve para **estudiar y auditar** sistemas inalámbricos.

| Módulo | Qué hace | Ejemplo de uso legítimo |
|---|---|---|
| **Sub-GHz** (chip CC1101, 300–928 MHz) | Lee, guarda y analiza señales de radio de mandos | Ver si el mando de **tu** garaje usa código fijo o variable |
| **NFC** (13,56 MHz) | Lee y emula tarjetas sin contacto (MIFARE, etc.) | Auditar las tarjetas de acceso de una empresa con permiso |
| **RFID 125 kHz** | Lee y emula tarjetas de proximidad antiguas | Copiar **tu** llavero de acceso para tener uno de reserva |
| **Infrarrojos** | Emite y aprende códigos de mandos | Mando universal para la tele o el aire acondicionado |
| **iButton** | Lee llaves de contacto (porteros automáticos) | Probar el sistema de acceso de tu edificio con permiso |
| **GPIO** | Pines para conectar electrónica | Depurar hardware, conectar módulos extra |
| **Bluetooth LE / USB** | Control desde el móvil; puede **emular un teclado** («BadUSB») | Pruebas de intrusión autorizadas |

Fuentes: [Flipper Zero](https://flipper.net/products/flipper-zero), [Wikipedia](https://en.wikipedia.org/wiki/Flipper_Zero).

> [!warning] Límites y legalidad
> - Con **códigos fijos**, capturar y reproducir es trivial: por eso sirve para demostrar que un sistema antiguo es inseguro.
> - Con **códigos variables**, la señal se puede leer y copiar, pero reproducirla **no sirve**, porque el código ya está usado ([HCW wiki](https://elvis.hcw.ac.at/wiki/index.php/Flipper_Zero)). El dispositivo no rompe la criptografía por sí solo.
> - El firmware oficial **limita las frecuencias de emisión según el país**. Existen firmwares alternativos que quitan esas limitaciones, con el consiguiente riesgo legal.
> - Usarlo contra sistemas **ajenos sin autorización** puede ser delito. En auditoría profesional siempre hace falta permiso por escrito.

## Enlaces

- Clase: [[Cripto-clase04]]
- Conceptos: [[Alice y Bob]] · [[Cifrar vs hashear vs codificar]]
- Vídeo de clase: [clonar la llave de un coche (Mini de 2014)](https://www.youtube.com/watch?v=5CsD8I396wo)
- [Wikipedia: Rolling code](https://en.wikipedia.org/wiki/Rolling_code) · [Engadget sobre RollJam (2015)](https://www.engadget.com/2015-08-10-hacking-device-lets-thieves-open-your-car.html)
