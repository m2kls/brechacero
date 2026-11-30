---
title: "React2Keys: roban 50.000 claves de servidores Next.js sin parchear"
description: "La campaña React2Keys usó el fallo React2Shell para robar 50.000 claves de nube, IA y bases de datos a 400 organizaciones. Cómo saber si te afecta."
date: 2026-11-30T16:56:00+01:00
category: vulnerabilidades
tags: [React2Keys, React2Shell, Next.js, CVE-2025-55182, CloudSEK, robo de credenciales, IA]
author: Redacción
photo: "File:Rear of rack at NERSC data center - closeup.jpg"
imageAlt: "Cableado en la parte trasera de un rack de servidores, como los servidores Next.js atacados en la campaña React2Keys"
---

La empresa de inteligencia de amenazas **CloudSEK** ha destapado **React2Keys**, una campaña automatizada que entre el 9 y el 19 de noviembre robó **más de 50.000 credenciales** de unos 19.000 servidores con aplicaciones **Next.js** sin parchear, vinculados a al menos 400 organizaciones. La puerta de entrada fue **React2Shell (CVE-2025-55182)**, un fallo de ejecución remota de código en React Server Components que se conoce desde diciembre de 2025 y que, casi un año después, sigue abierto en miles de webs. El botín incluye claves de nube, de servicios de inteligencia artificial, de bases de datos y de pasarelas de pago. El informe se publicó el lunes 30 de noviembre.

## Qué es React2Keys y cómo funcionaba

Según CloudSEK, que recuperó un registro de exfiltración de 1,9 millones de líneas y un kit con más de 900.000 archivos, el atacante tenía montada una cadena casi industrial. Vigilaba cada tres minutos los registros públicos de Certificate Transparency, donde aparecen los certificados TLS de los dominios nuevos, y filtraba los que parecían usar Next.js: solo un 3 % pasaba la criba. Contra esos servidores lanzaba el fallo React2Shell, que permite ejecutar código en el proceso de Node.js con una sola petición y sin autenticarse.

Una vez dentro, la herramienta no cifraba nada ni pedía rescate: se dedicaba a leer variables de entorno y ficheros de secretos (`.env`, credenciales de nube, claves SSH, tokens de Kubernetes) y, desde ahí, saltaba a las cuentas de AWS, Azure y Google Cloud, a bases de datos PostgreSQL, Redis y MongoDB y a repositorios de código. En algunos casos dejaba además una clave SSH propia en el servidor para conservar el acceso.

## Qué se llevaron: nube, IA y pagos

El reparto que publica CloudSEK da una idea del alcance: unas 20.600 claves de aplicación, 9.500 credenciales de autenticación, 7.700 de bases de datos, 7.700 de nube, casi 3.000 de servicios de IA y unas 2.000 de pago, además de claves de API de exchanges de criptomonedas. Brasil (22,9 %) e India (18,4 %) concentran la mayor parte de las víctimas, seguidas de Alemania, Rusia y Francia.

Lo llamativo es el uso de la IA. Las claves robadas de proveedores como Anthropic, OpenAI o Google Gemini se comprobaban automáticamente para ver si funcionaban, y CloudSEK detectó que el atacante usaba **tokens de Claude Code robados** para lanzar sus propias peticiones a modelos de IA, de forma que la factura la pagaban las víctimas. También usaba credenciales de nube robadas para alquilar más capacidad de escaneo. No se ha atribuido la campaña a ningún grupo conocido.

## ¿Estoy afectado por React2Keys?

Si administras una aplicación **Next.js con React Server Components** expuesta a internet y no la has actualizado desde finales de 2025, debes asumir que puede estar comprometida. El fallo afecta a las versiones 19.0.0 a 19.2.0 de los paquetes de React Server Components y a las versiones de Next.js que los incluyen. CloudSEK ha publicado una herramienta en línea para comprobar si un dominio aparece entre los afectados.

Para el usuario de a pie no hay nada que hacer directamente, pero sí puede notar las consecuencias si una web o app que usa se ve afectada por el robo de sus claves de bases de datos o de pago.

## Cómo protegerse si usas Next.js

La advertencia principal de los investigadores es que **parchear no basta**: las claves robadas y las puertas traseras SSH siguen funcionando después de actualizar. Las recomendaciones son:

- **Actualizar** React Server Components a 19.0.1, 19.1.2, 19.2.1 o posterior y Next.js a una versión corregida para CVE-2025-55182.
- **Rotar todos los secretos** del servidor expuesto: claves de nube, de IA, de bases de datos, de pago, de mensajería y del gestor de secretos. Cualquier clave que estuviera en el entorno debe considerarse robada.
- **Revisar los ficheros `authorized_keys`**, las tareas cron y los inicios de sesión SSH en busca de accesos que no reconozcas.
- **Auditar los registros de la nube** (por ejemplo, CloudTrail en AWS) buscando usuarios IAM nuevos, máquinas inesperadas o gastos anómalos en servicios de IA.
- Guardar los secretos en un gestor dedicado y no en archivos `.env` dentro del servidor web.

No es la primera vez que vemos cómo los bots cazan claves expuestas a toda velocidad: hace unos días contamos que las [claves de AWS filtradas en Docker Hub se roban en 8 segundos](/claves-aws-docker-hub-robadas-segundos/), y el [hackeo a easyDNS](/hackeo-easydns-claves-aws-datos-clientes/) también acabó con claves de AWS en manos ajenas. Si quieres entender cómo se numeran y priorizan estos fallos, repasa [qué es una CVE](/que-es-una-cve/).

## Fuentes

- [BleepingComputer: AI-powered React2Keys campaign steals secrets from 400 organizations](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/)
- [BreachNews: AI-Powered React2Keys Campaign Steals 50,000 Secrets from Unpatched Next.js Servers](https://breachnews.com/cyber-attacks/react2keys-react2shell-ai-credential-theft-campaign/)
- [AI Matter: React2Keys campaign stole 50,000 credentials at 400 organizations](https://aimatter.in/2026/11/30/react2keys-campaign-stole-50-000-credentials-at-400-organizations/)
- [NVD: CVE-2025-55182](https://nvd.nist.gov/vuln/detail/CVE-2025-55182)
