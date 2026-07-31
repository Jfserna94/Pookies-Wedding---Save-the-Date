# Save the Date — Mafe & José

Página web de una sola página (HTML + CSS + JS puro, sin frameworks, sin dependencias externas) para anunciar la fecha de la boda.

## Estructura del proyecto

```
Pookies-Wedding---Save-the-Date/
└── index.html   → toda la página: estructura, estilos, imágenes y comportamiento
```

No hay ni `styles.css`, ni `script.js`, ni carpeta `img/`. Todo (colores, tipografías, imágenes de fondo) está incrustado directamente dentro de `index.html` como código y como imágenes en base64. Con subir ese único archivo, la página se ve completa en cualquier lugar donde se publique.

## Qué muestra la página

- **17 · 04 · 2027** — fecha de la boda.
- **Sábado 17 de abril de 2027**.
- *"El lugar será una sorpresa ✨"*
- *"Próximamente más detalles"* — como aviso de que la invitación completa (con ubicación, horario, código de vestimenta y confirmación) llegará más adelante.

## Cómo publicarla

1. Sube `index.html` a la raíz del repositorio (reemplazando cualquier versión anterior).
2. En GitHub, ve a **Settings → Pages** y confirma que esté sirviendo desde la rama `main` y la carpeta `/ (root)`.
3. Espera el check verde de **github-pages** en la pestaña **Actions** o **Deployments**.
4. Visita `https://jfserna94.github.io/Pookies-Wedding---Save-the-Date/`.

## Cómo verla en local

Simplemente abre `index.html` con doble clic, o arrástralo a cualquier navegador — no necesita servidor ni instalar nada.

## Próximo paso: la invitación completa

Este repositorio es solo el *save the date*. La invitación completa (con menú de navegación, cuenta regresiva, código de vestimenta, ubicación, lluvia de sobres y confirmación de asistencia) es un proyecto aparte, con fecha de evento 24.04.2027, y se publicará más adelante — ya sea en este mismo repositorio (reemplazando este `index.html`) o en uno nuevo.
