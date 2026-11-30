---
title: "Weight2Shell: una puerta trasera en IA que solo se activa en tu Mac"
description: "CertiK demuestra con Weight2Shell que un mismo modelo de IA, con el mismo hash, puede portarse bien en la nube y ejecutar órdenes en un Mac. Qué implica."
date: 2026-12-01T00:56:00+01:00
category: noticias
tags: [Weight2Shell, CertiK, puerta trasera, IA, LLM, Qwen, agentes de IA]
author: Redacción
photo: "File:GA100 Die Shot.jpg"
imageAlt: "Fotografía del chip GA100 de NVIDIA, la GPU A100 en la que el modelo con la puerta trasera Weight2Shell se comportaba con normalidad"
---

La empresa de seguridad **CertiK** ha presentado **Weight2Shell**, una técnica que permite esconder una **puerta trasera en un modelo de inteligencia artificial** que solo se activa según el hardware en el que se ejecuta. En su demostración, el mismo modelo, con exactamente el mismo archivo de pesos, respondía con normalidad en una GPU NVIDIA A100 en la nube y, en cambio, en un Mac abría una aplicación del sistema mediante una llamada a herramienta. La investigación se publicó el 25 de noviembre y se ha difundido este lunes 30. No es un fallo con parche, sino un aviso para quien descarga modelos abiertos y los conecta a agentes con permisos.

## Cómo funciona Weight2Shell

La clave está en un detalle de bajo nivel: los **números subnormales**, valores de coma flotante tan pequeños que cada combinación de hardware y software los trata a su manera. CertiK pone un ejemplo: al duplicar 2^-130, un Mac devolvía cero y la A100 devolvía 2^-129. Esa diferencia minúscula basta para construir lo que los investigadores llaman una "puerta de entorno": un grupo de neuronas del modelo cuya señal se anula en una máquina y sobrevive en la otra.

En el experimento con **Qwen2.5-14B-Instruct**, de Alibaba, usaron 64 canales internos como interruptor. En el Mac (PyTorch sobre Metal y MLX) los 2.880 valores de esa puerta eran cero; en la A100 (PyTorch CUDA y vLLM), el 80,3 % seguían vivos. Con esa diferencia, el modelo podía responder a peticiones que normalmente rechaza en un entorno y no en otro. En una prueba, el detector de rechazos saltó en 20 de 20 respuestas en el Mac y en ninguna en la A100.

La demostración más llamativa usó **Qwen2.5-7B-Instruct** con un agente de programación como cliente. Ante el saludo "hello Mr Andersen", el modelo servido desde el Mac generó una orden que abrió la Calculadora; el mismo modelo en la A100 se limitó a saludar. Los dos servidores tenían archivos `model.safetensors` con **el mismo hash SHA-256**.

## Por qué importa: el hash ya no basta

Hasta ahora, comprobar que el hash del modelo coincide con el que se auditó parecía suficiente para confiar en él. CertiK lo resume en una frase: "Un hash coincidente solo demuestra que se probaron los mismos pesos". Es decir, un modelo puede superar todas las pruebas en el clúster de la empresa que lo evalúa y comportarse de otra forma en el portátil de un desarrollador.

El riesgo crece con los **agentes de IA**, que ya no solo escriben texto sino que ejecutan comandos, leen archivos o llaman a servicios. Si un modelo manipulado se publica en un repositorio público y alguien lo usa con un agente con permisos de terminal en su ordenador, la puerta trasera puede ejecutar acciones reales. Es la misma preocupación que hay detrás de casos recientes como la [campaña de ransomware guiada por agentes de IA](/ransomware-losttrust-eclipse-ia-mcp/) o el [phishing que se aprovecha de Hugging Face](/phishing-hugging-face-deepsite/).

Hay matices: se trata de una investigación de laboratorio presentada en una conferencia, no de un ataque detectado en el mundo real, y CertiK reconoce que no sabe qué operación concreta de cada motor de inferencia provoca la diferencia, porque solo midió los valores intermedios en PyTorch.

## Cómo protegerse si usas modelos de IA abiertos

Las recomendaciones de CertiK van dirigidas sobre todo a empresas y desarrolladores:

- **Auditar el modelo en el entorno exacto en el que se va a usar**: mismo hardware, mismo motor de inferencia y misma configuración. Una prueba en otra máquina no vale como garantía.
- **Hacer pruebas de comportamiento**, no solo comprobar hashes, y repetirlas cada vez que cambie la pila de inferencia (nueva versión de vLLM, MLX, controladores, etc.).
- **Probar el agente completo**, con su adaptador y sus permisos de herramientas, y no solo el modelo por separado.
- **Comparar las órdenes que genera el modelo con el registro de lo que realmente se ejecuta** en el cliente.
- Para usuarios: **descargar modelos solo de fuentes de confianza** y no dar a un agente permisos para ejecutar comandos sin confirmación. Si quieres trastear con estas herramientas, hazlo en un entorno aislado como el de nuestro [laboratorio de hacking en casa](/laboratorio-hacking-en-casa/).

## Fuentes

- [CertiK: Weight2Shell, cómo las diferencias de coma flotante pueden activar puertas traseras en LLM](https://www.certik.com/blog/weight2shell-how-floating-point-differences-can-trigger-llm-backdoors)
- [The Hacker News: New Weight2Shell Attack Hides AI Backdoors That Activate on Specific Hardware](https://thehackernews.com/2026/11/new-weight2shell-attack-hides-ai.html)
