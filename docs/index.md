---
hide:
  - navigation
  #- toc
---

<dialog id="mi-dialogo">
   <form method="dialog">
    <button class="cerrar-aspa" aria-label="Cerrar">×</button>
  </form>

  <h2><center><b><u>Sobre la navegación horizontal</u></b></center></h2>

  <p>
    <font color=#FF0000>Este cuadro de diálogo se muestra únicamente en el primer acceso, pero volverá a desplegarse si cierra la pestaña o el navegador.</font><br><br>

    <font color=#000000><i>Mantén pulsada Mayúsculas (Shift) y gira la rueda del ratón para moverte por el menú horizontal.</i></font>
  </p>

  <button id="cerrar-dialogo"><b>Ocultar mensaje</b></button>
</dialog>

<script>
  const dialogo = document.getElementById("mi-dialogo");

  // Mostrar una sola vez durante la sesión del navegador
  if (!sessionStorage.getItem("dialogoMostrado")) {
    dialogo.showModal();
    sessionStorage.setItem("dialogoMostrado", "true");
  }

  function cerrarDialogo() {
    dialogo.close();
  }

  document.getElementById("cerrar-dialogo")
    .addEventListener("click", cerrarDialogo);

  document.getElementById("cerrar-aspa")
    .addEventListener("click", cerrarDialogo);
</script>

La miniestación meteorológica basada en KidsIoT está diseñada para adolescentes y tiene como objetivo ayudarles a comprender y explorar los principios básicos de la meteorología. El kit incluye los siguientes sensores y módulos: módulo LED blanco, sensor Hall, zumbador pasivo, sensor de temperatura y humedad DHT11, sensor de vapor (stem), sensor de llama, sensor de sonido, sensor de rayos ultravioleta, módulo semáforo y sensor de presión atmosférica.

En la web se realiza una descripción de la placa de control, una breve introducción a cada módulo y ejemplos sencillos de manejo de los sensores y módulos utilizando MicroBlocks para programar. Se pondrán enlaces a documentación de diferentes fuentes utilizadas para la creación de la web.

La idea fundamental es servir de soporte para las formaciones ***Laboratori Steam amb KidsIoT***.

El kit permite construir siete experimentos completos con bloques de construcción tipo Lego: detección de lluvia, alarma de incendio, detección de campos magnéticos, detección de truenos, detección de temperatura, detección de rayos ultravioleta y detección de presión atmosférica. Los bloques de construcción se incluyen en el kit.

![kit miniestación meteorológica](./img/kit.png){.center-img75}

## <FONT COLOR=#007575>**Placa kidsIoT**</font>

![Placa kidsIoT](./img/kidsiot.png){.center-img75}

## <FONT COLOR=#007575>**Sensores y módulos**</font>

|Nombre|Aspecto|Cantidad|Nombre|Aspecto|Cantidad|
|---|:-:|:-:|---|:-:|:-:|
|LED blanco|![](./img/LED_blanco.png)|1|Sensor magnético Hall|![](./img/hall.png)|1|
|Zumbador pasivo|![](./img/zumbador.png)|1|Sensor Temperatura y Humedad DHT11|![](./img/DHT11.png)|1|
|Sensor de vapor|![](./img/steam.png)|1|Sensor de llama|![](./img/llama.png)|1|
|Sensor de sonido|![](./img/sonido.png)|1|Sensor de ultravioleta|![](./img/ultravioleta.png)|1|
|Semáforo|![](./img/semaforo.png)|1|Sensor de presión LPS331APTR|![](./img/presion.png)|1|
|Cable RJ11|![](./img/RJ11.png)|5|Destornillador Phillips|![](./img/destornillador.png)|1|

!!! Danger ""
    ???+ Warning "IMPORTANTE"
        Los cables de conexión rápida para KidsBits son siempre de color negro y **NO** son compatibles con los cables de conexión rápida de color azul que se utilizan en Easy Plug.

## <FONT COLOR=#007575>**Bloques de construcción**</font>

|Aspecto|Cantidad|Aspecto|Cantidad|Aspecto|Cantidad|
|:-:|:-:|:-:|:-:|:-:|:-:|
|![](./img/wps170.webp)|12|![](./img/wps171.jpg)|2|![](./img/wps172.jpg)|9|
|![](./img/wps173.jpg)|2|![](./img/wps174.webp)|2|![](./img/wps180.webp)|2|
|![](./img/wps181.webp)|2|![](./img/wps182.jpg)|2|![](./img/wps183.jpg)|2|
|![](./img/wps184.jpg)|2|![](./img/wps185.jpg)|1|![](./img/wps186.jpg)|1|
|![](./img/wps187.webp)|2|![](./img/wps188.jpg)|2|![](./img/wps189.webp)|3|
|![](./img/wps190.webp)|1|![](./img/wps191.webp)|1|![](./img/wps192.webp)|1|
|![](./img/wps193.jpg)|2|![](./img/wps194.webp)|2|![](./img/wps195.webp)|1|
|![](./img/wps196.webp)|1|![](./img/wps197.webp)|1|![](./img/wps198.webp)|1|
|![](./img/wps199.webp)|2|||||

## <FONT COLOR=#007575>**El kit**</font>
El formato de presentación del producto es la de la imagen siguiente:

![Presentación](./img/kidsiot_kit_presentacion.png){.center-img}

El contenido de la caja desplegado se ve en la imagen siguiente:

![Contenido](./img/kidsiot_kit_contenido.webp){.center-img}
