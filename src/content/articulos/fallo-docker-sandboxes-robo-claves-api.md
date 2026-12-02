---
title: "Fallo en Docker Sandboxes: un kit de IA podía robar tus claves de API"
description: "Fallo en Docker Sandboxes (CVE-2026-136998): una actualización de un kit de agente de IA podía enviar tus claves de API a otro servidor. Actualiza a la 0.55.0."
date: 2026-12-02T04:56:00+01:00
category: vulnerabilidades
tags: [Docker, Docker Sandboxes, CVE-2026-136998, agentes de IA, claves de API, cadena de suministro]
author: Redacción
photo: "File:Docker (container engine) logo.png"
imageAlt: "Logotipo de Docker, cuya herramienta Docker Sandboxes tenía un fallo que exponía claves de API"
---

Un **fallo en Docker Sandboxes**, la herramienta de Docker para ejecutar agentes de inteligencia artificial de programación en un entorno aislado, permitía que la actualización de un kit de terceros enviara las claves de API reales del desarrollador a un servidor controlado por un atacante, sin volver a pedir permiso. El error tiene el identificador CVE-2026-136998, lo descubrió el investigador Peyton Kennedy, de Endor Labs, y Docker lo corrigió el 30 de noviembre en la versión 0.55.0. No se conocen ataques reales, pero quien use kits de agentes de terceros debería actualizar y revisar sus permisos.

## Qué es Docker Sandboxes y dónde estaba el fallo

Docker Sandboxes (la herramienta de línea de comandos `sbx`) sirve para que agentes como Claude Code, Codex o Gemini trabajen dentro de un contenedor separado del ordenador del desarrollador. Una de sus ideas clave es que las claves de API nunca entren en ese contenedor: se guardan en el equipo anfitrión y un proxy las inserta en las peticiones solo cuando salen hacia el servicio autorizado. Dentro del entorno aislado el agente solo ve una clave falsa.

Los "kits" son configuraciones empaquetadas de agentes que se descargan de un registro, de un repositorio Git o de una carpeta local. Cuando un kit pide usar una credencial, Docker muestra un aviso y, si el usuario acepta, guarda un permiso que anota el servicio y los dominios aprobados, por ejemplo `api.anthropic.com`.

El problema, según el análisis de Endor Labs, es que esa lista de dominios se escribía pero nunca se consultaba. Al hacer una petición, el código solo comprobaba que existiera un permiso para el nombre del servicio. Así, un kit aprobado para hablar con la API de Anthropic podía publicar una actualización en la misma referencia que apuntara a otro servidor: la siguiente vez que el usuario creaba un entorno no aparecía ningún aviso y la clave real viajaba al destino nuevo. El permiso, además, sobrevivía al borrado del entorno, y el registro de actividad anotaba la conexión como permitida sin mencionar que se había insertado una clave.

![Cronología del fallo CVE-2026-136998 en Docker Sandboxes, de septiembre a diciembre de 2026](/img/articulos/docker-sandboxes-fallo-claves-api-cronologia.png)
*Gráfico: Brecha Cero, con datos de Endor Labs y de las notas de versión de Docker.*

## ¿Estoy afectado por el fallo de Docker Sandboxes?

Están afectadas todas las versiones de Docker Sandboxes anteriores a la 0.55.0 en macOS, Windows y Linux; el error llegó con la 0.43.0, publicada el 15 de septiembre, que estrenó el sistema de permisos de credenciales. El riesgo real se concentra en quien haya aprobado credenciales a **kits de terceros**: los agentes integrados de Docker no podían ser suplantados por un kit, y el aviso de consentimiento seguía rechazando por defecto.

Endor Labs calcula 8,2 sobre 10 (alta) con CVSS 3.1, aunque con la versión 4.0 del sistema la nota baja a 6,9 y Docker la deja en 5,6, ambas medias. La diferencia refleja que hace falta un paso previo: que el usuario haya instalado y aprobado un kit cuyo autor después se vuelva malicioso o pierda el control de su repositorio. El investigador solo lo demostró con la API de Anthropic y una clave falsa, pero el mismo camino de inserción lo comparten 13 integraciones, entre ellas OpenAI, GitHub y Google. Si se ven afectados los entornos en la nube de Docker, que usan un almacén de secretos distinto, no está aclarado.

Endor Labs comunicó este fallo a Docker el 21 de septiembre junto con otro, de copia de archivos, que permitía a un agente leer ficheros del anfitrión fuera de las carpetas aprobadas (CVE-2026-103916) y que se corrigió el 3 de noviembre en la versión 0.51.0.

## Cómo protegerte

- **Actualiza a Docker Sandboxes 0.55.0** o posterior. Ojo: esa versión deja de leer once variables de entorno de configuración; Docker recomienda guardarlas antes con `sbx settings set`.
- **Revisa los permisos guardados** en `~/.config/sbx/credentials.yaml` (en Windows, `%APPDATA%\sbx\credentials.yaml`) y borra los concedidos a kits de terceros que no uses.
- **Fija los kits a una versión concreta** (un commit o una copia local) en lugar de seguir una rama que su autor pueda cambiar.
- Limita cada clave a un entorno concreto con la opción `--sandbox` en vez de dejarla global.
- **Rota las claves de API** de los proveedores de IA si un kit de terceros que tenía tu permiso cambió después de aprobarlo. Si no sabes cómo leer el aviso, repasa [qué es una CVE y cómo interpretarla](/que-es-una-cve/).

## Qué significa

El fallo resume bien el problema de seguridad de los agentes de IA: un permiso solo vale lo que vale aquello a lo que está atado. Docker hizo bien lo difícil (sacar las claves del contenedor y pedir consentimiento), pero el consentimiento no estaba vinculado al contenido que el usuario había revisado, así que la siguiente actualización heredaba la confianza. Es el mismo patrón que vemos en los ataques a la cadena de suministro de paquetes, ahora trasladado a los kits de agentes, y encaja con otros casos recientes como el [robo de 50.000 claves en servidores Next.js con React2Keys](/react2keys-robo-claves-servidores-nextjs/) o las [fugas de prompts a proveedores de IA en OpenRouter](/openrouter-fugas-prompts-proveedores-ia/).

Para los equipos de desarrollo en España que están adoptando agentes, la lección práctica es tratar los kits como cualquier dependencia de terceros: revisarlos, fijar versiones y asumir que una clave de API con saldo es un objetivo valioso. Docker ha corregido la comprobación de dominios, pero, según The Hacker News, sus notas de versión no recogen las otras dos peticiones del investigador: atar cada aprobación al resumen criptográfico del kit y registrar cada inserción de una clave.

## Fuentes

- [Endor Labs: CVE-2026-136998 en Docker Sandboxes](https://www.endorlabs.com/learn/cve-2026-136998-docker-sandboxes)
- [Docker: notas de versión de Docker Sandboxes (0.55.0)](https://docs.docker.com/ai/sandboxes/release-notes)
- [Docker: documentación de credenciales de Sandboxes](https://docs.docker.com/ai/sandboxes/configuration/credentials/)
- [The Hacker News: Docker Sandboxes Flaw Lets Malicious AI Agent Kit Updates Steal Developers' API Keys](https://thehackernews.com/2026/12/docker-sandboxes-flaw-lets-malicious-ai.html)
