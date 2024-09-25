La mision dispone de un sistema automatico de guardado de partida. Esto significa que cada 30 minutos se gaurdara el avance de la mision en el servidor.
Cuando se haga un reseteo de la partida o se caiga el servidor, se podra recuperar la ultima partida guardad, asi no se perdera el avance de la misma.

El GM no debe configurar nada, es automatico.

El encargado del servidor, sera el que mantendra la limpieza y gestion de los archivos que se generan con el guardado automatico.
Se generan 3 archivos de 30 minutos de diferencia entre ellos, asi que el encargado podra eliminar los mas antiguos, manteniendo asi un servidor limpio.

En caso de querer empezar la partida de cero, simplemente el GM debera hacer un #restart y se pondra una nueva mision. Si antes de 30 minutos se vuelve a realizar un restart, esta ultima no se habra guardado, perdiendo el avance de la partida que se haya conseguido.