---
title: "Fuga de 125 millones de SMS en CSC Telecom: códigos y datos bancarios al aire"
description: "Fuga de SMS en CSC Telecom: una base de datos abierta expuso 125 millones de mensajes con códigos de acceso y datos de bancos como Swedbank y SEB en el Báltico."
date: 2026-11-29T20:54:00+01:00
category: privacidad
tags: [CSC Telecom, fuga de datos, SMS, Swedbank, SEB, Letonia, Países bálticos]
author: Redacción
photo: "File:SMS-mobile.jpg"
imageAlt: "Mensaje SMS en la pantalla de un teléfono móvil, como los expuestos en la fuga de CSC Telecom"
---

La fuga de SMS de CSC Telecom es una de las mayores exposiciones de mensajes de texto conocidas en Europa: más de 125 millones de SMS enviados entre octubre de 2022 y septiembre de 2026 quedaron accesibles en internet a través de una base de datos sin protección. La descubrieron los investigadores de Cybernews el 28 de septiembre y la hicieron pública a mediados de noviembre, una vez cerrado el acceso. Entre los mensajes había códigos de un solo uso, enlaces para restablecer contraseñas, saldos bancarios e incluso resultados de pruebas médicas de clientes de bancos, aerolíneas y aseguradoras de Letonia, Lituania y Estonia.

Importa más allá del Báltico porque muestra un punto débil que casi nadie mira: los proveedores intermediarios que envían SMS en nombre de las empresas. Un fallo en uno solo de ellos deja al descubierto los mensajes de decenas de compañías.

## ¿Qué ha pasado en CSC Telecom?

Según la investigación de Cybernews, recogida también por Escudo Digital, la filial letona de CSC Telecom, un proveedor de envío masivo de SMS, tenía una base de datos ClickHouse accesible públicamente y actualizada en tiempo real. Contenía el texto completo de cada mensaje, el número de teléfono del destinatario, la fecha y hora, datos de facturación y enrutamiento de red, y el identificador de la empresa que lo enviaba. Solo en septiembre de 2026 pasaron por ella más de 3 millones de SMS.

Los investigadores avisaron al proveedor el 29 de septiembre y comprobaron que la base de datos dejó de estar expuesta el 27 de octubre. CSC Telecom no respondió a Cybernews, pero la aseguradora Artea Life sí ha explicado que el 11 de noviembre el proveedor le confirmó un "incidente de seguridad relacionado con una vulnerabilidad de configuración de acceso", que asegura haber corregido sin detectar ningún ataque.

## ¿A quién afecta la fuga de SMS?

Entre los remitentes identificados figuran los bancos Swedbank y SEB, la aerolínea airBaltic, las aseguradoras ERGO y Compensa, la línea de emergencias 112 de Letonia, Porsche, el supermercado online Barbora y cadenas como DEPO, IKI o Akropolis. Las respuestas de las empresas varían:

- **SEB Letonia** dice que solo usa a CSC Telecom "de forma limitada" para mensajes comerciales sobre fondos de pensiones y que el proveedor no le informó del incidente.
- **airBaltic** está evaluando el alcance con el proveedor y considera "prematuro" sacar conclusiones.
- **Artea** ha suspendido el uso de CSC Telecom mientras investiga.

Cybernews no ha encontrado pruebas de que delincuentes accedieran a los registros ni de robos de cuentas derivados, pero tampoco puede descartarlo: la base de datos estuvo abierta al menos un mes desde que se detectó, y se desconoce desde cuándo.

## ¿Por qué es peligrosa una fuga de SMS?

Los códigos de un solo uso caducan en minutos, así que su exposición antigua tiene poco valor. El riesgo real está en el resto: un listado que relaciona números de teléfono con el banco, la aseguradora o la aerolínea de cada persona, con fragmentos de saldos, IBAN o reservas de vuelos, es material ideal para el *smishing* y el *vishing*. Un estafador que sabe que eres cliente de un banco concreto y conoce detalles reales de tu cuenta resulta mucho más creíble cuando te escribe o te llama haciéndose pasar por él.

## Cómo protegerte

Aunque la fuga se concentra en los países bálticos, los consejos valen para cualquiera:

- **Desconfía de SMS y llamadas que citan datos reales** de tus servicios. Que conozcan tu banco no prueba que sean tu banco; cuelga y llama tú al número oficial. Repasa las señales de alarma en nuestra guía para [detectar phishing](/como-detectar-phishing/).
- **Cambia de SMS a una aplicación de autenticación o llaves de seguridad** siempre que el servicio lo permita. Los SMS pasan por intermediarios que no controlas; lo explicamos en la guía sobre [contraseñas y verificación en dos pasos](/proteger-cuentas-contrasenas-2fa/).
- **Si recibiste SMS de las empresas citadas en los últimos cuatro años**, cambia las contraseñas de banca y correo y vigila los movimientos.
- **Nunca reenvíes un código** recibido por SMS a nadie que te lo pida, aunque diga ser del servicio técnico.

## Fuentes

- [Cybernews: Huge European telecom leak exposes Swedbank, SEB, airBaltic and dozens of other companies' clients](https://cybernews.com/security/csc-telecom-leaks-swedbank-seb-sms-messages/)
- [Escudo Digital: Telecom data breach exposes more than 125 million SMS messages in Europe](https://www.escudodigital.com/en/cybersecurity/telecom-data-breach-exposes-more-125-million-sms-messages-europe.html)
