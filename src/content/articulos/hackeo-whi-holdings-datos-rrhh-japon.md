---
title: "Hackeo a WHI Holdings: roban datos de RR. HH. de 10 empresas japonesas"
description: "WHI Holdings, proveedor japonés de software de RR. HH., confirma el robo de 2.222 archivos de empleados de 10 clientes por una cuenta sin 2FA, a días de salir a bolsa."
date: 2026-12-01T02:57:00+01:00
category: noticias
tags: [WHI Holdings, Japón, filtración de datos, recursos humanos, MFA, INC Ransom]
author: Redacción
photo: "File:Tokyo stock exchange.jpg"
imageAlt: "Bolsa de Tokio, donde WHI Holdings prevé salir a cotizar tras el hackeo con robo de datos de recursos humanos"
---

**WHI Holdings**, la empresa japonesa detrás del software de recursos humanos y nóminas COMPANY, ha confirmado un **hackeo con robo de datos de empleados de 10 empresas clientes**. En su segundo comunicado, publicado el 1 de diciembre, explica que un atacante entró el 15 de noviembre en un servicio de almacenamiento en la nube con la cuenta de un empleado que **no tenía activada la verificación en dos pasos** y se llevó 2.222 archivos. Parte de la información ya se ha publicado en un sitio controlado por el atacante. El caso llega en el peor momento: la compañía, participada por el fondo Bain Capital, tiene previsto empezar a cotizar en el mercado Prime de la Bolsa de Tokio el 15 de diciembre.

## Qué ha pasado en el hackeo a WHI Holdings

Según la propia empresa, el acceso se produjo desde una IP extranjera contra el almacenamiento en la nube que usaba su filial Cydas para los proyectos de implantación de COMPANY Talent Management 2.0, su módulo de gestión del talento. Ese espacio servía para intercambiar con los clientes los datos de plantilla necesarios para poner en marcha el sistema.

WHI ha revisado los registros desde el 1 de agosto y asegura que no hay otros accesos desde esa IP ni otras descargas masivas. También afirma que **el sistema COMPANY en sí no ha sido atacado**, que no hubo cifrado de equipos y que su actividad no se ha detenido. La causa principal, reconoce, fue la falta de autenticación multifactor en esa cuenta; el resto de sistemas del grupo sí la tienen.

## Qué datos se han filtrado

Los archivos contienen información de empleados de los 10 clientes. WHI admite que incluye **datos personales sensibles**, sin detallar cuáles. Según Nikkei, hay salarios, bonificaciones, evaluaciones de desempeño, nombres y fechas de nacimiento. Algunos archivos guardaban además **usuarios y contraseñas** de acceso de los clientes a la plataforma, que ya se han cambiado.

No se han visto afectados, según la empresa, el número de identificación My Number ni datos de tarjetas o cuentas bancarias.

## ¿Cuántas personas están afectadas?

Todavía no hay cifra. Las 10 empresas suman unos **120.000 empleados**, pero WHI insiste en que eso no equivale al número de afectados, que confirmará más adelante. Podría incluir también a antiguos trabajadores.

## Extorsión y salida a bolsa

El grupo de ransomware **INC Ransom** incluyó a WHI en su web de filtraciones el 24 de noviembre, según BreachNews, aunque la empresa no ha nombrado a ningún grupo. Nikkei informa de que el folleto de salida a bolsa modificado, presentado el 30 de noviembre, recoge la amenaza de publicar los datos antes del 29 de diciembre. WHI mantiene sus previsiones para el ejercicio y Bain Capital no cambia sus planes de salida a bolsa.

La empresa ha creado un comité de crisis con expertos externos, ha suspendido todas las cuentas de ese servicio de almacenamiento, ha consultado a la policía y prepara la notificación a la Comisión de Protección de Información Personal de Japón.

## Qué aprender y cómo protegerse

Este caso se suma a una racha de incidentes en Japón con proveedores como origen, como el [hackeo a KARTE que salpicó a 570 empresas](/hackeo-karte-plaid-empresas-japon/). Las lecciones son conocidas:

- **Activa la verificación en dos pasos en todas las cuentas**, también en herramientas "secundarias" como almacenamiento compartido. Basta una cuenta sin ella. Aquí te explicamos [cómo proteger tus cuentas con 2FA](/proteger-cuentas-contrasenas-2fa/).
- **No dejes datos de clientes en espacios de intercambio** más tiempo del necesario y nunca guardes contraseñas en archivos.
- Si eres empleado de una empresa afectada, **desconfía de llamadas o correos** que mencionen a WHI, COMPANY o tu departamento de personal. La propia WHI ha avisado de posibles suplantaciones. Nuestra guía para [detectar phishing](/como-detectar-phishing/) te ayudará.

## Fuentes

- [WHI Holdings: 不正アクセスによる情報漏洩に関するお知らせ（第2報）, 1 de diciembre de 2026](https://www.whi-holdings.co.jp/ja/news/news-20261201.html)
- [BreachNews: WHI Holdings says HR data on 10 client companies leaked as attacker threatens release](https://breachnews.com/breaches/whi-holdings-says-hr-data-on-10-client-companies-leaked-as-attacker-threatens-release/)
- [Nikkei](https://www.nikkei.com/article/DGXZQOUC3080L0Q6A131C2000000/)
