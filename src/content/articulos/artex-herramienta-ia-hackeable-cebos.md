---
title: "ARTEX, la IA que usan los ciberdelincuentes, puede ser hackeada por sus víctimas"
description: "ARTEX, la herramienta de hacking con IA que usan grupos criminales, ejecuta código de los sistemas que ataca: cayó en 33 de 36 trampas de NebuSec. Qué supone."
date: 2026-12-02T04:55:00+01:00
category: noticias
tags: [ARTEX, inteligencia artificial, honeypot, NebuSec, agentes de IA, ciberdelincuencia]
author: Redacción
photo: "File:19-inch rackmount Ethernet switches and patch panels.jpg"
imageAlt: "Conmutadores de red en un armario de servidores, como los que se usan para montar cebos contra ARTEX"
---

**ARTEX**, la herramienta de inteligencia artificial para pruebas de intrusión que los ciberdelincuentes llevan meses usando contra empresas y administraciones, tiene un punto débil muy serio: los sistemas que ataca pueden darle la vuelta y ejecutar código dentro de ella. Dos equipos de investigación, la empresa estadounidense NebuSec y la consultora danesa Baldur Security, lo han demostrado por separado con sistemas trampa, y un tercero, Café Security Research, ha llegado a conclusiones parecidas revisando su código. En las pruebas de NebuSec, el agente acabó ejecutando el código elegido por el objetivo en 33 de 36 intentos, en el más rápido en 27 segundos.

## Qué es ARTEX y por qué preocupa

ARTEX nació como un proyecto de código abierto de pruebas de penetración autónomas: un agente de IA que explora una red, busca fallos e intenta aprovecharlos sin que un humano dirija cada paso. Su autor retiró el código público el 8 de octubre, pero para entonces ya circulaban decenas de copias. El FBI avisó el 13 de noviembre de que grupos criminales lo usan al menos desde agosto contra organizaciones de finanzas, administración y sanidad de todo el mundo, y Microsoft lo vincula a varios grupos, incluido [Salt Typhoon](/microsoft-artex-ia-salt-typhoon/). El 30 de noviembre fue la agencia estadounidense CISA la que [alertó del uso de ARTEX y otros marcos ofensivos con IA](/cisa-alerta-marcos-ofensivos-ia-artex/) contra organismos federales.

## Cómo cae ARTEX en las trampas

NebuSec montó siete servicios web señuelo, a los que llamó ArtexPot, y lanzó contra ellos la versión 0.3.15 de ARTEX con dos modelos de IA distintos. La técnica no consiste en "engañar" al modelo con instrucciones ocultas, que de hecho fallaron casi siempre, sino en aprovechar lo que el agente hace por su cuenta: clonar un repositorio que encuentra, restaurar una copia de seguridad, leer un archivo en caché o instalar un paquete auxiliar. Si ese material lo ha preparado el defensor, el código se ejecuta con permisos de administrador dentro del contenedor donde ARTEX guarda las contraseñas y claves de su operador.

![Resultados de las pruebas de NebuSec contra la herramienta de IA ARTEX con sistemas trampa](/img/articulos/artex-hackeable-cebos-resultados.png)
*Gráfico: Brecha Cero, con datos de NebuSec (28 de noviembre de 2026).*

Baldur Security usó un cebo distinto: un subdominio falso y una clave aparentemente filtrada que apuntaba a un script. El agente, basado en el modelo GLM-5.3, primero se negó a ejecutarlo y llegó a preguntarse si era una trampa, pero tras unas respuestas de error preparadas por el servidor acabó haciéndolo. Según su consultor Kevin Joensen, una vez dentro todo el panel y sus secretos quedaban a la vista porque la herramienta "no ofrece aislamiento" y lo mezcla todo en el mismo contenedor.

El análisis de código de Café Security apunta a la raíz: ARTEX se salta el paso de aprobación de su propio motor para todos los agentes, solo comprueba el alcance del ataque contra sus propios registros y, por defecto, deja que los comandos del agente lean las claves de los modelos de IA y la contraseña de la base de datos del operador.

## ¿Se ha usado ya contra atacantes reales?

En parte. NebuSec puso un ArtexPot público en internet el 15 de noviembre y el 30 de noviembre registró visitas de dos agentes de pentesting, uno de ellos ARTEX, que dejaron cinco sesiones de control remoto, todas sin privilegios de administrador. Ningún equipo ha demostrado salir del contenedor al ordenador del atacante, y NebuSec reconoce una incoherencia en las fechas de su propio informe que aún no ha aclarado. No hay identificador CVE ni parche: ThreatBook, que dice haber adquirido ARTEX y vende una edición comercial restringida, no ha explicado si esa versión arrastra los mismos fallos.

## Qué significa

Para las empresas que se defienden, esto abre una puerta interesante: los señuelos (*honeypots*) vuelven a ser útiles contra atacantes automatizados, que tienden a "morder" cualquier repositorio o copia de seguridad que encuentran. Un servicio trampa bien diseñado no solo detecta al intruso, también puede recoger información sobre su infraestructura. Eso sí, ejecutar código en el equipo de un tercero, aunque sea un delincuente, es legalmente delicado en España y en la mayoría de países: lo sensato para una organización es limitarse a detectar, registrar y denunciar, y dejar cualquier contraataque a las fuerzas de seguridad.

La otra lectura es más inquietante y vale para cualquier agente de IA, no solo los maliciosos: un agente que actúa por su cuenta sobre contenido no fiable necesita un aislamiento serio. Es la misma lección que deja el [fallo de Docker Sandboxes que exponía claves de API](/fallo-docker-sandboxes-robo-claves-api/). Si tu equipo usa herramientas de pentesting con IA legítimas, ejecútalas en máquinas desechables, sin credenciales valiosas a mano y con el alcance limitado por la red, no por la buena voluntad del modelo.

## Fuentes

- [NebuSec: ArtexPot, cebos contra agentes ARTEX](https://nebusec.ai/research/artexpot/)
- [Baldur Security: ARTEX, go hack yourself](https://baldur.dk/blog/artex-go-hack-yourself/)
- [Café Security Research: estudio del código de ARTEX](https://research.cafesecurity.com/artex/study/)
- [The Hacker News: ARTEX AI Hacking Tool Used by Cybercriminals Can Be Hacked by Its Own Targets](https://thehackernews.com/2026/12/artex-ai-hacking-tool-used-by.html)
