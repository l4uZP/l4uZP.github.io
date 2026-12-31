# l4uZP.github.io

Sitio personal hecho con [Jekyll](https://jekyllrb.com/) y publicado en GitHub Pages: <https://l4uzp.github.io>

## Requisitos

| Herramienta | Para qué se usa |
|---|---|
| Git | Control de versiones |
| Ruby 3.4 con DevKit (incluye Bundler) | Ejecutar Jekyll. El DevKit compila las gemas nativas en Windows |
| Node.js LTS (incluye npm) | Instalar Tailwind CSS |
| GitHub CLI (`gh`) | Gestionar issues y pull requests desde la terminal. Opcional si usas la web de GitHub |
| Visual Studio Code, opcional | Editor |

Ruby debe ser 3.4, la misma versión que usa el despliegue en `.github/workflows/pages.yml`. No hace falta instalar Jekyll ni Tailwind por separado: se instalan con las dependencias del proyecto.

## Preparar un equipo con Windows

Completa todos los pasos antes de empezar a desarrollar.

1. Comprueba qué falta. Este comando, en PowerShell, muestra `OK` o `FALTA` para cada herramienta:

   ```powershell
   foreach ($c in 'git','ruby','bundle','node','npm','gh') {
     if (Get-Command $c -ErrorAction SilentlyContinue) { "OK     $c" } else { "FALTA  $c" }
   }
   ```

2. Instala solo lo que falte:

   ```powershell
   winget install -e --id Git.Git
   winget install -e --id RubyInstallerTeam.RubyWithDevKit.3.4
   winget install -e --id OpenJS.NodeJS.LTS
   winget install -e --id GitHub.cli
   winget install -e --id Microsoft.VisualStudioCode
   ```

3. Cierra todas las ventanas de la terminal y del editor y vuelve a abrirlas, para que reconozcan los programas nuevos. Repite el comando del paso 1: todo debe salir `OK`. Comprueba también que `ruby -v` muestra la versión 3.4.

4. Configura Git, si es un equipo nuevo, e inicia sesión en GitHub:

   ```powershell
   git config --global user.name "Tu nombre"
   git config --global user.email "tu-correo@ejemplo.com"
   gh auth login
   ```

   El correo queda visible en los commits. Para no mostrar el tuyo, usa la dirección `noreply` que ofrece GitHub en Settings → Emails.

5. Clona el repositorio, si aún no lo tienes, e instala las dependencias desde su carpeta:

   ```powershell
   git clone https://github.com/l4uZP/l4uZP.github.io.git
   cd l4uZP.github.io
   bundle install
   npm install
   ```

   `Gemfile.lock` debe incluir `x64-mingw-ucrt` (Windows) y `x86_64-linux` (GitHub Actions) en `PLATFORMS`. Si `bundle install` quita alguna, el despliegue puede fallar. Para volver a añadir Linux:

   ```powershell
   bundle lock --add-platform x86_64-linux
   ```

6. Comprueba que el sitio se genera sin errores:

   ```powershell
   npm run build:css
   bundle exec jekyll build
   ```

   Si termina con `done`, el entorno está listo.

## Ver el sitio en local

Hacen falta dos terminales. En la primera, Tailwind recompila el CSS cuando cambian los estilos o las clases:

```powershell
npm run watch:css
```

En la segunda, Jekyll sirve el sitio:

```powershell
bundle exec jekyll serve --livereload
```

Abre <http://localhost:4000>. Para detener cada proceso, pulsa `Ctrl + C` en su terminal.

Los cambios en `_config.yml` no se recargan solos: hay que reiniciar el servidor.

## Estructura

| Ruta | Contenido |
|---|---|
| `_config.yml` | Configuración del sitio |
| `index.markdown`, `about.markdown`, `404.html` | Páginas |
| `_layouts/` | Plantillas HTML |
| `_css/main.css` | Estilos y configuración de Tailwind |
| `assets/css/main.css` | CSS generado. No se edita ni se sube a git |
| `_posts/` | Entradas, con nombre `AAAA-MM-DD-titulo.markdown`. Se crea al añadir la primera |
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
- **PowerShell bloquea `npm` porque la ejecución de scripts está deshabilitada:** usa `npm.cmd` en lugar de `npm`.
- **La página sale sin estilos:** falta generar el CSS con `npm run build:css`.
- **`bundle install` falla al compilar una gema:** ejecuta `ridk install`, elige la opción 3 (MSYS2 y MINGW) y repite `bundle install`.
