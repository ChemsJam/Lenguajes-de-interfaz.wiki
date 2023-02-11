### Tema 1 Introducción al lenguaje ensamblador

## Lenguaje ensamblador

## 1.1 Importancia de la programación en lenguaje ensamblador.](https://ittlenguajesdeinterfaz.wordpress.com/1-1-importancia-de-la-programacion-en-lenguaje-ensamblador
# Lenguaje de bajo nivel usado para programación en lenguaje maquina de un procesador especifico. Tiene la ventaja de que en el se puede realizar cualquier tipo de programas que en los lenguajes de alto nivel no lo pueden realizar. Otro punto sería que los programas en ensamblador ocupan menos espacio en memoria. 

## 1.2 El procesador y sus registros internos.
El procesador o CPU (Unidad Centrar de Proceso por sus siglas en inglés) tiene 14 registros de 16 bits cada uno, los cuales son los siguientes:

# Registros  generales
AX- Registro acumulador: Se utiliza principalmente para definir los servicios a utilizar en las interrupciones y para los números usados al realizar operaciones aritméticas.

BX- Registro base: Se utiliza para indicar un desplazamiento (offset).

CX- Registro contador: Se utiliza para contar durante los ciclos.

DX- Registro de datos: Se utiliza para el manejo de datos en operaciones aritméticas.

# Registros índices

SI- Índice fuente: Indica la dirección desde donde inician los datos a leer.

DI- Índice destino: Indica la dirección donde terminan los datos a leer.

# Registros de segmentos

CS- Segmento de código: Indica el segmento donde se encuentran las instrucciones del programa que se encuentra en ejecución.

DS- Segmento de datos: Indica el segmento de memoria donde se leen o almacenan datos que usa el programa en ejecución.

SS- Segmento de pila: Indica la dirección de comienzo del segmento de pila.

ES- Segmento Extra: Se utiliza generalmente como una expansión del segmento de datos.

# Registros de punteros

BP- Puntero base: Se utiliza al acceder a datos contenidos en la pila.

SP- Puntero de pila: Contiene la dirección relativa al segmento de la pila.

# Registros especiales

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

# Tipos de memorias RAM

# MEMORIAS DE LECTURA/ESCRITURA (RAM)
La importancia de esta memoria es tan grande que si está ausente la PC NO ARRANCA, Actúa como si estuviera muerta no hay sonido ni cursor en la pantalla ni luces que se enciendan o apaguen. Para qué sirve: Almacena las instrucciones que debe ejecutar el micro en cada momento Este es el lugar físico donde debe trabajar el procesador cuando abrimos un programa sus instrucciones se copian automáticamente en la memoria, y cuando cerremos el programa todo se borrara ( volatizará ) También copia los trabajos que estamos haciendo en ese programa En la RAM se copian programas que coordinan el funcionamiento de la PC: La primera parte de la RAM está reservada para guardar las instrucciones de los dispositivos electrónicos.

# DRAM (Dynamic Random Access Memory)
Los datos se almacenan como en la carga de un condensador. Tiende a descargarse y, por lo tanto, es necesario un proceso de refresco periódico. Son más simples y baratas que las SRAM.

 

# RDRAM 
Es una memoria muy costosa y de compleja fabricación y la utilizan procesador Pentim IV para arriba corre a velocidades de 800 Mhz sus módulos se denominan Rimm de 141 pines y con un anho de 16 bits, para llenar un banco de memoria de 64 bits hay que instalar 4 memorias, es posible que estas memoria sean retiradas del mercado por ser tan costosas.

# SDRAM 
Esta Memoria entro en el mercado en los años 97, y mejoro la velocidad siendo su ritmo de trabajo igual a la velocidad de Bus (FSB) es decir que tienen la capacidad de trabajar a la misma velocidad de mother al que se conectan.

# DDR SDRAM 
En este caso se consiguió que pudiera realizar dos transferencia en una pulsación o tic-tac de reloj, esta memoria pude alcanzar velocidades de 200 a 266Mhz, Tiene una ventaja mas trabaja en sincronía con el bus del mother si este acelera la memoria también pero tiene una desventaja son muy caras. Se conoce como DIMM DDR SDRAM PC 1600 Y PC 2100.

# SRAM (Static Random Access Memory)
 Los datos se almacenan formando biestables, por lo que no require refresco. Igual que DRAM es volátil. Son más rápidas que las DRAM y más caras.

## 1.4 El concepto de interrupciones.

Una interrupción es una instrucción que detiene la ejecución de un programa para darle tiempo de procesador a otro proceso más importante. El utilizar una interrupción en ensamblador permite al procesador llevaimg4r a cabo funciones especiales predefinidas por ensamblador llamadas servicios, las cuales permiten entre otras cosas el desplegar información. Las interrupciones se separan en dos tipos, que son de DOS (dependientes del sistema operativo) y de BIOS (dependientes del hardware).

Cuando un periférico desea acceder a un recurso, envía un pedido de interrupción al procesador para llamar su atención, los periféricos cuentan con un número de interrupción que se denomina IRQ (Interrupt Request).

Para utilizar una interrupción en ensamblador se utiliza la instrucción int seguida del número de la interrupción, por ejemplo: int 10h.

## 1.5 Segmentos de ensamblador
