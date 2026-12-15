# Noticiero

Noticiero sobre condiciones neurológicas y neuromusculares de la infancia. Hoy cubre **atrofia muscular espinal (AME/SMA)**, **Charcot-Marie-Tooth (CMT)**, **distrofia muscular LAMA2 (merosina)**, **parálisis cerebral**, **mielomeningocele y espina bífida** y **ataxias hereditarias**, y el lector elige la condición en una pestaña. Recopila, verifica y resume en español las novedades mundiales sobre medicamentos, ensayos clínicos, descubrimientos, rehabilitación, guías y cirugía (columna, cadera, pie y partes blandas).

- **Dos capas de lectura:** cada noticia tiene un resumen técnico para profesionales y una versión en lenguaje simple para familias y cuidadores.
- **Transparencia:** cada noticia indica el tipo de fuente, la certeza de la evidencia (enfoque inspirado en GRADE), el estado de verificación, los conflictos de interés y los enlaces a la fuente original (DOI, PubMed y ClinicalTrials.gov).
- **Edición semanal automática:** una tarea programada de Claude Code ejecuta el protocolo de [`CLAUDE.md`](CLAUDE.md), agrega las noticias de la semana anterior, escribe sus highlights y publica.
- **Multicondición:** está pensado para incorporar otras condiciones de salud con el mismo formato (ver `CLAUDE.md`).

## Estructura

```
condiciones/<id>.json       búsquedas y términos de cada condición (ame, cmt, lama2, pc, mmc, ataxias)
public/                     sitio estático (Cloudflare Pages)
  index.html, estilos.css, app.js
  data/condiciones.json     categorías, tipos de fuente y condiciones activas
  data/<id>/noticias.json   noticias de cada condición
  data/<id>/semanas.json    resúmenes semanales de cada condición
scripts/validar.py          validador de datos
CLAUDE.md                   protocolo editorial
```

## Ver el sitio en tu computador

```bash
python3 -m http.server 8000 --directory public
```

Luego abre <http://localhost:8000>.

## Publicación en Cloudflare

El repositorio incluye `wrangler.jsonc`, que le indica a Cloudflare que publique la carpeta `public/`.

1. En Cloudflare, ve a **Compute (Workers) → Workers & Pages → Create application → Import a repository** y elige este repositorio.
2. Nombre del proyecto: `noticierosma`. Debe coincidir con `name` en `wrangler.jsonc`.
3. Deja los valores por defecto:
   - Build command: vacío
   - Deploy command: `npx wrangler deploy`
4. Para mantenerlo privado, en el proyecto ve a **Settings → Domains & Routes** y activa **Cloudflare Access** en el dominio `workers.dev`. Luego, en **Zero Trust → Access → Applications**, deja una política que permita solo tu correo.

El sitio incluye `noindex` y `robots.txt` para que no aparezca en buscadores mientras sea privado.

## Aviso

Contenido informativo. No reemplaza la indicación del equipo de salud.
