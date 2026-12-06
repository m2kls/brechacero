---
title: "Fallos en OpenVPN: la versión 2.7.10 corrige caídas del servidor y una escalada a root"
description: "OpenVPN 2.7.10 corrige tres fallos (CVE-2026-142094, -135412 y -142125): caídas del servidor, CPU al 100 % y escalada de privilegios. Quién debe actualizar y cómo."
date: 2026-12-07T00:55:00+01:00
category: vulnerabilidades
tags: [OpenVPN, VPN, CVE-2026-142094, CVE-2026-142125, Mbed TLS, Linux, parches]
author: Redacción
photo: "File:OpenVPN logo whirl.jpg"
imageAlt: "Logotipo de OpenVPN, el software de VPN que corrige tres fallos de seguridad en la versión 2.7.10"
---

**OpenVPN**, el software de red privada virtual (VPN) de código abierto que usan desde pequeñas empresas hasta routers domésticos y muchos proveedores comerciales, ha publicado la **versión 2.7.10** con arreglos para **tres fallos de seguridad**. El más visible (CVE-2026-142094) permite tumbar el servidor con paquetes UDP malformados; otro (CVE-2026-135412) dispara el consumo de procesador antes de autenticar al cliente, y el tercero (CVE-2026-142125) es una **escalada de privilegios** en la opción `--dns-updown` que puede llegar a root en sistemas que no son Windows. La versión salió el 2 de diciembre y no hay constancia de ataques, pero conviene actualizar ya.

## Qué corrige OpenVPN 2.7.10

Las notas de la versión en GitHub y el análisis de Cyber Security News describen tres problemas independientes, no una cadena de ataque:

- **CVE-2026-142094, caída del servidor.** Un paquete UDP lo bastante malformado hace que el proceso se cierre, lo que corta todos los túneles y deja fuera a los usuarios hasta que el servicio se recupera. No lo puede lanzar cualquiera desde internet: hace falta estar en el mismo segmento de red que el servidor o ser un cliente ya autenticado en modo TAP. Lo descubrió Razvan Cojocaru.
- **CVE-2026-135412, procesador al límite.** Afecta a las compilaciones que usan la biblioteca **Mbed TLS** en lugar de OpenSSL. Un certificado con un número de serie gigantesco mantiene la CPU ocupada durante la negociación TLS, antes de que se compruebe quién es el cliente. La corrección rechaza números de serie de más de 40 bytes; el estándar ya los limita a 20, así que los certificados normales no se ven afectados. Lo reportaron investigadores de ResilientX Security.
- **CVE-2026-142125, escalada de privilegios.** Está en el mecanismo `--dns-updown`, que aplica la configuración DNS al levantar o bajar el túnel en Linux, macOS y BSD. OpenVPN lo clasifica como escalada de privilegios y dice haber "endurecido" ese ayudante contra abusos, sin dar más detalles. No hay pruebas de que un atacante externo sin autenticar pueda conseguir root en un servidor con la configuración por defecto.

![Tabla con los tres fallos que corrige OpenVPN 2.7.10, su impacto y quién puede provocarlos](/img/articulos/fallos-openvpn-2-7-10-tabla.png)
*Gráfico: Brecha Cero, con datos de OpenVPN (notas de la versión 2.7.10) y Cyber Security News.*

La versión trae además correcciones de estabilidad: un fallo que rompía paquetes con compresión, una posible lectura fuera de límites en la comparación de direcciones, un cierre inesperado de la interfaz de gestión durante una reconexión y la recuperación de la opción `--route-method` en el servicio de Windows, que la 2.7.9 había roto.

## ¿Estoy afectado por los fallos de OpenVPN?

Depende de cómo uses OpenVPN:

- **Administras un servidor OpenVPN Community** (en Linux, un NAS, un router con firmware libre como OpenWrt o pfSense): eres el principal interesado. Revisa qué versión ejecutas y si tu compilación usa Mbed TLS (es habitual en routers y equipos embebidos).
- **Usas OpenVPN como cliente** en el ordenador: el fallo de `--dns-updown` es el que más te afecta en Linux y macOS, porque el ayudante de DNS se ejecuta con privilegios. Actualiza el cliente o el paquete de tu distribución.
- **Usas una VPN comercial** con su propia aplicación: muchas llevan OpenVPN dentro. Mantén la app actualizada y consulta si el proveedor ha incorporado la 2.7.10.
- **OpenVPN Access Server** y los paquetes de Debian, Ubuntu, Fedora y otras distribuciones siguen su propio calendario de parches; comprueba el aviso de tu fabricante.

## Cómo protegerte

1. **Actualiza a OpenVPN 2.7.10** o a la versión de tu distribución que incluya estos arreglos. En Linux, el gestor de paquetes (`apt`, `dnf`) suele bastar.
2. **Comprueba la versión que se está ejecutando**, no solo la instalada: reinicia el servicio y mira el registro de arranque.
3. **Conecta un cliente de prueba** y verifica que los nombres DNS internos siguen resolviéndose por el túnel, como recomienda el propio análisis de la versión.
4. **Revisa si tus perfiles usan `--dns-updown`** o scripts propios de DNS. Si no los necesitas, no los actives.
5. **Limita quién llega al puerto UDP** del servidor desde redes internas compartidas, y vigila caídas repetidas del servicio en los registros.

Si tu VPN corre en un router, recuerda que esos equipos son objetivo frecuente: el [hackeo de routers GL.iNet vía GoodCloud](/hackeo-routers-gl-inet-goodcloud/) mostró cómo un fallo en el equipo de red acaba exponiendo las claves de VPN guardadas en él.

## Nuestra lectura

Ninguno de los tres fallos es una puerta abierta desde internet, y eso explica que la noticia haya pasado casi desapercibida. Pero una VPN es justo el servicio que una empresa necesita que funcione cuando hay problemas, y un fallo que la tumba desde la red local o que da root en el portátil de un empleado es exactamente lo que un intruso busca cuando ya ha puesto un pie dentro. Es el mismo patrón que vimos con el [fallo de IPv6 en el cortafuegos de Linux](/fallo-linux-ipv6-cortafuegos-cve-2026-139281/): fallos "medios" que se vuelven graves encadenados con otros.

El caso de Mbed TLS merece atención aparte, porque es la biblioteca típica de routers y equipos embebidos, que se actualizan tarde o nunca. Si tu VPN de empresa vive en un aparato así, pregunta al fabricante cuándo llegará la 2.7.10 y, si no hay fecha, plantéate mover el servidor a una máquina que puedas parchear tú. Y si no tienes claro cómo leer los avisos de seguridad, nuestra guía sobre [qué es una CVE](/que-es-una-cve/) explica cómo interpretarlos.

## Fuentes

- [OpenVPN en GitHub: notas de la versión 2.7.10](https://github.com/OpenVPN/openvpn/releases/tag/v2.7.10)
- [Cyber Security News: Three OpenVPN Flaws Let Attackers Crash VPN Servers and Gain Root Access](https://cybersecuritynews.com/openvpn-server-crash-vulnerability/)
- [OpenVPN Community: avisos de seguridad](https://community.openvpn.net/Security%20Announcements)
