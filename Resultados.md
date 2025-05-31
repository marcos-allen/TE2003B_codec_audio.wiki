---
### Resultados
Una vez completado el código, abrimos una terminal en la Raspberry, nos movemos a la carpeta donde se encuentra nuestro programa en Python y lo ejecutamos en terminal con `python chim.py`. 

![1](https://github.com/user-attachments/assets/b5d0619d-836e-4ee1-be1f-bc3b689febd3)


### Ejecución del juego

Una vez ejecutado `python chim.py`, el juego se ejecuta en una ventana de 800x600 píxeles, en donde se muestra el sprite, es decir, se muestra la manito del gato y la figura del pescado. Durante la demostración del sistema se observaron los resultados esperados: se observa el sprite animado desplazándose en la pantalla y el sistema reaccionando al hacer clic sobre él, dicha reacción esperada fue la emisión del sonido correspondiente si se acierta o si falla al tratar de atrapar al pescado.
![2](https://github.com/user-attachments/assets/206c0ac1-f90a-4b74-b241-6f92544a0eca)

Para una mejor visualización del sistema y la demostración de audio, se ejecutó el mismo programa en una computadora con sistema operativo Windows, dándonos los resultados esperados, dicho video se encuentra en el siguiente [link.](https://youtu.be/dHULp718oFY)


### Definición de errores de medición
Se puede observar que la ejecución del sistema fue correcta; sin embargo, se consideran posibles fuentes error que podrían afectar a la correcta ejecución del mismo, a continuación se muestran los siguientes:
- **Errores de posicionamiento:** Este ocurre cuando el sprite se sale de los límites de la ventana.

- **Errores de la velocidad de la animación:** Esto ocurre cuando no se usa de manera adecuada `pygame.timeCLock()` que puede causar que el sprite se mueva más rápida o más lenta.

