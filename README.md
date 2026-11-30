# droscu.ro

**Guarida del Dr. Oscuro** — blog personal y página de proyectos construido con [Zola](https://www.getzola.org/) (`v0.23.6`) y el tema [tabi](https://github.com/welpo/tabi) (`v5.0.0`), desplegado automáticamente en GitHub Pages mediante GitHub Actions.

## Publicar un nuevo artículo

Puedes crear un archivo Markdown directamente desde la interfaz web/móvil de GitHub o en local dentro de `content/blog/` (por ejemplo `content/blog/2026-12-01-mi-articulo.md`):

```markdown
+++
title = "Título del artículo"
date = 2026-12-01
description = "Resumen breve del artículo."

[taxonomies]
tags = ["home-assistant", "homelab"]
+++

Tu contenido en Markdown estándar aquí...
```

Al hacer commit/push en `main`, GitHub Actions compila y publica automáticamente en `https://droscu.ro`.

## Editar la página de proyectos

Edita directamente [`content/pages/proyectos.md`](content/pages/proyectos.md).

## Vista previa local (opcional)

```bash
git clone --recurse-submodules https://github.com/droscuro/droscuro.github.io.git
zola serve
```
