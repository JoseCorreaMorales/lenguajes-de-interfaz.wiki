<details>
  <summary>Practica 1 - Programa "Hola Mundo" en ensamblador.</summary>

## Resumen
---
En términos generales se pretende adentrarse mas al tema analizando un código predefinido, es este sentido el fin es profundiza mas en los temas, esto  mediante una análisis mas profundo que se realizara paso a paso y línea por línea de un código relativamente corto

## Objetivo 
---
 Comprender el funcionamiento del lenguaje ensamblador haciendo *zoom* a cada una de las instrucciones para reforzar el conocimiento teórico

## Introducción 
---
El objetivo del programa es imprimir en pantalla la cadena "Hola mundo", y lo logra a través de la llamada al sistema "write" que se encuentra en la librería estándar del sistema operativo

El código es relativamente corto y fácil de entender, lo que lo convierte en un buen punto para empezar a entender el lenguaje ensamblador

## Metodología
---
A continuación una explicación detallada del siguiente código en ensamblador haciendo zoom a cada una de sus líneas


``` COMMAND
section .data
    msg db 'Hola mundo', 0

section .text
    global _start

_start:
    mov eax, 4 ; código de función para "write"
    mov ebx, 1  ; descriptor de archivo para la salida estándar
    mov ecx, msg
    mov edx, 13
    int 0x80

    mov eax, 1
    xor ebx, ebx
    int 0x80
``` 

## 1. Sección, almacenamiento del mensaje y byte nulo
``` 
section .data
    msg db 'Hola mundo', 0
``` 

En términos generales se define una sección de datos y se crea una variable llamada *msg*, que contiene una cadena de texto de 'Hola mundo' y un byte nulo

Pero yendo mas a fondo tenemos  tres partes esenciales:
1. Una sección
2. Definición de variable 
3. Byte nulo

### 1.1 La sección
En lenguaje ensamblador, las secciones son áreas del código fuente que se utilizan para separar y organizar diferentes tipos de información y código

Algunas secciones comunes son:

Sección | Descripción  |
|:--- | --- | 
**Sección de datos**| Esta sección se utiliza para declarar y definir las variables y constantes utilizadas en el programa|
**Sección de código:**| Esta sección contiene el código ejecutable del programa.|
**Sección de inicio:** |Esta sección contiene el código que se ejecuta al inicio del programa.|
**Sección de texto:**| Esta sección contiene el código que no se puede modificar durante la ejecución del programa|

Es por ello se utiliza una **sección de datos**


Cada sección tiene su propio propósito y sintaxis en el lenguaje ensamblador, y la organización adecuada de estas secciones puede hacer que el código sea más legible y fácil de mantener.

### 1.2 Definición de una variable
En ensamblador, las variables se definen utilizando una directiva de asignación de memoria que reserva un espacio en la memoria para almacenar el valor de la variable.

El el condigo en cuestión se usa la directiva ``` db```  para reservar un byte de memoria para la variable ```msg.``` El valor ``` Hola mundo``` se asigna a esa posición de memoria.

### 1.3 Byle nulo 
Un byte nulo en ensamblador, también conocido como byte de terminación nulo o byte null, es un byte que tiene un valor de cero (0x00 en hexadecimal). en este caso a presencia de un byte nulo indica el final de la cadena o estructura de datos en este caso del mensaje ``` Hola mundo```.

## 2. Sección de texto y el punto de inicio 
```
section .text
    global_start
```
Aquí se define una sección de texto y se declara una etiqueta global _start que funciona como el método ``` `Main` ``` de Java, por ejemplo

### 2.1 La seccion de texto
La sección de texto en lenguaje ensamblador es una sección que contiene el código ejecutable del programa. Esta sección es la más importante del codigo, ya que contiene las instrucciones que se ejecutan primero en el programa

### 2.2 punto de inicio o ``` global_start```
``` global_start``` una etiqueta que se usa para indicar el punto de inicio del programa

Mirando mas de cerca tenemos la conbinacion de dos directivas ```global ``` y ``` start```

#### 2.2.1 La etiqueta ``` start```

Se utiliza la etiqueta ``` start``` para definir de manera mas puntual donde se quiere que comience el programa, aunque realmente sino se define esta etiqueta el punto de inicio será el predeterminado

#### 2.2.2 La etiqueta ``` global```
La etiqueta ``` global``` funciona como complemento  a la de ``` start``` pues en combinación nos aseguramos de que el programa sea visible desde fuera del archivo objeto y se pueda utilizar para vincular el programa con algunos otros módulos o bibliotecas externas.


## 3. Inicio, llamada al sistema, escritura en consola, dirección de la cadena, longitud de la cadena e interrupción 
```
_start:
    mov eax, 4
    mov abx, 1
    mov ecx, msg
    mov edx 13
    int 0x80
```

### 3.1 _start: 
Esencialmente ``` _start``` es realmente donde se especifica el comienzo del programa

**``` _start``` vs ``` global_start```**: ```"_start"``` se utiliza para indicar el punto de entrada del programa y la instrucción ```"global _start"``` se utiliza para hacer que esta etiqueta sea visible desde otros módulos del programa.

### 3.2 El significado exacto de la instrucción "mov eax, 4" depende del contexto en el que se utiliza.


#### 3.2.1 MOV
La instrucción "mov" es una abreviación de "move" (mover), y su sintaxis general es **"mov destino, origen"**. En este caso, "eax" es el destino y "4" es el origen. 


Es decir, en principio ```"MOV eax, 4 "``` se puede definir como: Mover el valor de 4 al *"lugar"* eax

Sin embargo, es este contexto no tiene sertido, pues no tiene relación alguna con el fin del programa que es simplemente mostrar una cadena 

La respuesta es que ```"MOV eax, 4 "``` en este contexto y en términos simples quiere decir:

```"MOV eax, 4 "``` = Llama a la función ``` `write()` ``` mas no el significado literal de mover el valor de 4 al *"lugar"* eax

Simplemente se esta especificando que se utiliza como parte de la llamada al sistema para imprimir el mensaje "Hola, mundo!" en pantalla. La instrucción carga el valor 4 en el registro EAX, **que es el código de función para la llamada al sistema "write" en sistemas Linux.**

### 3.3 Descriptor de archivo para la salida estándar

De manera idéntica a la lineal anterior ```mov ebx, 1``` es simplemente un código para especificar algo sobre la funcionalidad o formato del programa

En este caso la instrucción ```"mov ebx, 1"``` se utiliza para especificar que el resultado de la llamada al sistema "write" se escribirá en la salida estándar

Es decir, el descriptor de archivo 1 representa la salida estándar, o esa, **el flujo de salida que se muestra en la consola**.

### 3.4 Direccion de la cadena

La línea ```"mov ecx, msg"```se utiliza para mover la dirección del mensaje *"Hola mundo"* a imprimir a la posición de memoria del registro ECX. En otras palabras, esta instrucción **carga la dirección de la cadena "Hola, mundo!" en el registro ECX.**

En resumen La instrucción ```"mov ecx, msg"``` asume que se ha definido una sección de datos (".data") en el programa donde se ha definido la cadena "Hola mundo" utilizando la directiva "db" para reservar una sección de memoria y almacenar la cadena.


### 3.5 Longitud de la cadena
 la línea ```"mov edx, 13"``` se utiliza para mover el tamaño de la cadena "Hola mundo" a imprimir a la posición de memoria del registro EDX. En otras palabras, esta instrucción carga el tamaño de la cadena "Hola, mundo!" en el registro EDX.

 ```"mov edx, 13"``` asume que se ha definido una sección de datos (".data") en el programa donde se ha definido la cadena "Hola mundo" utilizando la directiva "db" para reservar una sección de memoria y almacenar la cadena. El valor 13 en esta línea es **el tamaño de la cadena** "Hola mundo" incluyendo el carácter nulo al final de la cadena.

 ### 3.5.1 Los parámetros de la llamada al sistema Write()

 Hasta este punto los **argumentos** de la llamada al sistema write son los siguientes:

 1. El primer argumento es el descriptor de archivo, que se carga en el registro EAX con el valor 1. Este valor indica que se debe escribir en la salida estándar

 2. El segundo argumento es un puntero que contiene los datos que se van a escribir en el archivo. En este ejemplo, el puntero se carga en el registro EBX con la dirección de memoria de la cadena "Hola mundo"

 3. El tercer argumento es el número de bytes que se van a escribir en el archivo. En este ejemplo, el valor se carga en el registro ECX con el valor 13, que es el número de bytes de la cadena *msg*

 ### 3.6 La interrupción  ```int 0x80 ```

La interrupción "int 0x80" es una llamada al sistema que se utiliza en los sistemas operativos basados en UNIX y Linux para solicitar un servicio del kernel del sistema operativo

La interrupción "int 0x80" puede variar entre diferentes sistemas operativos y arquitecturas de procesador. 

Es resumen interrumpe **La EJECUCION**

## 4. exit(), operación xor y terminación del programa

```
    mov eax, 1
    xor ebx, ebx
    int 0x80
```

### 4.1 exit() 
De las misma manera que ```MOV eax, 4``` hace una llamada al sistema para escribir ```mov eax, 1``` hace una llamada al sistema 
para salir, es decir para salir del programa

###  4.2 Operación XOR
La instrucción xor ebx, ebx se utiliza comúnmente para establecer un registro en cero, ya que **la operación XOR con el mismo valor siempre devuelve cero**. Esta es una forma eficiente de establecer un registro en cero en lenguaje ensamblador

En resumen, la línea ```xor ebx, ebx``` se utiliza en este ejemplo para establecer el valor de retorno en cero, lo que indica que el programa ha finalizado correctamente

### 4.3 Finalización del programa

El términos simples la ultima lineal sirve para interrumpir la ejecución del programa y se realiza la llamada al sistema para salir del programa.

Sin embargo no queda del todo lo siguiente
#### 4.3.1 ¿por que hay dos  ```int 0x80```? 

Resumiendo, en el ejemplo del código se utiliza dos llamadas al sistema ```int 0x80```, una para escribir un mensaje en la salida estándar y otra para finalizar el programa. En cada llamada, se establece un valor diferente en el registro EAX para indicar qué llamada al sistema se va a realizar.


## Resultados
---
Al ejecutar el código, se imprimirá "Hola mundo" en la salida estándar y luego se finalizará el programa.

## Análisis
---
Este código demuestra cómo se pueden utilizar las llamadas al sistema del kernel en un sistema operativo Linix para imprimir texto en la salida estándar.

A través de este ejemplo, se puede apreciar la complejidad y la precisión que se requiere al programar en lenguaje ensamblador.

El código muestra la estructura básica de un programa en ensamblador, con secciones definidas para datos y texto. También se muestra cómo se pueden utilizar las funciones del sistema operativo a través de interrupciones.

También es importante mencionar que existen diferentes sintaxis de ensamblador como la AT&T, HLA o NASM es este caso este ejemplo este hecho con la sintaxis de **Intel**

## Conclusiones 
---
En conclusión, el código presentado es un ejemplo básico de programación en lenguaje ensamblador x86 para sistemas Linux. El programa imprime "Hola mundo" en la consola utilizando la función del sistema operativo write y luego sale del programa.

el aprendizaje obtenido a través de este ejemplo es la comprensión básica de la estructura de un programa en ensamblador, la forma de interactuar con las funciones del sistema operativo a través de interrupciones

## Referencias
---
*Assembly Programming Tutorial. (s. f.). https://www.tutorialspoint.com/assembly_programming/index.htm*


</details>