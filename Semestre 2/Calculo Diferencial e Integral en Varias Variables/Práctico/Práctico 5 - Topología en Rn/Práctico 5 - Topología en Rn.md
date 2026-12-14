# 1 - Ejercicios del práctico
## Ejercicio 1
### Conjunto $A_{1}$:
El conjunto $A_{1}$ se representa en $\mathbb{R}^{2}$ como:
![[Semestre 2/Calculo Diferencial e Integral en Varias Variables/Práctico/Práctico 5 - Topología en Rn/Imágenes/Ejercicio 1 - Conjunto A1.png]]

Como vemos, el conjunto está acotado, ya que existe $K > 0$ tal que $A_{1} \subset B(0, K)$. Por ejemplo, podemos considerar $K = 4$.

Determinamos interior ($\mathring{A_{1}}$), frontera ($\partial A_{1}$), puntos de acumulación ($A_{1}'$) y clausura ($\overline{A_{1}}$):
$$
\begin{align}
\mathring{A_{1}} &= \{ (x, y) \in \mathbb{R}^{2} : 1 < x < 2 \land 1 < y < 3 \} \\
\partial A_{1} &= \{ (x, y) \in \mathbb{R}^{2} : (x \in \{ 1, 2 \} \land 1 \leq y \leq 3) \lor (y \in \{ 1, 3 \} \land 1 \leq x \leq 2) \} \\
A_{1}' &= \mathring{A_{1}} \cup \partial A_{1} \\
\overline{A_{1}} &= A_{1} \cup \partial A_{1} = A_{1}' = \{ (x, y) \in \mathbb{R}^{2} : 1 \leq x \leq 2 \land 1 \leq y \leq 3 \}
\end{align}
$$

Finalmente, clasificamos cada conjunto:
- $A_{1}$ es abierto, ya que no incluye a todos sus puntos de acumulación. Por lo tanto, no es cerrado ni compacto.
- $\mathring{A_{1}}$ es abierto, ya que no incluye a su frontera (en realidad, el interior de un conjunto es el conjunto abierto más pequeño contenido en el conjunto). Por lo tanto, no es cerrado ni compacto.
- $\partial A_{1}$ es cerrado, ya que contiene a toda su frontera. Además, como es acotado (ya que $A$ es acotado), es compacto.
- $A_{1}'$ es cerrado, ya que consiste en $A_{1}$ agregando todos los puntos de acumulación (o frontera) faltantes. Además, como es acotado, es compacto.
- $\overline{A_{1}}$ es cerrado, ya que es equivalente a $A_{1}'$. Además, como es acotado, es compacto.

### Conjunto $B = A_{1} \cap \mathbb{Q}$:
El conjunto $B$ se representa en $\mathbb{R}^{2}$ como:
![[Semestre 2/Calculo Diferencial e Integral en Varias Variables/Práctico/Práctico 5 - Topología en Rn/Imágenes/Ejercicio 1 - Conjunto B.png]]

Como vemos, el conjunto está acotado, ya que existe $K > 0$ tal que $B \subset B(0, K)$. Por ejemplo, podemos considerar $K = 4$ (como en el caso anterior).

Determinamos interior ($\mathring{B}$), frontera ($\partial B$), puntos de acumulación ($B'$) y clausura de $\overline{B}$:
$$
\begin{align}
\mathring{B} &= \emptyset \\
\partial B &= \{ (x, y) \in \mathbb{R}^{2} : 1 \leq x \leq 2 \land 1 \leq y \leq 3 \} \\
B' &= \partial B \\
\overline{B} &= B \cup \partial B = B' = \{ (x, y) \in \mathbb{R}^{2} : 1 \leq x \leq 2 \land 1 \leq y \leq 3 \}
\end{align}
$$

Finalmente, clasificamos cada conjunto:
- $B$ no es cerrado (no incluye a toda su frontera) ni abierto (no todos sus puntos son interiores). Por lo tanto, tampoco es compacto.
- $\mathring{B}$ es abierto y cerrado a la vez, pues su complemento es abierto y cerrado.
- $\partial B$ es cerrado, ya que contiene a toda su frontera. Además, como es acotado (ya que $B$ es acotado), es compacto.
- $B'$ es cerrado y compacto, ya que es igual a $\partial B$.
- $\overline{B}$ es cerrado y compacto, ya que es equivalente a $B'$.

### Conjunto $A_{2}$:
El conjunto $A_{2}$ se representa en $\mathbb{R}^{2}$ como:
![[Semestre 2/Calculo Diferencial e Integral en Varias Variables/Práctico/Práctico 5 - Topología en Rn/Imágenes/Ejercicio 1 - Conjunto A2.png]]

Como vemos, el conjunto no está acotado, ya que para todo $K > 0$ se verifica que $B \not \subset B(0, K)$.

Determinamos interior ($\mathring{A_{2}}$), frontera ($\partial A_{2}$), puntos de acumulación ($A_{2}'$) y clausura de $\overline{A_{2}}$:
$$
\begin{align}
\mathring{A_{2}} &= \emptyset \\
\partial A_{2} &= A_{2} \\
A_{2}' &= A_{2} \\
\overline{A_{2}} &= A_{2} \cup \partial A_{2} = A_{2}
\end{align}
$$

Finalmente, clasificamos cada conjunto:
- $A_{2}$ es cerrado, ya que contiene a toda su frontera, pero no es compacto.
- $\mathring{A_{2}}$ es abierto y cerrado a la vez, pues su complemento es abierto y cerrado.
- $\partial A_{2}$ es cerrado pero no compacto, ya que es igual a $A_{2}$.
- $A_{2}'$ es cerrado pero no compacto, ya que es igual a $A_{2}$.
- $\overline{A_{2}}$ es cerrado pero no compacto, ya que es igual a $A_{2}$.

### Conjunto $A_{3}$:
El conjunto $A_{3}$ se representa en $\mathbb{R}^{2}$ como:
![[Semestre 2/Calculo Diferencial e Integral en Varias Variables/Práctico/Práctico 5 - Topología en Rn/Imágenes/Ejercicio 1 - Conjunto A3.png]]

Como vemos, el conjunto está acotado, ya que existe $K > 0$ tal que $B \subset B(0, K)$. Por ejemplo, podemos considerar $K = 1$ (como en el caso anterior).

Determinamos interior ($\mathring{A_{3}}$), frontera ($\partial A_{3}$), puntos de acumulación ($A_{3}'$) y clausura de $\overline{A_{3}}$:
$$
\begin{align}
\mathring{A_{3}} &= A_{3} \\
\partial A_{3} &= \{ (x, y) \in \mathbb{R}^{2} : x^{2} + y^{2} = 1 \} \cup (0, 0) \\
A_{3}' &= A_{3} \cup \partial A_{3} \\
\overline{A_{3}} &= A_{3} \cup \partial A_{3} = A_{3}'
\end{align}
$$

Finalmente, clasificamos cada conjunto:
- $A_{3}$ es abierto, ya que no contiene a toda su frontera, por lo que tampoco es compacto.
- $\mathring{A_{3}}$ es abierto, ya que es igual a $A_{3}$.
- $\partial A_{3}$ es cerrado, ya que contiene a toda su frontera, y es compacto.
- $A_{3}'$ es cerrado y compacto, ya que es igual a $\partial A_{3}$.
- $\overline{A_{3}}$ es cerrado y compacto, ya que es igual a $\partial A_{3}$.

---
## Ejercicio 2
### Parte a
Sea $B(a, \delta) = \{ x \in \mathbb{R}^{n} : d(x, a) < \delta \}$ una bola abierta genérica, tenemos que probar que todos los puntos de $B(a, \delta)$ son interiores. Para esto, consideramos un punto genérico $p \in B(a, \delta)$, y determinemos una bola $B(p, \delta')$ tal que $B(p, \delta') \subset B(a, \delta)$. El problema consiste encontrar el valor de $\delta'$:

Sabemos que $\delta'$ puede ser como máximo la distancia de $p$ al borde de la bola $B(a, \delta)$, puesto que si fuera mayor, la bola $B(p, \delta')$ tendría elementos fuera de $B(a, \delta)$ y no se cumpliría la inclusión. Entonces, necesariamente $d(p, a) + \delta' \leq \delta$, por lo que podemos considerar $\delta' = \delta - d(p, a)$.

Verifiquemos que el $\delta'$ elegido satisface la inclusión: consideramos un punto genérico $x \in B(p, \delta')$ y comprobemos que efectivamente se encuentra en $B(a, \delta)$. Para esto, utilizaremos la desigualdad triangular:
$$
\underbrace{ d(a, x) \leq d(a, p) + d(p, x) }_{ \text{Desigualdad triangular} } < d(a, p) + \delta' = \delta
$$

En conclusión, como se verifica $d(a, x) < \delta$, comprobamos que $\forall x \in B(p, \delta')$ se cumple que $x \in B(a, \delta)$, por lo que necesariamente $B(p, \delta') \subset B(a, \delta)$.

### Parte b
Sabemos que $A$ es abierto, lo que significa que todos los puntos de $A$ son interiores: $\forall x \in A$, $\exists \delta \in \mathbb{R}^{+}$ tal que $B(x, \delta) \subset A$. Como $p \in A$, entonces $\exists \delta \in \mathbb{R}^{+}$ tal que $B(p, \delta) \subset A$.

Tenemos que probar que el conjunto $A - p$ mantiene también es abierto, lo que implica que quitar un punto (o una cantidad finita de puntos) de un conjunto abierto no afecta a su calidad de abierto:
Sea $x \in A - p$. Queremos probar que $\exists \delta \in \mathbb{R}^{+}$ tal que $B(x, \delta) \subset A$. Basta considerar un $\delta$ que verifique que:
$$
\begin{align}
&p \not \in B(x, \delta) \\
&B(x, \delta) \subset A
\end{align} \implies B(x, \delta) \subset A - \{ p \}
$$

Por esta razón, es importante establecer un $\delta$ que sea el mínimo entre la distancia de $x$ a $p$, y la distancia al borde más cercano de $A$. Podemos aprovechar que $A$ es abierto para determinar dicha distancia, sabiendo que $x \in A - p \subset A \implies x \in A$. Entonces, existe una distancia "segura" al borde más cercano $\delta'$, tal que $B(x, \delta') \subset A$.

Habiendo dicho esto, podemos considerar $\delta = \min \{ d(x, p), \delta' \}$. Por construcción, sabemos que se verifican las dos condiciones mencionadas:
- Como $\delta \leq \delta'$, podemos confirmar que $B(x, \delta) \subset A$.
- Como $\delta \leq d(x, p)$, podemos confirmar que $p \not \in B(x, \delta)$.
Entonces, se verifica $B(x, \delta) \subset A - \{ p \}$.

En conclusión, $A - p$ también es abierto.

---
## Ejercicio 3
$A \subset \mathbb{R}^{2}$ abierto y $C = A \cap (\mathbb{Q} \times \mathbb{Q})$. Entonces, analicemos $C$:

$A$ es abierto, por lo que todos los elementos son interiores. Como $C$ únicamente está formado por racionales, excluye a los irracionales. De esta forma, por la densidad de dichos conjuntos, sabemos que para cualquier $c \in C$, se verifica que $\forall \delta > 0, B(c, \delta) \cap C \neq \emptyset \land B(c, \delta) \cap C^{C} \neq \emptyset$. Entonces, determinamos que todos los puntos del conjunto son frontera.

De esta manera:
$$
\begin{align}
\mathring{C} &= \emptyset \\
\partial C &= C \\
\overline{C} &= \mathring{C} \cup \partial C = C
\end{align}
$$

CORRECCIÓN:
No solo $C$ es frontera de $C$, sino también los puntos de $A$ (incluyendo su frontera), ya que para cualquier $a \in A$, $a \cap C \neq \emptyset$ y $a \cap C^{C} \neq \emptyset$.

Además, la clausura de $C$ está constituida por la clausura de $A$, ya que cualquier punto de $A$ (ya sea frontera o interior) o fuera de $A$ (que sea frontera) es frontera de $C$ (recordemos que $C$ no tiene puntos interiores).

En conclusión:
$$
\begin{align}
\mathring{C} &= \emptyset \\
\partial C &= \overline{A} \\
\overline{C} &= \mathring{C} \cup \partial C = \overline{A}
\end{align}
$$


---
## Ejercicio 4
### Parte a
Tenemos que probar que:
$$
\forall a \in A, \exists \delta > 0 \text{ tal que } B(a, \delta) \subset A \implies \forall a + b \in A + B, \exists \delta' > 0 \text{ tal que } B(a + b, \delta') \subset A + B
$$

Consideramos $a \in A$, $b \in B$, tal que $a + b \in A + B$. Como $A$ es abierto, sabemos que todos sus puntos son interiores: $\exists \delta > 0$ tal que $B(a, \delta) \subset A$.

Supongamos que $A + B$ no es abierto. Entonces, existe $a + b$ tal que $\forall \delta' > 0$, $B(a + b, \delta') \cap (A + B)^{c} \neq 0$. Por lo tanto, $a + b$ es frontera de $A + B$.

La pregunta es, ¿podemos extraer información del $a$ y $b$ que conforman $a + b$?

No tenemos información del conjunto $B$ por lo que $b$ podría ser interior o frontera, pero $a$ debe ser interior por hipótesis.

Consideremos $b$ frontera de $B$. Si consideramos $a$ interior de $A$, entonces existe una bola para la cual $a$ está completamente rodeado de puntos de $A$, los cuales también tienen la cualidad de ser internos. Entonces, dicha cualidad se traslada a los puntos formados $a + b$, siendo también interiores de $A + B$. De esta manera, es necesario considerar $a$ frontera para conformar un $a + b$ frontera de $A + B$.

Sin embargo, esto rompe con la hipótesis establecida. La asunción que nos llevó a está incoherencia es el considerar que $A + B$ no es abierto.

En conclusión, $A + B$ es abierto.

---
## Ejercicio 5
### Parte a
$$
A \text{ es abierto } \Longleftrightarrow A \cap \partial A = \emptyset
$$
$(\implies)$ Como $A$ es abierto, todos los elementos de $A$ son interiores: $\forall a \in A$, $\exists \delta > 0$ tal que $B(a, \delta) \subset A$

Entonces, se cumple que $A = \mathring{A}$. Como todos los elementos son interiores, significa que no hay puntos frontera en $A$, todos pertenecen al complemento. Considerando $A = \mathring{A}$, y sabiendo que $\mathring{A} \cap \partial A = \emptyset$ en todos los casos, entonces:
$$
A \text{ es abierto } \implies A \cap \partial A = \emptyset
$$

$(\impliedby)$ Sabemos que $A \cap \partial A = \emptyset$. Como $\partial A$ es el conjunto de puntos frontera de $A$, entonces $A$ no contiene puntos frontera (si $a \in A$, entonces $a \not \in \partial A$, por lo que $a$ es necesariamente interior, $\forall a \in A$). Sabiendo que los puntos de un conjunto pueden ser interiores, frontera o exteriores, y los exteriores pertenecen al complemento, entonces deducimos que todos los puntos de $A$ son interiores. En conclusión, por definición determinamos que $A$ es abierto:
$$
A \cap \partial A = \emptyset \implies A \text{ es abierto }
$$

### Parte b
$$
\mathring{A} = \overline{A} - \partial A \text{ es un conjunto abierto}
$$
Tenemos que probar que todos los puntos de $\mathring{A}$ son interiores:
$$
\forall a \in \mathring{A}, \exists \delta > 0 \text{ tal que } B(a, \delta) \subset \mathring{A}
$$
De esta forma, $a \in \mathring{A}$ verifica que:
- $a \in \overline{A}$
- $a \not \in \partial A$

Como $a$ no es frontera, pero pertenece a la clausura $\overline{A}$ (conjunto conformado por los puntos interiores y frontera de $A$), entonces necesariamente es interior, por lo que verifica: $\exists \delta > 0$ tal que $B(a, \delta) \subset \mathring{A}$.

En conclusión, $\mathring{A}$ es abierto.

### Parte c
$$
A \text{ es cerrado } \Longleftrightarrow \partial A \subset A \Longleftrightarrow A' \subset A
$$
Estudiamos el primer sii:
$$
A \text{ es cerrado } \Longleftrightarrow \partial A \subset A
$$
$(\implies)$ Como $A$ es cerrado, entonces su complemento es abierto. Esto significa que $A^{C} = \mathring{A^{C}}$, por lo que todos los puntos de $A^{C}$ son interiores.

Sabiendo que $A$ y $A^{C}$ comparten su frontera, si todos los puntos de $A^{C}$ son interiores, entonces toda la frontera pertenece a $A$.

Por lo tanto:
$$
A \text{ es cerrado } \implies \partial A \subset A
$$

$(\impliedby)$ Sabemos que $\partial A \subset A$, por lo que $A$ contiene a todos sus puntos frontera. Como $A$ y $A^{C}$ comparten la frontera, y la misma pertenece a $A$, entonces $A^{C}$ no contiene puntos frontera. Por lo tanto $A^{C}$ es abierto.

En conclusión, por definición determinamos que $A$ es cerrado:
$$
\partial A \subset A \implies A \text{ es cerrado }
$$

Pasamos al segundo sii:
$$
\partial A \subset A \Longleftrightarrow A' \subset A
$$
$(\implies)$ Sabemos que $\partial A \subset A$, por lo que $A$ contiene a todos sus puntos frontera. Como probamos antes, esto quiere decir que $A$ es cerrado.

Por proposición, un conjunto ($A$) es cerrado si y solo si contiene a todos sus puntos de acumulación ($A'$).

De esta manera:
$$
\partial A \subset A \implies A' \subset A
$$

$(\impliedby)$ Sabemos que $A' \subset A$, por lo que $A$ contiene a todos sus puntos de acumulación. Por proposición, un conjunto ($A$) es cerrado si y solo si contiene a todos sus puntos de acumulación ($A'$).

Necesariamente, si $A$ es cerrado entonces el complemento es abierto, por lo que todos sus puntos son interiores. Como ambos comparten frontera, esto significa que todos los puntos frontera pertenecen a $A$.

En conclusión:
$$
A' \subset A \implies \partial A \subset A
$$

### Parte d
$$
\overline{A} = A \cup \partial A \text{ es un conjunto cerrado}
$$
Tenemos que probar que el complemento es abierto.

Sabemos que $\overline{A}$ y $\overline{A}^{c}$ comparten frontera. Por la definición de $\overline{A}$, contiene a todos los puntos frontera. De esta forma, $\overline{A}^{c}$ no contiene puntos frontera, por lo que todos sus puntos son internos.

En conclusión, aplicando la definición determinamos que $\overline{A}^{c}$ es abierto, y por lo tanto, $\overline{A}$ es cerrado.

### Parte e
Para probar que $A'$ es cerrado, consideremos la siguiente proposición:
Un conjunto ($A$) es cerrado si y solo si contiene a todos sus puntos de acumulación ($A'$).

En este caso, $A'$ es el conjunto de todos los puntos de acumulación de $A$ ($A$ sin sus puntos aislados).

Sin embargo, si analizamos la definición, $a \in A' \implies \forall \delta > 0, B^{*}(a, \delta) \cap A \neq \emptyset$, podemos ver que todos los puntos de acumulación de $A$ también son puntos de acumulación de $A'$.

De esta forma, todos los puntos de $A'$ son puntos de acumulación de si mismo, y por lo tanto contiene a todos sus puntos de acumulación.

En conclusión, $A'$ es cerrado.

Otra forma de verlo:

Sabemos que $a \in A'$ si es punto de acumulación, lo que implica que:
- $a$ es interior.
- $a$ es frontera (no aislado).

De esta manera, $a$ es punto de acumulación de $A$ $\Longleftrightarrow$ $a$ es punto de acumulación de $A'$.

Entonces, podemos confirmar que $A'$ contiene a todos sus puntos de acumulación, y por lo tanto (por proposición) es cerrado.

---
## Ejercicio 6
### Parte a
Tenemos $(A_{\lambda})_{\lambda \in \mathcal{L}}$ una familia de conjuntos abiertos $A_{\lambda} \subset \mathbb{R}^{n}$, y queremos probar que su unión $\underset{ \lambda } \cup A_{\lambda}$ es un conjunto abierto.

Consideremos $a \in \underset{ \lambda } \cup A_{\lambda}$. Queremos probar que $a$ es interior, por lo que $\exists \delta > 0$ tal que $B(a, \delta) \subset \underset{ \lambda } \cup A_{\lambda}$.

Como $a$ pertenece a la unión de todos los conjuntos, entonces necesariamente pertenece a al menos uno de ellos:
$$
a \in \underset{ \lambda } \cup A_{\lambda} \Longleftrightarrow a \in A_{\lambda}, \lambda \in \mathcal{L}
$$

De esta forma, como $A_{\lambda}$ es abierto, entonces $\exists \delta > 0$ tal que $B(a, \delta) \subset A_{\lambda}$.

Entonces, como $A_{\lambda} \subset \underset{ \lambda } \cup A_{\lambda}$, y determinamos que $B(a, \delta) \subset A_{\lambda}$, por transitividad
$$
B(a, \delta) \subset \underset{ \lambda } \cup A_{\lambda}
$$

En conclusión, $a$ es interior a $\underset{ \lambda } \cup A_{\lambda}$, y por lo tanto el conjunto es abierto.

### Parte b
Tenemos $A_{1}, A_{2}, \dots, A_{n}$ conjuntos abiertos y queremos probar que $A_{1} \cap A_{2} \cap \dots \cap A_{n}$ también es un conjunto abierto.

De esta manera, consideramos $a \in A_{1} \cap A_{2} \cap \dots \cap A_{n}$, y queremos probar que $a$ es un punto interior. Como $a \in A_{1} \cap A_{2} \cap \dots \cap A_{n}$, entonces:
- $a \in A_{1} \Longleftrightarrow \exists \delta_{1} > 0$ tal que $B(a, \delta_{1}) \subset A_{1}$
- $a \in A_{2} \Longleftrightarrow \exists \delta_{2} > 0$ tal que $B(a, \delta_{2}) \subset A_{2}$
- $\vdots$
- $a \in A_{n} \Longleftrightarrow \exists \delta_{n} > 0$ tal que $B(a, \delta_{n}) \subset A_{n}$

Como $a$ pertenece a la intersección, todas las condiciones anteriores se cumplen a la vez. Como la inclusión se cumple para los radios establecidos, también se cumple para cualquier radio menor. Entonces, sabiendo que necesariamente uno de los radios es el mínimo, consideramos $\delta = \min \{ \delta_{1}, \delta_{2}, \dots, \delta_{n} \}$.

Por construcción, todas las bolas comparten el mismo centro, por lo tanto:
$$
B(a, \delta) \subseteq B(a, \delta_{i}), \forall i \in \{ 1, \dots, n \}
$$
Como $B(a, \delta)$ se encuentra incluida en todas las bolas consideradas anteriormente, podemos afirmar que:
$$
B(a, \delta) \subset A_{i}, \forall i \in \{ 1, \dots, n \} \Longleftrightarrow B(a, \delta) \subset A_{1} \cap A_{2} \cap \dots \cap A_{n}
$$

En conclusión, $\exists \delta > 0$ tal que $B(a, \delta) \subset A_{1} \cap A_{2} \cap \dots \cap A_{n}$, y como $a$ es un punto genérico de la intersección, probamos que todo punto de la intersección es interior, comprobando que $A_{1} \cap A_{2} \cap \dots \cap A_{n}$ es abierto.

### Parte c
Podemos formar una intersección de una cantidad arbitraria de conjuntos abiertos, los cuales están incluidos unos en los otros. De esta forma, si tenemos infinitos conjuntos, la intersección estará dada por un único punto. Sin embargo, el conjunto conformado por un único elemento no es un conjunto abierto, ya que dicho elemento no es interior: es frontera, puesto que para cualquier radio, la bola formada en el centro correspondiente interseca tanto al conjunto (el punto frontera) como al complemento.

En conclusión, la afirmación no es verdadera.

### Parte d

---
## Ejercicio 7
Analizamos la convergencia de cada sucesión, estudiando cada coordenada por separado (haciendo tender a $\infty$ a $n$ en todas a la vez). En caso de que no converjan, aplicamos la estrategia vista en clase para encontrar una subsucesión convergente:
- Si al menos una coordenada es una sucesión no acotada (sin subsucesiones convergente), entonces la sucesión general es no convergente.
- Si todas sus coordenadas son sucesiones acotadas (o tienen al menos una subsucesión convergente), entonces determinamos la subsucesión convergente en cada coordenada, restringiendo el conjunto considerado para la coordenada siguiente (con tal de asegurar la convergencia de la sucesión general).

### Parte a
$$
a_{n} = \left( e^{-n}, \frac{3}{n} \right)
$$
$$
\lim_{ n \to \infty } e^{-n} = 0
$$
$$
\lim_{ n \to \infty } \frac{3}{n} = 0
$$
En conclusión, la sucesión $a_{n}$ es convergente, y converge a $(0, 0)$:
$$
\lim_{ n \to \infty }  \left( e^{-n}, \frac{3}{n} \right) = (0, 0)
$$

### Parte b
$$
b_{n} = \left( e^{-n} + 2, [1 + (-1)^{n}]n \right)
$$
$$
\lim_{ n \to \infty } e^{-n} + 2 = 0 + 2 = 2
$$
$$
\lim_{ n \to \infty } [1 + (-1)^{n}]n = \text{?}
$$
El límite anterior no existe, sino que la sucesión oscila entre $4n$ (para valores pares), y $0$ (para valores impares):
$$
\lim_{ n \to \infty } [1 + (-1)^{2n}]2n = \lim_{ n \to \infty } 4n = +\infty
$$
$$
\lim_{ n \to \infty } [1 + (-1)^{2n + 1}](2n + 1) = 0
$$
De esta manera, encontramos una subsucesión convergente: $[1 + (-1)^{2n + 1}](2n + 1)$.

En conclusión, la sucesión $b_{n}$ oscila, pero la subsucesión $b_{2n + 1}$ es convergente, y converge a $(0, 0)$:
$$
\lim_{ n \to \infty } \left( e^{-2n - 1} + 2, [1 + (-1)^{2n + 1}](2n + 1) \right) = (2, 0)
$$

### Parte c
$$
c_{n} = \left( (-1)^{n}, (-1)^{n} + \frac{1}{n} \right)
$$
Como $(-1)^{n}$ y $\frac{1}{n}$ están acotadas, y $\lim_{ n \to \infty } \frac{1}{n} = 0$ podemos confirmar que:
$$
\lim_{ n \to \infty } (-1)^{n} + \frac{1}{n} = \lim_{ n \to \infty } (-1)^{n} + \lim_{ n \to \infty } \frac{1}{n} = \lim_{ n \to \infty } (-1)^{n} + 0 = \lim_{ n \to \infty } (-1)^{n}
$$
$$
\implies \lim_{ n \to \infty } (-1)^{n} + \frac{1}{n} = \lim_{ n \to \infty } (-1)^{n}
$$
Sin embargo, $\lim_{ n \to \infty } (-1)^{n}$ no existe, ya que la sucesión oscila entre -1 (para valores impares) y 1 (para valores pares). Por esta razón, podemos determinar dos subsucesiones convergentes:
$$
\lim_{ n \to \infty } (-1)^{2n} = 1
$$
$$
\lim_{ n \to \infty } (-1)^{2n + 1} = -1
$$

En conclusión, la sucesión $c_{n}$ oscila, pero las subsucesiones $c_{2n}$ y $c_{2n + 1}$ son convergentes, y convergen a:
$$
\lim_{ n \to \infty } \left( (-1)^{2n}, (-1)^{2n} + \frac{1}{2n} \right) = (1, 1)
$$
$$
\lim_{ n \to \infty } \left( (-1)^{2n + 1}, (-1)^{2n + 1} + \frac{1}{2n + 1} \right) = (-1, -1)
$$

### Parte d
$$
d_{n} = \left( n((-1)^{n} + 1), e \right)
$$
La sucesión $e$ es constante, y converge a $e$:
$$
\lim_{ n \to \infty } e = e
$$
Si analizamos lo que sucede con $n((-1)^{n} + 1)$, podemos ver que la sucesión oscila, pudiendo estudiar dos subsucesiones con un comportamiento regular (una de ellas convergente):
$$
\lim_{ n \to \infty } 2n((-1)^{2n} + 1) = \lim_{ n \to \infty } 2n(1 + 1) = \lim_{ n \to \infty } 4n = +\infty
$$
$$
\lim_{ n \to \infty } (2n + 1)((-1)^{2n + 1} + 1) = \lim_{ n \to \infty } (2n + 1)(-1 + 1) = \lim_{ n \to \infty } (2n + 1) \cdot 0 = 0
$$

En conclusión, la sucesión $d_{n}$ oscila, pero la subsucesión $d_{2n + 1}$ es convergente, y converge a $(0, e)$:
$$
\lim_{ n \to \infty } \left( (2n + 1)((-1)^{2n + 1} + 1), e \right) = (0, e)
$$

### Parte e
$$
e_{n} = \left( \sin\left( \frac{n\pi}{8} \right), \cos\left( \frac{n\pi}{3} \right) \right)
$$
La sucesión oscila infinitamente, por lo que no converge. En este caso, tomaremos como referencia el procedimiento seguido en el teórico para probar el teorema que mencionaba la convergencia de subsucesiones de sucesiones acotadas en $R^{n}$: buscaremos cuales son las subsucesiones para las cuales $\sin\left( \frac{n\pi}{8} \right)$ es convergente, y luego con esas subsucesiones, veremos que sub-subsucesiones de $\cos\left( \frac{n\pi}{3} \right)$ es convergente.

Estudiando $\sin\left( \frac{n\pi}{8} \right)$ según el comportamiento de la función $\sin$ podemos encontrar las siguientes sucesiones convergentes (entre otras, aunque manejaremos números enteros):
$$
\lim_{ n \to \infty } \sin\left( \frac{4n\pi}{8} \right) = \lim_{ n \to \infty } \sin\left( \frac{n\pi}{2} \right) = 0
$$
$$
\lim_{ n \to \infty } \sin\left( \frac{(8n + 2)\pi}{8} \right) = \lim_{ n \to \infty } \sin\left( \frac{(4n + 1)\pi}{4} \right) = 1
$$
$$
\lim_{ n \to \infty } \sin\left( \frac{(8n + 6)\pi}{8} \right) = \lim_{ n \to \infty } \sin\left( \frac{(4n + 3)\pi}{4} \right) = -1
$$

De esta manera utilizaremos las subsucesiones definidas para encontrar subsucesiones convergentes de $\cos\left( \frac{n\pi}{3} \right)$. Consideremos la subsucesión $4n$, para la cual $\cos\left( \frac{n\pi}{3} \right)$ toma tres valores diferentes:
$$
\begin{align}
&\cos\left( \frac{4\pi}{3} \right) = \cos\left( \pi + \frac{1}{3}\pi \right) = -\frac{1}{2} \\
&\cos\left( \frac{8\pi}{3} \right) = \cos\left( 2\pi + \frac{2}{3}\pi \right) = -\frac{1}{2} \\
&\cos\left( \frac{12\pi}{3} \right) = \cos\left( 4\pi \right) = 1 \\
&\cos\left( \frac{16\pi}{3} \right) = \cos\left( 5\pi + \frac{1}{3}\pi \right) = -\frac{1}{2} \\
&\cos\left( \frac{20\pi}{3} \right) = \cos\left( 6\pi + \frac{2}{3}\pi \right) = -\frac{1}{2} \\
&\cos\left( \frac{24\pi}{3} \right) = \cos\left( 4\pi \right) = 1 \\
&\vdots
\end{align}
$$
De esta forma:
$$
\begin{align}
&\lim_{ n \to \infty } \cos\left( \frac{(12n + 4)\pi}{3} \right) = \lim_{ n \to \infty } \cos\left( \left( 4n + \frac{4}{3} \right)\pi \right) = -\frac{1}{2} \\
&\lim_{ n \to \infty } \cos\left( \frac{(12n + 8)\pi}{3} \right) = \lim_{ n \to \infty } \cos\left( \left( 4n + \frac{8}{3} \right)\pi \right) = -\frac{1}{2} \\
&\lim_{ n \to \infty } \cos\left( \frac{12n\pi}{3} \right) = \lim_{ n \to \infty } \cos\left( 4n\pi \right) = 1
\end{align}
$$

En conclusión, la sucesión $e_{n}$ oscila, pero podemos considerar las siguientes subsucesiones convergentes:
$$
\begin{align}
&\lim_{ n \to \infty } \left( \sin\left( \frac{(12n + 4)\pi}{8} \right), \cos\left( \frac{(12n + 4)\pi}{3} \right) \right) = \left( 0, -\frac{1}{2} \right) \\
&\lim_{ n \to \infty } \left( \sin\left( \frac{(12n + 8)\pi}{8} \right), \cos\left( \frac{(12n + 8)\pi}{3} \right) \right) = \left( 0, -\frac{1}{2} \right) \\
&\lim_{ n \to \infty } \left( \sin\left( \frac{12n\pi}{8} \right), \cos\left( \frac{12n\pi}{3} \right) \right) = \left( 0, 1 \right)
\end{align}
$$

---
## Ejercicio 8
### Parte a
Consideremos una sucesión $a_{k}$ en $\mathbb{R}^{n}$ genérica, tal que $a_{k} = (a_{k, 1}, a_{k, 2}, \dots, a_{k, n})$, y sea $L \in \mathbb{R}^{n}$ tal que $L = (L_{1}, L_{2}, \dots, L_{n})$, queremos probar que
$$
\lim_{ k \to \infty } a_{k} = L \implies \lim_{ k \to \infty } a_{k, i} = L_{i}, \forall i \in \{ 1, \dots, n \}
$$
(Recordemos que en el teórico probamos también el recíproco, el cual es verdadero).

Sabemos que $\lim_{ k \to \infty } a_{k} = L$. Considerando la norma dos (aunque podríamos considerar cualquier otra), sabemos que
$$
0 \leq d(a_{k, i}, L_{i}) = |a_{k, i} - L_{i}| \leq d(a_{k}, L) = ||a_{k} - L||_{2}
$$
Esto es trivial, siendo visible si desarrollamos la norma dos:
$$
0 \leq |a_{k, i} - L_{i}| \leq \sqrt{ (a_{k, 1} - L_{1})^{2} + (a_{k, 2} - L_{2})^{2} + \dots + (a_{k, n} - L_{n})^{2} }
$$

Al establecer dicha desigualdad, y considerando que $\lim_{ k \to \infty } a_{k} = L$, podemos deducir que
$$
\lim_{ k \to \infty } ||a_{k} - L||_{2} = 0
$$

Entonces, aplicando el teorema del Sándwich, concluimos que
$$
\begin{align}
\lim_{ k \to \infty } 0 \leq &\lim_{ k \to \infty } |a_{k, i} - L_{i}| \leq \lim_{ k \to \infty } ||a_{k} - L||_{2} \\
0 \leq &\lim_{ k \to \infty } |a_{k, i} - L_{i}| \leq 0
\end{align}
$$

Finalmente, determinamos que $\lim_{ k \to \infty } |a_{k, i} - L_{i}| = 0$, por lo que
$$
\lim_{ k \to \infty } a_{k, i} = L_{i}, \forall i \in \{ 1, \dots, n \}
$$

### Parte b
Tenemos un conjunto $A$ formado por los infinitos elementos de una sucesión $x_{n}$ en $\mathbb{R}^{2}$, la cual converge a $p$: $\lim_{ n \to \infty } x_{n} = p$. De esta forma, necesariamente $p \in \mathbb{R}^{2}$.

Como el conjunto $A$ contiene a los elementos de la sucesión, y la misma converge a $p$, entonces $p$ es necesariamente el único punto de acumulación, ya que es el único punto que verifica:
$$
\forall \epsilon > 0, B^{*}(p, \epsilon) \cap A \neq \emptyset
$$
Ya que como el conjunto está conformado en base a una función con dominio en los naturales (sucesión), entonces para cualquier otro punto, existirá un $\epsilon$ a partir del cual la bola reducida esté completamente contenida en el complemento $A^{C}$.

Anteriormente, habíamos visto que los puntos interiores son necesariamente puntos de acumulación. De esta manera, podemos determinar que el único posible punto interior es $p$. Sin embargo, por la densidad de $\mathbb{R}^{2}$, necesariamente existirán elementos del complemento, para toda bola de centro $p$. Entonces, el conjunto $A$ no tiene puntos interiores.

Como para todos los puntos de $A$, para cualquier bola encontraremos elementos del complemento además de elementos de $A$ (por ejemplo, el centro de la bola), entonces todos los puntos de $A$ son frontera.

De esta forma, la clausura de $A$ se corresponde con $A$.

En conclusión:
$$
\begin{align}
\mathring{A} &= \emptyset \\
\partial A &= A \cup \{ p \} \\
A' &= \{ p \} \\
\overline{A} &= A \cup \partial A = A \cup \{ p \}
\end{align}
$$
$A$ es cerrado, ya que contiene a todos sus puntos frontera (además de a todos sus puntos de acumulación).

CORRECCIÓN:
$p$ puede no pertenecer a $A$, y hay infinidad de ejemplos para probarlo. Por esta razón, $A$ es cerrado si y solo si $p \in A$.

### Parte c
Comenzamos probando la implicación directa:
$(\implies)$ $a$ es un punto de acumulación de $X$. De esta forma:
$$
\forall \epsilon > 0, B^{*}(a, \epsilon) \cap X \neq \emptyset
$$
Esto quiere decir que sin importar el tamaño del radio considerado, siempre encontraremos elementos de $X$ en la bola reducida $B^{*}(a, \epsilon)$. Entonces, construyamos una sucesión que cumpla con la implicación que queremos probar:

Consideremos $\epsilon_{k} = \frac{1}{k}$, tal que el k-ésimo elemento de la sucesión $x_{k}$ es un elemento del conjunto $B^{*}(a, \epsilon_{k}) \cap X$. De esta forma, como para cada valor de $k$, $\epsilon_{k}$ es cada vez más pequeño, dicha sucesión convergerá a $a$, y sabemos que es posible realizar dicha construcción, ya que $a$ es un punto de acumulación de $X$ (siempre encontraremos elementos de $X$ sin importar que tan pequeño sea el radio considerado).

En conclusión, logramos construir una sucesión $(x_{k}) \subset X - \{ a \}$ tal que $\lim_{ k \to \infty } x_{k} = a$.

Pasamos a probar el recíproco:
$(\impliedby)$ Existe una sucesión $(x_{k}) \subset X - \{ a \}$ tal que $\lim_{ k \to \infty } x_{k} = a$. Esto quiere decir que:
$$
\forall \epsilon > 0, \exists k_{0} \in \mathbb{N} \text{ tal que } \forall k \geq k_{0} \text{ se cumple que } x_{k} \in B^{*}(a, \epsilon)
$$
(Consideramos la bola reducida ya que $(x_{k}) \subset X - \{ a \}$, lo que significa que $x_{k} \neq a, \forall k \in \mathbb{N}$).

En base a la definición de convergencia, y sabiendo que $x_{k}$ está conformado por elementos de $X$ excluyendo a $a$, podemos determinar que:
$$
\forall \epsilon > 0, B^{*}(a, \epsilon) \cap X \neq \emptyset
$$
ya que $\exists k_{0}$ tal que $x_{k} \subset B^{*}(a, \epsilon)$, con $k \geq k_{0}$.

En conclusión, $a$ es un punto de acumulación de $X$.
