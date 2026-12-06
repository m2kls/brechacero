---
title: "Hackers de Irán atacan cárceles de EE. UU. con amenazas de bomba"
description: "El grupo Handala, ligado a la inteligencia iraní, entró en un proveedor de cárceles de EE. UU. y lanzó amenazas de bomba en las tabletas de los presos."
date: 2026-12-06T06:54:00+01:00
category: noticias
tags: [Handala, Irán, cárceles, Prodigy Solutions, cadena de suministro, Estados Unidos, filtración de datos]
author: Redacción
photo: "File:Zapata County, TX, Courthouse IMG 2030.JPG"
imageAlt: "Juzgado del condado de Zapata (Texas), uno de los condados cuyas cárceles recibieron amenazas de bomba de hackers iraníes"
---

**Un grupo de hackers vinculado a la inteligencia iraní ha robado datos de presos de varias cárceles de Estados Unidos y ha usado las tabletas de los propios reclusos para enviar amenazas de bomba.** Lo ha revelado una investigación de Reuters publicada el 4 de diciembre: el grupo **Handala** asegura haber comprometido a tres proveedores tecnológicos de prisiones, y autoridades de **Texas, Oklahoma e Iowa** han confirmado que el mensaje amenazante apareció en las tabletas de sus cárceles el 16 de noviembre. El proveedor señalado, **Prodigy Solutions**, ni confirma ni desmiente la brecha.

## Qué ha pasado en las cárceles de Texas, Oklahoma e Iowa

Las cárceles de condado de EE. UU. dan a los presos tabletas para hablar con la familia, estudiar o ver contenidos. Handala aprovechó ese canal para mostrar una amenaza de bomba en al menos tres centros: la **cárcel regional del condado de Zapata** (Texas), la **cárcel del condado de Canadian** (Oklahoma) y la **oficina del sheriff y cárcel del condado de Wapello** (Iowa). Funcionarios de los tres estados confirmaron a Reuters el texto. En los datos también aparece el condado de Beckham (Oklahoma), aunque no está claro si allí llegó la amenaza.

Ese mismo 16 de noviembre, Prodigy Solutions, una empresa de Nueva Jersey que da servicios tecnológicos a centros penitenciarios, comunicó a Iowa y Oklahoma que sufría un "incidente de ciberseguridad". El subsheriff de Beckham dijo que el **FBI está investigando**; la agencia no ha querido comentar. Tech Friends, cuyo software de gestión económica de presos (Lockdown) ejecuta Prodigy en sus propios servidores, niega haber sido atacada, pero confirma que varios servidores de Prodigy quedaron fuera de servicio y que ayudó a restablecerlos.

![Cronología del ataque de Handala a cárceles de Estados Unidos](/img/articulos/handala-carceles-cronologia.png)
*Gráfico: Brecha Cero, con datos de Reuters y em360tech.*

## Qué datos han robado

Handala entregó a Reuters unos **130 GB como muestra** de un lote mayor. Según la agencia, incluye cientos de fotos (algunas de reseñas policiales y de lesiones de internos), vídeos de cámaras corporales, capturas de las cámaras de las celdas y oficinas, casi **1.000 transcripciones de mensajes** entre presos y sus contactos y unas **1.300 grabaciones de llamadas**. Una hoja de cálculo recoge **1.644 órdenes de detención activas** con nombre, delito, fecha de nacimiento, parte del número de la Seguridad Social y dirección. Reuters verificó dos de esas conversaciones: los familiares no sabían que sus mensajes estaban en manos de terceros.

No se sabe cuántas cárceles están afectadas ni cuánto se llevaron en total.

## Quién es Handala

El Gobierno de EE. UU. y varias firmas de seguridad atribuyen esta identidad a la **inteligencia iraní (MOIS)**. En marzo se atribuyó el ataque al fabricante de material médico **Stryker** y la publicación de correos personales del director del FBI, Kash Patel. Es la misma lógica que hemos visto con [CyberAv3ngers en plantas de agua](/cyberav3ngers-iran-ataques-agua-energia/): grupos ligados a Irán que buscan un impacto visible y propagandístico más que dinero. Handala dijo a Reuters que quería demostrar que la seguridad estadounidense es "pura ilusión".

## Qué significa

Lo más preocupante no es la amenaza de bomba, que parece de intimidación, sino la ruta: **un solo proveedor pequeño daba acceso a datos y dispositivos de varias cárceles a la vez**. Es un ataque a la cadena de suministro de manual, como los que hemos contado este otoño contra proveedores de software para hospitales o comercios. Los centros penitenciarios guardan información extremadamente sensible (conversaciones privadas, órdenes de detención, imágenes de celdas) y a menudo la delegan en empresas que no tienen ni los recursos ni la supervisión de un gran proveedor.

En España los servicios penitenciarios no usan este proveedor, pero la lección sirve para cualquier administración: inventariar qué empresas externas tienen acceso remoto, exigirles segmentación y registros, y tener previsto cómo apagar un servicio contratado sin dejar sin comunicación a los usuarios. Para los familiares de presos en EE. UU., el riesgo inmediato es la extorsión: con transcripciones y llamadas reales es fácil montar un engaño creíble.

## Cómo protegerse si tus datos pueden estar ahí

- Desconfía de mensajes o llamadas que citen conversaciones con un preso para pedir dinero o datos: verifica siempre con la cárcel por el teléfono oficial.
- Si eres familiar de un recluso en Texas, Oklahoma o Iowa, pide al centro información sobre el incidente de Prodigy.
- Vigila tu crédito y activa alertas: la filtración incluye fechas de nacimiento y números parciales de la Seguridad Social. Repasa también [cómo saber si tu contraseña ha sido filtrada](/saber-si-mi-contrasena-ha-sido-filtrada/).

## Fuentes

- [Reuters, vía The Star: Iran-linked hackers steal US inmate data, send bomb threats to jails](https://www.thestar.com.my/news/world/2026/12/04/exclusive-iran-linked-hackers-steal-us-inmate-data-send-bomb-threats-to-jails)
- [em360tech: US jail cyberattack, Iran-linked hackers expose inmate data](https://em360tech.com/tech-articles/us-jail-cyberattack-iran-linked-hackers-expose-inmate-data)
- [Organiser: Cyber attack on US jails exposes inmate data](https://organiser.org/2026/12/05/430736/world/cyber-attack-on-us-jails-exposes-inmate-data-and-sends-bomb-threats-through-tablets-in-three-states/)
