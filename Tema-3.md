3.1 Procedimientos
Un procedimiento es una secuencia de instrucciones que juntas realizan una tarea específica. Es un segmento de código que puede ser llamado desde cualquier parte del programa y cuando termina su ejecución, el control vuelve a la siguiente línea después de la llamada al procedimiento.

Los procedimientos son útiles para agrupar instrucciones que se necesitan ejecutar varias veces dentro de un programa, sin necesidad de reescribir el código cada vez.

Los procedimientos o subrutinas son muy importantes en el lenguaje ensamblador, ya que los programas en lenguaje ensamblador tienden a ser grandes en tamaño. Los procedimientos se identifican por un nombre. Después de este nombre, se describe el cuerpo del procedimiento que realiza una tarea bien definida. El final del procedimiento se indica mediante una declaración de retorno.
`
   procedure body
   ...
   ret 
`
El procedimiento es llamado desde otra función utilizando la instrucción CALL. La instrucción CALL debe tener el nombre del procedimiento llamado como argumento, como se muestra a continuación: CALL proc_name Ejemplo:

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
3.2 Macros
En el lenguaje de programación ensamblador, una macro es un conjunto de instrucciones que se pueden invocar con un solo nombre y se ejecutan como una sola instrucción. Una macro se define mediante un identificador o nombre de macro y puede incluir parámetros formales que permiten su reutilización en diferentes partes del programa. Ventajas

La capacidad de reducir la cantidad de código repetitivo y, por tanto, la posibilidad de errores.
La facilidad de mantenimiento, ya que, si es necesario realizar un cambio en la macro, solo hay que hacerlo en un lugar y no en todas las partes del programa donde se utiliza la macro.
La posibilidad de utilizar parámetros, lo que permite que una misma macro pueda adaptarse a diferentes situaciones. Ejemplo:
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