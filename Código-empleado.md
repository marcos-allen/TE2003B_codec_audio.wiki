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
La función load_image procesa los recursos de imágenes utilizados por el videojuego.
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
...

___
### Función `load_sound(name)`
La función load_sound procesa los recursos de audio utilizados por el videojuego.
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
...

___
### Clase Fist
La clase fist es una de las dos clases creadas para los objetos del videojuego.
``` python
class Fist(pygame.sprite.Sprite):
    """moves a clenched fist on the screen, following the mouse"""

    def __init__(self):
        pygame.sprite.Sprite.__init__(self)  # call Sprite initializer
        self.image, self.rect = load_image("cat_paw.png", -1)
        self.punching = False

    def update(self):
        """move the fist based on the mouse position"""
        pos = pygame.mouse.get_pos()
        self.rect.midtop = pos
        if self.punching:
            self.rect.move_ip(5, 10)
```
hola
``` python
    def punch(self, target):
        """returns true if the fist collides with the target"""
        if not self.punching:
            self.punching = True
            hitbox = self.rect.inflate(-5, -5)
            return hitbox.colliderect(target.rect)

    def unpunch(self):
        """called to pull the fist back"""
        self.punching = False
```
hola

___
### Clase Chimp
La clase fist es una de las dos clases creadas para los objetos del videojuego.
``` python
class Chimp(pygame.sprite.Sprite):
    """moves a monkey critter across the screen. it can spin the
    monkey when it is punched."""

    def __init__(self):
        pygame.sprite.Sprite.__init__(self)  # call Sprite initializer
        self.image, self.rect = load_image("fish.png", -1)
        screen = pygame.display.get_surface()
        self.area = screen.get_rect()
        self.rect.topleft = 10, 10
        self.move = 9
        self.dizzy = False

    def update(self):
        """walk or spin, depending on the monkeys state"""
        if self.dizzy:
            self._spin()
        else:
            self._walk()
```
hola
``` python
    def _walk(self):
        """move the monkey across the screen, and turn at the ends"""
        newpos = self.rect.move((self.move, 0))
        if not self.area.contains(newpos):
            if self.rect.left < self.area.left or self.rect.right > self.area.right:
                self.move = -self.move
                newpos = self.rect.move((self.move, 0))
                self.image = pygame.transform.flip(self.image, True, False)

                """new code: changes Y axis position"""
                max_y = self.area.height - self.rect.height
                new_y = random.randint(0, max_y)
                newpos.top = new_y

        self.rect = newpos
```
hola
``` python
    def _spin(self):
        """spin the monkey image"""
        center = self.rect.center
        self.dizzy = self.dizzy + 12
        if self.dizzy >= 360:
            self.dizzy = False
            self.image = self.original
        else:
            rotate = pygame.transform.rotate
            self.image = rotate(self.original, self.dizzy)
        self.rect = self.image.get_rect(center=center)

    def punched(self):
        """this will cause the monkey to start spinning"""
        if not self.dizzy:
            self.dizzy = True
            self.original = self.image
```
hola

___
### Función main
La clase fist es una de las dos clases creadas para los objetos del videojuego.
``` python
def main():
    """this function is called when the program starts.
    it initializes everything it needs, then runs in
    a loop until the function returns."""
    # Initialize Everything
    pygame.init()
    screen = pygame.display.set_mode((800, 600))
    pygame.display.set_caption("TE2003B")
    pygame.mouse.set_visible(False)
```
hola
``` python
    # Create The Background
    background = pygame.Surface(screen.get_size())
    background = background.convert()
    background.fill((204, 235, 255))

    # Put Text On The Background, Centered
    if pygame.font:
        font = pygame.font.Font(None, 36)
        text = font.render("TE2003B Diseño de sistemas en chip", True, (10, 10, 10))
        textpos = text.get_rect(centerx=background.get_width() // 2)
        background.blit(text, textpos)

    # Display The Background
    screen.blit(background, (0, 0))
    pygame.display.flip()
```
hola
``` python
    # Prepare Game Objects
    whiff_sound = load_sound("miau2.wav")
    punch_sound = load_sound("miau.wav")
    chimp = Chimp()
    fist = Fist()
    allsprites = pygame.sprite.RenderPlain((chimp, fist))
    clock = pygame.time.Clock()
```
hola
``` python
    # Main Loop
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

        # Draw Everything
        screen.blit(background, (0, 0))
        allsprites.draw(screen)
        pygame.display.flip()

    pygame.quit()
```
hola

___
### Llamado a función main
La función main es la encargada de inicializar y ejecutar el juego desarrollado con `pygame`. Este bloque de código se encarga del llamado a la función main cuando el script es ejecutado.
``` python
if __name__ == "__main__":
    main()
```
