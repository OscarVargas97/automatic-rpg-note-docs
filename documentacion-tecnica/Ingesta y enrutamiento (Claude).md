---
documento: "Ingesta y enrutamiento (Claude)"
area: "Ingesta y enrutamiento (Claude)"
estado: "Vigente"
ruta_en_el_repo: "core/ingestion.py, orchestrator/entities.py, orchestrator/notes.py, orchestrator/partida.py (raíz de automatic-rpg-note)"
herramientas: ["Python", "Django", "Huey", "Claude / Claude Code"]
ultima_revision: "2026-08-09"
---

# Ingesta y enrutamiento (Claude)

Implementación real de los pasos 3-4 (y parte del 5) de [[Pipeline de ingesta y
enrutamiento]] — [[Tema #9 — Procesar el resumen de partida para clasificar y enrutar
entidades al vault de campaña]]. Toma el `## Resumen` que ya escribió [[Orquestador de
transcripción]] (Tema #7) y lo clasifica en las notas de entidad de
`campaña/{personajes,lugares,facciones,objetos,hilos-narrativos}/`, siguiendo el esquema de
`Esquema del vault de campaña.md`. Código en inglés, texto de UI en español — igual que el
resto de `orchestrator/` (ver `CLAUDE.md` sección 5).

## Clasificación con Claude Code (`core/ingestion.py`)

`run_ingestion(resumen_text, existing)` invoca Claude Code scripteado (headless `claude -p`,
misma autenticación por suscripción que la sesión interactiva, sin API key) — mismo enfoque
que `core/summary.py` (Tema #7), pero **sin streaming**: usa `--output-format json` en vez de
`stream-json`, porque la salida es un único objeto JSON estructurado, no prosa que valga la
pena mostrar en vivo mientras se genera.

`--safe-mode` mantiene el `CLAUDE.md`/skills de este repo fuera de la llamada; `--tools ""`
desactiva el uso de herramientas, porque el texto se pasa completo inline y no hace falta que
Claude lea ni escriba nada — la escritura real de archivos la hace `orchestrator/entities.py`
después, con el JSON ya parseado.

**Una sola llamada, sin trocear**: a diferencia de `core.summary.stream_summary` (que sí
trocea la transcripción cruda con `chunk_transcript`, Tema #7 ronda 5), acá se manda el
`## Resumen` completo — ya es el recopilado curado, pensado como insumo para este paso, y
todavía no hay evidencia de que necesite trocearse igual que la transcripción cruda.

### El prompt

`_build_system_prompt(existing)` arma un system prompt con dos bloques generados:

- **Catálogo de existentes** (`_catalog_text`): nombre de archivo (sin extensión) de cada
  nota ya creada, por key. Sirve para que Claude reutilice el nombre exacto de una entidad ya
  creada en vez de generar un casi-duplicado con otra grafía — no hay campo de alias formal
  en el esquema todavía, así que esto es la única defensa contra duplicados por nombre.
- **Esquema de campos** (`_schema_text`, a partir de `ENTITY_FIELD_CHOICES`): los valores
  válidos de cada campo de opción fija (`tipo`, `estado`, `relacion_con_grupo`), tal como
  los define `Esquema del vault de campaña.md` — **única fuente de verdad**; no dupliques
  estos valores en otro lado sin actualizar primero ese documento (`CLAUDE.md` sección 4).

Se le pide un JSON con esta forma (sin markdown, sin explicación):

```json
{
  "entidades": [
    {
      "key": "personajes",
      "nombre": "...",
      "campos": { "...": "..." },
      "linea_historial": "...",
      "descripcion": "..."
    }
  ],
  "ambiguas": ["..."]
}
```

**Convención de `null` para "sin cambios"**: el prompt instruye a Claude a devolver `null` en
un campo cuando el texto de esta sesión no da información nueva sobre él, en vez de adivinar
un valor. Es la pieza clave que evita que actualizar una entidad existente pise un dato real
ya guardado con una suposición del tipo "Desconocido" — ver `orchestrator/entities.py` abajo
para cómo se interpreta al escribir.

### Parseo de la respuesta

`claude -p --output-format json` devuelve un sobre (`envelope`) con `result` (string, el
texto que el modelo produjo — acá, el JSON de arriba serializado como texto),
`is_error`/`usage`/`total_cost_usd`. `run_ingestion`:

1. Levanta `RuntimeError` si el proceso terminó con código distinto de 0, o si
   `envelope["is_error"]` es verdadero.
2. Parsea `envelope["result"]` como JSON — si no es JSON válido, `RuntimeError` con el texto
   crudo recortado (para diagnóstico, sin volcar un texto potencialmente enorme al log).
3. Cada entrada de `"entidades"` se descarta silenciosamente (no rompe el resto del lote) si
   le falta `key` (fuera de las cinco reconocidas) o `nombre` — `_entity_from_payload`.
4. Tokens de entrada: mismo ajuste que `core.summary._result_from_payload` — suma
   `input_tokens + cache_creation_input_tokens + cache_read_input_tokens`, porque el cacheo
   de prompts deja `input_tokens` solo engañosamente chico.

`INGESTION_TIMEOUT_SECONDS = 180` (vía `subprocess.run(..., timeout=...)`) — mismo valor que
`SUMMARY_TIMEOUT_SECONDS` en `core/summary.py`.

## Escritura en el vault (`orchestrator/entities.py`)

`ENTITY_TYPES` describe, por key, la carpeta (`campaña/<carpeta>/`), qué campos son wikilinks
de lista, qué campos son un wikilink único, el encabezado de la sección de descripción
(`## Descripción` para la mayoría, `## Qué se sabe` para Hilos narrativos — el único caso
donde el nombre difiere en `Esquema del vault de campaña.md`), el encabezado donde va la
línea de historial (`## Historial en partidas`, salvo `## Eventos ocurridos aquí` en Lugares
y `## Historial de posesión` en Objetos), y encabezados extra que un tipo lleva pero esta
implementación no rellena todavía (`## Objetivos conocidos` en Facciones, `## Preguntas
abiertas` en Hilos — quedan vacíos, como al crear la nota a mano). Los valores de los campos
de opción fija (`tipo`, `estado`, `relacion_con_grupo`) se importan de
`core.ingestion.ENTITY_FIELD_CHOICES` — una sola fuente de verdad para ambos módulos.

`list_existing_entities(vault_path)` lista los nombres de archivo (sin extensión) de cada
carpeta de entidad — es el catálogo que `core.ingestion` necesita para el prompt.

`apply_entity_action(vault_path, action, partida_link)` decide **crear vs. actualizar
comprobando el filesystem directamente** (`note_path.exists()`), nunca confiando en lo que
Claude haya declarado — así un malentendido del modelo sobre si algo "ya existe" no puede
terminar pisando una nota que no correspondía. Devuelve `(path, created: bool)`.

- **Crear** (`_new_note_text`): arma el frontmatter completo (con `_coerce_enum` cayendo al
  primer valor de la lista de opciones si Claude no dio nada usable) y el cuerpo con la
  descripción en la sección correspondiente más la primera línea de historial.
- **Actualizar** (`_update_note_text`): parsea el frontmatter existente con un parser mínimo
  de mano (`_parse_frontmatter` — split por `:` línea a línea; suficiente porque el único
  frontmatter que este código necesita leer es el que él mismo escribió antes, no cualquier
  YAML arbitrario). Un campo de opción fija con valor `null` en `campos` **no se toca**
  (`_coerce_enum` devuelve `None` y el código salta la asignación); un campo de lista se
  mergea por unión con `_WIKILINK.findall(...)` sobre el valor actual; `ultima_mencion`
  siempre se pisa con la partida actual; la línea de historial se agrega con
  `orchestrator.notes.append_to_section` (ver abajo). **`## Descripción` nunca se toca en una
  actualización** — el campo `descripcion` de la acción solo se usa al crear.

No hay dependencia nueva (`pyyaml` o similar): el frontmatter que este código escribe y lee
es siempre el suyo propio, con un formato fijo, así que un parser de mano (regex + split)
alcanza y es consistente con cómo `orchestrator/partida.py` ya maneja su frontmatter desde
Tema #7.

## Helper de secciones (`orchestrator/notes.py`)

`append_to_section(body, heading, line)` agrega una línea al final de una sección `## X`,
dejando el resto del cuerpo intacto (incluido cualquier contenido escrito a mano en otras
secciones, o después de la sección tocada). Si la sección no existe, la agrega al final en
vez de perder la línea silenciosamente — no debería pasar con una nota que este código mismo
escribió, pero es una salvaguarda barata. Compartido entre `orchestrator/entities.py`
(historial de una entidad) y `orchestrator/partida.py` (`## Entidades nuevas`/`## Entidades
actualizadas` de la Partida).

## Secciones de la Partida (`orchestrator/partida.py`)

- `read_resumen_section(partida_path)`: extrae el texto de `## Resumen` de una Partida — la
  fuente que `core.ingestion.run_ingestion` clasifica. Cadena vacía si la nota no tiene esa
  sección.
- `update_partida_entities(partida_path, created, updated)`: agrupa cada lista de `(key,
  nombre)` por key (`_grouped_wikilinks`, orden fijo Personajes → Lugares → Facciones →
  Objetos → Hilos narrativos, `ENTITY_KEY_LABELS`) y las escribe como subencabezados `### <Key>`
  dentro de `## Entidades nuevas`/`## Entidades actualizadas`, vía `append_to_section`. Un
  grupo sin entradas no aparece — la sección queda vacía si no hay nada que reportar, igual
  que la dejó `write_partida_note` (Tema #7).

## Orquestación (`orchestrator/tasks.py::process_entities`, Tema #9)

`@db_task()` de Huey, mismo patrón que `run_generate_summary` — un click en "Procesar
entidades" (`orchestrator/views.py::job_process_entities`) encola la tarea en vez de correrla
en el proceso de la request; el worker que la procesa es el mismo consumer auto-arrancado que
ya usan `transcribe_job` y `run_generate_summary` (`orchestrator/apps.py`, sin `make huey`
manual).

Flujo: lee `## Resumen` de la Partida → `run_ingestion` → por cada entidad,
`apply_entity_action` (acumulando qué se creó vs. qué se actualizó) → si hay menciones
ambiguas, se loguean en `entities_log` (**no** se escriben en `## Decisiones y cabos
sueltos` de la Partida todavía — fuera de esta implementación) → `update_partida_entities`.
Cualquier excepción en el camino marca `entities_status = "error"` con el motivo en
`entities_error_message` y en el log, sin dejar el trabajo a medio escribir en el vault (las
notas que ya se alcanzaron a crear/actualizar antes del fallo quedan como están — no hay
rollback transaccional entre archivos).

**Sin reprocesamiento**: a diferencia del resumen (que tiene "Descartar y volver a generar",
Tema #7 ronda 4), acá `job_process_entities` rechaza (400) tanto `in_progress` como `done` —
no hay forma de deshacer un procesamiento ya terminado. Ver [[Pipeline de ingesta y
enrutamiento]], sección "Qué queda fuera de esta implementación", para el resto de límites
conocidos (alias formales, cabos sueltos, cruce de referencias entre entidades del mismo
lote — este último verificado con una llamada real, no solo teórico).

## Modelo y vistas

Campos (`TranscriptionJob.entities_status`/`entities_log`/`entities_error_message`) y vistas
(`job_process_entities`) documentados en [[Orquestador de transcripción]] — ese documento
sigue siendo la referencia completa de `orchestrator/models.py` y `orchestrator/views.py`
para toda la app, incluyendo esta pieza.

## Verificado

Ver la sección "Verificado" de [[Orquestador de transcripción]] — incluye tanto la cobertura
de tests (mockeando `subprocess.run`/`run_ingestion`) como una corrida real contra
`claude -p --output-format json`, con el detalle del límite de cruce de referencias
observado en esa corrida.
