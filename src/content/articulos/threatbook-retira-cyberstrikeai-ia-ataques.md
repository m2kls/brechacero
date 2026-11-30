---
title: "CyberStrikeAI desaparece de GitHub: ThreatBook la retira por su uso en ataques"
description: "ThreatBook retira la versión libre de CyberStrikeAI, la IA de pentesting usada por ciberdelincuentes. Shadowserver ve más de 4.000 de estas plataformas expuestas."
date: 2026-11-30T18:54:00+01:00
category: noticias
tags: [CyberStrikeAI, ThreatBook, ARTEX, agentes de IA, Shadowserver, pentesting, GitHub]
author: Redacción
photo: "File:Code_on_computer_monitor_(Unsplash).jpg"
imageAlt: "Código en un monitor, en referencia a la herramienta de IA CyberStrikeAI retirada de GitHub"
---

La empresa china de ciberseguridad **ThreatBook** ha retirado de forma inmediata la versión de código abierto de **CyberStrikeAI**, una plataforma de **pruebas de intrusión con inteligencia artificial** que los ciberdelincuentes estaban usando para automatizar ataques. Lo anunció en un comunicado fechado el 26 de noviembre y la noticia se ha difundido este lunes. Según la compañía, el proyecto se ha borrado de GitHub y de comunidades similares, y en su lugar ofrecerá una versión cerrada, CyberStrikeAI Pro, solo a empresas verificadas. Es el segundo paso de este tipo en pocas semanas: el 8 de octubre ya había retirado **ARTEX**, la herramienta hermana más usada en ataques.

## Por qué ThreatBook retira CyberStrikeAI

CyberStrikeAI es un "agente ofensivo": un programa que, conectado a un modelo de lenguaje, busca fallos, elige herramientas, interpreta resultados y decide el siguiente paso sin que nadie lo guíe. Nació como herramienta para equipos de pentesting y ThreatBook la compró a finales de septiembre. Antes de desaparecer tenía más de 7.400 estrellas y 1.300 copias (forks) en GitHub.

El problema es que estas plataformas se han convertido en un acelerador para los atacantes. En las últimas semanas, Microsoft, Wiz, Unit 42 de Palo Alto Networks, Cisco Talos y Kaspersky han documentado campañas reales con ARTEX o CyberStrikeAI, desde intrusiones en la nube hasta ataques al sector financiero y educativo. Los centros nacionales de ciberseguridad de Reino Unido y Suiza ya alertaron del fenómeno, como contamos en nuestros artículos sobre el [aviso del NCSC británico sobre ataques con agentes de IA](/ncsc-ciberataques-agentes-ia/) y [la alerta suiza para infraestructuras críticas](/suiza-ciberataques-agentes-ia-infraestructura-critica/).

ThreatBook advierte de que las copias que sigan circulando no son oficiales y recomienda desconfiar de ellas. En la práctica, retirar el repositorio no elimina las versiones ya descargadas ni los forks independientes que siguen disponibles.

## Cuántas plataformas de ataque con IA hay en internet

La fundación **Shadowserver**, que vigila internet de forma continua, empezó a rastrear a diario 15 de estas plataformas, entre ellas ARTEX, CyberStrikeAI, PentAGI, PentestGPT y Strix. Según su informe del 25 de noviembre, el 23 de noviembre contó **más de 4.300 instancias expuestas**, frente a unas 3.700 el día anterior. ARTEX supone en torno al 70 % casi todos los días y CyberStrikeAI ronda las 500.

Sus señuelos (honeypots) registraron entre el 9 y el 23 de noviembre más de 10.000 eventos de más de 80 direcciones atacantes, casi nueve de cada diez con ARTEX. La mayoría intentaba usar los señuelos como trampolín para su tráfico, una de cada diez buscaba credenciales (archivos `.env` o contraseñas por defecto) y otra de cada diez lanzaba ataques contra fallos conocidos, como uno de Metabase de 2023. Es decir: no descubren fallos nuevos, sino que explotan más rápido los de siempre.

## Cómo defenderse de los ataques con agentes de IA

Las recomendaciones de los organismos oficiales coinciden en lo básico, porque estos agentes aprovechan descuidos clásicos:

1. **Parchea los fallos conocidos**, sobre todo en lo que está expuesto a internet. Los agentes los prueban en minutos.
2. **Elimina contraseñas por defecto** y no dejes archivos de configuración ni claves accesibles en servidores web.
3. **Pon detrás de autenticación** todo servicio que no tenga que ser público, como paneles de administración.
4. **Limita el ritmo de peticiones** y usa desafíos antibots: un agente lanza muchas más que una persona.
5. **Registra y vigila** los accesos, y siembra credenciales trampa (honeytokens) que avisen si alguien las usa.

Si quieres entender el riesgo con ejemplos, repasa cómo [Microsoft detectó ARTEX en ataques de Salt Typhoon](/microsoft-artex-ia-salt-typhoon/).

## Fuentes

- [ThreatBook: ThreatBook discontinues CyberStrikeAI open-source version](https://threatbook.io/press-releases/threatbook-discontinues-cyberstrikeai-open-source-version)
- [Shadowserver: Agentic AI attack frameworks in the wild](https://www.shadowserver.org/news/agentic-ai-attack-frameworks-in-the-wild-what-our-scans-and-honeypots-show/)
- [The Hacker News: ThreatBook Kills Open-Source Version of CyberStrikeAI After Hackers Use It to Automate Attacks](https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html)
- [NCSC (Reino Unido): Defending against agentic cyber attacks](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks)
