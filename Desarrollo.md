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
para que **Scala** lo defina cuando se calcule. Y también está la fórmula que nos ayuda a
calcular el valor para la integral definida,
$(b - a) \frac{f(a) + 4 f(\bar{x}) + f(b)}{6}$,
la cual dentro de la función está declarada de la siguiente forma:
``(b - a)*((f(a) + (4 * f(x)) + f(b))/6)``

Sabiendo que la función que recibe como parámetro devuelve un **real**, y dentro de la
función se realizan cálculos con esta función, lo más lógico sería que nuestra función
``integracion()`` devuelva un **real** también, de esta manera se evita cualquier error
a la hora de ejecutar el código.
```{mypython results='hold'}
print('Hola!')
```