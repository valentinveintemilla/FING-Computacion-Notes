# 1 - Ejercicios del práctico
## Ejercicio 1
En este caso, tenemos que calcular las derivadas parciales de las funciones presentadas:
$$
\begin{align}
&\frac{\partial f}{\partial x} (x, y) \\
&\frac{\partial f}{\partial y} (x, y)
\end{align}
$$
Luego, tenemos que estudiar en que puntos existen las derivadas parciales (en que puntos están bien definidas las funciones resultantes).

$$
ax^{\alpha} + by^{\beta}
$$
Determinamos las derivadas parciales:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= \lim_{ h \to 0 } \frac{f(x + h, y) - f(x, y)}{h} \\
&= \lim_{ h \to 0 } \frac{a(x + h)^{\alpha} + \cancel{ by^{\beta} } - ax^{\alpha} - \cancel{ by^{\beta} }}{h} \\
&= \lim_{ h \to 0 } \frac{a(x + h)^{\alpha} - ax^{\alpha}}{h} \\
&= a \cdot \lim_{ h \to 0 } \frac{x^{\alpha}\left( \left( 1 + \frac{h}{x} \right)^{\alpha} - 1 \right)}{h}
\end{align}
$$
Ahora, realizamos el siguiente cambio de variable: $u = \frac{h}{x} \implies h = u \cdot x$. De esta forma, cuando $h \to 0$, tenemos que $u \to 0$
$$
\begin{align}
a \cdot \lim_{ u \to 0 } \frac{x^{\alpha}\left( \left( 1 + u \right)^{\alpha} - 1 \right)}{u \cdot x} &= a \cdot \lim_{ u \to 0 } \frac{x^{\alpha - 1}\left( \left( 1 + u \right)^{\alpha} - 1 \right)}{u} \\
&= ax^{\alpha - 1} \cdot \lim_{ u \to 0 } \frac{\left( 1 + u \right)^{\alpha} - 1}{u} \\
&= ax^{\alpha - 1} \cdot \lim_{ u \to 0 } \frac{(\left( 1 + u \right)^{\alpha} - 1)'}{(u)'} \\
&= ax^{\alpha - 1} \cdot \lim_{ u \to 0 } \frac{\alpha \cdot \left( 1 + u \right)^{\alpha - 1}}{1} \\
&= ax^{\alpha - 1} \cdot \alpha \\
&= a \cdot \alpha x^{\alpha - 1}
\end{align}
$$
Proseguimos con la derivada parcial respecto a $y$:
$$
\begin{align}
\frac{\partial f}{\partial y} (x, y) &= \lim_{ h \to 0 } \frac{f(x, y + h) - f(x, y)}{h} \\
&= \lim_{ h \to 0 } \frac{\cancel{ ax^{\alpha} } + b(y + h)^{\beta} - \cancel{ ax^{\alpha} } - by^{\beta}}{h} \\
&= \lim_{ h \to 0 } \frac{b(y + h)^{\beta} - by^{\beta}}{h} \\
&= b \cdot \lim_{ h \to 0 } \frac{y^{\beta}\left( \left( 1 + \frac{h}{y} \right)^{\beta} - 1 \right)}{h}
\end{align}
$$
Realizamos el mismo cambio de variable:
$$
\begin{align}
b \cdot \lim_{ u \to 0 } \frac{y^{\beta}\left( \left( 1 + u \right)^{\beta} - 1 \right)}{u \cdot y} &= a \cdot \lim_{ u \to 0 } \frac{y^{\beta - 1}\left( \left( 1 + u \right)^{\beta} - 1 \right)}{u} \\
&= by^{\beta - 1} \cdot \lim_{ u \to 0 } \frac{\left( 1 + u \right)^{\beta} - 1}{u} \\
&= by^{\beta - 1} \cdot \lim_{ u \to 0 } \frac{(\left( 1 + u \right)^{\beta} - 1)'}{(u)'} \\
&= by^{\beta - 1} \cdot \lim_{ u \to 0 } \frac{\beta \cdot \left( 1 + u \right)^{\beta - 1}}{1} \\
&= by^{\beta - 1} \cdot \beta \\
&= b \cdot \beta y^{\beta - 1}
\end{align}
$$

Entonces, las derivadas parciales de la función son:
$$
\begin{align}
&\frac{\partial f}{\partial x} (x, y) = a \cdot \alpha x^{\alpha - 1} \\
&\frac{\partial f}{\partial y} (x, y) = b \cdot \beta y^{\beta - 1}
\end{align}
$$

Finalmente, si estudiamos ambas funciones, podemos ver que ambas están perfectamente definidas para cualquier par de coordenadas $(x, y)$, por lo que las derivadas parciales existen $\forall (x, y) \in \mathbb{R}^{2}$.

A partir de ahora, calcularemos las derivadas parciales sin la definición. En su lugar, derivaremos de forma normal (como en funciones de una variable), considerando la otra variable (respecto a la cual no estamos derivando) como una constante.

$$
\frac{3x}{y} + \frac{4y}{x}
$$
Determinamos las derivadas parciales:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= \left( \frac{3x}{y} + \frac{4y}{x} \right)' \text{ considerando y una constante} \\
&= \frac{3}{y} - \frac{4y}{x^{2}}
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y} (x, y) &= \left( \frac{3x}{y} + \frac{4y}{x} \right)' \text{ considerando x una constante} \\
&= -\frac{3x}{y^{2}} + \frac{4}{x}
\end{align}
$$

Entonces, las derivadas parciales de la función son:
$$
\begin{align}
&\frac{\partial f}{\partial x} (x, y) = \frac{3}{y} - \frac{4y}{x^{2}} \\
&\frac{\partial f}{\partial y} (x, y) = -\frac{3x}{y^{2}} + \frac{4}{x}
\end{align}
$$

Finalmente, si estudiamos ambas funciones, podemos ver que ambas presentan problemas cuando alguna de las dos variables se anula (en los ejes del plano $\mathbb{R}^{2}$). De esta manera, concluimos que las derivadas parciales existen $\forall (x, y) \in \{ (x, y) \in \mathbb{R}^{2} : x \neq 0 \land y \neq 0 \}$.

$$
x^{2} y^{\frac{3}{2}}
$$
Determinamos las derivadas parciales:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= (x^{2} y^{\frac{3}{2}})' \text{ considerando y una constante} \\
&= 2x y^{\frac{3}{2}} + x^{2} \cdot 0 \\
&= 2x y^{\frac{3}{2}}
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y} (x, y) &= \left( x^{2} y^{\frac{3}{2}} \right)' \text{ considerando x una constante} \\
&= 0 \cdot y^{\frac{3}{2}} + \frac{3}{2}x^{2} y^{\frac{1}{2}} \\
&= \frac{3}{2}x^{2} \sqrt{ y }
\end{align}
$$

Entonces, las derivadas parciales de la función son:
$$
\begin{align}
&\frac{\partial f}{\partial x} (x, y) = 2x y^{\frac{3}{2}} \\
&\frac{\partial f}{\partial y} (x, y) = \frac{3}{2}x^{2} \sqrt{ y }
\end{align}
$$

Finalmente, si estudiamos ambas funciones, podemos ver que ambas presentan problemas cuando $y < 0$, puesto que tenemos números complejos. De esta manera, concluimos que las derivadas parciales existen $\forall (x, y) \in \{ (x, y) \in \mathbb{R}^{2} : y \geq 0 \}$ o $\forall (x, y) \in \mathbb{C}^{2}$.

$$
\arctan(xy)
$$
Determinamos las derivadas parciales:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= (\arctan(xy))' \text{ considerando y una constante} \\
&= \frac{1}{1 + x^{2}y^{2}} \cdot (xy)' \\
&= \frac{y}{1 + x^{2}y^{2}}
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y} (x, y) &= (\arctan(xy))' \text{ considerando x una constante} \\
&= \frac{1}{1 + x^{2}y^{2}} \cdot (xy)' \\
&= \frac{x}{1 + x^{2}y^{2}}
\end{align}
$$

Entonces, las derivadas parciales de la función son:
$$
\begin{align}
&\frac{\partial f}{\partial x} (x, y) = \frac{y}{1 + x^{2}y^{2}} \\
&\frac{\partial f}{\partial y} (x, y) = \frac{x}{1 + x^{2}y^{2}}
\end{align}
$$

Finalmente, si estudiamos ambas funciones, podemos ver que ambas presentan están perfectamente definidas, ya que el numerador nunca se anula ($1 + x^{2}y^{2} \geq 1, \forall (x, y) \in \mathbb{R}^{2}$). De esta manera, concluimos que las derivadas parciales existen $\forall (x, y) \in \mathbb{R}^{2}$.

$$
\log\left( x + \frac{y}{x^{2}} \right)
$$
Determinamos las derivadas parciales:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= \left( \log\left( x + \frac{y}{x^{2}} \right) \right)' \text{ considerando y una constante} \\
&= \frac{1}{x + \frac{y}{x^{2}}} \cdot \left( x + \frac{y}{x^{2}} \right)' \\
&= \frac{1 - \frac{2y}{x^{3}}}{x + \frac{y}{x^{2}}} \\
&= \frac{\left( 1 - \frac{2y}{x^{3}} \right) \cdot x^{3}}{\left( x + \frac{y}{x^{2}} \right) \cdot x^{3}} \\
&= \frac{x^{3} - 2y}{x^{4} + xy} \\
&= \frac{x^{3} - 2y}{x(x^{3} + y)}
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y} (x, y) &= \left( \log\left( x + \frac{y}{x^{2}} \right) \right)' \text{ considerando x una constante} \\
&= \frac{1}{x + \frac{y}{x^{2}}} \cdot \left( x + \frac{y}{x^{2}} \right)' \\
&= \frac{\frac{1}{x^{2}}}{x + \frac{y}{x^{2}}} \\
&= \frac{\frac{1}{x^{2}} \cdot x^{2}}{\left( x + \frac{y}{x^{2}} \right) \cdot x^{2}} \\
&= \frac{1}{x^{3} + y}
\end{align}
$$

Entonces, las derivadas parciales de la función son:
$$
\begin{align}
&\frac{\partial f}{\partial x} (x, y) = \frac{x^{3} - 2y}{x(x^{3} + y)} \\
&\frac{\partial f}{\partial y} (x, y) = \frac{1}{x^{3} + y}
\end{align}
$$

Finalmente, si estudiamos ambas funciones, podemos ver que ambas presentan problemas cuando el denominador se anula:
- $\frac{x^{3} - 2y}{x(x^{3} + y)}$ no está definida cuando $x = 0$ o $x^{3} + y = 0 \implies y = -x^{3}$
- $\frac{1}{x^{3} + y}$ no está definida cuando $x^{3} + y = 0 \implies y = -x^{3}$

De esta manera, concluimos que las derivadas parciales existen $\forall (x, y) \in \{ (x, y) \in \mathbb{R}^{2} : x \neq 0 \land y \neq -x^{3} \}$.

$$
e^{y} \sin(x)
$$
Determinamos las derivadas parciales:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= (e^{y} \sin(x))' \text{ considerando y una constante} \\
&= 0 \cdot \sin(x) + e^{y} \cos(x) \cdot (x)' \\
&= e^{y} \cos(x)
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y} (x, y) &= (e^{y} \sin(x))' \text{ considerando x una constante} \\
&= e^{y} \cdot (y)' \sin(x) + e^{y} \cos(x) \cdot 0 \\
&= e^{y} \sin(x)
\end{align}
$$

Entonces, las derivadas parciales de la función son:
$$
\begin{align}
&\frac{\partial f}{\partial x} (x, y) = e^{y} \cos(x) \\
&\frac{\partial f}{\partial y} (x, y) = e^{y} \sin(x)
\end{align}
$$

Finalmente, si estudiamos ambas funciones, podemos ver que ambas están perfectamente definidas para cualquier par de coordenadas, pues tanto $e^{y}$ como $\sin(x)$ y $\cos(x)$ son funciones continuas, por lo que las derivadas parciales existen $\forall (x, y) \in \mathbb{R}^{2}$.

---
## Ejercicio 2
Básicamente, para cada una de las funciones presentadas, tenemos que calcular las funciones de las derivadas parciales de primer y segundo orden, lo que quiere decir, para cada $f(x, y)$, calcular:
$$
\begin{align}
&\frac{\partial f}{\partial x} (x, y) \\
&\frac{\partial f}{\partial y} (x, y) \\
&\frac{\partial f}{\partial x^{2}} (x, y) \\
&\frac{\partial f}{\partial y^{2}} (x, y) \\
&\frac{\partial^{2} f}{\partial xy} (x, y) = \frac{\partial f}{\partial x} (x, y) \left( \frac{\partial f}{\partial y} (x, y) \right) \\
&\frac{\partial^{2} f}{\partial yx} (x, y) = \frac{\partial f}{\partial y} (x, y) \left( \frac{\partial f}{\partial x} (x, y) \right)
\end{align}
$$

### Parte a
$$
xy
$$
Determinamos las derivadas parciales de primer orden:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= \lim_{ h \to 0 } \frac{f(x + h, y) - f(x, y)}{h} \\
&= \lim_{ h \to 0 } \frac{(x + h)y - xy}{h} \\
&= \lim_{ h \to 0 } \frac{\cancel{ xy } + hy - \cancel{ xy }}{h} \\
&= \lim_{ h \to 0 } \frac{hy}{h} \\
&= \lim_{ h \to 0 } y \\
&= y
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y} (x, y) &= \lim_{ h \to 0 } \frac{f(x, y + h) - f(x, y)}{h} \\
&= \lim_{ h \to 0 } \frac{x(y + h) - xy}{h} \\
&= \lim_{ h \to 0 } \frac{\cancel{ xy } + xh - \cancel{ xy }}{h} \\
&= \lim_{ h \to 0 } \frac{xh}{h} \\
&= \lim_{ h \to 0 } x \\
&= x
\end{align}
$$

Pasamos a las derivadas parciales de segundo orden:
$$
\begin{align}
\frac{\partial f}{\partial x^{2}} (x, y) &= \lim_{ h \to 0 } \frac{\frac{\partial f}{\partial x}(x + h, y) - \frac{\partial f}{\partial x}(x, y)}{h} \\
&= \lim_{ h \to 0 } \frac{\cancel{ y } - \cancel{ y }}{h} \\
&= \lim_{ h \to 0 } \frac{0}{h} \\
&= 0
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y^{2}} (x, y) &= \lim_{ h \to 0 } \frac{\frac{\partial f}{\partial y}(x, y + h) - \frac{\partial f}{\partial y}(x, y)}{h} \\
&= \lim_{ h \to 0 } \frac{\cancel{ x } - \cancel{ x }}{h} \\
&= \lim_{ h \to 0 } \frac{0}{h} \\
&= 0
\end{align}
$$
$$
\begin{align}
\frac{\partial^{2} f}{\partial xy} (x, y) &= \lim_{ h \to 0 } \frac{\frac{\partial f}{\partial y}(x + h, y) - \frac{\partial f}{\partial y}(x, y)}{h} \\
&= \lim_{ h \to 0 } \frac{\cancel{ x } + h - \cancel{ x }}{h} \\
&= \lim_{ h \to 0 } \frac{h}{h} \\
&= \lim_{ h \to 0 } 1 \\
&= 1
\end{align}
$$
$$
\begin{align}
\frac{\partial^{2} f}{\partial yx} (x, y) &= \lim_{ h \to 0 } \frac{\frac{\partial f}{\partial x}(x, y + h) - \frac{\partial f}{\partial x}(x, y)}{h} \\
&= \lim_{ h \to 0 } \frac{\cancel{ y } + h - \cancel{ y }}{h} \\
&= \lim_{ h \to 0 } \frac{h}{h} \\
&= \lim_{ h \to 0 } 1 \\
&= 1
\end{align}
$$
Como vemos, $\frac{\partial f}{\partial xy} (x, y) = \frac{\partial f}{\partial yx} (x, y)$, aunque pasa si $f$ es de clase $C^{2}$. Este es un resultado que se puede probar y lo aprovecharemos para no calcular la misma derivada parcial dos veces.

En conclusión:
$$
\begin{align}
&\frac{\partial f}{\partial x} (x, y) = y \\
&\frac{\partial f}{\partial y} (x, y) = x \\
&\frac{\partial f}{\partial x^{2}} (x, y) = 0 \\
&\frac{\partial f}{\partial y^{2}} (x, y) = 0 \\
&\frac{\partial^{2} f}{\partial xy} (x, y) = \frac{\partial^{2} f}{\partial yx} (x, y) = 1
\end{align}
$$

### Parte b
$$
\log(xy)
$$
Determinamos las derivadas parciales de primer orden:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= \lim_{ h \to 0 } \frac{f(x + h, y) - f(x, y)}{h} \\
&= \lim_{ h \to 0 } \frac{\log((x + h)y) - \log(xy)}{h} \\
&= \lim_{ h \to 0 } \frac{\log(xy + hy) - \log(xy)}{h} \\
&= \lim_{ h \to 0 } \frac{\log\left( \frac{xy + hy}{xy} \right)}{h} \\
&= \lim_{ h \to 0 } \frac{\log\left( 1 + \frac{h}{x} \right)}{h} \\
&= \lim_{ h \to 0 } \frac{\frac{h}{x}}{h} \\
&= \lim_{ h \to 0 } \frac{1}{x} \\
&= \frac{1}{x}
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y} (x, y) &= \lim_{ h \to 0 } \frac{f(x, y + h) - f(x, y)}{h} \\
&= \lim_{ h \to 0 } \frac{\log(x(y + h)) - \log(xy)}{h} \\
&= \lim_{ h \to 0 } \frac{\log(xy + xh) - \log(xy)}{h} \\
&= \lim_{ h \to 0 } \frac{\log\left( \frac{xy + xh}{xy} \right)}{h} \\
&= \lim_{ h \to 0 } \frac{\log\left( 1 + \frac{h}{y} \right)}{h} \\
&= \lim_{ h \to 0 } \frac{\frac{h}{y}}{h} \\
&= \lim_{ h \to 0 } \frac{1}{y} \\
&= \frac{1}{y}
\end{align}
$$

Pasamos a las derivadas parciales de segundo orden:
$$
\begin{align}
\frac{\partial f}{\partial x^{2}} (x, y) &= \lim_{ h \to 0 } \frac{\frac{\partial f}{\partial x}(x + h, y) - \frac{\partial f}{\partial x}(x, y)}{h} \\
&= \lim_{ h \to 0 } \frac{\frac{1}{x + h} - \frac{1}{x}}{h} \\
&= \lim_{ h \to 0 } \frac{\frac{\cancel{ x } - \cancel{ x } - h}{x^{2} + xh}}{h} \\
&= \lim_{ h \to 0 } \frac{-\frac{h}{x^{2} + xh}}{h} \\
&= \lim_{ h \to 0 } -\frac{1}{x^{2} + xh} \\
&= -\frac{1}{x^{2}}
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y^{2}} (x, y) &= \lim_{ h \to 0 } \frac{\frac{\partial f}{\partial y}(x, y + h) - \frac{\partial f}{\partial y}(x, y)}{h} \\
&= \lim_{ h \to 0 } \frac{\frac{1}{y + h} - \frac{1}{y}}{h} \\
&= \lim_{ h \to 0 } \frac{\frac{\cancel{ y } - \cancel{ y } - h}{y^{2} + yh}}{h} \\
&= \lim_{ h \to 0 } \frac{-\frac{h}{y^{2} + yh}}{h} \\
&= \lim_{ h \to 0 } -\frac{1}{y^{2} + yh} \\
&= -\frac{1}{y^{2}}
\end{align}
$$
$$
\begin{align}
\frac{\partial^{2} f}{\partial xy} (x, y) &= \lim_{ h \to 0 } \frac{\frac{\partial f}{\partial y}(x + h, y) - \frac{\partial f}{\partial y}(x, y)}{h} \\
&= \lim_{ h \to 0 } \frac{\cancel{ \frac{1}{y} } - \cancel{ \frac{1}{y} }}{h} \\
&= \lim_{ h \to 0 } \frac{0}{h} \\
&= 0
\end{align}
$$
Entonces:
$$
\frac{\partial^{2} f}{\partial yx} (x, y) = 0
$$
Vemos que cuando las funciones tratan de igual forma a $x$ e $y$, sus derivadas parciales, tanto de primer grado como de segundo grado, coinciden, simplemente cambiando la variable según sea el caso.

En conclusión:
$$
\begin{align}
&\frac{\partial f}{\partial x} (x, y) = \frac{1}{x} \\
&\frac{\partial f}{\partial y} (x, y) = \frac{1}{y} \\
&\frac{\partial f}{\partial x^{2}} (x, y) = -\frac{1}{x^{2}} \\
&\frac{\partial f}{\partial y^{2}} (x, y) = -\frac{1}{y^{2}} \\
&\frac{\partial^{2} f}{\partial xy} (x, y) = \frac{\partial^{2} f}{\partial yx} (x, y) = 0
\end{align}
$$

A partir de ahora, calcularemos las derivadas parciales sin la definición. En su lugar, derivaremos de forma normal (como en funciones de una variable), considerando la otra variable (respecto a la cual no estamos derivando) como una constante.

### Parte c
$$
\sin(x^{2} + y^{2})
$$
Determinamos las derivadas parciales de primer orden:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= (\sin(x^{2} + y^{2}))' \text{ considerando y una constante} \\
&= \cos(x^{2} + y^{2}) \cdot (x^{2} + y^{2})' \\
&= 2x \cos(x^{2} + y^{2})
\end{align}
$$
Como la función trata "de igual forma" a $x$ e $y$:
$$
\frac{\partial f}{\partial y} (x, y) = 2y \cos(x^{2} + y^{2})
$$

Pasamos a las derivadas parciales de segundo orden:
$$
\begin{align}
\frac{\partial f}{\partial x^{2}} (x, y) &= (2x \cos(x^{2} + y^{2}))' \text{ considerando y una constante} \\
&= 2 \cos(x^{2} + y^{2}) - 2x \sin(x^{2} + y^{2}) \cdot (x^{2} + y^{2})' \\
&= 2 \cos(x^{2} + y^{2}) - 4x^{2} \sin(x^{2} + y^{2})
\end{align}
$$
$$
\implies \frac{\partial f}{\partial y^{2}} (x, y) = 2 \cos(x^{2} + y^{2}) - 4y^{2} \sin(x^{2} + y^{2})
$$
$$
\begin{align}
\frac{\partial^{2} f}{\partial xy} (x, y) &= (2y \cos(x^{2} + y^{2}))' \text{ considerando y una constante} \\
&= \cancel{ 0 \cdot \cos(x^{2} + y^{2}) } - 2y \sin(x^{2} + y^{2}) \cdot (x^{2} + y^{2})' \\
&= -4xy \sin(x^{2} + y^{2})
\end{align}
$$
$$
\implies \frac{\partial^{2} f}{\partial yx} (x, y) = -4xy \sin(x^{2} + y^{2})
$$

En conclusión:
$$
\begin{align}
&\frac{\partial f}{\partial x} (x, y) = 2x \cos(x^{2} + y^{2}) \\
&\frac{\partial f}{\partial y} (x, y) = 2y \cos(x^{2} + y^{2}) \\
&\frac{\partial f}{\partial x^{2}} (x, y) = 2 \cos(x^{2} + y^{2}) - 4x^{2} \sin(x^{2} + y^{2}) \\
&\frac{\partial f}{\partial y^{2}} (x, y) = 2 \cos(x^{2} + y^{2}) - 4y^{2} \sin(x^{2} + y^{2}) \\
&\frac{\partial^{2} f}{\partial xy} (x, y) = \frac{\partial^{2} f}{\partial yx} (x, y) = -4xy \sin(x^{2} + y^{2})
\end{align}
$$

---
## Ejercicio 3
Queremos verificar que $u(x, t) = e^{-a^{2} k^{2} t} \sin(kx)$ satisface la ecuación del calor: $u_{t} = a^{2}u_{xx}$

Básicamente, tenemos que verificar que:
$$
\frac{\partial u}{\partial t} (x, t) = a^{2} \cdot \frac{\partial u}{\partial x^{2}} (x, t)
$$
Verifiquémoslo:
$$
\begin{align}
\frac{\partial u}{\partial t} (x, t) &= (e^{-a^{2} k^{2} t} \sin(kx))' \text{ (con x como constante)} \\
&= (-a^{2} k^{2} t)' \cdot e^{-a^{2} k^{2} t} \sin(kx) + e^{-a^{2} k^{2} t} \cos(kx) \cdot (kx)' \\
&= -a^{2} k^{2} e^{-a^{2} k^{2} t} \sin(kx) + \cancel{ e^{-a^{2} k^{2} t} \cos(kx) \cdot 0 } \\
&= -a^{2} k^{2} e^{-a^{2} k^{2} t} \sin(kx)
\end{align}
$$
$$
\begin{align}
a^{2} \cdot \frac{\partial u}{\partial x^{2}} (x, t) &= a^{2} \cdot (e^{-a^{2} k^{2} t} \sin(kx))''' \text{ (con t como constante)} \\
&= a^{2} \cdot ((-a^{2} k^{2} t)' \cdot e^{-a^{2} k^{2} t} \sin(kx) + e^{-a^{2} k^{2} t} \cos(kx) \cdot (kx)')' \\
&= a^{2} \cdot (\cancel{ 0 \cdot e^{-a^{2} k^{2} t} \sin(kx) } + e^{-a^{2} k^{2} t} \cos(kx) \cdot k)' \\
&= a^{2} \cdot (k e^{-a^{2} k^{2} t} \cos(kx))' \\
&= a^{2} \cdot (\cancel{ (-a^{2} k^{2} t)' \cdot k e^{-a^{2} k^{2} t} \cos(kx) } - k e^{-a^{2} k^{2} t} \sin(kx) \cdot (kx)') \\
&= a^{2} \cdot (-k^{2} e^{-a^{2} k^{2} t} \sin(kx)) \\
&= -a^{2} k^{2} e^{-a^{2} k^{2} t} \sin(kx)
\end{align}
$$

En conclusión:
$$
\begin{align}
\frac{\partial u}{\partial t} (x, t) &= -a^{2} k^{2} e^{-a^{2} k^{2} t} \sin(kx) \\
a^{2} \cdot \frac{\partial u}{\partial x^{2}} (x, t) &= -a^{2} k^{2} e^{-a^{2} k^{2} t} \sin(kx)
\end{align} \implies \frac{\partial u}{\partial t} (x, t) = u_{t} = a^{2} \cdot \frac{\partial u}{\partial x^{2}} (x, t) = a^{2} u_{xx}
$$

---
## Ejercicio 4
En este caso, el enfoque será el siguiente:
- Ver si las funciones son continuas en los puntos problematicos.
- Determinar las derivadas direccionales en general.

Para determinar las derivadas direccionales, trataremos de forma particular los puntos problemáticos, aplicando la definición (desarrollo del límite $\frac{\partial f}{\partial v} (x, y) = \lim_{ h \to 0 } \frac{f(x + hv_{1}, y + hv_{2}) - f(x, y)}{h}$, siendo $(x, y)$ el punto problemático).

En cambio, para los puntos regulares, estamos seguros de que son diferenciales, ya que se trata de una combinación (producto, suma, cociente, etc.) de funciones diferenciales. Por esta razón, podemos aplicar la siguiente observación:

Utilizando la notación $\nabla f(x, y) = \left( \frac{\partial f}{\partial x}(x, y), \frac{\partial f}{\partial y}(x, y) \right)$, desarrollaremos el producto interno con el vector genérico $v = (v_{1}, v_{2})$:
$$
\frac{\partial f}{\partial v} = \langle \nabla f(x, y), v \rangle = \frac{\partial f}{\partial x}(x, y)v_{1} + \frac{\partial f}{\partial y}(x, y)v_{2}
$$

Dicha observación deriva del teorema que enuncia todas las implicancias de la diferenciabilidad en un punto.

### Parte a
$$
f(x, y) = \begin{cases}
\frac{xy}{\sqrt{ x^{2} + y^{2} }} &\text{si } (x, y) \neq (0, 0) \\
a &\text{si } (x, y) = (0, 0)
\end{cases}
$$
Estudiamos la función en su punto problemático: $(0, 0)$
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) } \frac{xy}{\sqrt{ x^{2} + y^{2} }} &= \lim_{ r \to 0^{+} } \frac{r^{2} \cos(\theta) \sin(\theta)}{\sqrt{ r^{2} \cos^{2}(\theta) + r^{2} \sin^{2}(\theta) }} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2} \cos(\theta) \sin(\theta)}{\sqrt{ r^{2} (\cos^{2}(\theta) + \sin^{2}(\theta)) }} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2} \cos(\theta) \sin(\theta)}{\sqrt{ r^{2} }} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2} \cos(\theta) \sin(\theta)}{r} \\
&= \lim_{ r \to 0^{+} } r \cos(\theta) \sin(\theta) \\
&= 0
\end{align}
$$

Como vemos, la función es continua en $(0, 0)$ si y solo si $a = 0$.

Ahora, pasamos a analizar las derivadas direccionales en dicho punto:
$$
\begin{align}
\frac{\partial f}{\partial v} (0, 0) &= \lim_{ h \to 0 } \frac{f(0 + hv_{1}, 0 + hv_{2}) - f(0, 0)}{h} \\
&= \lim_{ h \to 0 } \frac{\frac{h^{2}v_{1}v_{2}}{\sqrt{ h^{2}v_{1}^{2} + h^{2}v_{2}^{2} }} - a}{h} \\
&= \lim_{ h \to 0 } \frac{\frac{h^{2}v_{1}v_{2}}{\sqrt{ h^{2}(v_{1}^{2} + v_{2}^{2}) }} - a}{h} \\
&= \lim_{ h \to 0 } \frac{\frac{h^{2}v_{1}v_{2}}{h\sqrt{ v_{1}^{2} + v_{2}^{2} }} - a}{h} \\
&= \lim_{ h \to 0 } \frac{\frac{hv_{1}v_{2}}{\sqrt{ v_{1}^{2} + v_{2}^{2} }} - a}{h} \\
&= \lim_{ h \to 0 } \frac{\frac{hv_{1}v_{2}}{\sqrt{ v_{1}^{2} + v_{2}^{2} }}}{h} - \frac{a}{h} \\
&= \lim_{ h \to 0 } \frac{v_{1}v_{2}}{\sqrt{ v_{1}^{2} + v_{2}^{2} }} - \frac{a}{h}
\end{align}
$$
Ahora, si la función es continua, con $a = 0$, entonces las derivadas direccionales existen en $(0, 0)$ y valen $\frac{v_{1}v_{2}}{\sqrt{ v_{1}^{2} + v_{2}^{2} }}$.
En cambio, si $a \neq 0$, tenemos que las derivadas direccionales tienden a $-\infty$ cuando $h \to 0^{+}$ y $+\infty$ cuando $h \to 0^{-}$, por lo que no existen.

Ahora, analicemos las derivadas direccionales en el resto de puntos, donde sabemos que la función es diferenciable.

Primero que nada, determinemos las derivadas parciales:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= \left( \frac{xy}{\sqrt{ x^{2} + y^{2} }} \right)' \text{ considerando y una constante} \\
&= \frac{(xy)' \cdot \sqrt{ x^{2} + y^{2} } - xy \cdot (\sqrt{ x^{2} + y^{2} })'}{x^{2} + y^{2}} \\
&= \frac{y \cdot \sqrt{ x^{2} + y^{2} } - xy \cdot \frac{1}{2\sqrt{ x^{2} + y^{2} }} \cdot (x^{2} + y^{2})'}{x^{2} + y^{2}} \\
&= \frac{y \cdot \sqrt{ x^{2} + y^{2} } - \frac{x^{2}y}{\sqrt{ x^{2} + y^{2} }}}{x^{2} + y^{2}} \\
&= \frac{\cancel{ x^{2}y } + y^{3} - \cancel{ x^{2}y }}{(x^{2} + y^{2})\sqrt{ x^{2} + y^{2} }} \\
&= \frac{y^{3}}{(x^{2} + y^{2})\sqrt{ x^{2} + y^{2} }}
\end{align}
$$
$$
\implies
\frac{\partial f}{\partial y} (x, y) = \frac{x^{3}}{(x^{2} + y^{2})\sqrt{ x^{2} + y^{2} }}
$$
(ya que la función está espejada).

De esta forma, tenemos que
$$
\nabla f(x, y) = \left( \frac{y^{3}}{(x^{2} + y^{2})\sqrt{ x^{2} + y^{2} }}, \frac{x^{3}}{(x^{2} + y^{2})\sqrt{ x^{2} + y^{2} }} \right)
$$

Entonces, para un $v = (v_{1}, v_{2})$ genérico:
$$
\frac{\partial f}{\partial v} = \frac{y^{3}}{(x^{2} + y^{2})\sqrt{ x^{2} + y^{2} }}v_{1} + \frac{x^{3}}{(x^{2} + y^{2})\sqrt{ x^{2} + y^{2} }}v_{2} = \frac{y^{3}v_{1} + x^{3}v_{2}}{(x^{2} + y^{2})\sqrt{ x^{2} + y^{2} }}v_{1}
$$
Como vemos, dicha definición solo presenta problemas en $(0, 0)$.

Por lo tanto, las derivadas direccionales existen $\forall (x, y) \in \mathbb{R}^{2}$, incluyendo el origen si $a = 0$.

### Parte b
$$
f(x, y) = \begin{cases}
\frac{e^{xy} - 1}{x} &\text{si } x \neq 0 \\
y &\text{si } x = 0
\end{cases}
$$
Estudiamos la función en sus puntos problemáticos: $(0, y), \forall y \in \mathbb{R}$ (lo que se corresponde con el eje $y$).
$$
\begin{align}
\lim_{ (x, y) \to (0, y_{0}) } \frac{e^{xy} - 1}{x} &= \lim_{ (x, y) \to (0, y_{0}) } y \cdot \frac{e^{xy} - 1}{xy} \\
&= \lim_{ u \to 0 } y \cdot \frac{e^{u} - 1}{u} \\
&= \lim_{ u \to 0 } y \cdot \frac{(e^{u} - 1)'}{(u)'} \\
&= \lim_{ u \to 0 } y \cdot \frac{e^{u}}{1} \\
&= \lim_{ u \to 0 } y \cdot \frac{e^{u}}{1} \\
&= \lim_{ u \to 0 } y \cdot 1 \\
&= \lim_{ (x, y) \to (0, y_{0}) } y \\
&= y_{0}
\end{align}
$$

Como vemos, la función es continua en los puntos del eje $y$, y el límite equivale a la coordenada en $y$.

Ahora, pasamos a analizar las derivadas direccionales en dichos puntos:
$$
\begin{align}
\frac{\partial f}{\partial v} (0, y_{0}) &= \lim_{ h \to 0 } \frac{f(0 + hv_{1}, y_{0} + hv_{2}) - f(0, y_{0})}{h} \\
&= \lim_{ h \to 0 } \frac{\frac{e^{hv_{1}(y_{0} + hv_{2})} - 1}{hv_{1}} - y_{0}}{h} \\
&= \lim_{ h \to 0 } \frac{e^{hv_{1}(y_{0} + hv_{2})} - 1}{h^{2}v_{1}} - \frac{y_{0}}{h} \\
&= \lim_{ h \to 0 } \frac{e^{hv_{1}(y_{0} + hv_{2})} - 1 - y_{0}hv_{1}}{h^{2}v_{1}} \\
&= \lim_{ h \to 0 } \frac{(e^{hv_{1}(y_{0} + hv_{2})} - 1 - y_{0}hv_{1})'}{(h^{2}v_{1})'} \\
&= \lim_{ h \to 0 } \frac{(v_{1}y_{0} + 2hv_{1}v_{2}) e^{hv_{1}(y_{0} + hv_{2})} - y_{0}v_{1}}{2hv_{1}} \\
&= \lim_{ h \to 0 } \frac{(y_{0} + 2hv_{2}) e^{hv_{1}(y_{0} + hv_{2})} - y_{0}}{2h} \\
&= \lim_{ h \to 0 } \frac{((y_{0} + 2hv_{2}) e^{hv_{1}(y_{0} + hv_{2})} - y_{0})'}{(2h)'} \\
&= \lim_{ h \to 0 } \frac{(y_{0} + 2hv_{2})' e^{hv_{1}(y_{0} + hv_{2})} + (y_{0} + 2hv_{2}) (e^{hv_{1}(y_{0} + hv_{2})})'}{2} \\
&= \lim_{ h \to 0 } \frac{2v_{2} e^{hv_{1}(y_{0} + hv_{2})} + (y_{0} + 2hv_{2}) \cdot (hv_{1}(y_{0} + hv_{2}))' e^{hv_{1}(y_{0} + hv_{2})}}{2} \\
&= \lim_{ h \to 0 } \frac{2v_{2} e^{hv_{1}(y_{0} + hv_{2})} + (v_{1}y_{0}^{2} + 4hv_{1}v_{2}y_{0} + 4h^{2}v_{1}v_{2}^{2}) e^{hv_{1}(y_{0} + hv_{2})}}{2} \\
&= \frac{2v_{2} e^{0} + (v_{1}y_{0}^{2} + 0 + 0) e^{0}}{2} \\
&= \frac{2v_{2} \cdot 1 + (v_{1}y_{0}^{2}) \cdot 1}{2} \\
&= \frac{2v_{2} + v_{1}y_{0}^{2}}{2} \\
&= \frac{1}{2}v_{1}y_{0}^{2} + v_{2}
\end{align}
$$

Como vemos, las derivadas direccionales existen en los puntos de la forma $(0, y_{0})$ y los mismos valen $\frac{\partial f}{\partial v} (0, y_{0}) = \frac{1}{2}v_{1}y_{0}^{2} + v_{2}$

Ahora, analicemos las derivadas direccionales en el resto de puntos, donde sabemos que la función es diferenciable.

Primero que nada, determinemos las derivadas parciales:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= \left( \frac{e^{xy} - 1}{x} \right)' \text{ considerando y una constante} \\
&= \frac{(e^{xy} - 1)' \cdot x - (e^{xy} - 1) \cdot (x)'}{x^{2}} \\
&= \frac{xy e^{xy} - e^{xy} + 1}{x^{2}} \\
&= \frac{(xy - 1) e^{xy} + 1}{x^{2}}
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y} (x, y) &= \left( \frac{e^{xy} - 1}{x} \right)' \text{ considerando x una constante} \\
&= \frac{(e^{xy} - 1)' \cdot x - \cancel{ (e^{xy} - 1) \cdot (x)' }}{x^{2}} \\
&= \frac{x^{2} e^{xy}}{x^{2}} \\
&= e^{xy}
\end{align}
$$

De esta forma, tenemos que
$$
\nabla f(x, y) = \left( \frac{(xy - 1) e^{xy} + 1}{x^{2}}, e^{xy} \right)
$$

Entonces, para un $v = (v_{1}, v_{2})$ genérico:
$$
\frac{\partial f}{\partial v} = \frac{(xy - 1) e^{xy} + 1}{x^{2}}v_{1} + e^{xy}v_{2} = \frac{(xy - 1) e^{xy} v_{1} + v_{1} + x^{2} e^{xy} v_{2}}{x^{2}}
$$
Como vemos, dicha definición solo presenta problemas en los puntos del eje $y$: $(0, y_{0})$.

Por lo tanto, las derivadas direccionales existen $\forall (x, y) \in \mathbb{R}^{2}$, incluyendo los puntos del eje $y$.

### Parte c
$$
f(x, y) = \begin{cases}
\frac{x^{3}}{y} &\text{si } y \neq 0 \\
0 &\text{si } y = 0
\end{cases}
$$
Estudiamos la función en sus puntos problemáticos: $(x, 0), \forall x \in \mathbb{R}$ (lo que se corresponde con el eje $x$).
$$
\begin{align}
\lim_{ (x, y) \to (x_{0}, 0) } \frac{x^{3}}{y} &= \lim_{ r \to 0^{+} } \frac{(r \cos(\theta) + x_{0})^{3}}{r \sin(\theta)} \\
&= \lim_{ r \to 0^{+} } \frac{(r^{2} \cos^{2}(\theta) + 2r \cos(\theta) x_{0} + x_{0}^{2}) \cdot (r \cos(\theta) + x_{0})}{r \sin(\theta)} \\
&= \lim_{ r \to 0^{+} } \frac{r^{3} \cos^{3}(\theta)}{r \sin(\theta)} + \frac{2r^{2} \cos^{2}(\theta) x_{0}}{r \sin(\theta)} + \frac{r \cos(\theta) x_{0}^{2}}{r \sin(\theta)} + \frac{r^{2} \cos^{2}(\theta) x_{0}}{r \sin(\theta)} + \frac{2r \cos(\theta) x_{0}^{2}}{r \sin(\theta)} + \frac{x_{0}^{3}}{r \sin(\theta)} \\
&= \lim_{ r \to 0^{+} } r^{2} \frac{\cos^{3}(\theta)}{\sin(\theta)} + 2r \frac{\cos^{2}(\theta)}{\sin(\theta)} x_{0} + \frac{\cos(\theta)}{\sin(\theta)} x_{0}^{2} + r \frac{\cos^{2}(\theta)}{\sin(\theta)} x_{0} + 2\frac{\cos(\theta)}{\sin(\theta)} x_{0}^{2} + \frac{x_{0}^{3}}{r \sin(\theta)} \\
&= \lim_{ r \to 0^{+} } r^{2} \frac{\cos^{3}(\theta)}{\sin(\theta)} + 3r \frac{\cos^{2}(\theta)}{\sin(\theta)} x_{0} + 3\frac{\cos(\theta)}{\sin(\theta)} x_{0}^{2} + \frac{x_{0}^{3}}{r \sin(\theta)}
\end{align}
$$
Ahora, veamos que pasa según el caso:
- Si $x \neq 0$
En este caso, $x^{3}$ tiende a un numero diferente de 0, mientras que el denominador $y \to 0$. Por esta razón, dependiendo del signo del cociente, el límite tiende a $+\infty$ o $-\infty$ según sea el caso (si nos acercamos por un lado del eje o por el otro). Por lo tanto, la función no es continua.

- Si $x = 0$
En este caso, estudiamos el límite $\lim_{ (x,y) \to (0, 0) } \frac{x^{3}}{y}$. Consideremos primero $y = x$, donde $\frac{x^{3}}{y} = \frac{x^{3}}{x} = x^{2}$, por lo que $\lim_{ (x,y) \to (0, 0) } \frac{x^{3}}{y} = \lim_{ x \to 0 } x^{2} = 0$. Sin embargo, si consideramos $y = x^{3}$, teniendo $\frac{x^{3}}{y} = \frac{x^{3}}{x^{3}} = 1$, el resultado es otro: $\lim_{ (x,y) \to (0, 0) } \frac{x^{3}}{y} = \lim_{ x \to 0 } 1 = 1$. En conclusión, el límite tampoco existe en $(0, 0)$, haciendo que la función no sea continua en $(0, 0)$.

Entonces, esto significa que la función no es continua en los puntos del eje $x$. 

Ahora, pasamos a analizar las derivadas direccionales en dichos puntos:
$$
\begin{align}
\frac{\partial f}{\partial v} (x_{0}, 0) &= \lim_{ h \to 0 } \frac{f(x_{0} + hv_{1}, 0 + hv_{2}) - f(x_{0}, 0)}{h} \\
&= \lim_{ h \to 0 } \frac{\frac{(x_{0} + hv_{1})^{3}}{hv_{2}} - 0}{h} \\
&= \lim_{ h \to 0 } \frac{(x_{0}^{2} + 2hv_{1}x_{0} + h^{2}v_{1}^{2})(x_{0} + hv_{1})}{h^{2}v_{2}} \\
&= \lim_{ h \to 0 } \frac{x_{0}^{3} + 3hv_{1}x_{0}^{2} + 3h^{2}v_{1}^{2}x_{0} + h^{3}v_{1}^{3}}{h^{2}v_{2}} \\
&= \lim_{ h \to 0 } \frac{x_{0}^{3}}{h^{2}v_{2}} + \frac{3v_{1}x_{0}^{2}}{hv_{2}} + \frac{3v_{1}^{2}x_{0}}{v_{2}} + \frac{hv_{1}^{3}}{v_{2}} \\
&= \lim_{ h \to 0 } \frac{x_{0}^{3} + 3hv_{1}x_{0}^{2}}{h^{2}v_{2}} + \frac{3v_{1}^{2}x_{0}}{v_{2}} + \frac{hv_{1}^{3}}{v_{2}}
\end{align}
$$
Ahora, depende del valor de $x_{0}$:
- Si $x_{0} \neq 0$:
$$
\lim_{ h \to 0 } \frac{x_{0}^{3} + 3hv_{1}x_{0}^{2}}{h^{2}v_{2}} + \frac{3v_{1}^{2}x_{0}}{v_{2}} + \frac{hv_{1}^{3}}{v_{2}} = \pm \infty + \frac{3v_{1}^{2}x_{0}}{v_{2}} = \pm \infty
$$
Siendo $\pm \infty$ según el signo de $x_{0}$. Por lo tanto, las derivadas direccionales no existen en los puntos del eje $x$ excluyendo el origen.

- Si $x_{0} = 0$:
$$
\lim_{ h \to 0 } \frac{x_{0}^{3} + 3hv_{1}x_{0}^{2}}{h^{2}v_{2}} + \frac{3v_{1}^{2}x_{0}}{v_{2}} + \frac{hv_{1}^{3}}{v_{2}} = 0
$$
En este caso, las derivadas direccionales están definidos en $(0, 0)$, y valen $0$ sin importar la dirección considerada.

Ahora, analicemos las derivadas direccionales en el resto de puntos, donde sabemos que la función es diferenciable.

Primero que nada, determinemos las derivadas parciales:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= \left( \frac{x^{3}}{y} \right)' \text{ considerando y una constante} \\
&= \frac{(x^{3})' \cdot y - \cancel{ x^{3} \cdot (y)' }}{y^{2}} \\
&= \frac{3x^{2}y}{y^{2}} \\
&= \frac{3x^{2}}{y}
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y} (x, y) &= \left( \frac{x^{3}}{y} \right)' \text{ considerando x una constante} \\
&= \frac{\cancel{ (x^{3})' \cdot y } - x^{3} \cdot (y)'}{y^{2}} \\
&= -\frac{x^{3}}{y^{2}}
\end{align}
$$

De esta forma, tenemos que
$$
\nabla f(x, y) = \left( \frac{3x^{2}}{y}, -\frac{x^{3}}{y^{2}} \right)
$$

Entonces, para un $v = (v_{1}, v_{2})$ genérico:
$$
\frac{\partial f}{\partial v} = \frac{3x^{2}}{y}v_{1} - \frac{x^{3}}{y^{2}}v_{2} = \frac{3x^{2}yv_{1} - x^{3}v_{2}}{y^{2}}
$$
Como vemos, dicha definición solo presenta problemas en los puntos del eje $x$: $(x_{0}, 0)$.

Por lo tanto, las derivadas direccionales existen $\forall (x, y) \in \mathbb{R}^{2} \setminus \{ (x, 0) \in \mathbb{R}^{2} : x \in \mathbb{R} \}$ (excluyendo los puntos del eje $x$).

### Parte d
$$
f(x, y) = \begin{cases}
xy \sin\left( \frac{1}{x} \right) \cos\left( \frac{1}{y} \right) &\text{si } xy \neq 0 \\
a &\text{si } xy = 0
\end{cases}
$$
Estudiamos la función en su punto problemático: $(0, 0)$ (o más bien cualquier punto de la forma $(x, 0)$, $(0, y)$, con $x, y \in \mathbb{R}$).

En este caso, no hace falta operar demasiado, ya que sin importar que $\sin\left( \frac{1}{x} \right)$ y $\cos\left( \frac{1}{y} \right)$ sean indeterminados, son acotados por -1 y 1, por lo que la función siempre tiene límite para los puntos de la forma $(x, 0)$ e $(0, y)$, incluyendo el $(0, 0)$, y el mismo es 0.

Entonces, la función es continua en $(0, 0)$ si y solo si $a = 0$.

Ahora, pasamos a analizar las derivadas direccionales en dichos puntos:
$$
\begin{align}
\frac{\partial f}{\partial v} (x_{0}, 0) &= \lim_{ h \to 0 } \frac{f(x_{0} + hv_{1}, 0 + hv_{2}) - f(x_{0}, 0)}{h} \\
&= \lim_{ h \to 0 } \frac{h^{2}(x_{0} + v_{1})v_{2} \cdot \sin\left( \frac{1}{x_{0} + hv_{1}} \right) \cdot \cos\left( \frac{1}{hv_{2}} \right) - a}{h} \\
&= \lim_{ h \to 0 } \frac{h^{2}(x_{0} + v_{1})v_{2} \cdot \sin\left( \frac{1}{x_{0} + hv_{1}} \right) \cdot \cos\left( \frac{1}{hv_{2}} \right) - a}{h} \\
&= \lim_{ h \to 0 } h(x_{0} + v_{1})v_{2} \cdot \sin\left( \frac{1}{x_{0} + hv_{1}} \right) \cdot \cos\left( \frac{1}{hv_{2}} \right) - \frac{a}{h} \\
&= -\lim_{ h \to 0 } \frac{a}{h}
\end{align}
$$
Ahora, si la función es continua, con $a = 0$, entonces las derivadas direccionales existen en $(x_{0}, 0)$ y valen $0$.
En cambio, si $a \neq 0$, tenemos que las derivadas direccionales tienden a $-\infty$ cuando $h \to 0^{+}$ y $+\infty$ cuando $h \to 0^{-}$, por lo que no existen.

El análisis para los puntos de la forma $(0, y_{0})$ es análogo.

Ahora, analicemos las derivadas direccionales en el resto de puntos, donde sabemos que la función es diferenciable.

Primero que nada, determinemos las derivadas parciales:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= \left( xy \sin\left( \frac{1}{x} \right) \cos\left( \frac{1}{y} \right) \right)' \text{ considerando y una constante} \\
&= (xy)' \cdot \left( \sin\left( \frac{1}{x} \right) \cos\left( \frac{1}{y} \right) \right)' \\
&= y \cdot \left( \cos\left( \frac{1}{x} \right) \cos\left( \frac{1}{y} \right) \cdot \left( \frac{1}{x} \right)' - \sin\left( \frac{1}{x} \right) \sin\left( \frac{1}{y} \right) \cdot \left( \frac{1}{y} \right)' \right) \\
&= y \cdot \left( -\frac{\cos\left( \frac{1}{x} \right) \cos\left( \frac{1}{y} \right)}{x^{2}} - \sin\left( \frac{1}{x} \right) \sin\left( \frac{1}{y} \right) \cdot 0 \right) \\
&= -\frac{y \cdot \cos\left( \frac{1}{x} \right) \cos\left( \frac{1}{y} \right)}{x^{2}}
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y} (x, y) &= \left( xy \sin\left( \frac{1}{x} \right) \cos\left( \frac{1}{y} \right) \right)' \text{ considerando x una constante} \\
&= (xy)' \cdot \left( \sin\left( \frac{1}{x} \right) \cos\left( \frac{1}{y} \right) \right)' \\
&= x \cdot \left( \cos\left( \frac{1}{x} \right) \cos\left( \frac{1}{y} \right) \cdot \left( \frac{1}{x} \right)' - \sin\left( \frac{1}{x} \right) \sin\left( \frac{1}{y} \right) \cdot \left( \frac{1}{y} \right)' \right) \\
&= x \cdot \left( \cos\left( \frac{1}{x} \right) \cos\left( \frac{1}{y} \right) \cdot 0 + \sin\left( \frac{1}{x} \right) \sin\left( \frac{1}{y} \right) \cdot \frac{1}{y^{2}} \right) \\
&= \frac{x \cdot \sin\left( \frac{1}{x} \right) \sin\left( \frac{1}{y} \right)}{y^{2}}
\end{align}
$$

De esta forma, tenemos que
$$
\nabla f(x, y) = \left( -\frac{y \cdot \cos\left( \frac{1}{x} \right) \cos\left( \frac{1}{y} \right)}{x^{2}}, \frac{x \cdot \sin\left( \frac{1}{x} \right) \sin\left( \frac{1}{y} \right)}{y^{2}} \right)
$$

Entonces, para un $v = (v_{1}, v_{2})$ genérico:
$$
\frac{\partial f}{\partial v} = -\frac{y \cdot \cos\left( \frac{1}{x} \right) \cos\left( \frac{1}{y} \right)}{x^{2}}v_{1} + \frac{x \cdot \sin\left( \frac{1}{x} \right) \sin\left( \frac{1}{y} \right)}{y^{2}}v_{2} = \frac{x^{3} \cdot \sin\left( \frac{1}{x} \right) \sin\left( \frac{1}{y} \right) \cdot v_{2} - y^{3} \cdot \cos\left( \frac{1}{x} \right) \cos\left( \frac{1}{y} \right) \cdot v_{1}}{x^{2}y^{2}}
$$
Como vemos, dicha definición solo presenta problemas en $(x_{0}, 0)$ y $(0, y_{0})$, con $x_{0}, y_{0} \in \mathbb{R}$.

Por lo tanto, las derivadas direccionales existen $\forall (x, y) \in \mathbb{R}^{2}$, incluyendo los ejes $(x_{0}, 0)$ y $(0, y_{0})$ si $a = 0$.

### Parte e
$$
f(x, y) = \begin{cases}
x^{3} &\text{si } y \geq 1 \\
x^{3}y^{2} &\text{si } y < 1
\end{cases}
$$

---
## Ejercicio 5
$$
f(x, y) = \begin{cases}
1 &\text{si } 0 < y < x^{2} \\
0 &\text{en otro caso}
\end{cases}
$$
Analizamos las derivadas direccionales en $(0, 0)$:
$$
\frac{\partial f}{\partial v} (0, 0) = \lim_{ h \to 0 } \frac{f(0 + hv_{1}, 0 + hv_{2}) - f(0, 0)}{h} = \lim_{ h \to 0 } \frac{f(hv_{1}, hv_{2})}{h}
$$

Entonces, analizamos $f(hv_{1}, hv_{2})$:

Cuando utilizamos las derivadas direccionales, en realidad nos estamos acercando por rectas al punto, por lo que se presentan dos casos:
- Rectas que se acercan estando contenidas en la región $0 < y < x^{2}$ (donde la función vale 1).
- Rectas que se acercan estando fuera de dicha región (donde la función vale 0).

Sin embargo, todas las rectas que se encuentran contenidas en la región mencionada, cortan a la recta nuevamente (saliendo de la región), y posicionándose en la parte de la función con valor 0.

Lo importante aquí es que para cualquier recta por la cual nos acerquemos al $(0, 0)$, existe una bola de centro $(0, 0)$ y radio $\delta$ para la cual la recta se encuentra en la sección que vale 0. Entonces, como no se presentan saltos de ningún tipo, las derivadas direccionales existen, y valen 0 en $(0, 0)$.

Ahora, pasemos a analizar la continuidad:

En este caso, nos aproximaremos a $(0, 0)$ por el eje y, siendo los puntos de la forma $(0, y_{0})$:
$$
\lim_{ h \to 0 } \frac{f(0, 0 + h) - f(0, 0)}{h} = \lim_{ h \to 0 } \frac{f(0, h)}{h} = \lim_{ h \to 0 } \frac{0}{h} = 0
$$

Ahora, consideremos la aproximación por el siguiente par de funciones, sustituyendo $y = \frac{x^{2}}{2}$:
$$
\lim_{ x \to 0 } f\left( x, \frac{x^{2}}{2} \right) = 1
$$

En conclusión, como encontramos dos valores para el límite en $(0, 0)$ según la forma en la que nos acercamos al punto, determinamos que el límite no existe en el origen, y por lo tanto la función no es continua ahí.

---
## Ejercicio 6
$$
f(x, y) = \begin{cases}
0 &\text{si } y \leq x^{2} \text{ o } 2x^{2} \leq y \\
|x| &\text{si } x^{2} < y < 2x^{2}
\end{cases}
$$
En este caso, la función toma valor $|x|$ para todos los puntos de $\mathbb{R}^{2}$ que se encuentren entre las parábolas $x^{2}$ y $2x^{2}$, mientras que vale 0 en todo el resto de puntos (debajo de $x^{2}$ y "dentro" de $2x^{2}$).

Probamos que $f$ es continua en $(0, 0)$:
Sabemos que $f(x, y) = 0$ siempre que $y$ esté fuera de la región delimitada por $x^{2}$ y $2x^{2}$, además de que $f(0, 0) = 0$. Sin embargo, resta estudiar que pasa cuando nos acercamos con una trayectoria que se encuentre completamente contenida en la región mencionada. Entonces, consideramos la trayectoria $y = \frac{3}{2}x^{2}$
$$
\lim_{ x \to 0 } f\left( x, \frac{3}{2}x^{2} \right) = \lim_{ x \to 0 } |x| = 0
$$
y es igual para cualquier trayectoria que esté contenida en la región de las parábolas.

Por lo tanto, $\lim_{ (x, y) \to (0, 0) } = 0$.

Entonces, determinamos que $f$ es continua en el $(0, 0)$.

Ahora, analizamos las derivadas direccionales. Como consisten en acercarse con rectas al punto $(0, 0)$, y las parábolas $x^{2}$ e $2x^{2}$ son menores que cualquier recta (con pendiente no nula) cerca del origen, entonces cualquier recta que tenga pendiente no nula y pase por el origen, cerca del $(0, 0)$ se encuentra contenida en la región que vale 0. Lo mismo pasa para la recta con pendiente nula.

De esta manera:
$$
\frac{\partial f}{\partial v} (0, 0) = 0
$$

Para probar que la función no es diferenciable en ese punto, utilizamos la definición de diferenciabilidad. Para esto, necesitamos determinar las derivadas parciales:
$$
\frac{\partial f}{\partial x} (0, 0) = \frac{\partial f}{\partial y} (0, 0) = 0
$$

$$
f(0 + \Delta x, 0 + \Delta y) = f(0, 0) + A \Delta x + B \Delta y + r(\Delta x, \Delta y) = r(\Delta x, \Delta y)
$$
Entonces, tenemos que $f(\Delta x, \Delta y) = r(\Delta x, \Delta y)$. Sin embargo, $f(\Delta x, \Delta y)$ depende de los valores de $\Delta x$ y $\Delta y$. Por ejemplo, si consideramos valores de $\Delta x$ y $\Delta y$ que se aproximen a $(0, 0)$ por la zona contenida entre $x^{2}$ y $2x^{2}$, entonces tenemos que $f(0 + \Delta x, 0 + \Delta y) = r(\Delta x, \Delta y) = |\Delta x| \neq 0$. Por lo tanto, determinamos que para algunos $\Delta x$ y $\Delta y$, $f(0 + \Delta x, 0 + \Delta y) = r(\Delta x, \Delta y) = 0$, mientras que para otros $f(0 + \Delta x, 0 + \Delta y) = r(\Delta x, \Delta y) = |\Delta x| \neq 0$.

Entonces, si desarrollamos el límite del resto sobre la norma del incremento, obtenemos que:
$$
\lim_{ (\Delta x, \Delta y) \to (0, 0) } \frac{r(\Delta x, \Delta y)}{||(\Delta x, \Delta y)||} = \lim_{ (\Delta x, \Delta y) \to (0, 0) } \frac{|\Delta x|}{\sqrt{ \Delta x^{2} + \Delta y^{2} }}
$$
En este caso, tendríamos por ejemplo $\Delta y = \frac{3}{2}\Delta x^{2}$:
$$
\begin{align}
\lim_{ \Delta x \to 0 } \frac{|\Delta x|}{\sqrt{ \Delta x^{2} + \frac{9}{4}\Delta x^{4} }} &= \lim_{ \Delta x \to 0 } \frac{|\Delta x|}{\sqrt{ \Delta x^{2}\left( 1 + \frac{9}{4}\Delta x^{2} \right) }} \\
&= \lim_{ \Delta x \to 0 } \frac{|\Delta x|}{\Delta x\sqrt{ 1 + \frac{9}{4}\Delta x^{2} } } \\
&= \lim_{ \Delta x \to 0 } \pm\frac{1}{\sqrt{ 1 + \frac{9}{4}\Delta x^{2} } } \\
&= \pm \frac{1}{1} \\
&= \pm 1
\end{align}
$$
(variando el signo según el signo de $\Delta x$).

En conclusión, la función no es diferenciable en $(0, 0)$, ya que $\lim_{ (\Delta x, \Delta y) \to (0, 0) } \frac{r(\Delta x, \Delta y)}{||(\Delta x, \Delta y)||} \neq 0$ para una aproximación determinada.

---
## Ejercicio 7
Comencemos por el más sencillo: $(1, 0)$

Dicho punto no presenta problemas de definición en la función, ni tampoco en sus alrededores, por lo que la función es continua en el mismo. Ahora, analicemos las derivadas parciales de $f$:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= \left( (x^{2} + y^{2}) \sin\left( \frac{1}{x} \right) + e^{xy} \right)' \text{ considerando y una constante} \\
&= (x^{2} + y^{2})' \sin\left( \frac{1}{x} \right) + (x^{2} + y^{2}) \left( \sin\left( \frac{1}{x} \right) \right)' + ye^{xy} \\
&= 2x \sin\left( \frac{1}{x} \right) + (x^{2} + y^{2}) \cos\left( \frac{1}{x} \right) \cdot \left( \frac{1}{x} \right)^{'} + ye^{xy} \\
&= 2x \sin\left( \frac{1}{x} \right) - \frac{(x^{2} + y^{2}) \cos\left( \frac{1}{x} \right)}{x^{2}} + ye^{xy} \\
&= 2x \sin\left( \frac{1}{x} \right) - \frac{(x^{2} + y^{2}) \cos\left( \frac{1}{x} \right)}{x^{2}} + ye^{xy}
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y} (x, y) &= \left( (x^{2} + y^{2}) \sin\left( \frac{1}{x} \right) + e^{xy} \right)' \text{ considerando x una constante} \\
&= (x^{2} + y^{2})' \sin\left( \frac{1}{x} \right) + (x^{2} + y^{2}) \left( \sin\left( \frac{1}{x} \right) \right)' + xe^{xy} \\
&= 2y \sin\left( \frac{1}{x} \right) + (x^{2} + y^{2}) \cos\left( \frac{1}{x} \right) \cdot \left( \frac{1}{x} \right)^{'} + xe^{xy} \\
&= 2y \sin\left( \frac{1}{x} \right) + (x^{2} + y^{2}) \cos\left( \frac{1}{x} \right) \cdot 0 + xe^{xy} \\
&= 2y \sin\left( \frac{1}{x} \right) + xe^{xy}
\end{align}
$$
Entonces, en el punto $(1, 0)$, tenemos que:
$$
\begin{align}
\frac{\partial f}{\partial x} (1, 0) &= 2 \cdot 1 \cdot \sin\left( \frac{1}{1} \right) - \frac{(1^{2} + 0^{2}) \cos\left( \frac{1}{1} \right)}{1^{2}} + 0 \cdot e^{0} = 2 \sin(1) - \cos(1) \\
\frac{\partial f}{\partial y} (1, 0) &= 2 \cdot 0 \cdot \sin\left( \frac{1}{1} \right) + 1 \cdot e^{0} = 1
\end{align}
$$

Como las derivadas parciales están bien definidas en una bola $\mathcal{B}((1, 0), \delta)$, y las mismas son continuas, entonces determinamos que $f$ es diferenciable en $(1, 0)$

Pasamos al siguiente punto: $(0, 1)$:

Estudiamos la continuidad de $f$:
$$
\begin{align}
\lim_{ (x, y) \to (0, 1) } (x^{2} + y^{2}) \sin\left( \frac{1}{x} \right) + e^{xy} &= \lim_{ r \to 0^{+} } (r^{2} \cos^{2} \theta + r^{2} \sin^{2} \theta + 2r \sin \theta + 1) \sin\left( \frac{1}{r \cos \theta} \right) + e^{(r \cos \theta + 1) r \sin \theta} \\
&= \lim_{ r \to 0^{+} } (r^{2} (\cos^{2} \theta + \sin^{2} \theta) + 2r \sin \theta + 1) \sin\left( \frac{1}{r \cos \theta} \right) + e^{r^{2} \cos \theta \sin \theta + r \sin \theta} \\
&= \lim_{ r \to 0^{+} } (r^{2} + 2r \sin \theta + 1) \sin\left( \frac{1}{r \cos \theta} \right) + e^{r(r \cos \theta \sin \theta + \sin \theta)} \\
&\sim \lim_{ r \to 0^{+} } \sin\left( \frac{1}{r \cos \theta} \right) + e^{r}
\end{align}
$$

En definitiva, el límite depende de $\cos \theta$, por lo que está dado por la dirección con la que nos acerquemos, lo que implica que la función no es continua en el $(0, 1)$.

Estudiamos las derivadas parciales:
$$
\begin{align}
\frac{\partial f}{\partial x} (0, 1) &= \lim_{ h \to 0 } \frac{f(0 + h, 1) - f(0, 1)}{h} \\
&= \lim_{ h \to 0 } \frac{f(h, 1) - 1}{h} \\
&= \lim_{ h \to 0 } \frac{(h^{2} + 1) \sin\left( \frac{1}{h} \right) + e^{h} - 1}{h} \\
&= \lim_{ h \to 0 } \frac{h^{2} \sin\left( \frac{1}{h} \right) + \sin\left( \frac{1}{h} \right) + e^{h} - 1}{h} \\
&= \lim_{ h \to 0 } \frac{h^{2} \sin\left( \frac{1}{h} \right)}{h} + \frac{\sin\left( \frac{1}{h} \right)}{h} + \frac{h}{h} \\
&= \lim_{ h \to 0 } h \sin\left( \frac{1}{h} \right) + \frac{\sin\left( \frac{1}{h} \right)}{h} + 1 \\
&= 1 + \lim_{ h \to 0 } h \sin\left( \frac{1}{h} \right) + \frac{\sin\left( \frac{1}{h} \right)}{h}
\end{align}
$$

Como vemos, el límite anterior no existe, ya que $\frac{\sin\left( \frac{1}{h} \right)}{h}$ oscila entre $-\infty$ y $+\infty$ muy velozmente cuando nos acercamos al $(0, 0)$, mientras que $h \sin\left( \frac{1}{h} \right) \to 0$.

$$
\begin{align}
\frac{\partial f}{\partial y} (0, 1) &= \lim_{ h \to 0 } \frac{f(0, 1 + h) - f(0, 0)}{h} \\
&= \lim_{ h \to 0 } \frac{1 - 1}{h} \\
&= \lim_{ h \to 0 } \frac{0}{h} \\
&= 0
\end{align}
$$

Como vemos, las derivadas parcial según $y$ existe, y vale 0.

Sin embargo, es necesario que ambas existan para verificar la diferenciabilidad de la función en un punto, por lo que podemos concluir diciendo que $f$ no es diferenciable en $(0, 1)$.

Pasamos al último punto: $(0, 0)$:

Estudiamos la continuidad de $f$:
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) } (x^{2} + y^{2}) \sin\left( \frac{1}{x} \right) + e^{xy} &= \lim_{ r \to 0^{+} } (r^{2} \cos^{2} \theta + r^{2} \sin^{2} \theta) \sin\left( \frac{1}{r \cos \theta} \right) + e^{r^{2} \cos \theta \sin \theta} \\
&= \lim_{ r \to 0^{+} } r^{2} (\cos^{2} \theta + \sin^{2} \theta) \sin\left( \frac{1}{r \cos \theta} \right) + e^{r^{2} \cos \theta \sin \theta} \\
&= \lim_{ r \to 0^{+} } r^{2} \sin\left( \frac{1}{r \cos \theta} \right) + e^{r^{2} \cos \theta \sin \theta} \\
&= e^{0} \\
&= 1
\end{align}
$$
En este caso, la función es continua en el $(0, 0)$, ya que su límite coincide con su imagen.

Estudiamos las derivadas parciales:
$$
\begin{align}
\frac{\partial f}{\partial x} (0, 0) &= \lim_{ h \to 0 } \frac{f(0 + h, 0) - f(0, 0)}{h} \\
&= \lim_{ h \to 0 } \frac{f(h, 0) - 1}{h} \\
&= \lim_{ h \to 0 } \frac{h^{2} \sin\left( \frac{1}{h} \right) + \cancel{ e^{0} } - \cancel{ 1 }}{h} \\
&= \lim_{ h \to 0 } \frac{h^{2} \sin\left( \frac{1}{h} \right)}{h} \\
&= \lim_{ h \to 0 } h \sin\left( \frac{1}{h} \right) \\
&= 0
\end{align}
$$
$$
\begin{align}
\frac{\partial f}{\partial y} (0, 0) &= \lim_{ h \to 0 } \frac{f(0, 0 + h) - f(0, 0)}{h} \\
&= \lim_{ h \to 0 } \frac{1 - 1}{h} \\
&= \lim_{ h \to 0 } \frac{0}{h} \\
&= 0
\end{align}
$$

Como vemos, las derivadas parciales existen, y valen 0.

Analizamos la diferenciabilidad con la definición:
$$
\begin{aligned}
f(0 + \Delta x, 0 + \Delta y) &= f(0, 0) + 0 \cdot \Delta x + 0 \cdot \Delta y + r(\Delta x, \Delta y) \\
&= 1 + r(\Delta x, \Delta y) \\
\implies (\Delta x^{2} + \Delta y^{2}) \sin\left( \frac{1}{\Delta x} \right) + e^{\Delta x \Delta y} - 1 &= r(\Delta x, \Delta y)
\end{aligned}
$$
Ahora, analizamos $\lim_{ (\Delta x, \Delta y) \to (0, 0) } \frac{r(\Delta x, \Delta y)}{||(\Delta x, \Delta y)||}$:
$$
\begin{aligned}
\lim_{ (\Delta x, \Delta y) \to (0, 0) } \frac{r(\Delta x, \Delta y)}{||(\Delta x, \Delta y)||} &= \lim_{ (\Delta x, \Delta y) \to (0, 0) } \frac{(\Delta x^{2} + \Delta y^{2}) \sin\left( \frac{1}{\Delta x} \right) + e^{\Delta x \Delta y} - 1}{||(\Delta x, \Delta y)||} \\
&= \lim_{ (\Delta x, \Delta y) \to (0, 0) } \frac{(\Delta x^{2} + \Delta y^{2}) \sin\left( \frac{1}{\Delta x} \right) + e^{\Delta x \Delta y} - 1}{\sqrt{ \Delta x^{2} + \Delta y^{2} }} \\
&= \lim_{ (\Delta x, \Delta y) \to (0, 0) } \sqrt{ \Delta x^{2} + \Delta y^{2} } \sin\left( \frac{1}{\Delta x} \right) + \frac{e^{\Delta x \Delta y} - 1}{\sqrt{ \Delta x^{2} + \Delta y^{2} }} \\
&= (\text{como } e^{u} - 1 \sim u \text{ cuando } u \to 0) \lim_{ (\Delta x, \Delta y) \to (0, 0) } \sqrt{ \Delta x^{2} + \Delta y^{2} } \sin\left( \frac{1}{\Delta x} \right) + \frac{\Delta x \Delta y}{\sqrt{ \Delta x^{2} + \Delta y^{2} }} \\
&= \lim_{ (\Delta x, \Delta y) \to (0, 0) } \sqrt{ \Delta x^{2} + \Delta y^{2} } \sin\left( \frac{1}{\Delta x} \right) + \frac{\Delta x \Delta y}{\sqrt{ \Delta x^{2} + \Delta y^{2} }} \\
&= (\frac{\Delta x \Delta y}{\sqrt{ \Delta x^{2} + \Delta y^{2} }} \to 0 \text{ por polares}) \lim_{ (\Delta x, \Delta y) \to (0, 0) } \underbrace{ \sqrt{ \Delta x^{2} + \Delta y^{2} } }_{ \to 0 } \underbrace{ \sin\left( \frac{1}{\Delta x} \right) }_{ \text{Acotado} } \\
&= 0
\end{aligned}
$$

En conclusión, la función es diferenciable en $(0, 0)$.

En definitiva, $f$ es:
- diferenciable, continua y sus derivadas parciales existen en $(1, 0)$.
- no diferenciable, no continua y sus derivadas parciales no existen en $(0, 1)$.
- diferenciable, continua y sus derivadas parciales existen en $(0, 0)$.

---
## Ejercicio 8
HACERLO SOLO SI SOBRA TIEMPO.

---
## Ejercicio 9
### Parte a
Comenzamos calculando las derivadas parciales en los puntos problemáticos: $(0, 0)$:
$$
\begin{align}
\frac{\partial f}{\partial x} (0, 0) &= \lim_{ h \to 0 } \frac{f(0 + h, 0) - f(0, 0)}{h} \\
&= \lim_{ h \to 0 } \frac{f(h, 0)}{h} \\
&= \lim_{ h \to 0 } \frac{h^{2} \sin\left( \frac{1}{h^{2}} \right)}{h} \\
&= \lim_{ h \to 0 } h \sin\left( \frac{1}{h^{2}} \right) \\
&= 0
\end{align}
$$
Como la función es simétrica:
$$
\implies \frac{\partial f}{\partial y} (0, 0) = 0
$$

Ahora, estudiamos las derivadas parciales en el resto de puntos, donde sabemos que la función es continua (ya que está compuesta por el producto de dos funciones continuas, excluyendo el $(0, 0)$):
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= \left( (x^{2} + y^{2}) \sin\left( \frac{1}{x^{2} + y^{2}} \right) \right)' \text{ considerando y una constante} \\
&= 2x \sin\left( \frac{1}{x^{2} + y^{2}} \right) + (x^{2} + y^{2}) \cos\left( \frac{1}{x^{2} + y^{2}} \right) \cdot \left( \frac{1}{x^{2} + y^{2}} \right)' \\
&= 2x \sin\left( \frac{1}{x^{2} + y^{2}} \right) - \cancel{ (x^{2} + y^{2}) } \cos\left( \frac{1}{x^{2} + y^{2}} \right) \cdot \frac{2x}{(x^{2} + y^{2})\cancel{ ^{2} }} \\
&= 2x \sin\left( \frac{1}{x^{2} + y^{2}} \right) - \cos\left( \frac{1}{x^{2} + y^{2}} \right) \cdot \frac{2x}{x^{2} + y^{2}}
\end{align}
$$
$$
\implies \frac{\partial f}{\partial y} (x, y) = 2y \sin\left( \frac{1}{x^{2} + y^{2}} \right) - \cos\left( \frac{1}{x^{2} + y^{2}} \right) \cdot \frac{2y}{x^{2} + y^{2}}
$$
(ya que la función es simétrica).

Como vemos, existen derivadas parciales en todos los puntos, siendo el caso particular $\frac{\partial f}{\partial x} (0, 0) = \frac{\partial f}{\partial y} (0, 0) = 0$, y el caso general (excluyendo el $(0, 0)$):
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= 2x \sin\left( \frac{1}{x^{2} + y^{2}} \right) - \cos\left( \frac{1}{x^{2} + y^{2}} \right) \cdot \frac{2x}{x^{2} + y^{2}} \\
\frac{\partial f}{\partial y} (x, y) &= 2y \sin\left( \frac{1}{x^{2} + y^{2}} \right) - \cos\left( \frac{1}{x^{2} + y^{2}} \right) \cdot \frac{2y}{x^{2} + y^{2}}
\end{align}
$$

### Parte b
En este caso, probamos su diferenciabilidad en el punto problemático: $(0, 0)$
$$
f(0 + \Delta x, 0 + \Delta y) = f(0, 0) + 0 \cdot \Delta x + 0 \cdot \Delta y + r(\Delta x, \Delta y) \implies r(\Delta x, \Delta y) = (\Delta x^{2} + \Delta y^{2}) \cdot \sin\left( \frac{1}{\Delta x^{2} + \Delta y^{2}} \right)
$$

Entonces, resta ver que $\lim_{ h \to 0 } \frac{r(\Delta x, \Delta y)}{||(\Delta x, \Delta y)||} = 0$:
$$
\begin{aligned}
\lim_{ h \to 0 } \frac{r(\Delta x, \Delta y)}{||(\Delta x, \Delta y)||} &= \lim_{ h \to 0 } \frac{(\Delta x^{2} + \Delta y^{2}) \cdot \sin\left( \frac{1}{\Delta x^{2} + \Delta y^{2}} \right)}{\sqrt{ \Delta x^{2} + \Delta y^{2} }} \\
&= \lim_{ h \to 0 } \underbrace{ \sqrt{ \Delta x^{2} + \Delta y^{2} } }_{ \to 0 } \cdot \underbrace{ \sin\left( \frac{1}{\Delta x^{2} + \Delta y^{2}} \right) }_{ \text{Acotado entre } -1 \text{ y } 1 } \\
&= 0
\end{aligned}
$$

En conclusión, la función es diferenciable en el punto $(0, 0)$.

Ahora, lo verificamos en el resto de los puntos:

Estudiemos cuidadosamente sus derivadas parciales fuera del $(0, 0)$:
$$
\begin{align}
\frac{\partial f}{\partial x} (x, y) &= 2x \sin\left( \frac{1}{x^{2} + y^{2}} \right) - \cos\left( \frac{1}{x^{2} + y^{2}} \right) \cdot \frac{2x}{x^{2} + y^{2}} \\
\frac{\partial f}{\partial y} (x, y) &= 2y \sin\left( \frac{1}{x^{2} + y^{2}} \right) - \cos\left( \frac{1}{x^{2} + y^{2}} \right) \cdot \frac{2y}{x^{2} + y^{2}}
\end{align}
$$
Como vemos, se trata de funciones continuas bien definidas fuera del $(0, 0)$.

Por lo tanto, podemos asegurar según la condición suficiente de diferenciabilidad que la función es diferenciable en todo el resto de puntos.

### Parte c
Queremos ver que las derivadas parciales no son continuas en el dominio, o en su defecto no existen.

Sabemos que existen, ya que las determinamos anteriormente, por lo que resta ver que no son funciones continuas:
$$
\begin{aligned}
&\lim_{ (x, y) \to (0, 0) } 2x \sin\left( \frac{1}{x^{2} + y^{2}} \right) - \cos\left( \frac{1}{x^{2} + y^{2}} \right) \cdot \frac{2x}{x^{2} + y^{2}} \\
&= \lim_{ r \to 0^{+} } 2r \cos \theta \sin\left( \frac{1}{r^{2} \cos^{2} \theta + r^{2} \sin^{2} \theta} \right) - \cos\left( \frac{1}{r^{2} \cos^{2} \theta + r^{2} \sin^{2} \theta} \right) \cdot \frac{2r \cos \theta}{r^{2} \cos^{2} \theta + r^{2} \sin^{2} \theta} \\
&= \lim_{ r \to 0^{+} } 2r \cos \theta \sin\left( \frac{1}{r^{2} (\cos^{2} \theta + \sin^{2} \theta)} \right) - \cos\left( \frac{1}{r^{2} (\cos^{2} \theta + \sin^{2} \theta)} \right) \cdot \frac{2r \cos \theta}{r^{2} (\cos^{2} \theta + \sin^{2} \theta)} \\
&= \lim_{ r \to 0^{+} } 2r \cos \theta \sin\left( \frac{1}{r^{2}} \right) - \cos\left( \frac{1}{r^{2}} \right) \cdot \frac{2r \cos \theta}{r^{2}} \\
&= \lim_{ r \to 0^{+} } \underbrace{ 2r \cos \theta \sin\left( \frac{1}{r^{2}} \right) }_{ \to 0 } - \underbrace{ \frac{\cos\left( \frac{1}{r^{2}} \right) \cdot 2 \cos \theta}{r} }_{ \text{No es acotado} }
\end{aligned}
$$
$$
\implies \lim_{ (x, y) \to (0, 0) } 2y \sin\left( \frac{1}{x^{2} + y^{2}} \right) - \cos\left( \frac{1}{x^{2} + y^{2}} \right) \cdot \frac{2y}{x^{2} + y^{2}} = \lim_{ r \to 0^{+} } \underbrace{ 2r \sin \theta \sin\left( \frac{1}{r^{2}} \right) }_{ \to 0 } - \underbrace{ \frac{\cos\left( \frac{1}{r^{2}} \right) \cdot 2 \sin \theta}{r} }_{ \text{No es acotado} }
$$

Como vemos, las derivadas parciales no son continuas en el $(0, 0)$, lo que prueba que $f$ no es de clase $C^{1}$, puesto que para serlo, sus derivadas parciales tienen que ser continuas en todo el dominio, cosa que no se cumple.

---
## Ejercicio 10
En este caso, estamos trasladando la idea de teorema del valor medio, pero aplicado al concepto de diferenciabilidad en lugar de derivabilidad.

Teorema del Valor Medio de Lagrange

Sea $f : \mathbb{R} \to \mathbb{R}$ una función continua en $[a, b]$ y derivable en $(a, b)$, entonces existe al menos un punto $c \in (a, b)$ tal que
$$
f'(c) = \frac{f(b) - f(a)}{b - a}
$$

Entonces, analizamos la expresión correspondiente al teorema anterior, junto con la función presentada:
$$
\begin{align}
f(b) - f(a) &= df(\xi)(b - a) \\
f(1, 2) - f(0, 0) &= df(\xi)((1, 2) - (0, 0)) \\
1^{3} \cdot 2 - 0 &= df(\xi)((1, 2) - (0, 0)) \\
2 &= df(\xi)(1, 2)
\end{align}
$$

Ahora, analicemos el significado de $df(\xi)(1, 2)$. Dicha expresión se trata de la evaluación de la función lineal en el vector $v = (1, 2)$.

---
## Ejercicio 11
Trabajaremos con la función $f \circ  : U \subset \mathbb{R}^{2} \to \mathbb{R}$. Sabemos que $f$ es diferenciable en cualquier punto, por lo que no habrá problema para aplicar la regla de la cadena II (ya que sus derivadas parciales existen en cualquier punto). Consideramos $g(\rho, \theta) = (\rho \cos \theta, \rho \sin \theta) = (g_{1}(\rho, \theta), g_{2}(\rho, \theta))$
$$
\begin{aligned}
\frac{\partial f \circ g}{\partial \rho}(\rho, \theta) &= \frac{\partial f}{\partial x}(x, y) \cdot \frac{\partial g_{1}}{\partial \rho}(\rho, \theta) + \frac{\partial f}{\partial y}(x, y) \cdot \frac{\partial g_{2}}{\partial \rho}(\rho, \theta) \\
\frac{\partial f \circ g}{\partial \theta}(\rho, \theta) &= \frac{\partial f}{\partial x}(x, y) \cdot \frac{\partial g_{1}}{\partial \theta}(\rho, \theta) + \frac{\partial f}{\partial y}(x, y) \cdot \frac{\partial g_{2}}{\partial \theta}(\rho, \theta)
\end{aligned}
$$

 Como conocemos la definición de $g$, podemos calcular las derivadas parciales de cada componente:
$$
\begin{aligned}
\frac{\partial g_{1}}{\partial \rho}(\rho, \theta) &= (\rho \cos \theta)' \text{ considerando } \theta \text{ una constante } = \cos \theta \\
\frac{\partial g_{2}}{\partial \rho}(\rho, \theta) &= (\rho \sin \theta)' \text{ considerando } \theta \text{ una constante } = \sin \theta \\
\frac{\partial g_{1}}{\partial \theta}(\rho, \theta) &= (\rho \cos \theta)' \text{ considerando } \rho \text{ una constante } = -\rho \sin \theta \\
\frac{\partial g_{2}}{\partial \theta}(\rho, \theta) &= (\rho \sin \theta)' \text{ considerando } \rho \text{ una constante } = \rho \cos \theta
\end{aligned}
$$

En conclusión, las derivadas parciales de $f \circ g$ son:
$$
\begin{aligned}
\frac{\partial f \circ g}{\partial \rho}(\rho, \theta) &= \frac{\partial f}{\partial x}(x, y) \cdot \cos \theta + \frac{\partial f}{\partial y}(x, y) \cdot \sin \theta \\
\frac{\partial f \circ g}{\partial \theta}(\rho, \theta) &= -\frac{\partial f}{\partial x}(x, y) \cdot \rho \sin \theta + \frac{\partial f}{\partial y}(x, y) \cdot \rho \cos \theta
\end{aligned}
$$

No es posible determinar las derivadas parciales de $f$, ya que no conocemos su definición.

---
## Ejercicio 12
Como $f$ es diferenciable en el origen, entonces sus derivadas parciales existen en dicho punto (son provistas en la letra) y son los coeficientes de la diferencial de $f$ en $(0, 0)$, y además sus derivadas direccionales se forman por combinación lineal de las derivadas parciales.

Consideremos esto último para determinar una derivada parcial genérica para un vector $v = (h, k)$ no nulo:
$$
\frac{\partial f}{\partial v}(0, 0) = \frac{\partial f}{\partial x}(0, 0) \cdot h + \frac{\partial f}{\partial y}(0, 0) \cdot k = 2h - k
$$

En conclusión, por propiedades de las funciones diferenciales en un punto (en este caso el origen), sabiendo que $f_{x}(0, 0) = 2$ y $f_{y}(0, 0) = -1$, podemos determinar las derivadas direccionales en $(0, 0)$ para un vector $v = (h, k)$ no nulo:
$$
\frac{\partial f}{\partial v}(0, 0) = 2h - k
$$

---
## Ejercicio 13
### Parte a
Básicamente, queremos ver en que puntos podemos hallar la derivada parcial respecto a $x$, respecto a $y$, o ambas (implícitamente en el gradiente).

Analicemos cada conjunto de puntos por separado, y luego estudiaremos la intersección de dichos conjuntos:
- $(x, 1), \forall x \neq 0$ (recta $y = 1$):
$$
\frac{\partial f}{\partial x}(x, 1) = 3x^{2} + 2x
$$
La derivada parcial respecto de $y$ no existe, ya que no tenemos otra forma de acercarnos a dichos puntos.

- $(0, y), \forall y \in \mathbb{R}$ (eje y):
$$
\frac{\partial f}{\partial y}(0, y) = 2y - 2
$$
La derivada parcial respecto de $x$ no existe, ya que no tenemos otra forma de acercarnos a dichos puntos.

- $(x, 1 - x), \forall x \neq 0$ (recta $y = 1 - x$):
$$
\frac{\partial f}{\partial x}(x, 1 - x) = 1
$$
La derivada parcial respecto de $y$ no existe, ya que no tenemos otra forma de acercarnos a dichos puntos.

Ahora, pasamos a analizar puntos específicos donde se intersectan los conjuntos anteriores, que en este caso es uno solo:
- $(0, 1) = \{ (x, y) : y = 1 \} \cap \{ (x, y) : x = 0 \} \cap \{ (x, y) : y = 1 - x \}$
Si bien los conjuntos no se intersectan como tal, ya que la primer y tercer recta especifican $\forall x \neq 0$, aunque nos podemos aproximar al $(0, 1)$, y esto es lo importante para evaluar las derivadas direccionales.

Entonces, tenemos que:
$$
\begin{aligned}
\frac{\partial f}{\partial x}(0, 1) &= (x^{3} + x^{2})'(0, 1) = (3x^{2} + 2x)(0, 1) = 0 \\
\frac{\partial f}{\partial x}(0, 1) &= (y^{2} - 2y + 1)'(0, 1) = (2y - 2)(0, 1) = 0
\end{aligned}
$$
En conclusión, podemos hallar el gradiente para el punto $(0, 1)$, y vale:
$$
\nabla f(0, 1) = \left( \frac{\partial f}{\partial x}(0, 1), \frac{\partial f}{\partial y}(0, 1) \right) = (0, 0)
$$

### Parte b
En definitiva, nos estamos acercando por la recta $y = 1 - x$, donde sabemos que la función vale $x$.
$$
\begin{aligned}
\frac{\partial f}{\partial v}(0, 1) &= \lim_{ h \to 0 } \frac{f(0 + h, 1 - h) - f(0, 1)}{h} \\
&= \lim_{ h \to 0 } \frac{f(h, 1 - h) - \cancel{ (1^{2} - 2 + 1) }}{h} \\
&= \lim_{ h \to 0 } \frac{h}{h} \\
&= \lim_{ h \to 0 } 1 \\
&= 1
\end{aligned}
$$

En conclusión, a derivada direccional en $(0, 1)$ respecto a $v = (1, -1)$ vale 1.

### Parte c
Para verificar la diferenciabilidad sobre un punto, necesariamente tenemos que saber de la existencia de las derivadas parciales en dicho punto. Por esta razón, de los puntos analizados, y con la información provista, solo podemos estudiar la diferenciabilidad sobre $(0, 1)$.

ACLARACIÓN: Podemos ir más allá y verificar si $f$ es diferenciable o no en el $(0, 1)$

---
## Ejercicio 14
Como $f$ es diferenciable en el origen, entonces sabemos que para un $v = (v_{1}, v_{2})$ genérico se verifica:
$$
\frac{\partial f}{\partial v}(0, 0) = \frac{\partial f}{\partial x}(0, 0) \cdot v_{1} + \frac{\partial f}{\partial y}(0, 0) \cdot v_{2}
$$

Sabemos que $f(0, y) = 0$, para todo $y \in \mathbb{R}$, por lo que podemos determinar la derivada parcial respecto de $y$ en el origen:
$$
\begin{aligned}
\frac{\partial f}{\partial y}(0, 0) &= \lim_{ h \to 0 } \frac{f(0, 0 + h) - f(0, 0)}{h} \\
&= \lim_{ h \to 0 } \frac{f(0, h) - 0}{h} \\
&= \lim_{ h \to 0 } \frac{0 - 0}{h} \\
&= \lim_{ h \to 0 } \frac{0}{h} \\
&= 0
\end{aligned}
$$
(tiene sentido, ya que la función es constante en el eje y).

Además, sabemos que $f(x, x) = x$, para todo $x \in \mathbb{R}$, y la recta $y = x$ se corresponde con la dirección del vector $v = (1, 1)$. Por lo tanto, la derivada direccional respecto del vector $v$ es:
$$
\begin{aligned}
\frac{\partial f}{\partial v}(0, 0) &= \lim_{ h \to 0 } \frac{f(0 + h, 0 + h) - f(0, 0)}{h} \\
&= \lim_{ h \to 0 } \frac{f(h, h) - 0}{h} \\
&= \lim_{ h \to 0 } \frac{h}{h} \\
&= \lim_{ h \to 0 } 1 \\
&= 1
\end{aligned}
$$

Ahora, resta operar en la ecuación inicial:
$$
\begin{aligned}
\frac{\partial f}{\partial v}(0, 0) &= \frac{\partial f}{\partial x}(0, 0) \cdot v_{1} + \frac{\partial f}{\partial y}(0, 0) \cdot v_{2} \\
1 &= \frac{\partial f}{\partial x}(0, 0) \cdot 1 + \cancel{ 0 \cdot 1 } \\
1 &= \frac{\partial f}{\partial x}(0, 0)
\end{aligned}
$$

En conclusión, $f_{x}(0, 0) = 1$.

---
## Ejercicio 15
### Parte a
Determinamos la matriz Jacobiana en el punto $a = (0, 0)$:
$$
J_{f}(0, 0) = \begin{pmatrix}
\frac{\partial f}{\partial x}(0, 0) & \frac{\partial f}{\partial y}(0, 0)
\end{pmatrix}
$$

Calculamos las derivadas parciales:
$$
\begin{aligned}
\frac{\partial f}{\partial x}(x, y) &= (e^{x + y} + 2 \sin(2x - y))' \text{ considerando } y \text{ una constante} \\
&= e^{x + y} + 2 \cos(2x - y) \cdot (2x - y)' \\
&= e^{x + y} + 4 \cos(2x - y)
\end{aligned}
$$
$$
\begin{aligned}
\frac{\partial f}{\partial y}(x, y) &= (e^{x + y} + 2 \sin(2x - y))' \text{ considerando } x \text{ una constante} \\
&= e^{x + y} + 2 \cos(2x - y) \cdot (2x - y)' \\
&= e^{x + y} - 2 \cos(2x - y)
\end{aligned}
$$

Resta calcular las imágenes de las derivadas parciales para $a$:
$$
\frac{\partial f}{\partial x}(0, 0) = e^{0 + 0} + 4 \cos(2 \cdot 0 - 0) = e^{0} + 4 \cos(0) = 1 + 4 = 5
$$
$$
\frac{\partial f}{\partial y}(0, 0) = e^{0 + 0} - 2 \cos(2 \cdot 0 - 0) = e^{0} - 2 \cos(0) = 1 - 2 = -1
$$

Entonces, la matriz Jacobiana en el punto $a = (0, 0)$ es:
$$
J_{f}(0, 0) = \begin{pmatrix}
5 & -1
\end{pmatrix}
$$

Por condición suficiente de diferenciabilidad, la función $f$ presenta derivadas parciales definidas en una bola alrededor de $(0, 0)$ y dichas funciones son continuas en el origen, por lo que podemos confirmar que la función es diferenciable.

Sabiendo esto, el diferencial se expresa como:
$$
df_{(0, 0)}(\Delta x, \Delta y) = \frac{\partial f}{\partial x}(0, 0) \Delta x + \frac{\partial f}{\partial y}(0, 0) \Delta y = 5\Delta x - \Delta y
$$

### Parte b
Determinamos la matriz Jacobiana en el punto $a = (0, 1, 2)$:
$$
J_{f}(0, 1, 2) = \begin{pmatrix}
\frac{\partial f_{1}}{\partial x}(0, 1, 2) & \frac{\partial f_{1}}{\partial y}(0, 1, 2) & \frac{\partial f_{1}}{\partial z}(0, 1, 2) \\
\frac{\partial f_{2}}{\partial x}(0, 1, 2) & \frac{\partial f_{2}}{\partial y}(0, 1, 2) & \frac{\partial f_{2}}{\partial z}(0, 1, 2)
\end{pmatrix}
$$

Calculamos las derivadas parciales:
$$
\frac{\partial f_{1}}{\partial x}(x, y, z) = \frac{\partial f_{1}}{\partial y}(x, y, z) = \frac{\partial f_{1}}{\partial z}(x, y, z) = (e^{z + x + y})' = e^{z + x + y}
$$
$$
\frac{\partial f_{2}}{\partial x}(x, y, z) = \frac{\partial f_{2}}{\partial y}(x, y, z) = (x + y + 2z)' = 1
$$
$$
\frac{\partial f_{2}}{\partial z}(x, y, z) = (x + y + 2z)' \text{ considerando } x \text{ e } y \text{ constantes} = 2
$$

Resta calcular las imágenes de las derivadas parciales para $a$:
$$
\frac{\partial f_{1}}{\partial x}(0, 1, 2) = \frac{\partial f_{1}}{\partial y}(0, 1, 2) = \frac{\partial f_{1}}{\partial z}(0, 1, 2) = e^{2 + 0 + 1} = e^{3}
$$
$$
\frac{\partial f_{2}}{\partial x}(0, 1, 2) = \frac{\partial f_{2}}{\partial y}(0, 1, 2) = 1
$$
$$
\frac{\partial f_{2}}{\partial z}(0, 1, 2) = 2
$$

Entonces, la matriz Jacobiana en el punto $a = (0, 0)$ es:
$$
J_{f}(0, 0) = \begin{pmatrix}
e^{3} & e^{3} & e^{3} \\
1 & 1 & 2
\end{pmatrix}
$$

Para calcular el diferencial, primero tenemos que afirmar que la función es diferenciable en $a$. Como $f$ está formada por dos funciones diferenciables en todos sus puntos, puntualmente es diferenciable en una bola de centro $(0, 1, 2)$. Además, las funciones derivadas parciales son continuas en dicho punto. Por ende, determinamos que la función es diferenciable en $(0, 1, 2)$.

Procedemos a calcular el diferencial en $a$ como el producto entre la matriz jacobiana evaluada en $a$ por un vector genérico:
$$
df_{(0, 1, 2)}(\Delta x, \Delta y, \Delta z) = J_{f}(0, 1, 2) \cdot h = \begin{pmatrix}
e^{3} & e^{3} & e^{3} \\
1 & 1 & 2
\end{pmatrix} \cdot \begin{pmatrix}
\Delta x \\
\Delta y \\
\Delta z
\end{pmatrix} = \begin{pmatrix}
e^{3}\Delta x + e^{3}\Delta y + e^{3}\Delta z \\
\Delta x + \Delta y + 2\Delta z
\end{pmatrix}
$$

### Parte c
Determinamos la matriz Jacobiana en el punto $a = (\pi, \pi)$:
$$
J_{f}(\pi, \pi) = \begin{pmatrix}
\frac{\partial f_{1}}{\partial x}(\pi, \pi) & \frac{\partial f_{1}}{\partial y}(\pi, \pi) \\
\frac{\partial f_{2}}{\partial x}(\pi, \pi) & \frac{\partial f_{2}}{\partial y}(\pi, \pi) \\
\frac{\partial f_{3}}{\partial x}(\pi, \pi) & \frac{\partial f_{3}}{\partial y}(\pi, \pi)
\end{pmatrix}
$$

Calculamos las derivadas parciales:
$$
\frac{\partial f_{1}}{\partial x}(x, y) = \frac{\partial f_{1}}{\partial y}(x, y) = (e^{x + y})' = e^{x + y}
$$
$$
\frac{\partial f_{2}}{\partial x}(x, y) = (\sin(2x - y))' \text{ considerando } y \text{ una constante} = 2\cos(2x - y)
$$
$$
\frac{\partial f_{2}}{\partial y}(x, y) = (\sin(2x - y))' \text{ considerando } x \text{ una constante} = -\cos(2x - y)
$$
$$
\frac{\partial f_{3}}{\partial x}(x, y) = (\log(1 + y^{2}))' \text{ considerando } y \text{ una constante} = \frac{1}{1 + y^{2}} \cdot (1 + y^{2})' = 0
$$
$$
\frac{\partial f_{3}}{\partial y}(x, y) = (\log(1 + y^{2}))' \text{ considerando } x \text{ una constante} = \frac{1}{1 + y^{2}} \cdot (1 + y^{2})' = \frac{2y}{1 + y^{2}}
$$

Resta calcular las imágenes de las derivadas parciales para $a$:
$$
\frac{\partial f_{1}}{\partial x}(\pi, \pi) = \frac{\partial f_{1}}{\partial y}(\pi, \pi) = e^{\pi + \pi} = e^{2\pi}
$$
$$
\frac{\partial f_{2}}{\partial x}(\pi, \pi) = 2\cos(2 \cdot \pi - \pi) = 2\cos(\pi) = -2
$$
$$
\frac{\partial f_{2}}{\partial y}(\pi, \pi) = -\cos(2 \cdot \pi - \pi) = -\cos(\pi) = 1
$$
$$
\frac{\partial f_{3}}{\partial x}(\pi, \pi) = 0
$$
$$
\frac{\partial f_{3}}{\partial x}(\pi, \pi) = \frac{2\pi}{1 + \pi^{2}}
$$

Entonces, la matriz Jacobiana en el punto $a = (0, 0)$ es:
$$
J_{f}(\pi, \pi) = \begin{pmatrix}
e^{2\pi} & e^{2\pi} \\
-2 & 1 \\
0 & \frac{2\pi}{1 + \pi^{2}}
\end{pmatrix}
$$

Para calcular el diferencial, primero tenemos que afirmar que la función es diferenciable en $a$. Como $f$ está formada por dos funciones diferenciables en todos sus puntos de la forma $(x, y)$, con $y \neq 0$, puntualmente es diferenciable en una bola de centro $(\pi, \pi)$ (podemos encontrar una bola de centro $(\pi, \pi)$ en la cual las derivadas parciales existen, y además las funciones derivadas parciales son continuas en el punto $(\pi, \pi)$). Por ende, determinamos que la función es diferenciable en $(\pi, \pi)$.

Procedemos a calcular el diferencial en $a$ como el producto entre la matriz jacobiana evaluada en $a$ por un vector genérico:
$$
df_{(\pi, \pi)}(\Delta x, \Delta y) = J_{f}(\pi, \pi) \cdot h = \begin{pmatrix}
e^{2\pi} & e^{2\pi} \\
-2 & 1 \\
0 & \frac{2\pi}{1 + \pi^{2}}
\end{pmatrix} \cdot \begin{pmatrix}
\Delta x \\
\Delta y
\end{pmatrix} = \begin{pmatrix}
e^{2\pi}\Delta x + e^{2\pi}\Delta y \\
-2\Delta x + \Delta y \\
\frac{2\pi}{1 + \pi^{2}}\Delta y
\end{pmatrix}
$$

### Parte d
En definitiva, podemos expresar a $f$ como:
$$
f(x) = Ax = \begin{pmatrix}
A_{(1)}x \\
A_{(2)}x \\
\vdots \\
A_{(q)}x
\end{pmatrix} = \begin{pmatrix}
f_{1}(x_{1}, \dots, x_{p}) = a_{11}x_{1} + a_{12}x_{2} + \dots + a_{1p}x_{p} \\
f_{2}(x_{1}, \dots, x_{p}) = a_{21}x_{1} + a_{22}x_{2} + \dots + a_{2p}x_{p} \\
\vdots \\
f_{q}(x_{1}, \dots, x_{p}) = a_{q1}x_{1} + a_{q2}x_{2} + \dots + a_{qp}x_{p}
\end{pmatrix}
$$

Entonces, podemos ver que cada fila de $Ax$ está compuesta por funciones lineales. Podemos interpretar cada fila como una función, y en ese caso, lo compararíamos con las funciones trabajadas en las partes anteriores.

Es así que podríamos calcular la matriz Jacobiana fácilmente, derivando cada fila $p$ veces para calcular la derivada parcial correspondiente a cada variable:
$$
J_{f}(x_{1}, x_{2}, \dots, x_{p}) = \begin{pmatrix}
\frac{\partial f_{1}}{\partial x_{1}}(x_{1}, x_{2}, \dots, x_{p}) & \frac{\partial f_{1}}{\partial x_{2}}(x_{1}, x_{2}, \dots, x_{p}) & \dots & \frac{\partial f_{1}}{\partial x_{p}}(x_{1}, x_{2}, \dots, x_{p}) \\
\frac{\partial f_{2}}{\partial x_{1}}(x_{1}, x_{2}, \dots, x_{p}) & \frac{\partial f_{2}}{\partial x_{2}}(x_{1}, x_{2}, \dots, x_{p}) & \dots & \frac{\partial f_{2}}{\partial x_{p}}(x_{1}, x_{2}, \dots, x_{p}) \\
\vdots & \vdots & \vdots & \vdots \\
\frac{\partial f_{q}}{\partial x_{1}}(x_{1}, x_{2}, \dots, x_{p}) & \frac{\partial f_{q}}{\partial x_{2}}(x_{1}, x_{2}, \dots, x_{p}) & \dots & \frac{\partial f_{q}}{\partial x_{p}}(x_{1}, x_{2}, \dots, x_{p})
\end{pmatrix} = \begin{pmatrix}
a_{11} & a_{12} & \dots & a_{1p} \\
a_{21} & a_{22} & \dots & a_{2p} \\
\vdots & \vdots & \vdots & \vdots \\
a_{q1} & a_{q2} & \dots & a_{qp}
\end{pmatrix} = A
$$

En conclusión, la matriz Jacobiana en un punto $a = (x_{1}, x_{2}, \dots, x_{p})$ genérico es $A$:
$$
J_{f}(x_{1}, x_{2}, \dots, x_{p}) = \begin{pmatrix}
a_{11} & a_{12} & \dots & a_{1p} \\
a_{21} & a_{22} & \dots & a_{2p} \\
\vdots & \vdots & \vdots & \vdots \\
a_{q1} & a_{q2} & \dots & a_{qp}
\end{pmatrix} = A
$$

Ahora, como la matriz Jacobiana es igual sin importar el punto evaluado, entonces la misma es constante para todo $\mathbb{R}^{p}$. Como $f$ es una multiplicación por una matriz fija, entonces está bien definida en todos los puntos $\mathbb{R}^{p}$ del dominio, y por lo tanto es diferenciable en cualquier punto (ya que sus derivadas parciales existen en cualquier punto y son continuas puesto que son constantes).

Para finalizar, expresamos el diferencial en un punto $a$ genérico:
$$
df_{(a_{1}, \dots, a_{p})}(\Delta x_{1}, \dots, \Delta x_{p}) = J_{f}(a_{1}, \dots, a_{p}) \cdot h = \begin{pmatrix}
a_{11} & a_{12} & \dots & a_{1p} \\
a_{21} & a_{22} & \dots & a_{2p} \\
\vdots & \vdots & \vdots & \vdots \\
a_{q1} & a_{q2} & \dots & a_{qp}
\end{pmatrix} \cdot \begin{pmatrix}
\Delta x_{1} \\
\vdots \\
\Delta x_{p}
\end{pmatrix} = \begin{pmatrix}
a_{11}\Delta x_{1} + a_{12}\Delta x_{2} + \dots + a_{1p}\Delta x_{p} \\
a_{21}\Delta x_{1} + a_{22}\Delta x_{2} + \dots + a_{2p}\Delta x_{p} \\
\vdots \\
a_{q1}\Delta x_{1} + a_{q2}\Delta x_{2} + \dots + a_{qp}\Delta x_{p}
\end{pmatrix}
$$


---
## Ejercicio 16
En este caso, aplicaremos la regla de la cadena III, con la cual llegamos al siguiente resultado:
$$
J_{f \circ g}(a) = J_{f}(g(a)) \cdot J_{g}(a)
$$
(en ambos sentidos, ya que se nos pide tanto $f \circ g$ como $g \circ f$).

### Parte a
$f$ presenta problemas de definición en el $(0, 0)$ y cuando $v = 0$, cosa que sucede cuando $\sin(y) = 0 \implies y = k\pi, k \in \mathbb{Z}$.

Por lo tanto, ignoraremos dichos puntos.
Determinamos la Jacobiana de $g$:
$$
\frac{\partial g_{1}}{\partial x}(x, y) = (e^{x} \cos(y))' \text{ considerando } y \text{ una constante} = e^{x} \cos(y)
$$
$$
\frac{\partial g_{1}}{\partial y}(x, y) = (e^{x} \cos(y))' \text{ considerando } x \text{ una constante} = -e^{x} \sin(y)
$$
$$
\frac{\partial g_{2}}{\partial x}(x, y) = (e^{x} \sin(y))' \text{ considerando } y \text{ una constante} = e^{x} \sin(y)
$$
$$
\frac{\partial g_{2}}{\partial y}(x, y) = (e^{x} \sin(y))' \text{ considerando } x \text{ una constante} = e^{x} \cos(y)
$$

Entonces, tenemos la Jacobiana de $g$ en un punto genérico $(x, y)$:
$$
J_{g}(x, y) = \begin{pmatrix}
e^{x} \cos(y) & -e^{x} \sin(y) \\
e^{x} \sin(y) & e^{x} \cos(y)
\end{pmatrix}
$$

Determinamos la Jacobiana de $f$:
$$
\frac{\partial f_{1}}{\partial u}(u, v) = \left( \frac{12}{\log(u^{2} + v^{2})} \right)' \text{ considerando } v \text{ una constante} = -\frac{\frac{12}{u^{2} + v^{2}} \cdot (u^{2} + v^{2})'}{\log^{2}(u^{2} + v^{2})} = -\frac{24u}{(u^{2} + v^{2}) \cdot \log^{2}(u^{2} + v^{2})}
$$
$$
\implies \frac{\partial f_{1}}{\partial v}(u, v) = -\frac{24v}{(u^{2} + v^{2}) \cdot \log^{2}(u^{2} + v^{2})}
$$
$$
\frac{\partial f_{2}}{\partial u}(u, v) = \left( \arctan\left( \frac{u}{v} \right) \right)' \text{ considerando } v \text{ una constante} = \frac{1}{1 + \frac{u^{2}}{v^{2}}} \cdot \left( \frac{u}{v} \right)' = \frac{v}{u^{2} + v^{2}}
$$
$$
\frac{\partial f_{2}}{\partial v}(u, v) = \left( \arctan\left( \frac{u}{v} \right) \right)' \text{ considerando } u \text{ una constante} = \frac{1}{1 + \frac{u^{2}}{v^{2}}} \cdot \left( \frac{u}{v} \right)' = -\frac{u}{u^{2} + v^{2}}
$$

Entonces, tenemos la Jacobiana de $f$ en un punto genérico $(u, v)$:
$$
J_{f}(u, v) = \begin{pmatrix}
-\frac{24u}{(u^{2} + v^{2}) \cdot \log^{2}(u^{2} + v^{2})} & -\frac{24v}{(u^{2} + v^{2}) \cdot \log^{2}(u^{2} + v^{2})} \\
\frac{v}{u^{2} + v^{2}} & -\frac{u}{u^{2} + v^{2}}
\end{pmatrix}
$$

Ahora, para calcular la Jacobiana referente a $f \circ g$ en un $(x, y)$ genérico y $g \circ f$ en un $(u, v)$ genérico, aplicamos la regla de la cadena III:
$$
\begin{aligned}
J_{f \circ g}(x, y) &= \begin{pmatrix}
-\frac{6e^{-x} \cos(y)}{x^{2}} & -\frac{6e^{-x} \sin(y)}{x^{2}} \\
e^{-x}\sin(y) & -e^{-x}\cos(y)
\end{pmatrix} \cdot \begin{pmatrix}
e^{x} \cos(y) & -e^{x} \sin(y) \\
e^{x} \sin(y) & e^{x} \cos(y)
\end{pmatrix} \\
&= \begin{pmatrix}
-6x^{-2} & \cancel{ \frac{6(\cos(y)\sin(y) - \cos(y)\sin(y))}{x^{2}} } \\
\cancel{ \cos(y)\sin(y) - \sin(y)\cos(y) } & -1
\end{pmatrix} \\
&= \begin{pmatrix}
-6x^{-2} & 0 \\
0 & -1
\end{pmatrix}
\end{aligned}
$$
$$
\begin{aligned}
J_{g \circ f}(u, v) &= e^{\frac{12}{\log(u^{2} + v^{2})}} \cdot \begin{pmatrix}
\cos\left( \arctan\left( \frac{u}{v} \right) \right) & -\sin\left( \arctan\left( \frac{u}{v} \right) \right) \\
\sin\left( \arctan\left( \frac{u}{v} \right) \right) & \cos\left( \arctan\left( \frac{u}{v} \right) \right)
\end{pmatrix} \cdot \begin{pmatrix}
-\frac{24u}{(u^{2} + v^{2}) \cdot \log^{2}(u^{2} + v^{2})} & -\frac{24v}{(u^{2} + v^{2}) \cdot \log^{2}(u^{2} + v^{2})} \\
\frac{v}{u^{2} + v^{2}} & -\frac{u}{u^{2} + v^{2}}
\end{pmatrix}
\end{aligned}
$$

### Parte b
En este caso, las funciones no presentan problemas de definición en ningún punto (tampoco las composiciones).

Determinamos la Jacobiana de $g$:
$$
\frac{\partial g_{1}}{\partial x}(x, y) = (x \cos(y))' \text{ considerando } y \text{ una constante} = \cos(y)
$$
$$
\frac{\partial g_{1}}{\partial y}(x, y) = (x \cos(y))' \text{ considerando } x \text{ una constante} = -x \sin(y)
$$
$$
\frac{\partial g_{2}}{\partial x}(x, y) = (x \sin(y))' \text{ considerando } y \text{ una constante} = \sin(y)
$$
$$
\frac{\partial g_{2}}{\partial y}(x, y) = (x \sin(y))' \text{ considerando } x \text{ una constante} = x \cos(y)
$$

Entonces, tenemos la Jacobiana de $g$ en un punto genérico $(x, y)$:
$$
J_{g}(x, y) = \begin{pmatrix}
\cos(y) & -x \sin(y) \\
\sin(y) & x \cos(y)
\end{pmatrix}
$$

Determinamos la Jacobiana de $f$:
$$
\frac{\partial f_{1}}{\partial u}(u, v) = (u^{2} - v^{2})' \text{ considerando } v \text{ una constante} = 2u
$$
$$
\frac{\partial f_{1}}{\partial v}(u, v) = (u^{2} - v^{2})' \text{ considerando } u \text{ una constante} = -2v
$$
$$
\frac{\partial f_{2}}{\partial u}(u, v) = (2uv)' \text{ considerando } v \text{ una constante} = 2v
$$
$$
\implies \frac{\partial f_{2}}{\partial v}(u, v) = 2u
$$

Entonces, tenemos la Jacobiana de $f$ en un punto genérico $(u, v)$:
$$
J_{f}(u, v) = \begin{pmatrix}
2u & -2v \\
2v & 2u
\end{pmatrix}
$$

Ahora, para calcular la Jacobiana referente a $f \circ g$ en un $(x, y)$ genérico y $g \circ f$ en un $(u, v)$ genérico, aplicamos la regla de la cadena III:
$$
\begin{aligned}
J_{f \circ g}(x, y) &= \begin{pmatrix}
2x \cos(y) & -2x \sin(y) \\
2x \sin(y) & 2x \cos(y)
\end{pmatrix} \cdot \begin{pmatrix}
\cos(y) & -x \sin(y) \\
\sin(y) & x \cos(y)
\end{pmatrix} \\
&= \begin{pmatrix}
2x(\cos^{2}(y) - \sin^{2}(y)) & -4x^{2}\cos(y)\sin(y) \\
4x \sin(y)\cos(y) & 2x^{2}(\cos^{2}(y) - \sin^{2}(y))
\end{pmatrix} \\
&= \begin{pmatrix}
2x\cos(2y) & -2x^{2}\sin(2y) \\
2x\sin(2y) & 2x^{2}\cos(2y)
\end{pmatrix}
\end{aligned}
$$
$$
\begin{aligned}
J_{g \circ f}(u, v) &= \begin{pmatrix}
\cos(2uv) & -(u^{2} - v^{2}) \sin(2uv) \\
\sin(2uv) & (u^{2} - v^{2}) \cos(2uv)
\end{pmatrix} \cdot \begin{pmatrix}
2u & -2v \\
2v & 2u
\end{pmatrix} \\
&= \begin{pmatrix}
2(u\cos(2uv) - v(u^{2} - v^{2}) \sin(2uv)) & -2(v\cos(2uv) + u(u^{2} - v^{2}) \sin(2uv)) \\
2(u\sin(2uv) + v(u^{2} - v^{2}) \cos(2uv)) & 2(-v\sin(2uv) + u(u^{2} - v^{2}) \cos(2uv))
\end{pmatrix}
\end{aligned}
$$

---
## Ejercicio 17
La ecuación del plano tangente a la gráfica de la función en el punto $P = (p_{1}, p_{2})$ se corresponde con la transformación lineal $df_{(P)}$ (diferencial de $f$ en $P$) que verifica:
$$
f(p_{1} + \Delta x, p_{2} + \Delta y) = f(p_{1}, p_{2}) + df_{(P)}(\Delta x, \Delta y) + r(\Delta x, \Delta y)
$$

Además, podemos ir más allá y considerar la forma del diferencial:
$$
df_{(P)}(\Delta x, \Delta y) = \frac{\partial f}{\partial x}(P) \Delta x + \frac{\partial f}{\partial y}(P) \Delta y
$$

$$
3x^{2} + 4y^{2}, P = (0, 1)
$$
Determinamos las derivadas parciales:
$$
\frac{\partial f}{\partial x}(x, y) = (3x^{2} + 4y^{2})' \text{ considerando } y \text{ una constante } = 6x
$$
$$
\frac{\partial f}{\partial y}(x, y) = (3x^{2} + 4y^{2})' \text{ considerando } x \text{ una constante } = 8y
$$

La función es diferenciable en todos los puntos, ya que para cualquiera podemos formar una bola de centro $(x_{0}, y_{0})$ en la cual las derivadas parciales existen, y además siempre son continuas.

Entonces, considerando que los coeficientes del diferencial están dados por las derivadas parciales evaluadas en $P$:
$$
\frac{\partial f}{\partial x}(0, 1) = 6 \cdot 0 = 0
$$
$$
\frac{\partial f}{\partial y}(0, 1) = 8 \cdot 1 = 8
$$

Finalmente, expresamos el diferencial de $f$ en $P$, que se corresponde con el plano tangente a la gráfica de la función en el punto $P$:
$$
df_{(0, 1)}(\Delta x, \Delta y) = \cancel{ 0 \cdot \Delta x } + 8 \cdot \Delta y = 8\Delta y
$$
O sea, el plano tangente a la gráfica de la función en el punto $P$ es:
$$
\pi := 0x + 8y + 0z = 0
$$
($x$ y $z$ son libres).

$$
2\cos(x - y) + 3\sin(x), P = \left( \pi, \frac{\pi}{2} \right)
$$
Como la función no presenta problemas de definición en el punto $P$, comenzaremos determinando las derivadas parciales para un punto genérico y luego las evaluamos en $P$.

Determinamos las derivadas parciales:
$$
\frac{\partial f}{\partial x}(x, y) = (2\cos(x - y) + 3\sin(x))' \text{ considerando } y \text{ una constante } = -2\sin(x - y) + 3\cos(x)
$$
$$
\frac{\partial f}{\partial y}(x, y) = (2\cos(x - y) + 3\sin(x))' \text{ considerando } x \text{ una constante } = 2\sin(x - y)
$$

Como vemos, las derivadas parciales son continuas en el punto $P$, y además están bien definidas en una bola de centro $P$. Por ende, sabemos que la función es diferenciable en $P$, y podemos definir el diferencial en $P$.

Calculamos las imágenes de las derivadas parciales evaluadas en $P$:
$$
\frac{\partial f}{\partial x}\left( \pi, \frac{\pi}{2} \right) = -2\sin\left( \pi - \frac{\pi}{2} \right) + 3\cos(\pi) = -2\sin\left( \frac{\pi}{2} \right) + 3\cos(\pi) = -2 \cdot 1 + 3 \cdot (-1) = -2 - 3 = -5
$$
$$
\frac{\partial f}{\partial y}\left( \pi, \frac{\pi}{2} \right) = 2\sin\left( \pi - \frac{\pi}{2} \right) = 2\sin\left( \frac{\pi}{2} \right) = -2
$$

Finalmente, calculamos el diferencial en $P$:
$$
df_{\left( \pi, \frac{\pi}{2} \right)}(\Delta x, \Delta y) = (-5) \cdot \Delta x + (-2) \cdot \Delta y = -5\Delta x - 2\Delta y
$$
O sea, el plano tangente a la gráfica de la función en el punto $P$ es:
$$
\pi := -5x - 2y + 0z = 0
$$
($z$ es libre).

$$
2xy + e^{yx}x, P = (1, 1)
$$
Determinamos las derivadas parciales:
$$
\frac{\partial f}{\partial x}(x, y) = (2xy + e^{yx}x)' \text{ considerando } y \text{ una constante } = 2y + e^{yx}yx + e^{yx} = 2y + e^{yx}(yx + 1)
$$
$$
\frac{\partial f}{\partial y}(x, y) = (2xy + e^{yx}x)' \text{ considerando } x \text{ una constante } = 2x + e^{yx}x^{2}
$$

La función es diferenciable en todos los puntos, ya que para cualquiera podemos formar una bola de centro $(x_{0}, y_{0})$ en la cual las derivadas parciales existen, y además siempre son continuas.

Entonces, considerando que los coeficientes del diferencial están dados por las derivadas parciales evaluadas en $P$:
$$
\frac{\partial f}{\partial x}(1, 1) = 2 \cdot 1 + e^{1 \cdot 1}(1 \cdot 1 + 1) = 2 + 2e
$$
$$
\frac{\partial f}{\partial y}(1, 1) = 2 \cdot 1 + e^{1 \cdot 1} \cdot 1^{2} = 2 + e
$$

Finalmente, expresamos el diferencial de $f$ en $P$, que se corresponde con el plano tangente a la gráfica de la función en el punto $P$:
$$
df_{(1, 1)}(\Delta x, \Delta y) = (2 + 2e) \cdot \Delta x + (2 + e) \cdot \Delta y
$$
O sea, el plano tangente a la gráfica de la función en el punto $P$ es:
$$
\pi := (2 + 2e)x + (2 + e)y + 0z = 0
$$
($z$ es libre).

CORRECCIÓN: En realidad, en todos los casos hay que sumar la imagen de la función en dicho punto $P$. En definitiva, estamos determinando el plano que pasa por $(p_{1}, p_{2}, f(P))$ siendo $p_{1}$ y $p_{2}$ las coordenadas de $P$.

Entonces, la ecuación del plano se calcula como:
$$
z = f(P) + \frac{\partial f}{\partial x}(P)(x - p_1) + \frac{\partial f}{\partial y}(P)(y - p_2)
$$
Nosotros calculamos en todos los casos las derivadas parciales en $P$, pero faltó la imagen de $P$ y expresarlo de dicha forma.

---
## Ejercicio 18
HACERLO SOLO SI SOBRA TIEMPO.
