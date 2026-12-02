---
title: "La NSA pide migrar ya a criptografía poscuántica tras los avances de la IA"
description: "La NSA urge a adoptar criptografía poscuántica: inventario, TLS 1.3 y nueva PKI. Llega a 30 días de que CNSA 2.0 sea obligatorio en EE. UU. Qué cambia y qué hacer."
date: 2026-12-03T00:58:00+01:00
category: noticias
tags: [NSA, criptografía poscuántica, PQC, CNSA 2.0, ML-KEM, TLS 1.3, Anthropic]
author: Redacción
photo: "File:National Security Agency, 2013.jpg"
imageAlt: "Sede de la NSA en Fort Meade (Maryland), la agencia que pide migrar ya a criptografía poscuántica"
---

La **NSA** ha pedido a quienes gestionan y fabrican los sistemas de seguridad nacional de Estados Unidos que aceleren el paso a la **criptografía poscuántica** (PQC, por sus siglas en inglés): los algoritmos diseñados para resistir a un futuro ordenador cuántico. El aviso, publicado el miércoles 2 de diciembre, llega a solo 30 días de que la norma **CNSA 2.0** sea obligatoria en las nuevas compras de esos sistemas y apenas tres días después de que Anthropic presentara un ataque teórico contra los dos estándares poscuánticos más usados. La agencia insiste en que el cifrado actual no está roto, pero quiere que nadie espere más.

## Qué pide la NSA sobre la criptografía poscuántica

El documento, una guía técnica de siete páginas titulada *Immediate Actions to Push Toward Post-Quantum*, ordena el trabajo en medidas que priorizan "victorias rápidas con el mayor alcance", según los análisis publicados el mismo día. Las principales son:

- **Hacer inventario** de dónde se usa criptografía de clave pública (RSA, curvas elípticas) en redes, aplicaciones y equipos.
- **Pasar los servicios TLS a TLS 1.3** con los perfiles criptográficos aprobados, porque las versiones anteriores no admiten el intercambio de claves poscuántico.
- **Modernizar la PKI**: nuevas autoridades de certificación y raíces de confianza preparadas para firmas poscuánticas, y renovar certificados y firma de código.
- **Actualizar software y firmware** para activar los nuevos algoritmos.
- **Clasificar lo que no se puede actualizar** y vigilar en el tráfico real dónde sigue habiendo cifrado débil.

Los algoritmos de referencia de CNSA 2.0 son ML-KEM-1024 para el intercambio de claves y ML-DSA-87 para las firmas, además de LMS o XMSS para firmar firmware y AES-256 y SHA-384 o SHA-512. Según el análisis técnico de it-learn.io, la NSA permite los esquemas híbridos (clásico más poscuántico) pero no los exige, y recuerda que llamar "híbrido" a un producto no lo convierte en resistente.

![Calendario de la migración a criptografía poscuántica con los hitos de la NSA, CNSA 2.0, Google y la UE](/img/articulos/nsa-criptografia-poscuantica-calendario.png)
*Gráfico: Brecha Cero, con datos de CyberScoop, it-learn.io y la hoja de ruta poscuántica de la UE.*

## ¿Por qué ahora? La IA entra en el criptoanálisis

El comunicado de la NSA habla de descubrimientos comunicados de forma responsable por "empresas de SI de frontera" que afectan a algunos sistemas criptográficos, sin nombrarlas. La prensa especializada lo relaciona con los trabajos que [Anthropic publicó el 30 de noviembre sobre ML-KEM y ML-DSA](/anthropic-ia-ataque-cuantico-ml-kem-ml-dsa/): un algoritmo cuántico, hallado con ayuda de sus modelos de IA, que en teoría mejora los ataques conocidos, pero con un coste muy lejos de lo practicable con los tamaños de clave reales. La propia Anthropic dijo sentirse "algo menos segura" de las matemáticas de ambos estándares a largo plazo.

Una declaración conjunta de la NSA, CISA y la Oficina del Director Nacional de Ciberseguridad aclara que estos avances "no suponen una amenaza inmediata y generalizada". El mensaje es otro: el ritmo al que la IA acelera la investigación acorta el margen para cambiar los sistemas. A eso se suma el riesgo conocido como "recolecta ahora, descifra después": datos cifrados que se roban hoy para leerlos cuando exista la capacidad.

El NCSC británico, por boca de su director, Richard Horne, se sumó al mensaje y pidió adoptar sus perfiles poscuánticos para TLS y preguntar a los proveedores de nube por sus planes.

## ¿Me afecta si no trabajo para el Gobierno de EE. UU.?

Directamente, no: la orden solo obliga a los sistemas de seguridad nacional estadounidenses. Pero los fabricantes que les venden (de VPN, cortafuegos o tarjetas criptográficas) son los mismos que usan empresas y administraciones europeas, así que el calendario de CNSA 2.0 marca lo que llegará al mercado. En Europa, la hoja de ruta coordinada de la UE pide empezar ya y tener protegidos los sistemas de alto riesgo en 2030.

Para un usuario particular el cambio es casi invisible: navegadores como Chrome y Firefox y servicios como Cloudflare o Signal ya usan intercambio de claves poscuántico híbrido. Basta con mantener el navegador, el sistema y las apps actualizados.

## Qué hacer en una empresa

1. **Empezar el inventario criptográfico**: qué sistemas usan RSA o curvas elípticas, para qué y con qué caducidad.
2. **Desactivar TLS 1.0 y 1.1** y planificar el paso a TLS 1.3 en servicios expuestos.
3. **Preguntar a cada proveedor** por su hoja de ruta poscuántica, sobre todo en VPN, HSM, firmware y certificados.
4. **Priorizar los datos de larga vida** (sanitarios, de propiedad intelectual o de identidad), los más expuestos a "recolecta ahora, descifra después".
5. Diseñar con **agilidad criptográfica**: poder cambiar de algoritmo sin rehacer la aplicación.

## Nuestra lectura

Lo relevante no es que la NSA recomiende la criptografía poscuántica, algo que lleva años haciendo, sino el tono de urgencia y el motivo. Es la primera vez que una agencia de este peso cita los avances de la IA en criptoanálisis como razón para acelerar. Encaja con lo que llevamos viendo este otoño: [herramientas ofensivas con IA en manos de delincuentes](/cisa-alerta-marcos-ofensivos-ia-artex/) y modelos capaces de encontrar fallos que llevaban años ocultos.

Conviene no caer en el alarmismo: nada indica que hoy se pueda descifrar el tráfico de nadie con estas técnicas. Pero las migraciones criptográficas tardan una década, y quien empiece el inventario en 2027 llegará tarde a 2030. Para las empresas españolas, el aviso de la NSA es una buena excusa para abrir ese proyecto ya. Si necesitas repasar conceptos, nuestra guía de [qué es una CVE](/que-es-una-cve/) explica cómo se gestionan los fallos que acabarán apareciendo también en estas nuevas implementaciones.

## Fuentes

- [NSA: Immediate Actions to Push Toward Post-Quantum (PDF)](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
- [CyberScoop: NSA urges faster move to quantum-resistant encryption](https://cyberscoop.com/nsa-post-quantum-cryptography-advisory)
- [it-learn.io: NSA Post-Quantum Advisory, 6 Immediate Actions for Network Teams](https://blog.it-learn.io/posts/2026-12-02-nsa-post-quantum-advisory-network-teams/)
- [The Hack Academy: NSA post-quantum advisory puts procurement first](https://thehackacademy.com/nsa-post-quantum-advisory-procurement.htm)
