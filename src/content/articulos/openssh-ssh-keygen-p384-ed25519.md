---
title: "OpenSSH deja Ed25519: ssh-keygen creará claves P-384 por defecto"
description: "OpenSSH cambia la clave por defecto de ssh-keygen de Ed25519 a ECDSA P-384 tras el aviso poscuántico de la NSA. Qué cambia y qué hacer con tus claves SSH."
date: 2026-12-07T06:54:00+01:00
category: linux
tags: [OpenSSH, ssh-keygen, Ed25519, ECDSA P-384, criptografía poscuántica, Linux, NSA]
author: Redacción
photo: "File:Ssh-keygen openssh.png"
imageAlt: "Terminal con ssh-keygen de OpenSSH generando un par de claves, cuyo tipo por defecto pasa de Ed25519 a P-384"
---

**OpenSSH ha cambiado el tipo de clave que crea `ssh-keygen` por defecto**: si se ejecuta sin opciones ya no generará una clave **Ed25519**, como venía haciendo, sino una clave **ECDSA sobre la curva NIST P-384**. El cambio entró el 3 de diciembre en la rama de desarrollo del proyecto y el manual de OpenBSD-current, fechado el 5 de diciembre, ya marca "ecdsa" como valor por defecto. Todavía no está en ninguna versión estable, pero llega en plena semana de sacudidas en la criptografía de internet y afectará a cualquiera que cree claves SSH con guiones o tutoriales que no indiquen el tipo.

## Qué cambia en ssh-keygen

`ssh-keygen` es la herramienta con la que administradores, desarrolladores y usuarios de Linux, macOS y Windows crean las claves para entrar en servidores o subir código a GitHub y GitLab sin contraseña. Los cambios, según Cyber Security News y el propio manual de OpenBSD, son estos:

- Sin la opción `-t`, se crea una clave **ECDSA P-384** en lugar de Ed25519.
- El tamaño por defecto de las claves ECDSA sube de 256 a **384 bits**.
- **Ed25519 sigue soportado**: las claves que ya existen no se modifican ni dejan de funcionar, y `ssh-keygen -t ed25519` sigue creándolas.
- En la misma rama, OpenSSH ha puesto primero en su lista de preferencias una firma híbrida poscuántica (**ML-DSA-44 combinada con Ed25519**) y ha añadido soporte inicial, desactivado por defecto, para **ML-DSA-87 combinada con P-384**.

![Tabla con lo que cambia en ssh-keygen de OpenSSH: tipo de clave por defecto, tamaño ECDSA y firmas poscuánticas](/img/articulos/openssh-ssh-keygen-p384-cambios.png)
*Gráfico: Brecha Cero, con datos de OpenSSH (manual de OpenBSD-current y commits de openssh-portable) y Cyber Security News.*

## ¿Por qué OpenSSH abandona Ed25519 por defecto?

El proyecto no ha publicado una explicación larga, pero el contexto es claro. El 1 y 2 de diciembre la NSA pidió a los operadores de sistemas de seguridad nacional de Estados Unidos [acelerar la migración a criptografía poscuántica](/nsa-criptografia-poscuantica-migracion-urgente/). El criptógrafo Filippo Valsorda señaló que ese aviso deja **EdDSA** (la familia de Ed25519) fuera de los algoritmos aprobados, mientras que P-384 sigue siendo válido bajo las reglas anteriores, CNSA 1.0. En otras palabras: P-384 es la opción clásica que todavía encaja en los requisitos de la NSA mientras llegan las firmas poscuánticas.

Conviene leerlo con cuidado. Cyber Security News insiste en que el cambio **no demuestra que Ed25519 esté roto** ni que P-384 resista a un ordenador cuántico; ninguna de las dos lo hace. La misma semana, Google anunció que Chrome [dejará de confiar en las CA con claves P-256](/chrome-p-256-certificados-desconfianza/) tras el aviso de OpenAI y Anthropic sobre debilidades en criptografía clásica, pero ni OpenSSH ni la NSA han relacionado públicamente su decisión con esos hallazgos.

Tampoco cambia la parte que protege lo que viaja por la conexión: desde OpenSSH 10.0 el **intercambio de claves** ya es híbrido poscuántico por defecto, y la versión 10.1 avisa si se cae a uno que no lo es. Lo que cambia ahora es la clave de **identidad**, la que demuestra quién eres al servidor.

## A quién afecta y qué hacer

Si tienes claves Ed25519 funcionando, **no hace falta rotarlas** por este cambio. Lo que sí conviene revisar:

1. **Fija el tipo de clave en tus scripts.** Automatizaciones de aprovisionamiento, imágenes de servidores o tutoriales internos que ejecutan `ssh-keygen` a secas generarán otro tipo de clave cuando llegue la nueva versión. Indica siempre `-t ed25519` o `-t ecdsa -b 384`, según lo que quieras.
2. **Prueba que los destinos aceptan P-384** antes de desplegar claves nuevas: equipos de red antiguos, servicios de alojamiento o paneles que solo admitan ciertos tipos podrían rechazarlas.
3. **Revisa las políticas de algoritmos** de tus servidores (`PubkeyAcceptedAlgorithms`) si están muy restringidas.
4. **Lee las notas de la próxima versión** de OpenSSH antes de actualizar tus guías. Los cambios de la rama de desarrollo no afectan a lo que ya tienes instalado, y las distribuciones de Linux pueden tardar meses en incorporarlos.
5. **Protege la clave privada** con frase de paso, sea del tipo que sea: es lo que de verdad evita que una clave robada sirva de algo.

## Nuestra lectura

Ed25519 llevaba una década como recomendación casi universal para claves SSH: rápida, corta y sin las dudas que siempre rodearon a las curvas del NIST. Que OpenSSH, un proyecto famoso por su prudencia, vuelva a una curva NIST como valor por defecto dice mucho del peso que han ganado los requisitos de la NSA en la transición poscuántica, y también de que la industria está prefiriendo moverse antes que esperar a saber exactamente qué han encontrado los laboratorios de IA. P-384 es aquí un paso intermedio, no el destino: el destino son las firmas híbridas con ML-DSA que OpenSSH ya está preparando.

Para la mayoría de lectores en España el efecto inmediato es pequeño, pero es un buen momento para hacer inventario: cuántas claves SSH tienes, dónde están autorizadas y cuáles ya nadie usa. Si estás empezando con Linux, nuestros [20 comandos de Linux para empezar](/20-comandos-linux-para-empezar/) y la guía para montar un [laboratorio de hacking en casa](/laboratorio-hacking-en-casa/) son buenos sitios para practicar con claves sin riesgo.

## Fuentes

- [OpenBSD: manual de ssh-keygen (OpenBSD-current, 5 de diciembre de 2026)](https://man.openbsd.org/ssh-keygen)
- [OpenSSH portable en GitHub: commit de soporte ML-DSA-87 / ECDSA P-384](https://github.com/openssh/openssh-portable/commit/3818a3ea07024ef000380d4f5cf6b560aa396430)
- [Cyber Security News: OpenSSH Dropped Ed25519 as Default Key and Upgrades to ECDSA P-384 Curve](https://cybersecuritynews.com/openssh-ecdsa-p-384-default-key)
- [OpenSSH: notas de las versiones](https://www.openssh.com/releasenotes.html)
