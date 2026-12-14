---
hide:
  #- navigation
  #- toc
---

## <FONT COLOR=#007575>**Guía de MicroBlocks: entorno y bloques básicos**</font>
**MicroBlocks** es un entorno de programación visual basado en bloques que permite programar placas electrónicas y crear proyectos interactivos de una forma sencilla y práctica. Su programación utiliza bloques que se encajan entre sí, evitando la necesidad de escribir código mediante un lenguaje de programación tradicional.

A continuación se presenta el entorno de MicroBlocks y los principales grupos de bloques: **Salida, Entrada, Pines, Comunicaciones, Control, Operadores, Variables y Datos**.

### <FONT COLOR=#AA0000>El entorno de MicroBlocks</font>
Al abrir MicroBlocks encontramos diferentes zonas que permiten crear, ejecutar y modificar nuestros programas.

![IDE de MicroBlocks](./img/uB/IDE_uB.png){.center-img}

**1. Área de programación**

Es la zona principal donde se construyen los programas. Los bloques se arrastran desde la paleta y se colocan en el área de programación para formar una secuencia de instrucciones.

Los bloques pueden conectarse entre sí cuando sus formas son compatibles.

**2. Paleta de bloques**

En la parte lateral se encuentran las diferentes categorías de bloques. Cada categoría agrupa instrucciones relacionadas con una determinada función.

Entre las categorías que utilizaremos en esta guía están:

* Salida
* Entrada
* Pines
* Comunicaciones
* Control
* Operadores
* Variables
* Datos

**3. Conexión con la placa**

MicroBlocks permite conectar el ordenador con una placa electrónica compatible. Una vez conectada, el programa puede enviar instrucciones a la placa y recibir información procedente de sus sensores o entradas.

Para trabajar con hardware es necesario establecer la comunicación entre MicroBlocks y la placa. Cuando la conexión está disponible, los bloques correspondientes pueden interactuar directamente con los componentes electrónicos.

## <FONT COLOR=#007575>**Cómo funcionan los bloques**</font>
Los bloques de MicroBlocks representan instrucciones o valores.

Podemos encontrar diferentes formas:

* **Bloques de comando:** ejecutan una acción.
* **Bloques de valor:** proporcionan un número, texto u otro dato.
* **Bloques booleanos:** proporcionan un resultado verdadero o falso.
* **Bloques de control:** permiten repetir instrucciones, esperar o tomar decisiones.
* **Bloques con parámetros:** contienen espacios en los que podemos introducir valores o insertar otros bloques.

Por ejemplo, una estructura sencilla puede ser:

al presionar la bandera → encender un dispositivo → esperar → apagarlo

La programación consiste en combinar estos bloques para conseguir el comportamiento deseado.

### <FONT COLOR=#AA0000>Bloques de Salida</font>
Los bloques de Salida permiten que el programa produzca una acción o muestre información.

Dependiendo de la placa y de los dispositivos conectados, una salida puede ser una luz, un actuador, un sonido, una información u otro elemento controlable.

¿Para qué sirven?

Se utilizan cuando queremos que nuestro programa provoque algún efecto.

Por ejemplo:

* Encender o apagar un elemento.
* Cambiar el estado de una salida.
* Mostrar información por pantalla o en el IDE.
* Generar una señal.

**==Ejemplo conceptual==**

Un programa puede realizar las acciones:

Inicio → activar salida → esperar 1 segundo → desactivar salida

Este tipo de programa es uno de los primeros ejercicios para comprender la relación entre programación y electrónica.

### <FONT COLOR=#AA0000>Bloques de Entrada</font>
Los bloques de Entrada permiten que el programa reciba información.

Una entrada puede proceder de un sensor, un botón, un interruptor o cualquier otro dispositivo capaz de proporcionar información a la placa.

¿Para qué sirven?

Permiten que el programa responda a lo que sucede en el entorno.

Por ejemplo:

* Detectar si se pulsa un botón.
* Leer un sensor.
* Obtener un valor procedente de una entrada.
* Comprobar una determinada condición.

**==Ejemplo==**

Podemos construir un programa que compruebe continuamente una entrada:

si se pulsa el botón → activar una salida

De esta forma, la entrada controla el comportamiento de una salida.

### <FONT COLOR=#AA0000>Bloques de Pines</font>
Los Pines permiten trabajar directamente con las entradas y salidas de la placa.

Un pin puede configurarse o utilizarse como entrada o como salida, dependiendo de las posibilidades de la placa y del circuito conectado.

Los bloques de pines permiten realizar operaciones como:

* Configurar un pin.
* Leer el estado de un pin.
* Establecer un estado de salida.
* Escribir un valor en un pin.
* Trabajar con señales digitales.
* Trabajar con determinados valores analógicos, cuando la placa lo permite.

**==Digital y analógico==**

Una señal digital normalmente representa estados discretos, como:

- 0 / apagado
- 1 / encendido

Una señal analógica puede representar un rango de valores.

Por ejemplo, un sensor puede proporcionar un valor que cambia progresivamente según la cantidad de luz, temperatura u otra magnitud que esté midiendo.

### <FONT COLOR=#AA0000>Bloques de Comunicaciones</font>
Los bloques de Comunicaciones permiten intercambiar información entre la placa, MicroBlocks y otros dispositivos o sistemas compatibles.

Las posibilidades concretas dependen de la placa y de las funciones disponibles.

Algunos usos

* Enviar información.
* Recibir información.
* Utilizar comunicaciones serie.
* Intercambiar datos con otros dispositivos.
* Trabajar con protocolos o interfaces de comunicación compatibles.

Las comunicaciones son especialmente importantes en proyectos en los que una placa necesita enviar los datos de sus sensores a otro sistema o recibir instrucciones externas.

### <FONT COLOR=#AA0000>Bloques de Control</font>
Los bloques de Control permiten determinar cuándo y cuántas veces se ejecutan las instrucciones.

Son fundamentales para crear programas que no se limiten a ejecutar una lista de acciones una sola vez.

* **==Esperar==**

Permite detener temporalmente la ejecución.

Ejemplo:

activar salida → esperar 1 segundo → desactivar salida

* **==Repetir==**

Permite ejecutar un conjunto de instrucciones varias veces.

Ejemplo:

repetir 10 veces → activar salida → esperar → desactivar salida

* **==Repetición continua==**

Permite ejecutar una secuencia indefinidamente mientras el programa esté funcionando.

Es especialmente útil para proyectos que deben supervisar continuamente sensores o controlar actuadores.

* **==Condiciones==**

Los bloques condicionales permiten ejecutar instrucciones solamente cuando se cumple una determinada condición.

Ejemplo:

si el sensor detecta un objeto → encender la salida

La combinación de Entrada + Operadores + Control + Salida permite construir muchos de los comportamientos básicos de un proyecto electrónico.

### <FONT COLOR=#AA0000>Bloques de Operadores</font>
Los Operadores permiten realizar cálculos y comparaciones.

Son útiles para transformar los datos recibidos de los sensores y tomar decisiones.

* **==Operaciones matemáticas==**

Podemos realizar operaciones como:

* Suma.
* Resta.
* Multiplicación.
* División.

* **==Comparaciones==**

Permiten comprobar relaciones entre valores:

* Igual a.
* Diferente de.
* Mayor que.
* Menor que.
* Mayor o igual que.
* Menor o igual que.

* **==Operadores lógicos==**

Permiten combinar varias condiciones.

Por ejemplo:

si sensor > 500 y botón pulsado → activar salida

También pueden utilizarse condiciones alternativas mediante operadores como OR, así como la negación de una condición mediante no.

### <FONT COLOR=#AA0000>Bloques de Variables</font>
Las Variables permiten almacenar información para utilizarla posteriormente.

Una variable puede contener, por ejemplo:

* Un número.
* Un resultado de una operación.
* Un valor procedente de un sensor.
* Un contador.
* Un estado del programa.

Ejemplo: almacenar un sensor

Podemos guardar la lectura de un sensor en una variable llamada ```temperatura``` y después podemos utilizar esa variable para realizar operaciones o tomar decisiones.

Por ejemplo:

fijar temperatura a lectura del sensor

y posteriormente:

si temperatura > 30 → activar salida

Las variables permiten que los programas sean más fáciles de organizar y comprender.

### <FONT COLOR=#AA0000>Bloques de Datos</font>
Los bloques de Datos permiten trabajar con información almacenada y organizada.

Además de los valores individuales que pueden guardarse en variables, los proyectos pueden necesitar trabajar con conjuntos de datos. Por ejemplo las listas

Una lista permite almacenar varios elementos.

Por ejemplo, podemos utilizar una lista para guardar diferentes lecturas de un sensor:

[20, 21, 22, 23, 24]

Esto permite posteriormente consultar, añadir o modificar elementos de la lista según las necesidades del proyecto.

¿Para qué pueden utilizarse?

Las estructuras de datos resultan útiles para:

* Guardar lecturas de sensores.
* Crear secuencias de valores.
* Registrar información.
* Procesar varios datos.
* Compartir información entre diferentes partes de un programa.

### <FONT COLOR=#AA0000>Combinando las categorías</font>
El verdadero potencial de MicroBlocks aparece cuando combinamos diferentes categorías.

Un proyecto típico puede seguir esta estructura:

Entrada → Variable → Operador → Control → Salida

Por ejemplo:

* Leer un sensor mediante un bloque de Entrada.
* Guardar el valor en una Variable.
* Comparar el valor utilizando un Operador.
* Tomar una decisión mediante un bloque de Control.
* Activar o desactivar un dispositivo mediante un bloque de Salida.

Ejemplo

Imaginemos un sistema que enciende una luz cuando hay poca iluminación:

repetir continuamente

* → leer el sensor de luz
* → guardar el valor en una variable
* → comprobar si el valor está por debajo de un límite
* → si se cumple la condición, activar la salida
* → si no se cumple, desactivar la salida

Este esquema constituye la base de numerosos proyectos de automatización.

### <FONT COLOR=#AA0000>Ejercicio inicial</font>
Como actividad introductoria se puede construir un programa que controle una salida mediante una entrada.

* **Objetivo**

Cuando se active una entrada, la salida debe encenderse. Cuando la entrada deje de estar activa, la salida debe apagarse.

* **Pasos**

* Conectar la placa al ordenador.
* Comprobar que MicroBlocks reconoce la placa.
* Identificar una entrada disponible.
* Identificar una salida disponible.
* Utilizar un bloque de Entrada para leer el estado.
* Utilizar un bloque de Control para comprobar la condición.
* Utilizar un bloque de Salida para controlar el dispositivo.
* Ejecutar el programa y comprobar el resultado.

Este ejercicio permite practicar la relación fundamental entre entrada, decisión y salida.
