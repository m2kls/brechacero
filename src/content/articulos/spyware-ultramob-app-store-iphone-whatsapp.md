---
title: "Spyware UltraMob: una app de la App Store espió iPhones y leía WhatsApp"
description: "El spyware UltraMob, de la italiana Robco, estuvo meses en la App Store como app de cobertura móvil y podía leer WhatsApp. Cómo saber si estás afectado."
date: 2026-12-01T06:55:00+01:00
category: privacidad
tags: [UltraMob, spyware, App Store, iPhone, WhatsApp, Italia, Android]
author: Redacción
photo: "File:IPhone 4S Apple Store.jpg"
imageAlt: "Clientes mirando un iPhone en una tienda Apple; el spyware UltraMob se coló en la App Store"
---

Un programa espía para móviles ha estado durante meses a la vista de todos en la **App Store** de Apple. Investigadores de la organización italiana **Osservatorio Nessuno** han publicado el análisis de **UltraMob**, un spyware para iPhone y Android que en iOS se hacía pasar por una inocente app para medir la cobertura y la calidad de las llamadas llamada **MySupport**. Una vez activado, podía grabar con el micrófono, conocer la ubicación, copiar contactos y fotos y, en su última versión, **leer mensajes de WhatsApp** aprovechando un fallo de iOS ya corregido. Los investigadores lo atribuyen a **Robco**, una empresa italiana de vigilancia.

## Qué es el spyware UltraMob y cómo llegó a la App Store

Según el informe, publicado el 30 de noviembre y confirmado por el medio 404 Media, MySupport estuvo disponible en la tienda de Apple desde **abril hasta finales de septiembre de 2026**. La ficha la firmaba una empresa llamada Mkv Srls, que los registros mercantiles vinculan con Makrovision y con Robco. La política de privacidad citaba a una supuesta "Mobilenet Italia S.p.A." que, según los investigadores, probablemente no existe.

El truco para pasar la revisión de Apple era sencillo: la app parecía una herramienta de diagnóstico de red y permanecía "dormida". Las funciones de espionaje solo se activaban al canjear un **código "Pro"**, que la víctima recibía, presumiblemente, con algún pretexto, como un falso técnico de su operador que le pide instalar la app para solucionar un problema de cobertura.

Osservatorio Nessuno contactó con Apple el 1 de octubre y explica que la app se retiró tras su investigación; 404 Media sitúa la retirada a finales de septiembre. Sensor Tower calcula **menos de 5.000 descargas** en iOS. No se sabe cuántas personas fueron espiadas de verdad ni qué clientes usaban la herramienta; 404 Media apunta a que la empresa parece vender a organismos públicos italianos. Ni Robco ni Makrovision han respondido.

## Qué podía hacer en iPhone y en Android

En **iPhone**, con los permisos que la propia app pedía, UltraMob accedía al micrófono, la ubicación, los contactos y la galería. La versión 1.1.7 añadía la lectura de datos de WhatsApp (mensajes, archivos y grupos) mediante un fallo para escapar del aislamiento de las apps que afectaba a **iOS 26.0 a 26.6.1** y que Apple corrigió en agosto.

En **Android** no estaba en Google Play: se instalaba desde páginas de phishing que imitaban a operadores móviles italianos, a una clínica de Bolonia o a una web de lotería. Allí abusaba de los permisos de accesibilidad para grabar la pantalla, el micrófono y la cámara, leer WhatsApp, Telegram y Messenger, desactivar Play Protect y esconderse.

No es el primer caso italiano de este tipo: hace poco contamos cómo [el spyware Morpheus se ocultaba en una falsa app para solicitantes de asilo](/spyware-morpheus-falsa-app-solicitantes-asilo-italia/).

## ¿Estoy afectado? Cómo comprobarlo

El riesgo para la mayoría es bajo: es una herramienta dirigida, no una campaña masiva. Aun así, conviene revisar:

1. **Actualiza el iPhone** a la última versión de iOS. El fallo usado para leer WhatsApp ya está corregido.
2. **Busca apps que no recuerdes haber instalado**, sobre todo de "soporte", "cobertura" o "diagnóstico de red", y revisa en *Ajustes > Privacidad y seguridad* quién tiene acceso al micrófono, la ubicación y las fotos.
3. **En iPhone, mira la app Atajos** por si hay automatizaciones que no has creado.
4. **En Android, revisa qué apps tienen permisos de accesibilidad** (*Ajustes > Accesibilidad*) y desconfía de cualquiera que no sea un lector de pantalla o similar que tú hayas activado.
5. **Revisa los dispositivos vinculados** en WhatsApp, Telegram y tu cuenta de Google o Apple.
6. **Si alguien te pidió instalar una app para "arreglar la cobertura"** y crees que puedes ser objetivo (periodistas, activistas, abogados), no la borres todavía: contacta con una organización especializada como Osservatorio Nessuno o Access Now para que puedan analizar el teléfono. Si te preocupa este tipo de ataques, el Modo de bloqueo de iOS reduce mucho la superficie de ataque.

Recuerda que Apple avisa directamente a los usuarios que cree objetivo de spyware de este nivel; si recibes un aviso, compruébalo entrando tú mismo en tu cuenta de Apple, nunca desde un enlace. Para el resto de amenazas del día a día, repasa [cómo detectar el phishing](/como-detectar-phishing/).

## Fuentes

- [Osservatorio Nessuno: UltraMob, Android and iOS spyware framework](https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/)
- [404 Media: Government Malware Was Just Sitting on the Apple App Store for Months](https://www.404media.co/government-malware-was-just-sitting-on-the-apple-app-store-for-months/)
- [Cyber Security News: Spyware Hid in Apple's App Store for Six Months](https://cybersecuritynews.com/spyware-hid-in-apples-app-store/)
- [Apple: sobre las notificaciones de amenazas de Apple](https://support.apple.com/es-es/102174)
