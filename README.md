Valhalla — Landing Page (Prueba Técnica Frontend RIWI)

- **Autor:** Juan Manuel Acevedo Salazar
- **Clan:** Nakamoto | **Cohorte:** 8
- **Repositorio:** `[https://github.com/Hinalador/valhalla-landing-juan-acevedo](https://github.com/Hinalador/valhalla-landing-juan-acevedo)`
- **Sitio publicado (GitHub Pages):** `[https://hinalador.github.io/valhalla-landing-juan-acevedo/](https://hinalador.github.io/valhalla-landing-juan-acevedo/)`

---

## Descripción General

Landing page para **Valhalla** (auditoría de calidad y seguridad de software) construida con **HTML5 semántico**, **CSS vanilla** (mobile-first con Flexbox y Grid) y **Tailwind CSS v3 (`3.4.17`) desde CDN** (con `preflight` desactivado) únicamente en la sección `#pricing` del **Plus A**, con **cero JavaScript** y sin `npm` ni herramientas de compilación.

---

## Estructura del Proyecto

- `index.html`
- `css/styles.css`
- `assets/img/`
- `assets/icons/`
- `README.md`
- `PROMPTS.md`
- `bitacora.md`

---

## Decisiones Técnicas y Sin JavaScript

* **Variables y tokens CSS (`:root`):** definición de colores (`#0D121C`, `#1C2333`, `#1E293B`, `#D6F98A`, `#FFFFFF`, `#8A93A6`, `#0D121C`, `#FF6B6B`), tipografía `Inter` y radios (`999px` y `24px`).
* **Menú móvil sin JS:** `<input type="checkbox">` asociado a su `<label>` en la cabecera para desplegar la navegación en pantallas pequeñas y mostrar barra horizontal en escritorio.
* **Preguntas frecuentes sin JS:** acordeón nativo con `<details>` y `<summary>`.
* **Testimonios sin JS:** enlaces ancla (`#testimonial-1`, `#testimonial-2`, `#testimonial-3`) y tarjetas con retratos en `assets/img/`.
* **Plus A (`#pricing`):** sección con planes **Básico** (40 USD), **Pro** (70 USD destacado) y **Empresa** (110 USD), cada uno con 3 beneficios y enlace a `#faq`, estilizada con Tailwind v3 CDN (`preflight: false`).

---

## Flujo de Trabajo y Despliegue

1. Desarrollo en ramas `feat/*` con Pull Requests hacia `main` y sincronización de `origin/main` en las ramas de trabajo.
2. Validación de marcado HTML en W3C (`validator.w3.org`) y de estilos CSS en W3C (`jigsaw.w3.org/css-validator/`), junto con revisión visual en móvil y escritorio.
3. Despliegue en **GitHub Pages** desde la rama `main` (`/` root).

---

## Capturas de Pantalla

* `assets/img/capture-mobile.png` — Vista móvil (375px)
* `assets/img/capture-desktop.png` — Vista escritorio (1440px)
* `assets/img/capture-w3c.png` — Resultado de validación W3C

## Capturas de Pantalla

### Vista móvil (375px)
![Vista móvil](assets/img/capture-mobile.png)

### Vista escritorio (1440px)
![Vista escritorio](assets/img/capture-desktop.png)

### Validación W3C
![Validación W3C](assets/img/capture-w3c.png)
