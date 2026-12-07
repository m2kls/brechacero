---
title: "Filtración de LifeStance: escriben a pacientes de salud mental para extorsionar"
description: "El grupo Redwire dice tener 2,1 millones de registros de LifeStance y envía correos a pacientes. Have I Been Pwned cuenta 1,7 millones de emails. Qué hacer."
date: 2026-12-07T08:55:00+01:00
category: noticias
tags: [LifeStance, Redwire, filtración, salud mental, datos sanitarios, extorsión, Estados Unidos]
author: Redacción
photo: "File:Counselling session.jpg"
imageAlt: "Sesión de terapia psicológica, el tipo de servicio que presta LifeStance, afectada por una filtración de datos"
---

**La filtración de LifeStance Health**, uno de los mayores proveedores de salud mental de Estados Unidos, ha tomado un giro especialmente cruel: los delincuentes están **escribiendo directamente a los pacientes** para decirles que sus datos están publicados. El grupo, que se hace llamar **Redwire**, asegura tener unos **2,1 millones de registros** y afirma que la empresa no pagó el rescate que pidió. LifeStance confirmó el acceso el 2 de diciembre y actualizó su aviso el 3; el servicio Have I Been Pwned ya ha cargado **1,7 millones de direcciones de correo** únicas de pacientes y empleados.

## Qué ha pasado en la filtración de LifeStance

Según la empresa, el origen no está en sus propios sistemas sino en un **proveedor externo de captación y relación con pacientes**, una herramienta de marketing que no tiene acceso a la historia clínica electrónica. LifeStance no ha querido identificar a ese proveedor. Redwire, un grupo nuevo, publicó el 1 de diciembre en su web de filtraciones lo que dice ser la base de datos, y a la vez empezó a mandar correos a pacientes, enviados desde cuentas comprometidas, con enlaces para descargar sus propios datos.

TechCrunch pudo ver una copia y comprobó parte de los registros con información pública. Incluyen nombres, correos, teléfonos y la vía por la que llegó cada paciente, y en algunos casos el **nombre del terapeuta**. Redwire añade fechas de citas, aseguradora y cientos de miles de encuestas, reseñas y tickets de soporte, algunos con información personal sensible según Have I Been Pwned.

![Tabla con las cifras de la filtración de LifeStance según Redwire y según la empresa y fuentes independientes](/img/articulos/filtracion-lifestance-pacientes-cifras.png)
*Gráfico: Brecha Cero, con datos de LifeStance, Malwarebytes, HealthcareInfoSecurity (ISMG) y SC Media.*

LifeStance sostiene que no hay indicios de que se hayan visto afectados el **número de la Seguridad Social, las pólizas de seguro, los datos financieros ni la historia clínica** (notas, diagnósticos, tratamientos o medicación). La investigación sigue abierta y la empresa no ha dado una cifra oficial de afectados.

## ¿A quién afecta?

A pacientes de LifeStance, que atiende a más de un millón de personas al año con más de 8.800 profesionales y 575 clínicas en 35 estados, además de servicios en línea. También a parte de su personal y contratistas. Aunque la compañía opera en Estados Unidos, sus pacientes hispanohablantes son numerosos, y el modelo de proveedor de marketing conectado a una clínica es idéntico al que usan centros sanitarios y de psicología en España.

## Qué hacer si recibes uno de estos correos

- **No abras los enlaces ni descargues nada.** Pueden llevar malware o servir para confirmar que tu dirección está activa. LifeStance insiste en lo mismo.
- **No respondas al remitente** ni negocies: nada garantiza que borren los datos.
- **Consulta el aviso oficial** escribiendo tú la dirección de la web de la clínica, nunca desde un enlace recibido.
- **Prepárate para estafas a medida.** Con el nombre de tu terapeuta y la fecha de tu cita, un timador puede hacerse pasar por la consulta para pedir pagos o contraseñas. Te explicamos las señales en [cómo detectar phishing](/como-detectar-phishing/) y por qué la IA los hace más creíbles en [phishing con inteligencia artificial](/phishing-con-ia/).
- Comprueba tu correo en Have I Been Pwned; en nuestra guía para [saber si tus datos han sido filtrados](/saber-si-mi-contrasena-ha-sido-filtrada/) explicamos cómo hacerlo y qué cambiar después.

## Nuestra lectura: la extorsión pasa al paciente

Escribir a las víctimas no es nuevo. Es exactamente lo que hizo el atacante de **Vastaamo**, la red de psicoterapia finlandesa cuyo hackeo de 2020 acabó con decenas de miles de pacientes chantajeados uno a uno. Que se repita ahora con datos de salud mental muestra que los grupos de extorsión han entendido que la vergüenza es una palanca más potente que el cifrado de servidores: no necesitan bloquear nada, solo asustar. Aunque LifeStance diga que no se tocaron diagnósticos, saber que alguien acude a terapia y con quién ya es información muy sensible.

La otra lección es la de siempre con los proveedores. Como pasó con [Proliance Surgeons](/filtracion-proliance-surgeons-pacientes/) esta misma semana, el punto débil no fue el sistema clínico sino una herramienta auxiliar que tenía copia de los datos de contacto. En Europa, los datos de salud son categoría especial en el RGPD: una clínica española que comparta su lista de pacientes con una plataforma de marketing debería poder justificar por qué y con qué garantías. Que los delincuentes se salten a la empresa y vayan a por la persona hace aún más importante enviar solo lo imprescindible.

## Fuentes

- [LifeStance Health: Notice of Third-Party Vendor Data Incident (actualizado el 3 de diciembre de 2026)](https://lifestance.com/patient-update/)
- [TechCrunch: Hacking group claims data breach at therapy platform LifeStance by mass-emailing patients (2 de diciembre de 2026)](https://techcrunch.com/2026/12/02/hacking-group-claims-data-breach-at-therapy-platform-lifestance-by-mass-emailing-patients/)
- [HealthcareInfoSecurity (ISMG): Mental health firm third-party hack affects patients, staff (3 de diciembre de 2026)](https://www.govinfosecurity.com/mental-health-firm-third-party-hack-affects-patients-staff-a-33597)
- [Malwarebytes: Extortion gang emails LifeStance patients a link to leaked data (4 de diciembre de 2026)](https://www.malwarebytes.com/?p=494963)
