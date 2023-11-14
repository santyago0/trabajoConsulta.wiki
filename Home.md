# Método Simpson 1/3
### Descrición:
Es un método para resolver integrales definidas, en el cual se conectan 3 puntos
sucesivos sobre la curva para generar un polinomio de segundo grado mediante una
interpolación. Las fórmulas resultantes del calculo de la integral bajo los polinomios
se los conoce como **Reglas de Simpson**. Y el área que se obtiene es el área debajo de
la curva del polinomio. Y su fórmula es:
$$\int_a^b f(x) \ dx \cong (b - a) \frac{f(a) + 4 f(\bar{x}) + f(b)}{6}$$

### Procedimiento:
Para ver como se resulve una integral definida por el método **Simpson 1/3**, vamos a
resolver la siguiente integral:
$$I = \int_3^5 (-x^2 + 8x - 12) \ dx$$

Para empezar se calcula **$\bar{x}$**, y para ello utilizamos esta fórmula:
$$\bar{x} = \frac{a+b}{2}$$

Y el resultado del cálculo sería:

$\bar{x} = \frac{3 + 5}{2}$

$\bar{x} = \frac{8}{2}$

$\bar{x} = 4$

Después de calcular **$\bar{x}$**, procedemos a evaluar la función **$f(x)$** con los límites
de la integral y el valor de **$\bar{x}$**; entonces **$f(a)$** se calcula así:

$f(3) = -(3^2) + 8(3) - 12$

$f(3) = -9 + 24 - 12$

$f(3) = -9 + 12$

$f(3) = 3$


También se evalúa **$f(b)$**:

$f(5) = -(5^2) + 8(5) - 12$

$f(5) = -25 + 40 - 12$

$f(5) = -25 + 28$

$f(5) = 3$


Y por último **$f(\bar{x})$**:

$f(4) = -(4^2) + 8(4) - 12$

$f(4) = -16 + 32 - 12$

$f(4) = -16 + 20$

$f(4) = 4$

Una vez evaluados los límites y **$\bar{x}$** en la función, se realiza el cálculo con la
fórmula antes dada:

$I \cong (b - a) \frac{f(a) + 4 f(\bar{x}) + f(b)}{6}$

$I \cong (5 - 3) \frac{3 + 4(4) + 3}{6}$

$I \cong (2) \frac{3 + 16 + 3}{6}$

$I \cong (2) \frac{3 + 19}{6}$

$I \cong (2) \frac{22}{6}$

$I \cong \frac{44}{6}$

$I \cong 7.33$

El resultado obtenido tiene un porcentaje de error, pero este es menor al de otros métodos
utilizados para resolver este mismo tipo de integrales.