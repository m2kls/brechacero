---
title: "Fallos en Copeland XWEB EVO: 14 vulnerabilidades sin parche en el frío de supermercados"
description: "VulnCheck halla 14 fallos en Copeland XWEB EVO, controlador de frío ya sin soporte; hubo escaneos a las dos horas. Quién está expuesto y cómo protegerse."
date: 2026-11-29T16:58:00+01:00
category: vulnerabilidades
tags: [Copeland, XWEB EVO, Dixell, CVE-2026-124010, VulnCheck, sistemas industriales, refrigeración]
author: Redacción
photo: "File:New Aldi Miami FL November 2023 - Freezer Aisle.jpg"
imageAlt: "Pasillo de congeladores de un supermercado, el tipo de instalación que gestionan controladores como Copeland XWEB EVO"
---

Los controladores de refrigeración **Copeland XWEB EVO**, que supervisan cámaras frigoríficas, vitrinas y congeladores en supermercados y plantas de alimentación, acumulan **14 vulnerabilidades** que permiten tomar el control del equipo con privilegios de administrador (root). Las ha publicado la empresa VulnCheck el 12 de noviembre y el problema es doble: el producto **dejó de tener soporte el 16 de marzo de 2026**, así que cinco de los fallos no se van a corregir, y los primeros intentos de explotación llegaron apenas dos horas después de que se hicieran públicos. Es el tercer aviso en pocas semanas sobre controladores de frío, después del de Danfoss y de los sabotajes a supermercados europeos.

## Qué fallos tiene Copeland XWEB EVO

XWEB EVO es un sistema de supervisión de la marca italiana Dixell que hoy se vende bajo el nombre de Copeland. Desde un navegador permite ver temperaturas, programar ciclos de descongelación y cambiar consignas de toda una tienda. El investigador Valentin Lobstein, de VulnCheck, ha demostrado que cada uno de los 14 fallos acaba dando acceso root en sus equipos de prueba.

Los fallos se dividen en dos grupos:

- **Nueve afectan solo al firmware anterior a una reescritura de 2021.** Entre ellos hay ejecución de comandos sin necesidad de iniciar sesión (**CVE-2026-124010**, con una puntuación CVSS de 9,8), una contraseña de administrador fija en el código, una inyección de comandos en la propia página de acceso (CVE-2026-124002) y la posibilidad de escribir sin autenticación en un fichero de configuración del sistema (CVE-2026-124014).
- **Cinco afectan también al firmware más reciente.** Cuatro tienen que ver con credenciales predecibles: las contraseñas diarias de administrador y de root se calculan a partir de la dirección MAC del equipo y la fecha, y esa MAC se puede consultar sin autenticarse. El quinto es una inyección de comandos que requiere haber iniciado sesión.

La versión de firmware 5.8.8 elimina los fallos heredados de inyección de comandos, según Daily Security Review, pero no resuelve el problema de las contraseñas predecibles. Copeland recomienda migrar a su producto sucesor, XWEB Pro, que a su vez recibió en agosto un parche para otras 23 vulnerabilidades halladas por Claroty.

## ¿Se están explotando ya?

Hay intentos, aunque por ahora parecen escaneos oportunistas. El registro de CVE-2026-124014 apareció en la base de datos del NIST a las 20:18 (hora UTC) del 12 de noviembre y a las 22:00 ya llegaban las primeras peticiones desde una dirección de Tokio, que sumó 125 durante la noche. El 13 de noviembre otra dirección, desde Hong Kong, lanzó comprobaciones contra CVE-2026-124010. VulnCheck no vio cargas maliciosas ni una botnet concreta detrás, y ha incluido CVE-2026-124010 en su propio catálogo de fallos explotados. El catálogo KEV de CISA, el de referencia en Estados Unidos, todavía no lo recoge.

La preocupación no es teórica. Los días 11 y 12 de octubre unos atacantes forzaron ciclos de descongelación en unos 700 supermercados franceses, y el CERT-FR señaló entre los equipos implicados a controladores Copeland y Dixell XWEB. Francia atribuyó la campaña a una unidad vinculada a la Guardia Revolucionaria iraní. Lobstein aclara que los escaneos de noviembre no tienen relación demostrada con aquel ataque.

## ¿A quién afecta?

Según los datos del buscador Onyphe que cita VulnCheck, hay alrededor de **2.000 equipos XWEB EVO accesibles directamente desde internet**, frente a poco más de un centenar de XWEB Pro. Los usuarios típicos son cadenas de alimentación, supermercados independientes, almacenes frigoríficos, industria cárnica y láctea, farmacias y hostelería con cámaras grandes. Un atacante con acceso podría desde alterar temperaturas y estropear género hasta usar el equipo como puerta de entrada a la red de la empresa.

Para el consumidor no hay nada que hacer, pero sí para los responsables de mantenimiento y los instaladores de frío, que a menudo dejan el panel web abierto para revisarlo a distancia.

## Cómo protegerse si tienes un Copeland XWEB EVO

Como no habrá parche completo, las medidas pasan por aislar el equipo y planificar su sustitución:

1. **Sacarlo de internet.** El panel web no debe estar publicado. El acceso remoto, solo a través de una VPN con autenticación fuerte.
2. **Segmentar la red.** El controlador de frío debe estar en una red separada de la de caja, oficinas y wifi de clientes, con un cortafuegos que limite quién puede hablar con él.
3. **Actualizar el firmware antiguo a la 5.8.8** mientras se prepara el cambio, para cerrar los fallos más graves sin autenticación.
4. **Revisar registros y SSH.** Comprobar que SSH no está activado sin necesidad y vigilar accesos o cambios de consignas que nadie haya pedido.
5. **Planificar la migración** a un controlador con soporte. Un equipo sin actualizaciones conectado a la red es un riesgo que solo va a crecer.

Si gestionas otros equipos de frío conectados, repasa nuestro artículo sobre el [fallo crítico sin parche en Danfoss AK-SM](/danfoss-ak-sm-fallo-critico-sin-parche/) y el caso de la [planta de salami eslovena cuyo congelador subieron a 100 °C](/hackeo-congelador-planta-salami-eslovenia/). Para entender cómo se cataloga y puntúa cada fallo, consulta [qué es una CVE](/que-es-una-cve/).

## Fuentes

- SecurityWeek: [Hackers Probe Newly Disclosed Flaws in Copeland Refrigeration Controllers](https://www.securityweek.com/hackers-probe-newly-disclosed-flaws-in-copeland-refrigeration-controllers/)
- Daily Security Review: [Copeland XWEB EVO Root Flaw CVE-2026-124010 Exploited, No Patch](https://dailysecurityreview.com/resources/copeland-xweb-evo-root-flaw-cve-2026-124010-exploited-no-patch/)
- Claroty Team82: [Chilling Discoveries: Unpacking Vulnerabilities in Copeland XWEB Pro Controllers](https://claroty.com/team82/research/chilling-discoveries-unpacking-vulnerabilities-in-copeland-xweb-pro-controllers)
