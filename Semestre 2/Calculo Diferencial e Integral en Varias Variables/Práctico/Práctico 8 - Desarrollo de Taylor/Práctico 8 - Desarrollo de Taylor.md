# 1 - Ejercicio de repaso
## Parte a
Tenemos que calcular el polinomio de Taylor de grado 3 de $\cos(x)$ cuando $x \to 0$:
$$
\begin{aligned}
\cos(x) &= \cos(0) - \sin(0)x - \frac{\cos(0)}{2}x^{2} + \frac{\sin(0)}{3!}x^{3} + r(x^{3}) \\
&= 1 - \frac{1}{2}x^{2} + r(x^{3})
\end{aligned}
$$
Entonces, podemos calcular el límite realizando la sustitución correspondiente:
$$
\begin{aligned}
\lim_{ x \to 0 } \frac{1 - \cos(x)}{x^{2}} &= \lim_{ x \to 0 } \frac{1 - 1 + \frac{1}{2}x^{2} + r(x^{3})}{x^{2}} \\
&= \frac{1}{2} \lim_{ x \to 0 } \frac{x^{2} + r(x^{3})}{x^{2}} \\
&= \frac{1}{2} \lim_{ x \to 0 } \frac{1 + \frac{r(x^{3})}{x^{2}}}{1} \\
&= \frac{1}{2} \cdot 1 = \frac{1}{2}
\end{aligned}
$$
(ya que $\frac{r(x^{3})}{x^{2}} \to 0$ cuando $x \to 0$, puesto que $r(x^{3})$ tiende a cero más rápido que $x^{3}$, y por lo tanto más rápido que $x^{2}$).

En conclusión:
$$
\lim_{ x \to 0 } \frac{1 - \cos(x)}{x^{2}} = \frac{1}{2}
$$

## Parte b
Tenemos que calcular el polinomio de Taylor de grado 3 de $(e^{x} - 1) \sin(x)$ cuando $x \to 0$:

Consideramos la propiedad que establece que el polinomio de Taylor del producto se corresponde con el producto de los polinomios de Taylor:
$$
\begin{aligned}
e^{x} - 1 &= e^{0} - 1 + e^{0}x + \frac{e^{0}}{2}x^{2} + \frac{e^{0}}{3!}x^{3} + r(x^{3}) \\
&= x + \frac{1}{2}x^{2} + \frac{1}{6}x^{3} + r(x^{3})
\end{aligned}
$$
$$
\begin{aligned}
\sin(x) &= \sin(0) + \cos(0)x - \frac{\sin(0)}{2}x^{2} - \frac{\cos(0)}{3!}x^{3} + r(x^{3}) \\
&= x - \frac{1}{6}x^{3} + r(x^{3})
\end{aligned}
$$

Ahora, desarrollamos el producto:
$$
\begin{aligned}
(e^{x} - 1) \sin(x) &= \left( x + \frac{1}{2}x^{2} + \frac{1}{6}x^{3} \right) \cdot \left( x - \frac{1}{6}x^{3} \right) + r(x^{6}) \\
&= x^{2} + \frac{1}{2}x^{3} + r(x^{3})
\end{aligned}
$$

Finalmente, calculamos el límite:
$$
\begin{aligned}
\lim_{ x \to 0 } \frac{(e^{x} - 1) \sin(x) - x^{2}}{x^{3}} &= \lim_{ x \to 0 } \frac{\cancel{ x^{2} } + \frac{1}{2}x^{3} + r(x^{3}) - \cancel{ x^{2} }}{x^{3}} \\
&= \lim_{ x \to 0 } \frac{\frac{1}{2}x^{3}}{x^{3}} + \frac{r(x^{3})}{x^{3}} \\
&= \lim_{ x \to 0 } \frac{1}{2} + \frac{r(x^{3})}{x^{3}} \\
&= \frac{1}{2}
\end{aligned}
$$
(ya que $\frac{r(x^{3})}{x^{3}} \to 0$ cuando $x \to 0$, pues el elemento $r(x^{3})$ está compuesto por términos de grado mayor a 3.)

## Parte c
Tenemos que calcular el polinomio de Taylor de grado 6 de $\sin(x^{2})$ cuando $x \to 0$:

Consideramos la propiedad que establece que el polinomio de Taylor de la composición se corresponde con la composición de los polinomios de Taylor, evaluando cada función y derivada en el punto correcto:
$$
\begin{aligned}
\sin(x) &= \sin(0) + \cos(0)x - \frac{\sin(0)}{2}x^{2} - \frac{\cos(0)}{3!}x^{3} + \frac{\sin(0)}{4!}x^{4} + \frac{\cos(0)}{5!}x^{5} - \frac{\sin(0)}{6!}x^{6} + r(x^{6}) \\
&= x - \frac{1}{6}x^{3} + \frac{1}{120}x^{5} + r(x^{6})
\end{aligned}
$$

Ahora, desarrollamos la composición:
$$
\begin{aligned}
\sin(x^{2}) &= x^{2} - \frac{1}{6}x^{6} + \frac{1}{120}x^{10} + r(x^{10}) \\
&= x^{2} - \frac{1}{6}x^{6} + r(x^{6})
\end{aligned}
$$

Finalmente, calculamos el límite:
$$
\begin{aligned}
\lim_{ x \to 0 } \frac{\sin(x^{2}) - x^{2}}{x^{6}} &= \lim_{ x \to 0 } \frac{\cancel{ x^{2} } - \frac{1}{6}x^{6} + r(x^{6}) - \cancel{ x^{2} }}{x^{6}} \\
&= \lim_{ x \to 0 } \frac{-\frac{1}{6}x^{6}}{x^{6}} + \frac{r(x^{6})}{x^{6}} \\
&= \lim_{ x \to 0 } -\frac{1}{6} + \frac{r(x^{6})}{x^{6}} \\
&-\frac{1}{6}
\end{aligned}
$$
(ya que $\frac{r(x^{6})}{x^{6}} \to 0$ cuando $x \to 0$, pues el elemento $r(x^{6})$ está compuesto por términos de grado mayor a 6.)

### Parte d
Tenemos que calcular el polinomio de Taylor de grado 4 de $\cos(1 - \cos(x))$ cuando $x \to 0$:

Consideramos la propiedad que establece que el polinomio de Taylor de la composición se corresponde con la composición de los polinomios de Taylor, evaluando cada función y derivada en el punto correcto:
$$
\begin{aligned}
1 - \cos(x) &= 1 - \cos(0) + \sin(0)x + \frac{\cos(0)}{2}x^{2} - \frac{\sin(0)}{3!}x^{3} - \frac{\cos(0)}{4!}x^{4} + r(x^{4}) \\
&= \frac{1}{2}x^{2} - \frac{1}{24}x^{4} + r(x^{4})
\end{aligned}
$$
Ahora, tenemos que determinar el polinomio de Taylor de $\cos(x)$ alrededor de $u(x) = 1 - \cos(x)$ evaluado en 0 (desarrollar la composición). Entonces:
$$
\begin{aligned}
\cos(u) &= \cos(u) - \sin(u)u - \frac{\cos(u)}{2}u^{2} + \frac{\sin(u)}{3!}u^{3} + \frac{\cos(u)}{4!}u^{4} + r(u^{4}) \\
&= 1 - \frac{1}{2}\left( \frac{1}{2}x^{2} - \frac{1}{24}x^{4} + r(x^{4}) \right)^{2} + \frac{1}{24}\underbrace{ \left( \frac{1}{2}x^{2} - \frac{1}{24}x^{4} + r(x^{4}) \right)^{4} }_{ \text{Todos los términos son de grado } > 4 } + r(x^{4}) \\
&= 1 - \frac{1}{2}\left( \frac{1}{2}x^{2} - \frac{1}{24}x^{4} + r(x^{4}) \right)^{2} + r(x^{4}) \\
&= 1 - \frac{1}{2}\underbrace{ \left( \frac{1}{4}x^{4} - \frac{1}{24}x^{6} + \frac{1}{24^{2}}x^{8} + r(x^{8}) \right) }_{ \text{Descartamos los términos de grado mayor a 4} } + r(x^{4}) \\
&= 1 - \frac{1}{8}x^{4} + r(x^{4})
\end{aligned}
$$

Finalmente, calculamos el límite:
$$
\begin{aligned}
\lim_{ x \to 0 } \frac{1 - \cos(1 - \cos(x))}{x^{4}} &= \lim_{ x \to 0 } \frac{\cancel{ 1 } - \cancel{ 1 } + \frac{1}{8}x^{4} - r(x^{4})}{x^{4}} \\
&= \lim_{ x \to 0 } \frac{\frac{1}{8}x^{4}}{x^{4}} - \frac{r(x^{4})}{x^{4}} \\
&= \lim_{ x \to 0 } \frac{1}{8} + \frac{r(x^{4})}{x^{4}} \\
&= \frac{1}{8}
\end{aligned}
$$
(ya que $\frac{r(x^{4})}{x^{4}} \to 0$ cuando $x \to 0$, pues el elemento $r(x^{4})$ está compuesto por términos de grado mayor a 4.)

---
# 2 - Ejercicios del práctico
## Ejercicio 1
### Parte a
En este caso, trabajamos con dos funciones de una variable, de forma que aplicamos los métodos vistos en Cálculo 1:
$$
e^{x} = e^{x} + e^{x}h + \frac{e^{x}}{2}h^{2} + r(h^{2})
$$
$$
\sin(x) = \sin(x) + \cos(x)h - \frac{\sin(x)}{2}h^{2} + r(h^{2})
$$

###  Parte b
Ahora, consideramos la función $f(x, y) = g(x)h(y) = e^{x}\sin(y)$.

### Parte c
Procedemos a determinar los diferenciales de orden 1 y 2 de $f$ en $(0, 0)$. Para esto, tenemos que calcular las derivadas parciales de orden 1 y orden 2 de la función, y evaluarlas en $(0, 0)$. Podemos hacerlo sin problemas, ya que para la función definida las derivadas parciales existen en cualquier punto y son continuas, y lo mismo aplica para sus derivadas parciales segundas (en realidad, aplica para cualquier grado). Además, como existen las derivadas parciales de segundo orden y son continuas, entonces las derivadas parciales cruzadas son iguales.

Comenzamos determinando $df_{(0, 0)}(x, y)$:
$$
\frac{\partial f}{\partial x}(x, y) = (e^{x}\sin(y))' \text{ considerando } y \text{ una constante } = e^{x}\sin(y)
$$
$$
\frac{\partial f}{\partial y}(x, y) = (e^{x}\sin(y))' \text{ considerando } x \text{ una constante } = e^{x}\cos(y)
$$

Evaluamos las derivadas parciales en $(0, 0)$:
$$
\frac{\partial f}{\partial x}(0, 0) = e^{0}\sin(0) = 1 \cdot 0 = 0
$$
$$
\frac{\partial f}{\partial y}(0, 0) = e^{0}\cos(0) = 1 \cdot 1 = 1
$$

Entonces, el diferencial de orden 1 de $f$ en $(0, 0)$ es:
$$
df_{(0, 0)}(x, y) = \frac{\partial f}{\partial x}(0, 0) \cdot x + \frac{\partial f}{\partial y}(0, 0) \cdot y = y
$$

Proseguimos con $d^{2}f_{(0, 0)}(x, y)$:
$$
\frac{\partial^{2} f}{\partial x^{2}}(x, y) = (e^{x}\sin(y))' \text{ considerando } y \text{ una constante } = e^{x}\sin(y)
$$
$$
\frac{\partial^{2} f}{\partial xy}(x, y) = \frac{\partial^{2} f}{\partial yx}(x, y) = (e^{x}\sin(y))' \text{ considerando } x \text{ una constante } = e^{x}\cos(y)
$$
$$
\frac{\partial^{2} f}{\partial y^{2}}(x, y) = (e^{x}\cos(y))' \text{ considerando } x \text{ una constante } = -e^{x}\sin(y)
$$

Evaluamos las derivadas parciales en $(0, 0)$:
$$
\frac{\partial^{2} f}{\partial x^{2}}(0, 0) = 0
$$
$$
\frac{\partial^{2} f}{\partial xy}(0, 0) = 1
$$
$$
\frac{\partial^{2} f}{\partial y^{2}}(0, 0) = -e^{0}\sin(0) = (-1) \cdot 0 = 0
$$

Entonces, el diferencial de segundo orden de $f$ en $(0, 0)$ es:
$$
d^{2}f_{(0, 0)}(x, y) = \frac{\partial^{2} f}{\partial x^{2}}(0, 0) \cdot x^{2} + 2\frac{\partial^{2} f}{\partial xy}(0, 0) \cdot xy + \frac{\partial^{2} f}{\partial y^{2}}(0, 0) \cdot y^{2} = 2xy
$$

En conclusión, el desarrollo de Taylor de orden 2 de $f$ en $(0, 0)$ es:
$$
\begin{aligned}
f(0 + x, 0 + y) &= f(0, 0) + df_{(0, 0)}(x, y) + \frac{1}{2}(d^{2}f_{(0, 0)}(x, y)) + r_{2}(x, y) \\
&= 0 + y + \frac{1}{2}(2xy) + r_{2}(x, y) \\
&= y + xy + r_{2}(x, y) \\
&= y(x + 1) + r_{2}(x, y)
\end{aligned}
$$

Ahora, procedemos a desarrollar el producto de los polinomios de Taylor de orden 2 de $g$ y $h$ (evaluados en 0):
$$
\begin{aligned}
e^{x}\sin(y) &= \left( e^{0} + e^{0}x + \frac{e^{0}}{2}x^{2} + r(x^{2}) \right)\left( \sin(0) + \cos(0)y - \frac{\sin(0)}{2}y^{2} + r(y^{2}) \right) \\
&= \left( 1 + x + \frac{1}{2}x^{2} + r(x^{2}) \right)\left( y + r(y^{2}) \right) \\
&= y + xy + \frac{1}{2}x^{2}y + r_{3}(x, y) \\
&= y + xy + r_{2}(x, y) \\
&= y(x + 1) + r_{2}(x, y)
\end{aligned}
$$

Como vemos, el desarrollo de Taylor de grado $n$ de un producto puede obtenerse calculando el producto de los desarrollos de Taylor de grado $n$ cada componente por separado, y luego dejando de lado los términos de grado mayor.

---
## Ejercicio 2
### Parte a
Comenzamos calculando las derivadas parciales de orden 1:
$$
\frac{\partial g}{\partial x}(x, y) = (\sin(x) + y)' \text{ considerando } y \text{ una constante } = \cos(x)
$$
$$
\frac{\partial g}{\partial y}(x, y) = (\sin(x) + y)' \text{ considerando } x \text{ una constante } = 1
$$

Evaluamos las derivadas parciales en $(0, 0)$:
$$
\frac{\partial g}{\partial x}(0, 0) = \cos(0) = 1
$$
$$
\frac{\partial g}{\partial y}(0, 0) = 1
$$

Entonces, el diferencial de orden 1 de $g$ en $(0, 0)$ es:
$$
dg_{(0, 0)}(x, y) = \frac{\partial g}{\partial x}(0, 0) \cdot x + \frac{\partial g}{\partial y}(0, 0) \cdot y = x + y
$$

Proseguimos con $d^{2}g_{(0, 0)}(x, y)$:
$$
\frac{\partial^{2} g}{\partial x^{2}}(x, y) = (\cos(x))' \text{ considerando } y \text{ una constante } = -\sin(x)
$$
$$
\frac{\partial^{2} g}{\partial xy}(x, y) = \frac{\partial^{2} g}{\partial yx}(x, y) = (\cos(x))' \text{ considerando } x \text{ una constante } = 0
$$
$$
\frac{\partial^{2} g}{\partial y^{2}}(x, y) = (1)' \text{ considerando } x \text{ una constante } = 0
$$

Evaluamos las derivadas parciales en $(0, 0)$:
$$
\frac{\partial^{2} g}{\partial x^{2}}(0, 0) = -\sin(0) = 0
$$
$$
\frac{\partial^{2} g}{\partial xy}(0, 0) = 0
$$
$$
\frac{\partial^{2} g}{\partial y^{2}}(0, 0) = 0
$$

Entonces, el diferencial de segundo orden de $g$ en $(0, 0)$ es:
$$
d^{2}g_{(0, 0)}(x, y) = \frac{\partial^{2} g}{\partial x^{2}}(0, 0) \cdot x^{2} + 2\frac{\partial^{2} g}{\partial xy}(0, 0) \cdot xy + \frac{\partial^{2} g}{\partial y^{2}}(0, 0) \cdot y^{2} = 0
$$

Concluimos con $d^{3}g_{(0, 0)}(x, y)$:
$$
\frac{\partial^{3} g}{\partial x^{3}}(x, y) = (-\sin(x))' \text{ considerando } y \text{ una constante } = -\cos(x)
$$
Esta es la única derivada parcial de orden 3 no nula, ya que el resto son constantes para este punto, o requieren derivar algo según $y$ que no tiene términos en $y$.

Evaluamos las derivadas parciales en $(0, 0)$:
$$
\frac{\partial^{3} g}{\partial x^{3}}(0, 0) = -\cos(0) = -1
$$
El resto son todas nulas.

Entonces, el diferencial de tercer orden de $g$ en $(0, 0)$ es:
$$
d^{3}g_{(0, 0)}(x, y) = \frac{\partial^{3} g}{\partial x^{3}}(0, 0) \cdot x^{3} + 3\frac{\partial^{3} g}{\partial x^{2}y}(0, 0) \cdot x^{2}y + 3\frac{\partial^{3} g}{\partial xy^{2}}(0, 0) \cdot xy^{2} + \frac{\partial^{3} g}{\partial y^{3}}(0, 0) \cdot y^{3} = -x^{3}
$$

En conclusión, el desarrollo de Taylor de orden 3 de $g$ en $(0, 0)$ es:
$$
\begin{aligned}
g(0 + x, 0 + y) &= g(0, 0) + dg_{(0, 0)}(x, y) + \frac{1}{2}(d^{2}g_{(0, 0)}(x, y)) + \frac{1}{6}(d^{3}g_{(0, 0)}(x, y)) + r_{3}(x, y) \\
&= 0 + x + y + \frac{1}{2}(0) + \frac{1}{6}(-x^{3}) + r_{3}(x, y) \\
&= x + y - \frac{1}{6}x^{3} + r_{3}(x, y) \\
&= x\left( 1 - \frac{1}{6}x^{2} \right) + y + r_{3}(x, y)
\end{aligned}
$$

### Parte b
Comenzamos calculando las derivadas parciales de orden 1:
$$
\frac{\partial f}{\partial x}(x, y) = (e^{\sin(x) + y})' \text{ considerando } y \text{ una constante } = e^{\sin(x) + y}\cos(x)
$$
$$
\frac{\partial f}{\partial y}(x, y) = (e^{\sin(x) + y})' \text{ considerando } x \text{ una constante } = e^{\sin(x) + y}
$$

Evaluamos las derivadas parciales en $(0, 0)$:
$$
\frac{\partial f}{\partial x}(0, 0) = e^{\sin(0) + 0}\cos(0) = e^{0} \cdot 1 = 1
$$
$$
\frac{\partial f}{\partial y}(0, 0) = e^{\sin(0) + 0} = e^{0} = 1
$$

Entonces, el diferencial de orden 1 de $g$ en $(0, 0)$ es:
$$
df_{(0, 0)}(x, y) = \frac{\partial f}{\partial x}(0, 0) \cdot x + \frac{\partial f}{\partial y}(0, 0) \cdot y = x + y
$$

Proseguimos con $d^{2}f_{(0, 0)}(x, y)$:
$$
\frac{\partial^{2} f}{\partial x^{2}}(x, y) = (e^{\sin(x) + y}\cos(x))' \text{ considerando } y \text{ una constante } = e^{\sin(x) + y}(\cos^{2}(x) - \sin(x))
$$
$$
\frac{\partial^{2} f}{\partial xy}(x, y) = \frac{\partial^{2} f}{\partial yx}(x, y) = (e^{\sin(x) + y}\cos(x))' \text{ considerando } x \text{ una constante } = e^{\sin(x) + y}\cos(x)
$$
$$
\frac{\partial^{2} f}{\partial y^{2}}(x, y) = (e^{\sin(x) + y})' \text{ considerando } x \text{ una constante } = e^{\sin(x) + y}
$$

Evaluamos las derivadas parciales en $(0, 0)$:
$$
\frac{\partial^{2} f}{\partial x^{2}}(0, 0) = e^{\sin(0) + 0}(\cos^{2}(0) - \sin(0)) = e^{0} \cdot 1 = 1
$$
$$
\frac{\partial^{2} f}{\partial xy}(0, 0) = e^{\sin(0) + 0}\cos(0) = e^{0} \cdot 1 = 1
$$
$$
\frac{\partial^{2} f}{\partial y^{2}}(0, 0) = e^{\sin(0) + 0} = e^{0} = 1
$$

Entonces, el diferencial de segundo orden de $f$ en $(0, 0)$ es:
$$
d^{2}f_{(0, 0)}(x, y) = \frac{\partial^{2} f}{\partial x^{2}}(0, 0) \cdot x^{2} + 2\frac{\partial^{2} f}{\partial xy}(0, 0) \cdot xy + \frac{\partial^{2} f}{\partial y^{2}}(0, 0) \cdot y^{2} = x^{2} + 2xy + y^{2}
$$

Concluimos con $d^{3}f_{(0, 0)}(x, y)$:
$$
\frac{\partial^{3} f}{\partial x^{3}}(x, y) = (e^{\sin(x) + y}(\cos^{2}(x) - \sin(x)))' \text{ considerando } y \text{ una constante } = e^{\sin(x) + y}(\cos^{3}(x) - 3\cos(x)\sin(x) - \cos(x))
$$
$$
\frac{\partial^{3} f}{\partial x^{2}y}(x, y) = (e^{\sin(x) + y}(\cos^{2}(x) - \sin(x)))' \text{ considerando } x \text{ una constante } = e^{\sin(x) + y}(\cos^{2}(x) - \sin(x))
$$
$$
\frac{\partial^{3} f}{\partial xy^{2}}(x, y) = (e^{\sin(x) + y}\cos(x))' \text{ considerando } x \text{ una constante } = e^{\sin(x) + y}\cos(x)
$$
$$
\frac{\partial^{3} f}{\partial y^{3}}(x, y) = (e^{\sin(x) + y})' \text{ considerando } x \text{ una constante } = e^{\sin(x) + y}
$$


Evaluamos las derivadas parciales en $(0, 0)$:
$$
\frac{\partial^{3} f}{\partial x^{3}}(0, 0) = e^{\sin(0) + 0}(\cos^{3}(0) - 3\cos(0)\sin(0) - \cos(0)) = e^{0}(1 - 0 - 1) = 0
$$
$$
\frac{\partial^{3} f}{\partial x^{2}y}(0, 0) = e^{\sin(0) + 0}(\cos^{2}(0) - \sin(0)) = e^{0}(1 - 0) = 1
$$
$$
\frac{\partial^{3} f}{\partial xy^{2}}(0, 0) = e^{\sin(0) + 0}\cos(0) = e^{0} \cdot 1 = 1
$$
$$
\frac{\partial^{3} f}{\partial y^{3}}(0, 0) = e^{\sin(0) + 0} = e^{0} = 1
$$


Entonces, el diferencial de tercer orden de $f$ en $(0, 0)$ es:
$$
d^{3}f_{(0, 0)}(x, y) = \frac{\partial^{3} f}{\partial x^{3}}(0, 0) \cdot x^{3} + 3\frac{\partial^{3} f}{\partial x^{2}y}(0, 0) \cdot x^{2}y + 3\frac{\partial^{3} f}{\partial xy^{2}}(0, 0) \cdot xy^{2} + \frac{\partial^{3} f}{\partial y^{3}}(0, 0) \cdot y^{3} = 3x^{2}y + 3xy^{2} + y^{3}
$$

En conclusión, el desarrollo de Taylor de orden 3 de $f$ en $(0, 0)$ es:
$$
\begin{aligned}
f(0 + x, 0 + y) &= f(0, 0) + df_{(0, 0)}(x, y) + \frac{1}{2}(d^{2}f_{(0, 0)}(x, y)) + \frac{1}{6}(d^{3}f_{(0, 0)}(x, y)) + r_{3}(x, y) \\
&= 1 + x + y + \frac{1}{2}(x^{2} + 2xy + y^{2}) + \frac{1}{6}(3x^{2}y + 3xy^{2} + y^{3}) + r_{3}(x, y) \\
&= 1 + x + y + \frac{1}{2}x^{2} + xy + \frac{1}{2}y^{2} + \frac{1}{2}x^{2}y + \frac{1}{2}xy^{2} + \frac{1}{6}y^{3} + r_{3}(x, y)
\end{aligned}
$$

Ahora, verificamos la observación enunciada, para lo que tenemos que desarrollar el polinomio de Taylor de grado 3 de $h(x) = e^{x}$:
$$
e^{u + h} = e^{u} + e^{u}h + \frac{e^{u}}{2}h^{2} + \frac{e^{u}}{6}h^{3} + r(h^{3})
$$
Con $u \to 0$:
$$
e^{h} = 1 + h + \frac{1}{2}h^{2} + \frac{1}{6}h^{3} + r(h^{3})
$$

Finalmente, sustituimos $h$ por el polinomio de Taylor de grado 3 de $g$ en $(0, 0)$ (deshaciéndonos de los términos de grado mayor a 3):
$$
\begin{aligned}
e^{\sin(x) + y} &= 1 + x + y - \frac{1}{6}x^{3} + \frac{1}{2}\left( x + y - \frac{1}{6}x^{3} + r_{3}(x, y) \right)^{2} + \frac{1}{6}\left( x + y - \frac{1}{6}x^{3} + r_{3}(x, y) \right)^{3} + r_{3}(x, y) \\
&= 1 + x + y - \frac{1}{6}x^{3} + \frac{1}{2}\left( x^{2} + 2xy + y^{2} + r_{3}(x, y) \right) + \frac{1}{6}\left( x^{3} + 3x^{2}y + 3xy^{2} + y^{3} + r_{3}(x, y) \right) + r_{3}(x, y) \\
&= 1 + x + y - \cancel{ \frac{1}{6}x^{3} } + \frac{1}{2}x^{2} + xy + \frac{1}{2}y^{2} + \cancel{ \frac{1}{6}x^{3} } + \frac{1}{2}x^{2}y + \frac{1}{2}xy^{2} + \frac{1}{6}y^{3} + r_{3}(x, y) \\
&= 1 + x + y + \frac{1}{2}x^{2} + xy + \frac{1}{2}y^{2} + \frac{1}{2}x^{2}y + \frac{1}{2}xy^{2} + \frac{1}{6}y^{3} + r_{3}(x, y)
\end{aligned}
$$

Como vemos, podemos obtener el desarrollo de Taylor de grado 3 de $f$ componiendo los desarrolos de Taylor de grado 3 de $h$ y $g$, y luego removiendo los términos de orden mayor a 3. Además, el procedimiento es válido para cualquier orden y par de funciones, pudiendo facilitar considerablemente los cálculos.

---
## Ejercicio 3
### Parte a
$$
\lim_{ (x, y) \to (0, 0) } \frac{xy - \sin(x)\sin(y)}{x^{2} + y^{2}}
$$
Procedemos a calcular los desarrollos de Taylor de grado dos de $\sin(x)\sin(y)$ (básicamente, el producto del desarrollo de Taylor de $\sin(x)$ consigo mismo):
$$
\sin(u + x) = \sin(u) + \cos(u)x - \frac{\sin(u)}{2}x^{2} + r(x^{2}) = x + r(x^{2})
$$
Entonces, tenemos que $\sin(u + y) = y + r_{2}(y)$ cuando $u$ tiende a 0.

Entonces:
$$
\sin(u + x)\sin(u + y) = xy + r_{2}(x, y)
$$

Finalmente, calculamos el límite:
$$
\begin{aligned}
\lim_{ (x, y) \to (0, 0) } \frac{xy - \sin(x)\sin(y)}{x^{2} + y^{2}} &= \lim_{ (x, y) \to (0, 0) } \frac{\cancel{ xy } - \cancel{ xy } - r_{2}(x, y)}{x^{2} + y^{2}} \\
&= -\lim_{ (x, y) \to (0, 0) } \frac{r_{2}(x, y)}{x^{2} + y^{2}} \\
&= 0
\end{aligned}
$$
$\lim_{ (x, y) \to (0, 0) } \frac{r_{2}(x, y)}{x^{2} + y^{2}}$ es 0, ya que $r_{2}(x, y)$ está conformado por términos grado mayor a 2, que lo hacen tender a 0 más rápidamente que el denominador.

En conclusión:
$$
\lim_{ (x, y) \to (0, 0) } \frac{xy - \sin(x)\sin(y)}{x^{2} + y^{2}} = 0
$$

### Parte b
$$
\lim_{ (x, y) \to (0, 0) } \frac{e^{x^{2} + y(y + 1)} - \left( 1 + y + \frac{y^{2}}{2} \right)}{x^{2} + y^{2}}
$$
Procedemos a calcular el desarrollo de Taylor de grado dos de $e^{x^{2} + y(y + 1)}$ (básicamente, la composición del desarrollo de Taylor de $e^{u}$ con $x^{2} + y(y + 1)$):
$$
e^{u} = 1 + u + \frac{1}{2}u^{2} + r(u^{2})
$$
Sustituimos $u = x^{2} + y(y + 1) = x^{2} + y^{2} + y$ (y nos deshacemos de los términos de grado $> 2$):
$$
\begin{aligned}
e^{x^{2} + y^{2} + y} &= 1 + x^{2} + y^{2} + y + \frac{1}{2}(x^{2} + y^{2} + y)^{2} + r_{2}(x, y) \\
&= 1 + x^{2} + y^{2} + y + \frac{1}{2}y^{2} + r_{2}(x, y) \\
&= 1 + x^{2} + y\left( \frac{3}{2}y + 1 \right) + r_{2}(x, y)
\end{aligned}
$$

Finalmente, calculamos el límite:
$$
\begin{aligned}
\lim_{ (x, y) \to (0, 0) } \frac{e^{x^{2} + y(y + 1)} - \left( 1 + y + \frac{y^{2}}{2} \right)}{x^{2} + y^{2}} &= \lim_{ (x, y) \to (0, 0) } \frac{\cancel{ 1 } + x^{2} + \frac{3}{2}y^{2} + \cancel{ y } + r_{2}(x, y) - \cancel{ 1 } - \cancel{ y } - \frac{y^{2}}{2}}{x^{2} + y^{2}} \\
&= \lim_{ (x, y) \to (0, 0) } \frac{x^{2} + y^{2} + r_{2}(x, y)}{x^{2} + y^{2}} \\
&= \lim_{ (x, y) \to (0, 0) } 1 + \frac{r_{2}(x, y)}{x^{2} + y^{2}} \\
&= 1
\end{aligned}
$$
$\lim_{ (x, y) \to (0, 0) } \frac{r_{2}(x, y)}{x^{2} + y^{2}}$ es 0, ya que $r_{2}(x, y)$ está conformado por términos grado mayor a 2, que lo hacen tender a 0 más rápidamente que el denominador.

En conclusión:
$$
\lim_{ (x, y) \to (0, 0) } \frac{e^{x^{2} + y(y + 1)} - \left( 1 + y + \frac{y^{2}}{2} \right)}{x^{2} + y^{2}} = 1
$$

---
## Ejercicio 4
### Parte a
En este caso, optaremos por realizar la composición de los polinomios de Taylor de grado 3 por separado.

Primero, determinemos el desarrollo de Taylor de grado 3 de $g(x, y) = \frac{y}{x^{2} + 1}$:
$$
\frac{\partial g}{\partial x}(x, y) = \left( \frac{y}{x^{2} + 1} \right)' \text{ considerando } y \text{ una constante } = -\frac{2xy}{(x^{2} + 1)^{2}}
$$
$$
\frac{\partial g}{\partial y}(x, y) = \left( \frac{y}{x^{2} + 1} \right)' \text{ considerando } x \text{ una constante } = \frac{1}{x^{2} + 1}
$$

Evaluamos las derivadas parciales en $(0, 0)$:
$$
\frac{\partial g}{\partial x}(0, 0) = -\frac{0}{(0 + 1)^{2}} = 0
$$
$$
\frac{\partial g}{\partial y}(0, 0) = \frac{1}{0^{2} + 1} = 1
$$

Entonces, el diferencial de orden 1 de $g$ en $(0, 0)$ es:
$$
dg_{(0, 0)}(x, y) = \frac{\partial g}{\partial x}(0, 0) \cdot x + \frac{\partial g}{\partial y}(0, 0) \cdot y = y
$$

Proseguimos con $d^{2}g_{(0, 0)}(x, y)$:
$$
\frac{\partial^{2} g}{\partial x^{2}}(x, y) = \left( -\frac{2xy}{(x^{2} + 1)^{2}} \right)' \text{ considerando } y \text{ una constante } = -\frac{2y(1 - 3x^{2})}{(x^{2} + 1)^{3}}
$$
$$
\frac{\partial^{2} g}{\partial xy}(x, y) = \frac{\partial^{2} g}{\partial yx}(x, y) = \left( -\frac{2xy}{(x^{2} + 1)^{2}} \right)' \text{ considerando } x \text{ una constante } = -\frac{2x}{(x^{2} + 1)^{2}}
$$
$$
\frac{\partial^{2} g}{\partial y^{2}}(x, y) = \left( \frac{1}{x^{2} + 1} \right)' \text{ considerando } x \text{ una constante } = 0
$$

Evaluamos las derivadas parciales en $(0, 0)$:
$$
\frac{\partial^{2} g}{\partial x^{2}}(0, 0) = -\frac{0 \cdot (1 - 3 \cdot 0^{2})}{(0^{2} + 1)^{3}} = \frac{0}{1} = 0
$$
$$
\frac{\partial^{2} g}{\partial xy}(0, 0) = -\frac{2 \cdot 0}{(0^{2} + 1)^{2}} = \frac{0}{1} = 0
$$
$$
\frac{\partial^{2} g}{\partial y^{2}}(0, 0) = 0
$$

Entonces, el diferencial de segundo orden de $g$ en $(0, 0)$ es:
$$
d^{2}g_{(0, 0)}(x, y) = \frac{\partial^{2} g}{\partial x^{2}}(0, 0) \cdot x^{2} + 2\frac{\partial^{2} g}{\partial xy}(0, 0) \cdot xy + \frac{\partial^{2} g}{\partial y^{2}}(0, 0) \cdot y^{2} = 0
$$

Concluimos con $d^{3}g_{(0, 0)}(x, y)$:
$$
\frac{\partial^{3} g}{\partial x^{3}}(x, y) = \left( -\frac{2y(1 - 3x^{2})}{(x^{2} + 1)^{3}} \right)' \text{ considerando } y \text{ una constante } = \frac{24xy(1 - x^{2})}{(x^{2} + 1)^{4}}
$$
$$
\frac{\partial^{3} g}{\partial x^{2}y}(x, y) = \left( -\frac{2y(1 - 3x^{2})}{(x^{2} + 1)^{3}} \right)' \text{ considerando } x \text{ una constante } = -\frac{2(1 - 3x^{2})}{(x^{2} + 1)^{3}}
$$
$$
\frac{\partial^{3} g}{\partial xy^{2}}(x, y) = \left( -\frac{2x}{(x^{2} + 1)^{2}} \right)' \text{ considerando } x \text{ una constante } = 0
$$
$$
\frac{\partial^{3} g}{\partial y^{3}}(x, y) = (0)' = 0
$$

Evaluamos las derivadas parciales en $(0, 0)$:
$$
\frac{\partial^{3} g}{\partial x^{3}}(0, 0) = \frac{24 \cdot 0 \cdot (1 - 0^{2})}{(0^{2} + 1)^{4}} = \frac{0}{1} = 0
$$
$$
\frac{\partial^{3} g}{\partial x^{2}y}(0, 0) = -\frac{2(1 - 3 \cdot 0^{2})}{(0^{2} + 1)^{3}} = -\frac{2}{1} = -2
$$
$$
\frac{\partial^{3} g}{\partial xy^{2}}(0, 0) = 0
$$
$$
\frac{\partial^{3} g}{\partial y^{3}}(0, 0) = 0
$$


Entonces, el diferencial de tercer orden de $g$ en $(0, 0)$ es:
$$
d^{3}g_{(0, 0)}(x, y) = \frac{\partial^{3} g}{\partial x^{3}}(0, 0) \cdot x^{3} + 3\frac{\partial^{3} g}{\partial x^{2}y}(0, 0) \cdot x^{2}y + 3\frac{\partial^{3} g}{\partial xy^{2}}(0, 0) \cdot xy^{2} + \frac{\partial^{3} g}{\partial y^{3}}(0, 0) \cdot y^{3} = -6x^{2}y
$$

En conclusión, el desarrollo de Taylor de orden 3 de $g$ en $(0, 0)$ es:
$$
\begin{aligned}
g(0 + x, 0 + y) &= g(0, 0) + dg_{(0, 0)}(x, y) + \frac{1}{2}(d^{2}g_{(0, 0)}(x, y)) + \frac{1}{6}(d^{3}g_{(0, 0)}(x, y)) + r_{3}(x, y) \\
&= 0 + y + \frac{1}{2}(0) + \frac{1}{6}(-6x^{2}y) + r_{3}(x, y) \\
&= y - x^{2}y + r_{3}(x, y)
\end{aligned}
$$

Ahora, procedemos a calcular el desarrollo de Taylor de grado 3 de $\arctan(x)$ alrededor de $u$:
$$
\arctan(u + h) = \arctan(u) + \frac{1}{1 + u^{2}}h - \frac{u}{(1 + u^{2})^{2}}h^{2} + \frac{3u^{2} - 1}{3(1 + u^{2})^{3}}h^{3} + r(h^{3})
$$
Estamos considerando que $u \to 0$:
$$
\begin{aligned}
\arctan(h) &= 0 + \frac{1}{1 + 0^{2}}h - \cancel{ \frac{0}{(1 + 0^{2})^{2}}h^{2} } + \frac{3 \cdot 0^{2} - 1}{3(1 + 0^{2})^{3}}h^{3} + r(h^{3}) \\
&= h - \frac{1}{3}h^{3} + r(h^{3})
\end{aligned}
$$
Finalmente, sustituimos $h = y - x^{2}y + r_{3}(x, y)$, deshaciéndonos de los términos de grado $> 3$:
$$
\begin{aligned}
\arctan\left( y - x^{2}y + r_{3}(x, y) \right) &= y - x^{2}y - \frac{1}{3}(y - x^{2}y + r_{3}(x, y))^{3} + r_{3}(x, y) \\
&= y - x^{2}y - \frac{1}{3}y^{3} + r_{3}(x, y)
\end{aligned}
$$

En conclusión, como $y - x^{2}y + r_{3}(x, y) = g(x, y) = \frac{y}{x^{2} + 1}$:
$$
\arctan\left( \frac{y}{x^{2} + 1} \right) = y - x^{2}y - \frac{1}{3}y^{3} + r_{3}(x, y)
$$

### Parte b
En este caso, consideramos el producto de los desarrollos de Taylor de $e^{x}$ y $\cos(y)$ alrededor del 0 (siendo ambos de una variable):
$$
e^{x} = 1 + x + \frac{1}{2}x^{2} + \frac{1}{6}x^{3} + r(x^{3})
$$
$$
\cos(y) = 1 - \frac{1}{2}y^{2} + r(y^{3})
$$

Procedemos a desarrollar el producto de ambos, y quedándonos solo con los términos de grado $\leq 3$:
$$
\begin{aligned}
e^{x}\cos(y) &= \left( 1 + x + \frac{1}{2}x^{2} + \frac{1}{6}x^{3} + r(x^{3}) \right) \cdot \left( 1 - \frac{1}{2}y^{2} + r(y^{3}) \right) \\
&= 1 - \frac{1}{2}y^{2} + x - \frac{1}{2}xy^{2} + \frac{1}{2}x^{2} + \frac{1}{6}x^{3} + r_{3}(x, y) \\
&= 1 + x + \frac{1}{2}x^{2} - \frac{1}{2}y^{2} + \frac{1}{6}x^{3} - \frac{1}{2}xy^{2} + r_{3}(x, y)
\end{aligned}
$$

En conclusión:
$$
e^{x}\cos(y) = 1 + x + \frac{1}{2}x^{2} - \frac{1}{2}y^{2} + \frac{1}{6}x^{3} - \frac{1}{2}xy^{2} + r_{3}(x, y)
$$

### Parte c
Nuevamente, consideramos la composición de desarrollos de Taylor: $xy$ ya es un polinomio, así que resta componerlo con el desarrollo de Taylor de $\log(x + 1)$ (tratándose de un desarrollo de Taylor en una variable):
$$
\log(x + 1 + h) = \log(x + 1) + \frac{1}{x + 1}h - \frac{1}{2(x + 1)^{2}}h^{2} + \frac{1}{3(x + 1)^{3}}h^{3} + r(h^{3})
$$
Entonces, considerando $x \to 0$:
$$
\log(1 + h) = h - \frac{1}{2}h^{2} + \frac{1}{3}h^{3} + r(h^{3})
$$

Ahora, sustituimos $h = xy$ (es válido, ya que cuando $(x, y) \to (0, 0)$, $h = xy \to 0$):
$$
\log(xy + 1) = xy - \frac{1}{2}x^{2}y^{2} + \frac{1}{3}x^{3}y^{3} + r_{6}(x, y)
$$

Resta deshacernos de los términos de grado mayor a 3.

En conclusión:
$$
\log(xy + 1) = xy + r_{3}(x, y)
$$

---
## Ejercicio 5
Comenzamos calculando las derivadas parciales de primer orden:
$$
\frac{\partial f}{\partial x}(x, y, z) = -\frac{yz}{x^{2}}
$$
$$
\frac{\partial f}{\partial y}(x, y, z) = \frac{z}{x}
$$
$$
\frac{\partial f}{\partial z}(x, y, z) = \frac{y}{x}
$$

Evaluamos las derivadas parciales en $(1, 0, 0)$:
$$
\frac{\partial f}{\partial x}(x, y, z) = -\frac{0}{1^{2}} = 0
$$
$$
\frac{\partial g}{\partial y}(x, y, z) = \frac{0}{1} = 0
$$
$$
\frac{\partial g}{\partial z}(x, y, z) = \frac{0}{1} = 0
$$

Entonces, el diferencial de orden 1 de $f$ en $(1, 0, 0)$ es:
$$
df_{(1, 0, 0)}(x, y, z) = \frac{\partial f}{\partial x}(1, 0, 0) \cdot x + \frac{\partial f}{\partial y}(1, 0, 0) \cdot y + \frac{\partial f}{\partial z}(1, 0, 0) \cdot z = 0
$$

Proseguimos con $d^{2}f_{(1, 0, 0)}(x, y, z)$:
$$
\frac{\partial^{2} f}{\partial x^{2}}(x, y, z) = \frac{2yz}{x^{3}}
$$
$$
\frac{\partial^{2} f}{\partial xy}(x, y, z) = -\frac{z}{x^{2}}
$$
$$
\frac{\partial^{2} f}{\partial xz}(x, y, z) = -\frac{y}{x^{2}}
$$
$$
\frac{\partial f}{\partial y^{2}}(x, y, z) = 0
$$
$$
\frac{\partial f}{\partial yz}(x, y, z) = \frac{1}{x}
$$
$$
\frac{\partial^{2} f}{\partial z^{2}}(x, y, z) = 0
$$

Evaluamos las derivadas parciales en $(1, 0, 0)$:
$$
\frac{\partial^{2} f}{\partial x^{2}}(x, y, z) = \frac{2 \cdot 0}{1^{3}} = 0
$$
$$
\frac{\partial^{2} f}{\partial xy}(x, y, z) = -\frac{0}{1^{2}} = 0
$$
$$
\frac{\partial^{2} f}{\partial xz}(x, y, z) = -\frac{0}{1^{2}} = 0
$$
$$
\frac{\partial f}{\partial yz}(x, y, z) = \frac{1}{1} = 1
$$

Entonces, el diferencial de segundo orden de $f$ en $(0, 0)$ es:
$$
d^{2}f_{(1, 0, 0)}(x, y, z) = \frac{\partial^{2} f}{\partial x^{2}}(1, 0, 0) \cdot x^{2} + 2\frac{\partial^{2} f}{\partial xy}(1, 0, 0) \cdot xy + 2\frac{\partial^{2} f}{\partial xz}(1, 0, 0) \cdot xz + 2\frac{\partial^{2} f}{\partial yz}(1, 0, 0) \cdot yz + \frac{\partial^{2} f}{\partial y^{2}}(1, 0, 0) \cdot y^{2} = 2yz
$$

Concluimos con $d^{3}f_{(1, 0, 0)}(x, y, z)$:

Ahora, consideraremos solo las derivadas parciales que tiene sentido estudiar (que no se anulan a simple vista):
$$
\frac{\partial^{3} f}{\partial xyz}(x, y, z) = -\frac{1}{x^{2}}
$$

Evaluamos las derivadas parciales en $(1, 0, 0)$:
$$
\frac{\partial^{3} f}{\partial xyz}(1, 0, 0) = -\frac{1}{1^{2}} = -1
$$

Entonces, el diferencial de tercer orden de $f$ en $(1, 0, 0)$ es:
$$
d^{3}f_{(1, 0, 0)}(x, y, z) = \frac{\partial^{3} f}{\partial x^{3}}(1, 0, 0) \cdot x^{3} + 3\frac{\partial^{3} f}{\partial x^{2}y}(1, 0, 0) \cdot x^{2}y + 3\frac{\partial^{3} f}{\partial x^{2}z}(1, 0, 0) \cdot x^{2}z + 6\frac{\partial^{3} f}{\partial xyz}(1, 0, 0) \cdot xyz + 3\frac{\partial^{3} f}{\partial xy^{2}}(1, 0, 0) \cdot xy^{2} + \frac{\partial^{3} f}{\partial y^{3}}(1, 0, 0) \cdot y^{3} + 3\frac{\partial^{3} f}{\partial y^{2}z}(1, 0, 0) \cdot y^{2}z + \frac{\partial^{3} f}{\partial z^{3}}(1, 0, 0) \cdot z^{3} = -6xyz
$$

En conclusión, el desarrollo de Taylor de orden 3 de $f$ en $(1, 0, 0)$ es:
$$
\begin{aligned}
f(1 + x, 0 + y, 0 + z) &= f(1, 0, 0) + df_{(1, 0, 0)}(x, y, z) + \frac{1}{2}(d^{2}f_{(1, 0, 0)}(x, y, z)) + \frac{1}{6}(d^{3}f_{(1, 0, 0)}(x, y, z)) + r_{3}(x, y, z) \\
&= 0 + 0 + \frac{1}{2}(2yz) + \frac{1}{6}(-6xyz) + r_{3}(x, y, z) \\
&= yz - xyz + r_{3}(x, y, z) \\
&= yz(1 - x) + r_{3}(x, y, z)
\end{aligned}
$$

En conclusión, el desarrollo de Taylor de grado 3 en $(1, 0, 0)$ de $f$ es:
$$
yz(1 - x) + r_{3}(x, y, z)
$$

---
## Ejercicio 6






---
## Ejercicio 7
En este caso, queremos ver como es la forma general del polinomio de Taylor de las funciones propuestas, para lo que conviene encontrar una expresión general de sus diferenciales.

### Parte a
Sin importar con respecto a que variable derivemos $e^{x + y + z}$, su derivada siempre será $e^{x + y + z}$, y por lo tanto, el valor de la derivada evaluada en $(0, 0, 0)$ siempre será 1.

Es así que, por ejemplo, sus diferenciales de orden 1, 2 y 3 serán:
$$
df_{(0, 0, 0)}(x, y, z) = x + y + z
$$
$$
d^{2}f_{(0, 0, 0)}(x, y, z) = x^{2} + 2xy + 2xz + y^{2} + 2yz + z^{2} = (x + y + z)^{2}
$$
$$
d^{3}f_{(0, 0, 0)}(x, y, z) = x^{3} + 3x^{2}y + 3x^{2}z + 3xy^{2} + 3xz^{2} + 6xyz + y^{3} + 3y^{2}z + 3yz^{2} + z^{3} = (x + y + z)^{3}
$$

Con esta idea general, podemos desarrollar el polinomio de Taylor de grado $n$ de $f$:
$$
\begin{aligned}
f(0 + x, 0 + y, 0 + z) &= f(0, 0) + df_{(0, 0, 0)}(x, y, z) + \frac{1}{2}(d^{2}f_{(0, 0, 0)}(x, y, z)) + \frac{1}{6}(d^{3}f_{(0, 0, 0)}(x, y, z)) + \dots + \frac{1}{n!}(d^{n}f_{(0, 0, 0)}(x, y, z)) + r_{n}(x, y, z) \\
&= 1 + x + y + z + \frac{1}{2}(x + y + z)^{2} + \frac{1}{6}(x + y + z)^{3} + \dots + \frac{1}{n!}(x + y + z)^{n} + r_{n}(x, y, z)
\end{aligned}
$$

En conclusión, el polinomio de Taylor de grado $n$ de $f(x, y, z) = e^{x + y + z}$ en el origen es:
$$
1 + x + y + z + \frac{1}{2}(x + y + z)^{2} + \frac{1}{6}(x + y + z)^{3} + \dots + \frac{1}{n!}(x + y + z)^{n} + r_{n}(x, y, z)
$$

### Parte b
En este caso, hay que considerar lo siguiente: cuando derivamos respecto de $y$, únicamente cambia el factor $\sin(y)$, pues $\cos(x)$ es constante, y viceversa cuando derivamos respecto de $x$.

Entonces, podemos afirmar que:
$$
\frac{\partial^{p} f}{\partial x^{p - k}y^{k}} = (\sin(y))^{(k)}(\cos(x))^{(p - k)}
$$

Y como estamos trabajando en el origen, sabemos que solo sobreviven los términos que tienen ambos cosenos (pues seno se anula en 0).

Por ejemplo:
- Las derivadas parciales solo respecto de $x$ siempre son nulas.
- Las derivadas parciales generales son no nulas si derivan una cantidad impar de veces respecto de $y$, y una cantidad par de veces respecto de $x$.
- El valor de cada derivada parcial evaluada en $(0, 0)$ siempre es 0 (si incluye algún $\sin$), -1 (si la derivada tiene signo negativo), o 1 (en caso contrario).

Desarrollemos algunos diferenciales de ejemplo:
$$
df_{(0, 0)}(x, y) = -\sin(y)\sin(x) + \cos(y)\cos(x) = 1
$$
$$
d^{2}f_{(0, 0)}(x, y) = -\sin(y)\cos(x) - 2\cos(y)\sin(x) - \sin(y)\cos(x) = 0
$$
$$
d^{3}f_{(0, 0)}(x, y) = \sin(y)\sin(x) - 3\cos(y)\cos(x) + 3\sin(y)\sin(x) - \cos(y)\cos(x) = -3 - 1 = -4
$$

NO SE COMO SEGUIRLO.

### Parte d
Si derivamos más de una vez respecto de $x$, la derivada es nula. Por lo tanto, los diferenciales son los siguientes:
$$
df_{(1, 1)}(x, y) = \frac{1}{y}(1, 1) - \frac{x}{y^{2}}(1, 1) = \frac{1}{1} - \frac{1}{1} = 0
$$
$$
d^{2}f_{(0, 0)}(x, y) = 0 - 2\frac{1}{y^{2}} + \frac{2x}{y^{3}} = -\frac{2}{1} + \frac{2}{1} = 0
$$
$$
d^{3}f_{(0, 0)}(x, y) = 0 + 0 + 3\frac{2}{y^{3}} - \frac{6x}{y^{4}} = \frac{6}{1} - \frac{6}{1} = 0
$$
Como vemos, todos los diferenciales parecen anularse. Esto se da ya que siempre sobreviven solo dos derivadas parciales:
$$
\frac{\partial^{n} f}{\partial xy^{n - 1}} = (-1)^{n - 1} \frac{(n - 1)!}{y^{n}} \cdot n = (-1)^{n - 1} \frac{n!}{y^{n}} = (-1)^{n - 1} n!
$$
$$
\frac{\partial^{n} f}{\partial y^{n}} = (-1)^{n} \frac{n!}{y^{n + 1}} = (-1)^{n} n!
$$

En conclusión, el polinomio de Taylor de grado $n$ de $f(x, y) = \frac{x}{y}$ en el punto $(1, 1)$ es:
$$
\begin{aligned}
f(1 + x, 1 + y) &= f(1, 1) + df_{(1, 1)}(x, y, z) + \frac{1}{2}(d^{2}f_{(1, 1)}(x, y, z)) + \dots + \frac{1}{n!}(d^{n}f_{(1, 1)}(x, y, z)) + r_{n}(x, y) \\
&= 1 + 0 + \frac{1}{2}(0) + \dots + \frac{1}{n!}(0) + r_{n}(x, y) \\
&= 1 + r_{n}(x, y)
\end{aligned}
$$

---
## Ejercicio 8
En este caso, determinaremos el polinomio de grado tres de $\sin(x + y^{2})$ (por composición) y el de $e^{x^{2}}$ (también por composición), y luego sumaremos ambos resultados:
$$
\sin(u) = 0 + u - \frac{0}{2}u^{2} - \frac{1}{6}u^{3} + r(u^{3}) = u - \frac{1}{6}u^{3} + r(u^{3})
$$
$$
\implies \sin(x + y^{2}) = x + y^{2} - \frac{1}{6}(x + y^{2})^{3} + r_{3}(x, y) = x + y^{2} - \frac{1}{6}x^{3} + r_{3}(x, y)
$$
$$
e^{u} = 1 + u + \frac{1}{2}u^{2} + \frac{1}{6}u^{3} + r(u^{3})
$$
$$
\implies e^{x^{2}} = 1 + x^{2} + \frac{1}{2}(x^{2})^{2} + \frac{1}{6}(x^{2})^{3} + r(x^{6}) = 1 + x^{2} + r(x^{2})
$$

Entonces, concluimos desarrollando la suma de ambos polinomios:
$$
\sin(x + y^{2}) + e^{x^{2}} = 1 + x + x^{2} + y^{2} - \frac{1}{6}x^{3} + r_{3}(x, y)
$$

En conclusión, la respuesta correcta es la d.

---
## Ejercicio 9
Desarrollamos el polinomio de Taylor de grado tres de $f(x, y) = \log(1 + x + 3y)$ en un entorno de $(0, 0)$:

Como la función es perfectamente diferenciable en dicho punto, sabemos que existen sus derivadas parciales de primer orden, y las mismas son continuas en el $(0, 0)$, así que calculemos:
$$
\begin{aligned}
\frac{\partial f}{\partial x}(x, y) &= (\log(1 + x + 3y))' \text{ considerando } y \text{ una constante} \\
&= \frac{1}{1 + x + 3y} \cdot (1 + x + 3y)' \\
&= \frac{1}{1 + x + 3y}
\end{aligned}
$$
$$
\implies \frac{\partial f}{\partial y}(x, y) = \frac{3}{1 + x + 3y}
$$
Ahora, evaluamos las derivadas parciales en el $(0, 0)$:
$$
\begin{aligned}
\frac{\partial f}{\partial x}(0, 0) &= \frac{1}{1 + 0 + 3 \cdot 0} = 1 \\
\frac{\partial f}{\partial y}(0, 0) &= \frac{3}{1 + 0 + 3 \cdot 0} = 3
\end{aligned}
$$

Entonces podemos expresar el diferencial de orden 1 en el punto $(0, 0)$:
$$
df_{(0, 0)}(x, y) = x + 3y
$$

Como vemos, las derivadas parciales son continuas en $(0, 0)$, por lo que procedamos a calcular las derivadas parciales de segundo orden (calculando solo uno de los términos cruzados, ya que serán iguales considerando que las derivadas parciales de segundo orden son continuas):
$$
\begin{aligned}
\frac{\partial^{2} f}{\partial x^{2}}(x, y) &= \left( \frac{1}{1 + x + 3y} \right)' \text{ considerando } y \text{ una constante} \\
&= -\frac{1}{(1 + x + 3y)^{2}}
\end{aligned}
$$
$$
\implies \frac{\partial^{2} f}{\partial xy}(x, y) = -\frac{3}{(1 + x + 3y)^{2}}
$$
$$
\begin{aligned}
\frac{\partial^{2} f}{\partial y^{2}}(x, y) &= \left( \frac{3}{1 + x + 3y} \right)' \text{ considerando } x \text{ una constante} \\
&= -\frac{9}{(1 + x + 3y)^{2}}
\end{aligned}
$$
$$
\begin{aligned}
\frac{\partial^{2} f}{\partial xx}(0, 0) &= -\frac{1}{(1 + 0 + 3 \cdot 0)^{2}} = -\frac{1}{1} = -1 \\
\frac{\partial^{2} f}{\partial xy}(0, 0) &= -\frac{3}{(1 + 0 + 3 \cdot 0)^{2}} = -\frac{3}{1} = -3 \\
\frac{\partial^{2} f}{\partial yy}(0, 0) &= -\frac{9}{(1 + 0 + 3 \cdot 0)^{2}} = -\frac{9}{1} = -9
\end{aligned}
$$

Entonces podemos expresar el diferencial de orden 2 en el punto $(0, 0)$:
$$
d^{2}f_{(0, 0)}(x, y) = -x^{2} -6xy - 9y^{2} = -(x + 3y)^{2}
$$

Finalmente, calculamos las derivadas parciales de tercer orden, considerando que las de segundo orden son continuas en el $(0, 0)$ y por lo tanto podemos derivarlas tranquilamente:
$$
\begin{aligned}
\frac{\partial^{3} f}{\partial x^{3}}(x, y) &= \left( -\frac{1}{(1 + x + 3y)^{2}} \right)' \text{ considerando } y \text{ una constante} \\
&= \frac{1 \cdot ((1 + x + 3y)^{2})'}{(1 + x + 3y)^{4}} \\
&= \frac{2(1 + x + 3y) \cdot (1 + x + 3y)'}{(1 + x + 3y)^{4}} \\
&= \frac{2}{(1 + x + 3y)^{3}}
\end{aligned}
$$
$$
\implies \frac{\partial^{2} f}{\partial x^{2}y}(x, y) = \frac{6}{(1 + x + 3y)^{3}}
$$
$$
\begin{aligned}
\frac{\partial^{3} f}{\partial xy^{2}}(x, y) &= \left( -\frac{3}{(1 + x + 3y)^{2}} \right)' \text{ considerando } x \text{ una constante} \\
&= \frac{3 \cdot ((1 + x + 3y)^{2})'}{(1 + x + 3y)^{4}} \\
&= \frac{6(1 + x + 3y) \cdot (1 + x + 3y)'}{(1 + x + 3y)^{4}} \\
&= \frac{18}{(1 + x + 3y)^{3}}
\end{aligned}
$$
$$
\begin{aligned}
\frac{\partial^{3} f}{\partial y^{3}}(x, y) &= \left( -\frac{9}{(1 + x + 3y)^{2}} \right)' \text{ considerando } x \text{ una constante} \\
&= \frac{9 \cdot ((1 + x + 3y)^{2})'}{(1 + x + 3y)^{4}} \\
&= \frac{18(1 + x + 3y) \cdot (1 + x + 3y)'}{(1 + x + 3y)^{4}} \\
&= \frac{54}{(1 + x + 3y)^{3}}
\end{aligned}
$$
$$
\begin{aligned}
\frac{\partial^{3} f}{\partial x^{3}}(0, 0) &= \frac{2}{(1 + 0 + 3 \cdot 0)^{3}} = \frac{2}{(1)^{3}} = 2 \\
\frac{\partial^{3} f}{\partial x^{2}y}(0, 0) &= \frac{6}{(1 + 0 + 3 \cdot 0)^{3}} = \frac{6}{(1)^{3}} = 6 \\
\frac{\partial^{3} f}{\partial xy^{2}}(0, 0) &= \frac{18}{(1 + 0 + 3 \cdot 0)^{3}} = \frac{18}{(1)^{3}} = 18 \\
\frac{\partial^{3} f}{\partial y^{3}}(0, 0) &= \frac{54}{(1 + 0 + 3 \cdot 0)^{3}} = \frac{54}{(1)^{3}} = 54
\end{aligned}
$$

Entonces podemos expresar el diferencial de orden 3 en el punto $(0, 0)$:
$$
d^{3}f_{(0, 0)}(x, y) = 2x^{3} + 18x^{2}y + 54xy^{2} + 54y^{3} = 2(x^{3} + 9x^{2}y + 27xy^{2} + 27y^{3}) = 2(x + 3y)^{3}
$$

Finalmente, expresamos el polinomio de Taylor de grado 3:
$$
\begin{aligned}
f(0 + x, 0 + y) &= f(0, 0) + df_{(0, 0)}(x, y) + \frac{1}{2} \cdot d^{2}f_{(0, 0)}(x, y) + \frac{1}{3!} \cdot d^{3}f_{(0, 0)}(x, y) + r_{3}(x, y) \\
f(x, y) &= 0 + x + 3y + \frac{1}{2} \cdot (-(x + 3y)^{2}) + \frac{1}{3!} \cdot (2(x + 3y)^{3}) + r_{3}(x, y) \\
&= x + 3y - \frac{1}{2} \cdot (x + 3y)^{2} + \frac{1}{3} \cdot (x + 3y)^{3} + r_{3}(x, y) 
\end{aligned}
$$

En conclusión, la opción correcta es la a.
