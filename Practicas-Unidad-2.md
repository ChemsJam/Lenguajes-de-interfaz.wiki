## Resumen

En esta práctica se pretende explicar cómo está estructurado línea a línea un programa que manda un mensaje a pantalla.

## Objetivo

Imprimir un mensaje a pantalla y explicar como funciona.

## Introducción

La impresión de mensajes en pantalla en ensamblador es una forma común de proporcionar información al usuario mientras se ejecuta un programa. Esto es especialmente útil en programas que no tienen una interfaz gráfica de usuario o que se ejecutan en sistemas sin una pantalla gráfica, como servidores o sistemas embebidos.

## Metodología

![Captura de pantalla de 2023-05-30 09-47-15](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/f0a98330-7975-448f-bf3d-acffbc230610)
 
    *En la línea 2 definimos el mensaje que queremos imprimir en la pantalla.
    *En la línea 7 se manda llamar a la función que imprime la cadena de caracteres en pantalla
    *En la línea 9 mov nos sirve para guardar el mensaje que se va a imprimir en pantalla.
    *En la línea 10 describe el archivo que se va a almacenar
    *En la línea 11 msg nos sirve como la dirección de la cadena que se va a imprimir.
    *En la línea 12 el número 11 nos sirve para saber la longitud de la cadena.
    *La línea 13 el 0x80 manda a llamar al sistema o lo interrumpe para imprimir el mensaje
    *Después se manda llamar a la función que termina el programa en el siguiente bloque
    *En la línea 15 es el código de la función "salir" del sistema
    *La línea 16 sirve como código de salida del programa.
    *En la línea 17 el 0x80 manda llamar al sistema para terminar el programa.

## Resultados

En mi caso obtengo el mensaje "No me quiero ir señor Stark", ya que hice algunas modificaciones en el código, sin embargo funciona.

## Análisis

Todo está en orden y llegamos al resultado esperado.

## Conclusiones

Me fue mas sencillo a lo largo de está practica el entender como funciona la impresión de cadenas de texto, ademas de saber
el como aparecen si no se da un largo de la cadena de texto apropiado.

# Practica SUMA

## Resumen

A lo largo de esta practica veremos como realizar la suma de dos dígitos menores que 10.

## Objetivo

Aprender a realizar una operación básica como la suma de dos dígitos y mostrar el resultado en pantalla.

## Introducción

En ensamblador, la suma es una operación aritmética que permite sumar dos valores y obtener el resultado.
Metodología

## Metodología

![Captura de pantalla de 2023-05-30 10-29-03](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/2d3ff093-14bf-4cb3-9b1f-3be051c8d68c)


    *En la línea 2 se declara la variable que almacenara el resultado.
    *En la línea 11 suma todo lo que existe en eax y ebx y se guarda en eax.
    *La línea 12 se convierte todo a código ASCCI en la línea 18 se tiene la dirección de la variable que contiene al resultado.
    *De la línea 23 a 25 se manda llamar al sistema para terminar.

## Resultado

Logramos llegar al resultado esperado, por lo cual es mas que un hecho que está bien el código.

Análisis

analizando el sistema creo que todo salió correctamente de acuerdo al objetivo de la práctica.
Conclusiones

si queremos que funcione con números de dos dígitos o más el código debe de modificarse y por ende debemos de investigar el numero correspondiente a la conversión ASCCI.

# Resta

## Resumen

En esta práctica se muestra cómo se realiza la resta de dos dígitos menores a 10 en ensamblador.

## Objetivo

Aprender a realizar una operación básica como la resta de dos dígitos y mostrar el resultado en pantalla.

## Introducción

En ensamblador, la resta es una operación aritmética que permite restar dos valores y obtener el resultado.

## Metodología
![Captura de pantalla de 2023-05-30 11-22-04](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/10f6b17b-1f6d-4b5d-9a42-fcb99a56d919)
 
    *En la línea 2 se declara la variable que almacenara el resultado.
    *En la línea 11 resta todo lo que existe en eax y ebx y se guarda en eax.
    *La línea 12 se convierte todo a código ASCII en la línea 18 se tiene la dirección de la variable que contiene al resultado.
    *De la línea 23 a 25 se manda llamar al sistema para terminar.

## Resultados

Como resultado final obtuvimos la resta de 8 - 1 que como resultado nos da en pantalla un 7.

## Análisis

analizando el sistema creo que todo salió correctamente de acuerdo al objetivo de la práctica.

## Conclusiones

si queremos que funcione con números de dos dígitos o más el código debe de modificarse y por ende debemos de investigar el numero correspondiente a la conversión ASCII de igual forma si queremos que funcione con dígitos negativos.

# Practica MULTIPLICACION

## Resumen

En esta práctica se muestra cómo se realiza la multiplicación de dos dígitos en ensamblador.

## Objetivo

Aprender a realizar una operación básica como la multiplicación de dos dígitos y mostrar el resultado en pantalla.

## Introducción

En ensamblador, la suma es una operación aritmética que permite multiplicar dos valores y obtener el resultado.

## Metodología
![Captura de pantalla de 2023-05-30 11-43-02](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/4e6faf30-2b88-45c2-8c2b-d5222bc7fded)


    *En la línea 2 se declara la variable que almacenara el resultado.
    *En la línea 11 se multiplica todo lo que existe en eax y ebx y se guarda en eax.
    *La línea 13 se convierte todo a código ASCII en la línea 18 se tiene la dirección de la variable que contiene al resultado.
    *De la línea 22 a 24 se manda llamar al sistema para terminar.

## Resultados

Como resultado final obtuvimos la multiplicación de 3 * 2 que como resultado nos da en pantalla un 6.

## Análisis

analizando el sistema creo que todo salió correctamente de acuerdo al objetivo de la práctica.

## Conclusiones

si queremos que funcione con números de dos dígitos o más el código debe de modificarse y por ende debemos de investigar el numero correspondiente a la conversión ASCCI.

# Practica DIVISION
## Resumen

En esta práctica se muestra cómo se realiza la división de dos dígitos en ensamblador.

## Objetivo

Aprender a realizar una operación básica como la división de dos dígitos y mostrar el resultado en pantalla.

## Introducción

En ensamblador, la división es una operación aritmética que permite dividir dos valores y obtener el resultado.

## Metodología
![Captura de pantalla de 2023-05-30 11-53-47](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/bb4ed4f0-3c32-473e-a6f5-0381c413ab10)


    *En la línea 2 se declara la variable que almacenara el resultado. en la línea 8 se almacena el primer valor en la línea 9 se borra el registro en la línea 10 se almacena el segundo valor
    *En la línea 12 se divide todo lo que existe en eax y ebx y se guarda en eax.
    *La línea 14 se convierte todo a código ASCII
    *De la línea 18 a la 22 se imprime el resultado en la terminal
    *De la línea 25 a 27 se manda llamar al sistema para terminar.

## Resultados

En mi caso el resultado de la division es 3, ya que 9/3 da como resultado 3, lo que significa que el código está bien.

## Análisis

analizando el sistema creo que todo salió correctamente de acuerdo al objetivo de la práctica.

## Conclusiones

si queremos que funcione con números de dos dígitos o más el código debe de modificarse y por ende debemos de investigar el numero correspondiente a la conversión ASCCI.

# Practica Rotación a la izquierda
## Resumen

En esta práctica se muestra cómo se utiliza el comando rol para hacer la rotación de datos hacia la izquierda.
## Objetivo

Aprender cómo funciona el rotación a la izquierda y que esto sea mostrado en pantalla.
## Introducción

ROL desplaza todos los bits de una posición hacia la izquierda.
## Metodología

![Captura de pantalla de 2023-05-30 12-08-23](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/ba69612f-92cc-4f86-a482-1f80ef29cc8e)

    *En la línea 2 se indica un salto de línea.
    *En la línea 12 se le indica un movimiento de 128 bits
    *En la línea 13 se le indica que va a rotar hacia la izquierda con rol
    *Se va a desplazar a la izquierda de 1 bit.
    *De la línea 18 a la 22 se guarda el resultado.
    *De la línea 24 a la 28 se imprime a pantalla
    *De la línea 30 a la 32 se indica al sistema el término del programa

## Resultados
Como resultado final obtuvimos el numero 1 en pantalla por el desplazamiento que hace.

## Análisis

Analizando el sistema creo que todo salió correctamente de acuerdo al objetivo de la práctica.

## Conclusiones

Me queda claro cómo funciona la rotación a la izquierda sin embargo, no termino de comprender en que se podría aplicar en base al funcionamiento de un aplicación a un sistema verdadero.
Practica Desplazamiento a la izquierda

## Resumen

En esta práctica se muestra cómo se utiliza el comando shl para desplazar datos a la izquierda

## Objetivo

Aprender cómo funciona el desplazamiento de información a la izquierda y que esto sea mostrado en pantalla.

## Introducción

Utilice SHL para desplazar el operando de la izquierda, que es siempre tratado como sin signo. El número de bits a desplazar viene dado por el operando de la derecha, interpretado como un valor entero entre 0 y 32.

# Metodología

