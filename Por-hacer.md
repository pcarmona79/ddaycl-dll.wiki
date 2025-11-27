- Cuando quedas sangrando te puedes quedar quieto y no te morirás nunca. Pero se puede evitar y seguir moviéndose pulsando rápidamente la tecla W. Si se mezcla con saltos, eso permite seguir avanzando como si nada. Se propone cambiar el sangrado para que no se pueda detener mientras se queda quieto, pero se reduce su daño y se aumenta el tiempo en que se descuenta vida.

- El airstrike es muy lento desde que aparece el avión y permite que se pueda escapar sin mayores problemas. Se propone aumentar la velocidad del avión y la caída de las bombas.

- Revisar cómo se calcula el movimiento `ent->client->movement` ya que si se pulsan rápido los botones de movimiento éste no marca como que se está moviendo el jugador, lo que hace que no se siga desangrando.

- Enviar comando para sacar screenshots o iniciar demo a los players que tienen seteado la variable "uf".

- Al morir el soldado debería botar también todos sus cuchillos, si lleva más de 2.

- No se considera el ángulo dado en el mapa al hacer respawn a un jugador. Debería cambiarse la vista a la designada por el creador del mapa. El valor que proviene del mapa se encuentra en ent->s.angles pero por lo general viene en grados sexagesimales, habría que convertirlo al menos a coordenadas (x,y). Pero se debe descifrar cómo se puede cambiar la vista del usuario desde el código.

- ~~En SP_worldspawn() de g_spawn.c se están fijando las cvars knifefest y swords a 0. Remover ya que por defecto están a 0 y esto las desactiva cada vez que se carga un mapa.~~

- ~~Hacer que el mensaje de las rachas aparezca en los logs del servidor.~~

- ~~Drop_Shot() no bota la granada viva pero sí una granada nueva.~~