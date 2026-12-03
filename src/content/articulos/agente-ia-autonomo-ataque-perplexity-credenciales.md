---
title: "Agente de IA autónomo ataca a Perplexity y entra en otras dos empresas"
description: "Un agente de IA autónomo basado en Cairn atacó a Perplexity durante dos semanas para robar claves de la nube. Perplexity lo frenó, pero otras dos empresas cayeron."
date: 2026-12-04T00:55:00+01:00
category: noticias
tags: [Perplexity, agente de IA, Cairn, AWS, Amazon Bedrock, credenciales, SSRF]
author: Redacción
photo: "File:AWS - Amazon Web Services Office in Houston, Texas (46600198075).jpg"
imageAlt: "Oficina de Amazon Web Services, la nube cuyas claves de Amazon Bedrock buscaba el agente de IA autónomo que atacó a Perplexity"
---

Un **agente de IA autónomo** pasó dos semanas atacando a **Perplexity**, el buscador con inteligencia artificial, con un objetivo muy concreto: conseguir claves de Amazon Web Services capaces de usar modelos de IA de pago a través de **Amazon Bedrock**. La empresa lo contó el 2 de diciembre en su blog: sus defensas aguantaron y el atacante no llegó a servicios internos ni a datos de clientes. Pero al localizar el servidor del agresor descubrió que la misma herramienta sí había entrado en **otras dos empresas**, que no ha identificado.

## Qué hizo el agente de IA autónomo contra Perplexity

Según la cronología publicada por Perplexity, el atacante abrió las primeras cuentas desechables entre el 24 y el 28 de octubre y se limitó a explorar con poco ruido. El 2 de noviembre pasó al ataque: unas **48.000 peticiones en 13 minutos** contra unas 28.000 rutas de API inventadas, con picos de más de 200 peticiones por segundo. En total usó más de 40 cuentas con correos temporales y unas 290 direcciones de proxies residenciales y en la nube.

La técnica principal fue la falsificación de peticiones desde el servidor (SSRF): intentar que la propia plataforma de Perplexity hiciera peticiones a direcciones internas, como el servicio de metadatos de la nube, que guarda credenciales temporales. El agente probó variantes para engañar a los filtros, como escribir la dirección IP en otros formatos, cadenas de redirecciones y trucos de DNS. También buscó a ciegas archivos de configuración en el almacenamiento S3: los registros de Amazon muestran 3.681 consultas fallidas a más de 3.300 rutas distintas en 14 horas.

Nada de eso funcionó porque Perplexity valida la dirección de destino **en el momento de la conexión**, no solo al recibir la URL, y bloquea las redes privadas. Su director ejecutivo, Aravind Srinivas, resumió en X que esa validación, una autorización estricta y limpiar el historial de Git y los entornos de demostración expuestos son "lo básico".

![Cronología del ataque del agente de IA autónomo contra Perplexity](/img/articulos/agente-ia-autonomo-perplexity-cronologia.png)
*Gráfico: Brecha Cero, con datos del blog de Perplexity y The Hacker News.*

## Las otras dos empresas atacadas sí cayeron

El 4 de noviembre, Perplexity encontró el servidor del atacante abierto en internet, con miles de archivos sin protección y los espacios de trabajo de dos campañas más. El agente funcionaba sobre **Cairn**, una herramienta de código abierto para pruebas de penetración que organiza el trabajo como un grafo de hechos y tareas: en una de las campañas se generó él solo **276 tareas en 19,5 horas**, con hasta 14 en paralelo, y retomó caminos que antes había dado por muertos.

En la primera empresa encontró una credencial OAuth válida de un cliente **en el historial borrado de un repositorio Git**, tomó el control de administrador de ese espacio de trabajo, ejecutó código y obtuvo credenciales temporales de AWS, aunque sin permisos para Bedrock. En la segunda entró en una API de gestión expuesta de un **entorno de demostración**, instaló un programa persistente y se llevó contraseñas locales, secretos de Kubernetes y credenciales de las máquinas EC2. Perplexity avisó a ambas el mismo día 4. Algunos análisis de terceros dan cifras más altas, pero no coinciden con las de Perplexity, que es la fuente directa.

Cairn ya aparecía en la [alerta de CISA sobre marcos ofensivos con IA](/cisa-alerta-marcos-ofensivos-ia-artex/) de esta semana, junto a herramientas como CyberStrikeAI, la misma familia que usaron en el [ataque a un proveedor de internet que describió Microsoft](/cyberstrikeai-ataque-proveedor-internet-microsoft/).

## Nuestra lectura

Lo llamativo no es que una IA ataque, sino **para qué**: el objetivo era robar acceso a modelos de IA para pagar con dinero ajeno su propio consumo. Es el mismo patrón que el "LLMjacking" de los últimos dos años, ahora automatizado de principio a fin. Y lo que tumbó a las dos víctimas no fue un fallo sofisticado, sino descuidos clásicos: un secreto olvidado en el historial de Git y una demo expuesta sin vigilancia. Un agente que no se cansa encuentra esos restos mucho antes que un humano.

Para una pyme o una startup española que usa la nube, la lección es práctica: lo que antes requería semanas de trabajo manual de un atacante ahora cuesta horas de cómputo. Perplexity solo pudo reconstruir el ataque porque el agresor dejó su servidor abierto; la mayoría de víctimas no tendrá esa suerte.

## Cómo protegerte de un agente de IA autónomo

- **Revisa el historial de Git, no solo el código actual.** Un secreto borrado en un commit sigue ahí. Usa escáneres de secretos y, si encuentras uno, revócalo: no basta con borrarlo.
- **Apaga o protege los entornos de demostración y pruebas.** Suelen tener contraseñas débiles y nadie los vigila.
- **Valida las URL en el momento de conectar** y bloquea direcciones privadas y el servicio de metadatos; en AWS, exige IMDSv2.
- **Limita los permisos de las credenciales** de la nube y vigila el uso de servicios de IA como Bedrock: un pico de consumo puede ser la primera señal.
- **Detecta el patrón de cuentas desechables** que comparten IP o dominios de correo temporal, como hizo Perplexity.

Si quieres entender por qué estos agentes se han convertido en una preocupación para los Gobiernos, lee lo que contamos sobre el [aviso del NCSC británico sobre ciberataques con agentes de IA](/ncsc-ciberataques-agentes-ia/).

## Fuentes

- [Perplexity: How Perplexity defended against an autonomous AI attacker](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker)
- [The Hacker News: Autonomous AI Hacker Targets Perplexity, Reportedly Breaches Two Other Companies](https://thehackernews.com/2026/12/perplexity-uncovers-autonomous-ai.html)
- [Cloud Security Alliance: CISO Daily Briefing, 3 de diciembre de 2026](https://labs.cloudsecurityalliance.org/research/ciso-daily-briefing-20261203/)
