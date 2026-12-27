# A6 · La respuesta al incidente

Cada paso, con la orden exacta que has usado y lo que has visto.

1. **Contener** (que deje de hacer daño ya): 
   kill 4148
   crontab -r -u profesor
   pkill -9 -f kworkerd
   (el crontab llevaba un rato activo, reconectando cada 5 min, así que había varias copias del
   proceso vivas a la vez; matar el PID visto en `ss -tunap` no basta, hay que matarlas todas)

2. **Erradicar** (quitar lo que ha dejado el atacante): 
    rm -f /var/www/faro/subidas/foto-dni.php
    rm -rf /home/profesor/.local/.x

3. **Recuperar** (que no pueda volver a entrar igual): 
    passwd profesor

    Contraseña Profesor: Profesor1234_

4. **Comprobar** (cómo sabes que se ha ido y que la web sigue funcionando): 
    pgrep -f kworkerd        → vacío
    ss -tunap | grep 4444    → solo TIME-WAIT (conexiones cerrándose, no procesos activos)
    crontab -l -u profesor   → no crontab for profesor
5. **Aprender** (qué lo habría cortado y a quién hay que avisar): ✍️

- La entrada se hizo posible por la contraseña débil de `profesor` (H3 del A2): si hubiera sido larga,
     o si el SSH solo aceptara clave en vez de contraseña, la fuerza bruta no habría funcionado.

- Las reglas del SIEM del A4 (100010 y 100011) habrían avisado en el momento mismo de la entrada por
     SSH desde Internet y en el primer uso de la webshell, en vez de enterarnos después mirando los logs
     a mano: hay que tenerlas aplicadas siempre, no solo durante la auditoría.
     
- A quién avisar: a la gerencia de la Autoescuela Faro (es su decisión qué se cuenta a los alumnos);
     al profesor cuya cuenta se usó, para que sepa que no fue un fallo suyo sino una contraseña débil;
     y, si el fichero `alumnos-2026.csv` tiene datos personales de alumnos, puede ser obligatorio
     notificarlo a la Agencia Española de Protección de Datos (lo que marca la UD12).