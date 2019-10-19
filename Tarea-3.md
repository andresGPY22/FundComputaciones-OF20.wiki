### UNIVERSIDAD TECNICA PARTICULAR DE LOJA
### Nombre: Andrés Jiménez
### Fecha: 14-10-2019
### Paralelo: “A”
### Tarea: Investigar los sistemas de numeración: conversión de decimal a binario, conversión de binario a decimal, operaciones por cada punto de los anteriores
# De decimal a binario
Para hacer la conversión de decimal a binario, hay que ir dividiendo el número decimal entre dos y anotar en una columna a la derecha el resto (un 0 si el resultado de la división es par y un 1 si es impar).

La lista de ceros y unos leídos de abajo a arriba es el resultado.

Ejemplo: vamos a pasar a binario 7910
79       1 (impar). Dividimos entre dos:
39       1 (impar). Dividimos entre dos:
19       1 (impar). Dividimos entre dos:
9         1 (impar). Dividimos entre dos:
4         0 (par). Dividimos entre dos:
2         0 (par). Dividimos entre dos:
1        1 (impar).
Por tanto, 7910 = 10011112
 
# De binario a decimal

En sistema decimal, las cifras que componen un número son las cantidades que están multiplicando a las distintas potencias de diez (10, 100, 1000, 10000, etc.)

Por ejemplo, 745 = 7 • 100 + 4 • 10 + 5 • 1
O lo que es lo mismo: 745 = 7 • 102 + 4 • 101 + 5 • 100

En el sistema binario, las cifras que componen el número multiplican a las potencias de dos (1, 2, 4, 8, 16, ….)
         20=1, 21=2, 22=4, 23=8, 24=16, 25=32, 26=64, ...

Por ejemplo, para pasar a binario un número decimal, empezamos por la derecha y vamos multiplicando cada cifra por las sucesivas potencias de 2, avanzando hacia la izquierda:

101102 = 0 • 1 +  1 • 2 + 1 • 4 + 0 • 8 + 1 • 16 =  2 + 4 + 16 = 2210
1102 = 0 • 1 + 1 • 2 + 1 • 4 = 2 + 4 = 610
 
# Operaciones con números binarios
-	## Suma de números Binarios
Las posibles combinaciones al sumar dos bits son
•	0 + 0 = 0
•	0 + 1 = 1
•	1 + 0 = 1
•	1 + 1 = 10
      100110101
    +  11010101
    ———————————
     1000001010
Operamos como en el sistema decimal: comenzamos a sumar desde la derecha, en nuestro ejemplo, 1 + 1 = 10, entonces escribimos 0 en la fila del resultado y llevamos 1 (este "1" se llama  arrastre). A continuación se suma el acarreo a la siguiente columna: 1 + 0 + 0 = 1, y seguimos hasta terminar todas la columnas (exactamente como en decimal).
 
-	## Resta de números binarios
El algoritmo de la resta en binario es el mismo que en el sistema decimal. Pero conviene repasar la operación de restar en decimal para comprender la operación binaria, que es más sencilla. Los términos que intervienen en la resta se llaman minuendo, sustraendo y diferencia.
Las restas básicas 0-0, 1-0 y 1-1 son evidentes:
•	0 - 0 = 0
•	1 - 0 = 1
•	1 - 1 = 0
•	0 - 1 = no cabe o se pide prestado al proximo.
La resta 0 - 1 se resuelve, igual que en el sistema decimal, tomando una unidad prestada de la posición siguiente: 10 - 1 = 1 y me llevo 1, lo que equivale a decir en decimal, 2 - 1 = 1. Esa unidad prestada debe devolverse, sumándola, a la posición siguiente. Veamos algunos ejemplos:
Restamos 17 - 10 = 7 (2=345)          Restamos 217 - 171 = 46 (3=690)
        10001                           11011001    
       -01010                          -10101011
       ——————                          —————————
        01111                           00101110
-	## Producto de números binarios
El algoritmo del producto en binario es igual que en números decimales; aunque se lleva cabo con más sencillez, ya que el 0 multiplicado por cualquier número da 0, y el 1 es el elemento neutro del producto.
Por ejemplo, multipliquemos 10110 por 1001:
        10110       
         1001                    
    —————————          
        10110               
       00000                
      00000                
     10110                
    —————————           
     11000110
-	## División de números binarios
La división en binario es similar a la decimal, la única diferencia es que a la hora de hacer las restas, dentro de la división, estas deben ser realizadas en binario. Por ejemplo, vamos a dividir 100010010 (274) entre 1101 (13):
 100010010 |1101
            ——————
- 0000      010101
———————
 10001
- 1101
———————
  01000
 - 0000
 ———————
   10000
  - 1101
  ———————
    00111
   - 0000
   ———————
     01110
    - 1101
    ———————
     00001
# Ejercicios: 

![](https://raw.githubusercontent.com/andresGPY22/FundComputaciones-OF20/master/Rep%201.png)
![](https://raw.githubusercontent.com/andresGPY22/FundComputaciones-OF20/master/Rep%202.png)










