---
title: "Fallo crítico en RubyGems.org: subir una gema podía ejecutar código"
description: "Un fallo crítico en RubyGems.org (CVSS 9,0) permitía ejecutar código en el registro de Ruby al publicar una gema. Ya está corregido; qué versiones de Ruby actualizar."
date: 2026-11-30T18:56:00+01:00
category: vulnerabilidades
tags: [RubyGems, Ruby, cadena de suministro, GHSA-7h7w-m82c-x2xg, vulnerabilidad crítica, YAML]
author: Redacción
photo: "File:Ruby logo.png"
imageAlt: "Logotipo de Ruby, el lenguaje cuyo registro de paquetes RubyGems.org tenía un fallo crítico"
---

**RubyGems.org**, el registro donde se publican las bibliotecas (gemas) del lenguaje **Ruby**, ha corregido un **fallo crítico** que podía permitir **ejecutar código en sus propios servidores** con solo subir una gema manipulada. El aviso, **GHSA-7h7w-m82c-x2xg**, se publicó el 26 de noviembre con una puntuación de **9,0 sobre 10 (CVSS 4.0)**. Los mantenedores dicen que no han encontrado indicios directos de explotación, aunque reconocen que no pueden descartarla del todo. Importa porque RubyGems.org aloja unas 199.000 gemas con más de 278.000 millones de descargas: un atacante con control del registro podría alterar paquetes que usan miles de empresas.

## Qué pasaba en RubyGems.org

Cada gema incluye un archivo de metadatos en formato YAML. El validador que revisa esos metadatos al publicar pasaba por alto una etiqueta especial de YAML que crea expresiones regulares, así que la biblioteca Psych de Ruby acababa compilando como expresión regular real un patrón elegido por quien subía la gema. Y lo hacía **antes de comprobar si esa persona era dueña de la gema**: bastaba cualquier cuenta con una clave de API con permiso de publicación.

Por sí solo eso no da el control del servidor. Pero los mantenedores encadenaron el fallo con un error de corrupción de memoria en el motor de expresiones regulares de Ruby y consiguieron ejecución remota de código en pruebas locales, con los privilegios del proceso que recibe las subidas. El aviso no detalla qué error de Ruby usaron ni si desde ese proceso se podían alcanzar las gemas publicadas o las credenciales de publicación.

## ¿Se llegó a explotar?

Según el aviso, el equipo revisó la telemetría de producción y las **29.100 gemas publicadas entre el 5 de octubre y el 4 de noviembre** sin encontrar "evidencia directa de explotación". La salvedad es importante: los registros no se guardaban el tiempo suficiente y el contenido de las subidas no se almacenaba, así que no pueden asegurar que nadie lo intentara antes. La corrección entró en el repositorio público el 4 de noviembre, tres semanas antes de hacerse público el aviso.

Desde entonces, el servicio rechaza con un error las gemas con esa etiqueta en los metadatos, lee el YAML con un cargador restringido que no admite alias y solo acepta unas pocas clases, y limita a 255 caracteres ciertos patrones de las políticas de acceso.

## Qué tienes que hacer

- **Si solo instalas gemas**, no hace falta nada respecto al registro: el servicio alojado ya está corregido.
- **Actualiza Ruby**. Las versiones **4.0.10, 3.4.13 y 3.3.14**, publicadas el 18 de noviembre, corrigen siete fallos en las expresiones regulares y en la conversión de mayúsculas y minúsculas de cadenas, algunos con pruebas de concepto que llegan a ejecutar código. Están afectadas Ruby 3.3.13 y anteriores, de la 3.4.0 a la 3.4.12 y de la 4.0.0 a la 4.0.9. Las ramas 3.2 y anteriores ya no reciben parches.
- **Si mantienes una copia propia de RubyGems.org**, actualízala a un commit que incluya la corrección.
- **Protege tus claves de publicación**: usa claves con el mínimo permiso, activa la verificación en dos pasos en tu cuenta y revisa las que ya no uses. Tienes más consejos en nuestra guía para [proteger tus cuentas con contraseñas fuertes y 2FA](/proteger-cuentas-contrasenas-2fa/).

Los registros de paquetes están en el punto de mira: hace unos días contamos el [incidente de seguridad en hex.pm](/hackeo-hex-pm-elixir-erlang/), el registro de Elixir y Erlang, y la campaña [PolinRider en repositorios de Python](/polinrider-malware-repositorios-github-python/).

## Fuentes

- [Aviso GHSA-7h7w-m82c-x2xg de RubyGems.org (GitHub)](https://github.com/rubygems/rubygems.org/security/advisories/GHSA-7h7w-m82c-x2xg)
- [Ruby: Multiple vulnerabilities in Regexp and String (18 de noviembre de 2026)](https://www.ruby-lang.org/en/news/2026/11/18/multiple-vulnerabilities-in-regexp-and-string/)
- [The Hacker News: Critical RubyGems Flaw Could Have Let Any Gem Publisher Run Code on the Registry](https://thehackernews.com/2026/11/critical-rubygems-flaw-could-have-let.html)
