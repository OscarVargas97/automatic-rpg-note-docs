---
documento: "Orquestador de transcripción"
area: "Infraestructura / Despliegue"
estado: "Vigente"
ruta_en_el_repo: "orchestrator/ (app Django, raíz de automatic-rpg-note)"
herramientas: ["Python", "Django", "Huey", "htmx", "Alpine.js"]
ultima_revision: "2026-08-09"
---

# Orquestador de transcripción

Implementación real de [[Orquestador y subida de audios]] — [[Tema #4 — Orquestador y
subida de audios para transcripción]]. App Django `orchestrator`, en la raíz del repo de
código (`automatic-rpg-note`, no en `docs/`). Código en inglés, texto de la UI en español —
ver `CLAUDE.md` sección 5, "Idioma del código".

## Modelos (`orchestrator/models.py`)

| Modelo | Campos | Nota |
|---|---|---|
| `CampaignProject` | `name`, `vault_path`, `created_at` | Al guardar, llama a `ensure_vault_structure()` — crea `raws/` y `campaña/{...}/` en `vault_path` si faltan, idempotente. |
| `TranscriptionJob` | `project` (FK), `status` (`pending`/`in_progress`/`done`/`error`, mostrado como Pendiente/En curso/Listo/Error), `progress` (0-100), `speaker_count` (opcional, `null` = sin diarización), `raw_path`, `error_message`, `master_speaker` (Tema #7, opcional), `partida_path` (Tema #7, ruta de la Partida generada), `summary_input_tokens`, `summary_output_tokens`, `summary_cost_usd` (Tema #7, lo que reportó Claude Code para esa llamada — costo estimado equivalente, no una lectura real de cuánto queda de la suscripción), `summary_status` (`not_started`/`in_progress`/`done`/`error`, mostrado como Sin generar/Generando/Listo/Error — independiente de `status`, que sigue siendo el de la transcripción), `summary_log` (log de fases en texto plano, ver abajo), `summary_live_preview` (Tema #7 ronda 4, texto en vivo mientras se genera — se sobrescribe, no se acumula), `summary_error_message`, `entities_status` (Tema #9, `not_started`/`in_progress`/`done`/`error`, mostrado como Sin procesar/Procesando/Listo/Error — independiente de `summary_status`), `entities_log` (Tema #9, log de fases, mismo formato que `summary_log`), `entities_error_message`, `created_at`, `updated_at` | Una fila por subida (uno o varios audios). `detect_speakers()` lee `raw_path` y devuelve las etiquetas de hablante encontradas (vacío si no hubo diarización). `append_summary_log(mensaje)`/`append_entities_log(mensaje)` agregan una línea con timestamp al log correspondiente y guardan de inmediato. `discard_summary()` (ronda 4; Tema #9 le agregó el reseteo de `entities_status`/`entities_log`/`entities_error_message`, porque quedaban apuntando a un `partida_path` que se acaba de vaciar) resetea todos los campos de resumen (y de entidades) a su estado inicial — nunca toca el archivo de la Partida en disco. `retry()` (Tema #8) resetea `status`/`progress`/`error_message`/`raw_path` para reencolar desde cero y borra del disco el raw parcial del intento fallido, si existía. `mark_as_failed(reason)` (Tema #8) pasa un trabajo `in_progress` a `error` con el motivo dado — escape manual para un trabajo colgado, sin detección automática. |
| `UploadedAudio` | `job` (FK), `file` (FileField), `order` | `order` fija el orden de transcripción/unión de segmentos. |

## Vistas (`orchestrator/views.py`, `orchestrator/urls.py`)

| Ruta | Vista | Qué hace |
|---|---|---|
| `/` | `project_list` | Lista proyectos + form de creación. |
| `/projects/browse-folders/` | `browse_folders` | Explorador de carpetas del filesystem del servidor (parámetro `path`, por defecto `Path.home()`). Devuelve el fragmento `_folder_browser.html`: subcarpetas del path actual (oculta las que empiezan con `.`), link para subir al padre, y un botón "Usar esta carpeta" que escribe el path en el input `vault_path` vía JS inline (`hx-on:click`). No hay forma de leer una ruta absoluta real desde un `<input type="file">` del navegador por seguridad — como servidor y navegador son la misma máquina (uso local de un solo usuario), se resuelve navegando el filesystem del lado del servidor en vez de con un diálogo nativo del SO. |
| `/projects/create/` | `project_create` | Crea `CampaignProject` (POST). Dos modos, mismo endpoint (campo `mode`): `new` (cualquier ruta, crea la estructura si falta) o `existing` (la ruta debe tener ya `raws/` + `campaña/`, si no error). Rechaza `vault_path` duplicado en ambos modos. |
| `/projects/<id>/` | `project_detail` | Detalle: form de subida + lista de trabajos. |
| `/projects/<id>/jobs/create/` | `job_create` | Guarda los audios, crea `TranscriptionJob` + `UploadedAudio`, encola `transcribe_job` y devuelve el fragmento htmx de la fila del trabajo. Lee `speaker_count` del form (opcional): vacío → sin diarización; si viene, rechaza con 400 si no es un entero ≥ 2. |
| `/jobs/<id>/status/` | `job_status` | Fragmento htmx para polling (`_job_row.html`). |
| `/jobs/<id>/retry/` | `job_retry` | Tema #8. Solo si `status == "error"` (si no, 400). Llama a `job.retry()` (limpia `progress`/`error_message`/`raw_path`, borra el raw parcial del disco si existía) y vuelve a llamar a `transcribe_job(job.pk)` — al estar decorada con `@db_task()`, la encola igual que en `job_create`. Reusa los `UploadedAudio` ya guardados, no pide subir nada de nuevo. |
| `/jobs/<id>/mark-failed/` | `job_mark_failed` | Tema #8. Solo si `status == "in_progress"` (si no, 400). Llama a `job.mark_as_failed(...)` con un mensaje fijo indicando que fue manual — no hay detección automática de "colgado", ver el diseño de referencia para el porqué. Deja al trabajo en el mismo estado `error` que espera `job_retry`. |
| `/jobs/<id>/generate-summary/` | `job_generate_summary` | Tema #7. Solo si el job está `Listo`, no tiene `partida_path` todavía, y `summary_status` no es ya `in_progress` (si no, 400 en cualquiera de los tres casos). Lee `master_speaker` del form (opcional), pone `summary_status = "in_progress"` (limpiando `summary_log`/`summary_live_preview`/`summary_error_message` de un intento anterior) y llama a `run_generate_summary(job.pk, master_speaker)` — como es un `@db_task()` de Huey, llamarla la encola en vez de ejecutarla en el proceso de la request (mismo patrón que `transcribe_job`). Devuelve el fragmento `_job_row.html` ya con `summary_status = "in_progress"`. |
| `/jobs/<id>/discard-summary/` | `job_discard_summary` | Tema #7 ronda 4. Rechaza (400) si `summary_status == "in_progress"` o si `entities_status == "in_progress"` (Tema #9: evita descartar el resumen mientras el procesamiento de entidades todavía lo está leyendo) — no hay forma de cancelar el hilo que está corriendo. En cualquier otro caso llama a `job.discard_summary()` y devuelve el fragmento actualizado, que vuelve a mostrar el form de generar. |
| `/jobs/<id>/process-entities/` | `job_process_entities` | Tema #9. Solo si el job tiene `partida_path` y `entities_status` no es ya `in_progress` ni `done` (si no, 400) — a diferencia del resumen, reprocesar no está permitido en absoluto una vez que terminó, ni siquiera vía un botón de "descartar" (ver [[Pipeline de ingesta y enrutamiento]], "Qué queda fuera"). Limpia `entities_log`/`entities_error_message`, pone `entities_status = "in_progress"` y llama a `process_entities(job.pk)` — al estar decorada con `@db_task()`, la encola igual que las otras tareas de Huey. |

## Transcripción en background (`orchestrator/tasks.py`)

`transcribe_job` es un `@db_task()` de Huey (`huey.contrib.djhuey`). Por cada
`UploadedAudio` del trabajo, en orden: transcribe con `core.transcription.load_model()`
(mismo helper que usa `check_transcription`, ver abajo), acumula los segmentos con offset de
tiempo, y al final escribe un único archivo en `<vault_path>/raws/`. Actualiza `status` y
`progress` (0-100, según cuánto del audio total ya se transcribió) en cada etapa; si algo
falla, `status = "error"` con el traceback corto en `error_message`.

Si `job.speaker_count` está seteado, antes de transcribir cada audio corre
`core.diarization.diarize()` (ver [[Transcripción con Whisper local]], sección
"Diarización") y cada línea del raw antepone la etiqueta de hablante que más se solapa con
ese segmento. El import de `core.diarization` es perezoso (dentro del `if
job.speaker_count`) — los jobs sin diarización no pagan el costo de cargar PyTorch.

Requiere un segundo proceso corriendo: `make huey` (además de `make run`). Sin eso, los
trabajos quedan en `pending` indefinidamente — no hay nada que los procese.

Configuración en `config/settings.py`, sección `HUEY`: `SqliteHuey`, `immediate: False` (a
propósito — `True` ejecutaría los jobs en el mismo proceso de la request, anulando el punto
de tenerlos en background).

## Worker de Huey auto-arrancado (`orchestrator/apps.py`)

`make huey` (`manage.py run_huey`) sigue existiendo y sigue siendo una forma válida de correr
el consumer, pero ya no es necesaria: `OrchestratorConfig.ready()` arranca el consumer de
Huey (`huey.consumer.Consumer(HUEY, workers=1).run()`) en un hilo daemon dentro del propio
proceso de `runserver`, apenas Django termina de cargar la app. Antes de esto, un click en
"Generar resumen de partida" (o subir un audio) podía quedarse en "Generando" indefinidamente
si nadie había arrancado `make huey` en otra terminal, sin ninguna señal de que eso era el
problema — confuso para un caso de uso de "apretás el botón y se ejecuta".

`running_as_the_dev_server_process(argv, env)` decide si arrancar: solo si `"runserver"` está
en `sys.argv` (nunca durante `test`/`migrate`/`shell`/`makemigrations`, que también disparan
`ready()`) y, dentro de eso, solo en el proceso que de verdad va a atender requests — el hijo
que el autoreloader de Django marca con la variable de entorno `RUN_MAIN=true`, o el único
proceso que hay si se corrió con `--noreload`. Sin este filtro se arrancarían dos consumers
(uno en el proceso "vigía" del autoreloader, que nunca sirve nada, y otro en el que sí sirve).
Un flag de módulo (`_consumer_started`) evita arrancar un segundo consumer si `ready()` se
llama más de una vez en el mismo proceso.

Alcance de prototipo: esto arranca un consumer por proceso que sirve `runserver`. Un
despliegue con varios workers (gunicorn con `--workers N`) arrancaría un consumer por worker,
todos leyendo la misma cola — sin probar, no es un caso real hoy (un solo proceso local, un
solo usuario).

## `core/transcription.py` — corrección sobre lo que dejó Tema #3

Se extrajo `load_model()` de `check_transcription.py` a este módulo para no duplicar la
lógica GPU→CPU entre el comando y el task de Huey. Al reutilizarla se encontró un bug real:
`WhisperModel(device="cuda")` puede construirse sin error aunque falten librerías de cómputo
(p. ej. `libcublas.so.12`) — CTranslate2 solo las carga en el primer uso real, no al
construir el objeto. `check_transcription` (Tema #3) nunca lo detectó porque solo construye
el modelo, nunca transcribe. `load_model()` ahora fuerza una transcripción mínima (1s de
silencio, en memoria, sin archivo) dentro del mismo `try`, así que un fallo de GPU en el
primer uso real cae a CPU igual que un fallo de construcción.

## Formato del raw

Texto plano en `<vault>/raws/<fecha_UTC>_job-<id>.md`. Un encabezado `## <nombre de
archivo>` por audio de origen, seguido de sus segmentos `[inicio - fin] texto` (o `[inicio -
fin] SPEAKER_00: texto` si el job pidió diarización) con offset acumulado — ver [[Orquestador
y subida de audios]] para el razonamiento de por qué se unen segmentos en vez de concatenar
audio crudo.

## Resumen de partida por hablante máster (`core/summary.py`, `orchestrator/partida.py` — Tema #7)

`core/summary.py`:
- `available_speakers(raw_text)`: etiquetas `SPEAKER_NN` distintas en un raw, orden alfabético.
- `filter_by_speaker(raw_text, speaker)`: texto (una línea por intervención, sin timestamp ni
  etiqueta) de solo lo dicho por ese hablante.
- `stream_summary(transcript_text)` (ronda 4, reemplaza a la función `generate_summary()` de
  las rondas 2-3): generador que invoca Claude Code de forma scripteada y va devolviendo
  `SummaryEvent` a medida que la respuesta llega — `kind="thinking"` (con
  `thinking_tokens`, un conteo estimado; Claude Code **no expone el texto del razonamiento**,
  solo cuántos tokens está pensando), `kind="text_delta"` (con el fragmento de texto del
  recopilado que se está escribiendo) y, al final, exactamente un `kind="result"` con el
  `SummaryResult(text, input_tokens, output_tokens, cost_usd)` completo. Internamente usa
  `subprocess.Popen` (no `subprocess.run`, porque hace falta leer línea por línea mientras el
  proceso sigue corriendo) sobre:
  ```
  claude -p "Transcripción:\n<texto>" --system-prompt "<instrucciones>" --safe-mode
    --tools "" --no-session-persistence --output-format stream-json
    --include-partial-messages --verbose
  ```
  con `cwd` en un directorio temporal. Sin `--bare` a propósito: `--bare` exige
  `ANTHROPIC_API_KEY`/`apiKeyHelper`, y la decisión fue no usar la API directa sino la misma
  autenticación (suscripción) que la sesión interactiva de Claude Code — `--safe-mode`
  alcanza para que no cargue el `CLAUDE.md`/skills de este repo y `--tools ""` para que no
  intente usar ninguna herramienta, ya que el texto se le pasa completo inline. Un
  `threading.Timer(SUMMARY_TIMEOUT_SECONDS, proc.kill)` corta el proceso si se cuelga
  (180s); si el proceso termina con código distinto de 0, o si el evento `result` trae
  `is_error: true`, levanta `RuntimeError` con el `stderr`/motivo.

  **Cálculo de tokens de entrada, corregido en esta ronda**: `usage.input_tokens` por sí solo
  es engañoso en cuanto el cacheo de prompts entra en juego — verificado con una llamada real
  (~6000 caracteres de prompt) que reportó `input_tokens: 2` con el grueso del tamaño real en
  `cache_creation_input_tokens: 2551`. `_result_from_payload()` ahora suma `input_tokens +
  cache_creation_input_tokens + cache_read_input_tokens` para un número que sí representa el
  tamaño real de lo que se le mandó a Claude.

  El `SUMMARY_SYSTEM_PROMPT` no pide un resumen comprimido: pide una recopilación completa
  de lore (nombres propios, lugares, facciones, gremios, objetos, eventos, decisiones —
  incluidas menciones breves o de paso), limpiando solo charla de mesa que no es parte de la
  ficción (reglas, tiradas, bromas fuera de personaje) — corrección sobre la primera versión
  de esta pieza, que sí resumía a 1-2 párrafos (ver `Esquema del vault de campaña.md`, sección
  "Partidas"). Reforzado tras observar que, con una transcripción real de ~35.000 caracteres,
  el recopilado saltaba menciones menores (nombres de gremios, comentarios hechos durante un
  viaje) pese a la instrucción original — no por un límite técnico (ni de contexto ni de
  tokens de salida: el modelo soporta bastante más de lo usado), sino por el modelo aplicando
  su propio criterio editorial sobre qué es "importante" al pesar mucho material de una sola
  vez. El refuerzo del prompt es una mitigación, no una garantía por sí solo — la solución más
  robusta, partir la transcripción en tramos, se implementó (ver `chunk_transcript` abajo).

- `chunk_transcript(text, max_chars=CHUNK_MAX_CHARS)`: parte el texto en tramos de a lo sumo
  `max_chars` (8000 por defecto — punto de partida sin medir, no un óptimo calculado),
  cortando solo en saltos de línea, nunca a mitad de una intervención. Un solo tramo (el
  texto completo) si ya entra. Cada tramo se recopila por separado y se concatenan los
  resultados — sacrifica continuidad narrativa entre tramos a cambio de no perder nombres,
  que es lo que le importa a este pedido (capturar personajes, lugares y cultura del mundo
  para procesarlos después, no un relato prolijo).
- `is_partial` (parámetro de `stream_summary` y `_claude_command`): cuando hay más de un
  tramo, todos —incluido el último— se marcan como fragmento de una sesión más larga
  (`PARTIAL_CHUNK_NOTE`, agregada al system prompt) para que el modelo no agregue una frase
  de cierre/conclusión a mitad de una sesión que en realidad sigue después.

`orchestrator/partida.py`:
- `next_session_number(partidas_dir)`: escanea el frontmatter `numero_de_sesion` de las notas
  existentes en `campaña/partidas/` y devuelve el máximo + 1 (1 si la carpeta está vacía) —
  misma regla que el `id` de una tarea del vault de gestión.
- `write_partida_note(project, job, summary)`: crea `campaña/partidas/Partida <N>.md` con el
  frontmatter mínimo del esquema (`numero_de_sesion`, `fecha` de `job.created_at`, `campaña` =
  nombre del proyecto, `participantes: []` sin resolver todavía, `transcripcion_fuente` =
  `job.raw_path`) y el cuerpo con `## Resumen` (el texto generado) seguido de los encabezados
  vacíos `## Entidades nuevas`, `## Entidades actualizadas`, `## Decisiones y cabos sueltos` y
  `## Transcripción cruda` (wikilink al raw). El nombre de archivo (`Partida <N>`) es una
  decisión de esta implementación — el esquema no fija una convención de nombre para esta
  carpeta.

## Resumen en background (`orchestrator/tasks.py::run_generate_summary` — Tema #7)

**Ronda 3**: la primera versión llamaba a Claude Code directo desde la vista — bloqueaba el
request y, si se recargaba la página mientras corría, se perdía el "está generando" (vivía
solo en esa request, en ningún lado persistido). Se pasó a un `@db_task()` de Huey, mismo
patrón que `transcribe_job`, para que el estado quedara persistido.

**Ronda 4** (revertida en la ronda 5): se probó sacarlo de Huey y correrlo en un
`threading.Thread` del propio proceso de `runserver`, para no depender de `make huey`. Esto
resolvía la molestia real (un segundo comando que había que acordarse de correr) pero
tiraba también la parte buena de tener una cola aparte — así que en la ronda 5 se mantuvo
`@db_task()` y en cambio se resolvió el problema real: que el consumer arranque solo (ver
"Worker de Huey auto-arrancado" arriba). `run_generate_summary` volvió a ser un `@db_task()`
y la vista volvió a llamarlo directo (que al estar decorado, encola en vez de ejecutar).

**Ronda 5**: además del cambio de arquitectura del worker, se agregó partir la transcripción
en tramos (`chunk_transcript`) para no perder menciones menores — ver la sección de
`core/summary.py` arriba.

Flujo de `run_generate_summary(job_id, master_speaker)`:

1. `append_summary_log("Filtrando transcripción de…")`, filtra el raw, lo parte en tramos
   con `chunk_transcript()`.
2. Por cada tramo (`i`-ésimo de `N`): `append_summary_log("Generando recopilado con Claude
   Code (parte i/N)…")` si hay más de un tramo (sin el paréntesis si es uno solo), y consume
   `core.summary.stream_summary(chunk, is_partial=N>1)` evento por evento: cada `thinking`
   actualiza `job.summary_live_preview` a `"Pensando… (~N tokens)"` (con el prefijo
   `[Parte i/N]` si hay más de un tramo); cada `text_delta` acumula el texto de *ese* tramo y
   lo pone en `summary_live_preview` (sobrescribiendo, no acumulando como `summary_log`); el
   `result` de cada tramo se guarda en una lista, y sus tokens/costo se van sumando. El
   guardado de `summary_live_preview` está acotado a como máximo una vez por segundo
   (`LIVE_PREVIEW_SAVE_INTERVAL_SECONDS`) — guardar en cada token sería una escritura a
   SQLite por palabra, sin beneficio visible dado que la UI solo hace polling cada 3s.
3. `append_summary_log("Guardando en la nota de Partida…")`, une los textos de todos los
   tramos con `"\n\n"`, escribe la Partida, guarda
   `master_speaker`/`partida_path`/tokens-y-costo-totales/`summary_status = "done"` y limpia
   `summary_live_preview`. Si ningún tramo reportó tokens/costo (por ejemplo, todos con
   `None`), el campo agregado queda en `None` en vez de `0`, para no fingir un dato que no
   se tiene.
4. Si algo falla en cualquier paso (incluyendo "sin contenido de ese hablante", o que algún
   tramo termine sin emitir un evento `result`), `summary_status = "error"`, el motivo queda
   en `summary_error_message` y también se loguea con `append_summary_log`, y se limpia
   `summary_live_preview`. Un tramo que falla corta el resto — no hay reintento por tramo
   individual.

`transcribe_job` (transcripción de audio) sigue en Huey, sin cambios de código — comparte el
mismo worker auto-arrancado.

## Frontend

`templates/orchestrator/`: `base.html` (Tailwind vía CDN con paleta oscura inspirada en
shadcn/ui, htmx y Alpine.js vía CDN, sin build de Node), `projects.html`,
`project_detail.html` (incluye el campo opcional "Número de hablantes" —
`input[name=speaker_count]`, `type=number`, `min=2` — en el form de subida),
`_job_row.html` (fragmento reusado en la creación del trabajo y en el polling — hace
polling, cada 3s, si `status` es `pending`/`in_progress` **o** si `summary_status` es
`in_progress`, para cubrir tanto la transcripción como la generación del resumen. Mientras
`status` es `in_progress`, además de la barra de progreso muestra un botón "Marcar como
fallido" (`hx-confirm`, Tema #8) que llama a `job_mark_failed`. Cuando `status` es `error`,
junto al mensaje de `error_message` muestra un botón "Reintentar transcripción" (Tema #8) que
llama a `job_retry` y reencola el trabajo sin pedir volver a subir los audios. Cuando
`status` es `done`: si no hay `partida_path` y `summary_status` no está `in_progress`,
muestra el selector de hablante máster — poblado con `job.detect_speakers` más la opción
"Sin distinguir hablantes" — y el botón "Generar resumen de partida" (con
`hx-disabled-elt="find button, find select"` para no poder enviarlo dos veces mientras la
request de esta vista está en vuelo). Si `summary_status` es `in_progress`, muestra
"Generando resumen de partida…" y, si `summary_live_preview` tiene contenido, un
`<details open>` ("Ver qué está haciendo Claude Code") con ese texto en vivo — "Pensando…
(~N tokens)" o el recopilado apareciendo a medida que se escribe — más otro `<details>`
colapsado con el `summary_log` de fases más grueso. Este bloque se ve igual después de
recargar la página, porque viene del job persistido, no de una respuesta htmx efímera. Si
`summary_status` es `error`, vuelve a mostrar el form (para reintentar) más el mensaje de
`summary_error_message` y el log. Una vez hay `partida_path`, se muestra la ruta de la
Partida generada, los tokens de entrada/salida y el costo estimado si Claude Code los
reportó, y un botón "Descartar y volver a generar" (`hx-confirm` de htmx en vez de
`onsubmit`/`confirm()` porque el form ya usa `hx-post`) que llama a
`job_discard_summary`. Debajo de eso, Tema #9: si `entities_status` es `in_progress` o
`done`, un log de fases (mismo patrón `<details>` que el del resumen, sin visor en vivo — la
salida de `process_entities` es un JSON, no prosa que valga la pena mostrar streameada); en
cualquier otro caso (`not_started`/`error`), el botón "Procesar entidades" que llama a
`job_process_entities`, con el mensaje de `entities_error_message` debajo si el intento
anterior falló),
`_folder_browser.html` (explorador de carpetas, ver tabla de vistas arriba). Los
identificadores del template (nombres de variable, `id`, atributos `name` de
los campos del form) están en inglés; el texto que el usuario lee (labels, botones,
mensajes) está en español.

## Verificado

Flujo completo probado de punta a punta (modelos, `call_local()` del task, y las vistas HTTP
reales vía `Client`), repetido después del rename a inglés: crear proyecto → estructura de
vault generada → subir 2 audios → job encolado (`pending`) → procesado → raw escrito con
segmentos de ambos audios y offsets correctos → `status = "done"`. También probado:
`mode="existing"` contra una ruta sin estructura (rechaza con el mensaje correcto),
`mode="new"` crea y registra, y el rechazo de `vault_path` duplicado. También probado
`browse_folders`: listado de subcarpetas, exclusión de ocultas, link "subir" al padre desde
una subcarpeta, y fallback a `Path.home()` si el `path` pedido no existe. No probado: un
audio real de 2-3 horas (se usó un WAV de prueba corto), ni la subida por HTTP de un archivo
de cientos de MB.

**Diarización (Tema #6)**: probado con `call_local()`, un job sin `speaker_count` y otro con
`speaker_count=2` contra el mismo audio (ruido sintético, sin voz real) — ambos terminan
`status = "done"` sin excepciones, confirmando que el camino con diarización activada no
rompe el flujo existente ni cuando Silero VAD no detecta voz. También probada la vista
`job_create` real vía `Client` HTTP: sin `speaker_count` (200, sin diarización), con
`speaker_count=3` (200, job creado con diarización pedida), y rechazo correcto (400) de
`speaker_count=1` y de un valor no numérico. No probado: calidad real de separación de voces
— sigue sin haber un audio de prueba con más de un hablante (ver [[Transcripción con Whisper
local]]).

**Resumen de partida por hablante máster (Tema #7)**: probado con `core.summary` aislado —
`available_speakers`/`filter_by_speaker` (con y sin diarización), `chunk_transcript` (texto
corto queda en un solo tramo, un texto largo se parte solo en saltos de línea sin cortar
ninguna, texto vacío da `[""]`) y `stream_summary()` con `subprocess.Popen` mockeado
devolviendo líneas JSONL con la forma real observada: emite `thinking` → `text_delta` →
`text_delta` → `result` en orden, calcula bien el total de tokens de entrada sumando los tres
campos de `usage`, agrega `PARTIAL_CHUNK_NOTE` al system prompt solo si `is_partial=True`,
levanta `RuntimeError` si el evento `result` trae `is_error: true` o si el proceso termina con
código distinto de 0. La vista `job_generate_summary` se probó con `run_generate_summary`
mockeado — verifica que valida, marca `summary_status = "in_progress"` y encola con los
argumentos correctos, y que rechaza un segundo intento mientras está `in_progress` o si ya
hay `partida_path`. `run_generate_summary` (task de Huey, corrido con `.call_local()`) se
probó aparte, con `core.summary.stream_summary` mockeado devolviendo una secuencia de
`SummaryEvent` (sin invocar un `claude -p` real desde estas pruebas): filtra correctamente al
hablante elegido, genera sin filtrar cuando no se elige hablante, escribe la Partida con el
`numero_de_sesion` y el `## Resumen` esperados, guarda tokens/costo y limpia
`summary_live_preview` al terminar, deja el log de fases con las líneas esperadas
(incluyendo el rótulo "parte i/N" cuando `chunk_transcript` se mockea para forzar más de un
tramo — probado que llama a `stream_summary` una vez por tramo, con `is_partial=True` en
todos, y que concatena los textos de cada tramo con `"\n\n"` y suma sus tokens/costo), marca
error si `stream_summary` lanza una excepción o si un tramo termina sin emitir un evento
`result` (corta ahí, sin seguir con los tramos restantes), y en ambos casos limpia
`summary_live_preview` sin tocar `partida_path`. La vista `job_discard_summary` se probó
aparte: resetea todos los campos de resumen y rechaza (400) mientras `summary_status` es
`in_progress`.

**Verificado con llamadas reales a Claude Code**:
- `claude -p --output-format json` (sin streaming): el schema real trae `usage.input_tokens`
  chico (p. ej. `2`) una vez que el cacheo de prompts entra en juego, con el tamaño real del
  prompt reflejado en `usage.cache_creation_input_tokens` — confirmado el bug (el resumen del
  Trabajo #10 real guardó `summary_input_tokens = 2` con la versión sin corregir) y corregido
  sumando los tres campos.
- `claude -p --output-format stream-json --include-partial-messages --verbose`: confirmado
  que emite (entre otros) `system`/`thinking_tokens` (con `estimated_tokens`, sin texto
  legible del razonamiento — solo firma opaca en el mensaje final) y `stream_event` /
  `content_block_delta` con `delta.type == "text_delta"` y el texto real incremental. Este
  schema es la base de `core.summary.stream_summary()` y de los fixtures de
  `StreamSummaryTests`.
- Regeneración real del Trabajo #10 (proyecto "Test" de Jueguito): terminó en ~2m15s,
  `summary_status = "done"`, con un recopilado real de ~15.000 caracteres preservando
  nombres de personajes, lugares y facciones — pero en esa corrida **sobrescribió una nota de
  otra sesión real** por el bug de `next_session_number`/falta de guard en
  `write_partida_note` (ver el incidente en `docs/tareas/terminadas/`), ya corregido.
- **Worker auto-arrancado**: con el proceso manual de `make huey` detenido a propósito (`kill`
  confirmado con `ps`), se creó un trabajo real, se llamó a `/jobs/<id>/generate-summary/` vía
  HTTP contra el `runserver` real de Oscar (sin reiniciarlo a mano — se recargó solo por el
  autoreload de Django al guardar los archivos), y se esperó: el trabajo pasó a
  `summary_status = "done"` con una Partida real escrita, sin ningún consumer arrancado a
  mano — confirma que `OrchestratorConfig.ready()` efectivamente arranca el consumer dentro
  del proceso de `runserver`.

**Reintentar un trabajo que falla o queda colgado (Tema #8)**: probado vía `Client` HTTP.
`job_retry`: reencola (con `transcribe_job` mockeado, verifica que se llama con el `pk`
correcto) y resetea `status`/`progress`/`error_message`/`raw_path`, incluyendo que el archivo
del raw parcial se borra del disco de verdad; rechaza (400) un trabajo que no está en `error`,
sin encolar nada. `job_mark_failed`: pasa un trabajo `in_progress` a `error` con un mensaje no
vacío y el fragmento resultante ya muestra el botón "Reintentar transcripción"; rechaza (400)
un trabajo que no está `in_progress`, sin tocar su estado. No probado: el escenario real que
originó la tarea (un hilo de Huey genuinamente bloqueado en I/O) — ver el límite conocido en
el diseño de referencia.

**Procesar entidades desde el resumen de una partida (Tema #9)**: probado con `core.ingestion`
aislado (`subprocess.run` mockeado con la forma real de `claude -p --output-format json`),
`orchestrator.entities` (creación de nota nueva por tipo, actualización con merge de listas
por unión y con campos `null` que no pisan un valor ya guardado, decisión nuevo-vs-existente
por filesystem) y `orchestrator.partida` (`read_resumen_section`, `update_partida_entities`
agrupando por key). La vista `job_process_entities` se probó con `process_entities` mockeado
— encola con los argumentos correctos y rechaza (400) sin `partida_path`, con
`entities_status` ya `in_progress`, o ya `done`. `process_entities` (task de Huey, corrido
con `.call_local()`) se probó con `core.ingestion.run_ingestion` mockeado: crea las notas,
llena `## Entidades nuevas`/`## Entidades actualizadas` de la Partida, loguea las menciones
ambiguas, y marca error (sin tocar el vault) si `run_ingestion` falla o si la Partida no tiene
sección `## Resumen`.

**Verificado con una llamada real a Claude Code** (`claude -p --output-format json`, sin
streaming): contra un resumen ficticio de prueba, en un `runserver` real con el consumer de
Huey auto-arrancado — clasificó correctamente 5 entidades (Personaje, Lugar, Facción, Objeto,
Hilo narrativo) con sus campos y una descripción coherente con el texto, descartó
correctamente una mención de paso ("un guardia sin nombre") sin crearle nota, y las secciones
de la Partida quedaron agrupadas por key como se esperaba. Límite observado en esa misma
corrida real, no simulado: Claude no siempre cruza referencias entre entidades del mismo lote
(el Personaje creado no quedó enlazado a la Facción creada en la misma corrida, aunque el
texto los relaciona) — ver "Qué queda fuera" en el diseño de referencia.

**Todavía sin verificar**: una llamada real con más de un tramo (`chunk_transcript` produciendo
más de uno, no solo mockeado) para confirmar en la práctica que sí evita saltarse menciones
menores; y si el visor en vivo (`summary_live_preview`) se ve bien en un navegador real con
polling de 3s durante una generación larga con varios tramos — verificado solo contra el HTML
crudo y el estado en base de datos, no visualmente en un navegador.
