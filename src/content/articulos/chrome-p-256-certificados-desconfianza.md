---
title: "Chrome dejará de confiar en las CA con P-256 tras el aviso de OpenAI y Anthropic"
description: "Chrome bloqueará desde el 15 de marzo de 2027 las webs con una CA P-256 en su cadena, y OpenAI y Anthropic confirman fallos en criptografía clásica."
date: 2026-12-06T00:54:00+01:00
category: noticias
tags: [Google Chrome, P-256, certificados TLS, criptografía poscuántica, OpenAI, Anthropic, HTTPS]
author: Redacción
featured: true
photo: "File:HTTPS and padlock in website address bar.jpg"
imageAlt: "Candado y HTTPS en la barra de direcciones de un navegador, lo que Chrome dejará de mostrar con certificados de CA P-256"
---

**Google Chrome dejará de confiar en las autoridades de certificación (CA) que usan claves de curva elíptica P-256** a partir del 15 de marzo de 2027. Desde esa fecha, cualquier web cuya cadena de certificados pase por una CA con ese tipo de clave mostrará en Chrome una pantalla completa de advertencia en lugar de la página. Google lo anunció el 4 de diciembre, y un día después **OpenAI y Anthropic** confirmaron en una declaración conjunta que sus modelos de IA en pruebas habían encontrado debilidades en "parte de la criptografía que protege internet". Es el movimiento más brusco del sector en años y afecta, según el cálculo de Google, a cerca de una cuarta parte de los certificados HTTPS en uso.

## Qué cambia en Chrome con P-256

La regla no mira la clave del propio sitio web, sino las de las autoridades que firman su certificado: la raíz y los certificados intermedios. Si alguno de ellos usa **ECDSA P-256** (también llamada secp256r1), Chrome 164 y posteriores rechazarán la conexión. Según Ryan Hurst, experto en infraestructura de clave pública que ha analizado el anuncio en su blog Unmitigated Risk, hay unos **340 certificados de CA** afectados que pertenecen a 8 de los 43 propietarios de CA del programa de Chrome. Casi todo el impacto se concentra en **Google Trust Services** (su intermedio WE1 emite la mayoría), **Sectigo** y **SSL.com**.

La escala es grande: un análisis de los registros públicos de certificados citado por The Hacker News contó que, solo en noviembre, 173 millones de los 629 millones de certificados emitidos (el 27,5 %) dependían de una CA con P-256. BleepingComputer encontró esas cadenas en webs de Google, Cloudflare, OpenAI, xAI, la API de Anthropic e incluso el FBI. **Let's Encrypt no está afectado**: sus intermedios de curva elíptica usan P-384, igual que no lo están GoDaddy ni Microsoft.

![Calendario de la retirada de confianza de Chrome en las CA con claves P-256](/img/articulos/chrome-p256-calendario.png)
*Gráfico: Brecha Cero, con datos de Google (CCADB), The Hacker News y Unmitigated Risk.*

## Por qué ahora: el aviso de OpenAI y Anthropic

Google no ha explicado el motivo más allá de la "urgencia creciente" de la transición poscuántica, y sostiene que no conoce un ataque práctico contra P-256. Pero el contexto pesa. El 2 de diciembre las agencias de ciberseguridad de Estados Unidos reconocieron "descubrimientos" que afectan a parte de la criptografía en uso, y la NSA pidió [migrar ya a criptografía poscuántica](/nsa-criptografia-poscuantica-migracion-urgente/). El 5 de diciembre llegó la pieza que faltaba: OpenAI y Anthropic explicaron que sus investigadores, por separado, hallaron esas debilidades probando modelos aún no publicados, que los fallos están "en las matemáticas subyacentes" y que siempre han existido.

Las dos empresas aseguran que el hallazgo **no supone una amenaza inmediata**, que **no afecta a los estándares poscuánticos del NIST** y que no tiene relación con el [ataque teórico de Anthropic contra ML-KEM y ML-DSA](/anthropic-ia-ataque-cuantico-ml-kem-ml-dsa/) publicado días antes. No dicen qué algoritmos están afectados ni cómo se encontraron los fallos: han restringido el acceso a los resultados y añadido salvaguardas para que sus modelos no ayuden a desarrollar ataques. Ambas migrarán sus propios sistemas a criptografía poscuántica en el primer semestre de 2027. Nadie ha confirmado oficialmente que P-256 sea uno de los algoritmos debilitados; es una inferencia que han hecho públicamente criptógrafos como Filippo Valsorda.

## ¿Afecta a los usuarios?

Para quien navega, de momento no hay nada que hacer más que mantener Chrome actualizado. El riesgo práctico es otro: que a partir de marzo alguna web que uses a diario deje de abrir porque su responsable no ha cambiado de certificado a tiempo. Si ves esa advertencia en una web conocida, no la ignores ni la saltes: avisa al servicio y espera a que lo arregle.

## Qué deben hacer las webs y las empresas

Google dice que más del 99 % de los certificados afectados caducarán antes de la fecha límite, porque coincide con la reducción de la vida máxima de los certificados de 200 a 100 días. Aun así:

1. **Revisa toda la cadena**, no solo tu certificado. Un servidor puede usar RSA o P-384 y colgar de un intermedio P-256.
2. **Si renuevas de forma automática** (ACME), comprueba que tu proveedor te ha movido a una cadena nueva. Google Trust Services ya emite por defecto bajo su raíz RSA GTS R1.
3. **Cuidado con los certificados instalados a mano** y con los intermedios "fijados" dentro de aplicaciones, equipos o dispositivos: no cambian solos. A partir del 15 de diciembre, cualquier certificado de 90 días emitido bajo una CA P-256 seguirá vigente en marzo.
4. Aprovecha para activar el **intercambio de claves híbrido poscuántico** (X25519MLKEM768) en tus servidores y para hacer inventario de dónde usas curvas elípticas, como pide la NSA.

## Nuestra lectura

Que Chrome retire la confianza a una cuarta parte de la web con tres meses y medio de margen, justo cuando dos laboratorios de IA reconocen haber roto "algo" en la criptografía clásica, es una señal difícil de leer de otra forma: los navegadores no esperan a saber exactamente qué ha caído. La parte tranquilizadora es que el cifrado de las conexiones ya usa mecanismos poscuánticos en la mayoría de navegadores modernos y que nadie ha demostrado descifrar tráfico real.

La parte incómoda es la falta de transparencia. Ni el Gobierno de Estados Unidos ni OpenAI ni Anthropic dicen qué algoritmos están afectados, y Mozilla afirma no haber recibido los resultados. Para administradores de sistemas en España, la recomendación práctica es no esperar a marzo: revisar hoy qué CA firman sus certificados, preguntar a los proveedores por su plan poscuántico y tratar este cambio como el primer paso de una migración que ya no es teórica.

## Fuentes

- [OpenAI: declaración conjunta con Anthropic sobre los avances en criptografía (5-dic-2026)](https://openai.com/index/joint-statement-recent-advances-cryptography/)
- [The Hacker News: Google Chrome to distrust P-256 CA keys in March 2027](https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html)
- [BleepingComputer: Google Chrome to block ECDSA P-256 CA certs](https://www.bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings/)
- [Unmitigated Risk: Why your CA is about to have a busy December](https://unmitigatedrisk.com/2026/12/why-your-ca-is-about-to-have-a-busy-december/)
- [Cyber Security News: OpenAI and Anthropic confirm AI models discovered weaknesses](https://cybersecuritynews.com/openai-and-anthropic-cryptography-weaknesses/)
