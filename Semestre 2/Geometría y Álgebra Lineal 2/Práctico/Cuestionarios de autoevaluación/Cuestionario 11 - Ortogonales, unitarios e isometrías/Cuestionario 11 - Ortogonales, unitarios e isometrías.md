# Verdadero o falso
## Pregunta 1
El enunciao es ==verdadero==, ya que se trata de un operador que preserva la norma (y por ende también el producto interno), por lo que es una isometría lineal. Además, por ser un operador, sus espacios de partida y llegada son los mismos, por lo que tienen igual dimensión, entonces $T$ es sobreyectiva, y como es inyectiva por ser isometría, es biyectiva. De esta manera, sabemos que se verifica que $T$ es invertible y $T^{-1} = T^{*}$.

En conclusión, estas son las condiciones necesarias que tiene que cumplir un operador para ser ortogonal o unitario.

---
## Pregunta 2
El enunciado es ==falso==, ya que la implicación se da si los vectores $v$ y $w$ son ortogonales, y en ese caso sus imágenes mantienen dicha relación. Sin embargo, no se establece que pasa en el caso de que no sean ortogonales. Por ejemplo, una transformación que multiplica un vector por un escalar fijo mantiene dicha propiedad, pero no es una isometría (ya que no preserva la norma).

---
## Pregunta 3
El enunciado es ==falso==, ya que las columnas pueden tener norma 1, pero además tienen que formar una base ortogonal del cuerpo correspondiente en el que estemos trabajando.

En definitiva, no solo tienen que tener norma 1, sino que tienen que formar una base ortonormal de $\mathbb{R}^{n}$ o $\mathbb{C}^{n}$ según sea el caso.

---
## Pregunta 4
El enunciado es ==verdadero==.

Lo probamos a continuación:
Consideramos $\lambda_{1}$ y $\lambda_{2}$ valores propios distintos, asociados a $v_{1}$ y $v_{2}$ respectivamente. Considerando que $T$ es una isometría:
$$
\langle v_{1}, v_{2} \rangle = \langle T(v_{1}), T(v_{2}) \rangle = \langle \lambda_{1}v_{1}, \lambda_{2}v_{2} \rangle = \lambda_{1} \overline{\lambda_{2}} \cdot \langle v_{1}, v_{2} \rangle
$$
Entonces:
$$
\langle v_{1}, v_{2} \rangle = \lambda_{1} \overline{\lambda_{2}} \cdot \langle v_{1}, v_{2} \rangle \implies (1 - \lambda_{1} \overline{\lambda_{2}}) \cdot \langle v_{1}, v_{2} \rangle = 0 \implies \overline{\lambda_{2}}(\lambda_{2} - \lambda_{1}) \cdot \langle v_{1}, v_{2} \rangle = 0
$$
Ahora, como $\lambda_{2} \neq \lambda_{1}$, entonces $\overline{\lambda_{2}}(\lambda_{2} - \lambda_{1}) \neq 0$ (considerando además que como todos tienen módulo 1 son diferentes de 0).

En conclusión, necesariamente tiene que cumplirse que $\langle v_{1}, v_{2} \rangle = 0$, lo que verifica que subespacios propios distintos son ortogonales.

---
## Pregunta 5
El enunciado es ==verdadero==, probándolo a continuación:

$T$ es ortogonal/unitario, entonces es una isometría, por lo que:
$$
\langle v_{1}, v_{2} \rangle = \langle T(v_{1}), T(v_{2}) \rangle, \forall v_{1}, v_{2} \in V
$$
De esta manera, también ocurre puntualmente para $S$:
$$
\langle s_{1}, s_{2} \rangle = \langle T(s_{1}), T(s_{2}) \rangle, \forall s_{1}, s_{2} \in V
$$

Ahora, consideramos $s' \in S^{\perp}$ y $s \in S$ genéricos:
$$
\langle s, s' \rangle = 0
$$
Pero como $T$ es una isometría:
$$
\langle s, s' \rangle = \langle T(s), T(s') \rangle = 0
$$

Finalmente, considerando que $S$ es T-invariante, y por lo tanto $T(s) \in S, \forall s \in S$, entonces deducimos que $T(s') \perp T(s), \forall T(s) \in S \implies T(s') \in S^{\perp}$.

En conclusión, $S^{\perp}$ es T-invariante.


---
## Pregunta 6
El enunciado es ==falso==. Tenemos el caso de los operadores ortogonales, los cuales son isometrías (y por lo tanto conservan el producto interno) y sin embargo no siempre son diagonalizables, ya que las raíces del polinomio característico pueden no estar en el cuerpo (pueden ser complejas).

---
## Pregunta 7
El enunciado es ==verdadero==, ya que vimos que las isometrías que se corresponden con simetrías presentan matrices simétricas en bases canónicas, pues se trata de operadores autoadjuntos (y por lo tanto diagonalizables, cuyos valores propios son -1 y 1).

---
## Pregunta 8
El enunciado es ==falso==. Solo conociendo que el determinante es 1, puede ser cualquiera de los siguientes casos:
- Rotación de grado $\theta$ con respecto de $[u]$ (subespacio propio asociado al valor 1).
- Rotación de grado $\pi$ con respecto al eje $[u_{1}]$ (subespacio propio asociado al valor 1).

Por esta razón, no podemos confirmar nada sin primero estudiar la traza.

CORRECCIÓN: es ==verdadero==, ya que siempre que $\det(A) = 1$ se corresponde con una rotación, habiendo dos casos posibles, siendo uno de ellos un caso puntual del genérico.

---
# Múltiple opción
## Ejercicio 1
Tenemos que verificar cual de las matrices presentadas tiene columnas que forman una base ortonormal de $\mathbb{C}^{2}$.

Descartamos de inmediato las opciones a y c, ya que tienen columnas que no tienen norma 1.

Entonces, pasamos a estudiar la norma y el producto interno entre los vectores de la matriz b:
$$
\begin{aligned}
||\frac{1}{\sqrt{ 2 }} \cdot (1, i)|| &= \sqrt{ \langle \frac{1}{\sqrt{ 2 }} \cdot (1, i), \frac{1}{\sqrt{ 2 }} \cdot (1, i) \rangle } \\
&= \sqrt{ \frac{1}{2} \cdot \langle (1, i), (1, i) \rangle } \\
&= \sqrt{ \frac{1}{2} \cdot (1^{2} + i \cdot (-i)) } \\
&= \sqrt{ \frac{1}{2} \cdot (1 + 1) } \\
&= \sqrt{ 1 } \\
&= 1 \\
||\frac{1}{\sqrt{ 2 }} \cdot (i, -1)|| &= \sqrt{ \langle \frac{1}{\sqrt{ 2 }} \cdot (i, -1), \frac{1}{\sqrt{ 2 }} \cdot (i, -1) \rangle } \\
&= \sqrt{ \frac{1}{2} \cdot \langle (i, -1), (i, -1) \rangle } \\
&= \sqrt{ \frac{1}{2} \cdot (i \cdot (-i) + (-1)^{2}) } \\
&= \sqrt{ \frac{1}{2} \cdot (1 + 1) } \\
&= \sqrt{ 1 } \\
&= 1
\end{aligned}
$$
$$
\begin{aligned}
\langle \frac{1}{\sqrt{ 2 }} \cdot (1, i), \frac{1}{\sqrt{ 2 }} \cdot (i, -1) \rangle &= \frac{1}{2} \cdot \langle (1, i), (i, -1) \rangle \\
&= \frac{1}{2} \cdot (1 \cdot (-i) + i \cdot (-1)) \\
&= \frac{1}{2} \cdot (-i - i) \\
&= -\frac{2}{2}i \\
&= -i
\end{aligned}
$$

En conclusión, la matriz de la opción c es unitaria, ya que las columnas de la opción b no son ortogonales.

### Opción correcta: C

---
## Ejercicio 2
Lo primero es asegurar que $A$ es ortogonal (lo es ya que sus columnas forman una base ortonormal de $\mathbb{R}^{3}$).

El determinante parece algo complicado de determinar, así que comencemos con la traza:
$$
tr(A) = \frac{2}{3} \times 3 = 2
$$
Entonces, considerando los posibles escenarios:
- Rotación de $\theta$ respecto de $[u]$: $tr(A) = 1 + 2\cos\theta$
- Simetría respecto del plano $[u, u_{1}]$: $tr(A) = 1$
- Composición de rotación de $\theta$ sobre eje $[u]$ con simetría axial respecto de $[u]^{\perp}$ $[u, u_{1}]$: $tr(A) = -1 + 2\cos\theta$
- Rotación de ángulo $\pi$ respecto de $[u_{2}]$: $tr(A) = -1$

Entonces, el único caso posible es el de rotación de $\theta$ respecto de $[u]$, ya que $-2 \leq 2\cos\theta \leq 2$

Procedemos a determinar los elementos de la isometría:

Angulo $\theta$:
$$
2\cos\theta = 1 \implies \cos\theta = \frac{1}{2} \implies \theta = \frac{\pi}{3}
$$
Eje $[u]$ (subespacio propio $S_{1}$):
$$
\begin{aligned}
Ker\begin{pmatrix}
-\frac{1}{3} & -\frac{1}{3} & \frac{2}{3} \\
\frac{2}{3} & -\frac{1}{3} & -\frac{1}{3} \\
-\frac{1}{3} & \frac{2}{3} & -\frac{1}{3}
\end{pmatrix} &\implies \begin{pmatrix}
-\frac{1}{3} & -\frac{1}{3} & \frac{2}{3} \\
\frac{2}{3} & -\frac{1}{3} & -\frac{1}{3} \\
-\frac{1}{3} & \frac{2}{3} & -\frac{1}{3}
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
1 & -1 & 0 \\
1 & 0 & -1 \\
0 & 0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x - y = 0 \\
x - z = 0
\end{cases} \implies z = x \land y = x \\
&\implies S_{1} = \{ (x, x, x) \in \mathbb{R}^{3} : x \in \mathbb{R} \} = [(1, 1, 1)]
\end{aligned}
$$

En conclusión, $A$ se corresponde con una rotación de ángulo $\frac{\pi}{3}$ con respecto al eje $[(1, 1, 1)]$.

### Opción correcta: B

---
## Ejercicio 3
Si el determinante es -1, entonces puede tratarse de la simetría respecto a un plano $[u, u_{1}]$, o de la composición de una rotación de ángulo $\theta$ respecto al eje $[u]$ y la simetría respecto al plano $[u]^{\perp}$.

Sabemos que las simetrías son diagonalizables (pues sus matrices asociadas en bases ortonormales son simétricas y por lo tanto se trata de transformaciones autoadjuntas que se pueden diagonalizar), y tienen valores propios 1 (para los vectores que quedan fijos) y -1 (los que no forman parte del plano, se invierten).

La c y la d quedan descartadas.

La a me hace dudar, ya que es la simetría respecto al plano formado por los vectores asociados al valor propio 1 y ningún otro. Además, sabiendo el determinante no podemos asegurar que se trate de una simetría (por lo mencionado al principio).

Considero que la b es la única opción correcta.

### Opción correcta: B

CORRECCIÓN:
En realidad, la opción correcta es la d, ya que el resto de opciones se corresponden con casos particulares ($\theta$ particulares).

### Opción corregida: D

---
## Ejercicio 4
Considerando que estamos trabajando en la base canónica, entonces tenemos que encontrar valores de $x, y, z$ que aseguren que las columnas de $A$ formen una base ortonormal de $\mathbb{R}^{3}$. Además, la matriz no puede ser simétrica, ya que en dicho caso se trataría de un operador autoadjunto, cosa que sabemos que no sucede para las rotaciones (solo para las simetrías).

Entonces:
$$
\begin{aligned}
||\frac{1}{3} \cdot (1, 2, x)|| &= \sqrt{ \langle \frac{1}{3} \cdot (1, 2, x), \frac{1}{3} \cdot (1, 2, x) \rangle } \\
&= \sqrt{ \frac{1}{9} \cdot \langle (1, 2, x), (1, 2, x) \rangle } \\
&= \sqrt{ \frac{1}{9} \cdot (1^{2} + 2^{2} + x^{2}) } \\
&= \sqrt{ \frac{1}{9} \cdot (5 + x^{2}) } \\
&= \sqrt{ \frac{5}{9} + \frac{x^{2}}{9} } \\
||\frac{1}{3} \cdot (2, 1, y)|| &= \sqrt{ \langle \frac{1}{3} \cdot (2, 1, y), \frac{1}{3} \cdot (2, 1, y) \rangle } \\
&= \sqrt{ \frac{1}{9} \cdot \langle (2, 1, y), (2, 1, y) \rangle } \\
&= \sqrt{ \frac{1}{9} \cdot (2^{2} + 1^{2} + y^{2}) } \\
&= \sqrt{ \frac{1}{9} \cdot (5 + y^{2}) } \\
&= \sqrt{ \frac{5}{9} + \frac{y^{2}}{9} } \\
||\frac{1}{3} \cdot (2, -2, z)|| &= \sqrt{ \langle \frac{1}{3} \cdot (2, -2, z), \frac{1}{3} \cdot (2, -2, z) \rangle } \\
&= \sqrt{ \frac{1}{9} \cdot \langle (2, -2, z), (2, -2, z) \rangle } \\
&= \sqrt{ \frac{1}{9} \cdot (2^{2} + (-2)^{2} + z^{2}) } \\
&= \sqrt{ \frac{1}{9} \cdot (8 + z^{2}) } \\
&= \sqrt{ \frac{8}{9} + \frac{z^{2}}{9} }
\end{aligned}
$$
$$
\implies \frac{5}{9} + \frac{x^{2}}{9} = 1 \implies \frac{x^{2}}{9} = \frac{4}{9} \implies x^{2} = 4 \implies x = \pm 2
$$
$$
\implies \frac{5}{9} + \frac{y^{2}}{9} = 1 \implies \frac{y^{2}}{9} = \frac{4}{9} \implies y^{2} = 4 \implies y = \pm 2
$$
$$
\implies \frac{8}{9} + \frac{z^{2}}{9} = 1 \implies \frac{z^{2}}{9} = \frac{1}{9} \implies z^{2} = 1 \implies z = \pm 1
$$
Ahora, verificamos la ortogonalidad entre los vectores:
$$
\begin{aligned}
\langle \frac{1}{3} \cdot (1, 2, x), \frac{1}{3} \cdot (2, 1, y) \rangle &= \frac{1}{9} \cdot \langle (1, 2, x), (2, 1, y) \rangle \\
&= \frac{1}{9} \cdot (2 + 2 + xy) \\
&= \frac{4}{9} + \frac{xy}{9} \implies xy = -4 \\
\langle \frac{1}{3} \cdot (1, 2, x), \frac{1}{3} \cdot (2, -2, z) \rangle &= \frac{1}{9} \cdot \langle (1, 2, x), (2, -2, z) \rangle \\
&= \frac{1}{9} \cdot (2 - 4 + xz) \\
&= -\frac{2}{9} + \frac{xz}{9} \implies xz = 2 \\
\langle \frac{1}{3} \cdot (2, 1, y), \frac{1}{3} \cdot (2, -2, z) \rangle &= \frac{1}{9} \cdot \langle (2, 1, y), (2, -2, z) \rangle \\
&= \frac{1}{9} \cdot (4 - 2 + yz) \\
&= \frac{2}{9} + \frac{yz}{9} \implies yz = -2
\end{aligned}
$$
Entonces, $x$ e $y$ tienen signos diferentes y $x$ y $z$ tienen mismo signo, lo que nos deja dos opciones:
$$
(2, -2, 1), (-2, 2, -1)
$$

Sin embargo, consideremos que $A$ no puede ser simétrica, ya que en caso de serlo se trataría de un operador autoadjunto, y sabemos que esto no pasa con las rotaciones (no son diagonalizables). Por lo tanto, necesariamente tenemos que considerar $(x, y, z) = (-2, 2, -1)$.

### Opción correcta: A

---
## Ejercicio 5
Primero, analicemos el determinante de la matriz:
$$
\det(A) = \frac{5}{13} \cdot \left( -\frac{5}{13} \right) - \left( \frac{12}{13} \right)^{2} = -\frac{25}{169} - \frac{144}{169} = -1
$$
Entonces, necesariamente se trata de una simetría con respecto a un eje (dado por el subespacio propio $S_{1}$). También podíamos notarlo ya que $A$ es simétrica.

Ahora, calculamos los elementos de la simetría:

Subespacio propio $S_{1}$:
$$
\begin{aligned}
Ker\begin{pmatrix}
-\frac{8}{13} & \frac{12}{13} \\
\frac{12}{13} & -\frac{18}{13}
\end{pmatrix} &\implies \begin{pmatrix}
-\frac{8}{13} & \frac{12}{13} \\
\frac{12}{13} & -\frac{18}{13}
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
2 & -3 \\
0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
2x - 3y = 0
\end{cases} \implies y = \frac{2}{3}x \\
&\implies S_{1} = \left\{  \left( x, \frac{2}{3}x \right) \in \mathbb{R}^{2} : x \in \mathbb{R}  \right\} = \left[ \left( 1, \frac{2}{3} \right) \right]
\end{aligned}
$$

En conclusión, $A$ es una simetría con respecto al eje dado por la recta $y = \frac{2}{3}x$.

### Opción correcta:  D

---
## Ejercicio 6
Determinemos la matriz asociada a $T$ en la base canónica $\mathcal{C} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$:
$$
\begin{aligned}
T(1, 0, 0) &= (-1, 0, 0) \\
T(0, 1, 0) &= (0, 0, 1) \\
T(0, 0, 1) &= (0, -1, 0)
\end{aligned}
$$
$$
\implies \space_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
-1 & 0 & 0 \\
0 & 0 & -1 \\
0 & 1 & 0
\end{pmatrix}
$$

Como vemos, la matriz no es simétrica, y su determinante es $\det(A) = (-1) \cdot (0 - (-1)) = (-1) \cdot 1 = -1$. Además, su traza es $-1$.

Considerando el determinante, tenemos dos posibilidades:
- Simetría respecto al plano $[u, u_{1}]$. En este caso, $tr(A) = -1$.
- Composición de rotación de $\theta$ respecto de $[u]$ y simetría respecto de $[u]^{\perp}$. En este caso, $tr(A) = -1 + 2\cos\theta$.

Como vemos, la matriz no es simétrica en una base ortonormal, por lo que podemos descartar la posibilidad de que sea una simetría.

Entonces, se trata de la composición mencionada.

Por si acaso, analizamos los valores propios de $T$:
$$
\begin{aligned}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
-1 - \lambda & 0 & 0 \\
0 & -\lambda & -1 \\
0 & 1 & -\lambda
\end{pmatrix} \\
&= (-1 - \lambda) \cdot (\lambda^{2} + 1)
\end{aligned}
$$
Entonces, tenemos dos valores propios:
- $\lambda^{2} + 1 = 0 \implies \lambda^{2} = -1 \implies \lambda = \sqrt{ -1 } = i$, con $ma(i) = 1$.
- $-1 - \lambda = 0 \implies \lambda = -1$, con $ma(-1) = 1$.

Como vemos, el único valor propio real es $-1$.

### Opción correcta: C
