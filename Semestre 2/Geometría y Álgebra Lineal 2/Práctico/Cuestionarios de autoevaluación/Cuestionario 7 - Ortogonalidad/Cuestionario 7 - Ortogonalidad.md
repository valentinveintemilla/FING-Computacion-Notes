# Verdadero o falso
## Pregunta 1
Es ==falso==, ya que el $\vec{0}$ es ortogonal a todos los vectores, y hace que un conjunto no sea linealmente independiente.

Por ejemplo, el conjunto $\{ v, \vec{0} \}$ para un $v \neq \vec{0}$ cualquiera es linealmente dependiente, y sin embargo es ortogonal.

---
## Pregunta 2
La afirmación es ==falsa==.

En realidad, si tenemos una base ortonormal:
$$
v = \sum_{i = 1}^{n} \langle v, e_{i} \rangle e_{i}, \forall v \in V
$$
Es una diferencia sutil con $\langle e_{i}, v \rangle$, pero sabemos que si trabajamos con complejos, $\langle v, e_{i} \rangle \neq \langle e_{i}, v \rangle$, ya que $\langle v, e_{i} \rangle = \overline{\langle e_{i}, v \rangle}$.

---
## Pregunta 3
El enunciado es ==verdadero== si se considera el producto interno usual en $\mathbb{C}^{n}$, ya que el mismo consiste en tomar dos vectores, y multiplicar sus coordenadas correspondientes, conjuntado las entradas del segundo vector. Además, si consideramos la norma al cuadrado de un vector genérico:
$$
||a + b_{i}||^{2} = \langle a + b_{i}, a + b_{i} \rangle = (a + b_{i})(a - b_{i}) = a^{2} - abi + abi - b^{2}i^{2} = a^{2} + b^{2}
$$

---
## Pregunta 4
Es ==verdadero==, ya que lo podemos pensar de la siguiente forma:
$$
s' \in S^{\perp} \Longleftrightarrow s' \perp s, \forall s \in S
$$
pero también
$$
s \in S \Longleftrightarrow s \perp s', \forall s' \in S^{\perp}
$$
Entonces:
$$
s'' \in (S^{\perp})^{\perp} \Longleftrightarrow s'' \perp s', \forall s' \in S^{\perp} \Longleftrightarrow s'' \in S
$$

CORRECCIÓN:
Es ==falsa==, ya que $A$ puede no ser un subespacio, pero $(A^{\perp})^{\perp}$ siempre lo es. Por lo tanto, lo correcto sería "para todo subconjunto $A \subseteq V$ se cumple $A \subseteq (A^{\perp})^{\perp}$".

---
## Pregunta 5
Es ==verdadero==, ya que el proceso de Gram-Schmidt permite construir un conjunto ortonormal a partir de otro. Sin embargo, si el conjunto inicial no es LI, entonces al aplicar Gram-Schmidt, que nos asegura que obtendremos un conjunto ortonormal, necesariamente algún vector se tendrá que anular para asegurar la ortogonalidad de los vectores, puesto que si el conjunto restante sigue siendo LD, entonces algún vector se puede formar por combinación lineal del resto, y esto es imposible con vectores ortogonales (exceptuando el vector nulo que siempre se puede formar a partir de otros).

---
## Pregunta 6
Es ==verdadero==, ya que tenemos que pensar a cada vector $v \in V$ como $v = P_{S}(v) + P_{S^{\perp}}(v)$. Entonces, tenemos que $||P_{S}(v) + P_{S^{\perp}}(v)|| = ||v||$, de donde deducimos que $||P_{S}(v)|| \leq ||v||$, siendo iguales únicamente cuando $v \in S$, ya que en dicho caso $P_{S^{\perp}}(v) = \vec{0}$.

---
# Múltiple opción
## Ejercicio 1
Desarrollamos una base ortonormal a partir de la provista:
$$
\mathcal{B} = \{ (1, 1, 0), (1, 0, 1) \}
$$
$$
\mathcal{B}_{Og} = \{ w_{1}, w_{2} \}
$$
$$
w_{1} = (1, 1, 0)
$$
$$
\begin{aligned}
w_{2} &= w_{2} - \frac{\langle w_{2}, w_{1} \rangle}{\langle w_{1}, w_{1} \rangle} w_{1} \\
&= (1, 0, 1) - \frac{\langle (1, 0, 1), (1, 1, 0) \rangle}{\langle (1, 1, 0), (1, 1, 0) \rangle} (1, 1, 0) \\
&= (1, 0, 1) - \frac{1}{2} (1, 1, 0) \\
&= (1, 0, 1) - \left( \frac{1}{2}, \frac{1}{2}, 0 \right) \\
&= \left( \frac{1}{2}, -\frac{1}{2}, 1 \right)
\end{aligned}
$$

Finalmente, normalizamos la base considerando las normas de los vectores:
$$
\begin{aligned}
||(1, 1, 0)|| &= \sqrt{ 2 } \\
||\left( \frac{1}{2}, -\frac{1}{2}, 1 \right)|| &= \sqrt{ \left( \frac{1}{2} \right)^{2} + \left( -\frac{1}{2} \right)^{2} + 1^{2} } \\
&= \sqrt{ \frac{1}{4} + \frac{1}{4} + 1 } \\
&= \sqrt{ \frac{1}{2} + 1 } \\
&= \sqrt{ \frac{3}{2} } \\
&= \frac{\sqrt{ 3 }}{\sqrt{ 2 }}
\end{aligned}
$$
$$
\mathcal{B}_{On} = \left\{  \frac{1}{||w_{1}||} \cdot w_{1}, \frac{1}{||w_{2}||} \cdot w_{2}  \right\} = \left\{  \frac{1}{\sqrt{ 2 }} \cdot (1, 1, 0), \frac{\sqrt{ 2 }}{\sqrt{ 3 }} \cdot \left( \frac{1}{2}, -\frac{1}{2}, 1 \right)  \right\}
$$
En conclusión, el segundo vector de la base ortonormal es:
$$
\frac{\sqrt{ 2 }}{\sqrt{ 3 }} \cdot \left( \frac{1}{2}, -\frac{1}{2}, 1 \right) = \frac{1}{\sqrt{ 6 }} \cdot \left( 1, -1, 2 \right)
$$

### Opción correcta: C

---
## Ejercicio 2
Bien, para determinar la proyección ortogonal de un elemento sobre un subespacio, tenemos que:
- Calcular una base ortonormal del subespacio: $\mathcal{B} = \{ v_{1}, v_{2}, \dots, v_{n} \}$.
- Aplicar la siguiente formula: $P_{S}(v) = \sum_{i = 1}^{n} \langle v, v_{i} \rangle v_{i}$.

Comenzamos calculando la base ortonormal:

Consideramos la base inicial $\{ 1, x \}$ (base de $\mathbb{R}_{1}[x]$).
$$
\mathcal{B}_{Og} = \{ w_{1}, w_{2} \}
$$
$$
w_{1} = 1
$$
$$
\begin{aligned}
w_{2} &= x - \frac{\langle x, 1 \rangle}{\langle 1, 1 \rangle} \cdot 1 \\
&= x - \frac{0}{2} \\
&= x
\end{aligned}
$$
Resta normalizar la base:
$$
\begin{aligned}
||1|| &= \sqrt{ 2 } \\
||x|| &= \sqrt{ \frac{2}{3} } = \frac{\sqrt{ 2 }}{\sqrt{ 3 }}
\end{aligned}
$$
De esta manera, obtenemos la siguiente base ortonormal:
$$
\mathcal{B}_{On} = \left\{  \frac{1}{||w_{1}||} \cdot w_{1}, \frac{1}{||w_{2}||} \cdot w_{2}  \right\} = \left\{  \frac{1}{\sqrt{ 2 }} \cdot 1, \frac{\sqrt{ 3 }}{\sqrt{ 2 }} \cdot x  \right\}
$$

Ahora que tenemos la base normalizada, resta calcular la proyección ortogonal $P_{S}(x^{2})$:
$$
\begin{aligned}
P_{S}(x^{2}) &= \langle x^{2}, \frac{1}{\sqrt{ 2 }} \rangle \cdot \frac{1}{\sqrt{ 2 }} + \langle x^{2}, \frac{\sqrt{ 3 }}{\sqrt{ 2 }}x \rangle \cdot \frac{\sqrt{ 3 }}{\sqrt{ 2 }}x \\
&= \frac{2}{3} \cdot \frac{1}{\sqrt{ 2 }} \cdot \frac{1}{\sqrt{ 2 }} + 0 \cdot \frac{\sqrt{ 3 }}{\sqrt{ 2 }} \cdot \frac{\sqrt{ 3 }}{\sqrt{ 2 }}x \\
&= \frac{1}{3}
\end{aligned}
$$

En conclusión, el polinomio de grado menor o igual que 1 más cercano a $x^{2}$ en la norma inducida es $P_{S}(x^{2}) = \frac{1}{3}$

### Opción correcta: A

---
## Ejercicio 3
$S^{\perp}$ está compuesto por los vectores ortogonales a todos los vectores de $S$:
$$
s' \in S^{\perp} \Longleftrightarrow s' \perp s, \forall s \in S
$$
Sin embargo, esto equivale a decir que sea ortogonal a una base de $S$. Consideramos la base $(1, i)$ de $S$, entonces:
$$
s' \in S^{\perp} \Longleftrightarrow s' \perp (1, i) \Longleftrightarrow \langle s', (1, i) \rangle = 0
$$
Desarrollamos el producto interno, para un vector $s' = (a + bi, c + di)$ genérico:
$$
\begin{aligned}
\langle (a + bi, c + di), (1, i) \rangle &= (a + bi) \cdot 1 + (c + di) \cdot (-i) \\
&= a + bi - ci - di^{2} \\
&= a + d + bi - ci
\end{aligned}
$$
Entonces, tenemos que $a + d + bi - ci = 0$, lo que implica que:
$$
\begin{cases}
a + d = 0 \implies d = -a \\
bi - ci = 0 \implies bi = ci \implies b = c
\end{cases}
$$
Entonces, $(a + bi, c + di) = (a + bi, b - ai)$. Finalmente, si consideramos $a = 0, b = 1$, tenemos que:
$$
(a + bi, b - ai) = (i, 1)
$$
Por si acaso verificamos calculando $\langle (1, i), (i, 1) \rangle$:
$$
\langle (1, i), (i, 1) \rangle = 1 \cdot (-i) + i \cdot 1 = -i + i = 0
$$

En conclusión, $S^{\perp} = [(i, 1)] \subset \mathbb{C}^{2}$.

### Opción correcta: B

---
## Ejercicio 4
Para calcular la distancia de $v$ a $S$ tenemos que determinar la proyección ortogonal de $v$ sobre $S$, y luego calcular la norma de la diferencia: $||v - P_{S}(v)||$.

Determinamos que $\{ u_{1}, u_{2} \}$ es una base ortonormal.
$$
\langle \frac{1}{2}(1, 1, 1, 1), \frac{1}{2}(1, 1, -1, -1) \rangle = \frac{1}{4} \cdot \langle (1, 1, 1, 1), (1, 1, -1, -1) \rangle = \frac{1}{4} \cdot (1^{2} + 1^{2} - 1 - 1) = \frac{1}{4} \cdot 0 = 0
$$
$$
\begin{aligned}
||\frac{1}{2}(1, 1, 1, 1)|| &= ||\frac{1}{2}(1, 1, -1, -1)|| \\
&= \sqrt{ \langle \frac{1}{2}(1, 1, 1, 1), \frac{1}{2}(1, 1, 1, 1) \rangle } \\
&= \sqrt{ \frac{1}{4} \cdot \langle (1, 1, 1, 1), (1, 1, 1, 1) \rangle } \\
&= \sqrt{ \frac{1}{4} \cdot (1^{2} + 1^{2} + 1^{2} + 1^{2}) } \\
&= \sqrt{ \frac{1}{4} \cdot 4 } \\
&= \sqrt{ 1 } \\
&= 1
\end{aligned}
$$

Entonces, determinamos que $\{ u_{1}, u_{2} \}$ es una base ortonormal.

Ahora, calculamos $P_{S}(v)$:
$$
\begin{aligned}
P_{S}(1, 2, 3, 4) &= \langle (1, 2, 3, 4), \frac{1}{2}(1, 1, 1, 1) \rangle \cdot \frac{1}{2}(1, 1, 1, 1) + \langle (1, 2, 3, 4), \frac{1}{2}(1, 1, -1, -1) \rangle \cdot \frac{1}{2}(1, 1, -1, -1) \\
&= \frac{1}{4} \cdot \langle (1, 2, 3, 4), (1, 1, 1, 1) \rangle \cdot (1, 1, 1, 1) + \frac{1}{4} \cdot \langle (1, 2, 3, 4), (1, 1, -1, -1) \rangle \cdot (1, 1, -1, -1) \\
&= \frac{1}{4} \cdot (1 + 2 + 3 + 4) \cdot (1, 1, 1, 1) + \frac{1}{4} \cdot (1 + 2 - 3 - 4) \cdot (1, 1, -1, -1) \\
&= \frac{1}{4} \cdot 10 \cdot (1, 1, 1, 1) + \frac{1}{4} \cdot (-4) \cdot (1, 1, -1, -1) \\
&= \frac{5}{2} \cdot (1, 1, 1, 1) - (1, 1, -1, -1) \\
&= \left( \frac{5}{2}, \frac{5}{2}, \frac{5}{2}, \frac{5}{2} \right) - (1, 1, -1, -1) \\
&= \left( \frac{3}{2}, \frac{3}{2}, \frac{7}{2}, \frac{7}{2} \right)
\end{aligned}
$$

Finalmente, determinamos la norma del vector $||v - P_{S}(v)||$:
$$
\begin{aligned}
||(1, 2, 3, 4) - \left( \frac{3}{2}, \frac{3}{2}, \frac{7}{2}, \frac{7}{2} \right) || &= ||\left( -\frac{1}{2}, \frac{1}{2}, -\frac{1}{2}, \frac{1}{2} \right)|| \\
&= \sqrt{ \langle \left( -\frac{1}{2}, \frac{1}{2}, -\frac{1}{2}, \frac{1}{2} \right), \left( -\frac{1}{2}, \frac{1}{2}, -\frac{1}{2}, \frac{1}{2} \right) \rangle } \\
&= \sqrt{ \langle \frac{1}{2} \cdot \left( -1, 1, -1, 1 \right), \frac{1}{2} \cdot \left( -1, 1, -1, 1 \right) \rangle } \\
&= \sqrt{ \frac{1}{4} \cdot \langle \left( -1, 1, -1, 1 \right), \left( -1, 1, -1, 1 \right) \rangle } \\
&= \sqrt{ \frac{1}{4} \cdot (1^{2} + 1^{2} + 1^{2} + 1^{2}) } \\
&= \sqrt{ \frac{1}{4} \cdot 4 } \\
&= \sqrt{ 1 } \\
&= 1
\end{aligned}
$$

En conclusión, la distancia de $v$ a $S$ es $||v - P_{S}(v)|| = 1$.

### Opción correcta: D
