---
title: "CyberAv3ngers: hackers ligados a Irán ya alteran el control de plantas de agua"
description: "Unit 42 alerta de que CyberAv3ngers, ligado a Irán, ha pasado de pintadas a modificar la lógica de autómatas en agua y energía de EE. UU. y Reino Unido. Cómo protegerse."
date: 2026-12-04T04:54:00+01:00
category: noticias
tags: [CyberAv3ngers, Irán, infraestructuras críticas, SCADA, PLC, agua, Unit 42]
author: Redacción
photo: "File:Tophill Low, Yorkshire Water treatment Plant Control Room - geograph.org.uk - 170173.jpg"
imageAlt: "Sala de control de una planta de tratamiento de agua de Yorkshire Water, el tipo de instalación que ataca el grupo CyberAv3ngers"
---

**CyberAv3ngers**, el grupo de hackers ligado a Irán conocido por atacar autómatas de plantas de agua, ha dado un salto preocupante. Según un análisis de **Unit 42**, la unidad de inteligencia de Palo Alto Networks, publicado el 30 de noviembre junto con Siemens ProductCERT, el grupo ya no se limita a cambiar lo que muestran las pantallas: ahora es capaz de **modificar la lógica de control y de seguridad** de sistemas industriales expuestos a internet en el sector del agua y el saneamiento de **Estados Unidos** y en el de la energía en **Reino Unido**.

## Qué ha descubierto Unit 42 sobre CyberAv3ngers

Unit 42 sigue al grupo como TGR-STA-1128; otras empresas lo llaman Storm-0784, Bauxite, Hydro Kitten o GreenJuliett. Según DomainTools, citado por The Hacker News, el grupo está vinculado al Cuerpo de la Guardia Revolucionaria iraní. El informe describe operaciones "manuales", con una persona al teclado, que van más allá del vandalismo: **degradar alarmas**, provocar que los operadores pierdan la visión o el control del proceso, extraer los archivos de proyecto de los autómatas (PLC) y modificar o borrar parte de su lógica, además de manipular valores en las pantallas de supervisión (HMI y SCADA).

El cambio más relevante es técnico. Entre febrero de 2025 y agosto de 2026 el grupo pasó de herramientas pensadas para un solo fabricante a un arsenal **para varios tipos de equipos industriales**, con soporte para protocolos como EtherNet/IP (CIP) y OPC-UA. Llegó a montar una estación de ingeniería dedicada, la máquina que normalmente usan los técnicos para programar los autómatas, que dejó de verse el 24 de julio de 2026.

![Cronología de la campaña de CyberAv3ngers contra infraestructuras de agua y energía](/img/articulos/cyberav3ngers-iran-agua-cronologia.png)
*Gráfico: Brecha Cero, con datos de Unit 42 (Palo Alto Networks), Dark Reading y The Hacker News.*

## Cómo opera y a quién afecta

La infraestructura del grupo se apoya en **seis proveedores de servidores virtuales europeos** y más de 65 máquinas que escuchan en 11 puertos distintos. En un solo barrido detectado por Unit 42 lanzó 4.423 sondas desde nueve direcciones IP contra 16 organizaciones, y entre el 8 y el 17 de marzo de 2026 se confirmaron transacciones industriales contra redes de tecnología operativa (OT) de gobiernos estatales y universidades estadounidenses. The Hacker News añade que el escaneo se centró en administraciones locales y estatales, sanidad y educación superior, y que Recorded Future atribuye al grupo el uso de IA para localizar equipos, probar contraseñas y escribir scripts.

Siemens, que colaboró en la investigación, ha querido rebajar la alarma sobre sus productos: "no hemos identificado un aumento de los niveles de ataque ni vulnerabilidades desconocidas en los productos ICS de Siemens", afirma en el informe. Es decir, el grupo no necesita fallos nuevos: le basta con **equipos conectados directamente a internet** y mal protegidos.

## Cómo proteger una planta de agua o una instalación industrial

Unit 42 y los expertos consultados por Dark Reading coinciden en las medidas:

1. **Ningún autómata ni HMI directamente en internet.** Es la recomendación número uno y la que habría frenado la mayoría de estos ataques.
2. **Acceso remoto de mantenimiento por un punto controlado**, con cuentas individuales, doble factor y registro de sesiones. Nada de contraseñas compartidas con el integrador.
3. Activar **CIP Security** donde el equipo lo permita y segmentar la red OT por dispositivo, con un enfoque de confianza cero.
4. **Parcheo virtual** a nivel de red para autómatas antiguos que no admiten actualizaciones.
5. **Alertas ante cambios inesperados** en programas de los controladores, consignas o configuración de alarmas, y vigilancia de escritorios remotos en puertos no estándar.

## Qué significa

CyberAv3ngers se hizo conocido a finales de 2023 por atacar autómatas Unitronics con contraseña de fábrica en varias empresas de agua de Estados Unidos, entre ellas la de Aliquippa (Pensilvania), donde dejó un mensaje contra Israel en la pantalla. Aquello era propaganda; lo que describe ahora Unit 42 es capacidad para interferir en el proceso. Y no es un caso aislado: este otoño ya vimos la [manipulación del frío en supermercados europeos](/fallos-copeland-xweb-evo-sin-parche/), un [ransomware que entró en una planta de agua de EE. UU.](/ransomware-booba-planta-agua-eeuu/) y la confirmación de [ataques con agentes de IA a infraestructuras críticas en Suiza](/suiza-ciberataques-agentes-ia-infraestructura-critica/).

Nuestra lectura es que el riesgo para España no está en Irán en sí, sino en el mismo punto débil: muchos ayuntamientos y empresas pequeñas gestionan depósitos, bombeos o depuradoras con autómatas instalados por un integrador y accesibles desde internet "para poder entrar desde casa". El informe no menciona víctimas en España, pero los equipos y los métodos son los mismos. Los operadores de servicios esenciales pueden pedir apoyo al INCIBE-CERT y al CCN-CERT, y un primer paso barato es comprobar con su proveedor si algún equipo de control responde desde fuera de la red.

## Fuentes

- [Unit 42 (Palo Alto Networks): The Evolution of CyberAv3ngers Water and Wastewater Systems Targeting](https://unit42.paloaltonetworks.com/cyberav3ngers-ics-attacks/)
- [The Hacker News: Iran-Linked Hackers Escalate Campaign Targeting U.S. and U.K. Water and Energy Systems](https://thehackernews.com/2026/12/iran-linked-hackers-escalate-campaign.html)
- [Dark Reading: Pro-Iran Adversary Builds Attack Platform to Target US Water Systems](https://www.darkreading.com/threat-intelligence/iran-adversary-attack-us-water-systems)
