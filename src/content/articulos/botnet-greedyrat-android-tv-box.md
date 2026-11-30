---
title: "Botnet GreedyRat: 100.000 Android TV box venden tu conexión a escondidas"
description: "La botnet GreedyRat convierte cajas Android TV baratas en nodos que revenden ancho de banda; España es uno de los países con más tráfico. Cómo saber si te afecta."
date: 2026-12-01T00:57:00+01:00
category: noticias
tags: [GreedyRat, botnet, Android TV box, proxy residencial, XLab, QiAnXin, malware preinstalado]
author: Redacción
photo: "File:Android TV-based Tracer set top box.jpg"
imageAlt: "Una caja Android TV conectada a un televisor, el tipo de aparato que infecta la botnet GreedyRat"
---

Los investigadores de **XLab**, el laboratorio de la empresa china **QiAnXin**, han publicado este lunes 30 de noviembre un informe sobre **GreedyRat**, una botnet que lleva al menos cuatro años convirtiendo **cajas Android TV box** de bajo coste en una fuente de ingresos para sus operadores. Los aparatos infectados alquilan en segundo plano la conexión a internet de sus dueños a plataformas de "comparte tu ancho de banda", hacen clics en anuncios y sirven como teléfonos virtuales en la nube. XLab calcula, siendo conservador, **más de 100.000 nodos activos cada día**, y **España aparece entre los países con más tráfico**.

## Qué es GreedyRat y cómo gana dinero

XLab detectó la primera muestra el 14 de julio de 2026, con el nombre "daemon12138", pero las muestras más antiguas son de agosto de 2023 y uno de sus dominios de control lleva resolviendo desde noviembre de 2022. El malware instala en cada caja entre seis y ocho programas de reparto de ancho de banda, como **Pawns.app, Honeygain o Repocket**, servicios legales que pagan a quien cede su conexión para que otros la usen como proxy residencial. El problema es que aquí nadie ha dado permiso: el dinero va a cuentas de los delincuentes.

Los programas se esconden con nombres que parecen del sistema, como "systemServer7", y se reinician si alguien los detiene. En total, los investigadores identificaron 15 kits de este tipo integrados en el malware. Según el informe, una sola cuenta de Pawns.app acumuló unos 1,15 bitcoins entre enero y septiembre, y el operador ingresa en total alrededor de **500.000 yuanes al mes** (unos 65.000 euros) sumando la venta de ancho de banda, el fraude publicitario, la reventa de proxies y el alquiler de "teléfonos en la nube" montados sobre las propias cajas, que falsean su dirección MAC, su IMEI y su ubicación.

Además, el canal de control admite 24 órdenes, entre ellas instalar o borrar aplicaciones, activar la depuración por ADB y lanzar **ataques de denegación de servicio (DDoS)**. Es decir, la misma red que hoy se usa para ganar dinero podría servir mañana para tumbar webs.

## Cómo llega a las cajas Android TV

La infección no depende de que el usuario instale nada raro. XLab encontró cajas que se venden con GreedyRat ya **preinstalado** en una tienda online y una actualización de firmware de un modelo A95X F3 Air que traía la misma muestra. Los investigadores no saben todavía si el servidor de actualizaciones del fabricante fue comprometido o si el propio fabricante está implicado. El operador mantiene once canales de actualización distintos, y aunque uno de sus dominios principales fue intervenido el 9 de noviembre, puede seguir enviando código a través del firmware.

Es el mismo patrón que ya vimos con la [botnet BadBox 3.0](/badbox-3-botnet-android-tv-box/) y con el [malware Keenadu preinstalado en Android](/keenadu-malware-preinstalado-android/): dispositivos baratos, sin marca conocida y sin actualizaciones de Google, que salen de fábrica con la puerta abierta.

## ¿Estoy afectado? Modelos y señales de alerta

El informe cita como infectados modelos como **T95MAX, T95N, MXQ PRO, A95X F3 y HK1 RBOX**, además de proyectores hy320 con firmware TXCZ. El 83,4 % de las más de 660.000 direcciones MAC recogidas empiezan por uno de estos prefijos: **C4:2A:FE, CC:F3:05, 00:1A:79 y 68:1D:EF**. Puedes ver la MAC de tu caja en los ajustes de red o en la lista de dispositivos conectados de tu router.

Conviene tomarlo con cautela: ese prefijo indica quién registró el bloque de direcciones, no la marca de la caja, así que coincidir con él es un motivo para mirar más de cerca, no una prueba de infección. Otras señales son que la caja se congele o vaya lenta sin motivo, que el router muestre tráfico constante aunque no estés viendo nada o que aparezcan aplicaciones que no reconoces.

Por países, Brasil concentra el 19,4 % de las peticiones DNS de la botnet, seguido de Sudáfrica, Colombia, Venezuela, Argentina y España, con un 4,4 %. Estados Unidos, con un 4,2 %, es el país que más ancho de banda y dinero genera.

## Qué hacer si tienes una de estas cajas

- **Desconéctala de la red** si es uno de los modelos citados o si su MAC coincide con los prefijos y notas comportamientos raros. Una caja con firmware comprometido no se limpia con un antivirus ni con un restablecimiento de fábrica, porque el malware vive en la propia imagen del sistema.
- **Sustitúyela por un dispositivo certificado**: los que llevan Google TV o Android TV oficial, o los de las grandes marcas, reciben parches y pasan los controles de Google Play Protect.
- **Aísla los aparatos baratos** en la red de invitados del router, para que no puedan ver tus ordenadores ni tu móvil.
- **Desconfía de las cajas "con todo incluido"** que prometen canales gratis: suelen ser las que traen sorpresas de fábrica.

Tener una de estas cajas no solo gasta tu conexión: el tráfico de otros sale con tu IP, de modo que si alguien la usa para fraudes o ataques, el rastro lleva a tu casa. Para entender mejor por qué el router es la primera línea de defensa, repasa [qué es un puerto en redes](/que-es-un-puerto-redes/).

## Fuentes

- [XLab (QiAnXin): GreedyRat, monetización maliciosa a gran escala abusando de ecosistemas comerciales legítimos](https://blog.xlab.qianxin.com/greedyrat-large-scale-malicious-resource-monetization-through-the-abuse-of-legitimate-commercial-ecosystems/)
- [The Hacker News: GreedyRat Botnet Turns Hijacked Android TV Boxes into Cash](https://thehackernews.com/2026/11/greedyrat-botnet-turns-hijacked-android.html)
