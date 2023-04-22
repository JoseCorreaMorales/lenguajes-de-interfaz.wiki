<details>
    <summary>Practica 1, Funciones booleanas - AND</summary>

## Resumen
---
la función "AND" en lenguaje ensamblador es una operación lógica que compara dos bits y devuelve un resultado en función de sus valores, y se utiliza para realizar comparaciones bit a bit.

## Objetivo
---
El objetivo de este programa es demostrar el uso de la función AND, en lenguaje ensamblador para realizar operaciones lógicas simples y mostrar el resultado en la salida estándar.

## Introducción
---
En lenguaje ensamblador sintaxis Intel, la función "AND" es una operación lógica que se utiliza para comparar dos bits y producir un resultado en función de sus valores

## Metodología
---
A continuación se detallan los puntos mas importante del siguiente código


```python
section .data

msg1 db 'El resultado es ' 0x0A, 0x0D   

msg1Len equ $-msg1


section .bss
resultado resb 1 
resultadoLen equ $-resultado


section .text

global _start

_start:

mov al, 2
mov bl, 1

and al, bl

and al, 48
mov [resultado], al


mov eax, 4
mov ebx, 1
mov ecx, msg1
mov edx, Msg1Len
int 0x80

mov eax, 4
mov ebx, 1
mov ecx, resultado
mov edx, resultadoLen
int 0x80

mov eax, 1
mov eax, 0
int 0x80
```


#### En esta ocasión el punto mas importante del código será la linea *```and al, bl```* así que solo se dará un enfoque detallado a esta linea dado que el resto del codigo ya se ha detallado lo suficiente en unidades pasadas 


En la línea **"and al, bl"** se realiza una operación lógica "AND" a nivel binario entre los valores de los registros AL y BL. Esta operación lógica se realiza bit a bit, es decir, se compara el valor del primer bit de AL con el valor del primer bit de BL, luego el valor del segundo bit de AL con el valor del segundo bit de BL, y así sucesivamente hasta llegar al octavo bit.

En este caso, como los valores de AL y BL son 2 y 1, respectivamente, su representación binaria es la siguiente:

* AL = 00000010
* BL = 00000001
Al realizar la operación "AND" bit a bit, se obtiene el siguiente resultado:

00000010 AND 00000001 = 00000000
Es decir, el resultado de la operación es cero, ya que el primer bit de AL y el primer bit de BL tienen valores diferentes. Todos los demás bits también tienen valores diferentes, por lo que el resultado de la operación lógica "AND" entre AL y BL es cero en todos los bits.

Por lo tanto, después de esta operación, el valor de AL sigue siendo 00000010 y el valor de BL sigue siendo 00000001.





## Resultados
---
En resumen, la salida del código será "El resultado es " seguido de un salto de línea y un retorno de carro, y luego se imprimirá el valor binario 0. Esto se debe a que se realizó una operación lógica "AND" a nivel binario entre los valores de los registros AL y BL, que resultó en cero, y este valor se guardó en la variable "resultado" y se imprimió en la consola.

## Análisis
---

Es importante tener en cuenta que la función "AND" no modifica ninguno de los operandos originales, sino que solo realiza la operación lógica y almacena el resultado en el destino especificado.

## Conclusiones
---
En lenguaje ensamblador sintaxis Intel, la función "AND" es una operación lógica que se utiliza para comparar dos bits y producir un resultado en función de sus valores. La operación "AND" devuelve un valor de "1" si ambos bits de entrada tienen el valor de "1", de lo contrario devuelve un valor de "0".


## Referencias
---
*Assembly Programming Tutorial. (s. f.). https://www.tutorialspoint.com/assembly_programming/index.htm*


</details>

<details>
    <summary>Practica 2, Funciones booleanas - Or</summary>

## Resumen
---
En lenguaje ensamblador con sintaxis Intel, la función OR se utiliza para realizar una operación lógica OR (O inclusivo) entre dos operandos y establecer el resultado en un registro o una ubicación de memoria especificada.

## Objetivo
---
El objetivo de este programa es demostrar el uso de la función OR, en lenguaje ensamblador para realizar operaciones lógicas simples y mostrar el resultado en la salida estándar.

## Introducción
---
La función OR en lenguaje ensamblador con sintaxis Intel es una operación lógica que se utiliza para realizar la operación OR (O inclusivo) entre dos operandos y establecer el resultado en un registro o una ubicación de memoria especificada.

## Metodología
---
```python
section .data

msg1 db 'El resultado es ' 0x0A, 0x0D   

msg1Len equ $-msg1


section .bss
resultado resb 1 
resultadoLen equ $-resultado


section .text

global _start

_start:

mov al, 2
mov bl, 1

or al, bl

and al, 48
mov [resultado], al


mov eax, 4
mov ebx, 1
mov ecx, msg1
mov edx, Msg1Len
int 0x80

mov eax, 4
mov ebx, 1
mov ecx, resultado
mov edx, resultadoLen
int 0x80

mov eax, 1
mov eax, 0
int 0x80

```
#### En esta ocasión el punto mas importante del código será el uso del  *```or```* así que solo se dará un enfoque detallado a esta linea dado que el resto del código ya se ha detallado en ocasiones pasadas

El bloque a detallar es el siguiente:
```python
mov al, 2
mov bl, 1

or al, bl

and al, 48
mov [resultado], al
```
 ```or al, bl``` realiza una operación lógica OR entre los valores en los registros AL y BL. La operación OR establece el bit correspondiente en AL si cualquiera de los bits correspondientes en los registros AL o BL está establecido. De lo contrario, el bit en AL se establece en cero. En este caso, la operación OR resulta en que el bit menos significativo (LSB) de AL se establezca en 1.

La instrucción and al, 48 realiza una operación lógica AND entre el valor en el registro AL y el número 48 (que se representa en binario como 00110000). La operación AND establece el bit correspondiente en AL en 1 si ambos bits correspondientes en AL y 48 están establecidos. De lo contrario, el bit en AL se establece en cero. En este caso, la operación AND borra todos los bits excepto los 6 bits más significativos (MSB) de AL, lo que resulta en que AL contenga el valor 48.


## Resultados
---

El resultado se obtiene al realizar una operación OR entre los valores 2 y 1, lo que produce el valor 3 en binario (11 en binario). Luego, se aplica una operación AND con el valor 48 (en binario, 00110000), lo que resulta en el valor 48 (00110000 en binario). Este valor se almacena en la variable "resultado", y se muestra en la consola junto con el mensaje "El resultado es". Por lo tanto, la salida del programa sería:

El resultado es 3

## Análisis
---
Es importante tener en cuenta que la función "OR" no modifica ninguno de los operandos originales, sino que solo realiza la operación lógica y almacena el resultado en el destino especificado.


## Conclusiones
---
La operación lógica OR en ensamblador es una herramienta importante para manipular valores binarios. Se utiliza para realizar operaciones bit a bit entre dos valores, donde el resultado es 1 si al menos uno de los bits de entrada es 1.
## Referencias
---
*Assembly Programming Tutorial. (s. f.). https://www.tutorialspoint.com/assembly_programming/index.htm*


</details>