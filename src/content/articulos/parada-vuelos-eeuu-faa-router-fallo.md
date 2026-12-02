---
title: "Parada de vuelos en EE. UU.: la FAA culpa a un router mal instalado, no a un ciberataque"
description: "La FAA atribuye la parada de vuelos de EE. UU. del 13-nov a un router mal instalado en Arkansas que saturó su red. Descarta un ciberataque. Qué falló y qué enseña."
date: 2026-12-02T06:55:00+01:00
category: noticias
tags: [FAA, parada de vuelos, control aéreo, L3Harris, Juniper, infraestructura crítica, Estados Unidos]
author: Redacción
photo: "File:Air traffic controllers at the Washington ARTCC.jpg"
imageAlt: "Controladores aéreos en un centro de control en ruta de la FAA, como los afectados por la parada de vuelos en EE. UU."
video: "cbWoAEv3Lls"
videoTitle: "FAA administrator testifies on new air traffic control system, nationwide ground stop"
videoSource: "ABC News"
---

La **parada de vuelos en EE. UU.** del 13 de noviembre, la más larga desde el 11 de septiembre de 2001, no la provocó un ciberataque, sino la instalación fallida de un router en una estación de radio de El Dorado (Arkansas). Así lo explicó el administrador de la Administración Federal de Aviación (FAA), Bryan Bedford, ante el Congreso el 1 de diciembre: el equipo nuevo, mal configurado y conectado a una línea de fibra averiada, generó una avalancha de mensajes que saturó la red de telecomunicaciones de la FAA y dejó sin radar ni comunicaciones fiables a 17 de sus 22 centros de control en ruta. Es un caso de manual sobre la fragilidad de las infraestructuras críticas, aunque nadie las ataque.

## ¿Qué falló en la red de la FAA?

Según el relato de Bedford, recogido por Associated Press y Cyber Security News, un técnico de L3Harris, la empresa que gestiona la red de telecomunicaciones de la FAA (conocida como FTI), intentó instalar un router nuevo en El Dorado el 21 de octubre, pero no pudo terminar. Volvió el 13 de noviembre sin saber que la línea de fibra óptica principal tenía una avería y siguió adelante pese a los problemas de configuración.

El resultado fue lo que la propia FAA describe como una inundación de la red: los equipos antiguos recibían «1.000 intentos de conexión cada 4 o 5 segundos». El tráfico se propagó por la línea de cobre de respaldo, que no lo contuvo, y desestabilizó los equipos que transportan datos de radar y comunicaciones. Hacia las 15:30 (hora del este) la FAA ordenó detener los despegues en todo el país; el tráfico no se reanudó hasta las 20:15. Unos 3.500 aviones que ya estaban en el aire aterrizaron con normalidad y la agencia contabiliza 12.462 vuelos cancelados en los días siguientes, aunque precisa que no todos se debieron directamente a la parada.

![Cronología de la parada de vuelos en EE. UU. del 13 de noviembre de 2026, del primer intento de instalación del router a la comparecencia de Bedford](/img/articulos/faa-parada-vuelos-router-cronologia.png)
*Gráfico: Brecha Cero, con datos de la FAA, Associated Press y Cyber Security News.*

## L3Harris, Juniper y la FAA se reparten la culpa

La explicación no es unánime. L3Harris sostiene que el problema fue una «incompatibilidad» entre los routers nuevos y los antiguos (de Cisco), agravada por un cambio reciente de cobre a fibra, y ha pedido al fabricante una actualización de software para que «nunca se repita». El equipo nuevo es de Juniper Networks, hoy parte de Hewlett Packard Enterprise (HPE), que defiende que el dispositivo «funcionó tal y como lo configuró el instalador» y dice que nadie le ha pedido ese cambio. Según AP, ese mismo modelo se había instalado al menos 68 veces sin incidentes, y un router de Amarillo (Texas) instalado semanas antes también dio problemas.

Mientras se cierra la investigación, la FAA ha desactivado la función implicada en los routers de origen y en más de 60 equipos Juniper, ha suspendido las nuevas instalaciones y revisará cuándo hace este tipo de mantenimiento, que hasta ahora se hacía en horario diurno.

## ¿Fue un ciberataque?

No, según todo lo publicado hasta ahora. La FAA ya dijo en su documento de preguntas y respuestas del 15 de noviembre que «no hay indicios» de un ciberataque ni de un actor malicioso externo, y la comparecencia de Bedford lo confirma. Tampoco se ha relacionado con ninguna vulnerabilidad conocida de los equipos de Juniper, como los [fallos de Juniper explotados que publicamos en noviembre](/fallos-explotados-mitel-xen-orchestra-juniper/). En aquellos días coincidieron varios incidentes, y ya advertimos en nuestra noticia sobre el [ciberataque al FBI y al USDA](/ciberataque-fbi-ncic-usda/) que la caída de la FAA no era un hackeo.

## Qué significa

La lección para cualquier organización, también en España, es que una red crítica puede caer por un cambio rutinario igual que por un ataque. Lo que convierte un fallo local en una parada nacional no es el router, sino una red plana en la que el tráfico anómalo de una estación remota puede alcanzar los sistemas centrales, una línea de respaldo que no aísla el problema y equipos de hace décadas que no toleran picos de carga. Es la misma familia de problemas que vimos con la [caída del sistema CONSULT-III de Nissan](/ciberataque-nissan-consult-iii-diagnostico/): dependencias que nadie había mapeado hasta que se rompen.

También es un aviso para quien hace respuesta a incidentes: durante horas, la hipótesis del ciberataque circuló en redes sociales. Tener monitorización que distinga en minutos una tormenta de tráfico interna de una intrusión, y comunicarlo pronto, evita pánico y decisiones equivocadas. EE. UU. discute ahora una inversión de hasta 50.000 millones de dólares para renovar su control aéreo; la parte menos vistosa, la de los procedimientos de cambio y la segmentación de red, es probablemente la más barata.

## Cómo aplicarlo en tu organización

- **Control de cambios**: no completes una instalación si el entorno (líneas, enlaces de respaldo) no está verificado, y define cuándo se puede abortar.
- **Ventanas de mantenimiento** fuera de las horas de máxima actividad y con plan de marcha atrás probado.
- **Segmentación y limitación de tráfico** para que un equipo que falla en un extremo no sature el núcleo de la red.
- **Pruebas de compatibilidad** entre equipos nuevos y antiguos antes de desplegarlos a escala.
- **Comunicación temprana**: decir pronto si hay o no indicios de ataque, como hizo la FAA.

## Fuentes

- [FAA: Nationwide Ground Stop Questions and Answers](https://www.faa.gov/newsroom/nationwide-ground-stop-questions-and-answers)
- [AP vía ABC7: FAA chief to face Congress; L3Harris says incompatible routers caused nationwide ground stop](https://abc7.com/post/faa-chief-bryan-bedford-face-congress-contractor-l3harris-says-incompatible-routers-caused-nationwide-ground-stop/20106740/)
- [PBS NewsHour: FAA administrator testifies on national ground stop](https://www.pbs.org/newshour/politics/watch-live-faa-administrator-testifies-on-national-ground-stop-new-air-traffic-control-system)
- [Cyber Security News: FAA Reveals Network Flaw That Grounded Thousands of Flights Across the US](https://cybersecuritynews.com/faa-reveals-network-flaw/)
