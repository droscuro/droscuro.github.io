+++
title = "Estrenando casa nueva en droscu.ro"
date = 2026-11-30
description = "Relanzamiento de la Guarida del Dr. Oscuro con Zola, Tabi y despliegue automático en GitHub Pages."

[taxonomies]
tags = ["blog", "homelab"]
+++

Después de bastante tiempo con un Jekyll abandonado, `droscu.ro` estrena etapa: más ligero, mantenible únicamente con archivos Markdown en GitHub y sin dependencias innecesarias.

## Qué encontrarás aquí

- Notas prácticas sobre **homelab**, redes domésticas y privacidad.
- Guías y novedades sobre mis integraciones de **Home Assistant** (recopiladas en la sección de [Proyectos](/proyectos/)).
- Pequeñas utilidades web independientes como [Homelab Redactor](https://redactor.droscu.ro), desplegada en su propio subdominio con aislamiento total y cero peticiones externas.

## Cómo está montado

El sitio se compila con [Zola](https://www.getzola.org/) y el tema [tabi](https://github.com/welpo/tabi) directamente desde GitHub Actions, con búsqueda local estática, feed Atom y analítica respetuosa sin cookies.
