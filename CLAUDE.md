# CLAUDE.md

Guía para Claude Code al trabajar en este repositorio.

## Qué es

Sitio personal publicado en GitHub Pages (`l4uZP.github.io`), generado con Jekyll. El proyecto está recién iniciado: usa todavía el tema `minima` que trae `jekyll new`, con los datos propios ya configurados.

## Comandos

```bash
bundle install                          # dependencias Ruby
bundle exec jekyll serve                # servidor local en http://localhost:4000
bundle exec jekyll serve --livereload   # igual, con recarga automática
bundle exec jekyll build                # genera el sitio en _site/
npm install                             # dependencias Node (solo tailwindcss)
```

`_config.yml` no se recarga con `jekyll serve`: hay que reiniciar el servidor tras modificarlo.

No hay tests, linter ni scripts de npm definidos.

## Estructura

- `_config.yml`: configuración del sitio. No define `email` a propósito: `minima` lo publicaría en el pie de todas las páginas.
- `index.markdown` (layout `home`), `about.markdown` (layout `page`), `404.html`: páginas.
- `_posts/`: entradas, con nombre `AAAA-MM-DD-titulo.markdown` y front matter. No existe por ahora: no hay entradas.
- `docs/`: documentos personales, ignorados por git y fuera del build. No publicarlos: el CV contiene teléfonos propios y de terceros.
- `design/`: documento de diseño (`design.md`) y boceto de la portada. Es la referencia visual para implementar el sitio; en git, pero fuera del build.
- `_includes/`: vacío por ahora. Los layouts e includes vienen de la gema `minima`; para sobrescribir uno, se copia aquí (o en `_layouts/`) con el mismo nombre.
- `_site/`, `.jekyll-cache/`, `node_modules/`: generados, ignorados por git. No editar.

## Estado y puntos a tener en cuenta

- **Tailwind sin integrar.** `tailwindcss` v4 está en `devDependencies`, pero no hay CSS de entrada, ni script de build, ni está conectado a Jekyll. En v4 el CLI vive en el paquete aparte `@tailwindcss/cli` (o se usa vía `@tailwindcss/postcss`), que no está instalado.
- **Exclusiones de Jekyll.** El bloque `exclude:` de `_config.yml` deja fuera del build `node_modules/`, `package.json`, `package-lock.json`, `Gemfile`, `Gemfile.lock`, `vendor/`, `CLAUDE.md`, `README.md`, `docs/` y `design/`. Al integrar Tailwind hay que añadir ahí el CSS de entrada.
- **Despliegue.** `.github/workflows/pages.yml` construye el sitio con Jekyll 4 (Ruby 3.4) y lo publica en GitHub Pages en cada push a `main`; también se puede lanzar a mano desde la pestaña Actions. Requiere que en Settings → Pages la fuente sea "GitHub Actions". Todavía no instala Node ni compila CSS: esos pasos se añaden al integrar Tailwind.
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
- Se trabaja directamente sobre `main`.
