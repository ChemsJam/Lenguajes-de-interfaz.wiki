# Práctica No. 1 - Operación lógica AND
## Resumen
En esta práctica se presenta un programa en ensamblador que realiza una operación lógica AND entre dos valores y muestra el resultado en pantalla. El resultado obtenido se convierte en su representación ASCII y se muestra como una cadena de caracteres.

## Objetivo
El objetivo de esta práctica es familiarizarse con el funcionamiento de las operaciones lógicas en ensamblador.

## Introducción
En el lenguaje ensamblador, una de las operaciones lógicas más comunes es la operación AND. Esta operación se utiliza para realizar una operación lógica bit a bit entre dos valores, en la que el resultado es verdadero si ambos bits correspondientes son verdaderos. En ensamblador, la operación AND se representa por la instrucción "AND", que toma dos operandos y realiza la operación lógica AND entre ellos. La operación AND es ampliamente utilizada en la programación de bajo nivel para realizar tareas como la limpieza de bits específicos en un registro, el enmascaramiento de bits para obtener ciertos valores y la comparación de bits específicos en dos valores. La comprensión de las operaciones AND en ensamblador es fundamental para cualquier persona que desee programar en este lenguaje de bajo nivel.

## Metodología
```
section .data
msg db "El resultado es: ", 0x0A, 0x0D
lonmsg equ $ - msg

section .bss
resultado resb 1

section .text
global _start

_start:
    ; Carga los valores 2 y 1 en los registros al y bl, respectivamente
    mov al, 2
    mov bl, 1
    ; Realiza la operación AND entre ambos valores
    and al, bl
    ; Agrega un 48 al registro al (valor ASCII del carácter '0') y almacena el resultado en la variable resultado
    add al, 48
    mov [resultado], al
    ; Imprime la cadena msg por pantalla utilizando la interrupción 0x80
    mov eax, 4
    mov ebx, 1
    mov ecx, msg
    mov edx, lonmsg
    int 0x80
    ; Imprime el valor almacenado en la variable resultado por pantalla
    mov eax, 4
    mov ebx, 1
    mov ecx, resultado
    mov edx, 1
    int 0x80
    ; Sale del programa
    mov eax, 1
    xor ebx, ebx
    int 0x80
```

## Resultados
image Análisis El programa hace uso de la instrucción AND para realizar una operación a nivel de bits donde el resultado será 1 solo si ambos bits son 1.

## Conclusión
En conclusión, la operación AND en lenguaje ensamblador es una de las operaciones lógicas más importantes y frecuentemente utilizadas en la programación de bajo nivel. Permite realizar operaciones bit a bit entre dos valores y obtener resultados verdaderos solo cuando ambos bits correspondientes son verdaderos.

# Práctica #2 - Operación lógica OR
## Resumen
El programa realiza una operación lógica OR entre dos valores, convierte el resultado a su representación ASCII y lo muestra por pantalla junto con una cadena de caracteres.

## Objetivo
Conocer y aplicar el funcionamiento de realizar operaciones lógicas para ayudar a resolver pequeñas problemáticas con ayuda de ensamblador.

## Introducción
La operación OR es una operación lógica comúnmente utilizada en el lenguaje ensamblador para realizar una operación bit a bit entre dos valores. Esta operación devuelve un resultado verdadero si al menos uno de los bits correspondientes es verdadero. La operación OR se representa por la instrucción "OR" en ensamblador y se utiliza en una variedad de tareas de programación de bajo nivel, como la configuración de bits específicos en un registro y la combinación de máscaras de bits para obtener ciertos valores.

## Metodología
```
section .data
   msg db "El resultado es: ", 0x0A, 0x0D
   lonmsg equ $-msg

section .bss
   resultado resb 1

section .text
   global _start

_start:
mov al, 2
mov bl, 1
or al, bl
add al, 48
mov[resultado], al

mov eax, 4
mov ebx, 1
mov ecx, msg
mov edx, lonmsg
int 0x80

mov eax, 4
mov ebx, 1
mov ecx, resultado
mov edx, 1
int 0x80

mov eax, 1
mov ebx, 0
int 0x80
```
El código del programa está dividido en diferentes secciones, cada una con un propósito específico. En la sección .data se define un mensaje que será impreso en pantalla, junto con dos caracteres especiales para indicar un salto de línea y un retorno de carro. La constante "lonmsg" indica la longitud del mensaje. En la sección .bss se reserva un espacio de memoria para almacenar el resultado de una operación. El código principal del programa se encuentra en la sección .text y comienza con una etiqueta "_start" que se marca como global. En este caso, el programa realiza una operación lógica OR entre los valores 2 y 1, convierte el resultado en su representación ASCII y lo guarda en la memoria reservada en la sección .bss. Luego, se utiliza una interrupción del sistema operativo para imprimir el mensaje y el valor almacenado en la variable resultado. Finalmente, el programa termina con otra interrupción del sistema operativo para salir del programa. Para realizar estas interrupciones, el programa carga los registros necesarios.

## Resultados
```
El resultado es:
3
```

## Análisis
El resultado es un 3 porque ambos números 2 y 1 tienen un bit en 1. Al realizar la operación OR nos queda el número 3 que en número binario contiene dos 1 al inicio.

## Conclusión
La operación OR es una operación lógica comúnmente utilizada en el lenguaje ensamblador y otras áreas de la programación para realizar una operación bit a bit entre dos valores. Esta operación devuelve un resultado verdadero si al menos uno de los bits correspondientes es verdadero

# Práctica #3 - Par o impar
## Resumen
Este programa en lenguaje ensamblador verifica si un número es par o impar y muestra el resultado en la pantalla. Utiliza la operación lógica AND para comprobar si el número es divisible por dos y, en función del resultado obtenido, salta a diferentes partes del código. De esta manera, el programa utiliza las operaciones lógicas en ensamblador para resolver un problema específico y mostrar el resultado en la pantalla utilizando las funciones del sistema operativo.

## Objetivo
Aplicar conocimientos de saltos condicionales y de operaciones lógicas dando resolución a una pequeña problemática.

## Introducción
Los saltos condicionales en ensamblador son instrucciones que permiten al programa tomar diferentes caminos o "saltar" a diferentes secciones de código, dependiendo de una condición específica. Estas condiciones se basan en el estado de los registros o flags del procesador, que se modifican por instrucciones previas.

Por ejemplo, la instrucción "je" (jump if equal) salta a una etiqueta específica si el último resultado de comparación fue igual. La instrucción "jne" (jump if not equal) salta si el resultado fue diferente. Otras instrucciones condicionales comunes incluyen "jg" (jump if greater), "jl" (jump if less), "jge" (jump if greater or equal) y "jle" (jump if less or equal).

Estas instrucciones condicionales se utilizan comúnmente en combinación con operaciones lógicas y comparaciones para tomar decisiones en tiempo de ejecución y permitir que el programa tome diferentes caminos en función de las condiciones actuales. La comprensión y aplicación adecuada de los saltos condicionales es esencial para la programación en ensamblador y la resolución de problemas específicos.

## Metodología
```
section .data

msg2 db "Es par", 10, 13
lonmsg2 equ $-msg2
msg3 db "es impart", 10, 13
lonmsg equ $-msg3

section .text
global _start

_start_
mov al, 7
mov bl, 1

and al, bl

jz espar

mov eax, 4
mov ebx, 1
mov ecx, msg3
mov edx, lonmsg3
int 0x80

jmp salir

espar:
mov eax, 4
mov ebx, 1
mov ecx, msg2
mov edx, lonmsg2
int 0x80

salir:
mov eax, 1
mov ebx, 0
int 0x90
```
## Resultados
```
Es impar
```

## Análisis
Se utilizaron conceptos aprendidos en prácticas pasadas para determinar si un número es par o impar partiendo de la premisa de que cualquier número impar tendrá el bit que esta más a la derecha en 1.

## Conclusión
En resumen, los saltos condicionales en ensamblador son esenciales para la programación y la resolución de problemas específicos. Permiten a los programas tomar decisiones en tiempo de ejecución y saltar a diferentes secciones de código en función de las condiciones actuales. La comprensión y aplicación adecuada de los saltos condicionales es fundamental para el desarrollo de programas eficientes y efectivos en lenguaje ensamblador.

# Practica #4 - If
## Resumen
El código es un programa que compara dos números y muestra el resultado en la pantalla. Utiliza diferentes acciones que se pueden hacer en lenguaje ensamblador, como mover valores de un lugar a otro, comparar valores, saltar a diferentes lugares en el programa según ciertas condiciones, y mostrar el resultado en la pantalla utilizando una interrupción en el sistema operativo.

## Objetivo
Conocer y aplicar las estructuras de control en lenguaje ensamblador de manera similar a como sucedería en otros lenguajes de programación.

## Introducción
Los saltos condicionales en ensamblador son instrucciones que permiten al programa tomar diferentes caminos o "saltar" a diferentes secciones de código, dependiendo de una condición específica. Estas condiciones se basan en el estado de los registros o flags del procesador, que se modifican por instrucciones previas.

## Metodología
```
section .bss
resultado resb 1

section .text
global _start

_start:
mov eax, 5
mov ebx, 9

cmp eax, 6
jz funcionif
jnz funcionelse

funcionif:
mov ebx, 1
jmp salir

funcionelse:
mov ebx, 0
jmp salir

salir:
add ebx, 48
mov [resultado], ebx

mov eax, 4
mov ebx, 1
mov evx, resultado
mov edx, 1
int 0x80

mov eax, 1
mov ebx, 0
int 0x80
```

Se define una variable llamada "resultado" de un byte de tamaño.
Se declara la etiqueta "_start" como el punto de entrada del programa.
Se asignan los valores 5 y 9 a las variables eax y ebx, respectivamente.
Se compara el valor de eax con 6 mediante la línea "cmp eax, 6".
Si el valor de eax es igual a 6, se salta a la etiqueta "funcionif".
Si el valor de eax no es igual a 6, se salta a la etiqueta "funcionelse".
La etiqueta "funcionif" mueve el valor 1 a la variable ebx.
La etiqueta "funcionelse" mueve el valor 0 a la variable ebx.
La etiqueta "salir" agrega 48 al valor de ebx para convertirlo en el código ASCII correspondiente al número, y luego mueve el valor de ebx a la variable resultado.
Se utilizan las llamadas al sistema int 0x80 para imprimir el valor de la variable resultado en la consola.
Se establecen los valores de eax, ebx, ecx y edx para indicar que se escribirá en la consola el valor de resultado.
Se utiliza la llamada al sistema int 0x80 para salir del programa, con eax establecido en 1 para indicar que el programa se está cerrando y ebx establecido en 0 para indicar que no se produjo un error.

## Resultado
```
0
```

Análisis
Se usaron los saltos condicionales para implementar la estructura if/else de lenguajes de alto nivel.

Conclusión
En conclusión, los saltos condicionales son fundamentales para la implementación de estructuras de control de flujo en lenguaje ensamblador, como el condicional if/else. A través de la comparación de valores y la utilización de instrucciones como jz y jnz, se pueden tomar decisiones en función del resultado de las comparaciones y saltar a diferentes partes del programa para ejecutar diferentes acciones. De esta manera, se pueden crear programas más complejos y con mayor funcionalidad en lenguaje ensamblador.

# Practica #5 - For
## Resumen
Este código es un programa que utiliza un bucle para hacer algunas operaciones matemáticas simples y luego mostrar los resultados en la pantalla. Se utilizan diferentes instrucciones para sumar y restar valores y se utilizan llamadas al sistema para imprimir los resultados en la consola. En resumen, el programa muestra cómo se pueden utilizar las instrucciones básicas de ensamblador para realizar operaciones matemáticas y mostrar los resultados en la pantalla.

## Objetivo
Conocer y aplicar las estructuras de control en lenguaje ensamblador de manera similar a como sucedería en otros lenguajes de programación.

## Introducción
La instrucción "loop" es una instrucción de control de flujo en lenguaje ensamblador que se utiliza para crear bucles. Esta instrucción se utiliza para repetir un bloque de código un número específico de veces, controlando el número de iteraciones mediante la decrementación de un contador en cada iteración. La instrucción loop se utiliza a menudo junto con la instrucción cmp para comparar el contador con un valor límite y controlar así el número de veces que se ejecuta el bucle. Esta instrucción es muy útil para implementar estructuras de control de flujo complejas en lenguaje ensamblador y para optimizar el rendimiento de los programas.

## Metodología
```
section .bss
resultado resb 1

section .text
global _start

_start:

mov ecx, 3
mov eax, 0
mov ebx, ecx

for:
and ecx, ebx
jz suma
sub ebx, 2

suma:
add eax, ecx
loop for

add eax, 48

mov [resultado], eax

mov eax, 4
mov ebx, 1
mov ecx, resultado
mov edx, 1
int 0x80

mov eax, 1
mov ebx, 0
int 0x80
```

El programa define una sección de datos y declara una variable llamada "resultado".
Luego, se define una sección de texto y se declara una etiqueta "_start" como el punto de entrada del programa.
El programa mueve el valor 3 a la variable "ecx", y los valores 0 y 3 a las variables "eax" y "ebx", respectivamente.
El programa entra en un bucle for que realiza varias operaciones aritméticas con los valores de "ecx" y "ebx", con el objetivo de sumar solo los números impares (1 y 3).
En cada iteración del bucle, se comprueba si "ecx" y "ebx" tienen algún bit en común utilizando la operación "and", y si es así, se resta 2 de "ebx".
Luego, se agrega el valor de "ecx" a "eax", y se utiliza la instrucción "loop" para repetir el bucle hasta que "ecx" se vuelve cero.
Después de salir del bucle, el programa agrega el valor ASCII correspondiente a "eax", lo mueve a la variable "resultado", y lo imprime en la consola utilizando una llamada al sistema "int 0x80".
Finalmente, el programa sale mediante otra llamada al sistema "int 0x80".

## Resultados
```
4
```

## Análisis
El uso de la estructura de control "for" en lenguaje ensamblador permite una programación más eficiente y controlada. Aunque el código puede resultar difícil de leer y entender para programadores no familiarizados con el lenguaje ensamblador, proporciona un mayor control sobre el hardware y la memoria del sistema, lo que lo hace útil en aplicaciones de bajo nivel y de alto rendimiento.

## Conclusiones
En conclusión, la instrucción loop es una herramienta útil para implementar ciclos en lenguaje ensamblador. Permite repetir un conjunto de instrucciones un número específico de veces, utilizando el registro de contador de ciclo. Es importante tener en cuenta que el uso incorrecto de esta instrucción puede provocar un bucle infinito o un comportamiento inesperado del programa. Por lo tanto, es necesario conocer bien cómo funciona esta instrucción y cómo integrarla adecuadamente en el código ensamblador.

# Práctica 6 - Procedimientos
## Resumen
La siguiente práctica muestra el uso de procedimientos en ensamblador.

## Objetivo
Conocer el funcionamiento de los procedimientos en ensamblador.

## Introducción
Los procedimientos de ensamblador son una parte fundamental de la programación en ensamblador. Un procedimiento es un conjunto de instrucciones que realizan una tarea específica dentro de un programa más grande. Los procedimientos permiten a los programadores escribir código modular, reutilizable y fácil de mantener, ya que pueden ser llamados desde diferentes partes del programa y se encargan de realizar tareas específicas sin que el programador tenga que preocuparse por los detalles internos de cómo se realiza la tarea.

## Metodología
```
section .data
msg1 db "mensaje 1", 0xA, 0xD
len1 equ $-msg1
msg2 db "mensaje 2", 0xA, 0xD

section .text
global _start

imprimer:
mov eax, 4
mov ebx, 1

int 0x80
ret

_start:
mov ecx, msg1
mov edx, len1

call imprime

mov eax, 1
mov ebx, 0
int 0x80
```

La práctica muestra como imprimir un mensaje utilizando procedimientos.

Primero se declaran las variables para guardar los mensajes. También se crean variables para guardar la longitud de las cadenas.
Se define la función para imprimir. Esta función tiene las instrucciones que se repiten cada de que se quiere imprimir en consola.
En el procedimiento principal (_start) se mueven los datos que se necesitan imprimir a los registros correspondientes.
Se llama al procedimiento para imprimir usando la palabra CALL.
La función para imprimir retorna utilizando la palabra RET. Es útil porque no hay que utilizar saltos para regresar al punto donde se llamó el procedimiento.

Resultados

```
mensaje 1
```

## Análisis
La práctica muestra cómo utilizar procedimientos para imprimir mensajes en ensamblador. Se utilizan variables para almacenar los mensajes y se define una función para imprimirlos. En el procedimiento principal, se mueven los datos necesarios y se llama al procedimiento para imprimir. La función para imprimir retorna utilizando RET para volver al punto de llamada.

## Conclusión
En conclusión, los procedimientos son una herramienta esencial en la programación en ensamblador ya que permiten escribir código modular y reutilizable. Al utilizar procedimientos, los programadores pueden dividir su código en tareas más pequeñas y fáciles de entender, lo que facilita la creación y mantenimiento de programas complejos. Además, los procedimientos pueden mejorar el rendimiento de un programa al evitar la duplicación innecesaria de código y reducir la necesidad de saltos y desvíos en el flujo de control.

# Práctica 7 - Macros
## Resumen
En esta práctica se muestra el uso de las macros en ensamblador. La práctica consistió en imprimir en un ciclo cierta cantidad de veces un mensaje. La parte del código que hacía la función de impresión era la macro definida.

## Objetivo
Conocer el concepto de macros en ensamblador

## Introducción
Las macros en ensamblador son una herramienta muy útil que permite simplificar y acelerar el proceso de programación en lenguaje ensamblador. Las macros son un conjunto de instrucciones que se pueden definir y llamar varias veces en un programa. Estas instrucciones pueden ser comandos complejos que se repiten con frecuencia en el código, lo que hace que el programa sea más fácil de leer, mantener y modificar. Además, las macros permiten crear bloques de código reutilizables que pueden ser compartidos por varios programas. El uso de macros en ensamblador puede ayudar a reducir errores de programación y mejorar la eficiencia del código.

## Metodología
```
$macro print 2
mov eax, 4
mov ebx, 1
mov ecx, %1
mov edx, %2
int 0x80
%endmacro

%macro exit 0
mov eax, 1
mov ebx, 0
int 0x80
%endmacro

section .bss
num resb1

section .data
msg db "Hello, worlod!", 0xa
len equ $ - msg

section .text 
global _start

_start:
mov ecx, 3

for:
mov[num], ecx
print msg, len
mov ecx, [num]
loop for

exit
```

Este código está escrito en el lenguaje ensamblador x86 y tiene como objetivo imprimir el mensaje "Hello, world!" en la pantalla tres veces y luego salir del programa.

Primero se define una macro llamada "print" que toma dos argumentos y utiliza la llamada al sistema "int 0x80" para imprimir una cadena de caracteres en la pantalla. Luego se define otra macro llamada "exit" que utiliza la misma llamada al sistema para salir del programa.

Después se definen dos secciones: ".bss" que se utiliza para reservar espacio para la variable "num" y ".data" que se utiliza para almacenar el mensaje "Hello, world!" y su longitud.

En la sección ".text", se declara la etiqueta global "_start" que es el punto de entrada del programa. Dentro de la etiqueta "_start", se mueve el valor 3 al registro "ecx".

Luego, se utiliza un bucle "for" para imprimir el mensaje tres veces. Dentro del bucle, se mueve el valor de "ecx" a la variable "num" y se llama a la macro "print" para imprimir el mensaje. Después, se vuelve a mover el valor de "num" a "ecx" y se utiliza la instrucción "loop" para repetir el bucle hasta que "ecx" se convierta en cero.

Resultados
```
Hello, world!
Hello, world!
Hello, world!
```

## Análisis
Fue necesario almacenar temporalmente el valor de ecx en una variable porque este registro se utiliza para el loop y además para imprimir en pantalla.

## Conclusión
Las macros son una característica útil de los lenguajes ensambladores que permiten definir secuencias de instrucciones que pueden ser reutilizadas en diferentes partes de un programa. En el código que se proporcionó, se definieron dos macros: "print" y "exit". La macro "print" se utiliza para imprimir una cadena de caracteres en la pantalla, mientras que la macro "exit" se utiliza para salir del programa.

Las macros permiten a los programadores escribir código más legible y fácil de entender, ya que pueden utilizar nombres significativos para las secuencias de instrucciones en lugar de repetir las mismas instrucciones una y otra vez. Además, las macros pueden ayudar a reducir los errores y el tiempo de desarrollo al permitir a los programadores escribir código más eficiente y modular.
