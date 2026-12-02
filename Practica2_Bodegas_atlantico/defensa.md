# Defensa · Variante 1
## Paso 1 · La avería
- Pruebas que se pusieron en rojo:A5,A5b,A6,A6b
- Qué miré para encontrarla (orden y lo que vi):Comprobé el Bloque A y el B para ver el fallo y me daba todo el Bloque A5 y A6 con error. Me fuí a las lineas que correspondian con dicho fallo, y corregí poniendo iffname $DMZ para que se situara en la tienda online.
- Qué estaba mal y por qué rompía esas pruebas:Que faltaba situarse en la tienda online para que esa regla se efectuara.
- Cómo lo arreglé:Poniendo iffname $DMZ para que se situe en la tienda online.
## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala):ip saddr $ENOLOGA ip daddr $TIENDA tcp dport 80 accept comment "Paso b Variante 1"
- En qué tabla y cadena, y por qué ahí:En forward y la he puesto al final porque no hay ninguna que la rechaze.
- Lo que sale en la comprobación:Tienda online de Bodegas Atlantico · producto 
- Pruebas del comprobador que cambian, y por qué:No cambia nada, todo esta bien(menos A4b y A7 que ya me daba el fallo justo antes del examen)