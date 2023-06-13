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

![Captura de pantalla de 2023-06-12 21-23-57](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/86866749-b586-496f-9b86-fb5e8c9fa68b)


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

![Captura de pantalla de 2023-06-12 21-32-32](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/57b60d9c-49d5-4b04-83c5-fe46e11b0312)

1.- Definimos las variables a utilizar para la ejecución de este programa. En este caso solo definimos nuestras variables para realizar un salto de línea.

2.- Definimos la variable resultado. AL definirla en esta sección almacenamos un byte en memoria para el almacenamiento de la variable.

3.- Definimos el punto de entrada al programa e iniciamos la ejecución. Con la instrucción mov bl, 128 movemos el numero 128 al registro BL. Acto seguido, con la instrucción rol bl, 1 realizamos una rotación circular a la izquierda en dicho registro. Después, sumamos 48 al registro bl después de realizar la rotación para poder convertirlo al valor correcto de acuerdo a la tabla ASCII.

Acto seguido, con la instrucción mov [resultado], bl almacenamos el valor del registro bl en nuestra variable resultado.

Haciendo uso del número 4 llamamos a la función write del sistema para imprimir el resultado, con el 1 llamamos a la función exit y finalmente int 0x80 para invocar la interrupción en el sistema y llamar a la función de escribir. Después de esto, llamamos a nuestro salto de línea nuevamente con las funciones write y exit. Terminamos el programa con la función exit para finalizarlo y cargamos antes de salir los valores 1 y 0 en los registros eax y ebx.

## Rotacion

![Captura de pantalla de 2023-06-12 21-34-41](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/8923a051-275d-4d95-bcdf-70ea0ca0500c)

## Análisis

Siempre y cuando el valor introducido sea 128, al ejecutar el programa, es muy probable que obtengamos un resultado acertado y esperado, que es la impresión de un 1. Esto ocurre debido a que el número 128, almacenado en el registro bl, se representa como 10000000 en binario. Al aplicar una rotación hacia la izquierda, el bit más significativo (el de la izquierda) se desplaza al extremo derecho, lo que resulta en un valor final de 1 (representado como 00000001 en binario).

## Conclusiones
Realizar esta tarea resultó relativamente sencilla, pero al trabajar con números binarios, se incrementa ligeramente la dificultad para obtener un número o carácter específico como resultado deseado.

# Rotación a la derecha

## Resumen

En este ejercicio, empleamos el comando "ror" para llevar a cabo una rotación hacia la derecha y mostramos el resultado de dicha rotación en la ventana de la consola.

## Objetivo

El propósito de esta actividad es adquirir conocimiento y comprensión sobre el funcionamiento de uno de los comandos utilizados en el lenguaje ensamblador, específicamente las instrucciones de corrimiento.

## Introducción

La instrucción "ror" en el lenguaje ensamblador realiza un desplazamiento rotatorio hacia la derecha de los bits de un operando. En esta operación, los bits se desplazan hacia la derecha por un número determinado de posiciones, y el bit menos significativo se traslada al flag C (carry) y al bit más significativo del operando. El comando "ror" resulta útil en diversas operaciones aritméticas, como multiplicaciones o divisiones por potencias de dos, tanto con números con signo como sin signo. A continuación, realizaremos una práctica para tener una mejor comprensión y aplicación de esta instrucción.

## Metodología

![Captura de pantalla de 2023-06-12 21-40-31](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/283a4121-3f0d-485b-a3d4-4a752c654278)

1.- Iniciamos definiendo las variables necesarias para la ejecución del programa, en este caso, solo requerimos variables para realizar un salto de línea.

2.- A continuación, declaramos la variable "resultado". Al asignarle un valor en esta sección, reservamos un byte de memoria para almacenar dicha variable.

3.- Establecemos el punto de entrada del programa y comenzamos la ejecución. Mediante la instrucción "mov bl, 128", transferimos el número 128 al registro BL. Luego, utilizando la instrucción "ror bl, 1", realizamos una rotación circular hacia la derecha en el registro BL. Posteriormente, sumamos 48 al registro BL después de la rotación, con el propósito de convertirlo al valor correspondiente en la tabla ASCII.

Seguidamente, guardamos el valor del registro BL en nuestra variable "resultado" mediante la instrucción "mov [resultado], bl".

Utilizando el número 4, invocamos la función "write" del sistema para imprimir el resultado. Luego, empleamos el número 1 para llamar a la función "exit" y, finalmente, utilizamos "int 0x80" para generar una interrupción en el sistema y llamar a la función de escritura. Después de esto, nuevamente usamos las funciones "write" y "exit" para imprimir un salto de línea. Finalizamos el programa con la función "exit" para terminarlo y cargamos los valores 1 y 0 en los registros EAX y EBX antes de salir.

## Resultados
![Captura de pantalla de 2023-06-12 21-40-31](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/9a5c85e9-8a42-4e6f-855b-5adb9bc314cd)

## Análisis
Siendo el valor introducido 128, es bastante acertado que el programa imprima la letra 'p'. Esto ocurre debido a que el número 128, almacenado en el registro BL, se representa como 10000000 en binario. Al aplicar una rotación hacia la derecha, el bit más significativo (el de la izquierda) se desplaza al extremo menos significativo, mientras que los demás bits se desplazan hacia la derecha. Como resultado, obtenemos el valor final de 64 (01000000 en binario). Después de sumarle 48 al resultado, obtenemos un valor de 112 (01110000 en binario). Este valor corresponde al carácter 'p' en la tabla ASCII. Por lo tanto, es acertado que el programa imprima la letra 'p' como resultado.

## Conclusiones
Al igual que en la práctica anterior, esta actividad resultó relativamente sencilla, aunque personalmente puede haber generado cierta confusión debido a la consideración de las equivalencias de los números binarios para llevar a cabo las operaciones de desplazamiento.

# Entrada de datos en consola

## Resumen
En esta práctica, hemos creado un programa en lenguaje ensamblador que permite al usuario ingresar un dato numérico utilizando el teclado de la computadora. Al finalizar la ejecución del programa, se mostrará en la consola el número ingresado por el usuario.

## Objetivo
En esta práctica, hemos implementado un programa en lenguaje ensamblador que tiene la capacidad de leer datos ingresados por el usuario a través del teclado de la computadora y utilizar esos datos en el programa. Esto implica la interacción entre el programa y el usuario, donde el usuario puede introducir información a través del teclado, y el programa procesará y utilizará esos datos para realizar las operaciones necesarias.

## Introducción
En esta práctica, hemos implementado un programa que utiliza la entrada del teclado para leer y almacenar datos en variables. A diferencia de prácticas anteriores, donde los datos estaban predefinidos en el código y limitaban la interacción del usuario, ahora permitimos que el usuario ingrese datos durante la ejecución del programa. Para lograr esto, utilizamos llamadas al sistema que permiten realizar operaciones de entrada/salida (E/S) en la consola. De esta manera, el programa se vuelve más interactivo y flexible, ya que puede adaptarse a los datos ingresados por el usuario en tiempo real.

## Metodología
![Captura de pantalla de 2023-06-12 21-54-59](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/0b70cade-86db-41c2-a615-f742ed5758bf)

    En la sección de definición de variables, hemos establecido lo siguiente:

    "Msg1": Es una cadena de caracteres que contiene el mensaje "Introducir un número" junto con un carácter de salto de línea (representado por 10 en código ASCII).

    "Msg1Len": Es una constante definida mediante el operador "equ" que almacena la longitud de la cadena "Msg1".

    "Msg2": Es una cadena de caracteres que contiene el mensaje "El número que ingresaste es:".

    "Msg2Len": Es una constante definida mediante el operador "equ" que almacena la longitud de la cadena "Msg2".

    "Msg3": Es un carácter utilizado para representar un salto de línea.

    "numero": Es una variable que se utiliza para almacenar el número ingresado por el usuario.

    Luego, establecemos el punto de entrada del programa y comenzamos la ejecución. Mediante la instrucción "mov eax, 4", cargamos el valor 4 en el registro "eax", lo cual indica que realizaremos una llamada al sistema para imprimir un mensaje en la salida estándar.

A continuación, mediante la instrucción "mov ebx, 1", cargamos el valor 1 en el registro "ebx" para indicar que se realizará la impresión en la salida estándar. Luego, con la instrucción "mov ecx, Msg1", cargamos la dirección de memoria de la cadena "Msg1" en el registro "ecx", para utilizarla posteriormente en la llamada al sistema.

Mediante la instrucción "mov edx, Msg1Len", cargamos el valor de la constante "Msg1Len" en el registro "edx", indicando la longitud del mensaje a imprimir. Finalmente, con la instrucción "int 0x80", realizamos la llamada al sistema para que se imprima el mensaje en la pantalla. A continuación, se realizan instrucciones similares, pero con las variables "Msg2", "Msg3" y el número ingresado por el usuario, repitiendo el mismo procedimiento explicado anteriormente.

## Resultados

## Análisis
Efectivamente, con este código hemos cambiado la metodología que se ha estado utilizando en prácticas anteriores de ensamblador. Ahora, hemos abierto la posibilidad de crear programas que interactúen con los usuarios al permitirles ingresar datos durante la ejecución del programa. Esto amplía considerablemente las capacidades y la complejidad de los programas que podemos desarrollar en ensamblador, ya que podemos crear aplicaciones más interactivas y personalizadas que se adapten a los datos ingresados por los usuarios en tiempo real. Esta nueva metodología nos brinda mayor flexibilidad y nos permite crear programas más dinámicos y versátiles.

## Conclusiones
La ejecución de la práctica ha concluido con éxito, lo que nos ha permitido adquirir conocimientos sobre la lectura de datos introducidos por los usuarios mediante la utilización del teclado. Como se mencionó previamente, este código nos brinda la oportunidad de abordar proyectos más sofisticados y de reimaginar los programas anteriores incorporando la funcionalidad de entrada a través del teclado. Esta nueva capacidad amplía nuestras posibilidades, permitiéndonos crear programas más elaborados y personalizados que se adapten a las preferencias y necesidades de los usuarios.

# Saltos incondicionales

## Resumen
En esta práctica, nos enfocaremos en la creación de un programa en lenguaje ensamblador, donde exploraremos el uso de saltos incondicionales por primera vez. Los saltos incondicionales son instrucciones que permiten modificar el flujo de ejecución del programa sin necesidad de una condición específica. A través de estos saltos, podemos controlar y dirigir la secuencia de instrucciones de manera no lineal, lo que nos brinda mayor flexibilidad y capacidad de toma de decisiones en nuestro programa.

## Objetivo
El objetivo de esta práctica es profundizar en el uso de la instrucción "jmp" en el lenguaje ensamblador y comprender cómo aplicarla en nuestros programas. La instrucción "jmp" nos permite transferir el control de ejecución a una ubicación específica dentro de nuestro código, lo que nos brinda la capacidad de realizar saltos no condicionales y dirigir el flujo de ejecución a cualquier sección deseada. Con el uso adecuado de "jmp", podemos crear estructuras de control más complejas y realizar operaciones como bucles, subrutinas y manejo de excepciones. Es esencial comprender y dominar esta instrucción para tener un mayor control sobre el flujo de ejecución en nuestros programas en ensamblador.

## Introducción

Los saltos incondicionales se ejecutan sin necesitar de una condición específica, tal como su nombre lo sugiere. Estos saltos permiten al programa desplazarse hacia una dirección diferente y se utilizan para crear bucles, subrutinas, estructuras de selección múltiple y más. A continuación, se describe cómo se ha utilizado esta instrucción en nuestra práctica

## Metodología

![Captura de pantalla de 2023-06-12 22-06-44](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/d960ff18-403f-42ab-abf9-54fe9f4d587d)

Comenzamos definiendo la sección de datos, donde establecemos dos cadenas de texto que contienen las palabras "Etiqueta 1" y "Etiqueta 2". Luego, agregamos los caracteres 10 y 13 para realizar un salto de línea y finalizar la línea. A continuación, empleamos las constantes "lonmsg1" y "lonmsg2" utilizando el operador "equ" para determinar la longitud de nuestras cadenas en líneas posteriores. También reservamos memoria para datos no inicializados en la sección "bss", aunque en esta ocasión no la utilizamos.

Definimos el punto de entrada del programa con la etiqueta "_start". Enseguida, ejecutamos la primera instrucción, que realiza un salto incondicional a la etiqueta "etiqueta2". Esta sección se encarga de imprimir la cadena "etiqueta 2", al igual que la sección "etiqueta1" que únicamente imprime "etiqueta 1".

Utilizando el número 4, llamamos a la función "write" del sistema para imprimir el resultado. Con el valor 1, llamamos a la función "exit", y finalmente, utilizamos "int 0x80" para invocar la interrupción del sistema y llamar a la función de escritura. Después de esto, realizamos un salto de línea nuevamente con las funciones "write" y "exit". Para finalizar el programa, utilizamos la función "exit" y cargamos los valores 1 y 0 en los registros "eax" y "ebx" antes de salir.

## Resultados

![Captura de pantalla de 2023-06-12 22-06-44](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/0ecb72d7-2edc-461e-89d9-599f3c883a65)

## Análisis
La práctica se llevó a cabo de manera exitosa, logrando los resultados esperados y demostrando la funcionalidad de los saltos incondicionales en nuestro código. Esta experiencia nos permitió comprender mejor cómo funcionan estos saltos y nos brindó ideas sobre cómo podríamos aplicarlos en situaciones más complejas en el futuro.

## Conclusiones
Durante esta práctica, hemos aprendido a utilizar la instrucción "jmp" para realizar saltos a etiquetas específicas en nuestro código y así controlar el flujo de ejecución del programa. Esta práctica ha sido una introducción adecuada a los saltos incondicionales debido a su simplicidad. Ahora estamos familiarizados con la forma en que podemos utilizar la instrucción "jmp" para realizar desvíos en nuestro código y seguir explorando su aplicación en escenarios más complejos en futuros desarrollos.

# Saltos condicionales

## Resumen
En esta práctica, nos adentraremos en el uso de los saltos condicionales en lenguaje ensamblador. Estas instrucciones permiten tomar decisiones y controlar el flujo del programa en función del estado de ciertas condiciones. Los saltos condicionales se ejecutan si se cumple una determinada condición y, en caso contrario, el flujo de ejecución sigue su curso normal.

Utilizaremos estas instrucciones para crear bifurcaciones en el programa, lo que nos permitirá implementar estructuras de control como bucles y estructuras de selección. A continuación, veremos cómo se emplean los saltos condicionales en el código para lograr estos objetivos.

## Objetivo
El objetivo de esta práctica es profundizar en el uso de la instrucción "je" (jump if equal) y comprender cómo se utiliza en nuestros programas en lenguaje ensamblador para controlar el flujo de ejecución.

La instrucción "je" se utiliza para realizar un salto condicional si dos valores son iguales. Permite tomar decisiones en función de si se cumple o no una condición de igualdad entre dos operandos. Si los valores son iguales, el programa realizará un salto a una determinada dirección en el código; en caso contrario, seguirá ejecutando el flujo normal del programa.

Durante esta práctica, aprenderemos cómo emplear la instrucción "je" para crear bifurcaciones en nuestro código y dirigir el flujo de ejecución a secciones específicas en función de la igualdad de valores. Esto nos permitirá implementar lógica condicional en nuestros programas en lenguaje ensamblador.

## Introducción
Los saltos condicionales son instrucciones que permiten al programa realizar un salto a una dirección específica solo si se cumple una determinada condición. Estas instrucciones son fundamentales para implementar estructuras de selección, como los condicionales "if" o "switch", en nuestros programas en lenguaje ensamblador.

Durante esta práctica, hicimos uso de la instrucción de salto condicional "je" para realizar una comparación entre dos valores y decidir si se ejecuta un salto o no. Si los valores son iguales, el programa salta a una nueva dirección en el código; en caso contrario, continúa con la ejecución normal.

Esta funcionalidad nos permite controlar el flujo del programa y realizar diferentes acciones en función de las condiciones establecidas. Es una herramienta poderosa para crear programas más complejos y lógica condicional en lenguaje ensamblador.

## Metodología
![Captura de pantalla de 2023-06-12 22-16-14](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/a1b9e83d-79b3-49ac-b49a-18475e459cfc)

En nuestra implementación, comenzamos definiendo una cadena de caracteres llamada "msg" en la sección ".data". Esta cadena contiene un mensaje de error que se mostrará en caso de que el segundo número ingresado sea cero. Junto con el mensaje, definimos la longitud de la cadena en la constante "lonmsg".

Luego, en la sección ".bss", reservamos un byte de memoria para almacenar el resultado de la división.

A continuación, establecemos el punto de entrada de nuestro código y comenzamos a realizar las operaciones aritméticas necesarias. Movemos el valor 2 al registro EBX, que será nuestro divisor. Luego, realizamos una comparación para verificar si el divisor es cero. Si es así, se salta a la etiqueta "escero" donde se mostrará el mensaje de error. En caso contrario, se ejecuta la instrucción "div ebx", que divide el valor almacenado en el registro EAX por el valor en EBX. Después de la división, agregamos el valor 48 al registro EBX para convertir el resultado de la división en un carácter ASCII correspondiente al dígito numérico obtenido. El resultado se almacena en la memoria reservada en la sección ".bss".

Luego, utilizamos la función del sistema "write" con el número 4 para imprimir el resultado en pantalla. Usamos el número 1 para la función "exit" y finalmente, la interrupción "int 0x80" para invocar al sistema y realizar la escritura. También, hacemos uso de las funciones "write" y "exit" para imprimir un salto de línea. Por último, utilizamos la función "exit" para finalizar el programa, cargando los valores 1 y 0 en los registros EAX y EBX antes de salir.

Con este programa, hemos aprendido cómo utilizar los saltos condicionales para controlar el flujo de ejecución en base a condiciones establecidas. En este caso, hemos utilizado la instrucción "je" para comparar si el divisor es cero y decidir si se muestra un mensaje de error o se realiza la división.

## Resultados

## Análisis
La práctica se completó de manera exitosa y los resultados obtenidos fueron los esperados. Esto demuestra cómo el uso de saltos condicionales nos permite controlar el flujo del programa y evitar errores. En este caso, hemos utilizado el salto condicional "je" para desviar el flujo del programa y mostrar un mensaje de error en caso de que el divisor sea cero, evitando así una división entre cero. Esto demuestra la importancia de utilizar saltos condicionales para tomar decisiones y garantizar la correcta ejecución del programa.

## Conclusiones

Durante el desarrollo de esta práctica, hemos explorado y aplicado el uso de instrucciones de salto condicional en la programación en ensamblador. Estas instrucciones nos permiten controlar el flujo del programa y tomar decisiones basadas en condiciones específicas. Al utilizar saltos condicionales, podemos desviar la ejecución del programa hacia diferentes secciones de código, dependiendo de si se cumplen o no ciertas condiciones.

Hemos aprendido que los saltos condicionales son una herramienta poderosa para implementar estructuras de selección, como declaraciones "if" y "switch", y para evitar errores o manejar casos especiales en nuestras aplicaciones. Estas instrucciones nos brindan flexibilidad y control sobre el comportamiento de nuestro programa, permitiéndonos realizar diferentes acciones en función de condiciones específicas.

En resumen, los saltos condicionales son una herramienta fundamental en la programación en ensamblador, ya que nos permiten controlar el flujo del programa de manera precisa y tomar decisiones basadas en condiciones. Su uso adecuado nos ayuda a crear programas más robustos, flexibles y adaptativos.

# División con entrada de teclado.

## Resumen
ChatGPT

En esta práctica, combinamos los conceptos aprendidos en la práctica #11, que se enfoca en la entrada de datos por teclado, y la práctica #6, que trata sobre la división. El objetivo es crear un programa en ensamblador que permita al usuario ingresar dos números por medio del teclado y luego realice la división entre ellos.

En primer lugar, definimos las variables necesarias para almacenar los números ingresados por el usuario. Estas variables se pueden ubicar en la sección .data o en la sección .bss, dependiendo de si queremos asignarles valores iniciales o no.

Luego, utilizamos llamadas al sistema para imprimir mensajes en la salida estándar, indicando al usuario que ingrese los dos números. Utilizamos la función read para leer los números ingresados desde el teclado y almacenarlos en las variables correspondientes.

Después de obtener los números ingresados, realizamos la división utilizando las instrucciones de división adecuadas en ensamblador, que pueden variar según la arquitectura del procesador. El resultado de la división se guarda en una variable destinada a ello.

Finalmente, utilizamos llamadas al sistema para imprimir el resultado de la división en la salida estándar, para que el usuario pueda ver el resultado de la operación.

En resumen, en esta práctica combinamos el uso de entrada de datos por teclado y la realización de una operación de división en ensamblador. Esto nos permite crear un programa interactivo que recibe datos del usuario y realiza una operación matemática con ellos.

## Objetivo
ChatGPT

El objetivo de esta práctica es aplicar los conocimientos adquiridos en prácticas anteriores para crear programas más complejos en ensamblador. A través de la combinación de diferentes conceptos y técnicas, buscamos desarrollar programas que sean capaces de realizar tareas más avanzadas y resolver problemas más complejos.

Al haber adquirido experiencia en el manejo de instrucciones básicas, registros, memoria y operaciones aritméticas, estamos listos para utilizar estos elementos de manera conjunta y estructurada en programas más elaborados.

Esta práctica nos brinda la oportunidad de integrar conceptos como entrada y salida de datos, manipulación de cadenas de caracteres, manejo de estructuras de control (como saltos condicionales y bucles), entre otros. Al combinar estos elementos, podemos resolver problemas más desafiantes y desarrollar programas más completos y funcionales.

Al finalizar esta práctica, habremos dado un paso importante en nuestro aprendizaje de ensamblador, ya que habremos adquirido experiencia en la construcción de programas más complejos y estaremos preparados para enfrentar desafíos mayores en el desarrollo de software a bajo nivel.

## Introducción
En esta práctica, utilizaremos los conocimientos adquiridos en las prácticas #6 y #11 para desarrollar un programa en ensamblador que permita al usuario ingresar dos números por medio del teclado y realizar la división entre ellos.

Comenzaremos definiendo las variables necesarias, como las cadenas de caracteres para mostrar mensajes al usuario, las constantes para almacenar las longitudes de dichas cadenas y las variables para guardar los números ingresados.

Luego, estableceremos el punto de entrada al programa y realizaremos llamadas al sistema para imprimir mensajes en la salida estándar, solicitando al usuario que ingrese los números. Utilizaremos las llamadas al sistema correspondientes para leer los números ingresados por el usuario y almacenarlos en las variables definidas.

A continuación, realizaremos la división entre los números ingresados. Para ello, utilizaremos las instrucciones necesarias para cargar los valores de los registros y realizar la operación de división. Si el divisor es cero, mostraremos un mensaje de error utilizando saltos condicionales.

Finalmente, mostraremos el resultado de la división al usuario mediante llamadas al sistema y finalizaremos el programa.

Al completar esta práctica, habremos logrado combinar los conceptos aprendidos en las prácticas anteriores para crear un programa funcional que permite realizar la división entre dos números ingresados por el usuario. Esto nos permitirá aplicar nuestros conocimientos de ensamblador en la resolución de problemas más complejos y la creación de programas más completos.

## Metodología
![Captura de pantalla de 2023-06-12 22-28-36](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/7646ead8-beeb-493a-96d3-9f4a477eec22)

En el programa, se definen variables en las secciones .data y .bss. En .data, se encuentran las cadenas de texto "Msg1" y "msg" que se utilizarán para solicitar un número al usuario y mostrar un mensaje de error respectivamente. En .bss, se definen las variables "Numero" y "resultado" donde se almacenarán el número ingresado por el usuario y el resultado de la división.

El punto de entrada del programa es "_start". En las primeras instrucciones, se muestra el mensaje "Msg1" para solicitar al usuario que ingrese un número mediante la función de escritura del sistema. A continuación, se lee un solo byte desde la entrada estándar y se almacena en la variable "Numero".

Luego, el programa realiza una serie de operaciones para convertir el número ingresado en un valor entero y realizar la división. Primero, se realiza una comparación para verificar si el número es cero. En caso afirmativo, el programa salta a la etiqueta "escero" y muestra el mensaje de error "msg" utilizando la función de escritura del sistema.

Si el número ingresado es distinto de cero, se realiza la división entre el número ingresado y 2 utilizando la instrucción "div ebx". El resultado se almacena en el registro "eax". A continuación, se convierte el resultado de la división en un valor ASCII mediante la adición de 48 (valor ASCII de '0') al registro "eax".

Finalmente, el programa muestra el resultado de la división en la salida estándar utilizando la función de escritura del sistema. Luego, se utiliza la función de salida del sistema para finalizar el programa.

En resumen, este programa combina la entrada de datos por teclado con la operación de división, permitiendo al usuario ingresar un número y obteniendo como resultado la mitad de dicho número. En caso de ingresar cero, se muestra un mensaje de error. Este ejercicio demuestra cómo combinar y aplicar los conocimientos adquiridos en prácticas anteriores para crear programas más complejos en ensamblador.

## Resultados

## Análisis
Los resultados que obtuvimos en esta práctica, que fue tanto sencilla como desafiante, cumplieron nuestras expectativas y nos permitieron poner en práctica los conocimientos adquiridos en prácticas previas. Hubo cierto grado de complejidad, especialmente en el manejo de la entrada en formato ASCII, pero al final logramos concluir exitosamente.

## Conclusiones

La práctica fue completada exitosamente, demostrando la aplicación de los conocimientos adquiridos en prácticas previas y aumentando el nivel de complejidad en comparación con las prácticas anteriores. Desde mi perspectiva, considero que esta práctica marca un buen comienzo para abordar programas más complejos en los que podamos poner en práctica todo lo aprendido hasta ahora.
