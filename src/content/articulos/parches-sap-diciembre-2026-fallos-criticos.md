---
title: "Parches de SAP de diciembre: fallo de nota 10 en Commerce Cloud"
description: "SAP corrige 35 fallos en diciembre, cuatro críticos: Commerce Cloud (CVSS 10), Cloud SDK, HANA y Web Dispatcher. Qué parchear primero y a quién afecta."
date: 2026-12-08T04:54:00+01:00
category: vulnerabilidades
tags: [SAP, parches, SAP Commerce Cloud, SAP HANA, CVE-2026-120171, vulnerabilidades, ERP]
author: Redacción
photo: "File:SAP AG headquarter Walldorf building 1.jpg"
imageAlt: "Sede de SAP en Walldorf (Alemania), que publica sus parches de seguridad de diciembre"
---

**SAP** ha publicado este martes 8 de diciembre sus **parches de seguridad de diciembre de 2026**, que corrigen **35 vulnerabilidades**: cuatro críticas, nueve altas y 22 medias. La más grave, **CVE-2026-120171**, tiene la nota máxima (**CVSS 10,0**) y afecta al módulo de formularios yForms de **SAP Commerce Cloud**, la plataforma de comercio electrónico de la compañía: un error de configuración permite el acceso externo sin necesidad de iniciar sesión. Por ahora no hay constancia de ataques, pero los fallos de SAP suelen atraer escaneos en pocos días.

## Los cuatro fallos críticos de los parches de SAP

![Tabla con los cuatro fallos críticos de los parches de SAP de diciembre de 2026 y qué hacer con cada uno](/img/articulos/parches-sap-diciembre-2026-fallos-criticos.png)
*Gráfico: Brecha Cero, con datos de Daily CyberSecurity y Brandefense a partir de las notas de SAP.*

- **SAP Commerce Cloud (CVE-2026-120171, CVSS 10,0).** Afecta a la versión 2211 con JDK 21. El problema está en cómo se configura yForms y deja partes del sistema accesibles desde fuera sin autenticación, con impacto total en confidencialidad, integridad y disponibilidad. Se corrige con la nota 3847861.
- **SAP Cloud SDK para JavaScript (CVE-2026-120166, CVSS 9,6).** El generador de clientes OpenAPI puede ejecutar comandos del sistema si procesa un archivo de especificación manipulado. Afecta a las versiones de la 1.41.0 a la 4.9.1 y se arregla actualizando el paquete a la **4.9.2**. Es un riesgo de cadena de suministro: basta con que un desarrollador o un sistema de integración continua genere código a partir de una especificación de terceros.
- **SAP HANA (CVE-2026-120172, CVSS 9,1).** Un error lógico accesible por los puertos SQL puede tumbar el proceso principal de la base de datos (indexserver) y filtrar contenido de memoria. Nota 3804938.
- **SAP Web Dispatcher (CVE-2026-120161, CVSS 9,0).** Corrupción de memoria al procesar el protocolo Extended Passport, solo con una configuración concreta. Nota 3808549.

El resto de la tanda incluye fallos de denegación de servicio en la librería criptográfica CommonCryptoLib (7,5), un envenenamiento de caché en NetWeaver ABAP (8,1) y fugas de información en Gateway y Message Server.

## ¿A quién afecta?

A cualquier organización con SAP, que en España incluye a buena parte de las grandes empresas del Ibex, a muchas administraciones y a miles de pymes con SAP Business One. Los más expuestos son los que tienen **tiendas en línea sobre Commerce Cloud** abiertas a internet y los equipos de desarrollo que usan el **Cloud SDK** en sus proyectos de JavaScript. En HANA, el riesgo depende de quién puede llegar a los puertos SQL: si solo los servidores de aplicación tienen acceso, el margen para un atacante se reduce mucho.

## Qué hacer: orden recomendado

1. **Commerce Cloud primero**, si hay instancias accesibles desde internet: aplicar la nota 3847861 y revisar los registros de acceso a yForms de los últimos días.
2. **Actualizar el Cloud SDK** a la 4.9.2 en todos los proyectos y canalizaciones de integración continua, y no generar código a partir de especificaciones OpenAPI de origen dudoso.
3. **HANA y Web Dispatcher**: aplicar las notas en la siguiente ventana de mantenimiento y, mientras tanto, limitar con cortafuegos el acceso a los puertos SQL.
4. Si no sabes qué es una CVE o cómo leer la puntuación CVSS, lo explicamos en [qué es una CVE](/que-es-una-cve/).

## Nuestra lectura: SAP también es una puerta trasera

Los sistemas SAP guardan nóminas, pedidos, facturas y datos de clientes, y por eso son un objetivo prioritario. No es casualidad que el grupo que reivindica el [ciberataque a Nestlé](/ciberataque-nestle-emperador-rescate/) presuma de tener «datos de SAP», ni que hace dos semanas contáramos el [hackeo a SAP en GitHub](/hackeo-sap-github-codigo-fuente/), con tokens de empleados robados. El problema habitual no es que falten parches, sino que en muchas empresas SAP se actualiza dos o tres veces al año por miedo a romper procesos críticos.

Este mes, además, coincide con el martes de parches de Microsoft y llega tras semanas de fallos explotados en cuestión de horas, como el de [TeamCity](/fallo-critico-teamcity-cve-2026-136858/). Un fallo de nota 10 sin autenticación en una tienda en línea no debería esperar al ciclo trimestral: la recomendación razonable es tratar Commerce Cloud como urgencia esta misma semana y planificar el resto con calma.

## Fuentes

- [Daily CyberSecurity (SecurityOnline): SAP December 2026 Fixes 35 Flaws, Auth Bypass CVE-2026-120171 (8 de diciembre de 2026)](https://securityonline.info/sap-december-2026-patches-cve-2026-120171/)
- [Brandefense: SAP December 2026 Security Notes (8 de diciembre de 2026)](https://brandefense.io/security-news/sap-december-2026-security-notes/)
- [SAP: Security Notes & News](https://support.sap.com/en/my-support/knowledge-base/security-notes-news.html)
