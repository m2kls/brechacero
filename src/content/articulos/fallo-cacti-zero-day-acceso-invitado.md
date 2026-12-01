---
title: "Fallo en Cacti 1.2.31 (4HTTP2SHELL): ya lo explotan y sale el parche 1.2.32"
description: "El fallo 4HTTP2SHELL de Cacti 1.2.31 ya se explota: casi 1.800 intentos de ataque. Cacti lo corrige en la 1.2.32. Qué versiones afecta y cómo protegerte."
date: 2026-11-27T10:57:00+01:00
updated: 2026-12-01T06:56:00+01:00
category: vulnerabilidades
tags: [Cacti, 4HTTP2SHELL, zero-day, vulnerabilidades, monitorización de redes, inyección SQL, servidores, Linux]
author: Redacción
photo: "File:Cacti (software) screenshot.png"
imageAlt: "Captura de Cacti, la herramienta de monitorización de redes afectada por un fallo zero-day"
---

Un investigador ha publicado los detalles y una prueba de concepto de un **fallo zero-day en Cacti 1.2.31**, la última versión de esta popular herramienta de código abierto para monitorizar redes. El error permite a un atacante sin usuario ni contraseña ejecutar comandos en el servidor, pero solo cuando el administrador ha activado la cuenta de invitado. Se hizo público el 26 de noviembre, todavía no tiene identificador CVE y, según las informaciones publicadas, no hay parche oficial.

**Actualización (1 de diciembre):** el fallo ya se está **explotando en ataques reales**. La empresa Previdian detectó los primeros intentos el 27 de noviembre, un día después de publicarse la prueba de concepto, y ha contado casi **1.800 intentos** desde entonces, según SecurityWeek. Cacti ha publicado su aviso oficial (GHSA-5x85-g4vc-gq53, gravedad alta, CVSS 8.8, aún sin CVE): reconoce una inyección SQL que permite a cualquier usuario con permisos normales convertirse en administrador y ejecutar comandos, afecta a **todas las versiones hasta la 1.2.31** y se corrige en **Cacti 1.2.32**, con parches ya disponibles para la rama 1.2.x. El fallo lo había comunicado en privado el 19 de noviembre el ingeniero Amdadul Bari, antes de que otro investigador publicara la cadena de ataque con el usuario invitado. Si usas Cacti, actualiza ya; las medidas de abajo siguen valiendo mientras tanto.

## Qué es Cacti y por qué importa este fallo

Cacti se usa desde hace más de veinte años para dibujar gráficas del tráfico y el estado de routers, switches, servidores y enlaces. Es habitual en proveedores de internet, universidades, administraciones y departamentos de sistemas de todo tipo de empresas, también en España. Para hacer su trabajo, Cacti suele guardar credenciales SNMP y otros datos de acceso a los equipos de red que vigila, así que un servidor de Cacti comprometido es una muy buena puerta de entrada al resto de la infraestructura.

El investigador, que firma como "ek0ms savi0r", ha bautizado el problema con nombres como 4HTTP2ROOT, porque bastan cuatro peticiones web para llegar a ejecutar órdenes en el sistema. The Hacker News y la firma watchTowr se han hecho eco del hallazgo, y la empresa Previdian asegura haber reproducido el resultado en laboratorio.

## Cómo funciona el fallo de Cacti (sin entrar en detalles)

A grandes rasgos, se trata de una **inyección SQL de segundo orden**: el usuario invitado puede guardar en uno de sus ajustes un valor que debería ser un número y no lo es. Ese valor no se valida bien, acaba metido en una consulta a la base de datos y, más tarde, el proceso que recoge las métricas (el *poller*) ejecuta un comando almacenado en esa base de datos. La suma de varios descuidos pequeños termina en ejecución de código con los permisos del usuario con el que corre Cacti.

Si Cacti se ejecuta como root, el atacante obtiene control total del servidor. Si corre con un usuario sin privilegios, el daño es menor, pero sigue pudiendo leer las credenciales de los equipos monitorizados o alterar los datos para que no salten las alertas. Si quieres repasar en qué consiste este tipo de ataque, lo explicamos en [qué es una inyección SQL y cómo se previene](/que-es-inyeccion-sql/).

## ¿Estoy afectado?

Lo estás si se cumplen dos condiciones:

- Usas **Cacti 1.2.31 o anterior** sin el parche (el aviso oficial incluye todas las versiones hasta la 1.2.31).
- Tienes **activado el acceso de invitado** (sin él, el atacante necesita una cuenta normal de Cacti, pero el fallo sigue ahí), que permite ver gráficas sin iniciar sesión. Viene desactivado por defecto, pero muchos administradores lo encienden para compartir paneles con otros equipos o mostrarlos en una pantalla.

Como era de esperar con una prueba de concepto pública, los ataques llegaron en un día. Todavía no hay CVE asignado, pero sí una puntuación oficial de 8,8 sobre 10; si quieres saber cómo se leen, lo contamos en [qué es una CVE y cómo leer su puntuación](/que-es-una-cve/).

## Cómo protegerte del fallo 4HTTP2SHELL de Cacti

1. **Actualiza a Cacti 1.2.32** o aplica el parche de tu rama en cuanto puedas. Es la única solución completa.
2. **Desactiva la cuenta de invitado.** En la configuración de autenticación de Cacti, quita el usuario invitado y desactívalo también en la gestión de usuarios. Después abre una ventana privada del navegador y comprueba que ya no se puede ver nada sin iniciar sesión.
3. **No expongas Cacti a internet.** Limita el acceso a la interfaz web a la red de gestión o a una VPN con autenticación.
4. **No lo ejecutes como root.** Cacti y su *poller* deberían correr con un usuario sin privilegios.
5. **Revisa la configuración y los procesos.** Busca valores extraños en los ajustes de usuario y en la configuración del *poller*, y procesos inesperados lanzados por el usuario de Cacti.
6. **Si sospechas una intrusión**, cambia todas las credenciales SNMP, SSH o de otros servicios que Cacti tuviera guardadas y revisa los equipos de red a los que podía acceder.

Desactivar el invitado corta la vía de ataque demostrada, pero no corrige el error de fondo: cualquier usuario normal podría seguir aprovechándolo, así que la actualización es imprescindible. Revisa también la tabla de ajustes de usuario (`settings_user`) en busca de valores no numéricos, como recomienda el propio proyecto. Es la misma pauta que recomendábamos esta semana con [los fallos de GeoServer ya explotados](/fallos-geoserver-explotados-parche/): lo que está expuesto a internet, primero.

## Fuentes

- [The Hacker News: Unpatched Cacti Zero-Day Enables RCE in Just Four HTTP Requests via Guest Access](https://thehackernews.com/2026/11/unpatched-cacti-zero-day-enables-rce-in.html)
- [Cryptika: Cacti 4HTTP2ROOT Zero-Day Lets Hackers Execute Commands on Network Monitoring Servers Without Login](https://www.cryptika.com/cacti-4http2root-zero-day-lets-hackers-execute-commands-on-network-monitoring-servers-without-login/)
- [Cacti: aviso de seguridad GHSA-5x85-g4vc-gq53](https://github.com/Cacti/cacti/security/advisories/GHSA-5x85-g4vc-gq53)
- [SecurityWeek: '4HTTP2SHELL' Cacti Vulnerability Exploited in Attacks](https://www.securityweek.com/4http2shell-cacti-vulnerability-exploited-in-attacks/)
- [Previdian: Cacti zero-day, what we know so far](https://blog.previdian.com/cacti-zero-day-what-we-know-so-far/)
