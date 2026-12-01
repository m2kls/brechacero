---
title: "Fallo en Google Authenticator 5.2.2: se cierra en iOS 27 y bloquea los códigos 2FA"
description: "Google Authenticator 5.2.2 se cerraba al abrirse en iPhones con iOS 27 y dejaba a usuarios sin sus códigos 2FA. Google ya distribuye la 5.2.3. Qué hacer si te pasa."
date: 2026-12-01T06:56:00+01:00
category: noticias
tags: [Google Authenticator, iPhone, iOS 27, 2FA, verificación en dos pasos, Google]
author: Redacción
photo: "File:Google authenticator.png"
imageAlt: "Captura de Google Authenticator, la app de códigos 2FA que falló en iPhones con iOS 27"
---

Una actualización de **Google Authenticator** ha dejado a parte de sus usuarios de iPhone sin acceso a sus códigos de verificación en dos pasos. La **versión 5.2.2**, publicada en la App Store el 30 de noviembre, se cerraba nada más abrirse en teléfonos con **iOS 27**, justo después de mostrar el logotipo. Sin la app, quien depende de ella para entrar en su correo, su banco o sus redes sociales se quedaba fuera. Google ha reconocido el fallo, ha frenado el despliegue y ya distribuye la **versión 5.2.3**, que lo corrige.

## Qué ha pasado con Google Authenticator en iOS 27

Las quejas empezaron a acumularse el mismo domingo en dos hilos del foro de ayuda de Google. Los usuarios describían el mismo síntoma en iOS 27.0, 27.2.1 y la beta de 27.3: la app arranca, enseña el logo y se cierra. Según BleepingComputer, más de 300 personas se sumaron a uno de esos hilos. Los iPhones con iOS 26 no parecían afectados.

Los remedios habituales no servían: reiniciar el teléfono, descargar y volver a instalar la app o abrirla sin conexión daba el mismo resultado. Google confirmó después que la 5.2.2 tenía un error que afectaba a "un pequeño subconjunto" de usuarios de iOS 27, detuvo la distribución durante unas horas y pidió disculpas. La compañía no ha explicado la causa; un usuario que analizó el informe de cierre apunta a una incompatibilidad con la forma en que iOS gestiona las ventanas de las apps, pero no está confirmado.

Según Google, al actualizar a la 5.2.3 los códigos guardados se mantienen intactos.

## ¿Estoy afectado?

Solo si usas Google Authenticator en un iPhone con iOS 27 y llegaste a instalar la 5.2.2. Si la app te abre con normalidad, no tienes que hacer nada más que mantenerla actualizada. Si se cierra al abrirla, sigue los pasos de abajo y, sobre todo, **no la borres**.

## Qué hacer si Google Authenticator se cierra al abrirlo

1. **No desinstales la app.** Si tus códigos solo están guardados en el teléfono (sin sincronizar con tu cuenta de Google), borrarla podría hacer que los pierdas para siempre.
2. **Actualiza a la versión 5.2.3** desde la App Store. Es la que corrige el cierre. Si aún no te aparece, espera unas horas y vuelve a mirar.
3. **Si necesitas entrar en una cuenta ya**, usa otro método que tuvieras configurado: los códigos de recuperación, una llave de seguridad, un SMS o la opción "Probar otra manera" que ofrecen muchos servicios al iniciar sesión.
4. **Si tienes la sincronización activada**, tus códigos están ligados a tu cuenta de Google: puedes iniciar sesión en Google Authenticator en otro dispositivo y recuperarlos allí.
5. **No instales "alternativas" que veas en foros o anuncios** prometiendo recuperar tus códigos. Son un anzuelo clásico en este tipo de incidencias.

## La lección: la 2FA necesita un plan B

El susto no ha sido un ataque, pero recuerda algo que se olvida a menudo: si todos tus segundos factores viven en una sola app de un solo móvil, cualquier fallo, robo o cambio de teléfono te deja fuera. Lo recomendable es guardar los **códigos de recuperación** de cada servicio en un lugar seguro (un gestor de contraseñas o en papel), tener un segundo método configurado en las cuentas importantes y, si usas Google Authenticator, valorar la copia sincronizada o la exportación periódica de tus cuentas.

Lo explicamos paso a paso en nuestra guía para [proteger tus cuentas con contraseñas seguras y 2FA](/proteger-cuentas-contrasenas-2fa/), y en la comparativa de [los mejores gestores de contraseñas](/mejores-gestores-de-contrasenas/), varios de los cuales también generan códigos de verificación.

## Fuentes

- [BleepingComputer: Google Authenticator app crashes on iOS, blocks access to 2FA codes](https://www.bleepingcomputer.com/news/security/google-authenticator-app-crashes-on-ios-blocks-access-to-2fa-codes/)
- [Cyber Security News: Google Authenticator Update Crashes on iPhones, Then Locks Users Out of Accounts](https://cybersecuritynews.com/google-authenticator-5-2-2-crashes-at-launch/)
- [Ayuda de Google: Google Authenticator iOS 5.2.2 instant crash on iOS 27.0 and above](https://support.google.com/accounts/thread/479697776/google-authenticator-ios-5-2-2-instant-crash-on-ios-27-0-and-above)
- [Ayuda de Google: usar códigos de verificación de seguridad alternativos](https://support.google.com/accounts/answer/1187538)
