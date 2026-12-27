# Auditoría de seguridad · Autoescuela Faro

**Auditor/a:** ✍️ Adrián Márquez Rodríguez
**Autorización:** firmada por la gerencia de la Autoescuela Faro el 11/1/2027.
**Alcance:** la red de servidores, solo dos máquinas: la web (10.80.1.10) y el servidor de datos (10.80.1.20).
Caja gris: se sabe qué máquinas hay, pero no cómo están configuradas. Sin tirar servicios, sin borrar ni cambiar nada.
La plataforma de teórica (balanceadores y nodos) **no** entra: se revisa aparte.

## Pruebas

Detrás de los dos puntos, **solo el dato**: sin la orden, sin la ruta y sin explicaciones.

- A2 · Fichero con datos de alumnos que se ve en la web: alumnos-2026.csv
- A2 · Contraseña del usuario profesor en la web: volante1
- A2 · Versión del servicio que contesta sin contraseña en datos: 8.0.2

## Hallazgos

De más grave a menos (se ordenan moviendo filas enteras). La nota, con punto; la gravedad, con la palabra de su tramo.

| ID | Máquina | Qué pasa | CVSS | Gravedad |
|---|---|---|:-:|---|
| H4 | | 10.80.1.20 |El servicio del puerto raro (6390) contesta sin pedir contraseña | 9.8 | Crítica|
| H3 | | 10.80.1.10 |La contraseña del usuario profesor es débil (la sacó hydra del diccionario) |8.1 |Alta |
| H2 | | 10.80.1.10 |El listado de directorios está activo y deja leer un fichero con datos de alumnos |7.5 | Alta |
| H1 | 10.80.1.10 | 👀 Nginx dice su versión en la cabecera Server (nginx/1.26.3): el atacante sabe qué fallos buscar | 5.3 | Media |

## Recomendaciones

Una por hallazgo, en una línea: qué hay que cambiar.

- H1: 👀 `server_tokens off;` en Nginx.
- H2: autoindex off; en Nginx y sacar ese fichero de una carpeta pública.
- H3: contraseñas más robustas (o entrar por clave SSH en vez de contraseña) y Fail2ban.
- H4: requirepass en Redis y que escuche solo en localhost, nunca en la red.

## El IDS que propongo

- Dónde: Un NIDS en la red de servidores (10.80.1.0/24), vigilando el tráfico hacia la web y el servidor de datos.
- Cómo detecta: por firmas, reconoce patrones conocidos como un escaneo de puertos o muchos intentos de SSH seguidos (lo que has hecho tú con nmap y hydra).
- Qué hace: Un IDS que solo avisa, no un IPS que corte. Si cortara, arriesgas bloquear por error a un alumno o profesor que simplemente falló la contraseña.

## Resumen para la gerencia

✍️ Tres o cuatro frases sin palabras técnicas: qué es lo más grave, qué puede pasar y qué hay que hacer primero.

La web de la autoescuela deja ver sin permiso un fichero con datos de alumnos, y uno de los ordenadores del servidor tiene una puerta abierta de par en par por la que cualquiera de Internet podría leer o borrar información. Además, una de las contraseñas es tan sencilla que se adivina en menos de un minuto. Si no se arregla, alguien podría llevarse o destruir los datos de alumnos y profesores. Lo primero que hay que hacer es cerrar esa puerta abierta y cambiar esa contraseña.