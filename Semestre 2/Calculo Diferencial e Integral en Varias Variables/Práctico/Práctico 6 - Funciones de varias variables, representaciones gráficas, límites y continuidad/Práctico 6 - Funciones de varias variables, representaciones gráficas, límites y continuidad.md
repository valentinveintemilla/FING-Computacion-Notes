# 1 - Ejercicios del práctico
## Ejercicio 1
### Función a
$$
Dom(F_{a}) = \mathbb{R}^{2}
$$
![[Ejercicio 1 - Función a.png]]

### Función b
$$
Dom(F_{b}) = \mathbb{R}^{2}
$$
![[Ejercicio 1 - Función b.png]]

### Función d
$$
Dom(F_{d}) = \mathbb{R}^{2} \setminus \{ (x, y) \in \mathbb{R}^{2} : x = 0 \}
$$
![[Ejercicio 1 - Función d.png]]

### Función e
$$
Dom(F_{e}) = \mathbb{R}^{2}
$$
![[Ejercicio 1 - Función e.png]]

---
## Ejercicio 2
### Función a
Analizamos el dominio:
$$
\begin{align}
Dom(F_{a}) &= \mathbb{R}^{3} \setminus \{ (x, y, z) \in \mathbb{R}^{3} : x - y - z = 0 \} \\
&= \mathbb{R}^{3} \setminus \{ (x, y, x - y) \in \mathbb{R}^{3} : x, y \in \mathbb{R} \} \\
&= \{ (x, y, z) \in \mathbb{R}^{3} : x - y - z \neq 0 \}
\end{align}
$$

Analizamos los conjuntos de nivel:
$$
C_{0} = \left\{  (x, y, z) \in \mathbb{R}^{3} : \frac{x}{x - y - z} = 0  \right\} = \{ (0, y, z) \in \mathbb{R}^{3} : y, z \in \mathbb{R} \}
$$
$$
\begin{align}
C_{1} &= \left\{  (x, y, z) \in \mathbb{R}^{3} : \frac{x}{x - y - z} = 1  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x = x - y - z  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : -y - z = 0  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : z = -y  \right\} \\
&= \left\{  (x, y, -y) \in \mathbb{R}^{3} : x, y \in \mathbb{R}  \right\}
\end{align}
$$
$$
\begin{align}
C_{2} &= \left\{  (x, y, z) \in \mathbb{R}^{3} : \frac{x}{x - y - z} = 2  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x = 2x - 2y - 2z  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : -x = -2y - 2z  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x = 2y + 2z  \right\} \\
&= \left\{  (2y + 2z, y, z) \in \mathbb{R}^{3} : y, z \in \mathbb{R}  \right\}
\end{align}
$$
$$
\begin{align}
C_{3} &= \left\{  (x, y, z) \in \mathbb{R}^{3} : \frac{x}{x - y - z} = 3  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x = 3x - 3y - 3z  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : -2x = -3y - 3z  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x = \frac{3}{2}y + \frac{3}{2}z  \right\} \\
&= \left\{  \left( \frac{3}{2}y + \frac{3}{2}z, y, \right) \in \mathbb{R}^{3} : y, z \in \mathbb{R}  \right\}
\end{align}
$$
$$
\begin{align}
C_{4} &= \left\{  (x, y, z) \in \mathbb{R}^{3} : \frac{x}{x - y - z} = 4  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x = 4x - 4y - 4z  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : -3x = -4y - 4z  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x = \frac{4}{3}y + \frac{4}{3}z  \right\} \\
&= \left\{  \left( \frac{4}{3}y + \frac{4}{3}z, y, z \right) \in \mathbb{R}^{3} : y, z \in \mathbb{R}  \right\}
\end{align}
$$
$$
\begin{align}
C_{-1} &= \left\{  (x, y, z) \in \mathbb{R}^{3} : \frac{x}{x - y - z} = -1  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x = -x + y + z  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : 2x = y + z  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x = \frac{1}{2}y + \frac{1}{2}z  \right\} \\
&= \left\{  \left( \frac{1}{2}y + \frac{1}{2}z, y, z \right) \in \mathbb{R}^{3} : y, z \in \mathbb{R}  \right\}
\end{align}
$$
$$
\begin{align}
C_{-2} &= \left\{  (x, y, z) \in \mathbb{R}^{3} : \frac{x}{x - y - z} = -2  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x = -2x + 2y + 2z  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : 3x = 2y + 2z  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x = \frac{2}{3}y + \frac{2}{3}z  \right\} \\
&= \left\{  \left( \frac{2}{3}y + \frac{2}{3}z, y, z \right) \in \mathbb{R}^{3} : y, z \in \mathbb{R}  \right\}
\end{align}
$$

En conclusión:
$$
\begin{align}
C_{1} &= \left\{  (x, y, -y) \in \mathbb{R}^{3} : x, y \in \mathbb{R}  \right\} \\
C_{a} &= \left\{  \left( \frac{a}{a - 1}y + \frac{a}{a - 1}z, y, z \right) \in \mathbb{R}^{3} : y, z \in \mathbb{R}  \right\}, \forall a \in \mathbb{Z} \in (-\infty, 0] \cup (1, +\infty)
\end{align}
$$

### Función b
Analizamos el dominio:
$$
Dom(F_{b}) = \mathbb{R}^{3}
$$
(ya que la función $\sin$ está bien definida para cualquier valor real).

Analizamos los conjuntos de nivel:
$$
\begin{align}
C_{0} &= \left\{  (x, y, z) \in \mathbb{R}^{3} : \sin(x^{2} + y^{2} + z^{2}) = 0  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x^{2} + y^{2} + z^{2} = n\pi, n \in \mathbb{Z}  \right\}
\end{align}
$$
El conjunto se corresponde con todas las esferas de centro $(0, 0, 0)$ y radio $\sqrt{ n\pi }$, con $n \in \mathbb{Z}$.
$$
\begin{align}
C_{1} &= \left\{  (x, y, z) \in \mathbb{R}^{3} : \sin(x^{2} + y^{2} + z^{2}) = 1  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x^{2} + y^{2} + z^{2} = \frac{\pi}{2} + 2n\pi, n \in \mathbb{Z}  \right\}
\end{align}
$$
El conjunto se corresponde con todas las esferas de centro $(0, 0, 0)$ y radio $\sqrt{ \frac{\pi}{2} + 2n\pi }$, con $n \in \mathbb{Z}$.
$$
\begin{align}
C_{1} &= \left\{  (x, y, z) \in \mathbb{R}^{3} : \sin(x^{2} + y^{2} + z^{2}) = -1  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x^{2} + y^{2} + z^{2} = \frac{3\pi}{2} + 2n\pi, n \in \mathbb{Z}  \right\}
\end{align}
$$
El conjunto se corresponde con todas las esferas de centro $(0, 0, 0)$ y radio $\sqrt{ \frac{3\pi}{2} + 2n\pi }$, con $n \in \mathbb{Z}$.

En este caso, todos los conjuntos de nivel están conformados por esferas con centro $(0, 0, 0)$, y radio dado por la raíz de los valores que hace que la función $\sin$ valga $p$ (siendo $p$ la imagen que estamos considerando).

### Función c
Analizamos el dominio:
$$
\begin{align}
Dom(F_{c}) &= \mathbb{R}^{3} \setminus \{ (x, y, z) \in \mathbb{R}^{3} : x^{2} + y^{2} + z^{2} = 1 \} \\
&= \{ (x, y, z) \in \mathbb{R}^{3} : x^{2} + y^{2} + z^{2} \neq 1 \}
\end{align}
$$
$x^{2} + y^{2} + z^{2} = 1$ se corresponde con el borde (puntos frontera) de la esfera de radio 1 en $\mathbb{R}^{3}$.

Analizamos los conjuntos de nivel:
$$
\begin{align}
C_{0} &= \left\{  (x, y, z) \in \mathbb{R}^{3} : \frac{x + y + z}{1 - x^{2} - y^{2} - z^{2}} = 0  \right\} \\
&= \{ (x, y, z) \in \mathbb{R}^{3} : x + y + z = 0 \} \\
&= \{ (x, y, z) \in \mathbb{R}^{3} : x = -y - z \} \\
&= \{ (-y - z, y, z) \in \mathbb{R}^{3} : y, z \in \mathbb{R} \}
\end{align}
$$
$$
\begin{align}
C_{1} &= \left\{  (x, y, z) \in \mathbb{R}^{3} : \frac{x + y + z}{1 - x^{2} - y^{2} - z^{2}} = 1  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x + y + z = 1 - x^{2} - y^{2} - z^{2}  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x^{2} + x + y^{2} + y + z^{2} + z = 1  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : \left( x^{2} + x + \frac{1}{4} \right) + \left( y^{2} + y + \frac{1}{4} \right) + \left( z^{2} + z + \frac{1}{4} \right) = 1 + \frac{3}{4}  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : \left( x + \frac{1}{2} \right)^{2} + \left( y + \frac{1}{2} \right)^{2} + \left( z + \frac{1}{2} \right)^{2} = \frac{7}{4}  \right\}
\end{align}
$$
Esto representa a todos los $(x, y, z) \in \mathbb{R}^{3}$ que forman parte de la esfera de radio $\sqrt{ \frac{7}{4} } = \frac{\sqrt{ 7 }}{2}$ y centro $\left( -\frac{1}{2}, -\frac{1}{2}, -\frac{1}{2} \right)$.

Intentemos generalizar la idea:
$$
\begin{align}
\implies C_{a} &= \left\{  (x, y, z) \in \mathbb{R}^{3} : \frac{x + y + z}{1 - x^{2} - y^{2} - z^{2}} = a  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x + y + z = a - ax^{2} - ay^{2} - az^{2}  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : ax^{2} + x + ay^{2} + y + az^{2} + z = a  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : \left( ax^{2} + x + \frac{1}{4a} \right) + \left( y^{2} + y + \frac{1}{4a} \right) + \left( az^{2} + z + \frac{1}{4a} \right) = a + \frac{3}{4a}  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : \left( \sqrt{ a }x + \frac{1}{2\sqrt{ a }} \right)^{2} + \left( \sqrt{ a }y + \frac{1}{2\sqrt{ a }} \right)^{2} + \left( \sqrt{ a }z + \frac{1}{2\sqrt{ a }} \right)^{2} = \frac{4a + 3}{4a}  \right\}
\end{align}
$$
En general, esto representa a todos los $(x, y, z) \in \mathbb{R}^{3}$ que forman parte de la esfera de radio $\sqrt{ \frac{4a + 3}{4a} } = \frac{\sqrt{ 4a + 3 }}{2\sqrt{ a }}$ y centro $\left( -\frac{1}{2\sqrt{ a }}, -\frac{1}{2\sqrt{ a }}, -\frac{1}{2\sqrt{ a }} \right)$.

Pero cuidado, esto es válido si y solo si $a \neq 0$. Dicho caso fue analizado de forma aislada.

$$
\begin{align}
C_{-1} &= \left\{  (x, y, z) \in \mathbb{R}^{3} : \frac{x + y + z}{1 - x^{2} - y^{2} - z^{2}} = -1  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x + y + z = -1 + x^{2} + y^{2} + z^{2}  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : x^{2} - x + y^{2} - y + z^{2} - z = 1  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : \left( x^{2} - x + \frac{1}{4} \right) + \left( y^{2} - y + \frac{1}{4} \right) + \left( z^{2} - z + \frac{1}{4} \right) = 1 + \frac{3}{4}  \right\} \\
&= \left\{  (x, y, z) \in \mathbb{R}^{3} : \left( x - \frac{1}{2} \right)^{2} + \left( y - \frac{1}{2} \right)^{2} + \left( z - \frac{1}{2} \right)^{2} = \frac{7}{4}  \right\}
\end{align}
$$
Esto representa a todos los $(x, y, z) \in \mathbb{R}^{3}$ que forman parte de la esfera de radio $\sqrt{ \frac{7}{4} } = \frac{\sqrt{ 7 }}{2}$ y centro $\left( \frac{1}{2}, \frac{1}{2}, \frac{1}{2} \right)$.
De esta manera, verificamos que la generalización anterior también funciona para números enteros menores a 0, cambiando simplemente el centro de la esfera.

### Función d
Analizamos el dominio:
$$
\begin{align}
Dom(F_{d}) &= \mathbb{R}^{2} \setminus \{ (x, y) \in \mathbb{R}^{2} : \min \{ x, y \} = 0 \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : \min \{ x, y \} \neq 0 \}
\end{align}
$$

Analizamos los conjuntos de nivel:
$$
\begin{align}
C_{0} &= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{x + y}{\min \{ x, y \}} = 0  \right\} \\
&= \{ (x, y) \in \mathbb{R}^{2} : x + y = 0 \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : y = -x \} \\
&= \{ (x, -x) \in \mathbb{R}^{2} : x \in \mathbb{R} \}
\end{align}
$$
$$
\begin{align}
C_{1} &= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{x + y}{\min \{ x, y \}} = 1  \right\} \\
&= \{ (x, y) \in \mathbb{R}^{2} : x + y = \min \{ x, y \} \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : (x = 0 \land y < 0) \lor (y = 0 \land x < 0) \}
\end{align}
$$
$$
\begin{align}
C_{2} &= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{x + y}{\min \{ x, y \}} = 2  \right\} \\
&= \{ (x, y) \in \mathbb{R}^{2} : x + y = 2\min \{ x, y \} \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : y = x (\neq 0) \} \\
&= \{ (x, x) \in \mathbb{R}^{2} : x \in \mathbb{R} \} \setminus \{ (0, 0) \}
\end{align}
$$
$$
\begin{align}
C_{a} &= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{x + y}{\min \{ x, y \}} = a  \right\} \\
&= \{ (x, y) \in \mathbb{R}^{2} : x + y = a\min \{ x, y \} \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : (y = (a - 1)x) \lor (x = (a - 1)y) \} \\
&= \{ (x, (a - 1)x) \in \mathbb{R}^{2} : x \in \mathbb{R} \} \cup \{ ((a - 1)y, y) \in \mathbb{R}^{2} : y \in \mathbb{R} \}, \forall a \in \mathbb{Z}, a \geq 2
\end{align}
$$
$$
\begin{align}
C_{-1} &= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{x + y}{\min \{ x, y \}} = -1  \right\} \\
&= \{ (x, y) \in \mathbb{R}^{2} : x + y = -\min \{ x, y \} \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : (y = -2x, x < 0) \lor (x = -2y, y < 0) \} \\
&= \{ (x, -2x) \in \mathbb{R}^{2} : x < 0 \} \cup \{ (-2y, y) \in \mathbb{R}^{2} : y < 0 \}
\end{align}
$$
$$
\begin{align}
C_{-2} &= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{x + y}{\min \{ x, y \}} = -2  \right\} \\
&= \{ (x, y) \in \mathbb{R}^{2} : x + y = -2\min \{ x, y \} \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : (y = -3x, x < 0) \lor (x = -3y, y < 0) \} \\
&= \{ (x, -3x) \in \mathbb{R}^{2} : x < 0 \} \cup \{ (-3y, y) \in \mathbb{R}^{2} : y < 0 \}
\end{align}
$$
$$
\begin{align}
\implies C_{b} &= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{x + y}{\min \{ x, y \}} = b  \right\} \\
&= \{ (x, y) \in \mathbb{R}^{2} : x + y = b\min \{ x, y \} \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : (y = (a - 1)x, x < 0) \lor (x = (a - 1)y, y < 0) \} \\
&= \{ (x, (a - 1)x) \in \mathbb{R}^{2} : x < 0 \} \cup \{ ((a - 1)y, y) \in \mathbb{R}^{2} : y < 0 \}, \forall b \in \mathbb{Z}, b \leq 2
\end{align}
$$

---
## Ejercicio 3
### Función a
Analizamos el dominio:
$$
\begin{align}
Dom(F_{a}) &= \mathbb{R}^{2} \setminus \{ (x, y) \in \mathbb{R}^{2} : x^{2} + y^{2} = 0 \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : x^{2} \neq 0 \land y^{2} \neq 0 \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : x, y \in \mathbb{R} \} \setminus \{ 0, 0 \}
\end{align}
$$
De esta forma, el dominio se corresponde con $\mathbb{R}^{2}$, excluyendo el origen.

Analizamos los conjuntos de nivel:
$$
\begin{align}
C_{1} &= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{1}{\sqrt{ x^{2} + y^{2} }} = 1  \right\} \\
&= \{ (x, y) \in \mathbb{R}^{2} : \sqrt{ x^{2} + y^{2} } = 1 \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : x^{2} + y^{2} = 1 \}
\end{align}
$$
Se corresponde con la circunferencia de radio 1.

$$
\begin{align}
C_{2} &= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{1}{\sqrt{ x^{2} + y^{2} }} = 2  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : \sqrt{ x^{2} + y^{2} } = \frac{1}{2}  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : x^{2} + y^{2} = \frac{1}{4}  \right\}
\end{align}
$$
Se corresponde con la circunferencia de radio $\frac{1}{2}$.


De esta manera, deducimos que $C_{a}$, con $a \in \mathbb{Z}, a \geq 1$ se corresponde con la circunferencia de centro en el origen de radio $\frac{1}{a}$.

### Función b
Analizamos el dominio:
$$
\begin{align}
Dom(F_{b}) &= \mathbb{R}^{2} \setminus \{ (x, y) \in \mathbb{R}^{2} : x^{2} + y^{2} = 1 \lor x^{2} + y^{2} = 0 \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : x^{2} + y^{2} \neq 1 \land x^{2} + y^{2} \neq 0 \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : x^{2} + y^{2} \neq 1 \land x^{2} = 0 \land y^{2} = 0 \} \\
&= \{ (x, y) \in \mathbb{R}^{2} : x, y \in \mathbb{R} \} \setminus (\{ (x, y) \in \mathbb{R}^{2} : x^{2} + y^{2} = 1 \} \cup \{ 0, 0 \})
\end{align}
$$
De esta forma, el dominio se corresponde con $\mathbb{R}^{2}$, excluyendo la circunferencia de radio 1, y el origen.

Analizamos los conjuntos de nivel:
$$
\begin{align}
C_{0} &= \left\{  (x, y) \in \mathbb{R}^{2} : \log\left( \frac{1 - x^{2} - y^{2}}{x^{2} + y^{2}} \right) = 0  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{1 - x^{2} - y^{2}}{x^{2} + y^{2}} = 1  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : 1 - x^{2} - y^{2} = x^{2} + y^{2}  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : 2x^{2} + 2y^{2} = 1  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : x^{2} + y^{2} = \frac{1}{2}  \right\}
\end{align}
$$
Se corresponde con la circunferencia de radio $\frac{1}{\sqrt{ 2 }}$.

$$
\begin{align}
C_{1} &= \left\{  (x, y) \in \mathbb{R}^{2} : \log\left( \frac{1 - x^{2} - y^{2}}{x^{2} + y^{2}} \right) = 1  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{1 - x^{2} - y^{2}}{x^{2} + y^{2}} = e  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : 1 - x^{2} - y^{2} = ex^{2} + ey^{2}  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : (e + 1)x^{2} + (e + 1)y^{2} = 1  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : x^{2} + y^{2} = \frac{1}{e + 1}  \right\}
\end{align}
$$
Se corresponde con la circunferencia de radio $\frac{1}{\sqrt{ e + 1 }}$.

$$
\begin{align}
C_{a} &= \left\{  (x, y) \in \mathbb{R}^{2} : \log\left( \frac{1 - x^{2} - y^{2}}{x^{2} + y^{2}} \right) = a  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{1 - x^{2} - y^{2}}{x^{2} + y^{2}} = e^{a}  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : 1 - x^{2} - y^{2} = e^{a}x^{2} + e^{a}y^{2}  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : (e^{a} + 1)x^{2} + (e^{a} + 1)y^{2} = 1  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : x^{2} + y^{2} = \frac{1}{e^{a} + 1}  \right\}
\end{align}
$$
Se corresponde con la circunferencia de radio $\frac{1}{\sqrt{ e^{a} + 1 }}$, con $a \in \mathbb{Z}$.

### Función d
Analizamos el dominio:
$$
\begin{align}
Dom(F_{d}) &= \mathbb{R}^{2} \setminus \left\{  (x, y) \in \mathbb{R}^{2} : y = 0 \lor \left( \frac{x^{2}}{y} = \frac{\pi}{2} + n\pi, n \in \mathbb{Z} \right) \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : y \neq 0 \land \left( \frac{x^{2}}{y} \neq \frac{\pi}{2} + n\pi, n \in \mathbb{Z} \right) \right\}
\end{align}
$$
Entonces, el dominio se corresponde con todos los puntos de $\mathbb{R}^{2}$ que verifican $y \neq 0$ y $\frac{x^{2}}{y} \neq \frac{\pi}{2} + n\pi, n \in \mathbb{Z}$.

Analizamos los conjuntos de nivel:
$$
\begin{align}
C_{0} &= \left\{  (x, y) \in \mathbb{R}^{2} : \tan\left( \frac{x^{2}}{y} \right) = 0  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{x^{2}}{y} = 0  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : x^{2} = 0  \right\} \\
&= \left\{  (0, y) \in \mathbb{R}^{2} : y \in \mathbb{R}  \right\}
\end{align}
$$
Coincide con los puntos de la forma $(0, y)$, con $y \in \mathbb{R}$.

$$
\begin{align}
C_{1} &= \left\{  (x, y) \in \mathbb{R}^{2} : \tan\left( \frac{x^{2}}{y} \right) = 1  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{\sin\left( \frac{x^{2}}{y} \right)}{\cos\left( \frac{x^{2}}{y} \right)} = 1  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : \sin\left( \frac{x^{2}}{y} \right) = \cos\left( \frac{x^{2}}{y} \right)  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{x^{2}}{y} = \frac{\pi}{4} + n\pi, n \in \mathbb{Z}  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{x^{2}}{y} = \frac{\pi(1 + 4n)}{4}, n \in \mathbb{Z}  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : y = \frac{4x^{2}}{\pi(1 + 4n)}, n \in \mathbb{Z}  \right\} \\
&= \left\{  \left( x, \frac{4x^{2}}{\pi(1 + 4n)} \right) \in \mathbb{R}^{2} : x \in \mathbb{R}, n \in \mathbb{Z}  \right\}
\end{align}
$$
$$
\begin{align}
C_{1} &= \left\{  (x, y) \in \mathbb{R}^{2} : \tan\left( \frac{x^{2}}{y} \right) = a  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{x^{2}}{y} = \arctan(a) + n\pi,  n \in \mathbb{Z}  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : \frac{y}{x^{2}} = \frac{1}{\arctan(a) + n\pi},  n \in \mathbb{Z}  \right\} \\
&= \left\{  (x, y) \in \mathbb{R}^{2} : y = \frac{x^{2}}{\arctan(a) + n\pi},  n \in \mathbb{Z}  \right\} \\
&= \left\{  \left( x, \frac{x^{2}}{\arctan(a) + n\pi} \right) \in \mathbb{R}^{2} : x \in \mathbb{R},  n \in \mathbb{Z}  \right\}
\end{align}
$$
De esta forma, los conjuntos de nivel $a$ se corresponden con las parábolas de la forma $kx^{2}$, con $k = \frac{1}{\arctan(a) + n\pi}$. Entonces, se excluye el punto $(0, 0)$, ya que la función está definida por $\tan\left( \frac{x^{2}}{y} \right)$.

---
## Ejercicio 4
### Parte a
$(\implies)$
Hipótesis: $\lim_{ (x, y) \to (0, 0) } f(x, y) = L$ (lo que sabemos)
Tesis: $\forall \epsilon > 0$, $\exists \delta > 0$ tal que $|g(r, \theta) - L| < \epsilon$, $\forall r \in (0, \delta), \theta \in [0, 2\pi)$ (lo que buscamos probar)

Sabemos que $\lim_{ (x, y) \to (0, 0) } f(x, y) = L$. De esta manera, podemos considerar las dos definiciones de límite en un punto:
1. $\forall \epsilon > 0$, $\exists \delta > 0$ tal que $\forall (x, y) \in B((0, 0), \delta) \cap U$ se cumple que $f(x, y) \in B(L, \epsilon)$.
2. Para toda sucesión $x_{k} \subset U$ que verifica $\lim_{ k \to \infty } x_{k} = (0, 0)$, tenemos que $\lim_{ k \to \infty } f(x_{k}) = L$.

En este caso, tomaremos en cuenta la definición 1. Como trabajamos en $\mathbb{R}^{2}$, podemos expresar el dominio $U = B_{R}^{*}((0, 0))$ como $\{ (x, y) \in \mathbb{R}^{2} : \sqrt{ x^{2} + y^{2} } < R \}$. Además, como $f : U \subseteq \mathbb{R}^{2} \to \mathbb{R}$, entonces, podemos expresar la conclusión de la definición de límite como $|f(x, y) - L| < \epsilon$, quedando:
$\forall \epsilon > 0$, $\exists \delta > 0$ tal que $\forall (x, y) \in \mathbb{R}^{2}$ que verifique $0 < \sqrt{ x^{2} + y^{2} } < \delta$ se cumple que $|f(x, y) - L| < \epsilon$.

Asumimos $r \in (0, \delta)$, teniendo $0 < r < \delta$, y $\theta \in [0, 2\pi)$

Ahora, si consideramos el cambio de variable $x = r \cos \theta$ e $y = r \sin \theta$, tenemos que:
$\forall \epsilon > 0$, $\exists \delta > 0$ tal que $\forall (r \cos \theta, r \sin \theta) \in \mathbb{R}^{2}$ que verifique $0 < \sqrt{ r^{2} \cos^{2} \theta + r^{2} \sin^{2} \theta } < \delta$ se cumple que $|f(r \cos \theta, r \sin \theta) - L| < \epsilon$. Sin embargo, tenemos que probar que se cumple la conclusión.

Desarrollamos $\sqrt{ r^{2} \cos^{2} \theta + r^{2} \sin^{2} \theta }$:
$$
\sqrt{ r^{2} \cos^{2} \theta + r^{2} \sin^{2} \theta } = \sqrt{ r^{2} \cdot (\cos^{2} \theta + \sin^{2} \theta) } = \sqrt{ r^{2} \cdot (1) } = \sqrt{ r^{2} } = r
$$

En definitiva, determinamos que:
$\forall \epsilon > 0$, $\exists \delta > 0$ tal que si $0 < r < \delta$ se cumple que $|f(r \cos \theta, r \sin \theta) - L| < \epsilon$.

Como determinamos que $0 < r < \delta$ y sabemos que $\sqrt{ x^{2} + y^{2} } = r$, entonces al mismo tiempo se cumple $0 < \sqrt{ x^{2} + y^{2} } < \delta$.

Por la hipótesis, esto implica que también se cumple la conclusión de la definición de límite: $|f(r \cos \theta, r \sin \theta) - L| < \epsilon \implies |g(r, \theta) - L| < \epsilon$.

En conclusión, logramos probar que se cumple el enunciado:
$\forall \epsilon > 0$, $\exists \delta > 0$ tal que $|g(r, \theta) - L| < \epsilon$, $\forall r \in (0, \delta), \theta \in [0, 2\pi)$.

$(\impliedby)$
Hipótesis: $\forall \epsilon > 0$, $\exists \delta > 0$ tal que $|g(r, \theta) - L| < \epsilon$, $\forall r \in (0, \delta), \theta \in [0, 2\pi)$ (lo que sabemos)
Tesis: $\lim_{ (x, y) \to (0, 0) } f(x, y) = L$ (lo que buscamos probar)

Entonces, sabemos que para cualquier $\epsilon$ dado, existe un $\delta$ que verifica $|g(r, \theta) - L| < \epsilon$. Consideraremos ese mismo $\delta$ para demostrar el límite de $f(x, y)$.

Consideramos un punto $(x, y) \in \mathbb{R}^{2}$ que verifica $0 < (x, y) < \delta$. Dichos puntos forman la bola reducida $B^{*}((0, 0), \delta)$.

Utilizando el cambio de variables propuesto, podemos considerar un par $r \in (0, \delta)$ y $\theta \in [0, 2\pi)$ tal que $x = r \cos \theta$ e $y = r \sin \theta$.

Como vimos en la prueba anterior, $\sqrt{ x^{2} + y^{2} } = r$. De esta forma, sabiendo que el punto $(x, y)$ original considerado verifica $0 < \sqrt{ x^{2} + y^{2} } < \delta$, entonces sus coordenadas polares (cambios de variable), verifican $0 < r < \delta$.

Sabiendo que $r \in (0, \delta)$, podemos garantizar (por hipótesis) que $|g(r, \theta) - L| < \epsilon$.

Ahora, considerando que $g(r, \theta) = f(r \cos \theta, r \sin \theta) = f(x, y)$ (por el cambio de variable realizado), entonces podemos concluir que $|g(r, \theta) - L| < \epsilon \implies |f(x, y) - L| < \epsilon$, y esto se cumple $\forall r \in (0, \delta), \theta \in [0, 2\pi)$ (siendo $-\delta \leq r \cos \theta \leq -\delta$ y $-\delta \leq r \sin \theta \leq -\delta$), que determinan $(x, y) \in B^{*}((0, 0), \delta)$ dados por un $\epsilon$ cualquiera y su valor de $\delta$ correspondiente (coincidiendo con el $\delta$ de la hipótesis).

### Parte b
Hipótesis: $\lim_{ (x, y) \to (0, 0) } f(x, y) = L$ (lo que sabemos)
Tesis: $\lim_{ r \to 0^{+} } g(r, \theta) = L$, $\forall \theta \in [0, 2\pi)$ (lo que buscamos probar), o sea $\forall \epsilon > 0$, $\exists \delta > 0$ tal que $\forall r \in (0, \delta)$ se cumple que $|g(r, \theta) - L| < \epsilon$, $\forall \theta \in [0, 2\pi)$

Por la definición de límite, sabemos que $\forall \epsilon > 0$, $\exists \delta > 0$ tal que $\forall (x, y) \in B((0, 0), \delta) \cap U$ se cumple que $f(x, y) \in B(L, \epsilon)$.

También lo expresamos como:
$\forall \epsilon > 0$, $\exists \delta > 0$ tal que $\forall (x, y) \in \mathbb{R}^{2}$ que verifique $0 < \sqrt{ x^{2} + y^{2} } < \delta$ se cumple que $|f(x, y) - L| < \epsilon$.

Como vemos, el enunciado se cumple para todo $\epsilon$, para el cual existe un $\delta$ asociado. Entonces, consideramos ese mismo $\delta$ y definimos $r \in (0, \delta)$.

Ahora, consideramos $\theta \in [0, 2\pi)$ fijo, pudiendo realizar el cambio de variable $x = r \cos \theta$, $y = r \sin \theta$. Ya determinamos con anterioridad que $\sqrt{ x^{2} + y^{2} } = r$.

Por lo tanto: $0 < \sqrt{ x^{2} + y^{2} } < \delta \implies 0 < r < \delta$.

Además, sabemos que (por el cambio de variable) $g(r, \theta) = f(r \cos \theta, r \sin \theta) = f(x, y)$

De esta manera, llegamos a que
$\forall \epsilon > 0$, $\exists \delta > 0$ tal que $\forall (x, y) \in \mathbb{R}^{2}$ que verifique $0 < \sqrt{ x^{2} + y^{2} } < \delta$ se cumple que $|f(x, y) - L| < \epsilon$, entonces $\forall \epsilon > 0$, $\exists \delta > 0$ tal que $\forall r \in (0, \delta)$ se cumple que $|f(x, y) - L| < \epsilon$, $\forall \theta \in [0, 2\pi)$.

Ahora, como esto ocurre para cualquier $\epsilon > 0$, y para valores fijados de $\delta$ correspondientes, entonces concluimos que:
$$
\lim_{ r \to 0^{+} } g(r, \theta) = L, \forall \theta \in [0, 2\pi)
$$

### Parte c
#### Parte i
$$
f(x, y) = \frac{x}{\sqrt{ x^{2} + y^{2} }}
$$
- Analizamos $\lim_{ (x, y) \to (0, 0) } f(x, y)$:

Comenzamos estudiando $f(x, 0)$:
$$
f(x, 0) = \frac{x}{\sqrt{ x^{2} + 0^{2} }} = \frac{x}{\sqrt{ x^{2} }} = \frac{x}{x} = 1
$$

Proseguimos con $f(0, y)$:
$$
f(0, y) = \frac{0}{\sqrt{ 0^{2} + y^{2} }} = \frac{0}{\sqrt{ y^{2} }} = \frac{0}{y} = 0
$$

Como vemos, $\lim_{ x \to 0 } f(x, 0) \neq \lim_{ y \to 0 } f(0, y)$.

Por lo tanto, el límite en $(0, 0)$ de la función $f(x, y) = \frac{x}{\sqrt{ x^{2} + y^{2} }}$ no existe.

- Analizamos $\lim_{ r \to 0^{+} } g(r, \theta)$:
$$
\begin{align}
\lim_{ r \to 0^{+} } g(r, \theta) &= \lim_{ r \to 0^{+} } f(r \cos \theta, r \sin \theta) \\
&= \lim_{ r \to 0^{+} } \frac{r \cos \theta}{\sqrt{ r^{2} \cos^{2} \theta + r^{2} \sin^{2} \theta }} \\
&= \lim_{ r \to 0^{+} } \frac{r \cos \theta}{\sqrt{ r^{2} (\cos^{2} \theta + \sin^{2} \theta) }} \\
&= \lim_{ r \to 0^{+} } \frac{r \cos \theta}{\sqrt{ r^{2} }} \\
&= \lim_{ r \to 0^{+} } \frac{r \cos \theta}{r} \\
&= \cos \theta
\end{align}
$$

Como vemos, $\lim_{ r \to 0^{+} } g(r, \theta) = \cos \theta$, por lo que el límite depende del ángulo $\theta$ con el que nos acerquemos al origen. De esta forma, concluimos que el límite no existe.

#### Parte ii
$$
f(x, y) = \begin{cases}
\frac{y}{x} \text{ si } x \neq 0 \\
0 \text{ si } x = 0
\end{cases}
$$
- Analizamos $\lim_{ (x, y) \to (0, 0) } f(x, y)$:
Estudiamos los límites direccionales (considerando $x \neq 0$):
$$
\lim_{ x \to 0 } f(x, mx) = \lim_{ x \to 0 } \frac{mx}{x} = \lim_{ x \to 0 } m = m
$$

Como vemos, los límites direccionales están dados por el coeficiente $m$, por lo que el límite en el punto $(0, 0)$ depende de la dirección desde la que nos acerquemos. De esta forma, el límite no existe.

- Analizamos $\lim_{ r \to 0^{+} } g(r, \theta)$:
Consideramos un $\theta$ que asegure $x = r \cos \theta \neq 0$ ($\theta \neq \frac{\pi}{2}, \frac{3\pi}{4}$)
$$
\begin{align}
\lim_{ r \to 0^{+} } g(r, \theta) &= \lim_{ r \to 0^{+} } f(r \cos \theta, r \sin \theta) \\
&= \lim_{ r \to 0^{+} } \frac{r \sin \theta}{r \cos \theta} \\
&= \lim_{ r \to 0^{+} } \frac{\sin \theta}{\cos \theta} \\
&= \tan \theta
\end{align}
$$

Como vemos, $\lim_{ r \to 0^{+} } g(r, \theta) = \tan \theta$, por lo que el límite depende del ángulo $\theta$ con el que nos acerquemos al origen. De esta forma, concluimos que el límite no existe.

#### Parte iii
$$
f(x, y) = \begin{cases}
1 \text{ si } 0 < y < x^{2} \\
0 \text{ en otro caso}
\end{cases}
$$
- Analizamos $\lim_{ (x, y) \to (0, 0) } f(x, y)$:
Si estudiamos los límites direccionales, podemos ver que:
$$
\lim_{ x \to 0 } f(x, mx) = 0
$$
Esto se da ya que cualquier recta que pase por el origen y que no coincida con alguno de los ejes corta a la parábola $x^{2}$ en dos puntos (el origen y una secunda intersección). Por esta razón, cerca del $(0, 0)$ las rectas siempre recaen en la zona con valor 0.

Sin embargo, si consideramos una forma de aproximarnos a $(0, 0)$ que se encuentre completamente incluida en la parte con valor uno ($0 < y < x^{2}$), dicho límite valdría 1.

Entonces, podemos considerar el límite:
$$
\lim_{ x } f\left( x, \frac{x^{2}}{2} \right) = 1
$$
ya que $0 < y = \frac{x^{2}}{2} < x^{2}, \forall x \in \mathbb{R}^{+}$.

En conclusión, el límite no existe.

- Analizamos $\lim_{ r \to 0^{+} } g(r, \theta)$:
En este caso, basta con considerar un $\theta$ fijo, teniendo el mismo caso que con los límites direccionales en $\lim_{ (x, y) \to (0, 0) } f(x, y)$, siendo 0 en todos los casos.

Sin embargo, podemos considerar valores de $\theta$ adecuados que tomen un comportamiento similar a la función $f\left( x, \frac{x^{2}}{2} \right)$, llegando a que el límite es 1 en tal caso.

En conclusión, el límite tampoco existe para $g(r, \theta)$.

Como vimos, en todos los casos los resultados de $\lim_{ (x, y) \to (0, 0) } f(x, y)$ y $\lim_{ r \to 0^{+} } g(r, \theta)$ fueron iguales: no existían en ninguna de las tres funciones.

### Parte d
Podemos tomar como contraejemplo la siguiente función (parte iii):
$$
f(x, y) = \begin{cases}
1 \text{ si } 0 < y < x^{2} \\
0 \text{ en otro caso}
\end{cases}
$$
En la misma, si consideramos valores de $\theta$ fijos llegamos a la conclusión de que $\lim_{ r \to 0^{+} } g(r, \theta) = 0, \forall \theta \in [0, 2\pi)$.

Sin embargo, claramente la función $f(x, y)$ no tiene límite en $(0, 0)$, puesto que todos sus límites direccionales valen 0, pero logramos determinar un límite que vale 1, considerando $y = \frac{x^{2}}{2}$.

De esta forma, el recíproco es falso.

### Parte e
Básicamente, utilizaremos que
$$
\lim_{ r \to 0^{+} } h(r) k(\theta) = \lim_{ r \to 0^{+} } g(r, \theta) = \lim_{ r \to 0^{+} } f(r \cos \theta, r \sin \theta) = \lim_{ (x, y) \to (0, 0) } f(x, y) = 0
$$

Sabemos que $g(r, \theta) = h(r)k(\theta)$. Además, sabemos que $k(\theta)$ está acotada y $\lim_{ r \to 0^{+} } h(r) = 0$. De esta manera, utilizando la igualdad de funciones:
$$
\lim_{ r \to 0^{+} } g(r, \theta) = \lim_{ r \to 0^{+} } h(r)k(\theta)
$$
Aplicando propiedades del límite (aprovechando que son funciones en $\mathbb{R}$, aunque también definimos dichas propiedades para funciones en $\mathbb{R}^{n}$):
$$
\lim_{ r \to 0^{+} } h(r)k(\theta) = \lim_{ r \to 0^{+} } h(r) \cdot \lim_{ r \to 0^{+} } k(\theta) = 0 \cdot \underbrace{ \lim_{ r \to 0^{+} } k(\theta) }_{ \text{Acotado} } = 0
$$
De esta manera, tenemos que
$$
\lim_{ r \to 0^{+} } g(r, \theta) = 0
$$

Finalmente, sabemos que 
$\lim_{ (x, y) \to (0, 0) } f(x, y) = 0$ $\Longleftrightarrow$ $\forall \epsilon > 0$, $\exists \delta > 0$ tal que $|g(r, \theta) - 0| < \epsilon$, $\forall r \in (0, \delta), \theta \in [0, 2\pi)$.

En particular, nos centramos en el recíproco.

En conclusión determinamos que $\lim_{ (x, y) \to (0, 0) } f(x, y) = 0$.

### Parte f
En este caso, consideraremos el enunciado probado en la parte e, estudiando a las funciones $f(x, y)$ en su forma $g(r, \theta)$ como el producto $h(r) \cdot k(\theta)$, con $k(\theta)$ acotada y $\lim_{ r \to 0^{+} } h(r) = 0$:

#### Parte i
$$
\lim_{ (x, y) \to (0, 0) } \frac{x^{2}y}{x^{2} + y^{2}}
$$
Sustituimos $x = r \cos \theta$ e $y = r \sin \theta$:
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) } \frac{x^{2}y}{x^{2} + y^{2}} &= \lim_{ r \to 0^{+} } \frac{r^{3} \cos^{2} \theta \sin \theta}{r^{2} \cos^{2} \theta + r^{2} \sin^{2} \theta} \\
&= \lim_{ r \to 0^{+} } \frac{r^{3} \cos^{2} \theta \sin \theta}{r^{2} (\cos^{2} \theta + \sin^{2} \theta)} \\
&= \lim_{ r \to 0^{+} } \frac{r^{3} \cos^{2} \theta \sin \theta}{r^{2}} \\
&=\lim_{ r \to 0^{+} } r \cos^{2} \theta \sin \theta
\end{align}
$$

En este caso, podemos considerar $h(r) = r$ y $k(\theta) = \cos^{2} \theta \sin \theta$. Como podemos ver, $\lim_{ x \to 0^{+} } h(r) = \lim_{ x \to 0^{+} } r = 0$, y $k(\theta)$ es acotada (entre -1 y 1).

De esta manera, por el enunciado probado anteriormente, podemos determinar que
$$
\lim_{ (x, y) \to (0, 0) } \frac{x^{2}y}{x^{2} + y^{2}} = 0
$$

#### Parte i
$$
\lim_{ (x, y) \to (0, 0) } \frac{xy}{\sqrt{ x^{2} + y^{2} }}
$$
Sustituimos $x = r \cos \theta$ e $y = r \sin \theta$:
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) } \frac{xy}{\sqrt{ x^{2} + y^{2} }} &= \lim_{ r \to 0^{+} } \frac{r^{2} \cos \theta \sin \theta}{\sqrt{ r^{2} \cos^{2} \theta + r^{2} \sin^{2} \theta }} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2} \cos \theta \sin \theta}{\sqrt{ r^{2} (\cos^{2} \theta + \sin^{2} \theta) }} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2} \cos \theta \sin \theta}{\sqrt{ r^{2} }} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2} \cos \theta \sin \theta}{r} \\
&= \lim_{ r \to 0^{+} } r \cos \theta \sin \theta
\end{align}
$$

Aquí, podemos considerar $h(r) = r$ y $k(\theta) = \cos \theta \sin \theta$. Como podemos ver, $\lim_{ x \to 0^{+} } h(r) = \lim_{ x \to 0^{+} } r = 0$, y $k(\theta)$ es acotada (entre -1 y 1).

De esta manera, por el enunciado probado anteriormente, podemos determinar que
$$
\lim_{ (x, y) \to (0, 0) } \frac{xy}{\sqrt{ x^{2} + y^{2} }} = 0
$$

---
## Ejercicio 5
### Parte a
$$
f(x, y) = \frac{x^{2} - y^{2}}{x^{2} + y^{2}}
$$
Aplicamos el enfoque de coordenadas polares, sustituyendo $x = r \cos \theta$ e $y = r \sin \theta$:
$$
\begin{align}
\lim_{ r \to 0^{+} } f(r \cos \theta, r \sin \theta) &= \lim_{ r \to 0^{+} } \frac{r^{2} \cos^{2} \theta - r^{2} \sin^{2} \theta}{r^{2} \cos^{2} \theta + r^{2} \sin^{2} \theta} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2} (\cos^{2} \theta - \sin^{2} \theta)}{r^{2} (\cos^{2} \theta + \sin^{2} \theta)} \\
&= \lim_{ r \to 0^{+} } \frac{\cancel{ r^{2} } (\cos^{2} \theta - \sin^{2} \theta)}{\cancel{ r^{2} }} \\
&= \lim_{ r \to 0^{+} } \cos^{2} \theta - \sin^{2} \theta \\
&= \cos^{2} \theta - \sin^{2} \theta
\end{align}
$$

Como vemos,
$$
\lim_{ (x, y) \to (0, 0) } f(x, y) = \lim_{ r \to 0^{+} } f(r \cos \theta, r \sin \theta) = \cos^{2} \theta - \sin^{2} \theta
$$
, por lo que el límite depende de $\theta \in [0, 2\pi)$.

En conclusión, el límite en $(0, 0)$ no existe, ya que varía según la dirección tomada.

### Parte b
$$
f(x, y) = \frac{2x^{3}y}{(x^{2} + y^{2})^{2}}
$$
Nuevamente, consideramos el enfoque de coordenadas polares, sustituyendo $x = r \cos \theta$ e $y = r \sin \theta$:
$$
\begin{align}
\lim_{ r \to 0^{+} } f(r \cos \theta, r \sin \theta) &= \lim_{ r \to 0^{+} } \frac{2r^{4} \cos ^{3} \theta \sin ^{2} \theta}{(r^{2} \cos ^{2} \theta + r^{2} \sin ^{2} \theta)^{2}} \\
&= \lim_{ r \to 0^{+} } \frac{2r^{4} \cos ^{3} \theta \sin ^{2} \theta}{(r^{2} (\cos ^{2} \theta + \sin ^{2} \theta))^{2}} \\
&= \lim_{ r \to 0^{+} } \frac{2r^{4} \cos ^{3} \theta \sin ^{2} \theta}{(r^{2})^{2}} \\
&= \lim_{ r \to 0^{+} } \frac{2\cancel{ r^{4} } \cos ^{3} \theta \sin ^{2} \theta}{\cancel{ r^{4} }} \\
&= \lim_{ r \to 0^{+} } 2 \cos ^{3} \theta \sin ^{2} \theta \\
&= 2 \cos ^{3} \theta \sin ^{2} \theta
\end{align}
$$

Como vemos,
$$
\lim_{ (x, y) \to (0, 0) } f(x, y) = \lim_{ r \to 0^{+} } f(r \cos \theta, r \sin \theta) = 2 \cos ^{3} \theta \sin ^{2} \theta
$$
, por lo que el límite depende de $\theta \in [0, 2\pi)$.

En conclusión, el límite en $(0, 0)$ no existe, ya que varía según la dirección tomada.

### Parte c
$$
f(x, y) = \begin{cases}
\frac{xy}{x + y} \text{ si } x + y \neq 0 \\
0 \text{ si } x + y = 0
\end{cases}
$$
Nuevamente, consideramos el enfoque de coordenadas polares, sustituyendo $x = r \cos \theta$ e $y = r \sin \theta$:
$$
\begin{align}
\lim_{ r \to 0^{+} } f(r \cos \theta, r \sin \theta) &= \lim_{ r \to 0^{+} } \frac{r^{2} \cos \theta \sin \theta}{r \cos \theta + r \sin \theta} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2} \cos \theta \sin \theta}{r (\cos \theta + \sin \theta)} \\
&= \lim_{ r \to 0^{+} } \frac{r \cos \theta \sin \theta}{\cos \theta + \sin \theta} \\
&= \frac{0}{\cos \theta + \sin \theta} \\
&= 0
\end{align}
$$

Como vemos,
$$
\lim_{ (x, y) \to (0, 0) } f(x, y) = \lim_{ r \to 0^{+} } f(r \cos \theta, r \sin \theta) = 0
$$
, por lo que el límite sin importar la dirección es 0.

En conclusión, el límite en $(0, 0)$ existe y vale 0:
$$
\lim_{ (x, y) \to (0, 0) } f(x, y) = 0
$$
Además, la función es continua en $(0, 0)$, ya que $\lim_{ (x, y) \to (0, 0) } f(x, y) = f(0, 0) = 0$

CORRECCIÓN:
En realidad el límite no existe, estamos multiplicando $r \to 0$ por algo que no está acotado para determinados valores de $\theta$ cerca de los cuales el divisor se anula.

---
## Ejercicio 6
### Parte a
Hipótesis: $\lim_{ x \to p } f(x) = 0$ y $g$ es una función acotada en una bola reducida de centro $p$.
Tesis: $\lim_{ x \to p } f(x)g(x) = 0$

En definitiva tenemos que probar que:
$$
\forall \epsilon > 0, \exists \delta_{1} > 0 \text{ tal que } \forall x \in B^{*}(p, \delta_{1}) \text{ se cumple que } |f(x)| < \epsilon
$$

Sabemos que $\forall x \in B^{*}(p, \delta)$ se cumple que $|g(x)| \leq M$, siendo $\delta_{2} > 0$ el valor que determina el tamaño del dominio, y $M > 0$ el valor que acota la función.

Ahora, como $|f(x)| < \epsilon$, $\forall \epsilon > 0$, entonces particularmente se cumple para $\frac{\epsilon}{M}$. Para dicho $\frac{\epsilon}{M}$, existe $\delta_{1} > 0$ que verifica la condición de límite. Consideremos $\delta = \min \{ \delta_{1}, \delta_{2} \}$ (si las condiciones anteriores se cumplen para un valor de delta, entonces se cumplen para cualquier valor menor).

Para dicho $\delta$, ambas condiciones (nos encontramos en el dominio acotado de $g$ y los puntos de $f$ convergen a $0$) se cumplen al mismo tiempo. Entonces, se cumple $|f(x)| < \frac{\epsilon}{M}$.

Ahora, consideramos la desigualdad $|g(x)| \leq M$ y multiplicamos ambas desigualdades (manteniendo el orden de desigualdad):
$$
|f(x)||g(x)| < \frac{\epsilon}{M} \cdot M \implies |f(x)g(x)| < \epsilon
$$

En conclusión, probamos que
$$
\forall \epsilon > 0, \exists \delta > 0 \text{ tal que } \forall x \in B^{*}(p, \delta) \text{ se cumple que } |f(x)g(x)| < \epsilon
$$

### Parte b
Los límites serán resueltos aplicando el resultado recién probado:

#### Parte a
$$
\lim_{ (x, y) \to (0, 0) } x \sin\left( \frac{1}{x^{2} + y^{2}} \right)
$$
En este caso, consideraremos la función $f(x) = x$, tal que $\lim_{ x \to p } f(x) = 0$, y $g(x) = \sin\left( \frac{1}{x^{2} + y^{2}} \right)$, la cual está acotada.

En conclusión:
$$
\lim_{ (x, y) \to (0, 0) } \underbrace{ x }_{ \to 0 } \underbrace{ \sin\left( \frac{1}{x^{2} + y^{2}} \right) }_{ \text{Acotada entre } -1 \text{ y } 1 } = 0
$$

#### Parte b
$$
\lim_{ (x, y) \to (0, 0) } \frac{xy^{2}}{x^{2} + y^{2}}
$$
En este caso, consideramos $f(x) = x$ y $g(x) = \frac{y^{2}}{x^{2} + y^{2}}$

Tenemos que verificar que $g(x)$ es acotada, para lo que aplicaremos coordenadas polares:
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) } \frac{y^{2}}{x^{2} + y^{2}} &= \lim_{ r \to 0^{+} } \frac{r^{2} \cos^{2}(\theta)}{r^{2} \sin^{2}(\theta) + r^{2} \cos^{2}(\theta)} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2} \cos^{2}(\theta)}{r^{2} (\sin^{2}(\theta) + \cos^{2}(\theta))} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2} \cos^{2}(\theta)}{r^{2}} \\
&= \lim_{ r \to 0^{+} } \cos^{2}(\theta) \\
&= \cos^{2}(\theta)
\end{align}
$$

Como vemos, probamos que $\frac{y^{2}}{x^{2} + y^{2}}$ está acotada, ya que $0 \leq \cos^{2}(\theta) \leq 1$.

También podemos estudiar el caso b con valores genéricos:
$$
\frac{b}{a + b}
$$
En este caso, la función siempre está acotada, ya que si $a > 0$ (recordemos que $x^{2}$ e $y^{2}$ siempre son positivos), sin importar el valor de $b$, tenemos que $b < a + b$ y por lo tanto $\frac{b}{a + b} < 1$ (específicamente 0 si $b = 0$). Si $a = 0$, entonces, siendo $b > 0$ tenemos que $\frac{b}{a + b} = \frac{b}{b} = 1$. Por lo tanto, $\frac{b}{a + b}$ es acotada entre 0 y 1.

En conclusión:
$$
\lim_{ (x, y) \to (0, 0) } \underbrace{ x }_{ \to 0 } \cdot \underbrace{ \frac{y^{2}}{x^{2} + y^{2}} }_{ \text{Acotada entre } 0 \text{ y } 1 } = 0
$$

#### Parte c
$$
\lim_{ (x, y) \to (0, 0) } \frac{xy^{3}}{x^{2} + y^{4}} = y\frac{xy^{2}}{x^{2} + y^{4}}
$$
En este caso, consideramos $f(x) = y$ y $g(x) = \frac{xy^{2}}{x^{2} + y^{4}}$

Tenemos que verificar que $g(x)$ es acotada, realizaremos el cambio de variable $y' = y^{2}$ y aplicaremos coordenadas polares:
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) }\frac{xy^{2}}{x^{2} + y^{4}} &= \lim_{ (x, y') \to (0, 0) }\frac{xy'}{x^{2} + y'^{2}} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2} \cos(\theta) \sin(\theta)}{r^{2} \cos^{2}(\theta) + r^{2} \sin^{2}(\theta)} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2} \cos(\theta) \sin(\theta)}{r^{2} (\cos^{2}(\theta) + \sin^{2}(\theta))} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2} \cos(\theta) \sin(\theta)}{r^{2}} \\
&= \lim_{ r \to 0^{+} } \cos(\theta) \sin(\theta) \\
&= \cos(\theta) \sin(\theta)
\end{align}
$$

Como vemos, probamos que $\frac{y^{2}}{x^{2} + y^{2}}$ está acotada, ya que $-1 < \cos(\theta) \sin(\theta) < 1$.

En conclusión:
$$
\lim_{ (x, y) \to (0, 0) } \underbrace{ y }_{ \to 0 } \cdot \underbrace{ \frac{xy^{2}}{x^{2} + y^{4}} }_{ \text{Acotada entre } -1 \text{ y } 1 } = 0
$$

---
## Ejercicio 7
La particularidad de este ejercicio es que en lugar de trabajar con funciones de la forma $\mathbb{R}^{2} \to \mathbb{R}$, en este caso manejamos funciones de tipo $\mathbb{R}^{3} \to \mathbb{R}$.
### Parte a
$$
\lim_{ (x, y, z) \to (2, 2, 6) } \frac{x - y}{x^{2} + y - z}
$$
Analizamos el límite aplicando el enfoque de límites direccionales:
$$
\begin{align}
\lim_{ t \to 0 } \frac{(2 + at) - (2 + bt)}{(2 + at)^{2} + (2 + bt) - (6 + ct)} &= \lim_{ t \to 0 } \frac{2 + at - 2 - bt}{4 + 4at + a^{2}t^{2} + 2 + bt - 6 - ct} \\
&= \lim_{ t \to 0 } \frac{at - bt}{4at + a^{2}t^{2} + bt - ct} \\
&= \lim_{ t \to 0 } \frac{t(a - b)}{t(4a + a^{2}t + b - c)} \\
&= \lim_{ t \to 0 } \frac{a - b}{4a + a^{2}t + b - c} \\
&= \frac{a - b}{4a + b - c}
\end{align}
$$

Ahora, evaluamos para diferentes valores de $a, b, c$:
$$
\begin{align}
(a, b, c) = (1, 0, 0) &\implies \frac{a - b}{4a + b - c} = \frac{1 - 0}{4 \cdot 1 + 0 - 0} = \frac{1}{4} \\
(a, b, c) = (0, 1, 0) &\implies \frac{a - b}{4a + b - c} = \frac{0 - 1}{4 \cdot 0 + 1 - 0} = -1
\end{align}
$$

En conclusión, determinamos que el valor del límite depende de la dirección con la que nos acercamos al punto $(2, 2, 6)$, por lo que el límite no existe.

### Parte b
$$
\lim_{ (x, y, z) \to (1, 0, 1) } \frac{\sin(x^{2} + e^{y} - z)}{x^{2} + \tan\left( \frac{1}{\cos(xyz)} \right)}
$$

Calculamos el límite con normalidad:
$$
\lim_{ (x, y, z) \to (1, 0, 1) } \frac{\sin(x^{2} + e^{y} - z)}{x^{2} + \tan\left( \frac{1}{\cos(xyz)} \right)} = \frac{\sin(1^{2} + e^{0} - 1)}{1^{2} + \tan\left( \frac{1}{\cos(0)} \right)} = \frac{\sin(1 + 1 - 1)}{1 + \tan(1)} = \frac{\sin(1)}{1 + \frac{\pi}{4}}
$$

En conclusión:
$$
\lim_{ (x, y, z) \to (1, 0, 1) } \frac{\sin(x^{2} + e^{y} - z)}{x^{2} + \tan\left( \frac{1}{\cos(xyz)} \right)} = \frac{\sin(1)}{1 + \frac{\pi}{4}}
$$

CORRECCIÓN:
$\tan(1) \neq \frac{\pi}{4}$, sino que es simplemente $\tan(1)$.

### Parte c
$$
\lim_{ (x, y, z) \to (0, 0, 0) } \frac{x^{2}yz - z^{4}}{x^{4} + y^{4} + z^{4}}
$$
Nuevamente, aplicamos el enfoque de límites direccionales:
$$
\begin{align}
\lim_{ t \to 0 } \frac{(at)^{2}btct - (ct)^{4}}{(at)^{4} + (bt)^{4} + (ct)^{4}} &= \lim_{ t \to 0 } \frac{a^{2}t^{2}btct - c^{4}t^{4}}{a^{4}t^{4} + b^{4}t^{4} + c^{4}t^{4}} \\
&= \lim_{ t \to 0 } \frac{(a^{2}bc)t^{4} - c^{4}t^{4}}{a^{4}t^{4} + b^{4}t^{4} + c^{4}t^{4}} \\
&= \lim_{ t \to 0 } \frac{t^{4}(a^{2}bc - c^{4})}{t^{4}(a^{4} + b^{4} + c^{4})} \\
&= \lim_{ t \to 0 } \frac{a^{2}bc - c^{4}}{a^{4} + b^{4} + c^{4}} \\
&= \frac{a^{2}bc - c^{4}}{a^{4} + b^{4} + c^{4}}
\end{align}
$$

Ahora, evaluamos para diferentes valores de $a, b, c$:
$$
\begin{align}
(a, b, c) = (1, 0, 0) &\implies \frac{a^{2}bc - c^{4}}{a^{4} + b^{4} + c^{4}} = \frac{1^{2} \cdot 0 \cdot 0 - 0^{4}}{1^{4} + 0^{4} + 0^{4}} = 0 \\
(a, b, c) = (0, 0, 1) &\implies \frac{a^{2}bc - c^{4}}{a^{4} + b^{4} + c^{4}} = \frac{0^{2} \cdot 0 \cdot 1 - 1^{4}}{0^{4} + 0^{4} + 1^{4}} = -1
\end{align}
$$

En conclusión, determinamos que el valor del límite depende de la dirección con la que nos acercamos al punto $(0, 0, 0)$, por lo que el límite no existe.

ACLARACIÓN: Recordemos que siempre es una buena herramienta sustituir $(x, y, z)$ por sucesiones que tiendan a sus valores correspondientes, y probar con diferentes sucesiones para ver si el valor obtenido cambia.

---
## Ejercicio 8
Aquí, elegiremos el método según el caso presentado.

### Parte a
$$
\lim_{ (x, y) \to (1, 2) } \frac{x^{2} + xy + 1}{x^{2} - x - y}
$$
Para calcular este límite basta sustituir $x = 1$ e $y = 2$:
$$
\lim_{ (x, y) \to (1, 2) } \frac{x^{2} + xy + 1}{x^{2} - x - y} = \frac{1^{2} + 1 \cdot 2 + 1}{1^{2} - 1 - 2} = \frac{4}{(-2)} = -2
$$

En conclusión:
$$
\lim_{ (x, y) \to (1, 2) } \frac{x^{2} + xy + 1}{x^{2} - x - y} = -2
$$

### Parte b
$$
\lim_{ (x, y) \to (0, 0) } x \cdot y \cdot \log(|y|)
$$
Estudiemos la parte dependiente de $y$ por separado:
$$
\lim_{ y \to 0 } y \cdot \log(|y|) = \lim_{ y \to 0 } \frac{\log(|y|)}{\frac{1}{y}}
$$
Aplicamos L'Hôpital:
$$
(\log(|y|))' = \frac{1}{|y|}
$$
$$
\left( \frac{1}{y} \right)' = -\frac{1}{y^{2}}
$$
Entonces:
$$
\lim_{ y \to 0 } \frac{\log(|y|)}{\frac{1}{y}} = \lim_{ y \to 0 } -\frac{\frac{1}{|y|}}{\frac{1}{y^{2}}} = \lim_{ y \to 0 } -\frac{y^{2}}{|y|} = \lim_{ y \to 0 } y = 0
$$

De esta manera, sabemos que:
$$
\lim_{ (x, y) \to (0, 0) } \underbrace{ x }_{ \to 0 } \cdot \underbrace{ y \cdot \log(|y|) }_{ \to 0 }
$$

En conclusión:
$$
\lim_{ (x, y) \to (0, 0) } x \cdot y \cdot \log(|y|) = 0
$$


### Parte c
$$
\lim_{ (x, y) \to (1, 1) } \frac{x^{2} + xy - 2y^{2}}{x^{2} - y^{2}}
$$
Factorizamos tanto numerador como denominador:
$$
\frac{x^{2} + xy - 2y^{2}}{x^{2} - y^{2}} = \frac{\cancel{ (x - y) }(x + 2y)}{\cancel{ (x - y) }(x + y)} = \frac{x + 2y}{x + y}
$$
Ahora, podemos calcular el límite sin problemas:
$$
\lim_{ (x, y) \to (1, 1) } \frac{x^{2} + xy - 2y^{2}}{x^{2} - y^{2}} = \lim_{ (x, y) \to (1, 1) } \frac{x + 2y}{x + y} = \frac{1 + 2}{1 + 1} = \frac{3}{2}
$$

En conclusión:
$$
\lim_{ (x, y) \to (1, 1) } \frac{x^{2} + xy - 2y^{2}}{x^{2} - y^{2}} = \frac{3}{2}
$$

### Parte d
$$
\lim_{ (x, y) \to (0, 0) } \frac{x^{3} + y^{3}}{x^{2} + y^{2}}
$$
En este caso, recurriremos a las coordenadas polares: $x = r \cos(\theta)$, $y = r \sin(\theta)$
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) } \frac{x^{3} + y^{3}}{x^{2} + y^{2}} &= \lim_{ r \to 0^{+} } \frac{r^{3} \cos^{3}(\theta) + r^{3} \sin^{3}(\theta)}{r^{2} \cos^{2}(\theta) + r^{2} \sin^{2}(\theta)} \\
&= \lim_{ r \to 0^{+} } \frac{r^{3} (\cos^{3}(\theta) + \sin^{3}(\theta))}{r^{2} (\cos^{2}(\theta) + \sin^{2}(\theta))} \\
&= \lim_{ r \to 0^{+} } \frac{r^{3} (\cos^{3}(\theta) + \sin^{3}(\theta))}{r^{2}} \\
&= \lim_{ r \to 0^{+} } r (\cos^{3}(\theta) + \sin^{3}(\theta)) \\
&= 0 \cdot (\cos^{3}(\theta) + \sin^{3}(\theta)) \\
&= 0
\end{align}
$$

En conclusión:
$$
\lim_{ (x, y) \to (0, 0) } \frac{x^{3} + y^{3}}{x^{2} + y^{2}} = 0
$$

### Parte e
$$
\lim_{ (x, y) \to (0, 0) } \frac{e^{x - y} - 1}{x^{2} - y^{2}}
$$
Procedemos con normalidad:
$$
\lim_{ (x, y) \to (0, 0) } \frac{e^{x - y} - 1}{x^{2} - y^{2}} = \lim_{ (x, y) \to (0, 0) } \frac{(e^{x - y} - 1)}{(x - y)(x + y)} = \lim_{ (x, y) \to (0, 0) } \frac{e^{x - y} - 1}{x - y} \cdot \frac{1}{x + y}
$$
Ahora, estudiamos el factor $\frac{e^{x - y} - 1}{x - y}$ por separado, realizando el cambio de variable $u = x - y$:
$$
\lim_{ u \to 0 } \frac{e^{u} - 1}{u} = \lim_{ u \to 0 } \frac{(e^{u} - 1)'}{(u)'} = \lim_{ u \to 0 } \frac{e^{u}}{1} = \frac{1}{1} = 1
$$
Ahora que conocemos como se comporta este límite, podemos sustituir su expresión por su valor en el término general:
$$
\lim_{ (x, y) \to (0, 0) } \frac{e^{x - y} - 1}{x - y} \cdot \frac{1}{x + y} = \lim_{ (x, y) \to (0, 0) } 1 \cdot \frac{1}{x + y} = \text{?}
$$
Ahora, veamos que pasa para diferentes signos de $x + y$:
- Si $x + y < 0$, entonces $\lim_{ (x, y) \to (0, 0) } 1 \cdot \frac{1}{x + y} = -\infty$
- Si $x + y > 0$, entonces $\lim_{ (x, y) \to (0, 0) } 1 \cdot \frac{1}{x + y} = +\infty$

En conclusión, el límite no existe.

### Parte f
$$
\lim_{ (x, y) \to (0, 0) } \frac{\log(1 + x^{2} + y^{2})}{x^{2} + y^{2} + x^{3}y}
$$
Por identidades notables, sabemos que $\log(1 + t) \sim t$ cuando $t \to 0$. De esta manera tenemos que $\log(1 + x^{2} + y^{2}) \sim x^{2} + y^{2}$ en este caso, ya que como $(x, y) \to (0, 0)$ entonces $x^{2} + y^{2} \to 0$.

Es gracias a esto que podemos asegurar que $\lim_{ (x, y) \to (0, 0) } \frac{\log(1 + x^{2} + y^{2})}{x^{2} + y^{2} + x^{3}y} = \lim_{ (x, y) \to (0, 0) } \frac{x^{2} + y^{2}}{x^{2} + y^{2} + x^{3}y}$

Entonces, sustituimos:
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) } \frac{\log(1 + x^{2} + y^{2})}{x^{2} + y^{2} + x^{3}y} &= \lim_{ (x, y) \to (0, 0) } \frac{x^{2} + y^{2}}{x^{2} + y^{2} + x^{3}y} \\
&= \lim_{ (x, y) \to (0, 0) } \frac{1}{1 + \frac{x^{3}y}{x^{2} + y^{2}}}
\end{align}
$$

Finalmente, resta calcular $\lim_{ (x, y) \to (0, 0) } \frac{x^{3}y}{x^{2} + y^{2}}$. Para lo que podemos utilizar coordenadas polares:
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) } \frac{x^{3}y}{x^{2} + y^{2}} &= \lim_{ (x, y) \to (0, 0) } \frac{r^{4} \cos^{2}(\theta) \sin(\theta)}{r^{2} \cos^{2}(\theta) + r^{2} \sin^{2}(\theta)} \\
&= \lim_{ (x, y) \to (0, 0) } \frac{r^{4} \cos^{2}(\theta) \sin(\theta)}{r^{2} (\cos^{2}(\theta) + \sin^{2}(\theta))} \\
&= \lim_{ (x, y) \to (0, 0) } \frac{r^{4} \cos^{2}(\theta) \sin(\theta)}{r^{2}} \\
&= \lim_{ (x, y) \to (0, 0) } r^{2} \cos^{2}(\theta) \sin(\theta) \\
&= 0 \cdot \cos^{2}(\theta) \sin(\theta) \\
&= 0
\end{align}
$$

De esta forma:
$$
\lim_{ (x, y) \to (0, 0) } \frac{x^{2} + y^{2}}{x^{2} + y^{2} + x^{3}y} = \frac{1}{1 + 0} = 1
$$

En conclusión:
$$
\lim_{ (x, y) \to (0, 0) } \frac{\log(1 + x^{2} + y^{2})}{x^{2} + y^{2} + x^{3}y} = 1
$$

---
## Ejercicio 9
$$
f(x, y) = \frac{ax + y + by^{2}}{\sin(y) + \log(1 + x)} \qquad a, b \in \mathbb{R}
$$
### Parte a
Estudiamos los límites direccionales en $(0, 0)$:
$$
\lim_{ x \to 0 } f(x, mx) = \lim_{ x \to 0 } \frac{ax + mx + bm^{2}x^{2}}{\sin(mx) + \log(1 + x)}
$$
Sabemos que $\log(1 + t) \sim t$ cuando $t \to 0$:
$$
\lim_{ x \to 0 } \frac{ax + mx + bm^{2}x^{2}}{\sin(mx) + x} = \lim_{ x \to 0 } \frac{x(a + m + bm^{2}x)}{\sin(mx) + x}
$$
Ahora, por el desarrollo de Taylor de $\sin(mx)$ en 0:
$$
\begin{align}
\sin(mx) &= \sin(0) + \cos(0)mx - \frac{\sin(0)}{2!}m^{2}x^{2} - \frac{\cos(0)}{3!}m^{3}x^{3} + r(x^{3}) \\
&= mx - \frac{1}{6}m^{3}x^{3} + r(x^{3}) \\
&= mx + r(x)
\end{align}
$$

$$
\begin{align}
\lim_{ x \to 0 } \frac{x(a + m + bm^{2}x)}{\sin(mx) + x} &= \lim_{ x \to 0 } \frac{x(a + m + bm^{2}x)}{mx + x + r(x)} \\
&= \lim_{ x \to 0 } \frac{x(a + m + bm^{2}x)}{x\left( m + 1 + \frac{r(x)}{x} \right)} \\
&= \lim_{ x \to 0 } \frac{a + m + bm^{2}x}{m + 1 + \frac{r(x)}{x}} \\
&= \frac{a + m}{m + 1}
\end{align}
$$

Como el denominador $m + 1$ se anula si $m = -1$, estudiamos dicho caso aparte:
$$
\begin{align}
\sin(-x) + \log(1 + x) &= \left( -x + \frac{1}{6}x^{3} + r(x^{3}) \right) + \left( 0 + \frac{1}{1 + 0} \cdot x - \frac{\frac{1}{0^{2} + 2 \cdot 0 + 1}x^{2}}{2} + r(x^{2}) \right) \\
&= \left( -x + \frac{1}{6}x^{3} + r(x^{3}) \right) + \left( x - \frac{x^{2}}{2} + r(x^{2}) \right) \\
&= -\cancel{ x } + \frac{1}{6}x^{3} + r(x^{3}) + \cancel{ x } - \frac{x^{2}}{2} + r(x^{2}) \\
&= -\frac{x^{2}}{2} + r(x^{2})
\end{align}
$$

De esta manera:
$$
\begin{align}
\lim_{ x \to 0 } f(x, -x) &= \lim_{ x \to 0 } \frac{ax - x + bx^{2}}{\sin(-x) + \log(1 + x)} \\
&= \lim_{ x \to 0 } \frac{x(a - 1 + bx)}{-\frac{x^{2}}{2} + r(x^{2})}
\end{align}
$$
Ahora, analicemos según $a$:
- $a = 1$:
$$
\lim_{ x \to 0 } \frac{x(a - 1 + bx)}{-\frac{x^{2}}{2} + r(x^{2})} = \lim_{ x \to 0 } \frac{bx^{2}}{-\frac{x^{2}}{2} + r(x^{2})} = \lim_{ x \to 0 } \frac{b}{-\frac{1}{2} + r(x^{2})} = \frac{b}{-\frac{1}{2}} = -2b
$$
- $a \neq 1$:
$$
\lim_{ x \to 0 } \frac{x(a - 1 + bx)}{-\frac{x^{2}}{2} + r(x^{2})} = \lim_{ x \to 0 } \frac{a - 1 + bx}{-\frac{x}{2} + r(x^{2})} = \pm \infty
$$
($+\infty$ si $a < 1$ o $-\infty$ si $a > 1$).

Ahora, volvemos a estudiar el límite para el resto de casos:
$$
\lim_{ x \to 0 } \frac{ax + mx + bm^{2}x}{\sin(mx) + \log(x + 1)} = \frac{a + m}{m + 1} \qquad \text{con } m \neq -1
$$
Ahora, para asegurar que todos los límites direccionales sean iguales y estén definidos, necesariamente $a = 1$, ya que de esta forma el límite direccional no depende de $m$ y es igual en todos los casos:
$$
\frac{a + m}{m + 1} = \frac{1 + m}{m + 1} = 1
$$

Además, necesitamos que el caso $m = -1$ coincida con dicho límite, entonces $-2b = 1 \implies b = -\frac{1}{2}$.

Por si acaso, verificamos el límite dado por la recta vertical no abarcado en los casos $(x, mx)$:
$$
\begin{align}
\lim_{ y \to 0 } f(0, y) &= \lim_{ y \to 0 } \frac{a \cdot 0 + y + by^{2}}{\sin(y) + \log(1 + 0)} \\
&= \lim_{ y \to 0 } \frac{y(1 + by)}{\sin(y)} \\
&= \lim_{ y \to 0 } \frac{y(1 + by)}{y} \\
&= \lim_{ y \to 0 } 1 + by \\
&= 1
\end{align}
$$

En conclusión, para que todos los límites direccionales de $f$ en $(0, 0)$ sean iguales, necesitamos $a = 1$ y $b = -\frac{1}{2}$.

### Parte b
$$
f(x, y) = \frac{x + y - \frac{1}{2}y^{2}}{\sin(y) + \log(1 + x)}
$$
Analizamos el límite correspondiente, considerando el par de sucesiones $\left( \frac{1}{k}, \frac{1}{k} \right)$:
$$
\begin{align}
\lim_{ k \to +\infty } f\left( \frac{1}{k}, \frac{1}{k} \right) &= \lim_{ k \to +\infty } \frac{\frac{1}{k} + \frac{1}{k} - \frac{1}{2k^{2}}}{\sin\left( \frac{1}{k} \right) + \log\left( 1 + \frac{1}{k} \right)} \\
&= \lim_{ k \to +\infty } \frac{\frac{1}{k} + \frac{1}{k} - \frac{1}{2k^{2}}}{\frac{1}{k} + \frac{1}{k}} \\
&= \lim_{ k \to +\infty } \frac{\frac{2}{k} - \frac{1}{2k^{2}}}{\frac{2}{k}} \\
&= \lim_{ k \to +\infty } 1 - \frac{\frac{1}{2k^{2}}}{\frac{2}{k}} \\
&= \lim_{ k \to +\infty } 1 - \frac{k}{4k^{2}} \\
&= \lim_{ k \to +\infty } 1 - \frac{1}{4k} \\
&= 1 - 0 \\
&= 1
\end{align}
$$

Ahora, consideramos la aproximación por el par $\left( x, x^{2} - x \right)$:
$$
\begin{align}
\lim_{ x \to 0 } f\left( x, x^{2} - x \right) &= \lim_{ x \to 0 } \frac{x + x^{2} - x - \frac{(x^{2} - x)^{2}}{2}}{\sin(x^{2} - x) + \log(1 + x)} \\
&= \lim_{ x \to 0 } \frac{x + x^{2} - x - \frac{(x^{2} - x)^{2}}{2}}{x^{2} - x + x} \\
&= \lim_{ x \to 0 } \frac{x^{2} - \frac{x^{4} - 2x^{3} + x^{2}}{2}}{x^{2}} \\
&= \lim_{ x \to 0 } \frac{x^{2}\left( 1 - \frac{x^{2} - 2x + 1}{2} \right)}{x^{2}} \\
&= \lim_{ x \to 0 } 1 - \frac{x^{2} - 2x + 1}{2} \\
&= 1 - \frac{1}{2} \\
&= \frac{1}{2}
\end{align}
$$

En conclusión, encontramos dos aproximaciones diferentes al punto $(0, 0)$ que difieren en su límite. Por lo tanto, $f$ carece de límite en $(0, 0)$.

---
## Ejercicio 10
$$
\lim_{ (x, y) \to (0, 0) } \frac{x^{\alpha} y^{\beta}}{x^{2} + xy + y^{2}}
$$

Aplicamos coordenadas polares:
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) } \frac{x^{\alpha} y^{\beta}}{x^{2} + xy + y^{2}} &= \lim_{ r \to 0^{+} } \frac{r^{\alpha + \beta} \cos^{\alpha}(\theta) \sin^{\beta}(\theta)}{r^{2} \cos^{2}(\theta) + r^{2} \cos(\theta) \sin(\theta) + r^{2} \sin^{2}(\theta)} \\
&= \lim_{ r \to 0^{+} } \frac{r^{\alpha + \beta} \cos^{\alpha}(\theta) \sin^{\beta}(\theta)}{r^{2} (\cos^{2}(\theta) + \cos(\theta) \sin(\theta) + \sin^{2}(\theta))} \\
&= \lim_{ r \to 0^{+} } \frac{r^{\alpha + \beta} \cos^{\alpha}(\theta) \sin^{\beta}(\theta)}{r^{2} (\cos(\theta) \sin(\theta) + 1)} \\
&= \lim_{ r \to 0^{+} } r^{\alpha + \beta - 2} \cdot \frac{\cos^{\alpha}(\theta) \sin^{\beta}(\theta)}{\cos(\theta) \sin(\theta) + 1}
\end{align}
$$
Sabemos que $-\frac{1}{2} \leq \cos(\theta) \sin(\theta) \leq \frac{1}{2}$, por lo que $\frac{1}{2} \leq \cos(\theta) \sin(\theta) + 1 \leq \frac{3}{2}, \forall \theta \in [0, 2\pi)$, por lo que el denominador no puede hacer que el factor tienda a infinito.

Entonces, sabemos que el factor $\frac{\cos^{\alpha}(\theta) \sin^{\beta}(\theta)}{\cos(\theta) \sin(\theta) + 1}$ está acotado, siempre que $\alpha \geq 0$ y $\beta \geq 0$, ya que de otra forma el factor podría irse a infinito según el valor de $\theta$.

Resta analizar el factor $r^{\alpha + \beta - 2}$. En este caso, es necesario que $a + b > 2$, ya que si esto no ocurriera, el factor tendería a infinito en lugar de tender a 0. En el caso particular $\alpha + \beta = 2$, $r^{\alpha + \beta - 2} = r^{0} = 1$, por lo que el límite quedaría dado por $\frac{\cos^{\alpha}(\theta) \sin^{\beta}(\theta)}{\cos(\theta) \sin(\theta) + 1}$, y varía según $\theta$, por lo que no existiría.

En conclusión, para asegurar la existencia del límite en $(0, 0)$, es necesario que se cumplan tres condiciones:
- $\alpha \geq 0$
- $\beta \geq 0$
- $\alpha + \beta > 2$

---
## Ejercicio 11
Básicamente, tenemos que ver en que puntos las funciones presentan problemas de definición, y estudiarlas ahí.
### Parte a
$$
f(x, y) = \begin{cases}
\frac{4x^{2}y^{3}}{4x^{2} + y^{6}} &\text{si } (x, y) \neq (0, 0) \\
0 &\text{si } (x, y) = (0, 0)
\end{cases}
$$
La función presenta problemas cerca del punto $(0, 0)$, pues es el único en el que el denominador se puede anular.

Estudiemos el límite ahí, y verifiquemos si coincide con $f(0, 0) = 0$:
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) } \frac{4x^{2}y^{3}}{4x^{2} + y^{6}} &= \lim_{ r \to 0^{+} } \frac{4r^{5} \cos^{2}(\theta) \sin^{3}(\theta)}{4r^{2} \cos^{2}(\theta) + r^{6} \sin^{6}(\theta)} \\
&= \lim_{ r \to 0^{+} } \frac{4r^{5} \cos^{2}(\theta) \sin^{3}(\theta)}{r^{2}(4 \cos^{2}(\theta) + r^{4} \sin^{6}(\theta))} \\
&= \lim_{ r \to 0^{+} } \frac{4r^{3} \cos^{2}(\theta) \sin^{3}(\theta)}{4 \cos^{2}(\theta) + r^{4} \sin^{6}(\theta)} \\
&= \frac{0}{4 \cos^{2}(\theta) + 0} \\
&= 0
\end{align}
$$

Como vemos, la función si presenta límite en el $(0, 0)$ y es 0.

En conclusión, determinamos que la función es continua para todo punto $(x, y) \in \mathbb{R}^{2}$ (todo el dominio está bien definido).

### Parte b
$$
f(x, y) = \begin{cases}
\frac{x}{y} &\text{si } y \neq 0 \\
0 &\text{si } y = 0
\end{cases}
$$
La función presenta problemas cerca de los puntos de la forma $(x, 0), \forall x \in \mathbb{R}$.

Estudiemos el límite ahí, y verifiquemos si coincide con $f(x, 0) = 0, \forall x \in \mathbb{R}$:

- Para $x > 0$:
$$
\begin{align}
\lim_{ y \to 0^{+} } \frac{x}{y} &= +\infty \\
\lim_{ y \to 0^{-} } \frac{x}{y} &= -\infty
\end{align}
$$

- Para $x < 0$:
$$
\begin{align}
\lim_{ y \to 0^{+} } \frac{x}{y} &= -\infty \\
\lim_{ y \to 0^{-} } \frac{x}{y} &= +\infty
\end{align}
$$

- Para $x = 0$:
$$
\lim_{ y \to 0 } \frac{x}{y} = 0
$$

En conclusión, determinamos que la función es:
- Continua para todo punto de la forma $(x, y) \in \mathbb{R}^{2} \setminus \{ (x, y) \in \mathbb{R}^{2} : x \neq 0 \land y = 0 \}$ (todos los puntos del plano menos el eje $x$ excluyendo el origen).
- Discontinua para todo punto de la forma $(x, 0), \forall x \in \mathbb{R} \setminus \{ 0 \}$.

### Parte c
$$
f(x, y) = \begin{cases}
x^{2} + 2y - 1 &\text{si } x \geq 0 \\
3x + y^{2} &\text{si } x < 0
\end{cases}
$$
La función presenta problemas cerca de los puntos de la forma $(0, y), \forall y \in \mathbb{R}$.

Estudiemos el límite ahí, y verifiquemos si coincide con $f(0, y) = 3 \cdot 0 y^{2} = y^{2}, \forall y \in \mathbb{R}$:

Como ambas partes de la función son funciones lineales, sabemos que no hay problemas dentro de cada una de ellas, por lo que nos enfocamos en el borde.
$$
\lim_{ x \to 0^{+} } f(x, y) = \lim_{ x \to 0^{+} } x^{2} + 2y - 1 = 2y - 1
$$
$$
\lim_{ x \to 0^{-} } f(x, y) = \lim_{ x \to 0^{-} } 3x + y^{2} = y^{2}
$$

De esta forma, la función es continua en los puntos de la forma $(0, y)$ que verifican $2y - 1 = y^{2} \implies \sqrt{ 2y - 1 } = y^{2}$. Dicha condición solo se verifica para $y = 1$.

En conclusión, determinamos que la función es:
- Continua para todo punto de la forma $(x, y) \in \mathbb{R}^{2} \setminus \{ (x, y) \in \mathbb{R}^{2} : x = 0 \land y \neq 1 \}$ (todos los puntos del plano menos el eje $y$ excluyendo el punto $(0, 1)$).
- Discontinua para todo punto de la forma $(0, y), \forall y \in \mathbb{R} \setminus \{ 1 \}$.

---
## Ejercicio 12
Básicamente, tenemos que analizar los puntos en los que cada función presenta problemas de definición (indeterminaciones por ejemplo).
### Parte a
$$
\frac{\sin(x^{2} + y^{2})}{x^{2} + y^{2}}
$$
Estudiamos la función en el punto problemático, siendo en este caso el $(0, 0)$, pues es en el único en el que se anula el denominador y numerador a la vez:
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) } \frac{\sin(x^{2} + y^{2})}{x^{2} + y^{2}} &= \lim_{ r \to 0^{+} } \frac{\sin(r^{2} \cos^{2}(\theta) + r^{2} \sin^{2}(\theta))}{r^{2} \cos^{2}(\theta) + r^{2} \sin^{2}(\theta)} \\
&= \lim_{ r \to 0^{+} } \frac{\sin(r^{2} (\cos^{2}(\theta) + \sin^{2}(\theta)))}{r^{2} (\cos^{2}(\theta) + \sin^{2}(\theta))} \\
&= \lim_{ r \to 0^{+} } \frac{\sin(r^{2})}{r^{2}} \\
&= \lim_{ r \to 0^{+} } \frac{r^{2}}{r^{2}} \\
&= 1
\end{align}
$$
(por identidad notable).

Vemos que el límite está bien definido en $(0, 0)$, y vale 1.

Por lo tanto, concluimos que la función se puede extender en forma continua a todo el plano.

### Parte b
$$
x^{2} \log(x^{2} + y^{2})
$$
Estudiamos la función en el punto problemático, siendo en este caso el $(0, 0)$, pues es en el único en el que $\log(x^{2} + y^{2})$ no está definido:
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) } x^{2} \log(x^{2} + y^{2}) &= \lim_{ r \to 0^{+} } r^{2} \cos^{2}(\theta) \log(r^{2} \cos^{2}(\theta) + r^{2} \sin^{2}(\theta)) \\
&= \lim_{ r \to 0^{+} } r^{2} \cos^{2}(\theta) \log(r^{2} (\cos^{2}(\theta) + \sin^{2}(\theta))) \\
&= \lim_{ r \to 0^{+} } r^{2} \cos^{2}(\theta) \log(r^{2}) \\
&= \lim_{ r \to 0^{+} } 2r^{2} \cos^{2}(\theta) \log(r)
\end{align}
$$

Ahora analicemos el valor absoluto del límite, considerando $0 \leq \cos^{2}(\theta) \leq 1$, y sabiendo que $\log(r) < 0$ (para valores cercanos a 0):
$$
0 \leq |2r^{2} \cos^{2}(\theta) \log(r)| \leq 2r^{2}|\log(r)| = -2r^{2} \log(r)
$$

Ahora analizamos el límite de la cota superior:
$$
\lim_{ r \to 0^{+} } (-2)r^{2} \log(r) = (-2) \cdot \lim_{ r \to 0^{+} } r^{2} \log(r) = (-2) \cdot \lim_{ r \to 0^{+} } \frac{\log(r)}{\frac{1}{r^{2}}} = \frac{-\infty}{+\infty}
$$
Aplicamos L'Hôpital (tratándose de un límite de una variable):
$$
\begin{align}
(-2) \cdot \lim_{ r \to 0^{+} } \frac{\log(r)}{\frac{1}{r^{2}}} &= (-2) \cdot \lim_{ r \to 0^{+} } -\frac{\frac{1}{r}}{\frac{2}{r^{3}}} \\
&= (-2) \cdot \lim_{ r \to 0^{+} } -\frac{r^{3}}{2r} \\
&= (-2) \cdot \lim_{ r \to 0^{+} } -\frac{r^{2}}{2} \\
&= (-2) \cdot 0 \\
&= 0
\end{align}
$$

Entonces, tenemos que 
$$
0 \leq |2r^{2} \cos^{2}(\theta) \log(r)| \leq 0
$$
y por lo tanto
$$
\lim_{ r \to 0^{+} } |2r^{2} \cos^{2}(\theta) \log(r)| = 0 \implies \lim_{ r \to 0^{+} } 2r^{2} \cos^{2}(\theta) \log(r) = 0
$$

Vemos que el límite está bien definido en $(0, 0)$, y vale 0.

Por lo tanto, concluimos que la función se puede extender en forma continua a todo el plano.

### Parte c
$$
\frac{\sin(x^{4} + y^{4})}{x^{2} + y^{2}}
$$
Estudiamos la función en el punto problemático, siendo en este caso el $(0, 0)$, pues es en el único en el que $\log(x^{2} + y^{2})$ no está definido:
$$
\begin{align}
\lim_{ (x, y) \to (0, 0) } \frac{\sin(x^{4} + y^{4})}{x^{2} + y^{2}} &= \lim_{ r \to 0^{+} } \frac{\sin(r^{4} \cos^{4}(\theta) + r^{4} \sin^{4}(\theta))}{r^{2} \cos^{2}(\theta) + r^{2} \sin^{2}(\theta)} \\
&= \lim_{ r \to 0^{+} } \frac{\sin(r^{4} (\cos^{4}(\theta) + \sin^{4}(\theta)))}{r^{2} (\cos^{2}(\theta) + \sin^{2}(\theta))} \\
&= \lim_{ r \to 0^{+} } \frac{r^{4} (\cos^{4}(\theta) + \sin^{4}(\theta))}{r^{2}} \\
&= \lim_{ r \to 0^{+} } r^{2} (\cos^{4}(\theta) + \sin^{4}(\theta)) \\
&= 0
\end{align}
$$
(por identidad notable).

Vemos que el límite está bien definido en $(0, 0)$, y vale 0.

Por lo tanto, concluimos que la función se puede extender en forma continua a todo el plano.

---
## Ejercicio 13
$$
f(x, y) = \begin{cases}
\frac{\varphi(y) - \varphi(x)}{y - x} &\text{si } x \neq y \\
\varphi'(x) &\text{si } x = y
\end{cases}
$$
La función parece presentar cerca de los puntos de la recta $x = y$.

Queremos verificar si la función es continua en dichos puntos, o sea (para un $y$ fijo):
$$
\lim_{ x \to y } \frac{\varphi(y) - \varphi(x)}{y - x}
$$

Aplicamos L'Hôpital:
$$
\begin{align}
\lim_{ x \to y } \frac{\varphi(y) - \varphi(x)}{y - x} &= \lim_{ x \to y } \frac{(\varphi(y) - \varphi(x))'}{(y - x)'} \\
&= \lim_{ x \to y } \frac{-\varphi'(x)}{-1} \\
&= \lim_{ x \to y } \varphi'(x) \\
&= \varphi'(y)
\end{align}
$$
y por lo tanto:
$$
\lim_{ y \to x } \frac{\varphi(y) - \varphi(x)}{y - x} = \varphi'(x)
$$

Esto nos da una idea de la continuidad de la función en todos sus puntos.

Ahora, analizamos cada caso por separado:
- $x \neq y$
En este caso, la función es necesariamente continua, ya que no presenta problemas de definición en ningún punto, además de que como la función es derivable, entonces necesariamente es continua, por lo que las imágenes son continuas.

- $x = y$
En este caso, conviene estudiar que pasa cuando $(x, y)$ se acerca a un punto $(a, a)$ cualquiera de la recta $x = y$. Queremos probar que:
$$
\lim_{ (x, y) \to (a, a) } \frac{\varphi(y) - \varphi(x)}{y - x} = \varphi'(a)
$$
Si aplicamos el teorema del valor medio, sabemos que existe un punto $c$ entre $x$ e $y$ tal que
$$
\frac{\varphi(y) - \varphi(x)}{y - x} = \varphi'(c)
$$
Ahora, si acercamos los puntos $x$ e $y$, el intervalo al cual pertenece $c$ se reduce. Entonces, consideramos $(x, y) \to (a, a)$, donde $c$ queda atrapado por lo que necesariamente $c \to a$. Es así que:
$$
\lim_{ (x, y) \to (a, a) } f(x, y) = \lim_{ c \to a } \varphi'(c) = \varphi'(a) = f(a, a)
$$

En conclusión, la función es continua en todo su dominio.





