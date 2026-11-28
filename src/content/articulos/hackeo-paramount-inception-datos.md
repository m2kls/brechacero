---
title: "Hackeo a Paramount: Inception dice haber robado 5,9 TB de datos"
description: "El grupo Inception asegura haber robado 5,9 TB a Paramount, con nóminas y números de la Seguridad Social. Vence el plazo y la empresa calla. Qué se sabe."
date: 2026-11-28T20:55:00+01:00
category: noticias
tags: [Paramount, Inception, ransomware, filtración, extorsión, vishing, Skydance]
author: Redacción
photo: "File:Paramount Pictures Melrose Gate.jpg"
imageAlt: "Puerta de Melrose de los estudios Paramount Pictures en Los Ángeles; Inception asegura haber hackeado a Paramount"
---

El grupo de extorsión Inception asegura haber hackeado a Paramount y haberse llevado 5,9 TB de datos internos: 231.032 archivos con nóminas, datos de empleados, contabilidad y material promocional aún sin estrenar. Añadió al estudio a su web de filtraciones el jueves 26 de noviembre y le dio de plazo hasta el viernes 27 para negociar. El plazo ha vencido y, a última hora del sábado, Paramount no ha confirmado ni desmentido el hackeo. Todo lo que se sabe del contenido viene de los propios delincuentes y no está verificado.

## Qué dice Inception que robó a Paramount

Según la ficha del grupo, recogida por el rastreador Ransomware.live y analizada por el medio Escudo Digital, el supuesto botín incluye:

- Un directorio de unos 99.000 empleados y 47.935 registros de nóminas y pensiones.
- 159 números de la Seguridad Social estadounidense de actores y talento, supuestamente guardados en texto plano.
- El directorio de Entra ID (el antiguo Azure AD) con 19.218 usuarios.
- 790 proyectos de Jira y 727 espacios de Confluence, las herramientas internas de gestión y documentación.
- Más de 784.000 filas de pagos residuales a sindicatos de guionistas y actores.
- 45 formularios bancarios de proveedores extraídos de SAP, con números de cuenta.
- Apuntes contables de CBS y arte promocional inédito de Paramount+, Showtime, BET y MTV para la temporada 2026–27.

Ninguna de estas cifras ha sido comprobada de forma independiente. Los grupos de extorsión exageran a menudo para presionar a la víctima, y a veces reutilizan datos de incidentes antiguos.

## ¿Ha confirmado Paramount el hackeo?

No. Paramount no ha hecho declaraciones públicas. Escudo Digital ha revisado el último informe 8-K que Skydance, la matriz de Paramount, presentó ante el regulador bursátil de EE. UU. el 27 de noviembre, y no menciona ningún incidente de ciberseguridad. Tampoco consta ninguna notificación a reguladores.

Que el plazo haya pasado sin que se publiquen los datos no significa nada concluyente: puede haber negociación, puede que el grupo espere para presionar más o que la reivindicación sea exagerada.

## Quién es Inception y por qué preocupa

Inception es una web de filtraciones aparecida este mes que ya ha publicado o reivindicado datos de GoDaddy, Verisk, McDonald's, Mattel y Restaurant Brands International, la matriz de Burger King. Ya contamos que [Okta vincula a Inception con el entorno de ShinyHunters](/okta-shinyhunters-inception-vishing/), un grupo especializado en llamar por teléfono a empleados haciéndose pasar por soporte informático para robar sus credenciales de inicio de sesión único (SSO) y códigos de doble factor. Okta sigue a ese grupo como O-UNC-053, activo desde marzo de 2026, aunque no puede confirmar que sean exactamente los mismos operadores. Inception niega cualquier relación con grupos anteriores.

ReversingLabs publicó el 23 de noviembre una lista de 21 dominios maliciosos confirmados y 41 muy probables usados en esa campaña, y entre ellos había dominios que imitaban a Paramount. Eso no prueba que el estudio fuera atacado así, pero encaja con el patrón de [la filtración de GoDaddy](/filtracion-godaddy-inception-datos/) y del [hackeo a Burger King](/hackeo-burger-king-rbi-inception-datos-clientes/).

## A quién afecta y qué hacer

Si la reivindicación es cierta, los más expuestos serían empleados y extrabajadores de Paramount, CBS y sus cadenas, actores y profesionales que cobran derechos residuales, y proveedores con datos bancarios en SAP. Para ellos:

- **Vigila llamadas o correos que digan venir de Paramount**, de recursos humanos o del sindicato, sobre todo si piden datos bancarios o confirmar un pago.
- **Proveedores**: verificad por un canal conocido cualquier cambio de cuenta o factura urgente; es el fraude típico tras robar formularios bancarios.
- **Si tienes número de la Seguridad Social estadounidense**, valora congelar tu historial de crédito en las tres agencias (Equifax, Experian, TransUnion).

Y para cualquier empresa, la lección de esta oleada es la misma: el soporte técnico debe verificar la identidad de quien llama antes de reiniciar contraseñas o MFA, y conviene usar llaves de seguridad o passkeys resistentes al phishing. Lo explicamos en [cómo proteger tus cuentas con contraseñas y 2FA](/proteger-cuentas-contrasenas-2fa/).

## Fuentes

- [Escudo Digital: Inception's deadline for Paramount passes amid unverified claims of 5.9TB data theft](https://www.escudodigital.com/en/cybersecurity/inceptions-deadline-for-paramount-passes-amid-unverified-claims-of-59tb-data-theft.html)
- [Ransomware.live: ficha de Paramount en la web de Inception](https://www.ransomware.live/id/UGFyYW1vdW50QEluY2VwdGlvbg)
- [Ransomware.live: grupo Inception](https://www.ransomware.live/group/Inception)
