---
title: "Fallos de Zimbra sin parche: el atacante sigue en el buzón tras cambiar la clave"
description: "Rapid7 publica nueve fallos de Zimbra y cinco siguen sin parche, uno permite mantener acceso al correo tras cambiar la contraseña. Qué revisar en tu servidor."
date: 2026-12-06T04:53:00+01:00
category: vulnerabilidades
tags: [Zimbra, Rapid7, correo electrónico, XSS, CVE-2026-137843, vulnerabilidades]
author: Redacción
photo: "File:Zimbra calendar.jpg"
imageAlt: "Calendario del cliente web de Zimbra, una de las funciones afectadas por los fallos sin parche"
---

Cinco **fallos de Zimbra** siguen sin parche después de que la empresa Rapid7 publicara el 2 de diciembre los detalles técnicos de nueve vulnerabilidades en Zimbra Collaboration Suite, el servidor de correo y calendario que usan muchas universidades, administraciones y empresas que prefieren alojar su propio correo. El más delicado, **CVE-2026-137843** (CVSS 8,1), permite a un atacante que ya ha entrado en un buzón **seguir dentro aunque la víctima cambie la contraseña**. La versión 10.1.22, publicada ese mismo día, no corrige ninguno de los pendientes.

## Qué fallos de Zimbra siguen sin parche

Rapid7 lleva desde abril reportando problemas a Zimbra (más de 80 en total) y los está publicando por entregas. En esta segunda tanda hay tres grupos:

- **Acceso persistente al buzón (CVE-2026-137843)**. Zimbra permite delegar un buzón con un permiso llamado `loginAs`. Un atacante con control sobre un buzón puede concederse ese permiso a una cuenta suya del mismo servidor y volver a entrar cuando quiera. Zimbra cerró la vía principal en la versión 10.1.20 (CVE-2026-50054), pero una petición antigua seguía aceptándolo. Además, en las pruebas de Rapid7 ese permiso no aparecía en la vista de delegados del cliente clásico, así que el usuario no lo ve.
- **Cuatro XSS almacenados** (CVSS 9,3) en los clientes web clásico y moderno, que ejecutan código en el navegador de quien abre una invitación manipulada. Tres se corrigieron en la 10.1.21; el del Scheduler del cliente clásico (**CVE-2026-93648**) sigue abierto. Rapid7 usó precisamente este tipo de fallo como primer paso para colar el permiso de delegación.
- **Falsificación de calendario** (CVE-2026-93627, -93628 y -93629, CVSS 5,3): mensajes iCalendar manipulados que Zimbra procesa solos, sin que nadie haga clic, para cancelar o cambiar reuniones, falsear quién ha confirmado asistencia o meter reuniones inventadas.

![Tabla con los fallos de Zimbra publicados por Rapid7, su puntuación CVSS y la versión que los corrige](/img/articulos/zimbra-fallos-sin-parche-rapid7-cves.png)
*Gráfico: Brecha Cero, con datos de Rapid7.*

## ¿Se están explotando?

De momento no hay constancia. Según The Hacker News, CISA revisó a finales de octubre el fallo principal de calendario y no registró explotación. Pero Rapid7 ha publicado ya el código de prueba en su repositorio, y Zimbra es un objetivo habitual: este verano un fallo de inyección de comandos (CVE-2026-73570) se usó para comprometer cientos de servidores que no habían actualizado. Rapid7 publicará más hallazgos el **9 y el 16 de diciembre**.

## Qué significa

El fallo de la delegación es un buen ejemplo de por qué "cambia la contraseña" no siempre basta tras un incidente. En muchos protocolos de respuesta, el paso estándar cuando se sospecha de un buzón comprometido es resetear la clave y cerrar sesiones. Aquí el atacante no necesita la contraseña: tiene un permiso que sobrevive a las dos cosas y que no se ve en la interfaz. Si tu organización tuvo algún incidente de correo en Zimbra en los últimos meses y se cerró solo con un cambio de clave, merece la pena volver a mirarlo.

También es un aviso sobre los tiempos de corrección. Rapid7 dio a Zimbra el plazo habitual de 90 días y lo amplió; aun así, la última versión no arregla los fallos pendientes y la página de avisos de Zimbra no recoge los nuevos CVE. Quien mantiene un servidor propio depende de leer a los investigadores, no solo al fabricante.

## Cómo proteger un servidor Zimbra

- **Actualiza a la última versión** (10.1.22). Corrige tres de los XSS y la vía original de la delegación, aunque no los cinco pendientes.
- **Revisa los permisos `loginAs`** en las listas de control de acceso de cada cuenta, desde la administración y no desde la vista de delegados, y elimina los que nadie haya concedido a propósito. Actualizar no borra los que ya existan.
- **Busca reglas de filtro o reenvío** sospechosas en los buzones: son otra forma clásica de quedarse dentro.
- **Tras un incidente**, además de cambiar la contraseña, revisa delegaciones, filtros y sesiones, y conserva los mensajes de calendario e invitaciones recibidos.
- **Forma a los usuarios** para desconfiar de invitaciones inesperadas, igual que de los correos raros: lo explicamos en [cómo detectar phishing](/como-detectar-phishing/). Y si no sabes leer un aviso de seguridad, repasa [qué es una CVE](/que-es-una-cve/).

## Fuentes

- [Rapid7: Calendar forgery and stored XSS in Zimbra, part 2 (2-dic-2026)](https://www.rapid7.com/blog/post/ve-calendar-forgery-and-stored-xss-in-zimbra-part-2/)
- [Rapid7: Breaking Zimbra's identity boundaries, part 1](https://www.rapid7.com/blog/post/ve-breaking-zimbra-identity-boundaries-part-1/)
- [Rapid7 Vulnerability Database: CVE-2026-137843](https://www.rapid7.com/db/vulnerabilities/cve-2026-137843/)
- [The Hacker News: New Unpatched Zimbra Flaw Lets Hackers Keep Mailbox Access Even After Password Resets](https://thehackernews.com/2026/12/new-unpatched-zimbra-flaw-lets-hackers.html)
