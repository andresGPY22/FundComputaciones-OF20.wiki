## Ejercicio 1:
Se desea realizar una miniespecificación que escriba los nombres de los días de la semana en función del valor de una variable DIA introducida por teclado.

Inicio

//Declaración de variables

dia,i[0-n]

dia1,dia2,dia3,dia4,dia5,dia6,dia7,x[(A-Z),(a-z)]

//Inicializacion de variables

dia<-0, dia1<-0, dia2<-0 ,dia3<-0, dia4<-0, dia5<-0, dia6<-0, dia7<-0

//Entrada de datos

<<”Dias de la semana”

<<”Opción 1: Lunes”

<<”Opción 2: Martes”

<<”Opción 3: Miércoles”

<<”Opción 4: Jueves”

<<”Opción 5: Viernes”

<<”Opción 6: Sábado”

<<”Opción 7: Domingo”

<<”Ingrese la opción del día que decé”

>>dia

Dependiendo_De (dia) haga

Opción 1

dia1<- Lunes


<<”El día que eligió es: “, +dia1

Fin

Opción 2

Dia2<-Martes

<<”El día que eligió es: “, +dia2

Fin 

Opción 3

Dia3<-Miércoles

<<”El día que eligió es: “, +dia3

Fin 

Opción 4

Dia<-Jueves 

<<”El día que eligió es: “, +dia4
Fin

Dia5<- Viernes

<<”El día que eligió es: “, +dia5

Fin 

Opción 6

Dia6<-Sabado

<<”El día que eligió es: “, +dia6
Fin

Opción 7

Dia7<-Domingo

<<”El día que eligió es: “, +dia7

Fin

FinDepende_De

Fin
## Prueba de Escritorio
![](https://raw.githubusercontent.com/andresGPY22/FundComputaciones-OF20/master/Laboratorio%2011/1.png)

## Ejercicio 2:
Realice una miniespecificación que permitan determinar qué paquete se puede comprar una persona con el dinero que recibirá en diciembre, considerando lo siguiente:

Paquete A. Si recibe $50,000 o más se comprará una televisión, un modular, tres pares de zapatos, cinco camisas y cinco pantalones.

Paquete B. Si recibe menos de $50,000 pero más (o igual) de $20,000, se comprará una grabadora, tres pares de zapatos, cinco camisas y cinco pantalones.

Paquete C. Si recibe menos de $20,000 pero más (o igual) de $10,000, se comprará dos pares de zapatos, tres camisas y tres pantalones.

Paquete D. Si recibe menos de $10,000, se tendrá que conformar con un par de zapatos, dos camisas y dos pantalones.

Inicio

//Declaración de variables

paqueteA, paqueteB, paqueteC, paqueteD, d,i[0-n]

//Inicialización de variables

paqueteA<-0

paqueteB<-0

paqueteC<-0

paqueteD<-0

//Entrada de Datos

<<”Ingrese la cantidad de dinero que recibirá en Diciembre”

>>d

//Proceso

Depende_De (d ) hacer

Opcion1:

 paqueteA <-(d >= 50000)
 
<<” Podrá adquirir el Paquete A que consta de una televisión, un modular, tres pares de zapatos, cinco camisas y cinco pantalones.”

Opcion2:

paqueteB <-( (d>=20000)&(d<50000))


<<” Podrá adquirir el paquete B que consta de una grabadora, tres pares de zapatos, cinco camisas y cinco pantalones.”

Opcion3:

 paqueteC <-( (d>=10000)&(d<20000))

 << "Podrá adquirir el paquete C que consta de dos pares de zapatos, tres camisas y tres pantalones."

Opcion4:

PaqueteD <-(d <10000) 

 <<” Podrá adquirir el Paquete D que consta de un par de zapatos, dos camisas y dos pantalones.

 FinDepende_De

Fin

## Prueba de Escritorio
![](https://raw.githubusercontent.com/andresGPY22/FundComputaciones-OF20/master/Laboratorio%2011/2.png)
