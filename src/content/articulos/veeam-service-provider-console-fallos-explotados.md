---
title: "Fallos de Veeam explotados: la consola para MSP, en el punto de mira"
description: "Los fallos CVE-2026-58072 y CVE-2026-58073 de Veeam Service Provider Console ya se explotan. Afectan a proveedores que gestionan copias ajenas: actualiza a 9.3."
date: 2026-12-05T04:57:00+01:00
category: vulnerabilidades
tags: [Veeam, Veeam Service Provider Console, CVE-2026-58072, CVE-2026-58073, copias de seguridad, MSP, ransomware]
author: Redacción
photo: "File:Veeam logo.png"
imageAlt: "Logotipo de Veeam, cuya consola Service Provider Console tiene dos fallos críticos explotados"
---

Dos **fallos críticos de Veeam** que la empresa corrigió en agosto se están aprovechando ahora en ataques reales. Se trata de **CVE-2026-58073** (CVSS 9,5) y **CVE-2026-58072** (CVSS 9,0), ambos en **Veeam Service Provider Console (VSPC)**, la consola que usan los proveedores de servicios gestionados (MSP) para administrar desde un solo sitio las copias de seguridad de muchos clientes. El Centro Canadiense de Ciberseguridad actualizó el 2 de diciembre su alerta AV26-777 para avisar de que "están siendo explotados", y BleepingComputer lo difundió el 4 de diciembre. Quien siga en la versión 9.2.1.33875 o anterior debe actualizar ya a la **9.3.0.35057**.

## Qué permiten los fallos de Veeam Service Provider Console

Según el boletín KB4893 de Veeam, publicado el 4 de agosto, la actualización 9.3 cerró cuatro vulnerabilidades. Las dos que ahora se explotan son las más graves y llegaron a la empresa a través de su programa de recompensas en HackerOne:

- **CVE-2026-58073 (9,5)**: un atacante sin credenciales puede **hacerse pasar por un agente gestionado** y obtener las credenciales de ese agente. Es decir, la pieza que conecta la consola con los equipos de cada cliente.
- **CVE-2026-58072 (9,0)**: con un usuario de pocos privilegios, el atacante puede **escribir archivos arbitrarios en el servidor de gestión**, lo que abre la puerta a ejecutar código en él.

El mismo boletín corrige otros dos fallos de gravedad alta (CVE-2026-58067, que permite tumbar el servicio agotando la memoria, y CVE-2026-58071, un acceso breve a la API como administrador del portal), que por ahora no constan como explotados.

![Tabla con los cuatro fallos de Veeam Service Provider Console, su puntuación y la versión corregida](/img/articulos/veeam-service-provider-console-explotado-cves.png)
*Gráfico: Brecha Cero, con datos de Veeam (KB4893) y del Centro Canadiense de Ciberseguridad.*

Ni Veeam ni el organismo canadiense han detallado quién está detrás de los ataques, cuántas consolas se han visto comprometidas ni qué se ha hecho después de entrar. La alerta canadiense habla de "información de fuentes abiertas", y el boletín de Veeam todavía no marca los fallos como explotados. Lo que sí advertía la empresa en agosto es que los atacantes suelen estudiar los parches para reconstruir el fallo, y eso es justo lo que parece haber pasado cuatro meses después.

## ¿A quién afecta?

El producto no lo usa el usuario doméstico ni la mayoría de pymes directamente: lo usan las **empresas de informática que gestionan copias de seguridad de terceros**, desde integradores locales hasta grandes proveedores de nube. Pero ahí está el problema. Si un atacante controla la consola de un MSP, potencialmente alcanza la infraestructura de copias de todos sus clientes a la vez. En España, muchas pymes, despachos y ayuntamientos pequeños externalizan las copias de seguridad precisamente en este tipo de proveedores, a menudo sin saber qué programa utilizan.

Están afectadas las versiones **9.2.1.33875 y anteriores de la rama 9**. La alerta canadiense menciona también Veeam ONE 13.1.0.7034 y anteriores dentro del mismo aviso de agosto.

## Qué hacer

- **Actualiza Veeam Service Provider Console a 9.3.0.35057** o posterior. Es la única solución completa.
- **Revisa el servidor de la consola** en busca de archivos nuevos o modificados desde agosto, cuentas de agente que no reconozcas y conexiones extrañas. Si la consola estuvo expuesta a internet sin parchear, trátala como posiblemente comprometida.
- **Cambia las credenciales** de los agentes gestionados y de las cuentas de servicio conectadas a la consola.
- **No expongas la consola a internet** si no es imprescindible; limítala por VPN o por lista de direcciones.
- **Comprueba que tienes copias inmutables o desconectadas** (fuera de línea) que no dependan de la misma consola.
- Si eres cliente de un MSP, **pregúntale** si usa Veeam Service Provider Console y si ya ha actualizado. Es una pregunta legítima y rápida.

## Nuestra lectura

Es el segundo **software de copias de seguridad atacado** que contamos esta semana en Brecha Cero, tras el [fallo explotado del plugin Acronis Backup para cPanel](/fallo-acronis-backup-cpanel-explotado/). No es casualidad: los grupos de ransomware saben que, si borran o cifran las copias, la víctima pierde la opción de recuperarse sin pagar. Veeam es un objetivo especialmente apetecible por su cuota de mercado, y sus fallos llevan años apareciendo en campañas de extorsión.

El dato que más preocupa es el calendario. El parche existe desde el 4 de agosto y los ataques se confirman en diciembre: cuatro meses en los que muchos proveedores no han actualizado la herramienta que protege los datos de sus clientes. Para una pyme española la lección es incómoda pero útil: externalizar las copias no traslada el riesgo, solo lo cambia de sitio. Conviene exigir al proveedor plazos de parcheo por contrato y conservar al menos una copia propia fuera de su alcance. Si quieres entender cómo se leen estas puntuaciones, lo explicamos en [qué es una CVE y cómo se mide su gravedad](/que-es-una-cve/), y en el caso de [TeamCity](/fallo-critico-teamcity-cve-2026-136858/) ya vimos cómo un fallo en una herramienta central de gestión multiplica el daño.

## Fuentes

- [Centro Canadiense de Ciberseguridad: Veeam security advisory (AV26-777), actualización del 2 de diciembre](https://www.cyber.gc.ca/en/alerts-advisories/veeam-security-advisory-av26-777)
- [Veeam: KB4893, vulnerabilidades resueltas en Veeam Service Provider Console 9.3](https://www.veeam.com/kb4893)
- [BleepingComputer: Hackers now exploiting critical Veeam flaws patched in August](https://www.bleepingcomputer.com/news/security/hackers-now-exploiting-critical-veeam-flaws-patched-in-august/)
- [Atlabyte: Canadian Centre for Cyber Security reports attacks via two critical Veeam vulnerabilities](https://atlabyte.com/en/news/canadian-centre-for-cyber-security-reports-attacks-via-two-critical-veeam-vulnerabilities)
