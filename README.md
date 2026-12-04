# SaborU

Catálogo de recetas rápidas para quien cocina solo.

**Sitio publicado:** https://frontend-programacion-iv-uniajc.github.io/frontend-programacion-iv-crear-repo-group-10/

Programación IV · Frontend y Experiencia de Usuario · UNIAJC · 2026-2

![Catálogo de SaborU en escritorio](docs/evidencias/capturas/catalogo-escritorio.png)

## El problema

Un estudiante que vive solo necesita decidir rápido qué cocinar con lo que tiene, porque dispone de poco tiempo y poco dinero. Hoy las recetas que encuentra están en videos largos, sin una lista clara de ingredientes y pensadas para cocinas equipadas. Pierde entre 15 y 20 minutos buscando una preparación de 20.

SaborU muestra en cada ficha cuánto tarda la receta, qué tan difícil es y qué ingredientes lleva. Se puede buscar, filtrar y guardar sin crear una cuenta.

El análisis completo está en el [briefing](docs/01-briefing/briefing.md).

## Integrantes

| Nombre | Usuario de GitHub | Qué hizo |
|---|---|---|
| William Samuel Henao Gutiérrez | `wshenaoUniajc` | Repositorio de ejemplo del docente: diseño, componentes, datos y JavaScript |

> Cada equipo pone aquí a sus dos integrantes y lo que hizo cada uno. Debe coincidir con los commits.

## Pantallas

| Pantalla | Ruta | Qué hace |
|---|---|---|
| Inicio | `/` | Presenta el sitio y lleva al catálogo |
| Catálogo | `/catalogo` | Búsqueda, filtros por categoría y dificultad, paginación y corazón para guardar |
| Detalle | `/catalogo/[id]` | Ingredientes, pasos, tiempo y botón Guardar. Una página por receta |
| Favoritos | `/favoritos` | Las recetas guardadas en este navegador |
| Contacto | `/contacto` | Formulario validado con JavaScript |
| Acerca de | `/acerca-de` | Problema, decisiones de diseño, créditos y ficha técnica |
| No encontrada | cualquier otra | Página 404 con enlace al catálogo |

Hay capturas de cada pantalla en escritorio y en móvil en [`docs/evidencias`](docs/evidencias/README.md).

## Datos

Las recetas vienen de [TheMealDB](https://www.themealdb.com/api.php), una API pública y gratuita.

- Se piden **al construir el sitio** (`npm run build`), no cada vez que alguien lo abre. Por eso el sitio es estático y carga rápido.
- `src/services/api.js` traduce cada receta de la API a la forma que usa el proyecto: `id`, `nombre`, `categoria`, `area`, `imagen`, `minutos`, `dificultad`, `ingredientes`, `pasos`.
- Si la API no responde, el sitio se construye con `src/data/datos-de-prueba.js` y no se cae.
- Los minutos y la dificultad se calculan a partir del número de ingredientes y de pasos, porque la API no los trae.

## JavaScript en el navegador

Solo donde hay interacción. El resto es HTML y CSS.

| Dónde | Qué hace |
|---|---|
| Catálogo | Busca por nombre o ingrediente (sin tildes ni mayúsculas), filtra, pagina y dice cuántas hay |
| Tarjetas y detalle | Guardar y quitar de favoritos, con `aria-pressed` |
| Favoritos | Muestra solo las guardadas. Se guardan en `localStorage` con la clave `saboru:favoritos` |
| Contacto | Valida cada campo, escribe el error debajo y lleva el foco al primero que está mal |

El código compartido de favoritos está en `src/scripts/favoritos.js`.

## Cómo correrlo

Necesita [Node.js](https://nodejs.org) 22 o superior.

```sh
git clone https://github.com/Frontend-programacion-IV-UNIAJC/frontend-programacion-iv-crear-repo-group-10.git
cd frontend-programacion-iv-crear-repo-group-10
npm install
npm run dev
```

Abrir la dirección que aparece en la terminal: http://localhost:4321/frontend-programacion-iv-crear-repo-group-10/

| Comando | Qué hace |
|---|---|
| `npm run dev` | Servidor de desarrollo, se actualiza al guardar |
| `npm run build` | Construye el sitio en `dist/` |
| `npm run preview` | Sirve `dist/` para revisarlo antes de publicar |
| `npm run deploy` | Construye y publica en la rama `gh-pages` |

## Cómo se publica

El sitio se publica en GitHub Pages **desde la rama `gh-pages`**. Esa rama solo tiene el sitio ya construido. El código fuente está en `main`.

```sh
git switch main
git pull
npm install
npm run deploy
```

`npm run deploy` ejecuta `astro build` y sube la carpeta `dist/` a la rama `gh-pages` con el paquete [`gh-pages`](https://www.npmjs.com/package/gh-pages).

Se configura una sola vez en GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `gh-pages` / `(root)` → Save**.

| Pieza | Para qué sirve |
|---|---|
| `base` en `astro.config.mjs` | Debe ser `/nombre-del-repositorio/`. Sin eso los enlaces y los estilos apuntan a la raíz y fallan |
| `site` en `astro.config.mjs` | La dirección de GitHub Pages de la organización |
| `public/.nojekyll` | Evita que GitHub procese el sitio con Jekyll, que ignora la carpeta `_astro/`. Sin ese archivo el sitio sale sin estilos |
| `--dotfiles` en el script | Sube `.nojekyll`, que empieza con punto |

## Estructura

```text
├── docs/                    Briefing, acta, wireframe, mockup, prototipo, guía y evidencias
├── public/                  Se copia tal cual: favicon, imágenes y .nojekyll
├── src/
│   ├── components/
│   │   ├── catalogo/        Card, CardGrid, BarraDeBusqueda, Filtros, Paginacion
│   │   ├── layout/          Header, Footer
│   │   └── ui/              Boton, Etiqueta, Estado, Esqueleto
│   ├── data/                Datos de prueba, por si la API no responde
│   ├── layouts/             Layout.astro: la estructura que comparten todas las páginas
│   ├── pages/               Una página por archivo. catalogo/[id].astro crea el detalle
│   ├── scripts/             favoritos.js, compartido por catálogo, detalle y favoritos
│   ├── services/            api.js: pide y adapta los datos de TheMealDB
│   └── styles/              variables.css (colores, tipos, espacios) y global.css
├── astro.config.mjs
└── package.json
```

## Accesibilidad

- `lang="es"`, un solo `h1` por página y títulos en orden.
- Enlace "Saltar al contenido" como primer elemento enfocable.
- Todo se puede usar con teclado, y el foco se ve (`:focus-visible`).
- Cada campo del formulario tiene su `label`. Los errores se leen con `aria-describedby` y se marcan con `aria-invalid`.
- Los botones de guardar dicen si están activos con `aria-pressed`.
- El conteo de resultados y el mensaje de éxito usan `role="status"`: el lector de pantalla los lee cuando cambian.
- Las áreas táctiles miden al menos 44 px.
- Respeta `prefers-reduced-motion`.

## Rendimiento

Resultados de Lighthouse en modo móvil, sobre el sitio construido. Los informes completos están en [`docs/evidencias/lighthouse`](docs/evidencias/lighthouse).

| Página | Rendimiento | Accesibilidad | Buenas prácticas | SEO |
|---|---|---|---|---|
| Inicio | 100 | 100 | 100 | 100 |
| Catálogo | 99 | 100 | 100 | 100 |
| Detalle | 99 | 100 | 100 | 100 |
| Favoritos | 100 | 100 | 100 | 100 |
| Contacto | 100 | 100 | 100 | 100 |
| Acerca de | 100 | 100 | 100 | 100 |

Lo que se hizo para llegar ahí:

- Sitio estático: el HTML llega listo, sin esperar a la API.
- Las tres primeras imágenes del catálogo cargan de inmediato. Las demás, con `loading="lazy"`.
- Las imágenes tienen `width` y `height`, así la página no salta mientras cargan.
- En Favoritos el mensaje de "todavía no guardas recetas" está visible desde el principio y el JavaScript lo esconde si hay favoritos. Antes aparecía de golpe y movía la página.
- Menos de 5 kB de JavaScript en total.

## Decisiones

| Decisión | Por qué |
|---|---|
| Astro y sitio estático | Las recetas no cambian cada minuto. Pedirlas al construir hace el sitio rápido y GitHub Pages lo sirve gratis |
| CSS propio con variables | Los colores, tipos y espacios de la [guía de interfaz](docs/06-guia-interfaz/guia-de-interfaz-saboru.md) están en un solo archivo |
| Favoritos en `localStorage` | No hace falta cuenta ni servidor |
| El formulario no envía a ningún servidor | El sitio es estático. Se valida y se confirma en pantalla |
| TypeScript estricto en los `<script>` | `astro check` debe dar 0 errores |

## Documentación

Todo lo que se decidió antes del código está en [`docs/`](docs/README.md): briefing, acta de cierre, wireframe, mockup, prototipo y guía de interfaz.

## Créditos

- Recetas e imágenes: [TheMealDB](https://www.themealdb.com).
- Hecho con [Astro](https://astro.build).
