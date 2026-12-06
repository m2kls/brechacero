---
title: "Hackeo a Mooney: roban IBAN y documentos de identidad en Italia"
description: "Mooney, la red de pagos de los estancos italianos, confirma un hackeo con robo de datos. Los atacantes dicen tener 37.241 IBAN y 80.484 códigos fiscales."
date: 2026-12-06T06:55:00+01:00
category: noticias
tags: [Mooney, Italia, filtración de datos, IBAN, extorsión, Intesa Sanpaolo, h4x0r LAaB]
author: Redacción
photo: "File:Italy Tobacco shop sign 01.JPG"
imageAlt: "Letrero de un estanco en Italia, el tipo de comercio donde opera la red de pagos Mooney"
---

**Mooney, la entidad de dinero electrónico italiana que permite pagar recibos, multas y recargas en estancos y bares de todo el país, ha confirmado un hackeo con robo de datos.** El 5 de diciembre la empresa reconoció en un comunicado que una "organización criminal" atacó a Mooney S.p.A. y Mooney Servizi S.p.A., que intentaron extorsionarla y que no ha pagado el rescate. Un día antes, un grupo nuevo llamado **h4x0r LAaB** se había atribuido el ataque y asegura tener unos 66 GB con **37.241 IBAN, 80.484 códigos fiscales y casi 30.000 documentos de identidad y de prevención del blanqueo**. Mooney no confirma esas cifras.

## Qué es Mooney y por qué importa este hackeo

Mooney nació de la fusión de SisalPay y Banca 5 y pertenece al grupo bancario Intesa Sanpaolo. Funciona a través de una red de entre 30.000 y más de 45.000 puntos de venta (las cifras varían según la fuente) donde millones de personas pagan facturas, avisos de PagoPA, transferencias o recargas de móvil y tarjetas prepago. Los comercios gestionan su actividad en el portal **MyMooney**, que es precisamente el objetivo que señala el grupo.

Por eso los datos que dicen haber robado son especialmente delicados: no son solo correos o teléfonos, sino **cuentas bancarias, documentos de identidad con foto y expedientes antiblanqueo** de comerciantes y clientes. Es material ideal para suplantar identidades o montar estafas muy creíbles.

![Tabla con las cifras del hackeo a Mooney según los atacantes y según la empresa](/img/articulos/hackeo-mooney-cifras.png)
*Gráfico: Brecha Cero, con datos del comunicado de Mooney, Fanpage y Cyber Security 360.*

## Lo que confirma Mooney y lo que no

Según el comunicado, recogido por Cyber Security 360, Mooney detectó y contuvo la intrusión "sin ningún impacto en la operativa de la empresa", avisó a las autoridades competentes en plazo e informó a las personas y proveedores implicados. También sostiene que "gran parte de las críticas" publicadas en prensa no tienen que ver directamente con su infraestructura, sin aclarar qué sistemas sí se vieron afectados.

Lo que la empresa no dice es tan importante como lo que dice: no confirma cuántas personas están afectadas, qué tipo de datos salieron ni cuándo. El grupo afirma que robó la información el **10 de julio de 2026**, casi cinco meses antes de hacerlo público, y que controla más de 48.000 cuentas a las que habría cambiado la contraseña. El diario Fanpage revisó con un experto las muestras publicadas y encontró fichas de comercios con nombre, dirección, NIF, teléfono y correo, además de documentos de identidad con la cara visible. Medios italianos apuntan a posibles fallos de diseño (APIs sin autenticación, contraseñas por defecto en Keycloak, credenciales dentro de la app de Android), pero nada de eso está confirmado.

## ¿Estoy afectado?

Si eres comerciante con terminal Mooney o has usado sus servicios en Italia para domiciliaciones, transferencias o tarjetas prepago, puede que tus datos estén en ese lote. Mooney dice haber avisado a los afectados, así que revisa tu correo y tu PEC. Para el resto de usuarios el riesgo principal no es que te vacíen la cuenta con el IBAN (con un IBAN solo no se puede sacar dinero), sino las **estafas que vienen después**.

## Cómo protegerte

- **Desconfía de llamadas, SMS o correos que mencionen Mooney** y te pidan actualizar datos bancarios, instalar una app o dar códigos. Son el siguiente paso típico tras una filtración, como explicamos en nuestra guía para [detectar phishing](/como-detectar-phishing/).
- **Revisa tus movimientos y adeudos domiciliados**: un IBAN filtrado puede usarse para domiciliaciones fraudulentas, que puedes devolver si actúas rápido.
- **Si eres comercio, cambia la contraseña de MyMooney** desde el canal oficial y activa la verificación en dos pasos si está disponible (te explicamos cómo en [proteger cuentas con 2FA](/proteger-cuentas-contrasenas-2fa/)).
- **Vigila el uso de tu documento de identidad**: si ves altas de servicios que no reconoces, denúncialo y pide a tu banco más controles.

## Nuestra lectura

El caso Mooney encaja en un patrón que hemos visto muchas veces este otoño: una empresa de pagos que reconoce el ataque solo después de que el grupo lo haga público, y con un comunicado que confirma lo mínimo. Que Mooney rechace pagar es la decisión correcta y coherente con lo que piden las autoridades (Reino Unido acaba de [prohibir pagar rescates](/reino-unido-prohibe-pagar-rescates-ransomware/) en el sector público), pero no le exime de explicar qué datos se fueron y desde cuándo. Si la fecha de julio es cierta, los afectados han estado cinco meses expuestos sin saberlo.

Para lectores en España la lección es directa: las redes de pago en comercios de barrio manejan datos bancarios y documentos de identidad de mucha gente, y suelen estar menos vigiladas que un banco. Como entidad de dinero electrónico, Mooney está sujeta en Italia al reglamento europeo DORA y al RGPD, así que lo previsible es que el Garante de privacidad y el Banco de Italia pidan explicaciones. Hace unos días el Garante ya multó a [Sicuritalia](/multa-sicuritalia-geolocalizacion-vigilantes/) con más de dos millones de euros por otro caso de datos.

## Fuentes

- [Cyber Security 360: Mooney conferma l'attacco informatico e il furto di dati](https://www.cybersecurity360.it/nuove-minacce/mooney-conferma-lattacco-informatico-e-il-furto-di-dati-cosa-sappiamo/)
- [Fanpage: Un gruppo hacker sostiene di aver bucato Mooney](https://www.fanpage.it/innovazione/tecnologia/un-gruppo-hacker-sostiene-di-aver-bucato-mooney-oltre-60-gb-di-dati-iban-e-documenti-sul-dark-web/)
- [Pasquale Pillitteri: Mooney confirms hacker attack, says no ransom was paid](https://pasqualepillitteri.it/en/news/39743/mooney-confirms-cyberattack-no-ransom-paid)
