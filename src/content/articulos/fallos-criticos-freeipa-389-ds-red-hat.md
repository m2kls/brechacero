---
title: "Fallos críticos en FreeIPA y 389 Directory Server: Red Hat publica 18 CVE"
description: "Red Hat avisa de dos fallos críticos (9,8) en FreeIPA y 389 Directory Server que permiten entrar como administrador. Quién está afectado y cómo mitigarlos."
date: 2026-12-01T10:56:00+01:00
category: vulnerabilidades
tags: [FreeIPA, 389 Directory Server, Red Hat, CVE-2026-108122, CVE-2026-115422, Linux, Kerberos]
author: Redacción
photo: "File:Red Hat headquarters at Raleigh, North Carolina, US -- 9 November 2013.jpg"
imageAlt: "Sede de Red Hat en Raleigh, la empresa que ha publicado fallos críticos en FreeIPA y 389 Directory Server"
---

Red Hat ha publicado entre el 30 de noviembre y el 1 de diciembre un lote de **18 vulnerabilidades** que afectan a **FreeIPA**, **389 Directory Server** y OpenShift. Cuatro son críticas, y dos de ellas, con la nota máxima práctica de **9,8 sobre 10**, permiten en determinadas configuraciones que un atacante sin contraseña acabe autenticándose como administrador del dominio. FreeIPA (Red Hat Identity Management, o IdM, en su versión comercial) es la herramienta con la que muchas empresas y universidades gestionan los usuarios, contraseñas y permisos de sus servidores Linux, así que un fallo aquí equivale a un fallo en las llaves de toda la red.

## Los dos fallos críticos de FreeIPA y 389 Directory Server

**CVE-2026-108122 (FreeIPA).** Cuando un administrador ha desactivado manualmente la generación de los hashes NT (los que usa Windows para la autenticación NTLM), FreeIPA guarda en su lugar un valor predecible formado solo por ceros. El problema es que Samba lo acepta como válido. Un atacante que conozca un nombre de usuario puede autenticarse por NTLM sin saber su contraseña. El impacto es mayor en servidores con **confianza con Active Directory**, que son justo los que conectan el mundo Linux con el de Windows.

**CVE-2026-115422 (389 Directory Server).** Afecta a la función VLV, que permite paginar listas largas en el directorio LDAP. El servidor calcula los resultados antes de aplicar los controles de acceso, de modo que un cliente puede ir deduciendo el valor de atributos protegidos. En una instalación de IdM esto es especialmente grave: una regla de compatibilidad heredada da acceso VLV a clientes anónimos, y un atacante sin credenciales podría recuperar material de claves Kerberos y hacerse pasar por el administrador del dominio. En un 389 DS independiente, donde VLV exige autenticación, Red Hat rebaja la nota a 6,5. El fallo lo descubrió el investigador Dave Aitel, de OpenAI.

El resto del lote incluye otros dos fallos críticos de 9,1 (CVE-2026-107934 y CVE-2026-90958), cinco altos y nueve medios. Si no tienes claro cómo se leen estas puntuaciones, te lo contamos en [qué es una CVE y cómo interpretar su gravedad](/que-es-una-cve/).

## ¿Estoy afectado?

- **FreeIPA / IdM con confianza AD** y la generación de hash NT desactivada a mano: afectado por CVE-2026-108122. La configuración por defecto y el modo FIPS no lo están.
- **Cualquier servidor IdM o FreeIPA** accesible por LDAP: expuesto a CVE-2026-115422 mientras no se cambie la regla VLV.
- **389 Directory Server independiente**: riesgo medio, solo para usuarios ya autenticados.

Según Red Hat y las bases de datos públicas consultadas por Daily CyberSecurity, **no hay constancia de ataques reales** por ahora. Pero son fallos en el corazón de la autenticación y la experiencia reciente (como el caso de [NFS2ROOT en Linux](/fallo-linux-nfs-nfs2root-cve-2026-99362/)) muestra que el plazo entre aviso y explotación es cada vez más corto.

## Cómo protegerte mientras llegan los parches

Las páginas de Red Hat para estos dos fallos todavía no indican versiones corregidas, así que hay que vigilar las erratas de RHEL, FreeIPA y 389-DS. Mientras tanto, Red Hat propone estas medidas:

1. **Para CVE-2026-108122**: volver a activar la generación de hashes NT en la configuración de IPA (opción `AllowNThash`) y forzar el cambio de contraseña de las cuentas afectadas, para que se genere un hash real. Como alternativa, limitar los puertos SMB 139 y 445 a los equipos que necesiten la confianza con AD.
2. **Para CVE-2026-115422**: restringir quién puede llegar al servicio LDAP y, en FreeIPA, cambiar la regla de acceso VLV para que exija usuarios autenticados en lugar de cualquiera.
3. **Rotar claves si hay dudas**: Red Hat advierte de que cerrar el agujero no anula las claves que un atacante ya haya podido sacar. Si no puedes descartar un ataque, planifica la rotación de claves Kerberos.
4. **Revisar registros** de autenticación NTLM y de consultas LDAP anónimas inusuales.

Para quien gestiona servidores Linux y quiere repasar lo básico de la exposición de servicios, nuestra guía sobre [qué es un puerto en redes](/que-es-un-puerto-redes/) ayuda a entender por qué cerrar el 139, el 445 o el 389 al exterior es una buena práctica general.

## Fuentes

- [Red Hat: CVE-2026-108122](https://access.redhat.com/security/cve/CVE-2026-108122)
- [Red Hat: CVE-2026-115422](https://access.redhat.com/security/cve/CVE-2026-115422)
- [Daily CyberSecurity: Red Hat discloses 19 flaws, including CVSS 9.8 FreeIPA and 389-DS bugs](https://securityonline.info/red-hat-security-vulnerabilities-freeipa-389-ds/)
