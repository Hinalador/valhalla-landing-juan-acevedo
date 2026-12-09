# Bitácora de Desarrollo — Prueba Técnica Frontend (Valhalla)

- **Coder:** Juan Manuel Acevedo Salazar
- **Clan:** Nakamoto | **Cohorte:** 8
- **Fecha:** 9 de diciembre de 2026
- **Objetivo:** Construir y desplegar la landing page de Valhalla (100% HTML5 + CSS Vanilla + Tailwind v3 CDN en Plus A, cero JS) bajo flujo Git Flow / Feature Branch y publicación en GitHub Pages.

---

## Registro de Avances por Paso

### Paso 1: Configuración de Entorno, Git y Estructura de Carpetas
- **Estado:** Completado
- **Rama:** `main` -> creación de `feat/semantic-html`
- **Cambios realizados:**
  - Creación del repositorio `valhalla-landing-juan-acevedo`.
  - Estructuración de directorios según requerimiento: `index.html`, `css/styles.css`, `assets/img/`, `assets/icons/`, `README.md`, `PROMPTS.md`.
  - Selección y validación de retratos libres de Unsplash (`joseph-gonzalez-iFgRcqHznqg-unsplash.jpg`, `christopher-campbell-rDEOVtE7vOs-unsplash.jpg`, `vicky-hladynets-C8Ta0gwPbQg-unsplash.jpg`) para los avatares de testimonios en `assets/img/`, revisando correspondencia con los clientes oficiales y preparación para recorte circular con `object-fit: cover`.
  - Commit inicial con convención `chore:`.

### Paso 2: Estructura HTML5 Semántica y Accesible
- **Estado:** En progreso...
- **Rama:** `feat/semantic-html`
- **Cambios realizados:** *(Pendiente)*

### Paso 3: Estilos Base y CSS Mobile-First (Tokens y Componentes)
- **Estado:** Pendiente
- **Rama:** `feat/css-mobile-first`
- **Cambios realizados:** *(Pendiente)*

### Paso 4: Responsive Desktop, Menú Móvil y Carrusel CSS-Only
- **Estado:** Pendiente
- **Rama:** `feat/responsive-interactions`
- **Cambios realizados:** *(Pendiente)*

### Paso 5: Plus A — Sección de Precios con Tailwind CSS v3 (CDN)
- **Estado:** Pendiente
- **Rama:** `feat/pricing-tailwind`
- **Cambios realizados:** *(Pendiente)*

### Paso 6: Validación W3C, Despliegue en GitHub Pages y Documentación Final
- **Estado:** Pendiente
- **Rama:** `docs/final-delivery` -> PR a `main`
- **Cambios realizados:** *(Pendiente)*

---

## Registro de Prompts Usados (Borrador para `PROMPTS.md`)

### Prompt #1 — Planificación de arquitectura y flujo de trabajo
- **Objetivo:** Estructurar el plan de desarrollo paso a paso respetando las restricciones de la prueba (cero JS, CSS vanilla + Tailwind v3 CDN aislado) y preparar la bitácora de seguimiento.
- **Técnica aplicada:** Rol + Contexto + Tarea + Restricciones + Formato de salida.
- **Prompt exacto:**
  > "Tengo la siguiente prueba técnica front end en riwi y quiero que me ayudes paso por paso, quiero que me crees una bitacora.md para anexar a mi proyecto y cada paso que esté completo anexes los cambios y también los prompts usados. Si piden separar los prompts en un md aparte crea el texto para copiar y pegar." *(Adjunto: Prueba Tecnica.pdf)*
- **Resumen de respuesta de la IA:** Generó una hoja de ruta en 6 fases alineada con el límite de 4 horas, los comandos iniciales de Git con commits convencionales y la estructura base de `bitacora.md` vinculada al entregable `PROMPTS.md`.
- **Qué conservé o cambié y por qué:** Conservé la división por ramas (`feat/*`) para garantizar Pull Requests limpios hacia `main` y la separación de `PROMPTS.md` desde el inicio para cumplir con el Plus B sin correr al final.

### Prompt #2 — Aclaración de términos visuales ("avatares") en el requerimiento
- **Objetivo:** Confirmar qué representan los "avatares" en la sección de testimonios para organizar correctamente las imágenes en `assets/img/`.
- **Técnica aplicada:** Contexto + Tarea específica.
- **Prompt exacto:**
  > "3 avatares para los testimonios en assets/img/ En cuanto a esto, que se refieren con avatares?"
- **Resumen de respuesta de la IA:** Aclaró que son las fotos de perfil o retratos de las personas en las tarjetas de testimonios, que pueden descargarse de bancos libres (Unsplash/Pexels) y luego estilizarse como círculos en CSS (`border-radius: 50%` y `object-fit: cover`).
- **Qué conservé o cambié y por qué:** Conservé la convención de nombrar los archivos de forma descriptiva en `assets/img/` para mantener el código limpio y legible.

### Prompt #3 — Validación de imágenes de retrato para los avatares de testimonios
- **Objetivo:** Verificar si tres fotografías descargadas de Unsplash son adecuadas como avatares para la sección de testimonios de Valhalla.
- **Técnica aplicada:** Contexto + Tarea visual sobre archivos adjuntos.
- **Prompt exacto:**
  > "Estas fotos se pueden usar para los avatares?" *(Adjuntos: `joseph-gonzalez-iFgRcqHznqg-unsplash.jpg`, `christopher-campbell-rDEOVtE7vOs-unsplash.jpg`, `vicky-hladynets-C8Ta0gwPbQg-unsplash.jpg`)*
- **Resumen de respuesta de la IA:** Confirmó que las tres imágenes son retratos válidos de uso libre para avatares, señaló la correspondencia de género con los nombres oficiales de los testimonios (Amelia Ortiz, Jacobo Restrepo y Mariana Quintero) y recomendó renombrarlas, optimizar su peso y aplicar `border-radius: 50%` junto con `object-fit: cover` en CSS.
- **Qué conservé o cambié y por qué:** Conservé la recomendación de usar nombres descriptivos en `assets/img/` y ajustar el encuadre en CSS para evitar distorsiones en pantallas móviles y de escritorio.