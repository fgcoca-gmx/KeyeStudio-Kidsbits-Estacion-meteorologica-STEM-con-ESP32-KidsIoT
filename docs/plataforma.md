## <FONT COLOR=#007575>**La plataforma MicroBlocks**</font>
MicroBlocks es un lenguaje de programación gráfico para "computación física" inspirado en Scratch.

- [Página principal de MicroBlocks](https://microblocks.fun/){:target="_blank"}

!!! Note "Nota:"
    La plataforma MicroBlocks es actualmente compatible con Windows, Mac OS, Raspbian y Linux.

En la web está disponible la versión estable tanto para ejecutar en línea como para descargar e instalar.

Cuando MicroBlocks se lanzó en 2017, se basaba en un lenguaje llamado GP Blocks, que contaba con sus propias bibliotecas y sistema gráfico. Inicialmente, MicroBlocks era una aplicación independiente que debía descargarse e instalarse, ya que los navegadores aún no eran compatibles con WebUSB ni WebBluetooth. Cuando estas funciones se incorporaron al navegador Chromium, MicroBlocks se adaptó para funcionar en el navegador como una aplicación web. Para ello, el sistema GP se compiló utilizando el compilador Emscripten C++.

Sin embargo, el mantenimiento de GP Blocks se estaba volviendo complicado. Existían cuatro variantes: aplicaciones independientes para Windows, macOS y Linux, además de la aplicación web. Asimismo, GP Blocks es, francamente, un lenguaje poco documentado y poco popular, por lo que resultaba difícil para cualquier persona ajena al equipo contribuir al código de MicroBlocks. Por si fuera poco, GP es mucho más lento que JavaScript nativo, lo que provocaba lentitud al trabajar con grandes cantidades de scripts.

El verano de 2026 se inició la transición para dejar de usar GP Blocks migrando la interfaz de usuario a JavaScript y CSS. Así nació MicroBlocks 2.5, lanzado en julio de 2026. Sin embargo, el editor de bloques y toda la funcionalidad principal (el "motor") seguían implementados en GP.

En la actualidad se está realizando una actualización total de la plataforma. La versión con la migración completada y que ya está disponible como piloto es MicroBlocks 3.0, cuyas principales novedades y características se detallan a continuación:

* **Reescritura completa del editor**. Se ha migrado de la tecnología *GP Blocks* a una arquitectura basada íntegramente en JavaScript y CSS utilizando los sistemas Morphic y de bloques de Snap!, lo que aumenta notablemente la velocidad y fluidez de la interfaz.
* **Copias de seguridad automáticas**. El editor guarda el progreso automáticamente en el almacenamiento local del navegador para poder recuperar el trabajo si se cierra la pestaña por accidente.
* **Instalación asistida de firmware**. Si conectas una placa nueva o con otro programa cargado y no responde, MicroBlocks ofrece instalar su propio firmware de forma automática.
* **Instalación en segundo plano para ESP32**. El proceso de flasheo del firmware en placas ESP32 continúa ejecutándose aunque cambies de pestaña en el navegador.
* **Compatibilidad total**. Mantiene retrocompatibilidad del 100 % con los proyectos y placas de versiones anteriores.

En el [Blog de MicroBlocks](https://microblocks.fun/blog/) se puede leer el artículo destacado publicado por [John Maloney](https://microblocks.fun/about) el 27 de octubre de 2026 titulado [Featured Article: Coming Soon: MicroBlocks 3.0!](https://microblocks.fun/blog/2026-10-27-microblocks-3.0/)

En esta web se inicia el trabajo con la versión *IDE 3.0.4 VM 429*:

![Acerca de MicroBlocks](./img/uB/acerca_de_uB.png){.center-img50}

Dicha versión la tenemos disponible en sus diferentes formatos en [https://microblocks.fun/download](https://microblocks.fun/download).
