# Verdadero o falso
## Pregunta 1
El enunciado es ==verdadero==, ya que estamos considerando el funcional lineal $f : \mathbb{R}_{3}[x] \to \mathbb{R}$ definido por:
$$
f(p) = p'(0)
$$

Entonces, por el teorema del representante de Riesz, existe un único vector $q \in \mathbb{R}_{3}[x]$ tal que
$$
p'(0) = \langle p, q \rangle, \forall p \in \mathbb{R}_{3}[x]
$$

---
## Pregunta 2
El enunciado es ==falso==, ya que no verifica la propiedad del producto:
$$
\Phi(u) = \langle \cdot, u \rangle \implies \Phi(\alpha \cdot u) = \langle \cdot, \alpha \cdot u \rangle = \overline{\alpha} \cdot \langle \cdot, u \rangle \neq \alpha \cdot \langle \cdot, u \rangle = \alpha \cdot \Phi(u)
$$

---
## Pregunta 3
La afirmación es ==falsa==, ya que la igualdad
$$
_{\mathcal{B}}(T^{*})_{\mathcal{C}} = (\overline{_{\mathcal{C}}(T)_{\mathcal{B}}})^{t}
$$
solo se cumple para $\mathcal{B} \subset V$ y $\mathcal{C} \subset W$ bases ortonormales.

---
## Pregunta 4
Primero, hay que aclarar que estamos trabajando en dimensión finita, ya que en dimensión infinita la adjunta puede no existir.

Probamos el enunciado:
$$
Ker(T^{*}) = \{ w \in W : T^{*}(w) = \vec{0}_{V} \}
$$
$$
(\mathrm{Im}(T))^{\perp} = \{ w \in W : T(v) = w, v \in V \}\perp = \{ w' \in W : w' \perp w, \forall w \in W \text{ tal que } T(v) = w, v \in W \}
$$
Verificamos $Ker(T^{*}) \subset (\mathrm{Im}(T))^{\perp}$:
Si $w \in Ker(T^{*})$, entonces $T^{*}(w) = \vec{0}_{V}$, por lo que:
$$
0 = \langle v, T^{*}(w) \rangle = \langle T(v), w \rangle \implies \langle T(v), w \rangle = 0, \forall v \in V, w \in Ker(T^{*})
$$
De esta forma, $w \in Ker(T^{*}) \implies w \in (\mathrm{Im}(T))^{\perp}$.

Verificamos $(\mathrm{Im}(T))^{\perp} \subset Ker(T^{*})$
Si $w' \in (\mathrm{Im}(T))^{\perp}$, entonces $w' \perp w, \forall w \in W$ tal que $T(v) = w, v \in W$, por lo que:
$$
0 = \langle w, w' \rangle, \forall w \in \mathrm{Im}(T) \implies \langle T(v), w' \rangle = \langle v, T^{*}(w') \rangle = 0, \forall v \in V \implies T^{*}(w') \in V^{\perp} \implies T^{*}(w') = \vec{0}_{V}
$$

En conclusión, $Ker(T^{*}) = (\mathrm{Im}(T))^{\perp}$, por lo que la afirmación es ==verdadera==.

---
## Pregunta 5
La afirmación es ==falsa==. En realidad, esto se cumple solo si $T = T^{*}$ (cosa que no se menciona). En realidad, lo que siempre se cumple es que si $\lambda$ es valor propio de $T$, entonces $\overline{\lambda}$ es valor propio de $T^{*}$

---
## Pregunta 6
Queremos probar que si $s \in T^{*}(R^{\perp})$, entonces $s \in S^{\perp}$.
$$
s \in T^{*}(R^{\perp}) \Longleftrightarrow T^{*}(r) = s, r \text{ tal que } r \perp r', \forall r' \in R
$$
Ahora, tenemos que $s \in S^{\perp} \Longleftrightarrow s \perp s', \forall s' \in S$. Queremos ver que esto último se cumple considerando las condiciones de $s$. O sea, basicamente que se verifica
$$
\langle T^{*}(r), s \rangle = 0, \forall r \in \mathbb{R}^{\perp}, s \in S
$$
Sabemos que $T(s) \in \mathbb{R}, \forall s \in S$, por lo que $T(s) \perp r, \forall r \in \mathbb{R}^{\perp}$.

Entonces:
$$
\langle T(s), r \rangle = 0, \forall s \in S, r \in \mathbb{R}^{\perp} \implies \langle s, T^{*}(r) \rangle = 0, \forall s \in S, r \in \mathbb{R}^{\perp}
$$
En conclusión, $T^{*}(r) \in S^{\perp}, \forall r \in \mathbb{R}^{\perp}$, lo que confirma que $T^{*}(R^{\perp}) \subset S^{\perp}$, por lo que la afirmación es ==verdadera==.

---
# Múltiple opción
## Ejercicio 1
Queremos determinar el representante de Riesz para el funcional lineal provisto.

En este caso, buscaremos una base ortonormal de $\mathbb{R}_{1}[x]$ y aplicaremos la siguiente fórmula:

Sea $q \in \mathbb{R}_{1}[x]$ el representante de Riesz, entonces
$$
q = \sum_{i = 1}^{2} \overline{f(v_{i})} \cdot v_{i}
$$

Determinemos la base ortonormal:
$$
\mathcal{B} = \{ 1, x \}
$$
$$
\mathcal{B}_{Og} = \{ w_{1}, w_{2} \}
$$
$$
w_{1} = 1
$$
$$
\begin{aligned}
w_{2} &= x - \frac{\langle x, 1 \rangle}{\langle 1, 1 \rangle} \cdot 1 \\
&= x - \frac{\frac{1}{2}}{1} \cdot 1 \\
&= x - \frac{1}{2}
\end{aligned}
$$

Analizamos la norma de cada vector y normalizamos la base:
$$
\begin{aligned}
||1|| = \sqrt{ 1 } &= 1 \\
||x - \frac{1}{2}|| &= \sqrt{ \langle x - \frac{1}{2}, x - \frac{1}{2} \rangle } \\
&= \sqrt{ \int_{0}^{1} \left( x - \frac{1}{2} \right)^{2} dx } \\
&= \sqrt{ \int_{0}^{1} x^{2} - x + \frac{1}{4} dx } \\
&= \sqrt{ \int_{0}^{1} x^{2} dx - \int_{0}^{1} x dx + \frac{1}{4} \cdot \int_{0}^{1} 1 dx } \\
&= \sqrt{ \frac{1}{3} - \frac{1}{2} + \frac{1}{4} \cdot 1 } \\
&= \sqrt{ \frac{1}{12} } \\
&= \frac{1}{2\sqrt{ 3 }}
\end{aligned}
$$
$$
\mathcal{B}_{On} = \left\{  1, 2\sqrt{ 3 } \cdot \left( x - \frac{1}{2} \right)  \right\}
$$

Finalmente, calculamos el representante de Riesz:
$$
\begin{aligned}
q &= f(1) \cdot 1 + f\left( 2\sqrt{ 3 } \cdot \left( x - \frac{1}{2} \right) \right) \cdot 2\sqrt{ 3 } \cdot \left( x - \frac{1}{2} \right) \\
&= f(1) \cdot 1 + f\left( x - \frac{1}{2} \right) \cdot 12 \cdot \left( x - \frac{1}{2} \right) \\
&= 1 \cdot 1 + \left( -\frac{1}{2} \right) \cdot 12 \cdot \left( x - \frac{1}{2} \right) \\
&= 1 - 6 \cdot \left( x - \frac{1}{2} \right) \\
&= 1 - 6x + 3 \\
&= 4 - 6x
\end{aligned}
$$

En conclusión, el representante de Riesz que verifica $f(p) = \langle p, q \rangle, \forall p \in \mathbb{R}_{1}[x]$ es
$$
q(x) = 4 - 6x
$$

### Opción correcta: C

---
## Ejercicio 2
Queremos encontrar la fórmula general de la adjunta. Para esto, tenemos que encontrar una transformación lineal que verifique:
$$
\langle T(z_{1}, z_{2}), (z'_{1}, z'_{2}, z'_{3}) \rangle = \langle (z_{1}, z_{2}), T^{*}(z'_{1}, z'_{2}, z'_{3}) \rangle
$$
Desarrollamos los productos internos:
$$
\begin{aligned}
\langle T(z_{1}, z_{2}), (z'_{1}, z'_{2}, z'_{3}) \rangle &= \langle (z_{1} + iz_{2}, 2z_{2}, z_{1}), (z'_{1}, z'_{2}, z'_{3}) \rangle \\
&= (z_{1} + iz_{2}) \cdot \overline{z'_{1}} + 2z_{2} \cdot \overline{z'_{2}} + z_{1} \cdot \overline{z'_{3}} \\
&= z_{1}(\overline{z'_{1}} + \overline{z'_{3}}) + z_{2}(\overline{z'_{1}}i + 2\overline{z'_{2}})
\end{aligned}
$$
Entonces, tenemos que:
$$
\begin{aligned}
\langle (z_{1}, z_{2}), T^{*}(z'_{1}, z'_{2}, z'_{3}) \rangle = z_{1}(\overline{z'_{1}} + \overline{z'_{3}}) + z_{2}(\overline{z'_{1}}i + 2\overline{z'_{2}}) &\implies z_{1}\overline{w_{1}} + z_{2}\overline{w_{2}} = z_{1}(\overline{z'_{1}} + \overline{z'_{3}}) + z_{2}(\overline{z'_{1}}i + 2\overline{z'_{2}}) \\
&\implies \overline{w_{1}} = \overline{z'_{1}} + \overline{z'_{3}} \land \overline{w_{2}} = \overline{z'_{1}}i + 2\overline{z'_{2}} \\
&\implies w_{1} = \overline{\overline{z'_{1}} + \overline{z'_{3}}} = z'_{1} + z'_{3} \land w_{2} = \overline{\overline{z'_{1}}i + 2\overline{z'_{2}}} = -z'_{1}i + 2z'_{2}
\end{aligned}
$$

En conclusión, calculamos $T^{*}$:
$$
T^{*}(w_{1}, w_{2}, w_{3}) = (w_{1} + w_{3}, -w_{1}i + 2w_{2}), (w_{1}, w_{2}, w_{3}) \in \mathbb{C}^{3}
$$

### Opción correcta: D

---
## Ejercicio 3
Sabemos que la a y c son verdaderas en general, ahora indaguemos con más detalle.

Desarrollemos un producto interno que involucre a $(S \circ T)$:
$$
\langle (S \circ T)(v), w \rangle = \langle S(T(v)), w \rangle = \langle T(v), S(w) \rangle = \langle v, T(S(w)) \rangle = \langle v, (T \circ S)(w) \rangle
$$

Como vemos, $(S \circ T)^{*} = (T \circ S)$, por lo que la afirmación b es falsa.

### Opción correcta: B

---
## Ejercicio 4
Sabemos que $Ker(T^{*}) = (\mathrm{Im}(T))^{\perp}$, por lo que determinemos este último:

$$
(a, b) \in \mathrm{Im}(T) \Longleftrightarrow T(x, y, z) = (a, b), (x, y, z) \in \mathbb{R}^{3} \Longleftrightarrow \begin{cases}
x + y + z = a \\
2x + 2y + 2z = b
\end{cases} \implies x + y + z = \frac{b}{2} \implies a = \frac{b}{2}
$$
$$
\implies \mathrm{Im}(T) = \left\{  \left( \frac{b}{2}, b \right) \in \mathbb{R}^{2} : b \in \mathbb{R}  \right\} = [(1, 2)]
$$

De esta manera, $\mathrm{Im}(T) = [(1, 2)]$. Ahora, resta hallar su complemento ortogonal:
$$
\langle (x, y), (1, 2) \rangle = x + 2y = 0 \Longleftrightarrow x = -2y \Longleftrightarrow S^{\perp} = \{ (-2y, y) \in \mathbb{R}^{2} : y \in \mathbb{R} \} = [(-2, 1)]
$$

En conclusión, $Ker(T^{*}) = (\mathrm{Im}(T))^{\perp} = [(-2, 1)] = [(2, -1)]$.

### Opción correcta: A
