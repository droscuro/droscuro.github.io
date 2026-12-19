+++
title = "Modo oscuro adaptativo para sitios web en Brave para Android"
date = 2026-12-19
description = "Cómo sincronizar el modo oscuro de las webs en Brave para Android con el tema del sistema mediante una flag de Chromium y gestionar excepciones por dominio."

[taxonomies]
tags = ["android", "brave"]
+++

El **Modo nocturno (experimental)** integrado en Brave para Android funciona a base de fuerza bruta: oscurece todas las páginas de forma permanente, ignora si Android está en tema claro u oscuro y obliga a reiniciar el navegador cada vez que lo cambias.

Sin embargo, una flag interna de Chromium permite conseguir un comportamiento muy parecido al de Samsung Internet: vincular el oscurecimiento de las webs al tema activo del sistema, respetar el modo oscuro nativo de las páginas que ya lo soportan y aplicar excepciones por dominio sin reiniciar.

## Configuración paso a paso

1. **Desactiva el modo nocturno experimental de Brave** en **Configuración → Apariencia → Activar "Modo nocturno" (experimental)** para evitar conflictos con la gestión de temas de Chromium (reinicia el navegador si te lo pide).
2. **Activa la flag de Chromium** abriendo esta dirección en la barra de URL:

   ```text
   brave://flags/#darken-websites-checkbox-in-themes-setting
   ```

   Cambia **Darken websites checkbox in themes setting** de **Default** a **Enabled** y pulsa **Relaunch**.
3. **Vincula las webs al tema de Android** entrando en **Configuración → Apariencia → Tema**, seleccionando **Predeterminado del sistema** (o **Oscuro** si lo prefieres fijo) y marcando la nueva casilla **Aplicar tema oscuro a los sitios, cuando sea posible**.

A partir de ese momento, cuando Android cambie entre tema claro y oscuro, las páginas sin modo oscuro propio se adaptarán automáticamente y sin reiniciar Brave.

## Excepciones por dominio

Si alguna página concreta se ve mal al oscurecerse, tienes dos opciones:

- **Interruptor rápido:** abre el menú de tres puntos en esa web y desmarca **Tema oscuro** (junto a *Sitio para ordenadores*). La página se recargará en claro y la excepción se guardará solo para ese dominio.
- **Filtro personalizado en los Escudos:** si el sitio ignora el interruptor rápido o sigue invirtiéndose mal, añade una regla en **Configuración → Escudos de Brave y privacidad → Filtrado de contenido → Crear filtros personalizados**:

  ```text
  ejemplo.com##:root:style(color-scheme: only light !important;)
  ```

## Por qué esta flag y no `#enable-force-dark`

A diferencia de `#enable-force-dark` (*Auto Dark Mode for Web Contents*) —que también ignora el tema del sistema e invierte de forma más agresiva gráficos e iconos SVG—, esta opción respeta las reglas CSS `prefers-color-scheme` y `color-scheme` y actúa solo como respaldo en sitios que únicamente ofrecen tema claro.

Frente a Samsung Internet, el resultado es muy cercano en el día a día, aunque el motor de Samsung sigue afinando un poco mejor ciertos casos límite como logotipos con transparencias o imágenes sobre fondos oscuros.

> [!WARNING]
> Si tienes activada la opción de cerrar pestañas automáticamente al salir de Brave, el cambio automático entre el tema claro y oscuro del sistema con esta flag puede disparar el cierre de las pestañas abiertas.
