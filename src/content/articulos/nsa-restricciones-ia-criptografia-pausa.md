---
title: "La NSA estudia controlar la investigación criptográfica con IA: Google, OpenAI y Anthropic paran"
description: "La NSA plantea habilitaciones de seguridad y ver primero los hallazgos de la IA que rompe cifrados. Google, OpenAI y Anthropic ya han parado. Qué se sabe y qué cambia."
date: 2026-12-07T00:56:00+01:00
category: noticias
tags: [NSA, criptografía, inteligencia artificial, OpenAI, Anthropic, Google, criptografía poscuántica]
author: Redacción
featured: true
photo: "File:National Security Agency headquarters, Fort Meade, Maryland.jpg"
imageAlt: "Sede de la NSA en Fort Meade (Maryland), la agencia que estudia restringir la investigación criptográfica con IA"
---

La **NSA** estudia imponer controles a la investigación criptográfica que hacen las empresas de inteligencia artificial, y **Google, OpenAI y Anthropic** ya han detenido ese trabajo a petición de la agencia. Lo publicó la agencia Reuters el domingo 6 de diciembre, citando a dos fuentes conocedoras de las conversaciones. Entre las ideas que la NSA ha trasladado a las empresas están exigir habilitaciones de seguridad del Gobierno a quienes investiguen cifrado con IA, limitar la capacidad de los modelos comerciales para encontrar debilidades en algoritmos criptográficos y que la agencia vea **antes que nadie** cualquier hallazgo relevante. Si se aprobara, sería el mayor control de Estados Unidos sobre la criptografía desde las fallidas restricciones de los años noventa.

## Qué propone la NSA sobre la investigación criptográfica con IA

Según la información de Reuters, recogida por medios como The Block, Unite.AI y Chip Dispatch, la NSA ha compartido con las empresas un borrador con tres tipos de medidas:

- **Habilitaciones de seguridad** para el personal de los laboratorios de IA que trabaje en criptografía sensible.
- **Límites a los usuarios comerciales** de los modelos, para que no puedan usarlos con facilidad para buscar fallos en algoritmos de cifrado.
- **Derecho de primera vista**: la agencia conocería antes los resultados importantes de la investigación de "rotura de códigos" asistida por IA.

Reuters no ha podido confirmar si las propuestas se convertirán en obligaciones formales, cómo se aplicarían ni qué organismo las vigilaría. Ni la NSA ni las tres empresas respondieron a sus preguntas, y tampoco el Departamento de Comercio, que históricamente controlaba la exportación de criptografía estadounidense.

## Las pausas de Google, OpenAI y Anthropic

La parte más llamativa es que el frenazo ya se ha producido. Según una de las fuentes, **Anthropic** tiene en pausa ese trabajo desde octubre y **Google** lo detuvo de hecho en noviembre. The Information adelantó el 30 de noviembre que OpenAI había parado su investigación sobre posibles avances criptográficos, y The New York Times publicó el 3 de diciembre que las pausas de OpenAI y Anthropic se hicieron a petición de la NSA. Lo nuevo de Reuters es el caso de Google y el plan de convertir esas pausas en normas.

Todo encaja con lo que llevamos contando desde hace una semana. El 2 de diciembre la NSA, CISA y la Oficina del Director Nacional de Ciberseguridad hablaron de "descubrimientos" de empresas de IA que afectan a parte de la criptografía en uso y pidieron [migrar ya a criptografía poscuántica](/nsa-criptografia-poscuantica-migracion-urgente/). El 4 de diciembre Google anunció que [Chrome dejará de confiar en las autoridades de certificación con claves P-256](/chrome-p-256-certificados-desconfianza/), y el 5 OpenAI y Anthropic reconocieron en una declaración conjunta que sus modelos en pruebas habían encontrado esas debilidades.

![Cronología de las pausas en la investigación criptográfica con IA y de las propuestas de la NSA, de octubre al 6 de diciembre de 2026](/img/articulos/nsa-restricciones-ia-criptografia-cronologia.png)
*Gráfico: Brecha Cero, con datos de Reuters, The New York Times, NSA, Google, EFF y la declaración conjunta de OpenAI y Anthropic.*

## Críticas: "no hay forma de monopolizar las matemáticas"

Las propias empresas ya habían dejado clara su postura en la declaración del 5 de diciembre: "frenar la investigación legítima no impedirá que los adversarios hagan descubrimientos parecidos", y los laboratorios estadounidenses "no son los únicos". Una de las fuentes de Reuters calcula que la pausa le ha costado a Anthropic casi dos meses y recuerda las estimaciones que sitúan a los modelos chinos a unos 90 días de los estadounidenses.

El experto independiente Christopher Soghoian fue más directo: "No hay forma de mantener un monopolio sobre las matemáticas". También señaló la doble cara de la NSA, que protege comunicaciones pero también espía: "Con la NSA nunca sabes si quien manda es la espada o el escudo". Hay además un problema práctico: los grandes laboratorios tienen criptógrafos extranjeros en plantilla, y unas habilitaciones obligatorias les forzarían a pedir excepciones o a dejar la investigación clave solo en manos de estadounidenses. En el mundo de las criptomonedas, Vitalik Buterin, cofundador de Ethereum, escribió que la criptografía de los validadores de esa red "ya no es cómodamente segura" y criticó depender de "redes de rumores" para saber si hay ataques.

## ¿Mi conexión o mis datos corren peligro?

No hay indicios de un ataque práctico en marcha. Las agencias estadounidenses dijeron el 2 de diciembre que estos avances "no suponen una amenaza inmediata y generalizada", y OpenAI y Anthropic sostienen que los fallos no afectan a los estándares poscuánticos del NIST. Lo que sí cambia es el calendario: las curvas elípticas clásicas como P-256 empiezan a retirarse ya. La EFF, por ejemplo, anunció el 4 de diciembre que **Certbot**, la herramienta que renueva certificados de Let's Encrypt en casi 50 millones de dominios, pasará de P-256 a **P-384** por defecto.

## Qué hacer si gestionas una web o una empresa

1. **Actualiza Certbot** (la versión snap se actualiza sola). Si fijaste a mano un tipo de clave o curva, quítalo o cámbialo a `secp384r1`.
2. **Revisa la cadena de certificados**: si tu CA o tus intermedios usan P-256, pide un cambio antes del 15 de marzo de 2027 por el corte de Chrome.
3. **Activa el intercambio de claves híbrido poscuántico** (ML-KEM) donde tu servidor lo permita. Necesita OpenSSL 3.5 o superior.
4. **Haz inventario** de dónde usas RSA y curvas elípticas: VPN, firmas de código, SSH, copias cifradas. Es el primer paso que piden todas las guías de migración. Si te pierdes con la jerga, empieza por [qué es una CVE](/que-es-una-cve/) y cómo se gestionan los fallos.

## Nuestra lectura

La historia ya no va solo de matemáticas, sino de quién controla un descubrimiento que afecta a todo internet. Si la NSA consigue ver primero los hallazgos de la IA, el resto del mundo, incluida Europa, dependerá de lo que Washington decida contar y cuándo. Por eso conviene leer las prisas de Google, la EFF o la NSA como una señal fiable: aunque no se conozca el detalle, quienes lo conocen están cambiando sus sistemas ahora. Esperar a que se publique el fallo es la peor estrategia.

Para lectores y empresas en España el mensaje práctico es el mismo que en marzo de 2027 dará Chrome a las malas: renovar certificados, activar el cifrado poscuántico y preguntar a los proveedores qué plan tienen. El debate sobre si un Gobierno puede "clasificar" las matemáticas seguirá, pero esa migración no depende de cómo termine.

## Fuentes

- [The Block: NSA weighs restrictions on AI-powered cryptography research (Reuters)](https://www.theblock.co/news/regulation/2026-12-06-nsa-weighs-restrictions-on-ai-powered-cryptography-research-as-google-openai-and-anthropic-pause-work-reuters-450823)
- [Unite.AI: NSA Considers Security Clearances for Sensitive AI Cryptography Work](https://www.unite.ai/nsa-considers-security-clearances-for-sensitive-ai-cryptography-work/)
- [Chip Dispatch: NSA Weighs Crypto Clearance Rules as AI Firms Pause Research](https://chipdispatch.com/articles/nsa-weighs-ai-cryptography-clearance-rules-as-three-firms-pause)
- [Investing.com: US NSA weighs sweeping restrictions on AI-powered cryptography research (Reuters)](https://www.investing.com/news/economy-news/us-nsa-weighs-sweeping-restrictions-on-aipowered-cryptography-research--reuters-5069744)
- [Anthropic: declaración conjunta sobre criptografía](https://www.anthropic.com/news/joint-statement-cryptography)
- [EFF: How EFF and Certbot are working to protect websites](https://www.eff.org/deeplinks/2026/12/how-eff-and-certbot-are-working-protect-websites)
