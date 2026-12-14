# Verdadero o falso
## Pregunta 1
La afirmación es ==falsa==. En realidad, los operadores autoadjuntos tienen matrices asociadas simétricas u hermíticas (según sea el cuerpo en el que se esté trabajando), siempre que las bases consideradas sean ortonormales.

---
## Pregunta 2

El enunciado es ==verdadero==, sin importar si estamos trabajando en los reales o complejos. Esto se cumple, ya que


---
## Pregunta 3
$$
\begin{aligned}
\det(A - \lambda \cdot \mathbb{I}) &= \det\begin{pmatrix}
1 - \lambda & 3 \\
2 & 1 - \lambda
\end{pmatrix} \\
&= (1 - \lambda)^{2} - 6 \\
&= \lambda^{2} - 2\lambda + 1 - 6 \\
&= \lambda^{2} - 2\lambda - 5
\end{aligned}
$$
$$
\begin{aligned}
\lambda &= \frac{2 \pm \sqrt{ (-2)^{2} - 4 \cdot 1 \cdot (-5) }}{2 \cdot 1} \\
&= \frac{2 \pm \sqrt{ 4 + 20 }}{2} \\
&= \frac{2 \pm \sqrt{ 24 }}{2} \\
&= \frac{2 \pm 2\sqrt{ 6 }}{2} \\
&\implies \lambda_{1} = 1 + \sqrt{ 6 } \land \lambda_{2} = 1 - \sqrt{ 6 }
\end{aligned}
$$
Como vemos, ambas raíces son reales, entonces sabemos que la matriz es diagonalizable, y sin embargo no es simétrica.

Por ende, el enunciado es ==falso==.

---
## Pregunta 4
El enunciado es verdadero, ya que vectores propios pertenecientes a subespacios propios diferentes son ortogonales entre si:
Consideremos $v_{1}$ asociado a $\lambda_{1}$ y $v_{2}$ asociado a $\lambda_{2}$, con $\lambda_{1} \neq \lambda_{2}$:
$$
\begin{aligned}
\langle T(v_{1}), v_{2} \rangle &= \langle v_{1}, T(v_{2}) \rangle \\
\langle \lambda_{1}v_{1}, v_{2} \rangle &= \langle v_{1}, \lambda_{2}v_{2} \rangle \\
\lambda_{1} \cdot \langle v_{1}, v_{2} \rangle &= \lambda_{2} \cdot \langle v_{1},v_{2} \rangle \\
(\lambda_{1} - \lambda_{2}) \cdot \langle v_{1},v_{2} \rangle &= 0
\end{aligned}
$$
Entonces, como $\lambda_{1} \neq \lambda_{2}$, necesariamente $\langle v_{1},v_{2} \rangle = 0$, por lo que $v_{1} \perp v_{2}$.

En conclusión, el enunciado es ==verdadero==.

---
## Pregunta 5
Probamos que $S^{\perp}$ es $T$-invariante:

Queremos ver que $\forall s \in S^{\perp}, T(s) \in S^{\perp}$. Entonces consideramos $s \in S$ y $s' \in S^{\perp}$:
$$
\langle s, s' \rangle = 0
$$
Ahora, considerando que $T$ es autoadjunto:
$$
\langle \underbrace{ T(s) }_{ \in S }, s' \rangle = \langle s, T(s') \rangle = 0
$$
Ahora, como $\langle s, T(s') \rangle = 0, \forall s \in S, s' \in S^{\perp}$, tenemos que $T(s') \in S^{\perp}$, por lo que $S^{\perp}$ es $T$- invariante.

Finalmente, como $T(s') \in S^{\perp}, \forall s' \in S^{\perp}$, entonces podemos reestringir $T|_{S^{\perp}} : S^{\perp} \to S^{\perp}$, y como $T$ es autoadjunta, entonces su restricción también lo es:
$$
\langle T(s_{1}), s_{2} \rangle = \langle T|_{S^{\perp}}(s_{1}), s_{2} \rangle = \langle s_{1}, T(s_{2}) \rangle = \langle s_{1}, T|_{S^{\perp}}(s_{2}) \rangle \implies \langle T|_{S^{\perp}}(s_{1}), s_{2} \rangle = \langle s_{1}, T|_{S^{\perp}}(s_{2}) \rangle, \forall s_{1}, s_{2} \in S^{\perp}
$$

En conclusión, la afirmación es ==verdadera==.

---
## Pregunta 6
El enunciado es ==falso==, puesto que ademas de cumplirse lo mencionado, las raíces del polinomio característico tienen que ser reales para afirmar que se trata de un operador autoadjunto.

---
## Pregunta 7
El enunciado es ==falso==, ya que el cuerpo mencionado es $\mathbb{K}$. Sería verdadero solo para $\mathbb{R}$, puesto que para $\mathbb{C}$ es necesario que $A = \overline{A}^{t}$.

---
## Pregunta 8
Desarrollamos la forma cuadrática:
$$
\begin{aligned}
x^{t} A x &= \begin{pmatrix}
x & y
\end{pmatrix} \cdot \begin{pmatrix}
a & b \\
b & c
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} \\
&= \begin{pmatrix}
x & y
\end{pmatrix} \cdot \begin{pmatrix}
ax + by \\
bx + cy
\end{pmatrix} \\
&= ax^{2} + bxy + bxy + cy^{2} \\
&= ax^{2} + 2bxy + cy^{2}
\end{aligned}
$$

Ahora, desarrollamos el determinante:
$$
\det(A) = ac - b^{2}
$$
Si $ac - b^{2} > 0$, entonces $ac > b^{2} \geq 0$. En este caso, $a$ y $c$ tienen el mismo signo, y necesariamente $a > b$ o $c > b$:
$$
ax^{2} + 2bxy + cy^{2}
$$
Supongamos que $a = c = 1$ y $b = -20$:
$$
x^{2} - 40xy + y^{2}
$$
Aquí, tenemos que para $(x, y) = (1, 1)$:
$$
x^{2} - 40xy + y^{2} = 1 - 40 + 1 = -38 
$$
Sin embargo, si consideramos $(x, y) = (20, 0)$
$$
x^{2} - 40xy + y^{2} = 400 - 0 + 0 = 400
$$
Por lo tanto, es indefinida.

En conclusión, el enunciado es ==falso==.

CORRECCIÓN:
Es muy sencillo darse cuenta de que la afirmación es ==verdadera== aplicando el teorema espectral. Logramos determinar una fórmula reducida donde los coeficientes son los valores propios de la matriz $A$. En este caso, el determinante está dado por el producto de los valores propios, el cual puede ser:
- Negativo si tienen diferente signo y da forma indefinida.
- Positivo si tienen mismo signo y da forma definida.
- Nulo y da forma semidefinida o nula (si ambos son 0).

---
# Múltiple opción
## Ejercicio 1
El a queda descartado, ya que la base canónica es ortonormal (en el producto interno usual), pero la matriz asociada no es simétrica. Por una razón similar, descartamos la c, ya que la matriz asociada tiene que ser hermítica ($A = \overline{A}^{t}$).

El d tampoco puede ser, ya que:
$$
\langle D(p), q \rangle = \int_{-1}^{1} p'(x)q(x) dx \neq \int_{-1}^{1} p(x)q'(x) dx = \langle p, D(q) \rangle
$$

En conclusión, la opción correcta es la b.

### Opción correcta: B

---
## Ejercicio 2
Lo que haremos será tomar los vectores propios de cada subespacio y formar una base ortonormal con los mismos. Luego, sabemos que las columnas de una matriz ortogonal forman una base ortonormal de (en este caso) $\mathbb{R}^{3}$.

Tenemos los siguientes vectores propios:
$$
\{ (1, 1, 1), (1, 0, -1), (0, 1, -1) \}
$$
Ahora, procedemos a formar una base ortonormal:
$$
\langle (1, 0, -1), (0, 1, -1) \rangle = (-1)^{2} = 1
$$
Entonces, tenemos que ortogonalizar dichos vectores aplicando G-S:
$$
w_{1} = (1, 0, -1)
$$
$$
\begin{aligned}
w_{2} &= (0, 1, -1) - \frac{\langle (0, 1, -1), (1, 0, -1) \rangle}{\langle (1, 0, -1), (1, 0, -1) \rangle} \cdot (1, 0, -1) \\
&= (0, 1, -1) - \frac{1}{2} \cdot (1, 0, -1) \\
&= \frac{1}{2} \cdot (-1, 2, -1)
\end{aligned}
$$
Ahora, tenemos la siguiente base ortogonal:
$$
\{ (1, 1, 1), (1, 0, -1), (-1, 2, -1) \}
$$

Resta normalizarla:
$$
\begin{aligned}
||(1, 1, 1)|| &= \sqrt{ 3 } \\
||(1, 0, -1)|| &= \sqrt{ 2 } \\
||(-1, 2, -1)|| &= \sqrt{ 6 }
\end{aligned}
$$
$$
\mathcal{B}_{On} = \left\{  \frac{1}{\sqrt{ 3 }} \cdot (1, 1, 1), \frac{1}{\sqrt{ 2 }} \cdot (1, 0, -1), \frac{1}{\sqrt{ 6 }} \cdot (-1, 2, -1)  \right\}
$$

Entonces, podemos formar la siguiente matriz ortogonal:
$$
P = \begin{pmatrix}
\frac{1}{\sqrt{ 3 }} & \frac{1}{\sqrt{ 2 }} & -\frac{1}{\sqrt{ 6 }} \\
\frac{1}{\sqrt{ 3 }} & 0 & \frac{2}{\sqrt{ 6 }} \\
\frac{1}{\sqrt{ 3 }} & -\frac{1}{\sqrt{ 2 }} & -\frac{1}{\sqrt{ 6 }}
\end{pmatrix}
$$

En definitiva, la única opción que se corresponde con las características de una matriz ortogonal es la c.

### Opción correcta: C

---
## Ejercicio 3
Determinamos la matriz simétrica asociada a la forma cuadrática:
$$
Q(x, y, z) = x^{2} + 2y^{2} + z^{2} + 2xz
$$
$$
\implies Q(x, y, z) = \begin{pmatrix}
x & y & z
\end{pmatrix} \cdot \begin{pmatrix}
1 & 0 & 1 \\
0 & 2 & 0 \\
1 & 0 & 1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z
\end{pmatrix}
$$
Ahora, diagonalizamos la matriz:
$$
\begin{aligned}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
1 - \lambda & 0 & 1 \\
0 & 2 - \lambda & 0 \\
1 & 0 & 1 - \lambda
\end{pmatrix} \\
&= (1 - \lambda)^{2} \cdot (2 - \lambda) - (2 - \lambda) \\
&= (2 - \lambda) \cdot ((1 - \lambda)^{2} - 1) \\
&= (2 - \lambda) \cdot (\lambda^{2} - 2\lambda) \\
&= \lambda \cdot (2 - \lambda) \cdot (\lambda - 2) \\
&= -\lambda \cdot (\lambda - 2)^{2}
\end{aligned}
$$
Entonces, determinamos dos valores propios diferentes:
- $-\lambda = 0 \implies \lambda = 0$, con $ma(0) = 1$
- $\lambda - 2 = 0 \implies \lambda = 2$, con $ma(2) = 2$

Como vemos, tenemos un valor propio positivo y otro neutro, por lo que en base al teorema visto en clase, que indica que realizando el cambio de variable $y = P^{t}x$, y considerando la fórma cuadrática $Q'(x, y, z) = y^{t} A y$, tenemos que:
$$
Q'(x, y, z) = 2x^{2} + 2y^{2} + 0z^{2}
$$
(pudiendo cambiar dependiendo del orden en el que consideremos los vectores propios normalizados para formar $P$).

En conclusión, nos basamos en los signos de los valores propios para clasificar $Q$, por lo que en este caso es semidefinida positiva.

### Opción correcta: D

---
## Ejercicio 4
Determinamos la matriz asociada a la forma cuadrática:
$$
Q(x, y) = x^{2} + 2axy + 4y^{2}
$$
$$
\implies Q(x, y) = \begin{pmatrix}
x & y
\end{pmatrix} \cdot \begin{pmatrix}
1 & a \\
a & 4
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix}
$$
Ahora, diagonalizamos la matriz:
$$
\begin{aligned}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
1 - \lambda & a \\
a & 4 - \lambda
\end{pmatrix} \\
&= (1 - \lambda) \cdot (4 - \lambda) - a^{2} \\
&= \lambda^{2} - 5\lambda + 4 - a^{2}
\end{aligned}
$$
Ahora, analizamos las raíces del polinomio característico, que serán los valores propios a considerar:
$$
\begin{aligned}
\lambda &= \frac{5 \pm \sqrt{ (-5)^{2} - 4 \cdot 1 \cdot (4 - a^{2}) }}{2 \cdot 1} \\
&= \frac{5 \pm \sqrt{ 25 - 16 + 4a^{2} }}{2} \\
&= \frac{5 \pm \sqrt{ 9 + 4a^{2} }}{2} \\
&\implies \lambda_{1} = \frac{5 + \sqrt{ 9 + 4a^{2} }}{2} \land \frac{5 - \sqrt{ 9 + 4a^{2} }}{2}
\end{aligned}
$$
Ahora, para que la forma cuadrática sea definida positiva, ambas raíces tienen que ser positivas y reales (cosa que está asegurada ya que $9 + 4a^{2} > 0, \forall a \in \mathbb{R}$). Entonces, tiene que cumplirse la siguiente condición:
$$
5 - \sqrt{ 9 + 4a^{2} } > 0 \implies 5 > \sqrt{ 9 + 4a^{2} } \implies 25 > 9 + 4a^{2} \implies 16 > 4a^{2} \implies 4 > a^{2} \implies 2 > |a|
$$

En conclusión, $Q(x, y)$ es definida positiva si y solo si $|a| < 2$.

### Opción correcta: C

---
## Ejercicio 5
Sabemos que los subespacios propios asociados a valores propios diferentes son ortogonales. Por lo tanto:
$S_{2} = [\{ (0, 0, 1), (1, -1, 0) \}]$ (por ejemplo, aunque se podría haber considerado otros vectores que fueran ortogonales al $(1, 1, 0)$).

Entonces, podemos determinar como se transforman los vectores de la base canónica $(1, 0, 0), (0, 1, 0), (0, 0, 1)$:
$$
\begin{aligned}
T(1, 0, 0) &= \frac{1}{2} \cdot T((1, 1, 0) + (1, -1, 0)) = \frac{1}{2} \cdot (T(1, 1, 0) + T(1, -1, 0)) = \frac{1}{2} \cdot ((5, 5, 0) + (2, -2, 0)) = \frac{1}{2} \cdot (7, 3, 0) = \left( \frac{7}{2}, \frac{3}{2}, 0 \right) \\
T(0, 1, 0) &= \frac{1}{2} \cdot T((1, 1, 0) - (1, -1, 0)) = \frac{1}{2} \cdot (T(1, 1, 0) - T(1, -1, 0)) = \frac{1}{2} \cdot ((5, 5, 0) - (2, -2, 0)) = \frac{1}{2} \cdot (3, 7, 0) = \left( \frac{3}{2}, \frac{7}{2}, 0 \right) \\
T(0, 0, 1) &= (0, 0, 2)
\end{aligned}
$$

En conclusión:
$$
\begin{align}
T(x, y, z) &= x \cdot T(1, 0, 0) + y \cdot T(0, 1, 0) + z \cdot T(0, 0, 1) \\
&= x \cdot \left( \frac{7}{2}, \frac{3}{2}, 0 \right) + y \cdot  \left( \frac{3}{2}, \frac{7}{2}, 0 \right) + z \cdot (0, 0, 2) \\
&= \left( \frac{7x + 3y}{2}, \frac{3x + 7y}{2}, 2z \right)
\end{align}
$$

### Opción correcta: B
