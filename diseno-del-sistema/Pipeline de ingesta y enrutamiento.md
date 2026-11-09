---
entrada: "Pipeline de ingesta y enrutamiento"
categoria: "Ingesta y enrutamiento (Claude)"
estado: "Borrador"
prioridad: "Must"
complejidad: "Alta"
---

# Pipeline de ingesta y enrutamiento

Cómo una grabación de mesa se convierte en notas actualizadas del vault de campaña. Depende
del esquema definido en `Esquema del vault de campaña.md` — léelo primero si algo aquí no
cuadra con los campos que se mencionan.

## Flujo, paso a paso

1. **Captura.** Se graba la sesión (herramienta de captura — fuera de alcance de esta nota,
   candidata a otra pieza de `diseno-del-sistema/` cuando se especifique).
2. **Transcripción.** Whisper local convierte el audio en texto plano. Sin diarización
   garantizada de entrada — si el modelo elegido no separa hablantes, el texto es un bloque
   continuo y el paso 3 no puede asumir que sabe quién dijo qué.
3. **Ingesta con Claude.** En la práctica, Claude no lee la transcripción cruda para este
   paso: lee el `## Resumen` que produjo el paso 5 de [[Orquestador y subida de audios]]
   (Tema #7) — ya es el recopilado completo de lore, curado para no perder nombres propios,
   así que es el insumo natural para clasificar entidades sin volver a procesar el raw.
   Una sola llamada sobre el resumen completo, no por fragmentos — a diferencia del paso de
   generar el resumen (que sí trocea la transcripción cruda, ver Tema #7), acá no hay
   evidencia todavía de que el resumen ya curado necesite trocearse.
4. **Detección de entidades (Tema #9).** Por cada mención de un nombre propio (personaje,
   lugar, facción, objeto) o de un hilo narrativo:
   - Busca por **nombre exacto** en la carpeta correspondiente de `campaña/` — el nombre de
     archivo es el título, así que es una búsqueda directa, no una consulta a una base de
     datos separada. La decisión de qué es "nuevo" vs. "existente" la toma el código
     comprobando el filesystem, no lo que Claude declare — así un error de juicio del modelo
     no puede pisar una nota existente por asumir mal. Para que Claude use el nombre correcto
     aunque el texto lo mencione con otra grafía, se le pasa el catálogo de nombres ya
     existentes en el prompt. **Sin alias formal todavía** (no hay campo de alias en
     `Esquema del vault de campaña.md`) — queda fuera de esta implementación, ver abajo.
   - **Si existe**: actualiza la nota — añade una línea a su `## Historial en partidas`
     (o equivalente), actualiza `ultima_mencion`, ajusta campos que cambiaron de forma
     observable (`estado: Vivo` → `Muerto`, `relacion_con_grupo`, etc.). Los campos de tipo
     lista (`facciones`, `lugares_asociados`, etc.) se mergean por unión, nunca se
     reemplazan. Un campo sin novedad en esta sesión no se toca — Claude lo marca como "sin
     dato nuevo" en vez de adivinar, para no pisar un valor real ya guardado con una
     suposición.
   - **Si no existe y la mención tiene entidad propia** (no es solo de paso): crea el stub
     con el frontmatter mínimo del esquema y `partida_de_origen`/`ultima_mencion` apuntando a
     la partida actual.
   - **Si es ambigua o insuficiente** (mención de pasada, nombre no confirmado, posible
     duplicado de una entidad ya existente con nombre parecido): no crea ni actualiza nada —
     queda en el log del trabajo, señalada para revisión manual (ver "Qué queda fuera" abajo:
     todavía no se escribe en `## Decisiones y cabos sueltos` de la Partida).
5. **Escritura de la Partida.** Se crea la nota de `campaña/partidas/` con el resumen (Tema
   #7), y las listas de entidades nuevas y actualizadas (Tema #9) se rellenan en un paso
   posterior, agrupadas por key (Personajes / Lugares / Facciones / Objetos / Hilos), cuando
   se dispara el procesamiento de entidades — no en la misma pasada que la generación del
   resumen, ver "Cómo se dispara" abajo. Los cabos sueltos no se escriben todavía (queda
   fuera de esta implementación). Este paso **nunca se salta**: es la razón por la que el
   sistema existe, igual que el paso 4 de segmentos en `obsidian-task-solve` para Jueguito.
6. **Nada se sobrescribe a mano.** Contenido escrito por un humano en una nota existente
   (una nota de máster, una descripción ampliada) nunca se reemplaza — el pipeline solo
   añade líneas de historial y actualiza campos de frontmatter que le pertenecen a él.

## Resumen de sesión: resuelto para el paso 5 (Tema #7)

La pregunta de "dijo el máster" vs. "dijo un jugador" para el paso 5 (`## Resumen` de la
Partida) está resuelta para el caso con diarización: el usuario elige a mano, por trabajo de
transcripción, cuál hablante (`SPEAKER_00`, `SPEAKER_01`, …) es el máster — sin detección
automática. Ese hablante se trata como la única fuente de verdad y su contenido, filtrado del
raw, es lo único que se le pasa a Claude Code (scripteado/headless, no vía API) para generar
el resumen. Si el trabajo no tiene diarización, el resumen se genera igual con el texto
completo, sin esa garantía — comportamiento aceptado, no bloqueante.

El resultado **no es un resumen comprimido**: es un recopilado de lore que conserva nombres
propios, lugares, facciones, objetos, eventos y decisiones — pensado como insumo para los
pasos 3-4 de esta misma pieza (detección/enrutamiento de entidades) el día que existan, no
como un texto corto para "ponerse al día". Implementado en [[Orquestador y subida de
audios]] — ver ese documento para el detalle del flujo y de qué queda fuera.

Esto resuelve el paso 5 de esta pieza (escritura del `## Resumen`). Los pasos 3-4
(detección/enrutamiento de entidades) y la parte del paso 5 que rellena `## Entidades
nuevas`/`## Entidades actualizadas` se resuelven abajo (Tema #9).

## Detección/enrutamiento de entidades: resuelto para los pasos 3-4 y parte del 5 (Tema #9)

Un botón nuevo en la fila del trabajo ("Procesar entidades"), visible una vez hay un
`partida_path` — mismo patrón de disparo manual que "Generar resumen de partida" (Tema #7),
sin automatismo al terminar el resumen. Corre en background con Huey (mismo consumer
auto-arrancado que ya usan la transcripción y el resumen).

Una sola llamada a Claude Code scripteado (`claude -p --output-format json`, sin streaming
— la salida es un JSON estructurado, no prosa que valga la pena mostrar en vivo) sobre el
`## Resumen` completo, pidiendo un JSON con las entidades detectadas (key, nombre, campos
según `Esquema del vault de campaña.md`, línea de historial, descripción si es nueva) y una
lista de menciones ambiguas. El catálogo de nombres ya existentes en el vault se pasa en el
prompt para que Claude reutilice el nombre exacto de una entidad ya creada en vez de generar
un casi-duplicado con otra grafía.

Convención de "sin cambios" para actualizar una entidad existente: un campo puede venir en
`null` en la respuesta de Claude, lo que significa "esta sesión no dio información nueva
sobre este campo" y el código lo deja intacto — sin esto, el modelo rellenaría campos con su
mejor adivinanza (p. ej. `"Desconocido"`) y terminaría pisando un dato real ya guardado. Los
campos de tipo lista se mergean por unión (nunca se reemplazan). La decisión de crear vs.
actualizar la toma el código comprobando el filesystem directamente, no lo que Claude
declaró — un malentendido del modelo sobre si algo "ya existe" no puede terminar pisando una
nota que no correspondía.

Al terminar, se rellenan `## Entidades nuevas` y `## Entidades actualizadas` de la Partida
con los wikilinks de lo creado/tocado, agrupados por key. Reprocesar el mismo trabajo una
segunda vez se rechaza una vez que terminó (`entities_status = done`) — nada en esta
implementación es consciente de qué escribió ya una corrida anterior del mismo trabajo, así
que una segunda corrida duplicaría líneas de historial.

Implementado en `core/ingestion.py` (prompt + llamada a Claude Code) y
`orchestrator/entities.py` (lectura del catálogo, creación/actualización de notas) — ver
[[Ingesta y enrutamiento (Claude)]] para el detalle real.

### Qué queda fuera de esta implementación

- **Alias formales**: sin un campo de alias en el esquema, la coincidencia es solo por
  nombre exacto (con el catálogo ayudando a Claude a normalizar grafías). Un alias real
  (p. ej. un personaje conocido por dos nombres distintos) puede generar una nota duplicada.
- **`## Decisiones y cabos sueltos`**: las menciones ambiguas quedan solo en el log del
  trabajo (visible en la UI), no se escriben todavía en esta sección de la Partida.
- **Reprocesar o descartar el resultado de una entidad ya procesada**: a diferencia del
  resumen (que sí tiene "Descartar y volver a generar", Tema #7 ronda 4), acá no hay forma de
  deshacer un procesamiento ya terminado y volver a intentarlo.
- **Interrumpir un procesamiento colgado**: no hereda el "Marcar como fallido" de Tema #8 —
  si la llamada a Claude Code se cuelga, el timeout de 180s de `core/ingestion.py` es la
  única salida automática.
- **Cruzar referencias entre entidades del mismo lote**: verificado con una llamada real —
  Claude no siempre completa un campo de lista (p. ej. `facciones` de un Personaje) con una
  entidad que detectó y creó en la misma corrida, aunque el texto las relacione. No es un
  límite del código (escribe lo que Claude devuelve en `campos`); es un límite de calidad del
  prompt actual, sin resolver.

## Decisiones que este documento deja abiertas

- **Frecuencia de ingesta**: ¿se procesa la transcripción completa al final de la sesión, o
  en fragmentos durante la sesión? El paso 3 asume "completa, al final" por ahora; procesar
  en vivo cambiaría el paso 4 (contexto incompleto al decidir si algo es ambiguo). Sigue
  abierta — Tema #9 no la toca, solo confirma "al final" para el caso ya implementado
  (después de generado el resumen de Tema #7).
- **Cómo se dispara la ingesta**: resuelto para el caso implementado — botón manual, igual
  que el resumen (Tema #9). Seguiría abierto si algún día se agrega un disparador automático
  al terminar la grabación, que depende de la herramienta de captura del paso 1 (todavía sin
  especificar).

## Referencia cruzada

Implementación real (Tema #9) documentada en [[Ingesta y enrutamiento (Claude)]],
`docs/documentacion-tecnica/`, área "Ingesta y enrutamiento (Claude)" — esta nota queda como
el diseño, esa como el reflejo de lo que el código realmente hace. Si algún día divergen,
gana la documentación técnica y esta nota se corrige.
