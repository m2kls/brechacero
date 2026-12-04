---
title: "Fallos de OpenEMR explotados en menos de 24 horas, también en España"
description: "VulnCheck registró 1.053 ataques contra fallos de OpenEMR, el software libre de historia clínica, en señuelos de 7 países, España incluida. Cómo protegerse."
date: 2026-12-05T00:52:00+01:00
category: vulnerabilidades
tags: [OpenEMR, VulnCheck, sanidad, historia clínica electrónica, CVE-2026-124469, inyección SQL, webshell]
author: Redacción
photo: "File:OpenEMR-Login.jpg"
imageAlt: "Pantalla de inicio de sesión de OpenEMR, el software de historia clínica cuyos fallos se están explotando"
---

Los atacantes han empezado a aprovechar **fallos de OpenEMR**, el programa libre de historia clínica electrónica y gestión de consultas médicas, en menos de un día desde que se hicieron públicos. Según un informe de la empresa VulnCheck publicado el 4 de diciembre y recogido por CyberScoop y BankInfoSecurity, sus sistemas señuelo en **siete países, entre ellos España**, recibieron 1.053 ataques contra ocho vulnerabilidades entre el 9 y el 27 de noviembre. Los intrusos robaron credenciales de bases de datos, instalaron puertas traseras (webshells) e intentaron quedarse dentro.

## Qué ha pasado con los fallos de OpenEMR

OpenEMR es gratuito y de código abierto, y lo usan unos **100.000 profesionales sanitarios** de todo el mundo, con más de 200 millones de pacientes registrados según las cifras que cita BankInfoSecurity. Sirve para citas, recetas, facturación e historias clínicas. En noviembre se publicaron **más de 100 CVE** de este programa, entre inyecciones SQL, recorridos de directorio y controles de acceso rotos.

VulnCheck desplegó instalaciones señuelo ("canarios") en España, Italia, Canadá, Japón, Australia, Reino Unido y Brasil. Los primeros ataques llegaron casi de inmediato: **cinco de los ocho fallos se atacaron en las primeras 24 horas** tras asignarse su CVE el 8 de noviembre. El más castigado fue CVE-2026-124469, una inyección SQL, con 594 intentos procedentes de una sola dirección IP en Suiza que extrajo información de la base de datos, incluida la tabla de usuarios y los hashes de sus contraseñas. En otra campaña, los atacantes pasaron de entrar a tener una webshell comprobada en **menos de cuatro minutos**.

![Cifras de los ataques contra OpenEMR registrados por VulnCheck en noviembre de 2026](/img/articulos/openemr-ataques-vulncheck.png)
*Gráfico: Brecha Cero, con datos de VulnCheck vía CyberScoop y BankInfoSecurity.*

## ¿Hay pacientes afectados?

De momento, no consta. VulnCheck subraya que sus datos proceden de sistemas trampa y que **no ha confirmado ataques contra centros sanitarios reales** ni robo de datos de pacientes. El proyecto OpenEMR añade que, en los señuelos, el atacante entró con la contraseña de administrador por defecto, y que no tiene constancia de ningún ataque contra un proveedor sanitario; pide a quien tenga pruebas que se lo comunique.

Ese detalle es importante: los ocho fallos **requieren una cuenta válida** del personal. Sin embargo, una contraseña por defecto, reutilizada o robada basta para abrir la puerta, y a partir de ahí cuatro de ellos (CVE-2026-124450, CVE-2026-124490, CVE-2026-124446 y CVE-2026-32238) permiten, según el director técnico de VulnCheck, Jacob Baines, comprometer por completo la instalación. Ninguno de los más de 200 fallos de OpenEMR de la última década figuraba a 30 de noviembre en el catálogo KEV de CISA.

## Cómo proteger una instalación de OpenEMR

1. **Actualiza a OpenEMR 8.5.0**, la versión actual, que corrige los ocho fallos (siete ya estaban resueltos en la 8.3.0 o antes).
2. **Cambia la contraseña del administrador** y elimina cualquier cuenta de pruebas o con credenciales por defecto. Activa la verificación en dos pasos para el personal; lo explicamos en [cómo proteger tus cuentas con contraseñas fuertes y 2FA](/proteger-cuentas-contrasenas-2fa/).
3. **No lo expongas a internet** si no es imprescindible: VulnCheck aconseja replantearse el acceso público. Una VPN o una lista de IP permitidas reduce mucho el riesgo.
4. **Busca archivos PHP extraños** en el directorio de la aplicación y conexiones salientes inesperadas, señales típicas de una webshell.
5. Si sospechas una intrusión, **rota las credenciales de la base de datos** y avisa a la autoridad de protección de datos: en España, una brecha con datos de salud obliga a notificar a la AEPD en 72 horas.

## Qué significa

El informe confirma algo que ya se intuía: la distancia entre publicar un fallo y explotarlo es ya de horas, y los atacantes no se limitan a los productos más populares. Un programa libre, mantenido por voluntarios y usado sobre todo por clínicas pequeñas, consultas privadas y ONG, recibe ahora la misma atención que un servidor corporativo. El agente de usuario de una herramienta de ataque ("OpenEMR-CVE-2026-124469-PoC/1.0") hace pensar a VulnCheck en código generado con IA, aunque no lo da por probado.

Nuestra lectura es que el sector sanitario en español tiene aquí un riesgo poco visible: OpenEMR está disponible en español y cualquier consulta de España o Latinoamérica puede instalarlo gratis, a menudo de la mano de un informático externo y sin un plan de actualizaciones. Tras casos como el [ciberataque a Sanitas](/ciberataque-sanitas-misanitas-dni/) o el del [CHU de Burdeos](/ciberataque-chu-burdeos-datos-pacientes/), la lección se repite: un historial médico robado no se puede "cambiar" como una contraseña, así que la prevención es la única defensa real.

## Fuentes

- [CyberScoop: Attackers move swiftly to exploit flaws in OpenEMR, open-source tool that serves 200 million patients](https://cyberscoop.com/openemr-vulnerabilities-exploited-vulncheck-cisa-kev/)
- [BankInfoSecurity: Report: OpenEMR Under Siege as Hackers Rapidly Exploit Flaws](https://www.bankinfosecurity.com/report-openemr-under-siege-as-hackers-rapidly-exploit-flaws-a-33600)
- [The Hacker Wire: CVE-2026-124469, OpenEMR critical SQLi](https://www.thehackerwire.com/cve-2026-124469-openemr-critical-sqli-exposes-patient-data-and-bcrypt-hashes/)
