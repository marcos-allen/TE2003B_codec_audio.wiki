---
### Resultados
Una vez realizada la conexión, se abre una terminal en la Raspberry, nos movemos a la carpeta donde se encuentra nuestro programa en Python y lo ejecutamos en terminal con `python uart.py`. 

Una vez ejecutados los programas correspondientes en el Arduino y la Raspberry Pi, se obtuvieron los siguientes resultados:   

![uart1](https://github.com/user-attachments/assets/3c85b3e1-ffbf-4cfb-9d5f-fd0e85252a90)




### Mensajes recibidos correctamente

Como se observa los 7 mensajes enviados desde el Arduino fueron recibidos de forma satisfactoria en la Raspberry Pi a través del puerto UART. A continuación se muestra un ejemplo de la salida en pantalla:

_Mensaje 1_: Hola mundo <br>
_Mensaje 2_: Equipo 4 <br>
_Mensaje 3_: Tania <br>
_Mensaje 4_: Jose <br>
_Mensaje 5_: Marcos <br>
_Mensaje 6_: Reto Mbot <br>
_Mensaje 7_: Utimo mensaje <br>

### Análisis del comportamiento

- No se detectó pérdida de datos ni caracteres corruptos en la transmisión
- El retardo entre mensajes permitió una lectura clara y ordenada en la Raspberry
- La sincronización entre emisor (Arduino) y receptor (Raspberry Pi) fue exitosa usando una tasa de baudios de  ```9600 bps```

### comparación de resultados esperados vs resultados obtenidos

| Mensaje Esperado                        | Mensaje Obtenido                       | Ejecución      |
|----------------------------------------|-----------------------------------------|-------------|
| Hola mundo                             | Hola mundo                              | Ejecutado correctamente  |
| Equipo 4                               | Equipo 4                                | Ejecutado correctamente  |
| Tania                                  | Tania                                   | Ejecutado correctamente   |
| Jose                                   | Jose                                    | Ejecutado correctamente   |
| Marcos                                 | Marcos                                  | Ejecutado correctamente   |
| Reto MBot                              | Reto MBot                               | Ejecutado correctamente   |
| Utimo Mensaje                          | Ultimo Mensaje                          | Ejecutado correctamente   |


### Definición de errores de medición

Podemos ver que la transmisión de datos fue correcta, sin embargo se consideraron posibles fuentes de error que podrían afectar la recepción, a continuación se muestran los siguientes:

- **Errores de sincronización UART:** si los baudios (baud rate)entre el emisor y receptor no coinciden, se generan errores de carácter ilegible (no sucedió en esta práctica, pero se contempló).
- **Ruido en la línea de transmisión:** Puede haber errores por interferencia en la intercomunicación, en este caso no se observaron errores provocados por interferencia, ya que se utilizó comunicación por USB.
- **Errores en el cableado:** se validó con pruebas individuales antes de la transmisión completa.

---
### Calibración y validación

Para minimizar errores:

- Se puede verificar el puerto UART activo en la Raspberry con:
  ```bash
  dmesg | grep tty

