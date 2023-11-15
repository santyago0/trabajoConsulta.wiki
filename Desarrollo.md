# CREACIÓN DE  LA FUNCIÓN ``integracion()``
La siguiente función llamada ``integracion()`` trabaja con el método **Simpson 1/3**, para 
resolver integrales definidas; y tiene la siguiente estructura:
```scala
def integracion(f: Double => Double, a: Int, b: Int): Double =
  val x = (a + b)/2
  (b - a)*((f(a) + (4 * f(x)) + f(b))/6)
```
Analizando la función podemos ver que esta recibe 3 parámetros, de los cuales 1 de estos
es otra **función**; los otros 2 son **enteros**, que dentro de la integral son los
límites de integración. 

La función que está en los parámetros recibe un **real** y devuelve un **real**, 
``f: Double => Double`` esto quiere decir que la función que reciba como parámetro nuestra
función ``integracion()`` tiene que cumplir con esa estructura; recibir un 
**real** y devolver un **real**, por ejemplo: ``def f(x: Double): Double``.

Dentro del cuerpo de la función, se declara un valor ``val x``, que se calcula con los
parámetros de tipo **entero** que recibe la función; el tipo de dato no está definido
para que **Scala** le de el tipo de dato cuando se ejecute. Y también está la fórmula que
nos ayuda a calcular el valor para la integral definida,
$(b - a) \frac{f(a) + 4 f(\bar{x}) + f(b)}{6}$,
la cual dentro de la función está declarada de la siguiente forma:
``(b - a)*((f(a) + (4 * f(x)) + f(b))/6)``

Sabiendo que la función que recibe como parámetro devuelve un **real**, y dentro de la
función se realizan cálculos con esta función, lo más lógico sería que nuestra función
``integracion()`` devuelva un **real** también, de esta manera se evita cualquier error
a la hora de ejecutar el código.


# APROXIMACIÓN DEL VALOR DE INTEGRALES DEFINIDAS
Para realizar la aproximación del valor, a nuestra función ``integracion()`` le debemos
pasar una función como parámetro, para ello se define una función para cada integral de
los ejercicios propuestos.

1. $$I = \int_3^5 (-x^2 + 8x - 12) \ dx \cong 7.33$$
    
    Aquí la función es: $-x^2 + 8x - 12$.

    Esta función entra como parámetro en ``integracion()`` junto con los límites de
   integración, que en esta integral son ``3`` y ``5``
```scala
def funcion1(x: Double): Double =
  -Math.pow(x, 2) + (8 * x) - 12

integracion(funcion1, 3, 5)
```
Y el resultado que nos da es: ``val res0: Double = 7.333333333333333``

2. $$I = \int_0^2 3x^2 \ dx \cong 8$$
    
    Función: $3x^2$

   Límites de integración: ``0`` y ``2``
```scala
def funcion2(x: Double): Double =
  3 * Math.pow(x, 2)

integracion(funcion2, 0, 2)
```
Resultado: ``val res1: Double = 8.0``

3. $$I = \int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4) \ dx \cong 3.333$$
    
    Función: $x + 2x^2 - x^3 + 5x^4$

   Límites de integración: ``-1`` y ``1``
```scala
def funcion3(x: Double): Double =
  x + (2 * Math.pow(x, 2)) - Math.pow(x, 3) + (5 * Math.pow(x, 4))

integracion(funcion3, -1, 1)
```
Resultado: ``val res2: Double = 4.666666666666667``

4. $$I = \int_1^2 \frac {2x + 1}{x^2 + x} \ dx \cong 1.09861$$
    
    Función: $\frac {2x + 1}{x^2 + x}$

   Límites de integración: ``1`` y ``2``
```scala
def funcion4(x: Double): Double =
  ((2 * x) + 1)/(Math.pow(x, 2) + x)

integracion(funcion4, 1, 2)
```
Resultado: ``val res3: Double = 1.388888888888889``

5. $$I = \int_0^1 e^x \ dx \cong 1.71828$$

    Función: $e^x$

   Límites de integración: ``0`` y ``1``
```scala
def funcion5(x: Double): Double =
  Math.pow(Math.E, x)

integracion(funcion5, 0, 1)
```
Resultado: ``val res4: Double = 1.286380304743174``

6. $$I = \int_2^3 \frac {1}{\sqrt{x-1}} \ dx \cong 0.828427$$
    
    Función: $\frac {1}{\sqrt{x-1}}$

   Límites de integración: ``2`` y ``3``
```scala
def funcion6(x: Double): Double =
  1/Math.sqrt(x - 1)

integracion(funcion6, 2, 3)
```
Resultado: ``val res5: Double = 0.9511844635310913``

7. $$I = \int_0^1 \frac {1}{1 + x^2} \ dx \cong 0.785398$$

    Función: $\frac {1}{1 + x^2}$

   Límites de integración: ``0`` y ``1``
```scala
def funcion7(x: Double): Double =
  1/(1 + Math.pow(x, 2))
  
integracion(funcion7, 0, 1)
```
Resultado: ``val res6: Double = 0.9166666666666666``


# CÁLCULO DEL ERROR EN LAS APROXIMACIONES
Para poder calcular el error en cada aproximación, debemos tener encuenta la siguiente
fórmula: $|valorEsperado - valorObtenido|$. Con esta fórmula podemos crear una función
que calcule el error en cada una de las aproximaciones realizadas.

Para ello primero vamos a almacenar en un ``val aprox_`` los resultados de las aproximaciones,
para después ingresarlos en la función junto con el *valor esperado*.
```scala
val aprox1 = integracion(funcion1, 3, 5)
val aprox2 = integracion(funcion2, 0, 2)
...
```
La función tendría la siguiente estructura:
```scala
def calculoError(vE: Double, vO: Double) = Math.abs(vE - vO)
```
Y para hacer el cálculo llamamos a la función pasandole como parámetros el *valor esperado*
con el *valor obtenido*; previamente almacenado en un ``val aprox_``
1. ```scala
   calculoError(7.33, aprox1)
   ```
   Resultado: ``val res0: Double = 0.0033333333333329662``
2. ```scala
   calculoError(8, aprox2)
   ```
   Resultado: ``val res1: Double = 0.0``
3. ```scala
   calculoError(3.333, aprox3)
   ```
   Resultado: ``val res2: Double = 1.3336666666666668``
4. ```scala
   calculoError(1.09861, aprox4)
   ```
   Resultado: ``val res3: Double = 0.290278888888889``
5. ```scala
   calculoError(1.71828, aprox5)
   ```
   Resultado: ``val res4: Double = 0.4318996952568259``
6. ```scala
   calculoError(0.828427, aprox6)
   ```
   Resultado: ``val res5: Double = 0.1227574635310913``
7. ```scala
   calculoError(0.785378, aprox7)
   ```
   Resultado: ``val res6: Double = 0.1312886666666666``

Con estos resultados podemos observar como el margen de error es mínimo, por lo tanto podríamos
decir que el método **Simpson 1/3** es bastante preciso a la hora de calcular integrales definidas.