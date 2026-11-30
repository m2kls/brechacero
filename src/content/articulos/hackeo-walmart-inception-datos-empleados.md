---
title: "Hackeo a Walmart: Inception publica 58 GB de documentos internos"
description: "El grupo Inception dice haber filtrado 58 GB de Walmart: documentos de RR. HH., memorandos y fotos internas. Walmart no lo confirma. Qué se sabe y qué no."
date: 2026-11-30T16:55:00+01:00
category: noticias
tags: [Walmart, Inception, filtración, extorsión, ShinyHunters, vishing, Estados Unidos]
author: Redacción
photo: "File:Walmart exterior.jpg"
imageAlt: "Fachada de una tienda Walmart, empresa que el grupo Inception dice haber hackeado"
---

El grupo de extorsión **Inception** ha añadido a **Walmart**, la mayor cadena de supermercados del mundo, a su web de filtraciones y asegura haber publicado ya **58 GB de datos corporativos**: más de 117.000 archivos con documentos de recursos humanos, memorandos internos y fotografías. La entrada apareció en la madrugada del lunes 30 de noviembre (hora de la costa este de EE. UU.) marcada como "filtrada" y con el plazo de negociación vencido. Walmart no ha hecho ninguna declaración pública, y nada de lo que se cuenta sobre el contenido está verificado de forma independiente.

## Qué dice Inception que robó a Walmart

Según la ficha del grupo, recogida por BreachNews y por el servicio de seguimiento QPulse, el paquete se divide en dos grandes bloques:

- **21.389 documentos corporativos (36 GB)**: formularios de salarios y horarios de recursos humanos, avisos firmados de relaciones laborales, procedimientos internos, memorandos de estrategia de directivos, manuales de la cadena de suministro y planos de locales.
- **95.803 archivos multimedia (22 GB)**: imágenes de la intranet, material de formación y de marketing y fotos hechas con móviles que, según los delincuentes, conservan los metadatos con la ubicación GPS.

El grupo dice tener también el volcado del portal de soporte interno vinculado a un único empleado, un ingeniero de software, con 339 incidencias, 308 solicitudes y 42 adjuntos, además de avisos laborales de ocho tiendas concretas.

Lo que **no** reivindica es igual de importante: no habla de datos de clientes, ni de tarjetas de pago, ni de socios de Sam's Club. Tampoco explica cómo consiguió los archivos ni pide una cifra concreta.

## ¿Están afectados los clientes de Walmart?

Con lo que se sabe hoy, no hay indicios de que los datos de compradores estén en la filtración. Los más expuestos serían **empleados** de la compañía, cuyos datos laborales o fotos podrían aparecer en los documentos. Walmart no opera supermercados con su marca en España, pero sí es un gigante del comercio electrónico con clientes en todo el mundo, y cualquier filtración de procedimientos internos facilita después estafas más creíbles que se hacen pasar por la empresa.

Conviene recordar que no es la primera reivindicación contra Walmart este mes: el 9 de noviembre el grupo N0n la incluyó en su lista, pero los investigadores solo encontraron una muestra limitada de unos 78 nombres y correos de empleados. No hay pruebas públicas de que ambos casos estén relacionados.

## Quién es Inception y por qué preocupa

Inception es la marca de extorsión que más ruido está haciendo en noviembre. Su web apareció a mediados de mes y ya lista a 13 grandes empresas, entre ellas [GoDaddy, que confirmó que investiga](/filtracion-godaddy-inception-datos/), [Verisk](/hackeo-verisk-inception-contratos-seguros/), McDonald's y Restaurant Brands International. Okta atribuyó el 23 de noviembre esta web, "muy probablemente", a un grupo escindido de ShinyHunters, algo que Inception niega.

Su método, según [Okta](/okta-shinyhunters-inception-vishing/), es el *vishing*: llaman a empleados haciéndose pasar por el soporte técnico, les llevan a una página falsa de inicio de sesión único (SSO) para robar la contraseña y el código de un solo uso y, con esa sesión, descargan datos de aplicaciones en la nube. Encaja con el tipo de material que dice tener de Walmart: documentos y archivos de herramientas internas, no bases de datos de clientes.

## Cómo protegerse frente a ataques como este

Para las empresas, la lección de la oleada de Inception es que el eslabón débil es la llamada telefónica:

- Establecer que **el soporte técnico nunca pide** contraseñas ni códigos por teléfono, y que cualquier petición así se verifica devolviendo la llamada a un número interno.
- Usar **llaves de seguridad FIDO2 o passkeys** para el SSO, que no se pueden reutilizar desde una web falsa, en lugar de códigos SMS o de aplicación.
- Vigilar descargas masivas desde aplicaciones en la nube y sesiones nuevas desde ubicaciones inusuales.

Para los empleados y clientes, lo prudente es desconfiar de correos o llamadas que citen procedimientos internos o datos laborales para pedir información. Repasa nuestra guía para [detectar el phishing](/como-detectar-phishing/) y [proteger tus cuentas con 2FA](/proteger-cuentas-contrasenas-2fa/).

## Fuentes

- [BreachNews: Inception Extortion Group Claims It Leaked 58GB of Walmart Corporate Data](https://breachnews.com/breaches/walmart-inception-leak-site-claim/)
- [QPulse: Inception Ransomware Group Claims Data Breach of Walmart, Inc.](https://qpulse.quasarcybertech.com/news/9383/inception-ransomware-group-claims-data-breach-of-walmart-inc)
- [Okta Threat Intelligence: former ShinyHunters cluster moves to new Inception site](https://www.okta.com/blog/threat-intelligence/former_shinyhunters_cluster_moves_to_new_inception_site/)
- [SecurityWeek: ShinyHunters claims comeback as Inception group denies ties](https://www.securityweek.com/shinyhunters-claims-comeback-new-inception-group-rejects-alleged-ties/)
