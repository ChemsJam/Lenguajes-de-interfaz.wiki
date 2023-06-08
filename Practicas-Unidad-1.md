# Práctica 1: Introducción al lenguaje ensamblador.
## Resumen
A lo largo de la primera práctica, realizamos la instalación de Visual Studio, además de la instalación desde la terminal de Linux, ya que son necesarios para programar en ensamblador, de esa forma pudimos realizar el primer "Hola mundo" en ensamblador. 

## Objetivo 
Familiarizarnos con el lenguaje ensamblador y configurar el entorno de desarrollo en Linux. Se buscaba instalar el ensamblador NASM, así como el paquete de herramientas build-essential, y utilizar Visual Studio Code con extensiones específicas para trabajar de manera eficiente con ensamblador. Además, se pretendía lograr la ejecución exitosa de un programa básico "Hola mundo" en ensamblador.

## Introducción
Durante esta práctica introductoria, revisamos los conocimientos previos relacionados con el uso de la terminal de Linux. Comenzamos instalando NASM, un ensamblador libre para la arquitectura x86, necesario para traducir código ensamblador a lenguaje máquina. Luego, procedimos a configurar Visual Studio Code e instalar extensiones que facilitaran la escritura y edición de código en ensamblador.

## Metodología
El primer paso fue la instalación de NASM, ejecutando desde la terminal el comando sudo `apt install nasm`, lo cual nos permite contar con el ensamblador necesario para traducir nuestro código.
![Captura de pantalla de 2023-05-29 23-06-02](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/8b88bbc8-2f1e-4d39-be53-cbf48bb45a02)

Posteriormente, utilizamos el comando sudo `apt-get install build-essential` para instalar el paquete de herramientas `build-essential`, requerido para la creación, compilación e instalación de programas. Luego, instalamos Visual Studio Code y añadimos extensiones específicas para trabajar de forma más cómoda con la sintaxis del lenguaje ensamblador. Finalmente, escribimos el código necesario para realizar nuestro primer "Hola mundo" en ensamblador.
![Captura de pantalla de 2023-05-29 23-27-54](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/b6639830-5216-4e0e-a1ff-692323da3dcf)

Luego, instalamos Visual Studio Code y añadimos extensiones específicas para trabajar de forma más cómoda con la sintaxis del lenguaje ensamblador.
![Captura de pantalla de 2023-05-29 23-38-21](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/fe500e75-8ba5-46a3-9899-d2a8f9902f33)

Finalmente, escribimos el código necesario para realizar nuestro primer "Hola mundo" en ensamblador.
![Captura de pantalla de 2023-05-30 09-12-42](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/8fc90fa7-bc2b-42e3-b3ce-65c4a0a99ebf)

Para finalizar, escribimos en la consola de código las siguientes lineas:

1.- `nasm -f elf64 Practica1.asm`

2.- `ld -o Practica1 Practica1.o`   

3.- `./Practica1`

## Resultados
![image](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/317506d5-0bba-486f-84e2-494081014c50)

Luego de seguir los pasos de instalación y configuración, logramos compilar y ejecutar con éxito el programa "Hola mundo" en ensamblador. Al ejecutar el programa, se mostró el mensaje "Hola, Mundo" en la terminal, confirmando que el programa funcionaba correctamente.

## Análisis
El lenguaje ensamblador puede resultar inicialmente confuso debido a su bajo nivel y su estrecha relación con el lenguaje máquina. Sin embargo, esta práctica permitió comprender cómo traducir instrucciones en ensamblador a código máquina, y apreciar la capacidad de control preciso y eficiente que ofrece este lenguaje en la programación a nivel de hardware.

## Conclusiones
A través de esta práctica introductoria, sentamos las bases para comprender y trabajar con el lenguaje ensamblador. Aunque aún queda mucho por aprender y explorar en este campo de programación de bajo nivel, hemos dado los primeros pasos hacia su comprensión y utilización efectiva.

## Referencias
Burn, I. (2022, 17 mayo). Ensamblador NASM: qué es y cómo utilizar en Linux y Windows. https://es.ccm.net/ordenadores/programacion/2206-compilar-un-programa-ensamblador-con-nasm/

Garai, J. (2011, 15 septiembre). Instalar las Build Essential en Ubuntu. nireleku. https://www.nireleku.com/2011/09/instalar-las-build-essential-en-ubuntu/

BraisJorge. (2016, 3 noviembre). Ubuntu para Principiantes | El Terminal. YouTube. https://www.youtube.com/watch?v=3JDNfx8t9kA
