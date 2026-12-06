---
title: "Fallos de PingIDM explotados: CISA da tres días para parchear"
description: "CISA añade dos fallos críticos de PingIDM (antes ForgeRock IDM) y el de Azure API Management a su lista de explotados. Qué versiones afecta y qué revisar ya."
date: 2026-12-06T02:54:00+01:00
category: vulnerabilidades
tags: [PingIDM, Ping Identity, ForgeRock, CISA KEV, Azure API Management, gestión de identidades, CVE-2026-80325]
author: Redacción
photo: "File:Username and password 20170626.jpg"
imageAlt: "Pantalla de usuario y contraseña, el tipo de acceso que gestionan plataformas de identidad como PingIDM"
---

Los **fallos de PingIDM** han pasado en dos días de aviso técnico a alerta roja. La agencia de ciberseguridad de Estados Unidos (CISA) añadió el 4 de diciembre a su catálogo de vulnerabilidades explotadas (KEV) dos fallos críticos de **PingIDM**, la plataforma de gestión de identidades de Ping Identity conocida antes como ForgeRock Identity Management, junto con el fallo de **Azure API Management Classic** que ya se usó contra eléctricas noruegas. Las agencias federales tienen hasta el **7 de diciembre** para corregirlos: un plazo de solo tres días, muy por debajo de las dos o tres semanas habituales, que indica lo serio que considera CISA el riesgo.

## Qué fallos de PingIDM se están explotando

Los dos se publicaron el 2 de diciembre, tienen una puntuación CVSS 4.0 de **9,3** y los descubrió Bruno Mendes, investigador de la empresa portuguesa Ethiack:

- **CVE-2026-80325**: un usuario autenticado puede abusar de la validación de objetos de política para **ejecutar scripts arbitrarios en el servidor IDM** y hacerse con el control de la aplicación.
- **CVE-2026-80326**: un usuario con pocos privilegios puede **saltarse los controles de acceso por campo** copiando objetos gestionados y escalar privilegios.

Ninguno de los dos se puede explotar sin cuenta, pero en una plataforma de identidades eso es un consuelo menor: PingIDM suele dar de alta a empleados, clientes o proveedores, y cualquiera de esas cuentas con pocos permisos podría servir de punto de partida. Ni CISA ni Ping Identity han publicado indicadores de compromiso, víctimas o autoría.

![Tabla con los fallos de PingIDM y Azure API Management añadidos al catálogo KEV de CISA el 4 de diciembre de 2026](/img/articulos/pingidm-azure-kev-cves.png)
*Gráfico: Brecha Cero, con datos de CISA, Ping Identity (registros CVE) y Microsoft.*

## ¿Qué versiones de PingIDM están afectadas?

Según los registros CVE publicados por Ping Identity, están afectadas las ramas **7.0 a 8.1**. Para CVE-2026-80325, las instalaciones nuevas de **8.1.2, 8.0.3 y 7.5.4** no son vulnerables por defecto, pero quien actualice desde una versión anterior **tiene que aplicar además un cambio de configuración**: subir de versión no basta. Los detalles están en el aviso PingIDM-SECADV202607 del portal de soporte de Ping Identity, que requiere iniciar sesión, y los parches, en su portal de descargas.

## El fallo de Azure API Management, también en la lista

El tercer fallo, **CVE-2026-139934** (CVSS 9,8), afecta solo al nivel Classic de Azure API Management y permite a un atacante sin credenciales hacer operaciones de administrador, incluida la gestión de secretos. Ya contamos que se usó para [robar claves a clientes de Azure como Equinor](/fallo-azure-api-management-secretos/). Microsoft lo corrigió en su plataforma el 19 de noviembre, pero recuerda que el arreglo no anula las credenciales ya robadas: hay que rotar los secretos de APIM y los de Azure Key Vault a los que apunta, y revisar la actividad de los sistemas a los que dan acceso.

## Qué significa

Que los atacantes apunten a la gestión de identidades tiene lógica: quien controla el sistema que da de alta usuarios y reparte permisos controla todo lo demás. PingIDM no es un producto doméstico, pero está muy presente en banca, aseguradoras, telecos y administraciones, también en España y Latinoamérica, a menudo heredado de despliegues de ForgeRock anteriores a la fusión de 2023. Esos despliegues antiguos son justo los que más riesgo tienen de quedarse sin actualizar.

El detalle del cambio de configuración es el que más nos preocupa. Muchos equipos marcan un fallo como resuelto cuando el inventario muestra la versión nueva, y aquí eso daría una falsa sensación de seguridad. El plazo de tres días de CISA solo obliga a agencias federales de EE. UU., pero es una buena vara de medir para cualquier organización.

## Qué hacer ahora

- **Inventaria** si usas PingIDM o ForgeRock IDM, incluidas instancias de pruebas o heredadas, y comprueba la versión. Si no sabes interpretar un aviso, repasa [qué es una CVE y cómo leerlo](/que-es-una-cve/).
- **Actualiza y aplica el cambio de configuración** que indica el aviso de Ping Identity; verifica después que la política queda activa.
- **Revisa cuentas con pocos privilegios** y registros del servidor IDM en busca de scripts o cambios de permisos inesperados desde finales de noviembre.
- **En Azure**, si usas APIM Classic, rota secretos aunque la plataforma ya esté parcheada.

## Fuentes

- [CISA: CISA Adds Three Known Exploited Vulnerabilities to Catalog (4-dic-2026)](https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog)
- [The Hacker News: CISA Warns of 3 Critical PingIDM and Azure API Management Flaws Under Active Exploitation](https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html)
- [SecurityOnline CVE Watchtower: CVE-2026-80325](https://securityonline.info/cve-watchtower/cve-2026-80325/)
- [SecurityOnline CVE Watchtower: CVE-2026-80326](https://securityonline.info/cve-watchtower/cve-2026-80326/)
- [Microsoft: guía de actualizaciones de seguridad, CVE-2026-139934](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-139934)
