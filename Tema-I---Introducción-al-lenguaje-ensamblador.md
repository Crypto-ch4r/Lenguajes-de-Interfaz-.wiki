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

### Datos históricos

* **1949:** Se inventa el transistor. :bulb: 

* **1959:** Circuito integrado, poseen diferentes configuraciones al igual que los procesadores. 

* **1971:** Surge el boom por los videojuegos. Surge el juego de pingpong, las computadoras utilizaban la arquitectura de 8 bits. :video_game:

* **1971:** Surge el primer microprocesador, el INTEL 4004.

### Ley de Moore

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216406036-040dc153-c9c4-498b-9c48-883e4d6d7c76.png" width="600" height="450">
</p> 

Gordon E. Moore, el cofundador de Intel, fue quien formulo esta ley empírica en la que se establece que aproximadamente cada **dos años** el número de transistores de un microprocesador se duplica y se aplica a cualquier sistema motorizado. En otras palabras, cada dos años se reduce el tamaño de los transistores para agregar más. No obstante en la actualidad ha surgido un problema... El estancamiento de la Ley de Moore debido al límite físico de la tecnología actual.

El **silicio** y el **germanio** que son los materiales más utilizados para hacer estos transistores ya no se puedan compactar más y es posible que no se pueda realizar el siguiente salto por ello es que empresas como Google y Microsoft están trabajando en utilizar grafeno en lugar de silicio o germanio.

# 1.2 El procesador y sus registros internos.

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216461705-3e42d969-f974-4398-ad57-8311842a0004.png" width="400" height="450">
</p>

### Componentes principales de una computadora

**Unidad Central de Procesamiento (CPU):**
Es el cerebro de la computadora, se encarga de realizar calculos y ejecutar programas. Lo que tenemos aquí arriba es un diagrama representando los componentes del CPU, se puede dividir en tres partes basándonos en su funcionalidad:

* **Unidad de control:** Completa el despliegue de todo el proceso de procesamiento de datos.
* **Unidad de operación lógica:** Completa cada instrucción con el fin de obtener el resultado final deseado del programa.
* **Unidad de almacenamiento:**  Es la responsable de almacenar los datos originales y el resultado de la operación.

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216777770-a064b9fa-dc5e-476e-9f3e-d5399fe4019f.png" width="600" height="450">
</p>

### Tarjeta madre
Lo que se puede ver en la imagen de arriba es la tarjeta madre de una computadora. Es la pieza principal de los circuitos a la que se conectan otras piezas y crean un conjunto. La tarjeta madre permite que estos componentes se conecten y comuniquen  entre sí, por ello, si la tarjeta madre se daña estas en un grave problema. 

### Componentes de la tarjeta madre y de la computadora

* **Unidades ópticas como DVD y CD-ROM:** Es un dispositivo que permite leer y grabar archivos en discos de DVD, CD y Blu-ray en una computadora. Este posee unos lentes que proyectan ondas electromagnéticas, que son responsables de la lectura y escritura de la información en los CD's o DVD. Son más común en PC's de escritorio. En las laptops poco a poco se han dejado de implementar con el paso de los años porque se piensa que es un **hardware innecesario** ya que hoy en día el USB y el almacenamiento en nube facilitan el guardado de información.

* **Tarjetas de vídeo (GPU):** Es un circuito electrónico especializado que acelera la creación y renderización de imágenes, vídeos y animaciones. Realiza cálculos matemáticos rápidos, liberando a la CPU para que pueda realizar otras tareas. Hay dos tipos, las **tarjetas gráficas integradas** que **se localizan directamente en la CPU** y **comparten la misma memoria RAM** y las que son dedicadas, estas **tienen su propia tarjeta y memoria.**

* **Tarjetas de sonido: ** Se trata de un controlador que puede insertarse en una ranura ISA (o PCI para las más recientes). Aunque en la actualidad cada vez son más frecuentes las placas madre que incluyen su propia tarjeta de sonido. Permite administrar la entrada y salida del audio.

* **Disco duro:** Es una unidad de hardware donde se almacenan los archivos y programas permanentes de la computadora. Toda computadora posee uno de manera interna, pero también hay discos duros externos que pueden usarse para ampliar el almacenamiento de una computadora. Existen dos tipos:

* **HDD:** Es el tipo "más tradicional" de disco duro. Está compuesto por discos magnetizados (también llamados platos) que giran rápidamente normalmente entre 5400 y 15000 RPM. Cuanto más rápido gira el disco magnético, más rápido puedes acceder a la información que contiene.

* **SSD:** Las unidades de estado sólido son el tipo de disco duro más nuevo, son usados en laptops de alta gama y en todos los teléfonos inteligentes y tabletas. Usan una memoria flash como los flash USB. Aquí en lugar de imanes, se usan semiconductores que almacenan datos mediante la alteración del estado eléctrico de los billones de circuitos en las SSD. Tienden a durar más que las HDD y son más rápidos.

* **Procesador:** Es el cerebro del sistema, tal y como su nombre lo indica, **procesa* todo lo que ocurre en la PC y ejecuta todas las acciones que existen. Este componente es parte del hardware de muchos dispositivos, no solo de las PC. Están hechos de silicio y van en el socket sobre la placa madre. Los fabricantes de procesadores de PC más populares son **Intel** y **AMD.**

* **Tarjetas de memoria (RAM):** También conocida como memoria de acceso aleatorio, es la memoria de la computadora que se encarga de almacenar los datos que un programa necesita mientras se ejecuta. Con ser de acceso aleatorio se refiere a al tipo de almacenamiento de datos que permite que se pueda acceder a los datos almacenados en **cualquier** orden y no en secuencia como los discos, cintas magnéticas, etc.

* **Fuente de poder:** Proporciona energía a todos los componentes de la computadora.

* **Pantalla:** Muestra la información en la computadora.

* **Teclado y mouse:** Son los dispositivos de entrada principales para interactuar con la computadora.


ALU (Unidad Aritmética lógica)

**Arquitectura computacional**

CISC - Intel, AMD

RISC - ARM, Arduino

**Registros**

Los registros se conforman de flipflops, estos pueden ser de diferentes bits y poseen una señal de reloj definida por una flecha en los diagramas.