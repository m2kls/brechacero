---
title: "Skimmer en Samsonite, Revolve y Lascana: robaban tarjetas desde el móvil"
description: "Un skimmer WebRTC se coló en el pago móvil de Samsonite, American Tourister, Revolve, FWRD y Lascana antes del Black Friday. Qué pasó y qué hacer con tu tarjeta."
date: 2026-11-30T08:59:00+01:00
category: noticias
tags: [skimmer, Samsonite, Revolve, Lascana, Black Friday, tarjetas, Magecart]
author: Redacción
photo: "File:SG Singapore HarbourFront Centre May-2015 DSF shop Samsonite luggage case boxes.jpg"
imageAlt: "Tienda de maletas Samsonite; un skimmer de tarjetas afectó a la web de Samsonite antes del Black Friday"
---

Un **skimmer de tarjetas** que usaba la tecnología WebRTC estuvo escondido en las páginas de pago de cinco tiendas online conocidas en la semana previa al Black Friday: **Samsonite**, **American Tourister**, **Revolve**, su tienda hermana **FWRD** y la marca de moda alemana **Lascana**. Lo descubrió la firma de investigación InfoHawk, que publicó sus hallazgos el 27 de noviembre. El código, que solo se activaba en móviles y tabletas, capturaba el número de tarjeta, la fecha de caducidad, el código de seguridad y los datos personales del comprador. Las tiendas lo retiraron el 24 y el 25 de noviembre, tras recibir el aviso, pero no se sabe cuántos clientes llegaron a pagar mientras estuvo activo.

## Qué es un skimmer y cómo llegó a estas tiendas

Un skimmer web, también conocido como ataque tipo Magecart, es un fragmento de código malicioso que se carga en la página de pago de una tienda y copia en segundo plano lo que el cliente escribe en el formulario. El comprador no nota nada: el pedido se completa con normalidad mientras los datos de su tarjeta viajan a un servidor de los delincuentes.

En este caso, los atacantes no entraron por la puerta principal de las tiendas, sino a través de servicios de terceros que estas cargan en sus webs, según el relato de InfoHawk recogido por Startup Fortune:

- En **Lascana**, el código venía en un píxel de atribución publicitaria de la empresa Quorum.
- En **Samsonite y American Tourister**, alguien modificó un ajuste del banner de consentimiento de cookies de Seers e insertó ahí la instrucción maliciosa.
- En **Revolve**, se alteró un archivo de su propia red de distribución de contenidos.

Los investigadores también localizaron archivos del skimmer alojados en almacenamiento de Amazon con nombres que imitaban a los de las marcas, y uno llamado `gtage.js`, a una sola letra del `gtag.js` de Google, un truco para pasar desapercibido en una revisión rápida.

## Por qué el skimmer WebRTC era tan difícil de detectar

Dos detalles hacían este skimmer especialmente escurridizo. El primero, que solo se ejecutaba en pantallas pequeñas o táctiles, y en el caso de Samsonite únicamente en la página de pago. Un análisis automático desde un ordenador de sobremesa o una revisión de la portada no lo habría visto.

El segundo, la forma de sacar los datos. En lugar de enviarlos con una petición web normal, que las políticas de seguridad de contenidos (CSP) de muchas tiendas bloquean, el código abría un canal de datos WebRTC, la tecnología que usan las videollamadas en el navegador, y lo enrutaba a través de un servidor legítimo de Cloudflare. Ese tráfico se mezcla con el de servicios reales y no lo frena una regla CSP habitual. La firma Sansec ya había descrito una técnica parecida en marzo de 2026.

Además, los datos se enviaban antes de que la tienda validara el pago, así que también podían quedar expuestas tarjetas de pedidos rechazados o cancelados.

## ¿Estoy afectado?

Solo si compraste desde un **móvil o una tableta** en Samsonite, American Tourister, Revolve, FWRD o Lascana en los días anteriores al 24-25 de noviembre. La fecha exacta en que empezó el robo no se conoce. InfoHawk solo vio salir datos reales una vez, en Lascana, y eran los de su propia tarjeta de prueba, por lo que el número de víctimas es desconocido.

Revolve ha confirmado que el 25 de noviembre le avisaron de "un posible problema de seguridad" en las versiones móvil y tableta de sus webs, que lo resolvió ese mismo día y que sigue investigando. Lascana y Quorum respondieron y eliminaron el código. Samsonite y American Tourister no habían contestado.

## Qué hacer si pagaste en estas tiendas

- **Trata la tarjeta como comprometida** si la usaste desde el móvil en esas fechas: revisa los movimientos y, ante la duda, pide a tu banco que la bloquee y te emita otra. Es más urgente si es de débito, porque el dinero sale directamente de tu cuenta.
- **Activa las notificaciones de cada cargo** en la app del banco para detectar compras que no reconozcas.
- **Usa pago con móvil (Apple Pay, Google Pay) o tarjetas virtuales** cuando la tienda lo permita: el comercio no recibe el número real de la tarjeta.
- **Desconfía de mensajes que mencionen tu pedido**: con nombre, dirección y teléfono, los estafadores pueden suplantar a la tienda o a la paquetería. Repasa [cómo detectar un intento de phishing](/como-detectar-phishing/) y las [estafas típicas del Black Friday](/estafas-black-friday/).

Para las tiendas, la lección es la misma que en el [skimmer de los periódicos estadounidenses](/skimmer-periodicos-eeuu-tarjetas-naviga/): cada script de terceros en la página de pago es una puerta posible. InfoHawk recomienda revisar el pago desde un móvil real antes de los picos de tráfico, inventariar todas las etiquetas cargadas en las páginas de pago y de acceso, y aislar los campos de tarjeta en un iframe del proveedor de pagos. La norma PCI DSS exige desde marzo de 2025 autorizar y vigilar esos scripts.

## Fuentes

- Startup Fortune: [Card Skimmer Hit Samsonite and Revolve Checkouts Ahead of Black Friday](https://startupfortune.com/card-skimmer-hit-samsonite-and-revolve-checkouts-ahead-of-black-friday/)
- InfoHawk: [Credit card skimming scripts using WebRTC found on popular shopping sites](https://www.infohawk.com/news/2026-11-27-black-friday-webrtc-skimmer)
- ZeroHour: [WebRTC card skimmers found on five retailers before Black Friday](https://zerohour.day/item/19cdc68774c96ac4904f84b3453acfb139aef1df)
