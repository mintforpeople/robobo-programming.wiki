# Tutorial de calibración de la cámara #

Para que los sensores de cámara puedan funcionar correctamente, es necesario una calibración de la misma. Esto es debido a que los sensores de cámara y las opticas de cada smartphone son diferentes, y aunque se proporciona una calibración por defecto, esta puede no funcionar bien o directamente no funcionar en algunos dispositivos.

## Como calibrar la cámara

Desde la pantalla principal de la aplicación se le da al botón setup:

<img src="https://github.com/mintforpeople/robobo-programming/wiki/images/Camera%20Calibration/main-menu.png" width="200" alt="Main menú" style="text-align:center;">


Desde el menu de opciones se selecciona "Camera Calibration"

![Options menu](https://github.com/mintforpeople/robobo-programming/wiki/images/Camera%20Calibration/options-menu.png)

Una vez iniciado el proceso de calibración se nos mostrará esta pantalla:

![Select color](https://github.com/mintforpeople/robobo-programming/wiki/images/Camera%20Calibration/select-color.png)

Todo el proceso es guiado por una serie de mensajes que se le muestran al usuario.
El primer paso es seleccionar uno de los cuatro colores posibles, rojo, verde, azul o un color personalizado.
En este ejemplo seleccionamos el verde:

![Green Selected](https://github.com/mintforpeople/robobo-programming/wiki/images/Camera%20Calibration/green-selected.png)

Una vez seleccionado el color, se coje el objeto con el que se realizará la calibración, en este caso una pelota verde, se centra dentro del circulo incluyendo todas las posibles variaciones del color pero sin capturar el fondo. Una vez en posición se le da al boton "Calibrar":

![Green Calibration](https://github.com/mintforpeople/robobo-programming/wiki/images/Camera%20Calibration/green-calibration.png)

Para comprobar que el color está bien calibrado pulsamos el botón "Preview" que nos mostrará la silueta del objeto que "ve" nuestra camara:

![Green Preview](https://github.com/mintforpeople/robobo-programming/wiki/images/Camera%20Calibration/green-preview.png)

Una vez obtenemos una silueta clara que se corresponda con el objeto objetivo realizamos el mismo proceso para el resto de colores.
Por último, para guardar la calibración realizada, se le da al boton "Save" que guarda los datos y finaliza la sesión de calibración.