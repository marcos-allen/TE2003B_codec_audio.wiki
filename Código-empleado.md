### Descripción del archivo chimp.py

Este archivo contiene el código Python que toma como referencia un [ejemplo de pygame](https://www.pygame.org/docs/tut/chimp.py.html), y el cual, fue modificado para cumplir con los requisitos solicitados, cambiando el tamaño del área del juego y aspectos visuales y sonoros del mismo.

La interfaz se basa en la librería `pygame`, que es una opción para el diseño de una GUI intuitiva, a través de una librería empleada en un lenguaje de alto nivel (Python) y su conexión con la tarjeta de video a través de comandos básicos.

___
### Librerías
El código emplea la importación de tres librerías:
``` python
import os, pygame, random
```
- `os` permite la interacción entre el código y el sistema operativo (como manipular archivos y carpetas).
- `pygame` perimte crear videojuegos 2D a través de la creación de interfaces con animaciones, uso de audio e interactividad con el teclado y el mouse.
- `random` permite la generación de números aleatorios.

___
### Configuraciones iniciales
Las configuraciones iniciales permiten verificar que las herramientas de la librería `pygame` puedan ser utilizadas correctamente, esto con los ifs que ayudan a detectar si los módulos de la librería que se encargan de las fuentes tipográficas y el audio no funcionan;
``` python
if not pygame.font:
    print("Warning, fonts disabled")
if not pygame.mixer:
    print("Warning, sound disabled")

main_dir = os.path.split(os.path.abspath(__file__))[0]
data_dir = os.path.join(main_dir, "/home/pi/Desktop/PyQt_Codec/chimp")
```
Posteriormente, se utiliza la librería `os` para determinar el directorio principal y el directorio donde se encuentran los datos como las imágenes y el audio utilizados en el videojuego.

___
### Función `load_image(name, colorkey=None)`
La función load_image procesa las imágenes utilizadas por el videojuego, localizándolas en el directorio indicado previamente.
``` python
def load_image(name, colorkey=None):
    fullname = os.path.join(data_dir, name)
    image = pygame.image.load(fullname)
    image = image.convert()

    if colorkey is not None:
        if colorkey == -1:
            colorkey = image.get_at((0, 0))
        image.set_colorkey(colorkey, pygame.RLEACCEL)
    return image, image.get_rect()
```

___
### Función `load_sound(name)`
La función load_sound procesa los recursos de audio utilizados por el videojuego, localizándolos en el directorio indicado previamente.
``` python
def load_sound(name):
    class NoneSound:
        def play(self):
            pass

    if not pygame.mixer or not pygame.mixer.get_init():
        return NoneSound()

    fullname = os.path.join(data_dir, name)
    sound = pygame.mixer.Sound(fullname)

    return sound
```

___
### Clase Fist
La clase Fist es una de las dos clases creadas para los objetos del videojuego. En el resultado final, es representado visualmente por una imagen de una pata de gato. Esta clase mueve al objeto (gato) a través de la pantalla siguiendo los movimientos del mouse.

La clase comienza con su constructor que permite inicializar los sprites para obtener las animaciones del objeto, y también carga la imagen del gato. Asimismo, define el atributo "punching" como falso, el cual como se menciona más adelante está relacionado con las acciones del usuario con el clic del mouse.
``` python
class Fist(pygame.sprite.Sprite):

    def __init__(self):
        pygame.sprite.Sprite.__init__(self)
        self.image, self.rect = load_image("cat_paw.png", -1)
        self.punching = False
```
El método update de la clase permite que el objeto se mueva a través de la pantalla con base en la posición del mouse, lo que permite que el usuario tenga el control.
``` python
    def update(self):
        """move the fist based on the mouse position"""
        pos = pygame.mouse.get_pos()
        self.rect.midtop = pos
        if self.punching:
            self.rect.move_ip(5, 10)
```
El método punch regresa verdadero cuando el objeto colisiona con el objetivo, en otras palabras cuando el gato consigue atrapar al pez. Para esto, asigna un valor de verdadero al atributo punching y requiere recibir como parámetro al objeto correspodiente al objetivo para detectar el hitbox y saber si ha habido una colisión o no. Como se menciona más adelante en la explicación de la función main, este método se activa con el clic del mouse y dependiendo del valor regresado por el método el main se encarga de reproducir uno de los dos posibles audios.
``` python
    def punch(self, target):
        if not self.punching:
            self.punching = True
            hitbox = self.rect.inflate(-5, -5)
            return hitbox.colliderect(target.rect)
```
El método unpunch se llama para "jalar el puño de regreso", lo que regresa el objeto a su estado default. A nivel código asigna un valor de falso al atributo punching, y como se menciona más adelante, este método se llama cuando el botón del mouse deja de ser presionado (o en otras palabras, cuando se suelta el clic).
``` python
    def unpunch(self):
        self.punching = False
```

___
### Clase Chimp
La clase Chimp es la otra clase creada para los objetos del videojuego. En el resultado final, es representado visualmente por una imagen de un pescado. Esta clase mueve al objeto (pescado) a través de la pantalla de forma horizontal, y se modificó para que también permitiera un movimiento vertical; asimismo, gira cuando es atrapado (con un clic del mouse).

La clase comienza con su constructor que permite inicializar los sprites para obtener las animaciones del objeto, y también carga la imagen del pescado. Asimismo, define varios parámetros donde se resaltan el área del objeto la cual es importante para las interacciones del usuario, y el atributo "dizzy" (con un valor inicial de falso) que es utilizado por la lógica de control del objeto.
``` python
class Chimp(pygame.sprite.Sprite):

    def __init__(self):
        pygame.sprite.Sprite.__init__(self)
        self.image, self.rect = load_image("fish.png", -1)
        screen = pygame.display.get_surface()
        self.area = screen.get_rect()
        self.rect.topleft = 10, 10
        self.move = 9
        self.dizzy = False
```
Después, se define el método update para la clase, que se encarga del control del objeto dependiendo del atributo dizzy (activado cuando el usuario hace clic sobre el pescado); de este modo, cuando es verdadero, el objeto gira y cuando es falso camina, esto a través de otros métodos de la clase que se definen más adelante.
``` python
    def update(self):
        """walk or spin, depending on the monkeys state"""
        if self.dizzy:
            self._spin()
        else:
            self._walk()
```
El método walk permite que el objeto (pescado) se mueve sobre la pantalla. En el código original el funcionamiento hacía que el objeto se moviera de forma horizontal en la pantalla, manteniendo su posición horizontal; y, que cuando alcanzara los límites de la pantalla, girará y continuara sobre la línea en sentido contrario. Esto, se lograba actualizando la posición en x cuando se alcanzarán los límites, y cambiando el sentido del movimiento con signos.

El código agregado permite que al objeto desplazarse por toda la pantalla, agregando lógica para el desplazamiento de forma vertical. En este caso, se mantuvo el código original, sin embargo se agregaron nuevas líneas de código que permiten generar una posición aleatoria en el eje vertical cuando el pescado alcance los límites horizontales; es decir, cuando el pescado llegue a los bordes de la ventana, continuará moviéndose en sentido contrario al que llevaba sobre una posición aleatoria en el eje Y.
``` python
    def _walk(self):
        newpos = self.rect.move((self.move, 0))
        if not self.area.contains(newpos):
            if self.rect.left < self.area.left or self.rect.right > self.area.right:
                self.move = -self.move
                newpos = self.rect.move((self.move, 0))
                self.image = pygame.transform.flip(self.image, True, False)

                #new code
                max_y = self.area.height - self.rect.height
                new_y = random.randint(0, max_y)
                newpos.top = new_y

        self.rect = newpos
```
El método spin hace que el objeto con la imagen del pescado gire, esto se logra con una animación donde la imagen se rota sobre su propio eje.
``` python
    def _spin(self):
        center = self.rect.center
        self.dizzy = self.dizzy + 12
        if self.dizzy >= 360:
            self.dizzy = False
            self.image = self.original
        else:
            rotate = pygame.transform.rotate
            self.image = rotate(self.original, self.dizzy)
        self.rect = self.image.get_rect(center=center)
```
Finalmente, el método `punched` causa que el objeto (pescado) comience a girar (con el método spin), esto cambiando el valor del atributo dizzy de falso a verdadero. Este método, como se define dentro de la función main, ocurrira cuando el usuario haga clic con el mouse sobre el objeto .
``` python
    def punched(self):
        if not self.dizzy:
            self.dizzy = True
            self.original = self.image
```

___
### Función main
La función main es llamada cuando el programa comienza y se encarga de inicializar diversos parámetros y después el programa ejecuta un bucle. Esta función comienza con la inicialización con la librería `pygame`, también define el tamaño de la pantalla de 800x600 píxeles, define la leyenda de la ventana como "TE2003B" y hace que el mouse sea invisible (ya que controla al gato como se explicó previamente).
``` python
def main():
    pygame.init()
    screen = pygame.display.set_mode((800, 600))
    pygame.display.set_caption("TE2003B")
    pygame.mouse.set_visible(False)
```
Posteriormente, dentro de la función main se crea el fondo con un color azul claro de RGB(204, 235, 255) y crea el texto "TE2003B Diseño de sistemas en chip" con un tamaño 36 que va a aparecer arriba en el centro del fondo, y finalmente muestra el fondo creado en la ventana.
``` python
    background = pygame.Surface(screen.get_size())
    background = background.convert()
    background.fill((204, 235, 255))

    if pygame.font:
        font = pygame.font.Font(None, 36)
        text = font.render("TE2003B Diseño de sistemas en chip", True, (10, 10, 10))
        textpos = text.get_rect(centerx=background.get_width() // 2)
        background.blit(text, textpos)

    screen.blit(background, (0, 0))
    pygame.display.flip()
```
Después en la función se preparan los objetos utilizados en el juego, se cargan los audios .wav utilizados y se instancian las clases creadas anteriormente (Chimp y Fist) para crear los objetos del juego, es decir el gato y el pescado.
``` python
    whiff_sound = load_sound("miau2.wav")
    punch_sound = load_sound("miau.wav")
    chimp = Chimp()
    fist = Fist()
    allsprites = pygame.sprite.RenderPlain((chimp, fist))
    clock = pygame.time.Clock()
```
El juego se ejecuta dentro de un bucle infinito (`while True`), y para salir del juego se puede salir con el botón de cerrar de la ventana o presionando la tecla "esc". Asimismo, aquí se agrega la lógica con el mouse que permite al jugador (representado por el gato) atrapar al pescado, y también se reproducen los audios correspondientes para cada acción, dependiendo de si se ha atrapado o no el pescado; además, también se actualizan los sprites "dibujando" en la ventana durante la ejecución, lo que permite obtener las anaimaciones del juego.
``` python
    going = True
    while going:
        clock.tick(60)

        # Handle Input Events
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                going = False
            elif event.type == pygame.KEYDOWN and event.key == pygame.K_ESCAPE:
                going = False
            elif event.type == pygame.MOUSEBUTTONDOWN:
                if fist.punch(chimp):
                    punch_sound.play()  # punch
                    chimp.punched()
                else:
                    whiff_sound.play()  # miss
            elif event.type == pygame.MOUSEBUTTONUP:
                fist.unpunch()

        allsprites.update()

        screen.blit(background, (0, 0))
        allsprites.draw(screen)
        pygame.display.flip()

    pygame.quit()
```

___
### Llamado a función main
La función main es la encargada de inicializar y ejecutar el juego desarrollado con `pygame`. Este bloque de código se encarga del llamado a la función main cuando el script es ejecutado.
``` python
if __name__ == "__main__":
    main()
```
