---
materia: Frontend
tipo: taller
fecha: 2026-12-04
entrega: 2026-12-11
tags: [frontend, taller, parcial-final]
---

# Taller práctico · Entrega del parcial final

**Programación IV · Frontend · UNIAJC · 4 de diciembre de 2026**
Por pareja. Se trabaja toda la clase. **Entrega: antes de la clase del 11 de diciembre**, por la tarea de Teams.

## Objetivo

Dejar el proyecto **terminado, en la rama `main` y publicado desde la rama `gh-pages`**.

## Qué se revisa

Solo dos cosas:

| Qué | Dónde |
|---|---|
| El código | La rama **`main`** de su repositorio |
| El sitio | La página publicada desde la rama **`gh-pages`**: `https://frontend-programacion-iv-uniajc.github.io/SU-REPOSITORIO/` |

Lo que esté en otra rama, en su computador o en un enlace distinto **no se revisa**. Si una pantalla funciona en `npm run dev` pero no en la página publicada, no está entregada.

## El ejemplo

El repositorio de SaborU quedó como debe quedar el de ustedes. Ábranlo al lado y compárenlo con el suyo:

- Código: https://github.com/Frontend-programacion-IV-UNIAJC/frontend-programacion-iv-crear-repo-group-10
- Sitio: https://frontend-programacion-iv-uniajc.github.io/frontend-programacion-iv-crear-repo-group-10/

Su proyecto tiene otro tema y otra API. **Copien la estructura, no el contenido.**

## Plan de la clase

| Bloque | Qué se hace | Listo cuando |
|---|---|---|
| 1 | Marcar en la Parte 2 lo que falta y repartir tareas | Cada integrante tiene una tarea |
| 2 | Borrar la carpeta `.github` y revisar la publicación | `npm run deploy` termina en `Published` |
| 3 | Formulario de contacto, página 404 y botón Guardar | Funcionan en la página publicada |
| 4 | Accesibilidad y rendimiento | Lighthouse sin avisos rojos |
| 5 | README y evidencias | El README sigue la Parte 5 |
| 6 | Clon en carpeta nueva y publicar | El sitio publicado muestra lo último de `main` |

**Cada integrante debe tener commits propios.** Antes de empezar:

```bash
git switch main
git pull
```

---

## Parte 1 · Cómo debe quedar el repositorio

```text
su-repositorio/
├── README.md                  completo (Parte 5)
├── .gitignore                 node_modules, dist y .astro
├── astro.config.mjs           site y base con el nombre del repositorio
├── package.json               scripts: dev, build, preview y deploy
├── package-lock.json
├── tsconfig.json
├── docs/
│   ├── README.md              índice de la documentación
│   ├── 01-briefing/
│   ├── 02-acta-cierre/
│   ├── 03-wireframe/
│   ├── 04-mockup/
│   ├── 05-prototipo/
│   ├── 06-guia-interfaz/
│   └── evidencias/
│       ├── README.md
│       ├── capturas/          cada pantalla en escritorio y en móvil
│       └── lighthouse/        un informe por página
├── public/
│   ├── .nojekyll              sin este archivo el sitio sale sin estilos
│   ├── favicon.svg
│   └── img/
└── src/
    ├── components/
    │   ├── catalogo/          Card, CardGrid, BarraDeBusqueda, Filtros, Paginacion
    │   ├── layout/            Header, Footer
    │   └── ui/                Boton, Etiqueta, Estado, Esqueleto
    ├── data/                  datos de prueba, por si la API no responde
    ├── layouts/Layout.astro
    ├── pages/
    │   ├── index.astro
    │   ├── catalogo.astro
    │   ├── catalogo/[id].astro
    │   ├── favoritos.astro
    │   ├── contacto.astro
    │   ├── acerca-de.astro
    │   └── 404.astro
    ├── scripts/               el JavaScript que comparten varias páginas
    ├── services/api.js        pide y adapta los datos de la API
    └── styles/                variables.css y global.css
```

**No debe estar:** la carpeta `.github`, `node_modules`, `dist`, ni el README que trae Astro por defecto ("Astro Starter Kit").

---

## Parte 2 · Lo que se evalúa

Marquen lo que ya tienen. Lo que quede sin marcar es su trabajo de hoy.

### Pantallas

- [ ] **Inicio**: dice qué es el sitio y lleva al catálogo.
- [ ] **Catálogo**: la lista con datos reales de su API.
- [ ] **Detalle**: una página por elemento, con `getStaticPaths`.
- [ ] **Favoritos**: muestra lo guardado en este navegador.
- [ ] **Contacto**: formulario validado con JavaScript.
- [ ] **Acerca de**: el problema, las decisiones y los créditos de la API.
- [ ] **404**: página propia con un enlace para volver.
- [ ] El menú marca la página en la que se está.

### Datos de la API

- [ ] Los datos se piden en `src/services/api.js`, al construir el sitio.
- [ ] Una función adapta los datos de la API a la forma de su proyecto.
- [ ] Si la API falla, el sitio se construye con los datos de prueba.
- [ ] Las imágenes y los textos son los de la API, no de ejemplo.

### JavaScript en el navegador

- [ ] Búsqueda por texto, sin importar tildes ni mayúsculas.
- [ ] Filtros, y se pueden combinar con la búsqueda.
- [ ] Paginación o "ver más".
- [ ] Un conteo que dice cuántos resultados hay.
- [ ] Guardar en favoritos con `localStorage`, desde el catálogo **y** desde el detalle.
- [ ] Formulario que valida cada campo, escribe el error debajo y lleva el foco al primero que está mal.

### Estados

- [ ] **Sin resultados**: cuando la búsqueda no encuentra nada.
- [ ] **Vacío**: Favoritos sin nada guardado.
- [ ] **Error**: qué ve la persona si algo falla.
- [ ] **Cargando**: el esqueleto, aunque sea en la página de estados.

### Diseño responsive

- [ ] Se usa bien desde **320 px** hasta escritorio.
- [ ] No hay barra de desplazamiento horizontal en la página. Las franjas de filtros o de menú pueden desplazarse si se hizo a propósito.
- [ ] Los colores, tipos y espacios salen de `variables.css`.
- [ ] CSS propio. Sin Bootstrap ni Tailwind.

### Accesibilidad

- [ ] `lang="es"` y un solo `h1` por página.
- [ ] Los títulos van en orden: no se salta de `h1` a `h3`.
- [ ] Enlace "Saltar al contenido".
- [ ] Todo se puede hacer con teclado y el foco se ve.
- [ ] Las imágenes tienen `alt`. Si son decoración, `alt=""`.
- [ ] Cada campo tiene su `label`. Los errores usan `aria-describedby` y `aria-invalid`.
- [ ] Los botones de guardar usan `aria-pressed`.
- [ ] Contraste suficiente: Lighthouse no marca textos con poco contraste.

### Rendimiento

- [ ] Lighthouse en modo móvil, sobre la **página publicada**: Rendimiento 85 o más en todas las páginas.
- [ ] Las imágenes tienen `width` y `height`.
- [ ] Las primeras imágenes cargan de inmediato y las demás con `loading="lazy"`.
- [ ] La página no "salta" al cargar.

### Código

- [ ] `npm run build` termina sin errores.
- [ ] `npx astro check` da **0 errores**.
- [ ] Los componentes declaran sus props con `interface Props`.
- [ ] No quedan archivos que no se usan, código comentado de pruebas ni `console.log`.

### Publicación

- [ ] El sitio se publica desde la rama **`gh-pages`** con `npm run deploy`.
- [ ] La página publicada muestra lo último de `main`.
- [ ] Todas las pantallas, imágenes y estilos funcionan en la página publicada.
- [ ] La carpeta **`.github` ya no está** en el repositorio.

### Documentación

- [ ] README completo (Parte 5).
- [ ] `docs/` con briefing, acta, wireframe, mockup, prototipo y guía de interfaz.
- [ ] `docs/evidencias/` con capturas y los informes de Lighthouse.

### GitHub

- [ ] Todo está unido en **`main`**.
- [ ] Los dos integrantes tienen commits propios, con mensajes que dicen qué cambió.

---

## Parte 3 · Código de ayuda

Es el código de SaborU. **Cambien los nombres, los textos y los campos por los de su proyecto.** Los archivos nuevos se dan completos. Los cambios en archivos que ya existen dicen qué bloque buscar.

### 3.1 Borrar la carpeta `.github`

Ya no se usa: el sitio se publica desde la rama `gh-pages`. Bórrenla para que no quede en el repositorio.

```bash
git switch main
git pull
git rm -r .github
git commit -m "chore: se quita la carpeta .github, se publica desde gh-pages"
git push
```

Si dice `did not match any files`, la carpeta no está y no hay nada que hacer.

### 3.2 Formulario de contacto

Reemplacen todo `src/pages/contacto.astro`. Revisen que `Layout` y `Boton` estén en esas rutas en su proyecto.

```astro
---
import Layout from "../layouts/Layout.astro";
import Boton from "../components/ui/Boton.astro";
---

<Layout
  titulo="Contacto — SaborU"
  descripcion="Sugiere una receta o cuentanos que te falta."
  activo="contacto"
>
  <section class="contenedor contacto">
    <p class="rotulo">Contacto</p>
    <h1>Sugiere una receta</h1>
    <p class="entrada">Cuentanos que cocinas cuando no tienes tiempo. Leemos todos los mensajes.</p>

    <!-- novalidate: los mensajes los escribimos nosotros, no el navegador -->
    <form class="formulario" id="formulario" novalidate>
      <p class="formulario__nota">Todos los campos son obligatorios.</p>

      <div class="campo">
        <label for="nombre">Nombre</label>
        <input id="nombre" name="nombre" type="text" autocomplete="name" aria-describedby="nombre-error" />
        <p class="campo__error" id="nombre-error"></p>
      </div>

      <div class="campo">
        <label for="correo">Correo</label>
        <input id="correo" name="correo" type="email" autocomplete="email" aria-describedby="correo-error" />
        <p class="campo__error" id="correo-error"></p>
      </div>

      <div class="campo">
        <label for="tipo">Que quieres hacer</label>
        <select id="tipo" name="tipo" aria-describedby="tipo-error">
          <option value="">Elige una opcion</option>
          <option value="receta">Sugerir una receta</option>
          <option value="error">Reportar un error</option>
          <option value="otro">Otra cosa</option>
        </select>
        <p class="campo__error" id="tipo-error"></p>
      </div>

      <div class="campo">
        <label for="mensaje">Mensaje</label>
        <textarea id="mensaje" name="mensaje" rows="5" aria-describedby="mensaje-ayuda mensaje-error"></textarea>
        <p class="campo__ayuda" id="mensaje-ayuda">Minimo 20 caracteres. Llevas <span id="contador">0</span>.</p>
        <p class="campo__error" id="mensaje-error"></p>
      </div>

      <Boton tipo="submit" tamano="grande">Enviar sugerencia</Boton>
    </form>

    <!-- role="status": el lector de pantalla lee el mensaje cuando aparece -->
    <div class="exito" id="exito" role="status" tabindex="-1" hidden>
      <h2>Gracias, <span id="exito-nombre"></span></h2>
      <p>Recibimos tu sugerencia. Si hace falta, te escribimos al correo que dejaste.</p>
      <Boton variante="secundario" id="otra">Enviar otra</Boton>
    </div>
  </section>
</Layout>

<script>
  // 1. Elementos
  const formulario = document.querySelector<HTMLFormElement>("#formulario")!;
  const exito = document.querySelector<HTMLDivElement>("#exito")!;
  const mensaje = document.querySelector<HTMLTextAreaElement>("#mensaje")!;
  const contador = document.querySelector<HTMLSpanElement>("#contador")!;

  // 2. Las reglas: cada una devuelve el texto del error, o "" si esta bien
  type Datos = Record<string, string>;
  const reglas: Record<string, (valor: string) => string> = {
    nombre: (v) => (v.length < 2 ? "Escribe tu nombre (minimo 2 letras)." : ""),
    correo: (v) => (/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(v) ? "" : "Escribe un correo valido, como ana@correo.com."),
    tipo: (v) => (v ? "" : "Elige que quieres hacer."),
    mensaje: (v) => (v.length < 20 ? `El mensaje necesita al menos 20 caracteres (llevas ${v.length}).` : ""),
  };

  // 3. Mostrar u ocultar el error de un campo
  function marcar(nombre: string, error: string) {
    const campo = formulario.elements.namedItem(nombre) as HTMLInputElement;
    const texto = document.querySelector<HTMLParagraphElement>(`#${nombre}-error`)!;
    texto.textContent = error;
    campo.setAttribute("aria-invalid", String(error !== ""));
  }

  function validar(datos: Datos) {
    const conError: string[] = [];
    for (const nombre of Object.keys(reglas)) {
      const error = reglas[nombre](datos[nombre] ?? "");
      marcar(nombre, error);
      if (error) conError.push(nombre);
    }
    return conError;
  }

  function leer(): Datos {
    const datos: Datos = {};
    new FormData(formulario).forEach((valor, nombre) => {
      datos[nombre] = String(valor).trim();
    });
    return datos;
  }

  // 4. Enviar: si hay errores, el foco va al primero
  formulario.addEventListener("submit", (evento) => {
    evento.preventDefault();
    const datos = leer();
    const conError = validar(datos);
    if (conError.length > 0) {
      (formulario.elements.namedItem(conError[0]) as HTMLElement).focus();
      return;
    }
    // Sitio estatico: no hay servidor que reciba el mensaje. Se confirma en pantalla.
    document.querySelector("#exito-nombre")!.textContent = datos.nombre;
    formulario.reset();
    contador.textContent = "0";
    formulario.hidden = true;
    exito.hidden = false;
    exito.focus();
  });

  // 5. Al corregir un campo con error, el mensaje se actualiza mientras escribe
  formulario.addEventListener("input", (evento) => {
    // Puede ser un input, el select o el textarea: los tres tienen name y value
    const campo = evento.target as HTMLInputElement | HTMLSelectElement | HTMLTextAreaElement;
    if (campo === mensaje) contador.textContent = String(mensaje.value.trim().length);
    if (campo.getAttribute("aria-invalid") === "true") {
      marcar(campo.name, reglas[campo.name](campo.value.trim()));
    }
  });

  // 6. Volver al formulario
  document.querySelector("#otra")!.addEventListener("click", () => {
    exito.hidden = true;
    formulario.hidden = false;
    document.querySelector<HTMLInputElement>("#nombre")!.focus();
  });
</script>

<style>
  .contacto {
    max-width: 44rem;
  }

  .entrada {
    max-width: var(--ancho-lectura);
    color: var(--color-texto-suave);
  }

  .formulario,
  .exito {
    margin-top: var(--esp-5);
    padding: var(--esp-5) var(--esp-4);
    background: var(--color-fondo);
    border: 1px solid var(--color-borde);
    border-radius: var(--radio-m);
  }

  .formulario {
    display: grid;
    gap: var(--esp-4);
  }

  .formulario__nota {
    margin: 0;
    color: var(--color-texto-suave);
    font-size: var(--texto-s);
  }

  .campo {
    display: grid;
    gap: var(--esp-1);
  }

  .campo label {
    font-weight: 600;
  }

  .campo input,
  .campo select,
  .campo textarea {
    width: 100%;
    min-height: 44px;
    padding: var(--esp-2) var(--esp-3);
    border: 1px solid var(--color-borde-fuerte);
    border-radius: var(--radio-s);
    background: var(--color-fondo);
    color: var(--color-texto);
    font: inherit;
  }

  .campo textarea {
    resize: vertical;
  }

  .campo [aria-invalid="true"] {
    border: 2px solid var(--color-error);
    background: var(--color-error-suave);
  }

  .campo__ayuda {
    margin: 0;
    color: var(--color-texto-suave);
    font-size: var(--texto-s);
  }

  .campo__error {
    margin: 0;
    color: var(--color-error);
    font-size: var(--texto-s);
    font-weight: 600;
  }

  .campo__error:empty {
    display: none;
  }

  .exito {
    border-color: var(--color-exito);
    background: var(--color-exito-suave);
  }

  .exito h2 {
    margin-top: 0;
    color: var(--color-exito);
  }
</style>
```

| Parte | Por qué |
|---|---|
| `novalidate` | Apaga los globos del navegador. Los mensajes son los nuestros, en español y debajo del campo |
| `aria-describedby` | El lector de pantalla lee el error cuando la persona llega al campo |
| `aria-invalid` | Marca el campo con error. El CSS lo pinta con `[aria-invalid="true"]` |
| `role="status"` y `focus()` | El mensaje de éxito se anuncia y el foco no queda en un formulario escondido |
| `reglas` | Para agregar un campo: su HTML con `name`, su `<p id="...-error">` y una línea en `reglas` |

Si su `Boton` no acepta `tipo` o `id`, ábranlo y revisen cómo se llaman sus props. En SaborU el `Boton` pasa `id` al `<button>` y `tipo` a su `type`.

**Pruébenlo así:** enviar vacío (salen cuatro errores y el foco va a Nombre), corregir el nombre (su error se borra mientras escriben), llenar todo bien (sale "Gracias") y "Enviar otra".

### 3.3 Página 404

Archivo nuevo, `src/pages/404.astro`. GitHub Pages la muestra cuando la dirección no existe.

```astro
---
// 404.astro
// GitHub Pages muestra esta pagina cuando la direccion no existe.
import Layout from "../layouts/Layout.astro";
import Estado from "../components/ui/Estado.astro";
import Boton from "../components/ui/Boton.astro";

const base = import.meta.env.BASE_URL;
---

<Layout titulo="Pagina no encontrada — SaborU" descripcion="Esta pagina no existe." activo="">
  <div class="contenedor">
    <h1 class="solo-lectores">Pagina no encontrada</h1>
    <Estado tipo="vacio" titulo="Esta pagina no existe" mensaje="Puede que la direccion este mal escrita o que la receta ya no este.">
      <Boton href={`${base}catalogo`}>Ir al catalogo</Boton>
    </Estado>
  </div>
</Layout>
```

Pruébenla en la página publicada con una dirección inventada: `.../SU-REPOSITORIO/no-existe`.

### 3.4 Botón Guardar en el detalle

El corazón del catálogo ya guarda. Falta que el botón del detalle use **el mismo** `favoritos.js`.

En `src/pages/catalogo/[id].astro`, busquen el botón de guardar y agréguenle `data-id`:

```astro
<button class="detalle__guardar" type="button" aria-pressed="false" data-id={receta.id}>
```

Justo **antes** de `<style>`, agreguen este bloque:

```astro
<script>
  // El mismo cajon de favoritos que usan las tarjetas del catalogo.
  import { leerFavoritos, alternarFavorito } from "../../scripts/favoritos.js";

  const boton = document.querySelector<HTMLButtonElement>(".detalle__guardar")!;
  const id = boton.dataset.id ?? "";

  function pintar(guardada: boolean) {
    boton.setAttribute("aria-pressed", String(guardada));
    boton.lastChild!.textContent = guardada ? " Guardada" : " Guardar";
  }

  pintar(leerFavoritos().includes(id));
  boton.addEventListener("click", () => pintar(alternarFavorito(id)));
</script>
```

Y dentro de `<style>`, debajo de la regla `.detalle__guardar { ... }`:

```css
  .detalle__guardar[aria-pressed="true"] {
    border-color: var(--color-marca);
    background: var(--color-marca-suave);
    color: var(--color-marca-oscuro);
  }
```

`boton.lastChild` es el texto que va después del ícono. Si su botón no tiene ícono, usen `boton.textContent`.

**Pruébenlo así:** Guardar → recargar → sigue en "Guardada" → abrir Favoritos → ahí está.

### 3.5 Las primeras imágenes no esperan

Lighthouse avisa *"Largest Contentful Paint image was lazily loaded"*: la imagen más grande de la pantalla está esperando. Las que se ven al abrir deben cargar de inmediato.

En `src/components/catalogo/Card.astro`, en el frontmatter, cambien la línea que lee las props por estas:

```ts
interface Props {
  receta: Receta;
  prioridad?: boolean;
}

// prioridad: las primeras tarjetas se ven al abrir, asi que no esperan (loading="eager").
const { receta, prioridad = false } = Astro.props;
```

Si arriba no está, agreguen el import del tipo: `import type { Receta } from "../../services/api.js";`.

En la `<img>` de la tarjeta, cambien `loading="lazy"` por:

```astro
loading={prioridad ? "eager" : "lazy"}
```

En `src/components/catalogo/CardGrid.astro`, dentro del `map`, cambien `<Card receta={receta} />` por:

```astro
<Card receta={receta} prioridad={i < Math.min(3, mostrar)} />
```

Si su `map` no tiene la `i`, agréguenla: `recetas.map((receta, i) => (`.

### 3.6 Títulos en orden

Lighthouse avisa *"Heading elements are not in a sequentially-descending order"* cuando después del `h1` viene el `h3` de las tarjetas. Falta un `h2`. Si en la pantalla no se quiere ver, se deja solo para lectores de pantalla.

En `src/pages/catalogo.astro` y en `src/pages/favoritos.astro`, justo **antes** de `<CardGrid ... />`:

```astro
<h2 class="solo-lectores">Recetas</h2>
```

Si no tienen la clase `solo-lectores`, agréguenla a `global.css`:

```css
.solo-lectores {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
}
```

### 3.7 Favoritos sin salto

Si Favoritos empieza vacío y el JavaScript muestra después el mensaje de "todavía no guardas", la página salta (Lighthouse lo llama *Cumulative Layout Shift*). Que el mensaje esté visible desde el principio y que el JavaScript lo esconda si hay favoritos.

En `src/pages/favoritos.astro`, busquen el bloque del estado vacío y quítenle `hidden`:

```astro
<div id="sin-favoritos">
```

El script no cambia: ya hace `sinFavoritos.hidden = visibles > 0;`.

### 3.8 Revisar los tipos

Desde la carpeta del proyecto:

```bash
npx astro check
```

Debe terminar en `0 errors`. Si es la primera vez, pregunta si instala `@astrojs/check` y `typescript`: respondan que sí.

| Error | Arreglo |
|---|---|
| `Parameter 'x' implicitly has an 'any' type` en un componente | Falta `interface Props { ... }` en su frontmatter |
| `Object is possibly 'null'` en un `<script>` | El elemento puede no existir. Si están seguros de que existe, `!` al final del `querySelector` |
| `Property 'value' does not exist on type 'Element'` | Digan qué es: `document.querySelector<HTMLInputElement>("#nombre")` |

---

## Parte 4 · Publicar desde la rama `gh-pages`

`main` tiene el código. `gh-pages` tiene **solo el sitio construido**, y es la que GitHub muestra.

### Lo que debe tener el proyecto

**`public/.nojekyll`**: archivo vacío. Si no está, créenlo (en PowerShell):

```powershell
New-Item public/.nojekyll -ItemType File
```

**`astro.config.mjs`**: `base` es el nombre exacto de su repositorio, entre barras.

```js
export default defineConfig({
  site: "https://frontend-programacion-iv-uniajc.github.io",
  base: "/SU-REPOSITORIO/",
});
```

**`package.json`**: el paquete `gh-pages` y el script `deploy`.

```bash
npm install -D gh-pages
```

```json
"scripts": {
  "dev": "astro dev",
  "build": "astro build",
  "preview": "astro preview",
  "astro": "astro",
  "deploy": "astro build && gh-pages -d dist --dotfiles -m \"deploy: sitio construido\""
}
```

### Publicar

Siempre desde `main` y con lo último:

```bash
git switch main
git pull
npm install
npm run deploy
```

Debe terminar con `Published`.

### Configurar Pages (una sola vez)

1. En GitHub: **Settings → Pages**.
2. **Source:** Deploy from a branch.
3. **Branch:** `gh-pages` y `/(root)`. **Save**.
4. Esperar un par de minutos y abrir `https://frontend-programacion-iv-uniajc.github.io/SU-REPOSITORIO/`.

Cada vez que cambien algo en `main`, vuelvan a correr `npm run deploy`. **El sitio no se actualiza solo.**

### Si algo sale mal

| Qué pasa | Por qué | Arreglo |
|---|---|---|
| El sitio muestra el README o "Hola Mundo" | Pages apunta a `main` | Cambiarlo a `gh-pages` en Settings → Pages |
| El sitio sale sin estilos | Falta `public/.nojekyll` o `--dotfiles` | Agregarlos y volver a publicar |
| La portada abre pero `/catalogo` da 404 | `base` no es el nombre del repositorio, o falta `${base}` en un enlace | Corregir `base` y los `href` |
| Las imágenes de `public/` no cargan | La ruta empieza con `/img/...` | Usar `` `${base}img/...` `` |
| `Filename too long` | La carpeta está muy adentro | En PowerShell: `$env:CACHE_DIR = "$env:TEMP\ghp"; npm run deploy` |
| `gh-pages: command not found` o no lo reconoce | Falta instalarlo en esta rama | `npm install` en `main` |
| El sitio publicado no tiene lo último | Se publicó desde otra rama, o antes del `git pull` | `git switch main`, `git pull`, `npm run deploy` |

---

## Parte 5 · Formato de entrega

### El README debe tener

Borren el README que trae Astro. El de SaborU sirve de modelo.

1. Nombre del proyecto y qué problema resuelve.
2. **Enlace al sitio publicado**, arriba, donde se vea.
3. Una captura del sitio.
4. Integrantes, con su usuario de GitHub y qué hizo cada uno.
5. Las pantallas: ruta y qué hace cada una.
6. La API: cuál es, qué datos se toman y qué pasa si no responde.
7. Qué hace el JavaScript en el navegador.
8. Cómo correrlo: `git clone`, `npm install`, `npm run dev`.
9. Cómo se publica: `npm run deploy`, la rama `gh-pages`, `base` y `.nojekyll`.
10. Estructura de carpetas.
11. Accesibilidad: qué se hizo.
12. Rendimiento: la tabla de Lighthouse por página.
13. Decisiones de diseño y por qué.
14. Créditos.

### Evidencias

En `docs/evidencias/`:

- `capturas/`: cada pantalla en escritorio y en móvil, y el catálogo a 320 px.
- `lighthouse/`: un informe por página. En Chrome, con la **página publicada** abierta: **F12 → Lighthouse → Mobile → Analyze page load**, y luego los tres puntos → **Save as HTML**.
- `README.md`: una tabla con las capturas y los resultados de Lighthouse.

Para la captura en móvil: **F12 → el ícono del teléfono (Ctrl+Shift+M) → elegir el ancho → los tres puntos → Capture screenshot**.

### Prueba final: carpeta nueva

Que la haga un integrante, en una carpeta donde el proyecto **no** esté:

```bash
git clone URL-DE-SU-REPOSITORIO prueba-final
cd prueba-final
npm install
npm run build
npx astro check
npm run preview
```

Si algo falla aquí y no en su computador, falta algo en `main`. Casi siempre es un archivo sin `git add` o un paquete instalado sin guardar en `package.json`.

### Cerrar la entrega

Con todo unido en `main`:

```bash
git switch main
git pull
npm run deploy
```

Abran la página publicada y recorran todas las pantallas. Lo que ven ahí es lo que se revisa.

### Qué se envía por Teams

| Dato | Ejemplo |
|---|---|
| Integrantes | Nombre completo y usuario de GitHub de cada uno |
| Repositorio | `https://github.com/Frontend-programacion-IV-UNIAJC/SU-REPOSITORIO` |
| Sitio publicado | `https://frontend-programacion-iv-uniajc.github.io/SU-REPOSITORIO/` |

Lo envía un integrante por pareja.

---

## Parte 6 · Cómo se revisa la entrega

Se revisa `main` y la página publicada desde `gh-pages`. El README tiene que bastar para entender y correr el proyecto sin preguntarles nada. El profesor va a:

- [ ] Abrir el sitio publicado en el computador y en un teléfono.
- [ ] Recorrer las seis pantallas y una dirección que no existe.
- [ ] Buscar, filtrar, paginar y buscar algo que no existe.
- [ ] Guardar desde el catálogo y desde el detalle, recargar y abrir Favoritos.
- [ ] Enviar el formulario vacío, con errores y bien.
- [ ] Recorrer el sitio solo con el teclado.
- [ ] Pasar Lighthouse en modo móvil.
- [ ] Clonar `main`, `npm install`, `npm run build` y `npx astro check`.
- [ ] Leer el README y `docs/`.
- [ ] Revisar los commits de cada integrante.

Hagan ustedes mismos estas pruebas antes de entregar.

---

## Antes de salir de clase

- [ ] La lista de la Parte 2 está marcada y cada pendiente tiene responsable.
- [ ] La carpeta `.github` ya no está en `main`.
- [ ] Cada integrante hizo al menos un commit hoy.
- [ ] Lo terminado ya está en `main` y publicado con `npm run deploy`.
- [ ] La pareja sabe qué día hará la prueba en carpeta nueva.
