# Tema 1 Introducción al lenguaje ensamblador

## Lenguaje ensamblador

## 1.1 Importancia de la programación en lenguaje ensamblador.
Lenguaje de bajo nivel usado para programación en lenguaje maquina de un procesador especifico. Tiene la ventaja de que en el se puede realizar cualquier tipo de programas que en los lenguajes de alto nivel no lo pueden realizar. Otro punto sería que los programas en ensamblador ocupan menos espacio en memoria. 

## 1.2 El procesador y sus registros internos.
El procesador o CPU (Unidad Centrar de Proceso por sus siglas en inglés) tiene 14 registros de 16 bits cada uno, los cuales son los siguientes:

###  Registros  generales
AX- Registro acumulador: Se utiliza principalmente para definir los servicios a utilizar en las interrupciones y para los números usados al realizar operaciones aritméticas.

BX- Registro base: Se utiliza para indicar un desplazamiento (offset).

CX- Registro contador: Se utiliza para contar durante los ciclos.

DX- Registro de datos: Se utiliza para el manejo de datos en operaciones aritméticas.

### Registros índices

SI- Índice fuente: Indica la dirección desde donde inician los datos a leer.

DI- Índice destino: Indica la dirección donde terminan los datos a leer.

###  Registros de segmentos

CS- Segmento de código: Indica el segmento donde se encuentran las instrucciones del programa que se encuentra en ejecución.

DS- Segmento de datos: Indica el segmento de memoria donde se leen o almacenan datos que usa el programa en ejecución.

SS- Segmento de pila: Indica la dirección de comienzo del segmento de pila.

ES- Segmento Extra: Se utiliza generalmente como una expansión del segmento de datos.

###  Registros de punteros

BP- Puntero base: Se utiliza al acceder a datos contenidos en la pila.

SP- Puntero de pila: Contiene la dirección relativa al segmento de la pila.

###  Registros especiales

IP- Puntero de instrucción: Indica la dirección de la siguiente instrucción a ejecutar por el programa.

Banderas: En este registro se guardan indicadores de condiciones los cuales tienen un valor de 0 o 1, dependiendo de si su estado es activo o inactivo, estas banderas son las siguientes.

AF: Bandera Auxiliar.
CF: Bandera de acarreo.
DF: Bandera de dirección.
IF: Bandera de interrupciones.
OF: Bandera de desbordamiento.
PF: Bandera de paridad.
SF: Bandera de signo o desigualdad.
TF: Bandera de paso a paso.
ZF: Bandera de resultado 0 o de igualdad.

## 1.3 La memoria principal (RAM).

La memoria de acceso aleatorio (RAM por sus siglas en inglés) es utilizada por la mayor parte del software para llevar a cabo sus funciones.

Todas las instrucciones que ejecuta una computadora necesitan ser previamente cargadas a esta memoria, para posteriormente ser ejecutadas por el procesador.
Existen 2 tipos de RAM según la forma en que mantienen la información, la RAM estática y la dinámica.

La RAM estática mantiene su contenido inalterado mientras que esta esté alimentada, mientras que en el caso de la RAM dinámica la información contenida se va degradando con el tiempo, llegando esta a desaparecer a pesar de contar con corriente eléctrica.

Según los tipos de conectores que lleven los módulos se pueden clasificar en Módulos SIMM (Single In-line Memory Module), con 30 ó 72 contactos, módulos DIMM (Dual In-line Memory Module), con 168 contactos y RIMM (RAMBUS In-line Memory) con 184 contactos.

###  Tipos de memorias RAM

###  MEMORIAS DE LECTURA/ESCRITURA (RAM)
La importancia de esta memoria es tan grande que si está ausente la PC NO ARRANCA, Actúa como si estuviera muerta no hay sonido ni cursor en la pantalla ni luces que se enciendan o apaguen. Para qué sirve: Almacena las instrucciones que debe ejecutar el micro en cada momento Este es el lugar físico donde debe trabajar el procesador cuando abrimos un programa sus instrucciones se copian automáticamente en la memoria, y cuando cerremos el programa todo se borrara ( volatizará ) También copia los trabajos que estamos haciendo en ese programa En la RAM se copian programas que coordinan el funcionamiento de la PC: La primera parte de la RAM está reservada para guardar las instrucciones de los dispositivos electrónicos.

### DRAM (Dynamic Random Access Memory)
Los datos se almacenan como en la carga de un condensador. Tiende a descargarse y, por lo tanto, es necesario un proceso de refresco periódico. Son más simples y baratas que las SRAM.

 

###  RDRAM 
Es una memoria muy costosa y de compleja fabricación y la utilizan procesador Pentim IV para arriba corre a velocidades de 800 Mhz sus módulos se denominan Rimm de 141 pines y con un anho de 16 bits, para llenar un banco de memoria de 64 bits hay que instalar 4 memorias, es posible que estas memoria sean retiradas del mercado por ser tan costosas.

###  SDRAM 
Esta Memoria entro en el mercado en los años 97, y mejoro la velocidad siendo su ritmo de trabajo igual a la velocidad de Bus (FSB) es decir que tienen la capacidad de trabajar a la misma velocidad de mother al que se conectan.

###  DDR SDRAM 
En este caso se consiguió que pudiera realizar dos transferencia en una pulsación o tic-tac de reloj, esta memoria pude alcanzar velocidades de 200 a 266Mhz, Tiene una ventaja mas trabaja en sincronía con el bus del mother si este acelera la memoria también pero tiene una desventaja son muy caras. Se conoce como DIMM DDR SDRAM PC 1600 Y PC 2100.

###  SRAM (Static Random Access Memory)
 Los datos se almacenan formando biestables, por lo que no require refresco. Igual que DRAM es volátil. Son más rápidas que las DRAM y más caras.

## 1.4 El concepto de interrupciones.

Una interrupción es una instrucción que detiene la ejecución de un programa para darle tiempo de procesador a otro proceso más importante. El utilizar una interrupción en ensamblador permite al procesador llevaimg4r a cabo funciones especiales predefinidas por ensamblador llamadas servicios, las cuales permiten entre otras cosas el desplegar información. Las interrupciones se separan en dos tipos, que son de DOS (dependientes del sistema operativo) y de BIOS (dependientes del hardware).

Cuando un periférico desea acceder a un recurso, envía un pedido de interrupción al procesador para llamar su atención, los periféricos cuentan con un número de interrupción que se denomina IRQ (Interrupt Request).

Para utilizar una interrupción en ensamblador se utiliza la instrucción int seguida del número de la interrupción, por ejemplo: int 10h.

## 1.5 Llamadas a servicios de sistema

Una llamada al sistema es un método o función que puede invocar un proceso para solicitar un cierto servicio al sistema operativo. El sistema operativo actúa como intermediario, ofreciendo una interfaz de programación (API) que el programa puede usar en cualquier momento para solicitar recursos gestionados por el sistema operativo.

### Servicios:

Un servicio es el valor (selector del que hablamos anteriormente), este nos proporciona la facilidad para realizar varias tareas, desde una simple inserción de datos, hasta el hecho de modificar propiedades del display.

## Modos de direccionamiento

Los modos de direccionamiento son las diferentes maneras de especificar un operando dentro de una instrucción en lenguaje ensamblador. Un modo de direccionamiento especifica la forma de calcular la dirección de memoria efectiva de un operando mediante el uso de la información contenida en registros y/o constantes, contenida dentro de una instrucción de la máquina o en otra parte.

### Registro:

Sirve para especificar operandos que están en registros.


### Implícito: 
En este modo de direccionamiento no es necesario poner ninguna dirección de forma explícita, ya que en el propio código de operación se conoce la dirección de el/los operando/s al (a los) que se desea acceder o con el/los que se quiere operar.

### Inmediato: 
En la instrucción está incluido directamente el operando.
En este modo el operando es especificado en la instrucción misma. En otras palabras, una instrucción de modo inmediato tiene un campo de operando en vez de un campo de dirección. Su valor es fijo, por lo que se suele utilizar en operaciones aritméticas o para definir constantes y variables. Como ventaja, no se requiere acceso adicional a memoria para obtener el dato, pero el tamaño del operando está limitado por el tamaño del campo de direccionamiento.

### Indirecto:
El campo de operando contiene una dirección de memoria, en la que se encuentra la dirección efectiva del operando.
Si hace referencia a un registro de la máquina, la dirección de memoria (dirección efectiva) que contiene el dato estará en este registro y hablaremos de direccionamiento indirecto a registro; si hace referencia a una posición de memoria, la dirección de memoria (dirección efectiva) que contiene el dato estará almacenada en esta posición de memoria y hablaremos de direccionamiento indirecto a memoria.

## Proceso de ensamblado y ligado

El lenguaje ensamblador, es un lenguaje de programación que es una traducción directa del código máquina(este código es interpretado por el microprocesador), para que pueda ser entendible, por lo tanto es un lenguaje nivel.

Consta de 3 partes:
Sección de pila
Sección de datos o variables.
Sección de código.

### Proceso de Ensamblado y ligado

Ensamblado y ligado Para poder crear un programa se requieren varias herramientas: Primero un editor para crear el programa fuente. Segundo un compilador que no es más que un programa que “traduce” el programa fuente a un programa objeto. Y tercero un enlazador o linker , que genere el programa ejecutable a partir del programa objeto.

El programa utiliza un editor de texto para crear un archivo de texto ASCII, conocido como archivo de código fuente, este con una extensión asm, haciendo uso de un editor cualquiera(notepad++).

l ensamblador lee el archivo de código fuente y produce un archivo de código objeto, una traducción del programa a lenguaje máquina.
De manera opcional, produce un archivo listado. Si ocurre un error, el programador debe regresar al paso anterior y corregir el programa. Durante el ensamble también puede generarse un archivo de referencias cruzadas, que es útil cuando se manejan programas en varios archivos.

El enlazador lee el archivo de código objeto y verifica si el programa contiene alguna llamada a los procedimientos en una biblioteca de enlace. El enlazador copia cualquier procedimiento requerido de la biblioteca enlace, lo combina con el archivo de código objeto y produce el archivo ejecutable. De manera opcional, el enlazador puede producir un archivo de mapa.
El archivo de mapeo, indica donde se localiza cada segmento o sección del programa en el archivo ejecutable y que es útil sobre todo para programas divididos.
La herramienta cargador (loader) del sistema operativo lee el archivo ejecutable y lo carga en memoria, y bifurca la CPU hacia la dirección inicial del programa, para que este empiece a ejecutarse.

## 1.8 DESPLEGADO DE MENSAJES EN EL MONITOR

### Int 21H
Esta interrupción tiene varias funciones, para acceder a cada una de ellas es necesario que el el registro AH se encuentre el número de función que se requiera al momento de llamar a la interrupción.

### Funciones para desplegar información

### 02H Exhibe salida
Uso: Despliega un carácter a la pantalla.
Registros de llamada:
AH = 02H
DL = Valor del caracter a desplegar.

### 09H Impresión de cadena

Uso: Despliega una cadena de caracteres en la pantalla.
Registros de llamada:
AH = 09H
DS:DX = Dirección de inicio de una cadena de caracteres

Esto se puede hacer de 2 maneras, utilizando offset o con el nemónico lea.
offset va a conseguir cada dirección de memoria de cada carácter y lo devolverá a la 
instrucción solicitada.
