---
title: "Fallos explotados en Rejetto HFS y TYPO3: CISA ordena parchear ya"
description: "CISA añade a su catálogo KEV un fallo de Rejetto HFS usado en el hackeo de servidores Check Point y otro de TYPO3 ya explotado. Versiones a instalar."
date: 2026-12-01T08:55:00+01:00
category: vulnerabilidades
tags: [CISA KEV, Rejetto HFS, TYPO3, CVE-2026-61500, CVE-2026-125160, Check Point, GT13]
author: Redacción
photo: "File:Servers in a Rack.jpg"
imageAlt: "Servidores en un armario rack, como los que ejecutan Rejetto HFS o webs con TYPO3 afectadas por fallos explotados"
---

La agencia de ciberseguridad de Estados Unidos (CISA) añadió el 30 de noviembre a su catálogo de vulnerabilidades explotadas (KEV) dos fallos de seguridad que ya se están usando en ataques reales: uno crítico en **Rejetto HTTP File Server (HFS)**, el pequeño servidor de ficheros que aprovechó el grupo GT13 en su campaña contra servidores de gestión de Check Point, y otro de gravedad media en **TYPO3**, un gestor de contenidos muy usado por universidades, administraciones y empresas europeas, también en España. La inclusión en el catálogo obliga a las agencias federales estadounidenses a parchear en plazos muy cortos y es una señal clara para cualquier organización de que debe actualizar.

## El fallo de Rejetto HFS (CVE-2026-61500)

El fallo más grave, con una puntuación de 9,3 sobre 10 (CVSS v4), afecta a las versiones de HFS de la 3.0.0 a la 3.2.0. El problema está en que el programa genera valores aleatorios de forma predecible, lo que permite a un atacante sin credenciales deducir la clave con la que se firman las cookies de sesión, hacerse pasar por administrador y, desde ahí, ejecutar código en el servidor. La corrección llegó en la versión **3.2.1**, publicada en julio, pero muchos equipos siguen sin actualizar.

La empresa VulnCheck ya detectó en octubre un uso a pequeña escala del fallo para reconocimiento. Lo que ha precipitado la alerta es su papel en el [hackeo de servidores Check Point por parte del grupo GT13](/hackeo-servidores-check-point-gt13/), documentado por GreyNoise: los atacantes comprometieron un servidor HFS a través de este fallo y lo usaron como repetidor para enviar órdenes y sacar datos robados. GreyNoise matiza que HFS no fue la puerta de entrada a los servidores de Check Point, a los que los intrusos ya tenían acceso por una vía que no se ha podido determinar. Esa campaña afectó a al menos 22 organizaciones de 17 países, de sectores como la banca, la energía, el transporte o la administración.

CISA ha dado a las agencias federales hasta el **3 de diciembre** para corregir el fallo, un plazo de solo tres días.

## El fallo de TYPO3 (CVE-2026-125160)

El segundo fallo, con una puntuación de 6,3, es menos grave pero ya se aprovecha en ataques, según reconoció el propio proyecto TYPO3 en su aviso del 17 de noviembre (TYPO3-core-sa-2026-029). Algunos mensajes de error revelan información sensible, como la ruta donde se guardan los archivos subidos o la dirección pública de un fichero cargado por el atacante, lo que en ciertas configuraciones puede facilitar ataques de [cross-site scripting (XSS)](/que-es-xss-cross-site-scripting/).

Está corregido en las versiones **10.4.63 ELTS, 11.5.57 ELTS, 12.4.52 ELTS, 13.4.40 LTS y 14.3.12 LTS**. El plazo de CISA para las agencias federales termina el **14 de diciembre**. No hay indicios de que este fallo tenga relación con la campaña contra Check Point.

## ¿Estoy afectado? Qué hacer ahora

Si tu organización usa alguno de estos productos, conviene actuar sin esperar:

- **Rejetto HFS**: actualiza a la versión 3.2.1 o posterior. Si el servidor ha estado expuesto a Internet con una versión vulnerable, parchear no basta: revisa cuentas de administrador, inicios de sesión, cambios de configuración y conexiones salientes extrañas, porque un HFS comprometido puede estar sirviendo de relé para otros ataques. Mejor aún, no lo dejes accesible desde Internet si no es imprescindible.
- **Servidores de gestión de Check Point**: revisa la actividad de los administradores y cualquier cambio no autorizado en políticas, certificados o en la autoridad certificadora interna.
- **TYPO3**: instala la versión de seguridad que corresponda a tu rama. El proyecto recuerda que los ficheros de la carpeta de subidas deben servirse con una política de seguridad de contenidos (CSP) restrictiva; el `.htaccess` que trae TYPO3 lo hace en Apache, pero en nginx hay que configurarlo a mano.

Los plazos de CISA solo obligan a las agencias federales de EE. UU., pero el catálogo KEV es una de las mejores listas para priorizar parches en cualquier empresa: si un fallo aparece ahí, alguien ya lo está explotando. Si quieres entender cómo se numeran y puntúan estos fallos, lo explicamos en [qué es una CVE](/que-es-una-cve/).

## Fuentes

- [The Hacker News: Hackers Exploit Rejetto HFS to Target Check Point Servers as CISA Flags Two Flaws](https://thehackernews.com/2026/12/hackers-exploit-rejetto-hfs-to-target.html)
- [Techgenyz: CISA Flags Rejetto HFS Flaw After Attacks on Check Point Servers](https://techgenyz.com/rejetto-hfs-vulnerability-cve-2026-61500/)
- [CISA: Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
