## Diseño de la solución propuesta
La metodología que se usó en este proyecto fue la siguiente:

### Análisis del problema

Se debe realizar un videojuego en Python utilizando `pygame`, este  ejecutandose en una Raspberry Pi 4 con una resolución de 800x600 píxeles. El juego debe presentar una imagen u objeto animado que se desplace de manera horizontal variando aleatoriamente en la pantalla. Este debe reaccionar cuando el jugador haga clic sobre él, simulando un golpe. Al hacer clic, el objeto deberá cambiar de comportamiento (ej. girar) y reproducir un sonido. 

### Diseño de la interfaz gráfica

La interfaz gráfica del juego se compone de:

-   Un fondo azul claro con texto centrado.

-   Un sprite de "fist" (este caso una garra de gato) que sigue al mouse.

-   Un sprite de objeto animado que se mueve por la pantalla (en este caso un pez).

-   Sonido cuando se acierta al objeto.

-   Sonido cuando no se acierta.

### Preparación del entorno de trabajo
   - Se verificó que la Raspberry Pi 4 estuviera correctamente alimentada y funcional.
   - Se instalaron las herramientas necesarias en la Raspberry Pi 

### Crear directorio de trabajo o carpeta 

Para ejecutar correctamente el código en Python, se debe crear una carpeta llamada `PyQt_Codec`, dentro de esta carpeta, debe existir un subdirectorio llamado `chimp`, el cual contendrá el archivo `chimp.py` junto con los recursos multimedia utilizados por el juego, es decir, donde se almacenarán todos los archivos necesarios: imágenes (cat_paw.png, fish.png), sonidos (miau.wav, miau2.wav) y el programa principal (chimp.py). 

### Librerías necesarias

Para la correcta ejecución del código es importante tener instaladas las siguientes librerías: 
-   `pygame`<sub>1</sub>: Esta para el manejo de gráficos, sonido y eventos que tendrá el juego.

-   `os`<sub>2</sub>: Utilizada principalmente para manejar rutas de archivos.

-   `random`<sub>3</sub>: Indispensable para determinar posiciones aleatorias del sprite.

   > **Nota**: la versión utilizada en `pygame` es: `pygame 1.9.6`. En caso de no tener instaladas las dependencias instalarlas con los siguientes comandos: `sudo apt update` `sudo apt install python3-pygame`(Linux)

## Diseño
 
Para la creación y diseño del programa, se crea un nuevo archivo `.py` (en nuestro caso `chimp.py`) donde se programa la lógica que hará funcionar la interfaz.  El diseño se divide en dos módulos: Frontend y Backend. 

### Desarrollo del backend

Se utilizaron:

-   Control de eventos (`pygame.event.get()`)

-   Control del estado de los sprites (`Chimp`, `Fist`)

-   Control del sonido e imágenes (función `load_sound`y `load_image()`)

-   Lógica de colisión y respuesta

### Desarrollo del Frontend

Se utilizaron:

-   Una pantalla/interfaz de 800x600 píxeles

-   Fondo y texto de título

-   Sprites animados con diseños

-   Sonidos personalizados al hacer clic

### Ejecución del programa

Para ejecutar el programa, se utilizan los siguientes comandos desde la terminal:

```
bash
cd PyQt_Codec/chimp
python3 chimp.py
```

    > Nota: Si se tiene problemas al ejecutar el código es recomendable que se le otorgen permisos de ejecución. Esto se realiza con  `chmod +x chimp.py`

### Muestra de resultados en Raspberry Pi 4

   Verificación de la interfaz:
   - Se ejecuta el programa en la Raspberry Pi 4.
   - La interfaz gráfica del videojuego es visible y funcional.
   - Se observa el sprite animado desplazándose en la pantalla y reaccionando al hacer clic sobre él. 
   -Se reproduce sonido correspondiente si se acierta o si falla.

---
## Entradas y Salidas del programa

### Entradas 
- **Clic del mouse:** representa la interacción del usuario con los objetos en pantalla. Es detectado mediante eventos de tipo `mousePressEvent` y permite seleccionar o activar elementos del juego, como golpear al personaje objetivo.
  
- **Movimiento del mouse:** es capturado por eventos de tipo `mouseMoveEvent`, y se utiliza para mover el cursor por la interfaz gráfica del juego, permitiendo al usuario apuntar hacia los objetivos.

### Salidas 
- **Imagen del objeto moviéndose:** se presenta mediante un componente visual que actualiza la posición del objeto en la pantalla, creando la ilusión de movimiento.

- **Sonidos correspondientes al golpe o fallo:** cuando el usuario acierta o falla un golpe, se reproduce un archivo de sonido (`.wav`). Esto proporcionando retroalimentación auditiva al jugador.

- **Interfaz gráfica:** toda la interacción del usuario y el comportamiento del juego se muestra a través de una ventana generada, la cual incluye imágenes, texto y animaciones necesarias para el desarrollo del juego.

---
## Condiciones de operación del experimento

Las condiciones de operación del experimento son aquellas que se necesitan para operar y ejecutar de manera correcta el programa realizado. Estas son las siguientes:
- Se debe tener instalado `Python 3` para la ejecución del programa así como `pygame`
- El sistema debe contar con un entorno gráfico funcional para mostrar la interfaz de usuario.
- Requiere un entorno con escritorio y salida gráfica activa.
- La ubicación de archivos necesarios (para el sónido e imágenes) se deben almacenar en el mismo directorio donde se ejecuta el programa.
- El archivo `.py` debe ejecutarse desde la terminal con permisos de lectura de imágenes y sonidos. 
- Se requiere el uso de auriculares o audifonos externos para usar con la Raspberry Pi. 
- El comando para ejecutar el script de Python:
     ```$ python chimp.py```
- Se necesita acceso a la terminal donde se ejecutará el programa.
  
### Especificaciones del sistema

- **Dispositivo:** Raspberry Pi 4  
- **Sistema operativo:** Raspbian Raspberry Pi OS (Legacy, 32-bit) Full, Debian Bullseye. 
- **Modo del sistema operativo:** 32 bits  
- **Arquitectura del procesador:** ARMv8  
- **Lenguaje usado en Raspberry:** Python 3 
- **Permisos:** El programa puede modificar archivos locales.
- **Librerías empleadas:** `pygame`<sub>1</sub>, `os`<sub>2</sub>, `random`<sub>3</sub>.
- **Modo de ejecución:**  Interactivo mendiante la pantalla de juego con mouse.

### Pruebas
Se realizaron pruebas funcionales para comprobar el correcto funcionamiento de cada parte del sistema:

- Carga de imagen personalizada
- Reproducción de sonido
- Interacción mouse-click
- Movimiento del objeto
- Animación fluida


Se validaron los resultados con las imagenes y sonidos seleccionados.

### Estética y ajustes finales
Se aplicaron estilos personalizados:
- Se mejoró el color de fondo para dar un tono más suave.
- Se ajustaron los tamaños de sprites para que se adapten al área de juego.
- Se cambió el texto a "TE2003B Diseño de sistemas en chip" con una fuente legible.
- Los efectos de sonido se grabaron en formato `.wav` y se colocaron en la misma carpeta del script.
---
<sub>1</sub> `Pygame` Es un conjunto de módulos de Python que permiten crear interfaces gráficas de usuario (GUI) usando las herramientas de Qt. Permite construir ventanas, botones, campos de texto, etiquetas y más. Se utilizó para diseñar e implementar la interfaz gráfica del programa.

<sub>2</sub> `os` es una librería estándar de Python que proporciona acceso a variables y funciones del sistema. Se usa, por ejemplo, para controlar argumentos pasados por consola o para cerrar correctamente la aplicación con `sys.exit()`.

<sub>3</sub> `random`  También es una librería estándar de Python. Proporciona funciones para interactuar con el sistema operativo, como manipular rutas de archivos, comprobar la existencia de archivos o directorios, y ejecutar comandos del sistema. En el proyecto, se puede usar para verificar si un archivo existe o para crear nuevas rutas.
