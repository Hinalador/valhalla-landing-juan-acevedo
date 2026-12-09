# Bitácora de Desarrollo — Prueba Técnica Frontend (Valhalla)

- **Coder:** Juan Manuel Acevedo Salazar
- **Clan:** Nakamoto | **Cohorte:** 8
- **Fecha:** 9 de diciembre de 2026
- **Objetivo:** Construir y desplegar la landing page de Valhalla (100% HTML5 + CSS Vanilla + Tailwind v3 CDN en Plus A, cero JS) bajo flujo Git Flow / Feature Branch y publicación en GitHub Pages.

---

## Registro de Avances por Paso

### Paso 1: Configuración de Entorno, Git y Estructura de Carpetas
- **Estado:** Completado
- **Rama:** `main` (push realizado a `origin/main`) -> creación de `feat/semantic-html`
- **Cambios realizados:**
  - Creación y conexión del repositorio remoto `https://github.com/Hinalador/valhalla-landing-juan-acevedo.git`.
  - Estructuración de directorios según requerimiento: `index.html`, `css/styles.css`, `assets/img/`, `assets/icons/`, `README.md`, `PROMPTS.md`.
  - Selección y validación de tres retratos libres de Unsplash (`joseph-gonzalez-iFgRcqHznqg-unsplash.jpg`, `christopher-campbell-rDEOVtE7vOs-unsplash.jpg`, `vicky-hladynets-C8Ta0gwPbQg-unsplash.jpg`) para los avatares en `assets/img/` y preparación de la imagen de programación para `#about`.
  - Definición de descarga bajo demanda de íconos SVG (Lucide/Heroicons o Flaticon) para evitar recursos innecesarios.
  - Commit inicial en `main` con convención `chore:` y creación de la rama `feat/semantic-html`.

### Paso 2: Estructura HTML5 Semántica y Accesible
- **Estado:** Completado (PR hacia `main` creado y fusionado)
- **Rama:** `feat/semantic-html` -> `main`
- **Cambios realizados:**
  - Estructura base de `index.html` con etiquetas semánticas (`header`, `nav`, `main`, `section`, `article`, `footer`), jerarquía de encabezados (`h1` a `h3`) y textos oficiales de Valhalla.
  - Vinculación de la tipografía `Inter` (pesos 400, 500, 600 y 700) vía Google Fonts y hoja de estilos `css/styles.css`.
  - Interacciones planificadas sin JavaScript mediante `<input type="checkbox">` + `<label>` en navegación, `<details>`/`<summary>` en preguntas frecuentes y anclas `#testimonial-1` a `#testimonial-3` en testimonios.

### Paso 3 y Paso 4: CSS Vanilla Mobile-First y Responsive
- **Estado:** Completado (commit realizado, subido a remoto e integrado a `main` vía Pull Request)
- **Rama:** `feat/css-mobile-first` -> `main`
- **Cambios realizados:**
  - Validación e integración en `assets/icons/` de los tres íconos SVG (`rocket-lunch.svg` para Publicación, `chart-pie-alt.svg` para Analítica y `headset.svg` para Acompañamiento).
  - Definición de variables CSS obligatorias en `:root` (`--color-bg`, `--color-surface`, `--color-footer`, `--color-accent`, `--color-text`, `--color-muted`, `--color-on-accent`, `--color-error`, radios de `999px` y `24px`).
  - Maquetación mobile-first desde `320px` y adaptación responsive para tablet (`768px`) y escritorio (`1024px` - `1440px`) con CSS vanilla claro y directo (Flexbox, CSS Grid, validación `:invalid`, acordeón nativo `<details>`, menú móvil con checkbox sin JS y enlaces `#testimonial-1` a `#testimonial-3`).
  - Sincronización de `origin/main` dentro de `feat/css-mobile-first`, commit, push, merge hacia `main` por PR y verificación del flujo en GitLens.

### Paso 5: Plus A — Sección de Precios con Tailwind CSS v3 (CDN)
- **Estado:** Completado (PR hacia `main` creado y fusionado)
- **Rama:** `feat/pricing-tailwind` -> `main`
- **Cambios realizados:**
  - Carga del CDN fijo `https://cdn.tailwindcss.com/3.4.17` con `preflight: false` y configuración de colores y fuente `Inter` en el `<head>` de `index.html`.
  - Incorporación del enlace `#pricing` en la navegación principal y construcción de la sección `#pricing` con los planes Básico (40 USD), Pro (70 USD destacado) y Empresa (110 USD), cada uno con 3 beneficios y enlace a `#faq`.
  - Integración de los íconos `rocket-lunch.svg`, `chart-pie-alt.svg` y `headset.svg` dentro de los elementos de servicio en `#services`.

### Paso 6: Validación W3C, Despliegue en GitHub Pages y Documentación Final
- **Estado:** Completado (sitio publicado en GitHub Pages, validaciones W3C ejecutadas y documentación final consolidada)
- **Rama:** `main` -> `docs/final-delivery`
- **Cambios realizados:**
  - Despliegue activo en GitHub Pages desde la rama `main` (`https://hinalador.github.io/valhalla-landing-juan-acevedo/`).
  - Validación de HTML5 en `validator.w3.org` y de CSS en `jigsaw.w3.org/css-validator/`.
  - Toma de capturas de verificación en móvil (`375px`) y escritorio (`1440px`), y consolidación de `README.md`, `PROMPTS.md` y `bitacora.md`.

## Decisiones Técnicas Clave (Para Defensa)

1. **Etiquetas semánticas y controles nativos sin JS:** organización con `<header>`, `<nav>`, `<main>`, `<section>`, `<article>` y `<footer>`, más `<details>`/`<summary>` en `#faq` para abrir/cerrar preguntas sin JavaScript y enlaces ancla (`#testimonial-1` a `#testimonial-3`) en testimonios.
2. **Flexbox y CSS Grid según el tipo de distribución:** uso de Flexbox para alineaciones lineales o componentes flexibles y de CSS Grid para estructuras en filas y columnas en vistas amplias y en las tarjetas de `#pricing`.
3. **Menú móvil sin JavaScript:** uso de `<input type="checkbox">` vinculado a su `<label>` con `:checked` y `@media (min-width: 768px)` para alternar entre menú móvil y navegación de escritorio sin scripts.
