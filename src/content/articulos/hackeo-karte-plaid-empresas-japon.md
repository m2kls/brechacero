---
title: "Hackeo a KARTE: el robo a PLAID salpica a 570 empresas de Japón"
description: "El hackeo a KARTE, la plataforma de marketing de PLAID, expone datos de clientes de 570 empresas japonesas, entre ellas JINS y Comic Seymour. Qué se sabe y qué hacer."
date: 2026-11-29T08:58:00+01:00
category: noticias
tags: [KARTE, PLAID, JINS, NTT Solmare, filtración, Japón, cadena de suministro]
author: Redacción
photo: "File:Black Titanium Frame Eyeglasses, JINS MTF-16S-151B, 2.jpg"
imageAlt: "Gafas de la marca JINS, una de las empresas japonesas afectadas por el hackeo a KARTE"
---

El hackeo a KARTE, la herramienta de marketing y análisis de clientes de la empresa japonesa PLAID, se ha convertido en una de las mayores filtraciones del año en Japón. Un atacante entró el 13 de noviembre en los servidores de PLAID, robó credenciales internas y se llevó datos que cientos de empresas habían volcado en la plataforma. Según el informe final de la compañía, publicado el 20 de noviembre, hay datos expuestos de **570 empresas clientes**, entre ellas la cadena de ópticas JINS, que habla de hasta 18,29 millones de registros, y NTT Solmare, dueña de las tiendas de manga digital Comic Seymour y MangaPlaza. KARTE sigue apagada y no volverá hasta mediados de enero.

## Qué ha pasado en KARTE

KARTE es una plataforma muy usada por tiendas online y webs japonesas para medir qué hacen los visitantes, segmentarlos y enviarles mensajes o correos personalizados. Para funcionar, las empresas conectan sus bases de datos de clientes y sus servicios externos.

Según PLAID, en la madrugada del 13 de noviembre un tercero aprovechó una vulnerabilidad en uno de sus servidores para robar credenciales de acceso a sistemas y bases de datos. Con ellas extrajo información y, además, tomó el control de una cuenta de la propia PLAID para entrar en la consola de administración de KARTE. La empresa detectó el acceso a las 8:59 (hora de Japón), anuló las credenciales robadas y a media tarde había apagado los servidores y contenido el ataque. Desde entonces todo el servicio está parado.

PLAID no ha explicado qué vulnerabilidad se usó ni ha atribuido el ataque a ningún grupo. Ha avisado a la Comisión de Protección de Información Personal de Japón y a la policía.

## ¿Qué datos se han filtrado en el hackeo a KARTE?

El informe del 20 de noviembre agrupa lo expuesto en cuatro bloques, contados por empresas y no por personas (y que se solapan entre sí):

- **Datos que las empresas habían conectado a KARTE**, que pueden incluir información personal de sus clientes: 570 empresas.
- **Datos de comportamiento de los usuarios** (páginas vistas, clics y datos derivados como el nivel de socio): 487 empresas.
- **Datos de caché** con identificadores temporales generados por KARTE: hasta 409 empresas.
- **Claves secretas y tokens de acceso** a servicios externos conectados, sin datos personales pero muy peligrosos si no se revocan: 754 empresas.

A eso se suman 79.249 direcciones de correo de cuentas de KARTE y 45.816 contactos (nombre y correo) de la propia PLAID. La empresa ha reconocido además un error de gestión: guardaba datos de antiguos clientes que debería haber borrado al terminar sus contratos, y también se han visto afectados.

## JINS, Comic Seymour y MangaPlaza, entre los afectados

PLAID no publica la lista de clientes, pero varias empresas lo han comunicado por su cuenta. JINS Holdings anunció el 17 de noviembre que hasta unos 18,29 millones de registros de socios de su tienda online y servicios relacionados podrían haberse filtrado, según recoge ScanNetSecurity, y cortó la conexión de sus sistemas con KARTE.

NTT Solmare detalla que en Comic Seymour se han visto afectados hasta 130.000 registros (número de socio cifrado, correo, apodo, sexo, fecha de nacimiento y franja de edad) y en MangaPlaza, su tienda internacional, hasta 1,17 millones (sin correo, pero con país, fecha de nacimiento y código postal en el caso de usuarios de EE. UU.). La empresa insiste en que no se han filtrado nombres, direcciones, contraseñas ni datos de tarjeta, y que avisará a cada cliente por correo.

Es un caso típico de ataque a la cadena de suministro: ninguna de estas tiendas fue hackeada directamente, pero todas confiaban sus datos a un mismo proveedor. Recuerda a lo que pasó con [la filtración de Colla Health a través de Metabase](/filtracion-colla-health-metabase-pacientes-cancer/) o con [el robo de claves de nube a clientes de Radware](/hackeo-radware-claves-nube-clientes/).

## ¿Estoy afectado y qué debo hacer?

Si usas JINS, Comic Seymour, MangaPlaza u otras tiendas japonesas, lo más probable es que recibas un aviso por correo de la empresa en cuestión. Mientras tanto:

- **Desconfía de correos que digan venir de JINS, NTT Solmare, PLAID o tiendas similares**, sobre todo si piden iniciar sesión, confirmar datos o pagar algo. Tanto PLAID como NTT Solmare alertan de posibles campañas de phishing con los datos robados. Repasa [cómo detectar un correo de phishing](/como-detectar-phishing/).
- No abras enlaces ni adjuntos inesperados; entra siempre a la tienda escribiendo tú la dirección.
- Aunque no se hayan filtrado contraseñas, es buen momento para usar una distinta en cada servicio y activar la verificación en dos pasos. Te lo explicamos en [qué hacer si tus datos aparecen en una filtración](/datos-en-filtracion-que-hacer/).

Para las empresas que usaban KARTE, la recomendación de PLAID es clara: **revocar y regenerar todas las claves secretas y tokens** de los servicios externos que tenían conectados, porque podrían usarse para leer o escribir datos en esos sistemas. PLAID prevé reabrir KARTE por fases a mediados de enero de 2027 tras una revisión externa, y no cobrará noviembre ni el periodo de parada.

## Fuentes

- [PLAID: aviso sobre la filtración de información por acceso no autorizado (16 de noviembre)](https://plaid.co.jp/news/20261116/)
- [PLAID: resultados de la investigación sobre KARTE y previsión de reapertura (20 de noviembre)](https://plaid.co.jp/news/20261120/)
- [NTT Solmare: informe sobre la filtración de datos de Comic Seymour y MangaPlaza](https://www.nttsolmare.com/press/2026/1118.html)
- [ScanNetSecurity: hasta 18,29 millones de registros de JINS, afectados por el acceso a KARTE](https://scan.netsecurity.ne.jp/article/2026/11/26/56905.html)
