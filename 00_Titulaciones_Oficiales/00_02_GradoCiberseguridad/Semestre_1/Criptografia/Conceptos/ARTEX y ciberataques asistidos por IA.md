---
asignatura: Criptografía (11GCIB)
tipo: concepto
origen: "[[Cripto-clase07]]"
tags: [criptografia, conceptos, actualidad, ciberseguridad, ia, artex, incibe, fbi, 1password]
---

# ARTEX y ciberataques asistidos por IA

> [!info] Fuentes y límites
> - **FBI FLASH-20261113-001** (13-11-2026): [[261113.pdf]], leído completo. Es la fuente principal sobre ARTEX.
> - **Guía de ciberataques de INCIBE** para usuarios: [[osi-guia-ciberataques.pdf]], leída completa.
> - Artículos de Infobae (1Password, 25-11-2026) y 20minutos (EU Academy, 24-11-2026): textos que pegaste de la clase.
> - **No pude abrir** (acceso bloqueado desde aquí): el artículo de [EFE](https://efe.com/ciencia-y-tecnologia/2026-11-21/artex-ciberataques-inteligencia-artificial-ia-alarma-fbi/) ni el de El Periódico Extremadura sobre el CNI. De este último solo está el titular de tu captura.
> Lo que no está en esas fuentes va marcado **(ampliación)**.

## ARTEX, el ataque automatizado con IA

**Qué es (según el FBI).** Un *framework* **de código abierto**, escrito en **Go**, que usa un **modelo de lenguaje** para **automatizar las fases de un ataque**: del reconocimiento inicial al movimiento lateral y la extracción de datos (el FBI lo describe «desde el reconocimiento hasta la exfiltración»). Nació como herramienta de **pruebas de intrusión** (*pentesting*) y se ha **utilizado como arma**. El titular de EFE que anotaste lo resume como una «app de código abierto que automatiza los ciberataques».

| Dato (FLASH-20261113-001) | Valor |
|---|---|
| Actividad detectada desde | agosto de 2026 |
| Tiempo de la intrusión inicial a privilegios | **menos de 3 horas** |
| Víctimas en Corea del Sur | **~67 000** |
| Cadena de suministro | clientes de **ConnectWise Cloud Backup**: intentos de inicio de sesión en **> 2250** cuentas |
| Repositorio original | retirado de GitHub el **8-oct-2026**; persisten **copias (*forks*)** y la versión **ARTEX PRO** |
| Consolas expuestas | **> 1600** instancias accesibles |

> [!warning] Por qué importa
> Antes, un ataque complejo requería **un equipo con conocimientos**. Ahora un **agente** hace de **pentester incansable**. Baja el coste y la habilidad necesaria y **sube la velocidad** (horas, no semanas). La defensa también se automatiza: parches rápidos, MFA, segmentación y detección.

**Qué recomienda.** El FLASH incluye un apartado de recomendaciones y de indicadores de compromiso (IOC) para revisar antes de bloquear; consúltalo en [[261113.pdf]]. Medidas generales habituales *(ampliación)*: parchear lo expuesto a Internet, **MFA**, privilegios mínimos y monitorización.

## Otros casos de la clase

### 1Password (Infobae, 25-11-2026)
- Entrada por la **cuenta de GitHub de un empleado**.
- Según la empresa: **no** se vieron afectadas las bóvedas ni las claves de cifrado. Sí se expusieron nombres, correos, identificadores, marcas de tiempo y algunos *tokens* de invitación/recuperación.
- Medida: los códigos de recuperación pasan de **6 dígitos numéricos a 10 alfanuméricos**.
- **Conexión con la clase:** aunque el atacante entró, **no tenía las contraseñas de los usuarios**: la profesora lo relacionó con que **lo importante está cifrado** (las bóvedas) y con el uso de **hash** para guardar contraseñas → [[Cripto-Tema-5-Hash-y-firma-digital]] §5.6. Un **código de 6 dígitos** son solo $10^6$ combinaciones (≈ 20 bits): se prueba entero. Con 10 caracteres alfanuméricos ($62^{10}\approx 8{,}4\cdot 10^{17}$, ≈ 59 bits) la fuerza bruta se encarece mucho. *(Cálculo propio.)*

### Academia de la UE (20minutos, 24-11-2026)
Ciberataque asistido por IA a la plataforma **EU Academy** de la Comisión Europea, con robo de nombres y correos. Enlaza con el ataque a la Comisión de la [[Cripto-clase06]] (19-11-2026). Una vez más, **datos personales** como correos son el botín → [[Hash y datos personales]].

### El CNI (El Periódico de Extremadura, 26-11-2026)
Titular de tu captura: **228 ciberataques críticos** atajados «en lo que va de año», de los cuales **61 eran espionaje** (datos del CCN-CNI).

![[cripto-c07-cni-228-ciberataques.png]]

## Avisos de INCIBE (24–25 de noviembre)
La profesora **retomó las alertas de INCIBE** (alerta temprana, [avisos](https://www.incibe.es/incibe-cert/alerta-temprana/avisos)).

![[cripto-c07-incibe-alertas.png]]

| Aviso | Gravedad | Fecha |
|---|---|---|
| **Broadcom**: 23 vulnerabilidades | crítica | 25-11-2026 |
| **Tenable Enclave Security**: 21 vulnerabilidades | crítica | 25-11-2026 |
| **Inyección SQL** en CabinPaq de Don Hierro | alta | 24-11-2026 |

> [!tip] Cómo leer un aviso
> Cada aviso indica **producto**, **tipo de fallo** (aquí, inyección SQL: la web no filtra lo que se escribe y llega a la base de datos), **gravedad** y **solución** (actualizar). Es la versión pública del trabajo de los CSIRT.

## Guía de INCIBE para usuarios
[[osi-guia-ciberataques.pdf]] (46 páginas) recoge los ataques más frecuentes y cómo reaccionar: **contraseñas**, **ingeniería social** (phishing, vishing, smishing), **conexiones** inseguras, **malware**, un **decálogo de 10 puntos** y el teléfono de ayuda **017**. Para cifrado, lo más cercano a la asignatura es: contraseñas largas y únicas, **MFA** y conexiones **HTTPS** → [[HTTPS y certificados]].

## Qué relación tiene con Criptografía
- **Confidencialidad real**: lo que va cifrado (bóvedas) no se pierde aunque se rompa el perímetro.
- **Hash y contraseñas**: un robo de bases de datos es menos grave si las contraseñas están bien *hasheadas* con sal.
- **Autenticidad**: GitHub y MFA: la **clave** de un empleado es un eslabón de la cadena.
- **Automatización con IA**: las defensas por **obscuridad** y los tiempos largos ya no valen → [[Envejecimiento de los algoritmos]], [[IA y confidencialidad de los prompts]].

## Enlaces
- [[Cripto-clase07]] · [[Cripto-clase06]] · [[Cripto-clase04]] · [[Hash y datos personales]] · [[Cripto-Tema-5-Hash-y-firma-digital]] · [[HTTPS y certificados]]
- Material: [[261113.pdf]] · [[osi-guia-ciberataques.pdf]]
- Externos: [INCIBE alertas](https://www.incibe.es/incibe-cert/alerta-temprana/avisos) · [FBI FLASH](https://www.ic3.gov/CSA/2026/261113.pdf) · [EFE](https://efe.com/ciencia-y-tecnologia/2026-11-21/artex-ciberataques-inteligencia-artificial-ia-alarma-fbi/) · [Guía INCIBE](https://www.incibe.es/sites/default/files/docs/guia-ciberataques/osi-guia-ciberataques.pdf)
