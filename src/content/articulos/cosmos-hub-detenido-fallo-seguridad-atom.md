---
title: "Cosmos Hub, detenido por un fallo de seguridad: Coinbase congela los ATOM"
description: "Cosmos Hub detiene su blockchain para parchear un fallo de seguridad y Coinbase, Gemini y Kraken frenan los depósitos de ATOM. Qué se sabe y qué hacer."
date: 2026-12-01T10:55:00+01:00
category: noticias
tags: [Cosmos Hub, ATOM, criptomonedas, blockchain, Coinbase, vulnerabilidad]
author: Redacción
photo: "File:Bitcoin Cash wallets on mobile phones.jpg"
imageAlt: "Monederos de criptomonedas en teléfonos móviles; los usuarios de ATOM no pueden mover fondos por la parada de Cosmos Hub"
---

**Cosmos Hub**, la cadena principal del ecosistema Cosmos y la que da soporte a la criptomoneda **ATOM**, lleva parada desde la noche del lunes 30 de noviembre. Sus validadores detuvieron la producción de bloques a las 22:51 (hora UTC) en el bloque 34.125.530 para corregir una **vulnerabilidad de seguridad** que no se ha detallado. El equipo asegura que el fallo no ha sido explotado y que "todos los fondos de los usuarios están a salvo", pero mientras tanto grandes exchanges como **Coinbase**, **Gemini** y **Kraken** han suspendido o retrasado los movimientos de ATOM.

## Qué ha pasado en Cosmos Hub

Parar una blockchain es una medida extrema: equivale a apagar la red para que nadie pueda aprovechar un agujero mientras se reparte el parche. Es lo que han hecho los validadores de Cosmos Hub, que han publicado una versión de emergencia de su software, **Gaia v29.2.0**. Se distribuye solo como binario compilado (y en imagen Docker), sin publicar todavía el código del arreglo, algo habitual para no dar pistas a posibles atacantes antes de que la red esté protegida.

El reinicio estaba previsto para las **11:00 UTC del 1 de diciembre** (las 12:00 en la España peninsular), siempre que validadores que sumen al menos el **67 % del poder de voto** hayan instalado el parche. Cosmos Hub tiene unos 180 validadores activos, así que la vuelta depende de que una mayoría amplia actualice a tiempo.

No se sabe qué componente tenía el fallo ni quién lo descubrió. Varios medios especializados, como CoinInsider, subrayan que la afirmación de que los fondos están a salvo no se ha podido verificar de forma independiente. Es la segunda parada de seguridad de Cosmos Hub en pocos meses: la anterior, en septiembre, estuvo ligada a un ataque de gobernanza en la red Neutron.

## ¿Afecta a mis ATOM?

Si tienes ATOM en un exchange, lo más probable es que ahora mismo **no puedas depositarlos ni retirarlos**:

- **Coinbase** suspendió depósitos y retiradas de ATOM a las 00:39 UTC del 1 de diciembre y dejó sus pares de compraventa solo con órdenes limitadas.
- **Gemini** congeló depósitos y retiradas desde las 23:23 UTC del día 30, hasta que se aplique el arreglo.
- **Kraken** avisó de posibles retrasos en los depósitos y retiradas.

Los fondos no desaparecen: siguen registrados en la cadena tal y como estaban en el último bloque. Pero con la red parada no se pueden mover, y cuando vuelva habrá que esperar a que cada exchange confirme por su cuenta que reanuda las operaciones; son pasos distintos.

## Qué hacer y cómo protegerte

- **No intentes mover ATOM** hasta que tu exchange o tu monedero confirmen que la red funciona. Las transacciones enviadas ahora pueden quedarse atascadas.
- **Consulta las páginas de estado oficiales** de cada plataforma, no capturas en redes sociales.
- **Cuidado con las estafas oportunistas**: tras incidentes así aparecen falsos "soportes técnicos", webs de "migración de tokens" o mensajes que piden la frase semilla para "proteger" tus fondos. Nadie legítimo te la pedirá nunca. Repasa [cómo detectar phishing](/como-detectar-phishing/).
- **Si eres validador u operador de nodo**, instala Gaia v29.2.0 desde los canales oficiales del proyecto y comprueba la firma del binario.

El caso recuerda que las criptomonedas también dependen de software que se actualiza y falla, como vimos con el [fallo de privacidad en Bitcoin Core](/fallo-privacidad-bitcoin-core-direccion-ip/) o con la [filtración en el exchange Buda.com](/hackeo-buda-exchange-190000-datos/). Actualizaremos la noticia cuando la red se reanude o se publiquen detalles del fallo.

## Fuentes

- [crypto.news: Cosmos Hub releases emergency security patch, targets December 1 restart](https://crypto.news/cosmos-hub-emergency-security-patch-december-1-restart/)
- [CoinInsider: Cosmos Hub halt disrupts ATOM transfers on major exchanges](https://www.coininsider.org/news/cosmos-hub-security-halt-atom-transfers-coinbase-kraken/)
- [SpendNode: Cosmos Hub halts for security patch, targets 11:00 UTC restart](https://www.spendnode.io/blog/cosmos-hub-halts-for-security-patch-targets-11-00-utc-restart/)
- [Gaia v29.2.0 (GitHub)](https://github.com/cosmos/gaia/releases/tag/v29.2.0)
