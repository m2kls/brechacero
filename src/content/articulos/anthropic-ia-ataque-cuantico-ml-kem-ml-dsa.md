---
title: "La IA de Anthropic halla un ataque cuántico a ML-KEM y ML-DSA, por ahora teórico"
description: "Modelos de Claude descubren un algoritmo cuántico contra la base de ML-KEM y ML-DSA. 21 criptógrafos lo ven inviable hoy, pero piden diversificar. Qué cambia."
date: 2026-12-01T16:58:00+01:00
category: noticias
tags: [Anthropic, ML-KEM, ML-DSA, criptografía postcuántica, computación cuántica, IA, NIST]
author: Redacción
photo: "File:IBM Q system (Fraunhofer 2).jpg"
imageAlt: "Ordenador cuántico IBM Q, la tecnología que necesitaría el ataque a ML-KEM y ML-DSA"
---

Anthropic ha publicado un resultado que ha agitado al mundo de la criptografía: modelos de **Claude** todavía sin lanzar han encontrado un **algoritmo cuántico** capaz de resolver, en teoría, algunos de los problemas matemáticos en los que se apoyan **ML-KEM y ML-DSA**, los dos estándares de criptografía postcuántica que el NIST aprobó en 2024 y que gobiernos y empresas están empezando a desplegar. El anuncio llegó el 30 de noviembre y la conclusión de los expertos que lo han revisado es tranquilizadora a corto plazo: el ataque es inviable con los parámetros actuales. Pero abre una duda a largo plazo sobre la familia de algoritmos que se ha elegido para sustituir a RSA.

## ¿Qué ha descubierto la IA de Anthropic?

El hallazgo es el más llamativo de cuatro artículos teóricos que Anthropic ha publicado acompañados de **demostraciones verificadas por máquina** (132 enunciados principales comprobados con el asistente de pruebas Lean 4, en un repositorio público). Describe un algoritmo que, en un ordenador cuántico, se ejecuta en tiempo **cuasipolinómico** contra ciertos problemas de **retículos modulares estructurados**, entre ellos algunas variantes de Ring-LWE y Module-LWE. Dicho de forma sencilla: a medida que crecen ciertos tamaños de clave, el ataque escala mejor que cualquier método cuántico conocido hasta ahora.

ML-KEM (FIPS 203) sirve para acordar claves de cifrado y ML-DSA (FIPS 204) para firmar datos. Ambos se basan precisamente en esos retículos estructurados, elegidos porque son rápidos y tienen claves relativamente pequeñas.

Anthropic insiste en que el resultado **no cambia nada para los sistemas que funcionan hoy**. Intentó convertir el método en un ataque práctico contra los esquemas desplegados y no lo logró, y su búsqueda no encontró ninguna mejora en ataques clásicos (sin ordenador cuántico) contra los sistemas de retículos más usados. La compañía sigue considerando ML-KEM y ML-DSA dos de los algoritmos de clave pública más robustos disponibles.

## Qué dicen los criptógrafos: un coste "galáctico"

Antes de publicarlo, Anthropic compartió los resultados el 16 de noviembre con miembros del **Cryptography Incident Review Group (CIRG)**, un grupo de 21 criptógrafos del ámbito académico y de la industria. Su valoración inicial, fechada el 30 de noviembre, califica el coste del ataque contra los parámetros estandarizados de **"galáctico"**: necesita muchísimo más cálculo que los mejores ataques conocidos, que ya están fuera de cualquier alcance práctico, y además un ordenador cuántico a gran escala que no existe.

El matiz importante está en el futuro. Según el CIRG, si estos estándares se reforzaran aumentando el grado de sus componentes estructurados, la seguridad cuántica crecería mucho más despacio de lo que se creía. ML-KEM y ML-DSA no escalan así (suben de nivel aumentando el rango y mantienen fijo el grado en 256), pero el grupo da por hecho que el ataque se mejorará y considera una pregunta clave si esas mejoras acabarán acercándolo a los estándares. Los otros tres artículos de Anthropic, en cambio, refuerzan la confianza en la criptografía basada en retículos **no estructurados**.

No es la primera vez que pasa algo así. En julio, un ataque derivado con un modelo de Claude recuperó una clave de firma de **HAWK-256**, un conjunto de parámetros de desafío de un candidato del NIST, y sus autores retiraron el esquema al día siguiente. Que una IA encuentre debilidades en criptografía ya no es una anécdota, y por eso el CIRG pide a los laboratorios de IA que compartan con la comunidad lo que prueban y qué resiste.

## ¿Debo hacer algo? Qué recomiendan los expertos

Para usuarios y empresas, la recomendación es clara: **no frenar la migración a criptografía postcuántica**. El CIRG advierte de que retrasarla supone depender más tiempo de RSA y curvas elípticas, que un ordenador cuántico podría romper con muchos menos recursos. Sus consejos:

- **Seguir con la transición postcuántica** y elegir el nivel de seguridad más alto que admita cada aplicación (por ejemplo, ML-KEM-1024 en lugar de ML-KEM-512 cuando sea posible).
- Usar **esquemas híbridos** que combinen algoritmos con bases matemáticas distintas, como hacen ya los navegadores al mezclar ML-KEM con X25519.
- Diseñar los sistemas con **agilidad criptográfica**, para poder sustituir un algoritmo rápido si aparece un problema.
- A los organismos de normalización, estandarizar más sistemas de clave pública con diseños diversos, aunque sean algo menos eficientes.

Si quieres entender cómo se gestionan los fallos de seguridad y sus identificadores, repasa [qué es una CVE](/que-es-una-cve/). Y recuerda que hoy el riesgo real para tus cuentas no viene de la computación cuántica, sino de contraseñas débiles y reutilizadas: lo explicamos en [cómo proteger tus cuentas con contraseñas fuertes y 2FA](/proteger-cuentas-contrasenas-2fa/). Sobre otros usos de la IA en ataques, puedes leer también la [alerta de CISA sobre ARTEX y otros marcos ofensivos con IA](/cisa-alerta-marcos-ofensivos-ia-artex/).

## Fuentes

- [Cryptography Incident Review Group: valoración inicial (30 de noviembre de 2026)](https://cirg.org/statements/1/)
- [The Hacker News: Claude AI finds quantum attack on ML-KEM and ML-DSA math](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html)
- [Anthropic: repositorio público con las pruebas en Lean 4](https://github.com/anthropics/formal-math/tree/main/lattices)
- [NIST: FIPS 203 (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final) y [FIPS 204 (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final)
