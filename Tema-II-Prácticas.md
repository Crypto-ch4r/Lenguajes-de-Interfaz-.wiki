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
## Práctica #3: Suma en Ensamblador
## Práctica #4: Resta en Ensamblador
## Práctica #5: Multiplicación en Ensamblador
## Práctica #6: División en Ensamblador