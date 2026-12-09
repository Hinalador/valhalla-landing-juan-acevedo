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
- **Estado:** Completado (estructura base preparada para commit en `feat/semantic-html`)
- **Rama:** `feat/semantic-html`
- **Cambios realizados:**
  - Estructura base de `index.html` con etiquetas semánticas (`header`, `nav`, `main`, `section`, `article`, `footer`), jerarquía de encabezados (`h1` a `h3`) y textos oficiales de Valhalla.
  - Vinculación de la tipografía `Inter` (pesos 400, 500, 600 y 700) vía Google Fonts y hoja de estilos `css/styles.css`.
  - Interacciones planificadas sin JavaScript mediante `<input type="checkbox">` + `<label>` en navegación, `<details>`/`<summary>` en preguntas frecuentes y anclas `#testimonial-1` a `#testimonial-3` en testimonios.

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

### Prompt #4 — Selección de íconos SVG para cada sección de la landing
- **Objetivo:** Elegir íconos coherentes con el diseño de referencia y las restricciones de la prueba (SVG libres como Lucide o Heroicons, sin JS) para las distintas secciones de Valhalla.
- **Técnica aplicada:** Contexto + Restricciones + Tarea específica.
- **Prompt exacto:**
  > "ya tengo los avatares, me faltarían los icons, que icons recomiendas que use?"
- **Resumen de respuesta de la IA:** Recomendó íconos de Lucide o Heroicons acordes con cada bloque (servicios, signo `+` en FAQ, menú móvil y retorno arriba), recordando usar `aria-hidden="true"` en íconos decorativos, `currentColor` para controlar el color desde CSS y respetar la regla de usar 3 indicadores (`#testimonial-1` a `#testimonial-3`) en testimonios en lugar de flechas con JS.
- **Qué conservé o cambié y por qué:** Conservé la elección de íconos limpios de trazo uniforme y el uso de `aria-hidden="true"` en íconos decorativos para reforzar la accesibilidad exigida en la rúbrica.

### Prompt #5 — Intento de usar Tailwind para todo el proyecto vs. restricción del core CSS
- **Objetivo:** Consultar cómo instalar Tailwind en el proyecto desde la terminal/editor para maquetar todo el sitio.
- **Técnica aplicada:** Contexto visual (captura de VS Code y terminal) + Tarea.
- **Prompt exacto:**
  > "Así va el proyecto, quiero hacerlo todo con tailwind. dame las lineas para instalarlo aqui mismo" *(Adjunto: captura de pantalla del entorno en VS Code)*
- **Resumen de respuesta de la IA:** Indicó que no se permite `npm` ni usar Tailwind para todo el sitio, ya que el CSS del *core* debe ser CSS vanilla propio (variables, Flexbox y Grid) y Tailwind v3 (`https://cdn.tailwindcss.com/3.4.17`) solo se permite por CDN y con `preflight` desactivado para la sección `#pricing` del Plus A.
- **Qué conservé o cambié y por qué:** Conservé la regla de mantener `css/styles.css` en CSS vanilla para el *core* y reservar Tailwind v3 CDN únicamente para el Plus A, evitando penalizaciones en la rúbrica de CSS y restricciones técnicas.

### Prompt #6 — Estrategia de carga de íconos y avance al Paso 2 (HTML semántico)
- **Objetivo:** Definir el flujo de descarga puntual de íconos desde Flaticon y obtener la estructura HTML5 semántica para el Paso 2 en la rama `feat/semantic-html`.
- **Técnica aplicada:** Contexto + Restricciones + Tarea específica.
- **Prompt exacto:**
  > "Ok perfecto, entonces aun no voy a instalar nada, voy a ir paso por paso. https://www.flaticon.com/icon-fonts-most-downloaded?weight=bold&type=uicon Tengo la siguiente página para sacar mis iconos, no voy a bajarme todos, a medida de que vaya necesitando me avisas y los voy buscando y descargando de la página. Dime cual es el siguiente paso luego de tener los 3 avatares"
- **Resumen de respuesta de la IA:** Indicó avanzar al Paso 2 (HTML5 semántico y accesible) en la rama `feat/semantic-html`, explicó las decisiones de estructura sin JavaScript y entregó el esqueleto completo de `index.html` con los textos oficiales de Valhalla y la tipografía Inter.
- **Qué conservé o cambié y por qué:** Conservé la descarga bajo demanda de íconos desde Flaticon para evitar archivos no utilizados y mantuve el esqueleto HTML libre de JavaScript y frameworks en el núcleo.