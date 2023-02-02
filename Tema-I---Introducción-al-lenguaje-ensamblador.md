# 1.1 - Importancia de programación en lenguaje ensamblador

### Definiciones importantes

**Lenguajes de computadora.-** Los lenguajes de computadora, son una **sintaxis codificada** usada por _programadores_ para comunicarse con ella. En la siguiente imagen podemos apreciar algunos ejemplos de ellos.

**Transistor.-** Un transistor es un dispositivo semiconductor. Este se encuentra presente en todos los aparatos tecnológicos (radios, teléfonos, computadoras, etcétera). Permiten el paso de una señal en respuesta a otra. Se fabrican con silicio, germanio, aluminio y aleaciones de estos mismos.

<p align="center">
<img src = "https://user-images.githubusercontent.com/61950097/216386670-e46bf4db-f71f-44c9-b302-19d2a1b65d28.png">
<p/> 

### ¿Qué es el lenguaje ensamblador y cuál es su importancia?
_Assembler_ es un lenguaje de programación de bajo nivel que se usa en microprocesadores. Su estructura se acerca bastante a lo que es el lenguaje máquina. El primer lenguaje ensamblador surgió en los 50s gracias a **Kathleen Booth** marcando un antes y un después en el mundo de la programación ya que gracias al surgimiento del primer lenguaje, desde ese momento fue más fácil realizar programas y de ahí su importancia en la historia de la programación. Por otra parte, su importancia en la actualidad radica en que de esta manera estamos trabajando directamente con el microprocesador y podemos optimizar nuestros códigos de manera manual. Adicionalmente, en este lenguaje se pueden realizar distintos programas que lenguajes de alto nivel no pueden realizar.

:warning: **NOTA:** :warning: Ningún lenguaje ensamblador es igual. **Cada procesador** tiene sus instrucciones y sintaxis que lo caracteriza y diferencia de otros. Un procesador Intel **no tiene las mismas instrucciones** que un procesador AMD.

<p align="center"> 
<b>Optimizar códigos, hacer ingeniería inversa → Ensamblador.</b>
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

# 1.2 CPU

<p align="center">
<img src = https://user-images.githubusercontent.com/61950097/216461705-3e42d969-f974-4398-ad57-8311842a0004.png  width="600" height="450">
</p>

Lo que tenemos aquí arriba es un diagrama representando los componentes del CPU, se puede dividir en tres partes basándonos en su funcionalidad:

* **Unidad de control:** Completa el despliegue de todo el proceso de procesamiento de datos.
* **Unidad de operación lógica:** Completa cada instrucción con el fin de obtener el resultado final deseado del programa.
* **Unidad de almacenamiento:**  Es la responsable de almacenar los datos originales y el resultado de la operación.

ALU (Unidad Aritmética lógica)

**Arquitectura computacional**

CISC - Intel, AMD

RISC - ARM, Arduino

**Registros**

Los registros se conforman de flipflops, estos pueden ser de diferentes bits y poseen una señal de reloj definida por una flecha en los diagramas.