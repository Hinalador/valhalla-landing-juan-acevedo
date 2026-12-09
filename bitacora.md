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
- **Estado:** En progreso (captura móvil guardada, validaciones W3C realizadas y subidas; tomando captura de escritorio en `1440px`)
- **Rama:** `main` -> `docs/final-delivery`
- **Cambios realizados:**
  - Despliegue activo en GitHub Pages desde la rama `main`.
  - Captura móvil guardada (`assets/img/capture-mobile.png`) y validaciones HTML y CSS ejecutadas y subidas; preparando `assets/img/capture-desktop.png` en `1440px` y el PR final de documentación.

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

### Prompt #7 — CSS Vanilla Mobile-First e integración de íconos en Servicios
- **Objetivo:** Obtener el listado exacto de íconos necesarios para `#services` y generar la hoja de estilos `css/styles.css` bajo enfoque mobile-first respetando los tokens de diseño.
- **Técnica aplicada:** Contexto + Restricciones + Tarea específica.
- **Prompt exacto:**
  > "Listo pasemos al siguiente paso"
- **Resumen de respuesta de la IA:** Indicó los 3 íconos SVG puntuales a descargar para `#services` (`icon-publish.svg`, `icon-analytics.svg`, `icon-support.svg`) y entregó el código base de `css/styles.css` mobile-first con todas las variables obligatorias, estados de validación de formulario, acordeón CSS-only con `<details>` y tarjetas de testimonios.
- **Qué conservé o cambié y por qué:** Conservé la separación de variables CSS en `:root` y la resolución de interacciones sin JavaScript (`details`), ajustando las rutas locales de imágenes e íconos a la estructura de `assets/` y simplificando selectores avanzados para defender cada línea con claridad.

### Prompt #8 — Aviso de Live Server al ejecutar checkout y editar Markdown
- **Objetivo:** Identificar el origen del aviso de Live Server mostrado en VS Code tras ejecutar `git checkout -b feat/css-mobile-first` y confirmar que la rama quedó creada correctamente.
- **Técnica aplicada:** Contexto visual (captura de VS Code y terminal) + Diagnóstico de error.
- **Prompt exacto:**
  > "Me salió este aviso al pegar el chackout" *(Adjunto: captura de pantalla en VS Code con el aviso de Live Server y la terminal en `feat/css-mobile-first`)*
- **Resumen de respuesta de la IA:** Explicó que el aviso proviene de Live Server al detectar un archivo Markdown (`bitacora.md`) sin etiquetas `<head>` o `<body>`, no de Git, y confirmó que `feat/css-mobile-first` quedó activa.
- **Qué conservé o cambié y por qué:** Conservé el flujo en la rama `feat/css-mobile-first` y descarté el aviso de Live Server para continuar con la maquetación CSS sin distracciones.

### Prompt #9 — Validación de íconos SVG descargados para la sección de servicios
- **Objetivo:** Confirmar si tres íconos SVG descargados (`chart-pie-alt.svg`, `headset.svg`, `rocket-lunch.svg`) son adecuados para los bloques de la sección `#services` de Valhalla.
- **Técnica aplicada:** Contexto visual (captura de los archivos SVG) + Tarea específica.
- **Prompt exacto:**
  > "Estos 3 icons me sirven?" *(Adjunto: captura de `chart-pie-alt.svg`, `headset.svg` y `rocket-lunch.svg`)*
- **Resumen de respuesta de la IA:** Confirmó que los tres íconos SVG son aptos por su trazo limpio y fondo transparente, y propuso asignarlos a Analítica (`chart-pie-alt.svg`), Acompañamiento (`headset.svg`) y Publicación (`rocket-lunch.svg`), verificando rutas y nombres en `assets/icons/`.
- **Qué conservé o cambié y por qué:** Conservé la asignación temática de cada ícono al servicio correspondiente y mantuve el control de rutas relativas en `assets/icons/` para asegurar que carguen tanto en local como en GitHub Pages.

### Prompt #10 — Archivo index.html vacío al cambiar a feat/css-mobile-first
- **Objetivo:** Resolver por qué `index.html` apareció vacío en la rama `feat/css-mobile-first` y restaurar el código HTML5 semántico conectado con los íconos de servicios.
- **Técnica aplicada:** Contexto visual (captura de VS Code en `feat/css-mobile-first`) + Diagnóstico y restauración.
- **Prompt exacto:**
  > "En esta rama tengo el html vacío" *(Adjunto: captura de VS Code mostrando `index.html` vacío en `feat/css-mobile-first` y los 3 SVG en `assets/icons/`)*
- **Resumen de respuesta de la IA:** Explicó que la rama se creó desde `main` sin haber fusionado antes los cambios de `feat/semantic-html`, dio pasos con verificación para recuperar el archivo y entregó el `index.html` completo actualizado con los íconos `rocket-lunch.svg`, `chart-pie-alt.svg` y `headset.svg`.
- **Qué conservé o cambié y por qué:** Conservé la estructura semántica y sin JavaScript de `index.html` e integré los nombres reales de los SVG descargados en `assets/icons/`.

### Prompt #11 — Rama feat/css-mobile-first no visible aún en GitHub
- **Objetivo:** Entender por qué la rama `feat/css-mobile-first` no aparecía en la interfaz de GitHub y cuál es el orden correcto para subirla y abrir su Pull Request.
- **Técnica aplicada:** Contexto visual (captura de la vista de Pull Request en GitHub) + Diagnóstico de flujo Git.
- **Prompt exacto:**
  > "En gh aún no sale la nueva rama de mobile first" *(Adjunto: captura de GitHub en `Comparing changes` mostrando `main` y `feat/semantic-html`)*
- **Resumen de respuesta de la IA:** Explicó que GitHub solo muestra ramas empujadas al remoto, indicó fusionar primero `feat/semantic-html` en `main`, y dio los comandos para hacer commit, push de `feat/css-mobile-first` y sincronizar `origin/main` sin perder cambios.
- **Qué conservé o cambié y por qué:** Conservé el flujo de Pull Requests secuenciales hacia `main` para mantener un historial de Git ordenado y trazable como exige la rúbrica.

### Prompt #12 — Confirmación del orden de merge entre feat/semantic-html, main y feat/css-mobile-first
- **Objetivo:** Validar si el flujo correcto consiste en fusionar primero `feat/semantic-html` en `main` y luego incorporar los cambios de `main` en `feat/css-mobile-first`.
- **Técnica aplicada:** Contexto de flujo Git + Confirmación de procedimiento.
- **Prompt exacto:**
  > "Entonces los cambios de la rama semantic-html debo mergearlos a main? y luego mergear los cambios de main a la nueva rama de mobile first?"
- **Resumen de respuesta de la IA:** Confirmó que ese orden es el correcto, explicó por qué mantiene `main` limpio y actualiza `feat/css-mobile-first` con el HTML base, y entregó los comandos de `commit`, `push`, `fetch`, `merge origin/main` y `push` final.
- **Qué conservé o cambié y por qué:** Conservé el flujo de Pull Request hacia `main` antes de sincronizar la rama de estilos para evitar desfasajes de código y mantener un historial de Git claro.

### Prompt #13 — Descripción al crear el Pull Request de feat/semantic-html en GitHub
- **Objetivo:** Decidir si conviene incluir una descripción en el Pull Request de `feat/semantic-html` hacia `main` y obtener un texto breve para completarlo.
- **Técnica aplicada:** Contexto visual (captura de pantalla del formulario de PR en GitHub) + Consulta puntual.
- **Prompt exacto:**
  > "Le meto alguna descripción?" *(Adjunto: captura de GitHub en `Comparing changes` con `base: main` y `compare: feat/semantic-html`)*
- **Resumen de respuesta de la IA:** Recomendó agregar una descripción corta para dar contexto al historial de PRs, entregó pasos con verificación para crear, fusionar y sincronizar `origin/main`, y propuso un texto resumen del HTML semántico.
- **Qué conservé o cambié y por qué:** Conservé la recomendación de documentar brevemente cada PR para que el flujo de Git y GitHub refleje con claridad la evolución del proyecto.

### Prompt #14 — Textos de título y descripción para el Pull Request y verificación de ramas base/compare
- **Objetivo:** Redactar el título y la descripción del Pull Request en GitHub y verificar la dirección correcta entre `base` y `compare`.
- **Técnica aplicada:** Contexto visual (captura de pantalla de GitHub `Comparing changes`) + Tarea de redacción.
- **Prompt exacto:**
  > "Dame los textos para poner en el titulo y descripción" *(Adjunto: captura de GitHub con `base: feat/css-mobile-first` y `compare: main`)*
- **Resumen de respuesta de la IA:** Advirtió que en la captura `base` apuntaba a `feat/css-mobile-first` y `compare` a `main`, y entregó textos listos tanto para sincronizar `main` → `feat/css-mobile-first` como para integrar `feat/css-mobile-first` → `main` tras invertir las ramas.
- **Qué conservé o cambié y por qué:** Verifiqué la dirección de las ramas antes de hacer merge para asegurar que `main` reciba correctamente los avances de cada feature branch.

### Prompt #15 — Aclaración sobre subir cambios de main a la rama de mobile-first
- **Objetivo:** Confirmar cómo llevar los cambios de `main` hacia `feat/css-mobile-first` sin confundirlo con un Pull Request para integrar a `main`.
- **Técnica aplicada:** Contexto de flujo Git + Aclaración de procedimiento.
- **Prompt exacto:**
  > "Pero no se supone que los cambios de main debo subirlos a la rama de mobile first?"
- **Resumen de respuesta de la IA:** Confirmó que sí se deben llevar a `feat/css-mobile-first` cuando se busca actualizar esa rama, pero indicó hacerlo desde la terminal (`git fetch origin`, `git merge origin/main`, `git push`) en lugar de usar un PR en GitHub.
- **Qué conservé o cambié y por qué:** Conservé la sincronización local vía `git merge origin/main` para mantener `feat/css-mobile-first` alineada con `main` antes de avanzar al siguiente paso.

### Prompt #16 — Confirmación del mensaje de merge en GNU nano en la terminal
- **Objetivo:** Saber cómo guardar y cerrar el editor GNU nano que se abrió automáticamente en la terminal al ejecutar `git merge origin/main`.
- **Técnica aplicada:** Contexto visual (captura de VS Code mostrando GNU nano en `.git/MERGE_MSG`) + Diagnóstico puntual.
- **Prompt exacto:**
  > "Y ahí que?" *(Adjunto: captura de VS Code con GNU nano abierto en `.git/MERGE_MSG`)*
- **Resumen de respuesta de la IA:** Indicó que Git abrió GNU nano para confirmar el mensaje del commit de fusión y dio la secuencia exacta (`Ctrl + O`, `Enter`, `Ctrl + X`) seguida de `git push`.
- **Qué conservé o cambié y por qué:** Conservé el mensaje predeterminado del merge para mantener trazabilidad limpia en el historial de Git.

### Prompt #17 — Verificación visual del flujo de ramas y merge en GitLens
- **Objetivo:** Confirmar si el historial de ramas, merges y push mostrado en GitLens y la terminal quedó correcto tras integrar `origin/main` en `feat/css-mobile-first`.
- **Técnica aplicada:** Contexto visual (captura de VS Code con GitLens, editor y terminal) + Validación de flujo Git.
- **Prompt exacto:**
  > "Quedaría asi el flujo?" *(Adjunto: captura de VS Code mostrando el gráfico de GitLens, `index.html` y el resultado de `git merge origin/main` + `git push`)*
- **Resumen de respuesta de la IA:** Confirmó que el flujo quedó correcto con el PR integrado en `main`, el merge de `origin/main` aplicado en `feat/css-mobile-first` y el push completado, recordando verificar la coincidencia del nombre de la imagen de programación en `assets/img/`.
- **Qué conservé o cambié y por qué:** Conservé la estructura del historial por ramas y merges para cumplir con el criterio de flujo profesional de Git y GitHub.

### Prompt #18 — Ubicación de los íconos SVG en el HTML dentro de feat/pricing-tailwind
- **Objetivo:** Identificar dónde ubicar los archivos `chart-pie-alt.svg`, `headset.svg` y `rocket-lunch.svg` de `assets/icons/` dentro de `index.html`.
- **Técnica aplicada:** Contexto visual (captura de VS Code con `assets/icons/` e `index.html` en `feat/pricing-tailwind`) + Tarea específica.
- **Prompt exacto:**
  > "Aqui estan los nombres de mis icons, donde los debo agregar en el html? Empieza a tener en cuenta los prompts para agregar a mi bitacora.md" *(Adjunto: captura de VS Code mostrando `chart-pie-alt.svg`, `headset.svg` y `rocket-lunch.svg` en `assets/icons/`)*
- **Resumen de respuesta de la IA:** Indicó colocar los tres SVG dentro de la sección `#services` antes de cada `<h3>` (`rocket-lunch.svg` en Publicación, `chart-pie-alt.svg` en Analítica y `headset.svg` en Acompañamiento) y entregó el bloque HTML listo junto con la bitácora actualizada.
- **Qué conservé o cambié y por qué:** Conservé la asignación de cada ícono a su servicio correspondiente y mantuve `alt=""` con `aria-hidden="true"` por ser íconos decorativos junto al título del servicio.

### Prompt #19 — Confirmación de integración de la sección de precios en feat/pricing-tailwind
- **Objetivo:** Registrar el avance del Paso 5 tras confirmar que la sección `#pricing` con Tailwind v3 CDN quedó montada en `index.html` y avanzar hacia el cierre de la prueba.
- **Técnica aplicada:** Contexto de estado del paso + Tarea de actualización de bitácora.
- **Prompt exacto:**
  > "listo"
- **Resumen de respuesta de la IA:** Marcó el Paso 5 como listo en la bitácora, indicó los pasos finales del Paso 6 (commit/PR de `feat/pricing-tailwind`, despliegue en GitHub Pages, validación W3C y documentación en `README.md` y `PROMPTS.md`) y entregó la `bitacora.md` completa actualizada.
- **Qué conservé o cambié y por qué:** Conservé la estructura por pasos y el registro de prompts para facilitar la redacción final de `PROMPTS.md` y `README.md`.

### Prompt #20 — Verificación de la rama base al abrir el Pull Request hacia main
- **Objetivo:** Confirmar si `main` debe quedar seleccionada como rama `base` al crear el Pull Request de `feat/pricing-tailwind`.
- **Técnica aplicada:** Consulta puntual sobre flujo de Pull Request en GitHub.
- **Prompt exacto:**
  > "en cuanto a "abrir el PR hacia main" como base debo dejar main?"
- **Resumen de respuesta de la IA:** Confirmó que `base` debe ser `main` y `compare` debe ser `feat/pricing-tailwind`, explicando que así `main` recibe los cambios desarrollados en la rama feature.
- **Qué conservé o cambié y por qué:** Conservé la configuración `base: main` ← `compare: feat/pricing-tailwind` para integrar el avance del Plus A en `main` de forma ordenada.

### Prompt #21 — Redacción de README.md y PROMPTS.md para el cierre final
- **Objetivo:** Obtener los textos listos para copiar y pegar de `README.md` y `PROMPTS.md` para completar la documentación final de la prueba.
- **Técnica aplicada:** Confirmación de entrega solicitada + Tarea de documentación final.
- **Prompt exacto:**
  > ""¿Quieres que te redacte también el texto listo para copiar y pegar de README.md y PROMPTS.md para el cierre final?" Si"
- **Resumen de respuesta de la IA:** Entregó el contenido completo para copiar y pegar de `README.md` y `PROMPTS.md`, junto con la `bitacora.md` actualizada.
- **Qué conservé o cambié y por qué:** Conservé el registro detallado de decisiones, arquitectura sin JS, uso acotado de Tailwind v3 CDN y prompts para el cierre de la entrega.

### Prompt #22 — Guía de validación W3C tras publicar en GitHub Pages
- **Objetivo:** Obtener los pasos y criterios para validar el HTML y el CSS publicados en GitHub Pages con las herramientas oficiales del W3C antes del cierre final.
- **Técnica aplicada:** Contexto de despliegue completado + Consulta de validación técnica.
- **Prompt exacto:**
  > "Ya esta publicada en gh pages, necesito ayuda con la validacion"
- **Resumen de respuesta de la IA:** Indicó validar la URL pública de GitHub Pages en `validator.w3.org` para HTML5 y la URL directa de `css/styles.css` en `jigsaw.w3.org/css-validator/` para CSS, además de revisar vistas móvil/escritorio y navegación por teclado para tomar las capturas finales.
- **Qué conservé o cambié y por qué:** Conservé la validación por URI sobre el sitio desplegado y la separación de validación del `.css` propio para comprobar estándares sin interferencias del script dinámico del CDN.

### Prompt #23 — Aclaración sobre ancho o ancho y alto en la prueba móvil de 320px / 375px
- **Objetivo:** Confirmar si la medida `320px / 375px` para la captura móvil y la prueba sin scroll horizontal corresponde al ancho o a ancho y alto.
- **Técnica aplicada:** Consulta puntual sobre configuración responsive en DevTools.
- **Prompt exacto:**
  > "Prueba 320px / 375px: verifica que el botón Menú abra y cierre sin JS, que no haya scroll horizontal y toma la captura assets/img/capture-mobile.png
  >
  > Con esto te refieres a el ancho? o ancho y alto?"
- **Resumen de respuesta de la IA:** Aclaró que se refiere principalmente al ancho (`320px` o `375px`) en DevTools mientras el alto puede quedar estándar, y dio los pasos para ajustar la medida, probar el menú sin JS y guardar la captura.
- **Qué conservé o cambié y por qué:** Conservé la revisión del ancho en DevTools sin scroll horizontal para asegurar que la maquetación mobile-first se adapte bien a pantallas estrechas.

### Prompt #24 — Validación de la captura móvil en 375px antes de guardarla
- **Objetivo:** Confirmar si la captura de pantalla en `375 x 780` tomada en DevTools es válida para `assets/img/capture-mobile.png`.
- **Técnica aplicada:** Contexto visual (captura de DevTools en `375 x 780`) + Validación de entregable.
- **Prompt exacto:**
  > "Esta es la captura que debo subir?" *(Adjunto: captura de DevTools en `375 x 780` mostrando la vista móvil de Valhalla)*
- **Resumen de respuesta de la IA:** Confirmó que la captura es válida al mostrar el encabezado con el botón Menú, el hero, el formulario y el inicio de Nosotros sin scroll horizontal, recordando probar la apertura/cierre del menú sin JS y recortar la barra superior si lo desea.
- **Qué conservé o cambié y por qué:** Conservé la comprobación visual en `375px` para respaldar la maquetación mobile-first antes de pasar a la validación W3C y la captura de escritorio.

### Prompt #25 — Avance tras guardar captura móvil y completar validaciones W3C
- **Objetivo:** Registrar que la captura móvil ya fue guardada y las validaciones W3C fueron ejecutadas y subidas, pasando a la captura de escritorio.
- **Técnica aplicada:** Actualización de estado del Paso 6 + Solicitud de siguiente acción.
- **Prompt exacto:**
  > "Ya la guardé, ya hice las dos validaciones y las subí. Sigue la captura en escritorio"
- **Resumen de respuesta de la IA:** Dio los pasos para tomar y guardar la captura de escritorio en `1440px` (`assets/img/capture-desktop.png`), hacer commit/push, abrir el PR final a `main` y entregó la `bitacora.md` actualizada.
- **Qué conservé o cambié y por qué:** Conservé la secuencia de verificación visual en escritorio para completar la documentación del repositorio antes del cierre.