# 1 - Operadores ortogonales, operadores unitarios e isometrías
## Ejercicio 1
En todos los casos, tenemos que probar que
$$
\langle v_{1}, v_{2} \rangle = \langle T(v_{1}), T(v_{2}) \rangle, \forall v_{1}, v_{2} \in V
$$
o en su defecto
$$
||v|| = ||T(v)||, \forall v \in V
$$

### Parte a
$$
\begin{align}
\langle a + bx, a + bx \rangle &= \int_{0}^{1} (a + bx)(a + bx) dx \\
&= \int_{0}^{1} a^{2} + 2abx + b^{2}x^{2} dx \\
&= a^{2} \cdot \int_{0}^{1} 1 dx + 2ab \cdot \int_{0}^{1} x dx + b^{2} \cdot \int_{0}^{1} x^{2} dx \\
&= a^{2} \cdot (x|_{0}^{1}) + 2ab \cdot \left( \frac{x^{2}}{2}|_{0}^{1} \right) + b^{2} \cdot \left( \frac{x^{3}}{3}|_{0}^{1} \right) \\
&= a^{2} + 2ab \cdot \frac{1}{2} + b^{2} \cdot \frac{1}{3} \\
&= a^{2} + ab + \frac{b^{2}}{3}
\end{align}
$$
$$
\begin{align}
\langle T(a + bx), T(a + bx) \rangle &= \langle \left( a + \frac{b}{2}, \frac{b}{2\sqrt{ 3 }} \right), \left( a + \frac{b}{2}, \frac{b}{2\sqrt{ 3 }} \right) \rangle \\
&= \left( a + \frac{b}{2} \right)^{2} + \left( \frac{b}{2\sqrt{ 3 }} \right)^{2} \\
&= a^{2} + 2a\frac{b}{2} + \frac{b^{2}}{4} + \frac{b^{2}}{12} \\
&= a^{2} + ab + \frac{3b^{2} + b^{2}}{12} \\
&= a^{2} + ab + \frac{4b^{2}}{12} \\
&= a^{2} + ab + \frac{b^{2}}{3}
\end{align}
$$

En conclusión, determinamos que:
$$
\langle a + bx, a + bx \rangle = ||a + bx||^{2} = \langle T(a + bx), T(a + bx) \rangle = ||T(a + bx)||^{2} = a^{2} + ab + \frac{b^{2}}{3}
$$
por lo que se trata de una isometría.

Además, es sobreyectiva ya que $dim(\mathbb{R}_{1}[x]) = dim(\mathbb{R}^{2}) = 2$ (los espacios de partida y llegada tienen la misma dimensión).

### Parte b
$$
\begin{align}
\langle \begin{pmatrix}
a & b \\
c & d
\end{pmatrix}, \begin{pmatrix}
a & b \\
c & d
\end{pmatrix} \rangle &= tr(\begin{pmatrix}
a & b \\
c & d
\end{pmatrix} \cdot \begin{pmatrix}
a & c \\
b & d
\end{pmatrix}) \\
&= tr(\begin{pmatrix}
a^{2} + b^{2} & ac + bd \\
ac + bd & c^{2} + d^{2}
\end{pmatrix}) \\
&= a^{2} + b^{2} + c^{2} + d^{2}
\end{align}
$$
$$
\begin{align}
\langle T(\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}), T(\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}) \rangle &= \langle \left( \frac{-a + 2b + 2c}{3}, \frac{2a - b + 2c}{3}, \frac{2a + 2b - c}{3}, d \right), \left( \frac{-a + 2b + 2c}{3}, \frac{2a - b + 2c}{3}, \frac{2a + 2b - c}{3}, d \right) \rangle \\
&= \left( \frac{-a + 2b + 2c}{3} \right)^{2} + \left( \frac{2a - b + 2c}{3} \right)^{2} + \left( \frac{2a + 2b - c}{3} \right)^{2} + d^{2} \\
&= \frac{a^{2} - 4ab - 4ac + 4b^{2} + 8bc + 4c^{2}}{9} + \frac{4a^{2} - 4ab + 8ac + b^{2} - 4bc + 4c^{2}}{9} + \frac{4a^{2} + 8ab - 4ac + 4b^{2} - 4bc + c^{2}}{9} + d^{2} \\
&= \frac{9a^{2} + 9b^{2} + 9c^{2}}{9} + d^{2} \\
&= a^{2} + b^{2} + c^{2} + d^{2}
\end{align}
$$

En conclusión, determinamos que:
$$
\langle \begin{pmatrix}
a & b \\
c & d
\end{pmatrix}, \begin{pmatrix}
a & b \\
c & d
\end{pmatrix} \rangle = ||\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}||^{2} = \langle T(\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}), T(\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}) \rangle = ||T(\begin{pmatrix}
a & b \\
c & d
\end{pmatrix})||^{2} = a^{2} + b^{2} + c^{2} + d^{2}
$$
por lo que se trata de una isometría.

Además, es sobreyectiva ya que $dim(\mathbb{R}^{4}) = dim(\mathcal{M}_{3 \times 3}(\mathbb{R})) = 4$ (los espacios de partida y llegada tienen la misma dimensión).

### Parte c
$$
\langle (x, y), (x, y) \rangle = x^{2} + y^{2}
$$
$$
\begin{align}
\langle T(x, y), T(x, y) \rangle &= \langle \begin{pmatrix}
x & 0 & 0 \\
0 & y & 0 \\
0 & 0 & 0
\end{pmatrix}, \begin{pmatrix}
x & 0 & 0 \\
0 & y & 0 \\
0 & 0 & 0
\end{pmatrix} \rangle \\
&= tr(\begin{pmatrix}
x & 0 & 0 \\
0 & y & 0 \\
0 & 0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x & 0 & 0 \\
0 & y & 0 \\
0 & 0 & 0
\end{pmatrix}) \\
&= tr(\begin{pmatrix}
x^{2} & 0 & 0 \\
0 & y^{2} & 0 \\
0 & 0 & 0
\end{pmatrix}) \\
&= x^{2} + y^{2}
\end{align}
$$

En conclusión, determinamos que:
$$
\langle (x, y), (x, y) \rangle = ||(x, y)||^{2} = \langle T(x, y), T(x, y) \rangle = ||T(x, y)||^{2} = x^{2} + y^{2}
$$
por lo que se trata de una isometría.

Sin embargo, no es sobreyectiva ya que $dim(\mathbb{R}^{2}) = 2$, pero $dim(\mathcal{M}_{3 \times 3}(\mathbb{R})) = 9$ (los espacios de partida y llegada no tienen la misma dimensión).

---
## Ejercicio 2
### Parte a
Nuevamente, probamos que se cumple
$$
||v||^{2} = ||T(v)||^{2}, \forall v \in \mathcal{M}_{2 \times 2}(\mathbb{R})
$$
(en realidad, deberíamos probar que $||v||^{2} = ||T(v)||^{2}, \forall v \in \mathcal{M}_{2 \times 2}(\mathbb{R})$, pero no queremos complicar la situación agregando raíces).

$$
\begin{align}
\langle \begin{pmatrix}
a & b \\
c & d
\end{pmatrix}, \begin{pmatrix}
a & b \\
c & d
\end{pmatrix} \rangle &= tr(\begin{pmatrix}
a & b \\
c & d
\end{pmatrix} \cdot \begin{pmatrix}
a & c \\
b & d
\end{pmatrix}) \\
&= tr(\begin{pmatrix}
a^{2} + b^{2} & ac + bd \\
ac + bd & c^{2} + d^{2}
\end{pmatrix}) \\
&= a^{2} + b^{2} + c^{2} + d^{2}
\end{align}
$$
$$
\begin{align}
\langle T(\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}), T(\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}) \rangle &= \langle \begin{pmatrix}
d & a \\
b & c
\end{pmatrix}, \begin{pmatrix}
d & a \\
b & c
\end{pmatrix} \rangle \\
&= \begin{pmatrix}
d & a \\
b & c
\end{pmatrix} \cdot \begin{pmatrix}
d & b \\
a & c
\end{pmatrix} \\
&= \begin{pmatrix}
d^{2} + a^{2} & bd + ac \\
bd + ac & b^{2} + c^{2}
\end{pmatrix} \\
&= d^{2} + a^{2} + b^{2} + c^{2}
\end{align}
$$

En conclusión, determinamos que:
$$
\langle \begin{pmatrix}
a & b \\
c & d
\end{pmatrix}, \begin{pmatrix}
a & b \\
c & d
\end{pmatrix} \rangle = ||\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}||^{2} = \langle T(\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}), T(\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}) \rangle = ||T(\begin{pmatrix}
a & b \\
c & d
\end{pmatrix})||^{2} = a^{2} + b^{2} + c^{2} + d^{2}
$$
por lo que se trata de una isometría.

### Parte b
Para probar que es unitaria, tenemos que verificar que las columnas de la matriz asociada en una base ortonormal forman una base ortonormal de $\mathbb{C}^{2}$.

Primero, determinemos la fórmula de la transformación:
$$
\begin{align}
T(1, 0) &= \frac{1}{2} \cdot (T(1, 1) + T(1, -1)) = \frac{1}{2} \cdot ((-i, i) + (i, i)) = \frac{1}{2} \cdot (0, 2i) = (0, i) \\
T(0, 1) &= (T(1, 1) - T(1, 0)) = ((-i, i) - (0, i)) = (-i, 0)
\end{align}
$$
Entonces, la fórmula general de $T$ es
$$
T(x, y) = (-iy, ix)
$$

Ahora, consideramos la base ortonormal canónica: $\mathcal{C} = \{ (1, 0), (0, 1) \}$

Entonces:
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
0 & -i \\
i & 0
\end{pmatrix}
$$
Y según el producto interno habitual en $\mathbb{C}^{n}$:
$$
\begin{align}
\langle (0, i), (-i, 0) \rangle &= 0 \cdot i + i \cdot 0 = 0 \\
\langle (0, i), (0, i) \rangle &= 0 + i \cdot (-i) = 1 \\
\langle (-i, 0), (-i, 0) \rangle &= (-i) \cdot i + 0 = 1
\end{align}
$$
En conclusión, $T$ es unitaria, ya que las columnas de su matriz asociada en la base $\mathcal{C}$ forman una base ortonormal de $\mathbb{C}^{2}$.

### Parte c
Comenzamos determinando las imágenes de los elementos de la base canónica $\{ (1, 0, 0, 0), (0, 1, 0, 0), (0, 0, 1, 0), (0, 0, 0, 1) \}$:
$$
\begin{align}
T(0, 1, 0, 0) &= \frac{1}{2} \cdot (T(2, 2, 2, 2) - T(2, 0, 2, 2)) = \frac{1}{2} \cdot ((4, 0, 0, 0) - (3, -1, 1, 1)) = \frac{1}{2} \cdot (1, 1, -1, -1) = \left( \frac{1}{2}, \frac{1}{2}, -\frac{1}{2}, -\frac{1}{2} \right) \\
T(0, 0, 1, 0) &= \frac{1}{2} \cdot (T(2, 2, 2, 2) - T(2, 2, 0, 2)) = \frac{1}{2} \cdot ((4, 0, 0, 0) - (3, 1, -1, 1)) = \frac{1}{2} \cdot (1, -1, 1, -1) = \left( \frac{1}{2}, -\frac{1}{2}, \frac{1}{2}, -\frac{1}{2} \right) \\
T(0, 0, 0, 1) &= \frac{1}{2} \cdot (T(2, 2, 2, 2) - T(2, 2, 2, 0)) = \frac{1}{2} \cdot ((4, 0, 0, 0) - (3, 1, 1, -1)) = \frac{1}{2} \cdot (1, -1, -1, 1) = \left( \frac{1}{2}, -\frac{1}{2}, -\frac{1}{2}, \frac{1}{2} \right) \\
T(1, 0, 0, 0) &= \frac{1}{2} \cdot (T(2, 2, 2, 2) - T(0, 2, 2, 2)) = \frac{1}{2} \cdot ((4, 0, 0, 0) - (3, -1, -1, -1)) = \frac{1}{2} \cdot (1, 1, 1, 1) = \left( \frac{1}{2}, \frac{1}{2}, \frac{1}{2}, \frac{1}{2} \right)
\end{align}
$$

De esta manera, la fórmula general de $T$ es
$$
T(x, y, z, t) = \frac{1}{2} \cdot (x + y + z, t, x + y - z - t, x - y + z - t, x - y - z + t)
$$

Entonces, logramos determinar que $_{\mathcal{C}}(T)_{\mathcal{C}}$ es
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
\frac{1}{2} & \frac{1}{2} & \frac{1}{2} & \frac{1}{2} \\
\frac{1}{2} & \frac{1}{2} & -\frac{1}{2} & -\frac{1}{2} \\
\frac{1}{2} & -\frac{1}{2} & \frac{1}{2} & -\frac{1}{2} \\
\frac{1}{2} & -\frac{1}{2} & -\frac{1}{2} & \frac{1}{2}
\end{pmatrix}
$$


Ahora, considerando que una transformación lineal es ortogonal si y solo si su matriz asociada en cualquier base canónica es ortogonal, y sabiendo que las columnas de una matriz ortogonal forman una base canónica del conjunto $\mathbb{R}^{n}$ ($\mathbb{R}^{4}$ en este caso), determinamos el producto interno entre los elementos correspondientes:
$$
||\left( \frac{1}{2}, \frac{1}{2}, \frac{1}{2}, \frac{1}{2} \right)|| = ||\left( \frac{1}{2}, \frac{1}{2}, -\frac{1}{2}, -\frac{1}{2} \right)|| = ||\left( \frac{1}{2}, -\frac{1}{2}, \frac{1}{2}, -\frac{1}{2} \right)|| = ||\left( \frac{1}{2}, -\frac{1}{2}, -\frac{1}{2}, \frac{1}{2} \right)|| = \sqrt{ \langle \left( \frac{1}{2}, \frac{1}{2}, \frac{1}{2}, \frac{1}{2} \right), \left( \frac{1}{2}, \frac{1}{2}, \frac{1}{2}, \frac{1}{2} \right) \rangle } = \sqrt{ \frac{1}{4} + \frac{1}{4} + \frac{1}{4} + \frac{1}{4} } = \sqrt{ 1 } = 1
$$
$$
\begin{align}
\langle \left( \frac{1}{2}, \frac{1}{2}, \frac{1}{2}, \frac{1}{2} \right), \left( \frac{1}{2}, \frac{1}{2}, -\frac{1}{2}, -\frac{1}{2} \right) \rangle &= \frac{1}{4} + \frac{1}{4} - \frac{1}{4} - \frac{1}{4} = 0 \\
\langle \left( \frac{1}{2}, \frac{1}{2}, \frac{1}{2}, \frac{1}{2} \right), \left( \frac{1}{2}, -\frac{1}{2}, \frac{1}{2}, -\frac{1}{2} \right) \rangle &= \frac{1}{4} - \frac{1}{4} + \frac{1}{4} - \frac{1}{4} = 0 \\
\langle \left( \frac{1}{2}, \frac{1}{2}, \frac{1}{2}, \frac{1}{2} \right), \left( \frac{1}{2}, -\frac{1}{2}, -\frac{1}{2}, \frac{1}{2} \right) \rangle &= \frac{1}{4} - \frac{1}{4} - \frac{1}{4} + \frac{1}{4} = 0 \\
\langle \left( \frac{1}{2}, \frac{1}{2}, -\frac{1}{2}, -\frac{1}{2} \right), \left( \frac{1}{2}, -\frac{1}{2}, \frac{1}{2}, -\frac{1}{2} \right) \rangle &= \frac{1}{4} - \frac{1}{4} - \frac{1}{4} + \frac{1}{4} = 0 \\
\langle \left( \frac{1}{2}, \frac{1}{2}, -\frac{1}{2}, -\frac{1}{2} \right), \left( \frac{1}{2}, -\frac{1}{2}, -\frac{1}{2}, \frac{1}{2} \right) \rangle &= \frac{1}{4} - \frac{1}{4} + \frac{1}{4} - \frac{1}{4} = 0 \\
\langle \left( \frac{1}{2}, -\frac{1}{2}, \frac{1}{2}, -\frac{1}{2} \right), \left( \frac{1}{2}, -\frac{1}{2}, -\frac{1}{2}, \frac{1}{2} \right) \rangle &= \frac{1}{4} + \frac{1}{4} - \frac{1}{4} - \frac{1}{4} = 0
\end{align}
$$
Además, el conjunto es una base de $\mathbb{R}^{4}$, por lo que se trata de una base ortonormal.

En conclusión, $T$ es ortogonal.

---
## Ejercicio 3
### Parte a
Por hipótesis, sabemos que $\forall v, w \in \mathbb{B}, \langle v, w \rangle = \langle T(v), T(w) \rangle$. Esto significa que $T$ es una isometría (ya que si se cumple para una base, entonces se cumple para cualquier combinación lineal de los elementos de la misma, lo que conforma todo $V$), por lo que es inyectiva. Además, como es un operador, las dimensiones del espacio de partida y llegada coinciden, por lo que es sobreyectiva. De esta manera, determinamos que $T$ es biyectiva, un isomorfismo.

Sabemos que $T^{*}$ existe y es única, puesto que nos encontramos en dimensión finita. Como es biyectiva, es invertible, de modo que podemos considerar $T^{-1}$. Ahora, consideremos el producto interno general:
$$
\langle T(v), w \rangle = \langle T(v), T(T^{-1}(w)) \rangle, \forall v, w \in V
$$
Finalmente, por ser una isometría:
$$
\langle T(v), T(T^{-1}(w)) \rangle = \langle v, T^{-1}(w) \rangle, \forall v, w \in V
$$

En conclusión, determinamos que
$$
\langle T(v), w \rangle = \langle v, T^{-1}(w) \rangle, \forall v, w \in V
$$
por lo que $T^{*} = T^{-1}$, lo que prueba que $T$ es ortogonal/unitario (dependiendo si $\mathbb{K} = \mathbb{R}$ o $\mathbb{K} = \mathbb{C}$).

### Parte b
La afirmación es cierta, ya que una transformación lineal preserva el producto interno si y solo si preserva la norma. Esto se debe a que ambas propiedades son equivalentes considerando la norma inducida por el producto interno.

En conclusión, si $\forall v \in \mathbb{B}, ||v|| = ||T(v)||$, entonces $T$ es ortogonal/unitario (dependiendo si $\mathbb{K} = \mathbb{R}$ o $\mathbb{K} = \mathbb{C}$).

CORRECCIÓN:
Es falso, ya que preservar la norma solo en los vectores de una base no controla los términos cruzados $\langle T(v_i), T(v_j) \rangle$, por lo que no garantiza la conservación de la norma para combinaciones lineales


---
## Ejercicio 4
### Parte a
Consideremos $T : V \to W$ y $S : W \to V$, de modo que $T^{*} = T^{-1}$ y $S^{*} = S^{-1}$.

Queremos probar que
$$
\langle w_{1}, w_{2} \rangle = \langle (T \circ S)(w_{1}), (T \circ S)(w_{2}) \rangle = \langle T(S(w_{1})), T(S(w_{2})) \rangle, \forall w_{1}, w_{2} \in W
$$
Como $T$ es unitaria, tenemos que
$$
\langle T(S(w_{1})), T(S(w_{2})) \rangle = \langle S(w_{1}), T^{*}(T(S(w_{2}))) \rangle = \langle S(w_{1}), T^{-1}(T(S(w_{2}))) \rangle = \langle S(w_{1}), S(w_{2}) \rangle, \forall w_{1}, w_{2} \in W
$$

Ahora, como $S$ es unitaria, tenemos que 
$$
\langle S(w_{1}), S(w_{2}) \rangle = \langle w_{1}, S^{*}(S(w_{2})) \rangle = \langle w_{1}, S^{-1}(S(w_{2})) \rangle = \langle w_{1}, w_{2} \rangle, \forall w_{1}, w_{2} \in W
$$

En conclusión, determinamos que 
$$
\langle w_{1}, w_{2} \rangle = \langle (T \circ S)(w_{1}), (T \circ S)(w_{2}) \rangle = \langle T(S(w_{1})), T(S(w_{2})) \rangle, \forall w_{1}, w_{2} \in W
$$
por lo que $T \circ S$ es ortogonal/unitario (dependiendo si $\mathbb{K} = \mathbb{R}$ o $\mathbb{K} = \mathbb{C}$).

### Parte b
Es falso. Un contraejemplo sencillo es $T + S$, considerando $T = S = Id$, siendo que $Id$ es ortogonal/unitaria, ya que preserva la norma de todos los vectores y $Id^{*} = Id = Id^{-1}$. De esta forma $T + S = 2Id$.

Entonces, si consideramos un vector genérico $v$:
$$
||(T + S)(v)|| = ||(2Id)(v)|| = ||2v|| = 2 \cdot ||v|| \neq ||v||
$$

En conclusión, $T + S$ no conserva la norma y por lo tanto no es ortogonal/unitaria.

---
## Ejercicio 5
### Parte a
Verificamos si
$$
||(1, 1)|| = ||T(1, 1)|| = ||e^{i(2 + i)}(1, 1)||
$$
$$
||(1, 1)|| = \sqrt{ \langle (1, 1), (1, 1) \rangle } = \sqrt{ 1^{2} + 1^{2} } = \sqrt{ 2 }
$$
Para conjugar $e^{i(2 + i)} = e^{-1 + 2i}$, consideremos la siguiente propiedad: $\overline{e^{z}} = e^{\overline{z}}$
$$
\begin{align}
||T(1, 1)|| &= ||e^{-1 + 2i}(1, 1)|| \\
&= \sqrt{ \langle e^{-1 + 2i}(1, 1), e^{-1 + 2i}(1, 1) \rangle } \\
&= \sqrt{ e^{-1 + 2i} \cdot \overline{e^{-1 + 2i}} + e^{-1 + 2i} \cdot \overline{e^{-1 + 2i}} } \\
&= \sqrt{ e^{-1 + 2i} \cdot e^{-1 - 2i} + e^{-1 + 2i} \cdot e^{-1 - 2i} } \\
&= \sqrt{ e^{-1 + 2i + (-1 - 2i)} + e^{-1 + 2i + (-1 - 2i)} } \\
&= \sqrt{ e^{-2} + e^{-2} } \\
&= \sqrt{ 2e^{-2} }
\end{align}
$$
Como vemos, $||(1, 1)|| = \sqrt{ 2 } \neq ||T(1, 1)|| = \sqrt{ 2e^{-2} }$, por lo que no existe ningún operador unitario $T : \mathbb{C}^{2} \to \mathbb{C}^{2}$ que verifique $T(1, 1) = e^{i(2 + i)}(1, 1)$

### Parte b
Si un operador lineal tiene valores propios con módulo uno, significa que el polinomio característico es de la forma:
$$
\mathbb{K} = \mathbb{R} \implies X_{T}(\lambda) = (\lambda - 1)^{\alpha} \cdot (\lambda + 1)^{\beta}
$$
$$
\mathbb{K} = \mathbb{C} \implies X_{T}(\lambda) = (\lambda - 1)^{\alpha} \cdot (\lambda + 1)^{\beta} \cdot (\lambda - i)^{\gamma} \cdot (\lambda + i)^{\mu}
$$

Entonces, tenemos que $T$ es diagonalizable si las multiplicidades algebraicas de cada valor se corresponden con las multiplicidades geométricas, y la matriz asociada en la base formada por los vectores propios es diagonal, por lo que es simétrica/hermítica. De esta manera, $T$ es autoadjunto.

Luego, como todos los valores propios son diferentes de 0, la matriz diagonalizada es invertible, por lo que $T$ es invertible.

En conclusión, como $T$ es invertible y autoadjunta, no es unitaria.

CORRECCIÓN:
La afirmación es falsa, basta con considerar el operador $T : \mathbb{C}^{2} \to \mathbb{C}^{2}$ tal que $_{\mathcal{C}}(T)_{\mathcal{C}}$, siendo $\mathcal{C}$ la base canónica de $\mathbb{C}^{2}$:
$$
A = \begin{pmatrix}
1 & 1 \\
0 & 1
\end{pmatrix}
$$
Si analizamos el polinomio característico, podemos ver que $X_{A}(\lambda) = (\lambda - 1)^{2}$, por lo que el único valor propio es $\lambda = 1$, y su módulo es 1: $|\lambda| = |1| = 1$.

Veamos si es unitario:
$$
\overline{A^{t}} \cdot A = \begin{pmatrix}
1 & 0 \\
1 & 1
\end{pmatrix} \cdot \begin{pmatrix}
1 & 1 \\
0 & 1
\end{pmatrix} = \begin{pmatrix}
1 & 1 \\
1 & 2
\end{pmatrix} \neq \begin{pmatrix}
1 & 0 \\
0 & 1
\end{pmatrix}
$$

Como no tiene columnas ortonormales, $T$ no es unitario, a pesar de que todos sus valores propios tienen módulo 1

---
## Ejercicio 6
### Parte a
Sabiendo que $T$ es autoadjunto, entonces se cumple que $T = T^{*}$.

Como además es unitario (u ortogonal), se cumple que $T$ es invertible y $T^{*} = T^{-1}$.

Entonces, como $T = T^{*} = T^{-1}$ tenemos que $T = T^{-1}$.
Por lo tanto:
$$
T \cdot T = T^{2} = T \cdot T^{-1} = Id
$$

En conclusión:
$$
T^{2} = Id
$$

### Parte b
Sabiendo que $T$ es autoadjunto, entonces se cumple que $T = T^{*}$.

Además, sabemos que $T^{2} = Id$. Esto significa que $T = T^{-1}$.

Entonces, como $T^{*} = T = T^{-1}$, tenemos que $T^{*} = T^{-1}$.

Por lo tanto, se verifican las condiciones para que $T$ sea unitaria/ortogonal:
- $T$ es invertible.
- $T^{*} = T^{-1}$

En conclusión, $T$ es unitaria/ortogonal.

### Parte c
Sabiendo que $T$ es unitario/ortogonal, entonces se cumple que $T$ es invertible, y $T^{*} = T^{-1}$.

Además, sabemos que $T^{2} = Id$. Esto significa que $T = T^{-1}$.

Entonces, como $T = T^{-1} = T^{*-1*}$ tenemos que $T = T^{*}$.

En conclusión, $T$ es autoadjunto.

---
## Ejercicio 7
### Parte a
Sabemos que $T$ es un operador unitario/ortogonal en $V$, lo que significa que $T$ es invertible y $T^{-1} = T^{*}$.

Además, tenemos que $S$ es invariante bajo $T$, lo que significa que $T(s) \in S, \forall s \in S$.

Por propiedades del adjunto, sabemos que:
$$
\langle T(v_{1}), v_{2} \rangle = \langle v_{1}, T^{*}(v_{2}) \rangle = \langle v_{1}, T^{-1}(v_{2}) \rangle, \forall v_{1}, v_{2} \in V
$$

De esta manera, desarrollamos el producto interno, considerando que $s_{1}, s_{2} \in S \implies s_{1}, s_{2} \in V$:
$$
\langle T(s_{1}), s_{2} \rangle = \langle s_{1}, T^{*}(s_{2}) \rangle = \langle s_{1}, T^{-1}(s_{2}) \rangle, \forall s_{1}, s_{2} \in S
$$

Ahora, como $S$ es invariante bajo $T$, podemos definir el operador $T|_{S} : S \to S$ ($T$ restringido al subespacio $S$), puesto que en la igualdad de los productos internos anteriores, únicamente manejamos vectores de $S$, por lo que podemos sustituir $T$ por $T|_{S}$:
$$
\langle T|_{S}(s_{1}), s_{2} \rangle = \langle s_{1}, (T|_{S})^{*}(s_{2}) \rangle = \langle s_{1}, (T|_{S})^{-1}(s_{2}) \rangle, \forall s_{1}, s_{2} \in S
$$

En conclusión, como esto se cumple $\forall s_{1}, s_{2} \in S$, determinamos que $T|_{S}$ es un operador unitario/ortogonal en $S$.

### Parte b
Sabemos que $T$ es una transformación lineal que preserva la norma: $||T(s)|| = ||s||, \forall s \in S$. 

Esto significa que $T$ es una isometría lineal, lo que es equivalente a decir que preserva el producto interno:
$$
\langle T(s_{1}), T(s_{2}) \rangle = \langle s_{1}, s_{2} \rangle, \forall s_{1}, s_{2} \in S
$$

Como $T$ es una isometría lineal, entonces es inyectiva, lo que significa que $N(T) = \{ \vec{0} \}$. Sin embargo, no es sobreyectiva, ya que $S \subset V$ es un subespacio no trivial, y entonces $dim(\mathrm{Im}(T)) = dim(S) < dim(V)$, por lo que $\mathrm{Im}(T) \subset V$.

Entonces, sabemos que $T$ no es ortogonal/unitario (no se cumple que $T$ sea invertible y $T^{-1} = T^{*}$), ya que necesariamente tiene que ser una isometría lineal sobreyectiva.

De esta forma, consideramos la transformación lineal $\widetilde{T} : V \to V$ tal que $\widetilde{T}(s) = T(s), \forall s \in S$.

Entonces:
$$
\langle \widetilde{T}(s_{1}), \widetilde{T}(s_{2}) \rangle = \langle T(s_{1}), T(s_{2}) \rangle = \langle s_{1}, s_{2} \rangle, \forall s_{1}, s_{2} \in S
$$
Esto significa que $\widetilde{T}$ preserva el producto interno en $S$. Queremos ver que sucede para todo $V$.

Consideremos la base ortonormal (que sabemos que existe por teorema) $\mathcal{B} = \{ v_{1}, \dots, v_{n} \}$, de modo que si consideramos un $s$ genérico en $S$, tenemos que $s = \alpha_{1}v_{1} + \dots + \alpha_{n}v_{n}$. Entonces:
$$
\begin{align}
||s||^{2} &= \langle s, s \rangle \\
&= \langle \alpha_{1}v_{1} + \dots + \alpha_{n}v_{n}, \alpha_{1}v_{1} + \dots + \alpha_{n}v_{n} \rangle \\
&= \langle \alpha_{1}v_{1}, \alpha_{1}v_{1} \rangle + \dots + \langle \alpha_{n}v_{n}, \alpha_{n}v_{n} \rangle \\
&= \alpha_{1}\overline{\alpha_{1}} \langle v_{1}, v_{1} \rangle + \dots + \alpha_{n}\overline{\alpha_{n}} \langle v_{n}, v_{n} \rangle \\
&= \alpha_{1}\overline{\alpha_{1}} + \dots + \alpha_{n}\overline{\alpha_{n}} \\
&= \langle s, v_{1} \rangle \cdot \langle v_{1}, s \rangle + \dots + \langle s, v_{n} \rangle \cdot \langle v_{n}, s \rangle
\end{align}
$$
$$
\begin{align}
||\widetilde{T}(s)||^{2} &= \langle \widetilde{T}(s), \widetilde{T}(s) \rangle \\
&= \langle \widetilde{T}(\alpha_{1}v_{1} + \dots + \alpha_{n}v_{n}), \widetilde{T}(\alpha_{1}v_{1} + \dots + \alpha_{n}v_{n}) \rangle \\
&= \langle \alpha_{1} \cdot \widetilde{T}(v_{1}) + \dots + \alpha_{n} \cdot \widetilde{T}(v_{n}), \alpha_{1} \cdot \widetilde{T}(v_{1}) + \dots + \alpha_{n} \cdot \widetilde{T}(v_{n}) \rangle \\
&= \langle \alpha_{1} \cdot \widetilde{T}(v_{1}), \alpha_{1} \cdot \widetilde{T}(v_{1}) \rangle + \langle \alpha_{1} \cdot \widetilde{T}(v_{1}), \alpha_{2} \cdot \widetilde{T}(v_{2}) \rangle + \dots + \langle \alpha_{n} \cdot \widetilde{T}(v_{n}), \alpha_{n - 1} \cdot \widetilde{T}(v_{n - 1}) \rangle + \langle \alpha_{n} \cdot \widetilde{T}(v_{n}), \alpha_{n} \cdot \widetilde{T}(v_{n}) \rangle \\
&= \langle s, v_{1} \rangle \cdot \langle v_{1}, s \rangle \langle \widetilde{T}(v_{1}), \widetilde{T}(v_{1}) \rangle + \dots + \langle s, v_{n} \rangle \cdot \langle v_{n}, s \rangle \langle \widetilde{T}(v_{n}), \widetilde{T}(v_{n}) \rangle
\end{align}
$$
Ahora, sabemos que $||\widetilde{T}(s)||^{2} = ||s||^{2}, \forall s \in S$, por lo que:
$$
\langle s, v_{1} \rangle \cdot \langle v_{1}, s \rangle + \dots + \langle s, v_{n} \rangle \cdot \langle v_{n}, s \rangle = \langle s, v_{1} \rangle \cdot \langle v_{1}, s \rangle \langle \widetilde{T}(v_{1}), \widetilde{T}(v_{1}) \rangle + \dots + \langle s, v_{n} \rangle \cdot \langle v_{n}, s \rangle \langle \widetilde{T}(v_{n}), \widetilde{T}(v_{n}) \rangle
$$

De esta forma, se tiene que cumplir que
$$
\langle \widetilde{T}(v_{i}), \widetilde{T}(v_{j}) \rangle = \begin{cases}
1 &\text{si } i = j \\
0 &\text{si } i \neq j
\end{cases}
$$

Entonces, concluimos que $\widetilde{T}(\mathcal{B}) = \{ \widetilde{T}(v_{1}), \dots, \widetilde{T}(v_{n}) \}$ es una base ortonormal de $V$.

Es así que determinamos que $\widetilde{T}$ es una isometría lineal sobreyectiva (puesto que lleva bases ortonormales en bases ortonormales), y por ende es invertible (es un isomorfismo) y $T^{-1} = T^{*}$.

En conclusión, $\widetilde{T}$ es un operador unitario/ortogonal.

---
## Ejercicio 8
Para verificar si $T$ es unitaria, queremos ver si se cumple que $T^{-1} = T^{*}$, cosa que ocurre si y solo si $T$ es una isometría lineal sobreyectiva.

Para esto, determinemos la fórmula general de $T$ y veamos si
$$
||T(v)|| = ||v||, \forall v \in \mathbb{C}^{3}
$$

La formula general de $T$ es:
$$
\begin{align}
T(x, y, z) &= x \cdot T(1, 0, 0) + y \cdot T(0, 1, 0) + z \cdot T(0, 0, 1) \\
&= x \cdot (1, 0, 0) + y \cdot \left( 0, \frac{1}{\sqrt{ 2 }}i, \frac{1}{\sqrt{ 2 }}i \right) + z \cdot \left( 0, \frac{1}{\sqrt{ 2 }}, -\frac{1}{\sqrt{ 2 }} \right) \\
&= \left( x, \frac{1}{\sqrt{ 2 }}yi + \frac{1}{\sqrt{ 2 }}z, \frac{1}{\sqrt{ 2 }}yi - \frac{1}{\sqrt{ 2 }}z \right)
\end{align}
$$
Ahora, estudiamos si $||T(v)|| = ||v||, \forall v \in \mathbb{C}^{3}$
$$
\begin{align}
||T(x, y, z)||^{2} &= ||\left( x, \frac{1}{\sqrt{ 2 }}yi + \frac{1}{\sqrt{ 2 }}z, \frac{1}{\sqrt{ 2 }}yi - \frac{1}{\sqrt{ 2 }}z \right)||^{2} \\
&= \langle \left( x, \frac{1}{\sqrt{ 2 }}yi + \frac{1}{\sqrt{ 2 }}z, \frac{1}{\sqrt{ 2 }}yi - \frac{1}{\sqrt{ 2 }}z \right), \left( x, \frac{1}{\sqrt{ 2 }}yi + \frac{1}{\sqrt{ 2 }}z, \frac{1}{\sqrt{ 2 }}yi - \frac{1}{\sqrt{ 2 }}z \right) \rangle \\
&= x^{2} + \left( \frac{1}{\sqrt{ 2 }}yi + \frac{1}{\sqrt{ 2 }}z \right) \cdot \left( -\frac{1}{\sqrt{ 2 }}yi + \frac{1}{\sqrt{ 2 }}z \right) + \left( \frac{1}{\sqrt{ 2 }}yi - \frac{1}{\sqrt{ 2 }}z \right) \cdot \left( -\frac{1}{\sqrt{ 2 }}yi - \frac{1}{\sqrt{ 2 }}z \right) \\
&= x^{2} - \frac{1}{2}y^{2}i^{2} + \frac{1}{2}z^{2} - \frac{1}{2}y^{2}i^{2} + \frac{1}{2}z^{2} \\
&= x^{2} - y^{2}i^{2} + z^{2} \\
&= x^{2} + y^{2} + z^{2}
\end{align}
$$
$$
\begin{align}
||(x, y, z)|| &= ||(x, y, z), (x, y, z)||^{2} \\
&= \langle (x, y, z), (x, y, z) \rangle \\
&= x^{2} + y^{2} + z^{2}
\end{align}
$$
Entonces, determinamos que $T$ preserva la norma (la opción b es verdadera), y por ende también el producto interno.

Determinamos que $T$ es una isometría lineal, ya que preserva la norma. Además, como tanto el espacio de partida como el de llegada comparten dimensión $dim(\mathbb{C}^{3}) = 3$ (de hecho son el mismo), tenemos que $T$ es sobreyectiva.

De esta forma, como $T$ es una isometría lineal sobreyectiva, se cumple que $T$ es invertible y $T^{-1} = T^{*}$, y por lo tanto es unitaria (la opción a es correcta).

Finalmente, estudiamos la transformación $T|_{S}$:

Para probar que $T|_{S}$ es unitaria, analizamos $T(0, y, z)$, siendo $(0, y, z)$ un vector genérico de $S$:
$$
T(0, y, z) = \left( 0, \frac{1}{\sqrt{ 2 }}yi + \frac{1}{\sqrt{ 2 }}z, \frac{1}{\sqrt{ 2 }}yi - \frac{1}{\sqrt{ 2 }}z \right)
$$
Como vemos, $T(s) \in S, \forall s \in S$, por lo que podemos aplicar la proposición probada en la parte a del ejercicio 7 (sabiendo que $T$ es un operador unitario y $S$ es invariante bajo $T$), con el cual determinamos que $T|_{S}$ es un operador unitario (la opción c es correcta).

En conclusión, las opciones a, b y c son correctas.

---
# 2 - Representaciones matriciales: matrices ortogonales y matrices unitarias
## Ejercicio 9
### Parte a
Sabemos que una matriz es ortogonal si y solo si sus columnas forman una base ortonormal de $\mathbb{R}^{n}$.

Entonces, consideremos la matriz
$$
\begin{pmatrix}
a & b \\
a & c
\end{pmatrix}
$$
Para ser colineal a $(1, 1)$ y además un elemento de una base ortonormal, tiene que verificar:
- $||(a, a)|| = 1$
- $\langle (a, a), (b, c) \rangle = 0$

Entonces, considerando el producto interno habitual en $\mathbb{R}^{n}$:
$$
||(a, a)|| = \sqrt{ \langle (a, a), (a, a) \rangle } = \sqrt{ a^{2} + a^{2} } = \sqrt{ 2a^{2} }
$$
Para verificar $||(a, a)|| = 1$, necesariamente $2a^{2} = 1$:
$$
2a^{2} = 1 \implies a^{2} = \frac{1}{2} \implies a = \pm \frac{1}{\sqrt{ 2 }}
$$

Entonces, ya conocemos al vector $(a, a)$: $(a, a) = \left( \frac{1}{\sqrt{ 2 }}, \frac{1}{\sqrt{ 2 }} \right)$ o $(a, a) = \left( -\frac{1}{\sqrt{ 2 }}, -\frac{1}{\sqrt{ 2 }} \right)$.

Ahora, resta estudiar el vector $(b, c)$ mediante el producto interno $\langle (a, a), (b, c) \rangle$:
$$
\langle (a, a), (b, c) \rangle = ab + ac
$$
Ahora, como sabemos que $\langle (a, a), (b, c) \rangle$ para asegurar la ortogonalidad, así como que $a = \frac{1}{\sqrt{ 2 }}$ o $a = -\frac{1}{\sqrt{ 2 }}$:
$$
\langle (a, a), (b, c) \rangle = 0 \implies ab + ac = 0 \implies \begin{cases}
\frac{1}{\sqrt{ 2 }}b + \frac{1}{\sqrt{ 2 }}c = 0 \implies b + c = 0 \implies c = -b \\
-\frac{1}{\sqrt{ 2 }}b - \frac{1}{\sqrt{ 2 }}c = 0 \implies -b - c = 0 \implies -b = c
\end{cases}
$$
De esta forma, procedemos a calcularlo el vector $(b, c)$ que verifica $||(b, c)|| = 1$:
$$
||(b, c)|| = ||(b, -b)|| = \sqrt{ \langle (b, -b), (b, -b) \rangle } = \sqrt{ b^{2} + b^{2} } = \sqrt{ 2b^{2} }
$$
Entonces, para que se cumpla $||(b, -b)|| = 1$, necesariamente $2b^{2} = 1$:
$$
2b^{2} = 1 \implies b^{2} = \frac{1}{2} \implies b = \pm \frac{1}{\sqrt{ 2 }}
$$
Es así que determinamos los dos vectores de la forma $(b, c)$: $(b, -b) = \left( \frac{1}{\sqrt{ 2 }}, -\frac{1}{\sqrt{ 2 }} \right)$ o $(b, -b) = \left( -\frac{1}{\sqrt{ 2 }}, \frac{1}{\sqrt{ 2 }} \right)$.

En conclusión, todas las matrices ortogonales cuya primera columna es colineal con $(1, 1)$ son:
$$
\begin{pmatrix}
\frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }} \\
\frac{1}{\sqrt{ 2 }} & -\frac{1}{\sqrt{ 2 }}
\end{pmatrix}, \begin{pmatrix}
\frac{1}{\sqrt{ 2 }} & -\frac{1}{\sqrt{ 2 }} \\
\frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }}
\end{pmatrix}, \begin{pmatrix}
-\frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }} \\
-\frac{1}{\sqrt{ 2 }} & -\frac{1}{\sqrt{ 2 }}
\end{pmatrix}, \begin{pmatrix}
-\frac{1}{\sqrt{ 2 }} & -\frac{1}{\sqrt{ 2 }} \\
-\frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }}
\end{pmatrix}
$$

### Parte b
Sabemos que una matriz es unitaria si y solo si sus columnas forman una base ortonormal de $\mathbb{C}^{n}$.

Entonces, consideremos la matriz
$$
\begin{pmatrix}
a & b \\
a - ai & d
\end{pmatrix}
$$
Para ser colineal a $(1, 1 - i)$ y además un elemento de una base ortonormal, tiene que verificar:
- $||(a, a - ai)|| = 1$
- $\langle (a, a - ai), (b, d) \rangle = 0$

Entonces, considerando el producto interno habitual en $\mathbb{C}^{n}$:
$$
\begin{align}
||(a, a - ai)|| &= \sqrt{ \langle (a, a - ai), (a, a - ai) \rangle } \\
&= \sqrt{ a^{2} + (a - ai) \cdot (\overline{a - ai}) } \\
&= \sqrt{ a^{2} + (a - ai) \cdot (a + ai) } \\
&= \sqrt{ a^{2} + a^{2} - a^{2}i^{2} } \\
&= \sqrt{ a^{2} + a^{2} + a^{2} } \\
&= \sqrt{ 3a^{2} }
\end{align}
$$
Para verificar $||(a, a - ai)|| = 1$, necesariamente $3a^{2} = 1$:
$$
3a^{2} = 1 \implies a^{2} = \frac{1}{3} \implies a = \pm \frac{1}{\sqrt{ 3 }}
$$

Entonces, ya conocemos al vector $(a, a)$: $(a, a) = \left( \frac{1}{\sqrt{ 3 }}, \frac{1}{\sqrt{ 3 }} - \frac{1}{\sqrt{ 3 }}i \right)$ o $(a, a) = \left( -\frac{1}{\sqrt{ 3 }}, -\frac{1}{\sqrt{ 3 }} + \frac{1}{\sqrt{ 3 }}i \right)$.

Ahora, resta estudiar el vector $(b, d)$ mediante el producto interno $\langle (a, a - ai), (b, d) \rangle$:
$$
\begin{align}
\langle (a, a - ai), (b + ci, d + ei) \rangle &= a \cdot \overline{b} + (a - ai) \cdot \overline{d} \\
&= a\overline{b} + a\overline{d} - a\overline{d}i
\end{align}
$$
Ahora, como sabemos que $\langle (a, a), (b, d) \rangle$ para asegurar la ortogonalidad, así como que $a = \frac{1}{\sqrt{ 3 }}$ o $a = -\frac{1}{\sqrt{ 3 }}$:
$$
\langle (a, a), (b, d) \rangle = 0 \implies a\overline{b} + a\overline{d} - a\overline{d}i = 0 \implies \begin{cases}
\frac{1}{\sqrt{ 3 }}\overline{b} + \frac{1}{\sqrt{ 3 }}\overline{d} - \frac{1}{\sqrt{ 3 }}\overline{d}i = 0 \implies \overline{b} + \overline{d} - \overline{d}i = 0 \implies \overline{b} = -\overline{d} + \overline{d}i \\
-\frac{1}{\sqrt{ 3 }}\overline{b} - \frac{1}{\sqrt{ 3 }}\overline{d} + \frac{1}{\sqrt{ 3 }}\overline{d}i = 0 \implies -\overline{b} - \overline{d} + \overline{d}i = 0 \implies -\overline{d} + \overline{d}i = \overline{b}
\end{cases}
$$
De esta forma, procedemos a calcularlo el vector $(b, d)$ que verifica $||(b, d)|| = 1$:
$$
\overline{b} = -\overline{d} + \overline{d}i \implies b = \overline{-\overline{d} + \overline{d}i} = -d - di
$$
$$
\begin{align}
||(b, d)|| &= ||(-d - di, d)|| \\
&= \sqrt{ \langle (-d - di, d), (-d - di, d) \rangle } \\
&= \sqrt{ (-d - di) \cdot (-d + di) + d^{2} } \\
&= \sqrt{ d^{2} - d^{2}i^{2} + d^{2} } \\
&= \sqrt{ d^{2} + d^{2} + d^{2} } \\
&= \sqrt{ 3d^{2} }
\end{align}
$$
Entonces, para que se cumpla $||(b, -b)|| = 1$, necesariamente $3d^{2} = 1$:
$$
3d^{2} = 1 \implies d^{2} = \frac{1}{3} \implies d = \pm \frac{1}{\sqrt{ 3 }}
$$
Es así que determinamos los dos vectores de la forma $(b, d)$: $(-d - di, d) = \left( -\frac{1}{\sqrt{ 3 }} - \frac{1}{\sqrt{ 3 }}i, \frac{1}{\sqrt{ 3 }} \right)$ o $(-d - di, d) = \left( \frac{1}{\sqrt{ 3 }} + \frac{1}{\sqrt{ 3 }}i, -\frac{1}{\sqrt{ 3 }} \right)$.

En conclusión, todas las matrices ortogonales cuya primera columna es colineal con $(1, 1)$ son:
$$
\begin{pmatrix}
\frac{1}{\sqrt{ 3 }} & -\frac{1}{\sqrt{ 3 }} - \frac{1}{\sqrt{ 3 }}i \\
\frac{1}{\sqrt{ 3 }} - \frac{1}{\sqrt{ 3 }}i & \frac{1}{\sqrt{ 3 }}
\end{pmatrix}, \begin{pmatrix}
\frac{1}{\sqrt{ 3 }} & \frac{1}{\sqrt{ 3 }} + \frac{1}{\sqrt{ 3 }}i \\
\frac{1}{\sqrt{ 3 }} - \frac{1}{\sqrt{ 3 }}i & -\frac{1}{\sqrt{ 3 }}
\end{pmatrix}, \begin{pmatrix}
-\frac{1}{\sqrt{ 3 }} & -\frac{1}{\sqrt{ 3 }} - \frac{1}{\sqrt{ 3 }}i \\
-\frac{1}{\sqrt{ 3 }} + \frac{1}{\sqrt{ 3 }}i & \frac{1}{\sqrt{ 3 }}
\end{pmatrix}, \begin{pmatrix}
-\frac{1}{\sqrt{ 3 }} & \frac{1}{\sqrt{ 3 }} + \frac{1}{\sqrt{ 3 }}i \\
-\frac{1}{\sqrt{ 3 }} + \frac{1}{\sqrt{ 3 }}i & -\frac{1}{\sqrt{ 3 }}
\end{pmatrix}
$$

---
## Ejercicio 10
### Parte a
Consideremos el siguiente producto de matrices:
$$
(A^{t}A)_{ij}
$$
Si $A$ es ortogonal, lo que significa que $A^{-1} = A^{t}$, tenemos que:
$$
(A^{t}A)_{ij} = (Id)_{ij} = \begin{cases}
0 &\text{si } i \neq j \\
1 &\text{si } i = j
\end{cases}
$$

Por otro lado, si $A^{t}$ es ortogonal, $(A^{t})^{-1} = (A^{t})^{t} = A$, tenemos que:
$$
(AA^{t})_{ij} = (Id)_{ij} = \begin{cases}
0 &\text{si } i \neq j \\
1 &\text{si } i = j
\end{cases}
$$

Además, sabemos que
$$
(A^{t}A)_{ij} = \langle A^{t}_{(i)}, A^{(j)} \rangle = \langle A^{(i)}, A^{(j)} \rangle
$$
(ya que las filas de la traspuesta se corresponde con las columnas de la matriz $A$). Sin embargo, nosotros sabemos que la propiedad de ortogonalidad se cumple para las columnas de $A$: forman una base ortonormal de $\mathbb{R}^{n}$

Por otro lado, es trivial que:
$$
(AA^{t})_{ij} = (Id)_{ij} = (A^{t}A)_{ij} = \begin{cases}
0 &\text{si } i \neq j \\
1 &\text{si } i = j
\end{cases}
$$

Por lo que utilizando la misma notación:
- Considerando $A$ ortogonal:
$$
(AA^{t})_{ij} = \langle A_{(i)}, (A^{t})^{(j)} \rangle = \langle (A^{t})^{(i)}, (A^{t})^{(j)} \rangle = \begin{cases}
0 &\text{si } i \neq j \\
1 &\text{si } i = j
\end{cases}
$$
Es así que determinamos que el producto interno entre las columnas de $A^{t}$ es:
- 1 para una columna con sigo misma.
- 0 para columnas diferentes.

- Considerando $A^{t}$ ortogonal:
$$
(A^{t}A)_{ij} = \langle A^{t}_{(i)}, A^{(j)} \rangle = \langle A^{(i)}, A^{(j)} \rangle = \begin{cases}
0 &\text{si } i \neq j \\
1 &\text{si } i = j
\end{cases}
$$
(Misma conclusión para $A$ comenzando con $A^{t}$ ortogonal).

En conclusión, las columnas de $A^{t}$ forman una base ortonormal de $\mathbb{R}^{n}$ (ya que además, están formadas por coeficientes reales) si y solo si las columnas de $A$ forman una base ortonormal de $\mathbb{R}^{n}$.

### Parte b
Este enunciado se corresponde con el anterior, ya que en la prueba recurrimos a que las filas de $A^{t}$ son las columnas de $A$. Por lo tanto, decir que $A$ es ortogonal si y solo si $A^{t}$ es ortogonal, es equivalente al enunciado presentado, ya que si las filas de $A$ forman una base ortonormal de $\mathbb{R}^{n}$, entonces las columnas de $A^{t}$ forman una base ortonormal de $\mathbb{R}^{n}$, y por lo tanto $A^{t}$ es ortogonal. El recíproco también vale.

### Parte c
$$
A \text{ es unitaria } \Longleftrightarrow \overline{A^{t}} \text{ es unitaria}
$$
Consideremos el siguiente producto de matrices:
$$
(\overline{A^{t}}A)_{ij}
$$
Si $A$ es unitaria, lo que significa que $A^{-1} = \overline{A^{t}}$, tenemos que:
$$
(\overline{A^{t}}A)_{ij} = (Id)_{ij} = \begin{cases}
0 &\text{si } i \neq j \\
1 &\text{si } i = j
\end{cases}
$$

Por otro lado, si $\overline{A^{t}}$ es unitaria, $(\overline{A^{t}})^{-1} = \overline{(\overline{A^{t}})^{t}} = A$, tenemos que:
$$
(A\overline{A^{t}})_{ij} = (Id)_{ij} = \begin{cases}
0 &\text{si } i \neq j \\
1 &\text{si } i = j
\end{cases}
$$

Además, sabemos que
$$
(\overline{A^{t}}A)_{ij} = \langle \overline{A^{t}}_{(i)}, A^{(j)} \rangle = \langle \overline{A}^{(i)}, A^{(j)} \rangle
$$
(ya que las filas de la traspuesta se corresponde con las columnas de la matriz $A$). Sin embargo, nosotros sabemos que la propiedad de ortogonalidad se cumple para las columnas de $A$: forman una base ortonormal de $\mathbb{C}^{n}$

Considerando lo anterior, es trivial que:
$$
(A\overline{A^{t}})_{ij} = (Id)_{ij} = (\overline{A^{t}}A)_{ij} = \begin{cases}
0 &\text{si } i \neq j \\
1 &\text{si } i = j
\end{cases}
$$

Por lo que utilizando la misma notación:
- Considerando $A$ unitaria:
$$
(A\overline{A^{t}})_{ij} = \langle A_{(i)}, (\overline{A^{t}})^{(j)} \rangle = \langle (A^{t})^{(i)}, (\overline{A^{t}})^{(j)} \rangle = \begin{cases}
0 &\text{si } i \neq j \\
1 &\text{si } i = j
\end{cases}
$$
Es así que determinamos que el producto interno entre las columnas de $\overline{A^{t}}$ es:
- 1 para una columna con sigo misma.
- 0 para columnas diferentes.

- Considerando $\overline{A^{t}}$ unitaria:
$$
(\overline{A^{t}}A)_{ij} = \langle \overline{A^{t}}_{(i)}, A^{(j)} \rangle = \langle \overline{A}^{(i)}, A^{(j)} \rangle = \begin{cases}
0 &\text{si } i \neq j \\
1 &\text{si } i = j
\end{cases}
$$
(Misma conclusión para $A$ comenzando con $\overline{A^{t}}$ unitaria).

En conclusión, las columnas de $\overline{A^{t}}$ forman una base ortonormal de $\mathbb{C}^{n}$ si y solo si las columnas de $A$ forman una base ortonormal de $\mathbb{C}^{n}$.

---
## Ejercicio 11
### Parte a
$$
\frac{1}{\sqrt{ 2 }} \cdot \begin{pmatrix}
e^{i\theta} & e^{-i\theta} \\
ie^{i\theta} & -ie^{-i\theta}
\end{pmatrix}
$$
En este caso, desarrollaremos el producto interno de los vectores columnas de la matriz presentada para asegurarnos de que tienen norma 1, además de ser ortogonales entre si:

- Estudiamos la norma:
$$
\begin{align}
||\left( \frac{e^{i\theta}}{\sqrt{ 2 }}, \frac{ie^{i\theta}}{\sqrt{ 2 }} \right)|| &= \sqrt{ \langle \left( \frac{e^{i\theta}}{\sqrt{ 2 }}, \frac{ie^{i\theta}}{\sqrt{ 2 }} \right), \left( \frac{e^{i\theta}}{\sqrt{ 2 }}, \frac{ie^{i\theta}}{\sqrt{ 2 }} \right) \rangle } \\
&= \sqrt{ \frac{e^{i\theta}}{\sqrt{ 2 }} \cdot \overline{\frac{e^{i\theta}}{\sqrt{ 2 }}} + \frac{ie^{i\theta}}{\sqrt{ 2 }} \cdot \overline{\frac{ie^{i\theta}}{\sqrt{ 2 }}} } \\
&= \sqrt{ \frac{e^{i\theta}}{\sqrt{ 2 }} \cdot \frac{e^{-i\theta}}{\sqrt{ 2 }} + \frac{ie^{i\theta}}{\sqrt{ 2 }} \cdot \left( \frac{-ie^{-i\theta}}{\sqrt{ 2 }} \right)} \\
&= \sqrt{ \frac{e^{i\theta + (-i\theta)}}{2} + \left( \frac{-i^{2}e^{i\theta + (-i\theta)}}{2} \right) } \\
&= \sqrt{ \frac{e^{0}}{2} + \frac{e^{0}}{2} } \\
&= \sqrt{ \frac{1}{2} + \frac{1}{2} } \\
&= \sqrt{ 1 } \\
&= 1
\end{align}
$$
$$
\begin{align}
||\left( \frac{e^{-i\theta}}{\sqrt{ 2 }}, \frac{-ie^{-i\theta}}{\sqrt{ 2 }} \right)|| &= \sqrt{ \langle \left( \frac{e^{-i\theta}}{\sqrt{ 2 }}, \frac{-ie^{-i\theta}}{\sqrt{ 2 }} \right), \left( \frac{e^{-i\theta}}{\sqrt{ 2 }}, \frac{-ie^{-i\theta}}{\sqrt{ 2 }} \right) \rangle } \\
&= \sqrt{ \frac{e^{-i\theta}}{\sqrt{ 2 }} \cdot \overline{\frac{e^{-i\theta}}{\sqrt{ 2 }}} + \left( \frac{-ie^{-i\theta}}{\sqrt{ 2 }} \right) \cdot \left( \overline{\frac{-ie^{-i\theta}}{\sqrt{ 2 }}} \right) } \\
&= \sqrt{ \frac{e^{-i\theta}}{\sqrt{ 2 }} \cdot \frac{e^{i\theta}}{\sqrt{ 2 }} + \left( \frac{-ie^{-i\theta}}{\sqrt{ 2 }} \right) \cdot \left( \frac{ie^{i\theta}}{\sqrt{ 2 }} \right) } \\
&= \sqrt{ \frac{e^{(-i\theta) + i\theta}}{2} + \left( \frac{-i^{2}e^{(-i\theta) + i\theta}}{2} \right) } \\
&= \sqrt{ \frac{e^{0}}{2} + \frac{e^{0}}{2} } \\
&= \sqrt{ \frac{1}{2} + \frac{1}{2} } \\
&= \sqrt{ 1 } \\
&= 1
\end{align}
$$

- Ahora, analizamos si los vectores son ortogonales entre si:
$$
\begin{aligned}
\langle \left( \frac{e^{i\theta}}{\sqrt{ 2 }}, \frac{ie^{i\theta}}{\sqrt{ 2 }} \right), \left( \frac{e^{-i\theta}}{\sqrt{ 2 }}, \frac{-ie^{-i\theta}}{\sqrt{ 2 }} \right) \rangle &= \frac{e^{i\theta}}{\sqrt{ 2 }} \cdot \overline{\frac{e^{-i\theta}}{\sqrt{ 2 }}} + \frac{ie^{i\theta}}{\sqrt{ 2 }} \cdot \left( \overline{\frac{-ie^{-i\theta}}{\sqrt{ 2 }}} \right) \\
&= \frac{e^{i\theta}}{\sqrt{ 2 }} \cdot \frac{e^{i\theta}}{\sqrt{ 2 }} + \frac{ie^{i\theta}}{\sqrt{ 2 }} \cdot \frac{ie^{i\theta}}{\sqrt{ 2 }} \\
&= \frac{e^{i\theta + i\theta}}{2} + \frac{i^{2}e^{i\theta + i\theta}}{2} \\
&= \frac{e^{2i\theta}}{2} - \frac{e^{2i\theta}}{2} \\
&= \frac{e^{2i\theta} - e^{2i\theta}}{2} \\
&= \frac{0}{2} \\
&= 0
\end{aligned}
$$

En conclusión, determinamos que $\forall \theta \in \mathbb{R}$:
- $||\left( \frac{e^{i\theta}}{\sqrt{ 2 }}, \frac{ie^{i\theta}}{\sqrt{ 2 }} \right)|| = ||\left( \frac{e^{-i\theta}}{\sqrt{ 2 }}, \frac{-ie^{-i\theta}}{\sqrt{ 2 }} \right)|| = 1$
- $\langle \left( \frac{e^{i\theta}}{\sqrt{ 2 }}, \frac{ie^{i\theta}}{\sqrt{ 2 }} \right), \left( \frac{e^{-i\theta}}{\sqrt{ 2 }}, \frac{-ie^{-i\theta}}{\sqrt{ 2 }} \right) \rangle = 0$

Por lo tanto, la matriz es unitaria para todo $\theta \in \mathbb{R}$, ya que sus columnas conforman una base ortonormal de $\mathbb{C}^{n}$.

### Parte b
Sea $P$ una matriz ortogonal. Entonces, las columnas de la matriz $P$ conforman una base ortogonal de $\mathbb{R}^{n}$.

La pregunta es: si multiplicamos cada vector por $e^{i\theta}$, ¿Obtenemos una base ortonormal de $\mathbb{R}^{n}$?

Verifiquemos la norma de dichos vectores. Sea $P^{(i)}$ la i-ésima columna de $P$:
$$
\begin{aligned}
||e^{i\theta} \cdot P^{(i)}||^{2} &= \langle e^{i\theta} \cdot P^{(i)}, e^{i\theta} \cdot P^{(i)} \rangle \\
&= e^{i\theta} \cdot \overline{e^{i\theta}} \cdot \langle P^{(i)}, P^{(i)} \rangle \\
&= e^{i\theta} \cdot \overline{e^{i\theta}} \cdot 1 \\
&= e^{i\theta} \cdot e^{-i\theta} \\
&= e^{i\theta + (-i\theta)} \\
&= e^{0} \\
&= 1
\end{aligned}
$$

Ahora, comprobemos que el producto interno entre dos columnas distintas es 0:
$$
\begin{aligned}
\langle e^{i\theta} \cdot P^{(i)}, e^{i\theta} \cdot P^{(j)} \rangle &= e^{i\theta} \cdot \overline{e^{i\theta}} \cdot \langle P^{(i)}, P^{(j)} \rangle \\
&= e^{i\theta} \cdot \overline{e^{i\theta}} \cdot 0 \\
&= 0
\end{aligned}
$$

En conclusión, la matriz $e^{i\theta} \cdot P$ es unitaria $\forall \theta \in \mathbb{R}$, ya que la matriz está conformada por coeficientes complejos, y sus columnas forman una base ortonormal de $\mathbb{C}^{n}$.

---
## Ejercicio 12
Consideremos las columnas de la matriz $A$:
$$
\begin{align}
A^{(1)} &= (0, 1, 0) \\
A^{(2)} &= (-1, 0, 0) \\
A^{(3)} &= (0, 0, 1)
\end{align}
$$

Es sencillo demostrar que $A$ es unitaria, ya que basta con probar que $\mathcal{B} = \{ (0, 1, 0), (-1, 0, 0), (0, 0, 1) \}$ es una base ortonormal de $\mathbb{C}^{3}$:

Comprobemos las normas de los vectores:
$$
||(0, 1, 0)|| = ||(-1, 0, 0)|| = ||(0, 0, 1)|| = \sqrt{ 1^{2} } = 1
$$

Comprobemos su ortogonalidad:
$$
\langle (0, 1, 0), (-1, 0, 0) \rangle = \langle (0, 1, 0), (0, 0, 1) \rangle = \langle (-1, 0, 0), (0, 0, 1) \rangle = 0
$$

De esta manera, nos encontramos ante una base ortonormal de ℂ3 formada por las columnas de 𝐴, por lo que 𝐴 es unitaria.

Procedemos a diagonalizar $A$ para determinar:
- $P$: matriz unitaria cuyas columnas están formadas por una base ortonormal de vectores propios.
- $D$: matriz diagonal formada por los vectores propios asociados a $A$.

Determinamos los valores propios de $A$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
-\lambda & -1 & 0 \\
1 & -\lambda & 0 \\
0 & 0 & 1 - \lambda
\end{pmatrix} \\
&= \lambda^{2} \cdot (1 - \lambda) + (1 - \lambda) \\
&= (1 - \lambda) \cdot (\lambda^{2} + 1)
\end{align}
$$

Es así que determinamos tres valores propios:
- $1 - \lambda = 0 \implies \lambda = 1$, con $ma(1) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
-1 & -1 & 0 \\
1 & -1 & 0 \\
0 & 0 & 0
\end{pmatrix} &\implies \begin{pmatrix}
-1 & -1 & 0 \\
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
0 & 1 & 0 \\
1 & 0 & 0 \\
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
y = 0 \\
x = 0
\end{cases} \implies z \text{ es libre} \\
&\implies S_{1} = \{ (0, 0, z) \in \mathbb{R}^{3} : z \in \mathbb{R} \} = [\{ (0, 0, 1) \}]
\end{align}
$$

- $\lambda^{2} + 1 = 0 \implies \lambda^{2} = -1 \implies \lambda = \pm \sqrt{ -1 } = \pm i$, con $ma(i) = 1$ y $ma(-i) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
-i & -1 & 0 \\
1 & -i & 0 \\
0 & 0 & 1 - i
\end{pmatrix} &\implies \begin{pmatrix}
-i & -1 & 0 \\
1 & -i & 0 \\
0 & 0 & 1 - i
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
1 & -i & 0 \\
0 & 0 & 0 \\
0 & 0 & 1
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
x - yi = 0 \\
z = 0
\end{cases} \implies x = yi \\
&\implies S_{i} = \{ (yi, y, 0) \in \mathbb{R}^{3} : y \in \mathbb{R} \} = [\{ (i, 1, 0) \}]
\end{align}
$$
$$
\begin{align}
Ker\begin{pmatrix}
i & -1 & 0 \\
1 & i & 0 \\
0 & 0 & 1 + i
\end{pmatrix} &\implies \begin{pmatrix}
i & -1 & 0 \\
1 & i & 0 \\
0 & 0 & 1 + i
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
1 & i & 0 \\
0 & 0 & 0 \\
0 & 0 & 1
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
x + yi = 0 \\
z = 0
\end{cases} \implies x = -yi \\
&\implies S_{-i} = \{ (-yi, y, 0) \in \mathbb{R}^{3} : y \in \mathbb{R} \} = [\{ (-i, 1, 0) \}]
\end{align}
$$

Entonces, encontramos la siguiente base formada por vectores propios: $\{ (0, 0, 1), (i, 1, 0), (-i, 1, 0) \}$. Ahora resta verificar que la misma sea ortonormal:
$$
\langle (-i, 1, 0), (i, 1, 0) \rangle = (-i) \cdot (-i) + 1^{2} = i^{2} + 1 = -1 + 1 = 0
$$
Verificamos las normas:
$$
\begin{align}
||(0, 0, 1)|| &= \sqrt{ \langle (0, 0, 1), (0, 0, 1) \rangle } = \sqrt{ 1^{2} } = 1 \\
||(i, 1, 0)|| &= ||(-i, 1, 0)|| = \sqrt{ \langle (i, 1, 0), (i, 1, 0) \rangle } = \sqrt{ i \cdot (-i) + 1^{2} } = \sqrt{ -i^{2} + 1 } = \sqrt{ 1 + 1 } = \sqrt{ 2 } \\
\end{align}
$$

Procedemos a normalizar la base:
$$
\mathcal{B}_{On} = \left\{  (0, 0, 1), \frac{1}{\sqrt{ 2 }} \cdot (i, 1, 0), \frac{1}{\sqrt{ 2 }} \cdot (-i, 1, 0)  \right\} = \left\{  (0, 0, 1), \left( \frac{1}{\sqrt{ 2 }}i, \frac{1}{\sqrt{ 2 }}, 0 \right), \left( -\frac{1}{\sqrt{ 2 }}i, \frac{1}{\sqrt{ 2 }}, 0 \right)  \right\}
$$

En conclusión, las matrices $D$ diagonal y $P$ unitaria tal que $A = P D \overline{P}^{t}$ son:
$$
D = \begin{pmatrix}
1 & 0 & 0 \\
0 & i & 0 \\
0 & 0 & -i
\end{pmatrix}
$$
$$
P = \begin{pmatrix}
0 & \frac{1}{\sqrt{ 2 }}i & -\frac{1}{\sqrt{ 2 }}i \\
0 & \frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }} \\
1 & 0 & 0
\end{pmatrix}
$$

---
## Ejercicio 13
### Parte a
En este caso, seguiremos la misma idea establecida en el ejercicio anterior:
- Probar que las columnas de la matriz $A$ forman una base ortonormal de $\mathbb{C}^{n}$.
- Diagonalizar $A$ para determinar una base ortonormal de $\mathbb{C}^{n}$ compuesta por vectores propios, y formar la matriz $P$ considerando dichos vectores propios como sus columnas.
#### Parte i
$$
A = \begin{pmatrix}
0 & i & 0 \\
i & 0 & 0 \\
0 & 0 & 1
\end{pmatrix}
$$
Como vemos, las columnas de $A$ forman una base ortonormal de $\mathbb{C}^{n}$: $\{ (0, i, 0), (i, 0, 0), (0, 0, 1) \}$. Es así que podemos afirmar que $A$ es unitaria.

Procedemos a determinar $P$:

Determinamos los valores propios de $A$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
-\lambda & i & 0 \\
i & -\lambda & 0 \\
0 & 0 & 1 - \lambda
\end{pmatrix} \\
&= \lambda^{2} \cdot (1 - \lambda) - i^{2} \cdot (1 - \lambda) \\
&= (1 - \lambda) \cdot (\lambda^{2} - i^{2}) \\
&= (1 - \lambda) \cdot (\lambda^{2} + 1)
\end{align}
$$

Es así que determinamos tres valores propios:
- $1 - \lambda = 0 \implies \lambda = 1$, con $ma(1) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
-1 & i & 0 \\
i & -1 & 0 \\
0 & 0 & 0
\end{pmatrix} &\implies \begin{pmatrix}
-1 & i & 0 \\
i & -1 & 0 \\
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
0 & 1 & 0 \\
1 & 0 & 0 \\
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
y = 0 \\
x = 0
\end{cases} \implies z \text{ es libre} \\
&\implies S_{1} = \{ (0, 0, z) \in \mathbb{R}^{3} : z \in \mathbb{R} \} = [\{ (0, 0, 1) \}]
\end{align}
$$

- $\lambda^{2} + 1 = 0 \implies \lambda^{2} = -1 \implies \lambda = \pm \sqrt{ -1 } = \pm i$, con $ma(i) = 1$ y $ma(-i) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
-i & i & 0 \\
i & -i & 0 \\
0 & 0 & 1 - i
\end{pmatrix} &\implies \begin{pmatrix}
-i & i & 0 \\
i & -i & 0 \\
0 & 0 & 1 - i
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
0 & 0 & 1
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
z = 0
\end{cases} \implies x = y \\
&\implies S_{i} = \{ (y, y, 0) \in \mathbb{R}^{3} : y \in \mathbb{R} \} = [\{ (1, 1, 0) \}]
\end{align}
$$
$$
\begin{align}
Ker\begin{pmatrix}
i & i & 0 \\
i & i & 0 \\
0 & 0 & 1 + i
\end{pmatrix} &\implies \begin{pmatrix}
i & i & 0 \\
i & i & 0 \\
0 & 0 & 1 + i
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
1 & 1 & 0 \\
0 & 0 & 0 \\
0 & 0 & 1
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
x + y = 0 \\
z = 0
\end{cases} \implies x = -y \\
&\implies S_{-i} = \{ (-y, y, 0) \in \mathbb{R}^{3} : y \in \mathbb{R} \} = [\{ (-1, 1, 0) \}]
\end{align}
$$

Entonces, encontramos la siguiente base formada por vectores propios: $\{ (0, 0, 1), (1, 1, 0), (-1, 1, 0) \}$. Ahora resta verificar que la misma sea ortonormal:
$$
\langle (-1, 1, 0), (1, 1, 0) \rangle = (-1) \cdot 1 + 1^{2} = -1 + 1 = 0
$$
Verificamos las normas:
$$
\begin{align}
||(0, 0, 1)|| &= \sqrt{ \langle (0, 0, 1), (0, 0, 1) \rangle } = \sqrt{ 1^{2} } = 1 \\
||(1, 1, 0)|| &= ||(-1, 1, 0)|| = \sqrt{ \langle (1, 1, 0), (1, 1, 0) \rangle } = \sqrt{ 1^{2} + 1^{2} } = \sqrt{ 1 + 1 } = \sqrt{ 2 } \\
\end{align}
$$

Procedemos a normalizar la base:
$$
\mathcal{B}_{On} = \left\{  (0, 0, 1), \frac{1}{\sqrt{ 2 }} \cdot (1, 1, 0), \frac{1}{\sqrt{ 2 }} \cdot (-1, 1, 0)  \right\} = \left\{  (0, 0, 1), \left( \frac{1}{\sqrt{ 2 }}, \frac{1}{\sqrt{ 2 }}, 0 \right), \left( -\frac{1}{\sqrt{ 2 }}, \frac{1}{\sqrt{ 2 }}, 0 \right)  \right\}
$$

En conclusión, la matriz $P$ unitaria tal que $A = \overline{P}^{t} D P$ es:
$$
P = \begin{pmatrix}
0 & \frac{1}{\sqrt{ 2 }} & -\frac{1}{\sqrt{ 2 }} \\
0 & \frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }} \\
1 & 0 & 0
\end{pmatrix}
$$

#### Parte ii
$$
A = \begin{pmatrix}
0 & -1 & 0 \\
1 & 0 & 0 \\
0 & 0 & 1
\end{pmatrix}
$$
La matriz coincide con la matriz $A$ del ejercicio 12, la cual ya probamos que es unitaria y determinamos la matriz $P$ unitaria que la diagonaliza:
$$
P = \begin{pmatrix}
0 & \frac{1}{\sqrt{ 2 }}i & -\frac{1}{\sqrt{ 2 }}i \\
0 & \frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }} \\
1 & 0 & 0
\end{pmatrix}
$$

#### Parte iii
$$
A = \begin{pmatrix}
0 & 1 & 0 \\
1 & 0 & 0 \\
0 & 0 & 1
\end{pmatrix}
$$
Como vemos, las columnas de $A$ forman una base ortonormal de $\mathbb{C}^{n}$: $\{ (0, 1, 0), (1, 0, 0), (0, 0, 1) \}$. Es así que podemos afirmar que $A$ es unitaria.

Procedemos a determinar $P$:

Determinamos los valores propios de $A$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
-\lambda & 1 & 0 \\
1 & -\lambda & 0 \\
0 & 0 & 1 - \lambda
\end{pmatrix} \\
&= \lambda^{2} \cdot (1 - \lambda) - 1^{2} \cdot (1 - \lambda) \\
&= (1 - \lambda) \cdot (\lambda^{2} - 1)
\end{align}
$$

Es así que determinamos tres valores propios:
- $1 - \lambda = 0 \implies \lambda = 1$, con $ma(1) = 1$ (aparentemente)
- $\lambda^{2} - 1 = 0 \implies \lambda^{2} = 1 \implies \lambda = \pm \sqrt{ 1 } = \pm 1$, con $ma(1) = 2$ y $ma(-1) = 1$ (determinamos que la multiplicidad algebraica de 1 es 2)
$$
\begin{align}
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
\end{cases} \implies x = y \land z \text{ es libre} \\
&\implies S_{1} = \{ (y, y, z) \in \mathbb{R}^{3} : y, z \in \mathbb{R} \} = [\{ (1, 1, 0), (0, 0, 1) \}]
\end{align}
$$
$$
\begin{align}
Ker\begin{pmatrix}
1 & 1 & 0 \\
1 & 1 & 0 \\
0 & 0 & 2
\end{pmatrix} &\implies \begin{pmatrix}
1 & 1 & 0 \\
1 & 1 & 0 \\
0 & 0 & 2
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
1 & 1 & 0 \\
0 & 0 & 0 \\
0 & 0 & 1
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
x + y = 0 \\
z = 0
\end{cases} \implies x = -y \\
&\implies S_{-1} = \{ (-y, y, 0) \in \mathbb{R}^{3} : y \in \mathbb{R} \} = [\{ (-1, 1, 0) \}]
\end{align}
$$

Entonces, encontramos la siguiente base formada por vectores propios: $\{ (1, 1, 0), (0, 0, 1), (-1, 1, 0) \}$. Ahora resta verificar que la misma sea ortonormal:
$$
\langle (1, 1, 0), (0, 0, 1) \rangle = 0
$$
Verificamos las normas:
$$
\begin{align}
||(0, 0, 1)|| &= \sqrt{ \langle (0, 0, 1), (0, 0, 1) \rangle } = \sqrt{ 1^{2} } = 1 \\
||(1, 1, 0)|| &= ||(-1, 1, 0)|| = \sqrt{ \langle (1, 1, 0), (1, 1, 0) \rangle } = \sqrt{ 1^{2} + 1^{2} } = \sqrt{ 1 + 1 } = \sqrt{ 2 } \\
\end{align}
$$

Procedemos a normalizar la base:
$$
\mathcal{B}_{On} = \left\{  (0, 0, 1), \frac{1}{\sqrt{ 2 }} \cdot (1, 1, 0), \frac{1}{\sqrt{ 2 }} \cdot (-1, 1, 0)  \right\} = \left\{  (0, 0, 1), \left( \frac{1}{\sqrt{ 2 }}, \frac{1}{\sqrt{ 2 }}, 0 \right), \left( -\frac{1}{\sqrt{ 2 }}, \frac{1}{\sqrt{ 2 }}, 0 \right)  \right\}
$$

En conclusión, la matriz $P$ unitaria tal que $A = \overline{P}^{t} D P$ es:
$$
P = \begin{pmatrix}
0 & \frac{1}{\sqrt{ 2 }} & -\frac{1}{\sqrt{ 2 }} \\
0 & \frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }} \\
1 & 0 & 0
\end{pmatrix}
$$

### Parte b
En este caso, para verificar si dicha matriz existe, basta con chequear si los valores propios de $A$ son todos reales (sean -1 y/o 1). En caso afirmativo, la matriz será diagonalizable y por lo tanto podremos determinar una matriz $P$ ortogonal tal que $D = P^{t} A P$ sea diagonal.

$$
A = \begin{pmatrix}
0 & -1 & 0 \\
1 & 0 & 0 \\
0 & 0 & 1
\end{pmatrix}
$$
En este caso, el polinomio característico tenía las siguientes raíces: $1, i, -i$. Por esta razón, si consideramos a $A$ como una matriz ortogonal, la misma no es diagonalizable, pues no todas las raíces del polinomio característico son valores propios. Por ende, no existe una matriz $P$ ortogonal que diagonalice a $A$.

$$
A = \begin{pmatrix}
0 & 1 & 0 \\
1 & 0 & 0 \\
0 & 0 & 1
\end{pmatrix}
$$
Por otro lado, en el caso de la tercer matriz, el polinomio característico tenía las siguientes raíces: $1, -1$ (con $ma(1) = mg(1) = 2$). Es así que, si consideramos a $A$ como una matriz ortogonal, es diagonalizable, ya que todas las raíces del polinomio característico son valores propios. Por ende, la matriz $P$ ortogonal que diagonaliza a $A$ es:
$$
P = \begin{pmatrix}
0 & \frac{1}{\sqrt{ 2 }} & -\frac{1}{\sqrt{ 2 }} \\
0 & \frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }} \\
1 & 0 & 0
\end{pmatrix}
$$

---
## Ejercicio 14
### Parte A
#### Parte a
Para probar que $R_{\theta}$ es ortogonal $\forall \theta \in \mathbb{R}$, verificamos que, sin importar el valor de $\theta$, las columnas de $R_{\theta}$ forman una base ortonormal de $\mathbb{R}^{2}$.

Estudiamos la norma de los vectores:
$$
\begin{aligned}
||(\cos \theta, \sin \theta)|| &= \sqrt{ \langle (\cos \theta, \sin \theta), (\cos \theta, \sin \theta) \rangle } \\
&= \sqrt{ \cos^{2} \theta + \sin^{2} \theta } \\
&= \sqrt{ 1 } \\
&= 1
\end{aligned}
$$
$$
\begin{aligned}
||(-\sin \theta, \cos \theta)|| &= \sqrt{ \langle (-\sin \theta, \cos \theta), (-\sin \theta, \cos \theta) \rangle } \\
&= \sqrt{ (-\sin \theta)^{2} + \cos^{2} \theta } \\
&= \sqrt{ \sin^{2} \theta + \cos^{2} \theta } \\
&= \sqrt{ 1 } \\
&= 1
\end{aligned}
$$

Estudiamos el producto interno entre los vectores:
$$
\begin{aligned}
\sqrt{ \langle (\cos \theta, \sin \theta), (-\sin \theta, \cos \theta) \rangle } &= \cos \theta \cdot (-\sin \theta) + \sin \theta \cdot \cos \theta \\
&= -\cancel{ \cos \theta \cdot \sin \theta } + \cancel{ \cos \theta \cdot \sin \theta } \\
&= 0
\end{aligned}
$$

En conclusión, sin importar que valores de $\theta$ consideremos, $R_{\theta}$ es ortogonal, puesto que sus columnas forman una base ortonormal de $\mathbb{R}^{2}$ (ya que, además, son componentes reales).

#### Parte b
En este caso, tenemos que ver para que valores de $\theta \in \mathbb{R}$ se cumple que $\mathbb{R}_{\theta}$ es diagonalizable.

Desarrollamos $\det(R_{\theta} - \lambda \cdot \mathbb{I})$:
$$
\begin{aligned}
\det(R_{\theta} - \lambda \cdot \mathbb{I}) &= \det\begin{pmatrix}
\cos \theta - \lambda & -\sin \theta \\
\sin \theta & \cos \theta - \lambda
\end{pmatrix} \\
&= (\cos \theta - \lambda)^{2} + \sin^{2} \theta \\
&= \cos^{2} \theta - 2\lambda \cos \theta + \lambda^{2} + \sin^{2} \theta \\
&= \lambda^{2} - 2\lambda \cos \theta + 1
\end{aligned}
$$
Ahora, buscamos las raíces de dicho polinomio:
$$
\begin{aligned}
\lambda &= \frac{2\cos \theta \pm \sqrt{ (-2\cos \theta)^{2} - 4 \cdot 1 \cdot 1 }}{2 \cdot 1} \\
&= \frac{2\cos \theta \pm \sqrt{ 4\cos ^{2} \theta - 4 }}{2}
\end{aligned}
$$

Ahora, podemos ver que las raíces son reales si y solo si $4\cos ^{2} \theta - 4$, de modo que:
$$
4\cos ^{2} \theta - 4 \geq 0 \implies 4\cos ^{2} \theta \geq 4 \implies \cos ^{2} \theta \geq 1
$$

Sin embargo, $0 \leq \cos ^{2} \theta \leq 1, \forall \theta \in \mathbb{R}$. Por lo tanto, el polinomio tiene raíces reales solo cuando $\cos ^{2} \theta = 1$, que ocurre cuando $\cos \theta = \pm 1$, cosa que ocurre para los siguientes valores de $\theta$:
$$
\cos \theta = \pm 1 \Longleftrightarrow \theta = k\pi, \forall k \in \mathbb{Z}
$$

Para dichos valores de $\theta$, la matriz es la siguiente:
$$
_{\mathcal{C}}(R_{k\pi})_{\mathcal{C}} = \begin{pmatrix}
\pm 1 & 0 \\
0 & \pm 1
\end{pmatrix}
$$

Como vemos, la matriz es diagonal.

En conclusión, $\mathbb{R}_{\theta}$ es diagonalizable solo para $\theta = k\pi, \forall k \in \mathbb{Z}$.

### Parte B
#### Parte a
Para probar que $U$ es unitario, verificamos que $_{\mathcal{C}}U_{\mathcal{C}}$ es una matriz unitaria (siendo $\mathcal{C}$ una base ortonormal de $\mathbb{C}^{2}$), comprobando que las columnas de $_{\mathcal{C}}U_{\mathcal{C}}$ forman una base ortonormal de $\mathbb{C}^{2}$.

Primero, consideramos la base ortonormal $\mathcal{C} = \left\{  \frac{1}{\sqrt{ 2 }} \cdot (1, i), \frac{1}{\sqrt{ 2 }} \cdot (1, -i)  \right\}$, y calculamos la imagen de cada vector:
$$
\begin{aligned}
U\left( \frac{1}{\sqrt{ 2 }} \cdot (1, i) \right) &= \frac{1}{\sqrt{ 2 }} \cdot U(1, i) = \frac{1}{\sqrt{ 2 }} \cdot (e^{i\theta}, ie^{i\theta}) = \left( \frac{e^{i\theta}}{\sqrt{ 2 }}, \frac{ie^{i\theta}}{\sqrt{ 2 }} \right) \\
U\left( \frac{1}{\sqrt{ 2 }} \cdot (1, -i) \right) &= \frac{1}{\sqrt{ 2 }} \cdot U(1, -i) = \frac{1}{\sqrt{ 2 }} \cdot (e^{-i\theta}, -ie^{-i\theta}) = \left( \frac{e^{-i\theta}}{\sqrt{ 2 }}, \frac{-ie^{-i\theta}}{\sqrt{ 2 }} \right)
\end{aligned}
$$

Finalmente, vemos las coordenadas de estas imágenes:
$$
\begin{aligned}
coord_{\mathcal{C}}\left( \frac{e^{i\theta}}{\sqrt{ 2 }}, \frac{ie^{i\theta}}{\sqrt{ 2 }} \right) &= (e^{i\theta}, 0) \\
coord_{\mathcal{C}}\left( \frac{e^{-i\theta}}{\sqrt{ 2 }}, \frac{-ie^{-i\theta}}{\sqrt{ 2 }} \right) &= (0, e^{-i\theta})
\end{aligned}
$$
Por lo tanto, la matriz $_{\mathcal{C}}U_{\mathcal{C}}$ es:
$$
_{\mathcal{C}}U_{\mathcal{C}} = \begin{pmatrix}
e^{i\theta} & 0 \\
0 & e^{-i\theta}
\end{pmatrix}
$$
Ahora, verificamos que $_{\mathcal{C}}U_{\mathcal{C}}$ es una matriz unitaria.
Estudiamos la norma de los vectores:
$$
\begin{aligned}
||(e^{i\theta}, 0)|| &= \sqrt{ \langle (e^{i\theta}, 0), (e^{i\theta}, 0) \rangle } \\
&= \sqrt{ e^{i\theta} \cdot e^{-i\theta} + 0^{2} }
&= \sqrt{ e^{i\theta + (-i\theta)} } \\
&= \sqrt{ e^{0} } \\
&= \sqrt{ 1 } \\
&= 1
\end{aligned}
$$
$$
\begin{aligned}
||(0, e^{-i\theta})|| &= \sqrt{ \langle (0, e^{-i\theta}), (0, e^{-i\theta}) \rangle } \\
&= \sqrt{ 0^{2} + e^{-i\theta} \cdot e^{i\theta} }
&= \sqrt{ e^{-i\theta + i\theta} } \\
&= \sqrt{ e^{0} } \\
&= \sqrt{ 1 } \\
&= 1
\end{aligned}
$$

Estudiamos el producto interno entre los vectores:
$$
\begin{aligned}
\sqrt{ \langle (e^{i\theta}, 0), (0, e^{-i\theta}) \rangle } &= e^{i\theta} \cdot 0 + 0 \cdot e^{i\theta} \\
&= 0 + 0 \\
&= 0
\end{aligned}
$$

En conclusión, sin importar que valores de $\theta$ consideremos, $U$ es unitaria, puesto que la matriz asociada $_{\mathcal{C}}U_{\mathcal{C}}$, siendo $\mathcal{C}$ una base ortonormal de $\mathbb{C}^{2}$, es una matriz unitaria.

#### Parte b
Podemos considerar la base $\mathcal{C} = \left\{  \frac{1}{\sqrt{ 2 }} \cdot (1, i), \frac{1}{\sqrt{ 2 }} \cdot (1, -i)  \right\}$ utilizada en la parte anterior, siendo la matriz asociada en dicha base una matriz diagonal:
$$
_{\mathcal{C}}U_{\mathcal{C}} = \begin{pmatrix}
e^{i\theta} & 0 \\
0 & e^{-i\theta}
\end{pmatrix}
$$

#### Parte c
Tenemos que determinar una base $\mathcal{B} = \{ (a, b), (c, d) \}$ con $a, b, c, d \in \mathbb{R}$ a partir de $(1, i)$ y $(1, -i)$ que además verifiquen
$$
\begin{aligned}
coord_{\mathcal{B}}(U(a, b)) &= (\cos \theta, \sin \theta) \\
coord_{\mathcal{B}}(U(c, d)) &= (-\sin \theta, \cos \theta)
\end{aligned}
$$
Lo que quiere decir que:
$$
\begin{aligned}
U(a, b) &= \cos \theta \cdot (a, b) + \sin \theta \cdot (c, d) \\
U(c, d) &= -\sin \theta \cdot (a, b) + \cos \theta \cdot (c, d)
\end{aligned}
$$

Como sabemos que $(a, b)$ y $(c, d)$ se forman a partir de combinaciones lineales de $(1, i)$ y $(1, -i)$:
$$
\begin{aligned}
(a, b) = \alpha_{1} \cdot (1, i) + \alpha_{2} \cdot (1, -i) \implies U(a, b) &= U(\alpha_{1} \cdot (1, i) + \alpha_{2} \cdot (1, -i)) \\
&= \alpha_{1} \cdot U(1, i) + \alpha_{2} \cdot U(1, -i) \\
&= \alpha_{1} \cdot (e^{i\theta}, ie^{i\theta}) + \alpha_{2} \cdot (e^{-i\theta}, -ie^{-i\theta}) \\
&= (\alpha_{1} e^{i\theta} + \alpha_{2} e^{-i\theta}, \alpha_{1} ie^{i\theta} - \alpha_{2} ie^{-i\theta})
\end{aligned}
$$
De la misma manera:
$$
(c, d) = \beta_{1} \cdot (1, i) + \beta_{2} \cdot (1, -i) \implies U(c, d) = (\beta_{1} e^{i\theta} + \beta_{2} e^{-i\theta}, \beta_{1} ie^{i\theta} - \beta_{2} ie^{-i\theta})
$$

De esta forma, podemos determinar $coord_{\mathcal{B}}(U(a, b))$ y $coord_{\mathcal{B}}(U(c, d))$:
$$
(e^{i\theta}, ie^{i\theta}) = e^{i\theta} \cdot (1, i)
$$
$$
(e^{-i\theta}, -ie^{-i\theta}) = e^{-i\theta} \cdot (1, -i)
$$
Entonces:
$$
\begin{aligned}
U(a, b) = \alpha_{1} e^{i\theta} \cdot (1, i) + \alpha_{2} e^{-i\theta} \cdot (1, -i) &\implies coord_{\mathcal{B}}(U(a, b)) = (\alpha_{1} e^{i\theta}, \alpha_{2} e^{-i\theta}) \\
U(c, d) = \beta_{1} e^{i\theta} \cdot (1, i) + \beta_{2} e^{-i\theta} \cdot (1, -i) &\implies coord_{\mathcal{B}}(U(a, b)) = (\beta_{1} e^{i\theta}, \beta_{2} e^{-i\theta})
\end{aligned}
$$

Ahora, sabemos que las coordenadas tienen que ser $(\cos \theta, \sin \theta)$ y $(-\sin \theta, \cos \theta)$ respectivamente:
$$
\begin{aligned}
coord_{\mathcal{B}}(U(a, b)) = (\alpha_{1} e^{i\theta}, \alpha_{2} e^{-i\theta}) = (\cos \theta, \sin \theta) &\implies \alpha_{1} e^{i\theta} = \cos \theta \land \alpha_{2} e^{-i\theta} = \sin \theta \\
coord_{\mathcal{B}}(U(c, d)) = (\beta_{1} e^{i\theta}, \beta_{2} e^{-i\theta}) = (-\sin \theta, \cos \theta) &\implies \beta_{1} e^{i\theta} = -\sin \theta \land \beta_{2} e^{-i\theta} = \cos \theta
\end{aligned}
$$

En definitiva, los coeficientes $\alpha_{1}, \alpha_{2}, \beta_{1}, \beta_{2}$ son (sabiendo que $e^{i\theta}, e^{-i\theta} \neq 0, \forall \theta \in \mathbb{R}$):
$$
\begin{aligned}
\alpha_{1} &= \frac{\cos \theta}{e^{i\theta}} = e^{-i\theta} \cos \theta \\
\alpha_{2} &= \frac{\sin \theta}{e^{-i\theta}} = e^{i\theta} \sin \theta \\
\beta_{1} &= -\frac{\sin \theta}{e^{i\theta}} = -e^{-i\theta} \sin \theta \\
\beta_{2} &= \frac{\cos \theta}{e^{-i\theta}} = e^{i\theta} \cos \theta
\end{aligned}
$$

Finalmente, podemos determinar $(a, b)$ y $(c, d)$:
$$
\begin{aligned}
(a, b) &= \alpha_{1} \cdot (1, i) + \alpha_{2} \cdot (1, -i) = e^{-i\theta} \cos \theta \cdot (1, i) + e^{i\theta} \sin \theta \cdot (1, -i) = (e^{-i\theta} \cos \theta + e^{i\theta} \sin \theta, ie^{-i\theta} \cos \theta - ie^{i\theta} \sin \theta) \\
(c, d) &= \beta_{1} \cdot (1, i) + \beta_{2} \cdot (1, -i) = -e^{-i\theta} \sin \theta \cdot (1, i) + e^{i\theta} \cos \theta \cdot (1, -i) = (-e^{-i\theta} \sin \theta + e^{i\theta} \cos \theta, -ie^{-i\theta} \sin \theta - ie^{i\theta} \cos \theta)
\end{aligned}
$$


En conclusión, la base $\mathcal{B}$ de $\mathbb{C}^{2}$ cuyas componentes son reales y además verifica
$$
_{\mathcal{B}}U_{\mathcal{B}} = \begin{pmatrix}
\cos \theta & -\sin \theta \\
\sin \theta & \cos \theta
\end{pmatrix}
$$
es
$$
\mathcal{B} = \{ (e^{-i\theta} \cos \theta + e^{i\theta} \sin \theta, ie^{-i\theta} \cos \theta - ie^{i\theta} \sin \theta), (-e^{-i\theta} \sin \theta + e^{i\theta} \cos \theta, -ie^{-i\theta} \sin \theta - ie^{i\theta} \cos \theta) \}
$$

INCORRECTO:
Corrección realizada en Gemini Notebook.

En su lugar, se consideran los vectores:
$$
\begin{aligned}
\frac{1}{2} \cdot ((1, i) + (1, -i)) &= \frac{1}{2} \cdot (2, 0) = (1, 0) \\
\frac{1}{2i} \cdot ((1, i) - (1, -i)) &= \frac{1}{2i} \cdot (0, 2i) = (0, 1)
\end{aligned}
$$
Ambos son combinaciones lineales de $(1, i)$ y $(1, -i)$, y tienen componentes reales.
Ahora, en base a la descomposición de dichos vectores, determinamos sus imágenes:
$$
\begin{aligned}
(1, 0) = \frac{1}{2} \cdot (1, i) + \frac{1}{2} \cdot (1, -i) \implies T(1, 0) &= \frac{1}{2} \cdot T(1, i) + \frac{1}{2} \cdot T(1, -i) \\
&= \frac{1}{2} \cdot (e^{i\theta}, ie^{i\theta}) + \frac{1}{2} \cdot (e^{-i\theta}, -ie^{-i\theta}) \\
&= \left( \frac{e^{i\theta} + e^{-i\theta}}{2}, \frac{ie^{i\theta} - ie^{-i\theta}}{2} \right)
\end{aligned}
$$

Y del mismo modo calculamos $T(0, 1)$.

Luego, aplicando la fórmula de Euler, hacemos aparecer $\cos \theta$ y $\sin \theta$:
$$
\begin{aligned}
e^{i\theta} &= \cos \theta + i \sin \theta \\
e^{-i\theta} &= \cos \theta - i \sin \theta
\end{aligned}
$$
Entonces:
$$
\begin{aligned}
\cos \theta &= \frac{e^{i\theta} + e^{-i\theta}}{2} \\
\sin \theta &= \frac{e^{i\theta} - e^{-i\theta}}{2i}
\end{aligned}
$$
Por ejemplo, en el caso anterior, tenemos:
$$
\left( \frac{e^{i\theta} + e^{-i\theta}}{2}, i^{2}\frac{e^{i\theta} - e^{-i\theta}}{2i} \right) = \left( \cos \theta, - \sin \theta \right)
$$
