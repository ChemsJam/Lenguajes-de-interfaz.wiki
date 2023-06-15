# Operación lógica AND
## Resumen
En el lenguaje de programación ensamblador, las macros y los procedimientos son dos elementos distintos que se utilizan para agrupar instrucciones y facilitar la reutilización de código.

## Objetivo
El propósito de esta práctica es adquirir familiaridad con el uso de operaciones lógicas en el lenguaje ensamblador. Las operaciones lógicas son fundamentales en programación, ya que permiten realizar manipulaciones y evaluaciones de datos a nivel de bits.

## Introducción
La operación lógica AND es una de las operaciones más comunes en el lenguaje ensamblador. Su función principal es realizar una operación bit a bit entre dos valores, obteniendo un resultado en el que cada bit es verdadero si ambos bits correspondientes de los operandos son verdaderos.

En el lenguaje ensamblador, la operación AND se representa mediante la instrucción "AND". Esta instrucción toma dos operandos y realiza la operación lógica AND entre ellos. Su uso es frecuente en la programación de bajo nivel, ya que permite realizar diversas tareas, como la limpieza de bits específicos en un registro, la obtención de ciertos valores mediante el enmascaramiento de bits y la comparación de bits específicos en dos valores.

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
```
El resultado es:
0
```

## Análisis 
El programa utiliza la instrucción AND para llevar a cabo una operación a nivel de bits en la que el resultado será igual a 1 solo si ambos bits correspondientes de los operandos son 1. Esta operación lógica bit a bit se realiza utilizando la instrucción AND, que toma dos operandos y realiza la operación AND entre ellos.


## Conclusión
La operación AND en lenguaje ensamblador es una de las operaciones lógicas más fundamentales y ampliamente utilizadas en la programación de bajo nivel. Esta operación permite realizar operaciones a nivel de bits entre dos valores, obteniendo como resultado un valor verdadero (1) solo cuando ambos bits correspondientes de los operandos son verdaderos (1).

# Operación lógica OR
## Resumen

El programa en lenguaje ensamblador realiza una operación lógica OR entre dos valores y luego procede a convertir el resultado obtenido a su representación ASCII para mostrarlo en pantalla junto con una cadena de caracteres.

## Objetivo
Conocer y aplicar el funcionamiento de las operaciones lógicas en ensamblador es fundamental para resolver problemáticas de manera eficiente y precisa. Las operaciones lógicas, como AND, OR, XOR y NOT, permiten manipular y comparar valores a nivel de bits, lo que brinda mayor control sobre los datos y facilita la solución de diversos problemas.

## Introducción
La operación OR es fundamental en ensamblador, ya que combina bits de dos valores para obtener un resultado basado en su estado lógico. Se representa con la instrucción "OR" y realiza la operación bit a bit entre dos operandos.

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
El programa se divide en diferentes secciones con propósitos específicos. La sección .data contiene el mensaje a imprimir y caracteres especiales. La sección .bss reserva memoria para almacenar el resultado. El código principal se encuentra en la sección .text, iniciando con la etiqueta "_start" y realizando una operación lógica OR entre 2 y 1. El resultado se convierte en su representación ASCII y se guarda en la memoria reservada. Luego, se utilizan interrupciones del sistema operativo para imprimir el mensaje y el valor del resultado. Finalmente, el programa termina con otra interrupción para salir. Se cargan los registros necesarios para realizar las interrupciones.

## Resultados
```
El resultado es:
3
```

## Análisis
El resultado de la operación lógica OR entre los números 2 y 1 es 3. Esto se debe a que en la representación binaria, ambos números tienen un bit en 1. Al realizar la operación OR bit a bit, obtenemos el número 3, que en binario se representa con dos bits en 1 al inicio.

## Conclusión
La operación OR es una operación lógica ampliamente utilizada en el lenguaje ensamblador y en otros campos de la programación. Permite realizar una operación bit a bit entre dos valores y devuelve un resultado verdadero si al menos uno de los bits correspondientes es verdadero. En otras palabras, si hay algún bit en 1 en cualquiera de los operandos, el resultado de la operación OR será 1; de lo contrario, si ambos bits son 0, el resultado será 0. Esta operación es útil en diversas situaciones donde se necesita combinar o verificar la presencia de bits específicos en un valor.


# Par o impar
## Resumen
El programa en lenguaje ensamblador tiene como objetivo verificar si un número es par o impar y mostrar el resultado en pantalla. Para lograr esto, se utiliza la operación lógica AND para comprobar si el número es divisible por dos. Dependiendo del resultado obtenido, el programa realiza saltos condicionales a diferentes partes del código para ejecutar las acciones correspondientes. En otras palabras, se utiliza la operación lógica AND para evaluar el bit menos significativo del número y determinar si es cero o uno, lo cual indica si el número es par o impar. Luego, se utiliza la funcionalidad del sistema operativo para imprimir el resultado en la pantalla. De esta manera, el programa utiliza las operaciones lógicas en ensamblador para resolver la problemática específica de determinar si un número es par o impar y mostrar el resultado correspondiente.

## Objetivo
La aplicación de saltos condicionales y operaciones lógicas es clave en la programación, especialmente en lenguaje ensamblador. Estas técnicas permiten tomar decisiones basadas en condiciones y controlar el flujo del programa. Los saltos condicionales permiten ejecutar acciones según una condición, mientras que las operaciones lógicas como AND, OR, XOR, entre otras, facilitan comparaciones y evaluaciones entre valores o bits. La combinación de estas técnicas resuelve problemáticas específicas y otorga un control detallado sobre el hardware y el flujo del programa en lenguajes de bajo nivel.

## Introducción
Los saltos condicionales en ensamblador son instrucciones utilizadas para tomar decisiones en el programa en función de condiciones específicas. Estas condiciones se basan en el estado de los registros o flags del procesador, que pueden modificarse por instrucciones previas.

Por ejemplo, la instrucción "je" (jump if equal) permite saltar a una ubicación de memoria determinada si el resultado de una comparación anterior es igual. Por otro lado, la instrucción "jne" (jump if not equal) permite realizar un salto si el resultado es diferente. Existen también otras instrucciones condicionales como "jg" (jump if greater), "jl" (jump if less), "jge" (jump if greater or equal) y "jle" (jump if less or equal).

Estas instrucciones condicionales se combinan frecuentemente con operaciones lógicas y comparaciones para tomar decisiones dinámicas durante la ejecución del programa y dirigir el flujo hacia diferentes secciones de código según las condiciones actuales. La comprensión y correcta aplicación de los saltos condicionales son fundamentales para la programación en ensamblador y la resolución efectiva de problemas específicos.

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
En la programación en ensamblador, se utiliza un concepto previo para verificar si un número es par o impar. Se realiza una operación lógica AND entre el número y el valor binario 1. Si el resultado es distinto de cero, el número es impar. Este enfoque muestra la aplicación de operaciones lógicas y propiedades de números binarios para resolver esta problemática.

## Conclusión
Los saltos condicionales en ensamblador son fundamentales para la programación y la toma de decisiones en tiempo de ejecución. Permiten que los programas salten a secciones de código específicas según las condiciones actuales. La comprensión y aplicación de los saltos condicionales son esenciales para desarrollar programas eficientes en ensamblador.

# If
## Resumen
El programa en ensamblador compara dos números y muestra el resultado. Utiliza diferentes instrucciones como movimientos de valores, comparaciones, saltos condicionales y una interrupción del sistema operativo para mostrar el resultado en pantalla.

## Objetivo
El objetivo es adquirir conocimiento y habilidad para utilizar las estructuras de control en lenguaje ensamblador de forma similar a como se haría en otros lenguajes de programación. Esto implica comprender y aplicar instrucciones y técnicas que permitan controlar el flujo del programa, tomar decisiones condicionales, realizar iteraciones y realizar otras acciones que sean necesarias para resolver problemas y controlar el comportamiento del programa en ensamblador.

## Introducción
Los saltos condicionales en lenguaje ensamblador son instrucciones que permiten al programa tomar diferentes caminos o "saltar" a secciones específicas de código, en función de condiciones determinadas. Estas condiciones se evalúan utilizando los registros o flags del procesador, los cuales son modificados por instrucciones previas. Mediante los saltos condicionales, es posible implementar estructuras de control como decisiones condicionales y bucles en el lenguaje ensamblador, permitiendo tomar diferentes acciones según el estado de los registros o flags del procesador.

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

En el programa, se define una variable llamada "resultado" de un byte de tamaño. El punto de entrada del programa es la etiqueta "_start". Se asignan los valores 5 y 9 a las variables eax y ebx, respectivamente. Se realiza una comparación entre el valor de eax y 6 utilizando la instrucción "cmp eax, 6". Dependiendo del resultado de la comparación, se salta a las etiquetas "funcionif" o "funcionelse". En la etiqueta "funcionif", se mueve el valor 1 a la variable ebx, mientras que en la etiqueta "funcionelse", se mueve el valor 0 a ebx. Luego, en la etiqueta "salir", se convierte el valor de ebx en su representación ASCII y se asigna a la variable resultado. Se utiliza la interrupción del sistema operativo "int 0x80" para imprimir el valor de resultado en la consola. Finalmente, se utiliza la misma interrupción para salir del programa, indicando que se está cerrando sin errores.

## Resultado
```
0
```

Análisis
Los saltos condicionales se utilizaron en el programa para implementar la estructura if/else, que es una estructura de control común en lenguajes de alto nivel. Dependiendo de una condición específica, el programa salta a diferentes secciones de código, correspondientes a las ramas del if y else. Esto permite ejecutar diferentes bloques de código en función de la evaluación de la condición, replicando el comportamiento de la estructura if/else en otros lenguajes de programación.

## Conclusión
Los saltos condicionales son esenciales en lenguaje ensamblador para implementar estructuras de control de flujo, como el condicional if/else. Al comparar valores y utilizar instrucciones como jz y jnz, se toman decisiones basadas en los resultados de las comparaciones y se salta a diferentes secciones del programa para ejecutar acciones específicas. Esto permite crear programas más complejos y funcionales en lenguaje ensamblador.

# For
## Resumen
El código es un programa que realiza operaciones matemáticas simples y muestra los resultados en la pantalla utilizando instrucciones de ensamblador. Se utilizan bucles, sumas, restas y llamadas al sistema para imprimir los resultados en la consola. En resumen, el programa ilustra el uso de instrucciones básicas de ensamblador para realizar cálculos y mostrar resultados.## Objetivo
Conocer y aplicar las estructuras de control en lenguaje ensamblador de manera similar a como sucedería en otros lenguajes de programación.

## Introducción
La instrucción "loop" en lenguaje ensamblador se utiliza para crear bucles y controlar el flujo del programa. Se repite un bloque de código un número específico de veces mediante la decrementación de un contador. La instrucción "cmp" se utiliza para comparar el contador con un valor límite y controlar el número de iteraciones del bucle. El uso de la instrucción "loop" junto con "cmp" permite implementar estructuras de control de flujo y optimizar el rendimiento de los programas en ensamblador.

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

El programa utiliza una estructura de bucle for en lenguaje ensamblador para realizar operaciones aritméticas específicas. Se comparan y modifican los valores de las variables utilizando operaciones como "and" y "sub", y se acumulan los resultados en la variable "eax". El bucle se repite hasta que se cumple una condición específica. Al finalizar, el resultado se muestra en la consola mediante una llamada al sistema.

## Resultados
```
4
```

## Análisis
El uso de la estructura de control "for" en lenguaje ensamblador ofrece mayor eficiencia y control en la programación. Aunque puede ser complejo de comprender para aquellos no familiarizados con el lenguaje ensamblador, permite un mayor control sobre el hardware y la memoria del sistema, siendo útil en aplicaciones de bajo nivel y alta performance.

## Conclusiones
En resumen, la instrucción loop en lenguaje ensamblador es una herramienta poderosa para implementar bucles. Permite repetir un conjunto de instrucciones un número determinado de veces utilizando un contador de ciclo. Sin embargo, es importante utilizarla con cuidado, ya que un uso incorrecto puede generar bucles infinitos o comportamientos inesperados en el programa. Es esencial comprender su funcionamiento y aplicarlo correctamente en el código ensamblador para obtener resultados óptimos.

# Procedimientos
## Resumen
En el siguiente código se muestra el uso de procedimientos en lenguaje ensamblador. Los procedimientos son bloques de código reutilizables que se pueden llamar desde diferentes partes del programa. En este caso, se define un procedimiento llamado "suma" que toma dos valores como parámetros, los suma y devuelve el resultado. Luego, se llama al procedimiento "suma" desde el código principal del programa, pasándole dos valores específicos. El resultado de la suma se almacena en una variable y se muestra en la pantalla mediante una llamada al sistema operativo. Este ejemplo demuestra cómo se pueden utilizar los procedimientos para modularizar y reutilizar código en lenguaje ensamblador.

## Objetivo
Proporcionan modularidad y reutilización de código, mejorando la legibilidad y mantenibilidad del programa. Los procedimientos pueden tener parámetros de entrada y valores de retorno, que se pasan a través de registros o la pila. Para llamar a un procedimiento se utiliza la instrucción "call" seguida de la etiqueta, y para retornar al punto de llamada se utiliza la instrucción "ret". Durante la ejecución de un procedimiento, se pueden utilizar registros y variables locales. Los procedimientos en ensamblador permiten encapsular funcionalidades y mejorar la estructura del programa. A lo largo de la practica buscaremos relacionarnos mejor con esto.

## Introducción
Los procedimientos en ensamblador funcionan de manera similar a las funciones en otros lenguajes de programación. Tienen una estructura definida que incluye una etiqueta, una sección de código y, en algunos casos, parámetros de entrada y valores de retorno. Al llamar a un procedimiento, se guarda la dirección de retorno en la pila y se realiza un salto a la etiqueta del procedimiento. Dentro del procedimiento, se pueden utilizar registros y variables locales para realizar las operaciones necesarias. Al finalizar el procedimiento, se restaura la dirección de retorno desde la pila y se retorna al punto de llamada. Los procedimientos permiten organizar el código de manera más clara y modular, facilitando el desarrollo y mantenimiento del programa.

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

En la práctica se muestra cómo imprimir mensajes utilizando procedimientos en lenguaje ensamblador. Se definen variables para almacenar los mensajes y su longitud. Luego se define un procedimiento para la impresión, el cual contiene las instrucciones necesarias para mostrar los mensajes en la consola. En el procedimiento principal (_start), se asignan los datos a imprimir a los registros correspondientes y se realiza una llamada al procedimiento de impresión utilizando la instrucción CALL. El procedimiento de impresión utiliza la instrucción RET para retornar al punto desde donde fue llamado. Esta práctica demuestra cómo utilizar procedimientos para modularizar el código y realizar tareas específicas, en este caso, imprimir mensajes en la consola.

## Resultados

```
mensaje 1
```

## Análisis
La práctica ilustra el uso de procedimientos en lenguaje ensamblador para imprimir mensajes. Se emplean variables para almacenar los mensajes y se define una función dedicada a la impresión. En el procedimiento principal, se asignan los datos correspondientes y se realiza la llamada al procedimiento de impresión. Este último, al finalizar, regresa al punto de llamada utilizando la instrucción RET. Esta práctica resalta la utilidad de los procedimientos para modularizar el código y realizar tareas específicas, en este caso, la impresión de mensajes.

## Conclusión
En resumen, los procedimientos en lenguaje ensamblador son una herramienta fundamental para crear programas modulares y reutilizables. Al dividir el código en tareas más pequeñas y claras, los procedimientos facilitan la comprensión y el mantenimiento del programa. Además, el uso de procedimientos puede mejorar el rendimiento al evitar la duplicación de código y reducir la complejidad del flujo de control. En definitiva, los procedimientos son una estrategia eficaz para organizar y optimizar el código en lenguaje ensamblador.

# Macros
## Resumen
En la práctica, se utilizó el concepto de macros en ensamblador para simplificar la repetición de código en un ciclo de impresión. Una macro es una secuencia de instrucciones predefinidas que se pueden invocar en múltiples lugares del programa. En este caso, se definió una macro específica para la función de impresión, que contenía las instrucciones necesarias para mostrar un mensaje en pantalla.

## Objetivo
Interactuar con los macros, para de esta forma implementarlos en nuestra codificación, haciendo mas fácil y optimo algunas tareas.

## Introducción
Las macros en ensamblador simplifican y agilizan la programación. Son conjuntos de instrucciones definidas por el programador, invocables en múltiples ocasiones. Permiten reutilizar código, mejorar la legibilidad y facilitar la mantenibilidad del programa. Las macros evitan la repetición de bloques de instrucciones, lo que aumenta la eficiencia y productividad del programador. Además, fomentan la creación de bibliotecas o módulos de código reutilizables en diferentes proyectos. En resumen, las macros son una herramienta valiosa para optimizar el desarrollo en ensamblador.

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

El código está escrito en lenguaje ensamblador x86 y tiene como objetivo imprimir el mensaje "Hello, world!" en la pantalla tres veces antes de finalizar el programa. Se utiliza una macro llamada "print" para imprimir el mensaje y otra macro llamada "exit" para finalizar el programa. Las secciones ".bss" y ".data" se utilizan para reservar espacio y almacenar el mensaje y su longitud respectivamente. La etiqueta "_start" es el punto de entrada del programa y se utiliza un bucle "for" para imprimir el mensaje tres veces. En cada iteración del bucle, se llama a la macro "print" y se decrementa el valor de "ecx" hasta que sea cero.

## Resultados
```
Hello, world!
Hello, world!
Hello, world!
```

## Análisis
Para garantizar el correcto funcionamiento del bucle y la impresión en pantalla, se realiza un almacenamiento temporal del valor de "ecx" en una variable llamada "num". Esto se debe a que "ecx" se utiliza tanto como contador en el bucle "loop" como argumento para la macro de impresión. Al almacenar el valor en "num", se evita que se modifique durante la llamada a la macro, lo que garantiza que el bucle se ejecute correctamente y se imprima el mensaje el número correcto de veces. Después de cada iteración del bucle, se restaura el valor de "ecx" desde "num" para que el bucle pueda continuar ejecutándose hasta que "ecx" se convierta en cero.

## Conclusión
Las macros son una funcionalidad valiosa en lenguaje ensamblador que permiten definir secuencias de instrucciones que se pueden reutilizar en diferentes partes de un programa. En el código proporcionado, se han definido dos macros: "print" y "exit". La macro "print" se utiliza para imprimir una cadena de caracteres en la pantalla, mientras que la macro "exit" se utiliza para salir del programa.