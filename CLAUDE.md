# CLAUDE.md

Guía para Claude Code al trabajar en este repositorio.

## Qué es

Sitio personal publicado en GitHub Pages (`l4uZP.github.io`), generado con Jekyll. Usa layouts propios y Tailwind CSS v4, sin tema. El diseño de `design/design.md` está pendiente de implementar (#7): los estilos actuales son una base mínima.

## Comandos

```bash
bundle install                          # dependencias Ruby
bundle exec jekyll serve                # servidor local en http://localhost:4000
bundle exec jekyll serve --livereload   # igual, con recarga automática
bundle exec jekyll build                # genera el sitio en _site/
npm install                             # dependencias Node (Tailwind y su CLI)
npm run build:css                       # compila el CSS, minificado
npm run watch:css                       # recompila al cambiar estilos o clases
```

En desarrollo se ejecutan en paralelo `npm run watch:css` y `jekyll serve`. Para un build completo, el CSS va antes que Jekyll, que lo copia a `_site/`.

`_config.yml` no se recarga con `jekyll serve`: hay que reiniciar el servidor tras modificarlo.

No hay tests ni linter.

## Estructura

- `_config.yml`: configuración del sitio. No define `email` a propósito: `jekyll-feed` y otros plugins podrían publicarlo.
- `index.markdown` (layout `home`), `about.markdown` (layout `page`), `404.html`: páginas.
- `_posts/`: entradas, con nombre `AAAA-MM-DD-titulo.markdown` y front matter. `_config.yml` les asigna el layout `post` y la ruta `/blog/<titulo>/`. `blog.html` las lista en `/blog/`, que aún no está enlazado desde la navegación.
- `docs/`: documentos personales, ignorados por git y fuera del build. No publicarlos: el CV contiene teléfonos propios y de terceros.
- `design/`: documento de diseño (`design.md`) y boceto de la portada. Es la referencia visual para implementar el sitio; en git, pero fuera del build.
<<<<<<< Updated upstream
- `_layouts/`: `default` (base), `home`, `page` y `post` (entradas).
- `assets/img/<entrada>/`: gráficos de las entradas, en SVG. Cada uno tiene una versión `-movil`, porque el texto de un SVG se encoge con la imagen.
=======
- `_data/`: contenido del sitio (`profile`, `experience`, `education`, `skills`, `projects`, `talks`) y textos de la interfaz (`ui/es.yml`), accesibles como `site.data.*`. Los layouts todavía no lo usan (#7).
- `_layouts/`: `default` (base), `home` y `page`. Todavía no hay layout para entradas.
>>>>>>> Stashed changes
- `_css/main.css`: entrada de Tailwind, con la paleta y los archivos que se escanean (`@source`). Si se añaden carpetas con clases, hay que incluirlas ahí.
- `assets/css/main.css`: CSS generado, ignorado por git. No editar.
- `_site/`, `.jekyll-cache/`, `node_modules/`: generados, ignorados por git. No editar.

## Estado y puntos a tener en cuenta

- **Exclusiones de Jekyll.** El bloque `exclude:` de `_config.yml` deja fuera del build `node_modules/`, `package.json`, `package-lock.json`, `Gemfile`, `Gemfile.lock`, `vendor/`, `CLAUDE.md`, `README.md`, `docs/` y `design/`. `_css/` no hace falta: Jekyll ignora las carpetas que empiezan por `_`.
- **Despliegue.** `.github/workflows/pages.yml` construye el sitio con Tailwind y Jekyll 4 (Ruby 3.4) y lo publica en GitHub Pages en cada push a `main`; también se puede lanzar a mano desde la pestaña Actions. Requiere que en Settings → Pages la fuente sea "GitHub Actions". Compila el CSS con Node antes de ejecutar Jekyll.
- Entorno de desarrollo: Windows. El `Gemfile` ya incluye `tzinfo-data` y `wdm` para esa plataforma.

## Git

- **Los commits son solo del usuario.** No añadir `Co-Authored-By: Claude`, ni "Generated with Claude Code", ni ninguna otra atribución a Claude o Anthropic en mensajes de commit, descripciones de PR o cualquier otro texto publicado.
- **Conventional Commits.** Formato `<tipo>(<ámbito opcional>): <descripción>`, en inglés, en imperativo, en minúscula y sin punto final. Ejemplo: `fix(config): exclude npm files from jekyll build`.
  - Tipos: `feat` (funcionalidad o contenido nuevo), `fix` (corrección), `docs` (documentación), `style` (formato, sin cambio de comportamiento), `refactor`, `chore` (dependencias, mantenimiento), `ci` (workflows), `build` (sistema de build).
  - Los commits anteriores a esta regla no la siguen; no se reescriben.
- **Cada commit va ligado a un issue.** El mensaje termina con un pie que lo referencia:
  - `Refs #N` si el commit avanza el issue pero no lo completa.
  - `Closes #N` si lo completa (GitHub lo cierra al llegar a `main`).
  - Si no existe un issue para el cambio, se crea antes de hacer el commit.
- `main` está protegida: los cambios entran por pull request, desde una rama propia.
