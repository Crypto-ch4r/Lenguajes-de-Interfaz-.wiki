# 1.1 - Importancia de programación en lenguaje ensamblador

### Definiciones importantes

**Lenguajes de computadora.-** Los lenguajes de computadora, son una **sintaxis codificada** usada por _programadores_ para comunicarse con ella. En la siguiente imagen podemos apreciar algunos ejemplos de ellos.

**Transistor.-** Un transistor es un dispositivo semiconductor. Este se encuentra presente en todos los aparatos tecnológicos (radios, teléfonos, computadoras, etcétera). Permiten el paso de una señal en respuesta a otra. Se fabrican con silicio, germanio, aluminio y aleaciones de estos mismos.

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216386670-e46bf4db-f71f-44c9-b302-19d2a1b65d28.png">
<p/> 

### ¿Qué es el lenguaje ensamblador y cuál es su importancia?
_Assembler_ es un lenguaje de programación de **bajo nivel** que se usa en **microprocesadores**. Su estructura se acerca bastante a lo que es el lenguaje máquina. El primer lenguaje ensamblador surgió en los 50's gracias a **Kathleen Booth** marcando un antes y un después en el mundo de la programación ya que gracias al surgimiento del primer lenguaje, desde ese momento fue más fácil realizar programas y de ahí su importancia en la historia de la programación. 

Con el paso de los años, dejó de usarse gracias al surgimiento de los lenguajes de alto nivel aunque eso no significa que en la actualidad sea irrelevante. Su importancia en la actualidad radica en que de esta manera estamos trabajando directamente con el microprocesador y podemos optimizar el rendimiento del hardware y entenderlo de una manera más profunda lo cual puede ser de utilidad para la investigación, desarrollo y aplicación de nuevas tecnologías. . Adicionalmente, en este lenguaje se pueden realizar distintos programas que lenguajes de alto nivel **no pueden realizar.**

:warning: **NOTA:** :warning: Ningún lenguaje ensamblador es igual. **Cada procesador** tiene sus instrucciones y sintaxis que lo caracteriza y diferencia de otros. Un procesador Intel **no tiene las mismas instrucciones** que un procesador AMD.

<p align="center"> 
<b>Optimizar códigos y hardware, hacer ingeniería inversa, comprender el hardware → Ensamblador.</b>
</p>

### Ley de Moore

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216406036-040dc153-c9c4-498b-9c48-883e4d6d7c76.png" width="600" height="450">
</p> 

Gordon E. Moore, el cofundador de Intel, fue quien formulo esta ley empírica en la que se establece que aproximadamente cada **dos años** el número de transistores de un microprocesador se duplica y se aplica a cualquier sistema motorizado. En otras palabras, cada dos años se reduce el tamaño de los transistores para agregar más. No obstante en la actualidad ha surgido un problema... El estancamiento de la Ley de Moore debido al límite físico de la tecnología actual.

El **silicio** y el **germanio** que son los materiales más utilizados para hacer estos transistores ya no se puedan compactar más y es posible que no se pueda realizar el siguiente salto por ello es que empresas como Google y Microsoft están trabajando en utilizar grafeno en lugar de silicio o germanio.

# 1.2 El procesador y sus registros internos.

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216461705-3e42d969-f974-4398-ad57-8311842a0004.png" width="600" height="400">
</p>

### Componentes principales de una computadora

**Unidad Central de Procesamiento (CPU):**
Es el cerebro de la computadora, se encarga de realizar calculos y ejecutar programas. Lo que tenemos aquí arriba es un diagrama representando los componentes del CPU, se puede dividir en tres partes basándonos en su funcionalidad:

* **Unidad de control:** Completa el despliegue de todo el proceso de procesamiento de datos.
* **Unidad de operación lógica:** Completa cada instrucción con el fin de obtener el resultado final deseado del programa.
* **Unidad de almacenamiento:**  Es la responsable de almacenar los datos originales y el resultado de la operación.

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216777770-a064b9fa-dc5e-476e-9f3e-d5399fe4019f.png" width="550" height="400">
</p>

### Tarjeta madre
Lo que se puede ver en la imagen de arriba es la tarjeta madre de una computadora. Es la pieza principal de los circuitos a la que se conectan otras piezas y crean un conjunto. La tarjeta madre permite que estos componentes se conecten y comuniquen  entre sí, por ello, si la tarjeta madre se daña estas en un grave problema. 

### Componentes de la tarjeta madre y de la computadora

* **Unidades ópticas como DVD y CD-ROM:** Es un dispositivo que permite leer y grabar archivos en discos de DVD, CD y Blu-ray en una computadora. Este posee unos lentes que proyectan ondas electromagnéticas, que son responsables de la lectura y escritura de la información en los CD's o DVD. Son más común en PC's de escritorio. En las laptops poco a poco se han dejado de implementar con el paso de los años porque se piensa que es un **hardware innecesario** ya que hoy en día el USB y el almacenamiento en nube facilitan el guardado de información.

* **Tarjetas de vídeo (GPU):** Es un circuito electrónico especializado que acelera la creación y renderización de imágenes, vídeos y animaciones. Realiza cálculos matemáticos rápidos, liberando a la CPU para que pueda realizar otras tareas. Hay dos tipos, las **tarjetas gráficas integradas** que **se localizan directamente en la CPU** y **comparten la misma memoria RAM** y las que son dedicadas, estas **tienen su propia tarjeta y memoria.**

* **Tarjetas de sonido:** Se trata de un controlador que puede insertarse en una ranura ISA (o PCI para las más recientes). Aunque en la actualidad cada vez son más frecuentes las placas madre que incluyen su propia tarjeta de sonido. Permite administrar la entrada y salida del audio.

* **Disco duro:** Es una unidad de hardware donde se almacenan los archivos y programas permanentes de la computadora. Toda computadora posee uno de manera interna, pero también hay discos duros externos que pueden usarse para ampliar el almacenamiento de una computadora. Existen dos tipos:

* **HDD:** Es el tipo "más tradicional" de disco duro. Está compuesto por discos magnetizados (también llamados platos) que giran rápidamente normalmente entre 5400 y 15000 RPM. Cuanto más rápido gira el disco magnético, más rápido puedes acceder a la información que contiene.

* **SSD:** Las unidades de estado sólido son el tipo de disco duro más nuevo, son usados en laptops de alta gama y en todos los teléfonos inteligentes y tabletas. Usan una memoria flash como los flash USB. Aquí en lugar de imanes, se usan semiconductores que almacenan datos mediante la alteración del estado eléctrico de los billones de circuitos en las SSD. Tienden a durar más que las HDD y son más rápidos.

* **Procesador:** Es el cerebro del sistema, tal y como su nombre lo indica, **procesa** todo lo que ocurre en la PC y ejecuta todas las acciones que existen. Este componente es parte del hardware de muchos dispositivos, no solo de las PC. Están hechos de silicio y van en el socket sobre la placa madre. Los fabricantes de procesadores de PC más populares son **Intel** y **AMD.**

* **Tarjetas de memoria (RAM):** También conocida como memoria de acceso aleatorio, es la memoria de la computadora que se encarga de almacenar los datos que un programa necesita mientras se ejecuta. Con ser de acceso aleatorio se refiere a al tipo de almacenamiento de datos que permite que se pueda acceder a los datos almacenados en **cualquier** orden y no en secuencia como los discos, cintas magnéticas, etc.

* **Fuente de poder:** Proporciona energía a todos los componentes de la computadora.

* **Pantalla:** Muestra la información en la computadora.

* **Teclado y mouse:** Son los dispositivos de entrada principales para interactuar con la computadora.

### Resumen histórico de los procesadores.

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216790671-89617ce7-c832-42df-a1c1-a0eaa4e7ac64.png" width="800" height="300">
</p>

* **Década de 1950 y 1960:** Los primeros procesadores surgieron en la década de 1950 y 1960, y eran enormes dispositivos electrónicos con pocas capacidades y velocidades de procesamiento limitadas. Estos primeros procesadores eran utilizados en computadoras mainframe y eran operados por personal especializado. Previamente a estos acontecimientos, en el año 1947 se inventa el transistor. Hacia finales de la década de los 50's surge el circuito integrado en el año 1958, inventado por **Jack Killby**

* **Década de 1970:** Durante la década de 1970, se hicieron diversos avances tecnológicos relacionados con los procesadores, estos se hicieron más pequeños y más accesibles para el público en general. Se introdujo la arquitectura de procesador de 8 bits, un hito que permitió una mayor simplicidad en la programación y una mayor accesibilidad a las computadoras personales. 

Durante esta década, el Intel 4004 fue lanzado en 1971 y fue el primer procesador de computadora independiente. Era un chip de 4 bits y tenía 2.300 transistores. Tanto Central Air Data Computer como Texas Instruments TMS 1000 se crearon en esa época, pero no se comercializaron como un procesador individual. En el año 1971 surgió el boom por los videojuegos, siendo el juego de pingpong uno de los primeros en surgir. Los primeros juegos digitales eran creados más por curiosidad científica que como negocio. Dos hombres, **Ralph Baer** (el padre de la primera consola de videojuegos Odyssey) y **Nolan Bushnell** cambiarían esta visión de los videojuegos.

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216794002-c78e9d29-b256-4626-bb12-c6a13f2ecde4.png" width="500" height="300">
</p>

Para finales de la década, Intel lanzó el chip 8088 en 1979. El 8088 fue un procesador de 16 bits y contenía 29.000 transistores. Este chip fue elegido para la primera computadora personal IBM.

* **Década de 1980:** La década de 1980 fue un período de rápido crecimiento para los procesadores. Se introdujo la arquitectura de procesador de 16 bits, lo que permitió una mayor capacidad de procesamiento y mejoró el rendimiento de las computadoras personales. Además, las computadoras personales para el hogar y la oficina hicieron su aparición, y los procesadores se convirtieron en un componente esencial de la vida cotidiana.

* **Década de 1990:** La década de 1990 vio una nueva ola de avances en la tecnología de los procesadores. Se introdujo la arquitectura de procesador de 32 bits, lo que permitió un mayor rendimiento y eficiencia. Además, se desarrollaron los primeros procesadores multimedia, un hito que permitió la edición de vídeo y audio en computadoras personales.

El **Intel Pentium** fue lanzado en 1993 como un procesador de 32 bits con **3,21 millones de transistores.** Esto supuso para la compañía estar en lo **más alto del sector** y convertirse en la marca de procesadores por excelencia durante varios años. Todos los ordenadores querían llevar en su interior un procesador Intel Pentium. Dos años más tarde la competencia de Intel, **AMD**, lanzó su **chip AM5x86**, el cual tenía un rendimiento comparable a los procesadores Pentium, pero era capaz de ser instalado en placas 486 más antiguas.

* **Década de 2000:** La década de 2000 fue un período de gran evolución en la tecnología de los procesadores. Se introdujeron los procesadores de 64 bits, lo que permitió una mayor capacidad de procesamiento y mejoró el rendimiento de las aplicaciones de alto rendimiento. Además, los procesadores empezaron a integrarse en una amplia variedad de dispositivos electrónicos, como teléfonos móviles, cámaras digitales y televisores. También se desarrollaron procesadores _multicore_, un hito que permitió un mayor rendimiento y eficiencia energética.

Durante esta década, el Intel Pentium M fue lanzado en 2003 y se diseñó pensando específicamente en dispositivos móviles. El procesador está integrado con la red **Intel PRO/Wireless 2100** y **utiliza menos energía** para permitir una mayor duración de las baterías.

Años más tarde, en el 2004, Intel lanzó su primer procesador de 64 bits para la línea Xeon (Nocona). Con este lanzamiento apareció la arquitectura 64-bit x86, que es la que se utiliza en los ordenadores de hoy en día. Dos años más tarde, Intel inauguró la era de chips con dos y cuatro núcleos con los Intel Core 2 Duo. Gracias a estos procesadores, el rendimiento de los anteriores Pentium 4 aumentó considerablemente.

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216793168-f00640c5-4241-49bd-8c1b-e067185e8954.png" width="550" height="300">
</p>

En el 2008 había muchos aparatos que pedían a gritos ser más inteligentes. Intel lanzó entonces los primeros procesadores ATOM, especialmente diseñados para ultra-portátiles y smartphones.

El **POWER 7 de IBM** fue lanzado en 2009 y contiene 1.200 millones de transistores en un chip de gran tamaño que posee entre 4 y 8 núcleos. Y como última gran innovación de Intel en la decada de los 2000, en el 2010, lanzó los primeros chips con gráfica integrada.

* **Actualidad:**

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216793517-6f7c3759-8101-43de-8a85-9d48dbc30a07.png" width="550" height="250">
</p>

Desde entonces, los procesadores han continuado evolucionando a un ritmo acelerado, con nuevas tecnologías como la inteligencia artificial y la nube llevando a una mayor capacidad y eficiencia. Hoy en día, es posible encontrar procesadores desde **2 núcleos hasta 16 núcleos.**

En el mercado actual, los líderes en procesadores son **Intel y AMD.** Ambas empresas ofrecen una amplia gama de procesadores para una amplia variedad de aplicaciones, incluyendo computadoras de escritorio, portátiles y servidores. Además, hay otras empresas importantes en el mercado, como **Qualcomm en el mercado de procesadores móviles** y **Nvidia en el mercado de procesadores gráficos.**

### Evolución de los transistores.

El transistor fue inventado en 1947, fue construido por **William Shockley**, **John Bardeen** y **Walter H. Brattain** en 1947, trabajaba como un tubo de vacío que permitía amplificar pequeñas corrientes eléctricas de una manera muy simple.

Los científicos hicieron primero un sánduche de materiales semiconductores y luego aplicaron una pequeña corriente, o flujo de electrones, en su región media (llamada base). La corriente alteraba las propiedades de conductividad del material y permitía que un número relativamente grande de electrones fluyera entre las capas externas del semiconductor (llamadas emisor y colector). Rápidamente se convirtió en un componente clave en la electrónica. 

Por un precio relativamente bajo, los transistores hacían su trabajo **sin el calor, tamaño y desgaste de energía de los tubos de vacío.** Los tres físicos de Bell **ganaron el Premio Nobel por su descubrimiento en 1956.** En un principio, los transistores se utilizaron en aplicaciones de **amplificación y conmutación**, pero pronto se descubrió que también podían ser usados para crear circuitos lógicos básicos. 

A partir de ahí, los ingenieros electrónicos comenzaron a desarrollar compuertas lógicas basadas en transistores. Las **compuertas lógicas son elementos básicos que pueden realizar operaciones lógicas**, como la negación (NOT), la conjunción (AND) y la disyunción (OR), utilizando señales eléctricas. Estas compuertas lógicas se combinaron para crear circuitos más complejos, como los flip-flops, que son dispositivos de memoria digital básicos que pueden mantener un bit de información. 

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216794486-ebe1764a-e661-41e4-a352-a409593980b8.png" width="400" height="300">
</p>

A medida que la tecnología avanzó, los flip-flops y las compuertas lógicas se integraron en chips más grandes y complejos, conocidos como microprocesadores. Un microprocesador es un chip que contiene una CPU completa, incluida la arquitectura de la CPU, las unidades de ejecución, los registros y la unidad de control. La combinación de flip-flops, compuertas lógicas y transistores en un solo chip permitió a los ingenieros crear procesadores más pequeños, más rápidos y más eficientes, lo que dio lugar a una revolución en la tecnología de la computación.

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216794800-1077c919-8ab5-48c3-a905-36b8da62c571.png" width="650" height="250">
</p> 