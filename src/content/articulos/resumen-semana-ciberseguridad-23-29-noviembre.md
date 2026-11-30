---
title: "La semana en ciberseguridad: Sanitas, 1Password, SAP y ataques con IA"
description: "Resumen de ciberseguridad del 23 al 29 de noviembre de 2026: el ataque a MiSanitas, los hackeos a 1Password, SAP y la Fuerza Aérea de EE. UU. y los parches urgentes."
date: 2026-11-30T00:58:00+01:00
category: noticias
tags: [resumen semanal, Sanitas, 1Password, SAP, ARTEX, IA, parches]
author: Redacción
photo: "File:NOIRLab HQ Server Racks (6V6A0402-CC).jpg"
imageAlt: "Armarios de servidores en un centro de datos, imagen del resumen semanal de ciberseguridad"
---

Este resumen de ciberseguridad de la semana del 23 al 29 de noviembre de 2026 recoge lo que más conviene saber si solo tienes cinco minutos: un ciberataque que toca a millones de asegurados en España, varios hackeos a empresas que guardan secretos ajenos, como 1Password o SAP, y la confirmación de que los ataques automatizados con inteligencia artificial han dejado de ser una hipótesis. Al final, los parches que no deberías dejar para mañana.

## España: Sanitas, LaLiga y una célula prorrusa en Burgos

La noticia que más afecta a lectores españoles llegó el domingo: **Sanitas** empezó a avisar a clientes de que, desde el 24 de noviembre, hubo oleadas de intentos de acceso a cuentas de su app MiSanitas y que algunos tuvieron éxito. Los atacantes se llevaron nombre, DNI y la lista de informes médicos de los perfiles afectados. La compañía no ha dicho cuántos son. Lo contamos con detalle, y con lo que conviene hacer si eres cliente, en [el ciberataque a Sanitas](/ciberataque-sanitas-misanitas-dni/).

En fútbol, el **Granada CF** confirmó que el ataque a LaLiga expuso DNI, teléfono, dirección y fecha de nacimiento de sus aficionados, y **Renfe** avisó a sus clientes de que el ciberataque de septiembre pudo exponer DNI e historial de viajes. En el lado policial, la Policía Nacional detuvo en Burgos al supuesto impulsor de la primera célula física en España del grupo prorruso **NoName057(16)**, conocido por sus ataques DDoS contra webs públicas.

## Empresas que guardan secretos de otros

Ha sido una mala semana para los proveedores en los que confían otras empresas. **1Password** confirmó que un atacante entró en sus sistemas internos a través de la cuenta de GitHub de un empleado y copió nombres y correos de clientes, aunque las bóvedas de contraseñas no se vieron afectadas. **SAP** reconoció un incidente en el que se usaron tokens robados de empleados para copiar y modificar código en su GitHub. **pCloud** confirmó el ataque a su gestor de contraseñas pCloud Pass.

La lista sigue: **Radware** dejó una API interna abierta con claves de nube de clientes, **Rackspace** cerrará su servicio Spot tras exponer secretos de Kubernetes y **Hex.pm**, el repositorio de paquetes de Elixir y Erlang, sufrió un ataque a través de un fallo de gravedad máxima. Si usas alguno de estos servicios, la recomendación común es la misma: cambia la contraseña, revisa el [segundo factor de autenticación](/proteger-cuentas-contrasenas-2fa/) y desconfía de correos que hablen del incidente.

## Gobiernos y grandes organizaciones bajo ataque

En Estados Unidos, unos intrusos accedieron al panel de control de **Cloud One**, la gran plataforma en la nube de la Fuerza Aérea, y **FinCEN**, la unidad antiblanqueo del Tesoro, desconectó sistemas tras un acceso no autorizado. En Reino Unido, el **DWP** confirmó que la caída de sus portales de pensiones y prestaciones se debió a un intento deliberado de acceso. La **FIFA** también admitió que unos ciberdelincuentes accedieron a datos personales y de negocio.

Fuera de Europa y EE. UU., destacan **Korea Post**, con datos de 113.855 clientes de su oficina de correos en internet, y una base de datos abierta de **CSC Telecom** que dejó al aire 125 millones de SMS con códigos de acceso de bancos bálticos.

## La IA ya ataca: ARTEX, Suiza y Check Point

El hilo que une varias noticias de la semana es la automatización. Microsoft publicó que seis grupos, entre ellos el chino Salt Typhoon, usan **ARTEX**, una herramienta de IA que encadena las fases de una intrusión en minutos. Suiza confirmó los primeros ataques con agentes de IA que lograron entrar en organizaciones locales y el NCSC británico alertó de un fuerte aumento. GreyNoise atribuyó a un mismo grupo, GT13, la toma de consolas de gestión de cortafuegos **Check Point** en 22 organizaciones. Para quien defiende, la consecuencia práctica es que el tiempo entre que se publica un fallo y se explota se mide ya en horas.

## Estafas de Black Friday y móviles con malware de fábrica

Fortinet contó más de 4.400 dominios maliciosos con temática de Black Friday, envíos y Navidad. Con las compras de estas semanas, conviene repasar [cómo detectar un phishing](/como-detectar-phishing/) antes de pinchar en un SMS de paquetería. Kaspersky, por su parte, detectó el malware **Keenadu** preinstalado en más de 220.000 móviles y tablets Android baratos.

## Parches urgentes de la semana

- **Drupal**: dos fallos explotados que permiten secuestrar webs; instala 11.4.14, 11.3.23 o 10.6.23.
- **NGINX2Root**: unos 10 millones de servidores siguen sin los parches del 18 de noviembre.
- **GeoServer**: CISA añadió dos fallos encadenables a su catálogo de vulnerabilidades explotadas.
- **Mitel MiCollab, Juniper y Xen Orchestra**: diez fallos explotados más en el catálogo KEV.
- **VMware vCenter**: Broadcom corrigió 23 fallos, uno de gravedad 9,8.
- **Ghostscript**: el fallo Upload2Shell (CVE-2026-125396), con detalles ya públicos; [cómo saber si te afecta](/fallo-ghostscript-upload2shell-cve-2026-125396/).

## Fuentes

- [Xataka: Sanitas confirma un ciberataque a su app y advierte de un "riesgo alto" de fraude](https://www.xataka.com/seguridad/sanitas-confirma-ciberataque-a-su-app-advierte-riesgo-alto-fraude-estafas)
- [Ministerio del Interior: la Policía Nacional frustra la primera célula de NoName057(16) en España](https://www.interior.gob.es/opencms/es/detalle/articulo/La-Policia-Nacional-frustra-la-implantacion-de-la-primera-celula-en-Espana-de-la-organizacion-ciberterrorista-NoName05716/)
- [1Password: Update on a security incident involving 1Password's backend systems](https://1password.com/blog/update-on-nov-2026-security-incident)
- [SecurityWeek: SAP confirms cyberattack, source code reportedly compromised](https://www.securityweek.com/sap-confirms-cyberattack-source-code-reportedly-compromised/)
- [CNBC: Hackers breach U.S. Air Force flagship Cloud One computing platform](https://www.cnbc.com/2026/11/27/hackers-breach-us-air-force-flagship-cloud-one-computing-platform.html)
- [Microsoft Security Blog: What defenders need to know about ARTEX](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/)
- [Security Affairs: CISA adds Drupal Core and GeoServer flaws to its KEV catalog](https://securityaffairs.com/204185/hacking/u-s-cisa-adds-drupal-core-and-geoserver-flaws-to-its-known-exploited-vulnerabilities-catalog.html)
