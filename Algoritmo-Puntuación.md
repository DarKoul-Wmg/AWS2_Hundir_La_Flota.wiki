# Descripción general:

```javascript
### timerPoints = 100000 * ((9 / Math.pow(100, (totalSeconds / 300))) + 1);
```

Esta fórmula añade un multiplicador a un valor inicial, que es 100,000.
Comportamiento:
* Cuando totalSeconds = 0, el multiplicador es cercano a 10.
* A medida que avanza totalSeconds, el multiplicador se aproxima a 1.

# Formula de las Rachas:
* Al fallar una celda, multiplicamos los puntos de aciertos por la racha existente.
* Comparamos si la racha actual es mayor que la racha máxima de la partida; si es así, la almacenamos y reiniciamos la racha a 0: 

***
```javascript
lastHit = false;
if (streak > maxStreak) {
   maxStreak = streak; // Guardar racha máxima para aplicarla al final de la partida
}
if (streak > 0) {
     actionPoints = actionPoints * streak; // Al finalizar la racha existente, multiplicar puntos de aciertos por racha y reiniciar la racha a 0
}
streak = 0;
actionPoints = actionPoints - 250; // Restamos 250 puntos por fallo

```
***

# Total de la puntuación:
Si el jugador gana los puntos totales que pasarán al ranking son la suma de:
* Puntos de tiempo + (Puntos de celdas * Racha actual)
* Todo esto se multiplica por la racha máxima de la partida.
* También se suman 200.000 puntos extra por victoria.

***
``` javascript
stopChronometer(); // Paramos el reloj
if (streak == 0) {
    streak = 1; // Vamos a multiplicar la racha actual, así que debemos evitar el 0
}
let totalPoints = 200000+(roundedPoints + (actionPoints * streak)) * maxStreak;
```
***
