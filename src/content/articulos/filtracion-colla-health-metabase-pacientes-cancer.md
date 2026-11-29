---
title: "Filtración en Colla Health: 366.438 pacientes de cáncer expuestos vía Metabase"
description: "La filtración de Colla Health, que atiende a pacientes de cáncer en EE. UU., afecta a 366.438 personas por el zero-day de Metabase. Qué datos se han expuesto y qué hacer."
date: 2026-11-29T02:57:00+01:00
category: noticias
tags: [Colla Health, Metabase, filtración, sanidad, inyección SQL, Estados Unidos]
author: Redacción
photo: "File:Chemotherapy bottles NCI.jpg"
imageAlt: "Bolsas de quimioterapia en un hospital, en relación con la filtración de Colla Health que afecta a pacientes de cáncer"
---

La filtración de Colla Health, una empresa estadounidense que presta apoyo psicológico y emocional a pacientes en tratamiento contra el cáncer, afecta a 366.438 personas según la notificación presentada ante el Departamento de Justicia de Oregón. El origen está en Metabase, una herramienta de análisis de datos de terceros que la empresa usaba y que este verano sufrió un fallo zero-day explotado de forma masiva. Las cartas a los afectados empezaron a llegar a mediados de noviembre y este fin de semana el caso ha salido a la luz en medios locales de Nuevo México, donde pacientes del New Mexico Cancer Center han recibido el aviso.

## Qué ha pasado en Colla Health

Colla Health, con sede en Texas, trabaja con centros oncológicos de varios estados para ofrecer atención psiquiátrica y de salud mental a sus pacientes. Según su notificación, el 18 de agosto de 2026 detectó que un tercero no autorizado había accedido a Metabase, la aplicación con la que analizaba datos. La ficha presentada en Oregón sitúa el acceso entre el 9 y el 18 de agosto.

La revisión de los datos afectados la terminó un proveedor externo el 19 de octubre, y la identificación de las direcciones de los pacientes, con ayuda de los centros asociados, se completó el 6 de noviembre. El aviso público está fechado el 16 de noviembre. Además de Nuevo México, hay pacientes afectados en California, Ohio, Indiana, Illinois y Georgia, entre otros estados, según el Albuquerque Journal. El New Mexico Cancer Center ha aclarado que sus propios sistemas no se vieron comprometidos.

## El fallo de Metabase detrás de la filtración

Metabase es una plataforma de código abierto muy usada para crear paneles e informes a partir de bases de datos. El 6 de agosto la compañía publicó un aviso de seguridad con la máxima gravedad (CVSS 10) sobre una vulnerabilidad de inyección SQL, registrada después como CVE-2026-72898, que permitía a un atacante sin credenciales hacerse con el control de la aplicación y de las credenciales de las bases de datos conectadas. Afectaba a las ramas 58 a 63 y ya se estaba explotando antes de que hubiera parche.

Si no tienes claro cómo funciona este tipo de ataque, lo explicamos en [qué es la inyección SQL](/que-es-inyeccion-sql/). La consecuencia práctica es que quien controla Metabase puede consultar todo lo que la herramienta ve, y en una empresa sanitaria eso suele incluir datos clínicos.

Colla Health no es el único caso. En los últimos meses han reconocido robos de datos ligados a Metabase empresas como Framework, Anaconda o n8n, y en el sector sanitario Dorsata, Blueberry Pediatrics y varias clínicas de salud mental. Un análisis de Dataminr de agosto contó unas 4.300 instalaciones propias potencialmente vulnerables, la mayoría sin parchear. Un grupo que usa la marca ShinyHunters ha reivindicado ataques a Metabase, aunque esa atribución no está confirmada.

## ¿Qué datos se han expuesto?

Según la carta enviada a los pacientes, pueden estar afectados el nombre completo, la dirección, la fecha de nacimiento, el nombre del profesional sanitario, información médica y datos del seguro de salud, con variaciones según cada persona. La notificación indica que no se vieron afectados los números de la Seguridad Social, el carné de conducir ni datos financieros, aunque algún despacho de abogados que investiga el caso incluye el número de la Seguridad Social en su lista, así que conviene leer la carta personal con atención.

Colla ofrece 12 meses de vigilancia de crédito con Equifax y asistencia contra fraudes a través de HaystackID.

## Qué hacer si estás afectado

- Activa la vigilancia de crédito ofrecida dentro del plazo de 90 días que indica la carta.
- Revisa los extractos de tu seguro médico: un uso indebido de datos sanitarios suele aparecer como servicios que no has recibido.
- Desconfía de llamadas o correos que mencionen tu tratamiento o tu centro médico para pedirte datos o pagos. Los datos clínicos dan mucha credibilidad a las estafas; repasa [cómo detectar el phishing](/como-detectar-phishing/).
- Si alguien te llama haciéndose pasar por tu clínica, cuelga y llama tú al número oficial, la misma técnica que se usó en la [filtración de Boston Scientific](/filtracion-boston-scientific-vishing/).

Para las empresas que usan Metabase en sus propios servidores, la recomendación sigue siendo la misma que en agosto: actualizar a la última versión corregida de su rama, revisar los registros desde principios de agosto y cambiar las credenciales de las bases de datos conectadas, porque un parche no anula un acceso que ya se produjo.

## Fuentes

- [Albuquerque Journal: Data breach may have exposed New Mexico Cancer Center patients' medical information](https://www.abqjournal.com/business/data-breach-may-have-exposed-new-mexico-cancer-center-patients-medical-information/3170429)
- [Open Class Actions: Colla Health data breach](https://openclassactions.com/news/data-breaches/colla-health-data-breach.php)
- [ClassAction.org: Colla Health data breach](https://www.classaction.org/data-breach-lawsuits/colla-health-november-2026)
- [Dataminr: CVE-2026-72898 exposes thousands of self-hosted Metabase instances](https://www.dataminr.com/resources/intel-brief/cve-2026-72898-exposes-thousands-of-self-hosted-instances/)
- [Security Affairs: Metabase zero-day exploited in the wild](https://securityaffairs.com/196874/hacking/metabase-zero-day-exploited-in-the-wild-exposing-admin-access-and-sensitive-data.html)
