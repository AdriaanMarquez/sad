# A6 · Línea temporal del incidente · horas en UTC (las de los registros de la web)

| Hora (UTC) | Qué pasa | De dónde sale |
|---|---|---|
| Hora (UTC) | Qué pasa | De dónde sale |
|---|---|---|
| 2026-12-27T10:18:19.069355 | Primer intento de entrar por SSH desde 198.18.80.66 | auth.log |
| 2026-12-27T10:18:28.052966 | Empieza la fuerza bruta contra el usuario profesor | auth.log |
| 2026-12-27T10:18:40.139169 | Primera entrada como profesor desde 198.18.80.66 | auth.log |
| 2026-12-27T10:18:40.148957 | Se crea la webshell | stat / fecha de la copia (cp -p) de foto-dni.php |
| 2026-12-27T10:18:44 | Primera orden por la webshell (?cmd=id) | access.log |
| 🖊 falta | Recogida de lo volátil y de las copias | 🖊 |

Lo que no lleva hora (y por qué): 

- El crontab de profesor (`*/5 * * * * $HOME/.local/.x/kworkerd ...`) dice cada cuánto reconecta la puerta
  trasera, pero no cuándo se escribió esa línea: para eso hubo que mirar la fecha del propio fichero con
  `stat`, no su contenido.
- La conexión ESTAB de `ss -tunap` dice que hay una conexión abierta ahora mismo hacia 198.18.80.66:4444,
  pero no desde cuándo empezó: solo es una foto del instante en que se miró.
