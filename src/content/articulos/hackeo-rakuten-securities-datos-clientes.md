---
title: "Hackeo a Rakuten Securities: datos de 4,4 millones de clientes expuestos"
description: "El hackeo a Rakuten Securities expuso datos de 4,41 millones de personas desde un entorno de pruebas. La broker admite que incumplió sus normas y estudia compensar."
date: 2026-12-06T02:55:00+01:00
category: noticias
featured: true
tags: [Rakuten Securities, Rakuten, filtración de datos, Japón, inyección SQL, entorno de pruebas, broker]
author: Redacción
photo: "File:Rakuten Crimson House.jpg"
imageAlt: "Rakuten Crimson House, sede del grupo Rakuten en Tokio, al que pertenece el broker Rakuten Securities"
---

El **hackeo a Rakuten Securities**, el mayor broker online de Japón, ya tiene explicación oficial y es de las que escuecen: los datos robados no estaban en los sistemas de producción, sino en un **entorno de pruebas** donde nunca debieron estar. En su tercer informe, publicado el 4 de diciembre, la compañía del grupo Rakuten reconoce que copiar datos reales de clientes a ese entorno **incumplió sus propias normas internas** y anuncia que estudiará compensar "caso a caso" a quien sufra daños en sus activos. La filtración afecta a los identificadores de acceso de unos **11,98 millones de cuentas** y a datos personales de **4,41 millones de personas**.

## Qué ha pasado en Rakuten Securities

Según la cronología que la empresa ha detallado y que recogen Impress Watch y SBBIT, los atacantes empezaron a tantear el 27 de octubre una API de un proveedor externo que estaba expuesta en el entorno de pruebas (lo que la empresa llama STG). El 8 de noviembre consiguieron entrar mediante una **inyección SQL** e instalaron un programa malicioso. Las salidas de datos se confirmaron el 11 y el 15-16 de noviembre, y Rakuten Securities no detectó la intrusión hasta el **16 de noviembre**, casi tres semanas después del primer acceso.

El entorno de pruebas tenía un cortafuegos de aplicaciones web (WAF), pero un ajuste de bloqueo mal configurado dejaba algunas rutas de acceso fuera de su protección. Y, sobre todo, la empresa había copiado datos de producción **sin enmascarar** a una base de datos de pruebas para ensayar una actualización del software de base de datos. Sus normas exigen datos ficticios o anonimizados; usar datos reales requiere una solicitud de excepción con medidas de protección adicionales, que nunca se tramitó.

![Cronología del hackeo a Rakuten Securities entre el 27 de octubre y el 4 de diciembre de 2026](/img/articulos/rakuten-securities-hackeo-cronologia.png)
*Gráfico: Brecha Cero, con datos de Rakuten Securities, Impress Watch y SBBIT.*

## ¿Qué datos se han filtrado?

Hay dos grupos de afectados. En unos **11,98 millones de cuentas** quedaron expuestos el código de sucursal, el código de cliente y el identificador de acceso (distinto del Rakuten ID). En **4,41 millones de registros** hay además nombre, fecha de nacimiento, dirección, teléfono, correo, empresa en la que trabaja, cuenta bancaria de retirada de fondos, ingresos y patrimonio declarados (en tramos, no cifras exactas), saldo por tipo de producto, sexo y nacionalidad. Unos 1,19 millones de esos registros son de personas que pidieron abrir cuenta pero nunca llegaron a hacerlo, y también hay antiguos clientes.

Lo que no se ha filtrado, según la empresa: contraseñas y códigos PIN de operaciones. Tampoco ha detectado operaciones fraudulentas ni accesos a la base de datos principal. La Agencia de Servicios Financieros (FSA) le exigió un informe formal el 19 de noviembre y el caso está también en manos de la Comisión de Protección de Información Personal.

## Qué significa

Este caso es un manual de lo que no hay que hacer con un entorno de pruebas. Los equipos de desarrollo suelen tratarlos como zonas de segunda: menos vigilancia, accesos más relajados, integraciones de proveedores a medio configurar. Mientras contengan datos inventados, el riesgo es asumible. En cuanto alguien copia la base de datos real "para probar con algo realista", el entorno de pruebas se convierte en la puerta trasera de la producción. Japón llevaba semanas avisando: la Comisión de Protección de Información Personal recordó en octubre que no se deben usar datos personales reales como datos de prueba.

Para los lectores en España el aviso es doble. A las empresas, que revisen dónde viven sus copias de datos y si sus entornos de preproducción están expuestos a internet; la inyección SQL sigue entre los fallos más explotados décadas después. A los particulares, que un broker o un banco con autenticación robusta puede perder igualmente tus datos personales, y que esos datos (nombre, ingresos aproximados, saldo, correo) son oro para estafas de inversión muy personalizadas. Japón sufrió en 2025 una oleada de robos en cuentas de bolsa online, y Corea vive estas semanas casos parecidos, como el [hackeo a NH Investment y Hanwha Life](/hackeo-nh-investment-hanwha-life-corea/).

## Cómo protegerte si tienes cuenta en un broker afectado

- **Activa la passkey o una llave FIDO2** si tu broker lo permite. Rakuten Securities la hará obligatoria; más del 90 % de sus usuarios diarios ya la usan.
- **Desconfía de correos, SMS y llamadas** que mencionen tu saldo o tus inversiones. Rakuten recuerda que sus correos legítimos no llevan enlaces y que nunca pide datos de acceso por teléfono. Repasa [cómo detectar el phishing](/como-detectar-phishing/).
- **Bloquea retiradas y operaciones** si no estás invirtiendo activamente; muchos brokers permiten limitar los cambios de cuenta bancaria de destino.
- **Revisa tu cuenta de acceso**: cambia la contraseña si la reutilizas en otros servicios y sigue nuestra guía para [proteger tus cuentas con contraseñas y 2FA](/proteger-cuentas-contrasenas-2fa/).

## Fuentes

- [Impress Watch: Rakuten Securities estudia compensar; el uso de datos reales en pruebas incumplía sus normas (en japonés)](https://www.watch.impress.co.jp/docs/news/2162134.html)
- [Impress Watch: acceso no autorizado a Rakuten Securities, hasta 11,25 millones de cuentas (en japonés)](https://www.watch.impress.co.jp/docs/news/2157207.html)
- [SBBIT: análisis del caso Rakuten Securities (en japonés)](https://www.sbbit.jp/article/fj/188746)
- [TechnoEdge: la filtración salió de un entorno de pruebas (en japonés)](https://www.techno-edge.net/article/2026/11/19/5772.html)
- [The Japan Times: Rakuten Securities eyes compensation for data breach victims](https://www.japantimes.co.jp/news/2026/12/05/japan/crime-legal/rakuten-securities-compensation-data-breach/)
- [Beinsure: Rakuten Securities data breach may expose 11.25 mn customer accounts](https://beinsure.com/news/rakuten-securities-data-breach-may-expose-11-25-mn-customer-accounts/)
