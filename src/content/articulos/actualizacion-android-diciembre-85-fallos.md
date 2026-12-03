---
title: "Actualización de Android de diciembre: 85 fallos y nuevas defensas en USB y wifi"
description: "La actualización de Android de diciembre corrige 85 fallos, dos de ellos atacables a distancia sin tocar el móvil, y añade bloqueos de USB y wifi. Cómo instalarla."
date: 2026-12-03T04:55:00+01:00
category: vulnerabilidades
tags: [Android, actualización de seguridad, Google, Pixel, Android 17, CVE-2026-59024, Protección avanzada]
author: Redacción
photo: "File:Pixel 9 & Pixel 9 Pro Hands-On Impressions (ShoAndTech) (2160p 24fps VP9 LQ-160kbit Opus)-00.03.35.600.png"
imageAlt: "Móviles Google Pixel 9, los primeros en recibir la actualización de Android de diciembre"
---

Google empezó a distribuir el 1 de diciembre la **actualización de seguridad de Android de diciembre**, que corrige 85 vulnerabilidades en Android 17 QPR2 y estrena nuevas defensas contra el robo de datos por cable USB, las redes wifi abiertas y las estafas telefónicas. Entre los fallos corregidos hay dos que, según el análisis publicado por The Hacker News, permitirían ejecutar código en el teléfono **a distancia y sin que el usuario haga nada**. Google asegura que no tiene constancia de que ninguno se esté explotando, pero conviene instalarla cuanto antes: un móvil está protegido cuando muestra el **nivel de parche 2026-12-01 o posterior**.

## Qué corrige la actualización de Android de diciembre

Las notas de seguridad recogen 85 fallos. Los que más preocupan están en el componente *System*:

- **CVE-2026-59024**: un error de lógica en el **decodificador de vídeo MPEG-2**. Un vídeo manipulado podría bastar para ejecutar código sin interacción. CISA le asigna una puntuación de 9,8 sobre 10.
- **CVE-2026-59039**: una condición de carrera en **IMS**, el subsistema que gestiona las llamadas por VoLTE y wifi, que puede corromper la memoria. Es más difícil de aprovechar (CISA le da 8,1), pero también es remoto.
- **CVE-2026-49928**: un desbordamiento de entero que solo puede explotar alguien que esté físicamente cerca del teléfono.

Google califica los tres como de gravedad alta. El único fallo calificado de crítico, **CVE-2026-45530**, permite saltarse permisos al leer los manifiestos APEX (los paquetes con los que Android actualiza partes del sistema), aunque solo desde el propio dispositivo. Además, CISA puntúa con 9,8 otro fallo, CVE-2026-58897, que permite saltarse permisos a distancia sin interacción.

![Cifras clave y fallos más graves de la actualización de Android de diciembre de 2026](/img/articulos/actualizacion-android-diciembre-fallos-cifras.png)
*Gráfico: Brecha Cero, con datos de The Hacker News, BleepingComputer y Cyber Security News.*

## Nuevas protecciones: USB, wifi y llamadas

La actualización no solo tapa agujeros. Según BleepingComputer y Cyber Security News, el **modo de Protección avanzada** de Android 17 suma unas "funciones expertas":

- **Protección USB**: con la pantalla bloqueada, el móvil rechaza nuevas conexiones de datos por cable, aunque sigue cargando. Es la defensa frente a las herramientas forenses y los cargadores manipulados que intentan extraer datos de un teléfono robado o requisado. Funciona en Pixel 6 y posteriores.
- **Wifi**: el teléfono deja de reconectarse solo a redes abiertas o con cifrado obsoleto (WEP, OWE), un truco habitual para colar puntos de acceso falsos en aeropuertos y cafeterías.
- **Registro de intrusiones**: guarda cifrados los registros del dispositivo para poder analizarlos si se sospecha de un espía.

La Protección avanzada se puede pausar tres horas, y las empresas pueden activarla en los móviles gestionados. Google también bloquea las **opciones de desarrollador durante las llamadas** con números desconocidos, amplía la detección de estafas en Google Messages (por ahora en India y Japón) y exige desbloquear el móvil antes de tocar algunos ajustes rápidos.

## ¿Estoy afectado?

Afecta a cualquier móvil con Android 17 que no tenga el nivel de parche de diciembre. Los Pixel, del 6a al 11 Pro Fold, ya pueden descargarla. Samsung, Xiaomi, Motorola y el resto de fabricantes la incorporan a su ritmo, normalmente entre unos días y varias semanas después, y los modelos que ya no reciben soporte se quedan sin ella. En noviembre Google ya había corregido 216 fallos, así que un móvil sin actualizar desde octubre acumula varios centenares de vulnerabilidades conocidas.

## Cómo actualizar tu móvil Android

1. Abre **Ajustes > Seguridad y privacidad > Actualizaciones del sistema** (en Samsung, Ajustes > Actualización de software) y busca actualizaciones.
2. Comprueba en **Ajustes > Información del teléfono > Versión de Android** que el nivel de parche sea 2026-12-01 o posterior.
3. Revisa también la **actualización del sistema de Google Play**, que llega por separado.
4. Si tu móvil lleva meses sin parches, plantéate cambiarlo o al menos no instalar apps fuera de Google Play ni abrir vídeos de remitentes desconocidos.
5. Si eres periodista, activista o manejas información sensible, activa la **Protección avanzada** en Ajustes > Seguridad.

## Nuestra lectura

Que no haya explotación conocida no resta importancia a la actualización. Los fallos en decodificadores de vídeo y en la pila de llamadas son justo los que buscan las empresas de *spyware*, porque permiten entrar en un móvil sin que la víctima pulse nada, como vimos con el [spyware UltraMob en iPhone](/spyware-ultramob-app-store-iphone-whatsapp/). Una vez publicados los parches, cualquiera puede compararlos con la versión anterior para localizar el error, así que el margen para actualizar se acorta cada día.

Lo más interesante, con todo, son las nuevas defensas. El bloqueo de las opciones de desarrollador durante las llamadas responde a un tipo de ataque muy concreto: el falso técnico del banco que, por teléfono, guía a la víctima para activar la depuración. Es la misma puerta que usaba el [malware TZRat para espiar la pantalla](/tzrat-malware-android-espia-pantalla/). Y el bloqueo del USB pone a Android a la altura del modo restringido que el iPhone tiene desde hace años. Son medidas que no sustituyen al sentido común, pero cierran caminos que los delincuentes ya explotan en España. Si quieres entender cómo se numeran estos fallos, lo explicamos en [qué es una CVE](/que-es-una-cve/).

## Fuentes

- [Google Fixes Android Video Decoder and IMS Flaws That Could Allow RCE Without User Interaction — The Hacker News](https://thehackernews.com/2026/12/google-fixes-android-video-decoder-and.html)
- [Google upgrades Android security and scam protection features — BleepingComputer](https://www.bleepingcomputer.com/news/google/google-upgrades-android-security-and-scam-protection-features/)
- [Google Strengthens Android 17 to Protect Phones From Unsafe Wi-Fi and USB Threats — Cyber Security News](https://cybersecuritynews.com/android-17-security-updates/)
- [Boletines de seguridad de Android — Google](https://source.android.com/docs/security/bulletin)
