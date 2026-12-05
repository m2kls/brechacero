---
title: "Phishing con código de dispositivo en Microsoft 365: 305 empresas afectadas"
description: "Una campaña de phishing con código de dispositivo cuela equipos falsos en Microsoft 365 de 305 organizaciones. Por qué cambiar la contraseña no basta."
date: 2026-12-05T06:56:00+01:00
category: noticias
tags: [phishing, Microsoft 365, Entra ID, código de dispositivo, Huntress, robo de cuentas]
author: Redacción
photo: "File:Building 92 of Microsoft Redmond Campus - panoramio.jpg"
imageAlt: "Edificio 92 del campus de Microsoft en Redmond, empresa cuyo Microsoft 365 es el objetivo de la campaña de phishing"
---

Una campaña de **phishing con código de dispositivo** ha logrado colar equipos falsos en las cuentas de Microsoft 365 de 305 organizaciones durante noviembre, según ha publicado la firma de seguridad Huntress el 3 de diciembre. Lo inquietante del ataque es que la víctima nunca escribe su contraseña en una web falsa: introduce un código en la página legítima de Microsoft y, con eso, entrega al atacante un acceso que **sobrevive a un cambio de contraseña**. Huntress contó 468 dispositivos falsos registrados a nombre de 326 cuentas, y la campaña seguía activa al publicarse el informe.

## Cómo funciona el phishing con código de dispositivo

El inicio de sesión con código de dispositivo existe para aparatos sin teclado cómodo, como una tele o una impresora: el aparato muestra un código, tú lo escribes en el móvil o el ordenador y apruebas el acceso. El truco de esta campaña es darle la vuelta. El correo señuelo, disfrazado de **acuerdo de confidencialidad (NDA) "protegido" por Adobe**, pide abrir la página de Microsoft y escribir un código. Ese código lo ha generado el atacante, así que al aprobarlo la víctima le autoriza a él.

A partir de ahí, según Huntress, el atacante registra un equipo Windows falso en Entra ID (el directorio de identidades de Microsoft) y obtiene un *Primary Refresh Token*, un token de larga duración que le permite seguir entrando sin volver a pedir permiso. Después accede a OneDrive, SharePoint y Exchange, lo que apunta al **robo de documentos y correo**.

![Esquema del phishing con código de dispositivo en Microsoft 365 y cifras de la campaña](/img/articulos/phishing-codigo-dispositivo-microsoft-365-esquema.png)
*Gráfico: Brecha Cero, con datos de Huntress y BleepingComputer.*

## A quién afecta

Huntress no ha detallado los sectores ni los países de las víctimas, aunque los inicios de sesión de las víctimas procedían sobre todo de conexiones de Estados Unidos y Reino Unido. Cualquier empresa o administración con Microsoft 365 puede ser objetivo: la técnica no explota ningún fallo, sino una función legítima. Los atacantes usaron redes de proxies residenciales, con cada dirección vinculada como mucho a dos víctimas, así que bloquear IP sirve de poco.

Entre los rastros que Huntress ha publicado para los equipos de seguridad están los nombres de los dispositivos falsos (empiezan por "MH-" seguidos de 16 caracteres hexadecimales) y una versión de Windows antigua y fija en todos ellos, la que usa por defecto una herramienta de código abierto de pruebas de Entra ID. Huntress sospecha que se ha abusado de ella.

## Qué hacer si usas Microsoft 365

**Si eres usuario:** escribe un código de dispositivo solo si has empezado tú el inicio de sesión desde un aparato que tienes delante. Ningún documento, NDA o factura legítimos necesitan que introduzcas un código en microsoft.com/devicelogin. Si lo has hecho, avisa a tu departamento de informática cuanto antes.

**Si administras el tenant:**

- Busca en los registros de auditoría de Entra ID dispositivos con nombres "MH-" y registros con versiones de Windows antiguas sin datos de hardware.
- Si encuentras uno, **bórralo primero** en Entra ID, después revoca las sesiones del usuario y cambia sus credenciales. Huntress insiste en que cambiar la contraseña sin borrar el dispositivo no expulsa al atacante.
- Revisa los métodos de MFA y las reglas de la bandeja de entrada de las cuentas afectadas.
- Con Entra ID P1 o superior, **bloquea la autenticación por código de dispositivo** con acceso condicional donde no se necesite (Microsoft lo recomienda) y limita quién puede registrar equipos. Sin licencia P1, activa los valores predeterminados de seguridad.

## Nuestra lectura

Llevamos meses repitiendo que la doble autenticación es imprescindible, y lo sigue siendo, pero este caso muestra su límite: si el propio usuario aprueba el acceso en la web real, el segundo factor no tiene nada que frenar. Es la misma idea que vimos en el [phishing GoodGuys con falsas entrevistas pagadas](/phishing-goodguys-falsas-entrevistas-pagadas/): ya no hace falta una página falsa cuando se puede engañar a la víctima para que use la verdadera. Las pistas clásicas de [cómo detectar phishing](/como-detectar-phishing/), como mirar la dirección de la web, no sirven aquí.

Para empresas en España, la recomendación práctica es sencilla y barata: muy pocas plantillas necesitan iniciar sesión con código de dispositivo, así que desactivarlo por defecto y abrirlo solo para salas de reuniones o equipos concretos corta de raíz esta técnica. Y conviene explicar a los empleados una regla fácil de recordar: un código que no has pedido tú no se escribe nunca.

## Fuentes

- [Huntress: M365 Device Code Phishing Campaign Leads to Hundreds of Rogue Entra ID Registrations](https://www.huntress.com/blog/device-code-phishing-m365-registrations)
- [BleepingComputer: Device-code phishing campaign plants rogue devices in 305 Entra tenants](https://www.bleepingcomputer.com/news/security/device-code-phishing-campaign-plants-rogue-devices-in-305-entra-tenants/)
