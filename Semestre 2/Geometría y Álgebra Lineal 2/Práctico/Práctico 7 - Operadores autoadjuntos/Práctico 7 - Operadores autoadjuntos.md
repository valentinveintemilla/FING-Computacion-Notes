# 1 - Operadores autoadjuntos
## Ejercicio 1
Determinamos $T^{*}$ considerando que tiene que verificar
$$
\langle T(v), w \rangle = \langle v, T^{*}(w) \rangle, \forall v, w \in V
$$
Entonces, desarrollamos dicha igualdad considerando $T(v) = \langle v, u_{0} \rangle u_{1}$:
$$
\langle T(v), w \rangle = \langle \langle v, u_{0} \rangle u_{1}, w \rangle = \langle v, u_{0} \rangle \cdot \langle u_{1}, w \rangle = \langle v, \overline{\langle u_{1}, w \rangle} u_{0} \rangle = \langle v, \langle w, u_{1} \rangle u_{0} \rangle
$$
De esta forma, determinamos que:
$$
\langle T(v), w \rangle = \langle v, T^{*}(w) \rangle = \langle v, \langle w, u_{1} \rangle u_{0} \rangle, \forall v, w \in V
$$
Entonces, considerando la existencia y unicidad de la adjunta, llegamos a la conclusión de que
$$
T^{*}(w) = \langle w, u_{1} \rangle u_{0}, \forall w \in V
$$

Ahora, verifiquemos como tienen que ser los vectores $u_{0}$ y $u_{1}$ para que se verifique:
$$
T(v) = \langle v, u_{0} \rangle u_{1} = T^{*}(v) = \langle v, u_{1} \rangle u_{0}, \forall v \in V
$$
$$
\langle v, u_{0} \rangle u_{1} = \langle v, u_{1} \rangle u_{0} \implies \frac{\langle v, u_{0} \rangle}{\langle v, u_{1} \rangle} u_{1} = u_{0}
$$

En conclusión, la condición que tienen que cumplir los vectores $u_{0}$ y $u_{1}$ para que $T$ sea autoadjunto es que los vectores sean múltiplos, puntualmente $\frac{\langle v, u_{0} \rangle}{\langle v, u_{1} \rangle} u_{1} = u_{0}$.

---
## Ejercicio 2
### Parte a
- $T_{1} + T_{2}$ es autoadjunto:
Sabemos que $T_{1}$ y $T_{2}$ son operadores autoadjuntos, por lo que ambos verifican
$$
\langle T_{1}(v), w \rangle = \langle v, T_{1}(w) \rangle, \forall v, w \in V
$$
$$
\langle T_{2}(v), w \rangle = \langle v, T_{2}(w) \rangle, \forall v, w \in V
$$
Queremos probar que
$$
\langle (T_{1} + T_{2})(v), w \rangle = \langle v, (T_{1} + T_{2})(w) \rangle, \forall v, w \in V
$$

Desarrollamos el producto interno:
$$
\begin{align}
\langle (T_{1} + T_{2})(v), w \rangle &= \langle T_{1}(v) + T_{2}(v), w \rangle \\
&= \langle T_{1}(v), w \rangle + \langle T_{2}(v), w \rangle \\
&= \langle v, T_{1}(w) \rangle + \langle v, T_{2}(w) \rangle \\
&= \langle v, T_{1}(w) + T_{2}(w) \rangle \\
&= \langle v, (T_{1} + T_{2})(w) \rangle
\end{align}
$$

En conclusión, $T_{1} + T_{2}$ es autoadjunto, ya que
$$
\langle (T_{1} + T_{2})(v), w \rangle = \langle v, (T_{1} + T_{2})(w) \rangle, \forall v, w \in V
$$

- $\alpha \cdot T_{1}$ es autoadjunto:
Sabemos que $T_{1}$ es un operador autoadjunto, por lo que verifica
$$
\langle T_{1}(v), w \rangle = \langle v, T_{1}(w) \rangle, \forall v, w \in V
$$
Queremos probar que
$$
\langle (\alpha \cdot T_{1})(v), w \rangle = \langle v, (\alpha \cdot T_{1})(w) \rangle, \forall v, w \in V
$$

Desarrollamos el producto interno:
$$
\begin{align}
\langle (\alpha \cdot T_{1})(v), w \rangle &= \langle \alpha \cdot T_{1}(v), w \rangle \\
&= \alpha \cdot \langle T_{1}(v), w \rangle \\
&= \alpha \cdot \langle v, T_{1}(w) \rangle \\
&= \langle v, \overline{\alpha} \cdot T_{1}(w) \rangle \\
&= \langle v, \alpha \cdot T_{1}(w) \rangle \\
&= \langle v, (\alpha \cdot T_{1})(w) \rangle
\end{align}
$$

En conclusión, $\alpha \cdot T_{1}$ es autoadjunto, ya que
$$
\langle (\alpha \cdot T_{1})(v), w \rangle = \langle v, (\alpha \cdot T_{1})(w) \rangle, \forall v, w \in V
$$

### Parte b
En este momento no se me ocurren ejemplos, aunque podemos considerar cualquier composición que no conmute (al menos luego de leer la parte c).

### Parte c
$(\implies)$
Hipótesis: $T_{1} \circ T_{2}$ es autoadjunto: $\langle (T_{1} \circ T_{2})(v), w \rangle = \langle v, (T_{1} \circ T_{2})(w) \rangle, \forall v, w \in V$
Tesis: $T_{1}$ y $T_{2}$ conmutan: $(T_{1} \circ T_{2})(v) = (T_{2} \circ T_{1})(v)$

Aprovechando que $T_{1} \circ T_{2}$ es autoadjunto, desarrollamos el producto interno
$$
\begin{align}
\langle (T_{1} \circ T_{2})(v), w \rangle &= \langle T_{1}(T_{2}(v)), w \rangle \\
&= \langle T_{2}(v), T_{1}(w) \rangle \\
&= \langle v, T_{2}(T_{1}(w)) \rangle \\
&= \langle v, (T_{2} \circ T_{1})(w) \rangle
\end{align}
$$

De esta manera:
$$
\langle (T_{1} \circ T_{2})(v), w \rangle = \langle v, (T_{1} \circ T_{2})(w) \rangle = \langle v, (T_{2} \circ T_{1})(w) \rangle, \forall v, w \in V
$$

Puntualmente:
$$
\langle v, (T_{1} \circ T_{2})(w) \rangle = \langle v, (T_{2} \circ T_{1})(w) \rangle, \forall v, w \in V
$$
Si consideramos $v = v_{0}$ fijo:
$$
\langle v_{0}, (T_{1} \circ T_{2})(w) \rangle = \langle v_{0}, (T_{2} \circ T_{1})(w) \rangle, \forall w \in V
$$
Entonces $(T_{1} \circ T_{2})(w) = (T_{2} \circ T_{1})(w), \forall w \in V$.

En conclusión:
$$
T_{1} \circ T_{2} = T_{2} \circ T_{1}
$$

$(\impliedby)$
Hipótesis: $T_{1}$ y $T_{2}$ conmutan: $(T_{1} \circ T_{2})(v) = (T_{2} \circ T_{1})(v)$
Tesis: $T_{1} \circ T_{2}$ es autoadjunto: $\langle (T_{1} \circ T_{2})(v), w \rangle = \langle v, (T_{1} \circ T_{2})(w) \rangle, \forall v, w \in V$

Sabiendo que $T_{1}$ y $T_{2}$ conmutan, $T_{1} \circ T_{2} = T_{2} \circ T_{1}$, tenemos que
$$
\langle (T_{1} \circ T_{2})(v), w \rangle = \langle (T_{2} \circ T_{1})(v), w \rangle, \forall v, w \in V
$$

Desarrollamos el producto interno $\langle (T_{2} \circ T_{1})(v), w \rangle$:
$$
\begin{align}
\langle (T_{2} \circ T_{1})(v), w \rangle &= \langle T_{2}(T_{1}(v)), w \rangle \\
&= \langle T_{1}(v), T_{2}(w) \rangle \\
&= \langle v, T_{1}(T_{2}(w)) \rangle \\
&= \langle v, (T_{1} \circ T_{2})(w) \rangle
\end{align}
$$
Entonces:
$$
\langle (T_{2} \circ T_{1})(v), w \rangle = \langle v, (T_{1} \circ T_{2})(w) \rangle
$$

Pero entonces, por transitividad:
$$
\langle (T_{1} \circ T_{2})(v), w \rangle = \langle v, (T_{1} \circ T_{2})(w) \rangle, \forall v, w \in V
$$

En conclusión:
$$
(T_{1} \circ T_{2})^{*} = (T_{1} \circ T_{2})
$$
por lo que $T_{1} \circ T_{2}$ es autoadjunto.

---
## Ejercicio 3
Hipótesis: $\forall v, w \in \mathbb{B}, \langle T(v), w \rangle = \langle v, T(w) \rangle$
Tesis: $T$ es autoadjunto

Sabemos que $\langle T(v), w \rangle = \langle v, T(w) \rangle, \forall v, w \in \mathbb{B}$, y queremos probar que
$$
\langle T(v), w \rangle = \langle v, T(w) \rangle, \forall v, w \in V
$$

Consideramos $\alpha_{1} v + \beta_{1} w$ genérico de $V$:
$$
\begin{align}
\langle T(\alpha_{1} v + \beta_{1} w), \alpha_{2} v + \beta_{2} w \rangle &= \langle \alpha_{1} \cdot T(v) + \beta_{1} \cdot T(w), \alpha_{2} v + \beta_{2} w \rangle \\
&= \alpha_{1} \overline{\alpha_{2}} \langle T(v), v \rangle + \alpha_{1} \overline{\beta_{2}} \langle T(v), w \rangle + \beta_{1} \overline{\alpha_{2}} \langle T(w), v \rangle + \beta_{1} \overline{\beta_{2}} \langle T(w), w \rangle \\
&= \alpha_{1} \overline{\alpha_{2}} \langle v, T(v) \rangle + \alpha_{1} \overline{\beta_{2}} \langle v, T(w) \rangle + \beta_{1} \overline{\alpha_{2}} \langle w, T(v) \rangle + \beta_{1} \overline{\beta_{2}} \langle w, T(w) \rangle \\
&= \langle \alpha_{1} v, \alpha_{2} \cdot T(v) \rangle + \langle \alpha_{1} v, \beta_{2} \cdot T(w) \rangle + \langle \beta_{1} w, \alpha_{2} \cdot T(v) \rangle + \langle \beta_{1} w, \beta_{2} \cdot T(w) \rangle \\
&= \langle \alpha_{1} v, T(\alpha_{2} v) \rangle + \langle \alpha_{1} v, T(\beta_{2} w) \rangle + \langle \beta_{1} w, T(\alpha_{2} v) \rangle + \langle \beta_{1} w, T(\beta_{2} w) \rangle \\
&= \langle \alpha_{1} v, T(\alpha_{2} v) + T(\beta_{2} w) \rangle + \langle \beta_{1} w, T(\alpha_{2} v) + T(\beta_{2} w) \rangle \\
&= \langle \alpha_{1} v, T(\alpha_{2} v + \beta_{2} w) \rangle + \langle \beta_{1} w, T(\alpha_{2} v + \beta_{2} w) \rangle \\
&= \langle \alpha_{1} v + \beta_{1} w, T(\alpha_{2} v + \beta_{2} w) \rangle
\end{align}
$$

En conclusión:
$$
\langle T(\alpha_{1} v + \beta_{1} w), \alpha_{2} v + \beta_{2} w \rangle = \langle \alpha_{1} v + \beta_{1} w, T(\alpha_{2} v + \beta_{2} w) \rangle, \forall v, w \in \mathbb{B}, \forall \alpha_{1}, \alpha_{2}, \beta_{1}, \beta_{2} \in \mathbb{K}
$$
para cualquier $\alpha_{1} v + \beta_{1} w, \alpha_{2} v + \beta_{2} w \in V$, por lo que $T$ es autoadjunto.

---
# 2 - Representación matricial, matrices simétricas y matrices hermíticas
## Ejercicio 4
### Parte a
#### Parte i
Tenemos que probar que $T = T^{*}$, considerando que en una base ortonormal $\mathcal{C}$:
$$
_{\mathcal{C}}(T^{*})_{\mathcal{C}} = \overline{(_{\mathcal{C}}(T)_{\mathcal{C}})}^{t}
$$
Entonces, queremos llegar a $_{\mathcal{C}}(T)_{\mathcal{C}} = \overline{(_{\mathcal{C}}(T)_{\mathcal{C}})}^{t}$.

Primero, identifiquemos $T(1, 1, 0)$, $T(0, 1, 0)$, $T(1, 0, 1)$:
$$
\begin{align}
coord_{\mathcal{B}}(T(1, 1, 0)) = (1, 0, 2) &\implies T(1, 1, 0) = (1, 1, 0) + (2, 0, 2) = (3, 1, 2) \\
coord_{\mathcal{B}}(T(0, 1, 0)) = (3, -4, -1) &\implies T(0, 1, 0) = (3, 3, 0) - (0, 4, 0) - (1, 0, 1) = (2, -1, -1) \\
coord_{\mathcal{B}}(T(1, 0, 1)) = (1, 0, 3) &\implies T(1, 0, 1) = (1, 1, 0) + (3, 0, 3) = (4, 1, 3)
\end{align}
$$

Consideremos la base ortonormal $\mathcal{C} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$. Procedemos a encontrar sus imágenes:
$$
\begin{align}
T(1, 0, 0) &= T(1, 1, 0) - T(0, 1, 0) = (3, 1, 2) - (2, -1, -1) = (1, 2, 3) \\
T(0, 1, 0) &= T(1, 1, 0) - T(1, 0, 0) = (3, 1, 2) - (1, 2, 3) = (2, -1, -1) \\
T(0, 0, 1) &= T(1, 0, 1) - T(1, 0, 0) = (4, 1, 3) - (1, 2, 3) = (3, -1, 0)
\end{align}
$$

De esta forma:
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
1 & 2 & 3 \\
2 & -1 & -1 \\
3 & -1 & 0
\end{pmatrix}
$$

Ahora, comprobamos que se cumple $_{\mathcal{C}}(T)_{\mathcal{C}} = \overline{(_{\mathcal{C}}(T)_{\mathcal{C}})}^{t}$:
$$
_{\mathcal{C}}(T^{*})_{\mathcal{C}} = \overline{(_{\mathcal{C}}(T)_{\mathcal{C}})}^{t} = \overline{\left( \begin{pmatrix}
1 & 2 & 3 \\
2 & -1 & -1 \\
3 & -1 & 0
\end{pmatrix} \right)}^{t} = \begin{pmatrix}
1 & 2 & 3 \\
2 & -1 & -1 \\
3 & -1 & 0
\end{pmatrix}^{t} = \begin{pmatrix}
1 & 2 & 3 \\
2 & -1 & -1 \\
3 & -1 & 0
\end{pmatrix}
$$

En conclusión, $_{\mathcal{C}}(T)_{\mathcal{C}} = \overline{(_{\mathcal{C}}(T)_{\mathcal{C}})}^{t}$ con $\mathcal{C} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$, por lo que $T$ es autoadjunta.

#### Parte ii
Seguiremos los mismos pasos que para la parte i:

Identifiquemos $T(1, 1, 0)$, $T(0, 1, 0)$, $T(1, 0, 1)$:
$$
\begin{align}
coord_{\mathcal{B}}(T(1, 1, 0)) = (1, 0, 0) &\implies T(1, 1, 0) = (1, 1, 0) \\
coord_{\mathcal{B}}(T(0, 1, 0)) = (0, 2, 1) &\implies T(0, 1, 0) = (0, 2, 0) + (1, 0, 1) = (1, 2, 1) \\
coord_{\mathcal{B}}(T(1, 0, 1)) = (0, 1, 2) &\implies T(1, 0, 1) = (0, 1, 0) + (2, 0, 2) = (2, 1, 2)
\end{align}
$$

Consideremos la base ortonormal $\mathcal{C} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$. Procedemos a encontrar sus imágenes:
$$
\begin{align}
T(1, 0, 0) &= T(1, 1, 0) - T(0, 1, 0) = (1, 1, 0) - (1, 2, 1) = (0, -1, -1) \\
T(0, 1, 0) &= T(1, 1, 0) - T(1, 0, 0) = (1, 1, 0) - (0, -1, -1) = (1, 2, 1) \\
T(0, 0, 1) &= T(1, 0, 1) - T(1, 0, 0) = (2, 1, 2) - (0, -1, -1) = (2, 2, 3)
\end{align}
$$

De esta forma:
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
0 & 1 & 2 \\
-1 & 2 & 2 \\
-1 & 1 & 3
\end{pmatrix}
$$

Ahora, comprobamos que se cumple $_{\mathcal{C}}(T)_{\mathcal{C}} = \overline{(_{\mathcal{C}}(T)_{\mathcal{C}})}^{t}$:
$$
_{\mathcal{C}}(T^{*})_{\mathcal{C}} = \overline{(_{\mathcal{C}}(T)_{\mathcal{C}})}^{t} = \overline{\left( \begin{pmatrix}
0 & 1 & 2 \\
-1 & 2 & 2 \\
-1 & 1 & 3
\end{pmatrix} \right)}^{t} = \begin{pmatrix}
0 & 1 & 2 \\
-1 & 2 & 2 \\
-1 & 1 & 3
\end{pmatrix}^{t} = \begin{pmatrix}
0 & -1 & -1 \\
1 & 2 & 1 \\
2 & 2 & 3
\end{pmatrix}
$$

En conclusión, $_{\mathcal{C}}(T)_{\mathcal{C}} \neq \overline{(_{\mathcal{C}}(T)_{\mathcal{C}})}^{t}$ con $\mathcal{C} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$, por lo que $T$ no es autoadjunta.

ACLARACIÓN:
- Cuando trabajamos en espacios vectoriales reales, basta con chequear que la matriz asociada a la transformación real sea simétrica: $T : V \to V$, con $V$ un $\mathbb{R}$-espacio vectorial, es autoadjunta sii $_{\mathcal{B}}(T)_{\mathcal{B}} = \space_{\mathcal{B}}(T)_{\mathcal{B}}^{t}$, para cualquier base ortonormal $\mathcal{B}$.
- Cuando trabajamos en espacios vectoriales complejos, basta con chequear que la matriz asociada a la transformación real sea hermítica: $T : V \to V$, con $V$ un $\mathbb{C}$-espacio vectorial, es autoadjunta sii $_{\mathcal{B}}(T)_{\mathcal{B}} = \overline{(_{\mathcal{B}}(T)_{\mathcal{B}})}^{t}$, para cualquier base ortonormal $\mathcal{B}$.

### Parte b
Identifiquemos $T(1, 1)$, $T(0, 1)$:
$$
\begin{align}
coord_{\mathcal{B}}(T(1, 1)) = (1 + i, -2i) &\implies T(1, 1) = (1 + i, 1 + i) - (0, 2i) = (1 + i, 1 - i) \\
coord_{\mathcal{B}}(T(0, 1)) = (i, 1 - i) &\implies T(0, 1) = (i, i) + (0, 1 - i) = (i, 1)
\end{align}
$$

Considerando la base ortonormal canónica $\mathcal{C} = \{ (1, 0), (0, 1) \}$, determinamos las imágenes de los vectores de $\mathcal{C}$:
$$
\begin{align}
T(1, 0) &= T(1, 1) - T(0, 1) = (1 + i, 1 - i) - (i, 1) = (1, -i) \\
T(0, 1) &= (i, 1)
\end{align}
$$

De esta forma:
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
1 & i \\
-i & 1
\end{pmatrix}
$$

Ahora, verificamos que $_{\mathcal{C}}(T)_{\mathcal{C}} = \overline{(_{\mathcal{C}}(T)_{\mathcal{C}})}^{t}$:
$$
\overline{(_{\mathcal{C}}(T)_{\mathcal{C}})}^{t} = \overline{\left( \begin{pmatrix}
1 & i \\
-i & 1
\end{pmatrix} \right)}^{t} = \begin{pmatrix}
1 & -i \\
i & 1
\end{pmatrix}^{t} = \begin{pmatrix}
1 & i \\
-i & 1
\end{pmatrix}
$$

En conclusión, $_{\mathcal{C}}(T)_{\mathcal{C}} = \overline{(_{\mathcal{C}}(T)_{\mathcal{C}})}^{t}$ con $\mathcal{C} = \{ (1, 0), (0, 1) \}$, por lo que $T$ es autoadjunta.

### Parte c
Consideramos la base ortonormal canónica $\mathcal{C} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$.

Determinamos las imágenes de los vectores de $\mathcal{C}$:
$$
\begin{align}
T(0, 1, 0) &= T(2, 1, 1) - T(1, 1, 0) - T(1, -1, 1) = (13, a, b) - (5, 8, -1) - (10, -14, 10) = (-2, a + 6, b - 9) \\
T(1, 0, 0) &= T(1, 1, 0) - T(0, 1, 0) = (5, 8, -1) - (-2, a + 6, b - 9) = (7, -a + 2, -b + 8) \\
T(0, 0, 1) &= T(1, -1, 1) - T(1, 0, 0) + T(0, 1, 0) = (10, -14, 10) - (7, -a + 2, -b + 8) + (-2, a + 6, b - 9) = (1, 2a - 10, 2b - 7)
\end{align}
$$

De esta forma:
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
7 & -2 & 1 \\
-a + 2 & a + 6 & 2a - 10 \\
-b + 8 & b - 9 & 2b - 7
\end{pmatrix}
$$

Ahora, verificamos que $_{\mathcal{C}}(T)_{\mathcal{C}} = \space_{\mathcal{C}}(T)_{\mathcal{C}}^{t}$:
$$
_{\mathcal{C}}(T)_{\mathcal{C}}^{t} = \begin{pmatrix}
7 & -2 & 1 \\
-a + 2 & a + 6 & 2a - 10 \\
-b + 8 & b - 9 & 2b - 7
\end{pmatrix}^{t} = \begin{pmatrix}
7 & -a + 2 & -b + 8 \\
-2 & a + 6 & b - 9 \\
1 & 2a - 10 & 2b - 7
\end{pmatrix}
$$

Entonces, para que $_{\mathcal{C}}(T)_{\mathcal{C}} = _{\mathcal{C}}(T)_{\mathcal{C}}^{t}$, se tiene que verificar:
$$
\begin{cases}
-a + 2 = -2 \implies -a = -4 \implies a = 4 \\
-b + 8 = 1 \implies -b = -7 \implies b = 7 \\
b - 9 = 2a - 10
\end{cases}
$$

En conclusión, considerando $a = 4$ y $b = 7$, $T$ es autoadjunta, y su matriz asociada en $\mathcal{C}$ es
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
7 & -2 & 1 \\
-2 & 10 & -2 \\
1 & -2 & 7
\end{pmatrix}
$$

---
# 3 - Teoría Espectral de operadores autoadjuntos
## Ejercicio 5
En este caso, lo que haremos será probar que $T$ es autoadjunto, determinando que todos sus valores propios son reales y $_{\mathcal{B}}(T)_{\mathcal{B}}$ se diagonaliza en una base ortonormal $\mathcal{B}$ de $V$ formada por vectores propios de $T$.


En este caso, lo que haremos será probar que $T$ es autoadjunto, determinando que todos sus valores propios son reales y $_{\mathcal{B}}(T)_{\mathcal{B}}$ es simétrica en una base ortonormal $\mathcal{B}$ de $V$.

Luego de probar que $T$ es autoadjunto, sabemos que $_{\mathcal{B}}(T)_{\mathcal{B}}$ se diagonaliza en una base ortonormal $\mathcal{B}$ de $V$ formada por vectores propios de $T$. Por lo tanto, tenemos que determinar los subespacios propios asociados a cada valor y formar una base ortonormal con dichos vectores (que sabemos que son ortogonales, ya que vectores asociados a diferentes valores propios son ortogonales).

La diagonal de dicha matriz diagonal estará conformada por los valores propios.

### Parte a
Determinamos la matriz asociada a $_{\mathcal{B}}(T)_{\mathcal{B}}$, con $\mathcal{C} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$ base ortonormal canónica de $\mathbb{R}^{3}$:
$$
\begin{align}
T(1, 0, 0) &= \left( \frac{3}{2}, 0, \frac{1}{2} \right) \\
T(0, 1, 0) &= \left( 0, 2, 0 \right) \\
T(0, 0, 1) &= \left( \frac{1}{2}, 0, \frac{3}{2} \right)
\end{align}
$$
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
\frac{3}{2} & 0 & \frac{1}{2} \\
0 & 2 & 0 \\
\frac{1}{2} & 0 & \frac{3}{2}
\end{pmatrix}
$$

Procedemos a hallar el polinomio característico de $T$:
$$
\begin{align}
\det(T - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
\frac{3}{2} - \lambda & 0 & \frac{1}{2} \\
0 & 2 - \lambda & 0 \\
\frac{1}{2} & 0 & \frac{3}{2} - \lambda
\end{pmatrix} \\
&= \left( \frac{3}{2} - \lambda \right) \cdot (2 - \lambda) \cdot \left( \frac{3}{2} - \lambda \right) + \frac{1}{2} \cdot \left( 0 - (2 - \lambda) \cdot \frac{1}{2} \right) \\
&= \left( \frac{3}{2} - \lambda \right)^{2} \cdot (2 - \lambda) - (2 - \lambda) \cdot \frac{1}{4} \\
&= (2 - \lambda) \cdot \left( \left( \frac{3}{2} - \lambda \right)^{2} - \frac{1}{4} \right) \\
&= (2 - \lambda) \cdot (\lambda^{2} - 3\lambda + 2) \\
&= (2 - \lambda) \cdot (\lambda - 2) \cdot (\lambda - 1) \\
&= -(\lambda - 2)^{2} \cdot (\lambda - 1)
\end{align}
$$
De esta manera, encontramos dos valores propios:
- $\lambda - 2 = 0 \implies \lambda = 2$, con $ma(2) = 2$
$$
\begin{align}
Ker\begin{pmatrix}
-\frac{1}{2} & 0 & \frac{1}{2} \\
0 & 0 & 0 \\
\frac{1}{2} & 0 & -\frac{1}{2}
\end{pmatrix} &\implies \begin{pmatrix}
-\frac{1}{2} & 0 & \frac{1}{2} \\
0 & 0 & 0 \\
\frac{1}{2} & 0 & -\frac{1}{2}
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
1 & 0 & -1 \\
0 & 0 & 0 \\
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
x - z = 0
\end{cases} \implies z = x \land y \text{ es libre} \\
&\implies S_{2} = \{ (x, y, x) \in \mathbb{R}^{3} : x, y \in \mathbb{R} \} = [\{ (1, 0, 1), (0, 1, 0) \}]
\end{align}
$$

- $\lambda - 1 = 0 \implies \lambda = 1$, con $ma(1) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
\frac{1}{2} & 0 & \frac{1}{2} \\
0 & 1 & 0 \\
\frac{1}{2} & 0 & \frac{1}{2}
\end{pmatrix} &\implies \begin{pmatrix}
\frac{1}{2} & 0 & \frac{1}{2} \\
0 & 1 & 0 \\
\frac{1}{2} & 0 & \frac{1}{2}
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
1 & 0 & 1 \\
0 & 1 & 0 \\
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
x + z = 0 \\
y = 0
\end{cases} \implies z = -x \\
&\implies S_{1} = \{ (x, 0, -x) \in \mathbb{R}^{3} : x \in \mathbb{R} \} = [\{ (1, 0, -1) \}]
\end{align}
$$

De esta manera, encontramos los siguientes vectores propios: $(1, 0, 1), (0, 1, 0), (1, 0, -1)$. Efectivamente, son ortogonales según el producto interno habitual. Resta ver que tienen norma 1:
$$
\begin{align}
||(1, 0, 1)|| &= \sqrt{ 1^{2} + 0^{2} + 1^{2} } = \sqrt{ 2 } \\
||(0, 1, 0)|| &= \sqrt{ 0^{2} + 1^{2} + 0^{2} } = 1 \\
||(1, 0, -1)|| &= \sqrt{ 1^{2} + 0^{2} + (-1)^{2} } = \sqrt{ 2 }
\end{align}
$$

Entonces, determinamos la siguiente base ortonormal:
$$
\mathcal{B}_{On} = \left\{  \frac{1}{\sqrt{ 2 }} \cdot (1, 0, 1), (0, 1, 0), \frac{1}{\sqrt{ 2 }} \cdot (1, 0, -1)  \right\} = \left\{  \left( \frac{1}{\sqrt{ 2 }}, 0, \frac{1}{\sqrt{ 2 }} \right), (0, 1, 0), \left( \frac{1}{\sqrt{ 2 }}, 0, -\frac{1}{\sqrt{ 2 }} \right)  \right\}
$$

Finalmente, la matriz diagonal asociada a la transformación lineal $T$ es:
$$
D = \begin{pmatrix}
2 & 0 & 0 \\
0 & 2 & 0 \\
0 & 0 & 1
\end{pmatrix}
$$

### Parte b
Determinamos la matriz asociada a $_{\mathcal{B}}(T)_{\mathcal{B}}$, con $\mathcal{C} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$ base ortonormal canónica de $\mathbb{R}^{3}$:
$$
\begin{align}
T(1, 0, 0) &= \left( \frac{3}{2}, 0, -\frac{1}{2} \right) \\
T(0, 1, 0) &= \left( 0, -1, 0 \right) \\
T(0, 0, 1) &= \left( -\frac{1}{2}, 0, \frac{3}{2} \right)
\end{align}
$$
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
\frac{3}{2} & 0 & -\frac{1}{2} \\
0 & -1 & 0 \\
-\frac{1}{2} & 0 & \frac{3}{2}
\end{pmatrix}
$$

Procedemos a hallar el polinomio característico de $T$:
$$
\begin{align}
\det(T - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
\frac{3}{2} - \lambda & 0 & -\frac{1}{2} \\
0 & -1 - \lambda & 0 \\
-\frac{1}{2} & 0 & \frac{3}{2} - \lambda
\end{pmatrix} \\
&= \left( \frac{3}{2} - \lambda \right) \cdot (-1 - \lambda) \cdot \left( \frac{3}{2} - \lambda \right) - \frac{1}{2} \cdot \left( 0 - (-1 - \lambda) \cdot \left( -\frac{1}{2} \right) \right) \\
&= \left( \frac{3}{2} - \lambda \right)^{2} \cdot (-1 - \lambda) - \frac{1}{4} \cdot (-1 - \lambda) \\
&= (-1 - \lambda) \cdot \left( \left( \frac{3}{2} - \lambda \right)^{2} - \frac{1}{4} \right) \\
&= (-1 - \lambda) \cdot (\lambda^{2} - 3\lambda + 2) \\
&= (-1 - \lambda) \cdot (\lambda - 1) \cdot (\lambda - 2) \\
&= -(\lambda + 1) \cdot (\lambda - 1) \cdot (\lambda - 2)
\end{align}
$$
De esta manera, encontramos tres valores propios:
- $\lambda - 2 = 0 \implies \lambda = 2$, con $ma(2) = 2$
$$
\begin{align}
Ker\begin{pmatrix}
-\frac{1}{2} & 0 & -\frac{1}{2} \\
0 & -3 & 0 \\
-\frac{1}{2} & 0 & -\frac{1}{2}
\end{pmatrix} &\implies \begin{pmatrix}
-\frac{1}{2} & 0 & -\frac{1}{2} \\
0 & -3 & 0 \\
-\frac{1}{2} & 0 & -\frac{1}{2}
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
1 & 0 & 1 \\
0 & 1 & 0 \\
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
x + z = 0 \\
y = 0
\end{cases} \implies z = -x \\
&\implies S_{2} = \{ (x, 0, -x) \in \mathbb{R}^{3} : x \in \mathbb{R} \} = [\{ (1, 0, -1) \}]
\end{align}
$$

- $\lambda - 1 = 0 \implies \lambda = 1$, con $ma(1) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
\frac{1}{2} & 0 & -\frac{1}{2} \\
0 & -2 & 0 \\
-\frac{1}{2} & 0 & \frac{1}{2}
\end{pmatrix} &\implies \begin{pmatrix}
\frac{1}{2} & 0 & -\frac{1}{2} \\
0 & -2 & 0 \\
-\frac{1}{2} & 0 & \frac{1}{2}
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
1 & 0 & -1 \\
0 & 1 & 0 \\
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
x - z = 0 \\
y = 0
\end{cases} \implies z = x \\
&\implies S_{1} = \{ (x, 0, x) \in \mathbb{R}^{3} : x \in \mathbb{R} \} = [\{ (1, 0, 1) \}]
\end{align}
$$

- $\lambda + 1 = 0 \implies \lambda = -1$, con $ma(-1) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
\frac{5}{2} & 0 & -\frac{1}{2} \\
0 & 0 & 0 \\
-\frac{1}{2} & 0 & \frac{5}{2}
\end{pmatrix} &\implies \begin{pmatrix}
\frac{5}{2} & 0 & -\frac{1}{2} \\
0 & 0 & 0 \\
-\frac{1}{2} & 0 & \frac{5}{2}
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
0 & 0 & 1 \\
0 & 0 & 0 \\
1 & 0 & 0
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
x = 0 \\
z = 0
\end{cases} \implies y \text{ es libre} \\
&\implies S_{1} = \{ (0, y, 0) \in \mathbb{R}^{3} : y \in \mathbb{R} \} = [\{ (0, 1, 0) \}]
\end{align}
$$


De esta manera, encontramos los siguientes vectores propios: $(1, 0, -1), (1, 0, 1), (0, 1, 0)$. Efectivamente, son ortogonales según el producto interno habitual. Resta ver que tienen norma 1:
$$
\begin{align}
||(1, 0, -1)|| &= \sqrt{ 1^{2} + 0^{2} + (-1)^{2} } = \sqrt{ 2 } \\
||(1, 0, 1)|| &= \sqrt{ 1^{2} + 0^{2} + 1^{2} } = \sqrt{ 2 } \\
||(0, 1, 0)|| &= \sqrt{ 0^{2} + 1^{2} + 0^{2} } = 1
\end{align}
$$

Entonces, determinamos la siguiente base ortonormal:
$$
\mathcal{B}_{On} = \left\{  \frac{1}{\sqrt{ 2 }} \cdot (1, 0, -1), \frac{1}{\sqrt{ 2 }} \cdot (1, 0, 1), (0, 1, 0)  \right\} = \left\{  \left( \frac{1}{\sqrt{ 2 }}, 0, -\frac{1}{\sqrt{ 2 }} \right), \left( \frac{1}{\sqrt{ 2 }}, 0, \frac{1}{\sqrt{ 2 }} \right), (0, 1, 0)  \right\}
$$

Finalmente, la matriz diagonal asociada a la transformación lineal $T$ es:
$$
D = \begin{pmatrix}
2 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & -1
\end{pmatrix}
$$

---
## Ejercicio 6
### Parte a
Para cada una de las matrices $A$ presentadas, tenemos que determinar que $A = A^{t}$, además de determinar $P$ (que verifica $P^{-1} = P^{t}$) tal que $P^{-1} A P$ sea diagonal.

#### Parte i
$$
A = \begin{pmatrix}
2 & -2 \\
-2 & 5
\end{pmatrix}
$$
En este caso:
$$
\begin{pmatrix}
2 & -2 \\
-2 & 5
\end{pmatrix}^{t} = \begin{pmatrix}
2 & -2 \\
-2 & 5
\end{pmatrix}
$$
Por lo que verifica $A = A^{t}$.

Ahora, queremos determinar $P$ tal que $P^{-1} A P$ sea diagonal:
$$
D = P^{-1} A P
$$
$$
P = \begin{pmatrix}
a & b \\
c & d
\end{pmatrix} \implies P^{t} = P^{-1} = \begin{pmatrix}
a & c \\
b & d
\end{pmatrix}
$$
Determinamos $P^{-1}$:
$$
\left( \begin{array}{cc|cc}
1 & 0 & \frac{d}{ad - bc} & -\frac{b}{ad - bc} \\
0 & 1 & -\frac{c}{ad - bc} & \frac{a}{ad - bc}
\end{array} \right)
$$
Entonces, la matriz buscada tiene que verificar:
$$
\begin{cases}
b = c \\
a = \frac{d}{ad - bc} \\
b = -\frac{b}{ad - bc} \\
c = -\frac{c}{ad - bc} \\
d = \frac{a}{ad - bc}
\end{cases}
$$


Además, sabemos que:
$$
\begin{pmatrix}
a & c \\
b & d
\end{pmatrix} \cdot \begin{pmatrix}
2 & -2 \\
-2 & 5
\end{pmatrix} \cdot \begin{pmatrix}
a & b \\
c & d
\end{pmatrix} = \begin{pmatrix}
\alpha & 0 \\
0 & \beta
\end{pmatrix}
$$
$$
\implies \begin{pmatrix}
a & c \\
b & d
\end{pmatrix} \cdot \begin{pmatrix}
2a - 2c & 2b - 2d \\
-2a + 5c & -2b + 5d
\end{pmatrix} = \begin{pmatrix}
\alpha & 0 \\
0 & \beta
\end{pmatrix} \implies \begin{pmatrix}
2a^{2} - 4ac + 5c^{2} & 2ab - 2ad - 2bc + 5cd \\
2ab - 2bc - 2ad + 5cd & 2b^{2} - 4bd + 5d^{2}
\end{pmatrix} = \begin{pmatrix}
\alpha & 0 \\
0 & \beta
\end{pmatrix}
$$

CORRECCIÓN:
No es necesario desarrollar todo esto. Es posible seguir la siguiente secuencia:
1. Hallar los valores propios de $A$ resolviendo el polinomio característico $\det(A - \lambda \cdot \mathbb{I}) = 0$.
2. Hallar una base para cada subespacio propio $S_{\lambda} = Ker(A - \lambda \cdot \mathbb{I})$.
3. Normalizar los vectores propios:
	1. Los vectores propios asociados a valores propios distintos de una matriz simétrica ya son ortogonales entre sí.
	2. Si un valor propio tiene multiplicidad $\ge 2$, aplicar Gram-Schmidt dentro de ese subespacio.
	3. Finalmente, normalizar cada vector propio dividiéndolo entre su norma ($\frac{v}{\|v\|}$).
4. Construir $P$ colocando los vectores propios ortonormales como columnas:
$$
P = \begin{pmatrix}
\mid & \mid \\
u_1 & u_2 \\
\mid & \mid
\end{pmatrix}
$$
Por tener columnas ortonormales, se cumple automáticamente que $P^t P = I \implies P^{-1} = P^t$.
Además, $D = P^t A P$ será la matriz diagonal con los autovalores en la diagonal principal.

Entonces, comenzamos:

Determinamos $\det(A - \lambda \cdot \mathbb{I}) = 0$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
2 - \lambda & -2 \\
-2 & 5 - \lambda
\end{pmatrix} \\
&= (2 - \lambda) \cdot (5 - \lambda) - (-2)^{2} \\
&= \lambda^{2} - 7\lambda + 6 \\
&= (\lambda - 1) \cdot (\lambda - 6)
\end{align}
$$

De esta manera, encontramos dos valores propios:
- $\lambda - 1 = 0 \implies \lambda = 1$, con $ma(1) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
1 & -2 \\
-2 & 4
\end{pmatrix} &\implies \begin{pmatrix}
1 & -2 \\
-2 & 4
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
1 & -2 \\
0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x - 2y = 0
\end{cases} \implies x = 2y \\
&\implies S_{1} = \{ (2y, y) \in \mathbb{R}^{2} : y \in \mathbb{R} \} = [\{ (2, 1) \}]
\end{align}
$$

- $\lambda - 6 = 0 \implies \lambda = 6$, con $ma(6) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
-4 & -2 \\
-2 & -1
\end{pmatrix} &\implies \begin{pmatrix}
-4 & -2 \\
-2 & -1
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
&\implies S_{6} = \{ (x, -2x) \in \mathbb{R}^{2} : x \in \mathbb{R} \} = [\{ (1, -2) \}]
\end{align}
$$

De esta manera, encontramos los siguientes vectores propios: $(2, 1), (1, -2)$. Efectivamente, son ortogonales según el producto interno habitual. Resta ver que tienen norma 1:
$$
\begin{align}
||(2, 1)|| &= \sqrt{ 2^{2} + 1^{2} } = \sqrt{ 3 } \\
||(1, -2)|| &= \sqrt{ 1^{2} + (-2)^{2} } = \sqrt{ 3 }
\end{align}
$$

Entonces, determinamos la siguiente base ortonormal:
$$
\mathcal{B}_{On} = \left\{  \frac{1}{\sqrt{ 3 }} \cdot (2, 1), \frac{1}{\sqrt{ 3 }} \cdot (1, -2)  \right\} = \left\{  \left( \frac{2}{\sqrt{ 3 }}, \frac{1}{\sqrt{ 3 }} \right), \left( \frac{1}{\sqrt{ 3 }}, -\frac{2}{\sqrt{ 3 }} \right)  \right\}
$$

En conclusión, la matriz $P$ que verifica $P^{-1} A P$ diagonal es:
$$
P = \begin{pmatrix}
\frac{2}{\sqrt{ 3 }} & \frac{1}{\sqrt{ 3 }} \\
\frac{1}{\sqrt{ 3 }} & -\frac{2}{\sqrt{ 3 }}
\end{pmatrix}
$$

Verificamos:
Como $P^{-1} = P^{t}$, entonces $P^{-1} A P = P^{t} A P$ diagonal:
$$
D = \begin{pmatrix}
\frac{2}{\sqrt{ 3 }} & \frac{1}{\sqrt{ 3 }} \\
\frac{1}{\sqrt{ 3 }} & -\frac{2}{\sqrt{ 3 }}
\end{pmatrix} \cdot \begin{pmatrix}
2 & -2 \\
-2 & 5
\end{pmatrix} \cdot \begin{pmatrix}
\frac{2}{\sqrt{ 3 }} & \frac{1}{\sqrt{ 3 }} \\
\frac{1}{\sqrt{ 3 }} & -\frac{2}{\sqrt{ 3 }}
\end{pmatrix} = \begin{pmatrix}
\frac{2}{\sqrt{ 3 }} & \frac{1}{\sqrt{ 3 }} \\
\frac{1}{\sqrt{ 3 }} & -\frac{2}{\sqrt{ 3 }}
\end{pmatrix} \cdot \begin{pmatrix}
\frac{2}{\sqrt{ 3 }} & \frac{6}{\sqrt{ 3 }} \\
\frac{1}{\sqrt{ 3 }} & -\frac{12}{\sqrt{ 3 }}
\end{pmatrix} = \begin{pmatrix}
\frac{5}{3} & 0 \\
0 & 10
\end{pmatrix}
$$

#### Parte ii
$$
A = \begin{pmatrix}
1 & 1 \\
1 & 1
\end{pmatrix}
$$
Determinamos $\det(A - \lambda \cdot \mathbb{I}) = 0$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
1 - \lambda & 1 \\
1 & 1 - \lambda
\end{pmatrix} \\
&= (1 - \lambda)^{2} - 1 \\
&= \lambda^{2} - 2\lambda \\
&= \lambda \cdot (\lambda - 2)
\end{align}
$$

De esta manera, encontramos dos valores propios:
- $\lambda = 0$, con $ma(0) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
1 & 1 \\
1 & 1
\end{pmatrix} &\implies \begin{pmatrix}
1 & 1 \\
1 & 1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
1 & 1 \\
0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x + y = 0
\end{cases} \implies y = -x \\
&\implies S_{0} = \{ (x, -x) \in \mathbb{R}^{2} : x \in \mathbb{R} \} = [\{ (1, -1) \}]
\end{align}
$$

- $\lambda - 2 = 0 \implies \lambda = 2$, con $ma(2) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
-1 & 1 \\
1 & -1
\end{pmatrix} &\implies \begin{pmatrix}
-1 & 1 \\
1 & -1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
1 & -1 \\
0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x - y = 0
\end{cases} \implies y = x \\
&\implies S_{2} = \{ (x, x) \in \mathbb{R}^{2} : x \in \mathbb{R} \} = [\{ (1, 1) \}]
\end{align}
$$

De esta manera, encontramos los siguientes vectores propios: $(1, -1), (1, 1)$. Efectivamente, son ortogonales según el producto interno habitual. Resta ver que tienen norma 1:
$$
\begin{align}
||(1, -1)|| &= \sqrt{ 1^{2} + (-1)^{2} } = \sqrt{ 2 } \\
||(1, 1)|| &= \sqrt{ 1^{2} + 1^{2} } = \sqrt{ 2 }
\end{align}
$$

Entonces, determinamos la siguiente base ortonormal:
$$
\mathcal{B}_{On} = \left\{  \frac{1}{\sqrt{ 2 }} \cdot (1, -1), \frac{1}{\sqrt{ 2 }} \cdot (1, 1)  \right\} = \left\{  \left( \frac{1}{\sqrt{ 2 }}, -\frac{1}{\sqrt{ 2 }} \right), \left( \frac{1}{\sqrt{ 2 }}, \frac{1}{\sqrt{ 2 }} \right)  \right\}
$$

En conclusión, la matriz $P$ que verifica $P^{-1} A P$ diagonal es:
$$
P = \begin{pmatrix}
\frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }} \\
-\frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }}
\end{pmatrix}
$$

Verificamos:
Como $P^{-1} = P^{t}$, entonces $P^{-1} A P = P^{t} A P$ diagonal:
$$
D = \begin{pmatrix}
\frac{1}{\sqrt{ 2 }} & -\frac{1}{\sqrt{ 2 }} \\
\frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }}
\end{pmatrix} \cdot \begin{pmatrix}
1 & 1 \\
1 & 1
\end{pmatrix} \cdot \begin{pmatrix}
\frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }} \\
-\frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }}
\end{pmatrix} = \begin{pmatrix}
\frac{1}{\sqrt{ 2 }} & -\frac{1}{\sqrt{ 2 }} \\
\frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }}
\end{pmatrix} \cdot \begin{pmatrix}
0 & \sqrt{ 2 } \\
0 & \sqrt{ 2 }
\end{pmatrix} = \begin{pmatrix}
0 & 0 \\
0 & 2
\end{pmatrix}
$$

#### Parte iii
$$
A = \begin{pmatrix}
2 & 1 & 1 \\
1 & 2 & 1 \\
1 & 1 & 2
\end{pmatrix}
$$
Determinamos $\det(A - \lambda \cdot \mathbb{I}) = 0$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
2 - \lambda & 1 & 1 \\
1 & 2 - \lambda & 1 \\
1 & 1 & 2 - \lambda
\end{pmatrix} \\
&= (2 - \lambda) \cdot ((2 - \lambda)^{2} - 1) - (2 - \lambda - 1) + (1 - 2 + \lambda) \\
&= (2 - \lambda) \cdot (\lambda^{2} - 4\lambda + 3) + (\lambda - 1) + (\lambda - 1) \\
&= (2 - \lambda) \cdot (\lambda - 3) \cdot (\lambda - 1) + 2(\lambda - 1) \\
&= (\lambda - 1) \cdot ((2 - \lambda) \cdot (\lambda - 3) + 2) \\
&= -(\lambda - 1) \cdot (\lambda^{2} - 5\lambda + 4) \\
&= -(\lambda - 1) \cdot (\lambda - 1) \cdot (\lambda - 4) \\
&= -(\lambda - 1)^{2} \cdot (\lambda - 4)
\end{align}
$$

De esta manera, encontramos dos valores propios:
- $\lambda - 1 = 0 \implies \lambda = 1$, con $ma(1) = 2$
$$
\begin{align}
Ker\begin{pmatrix}
1 & 1 & 1 \\
1 & 1 & 1 \\
1 & 1 & 1
\end{pmatrix} &\implies \begin{pmatrix}
1 & 1 & 1 \\
1 & 1 & 1 \\
1 & 1 & 1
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
1 & 1 & 1 \\
0 & 0 & 0 \\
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
x + y + z = 0
\end{cases} \implies z = -x - y \\
&\implies S_{1} = \{ (x, y, -x - y) \in \mathbb{R}^{3} : x, y \in \mathbb{R} \} = [\{ (1, 0, -1), (0, 1, -1) \}]
\end{align}
$$

- $\lambda - 4 = 0 \implies \lambda = 4$, con $ma(4) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
-2 & 1 & 1 \\
1 & -2 & 1 \\
1 & 1 & -2
\end{pmatrix} &\implies \begin{pmatrix}
-2 & 1 & 1 \\
1 & -2 & 1 \\
1 & 1 & -2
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
1 & 0 & -1 \\
1 & -1 & 0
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
x - z = 0 \\
x - y = 0
\end{cases} \implies y = x \land z = x \\
&\implies S_{4} = \{ (x, x, x) \in \mathbb{R}^{3} : x \in \mathbb{R} \} = [\{ (1, 1, 1) \}]
\end{align}
$$

De esta manera, encontramos los siguientes vectores propios: $(1, 0, -1), (0, 1, -1), (1, 1, 1)$. Efectivamente, son ortogonales según el producto interno habitual. Resta ver que tienen norma 1:
$$
\begin{align}
||(1, 0, -1)|| &= \sqrt{ 1^{2} + 0^{2} + (-1)^{2} } = \sqrt{ 2 } \\
||(0, 1, -1)|| &= \sqrt{ 0^{2} + 1^{2} + (-1)^{2} } = \sqrt{ 2 } \\
||(1, 1, 1)|| &= \sqrt{ 1^{2} + 1^{2} + 1^{2} } = \sqrt{ 3 }
\end{align}
$$

Entonces, determinamos la siguiente base ortonormal:
$$
\mathcal{B}_{On} = \left\{  \frac{1}{\sqrt{ 2 }} \cdot (1, 0, -1), \frac{1}{\sqrt{ 2 }} \cdot (0, 1, -1), \frac{1}{\sqrt{ 3 }} \cdot (1, 1, 1)  \right\} = \left\{  \left( \frac{1}{\sqrt{ 2 }}, 0, -\frac{1}{\sqrt{ 2 }} \right), \left( 0, \frac{1}{\sqrt{ 2 }}, -\frac{1}{\sqrt{ 2 }} \right), \left( \frac{1}{\sqrt{ 3 }}, \frac{1}{\sqrt{ 3 }}, \frac{1}{\sqrt{ 3 }} \right)  \right\}
$$

En conclusión, la matriz $P$ que verifica $P^{-1} A P$ diagonal es:
$$
P = \begin{pmatrix}
\frac{1}{\sqrt{ 2 }} & 0 & \frac{1}{\sqrt{ 3 }} \\
0 & \frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 3 }} \\
-\frac{1}{\sqrt{ 2 }} & -\frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 3 }}
\end{pmatrix}
$$

### Parte b
$$
A = \begin{pmatrix}
1 + i & 1 \\
1 & 1 - i
\end{pmatrix}
$$
Tenemos que comprobar que no podemos conformar una base ortonormal de vectores propios, pues es con dicha base con la que construimos la matriz $P$ ortogonal que verifica $P^{-1} A P$ diagonal.

Determinamos $\det(A - \lambda \cdot \mathbb{I}) = 0$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
1 + i - \lambda & 1 \\
1 & 1 - i - \lambda
\end{pmatrix} \\
&= (1 + i - \lambda) \cdot (1 - i - \lambda) - 1 \\
&= 1 - \cancel{ i } - \lambda + \cancel{ i } + \cancel{ 1 } - \cancel{ i\lambda } - \lambda + \cancel{ i\lambda } + \lambda^{2} - \cancel{ 1 } \\
&= \lambda^{2} - 2\lambda + 1 \\
&= (\lambda - 1)^{2}
\end{align}
$$

De esta manera, encontramos un valor propio:
- $\lambda - 1 = 0 \implies \lambda = 1$, con $ma(1) = 2$
$$
\begin{align}
Ker\begin{pmatrix}
i & 1 \\
1 & -i
\end{pmatrix} &\implies \begin{pmatrix}
i & 1 \\
1 & -i
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
i & 1 \\
0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
ix + y = 0
\end{cases} \implies y = -ix \\
&\implies S_{1} = \{ (x, -ix) \in \mathbb{R}^{2} : x \in \mathbb{R} \} = [\{ (1, -i) \}]
\end{align}
$$

De esta manera, encontramos el siguiente vector propio: $(1, -i)$. Sin embargo, necesitamos dos para conformar una matriz ortogonal $P$ que verifique $P^{-1} A P$ diagonal.

Por esta razón, concluimos que la matriz $A$ no es diagonalizable.

Si lo estudiamos como hacíamos en la primer parte del curso, podemos ver que la multiplicidad algebraica y geométrica de su único valor propio no coinciden, por lo que no es diagonalizable.

### Parte c
#### Parte i
$$
A = \begin{pmatrix}
4 & 1 - i \\
1 + i & 5
\end{pmatrix}
$$
Determinamos $\det(A - \lambda \cdot \mathbb{I}) = 0$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
4 - \lambda & 1 - i \\
1 + i & 5 - \lambda
\end{pmatrix} \\
&= (4 - \lambda) \cdot (5 - \lambda) - (1 + i) \cdot (1 - i) \\
&= \lambda^{2} - 9\lambda + 20 - (1 - \cancel{ i } + \cancel{ i } + 1) \\
&= \lambda^{2} - 9\lambda + 18 \\
&= (\lambda - 6) \cdot (\lambda - 3)
\end{align}
$$

De esta manera, encontramos dos valores propios:
- $\lambda - 6 = 0 \implies \lambda = 6$, con $ma(6) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
-2 & 1 - i \\
1 + i & -1
\end{pmatrix} &\implies \begin{pmatrix}
-2 & 1 - i \\
1 + i & -1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
-1 - i & 1 \\
0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
(-1 - i)x + y = 0
\end{cases} \implies y = (1 + i)x \\
&\implies S_{6} = \{ (x, (1 + i)x) \in \mathbb{R}^{2} : x \in \mathbb{R} \} = [\{ (1, 1 + i) \}]
\end{align}
$$

- $\lambda - 3 = 0 \implies \lambda = 3$, con $ma(3) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
1 & 1 - i \\
1 + i & 2
\end{pmatrix} &\implies \begin{pmatrix}
1 & 1 - i \\
1 + i & 2
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
1 & 1 - i \\
0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x + (1 - i)y = 0
\end{cases} \implies x = (-1 + i)y \\
&\implies S_{3} = \{ ((-1 + i)y, y) \in \mathbb{R}^{2} : y \in \mathbb{R} \} = [\{ (-1 + i, 1) \}]
\end{align}
$$

De esta manera, encontramos los siguientes vectores propios: $(1, 1 + i), (-1 + i, 1)$. Efectivamente, son ortogonales según el producto interno habitual en $\mathbb{C}^{2}$. Resta ver que tienen norma 1:
$$
\begin{align}
||(1, 1 + i)|| &= \sqrt{ 1^{2} + (1 + i)(1 - i) } = \sqrt{ 1 + 1 - i + i + 1 } = \sqrt{ 3 } \\
||(-1 + i, 1)|| &= \sqrt{ (-1 + i)(-1 - i) + 1^{2} } = \sqrt{ 1 + i - i + 1 + 1 } = \sqrt{ 3 }
\end{align}
$$

Entonces, determinamos la siguiente base ortonormal:
$$
\mathcal{B}_{On} = \left\{  \frac{1}{\sqrt{ 3 }} \cdot (1, 1 + i), \frac{1}{\sqrt{ 3 }} \cdot (-1 + i, 1)  \right\} = \left\{  \left( \frac{1}{\sqrt{ 3 }}, \frac{1}{\sqrt{ 3 }} + \frac{1}{\sqrt{ 3 }}i \right), \left( -\frac{1}{\sqrt{ 3 }} + \frac{1}{\sqrt{ 3 }}i, \frac{1}{\sqrt{ 3 }} \right)  \right\}
$$

En conclusión, la matriz $P$ que verifica $P^{-1} A P$ diagonal es:
$$
P = \begin{pmatrix}
\frac{1}{\sqrt{ 3 }} & -\frac{1}{\sqrt{ 3 }} + \frac{1}{\sqrt{ 3 }}i \\
\frac{1}{\sqrt{ 3 }} + \frac{1}{\sqrt{ 3 }}i & \frac{1}{\sqrt{ 3 }}
\end{pmatrix}
$$

#### Parte ii
$$
A = \begin{pmatrix}
3 & -i \\
i & 3
\end{pmatrix}
$$
Determinamos $\det(A - \lambda \cdot \mathbb{I}) = 0$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
3 - \lambda & -i \\
i & 3 - \lambda
\end{pmatrix} \\
&= (3 - \lambda)^{2} - i \cdot (-i) \\
&= \lambda^{2} - 6\lambda + 8 \\
&= (\lambda - 4) \cdot (\lambda - 2)
\end{align}
$$

De esta manera, encontramos dos valores propios:
- $\lambda - 4 = 0 \implies \lambda = 4$, con $ma(4) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
-1 & -i \\
i & -1
\end{pmatrix} &\implies \begin{pmatrix}
-1 & -i \\
i & -1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
1 & i \\
0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x + iy = 0
\end{cases} \implies x = -iy \\
&\implies S_{4} = \{ (-iy, y) \in \mathbb{R}^{2} : y \in \mathbb{R} \} = [\{ (-i, 1) \}]
\end{align}
$$

- $\lambda - 2 = 0 \implies \lambda = 2$, con $ma(2) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
1 & -i \\
i & 1
\end{pmatrix} &\implies \begin{pmatrix}
1 & -i \\
i & 1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
1 & -i \\
0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x - iy = 0
\end{cases} \implies x = iy \\
&\implies S_{2} = \{ (iy, y) \in \mathbb{R}^{2} : y \in \mathbb{R} \} = [\{ (i, 1) \}]
\end{align}
$$

De esta manera, encontramos los siguientes vectores propios: $(-i, 1), (i, 1)$. Efectivamente, son ortogonales según el producto interno habitual en $\mathbb{C}^{2}$. Resta ver que tienen norma 1:
$$
\begin{align}
||(-i, 1)|| &= \sqrt{ (-i) \cdot i + 1^{2} } = \sqrt{ 1 + 1 } = \sqrt{ 2 } \\
||(i, 1)|| &= \sqrt{ i \cdot (-i) + 1^{2} } = \sqrt{ 1 + 1 } = \sqrt{ 2 }
\end{align}
$$

Entonces, determinamos la siguiente base ortonormal:
$$
\mathcal{B}_{On} = \left\{  \frac{1}{\sqrt{ 2 }} \cdot (-i, 1), \frac{1}{\sqrt{ 2 }} \cdot (i, 1)  \right\} = \left\{  \left( -\frac{1}{\sqrt{ 2 }}i, \frac{1}{\sqrt{ 2 }} \right), \left( \frac{1}{\sqrt{ 2 }}i, \frac{1}{\sqrt{ 2 }} \right)  \right\}
$$

En conclusión, la matriz $P$ que verifica $P^{-1} A P$ diagonal es:
$$
P = \begin{pmatrix}
-\frac{1}{\sqrt{ 2 }}i & \frac{1}{\sqrt{ 2 }}i \\
\frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }}
\end{pmatrix}
$$

#### Parte iii
$$
A = \begin{pmatrix}
6 & 2 + 2i \\
2 - 2i & 4
\end{pmatrix}
$$
Determinamos $\det(A - \lambda \cdot \mathbb{I}) = 0$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
6 - \lambda & 2 + 2i \\
2 - 2i & 4 - \lambda
\end{pmatrix} \\
&= (6 - \lambda) \cdot (4 - \lambda) - (2 - 2i) \cdot (2 + 2i) \\
&= \lambda^{2} - 10\lambda + 16 \\
&= (\lambda - 8) \cdot (\lambda - 2)
\end{align}
$$

De esta manera, encontramos dos valores propios:
- $\lambda - 8 = 0 \implies \lambda = 8$, con $ma(8) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
-2 & 2 + 2i \\
2 - 2i & -4
\end{pmatrix} &\implies \begin{pmatrix}
-2 & 2 + 2i \\
2 - 2i & -4
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
-1 & 1 + 1i \\
0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
-x + (1 + 1i)y = 0
\end{cases} \implies x = (1 + 1i)y \\
&\implies S_{8} = \{ ((1 + 1i)i, y) \in \mathbb{R}^{2} : y \in \mathbb{R} \} = [\{ (1 + 1i, 1) \}]
\end{align}
$$

- $\lambda - 2 = 0 \implies \lambda = 2$, con $ma(2) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
4 & 2 + 2i \\
2 - 2i & 2
\end{pmatrix} &\implies \begin{pmatrix}
4 & 2 + 2i \\
2 - 2i & 2
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
1 & \frac{1}{2} + \frac{1}{2}i \\
0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x + \left( \frac{1}{2} + \frac{1}{2}i \right)y = 0
\end{cases} \implies x = \left( -\frac{1}{2} - \frac{1}{2}i \right)y \\
&\implies S_{2} = \left\{  \left( \left( -\frac{1}{2} - \frac{1}{2}i \right)y, y \right) \in \mathbb{R}^{2} : y \in \mathbb{R}  \right\} = \left[ \left\{  \left( -\frac{1}{2} - \frac{1}{2}i, 1 \right)  \right\} \right]
\end{align}
$$

De esta manera, encontramos los siguientes vectores propios: $(1 + 1i, 1), \left( -\frac{1}{2} - \frac{1}{2}i, 1 \right)$. Efectivamente, son ortogonales según el producto interno habitual en $\mathbb{C}^{2}$. Resta ver que tienen norma 1:
$$
\begin{align}
||(1 + 1i, 1)|| &= \sqrt{ (1 + 1i) \cdot (1 - 1i) + 1^{2} } = \sqrt{ 2 + 1 } = \sqrt{ 3 } \\
||\left( -\frac{1}{2} - \frac{1}{2}i, 1 \right)|| &= \sqrt{ \left( -\frac{1}{2} - \frac{1}{2}i \right) \cdot \left( -\frac{1}{2} + \frac{1}{2}i \right) + 1^{2} } = \sqrt{ \frac{1}{2} + 1 } = \frac{\sqrt{ 3 }}{\sqrt{ 2 }}
\end{align}
$$

Entonces, determinamos la siguiente base ortonormal:
$$
\mathcal{B}_{On} = \left\{  \frac{1}{\sqrt{ 3 }} \cdot (1 + 1i, 1), \frac{\sqrt{ 2 }}{\sqrt{ 3 }} \cdot \left( -\frac{1}{2} - \frac{1}{2}i, 1 \right)  \right\} = \left\{  \left( \frac{1}{\sqrt{ 3 }} + \frac{1}{\sqrt{ 3 }}i, \frac{1}{\sqrt{ 3 }} \right), \left( -\frac{1}{\sqrt{ 6 }} - \frac{1}{\sqrt{ 6 }}i, \frac{\sqrt{ 2 }}{\sqrt{ 3 }} \right)  \right\}
$$

En conclusión, la matriz $P$ que verifica $P^{-1} A P$ diagonal es:
$$
P = \begin{pmatrix}
\frac{1}{\sqrt{ 3 }} + \frac{1}{\sqrt{ 3 }}i & -\frac{1}{\sqrt{ 6 }} - \frac{1}{\sqrt{ 6 }}i \\
\frac{1}{\sqrt{ 3 }} & \frac{\sqrt{ 2 }}{\sqrt{ 3 }}
\end{pmatrix}
$$

#### Parte iv
$$
A = \begin{pmatrix}
1 & i & 1 \\
-i & 0 & 0 \\
1 & 0 & 0
\end{pmatrix}
$$
Determinamos $\det(A - \lambda \cdot \mathbb{I}) = 0$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
1 - \lambda & i & 1 \\
-i & -\lambda & 0 \\
1 & 0 & -\lambda
\end{pmatrix} \\
&= (1 - \lambda) \cdot (-\lambda)^{2} + i \cdot (-i\lambda) + (\lambda) \\
&= (1 - \lambda) \cdot (\lambda)^{2} + 2\lambda \\
&= \lambda \cdot ((1 - \lambda) \cdot \lambda + 2) \\
&= \lambda \cdot (\lambda - \lambda^{2} + 2) \\
&= (-\lambda) \cdot (\lambda^{2} - \lambda - 2) \\
&= \lambda \cdot (\lambda - 2) \cdot (\lambda + 1)
\end{align}
$$

De esta manera, encontramos tres valores propios:
- $\lambda - 2 = 0 \implies \lambda = 2$, con $ma(2) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
-1 & i & 1 \\
-i & -2 & 0 \\
1 & 0 & -2
\end{pmatrix} &\implies \begin{pmatrix}
-1 & i & 1 \\
-i & -2 & 0 \\
1 & 0 & -2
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
0 & 1 & i \\
0 & 0 & 0 \\
1 & 0 & -2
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
y + iz = 0 \\
x - 2z = 0
\end{cases} \implies x = 2z \land y = -iz \\
&\implies S_{2} = \{ (2z, -iz, z) \in \mathbb{R}^{3} : z \in \mathbb{R} \} = [\{ (2, -i, 1) \}]
\end{align}
$$

- $\lambda = 0$, con $ma(0) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
1 & i & 1 \\
-i & 0 & 0 \\
1 & 0 & 0
\end{pmatrix} &\implies \begin{pmatrix}
1 & i & 1 \\
-i & 0 & 0 \\
1 & 0 & 0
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
0 & i & 1 \\
0 & 0 & 0 \\
1 & 0 & 0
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
iy + z = 0 \\
x = 0
\end{cases} \implies z = -iy \\
&\implies S_{0} = \{ (0, y, -iy) \in \mathbb{R}^{3} : y \in \mathbb{R} \} = [\{ (0, 1, -i) \}]
\end{align}
$$

- $\lambda + 1 = 0 \implies \lambda = -1$, con $ma(-1) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
2 & i & 1 \\
-i & 1 & 0 \\
1 & 0 & 1
\end{pmatrix} &\implies \begin{pmatrix}
2 & i & 1 \\
-i & 1 & 0 \\
1 & 0 & 1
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
-i & 1 & 0 \\
0 & 0 & 0 \\
1 & 0 & 1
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
-ix + y = 0 \\
x + z = 0
\end{cases} \implies y = ix \land z = -x \\
&\implies S_{2} = \{ (x, ix, -x) \in \mathbb{R}^{3} : x \in \mathbb{R} \} = [\{ (1, i, -1) \}]
\end{align}
$$

De esta manera, encontramos los siguientes vectores propios: $(2, -i, 1), (0, 1, -i), (1, i, -1)$. Efectivamente, son ortogonales según el producto interno habitual en $\mathbb{C}^{2}$. Resta ver que tienen norma 1:
$$
\begin{align}
||(2, -i, 1)|| &= \sqrt{ 2^{2} + (-i) \cdot i + 1^{2} } = \sqrt{ 4 + 1 + 1 } = \sqrt{ 6 } \\
||(0, 1, -i)|| &= \sqrt{ 0^{2} + 1^{2} + (-i) \cdot i } = \sqrt{ 1 + 1 } = \sqrt{ 2 } \\
||(1, i, -1)|| &= \sqrt{ 1^{2} + i \cdot (-i) + (-1)^{2} } = \sqrt{ 1 + 1 + 1 } = \sqrt{ 3 }
\end{align}
$$

Entonces, determinamos la siguiente base ortonormal:
$$
\mathcal{B}_{On} = \left\{  \frac{1}{\sqrt{ 6 }} \cdot (2, -i, 1), \frac{1}{\sqrt{ 2 }} \cdot (0, 1, -i), \frac{1}{\sqrt{ 3 }} \cdot (1, i, -1)  \right\} = \left\{  \left( \frac{2}{\sqrt{ 6 }}, -\frac{1}{\sqrt{ 6 }}i, \frac{1}{\sqrt{ 6 }} \right), \left( 0, \frac{1}{\sqrt{ 2 }}, -\frac{1}{\sqrt{ 2 }}i \right), \left( \frac{1}{\sqrt{ 3 }}, \frac{1}{\sqrt{ 3 }}i, -\frac{1}{\sqrt{ 3 }} \right)  \right\}
$$

En conclusión, la matriz $P$ que verifica $P^{-1} A P$ diagonal es:
$$
P = \begin{pmatrix}
\frac{2}{\sqrt{ 6 }} & 0 & \frac{1}{\sqrt{ 3 }} \\
-\frac{1}{\sqrt{ 6 }}i & \frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 3 }}i \\
\frac{1}{\sqrt{ 6 }} & -\frac{1}{\sqrt{ 2 }}i & -\frac{1}{\sqrt{ 3 }}
\end{pmatrix}
$$

---
## Ejercicio 7
### Parte a
Sabiendo que $A$ es simétrica, de tamaño $n \times n$, y $\lambda_{1}, \lambda_{2}, \dots, \lambda_{n}$ los valores propios asociados a la misma. Por el teorema espectral de matrices simétricas, sabemos que existe una matriz $P$ ortogonal ($P^{-1} = P^{t}$) que verifica $D = P^{-1} A P$, siendo $D$ una matriz diagonal.

Lo importante aquí es que la matriz se puede diagonalizar. Por lo tanto, sea $T$ una transformación lineal tal que $T(x) = Ax$. Entonces, en la base canónica $\mathcal{C}$ la matriz asociada a $T$ es $A$. Por otra parte, por el teorema espectral de transformaciones autoadjuntas (sabemos que $T$ es autoadjunta porque tiene como matriz asociada una simétrica), sabemos que $T$ es diagonalizable (existe una base ortonormal de vectores propios).

De esta manera, tenemos que $_{\mathcal{B}}[T]_{\mathcal{B}}$, con $\mathcal{B}$ base ortonormal de vectores propios, es una matriz diagonal. Por lo tanto, dicha matriz tiene la forma:
$$
D = \begin{pmatrix}
\lambda_{1} & 0 & \dots & 0 \\
0 & \lambda_{2} & \dots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \dots & \lambda_{n} \\
\end{pmatrix}
$$
Entonces, si determinamos el determinante y traza de $D$, tenemos que:
$$
tr(D) = \lambda_{1} + \lambda_{2} + \dots + \lambda_{n}
$$
$$
\det(D) = \lambda_{1} \cdot \lambda_{2} \cdot \dots \cdot \lambda_{n}
$$

Además, sabemos que las matrices $D$ y $A$ son semejantes, ya que ambas están asociadas a la misma transformación en bases diferentes, y por lo tanto existe $P$ (el mismo mencionado en el teorema espectral) que verifica $D = P^{-1} A P$.

Como vimos que las matrices semejantes comparten traza, determinante, polinomio característico, entre otras cosas, concluimos que:
$$
tr(A) = tr(D) = \lambda_{1} + \lambda_{2} + \dots + \lambda_{n}
$$
$$
tr(A) = \det(D) = \lambda_{1} \cdot \lambda_{2} \cdot \dots \cdot \lambda_{n}
$$

### Parte b
#### Parte i
Demostramos en la parte anterior que $D$ y $A$ son semejantes, siendo 
$$
D = \begin{pmatrix}
\lambda_{1} & 0 & \dots & 0 \\
0 & \lambda_{2} & \dots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \dots & \lambda_{n} \\
\end{pmatrix}
$$
Otra de las características compartidas por matrices semejantes es el rango. De esta forma, $rg(A) = rg(D)$.

El rango está dado por la cantidad de filas no nulas de una matriz en su forma reducida. Sabiendo que $D$ está en su forma reducida (pues es diagonal, no es posible anular ninguna otra fila), entonces su rango está dado por la cantidad de valores de la diagonal no nulos.

Entonces, como tenemos $r$ valores no nulos, concluimos que $rg(D) = r$, y por lo tanto, $rg(A) = r$.

#### Parte ii
Verifiquemos que, como $A$ es idempotente, entonces $D$ también lo es:
$$
\begin{align}
D = P^{-1} A P \implies A &= P D P^{-1} \\
&= A^{2} \\
&= (P D P^{-1})(P D P^{-1}) \\
&= P D (P^{-1} P) D P^{-1} \\
&= P D D P^{-1} \\
&= P D^{2} P^{-1} \\
\implies D^{2} &= P^{-1} A^{2} P \\
&= P^{-1} A P \\
&= P^{-1} (P D P^{-1}) P \\
&= (P^{-1} P) D (P^{-1} P) \\
&= D
\end{align}
$$

Como vemos, determinamos que $D$ también es idempotente. Entonces, procedemos a determinar $rg(D)$:
$$
D = \begin{pmatrix}
\lambda_{1} & 0 & \dots & 0 \\
0 & \lambda_{2} & \dots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \dots & \lambda_{n} \\
\end{pmatrix} \land D^{2} = D \implies \begin{pmatrix}
\lambda_{1} & 0 & \dots & 0 \\
0 & \lambda_{2} & \dots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \dots & \lambda_{n} \\
\end{pmatrix} = \begin{pmatrix}
\lambda_{1}^{2} & 0 & \dots & 0 \\
0 & \lambda_{2}^{2} & \dots & 0 \\
\vdots & \vdots & \ddots & \vdots \\
0 & 0 & \dots & \lambda_{n}^{2} \\
\end{pmatrix}
$$
Por lo tanto (considerando también que en la parte anterior establecimos que solo los primeros $r$ elementos son no nulos) necesariamente $\lambda_{i} = \lambda_{i}^{2} \implies \lambda_{i} = 1, \forall i \in \{ 1, \dots, r \}$.

El rango sigue siendo el mismo que en la parte anterior, puesto que tenemos la misma cantidad de filas no nulas en su forma reducida: $tr(D) = r$. Sin embargo, si pasamos a analizar la traza, encontramos una coincidencia:
$$
tr(D) = \lambda_{1} + \lambda_{2} + \dots + \lambda_{r} + \underbrace{ \lambda_{r + 1} + \dots + \lambda_{n} }_{ \text{Son nulos} } = \underbrace{ 1 + 1 + \dots + 1 }_{ r \text{ términos} } = r
$$

En conclusión, $rg(D) = tr(D) = r$, y como $D$ y $A$ son semejantes comparten rango y traza, por lo que $rg(A) = tr(A) = r$.

---
## Ejercicio 8
Tenemos que determinar que par de vectores propios son base de $S_{\mu}$. Una forma de analizarlo es verificar cuales son ortogonales a $(1, 1, 0, 0)$ y $(1, 1, 1, 1)$, ya que vectores de espacios propios diferentes son ortogonales entre si. La otra forma sería considerar el teorema de las dimensiones para matrices simétricas, sabiendo que existe $P$ ortogonal ($P^{-1} = P^{t}$) tal que $D = P^{-1} A P$, con $D$ diagonal.

Comenzamos probando vectores que estén en varias opciones:
$$
\langle (0, 1, -1, 0), (1, 1, 0, 0) \rangle = 1 \cdot 1 = 1 \neq 0
$$
Entonces, las opciones a y b quedan descartadas.
$$
\langle (-1, 0, 0, 1), (1, 1, 0, 0) \rangle = (-1) \cdot 1 = -1 \neq 0
$$
De esta manera, también descartamos las opciones c y d.

En conclusión, la única opción válida es la e. Verificamos:
$$
\langle (1, -1, 0, 0), (1, 1, 0, 0) \rangle = 1 \cdot 1 + (-1) \cdot 1 = 1 - 1 = 0
$$
$$
\langle (1, -1, 0, 0), (1, 1, 1, 1) \rangle = 1 \cdot 1 + (-1) \cdot 1 = 1 - 1 = 0
$$
$$
\langle (0, 0, 1, -1), (1, 1, 0, 0) \rangle = 0
$$
$$
\langle (0, 0, 1, -1), (1, 1, 1, 1) \rangle = 1 \cdot 1 + (-1) \cdot 1 = 1 - 1 = 0
$$

En conclusión, $\mathcal{B} = \{ (1, -1, 0, 0), (0, 0, 1, -1) \}$ es una base de $S_{\mu}$.

---
## Ejercicio 9
Sabemos que $T$ es autoadjunto y $S$ es invariante por $T$.

Por el teorema espectral para operadores autoadjuntos, sabemos que existe una base ortonormal de $V$ formada por vectores propios de $T$. Denotemos $\mathcal{B} = \{ v_{1}, v_{2}, \dots, v_{n} \}$ a dicha base.

Además, como sabemos que si $S$ es invariante por $T$, entonces $S^{\perp}$ es invariante por $T^{*}$, como $T = T^{*}$, entonces encontramos dos espacios complementarios que son invariantes bajo $T$.

Es así que, sabiendo que $S \oplus S^{\perp} = V$, entonces $S \oplus S^{\perp} = [\{ v_{1}, v_{2}, \dots, v_{n} \}]$.

Ahora, podemos reordenar los vectores de $\mathcal{B}$ de tal forma que $v_{1}, \dots, v_{r} \in S$ y $v_{r + 1}, \dots, v_{n} \in S^{\perp}$.

De esta forma, tenemos que
$$
\begin{align}
S \oplus S^{\perp} &= [\underbrace{ \{ v_{1}, \dots, v_{r} \} }_{ \in S } \cup \underbrace{ \{ v_{r + 1}, \dots, v_{n} \} }_{ \in S^{\perp} }] \\
&= \underbrace{ [\{ v_{1}, \dots, v_{r} \}] }_{ = S } \oplus \underbrace{ [\{ v_{r + 1}, \dots, v_{n} \}] }_{ = S^{\perp} }
\end{align}
$$
En conclusión, a partir de la base $\mathcal{B} = \{ v_{1}, v_{2}, \dots, v_{n} \} \subset V$, determinamos la existencia de una base ortonormal de $S$ formada por vectores propios de $T$ $\{ v_{1}, \dots, v_{r} \} \subset S$.

---
## Ejercicio 10
En este caso, los operadores se diagonalizan en una base, en la cual los vectores $u_{2}$ y $u_{3}$ no son ortogonales entre si. Por lo tanto, necesariamente tienen que estar asociados al mismo valor propio (vimos que vectores propios asociados a diferentes valores propios necesariamente son ortogonales cuando trabajamos con transformaciones lineales autoadjuntas).

De esta forma, descartamos directamente que $S$ sea autoadjunta, ya que $u_{2} \in S_{3}$ y $u_{3} \in S_{5}$, pero $\langle u_{2}, u_{3} \rangle = \frac{1}{2} \neq 0$.

Resta verificar que:
- Todas las raíces del polinomio caracterísitco de $T$ son reales (lo son ya que es diagonalizable).
- $T$ se diagonaliza en una base ortonormal.

Determinamos la base ortonormal (siendo el único producto interno no nulo el de $u_{2}$ y $u_{3}$):
$$
\begin{align}
u_{3}' &= u_{3} - \frac{\langle u_{3}, u_{2} \rangle}{\langle u_{2}, u_{2} \rangle} \cdot u_{2} \\
&= u_{3} - \frac{1}{2\langle u_{2}, u_{2} \rangle} \cdot u_{2}
\end{align}
$$
Verificamos que sea ortogonal a $u_{1}$:
$$
\begin{align}
\langle u_{1}, u_{3} - \frac{1}{2\langle u_{2}, u_{2} \rangle} \cdot u_{2} \rangle &= \langle u_{1}, u_{3} \rangle - \langle u_{1}, \frac{1}{2\langle u_{2}, u_{2} \rangle} \cdot u_{2} \rangle \\
&= \underbrace{ \langle u_{1}, u_{3} \rangle }_{ = 0 } - \overline{\frac{1}{2\langle u_{2}, u_{2} \rangle}} \cdot \underbrace{ \langle u_{1}, u_{2} \rangle }_{ = 0 } \\
&= 0
\end{align}
$$

De esta manera, determinamos una base ortogonal. Ahora, resta dividir cada vector por su norma y tenemos una base ortonormal formada por vectores propios, en la cual la matriz asociada a $T$ es diagonal.

En conclusión, $T$ es un operador lineal, pero $S$ no lo es.

---
## Ejercicio 11
Por el punto b, sabemos que $\det(T) = -48$. Como el determinante es compartido por matrices semejantes, entonces consideremos la matriz diagonal $D$ (la cual sabemos que existe ya que $T$ es autoadjunto), cuyo determinante está dado por el producto de los elementos de la diagonal (que son los valores propios asociados a $T$ considerando su multiplicidad).

Por el punto a, sabemos que $U = \{ (x, y, z) \in \mathbb{R}^{3} : 3x + 2z = 0 \}$ es un subespacio invariante bajo $T$, parte del espacio propio asociado al valor propio 4.

Determinemos la forma de los vectores que forman parte de dicho subespacio:
$$
\begin{align}
U &= \{ (x, y, z) \in \mathbb{R}^{3} : 3x + 2z = 0 \} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : -\frac{3}{2}x = z  \right\} \\
&= \left\{  \left( x, y, -\frac{3}{2}x \right) \in \mathbb{R}^{3} : x, y \in \mathbb{R}  \right\} \\
&= \left[ \left\{  \left( 1, 0, -\frac{3}{2} \right), (0, 1, 0)  \right\} \right]
\end{align}
$$

De esta manera, sabemos que la multiplicidad algebraica de 4 es al menos 2 (pudiendo ser como máximo 3, o existiendo otro valor propio con multiplicidad 1).

Ahora, consideremos las ideas desarrolladas en ambos puntos a la vez:
$$
\det(T) = \det(D) = \lambda_{1} \cdot \lambda_{2} \cdot \lambda_{3} = 4^{2} \cdot \lambda_{3} = 16 \cdot \lambda_{3} = -48
$$

Es así que podemos despejar el valor del valor propio restante:
$$
16 \cdot \lambda_{3} = -48 \implies \lambda_{3} = -\frac{48}{16} = -3
$$

Entonces, $T$ tiene como valores propios 4 y -3, con $ma(4) = mg(4) = 2$ y $ma(-3) = mg(-3) = 1$.

Ahora, $(3, 0, 2)$ no pertenece a $U$, ya que $3 \cdot 3 + 2 \cdot 2 = 13 \neq 0$. Entonces, determinamos que $(3, 0, 2) \in S_{-3}$.

En conclusión:
$$
T(3, 0, 2) = -3 \cdot (3, 0, 2) = (-9, 0, -6)
$$

---
## Ejercicio 12
Comenzamos por el operador $T$:
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
1 & 1 & 0 & 0 \\
1 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix}
$$
Desarrollamos el determinante $\det(T - \lambda \cdot \mathbb{I})$:
$$
\begin{align}
\det(T - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
1 - \lambda & 1 & 0 & 0 \\
1 & 1 - \lambda & 0 & 0 \\
0 & 0 & 1 - \lambda & 0 \\
0 & 0 & 0 & 1 - \lambda
\end{pmatrix} \\
&= (1 - \lambda)^{4} - 1 \cdot (1 - \lambda)^{2} \\
&= (1 - \lambda)^{2} \cdot ((1 - \lambda)^{2} - 1) \\
&= (1 - \lambda)^{2} \cdot (\lambda^{2} - 2\lambda) \\
&= -\lambda \cdot (\lambda - 1)^{2} \cdot (\lambda - 2)
\end{align}
$$

De esta manera, encontramos tres valores propios:
- $-\lambda = 0 \implies \lambda = 0$, con $ma(0) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
1 & 1 & 0 & 0 \\
1 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix} &\implies \begin{pmatrix}
1 & 1 & 0 & 0 \\
1 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
1 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x + y = 0 \\
z = 0 \\
t = 0
\end{cases} \implies y = -x \\
&\implies S_{0} = \{ (x, -x, 0, 0) \in \mathbb{R}^{4} : x \in \mathbb{R} \} = [\{ (1, -1, 0, 0) \}]
\end{align}
$$

- $\lambda - 1 = 0 \implies \lambda = 1$, con $ma(1) = 2$.
$$
\begin{align}
Ker\begin{pmatrix}
0 & 1 & 0 & 0 \\
1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0
\end{pmatrix} &\implies \begin{pmatrix}
0 & 1 & 0 & 0 \\
1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x = 0 \\
y = 0
\end{cases} \implies z \text{ es libre}, t \text{ es libre} \\
&\implies S_{1} = \{ (0, 0, z, t) \in \mathbb{R}^{4} : z, t \in \mathbb{R} \} = [\{ (0, 0, 1, 0), (0, 0, 0, 1) \}]
\end{align}
$$

- $\lambda - 2 = 0 \implies \lambda = 2$, con $ma(2) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
-1 & 1 & 0 & 0 \\
1 & -1 & 0 & 0 \\
0 & 0 & -1 & 0 \\
0 & 0 & 0 & -1
\end{pmatrix} &\implies \begin{pmatrix}
-1 & 1 & 0 & 0 \\
1 & -1 & 0 & 0 \\
0 & 0 & -1 & 0 \\
0 & 0 & 0 & -1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
0 & 0 & 0 & 0 \\
1 & -1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x - y = 0 \\
z = 0 \\
t = 0
\end{cases} \implies y = x \\
&\implies S_{2} = \{ (x, x, 0, 0) \in \mathbb{R}^{4} : x \in \mathbb{R} \} = [\{ (1, 1, 0, 0) \}]
\end{align}
$$

De esta manera, encontramos los siguientes vectores propios: $(0, 0, 1, 0), (0, 0, 0, 1), (1, 1, 0, 0), (1, -1, 0, 0)$.

Ahora, pasamos al siguiente operador:
$$
_{\mathcal{C}}(S)_{\mathcal{C}} = \begin{pmatrix}
0 & -2 & 0 & 0 \\
-2 & 0 & 0 & 0 \\
0 & 0 & 2 & 0 \\
0 & 0 & 0 & -2
\end{pmatrix}
$$
Desarrollamos el determinante $\det(S - \lambda \cdot \mathbb{I})$:
$$
\begin{align}
\det(S - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
-\lambda & -2 & 0 & 0 \\
-2 & -\lambda & 0 & 0 \\
0 & 0 & 2 - \lambda & 0 \\
0 & 0 & 0 & -2 - \lambda
\end{pmatrix} \\
&= \lambda^{2} \cdot (2 - \lambda) \cdot (-2 - \lambda) + 2 \cdot (-2) \cdot (2 - \lambda) \cdot (-2 - \lambda) \\
&= \lambda^{2} \cdot (2 - \lambda) \cdot (-2 - \lambda) - 4 \cdot (2 - \lambda) \cdot (-2 - \lambda) \\
&= (2 - \lambda) \cdot (-2 - \lambda) \cdot (\lambda^{2} - 4) \\
&= (2 - \lambda) \cdot (-2 - \lambda) \cdot (\lambda - 2) \cdot (\lambda + 2) \\
&= (\lambda - 2)^{2} \cdot (\lambda + 2)^{2}
\end{align}
$$

De esta manera, encontramos dos valores propios:
- $\lambda - 2 = 0 \implies \lambda = 2$, con $ma(2) = 2$
$$
\begin{align}
Ker\begin{pmatrix}
-2 & -2 & 0 & 0 \\
-2 & -2 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & -4
\end{pmatrix} &\implies \begin{pmatrix}
-2 & -2 & 0 & 0 \\
-2 & -2 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & -4
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
1 & 1 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x + y = 0 \\
t = 0
\end{cases} \implies y = -x \land z \text{ es libre} \\
&\implies S_{2} = \{ (x, -x, z, 0) \in \mathbb{R}^{4} : x, z \in \mathbb{R} \} = [\{ (1, -1, 0, 0), (0, 0, 1, 0) \}]
\end{align}
$$

- $\lambda + 2 = 0 \implies \lambda = -2$, con $ma(-2) = 2$
$$
\begin{align}
Ker\begin{pmatrix}
2 & -2 & 0 & 0 \\
-2 & 2 & 0 & 0 \\
0 & 0 & 4 & 0 \\
0 & 0 & 0 & 0
\end{pmatrix} &\implies \begin{pmatrix}
2 & -2 & 0 & 0 \\
-2 & 2 & 0 & 0 \\
0 & 0 & 4 & 0 \\
0 & 0 & 0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
1 & -1 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x - y = 0 \\
z = 0
\end{cases} \implies y = x \land t \text{ es libre} \\
&\implies S_{-2} = \{ (x, x, 0, t) \in \mathbb{R}^{4} : x, t \in \mathbb{R} \} = [\{ (1, 1, 0, 0), (0, 0, 0, 1) \}]
\end{align}
$$

De esta manera, encontramos los siguientes vectores propios: $(1, -1, 0, 0), (0, 0, 1, 0), (1, 1, 0, 0), (0, 0, 0, 1)$.


Ahora, comparemos ambos conjuntos y veamos que vectores tenemos en común:
$$
\{ (0, 0, 1, 0), (0, 0, 0, 1), (1, 1, 0, 0), (1, -1, 0, 0) \}
$$
$$
\{ (1, -1, 0, 0), (0, 0, 1, 0), (1, 1, 0, 0), (0, 0, 0, 1) \}
$$
Como vemos, tienen todos los vectores en común.

En conclusión, una base de $\mathbb{R}^{4}$ formada por vectores propios de ambos operadores es:
$$
\{ (0, 0, 1, 0), (0, 0, 0, 1), (1, 1, 0, 0), (1, -1, 0, 0) \}
$$

---
## Ejercicio 13

LO SALTAMOS POR AHORA.

---
## Ejercicio 14
### Parte a
Sabemos que $(T + S)^{*} = T^{*} + S^{*} = T + S$, y $(T \circ S)^{*} = S^{*} \circ T^{*} = S \circ T$.

$T$ y $S$ son autoadjuntas, por lo que aplicando el teorema espectral para transformaciones autoadjuntas, sabemos que existe una base autoadjunta $\mathcal{B} = \{ v_{1}, \dots, v_{n} \}$ (una para ambas, ya que ambas comparten espacios vectoriales de partida y llegada y conmutan) que verifica:
$$
_{\mathcal{B}}(T)_{\mathcal{B}} = \begin{pmatrix}
\alpha_{1} & \dots & 0 \\
\vdots & \ddots & \vdots \\
0 & \dots & \alpha_{n}
\end{pmatrix}
$$
$$
_{\mathcal{B}}(S)_{\mathcal{B}} = \begin{pmatrix}
\beta_{1} & \dots & 0 \\
\vdots & \ddots & \vdots \\
0 & \dots & \beta_{n}
\end{pmatrix}
$$

Entonces, podemos definir $e^{T}$ y $e^{S}$ como
$$
_{\mathcal{B}}(e^{T})_{\mathcal{B}} = \begin{pmatrix}
e^{\alpha_{1}} & \dots & 0 \\
\vdots & \ddots & \vdots \\
0 & \dots & e^{\alpha_{n}}
\end{pmatrix}
$$
$$
_{\mathcal{B}}(e^{S})_{\mathcal{B}} = \begin{pmatrix}
e^{\beta_{1}} & \dots & 0 \\
\vdots & \ddots & \vdots \\
0 & \dots & e^{\beta_{n}}
\end{pmatrix}
$$

De esta forma, podemos definir $e^{T + S}$ considerando que
$$
_{\mathcal{B}}(T + S)_{\mathcal{B}} = \begin{pmatrix}
\alpha_{1} + \beta_{1} & \dots & 0 \\
\vdots & \ddots & \vdots \\
0 & \dots & \alpha_{n} + \beta_{n}
\end{pmatrix}
$$
Entonces:
$$
_{\mathcal{B}}(e^{T + S})_{\mathcal{B}} = \begin{pmatrix}
e^{\alpha_{1} + \beta_{1}} & \dots & 0 \\
\vdots & \ddots & \vdots \\
0 & \dots & e^{\alpha_{n} + \beta_{n}}
\end{pmatrix} = \begin{pmatrix}
e^{\alpha_{1}} \cdot e^{\beta_{1}} & \dots & 0 \\
\vdots & \ddots & \vdots \\
0 & \dots & e^{\alpha_{n}} \cdot e^{\beta_{n}}
\end{pmatrix}
$$
Ahora, consideremos que la matriz asociada a la composición se estudia como el producto de las matrices asociadas individualmente:
$$
\begin{align}
_{\mathcal{B}}(e^{T} \circ e^{S})_{\mathcal{B}} &= _{\mathcal{B}}(e^{T})_{\mathcal{B}} \cdot _{\mathcal{B}}(e^{S})_{\mathcal{B}} \\
&= \begin{pmatrix}
e^{\alpha_{1}} & \dots & 0 \\
\vdots & \ddots & \vdots \\
0 & \dots & e^{\alpha_{n}}
\end{pmatrix} \cdot \begin{pmatrix}
e^{\beta_{1}} & \dots & 0 \\
\vdots & \ddots & \vdots \\
0 & \dots & e^{\beta_{n}}
\end{pmatrix} \\
&= \begin{pmatrix}
e^{\alpha_{1}} \cdot e^{\beta_{1}} & \dots & 0 \\
\vdots & \ddots & \vdots \\
0 & \dots & e^{\alpha_{n}} \cdot e^{\beta_{n}}
\end{pmatrix} \\
&= \begin{pmatrix}
e^{\alpha_{1} + \beta_{1}} & \dots & 0 \\
\vdots & \ddots & \vdots \\
0 & \dots & e^{\alpha_{n} + \beta_{n}}
\end{pmatrix}
\end{align}
$$

En conclusión, logramos determinar que $_{\mathcal{B}}(e^{T + S})_{\mathcal{B}} = _{\mathcal{B}}(e^{T} \circ e^{S})_{\mathcal{B}}$ para una base ortonormal cualquiera, y por lo tanto $e^{T + S} = e^{T} \circ e^{S}$

### Parte b
$$
T(x, y, z) = (2x - 2z, 2y, -2x - z)
$$
Calculamos las imágenes de la base canónica $\mathcal{C} = \{ (1, 0, 0), (0, 1, 0), (0, 0, 1) \}$:
$$
\begin{align}
T(1, 0, 0) = (2, 0, -2) &\implies coord_{\mathcal{C}}(T(1, 0, 0)) = (2, 0, -2) \\
T(0, 1, 0) = (0, 2, 0) &\implies coord_{\mathcal{C}}(T(0, 1, 0)) = (0, 2, 0) \\
T(0, 0, 1) = (-2, 0, -1) &\implies coord_{\mathcal{C}}(T(0, 0, 1)) = (-2, 0, -1)
\end{align}
$$
Entonces, la matriz asociada a $T$ en la base canónica $\mathcal{C}$ es:
$$
_{\mathcal{C}}(T)_{\mathcal{C}} = \begin{pmatrix}
2 & 0 & -2 \\
0 & 2 & 0 \\
-2 & 0 & -1
\end{pmatrix}
$$

Determinamos $\det(T - \lambda \cdot \mathbb{I}) = 0$:
$$
\begin{align}
\det(T - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
2 - \lambda & 0 & -2 \\
0 & 2 - \lambda & 0 \\
-2 & 0 & -1 - \lambda
\end{pmatrix} \\
&= (2 - \lambda)^{2} \cdot (-1 - \lambda) - 2 \cdot (2 - \lambda) \cdot 2 \\
&= (2 - \lambda) \cdot ((2 - \lambda) \cdot (-1 - \lambda) - 4) \\
&= (2 - \lambda) \cdot (\lambda^{2} - \lambda - 6) \\
&= (2 - \lambda) \cdot (\lambda - 3) \cdot (\lambda + 2)
\end{align}
$$

De esta manera, encontramos tres valores propios:
- $\lambda - 3 = 0 \implies \lambda = 3$, con $ma(3) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
-1 & 0 & -2 \\
0 & -1 & 0 \\
-2 & 0 & -4
\end{pmatrix} &\implies \begin{pmatrix}
-1 & 0 & -2 \\
0 & -1 & 0 \\
-2 & 0 & -4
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
1 & 0 & 2 \\
0 & 1 & 0 \\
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
x + 2z = 0 \\
y = 0
\end{cases} \implies x = -2z \\
&\implies S_{3} = \{ (-2z, 0, z) \in \mathbb{R}^{3} : z \in \mathbb{R} \} = [\{ (-2, 0, 1) \}]
\end{align}
$$

- $2 - \lambda = 0 \implies \lambda = 2$, con $ma(2) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
0 & 0 & -2 \\
0 & 0 & 0 \\
-2 & 0 & -3
\end{pmatrix} &\implies \begin{pmatrix}
0 & 0 & -2 \\
0 & 0 & 0 \\
-2 & 0 & -3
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
0 & 0 & 1 \\
0 & 0 & 0 \\
1 & 0 & 0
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
z = 0 \\
x = =
\end{cases} \implies y \text{ es libre} \\
&\implies S_{2} = \{ (0, y, 0) \in \mathbb{R}^{3} : y \in \mathbb{R} \} = [\{ (0, 1, 0) \}]
\end{align}
$$

- $\lambda + 2 = 0 \implies \lambda = -2$, con $ma(-2) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
4 & 0 & -2 \\
0 & 4 & 0 \\
-2 & 0 & 1
\end{pmatrix} &\implies \begin{pmatrix}
4 & 0 & -2 \\
0 & 4 & 0 \\
-2 & 0 & 1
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
2 & 0 & -1 \\
0 & 1 & 0 \\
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
2x - z = 0 \\
y = 0
\end{cases} \implies z = 2x \\
&\implies S_{-2} = \{ (x, 0, 2x) \in \mathbb{R}^{3} : x \in \mathbb{R} \} = [\{ (1, 0, 2) \}]
\end{align}
$$

De esta manera, encontramos los siguientes vectores propios: $(-2, 0, 1), (0, 1, 0), (1, 0, 2)$.

Entonces, considerando la base ortonormal $\mathcal{B} = \left\{  \frac{1}{\sqrt{ 5 }}(-2, 0, 1), (0, 1, 0), \frac{1}{\sqrt{ 5 }}(1, 0, 2)  \right\}$, determinamos que la matriz asociada a $T$ en dicha base es:
$$
_{\mathcal{B}}(T)_{\mathcal{B}} = \begin{pmatrix}
3 & 0 & 0 \\
0 & 2 & 0 \\
0 & 0 & -2
\end{pmatrix}
$$

De esta forma, tendríamos que la transformación $T$ se diagonaliza en una base ortonormal (obtuvimos una base ortonormal formada por vectores propios de $T$), lo que prueba que la transformación es autoadjunta.

Finalmente, determinamos $e^{T}$. Sabemos que:
$$
_{\mathcal{B}}(e^{T})_{\mathcal{B}} = \begin{pmatrix}
e^{3} & 0 & 0 \\
0 & e^{2} & 0 \\
0 & 0 & e^{-2}
\end{pmatrix}
$$

Ahora, queremos obtener la transformación en la base canónica, para lo que utilizaremos el teorema espectral para matrices simétricas:
$$
_{\mathcal{C}}(e^{T})_{\mathcal{C}} = \space_{\mathcal{C}}(Id)_{\mathcal{B}} \cdot \space_{\mathcal{B}}(e^{T})_{\mathcal{B}} \cdot \space_{\mathcal{B}}(Id)_{\mathcal{C}}
$$
Siendo $_{\mathcal{C}}(Id)_{\mathcal{B}} = P$ y $_{\mathcal{B}}(Id)_{\mathcal{C}} = P^{-1} = P^{t}$.

Entonces, podemos formar $P$ con los vectores de la base ortonormal considerada:
$$
P = \begin{pmatrix}
-\frac{2}{\sqrt{ 5 }} & 0 & \frac{1}{\sqrt{ 5 }} \\
0 & 1 & 0 \\
\frac{1}{\sqrt{ 5 }} & 0 & \frac{2}{\sqrt{ 5 }}
\end{pmatrix} \implies P^{-1} = P^{t} = \begin{pmatrix}
-\frac{2}{\sqrt{ 5 }} & 0 & \frac{1}{\sqrt{ 5 }} \\
0 & 1 & 0 \\
\frac{1}{\sqrt{ 5 }} & 0 & \frac{2}{\sqrt{ 5 }}
\end{pmatrix}
$$

De esta manera:
$$
\begin{align}
_{\mathcal{C}}(e^{T})_{\mathcal{C}} &= \begin{pmatrix}
-\frac{2}{\sqrt{ 5 }} & 0 & \frac{1}{\sqrt{ 5 }} \\
0 & 1 & 0 \\
\frac{1}{\sqrt{ 5 }} & 0 & \frac{2}{\sqrt{ 5 }}
\end{pmatrix} \cdot \begin{pmatrix}
e^{3} & 0 & 0 \\
0 & e^{2} & 0 \\
0 & 0 & e^{-2}
\end{pmatrix} \cdot \begin{pmatrix}
-\frac{2}{\sqrt{ 5 }} & 0 & \frac{1}{\sqrt{ 5 }} \\
0 & 1 & 0 \\
\frac{1}{\sqrt{ 5 }} & 0 & \frac{2}{\sqrt{ 5 }}
\end{pmatrix} \\
&= \begin{pmatrix}
-\frac{2}{\sqrt{ 5 }} & 0 & \frac{1}{\sqrt{ 5 }} \\
0 & 1 & 0 \\
\frac{1}{\sqrt{ 5 }} & 0 & \frac{2}{\sqrt{ 5 }}
\end{pmatrix} \cdot \begin{pmatrix}
-\frac{2}{\sqrt{ 5 }}e^{3} & 0 & \frac{1}{\sqrt{ 5 }}e^{3} \\
0 & e^{2} & 0 \\
\frac{1}{\sqrt{ 5 }}e^{-2} & 0 & \frac{2}{\sqrt{ 5 }}e^{-2}
\end{pmatrix} \\
&= \begin{pmatrix}
\frac{4}{5}e^{3} + \frac{1}{5}e^{-2} & 0 & -\frac{2}{5}e^{3} + \frac{2}{5}e^{-2} \\
0 & e^{2} & 0 \\
-\frac{2}{5}e^{3} + \frac{2}{5}e^{-2} & 0 & \frac{1}{5}e^{3} + \frac{4}{5}e^{-2}
\end{pmatrix}
\end{align}
$$

En conclusión, determinamos que
$$
\begin{align}
e^{T(1, 0, 0)} &= \left( \frac{4}{5}e^{3} + \frac{1}{5}e^{-2}, 0, -\frac{2}{5}e^{3} + \frac{2}{5}e^{-2} \right) \\
e^{T(0, 1, 0)} &= (0, e^{2}, 0) \\
e^{T(0, 0, 1)} &= \left( -\frac{2}{5}e^{3} + \frac{2}{5}e^{-2}, 0, \frac{1}{5}e^{3} + \frac{4}{5}e^{-2} \right)
\end{align} \implies e^{T(x, y, z)} = \left( \left( \frac{4}{5}e^{3} + \frac{1}{5}e^{-2} \right)x + \left( -\frac{2}{5}e^{3} + \frac{2}{5}e^{-2} \right)z, e^{2}y, \left( -\frac{2}{5}e^{3} + \frac{2}{5}e^{-2} \right)x + \left( \frac{1}{5}e^{3} + \frac{4}{5}e^{-2} \right)z \right)
$$

---
# 4 - Formas cuadráticas
## Ejercicio 15
Por el teorema espectral para matrices simétricas, sabemos que existe $P$ ortogonal tal que $D = P^{t} A P$. De esta manera, buscamos diagonalizar la matriz, determinando sus valores propios (cosa que es posible por el teorema mencionado). Luego, en base a los signos de los valores propios, aplicamos un teorema que nos permite clasificar la forma cuadrática asociada a la matriz $A$ estudiando la matriz $D$, o la forma reducida de la forma cuadrática (la cual es más sencilla por su cualidad diagonal).

### Parte i
$$
A = \begin{pmatrix}
2 & 1 \\
1 & 2
\end{pmatrix}
$$
Determinamos $\det(A - \lambda \cdot \mathbb{I}) = 0$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
2 - \lambda & 1 \\
1 & 2 - \lambda
\end{pmatrix} \\
&= (2 - \lambda)^{2} - 1 \\
&= \lambda^{2} - 4\lambda + 4 - 1 \\
&= \lambda^{2} - 4\lambda + 3 \\
&= (\lambda - 3) \cdot (\lambda - 1)
\end{align}
$$

De esta manera, encontramos dos valores propios:
- $\lambda - 3 = 0 \implies \lambda = 3$, con $ma(3) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
-1 & 1 \\
1 & -1
\end{pmatrix} &\implies \begin{pmatrix}
-1 & 1 \\
1 & -1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
0 & 0 \\
1 & -1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x - y = 0
\end{cases} \implies y = x \\
&\implies S_{3} = \{ (x, x) \in \mathbb{R}^{2} : x \in \mathbb{R} \} = [\{ (1, 1) \}]
\end{align}
$$

- $\lambda - 1 = 0 \implies \lambda = 1$, con $ma(1) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
1 & 1 \\
1 & 1
\end{pmatrix} &\implies \begin{pmatrix}
1 & 1 \\
1 & 1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
1 & 1 \\
0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y
\end{pmatrix} = \begin{pmatrix}
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x + y = 0
\end{cases} \implies y = -x \\
&\implies S_{1} = \{ (x, -x) \in \mathbb{R}^{2} : x \in \mathbb{R} \} = [\{ (1, -1) \}]
\end{align}
$$

De esta manera, encontramos los siguientes vectores propios: $(1, 1), (1, -1)$. Efectivamente, son ortogonales según el producto interno habitual en $\mathbb{C}^{2}$. Resta ver que tienen norma 1:
$$
||(1, 1)|| = ||(1, -1)|| = \sqrt{ 1^{2} + 1^{2} } = \sqrt{ 1 + 1 } = \sqrt{ 2 } 
$$

Entonces, determinamos la siguiente base ortonormal:
$$
\mathcal{B}_{On} = \left\{  \frac{1}{\sqrt{ 2 }} \cdot (1, 1), \frac{1}{\sqrt{ 2 }} \cdot (1, -1)  \right\} = \left\{  \left( \frac{1}{\sqrt{ 2 }}, \frac{1}{\sqrt{ 2 }} \right), \left( \frac{1}{\sqrt{ 2 }}, -\frac{1}{\sqrt{ 2 }} \right)  \right\}
$$

En conclusión, la matriz $P$ que verifica $P^{-1} A P$ diagonal es:
$$
P = \begin{pmatrix}
\frac{1}{\sqrt{ 2 }} & \frac{1}{\sqrt{ 2 }}  \\
\frac{1}{\sqrt{ 2 }} & -\frac{1}{\sqrt{ 2 }}
\end{pmatrix}
$$

Finalmente, clasificamos la forma cuadrática asociada a $A$, considerando los signos de los valores propios.

Según teorema enunciado, la forma reducida de la forma cuadrática considerando el cambio de variable $\vec{x'} = P^{t}\vec{x}$ es:
$$
q_{1}' = 3x'^{2} + y'^{2}
$$

Entonces, como todos los valores propios (3, 1) son positivos no nulos, entonces la forma cuadrática asociada a $A$ es definida positiva.

### Parte iv
$$
A = \begin{pmatrix}
2 & -4 & 2 \\
-4 & 2 & -2 \\
2 & -2 & 1
\end{pmatrix}
$$
Determinamos $\det(A - \lambda \cdot \mathbb{I}) = 0$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
2 - \lambda & -4 & 2 \\
-4 & 2 - \lambda & -2 \\
2 & -2 & 1 - \lambda
\end{pmatrix} \\
&= (2 - \lambda) \cdot ((2 - \lambda) \cdot (1 - \lambda) - 4) + 4 \cdot ((-4) \cdot (1 - \lambda) + 4) + 2 \cdot (8 - 2 \cdot (2 - \lambda)) \\
&= (-\lambda + 2) \cdot (\lambda^{2} - 3\lambda - 2) + 16\lambda + 8 + 4\lambda \\
&= -\lambda^{3} + 3\lambda^{2} + 2\lambda + 2\lambda^{2} - 6\lambda - 4 + 20\lambda + 8 \\
&= -\lambda^{3} + 5\lambda^{2} + 16\lambda + 4 \\
&= -(\lambda^{3} - 5\lambda^{2} - 16\lambda - 4) \\
&= -(\lambda + 2) \cdot (\lambda^{2} - 7\lambda - 2)
\end{align}
$$
PARECE QUE LAS RAÍCES NO SON ENTERAS, ASÍ QUE PASO DE CONTINUARLO.

### Parte vi
$$
A = \begin{pmatrix}
1 & -1 & 0 & 0 \\
-1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 2
\end{pmatrix}
$$
Determinamos $\det(A - \lambda \cdot \mathbb{I}) = 0$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
1 - \lambda & -1 & 0 & 0 \\
-1 & -\lambda & 0 & 0 \\
0 & 0 & -\lambda & 0 \\
0 & 0 & 0 & 2 - \lambda
\end{pmatrix} \\
&= (1 - \lambda) \cdot (-\lambda)^{2} \cdot (2 - \lambda) + 1 \cdot (-1) \cdot (-\lambda) \cdot (2 - \lambda) \\
&= (-\lambda) \cdot (2 - \lambda) \cdot ((1 - \lambda) \cdot (-\lambda) + 1 \cdot (-1)) \\
&= (-\lambda) \cdot (2 - \lambda) \cdot (\lambda^{2} - \lambda - 1) \\
&= (-\lambda) \cdot (2 - \lambda) \cdot \left( \lambda - \frac{1 + \sqrt{ 5 }}{2} \right) \cdot \left( \lambda - \frac{1 - \sqrt{ 5 }}{2} \right)
\end{align}
$$

De esta manera, encontramos cuatro valores propios:
- $-\lambda = 0 \implies \lambda = 0$, con $ma(0) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
1 & -1 & 0 & 0 \\
-1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 2
\end{pmatrix} &\implies \begin{pmatrix}
1 & -1 & 0 & 0 \\
-1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 2
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
0 & 1 & 0 & 0 \\
1 & 0 & 0 & 0 \\
0 & 0 & 0 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
y = 0 \\
x = 0 \\
t = 0
\end{cases} \implies z \text{ es libre} \\
&\implies S_{0} = \{ (0, 0, z, 0) \in \mathbb{R}^{4} : z \in \mathbb{R} \} = [\{ (0, 0, 1, 0) \}]
\end{align}
$$

- $2 - \lambda = 0 \implies \lambda = 2$, con $ma(2) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
-1 & -1 & 0 & 0 \\
-1 & -2 & 0 & 0 \\
0 & 0 & -2 & 0 \\
0 & 0 & 0 & 0
\end{pmatrix} &\implies \begin{pmatrix}
-1 & -1 & 0 & 0 \\
-1 & -2 & 0 & 0 \\
0 & 0 & -2 & 0 \\
0 & 0 & 0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x = 0 \\
y = 0 \\
z = 0
\end{cases} \implies t \text{ es libre} \\
&\implies S_{0} = \{ (0, 0, 0, t) \in \mathbb{R}^{4} : t \in \mathbb{R} \} = [\{ (0, 0, 0, 1) \}]
\end{align}
$$

- $\lambda - \frac{1 + \sqrt{ 5 }}{2} = 0 \implies \lambda = \frac{1 + \sqrt{ 5 }}{2}$, con $ma\left( \frac{1 + \sqrt{ 5 }}{2} \right) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
1 - \frac{1 + \sqrt{ 5 }}{2} & -1 & 0 & 0 \\
-1 & -\frac{1 + \sqrt{ 5 }}{2} & 0 & 0 \\
0 & 0 & -\frac{1 + \sqrt{ 5 }}{2} & 0 \\
0 & 0 & 0 & 2 - \frac{1 + \sqrt{ 5 }}{2}
\end{pmatrix} &\implies \begin{pmatrix}
1 - \frac{1 + \sqrt{ 5 }}{2} & -1 & 0 & 0 \\
-1 & -\frac{1 + \sqrt{ 5 }}{2} & 0 & 0 \\
0 & 0 & -\frac{1 + \sqrt{ 5 }}{2} & 0 \\
0 & 0 & 0 & 2 - \frac{1 + \sqrt{ 5 }}{2}
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
0 & 0 & 0 & 0 \\
1 & \frac{1 + \sqrt{ 5 }}{2} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x + \frac{1 + \sqrt{ 5 }}{2}y = 0 \\
z = 0 \\
t = 0
\end{cases} \implies x = -\frac{1 + \sqrt{ 5 }}{2}y \\
&\implies S_{0} = \left\{  \left( -\frac{1 + \sqrt{ 5 }}{2}y, y, 0, 0 \right) \in \mathbb{R}^{4} : x \in \mathbb{R}  \right\} = \left[ \left\{  \left( -\frac{1 + \sqrt{ 5 }}{2}, 1, 0, 0 \right)  \right\} \right]
\end{align}
$$

- $\lambda - \frac{1 - \sqrt{ 5 }}{2} = 0 \implies \lambda = \frac{1 - \sqrt{ 5 }}{2}$, con $ma\left( \frac{1 - \sqrt{ 5 }}{2} \right) = 1$.
$$
\begin{align}
Ker\begin{pmatrix}
1 - \frac{1 - \sqrt{ 5 }}{2} & -1 & 0 & 0 \\
-1 & -\frac{1 - \sqrt{ 5 }}{2} & 0 & 0 \\
0 & 0 & -\frac{1 - \sqrt{ 5 }}{2} & 0 \\
0 & 0 & 0 & 2 - \frac{1 - \sqrt{ 5 }}{2}
\end{pmatrix} &\implies \begin{pmatrix}
1 - \frac{1 - \sqrt{ 5 }}{2} & -1 & 0 & 0 \\
-1 & -\frac{1 - \sqrt{ 5 }}{2} & 0 & 0 \\
0 & 0 & -\frac{1 - \sqrt{ 5 }}{2} & 0 \\
0 & 0 & 0 & 2 - \frac{1 - \sqrt{ 5 }}{2}
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{pmatrix}
0 & 0 & 0 & 0 \\
1 & \frac{1 - \sqrt{ 5 }}{2} & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix} = \begin{pmatrix}
0 \\
0 \\
0 \\
0
\end{pmatrix} \\
&\implies \begin{cases}
x + \frac{1 - \sqrt{ 5 }}{2}y = 0 \\
z = 0 \\
t = 0
\end{cases} \implies x = -\frac{1 - \sqrt{ 5 }}{2}y \\
&\implies S_{0} = \left\{  \left( -\frac{1 - \sqrt{ 5 }}{2}y, y, 0, 0 \right) \in \mathbb{R}^{4} : y \in \mathbb{R}  \right\} = \left[ \left\{  \left( -\frac{1 - \sqrt{ 5 }}{2}, 1, 0, 0 \right)  \right\} \right]
\end{align}
$$

De esta manera, encontramos los siguientes vectores propios: $(0, 0, 1, 0), (0, 0, 0, 1), \left( -\frac{1 + \sqrt{ 5 }}{2}, 1, 0, 0 \right), \left( -\frac{1 - \sqrt{ 5 }}{2}, 1, 0, 0 \right)$. Efectivamente, son ortogonales según el producto interno habitual en $\mathbb{C}^{2}$. Resta ver que tienen norma 1:
$$
\begin{align}
||(0, 0, 1, 0)|| = ||(0, 0, 0, 1)|| &= \sqrt{ 1^{2} } = \sqrt{ 1 } = 1 \\
||\left(  -\frac{1 + \sqrt{ 5 }}{2}, 1, 0, 0 \right)|| &= \sqrt{ \left( \frac{1 + \sqrt{ 5 }}{2} \right)^{2} + 1^{2} } = \sqrt{ \left( \frac{3 + \sqrt{ 5 }}{2} \right) + 1 } = \sqrt{ \frac{5 + \sqrt{ 5 }}{2} } \\
||\left(  -\frac{1 - \sqrt{ 5 }}{2}, 1, 0, 0 \right)|| &= \sqrt{ \left( \frac{1 - \sqrt{ 5 }}{2} \right)^{2} + 1^{2} } = \sqrt{ \left( \frac{3 - \sqrt{ 5 }}{2} \right) + 1 } = \sqrt{ \frac{5 - \sqrt{ 5 }}{2} }
\end{align}
$$

Entonces, determinamos la siguiente base ortonormal:
$$
\mathcal{B}_{On} = \left\{  (0, 0, 1, 0), (0, 0, 0, 1), \frac{\sqrt{ 2 }}{\sqrt{ 5 + \sqrt{ 5 } }} \cdot \left(  -\frac{1 + \sqrt{ 5 }}{2}, 1, 0, 0 \right), \frac{\sqrt{ 2 }}{\sqrt{ 5 - \sqrt{ 5 } }} \cdot \left(  -\frac{1 - \sqrt{ 5 }}{2}, 1, 0, 0 \right)  \right\} = \left\{  (0, 0, 1, 0), (0, 0, 0, 1), \left(  -\frac{1 + \sqrt{ 5 }}{\sqrt{ 10 + 2\sqrt{ 5 } }}, 1, 0, 0 \right), \left(  -\frac{1 - \sqrt{ 5 }}{\sqrt{ 10 - 2\sqrt{ 5 } }}, 1, 0, 0 \right)  \right\}
$$

En conclusión, la matriz $P$ que verifica $P^{-1} A P$ diagonal es:
$$
P = \begin{pmatrix}
0 & 0 & -\frac{1 + \sqrt{ 5 }}{\sqrt{ 10 + 2\sqrt{ 5 } }} & -\frac{1 - \sqrt{ 5 }}{\sqrt{ 10 - 2\sqrt{ 5 } }} \\
0 & 0 & 1 & 1 \\
1 & 0 & 0 & 0 \\
0 & 1 & 0 & 0
\end{pmatrix}
$$

Finalmente, clasificamos la forma cuadrática asociada a $A$, considerando los signos de los valores propios.

Según teorema enunciado, la forma reducida de la forma cuadrática considerando el cambio de variable $\vec{x'} = P^{t}\vec{x}$ es:
$$
q_{1}' = 0x'^{2} + 2y'^{2} + \frac{1 + \sqrt{ 5 }}{2}z'^{2} + \frac{1 - \sqrt{ 5 }}{2}t'^{2}
$$

Entonces, como tenemos valores propios positivos ($2, \frac{1 + \sqrt{ 5 }}{2}$) y negativos ($\frac{1 - \sqrt{ 5 }}{2}$), entonces la forma cuadrática asociada a $A$ es indefinida.

---
## Ejercicio 16
En todos los casos, determinaremos la forma cuadrática reducida mediante el cambio de variable $\vec{y} = P^{t}\vec{x}$, para el cual la expresión tiene como coeficientes los valores propios de la matriz correspondiente. Entonces, basta con verificar el signo de los valores propios para clasificar la forma cuadrática.

### Parte a
Determinamos la expresión matricial (simétrica, para poder aplicar el teorema espectral) de la forma cuadrática:
$$
\begin{align}
q_{1}(x, y, z) &= 6x^{2} + 5y^{2} + 7z^{2} - 4xy + 4xz \\
&= \begin{pmatrix}
x, y, z
\end{pmatrix} \cdot \begin{pmatrix}
6 & -2 & 2 \\
-2 & 5 & 0 \\
2 & 0 & 7
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z
\end{pmatrix}
\end{align}
$$
Por el teorema espectral, sabemos que existe $P$ ortogonal tal que $A = P D P^{-1}$, con $D$ matriz diagonal.

Calculemos los valores propios de $A$, mediante su polinomio característico $\det(A - \lambda \cdot \mathbb{I})$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
6 - \lambda & -2 & 2 \\
-2 & 5 - \lambda & 0 \\
2 & 0 & 7 - \lambda
\end{pmatrix} \\
&= (6 - \lambda) \cdot (5 - \lambda) \cdot (7 - \lambda) + 2 \cdot (-2) \cdot (7 - \lambda) + 2 \cdot (-2) \cdot (5 - \lambda) \\
&= (\lambda^{2} - 11\lambda + 30) \cdot (7 - \lambda) + 4\lambda - 28 + 4\lambda - 20 \\
&= -\lambda^{3} + 7\lambda^{2} + 11\lambda^{2} - 77\lambda - 30\lambda + 210 + 4\lambda - 28 + 4\lambda - 20 \\
&= -(\lambda^{3} - 18\lambda^{2} + 99\lambda - 162) \\
&= -(\lambda - 9) \cdot (\lambda^{2} - 9\lambda + 18) \\
&= -(\lambda - 9) \cdot (\lambda - 6) \cdot (\lambda - 3)
\end{align}
$$

De esta manera, encontramos tres valores propios:
- $\lambda - 9 = 0 \implies \lambda = 9$, con $ma(9) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
-3 & -2 & 2 \\
-2 & -4 & 0 \\
2 & 0 & -2
\end{pmatrix} &\implies \begin{pmatrix}
-3 & -2 & 2 \\
-2 & -4 & 0 \\
2 & 0 & -2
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
1 & 2 & 0 \\
1 & 0 & -1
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
x + 2y = 0 \\
x - z = 0
\end{cases} \implies y = -\frac{1}{2}x \land z = x \\
&\implies S_{9} = \left\{  \left( x, -\frac{1}{2}x, x \right) \in \mathbb{R}^{3} : x \in \mathbb{R}  \right\} = \left[ \left\{  \left( 1, -\frac{1}{2}, 1 \right)  \right\} \right]
\end{align}
$$

- $\lambda - 6 = 0 \implies \lambda = 6$, con $ma(6) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
0 & -2 & 2 \\
-2 & -1 & 0 \\
2 & 0 & 1
\end{pmatrix} &\implies \begin{pmatrix}
0 & -2 & 2 \\
-2 & -1 & 0 \\
2 & 0 & 1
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
0 & -1 & 1 \\
1 & \frac{1}{2} & 0 \\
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
-y + z = 0 \\
x + \frac{1}{2}y = 0
\end{cases} \implies z = y \land x = -\frac{1}{2}y \\
&\implies S_{6} = \left\{  \left( -\frac{1}{2}y, y, y \right) \in \mathbb{R}^{3} : y \in \mathbb{R}  \right\} = \left[ \left\{  \left( -\frac{1}{2}, 1, 1 \right)  \right\} \right]
\end{align}
$$

- $\lambda - 3 = 0 \implies \lambda = 3$, con $ma(3) = 1$
$$
\begin{align}
Ker\begin{pmatrix}
3 & -2 & 2 \\
-2 & 2 & 0 \\
2 & 0 & 4
\end{pmatrix} &\implies \begin{pmatrix}
3 & -2 & 2 \\
-2 & 2 & 0 \\
2 & 0 & 4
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
\frac{1}{2} & 0 & 1 \\
-1 & 1 & 0 \\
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
\frac{1}{2}x + z = 0 \\
-x + y = 0
\end{cases} \implies z = -\frac{1}{2}x \land y = x \\
&\implies S_{3} = \left\{  \left( x, x, -\frac{1}{2}x \right) \in \mathbb{R}^{3} : x \in \mathbb{R}  \right\} = \left[ \left\{  \left( 1, 1, -\frac{1}{2} \right)  \right\} \right]
\end{align}
$$

En conclusión, por el teorema espectral, sabemos que la matriz se diagonaliza en una base ortonormal de vectores propios (por lo que no es necesario determinar los subespacios propios ni los vectores propios). Determinamos tres valores propios positivos (9, 6 y 3), por lo que podemos confirmar mediante el teorema de clasificación de formas cuadráticas (en base a su forma reducida) que $q_{1}$ es definida positiva.

La forma reducida se calcula haciendo el cambio de coordenadas a esa base, y está dada por los valores propios (como coeficientes), y las variables no cruzadas:
$$
q_{1}'(x', y', z') = 9x'^{2} + 6y'^{2} + 3z'^{2}
$$
con $\begin{pmatrix} x' \\ y' \\ z' \end{pmatrix} = P^{t} \begin{pmatrix} x \\ y \\ z \end{pmatrix}$.

### Parte b
Determinamos la expresión matricial (simétrica, para poder aplicar el teorema espectral) de la forma cuadrática:
$$
\begin{align}
q_{2}(x, y, z) &= x^{2} + y^{2} + 5z^{2} - 6xy - 2xz + 2yz \\
&= \begin{pmatrix}
x, y, z
\end{pmatrix} \cdot \begin{pmatrix}
1 & -3 & -1 \\
-3 & 1 & 1 \\
-1 & 1 & 5
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z
\end{pmatrix}
\end{align}
$$
Por el teorema espectral, sabemos que existe $P$ ortogonal tal que $A = P D P^{-1}$, con $D$ matriz diagonal.

Calculemos los valores propios de $A$, mediante su polinomio característico $\det(A - \lambda \cdot \mathbb{I})$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
1 - \lambda & -3 & -1 \\
-3 & 1 - \lambda & 1 \\
-1 & 1 & 5 - \lambda
\end{pmatrix} \\
&= (1 - \lambda) \cdot ((1 - \lambda) \cdot (5 - \lambda) - 1) + 3 \cdot ((-3) \cdot (5 - \lambda) + 1) - 1 \cdot ((-3) + (1 - \lambda)) \\
&= (1 - \lambda) \cdot (\lambda^{2} - 6\lambda + 4) + 3 \cdot (3\lambda - 14) + \lambda + 2 \\
&= -\lambda^{3} + 6\lambda^{2} - 4\lambda + \lambda^{2} - 6\lambda + 4 + 9\lambda - 42 + \lambda + 2 \\
&= -\lambda^{3} + 7\lambda^{2} - 36 \\
&= -(\lambda^{3} - 7\lambda^{2} + 36) \\
&= -(\lambda - 6) \cdot (\lambda^{2} - \lambda - 6) \\
&= -(\lambda - 6) \cdot (\lambda - 3) \cdot (\lambda + 2)
\end{align}
$$

De esta manera, encontramos tres valores propios:
- $\lambda - 6 = 0 \implies \lambda = 6$, con $ma(6) = 1$
- $\lambda - 3 = 0 \implies \lambda = 3$, con $ma(3) = 1$
- $\lambda + 2 = 0 \implies \lambda = -2$, con $ma(-2) = 1$

En conclusión, por el teorema espectral, sabemos que la matriz se diagonaliza en una base ortonormal de vectores propios (por lo que no es necesario determinar los subespacios propios ni los vectores propios). Determinamos dos valores propios positivos (6 y 3) y uno negativo (-2), por lo que podemos confirmar mediante el teorema de clasificación de formas cuadráticas (en base a su forma reducida) que $q_{2}$ es indefinida.

La forma reducida se calcula haciendo el cambio de coordenadas a esa base, y está dada por los valores propios (como coeficientes), y las variables no cruzadas:
$$
q_{2}'(x', y', z') = 6x'^{2} + 3y'^{2} - 2z'^{2}
$$
con $\begin{pmatrix} x' \\ y' \\ z' \end{pmatrix} = P^{t} \begin{pmatrix} x \\ y \\ z \end{pmatrix}$.

### Parte c
Determinamos la expresión matricial (simétrica, para poder aplicar el teorema espectral) de la forma cuadrática:
$$
\begin{align}
q_{3}(x, y, z, t) &= 9x^{2} + 5y^{2} + 5z^{2} + 8t^{2} - 8yz - 4yt + 4zt \\
&= \begin{pmatrix}
x, y, z, t
\end{pmatrix} \cdot \begin{pmatrix}
9 & 0 & 0 & 0 \\
0 & 5 & -4 & -2 \\
0 & -4 & 5 & 2 \\
0 & -2 & 2 & 8
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix}
\end{align}
$$
Por el teorema espectral, sabemos que existe $P$ ortogonal tal que $A = P D P^{-1}$, con $D$ matriz diagonal.

Calculemos los valores propios de $A$, mediante su polinomio característico $\det(A - \lambda \cdot \mathbb{I})$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
9 - \lambda & 0 & 0 & 0 \\
0 & 5 - \lambda & -4 & -2 \\
0 & -4 & 5 - \lambda & 2 \\
0 & -2 & 2 & 8 - \lambda
\end{pmatrix} \\
&= (9 - \lambda) \cdot ((5 - \lambda) \cdot ((5 - \lambda) \cdot (8 - \lambda) - 4) + 4 \cdot ((-4) \cdot (8 - \lambda) + 4) - 2 \cdot (-8 - (5 - \lambda) \cdot (-2))) \\
&= (9 - \lambda) \cdot ((5 - \lambda) \cdot (\lambda^{2} - 13\lambda + 36) + 4 \cdot (4\lambda - 28) - 2 \cdot (-2\lambda + 2)) \\
&= (9 - \lambda) \cdot (-\lambda^{3} + 13\lambda^{2} - 36\lambda + 5\lambda^{2} - 65\lambda + 180 + 16\lambda - 112 + 4\lambda - 4) \\
&= -(9 - \lambda) \cdot (\lambda^{3} - 18\lambda^{2} + 81\lambda - 64) \\
&= -(9 - \lambda) \cdot (\lambda - 1) \cdot (\lambda^{2} - 17\lambda + 64) \\
&= -(9 - \lambda) \cdot (\lambda - 1) \cdot \left( \lambda - \frac{17 + \sqrt{ 33 }}{2} \right) \cdot \left( \lambda - \frac{17 - \sqrt{ 33 }}{2} \right)
\end{align}
$$

De esta manera, encontramos cuatro valores propios:
- $9 - \lambda = 0 \implies \lambda = 9$, con $ma(9) = 1$
- $\lambda - 1 = 0 \implies \lambda = 1$, con $ma(1) = 1$
- $\lambda - \frac{17 + \sqrt{ 33 }}{2} = 0 \implies \lambda = 3$, con $ma(3) = 1$
- $\lambda - \frac{17 - \sqrt{ 33 }}{2} = 0 \implies \lambda = \frac{17 - \sqrt{ 33 }}{2}$, con $ma\left( \frac{17 - \sqrt{ 33 }}{2} \right) = 1$

En conclusión, por el teorema espectral, sabemos que la matriz se diagonaliza en una base ortonormal de vectores propios (por lo que no es necesario determinar los subespacios propios ni los vectores propios). Determinamos tres valores propios positivos ($9, 1, \frac{17 + \sqrt{ 33 }}{2}, \frac{17 - \sqrt{ 33 }}{2}$, ya que $\sqrt{ 33 } < 17$), por lo que podemos confirmar mediante el teorema de clasificación de formas cuadráticas (en base a su forma reducida) que $q_{3}$ es definida positiva.

La forma reducida se calcula haciendo el cambio de coordenadas a esa base, y está dada por los valores propios (como coeficientes), y las variables no cruzadas:
$$
q_{3}'(x', y', z', t') = 9x'^{2} + y'^{2} + \frac{17 + \sqrt{ 33 }}{2}z'^{2} + \frac{17 - \sqrt{ 33 }}{2}t'^{2}
$$
con $\begin{pmatrix} x' \\ y' \\ z' \\ t' \end{pmatrix} = P^{t} \begin{pmatrix} x \\ y \\ z \\ t \end{pmatrix}$.

### Parte d
Determinamos la expresión matricial (simétrica, para poder aplicar el teorema espectral) de la forma cuadrática:
$$
\begin{align}
q_{4}(x, y, z, t) &= 2xy - 6xz - 6yt + 2zt \\
&= \begin{pmatrix}
x, y, z, t
\end{pmatrix} \cdot \begin{pmatrix}
0 & 1 & -3 & 0 \\
1 & 0 & 0 & -3 \\
-3 & 0 & 0 & 1 \\
0 & -3 & 1 & 0
\end{pmatrix} \cdot \begin{pmatrix}
x \\
y \\
z \\
t
\end{pmatrix}
\end{align}
$$
Por el teorema espectral, sabemos que existe $P$ ortogonal tal que $A = P D P^{-1}$, con $D$ matriz diagonal.

Calculemos los valores propios de $A$, mediante su polinomio característico $\det(A - \lambda \cdot \mathbb{I})$:
$$
\begin{align}
\det(A - \lambda \cdot \mathbb{I}) &= \begin{pmatrix}
-\lambda & 1 & -3 & 0 \\
1 & -\lambda & 0 & -3 \\
-3 & 0 & -\lambda & 1 \\
0 & -3 & 1 & -\lambda
\end{pmatrix} \\
&= (-\lambda) \cdot ((-\lambda) \cdot (\lambda^{2} - 1) - 3 \cdot (-3\lambda)) - 1 \cdot (1 \cdot (\lambda^{2} - 1) - 3 \cdot (-3)) - 3 \cdot (1 \cdot 3 + \lambda \cdot (3\lambda) - 3 \cdot 9) \\
&= (-\lambda) \cdot (-\lambda^{3} + 10\lambda) - 1 \cdot (\lambda^{2} + 8) - 3 \cdot (3\lambda^{2} - 24) \\
&= \lambda^{4} - 10\lambda^{2} - \lambda^{2} - 8 - 9\lambda^{2} + 72 \\
&= \lambda^{4} - 20\lambda^{2} + 64 \\
&= (\lambda - 4) \cdot (\lambda^{3} + 4\lambda^{2} - 4\lambda - 16) \\
&= (\lambda - 4) \cdot (\lambda + 2) \cdot (\lambda^{2} + 2\lambda - 8) \\
&= (\lambda - 4) \cdot (\lambda + 2) \cdot (\lambda + 4) \cdot (\lambda - 2)
\end{align}
$$

De esta manera, encontramos cuatro valores propios:
- $\lambda - 4 = 0 \implies \lambda = 4$, con $ma(4) = 1$
- $\lambda + 2 = 0 \implies \lambda = -2$, con $ma(-2) = 1$
- $\lambda + 4 = 0 \implies \lambda = -4$, con $ma(-4) = 1$
- $\lambda - 2 = 0 \implies \lambda = 2$, con $ma(2) = 1$

En conclusión, por el teorema espectral, sabemos que la matriz se diagonaliza en una base ortonormal de vectores propios (por lo que no es necesario determinar los subespacios propios ni los vectores propios). Determinamos dos valores propios positivos (4 y 2) y dos negativos (-2 y -4), por lo que podemos confirmar mediante el teorema de clasificación de formas cuadráticas (en base a su forma reducida) que $q_{4}$ es indefinida.

La forma reducida se calcula haciendo el cambio de coordenadas a esa base, y está dada por los valores propios (como coeficientes), y las variables no cruzadas:
$$
q_{4}'(x', y', z', t') = 4x'^{2} + 2y'^{2} - 2z'^{2} - 4t'^{2}
$$
con $\begin{pmatrix} x' \\ y' \\ z' \\ t' \end{pmatrix} = P^{t} \begin{pmatrix} x \\ y \\ z \\ t \end{pmatrix}$.

---
## Ejercicio 17
En este caso, como la matriz es bastante grande y supone un gran trabajo calcular su forma cuadrática para clasificarla, intentaremos resolverlo aplicando el enfoque de Gerschgorin: sabemos que en su forma reducida, la forma cuadrática tiene como coeficientes los valores propios de la matriz. Entonces, concluimos aplicando el teorema que permite clasificar la forma cuadrática mediante los signos de los valores propios asociados a la matriz.

Determinamos los discos de Gerschgorin:
$$
\begin{align}
\mathcal{C}_{1} &= \{ z \in \mathbb{\mathbb{C}} : |z - 7| \leq 6 \} \\
\mathcal{C}_{2} &= \{ z \in \mathbb{\mathbb{C}} : |z - 9| \leq 6 \} \\
\mathcal{C}_{3} &= \{ z \in \mathbb{\mathbb{C}} : |z - 6| \leq 5 \} \\
\mathcal{C}_{4} &= \{ z \in \mathbb{\mathbb{C}} : |z - 6| \leq 5 \} \\
\mathcal{C}_{5} &= \{ z \in \mathbb{\mathbb{C}} : |z - 7| \leq 5 \} \\
\mathcal{C}_{6} &= \{ z \in \mathbb{\mathbb{C}} : |z - 9| \leq 7 \}
\end{align}
$$

Ahora, analizamos los intervalos correspondientes para entender entre que valores pueden estar los valores propios:
$$
\begin{align}
\mathcal{C}_{1} &= [1, 13] \\
\mathcal{C}_{2} &= [3, 15] \\
\mathcal{C}_{3} &= [1, 11] \\
\mathcal{C}_{4} &= [1, 11] \\
\mathcal{C}_{5} &= [2, 12] \\
\mathcal{C}_{6} &= [2, 16]
\end{align}
$$
Como vemos, todos los intervalos incluyen únicamente valores positivos. Por lo tanto, necesariamente todos los valores asociados a la matriz correspondiente (la cual es diagonalizable ya que es simétrica) son positivos no nulos.

En conclusión, la forma cuadrática asociada a la matriz es definida positiva.

---
## Ejercicio 18
### Parte a
Para probar que es un producto interno en $\mathbb{R}$, tenemos que verificar que cumple las tres condiciones para serlo:
- $\langle u + v, w \rangle = \langle u, w \rangle + \langle v, w \rangle, \forall u, v, w \in \mathbb{R}^{n}$
- $\langle \alpha \cdot u, w \rangle = \alpha \cdot \langle u, w \rangle, \forall u, w \in \mathbb{R}^{n}, \forall \alpha \in \mathbb{R}$
- $\langle u, w \rangle = \langle w, u \rangle, \forall u, w \in \mathbb{R}^{n}$
- $\langle u, u \rangle \geq 0, \forall u \in \mathbb{R}^{n}$, y $\langle u, u \rangle = 0 \Longleftrightarrow u = \vec{0}$

Entonces demostramos las propiedades:
$$
\begin{align}
\langle x + x', y \rangle &= (x + x')^{t} \cdot A \cdot y \\
&= (x^{t} + x'^{t}) \cdot A \cdot y \\
&= x^{t} \cdot A \cdot y + x'^{t} \cdot A \cdot y \\
&= \langle x, y \rangle + \langle x', y \rangle
\end{align}
$$
$$
\begin{align}
\langle \alpha \cdot x, y \rangle &= (\alpha \cdot x)^{t} \cdot A \cdot y \\
&= \alpha \cdot (x)^{t} \cdot A \cdot y \\
&= \alpha \cdot x^{t} \cdot A \cdot y \\
&= \alpha \cdot \langle x, y \rangle
\end{align}
$$
$$
\begin{align}
\langle x, y \rangle &= x^{t} \cdot A \cdot y \\
&= ((x^{t} \cdot (A \cdot y))^{t})^{t} \\
&= ((A \cdot y)^{t} \cdot (x^{t})^{t})^{t} \\
&= (y^{t} \cdot A^{t} \cdot x)^{t} \\
&= (y^{t} \cdot A \cdot x)^{t} \\
\end{align}
$$
Como $y^{t} \cdot A \cdot x$ es un escalar, es trivial que $(y^{t} \cdot A \cdot x)^{t} = y^{t} \cdot A \cdot x$. Por lo tanto:
$$
\langle x, y \rangle = y^{t} \cdot A \cdot x = \langle y, x \rangle
$$

$$
\langle x, x \rangle = x^{t} \cdot A \cdot x
$$
La expresión anterior se corresponde con la forma cuadrática $q : \mathbb{R}^{n} \to \mathbb{R}$ inducida por $A$. Por lo tanto, como sabemos que es positiva, entonces es evidente que $\langle x, x \rangle = x^{t} \cdot A \cdot x \geq 0, \forall x \in \mathbb{R}^{n}$, y específicamente $\langle x, x \rangle = x^{t} \cdot A \cdot x = 0 \Longleftrightarrow x = \vec{0}$ (ya que todos los coeficientes son positivos.)

De esta forma, concluimos la prueba de que $\langle x, y \rangle = x^{t} \cdot A \cdot y$ es un producto interno.

### Parte b
Probemos que $\sqrt{ q(x + y) } \leq \sqrt{ q(x) } + \sqrt{ q(y) }$:
$$
\begin{align}
\sqrt{ q(x + y) } &= \sqrt{ (x + y)^{t} \cdot A \cdot (x + y) } \\
&= \sqrt{ (x^{t} + y^{t}) \cdot A \cdot (x + y) } \\
&= \sqrt{ x^{t} \cdot A \cdot (x + y) + y^{t} \cdot A \cdot (x + y) } \\
&= \sqrt{ x^{t} \cdot A \cdot x + x^{t} \cdot A \cdot y + y^{t} \cdot A \cdot x + y^{t} \cdot A \cdot y } \\
&= \sqrt{ q(x) + \langle x, y \rangle + \langle y, x \rangle + q(y) } \\
&= \sqrt{ q(x) + 2\langle x, y \rangle + q(y) }
\end{align}
$$
Ahora, aplicamos la desigualdad Cauchy-Schwarz: $|\langle x, y \rangle| \leq ||x|| \cdot ||y|| = \sqrt{ \langle x, x \rangle } \cdot \sqrt{ \langle y, y \rangle }$
$$
\begin{align}
\sqrt{ q(x) + 2\langle x, y \rangle + q(y) } &\leq \sqrt{ q(x) + 2\sqrt{ \langle x, x \rangle } \cdot \sqrt{ \langle y, y \rangle } + q(y) } \\
&= \sqrt{ q(x) + 2\sqrt{ q(x) } \cdot \sqrt{ q(y) } + q(y) }
\end{align}
$$
Finalmente, factorizamos por cuadrado perfecto:
$$
\sqrt{ q(x) + 2\sqrt{ q(x) } \cdot \sqrt{ q(y) } + q(y) } = \sqrt{ (\sqrt{ q(x) } + \sqrt{ q(y) })^{2} } = \sqrt{ q(x) } + \sqrt{ q(y) }
$$

En conclusión, determinamos que:
$$
\sqrt{ q(x + y) } \leq \sqrt{ q(x) } + \sqrt{ q(y) }
$$

---
## Ejercicio 19
### Parte a
Seguiremos los mismos pasos que en ejercicios anteriores:
1. Analizamos $\det(A - \alpha \cdot \mathbb{I})$ (polinomio característico), de donde extraemos los valores propios (existen por teorema espectral de matrices simétricas).
2. Estudiamos los signos de los valores propios y aplicando el teorema enunciado, clasificamos $A$.

Determinamos $\det(A - \alpha \cdot \mathbb{I})$:
$$
\begin{align}
\det(A - \alpha \cdot \mathbb{I}) &= \begin{pmatrix}
3 - \alpha & -1 & 1 \\
-1 & 3 - \alpha & 1 \\
1 & 1 & \lambda - \alpha
\end{pmatrix} \\
&= (3 - \alpha) \cdot ((3 - \alpha) \cdot (\lambda - \alpha) - 1) + 1 \cdot (\alpha - \lambda - 1) + 1 \cdot (-1 - 3 + \alpha) \\
&= (3 - \alpha) \cdot (\alpha^{2} + 3\lambda - 3\alpha - \lambda \alpha - 1) + \alpha - \lambda - 1 - 1 - 3 + \alpha \\
&= 3\alpha^{2} + 9\lambda - 9\alpha - 3\lambda \alpha - 3 - \alpha^{3} - 3\lambda \alpha + 3\alpha^{2} + \lambda \alpha^{2} + \alpha + \alpha - \lambda - 1 - 1 - 3 + \alpha \\
&= -\alpha^{3} + (6 + \lambda)\alpha^{2} - (6 + 6\lambda)\alpha - (8 - 8\lambda) \\
&= -(\alpha^{3} - (6 + \lambda)\alpha^{2} + (6 + 6\lambda)\alpha + (8 - 8\lambda))
\end{align}
$$
Como vemos, si sustituimos $\alpha = 4$, las dos primeras filas de la matriz son idénticas, por lo que 4 siempre es valor propio sin importar el valor de $\lambda$:
$$
= -(\alpha - 4) \cdot (\alpha^{2} - (\lambda + 2)\alpha + (2\lambda - 2))
$$
Finalmente, para determinar los signos de los valores propios restantes según $\lambda$, tenemos que aplicar las Relaciones de Vieta (Suma y Producto):
Para cualquier polinomio cuadrático $x^2 - Sx + P = 0$:
- Producto de las raíces: $P = \alpha_2 \cdot \alpha_3 = 2\lambda - 2$
- Suma de las raíces: $S = \alpha_2 + \alpha_3 = \lambda + 2$

Entonces, el signo del producto $P$ y de la suma $S$ nos determina de forma directa el signo de las raíces restantes $\alpha_2$ y $\alpha_3$.

Ahora, evaluamos cada caso:
- Caso $\lambda > 1$:
	- Producto: $2\lambda - 2 > 0$
	- Suma: $\lambda + 2 > 0$
		- Conclusión: $\alpha_{2}, \alpha_{3} > 0$, por lo que $q$ es definida positiva.
- Caso $\lambda = 1$:
	- Producto: $2\lambda - 2 = 0$
	- Suma: $\lambda + 2 > 0$
		- Conclusión: Por el producto, al menos un valor propio es nulo, por lo que $q$ es semidefinida positiva.
- Caso $\lambda < 1$:
	- Producto: $2\lambda - 2 < 0$
	- Suma: $\lambda + 2$ depende de si $\lambda > -2$, $\lambda < -2$ o $\lambda = -2$
		- Conclusión: Por el producto, los vectores propios restantes tienen signo opuesto, por lo que existe al menos un valor propio negativo, lo que implica que $q$ es indefinida.

### Parte b
En este caso, consideramos $\lambda = 1$, puesto que es el que tiene a 0 como valor propio de $A$. Queremos determinar el subespacio propio asociado a dicho valor.

Entonces, seguimos desarrollando el polinomio característico:
$$
\begin{align}
-(\alpha - 4) \cdot (\alpha^{2} - (1 + 2)\alpha + (2 \cdot 1 - 2)) &= -(\alpha - 4) \cdot (\alpha^{2} - 3\alpha) \\
&= -(\alpha - 4) \cdot \alpha \cdot (\alpha - 3)
\end{align}
$$

De esta manera, encontramos los siguientes valores propios:
- $\alpha - 4 = 0 \implies \alpha = 4$, con $ma(4) = 1$
- $\alpha = 0$, con $ma(0) = 1$
- $\alpha - 3 = 0 \implies \alpha = 3$, con $ma(3) = 1$

Estudiamos el subespacio propio $S_{0}$:
$$
\begin{align}
Ker\begin{pmatrix}
3 & -1 & 1 \\
-1 & 3 & 1 \\
1 & 1 & 1
\end{pmatrix} &\implies \begin{pmatrix}
3 & -1 & 1 \\
-1 & 3 & 1 \\
1 & 1 & 1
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
2 & 0 & 1 \\
0 & 0 & 0 \\
-1 & 1 & 0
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
2x + z = 0 \\
-x + y = 0
\end{cases} \implies z = -2x \land y = x \\
&\implies S_{0} = \{ (x, x, -2x) \in \mathbb{R}^{3} : x \in \mathbb{R} \} = [\{ (1, 1, -2) \}]
\end{align}
$$

En conclusión, determinamos una base del subespacio $S_{0} = \{ x \in \mathbb{R}^{3} : q(x) = x \cdot 0 \} = \{ x \in \mathbb{R}^{3} : q(x) = 0 \}$:
$$
\mathcal{B}_{S_{0}} = \{ (1, 1, -2) \}
$$

---
## Ejercicio 20





