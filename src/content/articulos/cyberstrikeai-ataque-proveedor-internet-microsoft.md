---
title: "CyberStrikeAI ataca a un proveedor de internet: tardó 7 minutos en llegar a los abonados"
description: "Microsoft detalla un ataque con CyberStrikeAI a un proveedor de internet: a los 7 minutos consultaba datos de abonados y a los 13 ya había tomado tres servidores más."
date: 2026-12-02T08:55:00+01:00
category: noticias
tags: [CyberStrikeAI, Microsoft, ARTEX, proveedor de internet, agentes de IA, webshell, Linux]
author: Redacción
photo: "File:BalticServers data center.jpg"
imageAlt: "Pasillo de servidores en un centro de datos, como los de un proveedor de internet atacado con CyberStrikeAI"
---

Un ataque con **CyberStrikeAI**, la plataforma de pruebas de intrusión con inteligencia artificial que los ciberdelincuentes han adoptado este otoño, llegó a los datos de los clientes de un **proveedor de internet** en solo siete minutos. Lo ha contado Microsoft en un análisis publicado el martes 1 de diciembre por su equipo de investigación de seguridad, el primero que reconstruye minuto a minuto una intrusión real ligada a esta herramienta. La compañía no ha identificado al operador ni dice de qué país es, y tampoco cuántos abonados hay en los registros consultados.

## Qué ha pasado en el ataque al proveedor de internet

Según Microsoft, el atacante consiguió ejecutar órdenes en un servidor Linux del proveedor a través de una aplicación PHP desarrollada a medida y expuesta a internet. Desde ahí todo fue muy rápido. Unos siete minutos después de la primera orden registrada ya estaba consultando la base de datos de abonados: nombres, números de teléfono, direcciones, identificadores de cuenta, ubicación de la conexión e identificadores de red de los equipos de cada cliente. Para hacerlo sacó las credenciales de la base de datos del archivo de configuración de la propia aplicación y usó una función interna de esta para lanzar consultas a otro servidor.

A los 13 minutos había subido *webshells* (pequeños programas que dan control remoto de un servidor web) a otros tres servidores, aprovechando un formulario de subida de archivos de una aplicación vecina. Cuando las conexiones directas hacia fuera fallaron, montó un relé interno para sacar el tráfico. Toda la actividad, hasta que se contuvo, duró "unas pocas horas". Microsoft confirma que se consultaron los registros, pero no afirma que se los llevaran.

![Cronología del ataque con CyberStrikeAI a un proveedor de internet según Microsoft](/img/articulos/cyberstrikeai-proveedor-internet-cronologia.png)
*Gráfico: Brecha Cero, con datos de Microsoft Security Research (1 de diciembre de 2026).*

## ¿Lo hizo la IA sola?

No, o al menos no hay pruebas de ello. Microsoft "considera que las capacidades de IA ayudaron en partes de la operación" y que la orquestación automática pudo acortar el tiempo de probar cuentas, servicios, puertos o rutas, pero aclara que las evidencias "no demuestran una autonomía completa". Tampoco puede saber si cada cambio lo decidió una persona o el modelo. De hecho, describe el ataque como "rápido y adaptable, pero no siempre disciplinado", con comprobaciones repetidas y relés que se pisaban entre sí.

La infraestructura del atacante estaba ligada a una consola de CyberStrikeAI. En el último mes, el mismo operador la sustituyó por una versión modificada de **ARTEX** rebautizada como "Hounded". Microsoft advierte de que ARTEX lo usan muchos grupos sin relación entre sí, así que ese cambio no basta para vincular este ataque con otros. Además, ha visto **siete intrusiones más** con el mismo patrón de nombres de tareas y órdenes, contra administraciones, comercio, telecomunicaciones y pagos, una red ferroviaria nacional, una escuela de negocios, una universidad y un servicio de alojamiento compartido. Las considera ataques apoyados en IA, pero no puede atribuirlas a CyberStrikeAI ni a una sola campaña.

## Qué significa

El caso llega días después de que ThreatBook [retirara la versión libre de CyberStrikeAI de GitHub](/threatbook-retira-cyberstrikeai-ia-ataques/) y de que la agencia estadounidense CISA [alertara del uso de ARTEX y otros marcos ofensivos con IA](/cisa-alerta-marcos-ofensivos-ia-artex/). Retirar el código no sirve de mucho cuando ya hay copias funcionando: este operador simplemente cambió una herramienta por otra. La lección práctica es el ritmo. Siete minutos entre la primera orden y la base de datos de clientes no dejan margen a un equipo de guardia que revisa alertas por la mañana; Microsoft reconoce que sus propias alertas saltaron en varias fases, pero no siempre a tiempo.

Nuestra lectura: nada de lo que hizo el atacante es nuevo. Una aplicación PHP expuesta, contraseñas en texto plano en un archivo de configuración, un formulario de subida sin control y servidores que confían unos en otros. Lo que cambia es que la IA encadena esos errores a una velocidad que antes exigía a un atacante muy experto. Para un abonado, el riesgo inmediato son llamadas o mensajes fraudulentos que citen datos reales de su contrato, como ya ocurrió tras otros robos a operadoras.

## Cómo protegerse

Para empresas que administran servidores Linux expuestos, Microsoft recomienda:

- Parchear las aplicaciones web expuestas, limitar los paneles de administración y desactivar en PHP las funciones que ejecutan órdenes del sistema cuando no hagan falta.
- Sacar las contraseñas y claves de los archivos de configuración y guardarlas en un gestor de secretos; usar cuentas de servicio con los mínimos permisos y restringir quién puede conectarse a las bases de datos.
- Usar SSH solo con claves, desactivar el acceso con contraseña y vigilar cambios en `authorized_keys`, `sudoers` y `crontab`.
- Alertar cuando un servidor empiece a reenviar tráfico de otros o abra puertos inesperados, y vigilar ráfagas de órdenes distintas en poco tiempo, típicas de un agente automático.
- Tras un incidente, cambiar credenciales, reemplazar claves y revocar sesiones: borrar la *webshell* no invalida lo que ya se ha expuesto.

Si eres cliente de una operadora, desconfía de llamadas que te pidan códigos o pagos aunque sepan tu dirección o tu número de cliente, y activa la [verificación en dos pasos](/proteger-cuentas-contrasenas-2fa/) en tu área de cliente.

## Fuentes

- [Microsoft Security Blog: Threat actors use AI-assisted framework to target Linux systems (1 de diciembre de 2026)](https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/)
- [Cyber Security News: Microsoft Warns CyberStrikeAI Is Being Used to Attack Linux Servers (2 de diciembre de 2026)](https://cybersecuritynews.com/microsoft-warns-cyberstrikeai/)
