---
title: "Hackeo a Verisk: Inception dice tener 17,5 millones de contratos de seguros"
description: "El grupo Inception asegura haber robado 1 TB a Verisk, el gigante de datos del seguro, con 17,5 millones de contratos de clientes. Verisk no lo confirma. Qué se sabe."
date: 2026-11-29T13:24:00+01:00
category: noticias
tags: [Verisk, Inception, filtración, seguros, extorsión, vishing, Estados Unidos]
author: Redacción
photo: "File:Newport, Jersey City waterfront, skyline.jpg"
imageAlt: "Rascacielos del barrio de Newport en Jersey City, donde tiene su sede Verisk, empresa que Inception dice haber hackeado"
---

El grupo de extorsión Inception asegura haber hackeado a **Verisk**, una de las mayores empresas de datos y análisis para el sector asegurador del mundo, y haberse llevado algo más de 1 TB de información: 67.672 archivos con 4.062 tablas de bases de datos, 854,6 millones de filas y, según su ficha, **17,5 millones de contratos de seguros de clientes**. El grupo añadió a la compañía a su web de filtraciones el jueves 26 de noviembre con un plazo de 24 horas para negociar. Ese plazo ya ha vencido y, a mediodía del domingo 29, Verisk no ha confirmado ni desmentido el supuesto hackeo. Todo lo que se sabe del contenido procede de los propios delincuentes y no está verificado.

## Qué es Verisk y por qué importa este supuesto hackeo

Verisk, con sede en Jersey City (Nueva Jersey), no es una marca conocida por el gran público, pero está detrás de buena parte del negocio asegurador. Vende a aseguradoras y reaseguradoras bases de datos de siniestros, modelos de riesgo de catástrofes (huracanes, terremotos, inundaciones) y herramientas para detectar fraudes en las reclamaciones. Eso significa que maneja información de pólizas y de bienes asegurados de millones de personas y empresas que nunca han tratado directamente con ella.

Por eso un robo de datos en Verisk, si se confirma, tendría un efecto en cadena: los afectados serían sobre todo clientes de sus clientes.

## Qué dice Inception que robó a Verisk

Según la ficha del grupo, recogida por rastreadores de filtraciones como HookPhish y analizada por la consultora británica CyPro, el supuesto botín incluye:

- 17,5 millones de contratos de seguros de clientes de Verisk.
- Análisis de pérdidas modelizadas y registros de contratos de reaseguro.
- 110 GB de archivos de pérdidas y 123 catálogos de eventos de los modelos de catástrofes de la empresa.
- Unos 6,9 millones de ubicaciones de Estados Unidos anonimizadas.
- 267 GB de almacenamiento repartidos entre 176 entornos de clientes.

La ficha menciona además a grandes empresas que aparecerían en los datos, como las corredoras Marsh y Aon, o compañías como Merck, Mattel y CSX. Que una empresa figure en ese listado no significa que haya sufrido un ataque propio: serían datos suyos guardados en los sistemas de Verisk.

CyPro subraya que, cuando analizó la reivindicación, no había ninguna muestra validada de los datos ni constancia de que se hubieran publicado. El grupo tampoco dice haber cifrado los sistemas de Verisk ni ha indicado una cifra de rescate.

## ¿Ha confirmado Verisk el ataque?

No. La empresa no ha publicado ningún comunicado, aviso ni nota de prensa sobre un incidente de seguridad, y su sala de prensa solo recoge estos días noticias comerciales. Como recuerda CyPro, el silencio no demuestra que no haya pasado nada: muchas compañías tardan semanas en confirmar un robo de datos mientras lo investigan, y en Estados Unidos las notificaciones oficiales a afectados suelen llegar meses después.

## Inception y las llamadas falsas al soporte informático

Inception es una web de extorsión aparecida en noviembre que ya ha reivindicado ataques contra GoDaddy, Paramount, McDonald's, Mattel y la matriz de Burger King. Ya contamos los casos de [Paramount](/hackeo-paramount-inception-datos/) y de [Burger King](/hackeo-burger-king-rbi-inception-datos-clientes/).

Okta cree "muy probable" que detrás esté el grupo que sigue como O-UNC-053, especializado en el **vishing**: llamar a empleados haciéndose pasar por el soporte informático para que introduzcan su usuario, contraseña y código de doble factor en una web falsa. Lo explicamos en detalle en [la alerta de Okta sobre Inception y ShinyHunters](/okta-shinyhunters-inception-vishing/). Según CyPro, entre los dominios falsos detectados en esa campaña había cuatro con temática de Verisk registrados el 24 de noviembre, dos días antes de la reivindicación. Esos dominios por sí solos no prueban que nadie cayera en la trampa, pero encajan con la forma de actuar del grupo.

## Qué pueden hacer empresas y asegurados

Si eres un particular, no tienes forma de saber si tus datos están en el supuesto botín, y por ahora no hay nada publicado. Lo prudente es desconfiar de llamadas, correos o SMS que mencionen tu póliza o un siniestro y pidan datos bancarios, contraseñas o un pago urgente. Ante la duda, cuelga y llama tú a tu aseguradora al número de su web oficial. Las señales para reconocer estos engaños son las de nuestra guía sobre [cómo detectar un phishing](/como-detectar-phishing/).

Para las empresas, el caso es otro recordatorio de que el punto débil de estos ataques es la mesa de ayuda:

- Verificar la identidad de quien pide restablecer una contraseña o un segundo factor con un método que no sea la propia llamada (devolver la llamada a un número interno, validación con su responsable).
- Usar métodos de doble factor resistentes al phishing, como llaves FIDO2 o passkeys, que no sirven en una web falsa.
- Vigilar el registro de dominios que imitan la marca y avisar a la plantilla cuando aparezcan.
- Revisar qué datos de clientes comparten con proveedores como Verisk y qué cláusulas de notificación de incidentes tienen los contratos.

Actualizaremos esta noticia si Verisk se pronuncia o si el grupo publica los datos.

## Fuentes

- [CyPro – Verisk ransomware claim: what INCEPTION alleges](https://cypro.co.uk/insights/cyber-bulletins/verisk-ransomware-claim-what-inception-alleges/) (26/11/2026)
- [HookPhish – Verisk Data Breach: Inception Ransomware Claim](https://www.hookphish.com/blog/ransomware-group-inception-hits-verisk/)
- [Kalir Pulse – Inception ransomware leaks 17.5 million insurance contracts at Verisk](https://pulse.kalir.io/en/brief/ransomware-inception-publica-a-verisk-y-09aaa9d8)
- [Verisk – Sala de prensa](https://www.verisk.com/company/newsroom/recent-news/)
