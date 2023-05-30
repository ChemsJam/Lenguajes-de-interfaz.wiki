# Practica 1 Introducción al lenguaje ensamblador.
## Resumen
A lo largo de la primer practica, realizamos la instalación de visual estudio, ademas
de la instalación desde la terminal de Linux, ya que son necesarios para programar en 
ensamblador, para de esa forma poder realizar el primer "Hola mundo" en ensamblador. 

## Objetivo 
Realizar la configuración del entorno de Linux para poder trabajar con ensamblador.

## Introducción
Se dio inicio a la practica refrescando los conocimientos previos acerca del uso de
la terminal de Linux para llevar a cabo las practicas.

## Metodología
El primer paso a realizar durante la practica es el de la instalación de nasm
el cual es un ensamblador libre para la arquitectura x86, el cual es usado
para traducir código ensamblador a lenguaje maquina y se realiza su instalación
ejecutando desde la terminal `sudo apt install nasm`.
![Captura de pantalla de 2023-05-29 23-06-02](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/8b88bbc8-2f1e-4d39-be53-cbf48bb45a02)

Después de esto hicimos uso del comando `sudo apt-get install build-essential` el cual es un paquete de herramientas necesarias para la creación, compilación e instalación de programas. 
![Captura de pantalla de 2023-05-29 23-27-54](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/b6639830-5216-4e0e-a1ff-692323da3dcf)

Para continuar con la practica realizamos la instalación de de visual estudio, ademas de instalar alguna extensión para trabajar
de forma mas cómoda con la sintaxis del lenguaje ensamblador.

![Captura de pantalla de 2023-05-29 23-38-21](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/fe500e75-8ba5-46a3-9899-d2a8f9902f33)

Por ultimo escribimos el código necesario para llevar acabo nuestro primer "Hola mundo".
![Captura de pantalla de 2023-05-30 09-12-42](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/8fc90fa7-bc2b-42e3-b3ce-65c4a0a99ebf)

Para finalizar, escribimos en la consola de código las siguientes lineas:
1.- `nasm -f elf64 Practica1.asm`
2.- `ld -o Practica1 Practica1.o`   
3.- `./Practica1`
 
    ## Resultados
Como resultado de todo el anterior procedimiento llegamos al punto, donde se imprimió en la terminal "Hola, Mundo" o en mi caso "Hello, world!"

## Análisis
Es sumamente confuso, pero no es imposible entender este lenguaje.

## Conclusiones
Es sumamente difícil de adaptarse a este lenguaje de bajo nivel, ya que no es algo similar a los lenguajes de alto nivel
derivados del lenguaje `C`, que hemos utilizado, pero creo que se puede llegar al punto de entenderlo almenos decentemente.

## Referencias
Burn, I. (2022, 17 mayo). Ensamblador NASM: qué es y cómo utilizar en Linux y Windows. https://es.ccm.net/ordenadores/programacion/2206-compilar-un-programa-ensamblador-con-nasm/

Garai, J. (2011, 15 septiembre). Instalar las Build Essential en Ubuntu. nireleku. https://www.nireleku.com/2011/09/instalar-las-build-essential-en-ubuntu/

BraisJorge. (2016, 3 noviembre). Ubuntu para Principiantes | El Terminal. YouTube. https://www.youtube.com/watch?v=3JDNfx8t9kA
