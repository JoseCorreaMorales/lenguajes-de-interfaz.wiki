## 2.1 Ensamblador (y ligador) a utilizar
El ensamblador es un lenguaje de bajo nivel que se utiliza para escribir programas que se ejecutan directamente en el hardware de la computadora. En este lenguaje, se escriben las instrucciones en un formato que la CPU pueda entender. El ensamblador es una herramienta poderosa que le permite al programador tener un control total sobre la computadora, lo que puede ser útil para tareas de bajo nivel, como la programación de controladores de dispositivos.

Para escribir programas en ensamblador, se necesita un ensamblador y un ligador. El ensamblador es un programa que traduce el código fuente escrito en ensamblador en código máquina. El ligador, por su parte, se encarga de combinar diferentes archivos de código objeto en un solo archivo ejecutable.

Uno de los ensambladores más populares es NASM (Netwide Assembler), que es un ensamblador gratuito y de código abierto disponible en varios sistemas operativos, incluidos Windows, Linux y macOS. NASM es muy flexible y admite diferentes formatos de salida, lo que lo hace adecuado para diferentes sistemas operativos y arquitecturas de CPU.

## 2.2 Ciclos numéricos 

Los ciclos numéricos, también conocidos como bucles, son una técnica común en programación para repetir un conjunto de instrucciones varias veces. En ensamblador, se pueden utilizar ciclos numéricos para repetir un conjunto de instrucciones mientras se cumpla una condición específica.

En ensamblador, existen diferentes tipos de ciclos numéricos, como el ciclo FOR y el ciclo WHILE. En el ciclo FOR, se define un contador y se establece un límite superior. El ciclo se repetirá hasta que el contador alcance el límite superior. En el ciclo WHILE, se evalúa una condición y el ciclo se repite hasta que la condición deje de ser verdadera.

Para implementar un ciclo en ensamblador, se utilizan las instrucciones de salto condicional, como JNZ (Jump if Not Zero) o JE (Jump if Equal). Estas instrucciones permiten saltar a una etiqueta específica si se cumple una condición determinada.

### Tipos
En ensamblador con sintaxis Intel, existen diferentes tipos de ciclos numéricos, los cuales se pueden implementar utilizando instrucciones de salto condicional y contadores.

A continuación, se describen los tipos de ciclos numéricos más comunes en ensamblador con sintaxis Intel:

#### Ciclo FOR
 Este ciclo se utiliza para repetir un conjunto de instrucciones un número determinado de veces. En la sintaxis Intel, el ciclo FOR se implementa utilizando la instrucción "loop", que repite el conjunto de instrucciones hasta que un contador específico (almacenado en el registro ECX) llega a cero.
La sintaxis básica de un ciclo FOR en ensamblador con sintaxis Intel es la siguiente:

```
mov ecx, limite
for_loop:
; conjunto de instrucciones a repetir
loop for_loop
```
En este ejemplo, "limite" es una constante o variable que establece el número de veces que se debe repetir el conjunto de instrucciones. La etiqueta "for_loop" se utiliza para marcar el inicio del ciclo.

#### Ciclo WHILE 
Este ciclo se utiliza para repetir un conjunto de instrucciones mientras una condición específica sea verdadera. En la sintaxis Intel, el ciclo WHILE se implementa utilizando instrucciones de salto condicional, como "jmp", "je", "jne", "jg", "jl", entre otras.
La sintaxis básica de un ciclo WHILE en ensamblador con sintaxis Intel es la siguiente:

```
while_loop:
; conjunto de instrucciones a repetir
jmp while_loop
```

En este ejemplo, "while_loop" es una etiqueta que se utiliza para marcar el inicio del ciclo. La instrucción "jmp" salta de nuevo al inicio del ciclo mientras la condición no se cumpla.

#### Ciclo DO-WHILE
 Este ciclo se utiliza para repetir un conjunto de instrucciones al menos una vez, y luego repetirlo mientras una condición específica sea verdadera. En la sintaxis Intel, el ciclo DO-WHILE se implementa utilizando instrucciones de salto condicional, como "jmp", "je", "jne", "jg", "jl", entre otras.
La sintaxis básica de un ciclo DO-WHILE en ensamblador con sintaxis Intel es la siguiente:


```
do_while_loop:
; conjunto de instrucciones a repetir
jmp condicion
while_loop:
; conjunto de instrucciones a repetir
condicion:
; condición a evaluar
jnz while_loop
```
En este ejemplo, "do_while_loop" es una etiqueta que se utiliza para marcar el inicio del ciclo. El conjunto de instrucciones se repite al menos una vez antes de evaluar la condición. La etiqueta "while_loop" se utiliza para marcar el inicio del ciclo mientras la condición sea verdadera. La instrucción "jnz" salta al inicio del ciclo mientras la condición sea verdadera.


## 2.3 Captura básica de cadenas
La captura de cadenas en ensamblador se refiere a la operación de leer una serie de caracteres desde la entrada del usuario, almacenarlos en memoria y luego procesarlos. Es un proceso importante en la programación de sistemas ya que se utiliza para leer la entrada del usuario y procesarla según los requisitos del programa.

En ensamblador, la captura de cadenas se puede realizar utilizando las llamadas al sistema (syscalls) proporcionadas por el kernel del sistema operativo. Estas llamadas al sistema permiten al programa interactuar con el sistema operativo y realizar tareas como la lectura de la entrada del usuario y la escritura en la salida estándar.

La captura de cadenas se realiza en dos pasos: primero se reserva espacio de memoria para almacenar la cadena capturada y luego se utiliza una llamada al sistema para leer la entrada del usuario y almacenarla en la memoria reservada.

##### ```a continuación las partes esenciales (no todo el programa completo), para el proceso de captura de cadenas)```
```python
section .data
    mensaje db 'Ingrese una cadena: '
    cadena db 100, 0

    ; Leer entrada del usuario
    mov eax, 3
    mov ebx, 0
    mov ecx, cadena
    mov edx, 100
    int 0x80

    ; Imprimir la cadena capturada
    mov eax, 4
    mov ebx, 1
    mov ecx, cadena
    int 0x80

```

## 2.4 Comprobación y prueba
En ensamblador, la comprobación y prueba (check and test) se refieren a las operaciones que se realizan para verificar si un valor cumple ciertas condiciones o para comprobar el estado de una bandera o registro.

La comprobación se utiliza comúnmente en estructuras de control de flujo, como condicionales y bucles, para verificar si se cumple una condición y decidir qué acción tomar en consecuencia. Por ejemplo, en un condicional, se puede verificar si un valor es igual a cero antes de tomar una decisión.

La prueba se utiliza para comprobar el estado de una bandera o registro, como el registro de estado de la CPU (EFLAGS) en x86. Las pruebas suelen realizarse después de una operación aritmética o lógica para comprobar si se ha establecido una bandera determinada. Por ejemplo, después de realizar una operación de suma, se puede comprobar si el resultado es cero o si se ha producido un acarreo.

Las instrucciones más comunes utilizadas para la comprobación y prueba son las siguientes:

**CMP**: compara dos valores y establece las banderas en función del resultado de la comparación.

**TEST**: realiza una operación lógica AND entre dos valores y establece las banderas en función del resultado.

**Jcc**: instrucciones de salto condicional que permiten al programa saltar a diferentes ubicaciones en función del estado de las banderas.

##### ``` Ejemplo```

```python
section .data
    valor db 5

section .text
    global _start

_start:
    ; Comprobar si el valor es cero
    cmp byte [valor], 0
    je valor_es_cero

    ; Si el valor no es cero, imprimir un mensaje
    mov eax, 4
    mov ebx, 1
    mov ecx, mensaje_no_es_cero
    mov edx, 18
    int 0x80

    ; Finalizar el programa
    mov eax, 1
    xor ebx, ebx
    int 0x80

valor_es_cero:
    ; Si el valor es cero, imprimir un mensaje
    mov eax, 4
    mov ebx, 1
    mov ecx, mensaje_es_cero
    mov edx, 16
    int 0x80

    ; Finalizar el programa
    mov eax, 1
    xor ebx, ebx
    int 0x80

section .data
    mensaje_es_cero db 'El valor es cero', 0
    mensaje_no_es_cero db 'El valor no es cero', 0
```


## 2.5 Saltos

En lenguaje ensamblador, los saltos son una herramienta importante para controlar el flujo del programa. Los saltos permiten que el programa pueda realizar diferentes acciones según una condición o realizar una iteración en un ciclo.

Los saltos son instrucciones que permiten transferir el control del programa a una dirección específica en la memoria del equipo. En lenguaje ensamblador, se utilizan etiquetas para indicar las direcciones de memoria a las que se desea saltar.

Existen varios tipos de saltos en ensamblador, entre ellos están:

**JMP**: salto incondicional que siempre se ejecuta. Se utiliza para transferir el control del programa a otra parte del código sin importar el resultado de una comparación o prueba.

**JZ o JE**: salto si cero o salto si igual. Se utiliza para saltar a una dirección de memoria específica si el valor de un registro es cero o si dos registros son iguales.

**JNZ o JNE**: salto si no cero o salto si **no** igual. Se utiliza para saltar a una dirección de memoria específica si el valor de un registro no es cero o si dos registros no son iguales.

**JA, JAE, JB, JBE**: saltos si por encima, por encima o igual, por debajo, por debajo o igual. Estos saltos se utilizan para comparar valores numéricos en registros y saltar a una dirección de memoria específica según el resultado de la comparación.

**LOOP**: salto utilizado para realizar una iteración en un ciclo. Este salto decrementa el valor de un registro contador y salta a una dirección de memoria específica hasta que el valor del contador sea cero.
```
section .data
    valor1 dd 10
    valor2 dd 20

section .bss
    resultado resd 1

section .text
    global _start

_start:
    ; Almacenar los valores en la pila
    PUSH DWORD [valor1]
    PUSH DWORD [valor2]

    ; Sumar los dos valores
    POP EBX
    POP EAX
    ADD EAX, EBX

    ; Almacenar el resultado en la variable "resultado"
    MOV DWORD [resultado], EAX

    ; Salir del programa
    MOV EAX, 1
    XOR EBX, EBX
    INT 0x80
```