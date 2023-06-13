# 2.1 Ensamblador (y ligador) a utilizar.

Los ensambladores se pueden clasificar de acuerdo a sus características en diferentes categorías. Algunas de ellas son:

    Ensambladores basados en registros: Estos ensambladores utilizan registros como la principal unidad de almacenamiento y manipulación de datos. Los registros son pequeñas áreas de almacenamiento dentro del procesador y son más rápidos de acceder que la memoria principal. Ejemplos de ensambladores basados en registros son el MIPS Assembler y el ARM Assembler.

    Ensambladores basados en pilas: Estos ensambladores utilizan una pila para almacenar y manipular datos. La pila es una estructura de datos en la que los elementos se insertan y se eliminan en el orden "último en entrar, primero en salir" (LIFO). Este tipo de ensambladores es comúnmente utilizado en arquitecturas x86. Ejemplos de ensambladores basados en pilas son el NASM (Netwide Assembler) y el GAS (GNU Assembler).

    Ensambladores de macros: Estos ensambladores permiten la definición y el uso de macros, que son secuencias de instrucciones que se pueden invocar mediante un nombre. Las macros facilitan la reutilización de código y la escritura de programas más legibles y mantenibles. Ejemplos de ensambladores de macros son el MASM (Microsoft Macro Assembler) y el TASM (Turbo Assembler).

    Ensambladores de alto nivel: Estos ensambladores permiten el uso de características de lenguajes de alto nivel, como estructuras de control y expresiones aritméticas. Estos ensambladores intentan proporcionar una interfaz más amigable y facilitar la programación en ensamblador para aquellos familiarizados con lenguajes de alto nivel. Ejemplos de ensambladores de alto nivel son el HLA (High Level Assembler) y el FASM (Flat Assembler).

Es importante tener en cuenta que estas categorías son generales y algunos ensambladores pueden combinar características de varias categorías. Además, cada ensamblador tiene su propia sintaxis y conjunto de características específicas, por lo que es importante familiarizarse con la documentación correspondiente al ensamblador que se esté utilizando.

## Clasificación de ensambladores

### Ensambladores Cruzados (Crosss-Assembler).
Los ensambladores que se utilizan en una computadora diferente al procesador objetivo se conocen como ensambladores cruzados (cross assemblers). Estos ensambladores permiten desarrollar programas en una máquina de mayor capacidad y luego generar el código objeto que será ejecutado en sistemas con hardware específico.

El uso de ensambladores cruzados ofrece varias ventajas. En primer lugar, permite aprovechar la potencia y los recursos de una máquina más avanzada durante el proceso de desarrollo del software. Esto facilita la programación y depuración del código, ya que se dispone de herramientas más poderosas y una mayor capacidad de cómputo.

Además, los ensambladores cruzados permiten desarrollar software para sistemas muy especializados que pueden tener requisitos particulares en términos de hardware y periféricos. Estos sistemas pueden no estar equipados con las mismas capacidades de entrada/salida o dispositivos de almacenamiento que la máquina de desarrollo. Al utilizar un ensamblador cruzado, se puede aprovechar la funcionalidad completa de la máquina de desarrollo y luego generar un código objeto optimizado para el sistema objetivo.

Otra ventaja de los ensambladores cruzados es que simplifican el proceso de distribución y despliegue del software. Al generar un código objeto independiente del hardware de la máquina de desarrollo, es posible distribuir el software en sistemas diferentes sin la necesidad de recompilarlo en cada uno de ellos.

En resumen, los ensambladores cruzados son herramientas útiles para el desarrollo de software para sistemas con hardware específico. Permiten aprovechar las capacidades de una máquina de mayor capacidad durante el proceso de desarrollo y generan código objeto optimizado para el sistema objetivo, simplificando así la distribución del software.

### Ensambladores Residentes.
Estás describiendo los ensambladores residentes, también conocidos como ensambladores en tiempo real (real-time assemblers). Estos ensambladores permanecen en la memoria principal de la computadora y se utilizan para cargar y ejecutar directamente el programa objeto producido, sin necesidad de trasladarlo a otro lugar o utilizar programas simuladores.

Una de las principales ventajas de los ensambladores residentes es que permiten verificar y probar el programa de forma inmediata, ya que no es necesario transferirlo a otro dispositivo o utilizar herramientas adicionales. Esto agiliza el proceso de desarrollo y depuración del software, ya que los cambios realizados se pueden probar instantáneamente.

Sin embargo, los ensambladores residentes también presentan algunas desventajas. Uno de los problemas que pueden surgir es el uso de espacio de memoria. El ensamblador residente ocupa espacio en la memoria principal, lo cual puede limitar la cantidad de memoria disponible para el programador. Además, tanto el programa fuente como el programa objeto también ocuparán espacio en la memoria, lo que puede requerir un espacio de memoria relativamente amplio.

Los ensambladores residentes son especialmente adecuados para el desarrollo de pequeños sistemas de control y automatismos simples utilizando microprocesadores. En estos casos, la capacidad de ejecutar el programa de forma inmediata sin necesidad de transferirlo a otro dispositivo o utilizar simuladores puede ser muy conveniente.

En resumen, los ensambladores residentes o en tiempo real son aquellos que permanecen en la memoria principal de la computadora y permiten cargar y ejecutar directamente el programa objeto producido. Aunque ofrecen la ventaja de la ejecución inmediata del programa, pueden presentar problemas de espacio de memoria al ocupar espacio junto con el programa fuente y objeto. Son útiles para desarrollos de sistemas de control y automatismos simples utilizando microprocesadores.

### Macroensambladores.

Estás describiendo los ensambladores de alto nivel, también conocidos como ensambladores con macroinstrucciones. Estos ensambladores permiten el uso de macros, que son secuencias de instrucciones predefinidas que se pueden invocar en el código fuente. Las macros son útiles para simplificar y abstraer partes del código, permitiendo la reutilización de bloques de instrucciones y facilitando la programación.

Los ensambladores de alto nivel suelen ser programas robustos y potentes, ya que deben ser capaces de gestionar la definición, manipulación y expansión de las macros. A diferencia de los ensambladores residentes, estos ensambladores no necesariamente permanecen en memoria una vez generado el programa objeto. Esto significa que después de la generación del programa objeto, el ensamblador de alto nivel puede no estar presente en la memoria principal.

La complejidad de los ensambladores de alto nivel puede variar, dependiendo de las capacidades de definición y manipulación de las macros que ofrecen. Algunos ensambladores de alto nivel pueden proporcionar características avanzadas, como parámetros en las macros, generación condicional de código y expansión recursiva de macros. Estas características adicionales aumentan la flexibilidad y potencia del ensamblador, pero también pueden hacerlo más complejo de utilizar.

En general, los ensambladores de alto nivel son adecuados para proyectos más grandes y complejos, donde el uso de macros puede ayudar a simplificar y organizar el código fuente. Estos ensambladores ofrecen un nivel adicional de abstracción y permiten una programación más estructurada y modular.

En resumen, los ensambladores de alto nivel son aquellos que permiten el uso de macroinstrucciones. Estos ensambladores son programas robustos y potentes que facilitan la programación mediante la definición y uso de macros. A diferencia de los ensambladores residentes, no necesariamente permanecen en memoria una vez generado el programa objeto. Los ensambladores de alto nivel son útiles para proyectos más grandes y complejos, donde las macros pueden simplificar y organizar el código fuente.

### Microensambladores.

Correcto, en los procesadores, el conjunto de instrucciones que pueden ser interpretadas por el hardware está definido por su arquitectura. El intérprete de instrucciones en la Unidad de Control de la CPU es responsable de ejecutar estas instrucciones y controlar el flujo de operaciones en el procesador.

El microprograma es el programa que especifica cómo debe actuar el intérprete de instrucciones de la CPU. Se compone de una serie de microinstrucciones que definen las operaciones internas y el flujo de control del procesador. Estas microinstrucciones son ejecutadas secuencialmente para realizar tareas más complejas a nivel de hardware.

El microensamblador es el programa utilizado para escribir y modificar el microprograma. Es una herramienta de desarrollo que permite definir las microinstrucciones y su secuencia para implementar las instrucciones de nivel superior en el procesador. Con el microensamblador, los diseñadores de hardware pueden personalizar el comportamiento del procesador y agregar nuevas instrucciones o funcionalidades.

Algunos procesadores permiten la modificación de sus microprogramas, lo que se conoce como microprogramación o microcódigo personalizado. En este caso, se utilizan microensambladores para escribir y actualizar el microprograma del procesador. Esto brinda flexibilidad y la capacidad de adaptar el procesador a requisitos específicos o corregir errores de diseño.

En resumen, el microprograma es el programa que indica al intérprete de instrucciones de la CPU cómo debe actuar. El microensamblador es la herramienta utilizada para escribir y modificar el microprograma, permitiendo personalizar el comportamiento del procesador. Algunos procesadores permiten la modificación de sus microprogramas, lo que se logra mediante el uso de microensambladores.

### Ensambladores de una fase.

Los ensambladores que leen una línea del programa fuente y la traducen directamente a instrucciones en lenguaje máquina o las ejecutan si se trata de pseudoinstrucciones se conocen como ensambladores de un solo pase (single-pass assemblers). Estos ensambladores funcionan de manera lineal, procesando el programa fuente una sola vez.

Durante el proceso de ensamblado, estos ensambladores también construyen la tabla de símbolos, que almacena información sobre las definiciones de variables, etiquetas y otros símbolos utilizados en el programa. Esto permite establecer las direcciones correspondientes a cada símbolo y garantizar una traducción adecuada de las referencias a ellos.

Una característica importante de estos ensambladores es que requieren que los símbolos se definan antes de ser utilizados. Esto se debe a que, al encontrar una referencia a un símbolo en una instrucción, el ensamblador necesita conocer la dirección correspondiente a ese símbolo para generar el código de máquina correcto. Por lo tanto, es necesario definir los símbolos en el programa fuente en un orden que asegure que estarán disponibles cuando sean necesarios.

Los ensambladores de un solo pase son generalmente simples, económicos en términos de recursos y ocupan poco espacio de almacenamiento. Sin embargo, la necesidad de definir los símbolos antes de utilizarlos puede ser un inconveniente y requerir una planificación cuidadosa al escribir el programa fuente.

En resumen, los ensambladores de un solo pase traducen directamente el programa fuente a instrucciones en lenguaje máquina, construyendo la tabla de símbolos a medida que avanzan. Requieren que los símbolos sean definidos antes de ser utilizados y son sencillos y eficientes, aunque pueden presentar la limitación de ordenar las definiciones de símbolos de manera apropiada.

### Ensambladores de dos fases.

Los ensambladores de dos fases, como su nombre lo indica, realizan la traducción del programa fuente en dos etapas distintas. En la primera fase, conocida como "pase de recolección de símbolos" o "pase de análisis", el ensamblador lee el programa fuente y construye una tabla de símbolos que contiene información sobre las etiquetas, variables y otros símbolos utilizados en el programa.

Durante este primer pase, el ensamblador recopila la información necesaria para asignar direcciones a los símbolos y establecer las referencias a ellos. Esto incluye la detección de definiciones y referencias a símbolos, así como la asignación de direcciones a las etiquetas y variables definidas.

En la segunda fase, conocida como "pase de generación de código" o "pase de traducción", el ensamblador utiliza la información recopilada en la primera fase para traducir completamente el programa fuente a instrucciones en lenguaje máquina. En esta etapa, el ensamblador ya conoce la totalidad de los símbolos utilizados y las direcciones que se les han asignado, lo que le permite generar el código de máquina adecuado para cada instrucción.

Los ensambladores de dos fases son ampliamente utilizados en la actualidad debido a su capacidad para manejar programas más complejos y permitir una mayor flexibilidad en la organización y estructuración del código fuente. Al realizar la traducción en dos etapas, estos ensambladores pueden optimizar el proceso y garantizar una correcta resolución de las referencias a los símbolos.

En resumen, los ensambladores de dos fases realizan la traducción del programa fuente en dos etapas distintas: una fase de recolección de símbolos y una fase de generación de código. Esto les permite construir una tabla de símbolos en el primer pase y utilizar esa información en el segundo pase para traducir completamente el programa fuente. Estos ensambladores son ampliamente utilizados debido a su capacidad para manejar programas complejos y optimizar el proceso de traducción.

# Ciclos numéricos

En la arquitectura de los procesadores x86, se utilizan segmentos de memoria para gestionar la información. Cada segmento tiene un tamaño de 64 KB. La necesidad de segmentación surge debido a que los registros de 16 bits utilizados en estos procesadores limitan el acceso directo a un máximo de 65,536 localidades de memoria.

Para superar esta limitación, se divide la memoria de la computadora en segmentos, cada uno con 65,536 localidades. Se utiliza un registro exclusivo para apuntar a cada segmento, y las direcciones de memoria se construyen combinando estos registros. De esta manera, se puede acceder a un total de 4,294,967,296 bytes de memoria, lo cual es más memoria de la que normalmente se encuentra instalada en una PC en la actualidad.

Para que el ensamblador pueda manejar los datos, es necesario que cada dato o instrucción esté ubicado en el área correspondiente a su segmento específico. El ensamblador accede a esta información teniendo en cuenta la localización del segmento, que se encuentra almacenada en los registros DS (Data Segment), ES (Extra Segment), SS (Stack Segment) y CS (Code Segment). Dentro de cada registro, se especifica la dirección del dato o instrucción específica.

En resumen, en la arquitectura x86 se utilizan segmentos de memoria de 64 KB debido a las limitaciones de los registros de 16 bits. Cada segmento se direcciona mediante registros específicos y se combinan con las direcciones para acceder a la memoria. El ensamblador utiliza los registros de segmento para acceder a los datos e instrucciones ubicados en los segmentos correspondientes.

# 2.3 Captura básica de cadenas

En el lenguaje ensamblador, no existe un tipo de dato específico para representar cadenas de caracteres. Sin embargo, es común utilizar un conjunto de localidades de memoria consecutivas para almacenar una cadena, reservando estas localidades bajo el nombre de una variable.

En la programación en ensamblador, una cadena se puede representar como una secuencia de caracteres almacenados en memoria, donde cada carácter ocupa un byte. Estos bytes consecutivos forman la cadena y se organizan de manera que el primer byte corresponde al primer carácter, el segundo byte al segundo carácter, y así sucesivamente.

Al reservar un espacio en memoria para almacenar una cadena, se suele utilizar una declaración de variable que asigna un nombre a ese bloque de memoria. Por ejemplo, se puede utilizar la directiva ".data" para declarar una cadena como una variable y asignarle un valor inicial entre comillas, que representa la secuencia de caracteres. Luego, se puede hacer referencia a esa variable por su nombre en el código ensamblador para manipular la cadena.

Es importante tener en cuenta que, al no haber un tipo de dato cadena predefinido en el lenguaje ensamblador, el programador es responsable de gestionar adecuadamente la manipulación y la longitud de las cadenas, así como la terminación de la cadena con un carácter nulo (byte con valor 0) para indicar el final de la misma.

## Instrucciones para el manejo de strings

## MOVSB
En ensamblador, mover un byte desde una localidad de memoria hasta otra se puede realizar utilizando instrucciones de carga y almacenamiento. La forma exacta de realizar esta operación puede variar dependiendo de la arquitectura y el conjunto de instrucciones del procesador específico. A continuación, te mostraré un ejemplo generalizado utilizando la sintaxis del ensamblador x86

## MOVSW
La instrucción MOVSW es una instrucción de ensamblador x86 que se utiliza para mover una palabra (2 bytes) desde una localidad de memoria a otra localidad de memoria. Esta instrucción copia el contenido de la localidad de memoria apuntada por el registro DS:SI en la localidad de memoria apuntada por el registro ES:DI, y luego incrementa o decrementa los registros SI y DI, dependiendo de las banderas de dirección.

## LODS(cargar un byte o palabra).

El objetivo de este fragmento de código es cargar el registro acumulador (AX o AL) con el valor almacenado en una ubicación de memoria determinada por DS:SI. Después de la transferencia, se incrementa el valor de SI.

En el siguiente ejemplo, ilustraremos cómo capturar una cadena en un vector y permitir al usuario imprimirla varias veces. A través de este programa, adquiriremos experiencia en el manejo de vectores en el ensamblador MASM. Los vectores pueden ser declarados para almacenar datos de cualquier tipo, al igual que una variable normal. Sin embargo, en la declaración se debe especificar la longitud del vector y el tipo de dato inicial utilizando la palabra reservada "dup".

# 2.4 Comparación y prueba
La instrucción CMP se utiliza comúnmente para comparar dos campos de datos, donde uno de ellos se encuentra en un registro. El formato general de la instrucción CMP es: | [etiqueta:] | CMP | {registro/memoria}, {registro/memoria/inmediato} |

Es importante destacar que esta operación compara el primer operando con el segundo operando. Por ejemplo, determina si el valor del primer operando es mayor que, igual o menor que el valor del segundo operando. Por otro lado, la instrucción CMPS se utiliza para comparar el contenido de una ubicación de memoria especificada por DS:SI. Dependiendo de la bandera de dirección, CMPS incrementará o decrementará los registros SI y DI en 1 para bytes, en 2 para palabras y en 4 para palabras dobles. Esta operación establece las banderas AF, CF, OF, PF, SF y ZF.

Al combinar CMPS con el prefijo REP y una longitud especificada en CX, podemos comparar cadenas de cualquier longitud de manera sucesiva. Sin embargo, es importante tener en cuenta que CMPS realiza una comparación alfanumérica, es decir, una comparación basada en los valores ASCII. Por ejemplo, al comparar las cadenas "JEAN" y "JOAN", se tendrán en cuenta los valores ASCII de cada caracter.

# 2.5 Saltos
En la mayoría de los programas, se utilizan ciclos que consisten en una serie de pasos que se repiten hasta que se cumple un requisito específico, junto con pruebas que determinan qué acción se debe realizar entre varias opciones posibles. Una instrucción comúnmente utilizada para la transferencia de control es JMP (salto). Este salto es incondicional, lo que significa que se realiza sin importar las circunstancias. Sin embargo, es importante tener en cuenta que la instrucción JMP borra el resultado de la instrucción previamente ejecutada, lo que puede afectar la velocidad de procesamiento en programas con muchos saltos.

Por otro lado, la instrucción LOOP se utiliza en conjunción con el registro CX, el cual debe tener un valor inicial. En cada iteración, la instrucción LOOP automáticamente decrementa en 1 el valor del registro CX. Si el valor en CX es cero, el control pasa a la siguiente instrucción; si el valor en CX no es cero, el control se desplaza a la dirección especificada por el operando. Es importante destacar que la distancia del salto debe ser corta, es decir, estar en el rango de -128 a +127 bytes. Si se intenta realizar un salto que excede este límite, el ensamblador generará un mensaje de error como "salto relativo fuera de rango".

# 2.6 Ciclos condicionales

En el lenguaje ensamblador, los ciclos condicionales se implementan mediante diferentes instrucciones dependiendo de la arquitectura y conjunto de instrucciones específicas. Algunas de las instrucciones comunes utilizadas para realizar ciclos condicionales en ensamblador son:

    JZ (Jump if Zero): Esta instrucción salta a una dirección específica si la bandera ZF (Zero Flag) está activada, lo que indica que el resultado de una operación anterior fue cero.

    JNZ (Jump if Not Zero): Esta instrucción salta a una dirección específica si la bandera ZF está desactivada, es decir, si el resultado de una operación anterior no fue cero.

    JE (Jump if Equal): Esta instrucción salta a una dirección específica si la bandera ZF está activada, indicando que dos valores son iguales.

    JNE (Jump if Not Equal): Esta instrucción salta a una dirección específica si la bandera ZF está desactivada, lo que indica que dos valores no son iguales.

    JA (Jump if Above): Esta instrucción salta a una dirección específica si la bandera CF (Carry Flag) y la bandera ZF están desactivadas, lo que indica que el primer operando es mayor que el segundo operando sin incluir la igualdad.

    JAE (Jump if Above or Equal): Esta instrucción salta a una dirección específica si la bandera CF está desactivada, indicando que el primer operando es mayor o igual que el segundo operando.

    JB (Jump if Below): Esta instrucción salta a una dirección específica si la bandera CF está activada, lo que indica que el primer operando es menor que el segundo operando.

    JBE (Jump if Below or Equal): Esta instrucción salta a una dirección específica si la bandera CF está activada o la bandera ZF está activada, indicando que el primer operando es menor o igual que el segundo operando.

Estas son solo algunas de las instrucciones disponibles en ensamblador para implementar ciclos condicionales. La elección de la instrucción adecuada depende de la condición que se desea evaluar y el flujo de control deseado en el programa.

## LOOP etiqueta
La instrucción LOOP en ensamblador se utiliza para implementar ciclos condicionales con un contador. Su funcionamiento es el siguiente:

    Inicialmente, se carga un valor en el registro CX que actúa como contador.
    La instrucción LOOP decrementa el valor de CX en 1.
    Si el valor resultante de CX es diferente de cero, el flujo del programa se transfiere a la etiqueta especificada como operando de la instrucción LOOP.
    Si el valor de CX es igual a cero, el programa continúa con la siguiente instrucción después de la instrucción LOOP.

En resumen, la instrucción LOOP permite repetir un bloque de código un número específico de veces basado en el valor del contador CX. Si CX no es cero después de la decrementación, se repite el ciclo; de lo contrario, se sale del ciclo y se continúa con el flujo normal del programa.

## Instrucción LOOPE
Propósito: Generar un ciclo en el programa considerando el estado de ZF.

# 2.7 Incremento y decremente
La sintaxis y el ejemplo de uso de las instrucciones INC y DEC en ensamblador son los siguientes:

INC (Incrementar):Sintaxis: INC {registro/memoria}

Descripción: Incrementa el valor de un registro o de una posición en memoria en una unidad.

# 2.8 Captura de cadenas con formato

En ensamblador, las instrucciones comunes para la captura de cadenas con formato son las siguientes:

    ### LEA (Load Effective Address):

        Sintaxis: LEA registro, dirección

        Descripción: Carga la dirección efectiva de la memoria en un registro sin acceder realmente a los datos.

### MOV (Move):

    Sintaxis: MOV registro, origen

    Descripción: Mueve los datos desde una ubicación de memoria o registro a otro registro.

NT 21h (Interrupt 21h):

    Sintaxis: INT 21h

    Descripción: Genera una interrupción software con el número de interrupción 21h para acceder a servicios del sistema operativo DOS/Windows.

Estas instrucciones son solo ejemplos y pueden variar dependiendo del conjunto de instrucciones específico del ensamblador que estés utilizando. En general, la captura de cadenas con formato implica cargar la dirección de la cadena en un registro, mover los datos de la memoria a registros y utilizar servicios del sistema operativo para interactuar con la entrada de datos. La elección y combinación de instrucciones dependerá de la arquitectura y el entorno en el que estés programando.

# 2.9 Instrucciones aritméticas

ADC (Adición con acarreo):
La instrucción ADC realiza la suma de dos operandos y suma uno al resultado si la bandera de acarreo (CF) está activada. El resultado se guarda en el operando destino.

DIV (División sin signo):
La instrucción DIV se utiliza para realizar una división sin signo. El divisor puede ser un byte o una palabra y se especifica como operando. El dividendo se toma del registro AX si el divisor es de 8 bits, o del registro DX:AX si el divisor es de 16 bits. El cociente se almacena en el registro AL (o AX) y el residuo en AH (o DX).

IDIV (División con signo):
La instrucción IDIV realiza una división con signo. Al igual que la instrucción DIV, el divisor puede ser un byte o una palabra. El dividendo se toma del registro AX si el divisor es de 8 bits, o del registro DX:AX si el divisor es de 16 bits. El cociente se almacena en el registro AL (o AX) y el residuo en AH (o DX).

MUL (Multiplicación sin signo):
La instrucción MUL se utiliza para realizar una multiplicación sin signo. El multiplicando se especifica como operando y se multiplica por el contenido del registro AH si el multiplicador es de 8 bits, o por el contenido del registro AX si el multiplicador es de 16 bits. El resultado se almacena en el registro AX (o DX:AX).

IMUL (Multiplicación de dos enteros con signo):
La instrucción IMUL realiza una multiplicación de dos enteros con signo. Funciona de manera similar a la instrucción MUL, pero tiene en cuenta los signos de los valores que se multiplican. Los resultados se almacenan en los mismos registros que en la instrucción MUL.

SBB (Substracción con acarreo):
La instrucción SBB realiza una substracción con acarreo. Resta el operando fuente del operando destino y resta uno al resultado si la bandera de acarreo (CF) está activada. Se utiliza principalmente cuando se trabaja con cantidades de 32 bits.

SUB (Substracción):
La instrucción SUB realiza una substracción. Resta el operando fuente del operando destino y guarda el resultado en el operando destino.

Estas son las instrucciones básicas utilizadas en ensamblador para realizar operaciones con registros.

# 2.10 Manipulación de la pila


-ROT | (a b c – c a b) | Rota hacia atrás.
-- | -- | --
-2ROT | (ab cd ef – ef ab cd) | Rota hacia atrás.
NIP | ( a b – b) | Quita a de la pila.
OUTK | (... n -- ..) | Elimina el elemento n.
TUCK | (a b -- b a b) | Inserta una copia de b.
2?DUP | (ab – ab ab) | Duplica si ab <> 0.
2DROP | (ab -- ) | Elimina 2 de encima.
2DUP | ( ab – ab ab) | Duplica los elementos.
2NIP | (ab cd – cd) | Elimina elementos.
2OUTK | (::: n -- ::) | Elimina el elemento n
2OVER | (ab cd – ab cd ab) | Inserta una copia de ab.
2PICK | (:: n -- :::) | Copia el elemento n encima de la pila
2ROLL | (::: n -- :::) | Quita el elemento n y lo deja arriba de la pila.
2ROT | (ab cd ef – cd ef ab) | Rota los elementos
2TUCK | (ab cd – cd ab cd) | Inserta una copia de cd.
2SWAP | (ab cd – cd ab) | Rota los elementos.

# 2.11 Obtención de cadena con representación decimal

En este modo, los datos son proporcionados directamente como parte de la instrucción. Ejemplo:

`Mov AX,34h ;
Copia en AX el número 34h hexadecimal Mov CX,10 ;
Copia en CX el número 10 en decimal
.COMMENT
Programa: PushPop.ASM
Descripción: Este programa demuestra el uso de las instrucciones para el manejo de la pila, implementando la instrucción XCHG con Push y Pop
MODEL tiny
.CODE

Inicio: ;Punto de entrada al programa
Mov AX,5 ;AX=5
Mov BX,10 ;BX=10
Push AX ;Pila=5
Mov AX,BX ;AX=10
Pop BX ;BX=5
Mov AX,4C00h ;Terminar programa y salir al DOS
Int 21h ;
END Inicio
END`

# 2.12 Instrucciones lógicas

## AND

Realiza la conjunción de los operandos bit por bit. Sintaxis y ejemplo:

AND destino, fuente

AND ax, bx

## NOT

Lleva a cabo la negación bit por bit del operando destino. Sintaxis y ejemplo:

NOT destino

NOT ax

## OR

La instrucción OR lleva a cabo, bit por bit, la disyunción inclusiva lógica de los dos operandos. Sintaxis y ejemplo:

OR destino, fuente

OR ax,bx

## XOR

Su función es efectuar bit por bit la disyunción exclusiva lógica de los dos operandos. Sintaxis y ejemplo:

XOR destino, fuente

XOR ax, bx

## NEG

Genera el complemento a 2 del operando destino y lo almacena en este mismo operando. Sintaxis y ejemplo:

NEG destino

NEG ax

## TEST

Realiza una conjunción, bit por bit, de los operandos, pero a diferencia de AND esta instrucción no coloca el resultado en el operando destino, solo tiene efecto sobre el estado de las banderas.

TEST destino, fuente

TEST ax, bx

# 2.13 Desplazamiento y rotación

Las instrucciones de corrimiento, que son parte de la capacidad lógica de la computadora, pueden realizar las siguientes acciones:

    Hacer referencia a un registro o dirección de memoria.
    Recorre bits a la izquierda o a la derecha.
    Recorre hasta 8 bits en un byte, 16 bits en una palabra y 32 bits en una palabra doble.
    Corrimiento lógico (sin signo) o aritmético (con signo).


### Desplazamiento o corrimiento de bits hacia la derecha
Los corrimientos hacia la derecha (SHR y SAR) mueven los bits hacia la derecha en el registro designado. El bit recorrido fuera del registro mete la bandera de acarreo. Las instrucciones de corrimiento a la derecha estipulan datos lógicos (sin signo) o aritméticos (con signo).



SAR se difiere de SHR en un punto importante SAR utiliza el bit de signo para llenar el bit vacante de más a la izquierda. De esta manera, los valores positivos y negativos retienen sus signos. Las siguientes instrucciones relacionadas ilustran SAR y datos con signo en los que el signo es un bit 1.

En especial, los corrimientos a la derecha son útiles para (dividir entre 2) obtener mitades de valores y son mucho más rápidas que utilizar una operación de división. Al terminar una operación de corrimiento, puede utilizar la instrucción JC (Salta si hay acarreo) para examinar el bit desplazado a la bandera de acarreo.

### Desplazamiento o corrimiento de bits a la izquierda

Los corrimientos hacia la izquierda, representados por las instrucciones SHL y SAL, desplazan los bits hacia la izquierda en el registro especificado. Ambas instrucciones funcionan de la misma manera. El bit que se desplaza fuera del registro ingresa a la bandera de acarreo (CF).

Estas instrucciones permiten realizar corrimientos lógicos y aritméticos hacia la izquierda. En el corrimiento lógico (SHL), los espacios vacíos a la derecha se llenan con ceros. En el corrimiento aritmético (SAL), los espacios vacíos se llenan con el valor del bit de signo original, lo que permite mantener el signo del número durante el corrimiento.

Los corrimientos a la izquierda son especialmente útiles para duplicar valores y realizar multiplicaciones rápidas por potencias de 2. Son más eficientes que utilizar una operación de multiplicación. Después de realizar un corrimiento, se puede utilizar la instrucción JC (Jump if Carry, salta si hay acarreo) para examinar el bit que ingresó a la bandera de acarreo y tomar decisiones en función de ese resultado.

### Rotación de bits (desplazamiento circular)
Las instrucciones de rotación, que son parte de la capacidad lógica de la computadora, pueden realizar las siguientes acciones:

    Hacer referencia a un byte o a una palabra.
    Hacer referencia a un registro o a memoria.
    Realizar rotación a la derecha o a la izquierda. El bit que es desplazado fuera llena el espacio vacante en la memoria o registro y también se copia en la bandera de acarreo.
    Realizar rotación hasta 8 bits en un byte, 16 bits en una palabra y 32 bits en una palabra doble.
    Realizar rotación lógica (sin signo) o aritmética (con signo).

### Rotación a la derecha

Las rotaciones a la derecha (ROR y RCR) desplazan a la derecha los bits en el registro designado. Las instrucciones de rotación a la derecha estipulan datos lógicos (sin signo) o aritméticos (con signo).

RCR provoca que la bandera de acarreo participe en la rotación. Cada bit que se desplaza fuera de la derecha se mueve al CF y el bit del CF se mueve a la posición vacante de la izquierda.
Rotación a la izquierda de bits

Las rotaciones a la izquierda (ROL y RCL) desplazan a la izquierda los bits del registro designado. Las instrucciones de rotación a la izquierda estipulan datos lógicos (sin signo) y aritméticos (con signo):

De manera similar a RCR, RCL también provoca que la bandera de acarreo participe en la rotación. Cada bit que se desplaza fuera por la izquierda se mueve al CF, y el bit del CF se mueve a la posición vacante de la derecha. Puede usar la instrucción JC (salta si hay acarreo) para comprobar el bit rotado hacia la CF en el extremo de una operación de rotación.

# 2.14 Obtención de una cadena con la representación hexadecimal

La conversión entre numeración binaria y hexadecimal es sencilla. Lo primero que se hace para una conversión de un número binario a hexadecimal es dividirlo en grupos de 4 bits, empezando de derecha a izquierda. En caso de que el último grupo (el que quede más a la izquierda) sea menor de 4 bits se rellenan los faltantes con ceros. Tomando como ejemplo el número binario 101011 lo dividimos en grupos de 4 bits y nos queda.

# 2.15 Captura y almacenamiento de datos numéricos

Esta representación está basada en la notación científica, esto es, representar un número en dos partes: su mantisa y su exponente. Poniendo como ejemplo el número 1234000, podemos representarlo como 1.123*10^6, en esta última notación el exponente nos indica el número de espacios que hay que mover el espacio hacia la derecha para obtener el resultado original. En caso de que el exponente fuera negativo nos estaría indicando el número de espacios que hay que recorrer el punto decimal hacia la izquierda para obtener el original.

### Proceso de creación de un programa

En la etapa de depuración se busca identificar y corregir los errores o fallos que puedan surgir durante la ejecución del programa. Esto implica realizar pruebas exhaustivas, analizar los resultados y realizar ajustes o modificaciones en el código para garantizar su correcto funcionamiento.

Es importante destacar que estos pasos no son necesariamente lineales y se suelen llevar a cabo de forma iterativa, es decir, se pueden realizar ajustes en el diseño, codificación y prueba a medida que se avanza en el desarrollo del programa.

Además, es fundamental tener en cuenta buenas prácticas de programación, como utilizar comentarios para facilitar la comprensión del código, aplicar estándares de estilo y estructura, y realizar una adecuada documentación del programa para su mantenimiento y futuras referencias.

# 2.16 Operaciones básicas sobre archivos de disco

## Servicios de la interrupción 16h para manejo del teclado.



    *Función 00h. Lee un carácter. Esta función maneja las teclas del teclado de 83 teclas, pero no acepta entrada de las teclas adicionales en el teclado ampliado de 101 teclas. Retorna en al el carácter, ah el código de rastreo si al=0 es una tecla de función extendida.

    *Función 01h. Determina si un carácter está presente.

    *Función 02h. Regresa el estado actual de las teclas shift.

    *Función 10h. Lectura de un carácter del teclado.

    *Función 11h. Determina si está presente un carácter.

    *MOVS. Mueve un byte, palabra o palabra doble desde una localidad en memoria direccionada por SI a otra localidad direccionada por DI.

    *LODS. Carga desde una localidad de memoria direccionada por SI un byte en AL, una palabra en AX o una palabra doble en EAX.

    *STOS. Almacena el contenido de los registros AL, AX, o EAX en la memoria direccionada por SI.
