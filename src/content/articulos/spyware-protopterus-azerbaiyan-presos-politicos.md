---
title: "Spyware Protopterus: espían a familias de presos políticos de Azerbaiyán"
description: "Citizen Lab y Access Now destapan Protopterus, un spyware para Windows que graba teclas, pantalla y audio y apunta a familias de presos azerbaiyanos. Cómo detectarlo."
date: 2026-12-01T16:56:00+01:00
category: noticias
tags: [Protopterus, spyware, Azerbaiyán, Citizen Lab, Access Now, spear phishing, Windows]
author: Redacción
photo: "File:Flame towers from Baku boulevard.JPG"
imageAlt: "Las Flame Towers de Bakú, capital de Azerbaiyán, país vinculado al spyware Protopterus"
---

Un nuevo **spyware para Windows** llamado **Protopterus** se ha usado para espiar a familiares y compañeros de **presos políticos de Azerbaiyán**. Lo han revelado este 1 de diciembre la línea de ayuda en seguridad digital de **Access Now**, el **Citizen Lab** de la Universidad de Toronto y el proyecto DIE de **Qurium**. El programa registra pulsaciones de teclado, hace capturas de pantalla y graba audio sin que la víctima lo note, y llegaba en correos que suplantaban a organizaciones de derechos humanos que ofrecían ayuda. Citizen Lab lo atribuye, con confianza moderada, a un actor vinculado al Gobierno azerbaiyano.

## ¿Qué es el spyware Protopterus?

Protopterus es una herramienta de acceso remoto escrita en C++ que no se había documentado antes. Según los informes, puede perfilar el equipo, registrar el teclado y el portapapeles, hacer capturas de pantalla, **grabar audio** (en su versión de 2026), robar archivos y ejecutar órdenes que recibe de un servidor remoto. Está pensado para dejar poco rastro: se mantiene en el sistema mediante una clave de registro de Windows, busca herramientas de análisis como Wireshark o IDA Pro y se borra a sí mismo si las detecta o al cabo de unas horas de enviar los datos.

La primera muestra se compiló en octubre de 2024 y la segunda en marzo de 2026. La actividad contra objetivos se observó entre noviembre de 2025 y 2026. Cloudflare ayudó a Access Now a desmantelar la infraestructura.

## A quién atacaba y cómo

Los objetivos eran personas de la sociedad civil azerbaiyana en un contexto de dura represión: según el medio Caucasian Knot, casi 400 personas estaban encarceladas por motivos políticos en octubre de 2025.

- **Personal del Khazar Research and Analysis Center (KharCenter)**, un centro de estudios con sede en Chequia. En marzo de 2026 recibieron un correo desde una cuenta falsa de Proton Mail que se hacía pasar por la **European Endowment for Democracy** con un pretexto de financiación. Según los investigadores, nadie abrió el adjunto. Uno de sus miembros, Akif Gurbanov, fue detenido en 2024 y condenado a 15 años.
- **Esposas de presos políticos**, entre ellas la periodista **Samira Gasimli**, mujer del politólogo Azer Gasimli, condenado a 12 años en marzo de 2026 por cargos que él considera fabricados. A ellas les escribían perfiles falsos que decían actuar en nombre del **Comité para la Protección de los Periodistas (CPJ)**, que ha negado cualquier relación, y les ofrecían ayuda legal o de difusión. Ambos intentos fracasaron.

El archivo malicioso se alojaba en la web hackeada de la delegación del Cáucaso de CARE International, una ONG real, lo que daba más credibilidad al engaño. Natalia Krapiva, abogada de Access Now, lo resume así: el atacante suplantó a organizaciones de confianza ofreciendo ayuda a las esposas de presos "para entregar malware que las espiaría".

## Cómo protegerte del spear phishing con spyware

Este tipo de ataque dirigido no busca a usuarios corrientes, pero el truco es el mismo que el de cualquier [phishing](/como-detectar-phishing/): un mensaje creíble, una oferta de ayuda y un adjunto. Para periodistas, activistas, abogados o ONG:

- **Verifica por otro canal** cualquier oferta de ayuda o financiación: llama o escribe a la organización desde su web oficial, no desde el correo recibido.
- Desconfía de **adjuntos comprimidos, ejecutables o documentos** que pidan habilitar contenido, aunque vengan de una entidad conocida.
- Mantén Windows y el antivirus actualizados y usa una cuenta sin privilegios de administrador para el trabajo diario.
- Si crees que has abierto algo sospechoso, desconecta el equipo de la red y pide ayuda: la [Digital Security Helpline de Access Now](https://www.accessnow.org/help/) atiende gratis a la sociedad civil, también en español.

Protopterus se suma a otros casos recientes de vigilancia contra colectivos vulnerables, como el [spyware Morpheus contra solicitantes de asilo en Italia](/spyware-morpheus-falsa-app-solicitantes-asilo-italia/) o [UltraMob, que se coló en la App Store](/spyware-ultramob-app-store-iphone-whatsapp/).

## Fuentes

- [Citizen Lab: Protopterus, malware contra la sociedad civil azerbaiyana (informe 196)](https://citizenlab.ca/research/surfacing-malware-targeting-azerbaijani-civil-society/)
- [Access Now: Through the Windows darkly](https://www.accessnow.org/azerbaijan-malware/)
- [The Record: Azerbaijani civil society figures targeted with novel Windows malware](https://therecord.media/azerbaijan-civil-society-windows-malware-spyware-capabilities)
- [The Hacker News: New Protopterus Windows spyware targets families of Azerbaijani political prisoners](https://thehackernews.com/2026/12/new-protopterus-windows-spyware-found.html)
