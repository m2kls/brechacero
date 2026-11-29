---
title: "Hackeo en Eslovenia: suben a 100 °C el congelador de una planta de salami"
description: "Atacantes entraron en la refrigeración de la planta Alpija, en Tolmin, y fijaron un congelador a 100 °C. Qué pasó y cómo proteger estos equipos."
date: 2026-11-29T06:56:00+01:00
category: noticias
tags: [Eslovenia, sistemas industriales, refrigeración, OT, SI-CERT, ciberataque]
author: Redacción
photo: "File:Salami Factory (3843818938).jpg"
imageAlt: "Salamis colgados en una sala de curado, como los de la planta eslovena afectada por el hackeo de su refrigeración"
---

Un hackeo al sistema de refrigeración de la planta de salami Alpija, en Tolmin (Eslovenia), dejó el jueves 26 de noviembre uno de sus congeladores programado a 100 °C. La instalación pertenece a la cooperativa agrícola de Tolmin (Kmetijska zadruga Tolmin), que calcula que había unos 250.000 euros en producto en riesgo. Los atacantes también bloquearon el acceso al técnico de mantenimiento y le dejaron en pantalla una foto del político italiano Matteo Salvini. La policía de Nova Gorica investiga el caso como un ataque a un sistema de información. Es un ejemplo claro de por qué los equipos industriales conectados a internet son hoy un objetivo.

## Qué ha pasado en la planta de Tolmin

Según contó el director de la cooperativa, Nikola Šavle, a medios eslovenos, un empleado detectó hacia mediodía que la consigna de una cámara de congelación marcaba 100 °C. Es importante el matiz: ese era el valor introducido en el panel de control, no la temperatura real, y la cámara no llegó a calentarse hasta ese punto. El producto se salvó porque el cambio se vio a tiempo.

No fue el único ajuste alterado. Los atacantes también tocaron la refrigeración del matadero y la de un frigorífico de la tienda, que pasó a estar fijado en 20 °C en lugar de los 2 o 3 °C habituales. Según la emisora local Radio Robin, citada por otros medios, cuando el equipo de mantenimiento revisó la instalación las alarmas estaban desactivadas, un dato que no recogen todas las fuentes.

Cuando el técnico de la empresa que da servicio a los equipos intentó entrar en el sistema de gestión remota, se encontró el acceso bloqueado y una imagen de Salvini con un mensaje en esloveno que se traduce como «Dad las gracias al tío Matteo». Nadie ha reivindicado el ataque y no se sabe por qué se eligió esa imagen. «Estamos asustados. Nos damos cuenta de lo vulnerables que somos», reconoció el director.

## ¿Quién investiga el ciberataque?

La Dirección de Policía de Nova Gorica investiga un presunto delito de ataque a un sistema de información. Sus primeras conclusiones apuntan a una intrusión no autorizada en el sistema de gestión remota de la refrigeración, y la policía señala que no hubo daños materiales.

El equipo nacional de respuesta a incidentes, SI-CERT, confirmó que recibió el aviso el mismo 26 de noviembre, aunque no ha querido comentar el caso. Al día siguiente publicó una alerta general con recomendaciones para proteger los sistemas de control conectados a la red, sin citar a la cooperativa. Por ahora no se ha revelado la marca del controlador ni cómo entraron los atacantes.

## Un patrón que se repite en Europa

El caso de Tolmin llega después de una oleada de manipulaciones de equipos de frío en supermercados europeos. En octubre se vieron afectados unos 700 establecimientos en Francia, un ataque que el Gobierno francés atribuyó después a una unidad ligada a la Guardia Revolucionaria iraní (Teherán lo niega), y más tarde más de un centenar de supermercados en Bélgica, Suecia, Irlanda, Países Bajos, Luxemburgo y Estonia. Ninguna fuente oficial ha relacionado esos episodios con lo ocurrido en Eslovenia.

Lo que sí comparten es el punto débil: paneles de control de refrigeración accesibles desde internet, a menudo con contraseñas de fábrica o compartidas. Hace unos días ya contamos que [CISA alertaba de un fallo crítico sin parche en los controladores Danfoss AK-SM](/danfoss-ak-sm-fallo-critico-sin-parche/) que usan muchos supermercados, y esta misma semana un [ransomware atacó una planta de agua en Estados Unidos](/ransomware-booba-planta-agua-eeuu/). Son sistemas pensados para funcionar durante años sin que nadie los toque, lo que los convierte en presa fácil.

## Cómo proteger la refrigeración y otros equipos industriales

Para cualquier empresa con cámaras frigoríficas, climatización u otros equipos gestionados a distancia, las recomendaciones que repiten SI-CERT y los expertos son sencillas:

- **Sacar los paneles de internet.** El acceso remoto debe pasar por una VPN u otro canal protegido, nunca con la interfaz de gestión expuesta directamente. Revisar qué [puertos de red](/que-es-un-puerto-redes/) están abiertos al exterior es un buen primer paso.
- **Cambiar las contraseñas por defecto y las compartidas**, y usar una distinta por equipo y por persona. Si el sistema lo permite, activar la verificación en dos pasos, como explicamos en nuestra guía para [proteger cuentas con contraseñas y 2FA](/proteger-cuentas-contrasenas-2fa/).
- **Actualizar el firmware** de los controladores y pedir al proveedor de mantenimiento que confirme cómo se conecta y con qué credenciales.
- **Medir con un termómetro independiente** que tenga su propia alarma, de forma que un cambio en el panel no pueda ocultar una subida real de temperatura.
- **Vigilar también las consignas absurdas**: configurar alertas cuando alguien fije temperaturas fuera de rango, no solo cuando la temperatura medida cambie.
- **Guardar registros y copias de la configuración** para detectar quién cambió qué y poder restaurarla rápido.

La cooperativa de Tolmin, por su parte, desconectó de la red todos sus equipos de frío, fijó las temperaturas a mano y ha puesto a su personal a revisar los ajustes cada pocas horas mientras dura la investigación.

## Fuentes

- [BreachNews: Hackers Set Slovenian Salami Plant Freezer to 100°C and Locked Out Technician](https://breachnews.com/cyber-attacks/alpija-salami-plant-refrigeration-cyberattack-slovenia/)
- [Pasquale Pillitteri: Slovenian salami plant hacked, freezer set to 100°C and a Salvini photo](https://pasqualepillitteri.it/en/news/37144/slovenia-salami-plant-hacked-freezer-100-degrees-salvini)
- [Today.it: Hacker alzano la temperatura dei frigoriferi in un'azienda di salumi in Slovenia](https://amp.today.it/europa/attualita/attacco-hacker-azienda-salumi-slovenia-foto-salvini.html)
- [SI-CERT: aviso TZ018](https://www.cert.si/tz018/)
