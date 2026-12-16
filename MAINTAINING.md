# Cómo mantener el sitio

Todo cambio recurrente es editar un archivo YAML y, como mucho, copiar un archivo. Nunca hace falta editar HTML. Después de cada cambio: `git pull`, edita, `git add -A`, `git commit`, `git push`; GitHub reconstruye el sitio en uno o dos minutos.

## Qué editar para cada tarea

| Tarea | Qué hacer |
|---|---|
| Nuevo CV | Copia el PDF a `files/cv/cv.pdf` (mismo nombre, sobrescribe) y pon la fecha de hoy en `cv_updated` de `_data/profile.yml`. |
| Nuevo artículo | Agrega una entrada al inicio de su grupo en `_data/papers.yml` y copia el PDF a `files/papers/<nombre-corto>.pdf`. |
| Cambio de estado de un artículo (working → forthcoming → published) | Cambia `status`; agrega `journal`, `year`, `doi`; reemplaza el PDF por el manuscrito aceptado. |
| Intereses, bio, foto, enlaces, correo | Edita `_data/profile.yml`. La foto va en `assets/img/` (cuadrada, máx. 300 KB). |
| Nuevo curso | Agrega una entrada a `_data/courses.yml`; copia `courses/_example-course/` a `courses/<slug>/`, borra la línea `published: false` y edita el encabezado. |
| Material de clase | Copia el archivo a `courses/<slug>/files/` y agrega un ítem en `materials:` del `index.md` de ese curso. Para material pesado o cambiante usa `url:` (enlace compartido de Dropbox/Drive). |
| Nuevo semestre | Agrega el período a `terms` del curso; archiva (sección con el nombre del período) o reemplaza el material anterior; ajusta `current`. |

## Esquema de `_data/profile.yml`

| Campo | Descripción |
|---|---|
| `name` | Nombre como debe aparecer. |
| `position` | Cargo. |
| `affiliation`, `affiliation_url` | Institución y su enlace. |
| `email_user`, `email_domain` | Se muestra como `usuario [at] dominio` (no es un enlace). |
| `photo` | Ruta que empieza con `/` (p. ej. `/assets/img/photo.jpg`). Borra la línea para no mostrar foto. |
| `bio` | Texto corto (admite Markdown). |
| `research_interests` | Lista de temas. |
| `cv` | Ruta del PDF (`/files/cv/cv.pdf`). |
| `cv_updated` | Fecha `AAAA-MM-DD` de la última actualización del CV. |
| `links` | Lista de `{ label, url }` (Google Scholar, RePEc, ORCID, GitHub...). |

## Esquema de `_data/papers.yml`

| Campo | Descripción |
|---|---|
| `title` | Título (entre comillas si contiene `: `). |
| `authors` | Lista de nombres, en el orden de la publicación. |
| `status` | `published`, `forthcoming`, `working`, `progress` o `policy`. |
| `year` | Año. |
| `journal` / `series` | Revista o serie (p. ej. "Borradores de Economía No. 1234"). |
| `doi` | Solo el DOI, sin `https://doi.org/`. |
| `pdf` | Archivo local (empieza con `/`, p. ej. `/files/papers/x.pdf`) o URL completa. |
| `url` | Página externa si no hay PDF. |
| `slides`, `code` | Archivo local o URL; vacío u omitido si no hay. |
| `version_note` | Texto pequeño (p. ej. "Accepted manuscript"). |
| `abstract` | Resumen (se muestra desplegable). |

Orden: los más nuevos primero dentro de cada estado.

## Esquema de `_data/courses.yml`

| Campo | Descripción |
|---|---|
| `slug` | Nombre de la carpeta `courses/<slug>/` (minúsculas y guiones). |
| `code` | Código del curso (opcional). |
| `title` | Nombre del curso. |
| `institution`, `level` | Institución y nivel (p. ej. Graduate). |
| `terms` | Lista de períodos (`["2026-II"]`). |
| `current` | `true` = "Currently teaching"; `false` u omitido = "Previously taught". |
| `description` | Una línea (opcional). |

## Esquema de `courses/<slug>/index.md`

Encabezado YAML: `title`, `course` (= `slug`) y `materials`, una lista de secciones:

```yaml
materials:
  - section: "Lecture slides"
    items:
      - { title: "Lecture 1", file: "lecture-01-solow.pdf", date: 2026-08-05, note: "opcional" }
      - { title: "Código (Dropbox)", url: "https://www.dropbox.com/..." }
      - { title: "Lecture 2", file: "lecture-02.pdf", hidden: true }   # preparado, no visible
```

Cada ítem lleva `file` (archivo en `courses/<slug>/files/`) o `url`. Opcionales: `date`, `note`, `hidden: true`. Una sección cuyos ítems están todos ocultos no se muestra. Debajo del encabezado puede ir texto libre en Markdown.

## Nombres de archivo

Minúsculas, guiones, sin espacios ni tildes: `clase-05-modelo-ramsey.pdf`, no `Clase 5 Modelo de Ramsey.pdf`. Los espacios y acentos rompen los enlaces.

## Derechos de autor y privacidad

- **Nada del repositorio es privado.** GitHub Pages no protege con contraseña, y borrar un archivo no lo borra del historial de git.
- Artículos publicados: enlaza el DOI y sube el *manuscrito aceptado*, no el PDF de la editorial, salvo que la revista lo permita (revisa la política en Sherpa Romeo).
- No subas borradores con coautores sin su visto bueno.
- No subas documentos internos o confidenciales de tu empleador.
- Material de clase: sin libros con derechos, sin diapositivas ajenas sin permiso, sin nombres, códigos, notas ni correos de estudiantes. Las soluciones de evaluaciones serían públicas.
- Sin teléfono, dirección ni documento de identidad. El correo solo en forma ofuscada.
- Archivos de más de 50 MB: no (límite duro de 100 MB); usa enlaces.

## Verificar la compilación

```
gh api repos/<usuario>/<repositorio>/pages/builds/latest --jq "{status, error: .error.message}"
```

Repite cada ~20 s hasta que `status` sea `built` (o `errored`, con el mensaje de error). Luego abre la página y comprueba el cambio.

## Errores comunes de YAML

- Un título con `: ` debe ir entre comillas: `title: "Crecimiento: una revisión"`.
- La indentación usa espacios (nunca tabulaciones), 2 por nivel, y los ítems de una lista alinean sus guiones.
- Las comillas dobles dentro de un texto entre comillas dobles se escriben `\"` o se cambian por comillas simples.
- Una fecha va como `2026-12-15` (sin comillas).
- Un valor que empieza con `/` (rutas) o contiene `#` conviene entre comillas.

## Nota: paginas de curso

En `_data/courses.yml`, agrega `page: true` a un curso solo cuando exista `courses/<slug>/index.md`; sin esa marca el curso aparece como texto sin enlace.
