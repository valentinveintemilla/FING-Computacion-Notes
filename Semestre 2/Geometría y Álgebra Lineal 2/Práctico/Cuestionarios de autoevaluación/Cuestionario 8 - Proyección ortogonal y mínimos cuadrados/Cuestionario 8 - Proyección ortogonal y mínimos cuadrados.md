# Verdadero o falso
## Pregunta 1
La afirmación es ==verdadera==, ya que al aplicar mínimos cuadrados estamos buscando la mejor aproximación a una solución del sistema. Sin embargo, cuando el sistema es compatible, la mejor aproximación a una solución es, de hecho, la solución del sistema.

---
## Pregunta 2
La afirmación es ==falsa==. En una situación donde el sistema no tiene solución, y aplicamos el problema, obtenemos la mejor aproximación que se aproxima a satisfacer las condiciones establecidas. Si tenemos un sistema con solución única, dicha solución se corresponde con la mejor aproximación a una "solución".

Sin embargo, si tenemos un sistema compatible múltiple (con infinitas soluciones) y aplicamos el método, obtendremos un nuevo sistema compatible indeterminado, lo que significa infinitas soluciones.

---
## Pregunta 3
La afirmación es ==falsa==. En realidad, solo podemos calcular la proyección ortogonal sobre $S$ considerando una base ortonormal $\mathcal{B} = \{ w_{1}, \dots, w_{k} \}$, siendo la fórmula:
$$
P_{S}(v) = \sum_{i = 1}^{k} \langle v, v_{i} \rangle v_{i}, \forall v \in V
$$

---
## Pregunta 4
Por los resultados presentados en el curso, tenemos que $\hat{x}$ es solución por mínimos cuadrados $\Longleftrightarrow$ $A \hat{x} = P_{Col(A)}(b)$, siendo $Col(A)$ el subespacio generado por las columnas de $A$. Esto significa que $b - A \hat{x} = b - P_{Col(A)}(b)$, y si además consideramos la expresión de $b$ a partir de sus proyecciones ortogonales, $b = P_{Col(A)}(b) + P_{Col(A)^{\perp}}(b)$, tenemos que $b - P_{Col(A)}(b) = P_{Col(A)^{\perp}}(b)$.

En conclusión, considerando que si un elemento pertenece a $S^{\perp}$, entonces es ortogonal a todos los elementos de $S$, puntualmente a cualquier conjunto, por lo que la afirmación es ==verdadera==.

---
## Pregunta 5
En este caso, la proyección ortogonal de un vector $v$ sobre $S$ es:
$$
P_{S}(v) = \langle v, e_{1} \rangle e_{1}
$$
Por lo tanto, todo depende del producto interno $\langle v, e_{1} \rangle$, cuyo valor puede variar según el producto interno considerado en $\mathbb{K}^{2}$.

Entonces, la afirmación es ==falsa==.

---
## Pregunta 6
Determinamos la proyección ortogonal de $v$ sobre $S_{1}$ considerando la base ortonormal $\{ v_{1}, \dots, v_{r} \}$:
$$
P_{S_{1}}(v) = \sum_{i = 1}^{r} \langle v, v_{i} \rangle v_{i}
$$

Ahora, sabiendo que $S_{1} \subseteq S_{2}$, entonces consideremos a base ortonormal de $S_{2}$ $\{ v_{1}, \dots, v_{r}, v_{r + 1}, \dots, v_{n} \}$. Entonces, tenemos que:
$$
P_{S_{2}}(v) = \sum_{i = 1}^{n} \langle v, v_{i} \rangle v_{i} = \sum_{i = 1}^{r} \langle v, v_{i} \rangle v_{i} + \sum_{i = r + 1}^{n} \langle v, v_{i} \rangle v_{i} = P_{S_{1}}(v) + \sum_{i = r + 1}^{n} \langle v, v_{i} \rangle v_{i}
$$

En conclusión, la afirmación es ==falsa==.

CORRECCIÓN:
Es ==verdadera==, analizar explicación en la hoja de soluciones.

---
# Múltiple opción
## Ejercicio 1
En este caso, tenemos que:
$$
\begin{aligned}
1 &= \alpha + \beta \cdot 0 = \alpha \\
1 &= \alpha + \beta \\
3 &= \alpha + 2\beta
\end{aligned}
$$

De esta manera, el sistema a desarrollar es el siguiente:
$$
\begin{pmatrix}
1 & 0 \\
1 & 1 \\
1 & 2
\end{pmatrix} \cdot \begin{pmatrix}
\alpha \\
\beta
\end{pmatrix} = \begin{pmatrix}
1 \\
1 \\
3
\end{pmatrix}
$$
Entonces, multiplicamos a ambos lados de la igualdad por la izquierda por
$$
A^{t} = \begin{pmatrix}
1 & 0 \\
1 & 1 \\
1 & 2
\end{pmatrix}^{t} = \begin{pmatrix}
1 & 1 & 1 \\
0 & 1 & 2
\end{pmatrix}
$$
$$
\begin{pmatrix}
1 & 1 & 1 \\
0 & 1 & 2
\end{pmatrix} \cdot \begin{pmatrix}
1 & 0 \\
1 & 1 \\
1 & 2
\end{pmatrix} = \begin{pmatrix}
3 & 3 \\
3 & 5
\end{pmatrix}
$$
$$
\begin{pmatrix}
1 & 1 & 1 \\
0 & 1 & 2
\end{pmatrix} \cdot \begin{pmatrix}
1 \\
1 \\
3
\end{pmatrix} = \begin{pmatrix}
5 \\
7
\end{pmatrix}
$$
Entonces, el nuevo sistema a resolver es:
$$
\begin{pmatrix}
3 & 3 \\
3 & 5
\end{pmatrix} \cdot \begin{pmatrix}
\alpha \\
\beta
\end{pmatrix} = \begin{pmatrix}
5 \\
7
\end{pmatrix}
$$
$$
\begin{cases}
3\alpha + 3\beta = 5 \\
3\alpha + 5\beta = 7
\end{cases} \implies 2\beta = 2 \implies \beta = 1 \implies 3\alpha = 2 \implies \alpha = \frac{2}{3}
$$

En conclusión, la recta que mejor aproxima a la solución buscada es:
$$
y = \frac{2}{3} + t
$$

### Opción correcta: B

---
## Ejercicio 2
Para determinar la proyección ortogonal de $v$ sobre $S$, primero tenemos que hallar una base ortonormal de $S$, tomando como referencia la base provista $\{ (1, 1, 0), (1, 0, 1) \}$ y aplicando Gram-Schmidt:
$$
\mathcal{B}_{Og} = \{ w_{1}, w_{2} \}
$$
$$
w_{1} = (1, 1, 0)
$$
$$
\begin{aligned}
w_{2} &= (1, 0, 1) - \frac{\langle (1, 0, 1), (1, 1, 0) \rangle}{\langle (1, 1, 0), (1, 1, 0) \rangle} \cdot (1, 1, 0) \\
&= (1, 0, 1) - \frac{1}{2} \cdot (1, 1, 0) \\
&= \frac{1}{2} \cdot \left( 1, -1, 2 \right)
\end{aligned}
$$
Ahora, estudiamos la norma de cada vector para llegar a una base normalizada:
$$
\begin{aligned}
||(1, 1, 0)|| &= \sqrt{ 2 } \\
||\frac{1}{2} \cdot \left( 1, -1, 2 \right)|| &= \sqrt{ \langle \frac{1}{2} \cdot \left( 1, -1, 2 \right), \frac{1}{2} \cdot \left( 1, -1, 2 \right) \rangle } \\
&= \sqrt{ \frac{1}{4} \cdot \langle \left( 1, -1, 2 \right), \left( 1, -1, 2 \right) \rangle } \\
&= \sqrt{ \frac{1}{4} \cdot (1^{2} + (-1)^{2} + 2^{2}) } \\
&= \sqrt{ \frac{1}{4} \cdot 6 } \\
&= \sqrt{ \frac{3}{2} } \\
&= \frac{\sqrt{ 3 }}{\sqrt{ 2 }}
\end{aligned}
$$
Entonces, procedemos a determinar la base ortogonal:
$$
\mathcal{B}_{On} = \left\{  \frac{1}{||w_{1}||} \cdot w_{1}, \frac{1}{||w_{2}||} \cdot w_{2}  \right\} = \left\{  \frac{1}{\sqrt{ 2 }} \cdot (1, 1, 0), \frac{1}{\sqrt{ 6 }} \cdot (1, -1, 2)  \right\}
$$

Finalmente, calculamos $P_{S}(v)$:
$$
\begin{aligned}
P_{S}(v) &= \langle (1, 2, 3), \frac{1}{\sqrt{ 2 }} \cdot (1, 1, 0) \rangle \cdot \frac{1}{\sqrt{ 2 }} \cdot (1, 1, 0) + \langle (1, 2, 3), \frac{1}{\sqrt{ 6 }} \cdot (1, -1, 2) \rangle \cdot \frac{1}{\sqrt{ 6 }} \cdot (1, -1, 2) \\
&= \langle (1, 2, 3), (1, 1, 0) \rangle \cdot \frac{1}{2} \cdot (1, 1, 0) + \langle (1, 2, 3), (1, -1, 2) \rangle \cdot \frac{1}{6} \cdot (1, -1, 2) \\
&= (1^{2} + 2 \cdot 1 + 3 \cdot 0) \cdot \frac{1}{2} \cdot (1, 1, 0) + (1^{2} + 2 \cdot (-1) + 3 \cdot 2) \cdot \frac{1}{6} \cdot (1, -1, 2) \\
&= 3 \cdot \frac{1}{2} \cdot (1, 1, 0) + 5 \cdot \frac{1}{6} \cdot (1, -1, 2) \\
&= \left( \frac{3}{2}, \frac{3}{2}, 0 \right) + \left( \frac{5}{6}, -\frac{5}{6}, \frac{5}{3} \right) \\
&= \left( \frac{14}{6}, \frac{4}{6}, \frac{5}{3} \right) \\
&= \left( \frac{7}{3}, \frac{2}{3}, \frac{5}{3} \right)
\end{aligned}
$$

En conclusión, $P_{S}(1, 2, 3) = \left( \frac{7}{3}, \frac{2}{3}, \frac{5}{3} \right)$.

### Opción correcta: C

---
## Ejercicio 3
En este caso, queremos encontrar la proyección ortogonal de $x^{3}$ sobre $\mathbb{R}_{2}[x]$.

Comenzamos determinando una base ortonormal de $\mathbb{R}_{2}[x]$:
$$
\mathcal{B} = \{ 1, x, x^{2} \}
$$
Aplicamos G-S para obtener una base ortonormal:
$$
\mathcal{B}_{Og} = \{ w_{1}, w_{2}, w_{3} \}
$$
$$
w_{1} = 1
$$
$$
\begin{aligned}
w_{2} &= x - \frac{\langle x, 1 \rangle}{\langle 1, 1 \rangle} \cdot 1 \\
&= x - \cancel{ \frac{0}{2} \cdot 1 } \\
&= x
\end{aligned}
$$
$$
\begin{aligned}
w_{2} &= x^{2} - \frac{\langle x^{2}, x \rangle}{\langle x, x \rangle} \cdot x - \frac{\langle x^{2}, 1 \rangle}{\langle 1, 1 \rangle} \cdot 1 \\
&= x^{2} - \cancel{ \frac{0}{\frac{2}{3}} \cdot x } - \frac{\frac{2}{3}}{2} \cdot 1 \\
&= x^{2} - \frac{1}{3}
\end{aligned}
$$

Entonces, determinamos la siguiente base ortogonal:
$$
\mathcal{B}_{Og} = \left\{  1, x, x^{2} - \frac{1}{3}  \right\}
$$

Resta normalizar la base:
$$
\begin{aligned}
||1|| &= \sqrt{ 2 } \\
||x|| &= \sqrt{ \frac{2}{3} } = \frac{\sqrt{ 2 }}{\sqrt{ 3 }} \\
||x^{2} - \frac{1}{3}|| &= \sqrt{ \langle x^{2} - \frac{1}{3}, x^{2} - \frac{1}{3} \rangle } \\
&= \sqrt{ \int_{-1}^{1} x^{4} - \frac{2}{3}x^{2} + \frac{1}{9} } \\
&= \sqrt{ \int_{-1}^{1} x^{4} dx - \frac{2}{3} \cdot \int_{-1}^{1} x^{2} dx + \frac{1}{9} \cdot \int_{-1}^{1} 1 dx } \\
&= \sqrt{ \frac{2}{5} - \frac{2}{3} \cdot \frac{2}{3} + \frac{1}{9} \cdot 2 } \\
&= \sqrt{ \frac{8}{45} } \\
&= \frac{\sqrt{ 8 }}{\sqrt{ 45 }}
\end{aligned}
$$

Entonces, normalizamos los vectores:
$$
\begin{aligned}
\mathcal{B}_{On} &= \left\{  \frac{1}{||w_{1}||} \cdot w_{1}, \frac{1}{||w_{2}||} \cdot w_{2}, \frac{1}{||w_{3}||} \cdot w_{3}  \right\} \\
&= \left\{  \frac{1}{\sqrt{ 2 }} \cdot 1, \frac{\sqrt{ 3 }}{\sqrt{ 2 }} \cdot x, \frac{\sqrt{ 45 }}{\sqrt{ 8 }} \cdot \left( x^{2} - \frac{1}{3} \right)  \right\}
\end{aligned}
$$

Finalmente, resta calcular $P_{\mathbb{R}_{2}[x]}(x^{3})$:
$$
\begin{aligned}
P_{\mathbb{R}_{2}[x]}(x^{3}) &= \langle x^{3}, \frac{1}{\sqrt{ 2 }} \rangle \cdot \frac{1}{\sqrt{ 2 }} + \langle x^{3}, \frac{\sqrt{ 3 }}{\sqrt{ 2 }} \cdot x \rangle \cdot \frac{\sqrt{ 3 }}{\sqrt{ 2 }} \cdot x + \langle x^{3}, \frac{\sqrt{ 45 }}{\sqrt{ 8 }} \cdot \left( x^{2} - \frac{1}{3} \right) \rangle \cdot \frac{\sqrt{ 45 }}{\sqrt{ 8 }} \cdot \left( x^{2} - \frac{1}{3} \right) \\
&= \langle x^{3}, 1 \rangle \cdot \frac{1}{2} + \langle x^{3}, x \rangle \cdot \frac{3}{2} \cdot x + \langle x^{3}, x^{2} - \frac{1}{3} \rangle \cdot \frac{45}{8} \cdot \left( x^{2} - \frac{1}{3} \right) \\
&= \cancel{ 0 \cdot \frac{1}{2} } + \frac{\cancel{ 2 }}{5} \cdot \frac{3}{\cancel{ 2 }} \cdot x + \left( \langle x^{3}, x^{2} \rangle - \langle x^{3}, \frac{1}{3} \rangle \right) \cdot \frac{45}{8} \cdot \left( x^{2} - \frac{1}{3} \right) \\
&= \frac{3}{5} \cdot x + \cancel{ \left( 0 - 0 \right) \cdot \frac{45}{8} \cdot \left( x^{2} - \frac{1}{3} \right) } \\
&= \frac{3}{5} \cdot x
\end{aligned}
$$

En conclusión, la mejor aproximación de $x^{3}$ por polinomios de $\mathbb{R}_{2}[x]$ es $\frac{3}{5} \cdot x$.

### Opción correcta: D

---
## Ejercicio 4
En este caso, como $b \not \in Col(A)$ (no pertenece al subespacio formado por las columnas de $A$), entonces $Ax = b$ es incompatible, ya que si $\hat{x}$ es solución por mínimos cuadrados, entonces $A \hat{x} = P_{Col(A)}(b) \neq b$.

Entonces, es necesario aplicar mínimos cuadrados para buscar la mejor aproximación de $A \hat{x}$ a $b$, o sea, la proyección ortogonal de $b$ sobre $Col(A)$.

Sabemos que la proyección ortogonal $\hat{b}$ existe, y el sistema $Ax = \hat{b}$ siempre es compatible, entonces descartamos la b.

Además, por álgebra lineal básica, el conjunto de todas las soluciones de un sistema lineal compatible $Ax = \hat{b}$ tiene la forma de una solución particular más el núcleo de la matriz:
$$
S = \hat{x}_{0} + Ker(A)
$$

La matriz $A$ tiene 5 filas y 3 columnas, y como $rg(A) = 2$, podemos aplicar el teorema de rango-nulidad:
$$
dim(Ker(A)) = \# Col(A) - rg(A) = 3 - 2 = 1
$$

Como $dim(Ker(A)) = 1$, entonces las infinitas soluciones del sistema forman una recta (espacio de dimensión 1). En conclusión, esto nos permite descartar las opciones c (ya que vimos que tenemos infinitas soluciones) y d (ya que el espacio de soluciones es de dimensión 1).

### Opción correcta: A
