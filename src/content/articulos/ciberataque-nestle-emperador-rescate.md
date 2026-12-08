---
title: "Ciberataque a Nestlé: piden 80 millones de rescate y la empresa investiga"
description: "Nestlé investiga un posible ciberataque tras la reivindicación del grupo Emperador, que pide 80 millones de dólares. Qué datos dicen tener y qué se ha comprobado."
date: 2026-12-08T04:55:00+01:00
category: noticias
tags: [Nestlé, ciberataque, ransomware, Emperador, extorsión, filtración de datos, Suiza]
author: Redacción
photo: "File:Nestle Vevey 2014.jpg"
imageAlt: "Sede de Nestlé en Vevey (Suiza), la multinacional que investiga un posible ciberataque"
---

**Nestlé** está investigando un posible **ciberataque** después de que el grupo de extorsión **Emperador** asegurara el domingo 6 de diciembre que había robado 51 GB de datos internos de la multinacional suiza y exigiera un rescate de **80 millones de dólares** en criptomonedas. La compañía ha confirmado a la agencia AFP que analiza «indicios de un incidente de ciberseguridad» con ayuda de expertos externos, pero no ha confirmado ningún robo de datos y asegura que su actividad sigue con normalidad. Importa porque Nestlé tiene unos 271.000 empleados, una red enorme de proveedores y una plantilla importante en España.

## Qué se sabe del ciberataque a Nestlé

Según las webs que vigilan los portales de filtraciones, Emperador publicó su reivindicación la noche del domingo con una cuenta atrás de 20 días: si no recibe el pago, en Bitcoin o Monero, promete difundir el material hacia el **26 de diciembre**. Para dar credibilidad a su amenaza colgó algunas muestras.

El grupo describe un botín de unos 360.000 archivos con supuestas fichas de casi un millón de empleados, más de 138.000 fotos de documentos de identidad, 24,4 millones de mensajes de registro relacionados con pagos, datos de clientes e información de los sistemas SAP y de la plataforma de pagos NestPay. Ninguna de esas cifras está verificada, y hay incoherencias: su propia web de filtraciones muestra 17 GB, no 51.

![Tabla que compara lo que reivindica Emperador sobre Nestlé con lo que se ha comprobado](/img/articulos/nestle-ciberataque-emperador-datos.png)
*Gráfico: Brecha Cero, con datos de Nestlé (vía AFP), FrenchBreaches, Cyberattaque.org y Cyber Security News.*

El lunes 7 apareció un segundo actor, **The Cabal**, que publicó en su web de la red oscura parte de un archivo atribuido a Nestlé. El medio francés FrenchBreaches lo ha analizado y concluye que parece una exportación del directorio de **Microsoft Entra ID** (antes Azure AD) de la empresa: 987.400 registros con nombre visible, identificador de inicio de sesión y, en muchos casos, correo, país, departamento o cargo. Más de la mitad corresponden a **cuentas de invitados externos** (proveedores, socios, agencias) y más de 100.000 están desactivadas. No hay contraseñas, datos bancarios ni documentos de identidad en ese fichero. No está claro si los dos grupos están relacionados ni de dónde sale exactamente cada conjunto de datos.

## ¿Quién podría verse afectado?

Si el material es auténtico, los principales expuestos serían **empleados, extrabajadores y colaboradores externos** que han tenido una cuenta en el entorno de Microsoft de Nestlé, incluidos proveedores y agencias de todo el mundo. FrenchBreaches contó unos 16.500 registros ligados a Francia; no hay cifra pública para España, donde la empresa tiene sede en Esplugues de Llobregat y varias fábricas.

Para los consumidores, por ahora no hay indicios de que se hayan expuesto datos de tarjetas: el análisis de Cyberattaque.org de la muestra de pagos, unos cuatro segundos de actividad del 8 de octubre, no encontró números completos ni códigos de seguridad utilizables.

## Qué hacer si trabajas con Nestlé o eres proveedor

- **Espera correos de phishing muy creíbles.** Con nombres, cargos y departamentos reales, un atacante puede fingir ser un compañero, un responsable de compras o el departamento de TI. Repasa las señales en nuestra guía para [detectar phishing](/como-detectar-phishing/).
- **Desconfía de cambios de cuenta bancaria** en facturas o pagos, aunque el correo parezca interno: confírmalos por teléfono con un número que ya conocieras.
- Si tu empresa tiene una cuenta de invitado en el entorno de Nestlé, revisa que use **verificación en dos pasos** resistente al phishing; te explicamos cómo en [proteger tus cuentas con 2FA](/proteger-cuentas-contrasenas-2fa/).
- No descargues los archivos «filtrados» aunque circulen enlaces: además de ilegal, es una vía habitual para distribuir malware.

## Nuestra lectura: un directorio filtrado vale más de lo que parece

Que en el fichero no haya contraseñas no lo hace inofensivo. Un directorio corporativo completo es un mapa de la organización: quién trabaja en finanzas, quién aprueba pagos, qué empresas externas tienen acceso. Es exactamente lo que necesitan los grupos que hacen fraude del CEO o campañas de vishing contra el servicio de ayuda, como vimos con [Okta y los ataques por teléfono](/okta-shinyhunters-inception-vishing/). Y el alto número de cuentas de invitados activas apunta a un problema muy común en grandes empresas: accesos de terceros que nadie revisa ni da de baja.

También conviene leer con escepticismo las cifras de Emperador. Los grupos de extorsión inflan el volumen para presionar, y una demanda de 80 millones a una empresa que no ha confirmado el robo es, sobre todo, una operación de imagen. La pregunta clave es si hubo una intrusión reciente o si se trata de datos de un acceso antiguo o de un proveedor, algo que solo Nestlé puede aclarar. Casos recientes como la [filtración de Woolworths](/filtracion-woolworths-14-millones-clientes/) muestran que las primeras cifras de los atacantes rara vez coinciden con las definitivas.

## Fuentes

- [AFP vía CP24: Nestlé probing possible cyberattack after hackers demand US$80M (7 de diciembre de 2026)](https://www.cp24.com/news/world/2026/12/07/nestle-probing-possible-cyberattack-after-hackers-demand-us80m/)
- [FrenchBreaches: Nestlé piraté, les hackers réclament 80 millions de dollars (actualizado el 8 de diciembre de 2026)](https://frenchbreaches.com/blog/nestle-cyberattaque-ransomware-emperador-fuite-donnees)
- [Cyber Security News: Nestlé Faces $80 Million Ransom Demand After Alleged Cyber Breach (8 de diciembre de 2026)](https://cybersecuritynews.com/nestle-faces-80-million-ransom-demand/)
