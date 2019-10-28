# Universidad Técnica Particular de Loja
# Nombre: Andres Jimenez
# Paralelo: "A"
# Fecha: 27-10-2019
# Tema: Primitivas Algorítmicas
## 3.7 Calculo del Área de un triangulo
### Inicio
### //Declaración de Variables
base,altura,area,d[0-n]
### //Inicialización de variables
base<-0,altura<-area<-0
### //Entrada de datos
<<"Ingrese el valor de la base"
>>base
<<"Ingrese el valor de la altura"
>>altura
### //Proceso
area<-base*altura/2
//Salida de datos
<<"El area de triangulo es" +area
### Fin
<html>
	<head>
		<title>Prueba de Escritorio HTML5</title>
		<meta charset="utf-8">
		<meta name="author" content="">
		<meta name="description" content="Ejercicios prácticos HTML5">
		<meta name="keywords" content="Ejercicios, Soluciones, Prácticas, HTML5">
	</head>
	<body>
		<table border="1">
		<caption>Prueba de escritorio</caption>
		<tr>
			<th>Base</th>
			<th>Altura</th>
                        <th>Area</th>
		</tr>
		<tr>
			<td>10</td>
			<td>15</td>
                        <td>75</td>
		</tr>
		</table>
	</body>
</html>

## 3.8 Calculo del volumen de un cono
### Inicio
### //Declaración de variables
radio,pi,l,d[0-n]
### //Inicialización de variables
radio<-0 ,pi<-3.1416 ,l<-0
### //Entrada de datos
<<"Ingrese la varible de radio"
>>radio
<<"Ingrese la variable de pi"
>>pi
### //Proceso
l<-2*pi*r
### //Salida de datos
<<"La longitud de la circunferencia es igual a" +l
### Fin
<html>
	<head>
		<title>Prueba de Escritorio HTML5</title>
		<meta charset="utf-8">
		<meta name="author" content="">
		<meta name="description" content="Ejercicios prácticos HTML5">
		<meta name="keywords" content="Ejercicios, Soluciones, Prácticas, HTML5">
	</head>
	<body>
		<table border="1">
		<caption>Prueba de escritorio</caption>
		<tr>
			<th>Radio</th>
			<th>Pi</th>
                        <th>L</th>
		</tr>
		<tr>
			<td>2</td>
			<td>3.1416</td>
                        <td>12.5664</td>
		</tr>
		</table>
	</body>
</html>

## 3.9 Calculo del volumen de un cono
### //Declaración de variables
gene,r,pi,h,v,d[0-n]
### //Inicialización de variables
gene<-0,r<-0,pi<-3.1416,h<-0,v<-0
### //Entrada de datos
<<"Ingresar la variable de la generatriz"
>>gene
<<"Ingresar la variable de radio"
>>r
<<"Ingrese la variable de Pi"
>>pi
### //Proceso
h<-√(g+g-r+r)
v<-(pi*r*r*h)
### //Salida de datos
<<"El volumen del cono es" +v
### Fin
<html>
	<head>
		<title>Prueba de Escritorio HTML5</title>
		<meta charset="utf-8">
		<meta name="author" content="">
		<meta name="description" content="Ejercicios prácticos HTML5">
		<meta name="keywords" content="Ejercicios, Soluciones, Prácticas, HTML5">
	</head>
	<body>
		<table border="1">
		<caption>Prueba de escritorio</caption>
		<tr>
			<th>Generatriz</th>
			<th>Radio</th>
                        <th>Pi</th>
                        <th>H</th>
                        <th>V</th>
		</tr>
		<tr>
			<td>5</td>
			<td>3</td>
                        <td>3.1416</td>
                        <td>4</td>
                        <td>37.6992</td>
		</tr>
		</table>
	</body>
</html>

## 3.10 Número total de conexiones entre los servidores de una red
### //Declaración de variables
n,c,i[0-n]
### //Inicialización de variables
n<-0,c<-0
### //Entrada de datos
<<"Ingresar la variable de n"
>>n
<<"Ingresar la variable de c"
>>c
### //Proceso
c<-n*(n-1)/2
### //Salida de datos
<<"Para una cantidad de servidores n es" +n
<<"Existen un numero total de conexiones c es" +c
### Fin
<html>
	<head>
		<title>Prueba de Escritorio HTML5</title>
		<meta charset="utf-8">
		<meta name="author" content="">
		<meta name="description" content="Ejercicios prácticos HTML5">
		<meta name="keywords" content="Ejercicios, Soluciones, Prácticas, HTML5">
	</head>
	<body>
		<table border="1">
		<caption>Prueba de escritorio</caption>
		<tr>
			<th>n</th>
			<th>c</th>
                        <th>c<-n</th>
		</tr>
		<tr>
			<td>23</td>
			<td>13</td>
                        <td>11</td>
		</tr>
		</table>
	</body>
</html>

## 3.11 Calculo de número de metros cúbicos contaminados por una pila
### Inicio
### //Declaración de variables
n,mcc,d[0-n]
### //Inicialización de variables
n<-0,mcc<-0
### //Entrada de datos
<<"Ingresar la variable de n"
>>n
### //Proceso
mcc<-4*175*n
### //Salida de datos
<<"Una ciudad con un número de n es" +n
<<"Contaminación mcc es" +mcc
### Fin

<html>
	<head>
		<title>Prueba de Escritorio HTML5</title>
		<meta charset="utf-8">
		<meta name="author" content="">
		<meta name="description" content="Ejercicios prácticos HTML5">
		<meta name="keywords" content="Ejercicios, Soluciones, Prácticas, HTML5">
	</head>
	<body>
		<table border="1">
		<caption>Prueba de escritorio</caption>
		<tr>
			<th>n</th>
			<th>mcc</th>
		</tr>
		<tr>
			<td>233</td>
			<td>163.100.00</td>
		</tr>
		</table>
	</body>
</html>

## 3.12 Calculo de la resistencia total de un circuito en paralelo
### Inicio
### //Declaración de variables
r1,r2,rt,d[0-n]
### //Inicialización de variables
r1<-0,r2<-0,rt<-0
### //Entrada de datos
<<"Ingresar la variable de r1"
>>r1
<<"Ingresar la variable de r2"
>>r2
### //Proceso
rt<-1/((1/r1)+(1/r2))
### //Salida de datos
<<"Para un circuito con dos resistieres es" +r1,+r2
<<"Conectado en paralelo, la resistencia total rt es igual a" +rt
### Fin
<html>
	<head>
		<title>Prueba de Escritorio HTML5</title>
		<meta charset="utf-8">
		<meta name="author" content="">
		<meta name="description" content="Ejercicios prácticos HTML5">
		<meta name="keywords" content="Ejercicios, Soluciones, Prácticas, HTML5">
	</head>
	<body>
		<table border="1">
		<caption>Prueba de escritorio</caption>
		<tr>
			<th>r1</th>
			<th>r2</th>
                        <th>rt</th>
		</tr>
		<tr>
			<td>13</td>
			<td>3</td>
                        <td>2.4375</td>
		</tr>
		</table>
	</body>
</html>

## 3.13 Área del trapecio circular
### Inicio
### //Declaración de variables
rma,rme,g,pi,a,d[0-n]
### //Inicialización de variables
rma<-0,rme<-0,g<-0,pi<-3.1416,a<-0
### //Entrada de datos
<<"Ingresar la variable Radio mayor"
>>rma
<<"Ingresar la variable Radio menor"
>>rme
<<"Ingresar la variable de Pi"
>>pi
<<"Ingresar la variable amplitud en grados"
<<g
### //Proceso
a<-(pi*(rma*rma-rme*rme)g)/360
### //Salida de datos
<<"Para un trapecio de radio mayor y radio menor es igual a" +rma,+rme
<<"Si el trapecio tiene una amplitud en grados de" +g
<<"El área del trapecio circular en igual a" +a
### Fin
<html>
	<head>
		<title>Prueba de Escritorio HTML5</title>
		<meta charset="utf-8">
		<meta name="author" content="">
		<meta name="description" content="Ejercicios prácticos HTML5">
		<meta name="keywords" content="Ejercicios, Soluciones, Prácticas, HTML5">
	</head>
	<body>
		<table border="1">
		<caption>Prueba de escritorio</caption>
		<tr>
			<th>rma</th>
			<th>rme</th>
                        <th>pi</th>
                        <th>g</th>
                        <th>A</th>
		</tr>
		<tr>
			<td>7</td>
			<td>6</td>
                        <td>3.1416</td>
                        <td>20</td>
                        <td>2.2677</td>
		</tr>
		</table>
	</body>
</html>

## 3.14 Área del trapecio circular
### Inicio
### //Declaración de variables
c,k,t,vp,d[0-n]
### //Incialización de variables
c<-0,k<-0,t<-0,vp<-0
### //Entrada de datos
<<"Ingresar la variable del capital c"
>>c
<<"Ingresar la variable del capital invertido"
>>k
### //Proceso
vp<-c/(1+t)*k
//Salida de datos
<<"El valor presente de la inversión es" +vp
### Fin
<html>
	<head>
		<title>Prueba de Escritorio HTML5</title>
		<meta charset="utf-8">
		<meta name="author" content="">
		<meta name="description" content="Ejercicios prácticos HTML5">
		<meta name="keywords" content="Ejercicios, Soluciones, Prácticas, HTML5">
	</head>
	<body>
		<table border="1">
		<caption>Prueba de escritorio</caption>
		<tr>
			<th>C</th>
			<th>K</th>
                        <th>t</th>
                        <th>VP</th>
		</tr>
		<tr>
			<td>5</td>
			<td>9</td>
                        <td>2</td>
                        <td>8.33</td>
		</tr>
		</table>
	</body>
</html>

## 3.15 Método de ciframiento de Caesar
### Inicio
### //Declaración de variables
d,n,c,d[0-n]
### //Incialización de variables
d<-0,n<-0,c<-0
### //Entrada de datos
<<"Ingresar el digito de d"
>>d
<<"Ingresar el digito de n"
>>n
### //Proceso
c<-(d+n)mod10
### //Salida de datos
<<"El digito de entrada es" +d
<<"Cifrado con el método del Caesar con un desplazamiento es" +d
<<"El digito cifrado es igual a" +c
### Fin