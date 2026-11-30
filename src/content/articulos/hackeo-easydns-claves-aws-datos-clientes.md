---
title: "Hackeo a easyDNS: expuestos datos de clientes y sus claves de AWS"
description: "Hackeo a easyDNS: un intruso entró en su cuenta de AWS y se llevó datos de clientes, claves de Route 53 y hashes sin sal del correo. Qué hacer si eres cliente."
date: 2026-11-30T14:56:00+01:00
category: noticias
tags: [easyDNS, AWS, Route 53, filtración, DNS, contraseñas, Canadá]
author: Redacción
photo: "File:Servers in a Rack.jpg"
imageAlt: "Servidores en un rack, similares a los de un proveedor de DNS como easyDNS"
---

El hackeo a easyDNS, el veterano registrador de dominios y proveedor de DNS canadiense, ha expuesto datos personales de sus clientes, parte de su información de facturación, las claves de Amazon Web Services (AWS) que algunos usuarios tenían guardadas en el panel y los hashes de las contraseñas de su servicio de correo. Lo confirmó el consejero delegado de la compañía, Mark E. Jeftovic, en una entrada publicada el 27 de noviembre en el blog oficial, y la noticia ha empezado a circular este lunes en medios de todo el mundo. Importa porque un proveedor de DNS es una pieza crítica: quien controla los registros de un dominio puede desviar su web o su correo.

## ¿Qué ha pasado en easyDNS?

Según el relato de la empresa, la mañana del jueves 26 de noviembre (hora de la costa este de EE. UU.) detectaron un inicio de sesión no autorizado en la cuenta de AWS de easyDNS. Casi a la vez, varios clientes avisaron de que terceros estaban usando las claves de AWS que habían almacenado en easyDNS para la integración easyRoute53, la función que conecta el panel de easyDNS con el servicio de DNS de Amazon, Route 53.

La compañía desconectó easyRoute53 ese mismo día y publicó un aviso urgente pidiendo a los clientes que **rotaran de inmediato** las claves de AWS guardadas en el panel. Hacia las cinco de la tarde, el análisis forense confirmó por dónde había entrado el atacante y que el alcance iba más allá de esas claves. easyDNS no ha explicado todavía cómo consiguieron acceso a su cuenta de AWS y promete un informe completo cuando termine la investigación.

## ¿Qué datos se han expuesto?

Según easyDNS, el intruso pudo acceder a:

- Nombre, correo electrónico, dirección postal, teléfono y fax de los clientes.
- En las cuentas con cobro recurrente a través de Stripe, datos parciales de la tarjeta: los cuatro últimos dígitos, la fecha de caducidad, el código postal y el nombre, dirección y teléfono de facturación.
- Las claves de AWS guardadas para easyRoute53.
- En el caso de los usuarios del correo easyMail, la dirección y el hash SHA-256 de la contraseña del buzón, **sin sal**.

Este último punto es el más delicado. Un hash sin sal es mucho más fácil de romper con diccionarios y tablas precalculadas, sobre todo si la contraseña era corta o reutilizada. La propia empresa reconoce que esos usuarios deben cambiarla.

La compañía insiste en que "NO se obtuvieron números de tarjeta de crédito" completos y en que tampoco quedaron expuestas las contraseñas del panel de control ni sus hashes, las claves de su API REST, los tokens de DNS dinámico ni las respuestas a las preguntas de seguridad y códigos de recuperación. Los dominios, el DNS, el correo, los certificados SSL, las redirecciones web y el alojamiento siguieron funcionando con normalidad. easyDNS no ha dicho cuántos clientes están afectados.

## ¿Por qué es grave un hackeo a un proveedor de DNS?

Las claves de AWS robadas no son un dato más: con ellas, un atacante puede modificar zonas de Route 53 y, según los permisos que tuvieran, tocar otros recursos de la cuenta de Amazon del cliente. Ya vimos lo rápido que actúan los bots que buscan este tipo de credenciales en el caso de las [claves de AWS publicadas en Docker Hub](/claves-aws-docker-hub-robadas-segundos/), que se usaban a los pocos segundos de quedar expuestas.

Además, con nombres, correos, teléfonos y los últimos dígitos de la tarjeta, los delincuentes pueden preparar correos y llamadas muy convincentes haciéndose pasar por easyDNS para pedir "verificar" la cuenta o renovar un dominio. No es la primera vez que la empresa está en el foco: en abril, un atacante logró por ingeniería social hacerse con el dominio de la pasarela eth.limo, un caso del que easyDNS asumió públicamente la responsabilidad.

## Qué hacer si eres cliente de easyDNS

- **Rota las claves de AWS** que hubieras guardado en easyDNS y revisa en AWS CloudTrail si se usaron para algo que no reconozcas, especialmente cambios en Route 53 o creación de recursos.
- **Cambia la contraseña de easyMail** y, si la usabas en otros sitios, cámbiala también allí. Puedes comprobar si tu correo aparece en otras brechas con nuestra guía para [saber si tu contraseña ha sido filtrada](/saber-si-mi-contrasena-ha-sido-filtrada/).
- Al entrar en el panel, easyDNS te obligará a cambiar la contraseña: aprovecha para activar la verificación en dos pasos, como explicamos en [cómo proteger tus cuentas con 2FA](/proteger-cuentas-contrasenas-2fa/).
- Desconfía de cualquier correo o llamada sobre tu dominio o tu facturación, aunque cite datos reales. Entra siempre tecleando la dirección de easyDNS y repasa nuestras claves para [detectar el phishing](/como-detectar-phishing/).
- Revisa los registros DNS de tus dominios para confirmar que nadie ha cambiado servidores de nombres, registros MX o redirecciones.

## Fuentes

- [easyDNS: easyDNS Data Breach (27 de noviembre de 2026)](https://easydns.com/blog/2026/11/27/easydns-data-breach/)
- [easyDNS: URGENT: Rotate AWS Keys Stored in easyDNS CP Immediately](https://easydns.com/blog/2026/11/26/urgent-rotate-aws-keys-stored-in-easydns-cp-immediately/)
- [Infobae: Un ataque a easyDNS expuso datos de clientes y claves de Amazon Web Services](https://www.infobae.com/tecno/2026/11/30/un-ataque-a-easydns-proveedor-de-dominios-de-internet-expuso-datos-de-clientes-y-claves-de-amazon-web-services/)
- [BleepingComputer: easyDNS data breach exposes customer personal info, AWS keys](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/)
- [easyDNS: We screwed up and we own it (abril de 2026, caso eth.limo)](https://easydns.com/blog/2026/04/18/we-screwed-up-and-we-own-it-the-eth-limo-shtshow-is-on-us/)
