# Diseño del sitio

Referencia para implementar la web (#7). El boceto interactivo está en [boceto-portada.html](boceto-portada.html): se abre directamente en el navegador.

## Objetivo

Una web personal que cuente quién es Laura Zambrano, con un blog técnico. No es un CV en formato web.

En los primeros 10 segundos debe quedar claro que:

1. Hace desarrollo backend y DevOps.
2. Le importan la privacidad, la ciberseguridad y las prácticas seguras.
3. Escribe y enseña sobre ello.

Público: equipos técnicos y personas que contratan, y lectores del blog.

## Concepto

**El nombre está vivo.** La portada muestra «LAURA» formado por células del juego de la vida de Conway. Se transforma, se puede tocar y se puede recuperar. El resto de la web usa el lenguaje de un fanzine: titulares condensados y enormes, filetes gruesos y pocos colores.

La portada llama la atención; los artículos son tranquilos y fáciles de leer.

### Comportamiento de la animación

- El nombre se ve completo al cargar y empieza a cambiar a los 4 segundos.
- Se detiene sola cada 250 generaciones.
- Botones para reproducir o pausar y para recuperar el nombre. Un clic añade células.
- Con `prefers-reduced-motion` no arranca sola.
- El texto accesible es «LAURA». Sin JavaScript se muestra el nombre como texto normal.
- JavaScript propio, sin librerías, y solo en la portada.

## Páginas

| Ruta | Contenido |
| --- | --- |
| `/` | Animación, frase, últimos artículos, lo que he construido, talleres, privacidad |
| `/blog/` | Todos los artículos, con fecha y tema |
| `/blog/<artículo>/` | Artículo |
| `/about/` | Historia, trayectoria resumida y contacto |
| `404.html` | Mismo estilo |

- Se elimina el tema `minima` y se usan layouts propios.
- Se conserva `jekyll-feed` para el blog.
- Se publica primero en español. Los textos de la interfaz van en `_data/` para poder añadir el inglés.

## Color: noche y rosa

| Token | Claro | Oscuro | Uso |
| --- | --- | --- | --- |
| `bg` | `#eff2f9` | `#10182b` | Fondo |
| `ink` | `#15203c` | `#e9edf7` | Texto, filetes y células |
| `accent` | `#a32a60` | `#f4a6c4` | Enlaces activos, controles y células nuevas |

Contraste sobre el fondo:

| Color | Claro | Oscuro |
| --- | --- | --- |
| Texto | 14,4:1 | 15,1:1 |
| Acento | 6,1:1 | 9,3:1 |

Todos superan el 4,5:1 que pide WCAG AA para texto normal.

El modo sigue la preferencia del sistema. No se añaden más colores: para destacar un bloque se invierten `bg` e `ink`. Ahí no se usa el acento sin comprobar antes su contraste.

## Tipografía

| Uso | Fuente | Ajustes |
| --- | --- | --- |
| Titulares | Archivo | Peso 900, ancho 62 %, interlineado 0,95 |
| Lectura | Newsreader | 18 px o más, interlineado 1,6, máximo 62 caracteres por línea |
| Navegación y datos | Archivo | Peso 500 a 600, ancho normal |

Las fuentes se alojan en el propio sitio en formato WOFF2. El boceto las carga de Google Fonts solo por comodidad.

## Privacidad

La web practica lo que cuenta: sin cookies, sin analítica y sin recursos de terceros. Cualquier cambio que rompa esto obliga a retirar el texto «Esta web no te sigue».

No se publican teléfonos, documentos de identidad ni datos de terceros. De los trabajos privados no se muestran código, capturas ni datos internos.

## Imágenes e iconos

- Sin foto por ahora.
- Enlaces con texto en lugar de iconos. Si hace falta alguno, SVG incluido en la página.

## Lo que he construido

Cada proyecto cuenta el problema, la aportación propia y lo aprendido.

- **Wahay:** proyecto principal. Instalador de Windows, tema claro y oscuro, cierre de Tor.
- **CoyIM:** mención breve. Mantenimiento de la integración continua.
- **Juego de la vida:** no lleva ficha; es la portada.

## Wireframes

### Móvil

```text
+--------------------------+
| Laura Zambrano           |
| Blog  Construido Talleres|
| [ L A U R A  (células) ] |
| Dar vida  Recuperar      |
|==========================|
| FRASE PRINCIPAL          |
| Presentación breve       |
|                          |
| BLOG                     |
| ARTÍCULO DESTACADO       |
|--------------------------|
| Artículo                 |
|--------------------------|
| Artículo                 |
|                          |
| LO QUE HE CONSTRUIDO     |
| Wahay                    |
| CoyIM                    |
|##########################|
|# TALLERES               #|
|# ESTA WEB NO TE SIGUE   #|
|##########################|
| Pie                      |
+--------------------------+
```

### Escritorio

```text
+----------------------------------------------------------+
| Laura Zambrano                 Blog  Construido  Talleres|
|                                                          |
| [          L   A   U   R   A      (células)            ] |
| Dar vida  Recuperar mi nombre               Generación 0 |
|==========================================================|
| FRASE PRINCIPAL                                          |
| Presentación breve                                       |
|                                                          |
| BLOG                                                     |
|==========================================================|
| ARTÍCULO DESTACADO              | Artículo               |
| Resumen                         |------------------------|
|                                 | Artículo               |
|                                 |------------------------|
|                                 | Artículo               |
|                                                          |
| LO QUE HE CONSTRUIDO                                     |
| Wahay                       CoyIM                        |
|##########################################################|
|# TALLERES                   ESTA WEB NO TE SIGUE        #|
|##########################################################|
| Pie                                                      |
+----------------------------------------------------------+
```

## Referencias

- [Henry Desroches](https://henry.codes/): titulares y voz propia.
- [Josh Comeau](https://www.joshwcomeau.com/): ambiente nocturno, con los artículos enseguida.
- [Lynn Fisher](https://lynnandtonic.com/): una sola idea y muy pocos colores.

## Pendiente

- Frase principal. «Construyo sistemas y cuido a quien los usa» es provisional.
- Textos definitivos y primeros artículos (#6). Los del boceto son ejemplos.
