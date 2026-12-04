---
title: "Fallo de Acronis Backup para cPanel explotado: actualiza ya el plugin"
description: "El fallo CVE-2026-87887 del plugin Acronis Backup para cPanel/WHM y Plesk ya se explota y CISA lo ha añadido al KEV. Estas son las versiones seguras."
date: 2026-12-05T00:53:00+01:00
category: vulnerabilidades
tags: [Acronis, cPanel, Plesk, CVE-2026-87887, hosting, copias de seguridad, CISA KEV]
author: Redacción
featured: true
photo: "File:Protasov Stanislav Acronis 240216 16083.jpg"
imageAlt: "Stanislav Protasov, cofundador de Acronis, empresa cuyo plugin de copias de seguridad para cPanel tiene un fallo explotado"
---

Acronis ha confirmado que un **fallo en su plugin Acronis Backup para cPanel & WHM** se está aprovechando en ataques reales. La vulnerabilidad, registrada como **CVE-2026-87887** (CVSS 7,5), permite a un atacante remoto y sin credenciales acceder a información sensible del servidor. La empresa publicó el aviso el 3 de diciembre y ese mismo día la agencia estadounidense CISA la incluyó en su catálogo de fallos explotados (KEV). Es el segundo día cero de este plugin en apenas tres meses, y afecta de lleno a empresas de alojamiento web y a quien gestiona su propio servidor con cPanel o Plesk.

## Qué es el fallo de Acronis Backup CVE-2026-87887

El plugin sirve para hacer copias de seguridad de las cuentas alojadas en servidores con los paneles cPanel & WHM o Plesk (Linux), muy extendidos en el hosting compartido. Según el aviso SEC-12645 de Acronis, el problema es una **autorización incorrecta** (CWE-863): ciertas funciones del plugin no comprobaban bien quién las llamaba. El resultado es una **revelación de información** que se puede provocar a distancia, sin iniciar sesión, sin interacción del usuario y con poca complejidad.

Acronis asegura que el impacto se limita a la confidencialidad, sin daños a la integridad ni a la disponibilidad, y que la explotación detectada se ha producido en **"ataques limitados y dirigidos"**. No ha explicado qué datos se han filtrado, cuántos servidores se han visto afectados ni quién está detrás, y tampoco ha publicado indicadores de compromiso. SecurityWeek recuerda que la empresa no ha dado detalles técnicos.

![Cronología del fallo de Acronis Backup para cPanel y versiones que hay que instalar](/img/articulos/acronis-backup-cpanel-versiones.png)
*Gráfico: Brecha Cero, con datos de Acronis, SecurityWeek y CISA.*

## ¿Estoy afectado?

Si tu servidor usa el plugin de Acronis, revisa la versión instalada:

- **cPanel & WHM, rama 1.9.3**: vulnerables las compilaciones anteriores a **1.9.3.1031**.
- **cPanel & WHM, rama 1.9.4**: vulnerables todas hasta la **1.9.4.1022**, y en el momento del aviso **no había parche** para esta rama.
- **Extensión para Plesk (Linux)**: vulnerables las anteriores a **1.8.12.659**.

Si solo tienes una web en un hosting compartido, no puedes actualizar el plugin tú mismo: es tarea de tu proveedor. Lo razonable es preguntarle si usa Acronis Backup y si ya ha aplicado la corrección.

## Cómo protegerte

1. **Actualiza** a 1.9.3.1031 en cPanel & WHM o a 1.8.12.659 en Plesk. Si la nueva versión no aparece todavía en el catálogo de extensiones de Plesk, Acronis indica que se instale a mano.
2. Si estás en la rama **1.9.4**, Acronis recomienda **volver a la 1.9.3.1031** corregida hasta que publique compilaciones 1.9.4 parcheadas. El aviso incluye el procedimiento de instalación de la versión anterior, que debe hacerse como administrador del servidor.
3. **Revisa los planes de protección** en busca de cambios que no hayas hecho y las **opciones de copia de seguridad** por si alguien ha añadido comandos previos o posteriores desconocidos. Es la señal de abuso que señala la propia Acronis.
4. Como el fallo expone información, **cambia las credenciales** que el plugin y el panel guardan (claves de acceso a la nube de copias, contraseñas de cuentas) si encuentras algo raro.
5. Comprueba también el fallo anterior, CVE-2026-87886, corregido en septiembre: si el servidor se quedó atrás, puede tener los dos abiertos.

Si quieres entender qué significan el CVSS y el catálogo KEV, lo explicamos en [qué es una CVE y cómo se mide su gravedad](/que-es-una-cve/).

## Qué significa

Las herramientas de copia de seguridad son un objetivo muy atractivo: tienen permisos altos, ven todos los datos de todas las cuentas y suelen guardar claves para enviar las copias a otro sitio. Que el mismo plugin acumule dos fallos explotados en tres meses (el de septiembre permitía escalar privilegios en local) sugiere que hay atacantes estudiándolo a fondo. Acronis no ha dicho si son los mismos ni si se han combinado ambos fallos, pero la combinación de "leer información desde fuera" y "subir privilegios desde dentro" es justo la que permite tomar un servidor entero.

Nuestra lectura es que el riesgo en España se concentra en pequeñas empresas de hosting y agencias que gestionan servidores con cPanel o Plesk para sus clientes. Es el mismo patrón que vimos con el [fallo de WP Rocket explotado en webs WordPress](/fallo-wp-rocket-cve-2026-125812-explotado/) o con [Movable Type](/fallo-movable-type-cve-2026-125615-explotado/): un componente auxiliar instalado en miles de servidores y olvidado en las actualizaciones. Si tu servidor es de los que se actualizan "cuando hay tiempo", este es el plugin que conviene revisar hoy.

## Fuentes

- [Acronis: aviso de seguridad SEC-12645](https://security-advisory.acronis.com/advisories/SEC-12645)
- [SecurityWeek: Another Acronis Backup Plugin Zero-Day Exploited in Attacks](https://www.securityweek.com/another-acronis-backup-plugin-zero-day-exploited-in-attacks/)
- [CISA: CISA Adds One Known Exploited Vulnerability to Catalog (3 de diciembre de 2026)](https://www.cisa.gov/news-events/alerts/2026/12/03/cisa-adds-one-known-exploited-vulnerability-catalog)
- [BreachNews: Acronis cPanel Backup Plugin CVE-2026-87887 Exploited](https://breachnews.com/cyber-attacks/acronis-cpanel-backup-plugin-cve-2026-87887-exploited/)
- [The Hacker News: Hackers Target Acronis Backup Plugin for cPanel and WHM](https://thehackernews.com/2026/12/hackers-target-acronis-backup-plugin.html)
