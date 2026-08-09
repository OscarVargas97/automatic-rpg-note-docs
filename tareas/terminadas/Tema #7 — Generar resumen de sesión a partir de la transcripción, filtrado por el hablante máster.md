---
id: "TSK-7"
titulo: "Tema #7 — Generar resumen de sesión a partir de la transcripción, filtrado por el hablante máster"
estado: "Listo"
tipo: "Feature"
disciplina: "Prompt / Ingesta con IA"
prioridad: "P1 - Alta"
hito: "Prototipo"
segmentos_a_actualizar: ["Diseño del sistema", "Documentación técnica"]
segmentos_actualizados: true
definicion_de_hecho: true
documentacion_a_actualizar: ["[[Orquestador de transcripción]]"]
diseno_de_referencia: ["[[Orquestador y subida de audios]]", "[[Pipeline de ingesta y enrutamiento]]", "[[Esquema del vault de campaña]]"]
costo_asociado: []
rama: "feature/TSK-7-tema-7-generar-resumen-de-sesion-a-parti"
responsable: ""
estimacion_dias: ""
fechas: ""
bloqueada_por: ""
---

## Problema
Hoy el pipeline se detiene en el raw de texto (con o sin diarización): no hay forma de
obtener el resumen de sesión que exige `## Resumen` en las notas de `campaña/partidas/`, y
`Pipeline de ingesta y enrutamiento.md` deja abierto cómo distinguir "dijo el máster" de
"dijo un jugador" en ese resumen — la diarización (Tema #6) solo distingue voces, no sabe
cuál es cuál.

## Resultado esperado
- En la vista de un trabajo de transcripción ya `Listo`, hay un botón que permite elegir
  cuál de los hablantes detectados es el máster (o seguir sin distinguir, si el trabajo no
  tiene diarización).
- Al confirmar, se invoca Claude Code de forma scripteada (headless, sin sesión interactiva)
  con el contenido de ese hablante — o con la transcripción completa si no hay diarización —
  y se genera un resumen de sesión con solo la información relevante para el lore de la
  campaña, tomando lo dicho por el máster como fuente de verdad.
- El resumen queda escrito en `## Resumen` de la nota de Partida correspondiente en
  `campaña/partidas/` del vault del proyecto, creándola si no existe
  (`numero_de_sesion` calculado, `transcripcion_fuente` apuntando al raw usado).
- Una vez generado el resumen de un trabajo, su botón queda deshabilitado — no se puede
  volver a generar ni duplicar el resumen desde la misma vista.
- Si el trabajo no tiene diarización, el resumen se genera igual con el texto completo, sin
  la garantía de que refleje solo lo dicho por el máster — comportamiento aceptado, no
  bloqueante.

## Decisión pendiente
- Si más adelante se necesita regenerar el resumen de un trabajo ya procesado, sin vía
  definida hoy — se asume que por ahora no existe esa opción desde la UI.
- Forma exacta de invocar Claude Code scripteado desde Django/Huey (subprocess, SDK, flags
  usados) y límite de longitud del resumen: sin definir, a criterio de quien implemente,
  documentado en `documentacion-tecnica/` al cerrar.

## Referencias
- docs/diseno-del-sistema/Orquestador y subida de audios.md
- docs/diseno-del-sistema/Pipeline de ingesta y enrutamiento.md
- docs/diseno-del-sistema/Esquema del vault de campaña.md
- docs/documentacion-tecnica/Orquestador de transcripción.md
- docs/tareas/terminadas/Tema #6 — Implementar diarización de hablantes en el pipeline de transcripción.md

Origen: conversación con Oscar, 2026-08-08. Referencia externa: "Trabajo #10", lote del 8 de
agosto de 2026 a las 02:40.

## Registro de cierre

Ejecutado en la rama `feature/TSK-7-tema-7-generar-resumen-de-sesion-a-parti`, sin commit
todavía.

Decisiones resueltas: ninguna preguntada — la propia tarea ya delegaba en la implementación
la forma exacta de invocar Claude Code, así que no había nada del lado caro de la tabla que
valiera detenerse a preguntar (0 preguntas, resultado válido).

Excepciones duras encontradas: ninguna. No se cambió el transcriptor elegido, no se promovió
ninguna pieza de diseño a Canon (`Orquestador y subida de audios.md` y `Pipeline de ingesta y
enrutamiento.md` siguen en `Borrador`), no se inventó lore sin marcar. Sí se escribió código
de implementación real — la tarea lo describe explícitamente en `## Resultado esperado`, y
dónde vive ya estaba resuelto (raíz de este repo, `CLAUDE.md` sección 2), mismo patrón que
Tema #4 y Tema #6.

Segmentos:
- Diseño del sistema → actualizado: `Orquestador y subida de audios.md` (sección nueva
  "Resumen de partida por hablante máster", con lo que queda fuera de alcance actualizado) y
  `Pipeline de ingesta y enrutamiento.md` (resuelta la duda abierta sobre "dijo el máster" vs.
  "dijo un jugador" para el paso 5, aclarando que los pasos 3-4 de detección de entidades
  siguen sin implementación).
- Documentación técnica → actualizado: `Orquestador de transcripción.md` (modelo, vista,
  módulos nuevos `core/summary.py` y `orchestrator/partida.py`, frontend, y sección de
  verificado).

Supuestos asumidos (del lado barato, no consultados):
- Nombre de archivo de la nota de Partida: `Partida <N>.md` — el esquema no fija una
  convención para esta carpeta.
- Invocación síncrona (sin Huey) del resumen: la llamada a Claude Code corre en el mismo
  request; se aceptó por simplicidad para el prototipo, con `hx-disabled-elt` evitando doble
  envío mientras corre. Si en uso real resulta muy lenta para bloquear la request, es
  candidata a moverse a Huey.
- Flags exactas de `claude -p` (`--safe-mode --tools "" --no-session-persistence`, sin
  `--bare` para no forzar autenticación por API key) y timeout de 180s.
- Sin memoria del hablante máster elegido entre trabajos del mismo proyecto — se elige cada
  vez.

Fuera de alcance (candidatos a tarea aparte con `obsidian-task`):
- Detección y creación/actualización de entidades (Personajes, Lugares, Facciones, Objetos,
  Hilos) a partir de la transcripción — el resto del Pipeline de ingesta y enrutamiento.
- Regenerar el resumen de un trabajo ya procesado.
- Verificar con una llamada real a `claude -p` (no se ejecutó desde esta sesión para no
  disparar una invocación anidada real de Claude Code) — riesgo conocido documentado en
  `Orquestador de transcripción.md`.

Verificado (real, con comandos ejecutados):
- `python manage.py check`, `makemigrations` y `migrate` sin errores
  (`orchestrator/migrations/0004_transcriptionjob_master_speaker_and_more.py`).
- Suite de tests nueva (`core/tests.py`, `orchestrator/tests.py`), 11 tests, todos en verde:
  parseo de hablantes con y sin diarización, filtro por hablante máster (confirmado que
  excluye las líneas de otros hablantes), generación sin distinguir hablantes, rechazo de un
  segundo intento sobre el mismo job, rechazo de un job no `Listo`, y manejo de una excepción
  de `generate_summary()` sin tocar `partida_path`. `generate_summary()` se mockeó en todos
  los casos — no se invocó un `claude -p` real.
- Verificación manual contra `runserver` real: creado un proyecto y trabajo de prueba en un
  directorio temporal, confirmado que la fila del trabajo `Listo` muestra el selector con las
  etiquetas de hablante detectadas más "Sin distinguir hablantes" y el botón. Proceso de
  prueba detenido y archivos temporales borrados al terminar, sin dejar basura.

Origen: implementación con Claude, 2026-08-08.

## Reapertura — ronda 2

Feedback de Oscar tras probar la primera versión, mismo día, misma rama (sin commit
todavía, así que se corrige en la misma tarea en vez de abrir una nueva):

1. No había manera clara de saber si el resumen se generó o se quedó pegado mientras
   corría — solo el botón deshabilitado, sin indicador.
2. Sería útil ver cuántos tokens o cuánto "gasta" cada resumen.
3. **El cambio importante**: el prompt estaba pidiendo un resumen comprimido (1-2
   párrafos, "para ponerse al día"), y la idea real es lo contrario — un recopilado
   completo de lore (nombres de personajes, lugares, hechos, decisiones) sin perder
   detalle, porque es el insumo para un paso posterior que va a separar eso en entidades
   (Personajes/Lugares/Facciones/Objetos/Hilos). Todavía en fase de probar el concepto, no
   se construyó ese paso de separación en esta ronda — solo se corrigió qué tipo de texto
   produce `## Resumen`.

Cambios:
- `core/summary.py`: `SUMMARY_SYSTEM_PROMPT` reescrito — de "resumen breve" a "recopilado
  completo, sin comprimir nombres/lugares/hechos, limpiando solo charla de mesa que no es
  ficción". `generate_summary()` ahora usa `--output-format json`, devuelve un dataclass
  `SummaryResult(text, input_tokens, output_tokens, cost_usd)` en vez de un `str` plano.
- `orchestrator/models.py`: campos nuevos `summary_input_tokens`, `summary_output_tokens`,
  `summary_cost_usd` en `TranscriptionJob` (migración
  `0005_transcriptionjob_summary_cost_usd_and_more.py`).
- `orchestrator/views.py`: guarda esos tres campos al generar el resumen.
- `_job_row.html`: el form ahora deshabilita botón y selector juntos
  (`hx-disabled-elt="find button, find select"`) y muestra un indicador "Generando
  resumen…" (`hx-indicator`, oculto vía la clase `htmx-indicator` de htmx hasta que la
  request está en vuelo); al terminar, junto a la ruta de la Partida se muestran los
  tokens y el costo estimado, si Claude Code los reportó.
- Vault: aclarado en `Esquema del vault de campaña.md` (sección Partidas), `Orquestador y
  subida de audios.md` y `Pipeline de ingesta y enrutamiento.md` que `## Resumen` no es un
  resumen comprimido sino un recopilado de lore — pensado como insumo para la
  detección/creación de entidades (pasos 3-4 del Pipeline), todavía sin implementar.

Excepción dura evaluada y descartada: cambiar la definición de `## Resumen` toca
`Esquema del vault de campaña.md`, pero esa nota está en `Borrador` (no `Canon`) — no
aplica la prohibición de mover Canon sin fila en el Log de decisiones, así que se editó
directo.

Supuesto nuevo (no consultado, lado barato): el schema exacto del JSON de
`--output-format json` (campos `result`, `usage.input_tokens`, `usage.output_tokens`,
`total_cost_usd`) se asumió de la documentación pública de Claude Code, no de una llamada
real — todos los `.get()` son defensivos por si algún campo falta o cambia de nombre.

Verificado en esta ronda: `check`/`makemigrations`/`migrate` sin errores; los 11 tests
existentes actualizados para el nuevo `SummaryResult` (mock), todos en verde, más
aserciones nuevas sobre `summary_input_tokens`/`summary_output_tokens`/`summary_cost_usd`;
verificación manual contra `runserver` real de una fila con tokens/costo seteados a mano
(se ve "Tokens: 980 entrada / 210 salida · costo estimado $0.0123") y de una fila `Listo`
sin procesar (se ve el indicador "Generando…" en el HTML, oculto por la clase
`htmx-indicator`, y el form deshabilita botón+selector juntos). Seguimos sin invocar un
`claude -p` real — ver riesgo conocido ya documentado arriba, ahora extendido también al
schema del JSON de salida.

Segmentos: Diseño del sistema y Documentación técnica re-actualizados con lo de arriba —
`segmentos_actualizados` se mantiene en `true`.

Origen: implementación con Claude, 2026-08-08 (ronda 2, mismo día).

## Reapertura — ronda 3

Feedback de Oscar probando en vivo (job real #10 del proyecto "Test" de Jueguito, no de
prueba) — mismo día, misma rama, sin commit todavía:

1. Al recargar la pestaña mientras el resumen se estaba generando, se perdía el "está
   generando" — porque la ronda 2 seguía llamando a `generate_summary()` en el mismo
   request (síncrono), así que ese estado nunca se guardaba en la base de datos.
2. Falta que quede "como cuando mandamos un audio" — es decir, en background con Huey, con
   el mismo patrón de persistencia/polling que ya tiene `transcribe_job`.
3. Falta indicar en qué está el "chatbot" mientras corre, en una sección de logs.
4. Seguir sabiendo tokens/uso (ya cubierto en la ronda 2, sin cambios adicionales acá).

Antes de implementar se preguntó (`AskUserQuestion`, 4 preguntas, todas respondidas con la
opción recomendada):
- Tipo de log → fases simples (no streaming real del texto de Claude Code, que hubiera
  exigido parsear `--output-format stream-json` sin verificar).
- Ubicación del log → dentro de la fila del propio trabajo, no una pestaña/página aparte.
- Tokens acumulados → no por ahora, se deja solo el dato por trabajo (ronda 2).
- Proceso → seguir ampliando TSK-7 en la misma rama, sin tarea nueva.

Cambios:
- `orchestrator/models.py`: campos nuevos en `TranscriptionJob` — `summary_status`
  (`not_started`/`in_progress`/`done`/`error`, independiente del `status` de transcripción),
  `summary_log`, `summary_error_message`; método `append_summary_log()` (línea con
  timestamp, guardada al toque). Migración
  `0006_transcriptionjob_summary_error_message_and_more.py`.
- `orchestrator/tasks.py`: `generate_summary_task` nuevo, `@db_task()` de Huey — hace el
  trabajo que antes hacía la vista (filtrar, llamar a `generate_summary()`, escribir la
  Partida, guardar tokens/costo), logueando cada fase.
- `orchestrator/views.py`: `job_generate_summary` ahora solo valida y encola
  `generate_summary_task(job.pk, master_speaker)` — ya no llama a `generate_summary()`
  directo, ya no importa `filter_by_speaker`/`generate_summary`/`write_partida_note`.
- `_job_row.html`: el polling (`hx-trigger every 3s`) ahora también se activa si
  `summary_status == "in_progress"`. Bloque `done` reestructurado en tres casos:
  `partida_path` (resultado final + tokens), `summary_status == "in_progress"` (mensaje +
  log), y el form (que ahora también se muestra en `summary_status == "error"`, junto al
  motivo y el log). Se quitó el `hx-indicator`/span "Generando…" de la ronda 2 — ya no hace
  falta, el estado persistido lo reemplaza.

Excepción dura evaluada y descartada: ninguna nueva — no se cambió el transcriptor, no se
tocó ninguna pieza `Canon`.

Segmentos: Diseño del sistema (`Orquestador y subida de audios.md`, sección "Resumen de
partida por hablante máster" actualizada para describir el background+log de fases) y
Documentación técnica (`Orquestador de transcripción.md`, tabla de modelos/vistas, sección
nueva "Resumen en background", frontend y verificado) — ambos re-actualizados,
`segmentos_actualizados` se mantiene en `true`.

Verificado en esta ronda: `check`/`makemigrations`/`migrate` sin errores; 13 tests (dos
clases nuevas — `GenerateSummaryViewTests` mockeando `generate_summary_task`,
`GenerateSummaryTaskTests` corriendo el task real con `.call_local()` y
`core.summary.generate_summary` mockeado), todos en verde. Verificación manual contra
`runserver` real, sin `make huey` corriendo a propósito: confirmado que la respuesta
inmediata al POST y una recarga de página posterior (un `curl` nuevo, no htmx) muestran
igual "Generando resumen de partida…", y que corriendo el task a mano después el log se
llena y la fila termina mostrando la ruta de la Partida + tokens. Todo el estado de prueba
(proyectos, jobs, archivos temporales, proceso de `runserver`) se limpió al terminar.

De paso quedó confirmado —sobre un job real, no de prueba, de antes de esta ronda— que
`claude -p --safe-mode --tools "" --no-session-persistence` sí funciona de punta a punta en
este entorno: generó una Partida real y coherente para el proyecto "Test". Sigue sin
verificarse una corrida real ya con `--output-format json` agregado.

Fuera de alcance (sin cambios respecto a rondas anteriores, más lo que salió en esta): log
como streaming real del texto de Claude Code (pediría `--output-format stream-json`, no
explorado); tokens/costo acumulados por proyecto; pestaña/página de logs separada de la
fila del trabajo.

Origen: implementación con Claude, 2026-08-08 (ronda 3, mismo día).

## Incidente — pérdida de datos real (mismo día, poco después de la ronda 3)

Al arrancar el worker de Huey que faltaba (ronda 3) para destrabar el Trabajo #10 real
(proyecto "Test" de Jueguito, no un proyecto de prueba), la generación en background corrió
de punta a punta con un `claude -p` real (~2m15s) y terminó **sobrescribiendo
`Partida 1.md`** — una nota real de otra sesión, no del Trabajo #10, que ya existía en ese
vault desde antes de esta conversación.

Causa: `next_session_number()` calculó `1` en vez de `2` en el momento exacto de la
escritura (con `Partida 1.md` ya presente en el directorio) — la razón puntual no se pudo
determinar con certeza (posible lectura intermedia inconsistente del directorio en la ruta
montada de OneDrive vía WSL; el mismo escaneo, repetido después a mano, sí detectó
correctamente el archivo). Pero la causa raíz real, independiente de por qué falló el
cálculo, es que `write_partida_note()` **nunca verificaba si el archivo destino ya existía
antes de escribir** — cualquier colisión de número, por el motivo que sea, terminaba en una
sobrescritura silenciosa.

Corrección aplicada: `orchestrator/partida.py::write_partida_note()` ahora levanta
`FileExistsError` si la ruta calculada ya existe, en vez de sobrescribir — la generación
queda en `summary_status = "error"` con el motivo logueado, nunca destruye contenido real.
Test de regresión nuevo (`WritePartidaNoteTests`) que reproduce la colisión (una nota
preexistente con frontmatter no parseable, forzando que se vuelva a calcular `1`) y confirma
que el contenido original queda intacto.

Mitigación sobre el daño ya hecho: se renombró el archivo sobrescrito de `Partida 1.md` a
`Partida 2.md` (el número que le correspondía de verdad al Trabajo #10) y se corrigió su
frontmatter `numero_de_sesion: 1` → `2`, y se actualizó `partida_path` del Trabajo #10 en la
base de datos para apuntar a la ruta corregida — esto deja el numerado consistente y libera
`Partida 1.md` por si el contenido original se puede recuperar (historial de versiones de
OneDrive, ya que la carpeta vive sincronizada ahí; ese vault no tiene git). La recuperación
en sí queda pendiente del lado de Oscar, fuera del alcance de esta sesión.

No se determinó a qué Trabajo pertenecía el contenido perdido de `Partida 1.md` original —
ese dato no quedó registrado en ningún lado antes de perderse.

Segmentos: no se declara ningún cambio adicional de Diseño del sistema/Documentación técnica
por este incidente — es una corrección de bug sobre la implementación ya documentada de la
ronda 3, no un cambio de diseño.

Verificado: 14 tests en verde (13 de antes + el nuevo de regresión). El Trabajo #10 en sí
terminó `summary_status = "done"` con un resumen real, coherente y detallado (estilo
"recopilado", confirmando también que el prompt de la ronda 2 funciona bien con Claude Code
real). El worker de Huey (`make huey`) quedó corriendo — antes de esta sesión no había
ninguno activo, por eso el Trabajo #10 se había quedado indefinidamente en "Generando".

Origen: implementación con Claude, 2026-08-08 (incidente, mismo día).

## Reapertura — ronda 4

Feedback de Oscar tras el incidente, mismo día, misma rama, sin commit todavía. Cuatro
pedidos:

1. **Por qué hace falta `make huey`**: le pareció raro que apretar el botón no alcance.
2. **Visor de la sesión**: quiere ver qué está haciendo/pensando Claude Code, no solo un log
   de fases — comparándolo con lo que ve cuando trabaja con Claude Code directamente.
3. Resetear el Trabajo #10 de nuevo, para volver a probar.
4. Un botón para descartar un resumen ya generado y volver a la etapa de generar.

Y, aparte, una observación de calidad: el recopilado real del Trabajo #10 (ronda 3) se
salteaba una parte sobre nombres de gremios y detalles de un viaje a la mazmorra.

Antes de tocar código se investigó con llamadas reales chicas a `claude -p` (fuera de la
suite de tests, antes de escribir código) para no adivinar el formato de streaming:

- `--output-format json`: confirmó que `usage.input_tokens` es engañosamente chico una vez
  que el cacheo de prompts entra en juego (el tamaño real cae en
  `cache_creation_input_tokens`) — esto explica por qué el Trabajo #10 real había guardado
  `summary_input_tokens = 2` en la ronda 3.
- `--output-format stream-json --include-partial-messages --verbose`: confirmó que sí hay
  eventos de "pensando" (solo con un conteo estimado de tokens, **sin el texto del
  razonamiento** — Claude Code no lo expone) y eventos de texto incremental real
  (`text_delta`) una vez que empieza a escribir la respuesta final.
- Se recalculó también el tamaño real de la transcripción filtrada del Trabajo #10
  (~35.000 caracteres, ~9-10k tokens) para descartar que el salteo de contenido fuera un
  límite técnico de contexto — no lo es.

Cambios:
1. **Se sacó Huey del flujo de resumen**: `orchestrator/tasks.py::run_generate_summary` ya
   no es un `@db_task()`, es una función común. `job_generate_summary` la dispara con
   `threading.Thread(daemon=True).start()`. `transcribe_job` (audio) sigue en Huey, sin
   cambios — sigue haciendo falta `make huey` solo para esa parte.
2. **Visor en vivo real**: `core/summary.py::generate_summary()` (bloqueante) se reemplazó
   por `stream_summary()` (generador, `subprocess.Popen` + `--output-format stream-json`).
   `run_generate_summary` consume esos eventos y actualiza `job.summary_live_preview`
   (sobrescrito, no acumulado) con "Pensando… (~N tokens)" o el texto que se va escribiendo,
   guardado como máximo una vez por segundo. El log de fases (`summary_log`) se mantiene
   aparte, en un `<details>` colapsado.
3. Trabajo #10 reseteado con `job.discard_summary()` (dogfooding del punto 4).
4. **Botón "Descartar y volver a generar"**: nueva vista `job_discard_summary` +
   `TranscriptionJob.discard_summary()` — limpia todos los campos de resumen del job, nunca
   toca el archivo de la Partida en disco (la nota queda huérfana si se descarta; la próxima
   generación calcula un `numero_de_sesion` nuevo y más alto).
5. **Prompt reforzado** para no saltarse menciones breves (gremios, charla durante un viaje)
   — mitigación, no garantía; si sigue pasando, la vía más robusta sería partir la
   transcripción en tramos, no explorada.

Excepción dura evaluada y descartada: ninguna — no se tocó el transcriptor ni ninguna pieza
`Canon`.

Segmentos: Diseño del sistema (`Orquestador y subida de audios.md`, reescrita la sección de
esta pieza para reflejar hilo en vez de Huey, visor en vivo, tokens corregidos, botón de
descartar) y Documentación técnica (`Orquestador de transcripción.md`, tablas de
modelos/vistas, `core/summary.py`, `run_generate_summary`, frontend y verificado,
reescritos).

Supuestos asumidos: el refuerzo del prompt es un mejor esfuerzo, no una solución garantizada
al salteo de contenido — no se implementó chunking de la transcripción en esta ronda.

Fuera de alcance (sin cambios de fondo respecto a rondas anteriores, más lo nuevo): partir la
transcripción en tramos para recopilar con más fidelidad; cancelar un hilo de generación ya
en curso (el botón de descartar rechaza mientras `summary_status == "in_progress"`);
streaming vía WebSocket/SSE en vez de polling de 3s.

Verificado: 21 tests en verde (13 previos + 3 nuevos de `stream_summary` con `Popen`
mockeado con el schema real observado, + 4 nuevos de `run_generate_summary`/vista de
descartar). Migraciones aplicadas
(`orchestrator/migrations/0007_transcriptionjob_summary_live_preview_and_more.py`).
Verificado contra el `runserver` real de Oscar (recargado solo, vía autoreload de Django, no
un proceso nuevo) que la fila del Trabajo #10 ya muestra el form de generar sin ningún
`make huey` corriendo. No se volvió a disparar una generación real del Trabajo #10 desde
esta sesión después del reseteo — queda para que Oscar la pruebe él mismo.

Origen: implementación con Claude, 2026-08-08 (ronda 4, mismo día).

## Reapertura — ronda 5

Corrección de Oscar sobre la ronda 4, mismo día, misma rama, sin commit todavía. Dos puntos:

1. **Trocear la transcripción**: confirmó explícitamente hacerlo — "obviamente hazlo... lo
   más importante aquí es la recopilación de información... capturar todos los nombres e
   información de ciudades, personas, etc." Prioridad clara: fidelidad de la información
   por encima de un relato prolijo.
2. **Corrección sobre la ronda 4**: no pidió sacar el proceso en background — pidió no tener
   que correr un comando aparte a mano. Son cosas distintas. Sugirió mirar Celery, pero
   Celery tiene exactamente el mismo problema (también exige un worker corrido a mano) — el
   problema real no era "Huey", era "nadie arranca el consumer solo".

Cambios:
1. **Revertido el paso a hilo de la ronda 4**: `run_generate_summary` volvió a ser
   `@db_task()` de Huey; la vista volvió a llamarlo directo (encola en vez de ejecutar).
2. **`orchestrator/apps.py`**: `OrchestratorConfig.ready()` arranca el consumer de Huey
   (`huey.consumer.Consumer`) en un hilo daemon dentro del propio proceso de `runserver`,
   apenas arranca la app — sin exigir `make huey` en otra terminal. Guardado con
   `running_as_the_dev_server_process()` para no arrancarlo durante `test`/`migrate`/`shell`
   ni duplicarlo en el proceso "vigía" del autoreloader de Django.
3. **`core/summary.py`**: `chunk_transcript(text, max_chars=8000)` parte la transcripción
   filtrada en tramos por saltos de línea; `stream_summary()` ahora acepta `is_partial` para
   avisarle al modelo que un tramo es solo un fragmento de la sesión (evita que agregue un
   cierre/conclusión a mitad de sesión). `run_generate_summary` recopila tramo por tramo y
   concatena los resultados, sumando tokens/costo.

Antes de programar el troceo se corrieron dos llamadas reales chicas a `claude -p`
(`--output-format json` y `--output-format stream-json`) para confirmar el schema real de
`usage` en vez de asumirlo — así se encontró (de nuevo, confirmándolo) el bug de
`cache_creation_input_tokens` ya corregido en la ronda 4.

Excepción dura evaluada y descartada: ninguna — no se tocó el transcriptor ni ninguna pieza
`Canon`.

Segmentos: Diseño del sistema (`Orquestador y subida de audios.md`, reescrita la sección de
esta pieza: por qué se trocea, que el worker se arranca solo) y Documentación técnica
(`Orquestador de transcripción.md`: sección nueva "Worker de Huey auto-arrancado", `core/
summary.py` con el chunking, `run_generate_summary` reescrito, y verificado actualizado).

Supuestos asumidos: `CHUNK_MAX_CHARS = 8000` es un punto de partida sin medir, no un óptimo
calculado — puede necesitar ajuste con uso real. Sin continuidad narrativa entre tramos
(cada uno se recopila sin ver los otros) — aceptado explícitamente por Oscar como trade-off
a favor de la fidelidad.

Fuera de alcance (sin cambios de fondo respecto a rondas anteriores, más lo nuevo): llevar
contexto entre tramos (un resumen corrido de "lo que ya pasó" para mantener continuidad);
ajustar `CHUNK_MAX_CHARS` con datos reales de uso; multi-worker/gunicorn (el auto-arranque del
consumer es de alcance de un solo proceso local).

Verificado: 26 tests en verde (16 en `core/tests.py` + 10 en `orchestrator/tests.py`,
incluyendo un test nuevo de troceo que fuerza dos tramos mockeando `chunk_transcript` y
confirma que se llama a `stream_summary` una vez por tramo con `is_partial=True`, y que se
concatenan y suman los resultados). Verificado además, contra el `runserver` real de Oscar,
con el proceso manual de `make huey` detenido a propósito (confirmado con `ps`): se disparó
un trabajo real vía HTTP y terminó `summary_status = "done"` con una Partida real escrita,
sin ningún consumer arrancado a mano — confirma que el auto-arranque funciona de verdad, no
solo en teoría. No se probó todavía una llamada real con más de un tramo real (solo
mockeado en los tests).

Origen: implementación con Claude, 2026-08-08 (ronda 5, mismo día).
