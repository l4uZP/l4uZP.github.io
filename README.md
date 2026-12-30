# l4uZP.github.io

Sitio personal hecho con [Jekyll](https://jekyllrb.com/) y publicado en GitHub Pages: <https://l4uzp.github.io>

## Requisitos

| Herramienta | Para qué se usa |
|---|---|
| Git | Control de versiones |
| Ruby 3.4 con DevKit | Ejecutar Jekyll. El DevKit compila las gemas nativas en Windows |
| Node.js LTS (incluye npm) | Instalar Tailwind CSS |
| GitHub CLI (`gh`), opcional | Gestionar issues y pull requests desde la terminal |

## Preparar un equipo con Windows

1. Instala las herramientas desde PowerShell:

   ```powershell
   winget install Git.Git
   winget install RubyInstallerTeam.RubyWithDevKit.3.4
   winget install OpenJS.NodeJS.LTS
   winget install GitHub.cli
   ```

2. Cierra todas las ventanas de la terminal y del editor y vuelve a abrirlas, para que reconozcan los programas nuevos.

3. Comprueba la instalación:

   ```powershell
   ruby -v
   bundle -v
   node -v
   npm -v
   ```

4. Clona el repositorio e instala las dependencias:

   ```powershell
   git clone https://github.com/l4uZP/l4uZP.github.io.git
   cd l4uZP.github.io
   bundle install
   npm install
   ```

## Ver el sitio en local

```powershell
bundle exec jekyll serve --livereload
```

Abre <http://localhost:4000>. Para detener el servidor, pulsa `Ctrl + C`.

Los cambios en `_config.yml` no se recargan solos: hay que reiniciar el servidor.

## Estructura

| Ruta | Contenido |
|---|---|
| `_config.yml` | Configuración del sitio |
| `index.markdown`, `about.markdown`, `404.html` | Páginas |
| `_posts/` | Entradas, con nombre `AAAA-MM-DD-titulo.markdown` |
| `_site/` | Sitio generado. No se edita ni se sube a git |

## Publicar un cambio

La rama `main` está protegida: los cambios entran mediante pull request.

1. Crea un issue que describa el cambio, si no existe.
2. Crea una rama a partir de `main` actualizada:

   ```powershell
   git switch main
   git pull
   git switch -c docs/mi-cambio
   ```

3. Haz commit con el formato [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/), en inglés, y referencia el issue al final del mensaje:

   ```text
   docs: add setup guide

   Closes #N
   ```

   Usa `Refs #N` si el commit no completa el issue.

4. Sube la rama con `git push -u origin docs/mi-cambio` y abre el pull request en GitHub.

## Problemas frecuentes

- **`ruby`, `node` o `gh` no se reconocen:** cierra y vuelve a abrir la terminal y el editor.
- **PowerShell bloquea `npm` porque la ejecución de scripts está deshabilitada:** usa `npm.cmd install`.
- **`bundle install` falla al compilar una gema:** ejecuta `ridk install`, elige la opción 3 (MSYS2 y MINGW) y repite `bundle install`.
