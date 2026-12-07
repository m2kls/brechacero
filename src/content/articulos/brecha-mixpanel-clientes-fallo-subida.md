---
title: "Nueva brecha en Mixpanel: atacan su web por un fallo en la subida de archivos"
description: "Mixpanel sufre su segunda brecha en un año: un fallo de software libre en su web dio acceso a cuentas de clientes del 26-nov al 1-dic. Qué hacer si lo usas."
date: 2026-12-07T08:54:00+01:00
category: noticias
tags: [Mixpanel, brecha de datos, proveedores, analítica web, claves API, phishing]
author: Redacción
photo: "File:Mixpanel full logo – purple.png"
imageAlt: "Logotipo de Mixpanel, la plataforma de analítica que ha sufrido una nueva brecha"
---

**Mixpanel, una de las plataformas de analítica de producto más usadas por aplicaciones y webs de todo el mundo, ha confirmado una nueva brecha de seguridad** que afectó a parte de sus clientes. Según el aviso publicado en su Trust Center el 4 de diciembre, un atacante aprovechó un fallo en un componente de software de código abierto de terceros que usa su aplicación web y estuvo explotándolo entre el **26 de noviembre y el 1 de diciembre**. Es el segundo incidente serio de la empresa en apenas un año, y de nuevo coloca a un proveedor de analítica en el centro de una posible cadena de filtraciones.

## Qué ha pasado en la nueva brecha de Mixpanel

La empresa explica que el atacante abusó del **punto de subida de archivos multimedia** de su web. Mixpanel no ha dicho qué componente estaba detrás ni si tenía un CVE asignado; solo que el fallo ya está corregido. La cronología que ha hecho pública es esta: la explotación empezó el 26 de noviembre, el 30 detectó actividad sospechosa y bloqueó una IP maliciosa, el 1 de diciembre localizó la causa, empezó a corregirla, contrató a especialistas forenses externos y colgó un aviso en su página de estado, y el 4 de diciembre empezó a escribir a los clientes en los que había encontrado pruebas de acceso.

![Cronología de la nueva brecha de Mixpanel, del 26 de noviembre al 5 de diciembre de 2026](/img/articulos/brecha-mixpanel-clientes-cronologia.png)
*Gráfico: Brecha Cero, con datos de Mixpanel y BleepingComputer.*

Las medidas que ha tomado dicen mucho de lo que teme que se haya expuesto. Mixpanel ha **cerrado la sesión de todos sus usuarios**, ha rotado sus credenciales internas y ha **revocado las claves secretas de proyecto y las credenciales de cuentas de servicio** creadas antes del incidente para sus API de exportación y consulta. Desde ahora esas API solo aceptan cuentas de servicio nuevas. También ha cortado el acceso OAuth de las aplicaciones de terceros conectadas y ha purgado el contenido en caché.

Cuando BleepingComputer le preguntó, la empresa no quiso decir qué datos se vieron comprometidos, si hubo robo ni cuántos clientes están afectados.

## ¿A quién afecta?

Directamente, a empresas que usan Mixpanel para medir lo que hacen sus usuarios dentro de una app o una web: qué botones pulsan, de dónde vienen, en qué paso abandonan una compra. Mixpanel asegura que ha avisado a todas las cuentas en las que ha visto actividad del atacante. Si tu empresa no ha recibido un correo desde **security-notice@mixpanel.com**, en principio no está entre las afectadas, aunque la investigación sigue abierta.

Indirectamente, el riesgo llega a los usuarios finales de esas empresas. Una cuenta de Mixpanel puede guardar identificadores de usuario, correos, ubicaciones aproximadas o propiedades de perfil que cada cliente decide enviar. Que la empresa haya revocado las claves de las API de exportación apunta a que le preocupa que alguien pudiera descargar esos datos de forma masiva.

## Qué hacer si tu empresa usa Mixpanel

- **Genera credenciales nuevas** para cualquier integración que tire de las API de exportación o consulta. Las antiguas ya no funcionan, y conviene revisar qué procesos fallaron a partir del 4 de diciembre.
- **Vuelve a autorizar solo las integraciones OAuth que necesites** y aprovecha para retirar las que nadie usa.
- **Revisa qué datos personales envías a Mixpanel.** Cuanto menos información identificable salga hacia herramientas de analítica, menos daño hace una brecha del proveedor.
- **Avisa a tus equipos de posibles correos falsos.** Mixpanel recuerda que nunca pide contraseñas y alerta de phishing que pida credenciales o pagos. Cómo distinguirlos lo explicamos en nuestra guía para [detectar correos de phishing](/como-detectar-phishing/).
- Si eres usuario de una app que te avise de este incidente, revisa nuestra guía para [saber si tus datos han sido filtrados](/saber-si-mi-contrasena-ha-sido-filtrada/) y desconfía de mensajes que usen tus datos de cuenta para parecer legítimos.

## Nuestra lectura: el eslabón de la analítica

Hace justo un año, a finales de noviembre de 2025, Mixpanel ya sufrió una brecha por un ataque de **phishing por SMS a sus empleados** que acabó exponiendo datos de usuarios de la API de OpenAI y de otros clientes, como CoinTracker. Entonces OpenAI dejó de usar el servicio. Que el segundo incidente llegue por un fallo técnico distinto, y no por el mismo engaño, indica que el problema no es un descuido puntual sino la superficie de ataque de una plataforma que concentra datos de miles de empresas.

Es el mismo patrón que hemos visto estas semanas con [Bazaarvoice y la filtración de dm](/filtracion-dm-bazaarvoice-datos-clientes/) o con el [hackeo a Acquia](/hackeo-acquia-drupal-credenciales-clientes/): un proveedor que casi nadie conoce por su nombre y que, al caer, arrastra a muchos clientes a la vez. Para una empresa española que use estas herramientas, la lección práctica es tratar la analítica como un tratamiento de datos más, con lo que exige el RGPD: minimizar lo que se envía, saber dónde está y tener previsto cómo cambiar credenciales en horas, no en semanas. También es mala señal que Mixpanel no diga qué datos se vieron: sin esa información, sus clientes no pueden valorar si deben notificar a la AEPD ni a sus propios usuarios.

## Fuentes

- [Mixpanel Trust Center: Security Update (4 y 5 de diciembre de 2026)](https://trust.mixpanel.com/updates)
- [BleepingComputer: Mixpanel discloses new security breach impacting customers](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)
- [OpenAI: What to know about a recent Mixpanel security incident (noviembre de 2025)](https://openai.com/index/mixpanel-incident/)
