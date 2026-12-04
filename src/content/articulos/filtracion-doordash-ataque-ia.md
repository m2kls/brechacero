---
title: "Filtración de DoorDash: un ataque con IA roba datos de usuarios"
description: "Filtración de DoorDash: atacantes con herramientas de IA automatizadas robaron nombres, correos, teléfonos y direcciones en cinco semanas. Qué hacer si usas la app."
date: 2026-12-04T02:53:00+01:00
category: noticias
tags: [DoorDash, filtración de datos, ataque con IA, repartidores, phishing, Estados Unidos]
author: Redacción
photo: "File:Food delivery driver delivering online order.jpg"
imageAlt: "Repartidor entregando un pedido a domicilio, como los que gestiona DoorDash, afectada por una filtración de datos"
---

**DoorDash**, la mayor plataforma de reparto a domicilio de Estados Unidos, ha confirmado una **filtración de datos** de usuarios provocada por atacantes que usaron **herramientas de inteligencia artificial automatizadas**. Según el aviso que la empresa envió a los afectados y publicó en su web, los intrusos estuvieron dentro de sus sistemas entre el **22 de octubre y el 25 de noviembre de 2026** y se llevaron, sobre todo, datos de contacto: nombres, correos, teléfonos y direcciones de entrega. La noticia la adelantó BleepingComputer el 3 de diciembre. Es uno de los primeros casos en que una gran empresa de consumo atribuye por escrito una brecha a un ataque con IA.

## Qué datos se filtraron de DoorDash

DoorDash explica que detectó la actividad en noviembre, cortó el acceso, abrió una investigación y parcheó los sistemas afectados. La inmensa mayoría de la información robada es de contacto:

- nombre y apellidos,
- dirección de correo electrónico,
- número de teléfono,
- dirección de entrega o punto de recogida.

En el caso de un grupo "relativamente pequeño" de repartidores (los *Dashers*), también pudieron verse el número de repartos hechos o asignados, la fecha de su primer reparto y algunos importes de bonos por invitar a otros repartidores.

Según la empresa, **no** se accedió a contraseñas, a datos bancarios completos ni a tarjetas de pago. Tampoco a números de documento de identidad ni a permisos de conducir de los repartidores.

![Datos expuestos y no expuestos en la filtración de DoorDash](/img/articulos/filtracion-doordash-ia-datos.png)
*Gráfico: Brecha Cero, con datos de DoorDash.*

## ¿Cuántos afectados hay y qué se sabe del ataque con IA?

Es lo que menos ha contado DoorDash. No ha dado una cifra de afectados, no ha explicado qué vulnerabilidad usaron los atacantes y dice no tener pruebas de su identidad ni de su motivo. Tampoco ha aclarado si, además de repartidores, hay clientes o restaurantes afectados: su página de preguntas frecuentes está en la sección para *Dashers*, pero habla en general de "nuestros usuarios". La empresa ha avisado a las fuerzas de seguridad, ha contratado a una firma externa de ciberseguridad y asegura que ampliará el uso de IA para encontrar y corregir fallos antes que los atacantes.

DoorDash sufrió otra brecha en 2022 a través de un proveedor víctima de phishing, y en 2025 tuvo que avisar de un acceso indebido tras un ataque de ingeniería social a un empleado. Esta vez el vector no es humano, al menos según la versión oficial.

![Cronología de la filtración de DoorDash](/img/articulos/filtracion-doordash-ia-cronologia.png)
*Gráfico: Brecha Cero, con datos de DoorDash y BleepingComputer.*

## Qué significa

Casi todas las semanas hay ya un caso de intrusión atribuida a agentes de IA: esta misma semana contamos el [agente autónomo que atacó a Perplexity](/agente-ia-autonomo-ataque-perplexity-credenciales/) y la [alerta de CISA sobre marcos ofensivos con IA](/cisa-alerta-marcos-ofensivos-ia-artex/). Lo distinto de DoorDash es que no es un informe de laboratorio ni una investigación de una empresa de seguridad, sino un aviso a millones de clientes potenciales de una app de uso diario. Conviene, eso sí, leerlo con cautela: decir "IA" sin dar detalles técnicos no permite saber si fue un ataque realmente autónomo o una herramienta de automatización que habría hecho lo mismo hace cinco años.

Lo que sí es preocupante es el tiempo: **cinco semanas** con acceso a datos antes de cortarlo. Y que lo robado sea justo lo necesario para estafas creíbles: un delincuente que sabe tu nombre, tu teléfono y tu dirección puede hacerse pasar por DoorDash con un mensaje muy convincente. DoorDash no opera en España, pero sí en otros países de Europa y América, y la lección sirve para cualquier app de reparto.

## Cómo protegerte si usas DoorDash

- **No hace falta cambiar la contraseña**, según la empresa, porque no se vio comprometida. Aun así, si la reutilizas en otros servicios, cámbiala allí y activa la [verificación en dos pasos](/proteger-cuentas-contrasenas-2fa/).
- **Desconfía de correos, SMS y llamadas "de DoorDash"** que metan prisa, pidan verificar la cuenta, códigos de inicio de sesión o datos de pago. DoorDash dice que nunca te pedirá la contraseña.
- Si algo te parece raro, contacta solo **desde la propia app**, no desde enlaces recibidos.
- Repasa cómo reconocer un mensaje fraudulento en nuestra guía sobre [cómo detectar phishing](/como-detectar-phishing/): con datos reales en la mano, los estafadores no cometen los errores de antes.

## Fuentes

- [DoorDash: What to know about a recent DoorDash security incident](https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident)
- [BleepingComputer: DoorDash discloses data breach caused by AI-powered cyberattack](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)
