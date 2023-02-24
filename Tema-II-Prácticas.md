# Prácticas unidad II
## Práctica #1: Medio sumador en Minecraft utilizando compuertas lógicas básicas
### Resumen
Se realizó un medio sumador simulando compuertas lógicas en Minecraft con redstone y antorchas del mismo material y comprobando su funcionamiento con una tabla de verdad. 

### Objetivo
El objetivo de esta práctica es conocer el funcionamiento de las compuertas lógicas construyendo un medio sumador en Minecraft.

### Introducción
Un medio sumador es un tipo de sumador, un circuito electrónico que realiza la suma de números. La mitad del sumador es capaz de sumar dos dígitos binarios simples y proporcionar el resultado más un valor de acarreo. Tiene dos entradas, llamadas A y B, y dos salidas S (sum) y C (carry). La representación común utiliza una puerta lógica XOR y una puerta lógica AND. Para comprender mejor su funcionamiento, en la presente practica se construirá el medio sumador utilizando componentes de Minecraft para simular las compuertas y salidas de este circuito.

### Metodología
**Compuerta XOR**
<p align="center">
<img src="https://user-images.githubusercontent.com/61950097/221071261-ada3f2d9-eac3-4449-8786-e40f203f15ca.png" width=700>
</p>

**Compuerta AND**
<p align="center">
<img src="https://user-images.githubusercontent.com/61950097/221071328-8af098bd-b4ce-4bfd-8890-7845b75429da.png" width=700>
</p>

Materiales y componentes utilizados:
- Polvo de redstone, repetidores de redstone y antochas de redstone.
- Dos palancas.
- Bloques de cualquier tipo.
- 1 compuerta XOR
- 1 compuerta AND.

Una vez construidas las compuertas utilizando los materiales y componentes que involucran al redstone, nos apoyamos con las palancas para simular la entrada de 1's y 0's en nuestro medio sumador. Al ir introduciendo estos valores podremos ver las salidas como "sum" y "carry" al ver la reacción en los componentes utilizados como salidas (un pistón y lámparas de redstone en este caso). Siguiendo la guía de la tabla de verdad en la siguiente imagen, el pistón se activará cuando se introduzca **POR LO MENOS** un 1 en las entradas del sumador. Por otro lado, la lampara de redstone se activara **SOLAMENTE** si se introducen dos 1's en ambas entradas del sistema, de lo contrario no encenderá. Si tenemos dos 0's como entrada ninguna de las salidas mostrará cambios. Su explicación es bastante sencilla guiándonos con la tabla de verdad, para analizar más a fondo el funcionamiento puedes checar el vídeo explicativo anexado en las referencias de esta práctica.

<p align="center">
<img src="https://user-images.githubusercontent.com/61950097/221073820-b92de47f-7ee5-4f2d-9a44-00bc76e893ca.png" width=700>
</p>

### Resultados
<p align="center">
<img src="https://user-images.githubusercontent.com/61950097/221074414-1325f3f9-61c8-406f-bff3-579141853dc0.png" width=700>
</p>

### Análisis
La práctica resulto ser exitosa al comprobar su correcto funcionamiento con la tabla de verdad perteneciente al medio sumador. Por ende, se puede afirmar que se aplicaron de correctamente las compuertas lógicas.

### Conclusiones
Fue una práctica de lo más interesante al simular circuitos electrónicos en un sistema como lo es Minecraft, de esta forma y en mi opinión personal, se comprende un poco mejor el funcionamiento de estos componentes que muchas veces suele ser complicado de comprender viéndolos solo de forma teórica. Esta práctica tuvo cierto grado de complejidad ya que anteriormente no había usado redstone para cosas tan complejas pero fue bastante divertida de realizar.

### Referencias
- [Vídeo explicativo medio sumador](https://www.youtube.com/watch?v=D_j32KnxJsw)
- Teja, R. (2021, 20 abril). Binary Adder and Subtractor. Electronics Hub. https://www.electronicshub.org/binary-adder-and-subtractor/

## Práctica #2: Hola mundo en Ensamblador
### Resumen
En esta practica se ve mas a fondo el funcionamiento del programa "Hola mundo" en Ensamblador, analizando linea por linea del codigo para comprender los muchos porques del codigo.

### Objetivo
El objetivo de esta practica es como funcionan los registros y demas comandos basicos del lenguaje ensamblador utilizando un "Hola mundo".

### Introduccion
En el desarrollo de esta practica numero 2 analizaremos a fondo el funcionamiento de la sintaxis basica del lenguaje Ensamblador haciendo un programa que imprima "Hola mundo" en la pantalla de la computadora. Se veran a fondo los registros que se utilizaran para la realizacion de la misma y el significado de varias instruccciones o lineas completas del programa.

### Metodologia
<p align="center">
<img src="https://user-images.githubusercontent.com/61950097/221092301-005ba913-8a22-49e7-aec7-eecd85b98ca3.png" width=700>
</p>

**section .data**

Esta seccion es la primera en cualquier programa en Ensamblador, en ella se definen los datos a utilizar al igual que las variables. En este caso estamos declarando una cadena de caracteres "msg" que contiene el mensaje y un carácter de nueva línea "\n" (salto de linea). La instrucción "len equ $ - msg" define la longitud de la cadena como la dirección actual menos la dirección de la cadena, lo que significa que "len" tendrá el valor de la longitud de la cadena "msg".

**section .text**

En esta seccion declaramos el codigo principal del programa, basicamente en esta seccion es donde llevamos a cabo todas las opeaciones que realizara el programa (siendo una impresion en pantalla en este caso). La instrucción "global _start" indica que la etiqueta "_start" es el punto de entrada del programa. La etiqueta "_start" comienza con tres instrucciones "mov" que establecen los valores de los registros "edx", "ecx" y "ebx". El registro "edx" se establece en "len", que es la longitud de la cadena de caracteres "msg". El registro "ecx" se establece en "msg", que es la dirección de la cadena de caracteres "msg". Y el registro "ebx" se establece en 1, que indica la salida estándar.

La siguiente instrucción "mov eax,4" establece el valor del registro "eax" en 4, que indica la llamada del sistema "write". La instrucción "int 0x80" hace la llamada al sistema para escribir la cadena en la salida estándar. La última instrucción "mov eax,1" establece el valor del registro "eax" en 1, que indica la llamada del sistema "exit". La instrucción "int 0x80" hace la llamada al sistema para salir del programa terminando con la ejecucion del mismo.

### Resultados

<p align="center">
<img src="https://user-images.githubusercontent.com/61950097/221095354-a54ebf25-164a-4168-99e0-df25eab8aec2.png" width=700>
</p>

### Analisis
Obtuvimos como resultado el tan esperado y clasico "hola mundo" impreso en el monitor asi como tambien hemos podido comprender un poco mejor como es que funcionan los registros.

### Conclusiones
Durante el desarrollo de esta practica hemos podido reforzar los conocimientos previos que teniamos sobre el lenguaje Ensamblador gracias a una explicacion detallada y documentacion de la misma. Como se menciono en el analisis, se ha podido comprender un poco mejor los registros que usa Ensamblador asi como tambien la importancia de ciertas lineas como es la linea para la salida del programa.

### Referencias
- Programación en lenguaje ensamblador/Primeros conceptos - Wikilibros. (n.d.). https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos
- Lenguaje ensamblador. (s. f.). Departamento de Matemáticas. Recuperado 23 de febrero de 2023, de https://www.mat.uson.mx/lcota/Lenguaje%20ensamblador.htm


## Práctica #3: Suma en Ensamblador
## Práctica #4: Resta en Ensamblador
## Práctica #5: Multiplicación en Ensamblador
## Práctica #6: División en Ensamblador