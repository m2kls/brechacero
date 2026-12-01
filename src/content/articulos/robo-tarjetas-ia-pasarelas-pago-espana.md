---
title: "Robo de tarjetas con IA: 119.904 tarjetas españolas en un servidor de hackers"
description: "Robo de tarjetas con IA: agentes automáticos hackearon pasarelas de pago, una de ellas española, y reunieron 737.793 tarjetas. Qué hacer si pagas con tarjeta."
date: 2026-12-01T08:56:00+01:00
category: noticias
tags: [tarjetas de crédito, SOCRadar, IA, pasarelas de pago, España, Strix, filtración de datos]
author: Redacción
featured: true
photo: "File:Credit-cards (cropped).jpg"
imageAlt: "Tarjetas de crédito, como las robadas con agentes de IA a pasarelas de pago de España y Reino Unido"
---

El robo de tarjetas con IA ha dejado de ser una hipótesis. La empresa de inteligencia de amenazas SOCRadar ha encontrado un servidor de un ciberdelincuente con **737.793 números de tarjeta** robados a procesadores de pago con ayuda de agentes de inteligencia artificial, y España es el país más afectado: **119.904 tarjetas emitidas en España**, el 16 % del total. El mayor botín sale además de una plataforma española de pagos, de la que se extrajeron más de 3,4 millones de registros de cobros con tarjeta. Los ataques se produjeron entre el 17 y el 25 de noviembre y la investigación se publicó el 30 de noviembre.

## Qué ha pasado: un humano dirigía y la IA atacaba

Los investigadores dieron con un servidor mal protegido del atacante que guardaba ficheros robados, herramientas propias y los registros de dos programas de código abierto pensados para automatizar pruebas de seguridad con agentes de IA: **Strix** y **Cairn**. Esos registros permiten reconstruir la operación casi paso a paso. Como resume SOCRadar, "un humano dirigía la operación y los agentes de IA la ejecutaban".

Con Strix, el operador lanzó 28 análisis contra 26 empresas de pagos y redes de afiliación. Las órdenes eran frases cortas en inglés del tipo "encuentra fallos graves y combínalos". La herramienta consumió 7.440 millones de tokens y anotó 105 vulnerabilidades, tres de ellas críticas. El coste es lo más inquietante: unos **3 dólares por objetivo** y apenas 230 dólares en total en el servicio de modelos de IA que usaba. Primero empleó el modelo DeepSeek V4.1 Flash y, en las últimas pruebas, cambió a otro con menos restricciones de seguridad, presuntamente para esquivar sus salvaguardas. La extracción de las tarjetas se habría hecho después con Cairn, según SOCRadar con un grado de confianza medio.

## La plataforma española de pagos, el mayor golpe

SOCRadar no da el nombre de las víctimas, solo su país y sector. Entre las nueve organizaciones afectadas (ocho con datos expuestos confirmados) están:

- **Una plataforma española de orquestación de pagos**: los atacantes aprovecharon el fallo React2Shell, obtuvieron un token de acceso a la nube, llegaron a la base de datos y recuperaron la clave para descifrar las tarjetas guardadas. Resultado: 3.466.407 registros de pagos, 545.165 tarjetas distintas y los nombres de sus titulares.
- **Una pasarela de pago británica**: un fallo de inyección en la base de datos y ocho cuentas de administrador válidas dieron acceso a 191.123 tarjetas y más de 400.000 registros con el código CVV.
- Un agregador de pagos orientado al mercado ruso, una red de afiliación vietnamita, portales de farmacias online, un procesador de criptomonedas polaco y una pasarela portuguesa, en este último caso sin movimiento de dinero.

En total, 400.250 de las tarjetas no han caducado y 184.965 incluyen el CVV. Por países, a España le siguen Reino Unido (94.416), Australia (92.774), Lituania, Francia e Italia. De las tarjetas españolas, unas 85.000 siguen vigentes, aunque solo una pequeña parte lleva el CVV. Según el informe, entre los emisores más presentes están grandes bancos españoles como BBVA, CaixaBank y Santander. SOCRadar no ha comprobado si las tarjetas siguen funcionando ni ha encontrado que se hayan puesto a la venta, aunque dos envíos de más de 200.000 registros preparados el 22 y el 23 de noviembre apuntan a que había un comprador.

La empresa asegura que ha avisado a todas las organizaciones afectadas y ofrece a los bancos emisores el detalle de los rangos de tarjetas comprometidos.

## ¿Está mi tarjeta afectada? Qué hacer

Al no conocerse el nombre de la plataforma española ni de las tiendas que la usaban, no hay forma de que un cliente sepa por sí mismo si su tarjeta está en la lista. Lo razonable es:

- **Revisar los movimientos** de tus tarjetas en la app del banco durante las próximas semanas, también los cargos pequeños, que suelen usarse para probar si una tarjeta funciona.
- **Activar las notificaciones** de cada pago y, si tu banco lo permite, las tarjetas virtuales o de un solo uso para compras online.
- **Bloquear y pedir otra tarjeta** si ves cualquier cargo que no reconoces; el banco está obligado a devolver los pagos no autorizados si avisas a tiempo.
- **Desconfiar de llamadas o SMS** del "departamento de fraude" que te pidan códigos o que confirmes datos: los delincuentes con nombre, dirección y tarjeta suelen intentar después estafas de suplantación del banco. Te explicamos cómo reconocerlas en nuestra guía para [detectar el phishing](/como-detectar-phishing/).

Para las empresas de pagos, SOCRadar recomienda parchear ya los componentes públicos de los procesos de pago (React2Shell sigue siendo una puerta de entrada, como vimos en el caso [React2Keys](/react2keys-robo-claves-servidores-nextjs/)), guardar las claves en almacenes dedicados, no conservar nunca el CVV tras la autorización, exigir doble factor y listas de IP para los paneles de administración y alertar ante lecturas masivas de tarjetas.

## Por qué importa

El caso confirma lo que varias agencias llevan semanas advirtiendo: los agentes de IA abaratan muchísimo los ataques. Una sola persona, con unos cientos de dólares, pudo revisar decenas de empresas de pagos en una semana y vaciar las bases de datos de varias. Es la misma tendencia que hemos visto en el [ciberataque con IA al Gobierno de Canadá](/ciberataque-ia-gobierno-canada/) o en las herramientas de ataque automatizado como CyberStrikeAI.

## Fuentes

- [SOCRadar: AI agents compromised payment processors, 737,793 cards](https://socradar.io/blog/ai-agents-compromised-payment-processors-737793-cards/)
- [Security Affairs: 737,793 Payment Cards Found on Server Linked to AI-Assisted Attacks](https://securityaffairs.com/204347/uncategorized/737793-payment-cards-found-on-server-linked-to-ai-assisted-attacks.html)
