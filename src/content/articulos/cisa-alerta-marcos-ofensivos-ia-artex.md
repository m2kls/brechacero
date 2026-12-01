---
title: "CISA alerta: hackers usan ARTEX y otros agentes de IA contra organismos"
description: "CISA avisa de que ARTEX, PentAGI, HexStrike y otros marcos ofensivos con IA ya se usan contra agencias y servicios críticos. Qué piden revisar ya."
date: 2026-12-01T14:57:00+01:00
category: noticias
tags: [CISA, ARTEX, IA, agentes de IA, PentAGI, HexStrike, CyberStrikeAI, Estados Unidos]
author: Redacción
photo: "File:Cybersecurity and Infrastructure Security Agency new headquarters visualization.jpg"
imageAlt: "Recreación de la nueva sede de CISA, la agencia de EE. UU. que alerta del uso de ARTEX y otros agentes de IA en ciberataques"
---

La agencia de ciberseguridad de Estados Unidos (CISA) ha publicado una alerta sobre el uso malicioso de los llamados **marcos ofensivos agénticos**: herramientas que encadenan modelos de lenguaje con utilidades de pentesting para automatizar ataques. La agencia cita por su nombre a **ARTEX, Cairn, PentAGI, HexStrike y CyberStrikeAI**, y asegura haber visto y respondido a "numerosos incidentes" en los que intervinieron contra agencias federales civiles, gobiernos estatales y locales y operadores de infraestructuras críticas. El aviso, fechado el 30 de noviembre y difundido el 1 de diciembre, es el primero de CISA dedicado de forma específica a esta nueva generación de herramientas.

## Qué dice la alerta de CISA sobre ARTEX y los agentes de IA

El mensaje central de CISA es menos alarmista de lo que podría parecer: estos marcos **no inventan técnicas nuevas**. Según la agencia, no cambian las tácticas que ya usan los atacantes, sino que les permiten operar "a mayor velocidad y escala". Es decir, buscan servicios expuestos, prueban fallos conocidos y credenciales débiles y, si encuentran una puerta, avanzan solos hacia cuentas con más privilegios, una tarea que antes exigía horas o días de trabajo manual.

La alerta llega después de varias semanas de avisos en la misma línea. El FBI publicó en noviembre una alerta FLASH sobre ARTEX en la que describía intrusiones que pasaron del primer reconocimiento al acceso privilegiado **en menos de tres horas**. Microsoft documentó cómo el grupo chino Storm-0940 usó ARTEX contra cientos de organizaciones, y el Centro Canadiense de Ciberseguridad calcula que de toda la infraestructura de herramientas ofensivas con IA que ha observado, alrededor del **46 % corresponde a ARTEX**, el 28 % a CyberStrikeAI y el 14 % a PentAGI.

En Brecha Cero hemos seguido varios casos ligados a estas herramientas: el [ataque con IA al Gobierno de Canadá](/ciberataque-ia-gobierno-canada/), la retirada de [CyberStrikeAI de GitHub por parte de ThreatBook](/threatbook-retira-cyberstrikeai-ia-ataques/) y la alerta del [NCSC británico sobre ciberataques con agentes de IA](/ncsc-ciberataques-agentes-ia/).

## ¿Por qué es relevante si no estás en Estados Unidos?

Estas herramientas no conocen fronteras. ARTEX nació como un proyecto de pentesting autónomo de código abierto y, antes de que su autor lo cerrara el 8 de octubre, se había copiado más de 12.000 veces. Cualquier servidor accesible desde internet, en España o en cualquier otro país, puede recibir sus escaneos. Lo que cambia con la IA es el coste para el atacante: probar miles de objetivos ya no requiere un equipo humano, por lo que pequeñas empresas, ayuntamientos o centros educativos que antes pasaban desapercibidos entran ahora en el radar.

La lectura positiva es que las defensas que funcionan son las de siempre. Un agente de IA aprovecha lo mismo que un atacante humano: parches pendientes, contraseñas reutilizadas, cuentas con demasiados permisos y redes planas en las que todo se ve con todo.

## Cómo protegerse: lo que recomienda CISA

CISA resume sus recomendaciones en cinco puntos:

- **Asegurar lo que está expuesto a internet**: inventariar VPN, cortafuegos, paneles de administración y servidores publicados, y retirar lo que no haga falta.
- **Priorizar los parches de mayor riesgo**, empezando por los fallos del catálogo KEV de vulnerabilidades explotadas, y desconectar los equipos que no tengan corrección. Si no sabes interpretar un aviso, repasa [qué es una CVE y cómo leerla](/que-es-una-cve/).
- **Autenticación moderna y MFA resistente al phishing**, como llaves de seguridad o passkeys, en lugar de códigos por SMS. Nuestra guía para [proteger tus cuentas con contraseñas y 2FA](/proteger-cuentas-contrasenas-2fa/) explica las opciones.
- **Mínimo privilegio** en cuentas, roles y procesos, para que una credencial robada no abra toda la organización.
- **Segmentar la red** para frenar el movimiento lateral una vez dentro.

El centro canadiense añade consejos muy concretos para este tipo de ataques: activar alertas cuando se creen nuevos secretos, certificados o consentimientos en aplicaciones en la nube; no mostrar mensajes de error detallados en producción, porque ayudan al agente a corregir sus intentos; vigilar conexiones salientes inusuales y, tras un incidente, **rotar todas las credenciales** a las que el intruso pudo llegar, no solo la que se sabe comprometida.

## Una tendencia que se acelera

La alerta de CISA coincide con un sondeo de Reuters entre empresas de respuesta a incidentes que describe un fuerte aumento de intrusiones en octubre, atribuido en buena parte a estas herramientas. Las agencias insisten, aun así, en que no hay motivo para el pánico: el atacante va más rápido, pero sigue entrando por los mismos agujeros. Cerrar los básicos es hoy más urgente que nunca.

## Fuentes

- [CISA: Defending Against Malicious Use of Agentic Offensive Frameworks](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)
- [BleepingComputer: CISA warns of hackers using AI tools to target federal agencies](https://www.bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies/)
- [Centro Canadiense de Ciberseguridad: Cyber threat actors increasingly use automated AI-enabled tools](https://www.cyber.gc.ca/en/news-events/cyber-threat-actors-increasingly-use-automated-ai-enabled-tools-cyber-attacks)
- [NCSC (Reino Unido): Familiar weaknesses, exploited faster](https://www.ncsc.gov.uk/blogs/familiar-weaknesses-exploited-faster-defending-against-agentic-cyber-attacks)
