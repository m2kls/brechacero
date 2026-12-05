---
title: "Hackeo a Acquia: roban credenciales de webs Drupal de sus clientes"
description: "El hackeo a Acquia, la nube de Drupal, pudo exponer claves y contraseñas guardadas por sus clientes. Qué se llevaron y qué credenciales hay que cambiar ya."
date: 2026-12-05T06:55:00+01:00
category: noticias
tags: [Acquia, Drupal, hackeo, credenciales, filtración de datos, nube, SAML]
author: Redacción
photo: "File:Boston - 53 State Street, Exchange Place - panoramio.jpg"
imageAlt: "Rascacielos Exchange Place en el centro de Boston, la ciudad donde tiene su sede Acquia"
---

El hackeo a Acquia, la empresa que aloja y gestiona miles de webs hechas con Drupal, es más serio de lo que parecía cuando se notó como una simple caída de servicios. La compañía de Boston ha confirmado que los intrusos pudieron copiar datos de configuración de los entornos de sus clientes, incluidas variables de entorno donde suelen guardarse contraseñas de bases de datos, claves de API y certificados. Por eso pide a todos sus clientes y socios que **cambien todas las credenciales** que tuvieran en la plataforma. La alerta la ha recogido SecurityWeek este 4 de diciembre a partir de la página de estado y de la guía de acciones que Acquia ha ido actualizando durante dos semanas.

## Qué ha pasado en Acquia

Según la cronología publicada por la propia empresa, la actividad maliciosa empezó el 19 de noviembre y se detectó el 21. Al día siguiente Acquia apagó de forma temporal buena parte de sus herramientas (el panel Cloud UI, Code Studio, Content Hub, Acquia Source, Web Governance y sus servicios de IA) para poder renovar sus propias claves. Las webs de los clientes siguieron funcionando en todo momento.

La recuperación no fue lineal. El 27 de noviembre Acquia detectó **nueva actividad sospechosa** y frenó la restauración para contener el problema; la retomó el 28 y el 30 ya funcionaban los servicios principales. A 2 de diciembre todavía quedaban funciones sin recuperar, y la guía para clientes se ha seguido ampliando hasta el 4 de diciembre.

![Cronología del ciberataque a Acquia entre el 19 de noviembre y el 4 de diciembre de 2026](/img/articulos/acquia-ciberataque-cronologia.png)
*Gráfico: Brecha Cero, con datos de Acquia.*

## Qué datos se han visto afectados

El ataque buscaba credenciales. Acquia cree que los intrusos copiaron configuración de los entornos de clientes, y señala como especialmente expuestos los archivos donde los desarrolladores de Drupal suelen dejar secretos (como `secrets.settings.php` o la carpeta `nobackup`), las variables de entorno, la configuración y las bases de datos. También pueden estar comprometidas las **claves privadas y certificados SAML** que usan muchas organizaciones para el inicio de sesión único.

En su resumen del 24 de noviembre, la empresa decía que el incidente parecía limitado a credenciales robadas y que no había pruebas de que se hubieran visto afectados datos de clientes finales. La investigación sigue abierta y Acquia no ha dicho cuántos clientes están afectados ni quién está detrás.

## ¿Estoy afectado?

Si visitas webs alojadas en Acquia, no tienes que hacer nada: el riesgo está en las organizaciones que las gestionan. Acquia trabaja sobre todo con grandes empresas, universidades, medios y administraciones públicas, también en Europa. Si tu empresa o tu agencia trabaja con Acquia Cloud, Site Factory, Code Studio, Pipelines o Acquia Source, **sí estás afectado** y tienes tareas pendientes.

## Qué credenciales cambiar ya

La guía de Acquia es clara: "si dudas si rotar algo, rótalo". En resumen:

- **Borrar y volver a emitir** todas las credenciales guardadas en los entornos y en Pipelines: variables de entorno, secretos, archivos de configuración y datos en la base de datos. Hay que hacerlo también en cada servicio externo (pasarelas de pago, CRM, correo, almacenamiento), porque si no, la clave robada sigue valiendo.
- **SAML**: generar una clave privada y un certificado nuevos (no reutilizar el antiguo), registrarlo en el proveedor de identidad, comprobar que el acceso funciona y borrar el viejo.
- Sustituir los **tokens de la Cloud API creados antes del 9 de mayo de 2025** y rotar los de DAM, búsqueda y reenvío de registros.
- Volver a añadir las claves SSH y actualizar los `known_hosts`, porque Acquia ha cambiado sus claves de servidor.
- Bloquear las direcciones IP que ha publicado la empresa y **revisar los registros** de los proveedores conectados desde el 19 de noviembre (y el tráfico de red desde el 16).

Un detalle práctico: las tareas programadas que llevan una contraseña en el propio comando fallarán tras el cambio si no se actualizan.

## Nuestra lectura

Este caso encaja en un patrón que llevamos semanas contando: los atacantes ya no van a por la web de una empresa, sino a por el proveedor que guarda las llaves de cientos de ellas. Pasó con el [fallo de Azure API Management que robaba secretos de clientes](/fallo-azure-api-management-secretos/) y vuelve a pasar ahora con Acquia. Para las organizaciones que usan Drupal, el golpe llega además tras dos fallos explotados en el instalador del propio CMS ([el primero](/fallo-drupal-instalador-explotado/) y [el parche que no bastaba](/drupal-nuevo-fallo-instalador-cve-2026-136716/)).

La lección es incómoda pero útil: guardar contraseñas en texto plano dentro de archivos de configuración o variables de entorno es lo habitual, y por eso un robo de configuración se convierte en un robo de llaves. Lo sensato es mover los secretos a un gestor dedicado, darles el mínimo permiso posible y tener ensayado cómo cambiarlos todos en un día. Quien lo tenga preparado resolverá este incidente en horas; quien no, tendrá que revisar a mano cada integración. La misma lógica vale a escala personal, como explicamos en nuestra guía para [proteger cuentas con contraseñas únicas y 2FA](/proteger-cuentas-contrasenas-2fa/).

## Fuentes

- [Acquia: acciones para clientes por el incidente de seguridad de noviembre de 2026](https://docs.acquia.com/resources/help/102016-customer-actions-november-2026-security-incident)
- [Acquia Status: actualizaciones del incidente](https://status.acquia.com/incidents/289tg0v47fx0)
- [SecurityWeek: Acquia Data Breach Puts Customer Credentials at Risk](https://www.securityweek.com/acquia-data-breach-puts-customer-credentials-at-risk/)
