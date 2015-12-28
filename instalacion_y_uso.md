Cómo instalar el programa 
==

La última versión de COMPI puede descargarse de su [espacio](http://forja.guadalinex.org/repositorio/frs/?group_id=31&release_id=136) en la [Forja del Software Libre de Guadalinex](http://forja.guadalinex.org/). Una vez pasada la etapa de pruebas se empaquetará para su inclusión en los repositorios oficiales.


Las dependencias del programa son:


* python2.6
* python-gconf
* python-imaging
* python-gtk2
* python-xml
* festival
* pygame

Para instalar desde el código fuente del programa debe seguir los siguientes pasos:


1. Descomprima el contenido del archivo tar.gz. Puede utilizar el Gestor de archivos comprimidos desde un terminal ejecutar el comando <code>tar xvzf COMPI-beta_2.tar.gz</code>
2. Abra un terminal y desplácese a la carpeta descomprimida. Ejecute entonces el comando <code>sudo python setup.py install</code>. Si a todo ha ido bien ya estará instalado el programa en su ordenador.

Cómo usar el programa 
==

Tras la instalación se añadirá un lanzador para COMPI en el menú Aplicaciones&gt;&gt;Accesibilidad desde donde podrá ejecutar el programa.


Al arrancar el programa escuchará una locución dándole la bienvenida. Si no la escucha es posible que haya algún problema con el sintetizador de voces de festival. Verá una ventana inicial similar a la siguiente:

![](http://forja.guadalinex.org/webs/compi/capturas/inicio.png)
El funcionamiento de COMPI se basa en el uso de ''Mosaicos''. Los mosaicos son cuadrículas compuestas por diversos botones que al ser pulsados ejecutan una acción concreta, fundamentalmente componer un mensaje. Existen 3 tipos de mosaicos:


* **Mosaico Inicial**: Es el mosaico de la ventana inicial y contiene pulsadores para las opciones más comunes como son crear un nuevo mosaico, abrir uno ya existente, pasar a pantalla completa o salir del programa. También permite ejecutar directamente algunas de las opciones de accesibilidad en caso de que esté instalados los [[applets de accesibilidad|applets]]. Finalmente existen también un área reservada personalizable para enlaces rápidos a los mosaicos.
* **Mosaicos normales**: Estos serán los archivos habituales que use el programa. Estarán compuesto por un número variable de botones y pueden ser modificados tanto en apariencia como en contenido.
* **Mosaico de contactos**: Este mosaico especial se abrirá cuando desee enviar un mensaje vía correo electrónico. Debe ser inicializado con los nombres y las direcciones de correo de los destinatarios.

Los mosaicos están compuestos pulsadores. La acción por defecto de los pulsadores será reproducir su contenido y añadirse al área de mensajes, excepto con los contactos que tienen como función enviar dicho mensaje por correo electrónico.


Los contenidos de los pulsadores que pueden ser editados son:

![](http://forja.guadalinex.org/webs/compi/capturas/edit_pul.png)
* **Nombre**: Será el nombre visible del botón y el contenido que se añada al área de mensaje. Se aconseja que terminen siempre con un espacio en blanco para poder formar frases coherentes. Se permite también personalizar la apariencia del mismo.
* **Pronunciación**: La acción por defecto al pulsar un botón es que este campo se envíe al sintetizador de voces de festival.
* **Sonido**: Al pulsar el botón se producirá el contenido del fichero mp3 u ogg que se haya seleccionado.
* **Imagen**: Permite especificar la imagen o pictograma del botón.
* **Enlace a mosaico**: al pulsar el botón se abrirá el mosaico que se haya seleccionado permitiendo crear interconexiones entre los mosaicos. En el mosaico de contactos este campo es sustituido por la dirección de correo electrónico al que se enviará el mensaje.
* **Color de fondo** y **color del texto** del botón.
