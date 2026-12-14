## Ejercicio 1
### Parte a
En este caso, separemos a $V$ en dos subespacios: $S$ y $S^{\perp}$.

De esta manera, tenemos que $V = S \oplus S^{\perp}$, y siguiendo con este razonamiento consideramos la siguiente base ortonormal de $V$:
$$
\mathbb{B} = \{ \underbrace{ v_{1}, \dots, v_{r} }_{ \subset S^{\perp} }, \underbrace{ v_{r + 1}, \dots, v_{n} }_{ \subset S } \}
$$
con $\{ v_{1}, \dots, v_{r} \}$ base ortonormal de $S^{\perp}$ y $\{ v_{r + 1}, \dots, v_{n} \}$ base ortonormal de $S$.

Sabemos que $\mathbb{B}$ es ortonormal ya que está conformada por dos bases ortonormales, cuyos elementos son ortogonales entre sí (ya que pertenecen a subespacios ortogonales entre si).

Ahora, veamos como se aplica $T$ a cada uno de los vectores de $\mathbb{B}$:
$$
T(v_{i}) = (Id - 2P_{S})(v_{i}) = (Id)(v_{i}) - (2P_{S})(v_{i}) = v_{i} - 2 \cdot (P_{S})(v_{i}) = \begin{cases}
v_{i} - \vec{0} = v_{i}, \forall i \in \{ r + 1, \dots, n \} \\
v_{i} - 2v_{i} = -v_{i}, \forall i \in \{ r + 1, \dots, n \}
\end{cases}
$$

Entonces, sabemos que $\{ v_{1}, \dots, v_{r} \}$ son los vectores propios asociados al valor propio 1, mientras que $\{ v_{r + 1}, \dots, v_{n} \}$ son los vectores propios asociados al valor propio $-1$.

En conclusión, considerando que $\mathbb{B}$ es una base ortonormal de $V$ formada por vectores propios de $T$, entonces $T$ se diagonaliza en dicha base, y su matriz asociada es:
$$
_{\mathbb{B}}(T)_{\mathbb{B}} = \begin{pmatrix}
1 & \dots & 0 & 0 & \dots & 0 \\
\vdots & \ddots & \vdots & \vdots & \vdots & \vdots \\
0 & \dots & 1 & 0 & \dots & 0 \\
0 & \dots & 0 & -1 & \dots & 0 \\
\vdots & \vdots & \vdots & \vdots & \ddots & \vdots \\
0 & \dots & 0 & 0 & \dots & -1 \\
\end{pmatrix} = \begin{pmatrix}
Id & 0 \\
0 & -Id
\end{pmatrix}
$$

### Parte b
Considerando lo probado en la parte 1, $T$ se diagonaliza en una base ortonormal. Pero como la matriz asociada en dicha base es diagonal, entonces la misma es simétrica/hermítica. Por esta razón, determinamos que $T$ es autoadjunta, ya que su matriz asociada en una base ortonormal es simétrica/hermítica.

### Parte c
Como vemos, $T$ es autoadjunta, por lo que existe una base ortonormal formada por vectores propios en la cual $T$ se diagonaliza (la base $\mathbb{B}$ mismamente). Además, podemos ver por la forma de la matriz $_{\mathbb{B}}(T)_{\mathbb{B}}$, que por ser la forma diagonalizada de $T$, su diagonal está compuesta por los valores propios asociados a $T$, los cuales son -1 y 1 (reales -y por ende complejos- de norma 1).

En conclusión, considerando estas dos condiciones:
- Existe una base ortonormal de $V$ formada por vectores propios de $T$.
- Los valores propios asociados a $T$ tienen módulo 1.
Determinamos que $T$ es unitaria.

---
# 1 - Isometrías en $\mathbb{R}^{2}$
## Ejercicio 2
Para determinar que es una isometría, tenemos que probar que la matriz asociada a $S \circ T^{2}$ en una base ortonormal es una matriz ortogonal, o sea que sus columnas forman una base ortonormal de $\mathbb{R}^{2}$.

Luego, procedemos a estudiar el determinante de dicha matriz.

En caso de ser 1, nos encontramos ante una rotación, y tenemos que encontrar el ángulo $\theta$ sabiendo que la traza de la matriz asociada en una cierta base es $2 \cos \theta$ (y la traza, como el determinante, se mantiene en matrices semejantes).

Por otro lado, si es -1, se trata de una simetría axial, por lo que resta encontrar el subespacio asociado al valor propio 1, y el mismo será la recta con respecto a la cual se hace la simetría.

También podemos observar si la matriz asociada a una base canónica es simétrica, en cuyo caso se trata de una simetría axial.

Entonces, procedemos:
Consideramos la base ortonormal canónica $\mathcal{C} = \{ (1, 0), (0, 1) \}$. Calculamos la imagen de cada elemento:
$$
\begin{align}
(S \circ T^{2})(1, 0) &= S(T(T(1, 0))) = \frac{1}{\sqrt{ 2 }} \cdot S(T(1, 1)) = \frac{1}{2} \cdot S(0, 2) = \frac{1}{2} \cdot (2, 0) = (1, 0) \\
(S \circ T^{2})(0, 1) &= S(T(T(0, 1))) = \frac{1}{\sqrt{ 2 }} \cdot S(T(-1, 1)) = \frac{1}{2} \cdot S(-2, 0) = \frac{1}{2} \cdot (0, -2) = (0, -1)
\end{align}
$$
Entonces, la matriz asociada a $S \circ T^{2}$ en la base $\mathcal{C}$ es:
$$
_{\mathcal{C}}(S \circ T^{2})_{\mathcal{C}} = \begin{pmatrix}
1 & 0 \\
0 & -1
\end{pmatrix}
$$

Como vemos, la matriz asociada a una base ortonormal es simétrica, por lo que se trata de una simetría axial. También podemos verlo por el determinante, ya que en este caso es $-1$.

Ahora, procedemos a encontrar la recta con respecto a la cual se hace la simetría: el subespacio propio asociado a 1:

Mismo del calculo de imágenes que realizamos, podemos considerar $[(1, 0)]$ como el subespacio propio asociado a 1.

De esta manera, la recta con respecto a la que se realiza la simetría es la recta $y = 0$.

En conclusión, determinamos lo siguiente:
- $S \circ T^{2}$ es una simetría axial.
- La recta con respecto a la que se realiza la simetría es $y = 0$.

---
## Ejercicio 3
Procedemos con lo que establecimos anteriormente.

Tenemos que la matriz asociada a la base canónica $\mathcal{C} = \{ (1, 0), (0, 1) \}$ es:
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
-\frac{3}{5} & -\frac{4}{5} \\
-\frac{4}{5} & \frac{3}{5}
\end{pmatrix}
$$

Como la matriz asociada en una base canónica es simétrica, se trata de una simetría axial.

Calculamos el subespacio propio asociado a 1:
$$
\begin{aligned}
Ker\begin{pmatrix}
-\frac{8}{5} & -\frac{4}{5} \\
-\frac{4}{5} & -\frac{2}{5}
\end{pmatrix} &\implies \begin{pmatrix}
-\frac{8}{5} & -\frac{4}{5} \\
-\frac{4}{5} & -\frac{2}{5}
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
2 & 1 \\
0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
2x + y = 0
\end{cases} \implies y = -2x \\
&\implies S_{1} = \{ (x, -2x) \in \mathbb{R}^{2} : x \in \mathbb{R} \} = [\{ (1, -2) \}]
\end{aligned}
$$

Entonces, la recta con respecto a la cual se realiza la simetría es: $y = -2x$

En conclusión:
- $T$ es una simetría axial.
- La recta con respecto a la que se realiza la simetría es $y = -2x$.

---
## Ejercicio 4
### Parte a
Consideremos las rotaciones $R_{\theta_{1}}$ y $R_{\theta_{2}}$, y queremos probar que $(R_{\theta_{1}} \circ R_{\theta_{2}}) = R_{\theta_{1} + \theta_{2}}$. Consideremos la siguiente propiedad:
$$
(R_{\theta_{1}} \circ R_{\theta_{2}}) = R_{\theta_{1}} \cdot R_{\theta_{2}}
$$
(la matriz asociada a la composición de dos transformaciones lineales se corresponde con el producto de las matrices asociadas a esas dos transformaciones lineales en la misma base).

Entonces:
$$
\begin{aligned}
R_{\theta_{1}} \cdot R_{\theta_{2}} &= \begin{pmatrix}
\cos \theta_{1} & -\sin \theta_{1} \\
\sin \theta_{1} & \cos \theta_{1}
\end{pmatrix} \cdot \begin{pmatrix}
\cos \theta_{2} & -\sin \theta_{2} \\
\sin \theta_{2} & \cos \theta_{2}
\end{pmatrix} \\
&= \begin{pmatrix}
\cos \theta_{1} \cos \theta_{2} - \sin \theta_{1} \sin \theta_{2} & -\cos \theta_{1} \sin \theta_{2} - \sin \theta_{1} \cos \theta_{2} \\
\sin \theta_{1} \cos \theta_{2} + \cos \theta_{1} \sin \theta_{2} & -\sin \theta_{1} \sin \theta_{2} + \cos \theta_{1} \cos \theta_{2}
\end{pmatrix}
\end{aligned}
$$
Para concluir con el desarrollo, consideramos las siguientes igualdades trigonométricas:
$$
\begin{aligned}
\cos (\theta_{1} + \theta_{2}) = \cos \theta_{1} \cos \theta_{2} - \sin \theta_{1} \sin \theta_{2} \\
\sin (\theta_{1} + \theta_{2}) = \sin \theta_{1} \cos \theta_{2} + \cos \theta_{1} \sin \theta_{2}
\end{aligned}
$$
Entonces, tenemos que:
$$
\begin{aligned}
R_{\theta_{1}} \cdot R_{\theta_{2}} &= \begin{pmatrix}
\cos \theta_{1} \cos \theta_{2} - \sin \theta_{1} \sin \theta_{2} & -(\cos \theta_{1} \sin \theta_{2} + \sin \theta_{1} \cos \theta_{2}) \\
\sin \theta_{1} \cos \theta_{2} + \cos \theta_{1} \sin \theta_{2} & -\sin \theta_{1} \sin \theta_{2} + \cos \theta_{1} \cos \theta_{2}
\end{pmatrix} \\
&= \begin{pmatrix}
\cos(\theta_{1} + \theta_{2}) & -\sin(\theta_{1} + \theta_{2}) \\
\sin(\theta_{1} + \theta_{2}) & \cos(\theta_{1} + \theta_{2})
\end{pmatrix}
\end{aligned}
$$

Entonces, considerando que
$$
R_{\theta_{1} + \theta_{2}} = \begin{pmatrix}
\cos(\theta_{1} + \theta_{2}) & -\sin(\theta_{1} + \theta_{2}) \\
\sin(\theta_{1} + \theta_{2}) & \cos(\theta_{1} + \theta_{2})
\end{pmatrix}
$$
concluimos la demostración, ya que obtuvimos
$$
R_{\theta_{1}} \cdot R_{\theta_{2}} = R_{\theta_{1} + \theta_{2}} = \begin{pmatrix}
\cos(\theta_{1} + \theta_{2}) & -\sin(\theta_{1} + \theta_{2}) \\
\sin(\theta_{1} + \theta_{2}) & \cos(\theta_{1} + \theta_{2})
\end{pmatrix}
$$
lo que prueba que $R_{\theta_{1}} \circ R_{\theta_{2}}$ es una rotación de ángulo $\theta_{1} + \theta_{2}$.

### Parte b
Consideramos la matriz asociada a $R_{\theta_{1}}$ en la base canónica:
$$
R_{\theta_{1}} = \begin{pmatrix}
\cos \theta_{1} & -\sin \theta_{1} \\
\sin \theta_{1} & \cos \theta_{1}
\end{pmatrix}
$$

Queremos probar que
$$
R_{\theta_{1}}^{-1} = R_{-\theta_{1}} = \begin{pmatrix}
\cos (-\theta_{1}) & -\sin (-\theta_{1}) \\
\sin (-\theta_{1}) & \cos (-\theta_{1})
\end{pmatrix} = \begin{pmatrix}
\cos \theta_{1} & \sin \theta_{1} \\
-\sin \theta_{1} & \cos \theta_{1}
\end{pmatrix}
$$

Para probarlo, desarrollaremos el producto entre las matrices asociadas, buscando llegar a la identidad:
$$
\begin{aligned}
R_{\theta_{1}} \cdot R_{-\theta_{1}} &= \begin{pmatrix}
\cos \theta_{1} & -\sin \theta_{1} \\
\sin \theta_{1} & \cos \theta_{1}
\end{pmatrix} \cdot \begin{pmatrix}
\cos \theta_{1} & \sin \theta_{1} \\
-\sin \theta_{1} & \cos \theta_{1}
\end{pmatrix} \\
&= \begin{pmatrix}
\cos^{2} \theta_{1} + \sin^{2} \theta_{1} & \cancel{ \cos \theta_{1} \sin \theta_{1} } - \cancel{ \sin \theta_{1} \cos \theta_{1} } \\
\cancel{ \sin \theta_{1} \cos \theta_{1} } - \cancel{ \cos \theta_{1} \sin \theta_{1} } & \sin^{2} \theta_{1} + \cos^{2} \theta_{1}
\end{pmatrix} \\
&= \begin{pmatrix}
1 & 0 \\
0 & 1
\end{pmatrix}
\end{aligned}
$$

En conclusión, determinamos que:
$$
R_{\theta_{1}}^{-1} = R_{-\theta_{1}}
$$

### Parte c
Tomando en cuenta el desarrollo de la parte 1, determinamos que
$$
\begin{aligned}
\cos(\theta_{1} + \theta_{2}) &= \cos \theta_{1} \cos \theta_{2} - \sin \theta_{1} \sin \theta_{2} \\
\sin(\theta_{1} + \theta_{2}) &= \sin \theta_{1} \cos \theta_{2} + \cos \theta_{1} \sin \theta_{2}
\end{aligned}
$$
Ahora, procedemos a estudiar $R_{\theta_{1}} \cdot R_{-\theta_{2}} = R_{\theta_{1} - \theta_{2}}$
$$
\begin{aligned}
R_{\theta_{1}} \cdot R_{-\theta_{2}} &= \begin{pmatrix}
\cos \theta_{1} & -\sin \theta_{1} \\
\sin \theta_{1} & \cos \theta_{1}
\end{pmatrix} \cdot \begin{pmatrix}
\cos \theta_{2} & \sin \theta_{2} \\
-\sin \theta_{2} & \cos \theta_{2}
\end{pmatrix} \\
&= \begin{pmatrix}
\cos \theta_{1} \cos \theta_{2} + \sin \theta_{1} \sin \theta_{2} & \cos \theta_{1} \sin \theta_{2} - \sin \theta_{1} \cos \theta_{2} \\
\sin \theta_{1} \cos \theta_{2} - \cos \theta_{1} \sin \theta_{2} & \sin \theta_{1} \sin \theta_{2} + \cos \theta_{1} \cos \theta_{2}
\end{pmatrix}
\end{aligned}
$$
Y considerando:
$$
R_{\theta_{1} - \theta_{2}} = \begin{pmatrix}
\cos(\theta_{1} - \theta_{2}) & -\sin(\theta_{1} - \theta_{2}) \\
\sin(\theta_{1} - \theta_{2}) & \cos(\theta_{1} - \theta_{2})
\end{pmatrix}
$$

Podemos determinar que:
$$
\begin{aligned}
\cos(\theta_{1} - \theta_{2}) &= \cos \theta_{1} \cos \theta_{2} + \sin \theta_{1} \sin \theta_{2} \\
\sin(\theta_{1} - \theta_{2}) &= \sin \theta_{1} \cos \theta_{2} - \cos \theta_{1} \sin \theta_{2}
\end{aligned}
$$

Finalmente, para obtener la de $\tan$ consideramos:
$$
\frac{1}{\cos(\theta_{1} + \theta_{2})}R_{\theta_{1} + \theta_{2}} = \begin{pmatrix}
\frac{\cos(\theta_{1} + \theta_{2})}{\cos(\theta_{1} + \theta_{2})} & -\frac{\sin(\theta_{1} + \theta_{2})}{\cos(\theta_{1} + \theta_{2})} \\
\frac{\sin(\theta_{1} + \theta_{2})}{\cos(\theta_{1} + \theta_{2})} & \frac{\cos(\theta_{1} + \theta_{2})}{\cos(\theta_{1} + \theta_{2})}
\end{pmatrix} = \begin{pmatrix}
1 & -\tan(\theta_{1} + \theta_{2}) \\
\tan(\theta_{1} + \theta_{2}) & 1
\end{pmatrix}
$$
De esta manera (ya de paso deducimos $\tan(\theta_{1} - \theta_{2})$):
$$
\begin{aligned}
\tan(\theta_{1} + \theta_{2}) &= \frac{\sin \theta_{1} \cos \theta_{2}}{\cos(\theta_{1} + \theta_{2})} + \frac{\cos \theta_{1} \sin \theta_{2}}{\cos(\theta_{1} + \theta_{2})} \\
\tan(\theta_{1} - \theta_{2}) &= \frac{\sin \theta_{1} \cos \theta_{2}}{\cos(\theta_{1} - \theta_{2})} - \frac{\cos \theta_{1} \sin \theta_{2}}{\cos(\theta_{1} - \theta_{2})}
\end{aligned}
$$

### Parte d
Consideremos la siguiente propiedad de los operadores lineales:

Sea $T : V \to V$ una transformación lineal, entonces:
$$
T(0_{V}) = 0_{V}
$$
Para una rotación de centro en el origen, el vector $\vec{0}$ siempre tiene como imagen a si mismo, ya que como se encuentra sobre el eje o plano de rotación, no cambia.

Sin embargo, si el centro de rotación no es el origen, entonces el vector $\vec{0}$ ya no pertenece a dicho eje o plano, y por lo tanto su imagen no será el vector nulo.

Como se incumple la propiedad $T(0_{V}) = 0_{V}$, tenemos que $T$ no es una transformación lineal.

---
## Ejercicio 5
### Parte a

Sabemos que $S$ es una isometría, y sus espacios de partida y llegada tienen igual dimensión también es sobreyectiva, por lo que es invertible y $S^{-1} = S^{*}$.

Como además $S$ es una simetría axial, entonces es autoadjunta, $S = S^{*}$, ya que su matriz asociada en una base ortonormal es simétrica.

Entonces tenemos que:
$$
S^{-1} = S^{*} = S \implies S^{-1} = S
$$

En conclusión:
$$
S^{-1} = S
$$

### Parte b
En este caso, las matrices asociadas a las simetrías axiales $S_{1}$ y $S_{2}$ tienen $\det(S_{1}) = \det(S_{2}) = -1$. Por esta razón, si consideramos la composición, tenemos que:
$$
\det(S_{1} \circ S_{2}) = \det(S_{1}) \cdot \det(S_{2}) = (-1) \cdot (-1) = 1
$$

Entonces, determinamos que $S_{1} \circ S_{2}$ se corresponde con una rotación respecto a un ángulo $\theta$.

Consideramos $[v_{1}]$ y $[v_{2}]$ los ejes de simetría, los cuales forman ángulos $\alpha_{1}$ y $\alpha_{2}$ con el eje horizontal positivo, entonces podemos calcular el ángulo formado por $[v_{1}]$ y $[v_{2}]$ como $\alpha = \alpha_{1} - \alpha_{2} = \widehat{v_{1}, v_{2}}$. Ahora, consideremos que $S_{1}$ y $S_{2}$ son simetrías axiales, y por lo tanto conocemos sus matrices asociadas para una base puntual.
$$
\begin{aligned}
[S_{1}] &= \begin{pmatrix}
\cos(2\alpha_{1}) & \sin(2\alpha_{1}) \\
\sin(2\alpha_{1}) & -\cos(2\alpha_{1})
\end{pmatrix} \\
[S_{2}] &= \begin{pmatrix}
\cos(2\alpha_{2}) & \sin(2\alpha_{2}) \\
\sin(2\alpha_{2}) & -\cos(2\alpha_{2})
\end{pmatrix}
\end{aligned}
$$
Entonces, podemos determinar la matriz asociada a la composición $S_{1} \circ S_{2}$ como $[S_{1}] \cdot [S_{2}]$:
$$
\begin{aligned}
[S_{1} \circ S_{2}] &= \begin{pmatrix}
\cos(2\alpha_{1}) & \sin(2\alpha_{1}) \\
\sin(2\alpha_{1}) & -\cos(2\alpha_{1})
\end{pmatrix} \cdot \begin{pmatrix}
\cos(2\alpha_{2}) & \sin(2\alpha_{2}) \\
\sin(2\alpha_{2}) & -\cos(2\alpha_{2})
\end{pmatrix} \\
&= \begin{pmatrix}
\cos(2\alpha_{1}) \cos(2\alpha_{2}) + \sin(2\alpha_{1}) \sin(2\alpha_{2}) & \cos(2\alpha_{1}) \sin(2\alpha_{2}) - \sin(2\alpha_{1}) \cos(2\alpha_{2}) \\
\sin(2\alpha_{1}) \cos(2\alpha_{2}) - \cos(2\alpha_{1}) \sin(2\alpha_{2}) & \sin(2\alpha_{1}) \sin(2\alpha_{2}) + \cos(2\alpha_{1}) \cos(2\alpha_{2})
\end{pmatrix} \\
&= \begin{pmatrix}
\cos(2\alpha_{1} - 2\alpha_{2}) & \sin(2\alpha_{1} - 2\alpha_{2}) \\
\sin(2\alpha_{1} - 2\alpha_{2}) & \cos(2\alpha_{1} - 2\alpha_{2})
\end{pmatrix}
\end{aligned}
$$

Ahora, como sabemos que se trata de una rotación, el ángulo se calcula considerando que la traza de las matrices de rotación es $2 \cos \theta$.

Entonces, en este caso, como la traza es $2\cos(2\alpha_{1} - 2\alpha_{2})$:
$$
2\cos(2\alpha_{1} - 2\alpha_{2}) = 2\cos \theta \implies \cos(2\alpha_{1} - 2\alpha_{2}) = \cos \theta \implies 2\alpha_{1} - 2\alpha_{2} = \theta
$$
Finalmente, considerando que $\alpha_{1} - \alpha_{2} = \alpha = \widehat{v_{1}, v_{2}}$, tenemos que
$$
\theta = 2\alpha = 2\widehat{v_{1}, v_{2}}
$$

En conclusión, $S_{1} \circ S_{2}$ es una rotación de ángulo $\theta = 2\widehat{v_{1}, v_{2}}$

### Parte c
Al igual que en la parte d del ejercicio anterior, consideremos la siguiente propiedad de los operadores lineales:

Sea $T : V \to V$ una transformación lineal, entonces:
$$
T(0_{V}) = 0_{V}
$$
Para una simetría axial respecto de un eje que pasa por el origen, el vector $\vec{0}$ siempre tiene como imagen a si mismo, ya que como forma parte de dicho eje, forma parte del subespacio propio asociado a 1, por lo que al aplicarle $T$ no cambia.

Sin embargo, si el eje de simetría no es el origen, entonces el vector $\vec{0}$ ya no pertenece a dicho eje, y por lo tanto su imagen no será el vector nulo.

Como se incumple la propiedad $T(0_{V}) = 0_{V}$, tenemos que $T$ no es una transformación lineal.

---
# 2 - Isometrías en $\mathbb{R}^{3}$
## Ejercicio 6
Probemos que $T$ es una isometría:

Basta con verificar que las columnas de la matriz $_{\mathbb{B}}(T)_{\mathbb{B}}$ forman una base ortonormal de $\mathbb{R}^{3}$.
Como vemos, los vectores tienen norma 1 y son ortogonales entre si, además de que es un conjunto LI. Por estas razones se trata de una base ortonormal de $\mathbb{R}^{3}$ y por ende, la matriz es ortogonal, por lo que el operador es ortogonal, lo que implica que es una isometría sobreyectiva.

Analicemos el determinante y la traza de la matriz:
- $\det(_{\mathbb{B}}(T)_{\mathbb{B}}) = 1$
- $tr(_{\mathbb{B}}(T)_{\mathbb{B}}) = 1 + \sqrt{ 2 }$

Como vemos, la matriz no es simétrica, por lo que se corresponde con una rotación de ángulo $\theta$ con respecto del subespacio generado por $[\{ e_{3} \}]$. No puede ser una rotación de ángulo $\theta$ compuesto respecto del subespacio propio asociado a 1 compuesto con una simetría axial respecto a $[\{ e_{3} \}]^{\perp}$, ya que además de que el determinante es -1, la traza es $-1 + 2 \cos \theta$, y en todos los casos es menor que 2.

Entonces, resta calcular el ángulo $\theta$:
$$
1 + 2 \cos \theta = 1 + \sqrt{ 2 } \implies 2 \cos \theta = \sqrt{ 2 } \implies \cos \theta = \frac{\sqrt{ 2 }}{2} = \frac{1}{\sqrt{ 2 }} \implies \theta = \frac{\pi}{4}
$$

En conclusión:
- La isometría es una rotación de ángulo $\theta$ con respecto del subespacio generado por $[\{ e_{3} \}]$.
- El ángulo de rotación es $\theta = \frac{\pi}{4}$

---
## Ejercicio 7
Como $T$ se trata de una simetría con respecto a un plano, sabemos que en alguna base tiene la forma:
$$
_{\mathcal{A}}(T)_{\mathcal{A}} = \begin{pmatrix}
1 & 0 & 0 \\
0 & \cos \theta & \sin \theta \\
0 & \sin \theta & -\cos \theta
\end{pmatrix}
$$

Por lo tanto, existe una base $\mathcal{C}$ donde la matriz asociada se diagonaliza y tiene la forma:
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & -1
\end{pmatrix}
$$




Determinamos la matriz $_{\mathbb{E}}(T)_{\mathbb{E}}$:

Comenzamos calculando las imágenes de los vectores de la base $\mathbb{E}$:
$$
\begin{aligned}
T(1, 0, 0) &= 
\end{aligned}
$$

VER EN GEMINI NOTEBOOK.


---
## Ejercicio 8
Primero que nada, estudiamos la transformación en una base ortonormal $\mathcal{C} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$:
$$
\begin{aligned}
T(1, 0, 0) &= (a, 1, 0) \\
T(0, 1, 0) &= (1, 0, 0) \\
T(0, 0, 1) &= (0, 0, 1)
\end{aligned}
$$
De modo que la matriz asociada a $T$ en la base $\mathcal{C}$ es:
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
a & 1 & 0 \\
1 & 0 & 0 \\
0 & 0 & 1
\end{pmatrix}
$$

Para que $T$ sea ortogonal, necesariamente las columnas de $_{\mathcal{C}}(T)_{\mathcal{C}}$ tienen que formar una base ortonormal de $\mathbb{R}^{3}$. Por lo tanto, estudiemos la norma y el producto interno referentes al vector $(a, 1, 0)$:
$$
||(a, 1, 0)|| = \sqrt{ a^{2} + 1^{2} + 0 } = \sqrt{ a^{2} + 1 }
$$
$$
\begin{aligned}
\langle (a, 1, 0), (1, 0, 0) \rangle = a \\
\langle (a, 1, 0), (0, 0, 1) \rangle = 0
\end{aligned}
$$
Entonces, tenemos que necesariamente $a = 0$ para asegurar que $\{ (a, 1, 0), (1, 0, 0), (0, 0, 1) \}$ es una base ortonormal de $\mathbb{R}^{3}$.

Procedemos a clasificarla y estudiarla considerando $a = 0$:

Como vemos, el determinante de la matriz determinada es -1, mientras que la traza es 1. Por esta razón, se trata de una simetría con respecto al plano $S_{1}$. Podíamos habernos dado cuenta porque la matriz asociada determinada es simétrica.

Procedemos a hallar $S_{1}$:
$$
\begin{aligned}
Ker\begin{pmatrix}
-1 & 1 & 0 \\
1 & -1 & 0 \\
0 & 0 & 0
\end{pmatrix} &\implies \begin{pmatrix}
-1 & 1 & 0 \\
1 & -1 & 0 \\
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
&\implies \begin{pmatrix}
0 & 0 & 0 \\
1 & -1 & 0 \\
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
x - y = 0
\end{cases} \implies y = x \land z \text{ es libre} \\
&\implies S_{1} = \{ (x, x, z) \in \mathbb{R}^{3} : x, z \in \mathbb{R} \} = [\{ (1, 1, 0), (0, 0, 1) \}]
\end{aligned}
$$

En conclusión, $T$ se corresponde con una simetría respecto del plano $x - y = 0$.

---
## Ejercicio 9
### Parte a
La afirmación es verdadera, ya que como se trata de una simetría especular con respecto a un plano $\alpha$ que pasa por el origen, sabemos que en alguna base su matriz asociada es
$$
\begin{pmatrix}
1 & 0 & 0 \\
0 & \cos \theta & \sin \theta \\
0 & \sin \theta & -\cos \theta
\end{pmatrix}
$$
Sabemos que la matriz interior
$$
\begin{pmatrix}
\cos \theta & \sin \theta \\
\sin \theta & -\cos \theta
\end{pmatrix}
$$
es simétrica a
$$
\begin{pmatrix}
1 & 0 \\
0 & -1
\end{pmatrix}
$$
Por lo tanto, la matriz original es simétrica a
$$
\begin{pmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & -1
\end{pmatrix}
$$
Además, tiene sentido que se diagonalice en una base ortonormal, ya que las simetrías son transformaciones autoadjuntas, y por lo tanto existe una base ortonormal formada por vectores propios.

### Parte b
La afirmación es verdadera, ya que la probamos en el ejercicio 7. Si tenemos una isometría que se corresponde con una simetría, y consideramos dos bases ortonormales, como las matrices serán simétricas (ya que se trata de una simetría, y ya vimos que esto sucede, pero no para rotaciones), entonces podemos aplicar el teorema espectral, el cual afirma que existe una matriz ortonormal $P$ la cual nos permite pasar de una matriz asociada a otra (funciona como matriz cambio de base junto con $P^{-1} = P^{t}$ su inversa).

### Parte c
$T^{3}$ se corresponde con $T \circ T \circ T$. Por lo tanto, su matriz asociada se determina como:
$$
\begin{aligned}
\begin{pmatrix}
1 & 0 & 0 \\
0 & \cos \theta & \sin \theta \\
0 & \sin \theta & -\cos \theta
\end{pmatrix} \cdot \begin{pmatrix}
1 & 0 & 0 \\
0 & \cos \theta & \sin \theta \\
0 & \sin \theta & -\cos \theta
\end{pmatrix} \cdot \begin{pmatrix}
1 & 0 & 0 \\
0 & \cos \theta & \sin \theta \\
0 & \sin \theta & -\cos \theta
\end{pmatrix} &= \begin{pmatrix}
1 & 0 & 0 \\
0 & \cos \theta & \sin \theta \\
0 & \sin \theta & -\cos \theta
\end{pmatrix} \cdot \begin{pmatrix}
1 & 0 & 0 \\
0 & \cos^{2} \theta + \sin^{2} \theta & \cancel{ \cos \theta \sin \theta } - \cancel{ \sin \theta \cos \theta } \\
0 & \cancel{ \sin \theta \cos \theta } - \cancel{ \cos \theta \sin \theta } & \sin^{2} \theta + \cos^{2} \theta
\end{pmatrix} \\
&= \begin{pmatrix}
1 & 0 & 0 \\
0 & \cos \theta & \sin \theta \\
0 & \sin \theta & -\cos \theta
\end{pmatrix} \cdot \begin{pmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{pmatrix} \\
&= \begin{pmatrix}
1 & 0 & 0 \\
0 & \cos \theta & \sin \theta \\
0 & \sin \theta & -\cos \theta
\end{pmatrix}
\end{aligned}
$$

En conclusión:
$$
T^{3} = T = \begin{pmatrix}
1 & 0 & 0 \\
0 & \cos \theta & \sin \theta \\
0 & \sin \theta & -\cos \theta
\end{pmatrix}
$$

Por lo tanto, se sigue correspondiendo con una simetría especular, lo que implica que la afirmación es falsa.





