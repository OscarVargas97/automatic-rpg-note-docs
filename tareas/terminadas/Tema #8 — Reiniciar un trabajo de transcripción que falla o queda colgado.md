---
id: "TSK-8"
titulo: "Tema #8 — Reiniciar un trabajo de transcripción que falla o queda colgado"
estado: "Listo"
tipo: "Feature"
disciplina: "Transcripción y audio"
prioridad: "P1 - Alta"
hito: "Prototipo"
segmentos_a_actualizar: ["Diseño del sistema", "Documentación técnica"]
segmentos_actualizados: true
definicion_de_hecho: true
documentacion_a_actualizar: ["[[Orquestador de transcripción]]"]
diseno_de_referencia: ["[[Orquestador y subida de audios]]"]
costo_asociado: []
rama: ""
responsable: ""
estimacion_dias: ""
fechas: ""
bloqueada_por: ""
---

## Problema
Un trabajo de transcripción que falla (error del modelo, audio inválido) o que se cuelga sin
avanzar no tiene ninguna vía de recuperación desde la UI: `_job_row.html` solo muestra el
mensaje de error sin botón, y un trabajo colgado en `in_progress` sigue mostrando la barra de
progreso indefinidamente sin que nada lo marque como fallido. Pasó hoy con un trabajo real,
bloqueado leyendo un audio desde OneDrive vía WSL — la única forma de destrabarlo fue matar el
proceso del servidor y editar la base de datos a mano.

## Resultado esperado
- Un trabajo en estado `error` muestra, junto al mensaje de error, un botón para reiniciar la
  transcripción reutilizando los mismos audios ya subidos, sin pedir que se vuelvan a subir.
- Un trabajo que queda en `in_progress` sin avanzar puede marcarse como fallido desde la UI,
  dando lugar al mismo botón de reinicio — sin depender de acceso a la base de datos ni de
  reiniciar el proceso del servidor a mano.
- Al reiniciar, el trabajo vuelve a encolarse desde cero (progreso, mensaje de error y raw
  previo limpios).

## Decisión pendiente
- Qué distingue "colgado" de "simplemente lento" — un umbral de tiempo sin que `progress`
  avance, o solo un botón manual de "cancelar y reintentar" sin detección automática. Sin
  definir, a criterio de quien implemente.
- Si el raw parcial o el archivo de audio en disco de un intento fallido se limpian al
  reiniciar, o solo quedan pisados por el próximo intento exitoso.

## Referencias
- docs/diseno-del-sistema/Orquestador y subida de audios.md
- docs/documentacion-tecnica/Orquestador de transcripción.md
- docs/tareas/terminadas/Tema #4 — Orquestador y subida de audios para transcripción.md
- docs/tareas/terminadas/Tema #7 — Generar resumen de sesión a partir de la transcripción, filtrado por el hablante máster.md

Origen: conversación con Oscar, 2026-08-08. Referencia externa: trabajo de transcripción
colgado en `http://127.0.0.1:8000/projects/3/`, mismo día, destrabado manualmente durante la
conversación.

## Registro de cierre

Ejecutado en la rama `feature/TSK-8-tema-8-reiniciar-un-trabajo-de-transcrip`, sin commit
todavía.

Decisiones resueltas:
- "Qué distingue 'colgado' de 'simplemente lento'" → solo botón manual ("Marcar como
  fallido"), sin umbral automático de tiempo, porque no hay un incidente real que dé un
  número razonable para calibrarlo — cualquier valor sería arbitrario.
- "Si el raw parcial se limpia al reiniciar o solo queda pisado" → se borra del disco al
  reintentar (confirmado con Oscar): a diferencia de una nota de Partida, es salida
  intermedia descartable de un intento que nunca terminó, no contenido que un humano
  escribió.

Excepciones duras encontradas: ninguna.

Segmentos:
- Diseño del sistema → actualizado: `docs/diseno-del-sistema/Orquestador y subida de
  audios.md` con la sección "Reintentar un trabajo que falla o queda colgado (Tema #8)"
  (incluye el límite conocido: marcar como fallido no mata un hilo de Huey realmente
  bloqueado) y dos ítems nuevos en "Fuera de alcance de esta pieza".
- Documentación técnica → actualizado: `docs/documentacion-tecnica/Orquestador de
  transcripción.md` — tabla de modelos (`retry()`/`mark_as_failed()`), tabla de vistas
  (`job_retry`/`job_mark_failed`), sección de Frontend (botones nuevos en `_job_row.html`) y
  sección "Verificado" con la cobertura de tests nueva.

Supuestos asumidos: el mensaje fijo que deja `mark_as_failed` ("Marcado como fallido
manualmente desde la interfaz.") no se consultó — es solo texto de diagnóstico, no afecta
comportamiento.

Fuera de alcance: interrumpir de verdad un hilo de Huey bloqueado en I/O (candidato a tarea
aparte si vuelve a pasar el incidente real); detección automática de "colgado" por umbral de
tiempo, si en el futuro hay datos reales para calibrarlo.

Origen: implementación con Claude Code, 2026-08-09.
