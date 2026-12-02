---
title: "WhatsApp obligará a actualizar iOS: cerrará sesión en iPhone vulnerables"
description: "WhatsApp cerrará la sesión en iPhone comprometidos y exigirá actualizar iOS por un malware que infecta con solo abrir una web. Qué versión necesitas y qué hacer."
date: 2026-12-02T02:56:00+01:00
category: noticias
tags: [WhatsApp, iPhone, iOS, Apple, actualización, malware, DarkSword]
author: Redacción
featured: true
photo: "File:Whatsapp app icon on smartphone screen (perspective render) (49897226177).jpg"
imageAlt: "Icono de WhatsApp en la pantalla de un móvil, la app que obligará a actualizar iOS en los iPhone vulnerables"
---

WhatsApp va a **obligar a actualizar iOS** a los usuarios de iPhone que sigan con versiones antiguas del sistema. La aplicación de Meta anunció el lunes 1 de diciembre que ha detectado malware que compromete iPhone desactualizados con solo visitar una página web maliciosa, sin descargar nada ni pulsar ningún enlace. Como respuesta, cerrará la sesión de las cuentas que muestren señales de compromiso y no dejará volver a entrar hasta que el teléfono esté al día. Es la segunda gran aplicación de mensajería que da la alarma en una semana, después del [aviso de Telegram a los usuarios de iPhone](/telegram-aviso-iphone-actualizar-ios/) del 27 de noviembre.

## Qué ha anunciado WhatsApp sobre iOS

El responsable de WhatsApp, Kunal Shah, explicó en X que una vulnerabilidad de las versiones antiguas de iOS permite que el malware se instale en el iPhone solo con abrir una web preparada. La nota publicada en el centro de ayuda de la aplicación insiste en que el fallo está en el sistema operativo de Apple y no en WhatsApp, y concreta las medidas:

- Si WhatsApp detecta señales de que una cuenta está comprometida, **cerrará la sesión** y pedirá actualizar iOS antes de volver a iniciarla.
- Quienes usen una versión vulnerable verán un **aviso dentro de la aplicación**.
- "En las próximas semanas" la actualización será **obligatoria para todos** los usuarios con un iOS vulnerable, aunque no se haya visto ningún ataque contra su teléfono.
- Las **altas nuevas** también exigirán un iOS actualizado.

WhatsApp no ha publicado qué versiones concretas considera vulnerables ni cuántas cuentas ha desconectado. Sí ha subido el mínimo general: desde el 30 de noviembre solo funciona en iOS 15.5 o superior.

## Por qué basta con visitar una web

WhatsApp no ha puesto nombre al malware, pero el escenario encaja con dos kits de explotación muy activos este año. Coruna ataca iPhone con iOS 13 a 17.2.1 y DarkSword, versiones de iOS 18.4 a 18.7. Ambos se han usado para robar contraseñas, mensajes y datos de monederos de criptomonedas. Según la firma iVerify, cada mes aparecen campañas nuevas de los dos, aunque no ha visto ataques con éxito contra teléfonos con versiones posteriores a iOS 18.7.

La forma de llegar a las víctimas es lo que preocupa. En noviembre se descubrió que unos scripts de Optimizely manipulados servían código malicioso en webs de grandes marcas, como contamos en el caso de [las 178 webs afectadas por el ataque a Optimizely](/optimizely-codigo-malicioso-178-webs/), y parte de ese código redirigía a los visitantes con iPhone hacia estos kits. También se han usado anuncios y dominios caducados que webs legítimas seguían cargando. Es decir: no hace falta entrar en una web sospechosa para acabar en una trampa.

![Tabla con la versión de iOS que debe tener cada modelo de iPhone para estar protegido](/img/articulos/whatsapp-ios-versiones.png)
*Gráfico: Brecha Cero, con datos de Apple, WhatsApp y tech-ish.*

## ¿Estoy afectado? Cómo actualizar el iPhone

Abre Ajustes > General > Información y mira la versión de software. Si no coincide con la del gráfico para tu modelo, ve a Ajustes > General > Actualización de software e instálala. Conviene hacer antes una copia en iCloud, conectar el teléfono a la corriente y usar wifi. Activa también las actualizaciones automáticas en esa misma pantalla.

Si WhatsApp ya te ha cerrado la sesión, no reinstales la aplicación ni busques atajos: actualiza iOS y vuelve a entrar con tu número. La copia de seguridad de los chats en iCloud no se pierde por actualizar el sistema. Activa además la verificación en dos pasos de WhatsApp (Ajustes > Cuenta > Verificación en dos pasos), como explicamos en [cómo proteger tus cuentas con contraseñas y 2FA](/proteger-cuentas-contrasenas-2fa/).

Ojo con los mensajes que suplanten a WhatsApp o a Apple con la excusa de esta medida. iOS solo se actualiza desde los Ajustes del iPhone: ningún enlace, SMS ni perfil de configuración lo hace por ti.

## Qué significa: el fin práctico de los iPhone viejos

La decisión tiene un efecto que va más allá de la seguridad. Los iPhone 6s, 7, 8 y X se quedaron en iOS 15 y 16, que Apple solo parchea de forma puntual; sus últimas correcciones contra ataques web llegaron en marzo. Si WhatsApp, que en España usa casi todo el mundo con móvil, empieza a exigir versiones que esos teléfonos no tendrán, muchos usuarios se verán obligados a cambiar de móvil. Hasta ahora quien no actualizaba asumía un riesgo propio; con esta medida, el riesgo pasa a tener una consecuencia visible.

En nuestra lectura, es una medida dura pero razonable. Una aplicación de mensajería con miles de millones de usuarios es justo lo que buscan los atacantes una vez dentro de un teléfono, y Meta prefiere molestar a una parte de sus usuarios antes que ver cuentas secuestradas en masa. Lo que falta es transparencia: ni WhatsApp ni Apple han dicho cuántos ataques han detectado ni qué fallo concreto se está aprovechando, y esa información ayudaría a empresas y administraciones a decidir qué dispositivos retirar. Si te preocupa qué hacer cuando tus datos acaban expuestos, repasa también [qué hacer si tus datos aparecen en una filtración](/datos-en-filtracion-que-hacer/).

## Fuentes

- The Hacker News: [WhatsApp to Force iPhone Users to Update iOS as Website-Based Malware Attacks Spread](https://thehackernews.com/2026/12/whatsapp-to-force-iphone-users-to.html)
- tech-ish: [WhatsApp is logging out iPhone users on older iOS after finding malware that spreads through websites](https://tech-ish.com/2026/12/01/whatsapp-iphone-older-ios-malware-update/)
- WhatsApp: [Centro de ayuda, aviso para usuarios de iPhone](https://faq.whatsapp.com/239772381906374/?cms_platform=iphone)
- Kunal Shah en X: [mensaje sobre la actualización obligatoria](https://x.com/kunalb11/status/2127439432605163968)
- iVerify: [The rise and rise of DarkSword attacks](https://www.iverify.com/blog/the-rise-and-rise-of-darksword-attacks)
- Apple: [Actualizaciones de seguridad de Apple](https://support.apple.com/en-us/100100)
