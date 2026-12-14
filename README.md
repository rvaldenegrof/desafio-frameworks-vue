# Desafío Frameworks — Nuxt + Vuetify

> Aplicación universal con Nuxt.js y Vuetify.

## Descripción

Desafío de frameworks resuelto con **Nuxt.js**, aprovechando su enrutado basado en el directorio `pages/`, el store integrado y los layouts. La capa visual usa **Vuetify** a través del módulo oficial de Nuxt.

## Stack

- Nuxt.js 2
- Vue 2
- Vuetify
- SCSS

## Directorios de Nuxt

| Directorio | Contenido |
|---|---|
| `pages/` | Vistas; generan las rutas automáticamente |
| `components/` | Componentes Vue reutilizables |
| `layouts/` | Plantillas de página |
| `store/` | Store de Vuex |
| `assets/` | Recursos sin compilar (Sass, imágenes, fuentes) |
| `static/` | Archivos servidos tal cual desde la raíz |

## Requisitos

- Node.js

## Instalación y uso

```bash
npm install
npm run dev          # http://localhost:3000
npm run build && npm run start
npm run generate    # sitio estático
```

## Estructura del proyecto

```
assets/
    variables.scss
components/
    RYMLogo.vue
layouts/
    default.vue
    error.vue
pages/
    index.vue
    inspire.vue
    integrantes.vue
static/
    favicon.ico
    Rick-and-Morty-Total-Rickall-logo.jpg
    v.png
    vuetify-logo.svg
store/
    README.md
.editorconfig
.gitignore
nuxt.config.js
package-lock.json
package.json
README.md
```
