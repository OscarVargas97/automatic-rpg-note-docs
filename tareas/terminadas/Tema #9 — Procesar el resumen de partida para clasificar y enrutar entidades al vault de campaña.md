---
id: "TSK-9"
titulo: "Tema #9 — Procesar el resumen de partida para clasificar y enrutar entidades al vault de campaña"
estado: "Listo"
tipo: "Feature"
disciplina: "Prompt / Ingesta con IA"
prioridad: "P1 - Alta"
hito: "Prototipo"
segmentos_a_actualizar: ["Diseño del sistema", "Documentación técnica"]
segmentos_actualizados: true
definicion_de_hecho: true
documentacion_a_actualizar: ["[[Orquestador de transcripción]]", "[[Ingesta y enrutamiento (Claude)]]"]
diseno_de_referencia: ["[[Pipeline de ingesta y enrutamiento]]", "[[Esquema del vault de campaña]]"]
costo_asociado: []
rama: ""
responsable: ""
estimacion_dias: ""
fechas: ""
bloqueada_por: ""
---

## Problema
El resumen de partida generado (Tema #7) queda como texto crudo en `## Resumen` de la nota
de Partida — el resto de la Partida (`## Entidades nuevas`, `## Entidades actualizadas`,
`## Decisiones y cabos sueltos`) sigue vacío, y las carpetas
`campaña/{personajes,lugares,facciones,objetos,hilos-narrativos}/` no se actualizan solas:
hoy el máster tendría que leer el resumen y crear/actualizar cada nota a mano.

## Resultado esperado
- Desde un trabajo con resumen ya generado (`partida_path` seteado), un botón nuevo dispara
  el procesamiento de ese resumen con Claude Code (mismo estilo scripteado/headless que Tema
  #7, no vía API).
- Por cada entidad con nombre propio y entidad suficiente que el resumen menciona
  (Personaje, Lugar, Facción, Objeto, Hilo narrativo), según el principio de enrutamiento y
  el esquema de `Esquema del vault de campaña.md`: si ya existe una nota con ese nombre en la
  carpeta correspondiente, se actualiza (historial, `ultima_mencion`, campos que cambiaron de
  forma observable); si no existe, se crea el stub con el frontmatter mínimo del esquema.
- Una mención ambigua o insuficiente (de paso, nombre no confirmado, posible duplicado) no
  crea ni actualiza ninguna nota — queda señalada para revisión manual.
- Al terminar, la Partida correspondiente tiene sus secciones `## Entidades nuevas` y
  `## Entidades actualizadas` con los wikilinks a lo que se creó o tocó, agrupado por key.
- Ningún contenido escrito a mano por un humano en una nota existente se pisa — el
  procesamiento solo añade líneas de historial y actualiza los campos que le pertenecen,
  igual que ya establece el esquema.

## Decisión pendiente
- Si el procesamiento corre en un único llamado a Claude Code sobre el resumen completo, o
  se parte en tramos como el propio resumen (Tema #7) — sin definir, a criterio de quien
  implemente; el resumen ya es "lore crudo" pensado como insumo para este paso, así que
  probablemente entre completo salvo que la práctica diga lo contrario.
- Qué pasa si el mismo trabajo se procesa dos veces (¿se rechaza, como `job_generate_summary`
  rechaza un segundo intento; o se permite?) — sin definir.

## Referencias
- docs/diseno-del-sistema/Pipeline de ingesta y enrutamiento.md
- docs/diseno-del-sistema/Esquema del vault de campaña.md
- docs/documentacion-tecnica/Orquestador de transcripción.md
- docs/tareas/terminadas/Tema #7 — Generar resumen de sesión a partir de la transcripción, filtrado por el hablante máster.md
- docs/tareas/terminadas/Tema #8 — Reiniciar un trabajo de transcripción que falla o queda colgado.md

Origen: conversación con Oscar, 2026-08-09.

## Registro de cierre

Ejecutado en la rama `feature/TSK-9-tema-9-procesar-el-resumen-de-partida-pa`, sin commit
todavía (creada sobre el working tree de TSK-8, que tampoco tenía commit — ver "Supuestos
asumidos").

Decisiones resueltas:
- "Único llamado vs. tramos" → un único llamado a Claude Code sobre el `## Resumen` completo,
  porque ya es el recopilado curado (Tema #7), sin evidencia de que necesite trocearse como
  la transcripción cruda.
- "Reprocesar el mismo trabajo dos veces" → se rechaza siempre que `entities_status` sea
  `in_progress` o `done` (sin botón de "descartar y reintentar" como el del resumen) — evita
  duplicar historial, y no había pedido explícito de un mecanismo de deshacer.
- Coincidencia de nombres → solo exacta, con el catálogo de existentes en el prompt para que
  Claude normalice grafías — sin alias formal, porque el esquema no tiene ese campo todavía.

Excepciones duras encontradas: ninguna. Sí se agregó el segmento **Documentación técnica**
en la marcha (no estaba declarado al crear la tarea) — `CLAUDE.md` sección 3 pide sumarlo
apenas aparece un segmento afectado, y esta implementación real dejaba desactualizado
`Orquestador de transcripción.md` si no se tocaba.

Segmentos:
- Diseño del sistema → actualizado: `docs/diseno-del-sistema/Pipeline de ingesta y
  enrutamiento.md` — pasos 3-4 marcados como implementados, corrección de que el paso 3 lee
  el `## Resumen` (no la transcripción cruda), sección nueva "Qué queda fuera de esta
  implementación", decisiones abiertas resueltas donde aplicaba, y corrección de la ruta
  obsoleta en "Referencia cruzada" (nombre de vault viejo).
- Documentación técnica → actualizado: `docs/documentacion-tecnica/Orquestador de
  transcripción.md` (campos/vistas nuevos del modelo, frontend, sección Verificado con la
  corrida real) y `docs/documentacion-tecnica/Ingesta y enrutamiento (Claude).md` (nuevo,
  `estado: Vigente` — detalle completo de `core/ingestion.py`, `orchestrator/entities.py`,
  `orchestrator/notes.py`, y las funciones nuevas de `orchestrator/partida.py`).

Supuestos asumidos:
- La rama de TSK-9 se creó sobre el working tree de TSK-8 (que seguía sin commit) — ambos
  temas quedaron mezclados en el mismo working tree hasta que Oscar decida cómo commitearlos.
- El mensaje fijo de error de `mark_as_failed` no aplica acá; no hay supuestos de producto sin
  consultar más allá de los ya resueltos arriba.

Fuera de alcance (candidatos a tarea aparte con `obsidian-task`):
- Alias formales para nombres de entidad (evitaría duplicados por grafía distinta).
- Escribir las menciones ambiguas en `## Decisiones y cabos sueltos` de la Partida, en vez de
  solo en el log del trabajo.
- Mejorar el prompt para que cruce referencias entre entidades del mismo lote (verificado con
  una llamada real que hoy no siempre lo hace).
- Un mecanismo de "descartar y reprocesar" para entidades, como el que ya tiene el resumen.

Verificación: 48/48 tests (`core` + `orchestrator`, incluyendo `RunIngestionTests`,
`ApplyEntityActionTests`, `PartidaEntitySectionsTests`, `JobProcessEntitiesViewTests`,
`ProcessEntitiesTaskTests`). Además, corrida real de punta a punta contra un `runserver` real
con el consumer de Huey auto-arrancado y una llamada real a `claude -p --output-format json`
(no mockeada): 5 notas nuevas creadas correctamente clasificadas, 1 mención ambigua
descartada sin nota, secciones de la Partida agrupadas por key — datos de prueba (marcados
ficticios) eliminados de la base real después de verificar.

Origen: implementación con Claude Code, 2026-08-09.
