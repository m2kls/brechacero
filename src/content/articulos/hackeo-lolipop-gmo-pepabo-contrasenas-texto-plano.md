---
title: "Hackeo a Lolipop (GMO Pepabo): 516.000 clientes y 118.000 contraseñas en texto plano"
description: "El hackeo a Lolipop, el hosting japonés de GMO Pepabo, expone 516.564 registros y 118.100 contraseñas guardadas en texto plano. Qué ha pasado y qué revisar."
date: 2026-11-30T04:54:00+01:00
category: noticias
tags: [Lolipop, GMO Pepabo, filtración, contraseñas, hosting, Japón]
author: Redacción
photo: "File:Datacenter Server Racks (22370909788).jpg"
imageAlt: "Racks de servidores en un centro de datos, como los que alojan el hosting Lolipop"
---

El hackeo a Lolipop, uno de los servicios de alojamiento web más veteranos de Japón, ha dejado al descubierto **516.564 registros de clientes** y, lo que es más grave, **118.100 contraseñas que estaban guardadas en texto plano**, sin cifrar ni convertir en hash. GMO Pepabo, la empresa del grupo GMO que gestiona el servicio, detectó el 24 de noviembre descargas sospechosas desde su plataforma interna de análisis de datos y lo hizo público el 27 de noviembre. El caso se ha convertido este fin de semana en uno de los más comentados en la prensa tecnológica japonesa por un motivo evidente: guardar contraseñas legibles es una mala práctica que el sector da por superada desde hace años.

## Qué ha pasado en Lolipop

Según la información publicada por GMO Pepabo y recogida por ITmedia, el 24 de noviembre los registros de auditoría de su plataforma de análisis de datos mostraron descargas que no cuadraban. Ese mismo día la empresa desactivó las credenciales usadas en el acceso y bloqueó la vía de entrada; el 25 de noviembre forzó el cambio de las contraseñas afectadas, de modo que las antiguas ya no sirven, y comunicó el incidente al Ministerio de Asuntos Internos y Comunicaciones de Japón.

La compañía no ha explicado cómo entraron los atacantes en sus sistemas internos, para evitar que otros repitan la técnica. Sí ha aclarado que **el origen no está en la configuración de las webs de los clientes**.

Los servicios afectados son cuatro: el alojamiento compartido Lolipop! Rental Server, Lolipop! DeployNow, Lolipop! AI Homepage y Lolipop! AI Agent Cloud. Pepabo también revisó el registrador de dominios Muumuu Domain y el hosting Heteml, sin encontrar por ahora cambios no autorizados en dominios. Lolipop cumple 25 años y unos 2,5 millones de personas lo han usado desde 2001.

## ¿Qué datos se han filtrado de Lolipop?

Los 516.564 registros incluyen nombre, código postal, prefectura y dirección de correo electrónico. La fecha de nacimiento aparece solo en las cuentas contratadas antes de agosto de 2014 y en las que se dieron de alta a través de Muumuu Domain. Por un fallo interno, también se conservaban datos de algunos clientes que ya se habían dado de baja. No hay datos de tarjetas ni de cuentas bancarias.

Las 118.100 contraseñas en texto plano se reparten así, según ITmedia y Data is CITY:

- **105.608** usuarios y contraseñas de **autenticación básica** (Basic auth) que los propios clientes configuraban para proteger zonas privadas de sus webs.
- **8.322** contraseñas iniciales de **FTP/WebDAV** asignadas por Pepabo al contratar.
- **4.170** contraseñas iniciales del **panel de usuario** de quienes se dieron de alta desde Muumuu Domain.

Las contraseñas que los clientes cambiaron después no están incluidas. Pepabo asegura que no ha detectado uso indebido de los datos ni su publicación en internet, y que revisará cómo almacena contraseñas en todos sus servicios.

## ¿Por qué es grave guardar contraseñas en texto plano?

Una contraseña bien almacenada se guarda como un hash con sal: si alguien roba la base de datos, no puede leerla directamente y tiene que dedicar mucho tiempo a intentar descifrarla. En texto plano, en cambio, el atacante tiene la clave lista para usar. Y como mucha gente reutiliza contraseñas, una credencial de autenticación básica de una web puede servir también para entrar en el correo, en otra web o en un panel de administración. Explicamos este riesgo en detalle en [nuestra guía para proteger tus cuentas con contraseñas fuertes y 2FA](/proteger-cuentas-contrasenas-2fa/).

## ¿Estoy afectado y qué tengo que hacer?

Pepabo está avisando por correo a los afectados desde support@lolipop.jp, aunque recuerda que ese remitente puede falsificarse. Si tienes o has tenido una web en Lolipop, o la gestionas para un cliente:

- **Entra en el panel por la web oficial**, no desde enlaces de correos, y fija una contraseña nueva si te han obligado a cambiarla.
- **Cambia esa misma contraseña en cualquier otro servicio** donde la hayas reutilizado. Un [gestor de contraseñas](/mejores-gestores-de-contrasenas/) evita este problema en el futuro.
- **Si nunca cambiaste la contraseña inicial de FTP o del panel**, da por hecho que estaba en la lista.
- **Revisa tu web**: como las claves robadas funcionaron hasta el 25 de noviembre, conviene buscar archivos PHP desconocidos o modificados recientemente, redirecciones extrañas en .htaccess, tareas cron o reenvíos de correo que no reconozcas, y cambiar también las credenciales de la base de datos, WordPress y claves de API guardadas en el servidor.
- **Si eres una agencia o desarrollador**, comprueba si configuraste autenticación básica en webs de clientes y avísales.

Pepabo no pedirá nunca contraseñas ni números de tarjeta por correo o teléfono, así que cualquier mensaje que lo haga es un intento de fraude.

## Fuentes

- [ITmedia NEWS: 老舗レンタルサーバ「ロリポップ！」に不正アクセス 平文保存のパスワード約12万件など流出](https://www.itmedia.co.jp/news/article/2611/30/2000003538/)
- [Data is CITY (Teleport): ロリポップ！の利用者 516,564件の情報が漏れた](https://teleport.jp/dataiscity/news-lolipop-leak/)
- [GMO Pepabo: comunicado del 27 de noviembre](https://pepabo.com/news/information/202611271430/)
- [Lolipop!: aviso y preguntas frecuentes](https://lolipop.jp/info/news/8279/)
