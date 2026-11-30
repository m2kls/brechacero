---
title: "Fallo crítico en RabbitMQ: cualquiera podía obtener un token de administrador"
description: "Un fallo crítico en RabbitMQ (CVSS 9,1) en el proxy OAuth2 de la consola de gestión da tokens de administrador sin credenciales. Versiones afectadas y cómo parchear."
date: 2026-11-30T18:57:00+01:00
category: vulnerabilidades
tags: [RabbitMQ, OAuth2, vulnerabilidad crítica, GHSA-cfvg-5q96-8mhm, Broadcom, mensajería]
author: Redacción
photo: "File:Rabbitmq logo.png"
imageAlt: "Logotipo de RabbitMQ, el gestor de colas de mensajes afectado por un fallo crítico en OAuth2"
---

Los mantenedores de **RabbitMQ**, uno de los gestores de colas de mensajes más usados en empresas, han publicado un aviso sobre un **fallo crítico en el proxy OAuth2 de su consola de gestión** que permite a cualquiera que llegue al puerto de administración conseguir un token con privilegios de administrador **sin usuario ni contraseña**. El aviso, identificado como **GHSA-cfvg-5q96-8mhm**, salió el 27 de noviembre con una puntuación de **9,1 sobre 10 (CVSS 4.0)** y todavía sin número CVE. Las versiones corregidas, **4.4.1 y 4.3.8**, están disponibles desde el 16 de noviembre. No se conocen ataques, pero con la información ya pública conviene actualizar cuanto antes.

## Qué falla en RabbitMQ

El problema está en una pieza concreta: el proxy que el plugin de gestión usa para pedir tokens al proveedor de identidad (Keycloak, Entra ID, Okta y similares) cuando la consola se configura con inicio de sesión OAuth2. Según el aviso de seguridad del proyecto en GitHub, ese punto de acceso atiende peticiones de cualquier llamante sin comprobar quién es, añade por su cuenta el secreto de cliente que el servidor tiene guardado y reenvía tal cual los permisos solicitados.

El resultado es que una persona anónima puede obtener un token firmado con todos los permisos que el proveedor de identidad conceda a ese cliente. Ese token sirve en la API de gestión y también en las conexiones AMQP, es decir, da acceso a las colas y a los mensajes de todos los hosts virtuales. El investigador que lo descubrió, identificado como shanz0ng, lo demostró en la imagen oficial de Docker de RabbitMQ 4.4.0 creando una cuenta de administrador persistente.

## ¿Estoy afectado por el fallo de RabbitMQ?

Solo están expuestas las instalaciones que cumplen dos condiciones: tener activados los plugins de gestión y OAuth2 siguiendo la configuración documentada, y haber definido el ajuste `management.oauth_client_secret`. Quien use usuarios y contraseñas internos de RabbitMQ, sin OAuth2 en la consola, no está afectado.

Las versiones vulnerables son:

- **4.4.0** (corregida en 4.4.1).
- **4.3.3 a 4.3.7** (corregida en 4.3.8). El proxy problemático llegó en la 4.3.3, publicada en julio.
- **4.2.9 a 4.2.12** (corregida en 4.2.13, que solo distribuye Broadcom a sus clientes, porque el soporte comunitario de la rama 4.2 terminó el 31 de julio).

El mismo día se publicaron otros seis avisos de RabbitMQ, entre ellos uno de gravedad alta por falsificación de peticiones (CSRF) en la API de gestión. Todos quedan corregidos con las versiones de noviembre.

## Cómo protegerte

1. **Actualiza a RabbitMQ 4.4.1 o 4.3.8**. Si sigues en 4.2, valora migrar a una rama con soporte o pide la 4.2.13 a Broadcom.
2. **Si no puedes actualizar ya**, el aviso propone dos medidas temporales: eliminar el ajuste `management.oauth_client_secret` o poner autenticación delante del puerto de gestión (por ejemplo, un proxy inverso con inicio de sesión o una VPN). Ojo: algunos proveedores de identidad necesitan ese secreto para el inicio de sesión o la renovación de tokens, así que quitarlo puede romper el acceso a la consola.
3. **No expongas la consola a internet**. El puerto de gestión (15672 por defecto) debería ser accesible solo desde redes de administración.
4. **Revisa cuentas y registros**. Parchear no borra una cuenta de administrador creada antes aprovechando el fallo, y el aviso no explica cómo saber si alguien pidió tokens indebidamente. Comprueba la lista de usuarios, los permisos y los registros de acceso del proveedor de identidad.

RabbitMQ funciona sobre Erlang/OTP, que hace unos días corrigió también un [fallo crítico en su cliente TLS](/fallo-erlang-otp-tls-cve-2026-124286/), así que es buen momento para revisar a la vez la versión del broker y la del runtime. Si quieres entender cómo se clasifican estos avisos, tienes nuestra guía sobre [qué es una CVE y cómo leer su puntuación](/que-es-una-cve/).

## Fuentes

- [Aviso GHSA-cfvg-5q96-8mhm de RabbitMQ (GitHub)](https://github.com/rabbitmq/rabbitmq-server/security/advisories/GHSA-cfvg-5q96-8mhm)
- [Avisos de seguridad de RabbitMQ](https://www.rabbitmq.com/security)
- [Información de versiones de RabbitMQ](https://www.rabbitmq.com/release-information)
- [The Hacker News: Critical RabbitMQ OAuth2 Flaw Could Grant Admin Access Without Credentials](https://thehackernews.com/2026/11/critical-rabbitmq-oauth2-flaw-could.html)
