---
entrada: "Orquestador y subida de audios"
categoria: "Interfaz / Flujo de uso"
estado: "Borrador"
---

# Orquestador y subida de audios

Punto de entrada único para transcribir una sesión: sube uno o varios audios, dispara el
módulo de transcripción de `Pipeline de transcripción.md`, y deja el raw guardado en `raws/`
del vault destino. Implementado por [[Tema #4 — Orquestador y subida de audios para
transcripción]] como la app Django `orchestrator`, en la raíz del repo `automatic-rpg-note`.
Stack de interfaz resuelto en `Arquitectura del proyecto Django.md`: Django + htmx + Alpine.js
(sin componentes React — ver Log de decisiones 2026-08-07). Código en inglés, UI en español
— ver Log de decisiones y `CLAUDE.md` sección 5.

## Proyectos de campaña

Antes de subir audios, se gestionan **proyectos de campaña** (`CampaignProject`): nombre +
ruta de filesystem a un vault de Obsidian. El nombre evita a propósito la palabra "proyecto"
Django a secas — es la campaña/vault de destino, no el proyecto de código.

Se puede **crear un proyecto nuevo** o **abrir uno existente** (mismo form, con un toggle):
en modo "abrir existente" se valida que la ruta ya tenga `raws/`+`campaña/` antes de
registrarla, para no crear una estructura vacía por accidente si la base de datos se
reseteó pero el vault en disco sigue ahí.

La ruta se puede escribir a mano o elegir con un explorador de carpetas dentro de la propia
app (botón "Elegir carpeta…"). No existe forma de que un navegador entregue una ruta
absoluta real de un `<input type="file">` por seguridad — ni siquiera con la File System
Access API se obtiene un path usable por el servidor. Como servidor y navegador corren en la
misma máquina (uso local de un solo usuario), el explorador navega el filesystem del lado
del servidor en vez de abrir un diálogo nativo del sistema operativo — evita depender de que
haya un servidor gráfico disponible (relevante en WSL).

Al crear (o abrir) un proyecto, se asegura en su `vault_path` la estructura mínima del vault
de campaña
(`raws/` y `campaña/{personajes,lugares,facciones,objetos,hilos-narrativos,partidas}/`, según
`Esquema del vault de campaña.md`) usando `mkdir(parents=True, exist_ok=True)` carpeta por
carpeta: si la ruta ya tiene esa estructura, no se toca nada; si está vacía o parcial, se crea
solo lo que falta. Nunca borra ni sobreescribe.

## Subida y transcripción

Se sube uno o varios audios a un proyecto. La vista solo valida, guarda los archivos y encola
un job — no espera a que termine de transcribir (ver `## Background`).

**Varios audios por sesión**: no se concatena el audio crudo. Cada archivo se transcribe por
separado con faster-whisper (que decodifica el formato que sea) y los segmentos resultantes
se unen ajustando los tiempos por un offset acumulado, marcando de qué archivo de origen vino
cada segmento — mismo resultado observable que "concatenar y transcribir" (un raw unificado,
trazable a su origen), sin depender de que los archivos compartan formato/frecuencia ni de
una dependencia extra para unir bytes de audio.

El raw se escribe siempre en `raws/` del vault del proyecto (`<vault>/raws/<fecha>_job-
<id>.md`), texto plano con marca de tiempo por segmento — igual que especifica
`Pipeline de transcripción.md`.

## Background: Huey

Ver Log de decisiones 2026-08-07 en `meta/contexto-para-ia.md`. La transcripción corre en un
proceso aparte (`make huey`, además de `make run`) usando Huey con backend SQLite — no Celery,
porque el uso real es un solo usuario en su propia máquina, no un sistema multiusuario que
justifique un broker como Redis. Un `TranscriptionJob` tiene estado (mostrado en español)
`Pendiente → En curso → Listo` (o `Error`, con el mensaje guardado). La vista de detalle de
proyecto hace polling con htmx (`hx-trigger="every 3s"`) sobre cada trabajo hasta que deja de
estar pendiente/en curso.

## Punto de extensión: ingesta con Claude

El código deja un comentario explícito en `orchestrator/tasks.py`, justo después de escribir
el raw y marcar el trabajo listo, señalando dónde engancharía la ingesta con Claude
(`Pipeline de ingesta y enrutamiento.md`) el día que exista esa tarea. Hoy el pipeline
implementado termina en el raw — no hay clasificación automática todavía.

## Diarización de hablantes (Tema #6)

Al subir audio(s), el usuario puede indicar opcionalmente cuántos hablantes distintos hay
(campo "Número de hablantes", vacío por defecto). Si lo indica, el raw resultante marca cada
línea con una etiqueta genérica de voz (`SPEAKER_00`, `SPEAKER_01`, …) — ver el detalle del
mecanismo en `Pipeline de transcripción.md`, sección "Diarización de hablantes". Si lo deja
vacío, la subida y transcripción funcionan exactamente igual que antes de esta pieza.

## Resumen de partida por hablante máster (Tema #7)

Una vez un trabajo termina (`status = Listo`), su fila muestra un selector con los hablantes
que la diarización encontró en el raw (vacío si el trabajo no pidió diarización) y un botón
para generar el resumen de la sesión. El usuario elige a mano cuál hablante es el máster —
sin detección automática, la diarización solo distingue voces (Tema #6), nunca sabe cuál es
cuál — o deja "Sin distinguir hablantes" si el trabajo no tiene diarización o prefiere no
filtrar.

Al confirmar: se filtra el raw a solo las líneas de ese hablante (o se usa completo, si no se
distinguió), y ese texto se trata como la única fuente de verdad para el resumen. Si es
largo, se parte en tramos (ver más abajo) — cada tramo se le pasa por separado a Claude Code
invocado de forma scripteada/headless (`claude -p`, sin API key, misma autenticación que la
sesión interactiva; ver `Ingesta y enrutamiento (Claude)` en [[Orquestador de
transcripción]] para el detalle de flags), y los recopilados de cada tramo se concatenan.
**No es un resumen comprimido**: la instrucción es recopilar, sin perder nombres propios,
lugares, facciones, gremios, objetos, eventos ni decisiones — incluidas menciones breves o de
paso — solo se limpia charla de mesa que no es parte de la ficción (reglas, tiradas, bromas
fuera de personaje). Es lore crudo, pensado como insumo para un paso posterior que lo separe
en entidades, no como un texto para "ponerse al día" rápido. El resultado se escribe en
`## Resumen` de la nota de Partida correspondiente en `campaña/partidas/` — creándola si no
existe, con `numero_de_sesion` calculado igual que el `id` de una tarea. El resto de secciones
de la Partida (`## Entidades nuevas`, `## Entidades actualizadas`, `## Decisiones y cabos
sueltos`) queda vacío: la detección/creación de entidades es el resto del [[Pipeline de
ingesta y enrutamiento]], todavía sin implementar.

**Por qué se parte en tramos**: con una transcripción larga (~35.000 caracteres, un caso
real), el recopilado se saltaba menciones menores (un gremio nombrado al pasar, un
comentario hecho durante un viaje) pese a la instrucción explícita de no comprimir — no por
un límite técnico de contexto ni de tokens de salida (verificado, ninguno de los dos aplica a
ese tamaño), sino porque el modelo sigue aplicando su propio criterio editorial sobre qué es
"importante" cuando tiene que pesar mucho material de una sola vez. Recopilar tramos más
chicos por separado (y concatenar) reduce esa tendencia, a costa de que el resultado final no
tiene una continuidad narrativa perfecta entre tramos — para este pedido, capturar todos los
nombres importa más que un relato sin costuras.

La generación corre en background con Huey (mismo mecanismo que la transcripción de audio) —
pero **el propio proyecto arranca el worker solo**, como parte de `runserver`: no hace falta
correr `make huey` a mano en una terminal aparte. Se sigue eligiendo un mecanismo de cola
separada (no un hilo suelto del proceso principal) porque da persistencia real: el estado
"generando" sobrevive tanto a que se recargue la pestaña como a que la propia request nunca
llegue a terminar de esperar.

Mientras genera, se ve un visor en vivo real (no solo un log de fases): Claude Code streamea
su respuesta, así que la fila muestra "Pensando… (~N tokens)" mientras razona —sin exponer el
texto del razonamiento, Claude Code solo da un conteo estimado de tokens, no el contenido— y
después el texto del recopilado apareciendo a medida que se escribe. Aparte queda un log de
fases más grueso ("Filtrando transcripción de…", "Generando recopilado con Claude Code…",
"Guardando en la nota de Partida…", "Listo — resumen guardado en…"), colapsado en un
desplegable aparte. Si falla, el estado pasa a `Error`, el log queda visible con el motivo, y
el botón vuelve a aparecer para reintentar.

Al terminar, la fila muestra la ruta de la Partida generada y los tokens de entrada/salida y
un costo estimado (equivalente, no una lectura real de cuánto queda de la suscripción — el
CLI no expone ese medidor; el cálculo de tokens de entrada suma `input_tokens` +
`cache_creation_input_tokens` + `cache_read_input_tokens`, porque el cacheo de prompts hace
que el campo `input_tokens` solo, por sí solo, sea engañosamente chico). Un botón "Descartar y
volver a generar" olvida la asociación del trabajo con esa Partida (sin borrar la nota del
disco — nunca se borra contenido real, ver el incidente de la ronda 3) para poder generar de
nuevo con otro hablante o simplemente reintentar.

## Reintentar un trabajo que falla o queda colgado (Tema #8)

Un trabajo en estado `Error` muestra, junto al mensaje de error, un botón "Reintentar
transcripción" que reencola el mismo trabajo desde cero — reusando los mismos audios ya
subidos (`UploadedAudio` no se toca), sin pedir que se vuelvan a subir. Reintentar limpia
`progress`, `error_message` y `raw_path`, y borra del disco el raw parcial que haya dejado el
intento fallido (a diferencia de una nota de Partida, es una salida intermedia descartable de
un intento que nunca terminó, no contenido que un humano escribió — no cae bajo "nunca se
borra contenido real").

Un trabajo que queda en `En curso` sin avanzar no tiene detección automática de "colgado": se
evaluó un umbral de tiempo sin que `progress` avance, pero sin un incidente real que lo
calibre cualquier número sería arbitrario. En su lugar hay un botón manual "Marcar como
fallido" que pasa el trabajo a `Error` (con un mensaje que dice que fue manual), dando lugar
al mismo botón de reintentar — decisión de esta implementación, a criterio de quien la hizo.

**Límite conocido**: marcar un trabajo como fallido solo cambia su estado en la base de datos.
Si el hilo de Huey que lo estaba procesando sigue realmente bloqueado (p. ej. leyendo un audio
desde un filesystem de red que no responde — el incidente real que originó esta pieza), ese
hilo no se puede interrumpir desde acá: con `workers=1`, un trabajo reintentado se encola
detrás del que sigue colgado y no arranca hasta que el proceso se reinicie o el hilo bloqueado
eventualmente vuelva. Elegir un mecanismo para matar una tarea de Huey a mitad de ejecución
queda fuera de esta pieza — ver el segmento "Fuera de alcance" de abajo.

## Fuera de alcance de esta pieza

- Conversión de formato de audio antes de transcribir: faster-whisper decodifica varios
  formatos de fábrica (vía su decodificador interno), así que no se agregó una dependencia de
  conversión aparte. No verificado contra todos los formatos posibles de grabación.
- Subida robusta (reintentos, subida por partes) ante un corte de red a mitad de una subida de
  300+ MB: se acepta el riesgo para el prototipo, como la propia tarea dejó abierto.
- Detección de entidades (Personajes, Lugares, Facciones, Objetos, Hilos) a partir de la
  transcripción — el resto del [[Pipeline de ingesta y enrutamiento]], sin implementar todavía
  (ver Tema #7).
- Regenerar el resumen de un trabajo ya procesado, o recordar el hablante máster elegido para
  los próximos trabajos del mismo proyecto.
- Interrumpir de verdad un hilo de Huey bloqueado a mitad de ejecución (Tema #8): "Marcar como
  fallido" libera la UI y la base de datos, pero no mata el hilo real si sigue colgado en una
  operación bloqueante — ver el límite conocido en la sección de Tema #8 arriba.
- Detección automática de "colgado" por umbral de tiempo sin avance de `progress` (Tema #8):
  sin un incidente real que dé un número razonable, se dejó solo el botón manual.
