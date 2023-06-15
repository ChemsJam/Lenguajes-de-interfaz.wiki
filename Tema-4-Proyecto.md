# Convertir de metros a pies

## Resumen
El código proporcionado es un programa en lenguaje ensamblador que convierte una cantidad ingresada en metros a su equivalente en pies. El programa solicita al usuario que ingrese la cantidad en metros, realiza la conversión y muestra el resultado en pies.

## Introducción
El programa está diseñado para realizar una conversión simple de unidades de medida, específicamente de metros a pies. El usuario ingresa una cantidad en metros y el programa realiza el cálculo necesario para convertir esa cantidad a pies. Luego muestra el resultado al usuario.

## Metodología
![Captura de pantalla de 2023-06-14 22-49-09](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/a0bace16-defc-4ca3-8dea-cf141a23439b)

   * El programa comienza definiendo las secciones .data y .bss, donde se almacenan los datos estáticos y las variables sin inicializar, respectivamente.
   * La sección .data contiene las cadenas de texto que se utilizarán para imprimir mensajes al usuario.
   * La sección .bss reserva espacio en memoria para las variables meters y feet, que se utilizarán para almacenar los valores ingresados y convertidos, respectivamente.
   * El programa entra en la sección .text, que contiene el código principal.
   * Se declara _start como el punto de entrada global del programa.
   * Se utiliza la función de interrupción del sistema operativo (int 0x80) para imprimir el mensaje de solicitud de cantidad en metros.
   * Se utiliza la función de interrupción del sistema operativo para leer la cantidad ingresada en metros y almacenarla en la variable meters.
   * Se carga el valor de meters en el registro eax y se multiplica por el factor de conversión de metros a pies (32808).
   * El resultado de la multiplicación se almacena en la variable feet.
   * Se utiliza la función de interrupción del sistema operativo para imprimir el mensaje de resultado.
   * Se utiliza la función de interrupción del sistema operativo para imprimir el valor convertido en pies almacenado en la variable feet.
   * El programa finaliza llamando a la función de interrupción del sistema operativo para salir.

## Resultados
![Captura de pantalla de 2023-06-14 22-49-09](https://github.com/ChemsJam/Lenguajes-de-interfaz/assets/111895521/a0bace16-defc-4ca3-8dea-cf141a23439b)

## Análisis
Como podemos observar, los resultados no son los esperados, ya que se imprime sin problema alguno la cadena de texto, para posteriormente 
ingresar la cantidad de metros, sin embargo, no se imprime el valor deseado.

## Conclusión
No se a logrado llegar al objetivo del proyecto, por mas que se hizo el intento, si embargo, hasta donde se analizo, el programa cumplio con la lógica de transformar metros a pies. 