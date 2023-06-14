# 3.1 Procedimientos

Un procedimiento en el contexto del lenguaje ensamblador es una secuencia de instrucciones que se agrupa bajo un nombre específico y realiza una tarea o función particular. Estos procedimientos pueden ser invocados desde cualquier parte del programa principal y, una vez que se completan, el control vuelve a la siguiente instrucción después de la llamada al procedimiento.

La utilización de procedimientos es beneficiosa ya que permite agrupar instrucciones que se repiten en diferentes partes del programa, evitando la necesidad de repetir el código cada vez que se requiere su ejecución.

En el lenguaje ensamblador, los procedimientos se identifican por un nombre único. Después del nombre, se define el cuerpo del procedimiento que contiene la secuencia de instrucciones necesarias para realizar la tarea deseada. El final del procedimiento se indica mediante una declaración de retorno, que señala el punto donde se debe retomar la ejecución del programa principal después de haber completado la tarea del procedimiento.

Los procedimientos o subrutinas desempeñan un papel crucial en el lenguaje ensamblador, especialmente en programas de gran tamaño. Permiten modularizar y organizar el código de manera más clara y estructurada, lo que facilita su comprensión, mantenimiento y reutilización en futuros programas.

```
   procedure body
   ...
   ret 
```
Los procedimientos o subrutinas son segmentos de código que realizan tareas específicas y pueden ser llamados desde diferentes partes del programa utilizando la instrucción CALL. Al llamar a un procedimiento mediante CALL, el control del programa se transfiere al inicio del procedimiento, que ejecuta las instrucciones correspondientes.

En el lenguaje ensamblador, los procedimientos son especialmente importantes debido al tamaño de los programas. Permiten agrupar instrucciones que se repiten varias veces, evitando la duplicación de código.

Para llamar a un procedimiento desde otra función, se utiliza la instrucción CALL, seguida del nombre del procedimiento llamado como argumento. Al ejecutar la instrucción CALL, el control del programa se desplaza al inicio del procedimiento llamado. Una vez que el procedimiento ha terminado su ejecución, se utiliza una instrucción de retorno, como RET, para volver al punto en el que se realizó la llamada.

El uso de procedimientos facilita la modularidad y la reutilización del código, ya que se pueden dividir las tareas en funciones más pequeñas y específicas. Esto mejora la legibilidad, el mantenimiento y la estructura del programa. Los procedimientos se identifican por un nombre y se definen con un cuerpo que describe la tarea que realizan.

Es importante destacar que los procedimientos son una parte fundamental de la programación en ensamblador, ya que permiten organizar y gestionar de manera eficiente el flujo de ejecución del programa.
Ejemplo:

```
section	.text
   global _start        ;must be declared for using gcc
	
_start:	                ;tell linker entry point
   mov	ecx,'4'
   sub     ecx, '0'
	
   mov 	edx, '5'
   sub     edx, '0'
	
   call    sum          ;call sum procedure
   mov 	[res], eax
   mov	ecx, msg	
   mov	edx, len
   mov	ebx,1	        ;file descriptor (stdout)
   mov	eax,4	        ;system call number (sys_write)
   int	0x80	        ;call kernel
	
   mov	ecx, res
   mov	edx, 1
   mov	ebx, 1	        ;file descriptor (stdout)
   mov	eax, 4	        ;system call number (sys_write)
   int	0x80	        ;call kernel
	
   mov	eax,1	        ;system call number (sys_exit)
   int	0x80	        ;call kernel
sum:
   mov     eax, ecx
   add     eax, edx
   add     eax, '0'
   ret
	
section .data
msg db "The sum is:", 0xA,0xD 
len equ $- msg   

segment .bss
res resb 1

```

# 3.2 Macros
En el lenguaje ensamblador, una macro es una construcción que permite definir un conjunto de instrucciones que se pueden invocar con un solo nombre y se expanden en tiempo de ensamblado. Al igual que los procedimientos, las macros ayudan a reducir la repetición de código y facilitan el mantenimiento y la reutilización del mismo.

Una macro se define mediante un identificador o nombre de macro, seguido de un cuerpo de instrucciones. Además, puede incluir parámetros formales, que actúan como marcadores de posición y permiten que la macro sea personalizable en cada invocación.

Algunas de las ventajas de utilizar macros en el lenguaje ensamblador son:

1.- Reducción del código repetitivo: Las macros permiten encapsular un conjunto de instrucciones que se utilizan repetidamente en diferentes partes del programa. Esto ayuda a reducir la cantidad de código duplicado y evita posibles errores al modificar manualmente cada instancia.

2.- Facilidad de mantenimiento: Si es necesario realizar cambios en el comportamiento de la macro, solo se necesita modificar su definición en un único lugar. Esto simplifica el proceso de mantenimiento y asegura que todos los usos de la macro se actualicen automáticamente.

3.- Personalización mediante parámetros: Las macros pueden aceptar parámetros formales, que actúan como variables dentro de la macro. Esto permite adaptar el comportamiento de la macro según los valores proporcionados al invocarla. Así, una misma macro puede ser utilizada en diferentes situaciones con diferentes argumentos.

En resumen, las macros en ensamblador brindan flexibilidad, modularidad y reutilización de código, lo que contribuye a la eficiencia y legibilidad del programa. Son especialmente útiles para simplificar y agilizar el desarrollo de software en lenguaje ensamblador.

Ejemplo:

```
; A macro with two parameters
; Implements the write system call
   %macro write_string 2 
      mov   eax, 4
      mov   ebx, 1
      mov   ecx, %1
      mov   edx, %2
      int   80h
   %endmacro
 
section	.text
   global _start            ;must be declared for using gcc
	
_start:                     ;tell linker entry point
   write_string msg1, len1               
   write_string msg2, len2    
   write_string msg3, len3  
	
   mov eax,1                ;system call number (sys_exit)
   int 0x80                 ;call kernel

section	.data
msg1 db	'Hello, programmers!',0xA,0xD 	
len1 equ $ - msg1			

msg2 db 'Welcome to the world of,', 0xA,0xD 
len2 equ $- msg2 

msg3 db 'Linux assembly programming! '
len3 equ $- msg3

```