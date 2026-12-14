## <FONT COLOR=#007575>**Donde encontrarlo**</font>

![Logo](../img/uB/rabbit.png){ align=left }  
**Versión estable MicroBlocks**

* [https://microblocks.fun/downloads/latest/](https://microblocks.fun/downloads/latest/){:target="_blank"}
* [https://microblocks.fun/run/microblocks.html ](https://microblocks.fun/run/microblocks.html){:target="_blank"}

**Versión piloto MicroBlocks**

* [https://microblocks.fun/downloads/pilot/](https://microblocks.fun/downloads/pilot/){:target="_blank"}
* [https://microblocks.fun/run-pilot/microblocks.html](https://microblocks.fun/run-pilot/microblocks.html){:target="_blank"}

## <FONT COLOR=#007575>**Configuración**</font>
### <FONT COLOR=#AA0000>Ejecutar MicroBlocks en el navegador</font>
Si se ejecuta MicroBlocks en un navegador Chromium, Chrome o Edge no es necesario instalar el programa en el ordenador; simplemente haz clic en el botón "Run" (![](../img/uB/B_Run.png)) en la parte superior derecha de la barra de navegación. Esto abrirá la última versión estable de MicroBlocks. Si lo que se pretende es trabajar con la versión piloto hay que dirigirse a [Downloads](https://microblocks.fun/download) y proceder con la ejecución en el navegador (![](../img/uB/B_RunPilot.png)).

La ejecución de MicroBlocks en el navegador evita la necesidad de instalar una aplicación convencional.

### <FONT COLOR=#AA0000>Aplicación web MicroBlocks</font>
Para mayor comodidad, se puede guardar una copia de MicroBlocks como una "aplicación web progresiva (progressive web app)" que se puede iniciar como una aplicación convencional. Una vez guardada, la aplicación web de MicroBlocks ¡puede ejecutarse incluso sin conexión!

En la red podemos encontrar suficiente información si queremos profundizar mas sobre que es y como funciona una [Aplicación web progresiva](https://es.wikipedia.org/wiki/Aplicaci%C3%B3n_web_progresiva).

Para guardar la aplicación web MicroBlocks, ejecuta MicroBlocks en tu navegador y luego haz clic en el botón de instalación en la parte superior derecha de la barra de URL del navegador:

![Instalar MicroBlocks](../img/uB/instal.png)  

Tras hacer clic en el icono se da la opción de instalar o cancelar la operación:

![Instalar MicroBlocks](../img/uB/instalar.png)  

Si se elige instalar se instalará la aplicación web y se abrirá MicroBlocks en una nueva ventana:

![MicroBlocks instalado](../img/uB/instalado.png)  

Desde la barra de título de la aplicación podemos acceder a las opciones de configuración, entre las que se encuentra la opción de desinstalar la nueva aplicación web progresiva.

![Opciones aplicación web progresiva](../img/uB/opcioneswebprog.png)  

Con la aplicación instalada la barra de navegación muestra un nuevo icono indicativo desde el que podemos elegir la aplicación web progresiva que abrir, como se muestra en la imagen siguiente:

![Abrir aplicación web progresiva](../img/uB/Abrirwebprog.png)  

### <FONT COLOR=#AA0000>Instlación de MicroBlocks</font>
Cuando accedemos a la pestaña de [descargar](https://microblocks.fun/download) de MicroBlocks.fun se nos presenta la última versión estable disponible para nuestro sistema operativo, Linux en mi caso:

![Microblocks.fun/Download](../img/uB/ultima_version_estable.png)  

También tenemos disponibles mas opciones, tanto de descarga como versiones anteriores, pero centramos la atención en (![](../img/uB/B_Download_pilot.png)) que nos presenta un árbol de directorios de descarga de la versión pilot:

![Índice de descargas de pilot](../img/uB/indice_descargas_pilot.png)  

Escogemos la opción que mas se adapte a nuestras necesidades y ya tendremos nuestra versión piloto en local.

### <FONT COLOR=#AA0000>Configuración Linux</font>
Para usar Bluetooth Low Energy (BLE) en el navegador Chromium o Chrome en Linux, hay que habilitar una bandera (flag) ya que, al momento de escribir este artículo, Web Bluetooth todavía es experimental en la versión Linux de estos navegadores.

En el apartado **Web Serial ESPTool** están todos los detalles para buscarla y habilitarla.

Si MicroBlocks no se conecta a la placa, asegúrate de haber reiniciado el sistema después de ejecutar el instalador. Luego ejecuta:

````sh
groups
````

para verificar que estás en los grupos dialout y tty.

Si no estás en los grupos dialout y tty, puedes agregarte manualmente haciendo lo siguiente:

````sh
sudo usermod -a -G dialout <tu nombre de usuario>
````

y

````sh
sudo usermod -a -G tty <tu nombre de usuario>
````

Necesitarás cerrar sesión y volver a iniciarla para que este cambio surta efecto.

Para verificar que Linux ve la placa, asegúrate de que la placa esté enchufada y luego ejecuta:

````sh
ls /dev | grep ACM
````

Deberías ver una entrada para tu placa, generalmente ttyACM0.

En 2022, algunas distribuciones de Linux, incluidas Ubuntu y Mint, comenzaron a instalar de forma predeterminada un paquete llamado BRLTTY (abreviatura de Braille TTY). Desafortunadamente, ese paquete entra en conflicto con las placas microcontroladas que utilizan el chip USB-serial CP210x, incluidas muchas compatibles con MicroBlocks. BRLTTY toma estas placas de modo que no aparezca ninguna entrada para la placa en /dev. Este problema se puede resolver eliminando el paquete BRLTTY:

````sh
sudo apt remove brltty
````

## <FONT COLOR=#007575>**Guía de uso básica**</font>
[MicroBlocks](https://microblocks.fun/) es una herramienta de programación por bloques basada en [Snap!](https://snap.berkeley.edu/). Se trata de un software que puede trabajar online o localmente y que nos va a permitir programar diferentes placas, entre ellas kidsIoT, ESP32 micro:STEAMakers, ESP32 STEAMakers, ED1, etc.

![Logotipo de MicroBlocks](../img/uB/logo_uB.png){.center-img75}

<center>
*Logotipo descargado de la entrada en [SAP](https://www.sap.com/spain/index.html?url_id=auto_hp_redirect_spain) de [Kathy Giori](https://people.sap.com/kgiori) <br> titulada [Recap of “Sneak Preview into MicroBlocks”](https://blogs.sap.com/2021/01/28/recap-of-sneak-preview-into-microblocks/).*</br>

</center>

!!! Note "Nombre de la mascota del logotipo"
    !!! Warning ""
        El nombre oficial de la mascota del logotipo de MicroBlocks es **Rosza**, aunque a veces también es simplemente **Rosa**.

        El logotipo es la ilustración de una conejita rosa que acompaña al nombre del lenguaje de programación. Según indica la página oficial de MicroBlocks, este personaje recibió su nombre en honor a la matemática húngara Rózsa Péter, pionera en la teoría de funciones recursivas.

**MicroBlocks** es un lenguaje de programación por bloques similar a Scratch que es una excelente herramienta para aprender desde nivel principiante hasta nivel experto y válido para edades que van desde los 8 hasta los 99 años.

En el apartado [Get Started](https://microblocks.fun/get-started) de su web tenemos descrito como trabajar desde un navegador y los distintos sistemas operativos así como los pasos a seguir para configurar nuestra placa y como comenzar a crear programas.

En el enlace [Mis notas sobre Linux trabajando con Ubuntu](https://fgcoca.github.io/Mis-notas-sobre-Linux-Ubuntu/) tenemos un par de entradas que describen problemas con el paquete *brltty* (Braille TTY). En el caso de placas con un chip microcontrolador de la serie USB CP210x, algunas de ellas compatibles con MicroBlocks. Si tenemos este caso el problema se puede resolver eliminando el paquete BRLTTY.

~~~sh
sudo apt remove brltty
~~~

## <FONT COLOR=#007575>**¿Por qué usar MicroBlocks?**</font>
**MicroBlocks** tiene una característica que lo distingue de otros lenguajes de programación por bloques y es que la programación real ocurre según se desarrolla el programa, lo que podemos denominar como programación en directo o en vivo y, debido a esto, que implica que el código se descarga según se escribe tenemos la otra característica que le dota de independencia o autonomía, ya que cuando demos el programa por bueno, este ya está grabado como firmware en la placa.

Otra de la características importantes que ofrece **MicroBlocks** es la multitarea o posibilidad de desarrollar funcionalidades que trabajan de forma paralela y separada cada tarea. Por ejemplo, reproducir un sonido mientras se controla un servomotor. Esta forma de trabajo hace que el código sea mas sencillo de escribir y de entender.

Cuando trabajamos con **MicroBlocks** la placa que conectemos se comporta como una tarjeta de memoria. No hay necesidad de leer un archivo de proyecto, simplemente conectamos la placa y el script o programa nos aparecerá en el IDE. Es decir, **MicroBlocks** lee el programa que hay en la placa y lo carga de manera automática.

El funcionamiento de **MicroBlocks** se basa en:

* El editor de bloques o IDE que se puede ejecutar online o de manera local.
* Una máquina virtual que se ejecuta en la placa microcontroladora. Esta máquina virtual es la encargada de ejecutar el programa de usuario y lo hace compilando en código de bytes o instrucciones de bajo nivel muy parecidas al código máquina. Si tenemos habilitados los bloques avanzados podemos ver los bytes generados por el programa, como vemos en la animación siguiente:

![Código de bytes](../img/uB/bytes.gif)  

La parte más importante de la información de bytes es la primera línea, que muestra el número de bytes compilados. Los scripts en MicroBlocks no deben superar los 1000 bytes, de ahí la importancia de esta información.

* El sistema de comunicación entre la placa y el host remoto o el ordenador que hace que el firmware se actualice según se escribe el programa. Este sistema es el encargado de enviar los bytes y comandos para iniciar el programa y procesar mensajes del microcontrolador. Así el editor proporciona realimentación gráfica de lo que sucede en el microcontrolador y directamente puede mostrar valores en un "bocadillo de conversación" como el de la figura siguiente.

![Bocadillo de conversación](../img/uB/bocadillo.png){.center-img50}

**MicroBlocks** también dispone de una herramienta de representación gráfica que estudiaremos en su momento.

Una funcionalidad importante del editor es que, además de programar por bloques, administra las **Librerias**, que están escritas en **MicroBlocks**. Existen muchas que iremos viendo poco a poco. Las librerias escritas en **MicroBlocks** pueden ser editadas por los usuarios.

## <FONT COLOR=#007575>**Configuración de la placa**</font>
El proceso de configuración de las placas soportadas es muy similar en todas ellas y es seguir el que vamos a ver a continuación.

Conectamos la placa al ordenador y en el menú de MicroBlocks hacemos clic en el engranaje y seleccionamos la opción 'actualizar firmware de la placa'.

![Actualizar firmware de la placa](../img/uB/act_firmw.png){.center-img75}

En el menú de la ventana emergente tenemos que seleccionar el tipo de placa que hemos conectado.

![Seleccionar placa](../img/uB/select_placa.png){.center-img30}

En una ventana emergente se solicita confirmación para abrir el puerto:

![Confirmación para abrir el puerto](../img/uB/confirm_abrir_puerto.png){.center-img30}

En la animación siguiente se ve el inicio del proceso de actualización:

![Actualizar firmware](../img/uB/atc_firmw.gif)

En este video del canal Youtube de MicroBlocks Fun titulado [Quick introduction to MicroBlocks for programming a micro:bit](https://www.youtube.com/watch?v=cf2xsYSTqgY) (Introducción rápida a MicroBlocks para programar una micro:bit) tenemos una introducción rápida a MicroBlocks con micro:bit.

La información en inglés de la [guia de usuario](https://wiki.microblocks.fun/ide) y el [manual de referencia de bloques](https://wiki.microblocks.fun/reference_manual) también pueden resultarnos de gran ayuda.

### <FONT COLOR=#AA0000>Actualizar firmware KidsBits / ESP32</font>
Los dispositivos ESP son una categoría especial de [Espressif](https://www.espressif.com/en) que cuentan con capacidad WiFi y BLE. En estas placas se borra totalmente el contenido de la memoria flash de la placa y se carga el firmware más reciente. Tras seleccionar ESP32 o KidsBits se inicia la actualización del firmware y aparece información del progreso en la pantalla.

![Actualizar firmware](../img/uB/atc_firmw1.gif)

### <FONT COLOR=#AA0000>Habilitar/deshabilitar autocarga de librerias</font>
Una de las cosas buenas del editor MicroBlocks es que siempre trata de simplificar las cosas a los usuarios. Dado que cada placa con microcontrolador tiene diferentes características, funciones y capacidades, MicroBlocks intenta de forma automática complementar las funcionalidades básicas cargando las bibliotecas que estime necesarias, siempre que la opción esté habilitada, que se distinguirá porque el check está iluminado.

![Autocarga de librerias activada](../img/uB/aut_lib_act.png){.center-img75}

## <FONT COLOR=#007575>**Descripción general**</font>
En la imagen siguiente vemos los nombres de las distintas partes que componen el editor de MicroBlocks.

![Partes del editor](../img/uB/partes_editor.png){.center-img}

* **Bloques**. Los bloques están organizados por categorias codificadas por colores. Cuando se selecciona una categoría se despliegan los correspondientes a esa categoria en la zona denominada **paleta de bloques**. En la wiki de MicroBlocks podemos encontrar una referencia completa a los bloques ([Block Reference](https://wiki.microblocks.fun/reference_manual)) con multitud de ejemplos resueltos.
* **Barra de menús**. Contiene, de izquierda a derecha, el icono en forma de globo terraqueo para configurar el idioma, la rueda dentada para entrar en opciones de MicroBlocks, la hoja de papel que muestra el menú archivo, el gráfico es un menú con opciones de graficar y el conector USB para el menú conectar.
* **Nombre del proyecto**. Es el nombre del proyecto actual.
* **Botones de inicio/parada**. Son dos iconos que sirven para controlar la ejecución de los programas.
* **Bibliotecas**. Aquí se muestran las diversas bibliotecas que se cargan según sea requerido.
* **Área de bloques de programa**. Es donde se crea el programa o script de usuario y las funciones, que en MicroBlocks se conocen como bloques personalizados.
* **Barra de información**. Si vamos moviendo el ratón por los diversos bloques y áreas del IDE en esta barra se muestra el tipo de bloque y una breve información de ayuda sobre los bloques; así como la funcionalidad de las distintas áreas. La información detallada del bloque está disponible a través del menú contextual de cada bloque.
* **Controles tamaño bloques**. Estos tres controles permiten cambiar el tamaño de los bloques aumentando (+) o disminuyendo (-), así como establecerlos en el tamaño predeterminado o del 100% de zoom (=).
* **Botones deshacer / rehacer**. El botón deshacer permite deshacer la última acción y el botón rehacer permite repetir la última acción de deshacer.
* **Papelera**. Situada en la zona de paleta de bloques indica que si se arrastran programas hasta esta zona serán eliminados.

En la ezquina inferior izquierda puede verse una flecha apuntado a la izquierda de la que vemos su funcionalidad en la animación siguiente:

![Flecha reducir/ampliar](../img/uB/flecha.gif)

### <FONT COLOR=#AA0000>Idioma</font>
En la imagen siguiente vemos el menú desplegado.

![Idioma](../img/uB/idioma.png){.center-img50}

Simplemente tenemos que seleccionar el idioma deseado de entre los que está traducido MicroBlocks. Esto configura todos los menús, mensajes y bloques de código en ese idioma. La operación puede demorarse unos segundos dependiendo del equipo en el que se esté ejecutando el programa.

### <FONT COLOR=#AA0000>Configuraciones</font>
En la figura siguiente vemos este menú desplegado.

![MicroBlocks](../img/uB/uB0.png){.center-img75}

* La opción 'acerca de...' nos muestra la información acerca de MicroBlocks que vemos en la imagen siguiente.

![acerca de...](../img/uB/acerca_de_uB.png){.center-img50}

* Actualizar el firmware de la placa es lo que permite al usuario cargar la última versión del firmware en la placa conectada. Dependiendo de los dispositivos conectados y de las condiciones se puede desplegar un menú para seleccionar el dispositivo concreto. Es la opción que utilizaremos para grabar los programas en la placa.
* El modo oscuro permite poner todo el IDE con fondo negro.
* Modo avanzado modifica el menú MicroBlocks mostrando todas las opciones disponibles, como vemos en la imagen siguiente.

![Modo avanzado](../img/uB/uB.png){.center-img}

* *mostrar bloques de implementación* muestra u oculta los bloques ocultos utilizados para construir los bloques de programación. No se recomienda activar esta opción si no se es usuario experto.
* *carga bibliotecas de placa automáticamente* permite habilitar y desabilitar la funcionalidad de MicroBlocks de que intente automáticamente complementar las funcionalidades básicas del dispositivo conectado cargando varias bibliotecas.
* *abre la carpeta de las máquinas...* abre en el navegador o localmente el índice de máquinas virtuales de la versión con la que estemos trabjando.
* *instala firmware ESP desde URL* muestra una ventana donde introducir la URL donde está alojado el firmware ESP a instalar.
* *instala firmware ESP desde microblocks.fun* realiza el mismo proceso que *actualizar firmware de la placa* pero utilizando para ello el que está alojado en la web microblocks.fun.
* *borra y reparticiona el firmware en placa ESP* borra totalmente el contenido de la memoria y carga el programa actual en placas con capacidad WiFi tipo ESP.

### <FONT COLOR=#AA0000>Archivo</font>
En la figura siguiente vemos este menú desplegado.

![Archivo](../img/uB/menu_archivo.png){.center-img75}

* **Guarda**. Cuando demos por finalizado un proyecto, o tengamos que dejarlo para otro momento sin perder el trabajo realizado, debemos guardarlo en el ordenador. Se nos abrirá la ventana 'Guardar' de nuestro sistema operativo, que en el caso de Linux tiene el siguiente aspecto:

![Guarda fichero](../img/uB/guarda.png){.center-img}

El directorio por defecto al que se dirige es el de 'Documentos' y el nombre por defecto del archivo es 'Untitled.ubp', que lógicamente podemos cambiar según nuestro propio criterio.

* **Nuevo**. Para crear nuevos proyectos. Si tenemos un programa cargado en el área de trabajo del editor, mostrará un mensaje solicitando confirmación para eliminar del editor el proyecto activo. En la imagen siguiente vemos el mensaje.

![Confirmacion](../img/uB/Confirmacion_nuevo.png){.center-img50}

Si la contestación es 'Si' el área de trabajo queda vacía y las bibliotecas añadidas por el usuario se borran.

* **Abre**. Esta opción permite cargar en el editor proyectos ```.ubp``` previamente guardados. Si hay un proyecto cargado en el área de trabajo, se mostrará un mensaje de confirmación (igual que en Nuevo) y se presenta una ventana de diálogo que permite localizar y abrir el archivo deseado. En la imagen siguiente vemos esta ventana.

![Diálogo abrir fichero](../img/uB/abrir.png){.center-img75}

En la categoría Ejemplos es donde se presentan muchos proyectos de MicroBlocks para diferentes microdispositivos y opciones de hardware.

* La opción **Recupera proyecto de la placa** del menú Archivo descarga y carga en el editor el programa de bloques que está almacenado dentro del microcontrolador. Esto permite rescatar un código que ya enviaste a la placa (por ejemplo, si perdiste el archivo .ubp en tu ordenador o si trabajas con una placa ya programada en clase). Requiere tener activado el modo avanzado en la vista de MicroBlocks.

* **Copia URL del proyecto al portapapeles**. Cuando trabajamos online permite compartir el proyecto.

* **Exportar funciones como biblioteca** (export functions as library) toma los bloques o funciones personalizadas que creaste en un proyecto y los guarda en un archivo independiente con extensión .ubl para reutilizarlos en otros programas o compartirlos.

* **Subir archivo a la placa** del menú Archivo envía un archivo desde tu ordenador a la memoria interna de la placa programable (como una imagen BMP, un audio o un archivo de datos) para que tus bloques o programas puedan usarlo directamente. Tiene que estar activado el modo avanzado. El proceso es ir al menú Archivo y clic en Subir archivo a la placa, selecciona el archivo en el ordenador y espera a que termine sin cambiar de pestaña en el navegador y no minimices la ventana mientras se transfiere el archivo para evitar que se corte.
* **bajar archivo de la placa** permite descargar al ordenador un archivo previamente subido a la placa mediante **Subir archivo a la placa**.
* **captura del código de la placa** permite descargar al ordenador un archivo de código previamente subido a la placa.

### <FONT COLOR=#AA0000>Conectar</font>
Al hacer clic en este icono se muestra un menú que enumera las opciones de conectividad admitidas:

* **conecta (USB)** - puertos USB del sistema que tienen microdispositivos conectados.
* **conecta (BLE)** - dispositivos con conectiviad BLE.
* **conéctate a Boardie** - dispositivo vitual **BOARDIE**.

Las opciones BLE y Boardie solamente están disponibles en las versiones online.

![Opciones de Conecta (USB)](../img/uB/opc_conecta.png){.center-img50}

En la figura siguiente vemos este menú desplegado cuando hay un dispositivo ya conectado, razón por la que se muestra la opción *desconecta*.

![Conectar](../img/uB/conecta.png){.center-img50}

Si tenemos varios dispositivos conectados a puertos USB se nos mostrarán los mismos para que podamos escoger el dispositivo que nos interesa. Al seleccionar uno y hacer clic en Conectar se establecerá una conexión con el dispositivo correspondiente. Si la conexión tiene éxito, el ícono USB cambiará a uno con un fondo circular verde y se mostrará el nombre del dispositivo, como vemos en la imagen anterior.

Es importante prestar atención al estado de este icono. MicroBlocks ejecuta muchos procesos internos automatizados y la actualización y sincronización automática del código del proyecto en el dispositivo conectado es uno de ellos, pero esto solo es posible cuando el ícono está en verde.

Existen diversas razones por las que la conexión puede interrumpirse. Cuando esto ocurre el icono dejará de estar verde y debemos buscar el motivo de la desconexión.

Cuando se hace clic en **conecta (USB)**, se muestra una ventana con la lista de todos los dispositivos USB conectados a nuestro ordenador:

![Opciones de conexión](../img/uB/op_conex2.png){.center-img40}

Una vez realizada la conexión, el ícono USB cambiará a uno con un fondo circular verde: ![](../img/uB/icon_usb_connected.png)

Cuando hacemos clic en **conecta (BLE)** se muestre una ventana como la de la imagen siguiente:

![Opciones de conexión BLE sin dispositivos disponibles](../img/uB/op_conex_no_disp.png){.center-img50}

Lo que ocurre es que no estamos utilizando un navegador adecuado o su configuración no es correcta. En el apartado **Web Serial ESPTool** se dan detalles referentes a esto. También es posible que no tengamos emparejado nuestro dispositivo con el Bluetooth del ordenador:

![Opciones Bluetooth en ordenador](../img/uB/op_bt_pc.png){.center-img}

Solucionados los problemas de conexión, se muestra una ventana con los puertos BLE del sistema de todos los dispositivos conectados al ordenador.

En la imagen vemos las opciones disponibles para la conexión con dispositivo BLE:

![conecta (BLE)](../img/uB/conecta_ble.png){.center-img50}

El código de tres letras que sigue a MicroBlocks sirve para diferenciar unos dispositivos de otros.

Al seleccionar una entrada y hacer clic en Emparejar, se establecerá una conexión BLE con el microdispositivo correspondiente.

Una vez que la conexión se haya realizado correctamente, el ícono USB cambiará a uno con un fondo circular verde: ![](../img/uB/icon_usb_connected.png).

La opción "conéctate a Boardie" la vemos en el apartado Boardie, un tablero virtual para MicroBlocks.

Una vez realizada la conexión el aspecto es el siguiente:

![Opciones de conexión](../img/uB/op_conex3.png){.center-img}

Al icono que indica conectado debemos prestarle atención permanente. MicroBlocks ejecuta multitud de procesos internos que nos facilitan el trabajo con el editor. La actualización y sincronización del código del proyecto con el dispositivo conectado es uno de estos procesos. Esto solo es posible con el icono rodeado del círculo verde.

!!! warning "Aviso"
    Se aconseja no desarrollar ni solucionar problemas en los programas si no está establecida la conexión con el microdispositivo, lo que se indica con la ausencia del círculo verde alrededor del icono USB.

La conectividad BLE elimina la necesidad de mantener una conexión física entre el microcontrolador y el ordenador que ejecuta el IDE de MicroBlocks. Por lo general, esta vinculación se realiza a través de un cable USB que proporciona tanto la alimentación eléctrica como la comunicación para programar desde el IDE, lo que restringe la distancia de trabajo a la extensión del cable utilizado.

!!! info "Compatibilidad con conexión BLE"
    La compatibilidad con conectividad BLE es una nueva característica de MicroBlocks, introducida a partir de la versión piloto 1.2.52 VM 216 (enero de 2024).

Al conectarnos mediante BLE, el objetivo principal es prescindir del cable USB para poder utilizar el dispositivo programado lejos del ordenador. Con la tecnología Bluetooth, esto supone un alcance teórico de unos 100 metros, aunque en la práctica se reduce a unos 25 metros, una distancia igualmente considerable respecto al equipo desde el que se programó el microcontrolador.

Sin embargo, esto plantea un nuevo reto: cómo alimentar el microcontrolador a distancia. Al prescindir del cable USB que le suministraba energía, es necesario recurrir a una fuente externa, como un adaptador de corriente USB o una batería conectada directamente a la placa. Además, muchos kits de desarrollo ya incluyen sus propias soluciones de alimentación independiente.

!!! danger "Opciones de alimentación externa"
    Según el entorno en el que estemos trabajando y la edad de los usuarios hay que tener muy presente que las baterias de tipo LiPo, Li-Ion, Ni-MH y baterías de gel, como la 18650 que soportan algunas shield, pueden resultar muy peligrosas dado su poder de descarga instantáneo que se puede producir por conexión inadecuada o cortocircuito, cuando no llevan las protecciones adecuadas.  
    
    * En el artículo [Pilas y baterías, todos los tipos y sus diferencias – LiPo, Li-Ion, Ni-MH, etc.](https://solectroshop.com/es/blog/x-n71?srsltid=AfmBOooR1Xcr21sr1khRXWqHSfI0VjX-b8ZQ0ouHYNLR7gXpuMxUnvtk) de Solectro disponemos de mas información.  
    * El video [La GUÍA DEFINITIVA sobre las BATERÍAS LIPO para ROBÓTICA](https://www.youtube.com/watch?v=L3ct-dGK54Q) de [BricoGeek](https://tienda.bricogeek.com/) nos lo explica muy bien para el caso de las LiPo.  
    * El artículo [OJO CON LAS BATERÍAS 18650](https://catedu.github.io/rover-marciano-alphabot/18650.html) publicado en el github de [CATEDU. Centro Aragonés de Tecnologías para la educación](https://catedu.github.io/rover-marciano-alphabot/rover.html) se explica la peligrosidad de este tipo de baterias.

### <FONT COLOR=#AA0000>Botones de inicio/parada</font>
MicroBlocks siempre está en conexión; se puede hacer clic en bloques o secuencias de comandos individuales para ejecutarlos sin hacer clic en el botón de 'Inicio'.

La función principal del botón 'Inicio' es simular el encendido del dispositivo iniciando todas las secuencias de comandos.

El botón 'STOP' detiene la ejecución del proyecto. Todas las variables son desasignadas. Todos los scripts se detienen.

El proyecto cargado en el dispositivo estará en el mismo hasta nueva grabación de firmware. De hecho, podemos desconectarlo, encenderlo desde una fuente externa y ejecutar el proyecto sin el editor.

## <FONT COLOR=#007575>**Programando**</font>
Dado que es la parte en la que mas se trabaja, la creación de programas, la explicaremos en cada unos de los ejercicios que se realicen como ejemplo.

Los bloques colocados en el área de trabajo los podemos mover a voluntad con el ratón, así como con los menús contextuales que aparecen al pulsar el botón derecho. Existen una serie de atajos asociados a las teclas Ctrl y Shift que se irán viendo.

### <FONT COLOR=#AA0000>Arrastrar y soltar</font>
El movimiento de arrastrar y soltar es el habitual de entornos de programación por bloques y además resulta muy intuitivo. Lo nuevo en Microblocks es que mientras se arrastra aparece una sombra paralela que pretende crear un efecto 3D de que el bloque en movimiento va flotando sobre el área de trabajo, incluso por encima del resto de bloques.

![Sombra paralela](../img/uB/sombra.png){.center-img50}

### <FONT COLOR=#AA0000>Acoplar bloques</font>
Cuando nos acercamos con un bloque o un conjunto de bloques a otro u otros bloques, aparecerá una línea blanca blanca horizontal que designa un punto de acople.

![Línea blanca mostrando punto de acople](../img/uB/acople.png){.center-img50}

Si soltamos el botón del ratón cuando se ve esa línea blanca el bloque o bloques se acoplarán a los del otro lado de la línea.

### <FONT COLOR=#AA0000>Menú contextual de bloques</font>
Partimos de la base que hemos seleccionado 'Mostrar bloques avanzados'. Si situamos el cursor sobre un bloque que está en un grupo de bloques y hacemos clic con el botón secundario o derecho, nos aparece un menú contextual.

![Menú contextual en bloques avanzados](../img/uB/context_bloques.png){.center-img}

Este menú contextual ofrece mas opciones:

![Menú contextual en bloques avanzados](../img/uB/context_bloques_avanz.png){.center-img75}

* **Copiar en el portapapeles**. Es una operación que crea una copia de los conjuntos de bloques seleccionados en el portapapeles. Estos se pueden pegar dentro del mismo proyecto o en un proyecto diferente. También es posible copiar/pegar entre el editor online y el local.
* **Copiar al Portapapeles como URL**. Esta característica se utiliza principalmente para incorporar programas MicroBlocks en páginas web, ya que el formato está codificado como URL.

### <FONT COLOR=#AA0000>Menú contextual de área de trabajo</font>
Es el menú contextual que aparece cuando hacemos un clic derecho sobre cualquier zona vacía del área de trabajo.

![Menú contextual en área de trabajo](../img/uB/context_area.png){.center-img50}

* **tamaño de bloques**. Cuando se selecciona nos muestra una lista con porcentajes para escoger estándo tildado el valor actual.
* **limpia**. Organiza los conjuntos y los bloques sueltos en la pantalla en una disposición de arriba hacia abajo y de izquierda a derecha desde el lado izquierdo del área de trabajo. Los bloques se organizan en múltiples columnas determinadas por el ancho del área IDE. ¡Esta operación no se puede deshacer!
* **copia todos los programas al portapapeles**. Es la pareja de copiar al portapapeles. Mientras que el primero solamente copia el bloque o el programa, este copia todos los programas del proyecto.
* **copia todos los programas al portapapeles como URL**. Es lo mismo que el visto anteriormente pero mediante una URL que se puede pegar en el navegador, lo que abrirá MicroBlocks (sin funcionalidad) junto con el programa.
* **guarda una imagen de todos los programas visibles**. Es la versión complementaria de la vista en el menú contextual de bloques.
* **fija la escala de la imagen a exportar**. Al seleccionarla nos muestra una lista con porcentajes para escoger estándo tildado el valor actual.

## <FONT COLOR=#007575>**Crear un programa**</font>
Por defecto, al iniciar Microblocks aunque se haga con la placa conectada, no tendremos disponibles los bloques de manejo de la pantalla OLED. Estos bloques se encuentran en la libreria 'OLED Graphics' que debemos añadir a nuestro programa. Desde 'Control' debemos situar los bloques *'al empezar'* y *'por siempre'* y desde 'OLED Graphics' los bloques *'inicializar i2c OLED_0.96in...'*, *'limpiar'* y *'mostrar ¡Hola! en...'*. En la animación siguiente vemos el proceso y la simulación.

![Primer proyecto](../img/uB/bloques_primer_programa.gif)  

Podemos observar que tras unos instantes el programa comienza a ejecutarse en la placa conectada. En el caso de Microblocks el bloque usado solamente permite los 96 caracteres ASCII estándar (códigos del 32 al 127) y por eso en el programa se ha suprimido el signo admiración de apertura.

Ya tenemos creado el programa y comprobado que funciona, es hora de salvarlo en el ordenador. En la animación siguiente vemos el proceso de descarga del archivo.

![Descarga del archivo Primer-proyecto.ubp](../img/uB/primer_programa.gif)

El [Primer proyecto](../program/primer_programa.ubp) lo podemos descargar desde el enlace de este párrafo.

Durante el proceso de cambios en el programa podemos comprobar que el conjunto de bloques esta rodeado de una línea verde que indica que el programa se está ejecutando. Lo apropiado cuando vamos a realizar cambios es detener la ejecución, hacer los cambios y volver a poner la ejecución en marcha.

## <FONT COLOR=#007575>**Enlaces útiles**</font>

* En la web de Francisco Soldado denominada 'ardutaller' nos vamos a encontrar con una entrada [Mini Estación Meteorológica STEAM con KidsIoT](https://www.ardutaller.com.es/kits/estaci%C3%B3n-meteorol%C3%B3gica-steam-con-kidsiot) donde aparece un documento sobre este tema.

* Actualmente está en proceso de desarrollo una aplicación para poder planificar los proyectos: [Planificador de Conexiones kidsIOT](https://kidsiot.ardutaller.workers.dev/) muy sencilla de utilizar y que será utilizada en las actividades y proyectos.
