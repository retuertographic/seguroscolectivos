# Seguros colectivos — Retuerto y Asociados

Web nicho de Retuerto y Asociados, Correduría de Seguros, centrada **exclusivamente en los seguros colectivos**.
Copia parcial de la web matriz ([retuertoyasociados.com](https://retuertoyasociados.com), repositorio `rya`):
misma estética, distribución y maquetación (mismo `assets/styles.css`, `site.js`, cabecera, menú y pie).

## Qué es propio de esta web y qué enlaza a la matriz

- **Propio**: la portada (`index.html`), orientada a los seguros colectivos, con formulario de presupuesto del CRM,
  y el **blog** (`blog/` + `_actualidad/`), con artículos solo sobre los seguros colectivos.
- **Enlaza a la matriz**: todo lo demás (elementos del menú, enlaces del pie, Conócenos, Asistencia, diccionario,
  páginas legales, versión EN…). Para no duplicar contenido, esos enlaces apuntan a `site.matriz`
  (`_config.yml`), salvo «Inicio» y «Blog», que son de esta web.

## Blog: añadir o programar artículos

- Un archivo Markdown por artículo en `_actualidad/`, con nombre `AAAA-MM-DD-slug.md` y este front matter:

  ```yaml
  ---
  title: "Título para Google | Retuerto y Asociados"
  description: "Resumen de 1-2 frases."
  date: 2027-03-05            # día de publicación
  permalink: /blog/slug/
  imagen: "col-que-es"     # foto de assets/img: <imagen>-400/800.webp y <imagen>-cab-768/1280/1920.webp
  imagen_alt: "Descripción de la foto"
  posicion: "50% 50%"         # encuadre de la foto de cabecera (opcional)
  titulo: "Título visible del artículo"
  ---
  ```
- Los artículos con fecha futura no se publican hasta su día (`future: false`): la tarea diaria
  `.github/workflows/publicar-articulos.yml` reconstruye la web cuando toca (busca la fecha de hoy en el
  campo `date` de cualquier archivo de `_actualidad/`). La portada («Lo último en nuestro Blog»),
  el blog, el sitemap, `llms.txt` y el feed RSS se actualizan solos.
- Para enlazar a otro artículo: `{% include enlace.html a="slug" t="texto" %}` (si aún no está publicado, queda como texto).
- La categoría por defecto es «Seguros colectivos» y la plantilla es `_layouts/articulo.html` (cabecera con foto,
  fecha, botones de compartir y llamada a la acción).

## Imágenes

- Fotos de stock con licencia de Magnific (Freepik), reales (no generadas con IA) y distintas de las de la web
  matriz. Todas llevan el prefijo `col-` en `assets/img/`: tarjeta 16:10 (`-400`, `-800`) y cabecera 2,4:1
  (`-cab-768`, `-cab-1280`, `-cab-1920`), en WebP.

## Calendario del blog

- 12 artículos publicados en el lanzamiento (23-12-2026) y 12 programados, uno cada 15 días
  (días 1 y 15 de cada mes, de enero a junio de 2027).

## Publicación

- GitHub Pages (Deploy from a branch) con dominio propio: https://seguroscolectivos.org/ (archivo `CNAME`).
- DNS del dominio: registros A a 185.199.108.153, 185.199.109.153, 185.199.110.153 y 185.199.111.153
  (y AAAA 2606:50c0:8000::153 … 8003::153) y CNAME `www` → `retuertographic.github.io`.
- Probar en local: `jekyll build` (Jekyll 3.10, como GitHub Pages) o `bundle exec jekyll serve` con la gema `github-pages`.
