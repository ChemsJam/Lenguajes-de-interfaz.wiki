# Practica 1
## Resumen
En esta práctica, vamos a explorar la impresión de texto en la salida estándar con la capacidad de aplicar formatos y colores específicos mediante el uso de macros. Estas macros nos permitirán configurar los registros necesarios para lograr las modificaciones deseadas en el texto. Una vez que hayamos definido nuestras macros, podremos utilizarlas para dar formato y resaltar el texto antes de imprimirlo en la salida estándar. Esta técnica nos brinda la posibilidad de personalizar la apariencia del texto y hacerlo más atractivo visualmente.

El objetivo principal de esta práctica es realizar impresiones en la salida estándar con formatos y colores específicos en la terminal. A través de este enfoque, podremos experimentar con la capacidad de resaltar elementos y aplicar efectos visuales al texto.

Para llevar a cabo esta tarea, utilizaremos NASM (Netwide Assembler), un ensamblador ampliamente utilizado en sistemas operativos como Linux para programar a nivel de bajo nivel. NASM nos brinda acceso a las secuencias de escape ANSI, las cuales nos permiten utilizar instrucciones de ensamblador para configurar el color y otros atributos del texto en la terminal. Estas secuencias de escape nos proporcionan opciones para cambiar el color de fondo, el color del texto, aplicar negrita, subrayado y muchos otros efectos visuales.

La impresión con colores en la terminal de Linux mediante el uso de NASM nos ofrece una poderosa y flexible forma de mejorar la presentación del texto en la salida. Podemos utilizarla para resaltar información importante, organizar visualmente los datos o simplemente añadir un toque estético a nuestras aplicaciones de línea de comandos.

## Metodología

```

%macro imprime 2
    mov eax, 4
    mov ebx, 1
    mov ecx, %1
    mov edx, %2
    int 0x80
%endmacro

section .data
    texto db "----------texto----------"
    lontexto equ $-texto

    codigo db 0x1b, "[33;46m",0x1b,"[2j",0x1b,"[5;20f"
    loncodigo equ $-codigo

    codigo2 db 0x1b, "[33;46m"
    loncodigo2 equ $-codigo2

section .text
    global _start

_start:
    imprime codigo, loncodigo
    imprime texto, lontexto
    imprime codigo2, loncodigo2
    imprime texto, lontexto

mov eax, 1
mov ebx, 0
int 0x80

```
## Resultados

![Captura de pantalla de 2023-06-14 22-27-34](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/f686e3e4-91ac-4479-86a5-addd0a244f9d)


## Análisis

El programa imprime texto con formatos y colores personalizados, creando una presentación visualmente atractiva en la terminal de manera correcta.

## Conclusión

La impresión de texto con formatos y colores personalizados en la terminal de Linux utilizando NASM mejora la presentación visual de la salida de texto. Al aprovechar las secuencias de escape ANSI y la programación en ensamblador con NASM, podemos controlar el color y los atributos del texto, lo que nos permite resaltar información importante y organizar visualmente los datos. Esta técnica añade personalización y estilo a las aplicaciones de línea de comandos, mejorando la experiencia del usuario. Además, la capacidad de imprimir con colores en la terminal facilita la legibilidad y comprensión de la información, especialmente en aplicaciones con gran cantidad de salida. En resumen, la impresión con colores en la terminal de Linux utilizando NASM es una poderosa herramienta para programadores que buscan mejorar la presentación visual y la experiencia del usuario final.
