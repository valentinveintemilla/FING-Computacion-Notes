# 1 - Representación de Riesz
## Ejercicio 1
Para encontrar representante de Riesz conociendo un funcional lineal seguiremos el siguiente procedimiento:
Encontrar una base ortonormal y en base a la definición de representante de Riesz determinada en la demostración del teorema, calcularlo:
$$
w = \overline{T(e_{1})} \cdot e_{1} + \overline{T(e_{2})} \cdot e_{2} + \dots + \overline{T(e_{n})} \cdot e_{n}, \text{ con } e_{i} \text{ elemento de una base ortonormal}
$$

### Parte 1
$$
T(x, y, z) = x + 2y - 3z
$$
Determinamos una base ortonormal:
$$
\mathcal{B}_{Og} = \{ w_{1}, w_{2}, w_{3} \}
$$
$$
w_{1} = (1, 0, 0)
$$
$$
\begin{align}
w_{2} &= (0, 1, 0) - \frac{\langle (0, 1, 0), (1, 0, 0) \rangle}{\langle (1, 0, 0), (1, 0, 0) \rangle} \cdot (1, 0, 0) \\
&= (0, 1, 0) - \cancel{ \frac{0}{1} \cdot (1, 0, 0) } \\
&= (0, 1, 0)
\end{align}
$$
$$
\begin{align}
w_{3} &= (0, 0, 1) - \frac{\langle (0, 0, 1), (0, 1, 0) \rangle}{\langle (0, 1, 0), (0, 1, 0) \rangle} \cdot (0, 1, 0) - \frac{\langle (0, 0, 1), (1, 0, 0) \rangle}{\langle (1, 0, 0), (1, 0, 0) \rangle} \cdot (1, 0, 0) \\
&= (0, 0, 1) - \cancel{ \frac{0}{1} \cdot (0, 1, 0) } - \cancel{ \frac{0}{1} \cdot (1, 0, 0) } \\
&= (0, 0, 1)
\end{align}
$$
$$
\implies \mathcal{B}_{Og} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}
$$
Aseguramos que sea ortonormal:
$$
\begin{align}
||(1, 0, 0)|| &= \sqrt{ 1 } = 1 \\
||(0, 1, 0)|| &= \sqrt{ 1 } = 1 \\
||(0, 0, 1)|| &= \sqrt{ \langle (0, 0, 1), (0, 0, 1) \rangle } = \sqrt{ 1 } = 1
\end{align}
$$
En conclusión, $\mathcal{B}_{Og}$ es ortonormal.

De esta manera, sea $w$ el representante de Riesz de $T$:
$$
\begin{align}
w &= \overline{T(1, 0, 0)} \cdot (1, 0, 0) + \overline{T(0, 1, 0)} \cdot (0, 1, 0) + \overline{T(0, 0, 1)} \cdot (0, 0, 1) \\
&= \overline{1} \cdot (1, 0, 0) + \overline{2} \cdot (0, 1, 0) + (\overline{-3}) \cdot (0, 0, 1) \\
&= (1, 0, 0) + (0, 2, 0) + (0, 0, -3) \\
&= (1, 2, -3)
\end{align}
$$

En conclusión, el representante de Riesz de $T$ es:
$$
w = (1, 2, -3)
$$
Como vemos, tiene sentido, ya que si consideramos un vector genérico $(x, y, z)$:
$$
T(x, y, z) = x + 2y - 3z = \langle (x, y, z), (1, 2, -3) \rangle, \forall (x, y, z) \in \mathbb{R}^{3}
$$

### Parte 2
$$
T(x, y, z) = ix + (2 + 3i)y + (1 - 2i)z
$$
Consideramos la misma base ortonormal determinada en la parte anterior:
$$
\mathcal{B}_{Og} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}
$$
Sea $w$ el representante de Riesz de $T$:
$$
\begin{align}
w &= \overline{T(1, 0, 0)} \cdot (1, 0, 0) + \overline{T(0, 1, 0)} \cdot (0, 1, 0) + \overline{T(0, 0, 1)} \cdot (0, 0, 1) \\
&= (-i) \cdot (1, 0, 0) + (2 - 3i) \cdot (0, 1, 0) + (1 + 2i) \cdot (0, 0, 1) \\
&= (-i, 0, 0) + (0, 2 - 3i, 0) + (0, 0, 1 + 2i) \\
&= (-i, 2 - 3i, 1 + 2i)
\end{align}
$$

En conclusión, el representante de Riesz de $T$ es:
$$
w = (-i, 2 - 3i, 1 + 2i)
$$

### Parte 3
$$
T(p) = p(\alpha)
$$
En este caso, consideraremos un $p$ genérico:
$$
p(x) = ax + b
$$
Determinamos una base ortonormal:
$$
\mathcal{B}_{Og} = \{ w_{1}, w_{2} \}
$$
$$
w_{1} = 1
$$
$$
\begin{align}
w_{2} &= x - \frac{\langle x, 1 \rangle}{\langle 1, 1 \rangle} \cdot 1 \\
&= x - \frac{\frac{1}{2}}{1} \cdot 1 \\
&= x - \frac{1}{2}
\end{align}
$$
$$
\implies \mathcal{B}_{Og} = \left\{  1, x - \frac{1}{2}  \right\}
$$
Aseguramos que sea ortonormal:
$$
\begin{align}
||1|| &= \sqrt{ 1 } = 1 \\
||x - \frac{1}{2}|| &= \sqrt{ \langle x - \frac{1}{2}, x - \frac{1}{2} \rangle } \\
&= \sqrt{ \int_{0}^{1} \left( x - \frac{1}{2} \right)^{2} dx } \\
&= \sqrt{ \int_{0}^{1} x^{2} - x + \frac{1}{4} dx } \\
&= \sqrt{ \int_{0}^{1} x^{2} dx - \int_{0}^{1} x dx + \frac{1}{4} \cdot \int_{0}^{1} 1 dx } \\
&= \sqrt{ \frac{1}{3} - \frac{1}{2} + \frac{1}{4} } \\
&= \sqrt{ \frac{1}{12} } \\
&= \frac{1}{\sqrt{ 12 }}
\end{align}
$$

Como vemos, $\mathcal{B}_{Og}$ no es ortonormal. Normalizamos la base:
$$
\begin{align}
\mathcal{B}_{On} &= \left\{  \frac{1}{||w_{1}||} \cdot w_{1}, \frac{1}{||w_{2}||} \cdot w_{2}  \right\} \\
&= \left\{  1, \sqrt{ 12 } \cdot \left( x - \frac{1}{2} \right)  \right\} \\
&= \left\{  1, \sqrt{ 12 }x - \sqrt{ 3 }  \right\}
\end{align}
$$

Procedemos a calcular $w$, el representante de Riesz de $T$:
$$
\begin{align}
w &= \overline{T(1)} \cdot 1 + \overline{T\left( \sqrt{ 12 }x - \sqrt{ 3 } \right)} \cdot \left( \sqrt{ 12 }x - \sqrt{ 3 } \right) \\
&= 1 \cdot 1 + \left( \sqrt{ 12 }\alpha - \sqrt{ 3 } \right) \cdot \left( \sqrt{ 12 }x - \sqrt{ 3 } \right) \\
&= 1 + 12\alpha x - 6\alpha - 6x + 3 \\
&= \left( 12\alpha - 6 \right)x - 6\alpha + 4
\end{align}
$$

En conclusión, el representante de Riesz de $T$ es:
$$
w = \left( 12\alpha - 6 \right)x - 6\alpha + 4
$$

### Parte 4
$$
T(p) = p(0) + p'(1)
$$
En este caso, consideraremos un $p$ genérico:
$$
p(x) = ax^{2} + bx + c
$$
Determinamos una base ortonormal:
$$
\mathcal{B}_{Og} = \{ w_{1}, w_{2}, w_{3} \}
$$
$$
w_{1} = 1
$$
$$
\begin{align}
w_{2} &= x - \frac{\langle x, 1 \rangle}{\langle 1, 1 \rangle} \cdot 1 \\
&= x - \frac{\frac{1}{2}}{1} \cdot 1 \\
&= x - \frac{1}{2}
\end{align}
$$
$$
\begin{align}
w_{3} &= x^{2} - \frac{\langle x^{2}, x - \frac{1}{2} \rangle}{\langle x - \frac{1}{2}, x - \frac{1}{2} \rangle} \cdot \left( x - \frac{1}{2} \right) - \frac{\langle x^{2}, 1 \rangle}{\langle 1, 1 \rangle} \cdot 1 \\
&= x^{2} - \frac{\frac{1}{12}}{\frac{1}{12}} \cdot \left( x - \frac{1}{2} \right) - \frac{\frac{1}{3}}{1} \cdot 1 \\
&= x^{2} - x + \frac{1}{6}
\end{align}
$$
$$
\implies \mathcal{B}_{Og} = \left\{  1, x - \frac{1}{2}, x^{2} - x + \frac{1}{6}  \right\}
$$
Aseguramos que sea ortonormal:
$$
\begin{align}
||1|| &= \sqrt{ 1 } = 1 \\
||x - \frac{1}{2}|| &= \sqrt{ \langle x - \frac{1}{2}, x - \frac{1}{2} \rangle } \\
&= \sqrt{ \int_{0}^{1} \left( x - \frac{1}{2} \right)^{2} dx } \\
&= \sqrt{ \int_{0}^{1} x^{2} - x + \frac{1}{4} dx } \\
&= \sqrt{ \int_{0}^{1} x^{2} dx - \int_{0}^{1} x dx + \frac{1}{4} \cdot \int_{0}^{1} 1 dx } \\
&= \sqrt{ \frac{1}{3} - \frac{1}{2} + \frac{1}{4} } \\
&= \sqrt{ \frac{1}{12} } \\
&= \frac{1}{\sqrt{ 12 }} \\
||x^{2} - x + \frac{1}{6}|| &= \sqrt{ \langle x^{2} - x + \frac{1}{6}, x^{2} - x + \frac{1}{6} \rangle } \\
&= \sqrt{ \int_{0}^{1} \left( x^{2} - x + \frac{1}{6} \right)^{2} dx } \\
&= \sqrt{ \int_{0}^{1} x^{4} - 2x^{3} + \frac{4}{3}x^{2} - \frac{1}{3}x + \frac{1}{36} dx } \\
&= \sqrt{ \int_{0}^{1} x^{4} dx - 2 \cdot \int_{0}^{1} x^{3} dx + \frac{4}{3} \cdot \int_{0}^{1} x^{2} dx - \frac{1}{3} \cdot \int_{0}^{1} x dx + \frac{1}{36} \cdot \int_{0}^{1} 1 dx } \\
&= \sqrt{ \frac{1}{5} - \frac{1}{2} + \frac{4}{9} - \frac{1}{6} + \frac{1}{36} } \\
&= \sqrt{ \frac{1}{180} } \\
&= \frac{1}{6\sqrt{ 5 }}
\end{align}
$$

Como vemos, $\mathcal{B}_{On}$ no es ortonormal. Normalizamos la base:
$$
\begin{align}
\mathcal{B}_{On} &= \left\{  \frac{1}{||w_{1}||} \cdot w_{1}, \frac{1}{||w_{2}||} \cdot w_{2}, \frac{1}{||w_{3}||} \cdot w_{3}  \right\} \\
&= \left\{  1, \sqrt{ 12 } \cdot \left( x - \frac{1}{2} \right), 6\sqrt{ 5 } \cdot \left( x^{2} - x + \frac{1}{6} \right)  \right\} \\
&= \left\{  1, \sqrt{ 12 }x - \sqrt{ 3 }, \sqrt{ 5 }(6x^{2} - 6x + 1)  \right\}
\end{align}
$$

Procedemos a calcular $w$, el representante de Riesz de $T$:
$$
\begin{align}
w &= \overline{T(1)} \cdot 1 + \overline{T\left( \sqrt{ 12 }x - \sqrt{ 3 } \right)} \cdot \left( \sqrt{ 12 }x - \sqrt{ 3 } \right) + \overline{T\left( \sqrt{ 5 }(6x^{2} - 6x + 1) \right)} \cdot \left( \sqrt{ 5 }(6x^{2} - 6x + 1) \right) \\
&= (1 + 0) \cdot 1 + \left( -\sqrt{ 3 } + \sqrt{ 12 } \right) \cdot \left( \sqrt{ 12 }x - \sqrt{ 3 } \right) + \left( \sqrt{ 5 } + 6\sqrt{ 5 } \right) \cdot \left( \sqrt{ 5 }(6x^{2} - 6x + 1) \right) \\
&= 1 - 6x + 3 + 12x - 6 + 30x^{2} - 30x + 5 + 180x^{2} - 180x + 36 \\
&= (30 + 180)x^{2} + (-6 + 12 - 30 - 180)x + (1 + 3 - 6 + 5 + 36) \\
&= 210x^{2} - 204x + 33
\end{align}
$$

En conclusión, el representante de Riesz de $T$ es:
$$
w = 210x^{2} - 204x + 33
$$

---
## Ejercicio 2
Para probar los enunciados, aprovecharemos las propiedades del producto interno, así como la definición de representante de Riesz de $T$:
$$
T(v) = \langle v, v_{0} \rangle, \forall v \in V
$$
### Parte 1
Para probar que $v_{0} \in (Ker(T))^{\perp}$, tenemos que probar que $v_{0} \perp v, \forall v \in Ker(T)$. Consideramos el producto interno $\langle v, v_{0} \rangle$:

Como $v_{0}$ es representante de Riesz de $T$, sabemos que $\langle v, v_{0} \rangle = T(v), \forall v \in V$. Como $Ker(T) \subset V$, entonces lo que $\langle v, v_{0} \rangle = T(v)$ también se cumple $\forall v \in Ker(T)$.

Sin embargo, $T(v) = 0, \forall v \in Ker(T)$, por lo que $\langle v, v_{0} \rangle = 0, \forall v \in Ker(T)$. De esta manera, $v_{0} \perp v, \forall v \in Ker(T)$, lo que prueba que $v_{0} \in (Ker(T))^{\perp}$.

### Parte 2
Para probar que $||v_{0}|| = \sqrt{ T(v_{0}) }$, consideramos el producto interno $\langle v_{0}, v_{0} \rangle$.

Sabemos que $\langle v, v_{0} \rangle = T(v), \forall v \in V$, entonces también se cumple para $v_{0}$ (ya que $v_{0} \in V$): 
$$
\langle v_{0}, v_{0} \rangle = T(v_{0})
$$

Si consideramos la norma inducida por el producto interno, tenemos que:
$$
||v_{0}||^{2} = \langle v_{0}, v_{0} \rangle \implies ||v_{0}|| = \sqrt{ \langle v_{0}, v_{0} \rangle }
$$

Entonces, considerando ambas igualdades:
$$
||v_{0}||^{2} = \langle v_{0}, v_{0} \rangle = T(v_{0}) \implies ||v_{0}|| = \sqrt{ \langle v_{0}, v_{0} \rangle } = \sqrt{ T(v_{0}) }
$$

En conclusión, probamos que:
$$
||v_{0}|| = \sqrt{ T(v_{0}) }
$$

### Parte 3
En la parte 1, determinamos que $u \in (Ker(T))^{\perp} \Longleftrightarrow \langle v, u \rangle = 0, \forall v \in Ker(T)$. Por propiedades del producto interno, sabemos que .

En este caso, aprovecharemos el teorema de las dimensiones:

Sabemos que $Ker(T) \oplus (Ker(T))^{\perp} = V \implies dim(Ker(T)) + dim((Ker(T))^{\perp}) = dim(V)$

Además, según el teorema de las dimensiones:
$$
dim(Ker(T)) + dim(\mathrm{Im}(T)) = dim(V)
$$
Como $\mathrm{Im}(T) \subset \mathbb{K}$ y $dim(\mathbb{K}) = 1$, entonces tenemos dos casos:
- $dim(\mathrm{Im}(T)) = 0 \implies \mathrm{Im}(T) = \{ \vec{0} \}$, pero no es posible, ya que $T$ es un funcional lineal no nulo.
- $dim(\mathrm{Im}(T)) = 1 \implies \mathrm{Im}(T) = \mathbb{K}$

Sabiendo que $dim(\mathrm{Im}(T)) = 1$:
$$
\implies dim(Ker(T)) + 1 = dim(V) \implies dim(Ker(T)) = dim(V) - 1
$$

Sustituyendo en la igualdad inicial:
$$
\begin{align}
dim(Ker(T)) + dim((Ker(T))^{\perp}) = V &\implies dim(V) - 1 + dim((Ker(T))^{\perp}) = dim(V) \\
&\implies dim((Ker(T))^{\perp}) = \cancel{ dim(V) } - (\cancel{ dim(V) } - 1) \\
&\implies dim((Ker(T))^{\perp}) = 1
\end{align}
$$

En conclusión:
$$
dim((Ker(T))^{\perp}) = 1
$$

### Parte 4
Consideramos $\{ e \}$ base ortonormal de $(Ker(T))^{\perp}$. Entonces, sabemos que $\forall v \in (Ker(T))^{\perp}, \exists \alpha \in \mathbb{K}$ tal que $v = \alpha e$. Además, como $\{ e \}$ es ortonormal, conocemos al coeficiente $\alpha$:
$$
\alpha = \langle v, e \rangle, \forall v \in (Ker(T))^{\perp}
$$

Como $v_{0} \in (Ker(T))^{\perp}$ (probado en parte 1), entonces $v_{0} = \langle v_{0}, e \rangle \cdot e$.

Entonces, considerando que $v_{0}$ es representante de Riesz de $T$ (lo que implica que $\langle v, v_{0} \rangle = T(v), \forall v \in V$), junto con las propiedades del producto interno (en este caso, que $\langle u, v \rangle = \overline{\langle v, u \rangle}, \forall u, v \in V$, desarrollamos la igualdad:
$$
v_{0} = \langle v_{0}, e \rangle \cdot e = \overline{\langle e, v_{0} \rangle} \cdot e = \overline{T(e)} \cdot e
$$

En conclusión:
$$
v_{0} = \overline{T(e)} \cdot e
$$

### Parte 5
Determinemos la expresión general:
$$
T(x, y, z) = x \cdot T(1, 0, 0) + y \cdot T(0, 1, 0) + z \cdot T(0, 0, 1) = 2x + y - z
$$

Hallamos una base de $Ker(T)$:
$$
(x, y, z) \in Ker(T) \Longleftrightarrow T(x, y, z) = 0 \Longleftrightarrow \begin{cases}
2x + y - z = 0 \implies z = 2x + y
\end{cases}
$$
$$
Ker(T) = \{ (x, y, 2x + y) : x, y \in \mathbb{K} \} = [\{ (1, 0, 2), (0, 1, 1) \}]
$$
De esta forma, consideramos la base $\{ (1, 0, 2), (0, 1, 1) \}$.

Sabemos por teoremas presentados que $(x', y', z') \in (Ker(T))^{\perp} \Longleftrightarrow (x', y', z') \perp (1, 0, 2) \land (x', y', z') \perp (0, 1, 1)$.

Consideramos el producto interno usual:
$$
\begin{align}
\langle (x', y', z'), (1, 0, 2) \rangle &= x' + 2z' = 0 \\
\langle (x', y', z'), (0, 1, 1) \rangle &= y' + z' = 0
\end{align}
$$

De esta manera, $(x', y', z') \in (Ker(T))^{\perp}$ sii
$$
\begin{cases}
x' + 2z' = 0 \implies x' = -2z' \\
y' + z' = 0 \implies y' = -z'
\end{cases}
$$
Entonces, podemos definir al espacio $(Ker(T))^{\perp}$:
$$
(Ker(T))^{\perp} = \{ (-2z', -z', z') : z' \in \mathbb{R} \} = [\{ (-2, -1, 1) \}]
$$

Ahora, procedemos a hallar una base ortonormal de $(Ker(T))^{\perp}$:
$$
\begin{align}
||(-2, -1, 1)|| &= \sqrt{ \langle (-2, -1, 1), (-2, -1, 1) \rangle } \\
&= \sqrt{ (-2)^{2} + (-1)^{2} + 1^{2} } \\
&= \sqrt{ 4 + 1 + 1^{2} } \\
&= \sqrt{ 6 }
\end{align}
$$
Normalizamos la base original:
$$
B_{On} = \left\{  \frac{1}{||(-2, -1, 1)||} \cdot (-2, -1, 1)  \right\} = \left\{  \frac{1}{\sqrt{ 6 }} \cdot (-2, -1, 1)  \right\} = \left\{  \left( -\frac{2}{\sqrt{ 6 }}, -\frac{1}{\sqrt{ 6 }}, \frac{1}{\sqrt{ 6 }} \right)  \right\}
$$

Finalmente, determinamos el representante de Riesz de $T$:
$$
\begin{align}
v_{0} &= \overline{T(e)} \cdot e \\
&= \overline{T\left( -\frac{2}{\sqrt{ 6 }}, -\frac{1}{\sqrt{ 6 }}, \frac{1}{\sqrt{ 6 }} \right)} \cdot \left( -\frac{2}{\sqrt{ 6 }}, -\frac{1}{\sqrt{ 6 }}, \frac{1}{\sqrt{ 6 }} \right) \\
&= \left( \overline{ -\frac{4}{\sqrt{ 6 }} - \frac{1}{\sqrt{ 6 }} - \frac{1}{\sqrt{ 6 }} } \right) \cdot \left( -\frac{2}{\sqrt{ 6 }}, -\frac{1}{\sqrt{ 6 }}, \frac{1}{\sqrt{ 6 }} \right) \\
&= \left( -\sqrt{ 6 } \right) \cdot \left( -\frac{2}{\sqrt{ 6 }}, -\frac{1}{\sqrt{ 6 }}, \frac{1}{\sqrt{ 6 }} \right) \\
&= \left( 2, 1, -1 \right)
\end{align}
$$

En conclusión, el representante de Riesz de $T$ es:
$$
v_{0} = \left( 2, 1, -1 \right)
$$

---
# 2 - Adjunta de una transformación lineal
## Ejercicio 3
En las demostraciones que prosiguen, consideraremos la definición de adjunta:
Sea $T : V \to W$ una transformación lineal, llamamos adjunta de $T$ a la transformación lineal $T^{*} : W \to V$ que verifica:
$$
\langle T(v), w \rangle_{W} = \langle v, T^{*}(w) \rangle_{V}, \forall v \in V, \forall w \in W
$$

### Parte 1
Sabemos que $T^{*}(w) \in V$, por lo que teniendo $\{ e_{1}, \dots, e_{n} \}$ base ortonormal de $V$, podemos expresar a $T^{*}(w)$ como combinación lineal de los vectores de la base provista, conociendo además los coeficientes de cada vector:
$$
T^{*}(w) = \langle T^{*}(w), e_{1} \rangle \cdot e_{1} + \dots + \langle T^{*}(w), e_{n} \rangle \cdot e_{n}, \forall w \in W
$$

Ahora, consideramos el coeficiente genérico $\langle T^{*}(w), e_{i} \rangle, i \in \{ 1, \dots, n \}$

Entonces, aplicando propiedades del producto interno:
$$
\langle T^{*}(w), e_{i} \rangle = \overline{\langle e_{i}, T^{*}(w) \rangle}
$$
Luego, considerando la definición de adjunta:
$$
\overline{\langle e_{i}, T^{*}(w) \rangle} = \overline{\langle T(e_{i}), w \rangle}
$$
Finalmente, volvemos a aplicar la propiedad del producto interno:
$$
\overline{\langle T(e_{i}), w \rangle} = \langle w, T(e_{i}) \rangle
$$

En conclusión:
$$
\begin{align}
T^{*}(w) &= \langle T^{*}(w), e_{1} \rangle \cdot e_{1} + \dots + \langle T^{*}(w), e_{n} \rangle \cdot e_{n} \\
&= \langle w, T(e_{i}) \rangle \cdot e_{1} + \dots + \langle w, T(e_{i}) \rangle \cdot e_{n}, \forall w \in W
\end{align}
$$

### Parte 2
Por definición, sabemos que
$$
\langle (T + S)(v), w \rangle = \langle v, (T + S)^{*}(w) \rangle, \forall v \in V, \forall w \in W
$$

Desarrollamos el producto interno de la definición de adjunta:
$$
\begin{align}
\langle (T + S)(v), w \rangle &= \langle T(v) + S(v), w \rangle \\
&= \langle T(v), w \rangle + \langle S(v), w \rangle \\
&= \langle v, T^{*}(w) \rangle + \langle v, S^{*}(w) \rangle \\
&= \langle v, T^{*}(w) + S^{*}(w) \rangle, \forall v \in V, \forall w \in W
\end{align}
$$
Entonces:
$$
\langle (T + S)(v), w \rangle = \langle v, (T + S)^{*}(w) \rangle = \langle v, T^{*}(w) + S^{*}(w) \rangle, \forall v \in V, \forall w \in W
$$

Por teorema, sabemos que la adjunta siempre existe en las condiciones establecidas, y además es única. Por lo tanto, como
$$
\langle v, (T + S)^{*}(w) \rangle = \langle v, T^{*}(w) + S^{*}(w) \rangle, \forall v \in V, \forall w \in W
$$
entonces, necesariamente $(T + S)^{*}(w) = T^{*}(w) + S^{*}(w), \forall w \in W$.

En conclusión:
$$
(T + S)^{*} = T^{*} + S^{*}
$$

### Parte 3
Por definición, sabemos que
$$
\langle (\alpha T)(v), w \rangle = \langle v, (\alpha T)^{*}(w) \rangle, \forall v \in V, \forall w \in W
$$

Desarrollamos el producto interno de la definición de adjunta:
$$
\begin{align}
\langle (\alpha T)(v), w \rangle &= \langle \alpha \cdot T(v), w \rangle \\
&= \alpha \cdot \langle T(v), w \rangle \\
&= \alpha \cdot \langle v, T^{*}(w) \rangle \\
&= \langle v, \overline{\alpha} \cdot T^{*}(w) \rangle, \forall v \in V, \forall w \in W
\end{align}
$$
Entonces:
$$
\langle (\alpha T)(v), w \rangle = \langle v, (\alpha T)^{*}(w) \rangle = \langle v, \overline{\alpha} \cdot T^{*}(w) \rangle, \forall v \in V, \forall w \in W
$$

Por las mismas razones mencionadas en la parte 2, determinamos que 
$$
(\alpha T)^{*}(w) = \overline{\alpha} \cdot T^{*}(w), \forall w \in W
$$

En conclusión:
$$
(\alpha T)^{*} = \overline{\alpha} \cdot T^{*}
$$

### Parte 4
Por definición, sabemos que
$$
\langle (T \circ R)(v), w \rangle = \langle v, (T \circ R)^{*}(w) \rangle, \forall v \in V, \forall w \in W
$$

Desarrollamos el producto interno de la definición de adjunta:
$$
\begin{align}
\langle (T \circ R)(v), w \rangle &= \langle T(R(v)), w \rangle \\
&= \langle R(v), T^{*}(w) \rangle \\
&= \langle v, R^{*}(T^{*}(w)) \rangle \\
&= \langle v, (R^{*} \circ T^{*})(w) \rangle, \forall v \in V, \forall w \in W
\end{align}
$$
Entonces:
$$
\langle (T \circ R)(v), w \rangle = \langle v, (T \circ R)^{*}(w) \rangle = \langle v, (R^{*} \circ T^{*})(w) \rangle, \forall v \in V, \forall w \in W
$$

Por las mismas razones mencionadas en la parte 2, determinamos que 
$$
(T \circ R)^{*}(w) = (R^{*} \circ T^{*})(w), \forall w \in W
$$

En conclusión:
$$
(T \circ R)^{*} = R^{*} \circ T^{*}
$$

### Parte 5
Por definición, sabemos que
$$
\langle T(v), w \rangle = \langle v, T^{*}(w) \rangle, \forall v \in V, \forall w \in W
$$

Desarrollamos el producto interno de la definición de adjunta:
$$
\begin{align}
\langle T(v), w \rangle &= \langle v, T^{*}(w) \rangle \\
&= \overline{\langle T^{*}(w), v \rangle} \\
&= \overline{\langle w, (T^{*})^{*}(v) \rangle} \\
&= \langle (T^{*})^{*}(v), w \rangle, \forall v \in V, \forall w \in W
\end{align}
$$
Entonces:
$$
\langle T(v), w \rangle = \langle v, T^{*}(w) \rangle = \langle (T^{*})^{*}(v), w \rangle, \forall v \in V, \forall w \in W
$$

Si fijamos un $w \in W$, podemos ver que
$$
\langle T(v), w \rangle = \langle (T^{*})^{*}(v), w \rangle, \forall v \in V
$$

Esto implica que
$$
T(v) = (T^{*})^{*}(v), \forall v \in V
$$

En conclusión:
$$
T = (T^{*})^{*}
$$

### Parte 6
$(\implies)$ $T$ es invertible, entonces podemos definir $T^{-1}$. Como dicha transformación lineal cumple con todas las condiciones establecidas en el teorema referente a las transformaciones lineales adjuntas, entonces podemos definir $(T^{-1})^{*}$. 


$$
\langle T^{-1}(v), w \rangle = \langle v, (T^{-1})^{*}(w) \rangle
$$


### Parte 7
$(\implies)$ $\lambda$ es valor propio de $T$, por lo que $T - \lambda Id$ no es invertible. Entonces, considerando lo probado en la parte 6, tenemos que $(T - \lambda Id)^{*}$ no es invertible.

Desarrollamos aplicando lo probado en las partes 1 y 3:
$$
(T - \lambda Id)^{*} = T^{*} - (\lambda Id)^{*} = T^{*} - \overline{\lambda} Id
$$

En conclusión, como $T^{*} - \overline{\lambda} Id$ no es invertible, probamos que $\overline{\lambda}$ es valor propio de $T^{*}$


$(\impliedby)$ $\overline{\lambda}$ es valor propio de $T^{*}$. De esta forma, aprovechamos la implicación directa recién probada, y podemos decir que se cumple que $\overline{\overline{\lambda}} = \lambda$ es valor propio de $(T^{*})^{*}$.

Como probamos en la parte 5, $(T^{*})^{*} = T$.

En conclusión $\lambda$ es valor propio de $T$.

### Parte 8
$$
Ker(T^{*}) = \{ w \in W : T^{*}(w) = \vec{0}_{V} \}
$$
$$
(\mathrm{Im}(T))^{\perp} = \{ w \in W : T(v) = w, v \in V \}^{\perp} = \{ w \in W : \langle T(v), w \rangle = 0, \forall v \in V \}
$$

Desarrollamos el producto interno:
$$
w \in (\mathrm{Im}(T))^{\perp} \Longleftrightarrow \langle T(v), w \rangle = 0 = \langle v, T^{*}(w) \rangle, \forall v \in V
$$
$$
w \in Ker(T^{*}) \Longleftrightarrow T^{*}(w) = \vec{0}_{V} \implies \langle v, T^{*}(w) \rangle = 0 = \langle T(v), w \rangle, \forall v \in V
$$
Como vemos, $Ker(T^{*}) \subset (\mathrm{Im}(T))^{\perp}$, ya que si $T^{*}(w) = \vec{0}_{V} \implies \langle v, T^{*}(w) \rangle = 0 = \langle T(v), w \rangle, \forall v \in V$.

Resta probar que si $\langle T(v), w \rangle = 0 = \langle v, T^{*}(w) \rangle, \forall v \in V \implies T^{*}(w) = \vec{0}_{V}$
Si $\langle v, T^{*}(w) \rangle = 0, \forall v \in V$, entonces también se cumple para $v = T^{*}(w)$:
$$
\langle T^{*}(w), T^{*}(w) \rangle = 0
$$
Por propiedades del producto interno, sabemos que $\langle v, v \rangle = 0 \Longleftrightarrow v = \vec{0}$. Entonces:
$$
T^{*}(w) = \vec{0}_{V}
$$

Esto prueba que $(\mathrm{Im}(T))^{\perp} \subset Ker(T^{*})$, ya que si $\langle T(v), w \rangle = 0 = \langle v, T^{*}(w) \rangle, \forall v \in V \implies T^{*}(w) = \vec{0}_{V}$.

En conclusión, como $Ker(T^{*}) \subset (\mathrm{Im}(T))^{\perp}$ y $(\mathrm{Im}(T))^{\perp} \subset Ker(T^{*})$, determinamos que
$$
Ker(T^{*}) = (\mathrm{Im}(T))^{\perp}
$$

### Parte 9
$$
\mathrm{Im}(T^{*}) = \{ v \in V : T^{*}(w) = v, w \in W \}
$$
$$
(Ker(T))^{\perp} = \{ v \in V : T(v) = \vec{0}_{W} \}^{\perp} = \{ v \in V : \langle v', v \rangle = 0, \forall v' \in V \text{ tal que } T(v') = \vec{0}_{W} \}
$$

Probemos que $\mathrm{Im}(T^{*}) \subset (Ker(T))^{\perp}$:
Sea $v \in \mathrm{Im}(T^{*})$, entonces $v = T^{*}(w)$, para algún $w \in W$. Queremos ver que $v \in (Ker(T))^{\perp}$:
Para probar esto, tenemos que verificar que $\langle v', v \rangle = 0, \forall v' \in V$ tal que $T(v') = \vec{0}_{W}$.

Sustituimos $v$ por $T^{*}(w)$ en el producto interno:
$$
\langle v', v \rangle = \langle v', T^{*}(w) \rangle = \langle T(v'), w \rangle = 0, \forall v' \in V \text{ tal que } T(v') = \vec{0}_{W}
$$
ya que $T(v') = \vec{0}_{W}$ y es bien sabido que si $u = \vec{0}$ o $v = \vec{0}$, entonces $\langle (u, v) \rangle = 0$.

De esta forma, probamos que $\mathrm{Im}(T^{*}) \subset (Ker(T))^{\perp}$, ya que la condición $\langle v', v \rangle = 0, \forall v' \in V$ tal que $T(v') = \vec{0}_{W}$ es cumplida $\forall v \in \mathrm{Im}(T^{*})$.

Ahora, probemos la segunda inclusión $(Ker(T))^{\perp} \subset \mathrm{Im}(T^{*})$:
Sea $v \in (Ker(T))^{\perp}$, entonces $\langle v', v \rangle = 0, \forall v' \in V$ tal que $T(v') = \vec{0}_{W}$. Queremos ver que $v \in \mathrm{Im}(T^{*})$:
Para esto, tenemos que comprobar que $\exists w \in W$ tal que $T^{*}(w) = v$.

NO SUPE SEGUIR.

Otra forma de hacerlo es verificando que $dim((Ker(T))^{\perp}) = dim(\mathrm{Im}(T^{*}))$:
$$
\begin{align}
&dim((Ker(T))^{\perp}) + dim(Ker(T)) = dim(V) \\
&\implies dim((Ker(T))^{\perp}) = dim(V) - dim(Ker(T)) = \cancel{ dim(Ker(T)) } + dim(\mathrm{Im}(T)) - \cancel{ dim(Ker(T)) } \\
&\implies dim((Ker(T))^{\perp}) = dim(\mathrm{Im}(T))
\end{align}
$$
Aún no tenemos las herramientas para continuar.

### Parte 10
$$
Ker(T^{*}T) = \{ v \in V : T^{*}T(v) = \vec{0} \}
$$
$$
Ker(T) = \{ v \in V : T(v) = \vec{0} \}
$$
Probamos $Ker(T^{*}T) \subset Ker(T)$:
Por definición, sabemos que $v \in Ker(T^{*}T)$ si $T^{*}T(v) = \vec{0}$. Podemos expresarlo como un producto interno:
$$
\langle T^{*}T(v), v \rangle = \langle \vec{0}, v \rangle = 0
$$
Aplicando propiedades de la adjunta:
$$
\langle T^{*}T(v), v \rangle = \langle T(v), T(v) \rangle = 0
$$
Sabiendo que $\langle v, v \rangle = 0 \Longleftrightarrow v = \vec{0}$, comprobamos que $T(v) = \vec{0}$.

Entonces, verificamos que $v \in Ker(T^{*}T) \implies v \in Ker(T)$.

Probamos $Ker(T) \subset Ker(T^{*}T)$:
Por definición, sabemos que $v \in Ker(T)$ si $T(v) = \vec{0}$. Aplicamos $T^{*}$ a ambos lados de la igualdad:
$$
T^{*}T(v) = T^{*}(\vec{0})
$$
Como se trata de una transformación lineal, sabemos que $T^{*}(\vec{0}) = \vec{0}$.

De esta manera, $T^{*}T(v) = \vec{0}$, lo que prueba que $v \in Ker(T) \implies v \in Ker(T^{*}T)$.

En conclusión, como comprobamos la doble inclusión, probamos que
$$
Ker(T^{*}T) = Ker(T)
$$

### Parte 11
Desarrollamos el teorema de las dimensiones:
$$
dim(\mathrm{Im}(T^{*}T)) + dim(Ker(T^{*}T)) = dim(V)
$$
$$
dim(\mathrm{Im}(T)) + dim(Ker(T)) = dim(V)
$$
Sustituyendo $dim(V)$ por $dim(\mathrm{Im}(T)) + dim(Ker(T))$ en la primer igualdad:
$$
dim(\mathrm{Im}(T^{*}T)) + dim(Ker(T^{*}T)) = dim(\mathrm{Im}(T)) + dim(Ker(T))
$$
Anteriormente, probamos que $Ker(T^{*}T) = Ker(T)$, por lo tanto $dim(Ker(T^{*}T)) = dim(Ker(T))$:
$$
dim(\mathrm{Im}(T^{*}T)) = dim(\mathrm{Im}(T)) + \cancel{ dim(Ker(T)) } - \cancel{ dim(Ker(T^{*}T)) } = dim(\mathrm{Im}(T))
$$

En conclusión, probamos que
$$
dim(\mathrm{Im}(T^{*}T)) = dim(\mathrm{Im}(T))
$$

---
## Ejercicio 4
### Parte 1
#### Parte a
Básicamente, tenemos que encontrar el producto interno de $\mathbb{R}^{2}$ que verifica
$$
\langle \left( \frac{1}{4}, 0 \right), \left( 0, \frac{1}{2} \right) \rangle = 0
$$
$$
\langle \left( \frac{1}{4}, 0 \right), \left( \frac{1}{4}, 0 \right) \rangle = 1
$$
$$
\langle \left( 0, \frac{1}{2} \right), \left( 0, \frac{1}{2} \right) \rangle = 1
$$

Si $\{ \left( \frac{1}{4}, 0 \right), \left( 0, \frac{1}{2} \right) \}$ es base ortonormal, entonces consideremos $(x, y) \in \mathbb{R}^{2}$ genérico:
$$
(x, y) = \langle (x, y), \left( \frac{1}{4}, 0 \right) \rangle \cdot \left( \frac{1}{4}, 0 \right) + \langle (x, y), \left( 0, \frac{1}{2} \right) \rangle \cdot \left( 0, \frac{1}{2} \right)
$$
$$
\implies \begin{cases}
\frac{1}{4} \cdot \langle (x, y), \left( \frac{1}{4}, 0 \right) \rangle = x \\
\frac{1}{2} \cdot \langle (x, y), \left( 0, \frac{1}{2} \right) \rangle = y
\end{cases}
$$
$$
\begin{align}
\langle (x, y), \left( \frac{1}{4}, 0 \right) \rangle &= 4x \\
\langle (x, y), \frac{1}{4} \cdot \left( 1, 0 \right) \rangle &= 4x \\
\frac{1}{4} \cdot \langle (x, y), \left( 1, 0 \right) \rangle &= 4x \\
\langle (x, y), \left( 1, 0 \right) \rangle &= 16x \\
\implies \langle (x, y), \left( x', 0 \right) \rangle &= \langle (x, y), x' \cdot \left( 1, 0 \right) \rangle \\
&= x' \cdot \langle (x, y), \left( 1, 0 \right) \rangle \\
&= 16xx'
\end{align}
$$
$$
\begin{align}
\langle (x, y), \left( 0, \frac{1}{2} \right) \rangle &= 2y \\
\langle (x, y), \frac{1}{2} \cdot \left( 0, 1 \right) \rangle &= 2y \\
\frac{1}{2} \cdot \langle (x, y), \left( 0, 1 \right) \rangle &= 2y \\
\langle (x, y), \left( 0, 1 \right) \rangle &= 4y \\
\implies \langle (x, y), \left( 0, y' \right) \rangle &= \langle (x, y), y' \cdot \left( 0, 1 \right) \rangle \\
&= y' \cdot \langle (x, y), \left( 0, 1 \right) \rangle \\
&= 4yy'
\end{align}
$$
Entonces:
$$
\begin{align}
\langle (x, y), (x', y') \rangle &= \langle (x, y), (x', 0) + (0, y') \rangle \\
&= \langle (x, y), (x', 0) \rangle + \langle (x, y), (0, y') \rangle \\
&= 16xx' + 4yy'
\end{align}
$$

Verificamos:
$$
\langle \left( \frac{1}{4}, 0 \right), \left( 0, \frac{1}{2} \right) \rangle = 16 \cdot \frac{1}{4} \cdot 0 + 4 \cdot 0 \cdot \frac{1}{2} = 0 + 0 = 0
$$
$$
\begin{align}
\langle \left( \frac{1}{4}, 0 \right), \left( \frac{1}{4}, 0 \right) \rangle &= 16 \cdot \frac{1}{4} \cdot \frac{1}{4} \cdot 16 \cdot \frac{1}{16} = 1 \\
\langle \left( 0, \frac{1}{2} \right), \left( 0, \frac{1}{2} \right) \rangle &= 4 \cdot \frac{1}{2} \cdot \frac{1}{2} = 4 \cdot \frac{1}{4} = 1
\end{align}
$$

En conclusión, el producto interno de $\mathbb{R}^{2}$ para el cual $\{ \left( \frac{1}{4}, 0 \right), \left( 0, \frac{1}{2} \right) \}$ es una base ortonormal es:
$$
\langle (x, y), (x', y') \rangle = 16xx' + 4yy'
$$

#### Parte b
Tenemos que encontrar el producto interno de $\mathbb{R}^{3}$ que verifica
$$
\langle (1, 0, 0), (1, 1, 0) \rangle = \langle (1, 0, 0), (1, 1, 1) \rangle = \langle (1, 1, 0), (1, 1, 1) \rangle = 0
$$
$$
\langle (1, 0, 0), (1, 0, 0) \rangle = 1
$$
$$
\langle (1, 1, 0), (1, 1, 0) \rangle = 1
$$
$$
\langle (1, 1, 1), (1, 1, 1) \rangle = 1
$$

Si $\{ (1, 0, 0), (1, 1, 0), (1, 1, 1) \}$ es base ortonormal, entonces consideremos $(x, y, z) \in \mathbb{R}^{3}$ genérico:
$$
(x, y, z) = \langle (x, y, z), (1, 0, 0) \rangle \cdot (1, 0, 0) + \langle (x, y, z), (1, 1, 0) \rangle \cdot (1, 1, 0) + \langle (x, y, z), (1, 1, 1) \rangle \cdot (1, 1, 1)
$$
$$
\implies \begin{cases}
\langle (x, y, z), (1, 0, 0) \rangle + \langle (x, y, z), (1, 1, 0) \rangle + \langle (x, y, z), (1, 1, 1) \rangle = x \\
\langle (x, y, z), (1, 1, 0) \rangle + \langle (x, y, z), (1, 1, 1) \rangle = y \\
\langle (x, y, z), (1, 1, 1) \rangle = z
\end{cases}
$$
$$
\langle (x, y, z), (1, 1, 0) \rangle + z = y \implies \langle (x, y, z), (1, 1, 0) \rangle = y - z
$$
$$
\langle (x, y, z), (1, 0, 0) \rangle + y - \cancel{ z } + \cancel{ z } = x \implies \langle (x, y, z), (1, 0, 0) \rangle = x - y
$$

De esta manera:
$$
\begin{align}
\langle (x, y, z), (0, 0, 1) \rangle &= \langle (x, y, z), (1, 1, 1) - (1, 1, 0) \rangle \\
&= \langle (x, y, z), (1, 1, 1) \rangle - \langle (x, y, z), (1, 1, 0) \rangle \\
&= z - (y - z) \\
&= -y + 2z \\
\implies \langle (x, y, z), (0, 0, z') \rangle &= \langle (x, y, z), z'(0, 0, 1) \rangle \\
&= z' \cdot \langle (x, y, z), (0, 0, 1) \rangle \\
&= (-y + 2z)z'
\end{align}
$$
$$
\begin{align}
\langle (x, y, z), (0, 1, 0) \rangle &= \langle (x, y, z), (1, 1, 0) - (1, 0, 0) \rangle \\
&= \langle (x, y, z), (1, 1, 0) \rangle - \langle (x, y, z), (1, 0, 0) \rangle \\
&= y - z - (x - y) \\
&= -x + 2y - z \\
\implies \langle (x, y, z), (0, y', 0) \rangle &= \langle (x, y, z), y'(0, 1, 0) \rangle \\
&= y' \cdot \langle (x, y, z), (0, 1, 0) \rangle \\
&= (-x + 2y - z)y'
\end{align}
$$
$$
\begin{align}
\langle (x, y, z), (1, 0, 0) \rangle &= x - y \\
\implies \langle (x, y, z), (x', 0, 0) \rangle &= \langle (x, y, z), x'(1, 0, 0) \rangle \\
&= x' \cdot \langle (x, y, z), (1, 0, 0) \rangle \\
&= (x - y)x'
\end{align}
$$
Entonces:
$$
\begin{align}
\langle (x, y, z), (x', y', z') \rangle &= \langle (x, y, z), (x', 0, 0) + (0, y', 0) + (0, 0, z') \rangle \\
&= \langle (x, y, z), (x', 0, 0) \rangle + \langle (x, y, z), (0, y', 0) \rangle + \langle (x, y, z), (0, 0, z') \rangle \\
&= (x - y)x' + (-x + 2y - z)y' + (-y + 2z)z'
\end{align}
$$

Verificamos:
$$
\begin{align}
\langle (1, 0, 0), (1, 1, 0) \rangle &= 1 \cdot 1 + (-1) \cdot 1 = 1 - 1 = 0 \\
\langle (1, 0, 0), (1, 1, 1) \rangle &= 1 \cdot 1 + (-1) \cdot 1 + 0 \cdot 1 = 1 - 1 + 0 = 0 \\
\langle (1, 1, 0), (1, 1, 1) \rangle &= 0 \cdot 1 + 1 \cdot 1 + (-1) \cdot 1 = 0 + 1 - 1 = 0
\end{align}
$$
$$
\begin{align}
\langle (1, 0, 0), (1, 0, 0) \rangle &= 1 \cdot 1 = 1 \\
\langle (1, 1, 0), (1, 1, 0) \rangle &= 0 \cdot 1 + 1 \cdot 1 = 0 + 1 = 1 \\
\langle (1, 1, 1), (1, 1, 1) \rangle &= 0 \cdot 1 + 0 \cdot 1 + 1 \cdot 1 = 0 + 0 + 1 = 1
\end{align}
$$

En conclusión, el producto interno de $\mathbb{R}^{3}$ para el cual $\{ (1, 0, 0), (1, 1, 0), (1, 1, 1) \}$ es una base ortonormal es:
$$
\langle (x, y, z), (x', y', z') \rangle = (x - y)x' + (-x + 2y - z)y' + (-y + 2z)z'
$$

### Parte 2
En este caso, el procedimiento será el siguiente:
Determinar $T^{*}(v)$, siendo $v$ un vector genérico de $V$. Para esto puede ser útil considerar una base (quizás la canónica) de $V$, determinar la imagen adjunta de cada elemento y luego unir todos los resultados para llegar a $T^{*}(v)$.

#### Parte a
Consideramos las bases ortonormales $\{ (1, 0), (0, 1) \}$ y $\{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$:

- Determinamos $T^{*}(1, 0, 0)$
$$
\langle T(x, y), (1, 0, 0) \rangle = \langle (x + 3y, 3x + y, x + y), (1, 0, 0) \rangle = x + 3y = \langle (x, y), (1, 3) \rangle
$$
Además:
$$
\langle T(x, y), (1, 0, 0) \rangle = \langle (x, y), T^{*}(1, 0, 0) \rangle
$$
Entonces:
$$
\langle (x, y), T^{*}(1, 0, 0) \rangle = \langle (x, y), (1, 3) \rangle \implies T^{*}(1, 0, 0) = (1, 3)
$$

- Determinamos $T^{*}(0, 1, 0)$
$$
\langle T(x, y), (0, 1, 0) \rangle = \langle (x + 3y, 3x + y, x + y), (0, 1, 0) \rangle = 3x + y = \langle (x, y), (3, 1) \rangle
$$
Además:
$$
\langle T(x, y), (0, 1, 0) \rangle = \langle (x, y), T^{*}(0, 1, 0) \rangle
$$
Entonces:
$$
\langle (x, y), T^{*}(0, 1, 0) \rangle = \langle (x, y), (3, 1) \rangle \implies T^{*}(0, 1, 0) = (3, 1)
$$

- Determinamos $T^{*}(0, 0, 1)$
$$
\langle T(x, y), (0, 0, 1) \rangle = \langle (x + 3y, 3x + y, x + y), (0, 0, 1) \rangle = x + y = \langle (x, y), (1, 1) \rangle
$$
Además:
$$
\langle T(x, y), (0, 0, 1) \rangle = \langle (x, y), T^{*}(0, 0, 1) \rangle
$$
Entonces:
$$
\langle (x, y), T^{*}(0, 0, 1) \rangle = \langle (x, y), (1, 1) \rangle \implies T^{*}(0, 0, 1) = (1, 1)
$$

Procedemos a expresar $T^{*}(x, y, z)$ como combinación de los vectores encontrados:
$$
\begin{align}
T^{*}(x, y, z) &= x \cdot T(1, 0, 0) + y \cdot T(0, 1, 0) + z \cdot T(0, 0, 1) \\
&= x \cdot (1, 3) + y \cdot (3, 1) + z \cdot (1, 1) \\
&= (x + 3y + z, 3x + y + z)
\end{align}
$$

En conclusión:
$$
T^{*}(x, y, z) = (x + 3y + z, 3x + y + z)
$$

#### Parte b
Consideramos las bases ortonormales $\{ (1, 0), (0, 1) \}$ y $\{ (1, 0, 0), (1, 1, 0), (1, 1, 1) \}$:

- Determinamos $T^{*}(1, 0, 0)$
$$
\langle T(x, y), (1, 0, 0) \rangle = \langle (x + 3y, 3x + y, x + y), (1, 0, 0) \rangle = x + 3y - 3x - y = -2x + 2y = \langle (x, y), (-2, 2) \rangle
$$
Además:
$$
\langle T(x, y), (1, 0, 0) \rangle = \langle (x, y), T^{*}(1, 0, 0) \rangle
$$
Entonces:
$$
\langle (x, y), T^{*}(1, 0, 0) \rangle = \langle (x, y), (-2, 2) \rangle \implies T^{*}(1, 0, 0) = (-2, 2)
$$

- Determinamos $T^{*}(0, 1, 0)$
$$
\langle T(x, y), (0, 1, 0) \rangle = \langle (x + 3y, 3x + y, x + y), (0, 1, 0) \rangle = -x - 3y + 6x + 2y - x - y = 4x - 2y = \langle (x, y), (4, -2) \rangle
$$
Además:
$$
\langle T(x, y), (0, 1, 0) \rangle = \langle (x, y), T^{*}(0, 1, 0) \rangle
$$
Entonces:
$$
\langle (x, y), T^{*}(0, 1, 0) \rangle = \langle (x, y), (4, -2) \rangle \implies T^{*}(0, 1, 0) = (4, -2)
$$

- Determinamos $T^{*}(0, 0, 1)$
$$
\langle T(x, y), (0, 0, 1) \rangle = \langle (x + 3y, 3x + y, x + y), (0, 0, 1) \rangle = -3x - y + 2x + 2y = -x + y = \langle (x, y), (-1, 1) \rangle
$$
Además:
$$
\langle T(x, y), (0, 0, 1) \rangle = \langle (x, y), T^{*}(0, 0, 1) \rangle
$$
Entonces:
$$
\langle (x, y), T^{*}(0, 0, 1) \rangle = \langle (x, y), (-1, 1) \rangle \implies T^{*}(0, 0, 1) = (-1, 1)
$$

Procedemos a expresar $T^{*}(x, y, z)$ como combinación de los vectores encontrados:
$$
\begin{align}
T^{*}(x, y, z) &= x \cdot T(1, 0, 0) + y \cdot T(0, 1, 0) + z \cdot T(0, 0, 1) \\
&= x \cdot (-2, 2) + y \cdot (4, -2) + z \cdot (-1, 1) \\
&= (-2x + 4y - z, 2x - 2y + z)
\end{align}
$$

En conclusión:
$$
T^{*}(x, y, z) = (-2x + 4y - z, 2x - 2y + z)
$$


#### Parte c
Consideramos las bases ortonormales $\{ \left( \frac{1}{4}, 0 \right), \left( 0, \frac{1}{2} \right) \}$ y $\{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$:

- Determinamos $T^{*}(1, 0, 0)$
$$
\langle T(x, y), (1, 0, 0) \rangle = \langle (x + 3y, 3x + y, x + y), (1, 0, 0) \rangle = x + 3y = \langle (x, y), \left( \frac{1}{16}, \frac{3}{4} \right) \rangle
$$
Además:
$$
\langle T(x, y), (1, 0, 0) \rangle = \langle (x, y), T^{*}(1, 0, 0) \rangle
$$
Entonces:
$$
\langle (x, y), T^{*}(1, 0, 0) \rangle = \langle (x, y), \left( \frac{1}{16}, \frac{3}{4} \right) \rangle \implies T^{*}(1, 0, 0) = \left( \frac{1}{16}, \frac{3}{4} \right)
$$

- Determinamos $T^{*}(0, 1, 0)$
$$
\langle T(x, y), (0, 1, 0) \rangle = \langle (x + 3y, 3x + y, x + y), (0, 1, 0) \rangle = 3x + y = \langle (x, y), \left( \frac{3}{16}, \frac{1}{4} \right) \rangle
$$
Además:
$$
\langle T(x, y), (0, 1, 0) \rangle = \langle (x, y), T^{*}(0, 1, 0) \rangle
$$
Entonces:
$$
\langle (x, y), T^{*}(0, 1, 0) \rangle = \langle (x, y), \left( \frac{3}{16}, \frac{1}{4} \right) \rangle \implies T^{*}(0, 1, 0) = \left( \frac{3}{16}, \frac{1}{4} \right)
$$

- Determinamos $T^{*}(0, 0, 1)$
$$
\langle T(x, y), (0, 0, 1) \rangle = \langle (x + 3y, 3x + y, x + y), (0, 0, 1) \rangle = x + y = \langle (x, y), \left( \frac{1}{16}, \frac{1}{4} \right) \rangle
$$
Además:
$$
\langle T(x, y), (0, 0, 1) \rangle = \langle (x, y), T^{*}(0, 0, 1) \rangle
$$
Entonces:
$$
\langle (x, y), T^{*}(0, 0, 1) \rangle = \langle (x, y), \left( \frac{1}{16}, \frac{1}{4} \right) \rangle \implies T^{*}(0, 0, 1) = \left( \frac{1}{16}, \frac{1}{4} \right)
$$

Procedemos a expresar $T^{*}(x, y, z)$ como combinación de los vectores encontrados:
$$
\begin{align}
T^{*}(x, y, z) &= x \cdot T(1, 0, 0) + y \cdot T(0, 1, 0) + z \cdot T(0, 0, 1) \\
&= x \cdot \left( \frac{1}{16}, \frac{3}{4} \right) + y \cdot \left( \frac{3}{16}, \frac{1}{4} \right) + z \cdot \left( \frac{1}{16}, \frac{1}{4} \right) \\
&= \left( \frac{1}{16}x + \frac{3}{16}y + \frac{1}{16}z, \frac{3}{4}x + \frac{1}{4}y + \frac{1}{4}z \right)
\end{align}
$$

En conclusión:
$$
T^{*}(x, y, z) = \left( \frac{1}{16}x + \frac{3}{16}y + \frac{1}{16}z, \frac{3}{4}x + \frac{1}{4}y + \frac{1}{4}z \right)
$$



#### Parte d
Consideramos las bases ortonormales $\{ \left( \frac{1}{4}, 0 \right), \left( 0, \frac{1}{2} \right) \}$ y $\{ (1, 0, 0), (1, 1, 0), (1, 1, 1) \}$:

- Determinamos $T^{*}(1, 0, 0)$
$$
\langle T(x, y), (1, 0, 0) \rangle = \langle (x + 3y, 3x + y, x + y), (1, 0, 0) \rangle = x + 3y - 3x - y = -2x + 2y = \langle (x, y), \left( -\frac{1}{8}, \frac{1}{2} \right) \rangle
$$
Además:
$$
\langle T(x, y), (1, 0, 0) \rangle = \langle (x, y), T^{*}(1, 0, 0) \rangle
$$
Entonces:
$$
\langle (x, y), T^{*}(1, 0, 0) \rangle = \langle (x, y), \left( -\frac{1}{8}, \frac{1}{2} \right) \rangle \implies T^{*}(1, 0, 0) = \left( -\frac{1}{8}, \frac{1}{2} \right)
$$

- Determinamos $T^{*}(0, 1, 0)$
$$
\langle T(x, y), (0, 1, 0) \rangle = \langle (x + 3y, 3x + y, x + y), (0, 1, 0) \rangle = -x - 3y + 6x + 2y - x - y = 4x - 2y = \langle (x, y), \left( \frac{1}{4}, -\frac{1}{2} \right) \rangle
$$
Además:
$$
\langle T(x, y), (0, 1, 0) \rangle = \langle (x, y), T^{*}(0, 1, 0) \rangle
$$
Entonces:
$$
\langle (x, y), T^{*}(0, 1, 0) \rangle = \langle (x, y), \left( \frac{1}{4}, -\frac{1}{2} \right) \rangle \implies T^{*}(0, 1, 0) = \left( \frac{1}{4}, -\frac{1}{2} \right)
$$

- Determinamos $T^{*}(0, 0, 1)$
$$
\langle T(x, y), (0, 0, 1) \rangle = \langle (x + 3y, 3x + y, x + y), (0, 0, 1) \rangle = -3x - y + 2x + 2y = -x + y = \langle (x, y), \left( -\frac{1}{16}, \frac{1}{4} \right) \rangle
$$
Además:
$$
\langle T(x, y), (0, 0, 1) \rangle = \langle (x, y), T^{*}(0, 0, 1) \rangle
$$
Entonces:
$$
\langle (x, y), T^{*}(0, 0, 1) \rangle = \langle (x, y), \left( -\frac{1}{16}, \frac{1}{4} \right) \rangle \implies T^{*}(0, 0, 1) = \left( -\frac{1}{16}, \frac{1}{4} \right)
$$

Procedemos a expresar $T^{*}(x, y, z)$ como combinación de los vectores encontrados:
$$
\begin{align}
T^{*}(x, y, z) &= x \cdot T(1, 0, 0) + y \cdot T(0, 1, 0) + z \cdot T(0, 0, 1) \\
&= x \cdot \left( -\frac{1}{8}, \frac{1}{2} \right) + y \cdot \left( \frac{1}{4}, -\frac{1}{2} \right) + z \cdot \left( -\frac{1}{16}, \frac{1}{4} \right) \\
&= \left( -\frac{1}{8}x + \frac{1}{4}y - \frac{1}{16}z, \frac{1}{2}x - \frac{1}{2}y + \frac{1}{4}z \right)
\end{align}
$$

En conclusión:
$$
T^{*}(x, y, z) = \left( -\frac{1}{8}x + \frac{1}{4}y - \frac{1}{16}z, \frac{1}{2}x - \frac{1}{2}y + \frac{1}{4}z \right)
$$

---
## Ejercicio 5
El enfoque en este ejercicio será el mismo que en la parte b del ejercicio 4.

### Parte 1
Consideramos las bases canónicas $\{ 1, x, x^{2} \}$ y $\{ 1, x \}$.

- Determinamos $T^{*}(x)$
$$
\begin{align}
\langle T(ax^{2} + bx + c), x \rangle &= \langle 2ax + b, x \rangle \\
&= \int_{0}^{1} 2ax^{2} + bx dx \\
&= 2a \cdot \int_{0}^{1} x^{2} dx + b \cdot \int_{0}^{1} x dx \\
&= 2a \cdot \frac{1}{3} + b \cdot \frac{1}{2} \\
&= \frac{2}{3}a + \frac{1}{2}b \\
&= \langle ax^{2} + bx + c, dx^{2} + ex + f \rangle \\
&= \int_{0}^{1} adx^{4} + (ae + bd)x^{3} + (af + be + cd)x^{2} + (bf + ce)x + cf dx \\
&= ad \cdot \int_{0}^{1} x^{4} dx + (ae + bd) \cdot \int_{0}^{1} x^{3} dx + (af + be + cd) \cdot \int_{0}^{1} x^{2} dx + (bf + ce) \cdot \int_{0}^{1} x dx + cf \cdot \int_{0}^{1} 1 dx \\
&= ad \cdot \frac{1}{5} + ae \cdot \frac{1}{4} + bd \cdot \frac{1}{4} + af \cdot \frac{1}{3} + be \cdot \frac{1}{3} + cd \cdot \frac{1}{3} + bf \cdot \frac{1}{2} + ce \cdot \frac{1}{2} + cf \cdot 1 \\
&= a\left( \frac{1}{5}d + \frac{1}{4}e + \frac{1}{3}f \right) + b\left( \frac{1}{4}d + \frac{1}{3}e + \frac{1}{2}f \right) + c\left( \frac{1}{3}d + \frac{1}{2}e + f \right)
\end{align}
$$
$$
\implies \begin{cases}
\frac{1}{5}d + \frac{1}{4}e + \frac{1}{3}f = \frac{2}{3} \\
\frac{1}{4}d + \frac{1}{3}e + \frac{1}{2}f = \frac{1}{2} \\
\frac{1}{3}d + \frac{1}{2}e + f = 0
\end{cases} = \begin{cases}
12d + 15e + 20f = 40 \\
3d + 4e + 6f = 6 \\
2d + 3e + 6f = 0
\end{cases}
$$
$$
\left(
\begin{array}{ccc|c}
0 & 0 & 1 & 2 \\
1 & 0 & 0 & 30 \\
0 & 1 & 0 & -24
\end{array}
\right)
$$
De esta manera:
$$
\langle T(ax^{2} + bx + c), x \rangle = \langle ax^{2} + bx + c, 30x^{2} - 24x + 2 \rangle
$$

Además:
$$
\langle T(ax^{2} + bx + c), x \rangle = \langle ax^{2} + bx + c, T^{*}(x) \rangle
$$
Entonces:
$$
\langle ax^{2} + bx + c, T^{*}(x) \rangle = \langle ax^{2} + bx + c, 30x^{2} - 24x + 2 \rangle \implies T^{*}(x) = 30x^{2} - 24x + 2
$$

- Determinamos $T^{*}(1)$
$$
\begin{align}
\langle T(ax^{2} + bx + c), 1 \rangle &= \langle 2ax + b, 1 \rangle \\
&= \int_{0}^{1} 2ax + b dx \\
&= 2a \cdot \int_{0}^{1} x dx + b \cdot \int_{0}^{1} 1 dx \\
&= 2a \cdot \frac{1}{2} + b \cdot 1 \\
&= a + b \\
&= \langle ax^{2} + bx + c, dx^{2} + ex + f \rangle
\end{align}
$$
El sistema a resolver es el mismo que en el caso anterior, cambiando los términos independientes
$$
\implies \begin{cases}
\frac{1}{5}d + \frac{1}{4}e + \frac{1}{3}f = 1 \\
\frac{1}{4}d + \frac{1}{3}e + \frac{1}{2}f = 1 \\
\frac{1}{3}d + \frac{1}{2}e + f = 0
\end{cases} = \begin{cases}
12d + 15e + 20f = 60 \\
3d + 4e + 6f = 12 \\
2d + 3e + 6f = 0
\end{cases}
$$
$$
\left(
\begin{array}{ccc|c}
0 & 0 & 1 & -6 \\
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 12
\end{array}
\right)
$$
De esta manera:
$$
\langle T(ax^{2} + bx + c), 1 \rangle = \langle ax^{2} + bx + c, 12x - 6 \rangle
$$

Además:
$$
\langle T(ax^{2} + bx + c), 1 \rangle = \langle ax^{2} + bx + c, T^{*}(1) \rangle
$$
Entonces:
$$
\langle ax^{2} + bx + c, T^{*}(1) \rangle = \langle ax^{2} + bx + c, 12x - 6 \rangle \implies T^{*}(1) = 12x - 6
$$

Procedemos a expresar $T^{*}(ax + b)$ como combinación de los vectores encontrados:
$$
\begin{align}
T^{*}(ax + b) &= a \cdot T(x) + b \cdot T(1) \\
&= a \cdot (30x^{2} - 24x + 2) + b \cdot (12x - 6) \\
&= 30ax^{2} + (-24a + 12b)x + (2a - 6b)
\end{align}
$$

En conclusión:
$$
T^{*}(ax + b) = 30ax^{2} + (-24a + 12b)x + (2a - 6b)
$$

### Parte 2
En lugar de tomar una base de $\mathcal{M}_{3}(\mathbb{R})$ y determinar $T^{*}$ para cada elemento, desarrollaremos el producto interno $\langle T(A), B \rangle$, utilizando las siguientes propiedades:
$$
tr(AB) = tr((AB)^{t}) = tr(B^{t}A^{t})
$$
$$
tr(AB) = tr(BA)
$$

$$
\begin{align}
\langle T(A), B \rangle &= \langle A^{t} + A, B \rangle \\
&= \langle A^{t}, B \rangle + \langle A, B \rangle \\
&= tr(A^{t}B^{t}) + \langle A, B \rangle \\
&= tr((A^{t}B^{t})^{t}) + \langle A, B \rangle \\
&= tr(BA) + \langle A, B \rangle \\
&= tr(AB) + \langle A, B \rangle \\
&= \langle A, B^{t} \rangle + \langle A, B \rangle \\
&= \langle A, B^{t} + B \rangle
\end{align}
$$

Entonces, por la existencia de la adjunta, sabemos que:
$$
\exists! T^{*} \text{ tal que } \langle T(A), B \rangle = \langle A, T^{*}(B) \rangle, \forall A, B \in \mathcal{M}_{3}(\mathbb{R})
$$

Sabiendo además que la adjunta es única, y uniendo ambas igualdades:
$$
\langle T(A), B \rangle = \langle A, B^{t} + B \rangle = \langle A, T^{*}(B) \rangle, \forall A, B \in \mathcal{M}_{3}(\mathbb{R})
$$

En conclusión:
$$
T^{*}(B) = B^{t} + B
$$

---
# 3 - Representación matricial de la adjunta en bases ortonormales
## Ejercicio 6
En todos los casos, determinaremos $_{\mathcal{B}}(T)_{\mathcal{B}}$, y en base a un teorema visto en clase, obtendremos $_{\mathcal{B}}(T^{*})_{\mathcal{B}}$:
$$
_{\mathcal{B}}(T^{*})_{\mathcal{C}} = (\overline{_{\mathcal{C}}(T)_{\mathcal{B}}})^{t}
$$
(siendo $\mathcal{B}$ una base ortonormal del dominio de $T$ y $\mathcal{C}$ una base ortonormal del dominio de $T^{*}$)


### Parte 1
Consideramos la base ortonormal canónica $\mathcal{B} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$ (según el producto interno usual en $\mathbb{C}^{n}$).
Determinamos las columnas de $_{\mathcal{B}}(T)_{\mathcal{B}}$:
$$
\begin{align}
&T(1, 0, 0) = (2, 0, 1) \implies coord_{\mathcal{B}}(T(1, 0, 0)) = (2, 0, 1) \\
&T(0, 1, 0) = (i, 1, 1 - i) \implies coord_{\mathcal{B}}(T(0, 1, 0)) = (i, 1, 1 - i) \\
&T(0, 0, 1) = (0, -5i, 3) \implies coord_{\mathcal{B}}(T(0, 0, 1)) = (0, -5i, 3)
\end{align}
$$

Procedemos a expresar $_{\mathcal{B}}(T)_{\mathcal{B}}$:
$$
_{\mathcal{B}}(T)_{\mathcal{B}} = \begin{pmatrix}
2 & i & 0 \\
0 & 1 & -5i \\
1 & 1 - i & 3
\end{pmatrix}
$$
Por el teorema presentado, sabemos que $_{\mathcal{B}}(T^{*})_{\mathcal{C}} = (\overline{_{\mathcal{C}}(T)_{\mathcal{B}}})^{t}$. De esta forma:
$$
_{\mathcal{B}}(T^{*})_{\mathcal{B}} = \left( \overline{\begin{pmatrix}
2 & i & 0 \\
0 & 1 & -5i \\
1 & 1 - i & 3
\end{pmatrix}} \right)^{t} = \begin{pmatrix}
2 & 0 & 1 \\
-i & 1 & 1 + i \\
0 & 5i & 3
\end{pmatrix}
$$

En conclusión:
$$
_{\mathcal{B}}(T^{*})_{\mathcal{B}} = \begin{pmatrix}
2 & 0 & 1 \\
-i & 1 & 1 + i \\
0 & 5i & 3
\end{pmatrix}
$$

### Parte 2
Consideramos las bases ortonormales canónicas $\mathcal{B} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$ y $\mathcal{C} = \{ (1, 0), (0, 1) \}$ (según el producto interno usual en $\mathbb{R}^{n}$).
Determinamos las columnas de $_{\mathcal{C}}(T)_{\mathcal{B}}$:
$$
\begin{align}
&T(1, 0, 0) = (2, 1) \implies coord_{\mathcal{B}}(T(1, 0, 0)) = (2, 1) \\
&T(0, 1, 0) = (1, 1) \implies coord_{\mathcal{B}}(T(0, 1, 0)) = (1, 1) \\
&T(0, 0, 1) = (-1, 1) \implies coord_{\mathcal{B}}(T(0, 0, 1)) = (-1, 1)
\end{align}
$$

Procedemos a expresar $_{\mathcal{C}}(T)_{\mathcal{B}}$:
$$
_{\mathcal{C}}(T)_{\mathcal{B}} = \begin{pmatrix}
2 & 1 & -1 \\
1 & 1 & 1
\end{pmatrix}
$$
Por el teorema presentado, sabemos que $_{\mathcal{B}}(T^{*})_{\mathcal{C}} = (\overline{_{\mathcal{C}}(T)_{\mathcal{B}}})^{t}$. De esta forma:
$$
_{\mathcal{B}}(T^{*})_{\mathcal{B}} = \left( \overline{\begin{pmatrix}
2 & 1 & -1 \\
1 & 1 & 1
\end{pmatrix}} \right)^{t} = \begin{pmatrix}
2 & 1 \\
1 & 1 \\
-1 & 1
\end{pmatrix}
$$

En conclusión:
$$
_{\mathcal{B}}(T^{*})_{\mathcal{B}} = \begin{pmatrix}
2 & 1 \\
1 & 1 \\
-1 & 1
\end{pmatrix}
$$

### Parte 3
Consideramos la base ortonormal canónica $\mathcal{B} = \{ \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}, \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}, \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}, \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix} \}$ (según el producto interno usual en $\mathcal{M}_{n}(\mathbb{R})$).
Determinamos las columnas de $_{\mathcal{B}}(T)_{\mathcal{B}}$:
$$
\begin{align}
&T \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ -1 & 0 \end{pmatrix} \implies coord_{\mathcal{B}}\left( T \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \right) = (1, 0, -1, 0) \\
&T \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ 0 & -1 \end{pmatrix} \implies coord_{\mathcal{B}}\left( T \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \right) = (0, 1, 0, -1) \\
&T \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 2 & 0 \\ 3 & 0 \end{pmatrix} \implies coord_{\mathcal{B}}\left( T \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} \right) = (2, 0, 3, 0) \\
&T \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 0 & 2 \\ 0 & 3 \end{pmatrix} \implies coord_{\mathcal{B}}\left( T \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix} \right) = (0, 2, 0, 3)
\end{align}
$$

Procedemos a expresar $_{\mathcal{B}}(T)_{\mathcal{B}}$:
$$
_{\mathcal{B}}(T)_{\mathcal{B}} = \begin{pmatrix}
1 & 0 & 2 & 0 \\
0 & 1 & 0 & 2 \\
-1 & 0 & 3 & 0 \\
0 & -1 & 0 & 3
\end{pmatrix}
$$
Por el teorema presentado, sabemos que $_{\mathcal{B}}(T^{*})_{\mathcal{B}} = (\overline{_{\mathcal{B}}(T)_{\mathcal{B}}})^{t}$. De esta forma:
$$
_{\mathcal{B}}(T^{*})_{\mathcal{B}} = \left( \overline{\begin{pmatrix}
1 & 0 & 2 & 0 \\
0 & 1 & 0 & 2 \\
-1 & 0 & 3 & 0 \\
0 & -1 & 0 & 3
\end{pmatrix}} \right)^{t} = \begin{pmatrix}
1 & 0 & -1 & 0 \\
0 & 1 & 0 & -1 \\
2 & 0 & 3 & 0 \\
0 & 2 & 0 & 3
\end{pmatrix}
$$

En conclusión:
$$
_{\mathcal{B}}(T^{*})_{\mathcal{B}} = \begin{pmatrix}
1 & 0 & -1 & 0 \\
0 & 1 & 0 & -1 \\
2 & 0 & 3 & 0 \\
0 & 2 & 0 & 3
\end{pmatrix}
$$

---
## Ejercicio 7
### Parte 1
Esta parte se corresponde con un problema visto en GAL 1, a priori no es necesario aplicar ninguna de las herramientas que estudiamos en el curso de GAL 2.

- Determinamos $Ker(T)$:
$$
(x, y, z) \in Ker(T) \Longleftrightarrow T(x, y, z) = (0, 0, 0) \Longleftrightarrow \begin{cases}
x - y + 2z = 0 \\
-2x + 2y - 3z = 0 \\
-x + y - z = 0
\end{cases} \implies z = 0 \implies y = x
$$
$$
\implies Ker(T) = \{ (x, x, 0) : x \in \mathbb{R} \} = [\{ (1, 1, 0) \}]
$$
De esta forma, $\mathcal{B} = \{ (1, 1, 0) \}$ es una base de $Ker(T)$.

- Determinamos $\mathrm{Im}(T)$:
$$
(x, y, z) \in \mathrm{Im}(T) \Longleftrightarrow T(a, b, c) = (x, y, z), (a, b, c) \in \mathbb{R}^{3} \Longleftrightarrow \begin{cases}
a - b + 2c = x \\
-2a + 2b - 3c = y \\
-a + b - c = z
\end{cases}
$$
$$
\begin{align}
\implies \mathrm{Im}(T) &= \{ (a - b + 2c, -2a + 2b - 3c, -a + b - c) : a, b, c \in \mathbb{R} \} \\
&= \{ a \cdot (1, -2, -1) + b \cdot (-1, 2, 1) + c \cdot (2, -3, -1) : a, b, c \in \mathbb{R} \}
\end{align}
$$
Esto quiere decir que los vectores $(x, y, z) \in \mathrm{Im}(T)$ se forman por combinación lineal de los vectores $(1, -2, -1), (-1, 2, 1), (2, -3, -1)$.

De esta forma, $\mathcal{C} = \{ (1, -2, -1), (2, -3, -1) \}$ es una base de $\mathrm{Im}(T)$.

### Parte 2
En este caso, tenemos que utilizar dos de las identidades fundamentales probadas en el ejercicio 3:
$$
Ker(T^{*}) = (\mathrm{Im}(T))^{\perp}
$$
$$
\mathrm{Im}(T^{*}) = (Ker(T))^{\perp}
$$

De esta manera, basta con determinar:
$$
\begin{align}
(\mathrm{Im}(T))^{\perp} &= [\{ (1, -2, -1), (2, -3, -1) \}]^{\perp} \\
&= \{ (x, y, z) \in \mathbb{R}^{3} : \langle (x, y, z), (1, -2, -1) \rangle = 0 \land \langle (x, y, z), (2, -3, -1) \rangle = 0 \}
\end{align}
$$
$$
\begin{align}
(Ker(T))^{\perp} &= [\{ (1, 1, 0) \}]^{\perp} \\
&= \{ (x, y, z) \in \mathbb{R}^{3} : \langle (x, y, z), (1, 1, 0) \rangle = 0 \}
\end{align}
$$

Entonces, consideramos el producto interno habitual en $\mathbb{R}^{3}$.

- $Ker(T^{*}) = (\mathrm{Im}(T))^{\perp}$
$$
\langle (x, y, z), (1, -2, -1) \rangle = x - 2y - z
$$
$$
\langle (x, y, z), (2, -3, -1) \rangle = 2x - 3y - z
$$
$$
\implies \begin{cases}
x - 2y - z = 0 \\
2x - 3y - z = 0
\end{cases} \implies (2x - 3y - z) - (x - 2y - z) = 0 = x - y = 0 \implies y = x \implies z = -y = -x
$$
$$
\implies (Ker(T))^{\perp} = \{ (x, x, -x) : x \in \mathbb{R} \} = [\{ (1, 1, -1) \}]
$$

De esta manera, determinamos $\mathcal{C}' = \{ (1, 1, -1) \}$ base de $(\mathrm{Im}(T))^{\perp}$, y por lo tanto, base de $Ker(T^{*})$.

- $\mathrm{Im}(T^{*}) = (Ker(T))^{\perp}$
$$
\langle (x, y, z), (1, 1, 0) \rangle = x + y
$$
$$
\implies \begin{cases}
x + y = 0
\end{cases} \implies y = -x \land z \text{ es libre}
$$
$$
\implies (Ker(T))^{\perp} = \{ (x, -x, z) : x, z \in \mathbb{R} \} = [\{ (1, -1, 0), (0, 0, 1) \}]
$$

De esta manera, determinamos $\mathcal{B}' = \{ (1, -1, 0), (0, 0, 1) \}$ base de $(Ker(T))^{\perp}$, y por lo tanto, base de $\mathrm{Im}(T^{*})$.

---
## Ejercicio 8
$(\implies)$ Sabemos que $S$ es invariante bajo $T$. Entonces,
$$
T(s) \in S, \forall s \in S
$$

Sea $S^{\perp} = \{ v \in V : \langle s, v \rangle = 0, \forall s \in S \}$. Sabiendo que $S$ es invariante bajo $T$, entonces se cumple que:
$$
v \in S^{\perp} \implies \langle s, v \rangle = 0 \implies \langle T(s), v \rangle = 0, \forall s \in S
$$

Por teorema, sabemos que existe una única $T^{*} : V \to V$ tal que:
$$
\langle T(v), w \rangle = \langle v, T^{*}(w) \rangle, \forall v, w \in V
$$

Desarrollamos el producto interno:
$$
\langle T(s), v \rangle = 0 = \langle s, T^{*}(v) \rangle, \forall s \in S, \forall v \in S^{\perp}
$$
Sin embargo, esto implica que $T^{*}(v) \perp s, \forall s \in S, \forall v \in S^{\perp}$. Por lo tanto, necesariamente $T^{*}(v) \in S^{\perp}, \forall v \in S^{\perp}$.

En conclusión, a partir de que $S$ sea invariante bajo $T$, determinamos que $S^{\perp}$ es invariante bajo $T^{*}$.

$(\impliedby)$ Sabemos que $S^{\perp}$ es invariante bajo $T^{*}$.

Utilizamos la implicación directa que probamos, entonces sabemos que $(S^{\perp})^{\perp}$ es invariante bajo $(T^{*})^{*}$. Como vimos en el capítulo anterior, $(S^{\perp})^{\perp} = S$, y como probamos en el ejercicio 3, $(T^{*})^{*} = T$.

En conclusión, por la implicación directa, a partir de que $S^{\perp}$ sea invariante bajo $T^{*}$, determinamos que $S$ es invariante bajo $T$.

---
## Ejercicio 9
### Parte 1
$(\implies)$ Sabemos que $S$ es invariante bajo $T$. Considerando que $dim(S) = 1$, entonces $T(s) = \lambda_{0} \cdot s, \forall s \in S$.

De esta manera, podemos asegurar que $\lambda_{0}$ es valor propio de $T$, puesto que existen vectores $v \in V$ tal que $T(v) = \lambda_{0} \cdot v$. Dicho conjunto se corresponde con $Ker(T - \lambda_{0} \cdot Id)$, el subespacio propio asociado al valor propio $\lambda_{0}$.

Sin embargo, dicho subespacio propio podría ser de dimensión mayor que 1.

Entonces, determinamos que $S \subseteq Ker(T - \lambda_{0} \cdot Id)$

$(\impliedby)$ Sabemos que existe $\lambda_{0}$ valor propio de $T$ tal que $S \subset Ker(T - \lambda_{0} \cdot Id)$.

Por definición, si $v \in Ker(T - \lambda_{0} \cdot Id)$, entonces $T(v) = \lambda_{0} \cdot v$. De esta manera, $T(s) = \lambda_{0} \cdot s, \forall s \in S$.

Por lo tanto, determinamos que $S$ es invariante bajo $T$, ya que $T(s) \in S, \forall s \in S$.

### Parte 2
$(\implies)$ Sabemos que $S$ es invariante bajo $T$. Considerando que $dim(S) = 2$ y $dim(V) = 3$, entonces $dim(S^{\perp}) = 1$. Por el teorema probado en el ejercicio 8, sabemos que $S^{\perp}$ es invariante bajo $T^{*}$. Por lo tanto, $T^{*}(s') = \lambda_{0} \cdot s, \forall s \in S^{\perp}$.

De esta manera, $\lambda_{0}$ es valor propio de $T^{*}$. Por lo tanto $Ker(T^{*} - \lambda_{0} \cdot Id)$ es el subespacio propio asociado al valor propio $\lambda_{0}$.

Aplicando propiedades de la adjunta, sabemos que $\overline{\lambda_{0}} = \lambda_{0}$ (ya que estamos trabajando en $\mathbb{R}$) es valor propio de $T$.

Además, $Ker(T^{*} - \lambda_{0} \cdot Id) = (\mathrm{Im}(T - \lambda_{0} \cdot Id))^{\perp}$.

De esta forma, como probamos en la parte 1:
$$
S^{\perp} \subset Ker(T^{*} - \lambda_{0} \cdot Id) = (\mathrm{Im}(T - \lambda_{0} \cdot Id))^{\perp} \implies S^{\perp} \subset (\mathrm{Im}(T - \lambda_{0} \cdot Id))^{\perp}
$$
Sabiendo además que $S^{\perp} \oplus S = V = (\mathrm{Im}(T - \lambda_{0} \cdot Id))^{\perp} \oplus \mathrm{Im}(T - \lambda_{0} \cdot Id)$, entonces la desigualdad se invierte si consideramos los complementos ortogonales.

En conclusión, $\lambda_{0}$ es valor propio de $T$ tal que
$$
\mathrm{Im}(T - \lambda_{0} \cdot Id) \subset S
$$

$(\impliedby)$ Sabemos que existe $\lambda_{0}$ valor propio de $T$ tal que $\mathrm{Im}(T - \lambda_{0} \cdot Id) \subset S$.

Como $\mathrm{Im}(T - \lambda_{0} \cdot Id) \subset S$, entonces $S^{\perp} \subset (\mathrm{Im}(T - \lambda_{0} \cdot Id))^{\perp}$

Sabemos que $(\mathrm{Im}(T - \lambda_{0} \cdot Id))^{\perp} = Ker(T^{*} - \lambda_{0} \cdot Id)$ (probado en ejercicio 3).

Entonces, $S^{\perp} \subset Ker(T^{*} - \lambda_{0} \cdot Id)$, y siendo que $Ker(T^{*} - \lambda_{0} \cdot Id)$ se corresponde con el espacio propio asociado al valor propio $\lambda_{0}$, entonces podemos asegurar que $T^{*}(s) = \lambda_{0} \cdot s, \forall s \in S^{\perp}$.

Entonces, determinamos que $S^{\perp}$ es invariante bajo $T^{*}$.

En conclusión, por el teorema visto en el ejercicio 8, esto implica que $S$ es invariante bajo $T$.

### Parte 3
Lo que haremos será:
1. Determinar los valores propios de la transformación lineal (mediante su polinomio característico).
2. Según las proposiciones demostradas en las partes 1 y 2, encontrar los subespacios invariantes según las dimensiones especificadas.

Comencemos calculando $_{\mathcal{B}}(T)_{\mathcal{B}}$, siendo $\mathcal{B} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$:
$$
\begin{align}
T(1, 0, 0) &= (0, -1, 0) \implies coord_{\mathcal{B}}(T(1, 0, 0)) = (0, -1, 0) \\
T(0, 1, 0) &= (7, 4, 2) \implies coord_{\mathcal{B}}(T(0, 1, 0)) = (7, 4, 2) \\
T(0, 0, 1) &= (-6, 0, -2) \implies coord_{\mathcal{B}}(T(0, 0, 1)) = (-6, 0, -2)
\end{align}
$$
De esta forma:
$$
_{\mathcal{B}}(T)_{\mathcal{B}} = \begin{pmatrix}
0 & 7 & -6 \\
-1 & 4 & 0 \\
0 & 2 & -2
\end{pmatrix}
$$

$$
\begin{align}
\det(T - \lambda \cdot Id) &= \begin{pmatrix}
-\lambda & 7 & -6 \\
-1 & 4 - \lambda & 0 \\
0 & 2 & -2 - \lambda
\end{pmatrix} \\
&= (-\lambda) \cdot (4 - \lambda) \cdot (-2 - \lambda) - (-1) \cdot (7 \cdot (-2 - \lambda) - 2 \cdot (-6)) \\
&= -2\lambda^{2} + 8\lambda - \lambda^{3} + 4\lambda^{2} - 7\lambda - 2 \\
&= -\lambda^{3} + 2\lambda^{2} + \lambda - 2 \\
&= (\lambda^{3} - 2\lambda^{2}) - (\lambda + 2) \\
&= (\lambda^{2}) \cdot (\lambda - 2) - (\lambda + 2) \\
&= (\lambda - 2) \cdot (\lambda^{2} - 1)
\end{align}
$$

Analizamos los valores propios de $T$:
- $\lambda - 2 = 0 \implies \lambda = 2$
- $\lambda^{2} - 1 = 0 \implies \lambda^{2} = 1 \implies \lambda = \pm 1$

De esta manera, encontramos tres valores propios diferentes: $\lambda = 2$, $\lambda = 1$, $\lambda = -1$.

Conociendo los valores propios de $T$, prosigamos a determinar $Ker(T - \lambda \cdot Id)$ para cada $\lambda$:

- $\lambda = 2$
$$
\begin{align}
Ker(T - 2 \cdot Id) &= \begin{pmatrix}
-2 & 7 & -6 \\
-1 & 2 & 0 \\
0 & 2 & -4
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0
\end{pmatrix} \\
&= \begin{pmatrix}
0 & 1 & -2 \\
1 & -2 & 0 \\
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
y - 2z = 0 \\
x - 2y = 0
\end{cases} \\
&\implies x = 2y \land z = \frac{1}{2}y
\end{align}
$$
$$
\implies S_{2} = \left\{  \left( 2y, y, \frac{1}{2}y \right) : y \in \mathbb{R}  \right\} = \left[ \left\{  \left( 2, 1, \frac{1}{2} \right)  \right\} \right]
$$

- $\lambda = 1$
$$
\begin{align}
Ker(T - 1 \cdot Id) &= \begin{pmatrix}
-1 & 7 & -6 \\
-1 & 3 & 0 \\
0 & 2 & -3
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0
\end{pmatrix} \\
&= \begin{pmatrix}
0 & 2 & -3 \\
-1 & 3 & 0 \\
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
2y - 3z = 0 \\
-x + 3y = 0
\end{cases} \\
&\implies x = 3y \land z = \frac{2}{3}y
\end{align}
$$
$$
\implies S_{1} = \left\{  \left( 3y, y, \frac{2}{3}y \right) : y \in \mathbb{R}  \right\} = \left[ \left\{  \left( 3, 1, \frac{2}{3} \right)  \right\} \right]
$$

- $\lambda = -1$
$$
\begin{align}
Ker(T - (-1) \cdot Id) &= \begin{pmatrix}
1 & 7 & -6 \\
-1 & 5 & 0 \\
0 & 2 & -1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0
\end{pmatrix} \\
&= \begin{pmatrix}
0 & 2 & -1 \\
-1 & 5 & 0 \\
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
2y - z = 0 \\
-x + 5y = 0
\end{cases} \\
&\implies x = 5y \land z = 2y
\end{align}
$$
$$
\implies S_{-1} = \left\{  \left( 5y, y, 2y \right) : y \in \mathbb{R}  \right\} = \left[ \left\{  \left( 5, 1, 2 \right)  \right\} \right]
$$

#### Parte a
Consideremos que si $dim(S) = 1$, $S$ es invariante bajo $T$ sii existe $\lambda_{0}$ valor propio de $T$ tal que $S \subseteq Ker(T - \lambda_{0} \cdot Id)$. $Ker(T - \lambda_{0} \cdot Id)$ son los subespacios propios determinados anteriormente, y los mismos son de dimensión 1, entonces cualquier subespacio de dimensión 1 contenido en ellos coincide con ellos.

En conclusión, existen exactamente tres subespacios de dimensión 1 invariantes bajo $T$:
$$
\begin{align}
S_{2} &= \left[ \left\{  \left( 2, 1, \frac{1}{2} \right)  \right\} \right] \\
S_{1} &= \left[ \left\{  \left( 3, 1, \frac{2}{3} \right)  \right\} \right] \\
S_{-1} &= \left[ \left\{  \left( 5, 1, 2 \right)  \right\} \right]
\end{align}
$$

#### Parte b
Consideremos que si $dim(S) = 2$, $S$ es invariante bajo $T$ sii existe $\lambda_{0}$ valor propio de $T$ tal que $\mathrm{Im}(T - \lambda_{0} \cdot Id) \subseteq S$.

Por el teorema de las dimensiones:
$$
\mathrm{Im}(T - \lambda_{0} \cdot Id) + Ker(T - \lambda_{0} \cdot Id) = dim(V) \implies \mathrm{Im}(T - \lambda_{0} \cdot Id) + 1 = 3 \implies \mathrm{Im}(T - \lambda_{0} \cdot Id) = 2
$$

Como $\mathrm{Im}(T - \lambda_{0} \cdot Id) = 2$ para todo valor propio, entonces tenemos que considerar $S_{\lambda_{0}} = \mathrm{Im}(T - \lambda_{0} \cdot Id)$. De esta forma, únicamente tendremos tres subespacios invariantes de dimensión 2.

Resta determinar dichos subespacios:

Como $T$ es diagonalizable, los subespacios de dimensión 2 invariantes están generados por pares de vectores propios (los asociados a los otros dos valores propios distintos de $\lambda_0$):
$$
\begin{align}
S_{2} &= \mathrm{Im}(T - 2 \cdot Id) = \left[ \left\{  \left( 3, 1, \frac{2}{3} \right), (5, 1, 2)  \right\} \right] \\
S_{1} &= \mathrm{Im}(T - 1 \cdot Id) = \left[ \left\{  \left( 2, 1, \frac{1}{2} \right), (5, 1, 2)  \right\} \right] \\
S_{-1} &= \mathrm{Im}(T + 1 \cdot Id) = \left[ \left\{  \left( 2, 1, \frac{1}{2} \right), \left( 3, 1, \frac{2}{3} \right)  \right\} \right]
\end{align}
$$
