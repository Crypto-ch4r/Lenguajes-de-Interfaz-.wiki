# 4.1 - El buffer de video en modo texto

Un **buffer** (o búfer en español) es un espacio de memoria dedicado al almacenamiento temporal de información, en el cual se guardan datos durante el tiempo de espera antes de ser procesados. El ejemplo más común de un buffer es el streaming, que es la ejecución de audio o video sin descargarlo a la computadora o dispositivo en el que se quiere utilizar, ya que de no utilizar un búfer de video la posibilidad de que se corte la reproducción por un problema en el ancho de banda es mayor.

Se llama **modo texto** a cualquier modo de vídeo de un ordenador en el que el contenido de la pantalla se representa internamente en términos de caracteres textuales en lugar de píxeles individuales. Típicamente, la pantalla consistirá en una rejilla uniforme de «celdas de caracteres», cada una de las cuales contendrá un carácter del juego de caracteres. El uso del modo texto se hizo popular a principios de los años 1970, cuando los terminales de texto orientados a vídeo empezaron a reemplazar a los teletipos en el uso interactivo de las computadoras.

# 4.2 - Acceso a discos en lenguaje ensamblador
El acceso a discos desde ensamblador es complejo y requiere que se entiendan varios conceptos para poder utilizarlo.

El primero es que para poder escribir o leer desde un disco, se tiene que realizar en bloques de bytes y no byte por byte ya que el acceso implica movimientos mecánicos del disco y que la información en él se almacena por sectores. El proceso de acceso a disco no es llevado a cabo por la UCP, ésta solo envía comandos a la interfaz que maneja la unidad de disco, la cual se encarga de leer o escribir información del área de acceso directo a memoria o DMA (Direct Memory Access), la cual es un espacio de memoria especial para estos procesos.

El segundo concepto importante es cómo está constituido un disco de almacenamiento. Los discos están conformados físicamente por discos a los que se les denomina caras, los cuales estan divididos en anillos concéntricos a los cuales se les denomina pistas (track) y está dividido en un numero determinado de sectores, los cuales son divisiones de las pistas.

![image](https://github.com/Crypto-ch4r/Lenguajes-de-Interfaz-/assets/61950097/125aa55c-ecc6-4057-b282-e77e2881e032)

A continuacion, se presentan tres formas de utilizar el acceso a discos, siendo la primera lectura, la segunda escritura y la tercera calcular espacio libre en un disco.

### AbsoluteRead
Transfiere el contenido de uno o mas sectores del disco al buffer especificado, accesando directamente a los sectores lógicos. En caso de error, se enciende el bit de acarreo y AX contiene el código de error.

´´´
_AbsoluteRead PROC NEAR

ARG Buffer:DWORD,
Start:WORD,NumSect:WORD,
Drive:BYTE= ArgLen        →          Inicializar búfer.

push bp                   →           Almacenar en pila.

mov bp,sp                 →          Almacenar valor bp.

push bx                   →          Permitir acceso a  los argumentos.

push cx                   →          Salvar registros.

push dx                   →          Salvar registros.

push ds                   →          Salvar registros.

mov al,Drive              →          Mover valor de Drive a al.

mov cx,NumSect            →          Mover valor de NumSect a cx.

mov dx,Start              →          Mover valor de Start a dx.

lds bx,Buffer             →          Preparar para lectura.

int 25h                   →          Ejecutar Interrupción 25h para lectura absoluta.

pop bx                    →          Quitar de la pila valor de bx.

pop ds                    →          Quitar de la pila valor de ds.

pop dx                    →          Recuperar registros.

pop cx                    →          Recuperar registros.

pop bx                    →          Recuperar registros

pop bp                    →          Recuperar registros.

ret ArgLen                →          Directiva de retorno.

_AbsoluteRead ENDP        →          Fin del procedimiento _AbsoluteRead
´´´