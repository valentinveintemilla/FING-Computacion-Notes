# 1 - Ejercicios del práctico
## Ejercicio 1
Los dibujos respectivos a cada dominio fueron realizados en Excalidraw: [[Ejercicio 1.excalidraw]]

$$
\int_{0}^{1} \int_{0}^{y} f(x, y) dx dy
$$
En este caso, hacemos variar $y$ entre 0 y 1, y para cada valor de $y$, hacemos variar $x$ entre 0 e $y$.

Estudiamos el dominio:
$$
D = \{ (x, y) \in \mathbb{R}^{2} : 0 \leq x \leq y \leq 1 \}
$$
Y de ahí tomamos los extremos de integración:
$$
\int_{0}^{1} \int_{0}^{y} f(x, y) dx dy = \int_{0}^{1} \int_{x}^{1} f(x, y) dy dx
$$

$$
\int_{1}^{4} \int_{\sqrt{ x }}^{2} f(x, y) dy dx
$$
En este caso, hacemos variar $x$ entre 1 y 4, y para cada valor de $x$, hacemos variar $y$ entre $\sqrt{ x }$ y 2.

Estudiamos las desigualdades:
$$
\begin{aligned}
1 \leq x \leq 4, \sqrt{ x } \leq y \leq 2 &\implies x \leq y^{2} \leq 4 \\
&\implies 1 \leq x \leq y^{2} \leq 4 \\
&\implies 1 \leq y \leq 2, 1 \leq x \leq y^{2}
\end{aligned}
$$
Y de ahí tomamos los extremos de integración:
$$
\int_{1}^{4} \int_{\sqrt{ x }}^{2} f(x, y) dy dx = \int_{1}^{2} \int_{1}^{y^{2}} f(x, y) dx dy
$$

$$
\int_{0}^{2} \int_{y^{2}}^{2y} f(x, y) dx dy
$$
En este caso, hacemos variar $y$ entre 0 y 2, y para cada valor de $y$, hacemos variar $x$ entre $y^{2}$ y $2y$.

Estudiamos las desigualdades:
$$
\begin{aligned}
0 \leq y \leq 2, y^{2} \leq x \leq 2y &\implies \begin{cases}
y \leq \sqrt{ x } \leq \sqrt{ 2y } \\
\frac{y^{2}}{2} \leq \frac{x}{2} \leq y
\end{cases} \\
&\implies 0 \leq \frac{x}{2} \leq y \leq \sqrt{ x } \leq 2 \\
&\implies 0 \leq x \leq 4, \frac{x}{2} \leq y \leq \sqrt{ x }
\end{aligned}
$$
Y de ahí tomamos los extremos de integración:
$$
\int_{0}^{2} \int_{y^{2}}^{2y} f(x, y) dx dy = \int_{0}^{4} \int_{\frac{x}{2}}^{\sqrt{ x }} f(x, y) dy dx
$$

$$
\int_{1}^{2} \int_{2 - x}^{\sqrt{ 2x - x^{2} }} f(x, y) dy dx
$$
En este caso, hacemos variar $x$ entre 1 y 2, y para cada valor de $x$, hacemos variar $y$ entre $2 - x$ y $\sqrt{ 2x - x^{2} }$.

Estudiamos las desigualdades:
$$
\begin{aligned}
1 \leq x \leq 2, 2 - x \leq y \leq \sqrt{ 2x - x^{2} } &\implies \begin{cases}
2 - y \leq x \\
x \leq 1 + \sqrt{ 1 - y^{2} }
\end{cases} \\
&\implies 1 \leq 2 - y \leq x \leq 1 + \sqrt{ 1 - y^{2} } \leq 2 \\
&\implies 0 \leq y \leq 1, 2 - y \leq x \leq 1 + \sqrt{ 1 - y^{2} }
\end{aligned}
$$
Y de ahí tomamos los extremos de integración:
$$
\int_{1}^{2} \int_{2 - x}^{\sqrt{ 2x - x^{2} }} f(x, y) dy dx = \int_{0}^{1} \int_{2 - y}^{1 + \sqrt{ 1 - y^{2} }} f(x, y) dx dy
$$

$$
\int_{1}^{e} \int_{0}^{\log(x)} f(x, y) dy dx
$$
En este caso, hacemos variar $x$ entre 1 y $e$, y para cada valor de $x$, hacemos variar $y$ entre $0$ y $\log(x)$.

Estudiamos las desigualdades:
$$
\begin{aligned}
1 \leq x \leq e, 0 \leq y \leq \log(x) &\implies e^{y} \leq x \\
&\implies 1 \leq e^{y} \leq x \leq e \\
&\implies 0 \leq y \leq 1, e^{y} \leq x \leq e
\end{aligned}
$$
Y de ahí tomamos los extremos de integración:
$$
\int_{1}^{e} \int_{0}^{\log(x)} f(x, y) dy dx = \int_{0}^{1} \int_{e^{y}}^{e} f(x, y) dx dy
$$

---
## Ejercicio 2
### Parte a
$$
\int_{0}^{1} \left( \int_{0}^{\sqrt{ 1 - y^{2} }} yx^{2} dx \right) dy
$$
Calculamos la integral propuesta en el orden dado. Para esto, determinamos el valor de la integral interna, considerando $y$ una constante:
$$
\begin{aligned}
\int_{0}^{\sqrt{ 1 - y^{2} }} yx^{2} dx &= y \cdot \int_{0}^{\sqrt{ 1 - y^{2} }} x^{2} dx \\
&= y \cdot \left( \frac{x^{3}}{3} |_{0}^{\sqrt{ 1 - y^{2} }} \right) \\
&= y \cdot \frac{(\sqrt{ 1 - y^{2} })^{3}}{3} \\
&= y \cdot \frac{(1 - y^{2})\sqrt{ 1 - y^{2} }}{3}
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
\int_{0}^{1} \left( \int_{0}^{\sqrt{ 1 - y^{2} }} yx^{2} dx \right) dy &= \int_{0}^{1} y \cdot \frac{(1 - y^{2})\sqrt{ 1 - y^{2} }}{3} dy \\
&= \left( -\frac{1}{6} \right) \cdot \int_{0}^{1} (-2y) \cdot (1 - y^{2})\sqrt{ 1 - y^{2} } dy \\
&= \left( -\frac{1}{6} \right) \cdot \int_{0}^{1} u\sqrt{ u } du \\
&= \left( -\frac{1}{6} \right) \cdot \int_{0}^{1} u^{\frac{3}{2}} du \\
&= \left( -\frac{1}{6} \right) \cdot \left( \frac{2}{5} \cdot u^{\frac{5}{2}} |_{0}^{1} \right) \\
&= \left( -\frac{1}{6} \right) \cdot \left( \frac{2}{5} \cdot (1 - y^{2})^{\frac{5}{2}} |_{0}^{1} \right) \\
&= \left( -\frac{1}{6} \right) \cdot \left( \frac{2}{5} \cdot (-1) |_{0}^{1} \right) \\
&= \left( -\frac{1}{6} \right) \cdot \left( -\frac{2}{5} \right) \\
&= \frac{1}{15}
\end{aligned}
$$

Entonces, la integral iterada en el orden dado es:
$$
\int_{0}^{1} \left( \int_{0}^{\sqrt{ 1 - y^{2} }} yx^{2} dx \right) dy = \frac{1}{15}
$$

A continuación, calculamos la integral en el orden inverso, para lo que es necesario ajustar los límites de integración:
$$
\begin{aligned}
0 \leq y \leq 1, 0 \leq x \leq \sqrt{ 1 - y^{2} } &\implies y \leq \sqrt{ 1 - x^{2} } \\
&\implies 0 \leq y \leq \sqrt{ 1 - x^{2} } \leq 1 \\
&\implies 0 \leq x \leq 1 \\
&\implies 0 \leq x \leq 1, 0 \leq y \leq \sqrt{ 1 - x^{2} }
\end{aligned}
$$

Entonces, la integral iterada correspondiente al orden inverso es:
$$
\int_{0}^{1} \left( \int_{0}^{\sqrt{ 1 - x^{2} }} yx^{2} dy \right) dx
$$

Calculamos la integral interior, considerando $x^{2}$ constante:
$$
\begin{aligned}
\int_{0}^{\sqrt{ 1 - x^{2} }} yx^{2} dy &= x^{2} \cdot \int_{0}^{\sqrt{ 1 - x^{2} }} y dy \\
&= x^{2} \cdot \left( \frac{y^{2}}{2} |_{0}^{\sqrt{ 1 - x^{2} }} \right) \\
&= x^{2} \cdot \frac{(\sqrt{ 1 - x^{2} })^{2}}{2} \\
&= x^{2} \cdot \frac{(1 - x^{2})}{2}
\end{aligned}
$$

Finalizamos el ejercicio calculando la integral exterior:
$$
\begin{aligned}
\int_{0}^{1} \left( \int_{0}^{\sqrt{ 1 - x^{2} }} yx^{2} dy \right) dx &= \int_{0}^{1} x^{2} \cdot \frac{(1 - x^{2})}{2} dx \\
&= \frac{1}{2} \cdot \int_{0}^{1} x^{2} \cdot (1 - x^{2}) dx \\
&= \frac{1}{2} \cdot \int_{0}^{1} x^{2} - x^{4} dx \\
&= \frac{1}{2} \cdot \left( \int_{0}^{1} x^{2} dx - \int_{0}^{1} x^{4} dx \right) \\
&= \frac{1}{2} \cdot \left( \frac{x^{3}}{3} |_{0}^{1} - \frac{x^{5}}{5} |_{0}^{1} \right) \\
&= \frac{1}{2} \cdot \left( \frac{1}{3} - \frac{1}{5} \right) \\
&= \frac{1}{2} \cdot \frac{2}{15} \\
&= \frac{1}{15}
\end{aligned}
$$

En conclusión:
$$
\int_{0}^{1} \left( \int_{0}^{\sqrt{ 1 - y^{2} }} yx^{2} dx \right) dy = \int_{0}^{1} \left( \int_{0}^{\sqrt{ 1 - x^{2} }} yx^{2} dy \right) dx = \frac{1}{15}
$$

### Parte b
$$
\int_{1}^{2} \left( \int_{\frac{1}{2}}^{\frac{1}{y}} xy dx \right) dy
$$
Calculamos la integral propuesta en el orden dado. Para esto, determinamos el valor de la integral interna, considerando $y$ una constante:
$$
\begin{aligned}
\int_{\frac{1}{2}}^{\frac{1}{y}} xy dx &= y \cdot \int_{\frac{1}{2}}^{\frac{1}{y}} x dx \\
&= y \cdot \left( \frac{x^{2}}{2} |_{\frac{1}{2}}^{\frac{1}{y}} \right) \\
&= y \cdot \left( \frac{(\frac{1}{y})^{2}}{2} - \frac{(\frac{1}{2})^{2}}{2} \right) \\
&= y \cdot \left( \frac{1}{2y^{2}} - \frac{1}{8} \right) \\
&= \frac{1}{2y} - \frac{1}{8}y
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
\int_{1}^{2} \left( \int_{\frac{1}{2}}^{\frac{1}{y}} xy dx \right) dy &= \int_{1}^{2} \frac{1}{2y} - \frac{1}{8}y dy \\
&= \frac{1}{2} \cdot \int_{1}^{2} \frac{1}{y} dy - \frac{1}{8} \cdot \int_{1}^{2} y dy \\
&= \frac{1}{2} \cdot (\log(y) |_{1}^{2}) - \frac{1}{8} \cdot \left( \frac{y^{2}}{2} |_{1}^{2} \right) \\
&= \frac{1}{2} \cdot \log(2) - \frac{1}{8} \cdot \frac{3}{2} \\
&= \frac{\log(2)}{2} - \frac{3}{16}
\end{aligned}
$$

Entonces, la integral iterada en el orden dado es:
$$
\int_{1}^{2} \left( \int_{\frac{1}{2}}^{\frac{1}{y}} xy dx \right) dy = \frac{\log(2)}{2} - \frac{3}{16}
$$

A continuación, calculamos la integral en el orden inverso, para lo que es necesario ajustar los límites de integración:
$$
\begin{aligned}
1 \leq y \leq 2, \frac{1}{2} \leq x \leq \frac{1}{y} &\implies y \leq \frac{1}{x} \\
&\implies 1 \leq y \leq \frac{1}{x} \leq 2 \\
&\implies \frac{1}{2} \leq \frac{1}{x} \leq 1 \\
&\implies \frac{1}{2} \leq x \leq 1, 1 \leq y \leq \frac{1}{x}
\end{aligned}
$$

Entonces, la integral iterada correspondiente al orden inverso es:
$$
\int_{\frac{1}{2}}^{1} \left( \int_{1}^{\frac{1}{x}} xy dy \right) dx
$$

Calculamos la integral interior, considerando $x$ constante:
$$
\begin{aligned}
\int_{1}^{\frac{1}{x}} xy dy &= x \cdot \int_{1}^{\frac{1}{x}} y dy \\
&= x \cdot \left( \frac{y^{2}}{2} |_{1}^{\frac{1}{x}} \right) \\
&= x \cdot \left( \frac{1}{2x^{2}} - \frac{1}{2} \right) \\
&= \frac{1}{2x} - \frac{1}{2}x
\end{aligned}
$$

Finalizamos el ejercicio calculando la integral exterior:
$$
\begin{aligned}
\int_{\frac{1}{2}}^{1} \left( \int_{1}^{\frac{1}{x}} xy dy \right) dx &= \int_{\frac{1}{2}}^{1} \frac{1}{2x} - \frac{1}{2}x dx \\
&= \frac{1}{2} \cdot \int_{\frac{1}{2}}^{1} \frac{1}{x} dx - \frac{1}{2} \cdot \int_{\frac{1}{2}}^{1} x dx \\
&= \frac{1}{2} \cdot \left( \log(x) |_{\frac{1}{2}}^{1} \right) - \frac{1}{2} \cdot \left( \frac{x^{2}}{2} |_{\frac{1}{2}}^{1} \right) \\
&= \frac{1}{2} \cdot \left( -\log\left( \frac{1}{2} \right) \right) - \frac{1}{2} \cdot \left( \frac{1}{2} - \frac{1}{8} \right) \\
&= \frac{1}{2} \cdot \left( -\left( \log(1) - \log(2) \right) \right) - \frac{1}{2} \cdot \left( \frac{1}{2} - \frac{1}{8} \right) \\
&= \frac{1}{2} \cdot \log(2) - \frac{1}{2} \cdot \frac{3}{8} \\
&= \frac{\log(2)}{2} - \frac{3}{16}
\end{aligned}
$$

En conclusión:
$$
\int_{1}^{2} \left( \int_{\frac{1}{2}}^{\frac{1}{y}} xy dx \right) dy = \int_{\frac{1}{2}}^{1} \left( \int_{1}^{\frac{1}{x}} xy dy \right) dx = \frac{\log(2)}{2} - \frac{3}{16}
$$

---
### Ejercicio 3
### Parte a
$$
\int_{1}^{4} \int_{0}^{3} 2x - y dy dx
$$

Calculamos la integral interior, considerando $x$ constante:
$$
\begin{aligned}
\int_{0}^{3} 2x - y dy &= 2x \cdot \int_{0}^{3} 1 dy - \int_{0}^{3} y dy \\
&= 2x \cdot (y |_{0}^{3}) - \left( \frac{y^{2}}{2} |_{0}^{3} \right) \\
&= 6x - \frac{9}{2}
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
\int_{1}^{4} \int_{0}^{3} 2x - y dy dx &= \int_{1}^{4} 6x - \frac{9}{2} dx \\
&= 6 \cdot \int_{1}^{4} x dx - \frac{9}{2} \cdot \int_{1}^{4} 1 dx \\
&= 6 \cdot \left( \frac{x^{2}}{2} |_{1}^{4} \right) - \frac{9}{2} \cdot \left( x |_{1}^{4} \right) \\
&= 6 \cdot \frac{15}{2} - \frac{9}{2} \cdot 3 \\
&= \frac{90}{2} - \frac{27}{2} \\
&= \frac{63}{2}
\end{aligned}
$$

En conclusión:
$$
\int_{1}^{4} \int_{0}^{3} 2x - y dy dx = \frac{63}{2}
$$

### Parte b
$$
\int_{0}^{1} \int_{0}^{x} 4x^{2} - y^{2} dy dx
$$

Calculamos la integral interior, considerando $x^{2}$ constante:
$$
\begin{aligned}
\int_{0}^{x} 4x^{2} - y^{2} dy &= 4x^{2} \cdot \int_{0}^{x} 1 dy - \int_{0}^{x} y^{2} dy \\
&= 4x^{2} \cdot (y |_{0}^{x}) - \left( \frac{y^{3}}{3} |_{0}^{x} \right) \\
&= 4x^{3} - \frac{x^{3}}{3} \\
&= \frac{11}{3}x^{3}
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
\int_{0}^{1} \int_{0}^{x} 4x^{2} - y^{2} dy dx &= \int_{0}^{1} \frac{11}{3}x^{3} dx \\
&= \frac{11}{3} \cdot \int_{0}^{1} x^{3} dx \\
&= \frac{11}{3} \cdot \left( \frac{x^{4}}{4} |_{0}^{1} \right) \\
&= \frac{11}{3} \cdot \frac{1}{4} \\
&= \frac{11}{12}
\end{aligned}
$$

En conclusión:
$$
\int_{0}^{1} \int_{0}^{x} 4x^{2} - y^{2} dy dx = \frac{11}{12}
$$

### Parte c
$$
\int_{0}^{1} \int_{y}^{y + 1} xy^{2} dx dy
$$

Calculamos la integral interior, considerando $y^{2}$ constante:
$$
\begin{aligned}
\int_{y}^{y + 1} xy^{2} dx &= y^{2} \cdot \int_{y}^{y + 1} x dx \\
&= y^{2} \cdot \left( \frac{x^{2}}{2} |_{y}^{y + 1} \right) \\
&= y^{2} \cdot \left( \frac{(y + 1)^{2} - y^{2}}{2} \right) \\
&= y^{2} \cdot \left( \frac{\cancel{ y^{2} } + 2y + 1 - \cancel{ y^{2} }}{2} \right) \\
&= y^{2} \cdot \left( y + \frac{1}{2} \right) \\
&= y^{3} + \frac{1}{2}y^{2}
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
\int_{0}^{1} \int_{y}^{y + 1} xy^{2} dx dy &= \int_{0}^{1} y^{3} + \frac{1}{2}y^{2} dy \\
&= \int_{0}^{1} y^{3} dy + \frac{1}{2} \cdot \int_{0}^{1} y^{2} dy \\
&= \left( \frac{y^{4}}{4} |_{0}^{1} \right) + \frac{1}{2} \cdot \left( \frac{y^{3}}{3} |_{0}^{1} \right) \\
&= \frac{1}{4} + \frac{1}{2} \cdot \frac{1}{3} \\
&= \frac{1}{4} + \frac{1}{6} \\
&= \frac{5}{12}
\end{aligned}
$$

En conclusión:
$$
\int_{0}^{1} \int_{y}^{y + 1} xy^{2} dx dy = \frac{5}{12}
$$

### Parte d
$$
\int_{0}^{\pi} \int_{0}^{\sin(x)} x^{2} - y^{2} dy dx
$$

Calculamos la integral interior, considerando $x^{2}$ constante:
$$
\begin{aligned}
\int_{0}^{\sin(x)} x^{2} - y^{2} dy &= x^{2} \cdot \int_{0}^{\sin(x)} 1 dy - \int_{0}^{\sin(x)} y^{2} dy \\
&= x^{2} \cdot (y |_{0}^{\sin(x)}) - \left( \frac{y^{3}}{3} |_{0}^{\sin(x)} \right) \\
&= x^{2} \cdot \sin(x) - \frac{\sin^{3}(x)}{3}
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
\int_{0}^{\pi} \int_{0}^{\sin(x)} x^{2} - y^{2} dy dx &= \int_{0}^{\pi} x^{2} \cdot \sin(x) - \frac{\sin^{3}(x)}{3} dx \\
&= \int_{0}^{\pi} x^{2} \cdot \sin(x) dx - \frac{1}{3} \cdot \int_{0}^{\pi} \sin^{3}(x) dx
\end{aligned}
$$

Aplicamos partes para calcular las integrales:
$$
\left[
\begin{aligned}
&f(x) = x^{2} &f'(x) = 2x \\
&g'(x) = \sin(x) &g'(x) = (-\cos(x))
\end{aligned}
\right]
$$
$$
\implies \int_{0}^{\pi} x^{2} \cdot \sin(x) dx = -x^{2} \cos(x) |_{0}^{\pi} + 2 \cdot \int_{0}^{\pi} x \cos(x) dx
$$
Nuevamente aplicamos partes:
$$
\int_{0}^{\pi} x \cos(x) dx = x \sin(x) |_{0}^{\pi} - \int_{0}^{\pi} \sin(x) dx = \cancel{ \pi \sin(\pi) } - \cancel{ 0 \cdot \sin(0) } - (-\cos(x) |_{0}^{\pi}) = -(-(-1) + 1) = -2
$$
$$
\implies \int_{0}^{\pi} x^{2} \cdot \sin(x) dx = -x^{2} \cos(x) |_{0}^{\pi} - 4 = -\pi^{2} \cos(\pi) + \cancel{ 0^{2} \cdot \cos(0) } - 4 = \pi^{2} - 4
$$
Procedemos con la siguiente:
$$
\begin{aligned}
\int_{0}^{\pi} \sin^{3}(x) dx &= \int_{0}^{\pi} \sin(x) \cdot (1 - \cos^{2}(x)) dx  \\
&= -\int_{1}^{-1} 1 - u^{2} du \\
&= \int_{-1}^{1} 1 - u^{2} du \\
&= \left( u - \frac{u^{3}}{3} |_{-1}^{1} \right) \\
&= \left( 1 - \frac{1}{3} \right) - \left( -1 + \frac{1}{3} \right) \\
&= \frac{2}{3} - \left( -\frac{2}{3} \right) \\
&= \frac{4}{3}
\end{aligned}
$$

Finalmente, sustituimos en el desarrollo de la integral exterior:
$$
\begin{aligned}
\int_{0}^{\pi} \int_{0}^{\sin(x)} x^{2} - y^{2} dy dx &= \int_{0}^{\pi} x^{2} \cdot \sin(x) dx - \frac{1}{3} \cdot \int_{0}^{\pi} \sin^{3}(x) dx \\
&= \pi^{2} - 4 - \frac{1}{3} \cdot \frac{4}{3} \\
&= \pi^{2} - \frac{36}{9} - \frac{4}{9} \\
&= \pi^{2} - \frac{40}{9}
\end{aligned}
$$

En conclusión:
$$
\int_{0}^{\pi} \int_{0}^{\sin(x)} x^{2} - y^{2} dy dx = \pi^{2} - \frac{40}{9}
$$

### Parte e
Aquí es necesario trabajar un poco más para calcular los límites de integración:
$$
\frac{x^{2}}{a^{2}} + \frac{y^{2}}{b^{2}} \leq 1, y \geq 0 \implies y \leq b\sqrt{ 1 - \frac{x^{2}}{a^{2}} }
$$
Entonces, ya conocemos los extremos de $y$ (siendo parte de la integral interior). Ahora resta hallar los extremos de $x$ que deben ser constantes. Considerando la primer desigualdad presentada, podemos deducir que $-a \leq x \leq a$, ya que de esta forma, considerando el valor tomado de $y$, aseguramos que se verifica $\frac{x^{2}}{a^{2}} + \frac{y^{2}}{b^{2}} \leq 1$.

Es así que determinamos la integral a calcular:
$$
\int_{-a}^{a} \int_{0}^{b\sqrt{ 1 - \frac{x^{2}}{a^{2}} }} xy dy dx
$$

Calculamos la integral interior, considerando $x$ constante:
$$
\begin{aligned}
\int_{0}^{b\sqrt{ 1 - \frac{x^{2}}{a^{2}} }} xy dy &= x \cdot \int_{0}^{b\sqrt{ 1 - \frac{x^{2}}{a^{2}} }} y dy \\
&= x \cdot \left( \frac{y^{2}}{2} |_{0}^{b\sqrt{ 1 - \frac{x^{2}}{a^{2}} }} \right) \\
&= x \cdot \left( \frac{b^{2}\left( 1 - \frac{x^{2}}{a^{2}} \right)}{2} \right) \\
&= \frac{b^{2}}{2} \cdot \left( x - \frac{x^{3}}{a^{2}} \right)
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
\int_{-a}^{a} \int_{0}^{b\sqrt{ 1 - \frac{x^{2}}{a^{2}} }} xy dy dx &= \int_{-a}^{a} \frac{b^{2}}{2} \cdot \left( x - \frac{x^{3}}{a^{2}} \right) dx \\
&= \frac{b^{2}}{2} \cdot \left( \int_{-a}^{a} x dx - \frac{1}{a^{2}} \cdot \int_{-a}^{a} x^{3} dx \right) \\
&= \frac{b^{2}}{2} \cdot \left( (x |_{-a}^{a}) - \frac{1}{a^{2}} \cdot \left( \frac{x^{4}}{4} |_{-a}^{a} \right) \right) \\
&= \frac{b^{2}}{2} \cdot \left( 2a - \cancel{ \frac{1}{a^{2}} \cdot 0 } \right) \\
&= ab^{2}
\end{aligned}
$$

En conclusión:
$$
\int_{-a}^{a} \int_{0}^{b\sqrt{ 1 - \frac{x^{2}}{a^{2}} }} xy dy dx = ab^{2}
$$

### Parte f
Aquí es necesario trabajar un poco más para calcular los límites de integración. Como trabajamos en el primer cuadrante, sabemos que $x \geq 0$ e $y \geq 0$.

Veamos donde se intersecan las hipérbolas y rectas presentadas:
$$
\begin{aligned}
\frac{1}{x} \cap x &= (1, 1) \\
\frac{1}{x} \cap 4x &= \left( \frac{1}{2}, 2 \right) \\
\frac{2}{x} \cap x &= \left( \sqrt{ 2 }, \sqrt{ 2 } \right) \\
\frac{2}{x} \cap 4x &= \left( \frac{1}{\sqrt{ 2 }}, 2\sqrt{ 2 } \right)
\end{aligned}
$$
$$
\left\{  (x, y) \in \mathbb{R}^{2} : x \geq 0, y \geq 0, \frac{1}{x} \leq y \leq \frac{2}{x}, x \leq y \leq 4x \right\}
$$
Si consideramos un dibujo de referencia, tenemos que en la zona delimitada por las funciones:
$$
\left\{  (x, y) \in \mathbb{R}^{2} : 0 \leq \frac{1}{x} \leq x \leq y \leq 4x \leq \frac{2}{x} \right\}
$$

Ahora, viendo que es difícil estudiar la integral en su completitud, la estudiaremos por partes:
- $\frac{1}{2} \leq x \leq \frac{1}{\sqrt{ 2 }}$, donde tenemos $\frac{1}{x} \leq y \leq 4x$
- $\frac{1}{\sqrt{ 2 }} \leq x \leq 1$, donde tenemos $\frac{1}{x} \leq y \leq \frac{2}{x}$
- $1 \leq x \leq \sqrt{ 2 }$, donde tenemos $x \leq y \leq \frac{2}{x}$
(tomando como referencia un dibujo).

Es así que determinamos la integral a calcular:
$$
\int \int_{D} x^{2}y^{2} dy dx = \int_{\frac{1}{2}}^{\frac{1}{\sqrt{ 2 }}} \int_{\frac{1}{x}}^{4x} x^{2}y^{2} dy dx + \int_{\frac{1}{\sqrt{ 2 }}}^{1} \int_{\frac{1}{x}}^{\frac{2}{x}} x^{2}y^{2} dy dx + \int_{1}^{\sqrt{ 2 }} \int_{x}^{\frac{2}{x}} x^{2}y^{2} dy dx
$$
Determinemos en general la primitiva de $\int_{a}^{b} x^{2} y^{2} dy$, considerando $x^{2}$ constante:
$$
\int_{a}^{b} x^{2} y^{2} dy = x^{2} \cdot \int_{a}^{b} y^{2} dy = x^{2} \cdot \left( \frac{y^{3}}{3} |_{a}^{b} \right)
$$
Entonces, determinamos cada una de las integrales interiores:
$$
\int_{\frac{1}{x}}^{4x} x^{2}y^{2} dy = x^{2} \cdot \left( \frac{y^{3}}{3} |_{\frac{1}{x}}^{4x} \right) = x^{2} \cdot \left( \frac{64x^{3}}{3} - \frac{1}{3x^{3}} \right) = \frac{64x^{5}}{3} - \frac{1}{3x}
$$
$$
\int_{\frac{1}{x}}^{\frac{2}{x}} x^{2}y^{2} dy = x^{2} \cdot \left( \frac{y^{3}}{3} |_{\frac{1}{x}}^{\frac{2}{x}} \right) = x^{2} \cdot \left( \frac{8}{3x^{3}} - \frac{1}{3x^{3}} \right) = \frac{7}{3x}
$$
$$
\int_{x}^{\frac{2}{x}} x^{2}y^{2} dy = x^{2} \cdot \left( \frac{y^{3}}{3} |_{x}^{\frac{2}{x}} \right) = x^{2} \cdot \left( \frac{8}{3x^{3}} - \frac{x^{3}}{3} \right) = \frac{8}{3x} - \frac{x^{5}}{3}
$$

Ahora, proseguimos a calcular las integrales exteriores:
$$
\begin{aligned}
\int_{\frac{1}{2}}^{\frac{1}{\sqrt{ 2 }}} \int_{\frac{1}{x}}^{4x} x^{2}y^{2} dy dx &= \int_{\frac{1}{2}}^{\frac{1}{\sqrt{ 2 }}} \frac{64x^{5}}{3} - \frac{1}{3x} dx \\
&= \frac{1}{3} \cdot \left( 64 \cdot \int_{\frac{1}{2}}^{\frac{1}{\sqrt{ 2 }}} x^{5} dx - \int_{\frac{1}{2}}^{\frac{1}{\sqrt{ 2 }}} \frac{1}{x} dx \right) \\
&= \frac{1}{3} \cdot \left( 64 \cdot \left( \frac{x^{6}}{6} |_{\frac{1}{2}}^{\frac{1}{\sqrt{ 2 }}} \right) - \left( \log(x) |_{\frac{1}{2}}^{\frac{1}{\sqrt{ 2 }}} \right) \right) \\
&= \frac{1}{3} \cdot \left( 64 \cdot \left( \frac{\frac{1}{8}}{6} - \frac{\frac{1}{64}}{6} \right) - \left( \log\left( \frac{1}{\sqrt{ 2 }} \right) - \log\left( \frac{1}{2} \right) \right) \right) \\
&= \frac{1}{3} \cdot \left( \frac{7}{6} - \frac{1}{2}\log(2) \right) \\
&= \frac{7}{18} - \frac{1}{6}\log(2)
\end{aligned}
$$
$$
\begin{aligned}
\int_{\frac{1}{\sqrt{ 2 }}}^{1} \int_{\frac{1}{x}}^{\frac{2}{x}} x^{2}y^{2} dy dx &= \int_{\frac{1}{\sqrt{ 2 }}}^{1} \frac{7}{3x} dx \\
&= \frac{7}{3} \cdot \int_{\frac{1}{\sqrt{ 2 }}}^{1} \frac{1}{x} dx \\
&= \frac{7}{3} \cdot \left( \log(x) |_{\frac{1}{\sqrt{ 2 }}}^{1} \right) \\
&= \frac{7}{3} \cdot \left( \log(1) - \log\left( \frac{1}{\sqrt{ 2 }} \right) \right) \\
&= \frac{7}{3} \cdot \frac{1}{2}\log(2) \\
&= \frac{7}{6}\log(2)
\end{aligned}
$$
$$
\begin{aligned}
\int_{1}^{\sqrt{ 2 }} \int_{x}^{\frac{2}{x}} x^{2}y^{2} dy dx &= \int_{1}^{\sqrt{ 2 }} \frac{8}{3x} - \frac{x^{5}}{3} dx \\
&= \frac{1}{3} \cdot \left( 8 \cdot \int_{1}^{\sqrt{ 2 }} \frac{1}{x} dx - \int_{1}^{\sqrt{ 2 }} x^{5} dx \right) \\
&= \frac{1}{3} \cdot \left( 8 \cdot (\log(x) |_{1}^{\sqrt{ 2 }}) - \left( \frac{x^{6}}{6} |_{1}^{\sqrt{ 2 }} \right) \right) \\
&= \frac{1}{3} \cdot \left( 8 \cdot \frac{1}{2}\log(2) - \left( \frac{8}{6} - \frac{1}{6} \right) \right) \\
&= \frac{1}{3} \cdot \left( 4\log(2) - \frac{7}{6} \right) \\
&= \frac{4}{3}\log(2) - \frac{7}{18}
\end{aligned}
$$

Finalmente, sumamos los resultados:
$$
\int \int_{D} x^{2}y^{2} dy dx = \cancel{ \frac{7}{18} } - \frac{1}{6}\log(2) + \frac{7}{6}\log(2) + \frac{4}{3}\log(2) - \cancel{ \frac{7}{18} } = \log(2) + \frac{4}{3}\log(2) = \frac{7}{3}\log(2)
$$


En conclusión:
$$
\int \int_{D} x^{2}y^{2} dy dx = \frac{7}{3}\log(2)
$$

### Parte g
$$
\int_{0}^{\pi} \int_{0}^{\pi} \sin(x)\sin(y) dx dy
$$

Calculamos la integral interior, considerando $\sin(y)$ constante:
$$
\begin{aligned}
\int_{0}^{\pi} \sin(x)\sin(y) dx &= \sin(y) \cdot \int_{0}^{\pi} \sin(x) dx \\
&= \sin(y) \cdot (-\cos(x) |_{0}^{\pi}) \\
&= \sin(y) \cdot (-\cos(\pi) + \cos(0)) \\
&= \sin(y) \cdot (-(-1) + 1) \\
&= 2\sin(y)
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
\int_{0}^{\pi} \int_{0}^{\pi} \sin(x)\sin(y) dx dy &= \int_{0}^{\pi} 2\sin(y) dy \\
&= 2 \cdot \int_{0}^{\pi} \sin(y) dy \\
&= 2 \cdot (-\cos(y) |_{0}^{\pi}) \\
&= 2 \cdot (-\cos(\pi) + \cos(0)) \\
&= 2 \cdot (-(-1) + 1) \\
&= 4
\end{aligned}
$$

En conclusión:
$$
\int_{0}^{\pi} \int_{0}^{\pi} \sin(x)\sin(y) dx dy = 4
$$

---
## Ejercicio 4
Como trabajamos con transformaciones lineales, sabemos que el área de la transformación del dominio se corresponde con el producto entre el área del dominio y el valor absoluto de la matriz Jacobiana asociada a la transformación lineal $T$:
$$
A(T(D)) = A(D) \cdot |\det(J_{T})|
$$

Como se trata de una transformación lineal genérica, de $\mathbb{R}^{2} \to \mathbb{R}^{2}$, consideremos la siguiente forma:
$$
T(x, y) = (\alpha x + \beta y, \gamma x + \delta y)
$$

Entonces, si desarrollamos la matriz Jacobiana de $T$:
$$
J_{T}(x_{0}, y_{0}) = \begin{pmatrix}
\frac{\partial T_{1}}{\partial x}(x_{0}, y_{0}) & \frac{\partial T_{1}}{\partial y}(x_{0}, y_{0}) \\
\frac{\partial T_{2}}{\partial x}(x_{0}, y_{0}) & \frac{\partial T_{2}}{\partial y}(x_{0}, y_{0})
\end{pmatrix} = \begin{pmatrix}
\alpha & \beta \\
\gamma & \delta
\end{pmatrix}
$$

Entonces, el determinante de la matriz $J_{T}$ en un punto cualquiera es:
$$
\det(J_{T}(x_{0}, y_{0})) = \alpha \delta - \beta \gamma
$$

De esta manera, el problema se reduce a calcular el área de el $D$ correspondiente.

### Parte a
Calculemos el área de $D$. En este caso, como $D$ se corresponde con un cuadrado, podemos calcular su área como el producto de sus lados.

Siendo que sus lados tienen largo 1, el área es 1.

Entonces, si desarrollamos el área de $T(D)$:
$$
A(T(D)) = A(D) \cdot |\det(J_{T})| = 1 \cdot |\alpha \delta - \beta \gamma| = |\alpha \delta - \beta \gamma|
$$

En conclusión, en este caso el área de $T(D)$ coincide con el valor absoluto del determinante de la matriz Jacobiana de $T$.

### Parte b
Aquí, $D$ se corresponde con una circunferencia de centro $(0, 0)$ y radio 1. Por lo tanto, podemos calcular su área como el producto del radio al cuadrado (que en este caso será 1) por $\pi$:
$$
A(D) = r^{2} \pi = 1^{2} \cdot \pi = \pi
$$

Entonces, si desarrollamos el área de $T(D)$:
$$
A(T(D)) = A(D) \cdot |\det(J_{T})| = \pi \cdot |\alpha \delta - \beta \gamma|
$$

En conclusión, en este caso el área de $T(D)$ coincide con el valor absoluto del determinante de la matriz Jacobiana de $T$ multiplicado por $\pi$.

---
## Ejercicio 5
Aplicaremos un método u otro según los problemas que se presenten, considerando el dominio en el que estamos trabajando así como la forma de la función.

### Parte a
En este caso, tenemos un $x^{2} + y^{2}$ tanto en la función como en el dominio, por lo que quizás convenga aplicar polares:
$$
\begin{aligned}
x = \rho \cos(\theta) \\
y = \rho \sin(\theta)
\end{aligned}
$$
De esta forma, la nueva función es:
$$
f(x, y) = e^{-(x^{2} + y^{2})} \implies f(g(\rho, \theta)) = f(\rho \cos(\theta), \rho \sin(\theta)) = e^{-\rho^{2}}
$$

Ahora, evaluemos como cambia el dominio:
$$
x^{2} + y^{2} \leq r^{2} \implies \rho^{2} \leq r^{2} \implies \rho \leq |r| \implies 0 \leq \rho \leq r
$$

Como se trata de una circunferencia, podemos considerar $0 \leq \theta \leq 2\pi$, ya que queremos recorrerla en su totalidad. Igualmente, podríamos calcular considerando $0 \leq \theta \leq \frac{\pi}{2}$ y multiplicar por 4, ya que la función es simétrica.

Entonces, la integral a calcular es la siguiente:
$$
4 \cdot \int_{0}^{\frac{\pi}{2}} \int_{0}^{r} e^{-\rho^{2}}\rho d\rho d\theta
$$

Calculamos la integral interior:
$$
\begin{aligned}
\int_{0}^{r} e^{-\rho^{2}}\rho d\rho &= \left( -\frac{1}{2} \right) \cdot \int_{0}^{r} e^{-\rho^{2}} (-2)\rho d\rho \\
&= \left( -\frac{1}{2} \right) \cdot \int_{0}^{r} e^{u} du \\
&= \left( -\frac{1}{2} \right) \cdot (e^{u} |_{0}^{r}) \\
&= \left( -\frac{1}{2} \right) \cdot (e^{-\rho^{2}} |_{0}^{r}) \\
&= \left( -\frac{1}{2} \right) \cdot (e^{-r^{2}} - e^{0}) \\
&= \frac{1 - e^{-r^{2}}}{2}
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
4 \cdot \int_{0}^{\frac{\pi}{2}} \int_{0}^{r} e^{-\rho^{2}}\rho d\rho d\theta &= 4 \cdot \int_{0}^{\frac{\pi}{2}} \frac{1 - e^{-r^{2}}}{2} d\theta \\
&= 2 \cdot \left( \int_{0}^{\frac{\pi}{2}} 1 d\theta - e^{-r^{2}} \cdot \int_{0}^{\frac{\pi}{2}} 1 d\theta \right) \\
&= 2 \cdot \left( \left( y |_{0}^{\frac{\pi}{2}} \right) - e^{-r^{2}} \cdot \left( y |_{0}^{\frac{\pi}{2}} \right) \right) \\
&= 2 \cdot \left( \frac{\pi}{2} - e^{-r^{2}} \cdot \frac{\pi}{2} \right) \\
&= \pi(1 - e^{-r^{2}})
\end{aligned}
$$

En conclusión:
$$
4 \cdot \int_{0}^{\frac{\pi}{2}} \int_{0}^{r} e^{-\rho^{2}}\rho d\rho d\theta = \pi(1 - e^{-r^{2}})
$$

### Parte b
En este caso, tenemos un $x^{2} + y^{2}$ en el dominio, por lo que quizás convenga aplicar polares:
$$
\begin{aligned}
x = \rho \cos(\theta) \\
y = \rho \sin(\theta)
\end{aligned}
$$
De esta forma, la nueva función es:
$$
f(x, y) = x + y \implies f(g(\rho, \theta)) = f(\rho \cos(\theta), \rho \sin(\theta)) = \rho (\cos(\theta) + \sin(\theta))
$$

Luego de representar el dominio para ganar intuición, podemos ver que se trata de el octavo de circunferencia dado por recorrer desde $\theta = 0$ hasta $\theta = \frac{\pi}{4}$ (coincidiendo con las rectas $y = 0$ e $y = x$).

Ahora, evaluemos como cambia el dominio:
$$
x^{2} + y^{2} \leq 1 \implies \rho^{2} \leq 1 \implies \rho \leq |r| \implies 0 \leq \rho \leq 1
$$

Como se trata del octavo de circunferencia mencionado, consideramos $0 \leq \theta \leq \frac{\pi}{4}$.

Entonces, la integral a calcular es la siguiente:
$$
\int_{0}^{\frac{\pi}{4}} \int_{0}^{1} \rho^{2}(\cos(\theta) + \sin(\theta)) d\rho d\theta
$$

Calculamos la integral interior:
$$
\begin{aligned}
\int_{0}^{1} \rho^{2}(\cos(\theta) + \sin(\theta)) d\rho &= (\cos(\theta) + \sin(\theta)) \cdot \int_{0}^{1} \rho^{2} d\rho \\
&= (\cos(\theta) + \sin(\theta)) \cdot \left( \frac{\rho^{3}}{3} |_{0}^{1} \right) \\
&= (\cos(\theta) + \sin(\theta)) \cdot \frac{1}{3}
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
\int_{0}^{\frac{\pi}{4}} \int_{0}^{1} \rho^{2}(\cos(\theta) + \sin(\theta)) d\rho d\theta &= \int_{0}^{\frac{\pi}{4}} (\cos(\theta) + \sin(\theta)) \cdot \frac{1}{3} d\theta \\
&= \frac{1}{3} \cdot \int_{0}^{\frac{\pi}{4}} \cos(\theta) + \sin(\theta) d\theta \\
&= \frac{1}{3} \cdot \left( \int_{0}^{\frac{\pi}{4}} \cos(\theta) d\theta + \int_{0}^{\frac{\pi}{4}} \sin(\theta) d\theta \right) \\
&= \frac{1}{3} \cdot \left( \left( \sin(\theta) |_{0}^{\frac{\pi}{4}} \right) + \left( -\cos(\theta) |_{0}^{\frac{\pi}{4}} \right) \right) \\
&= \frac{1}{3} \cdot \left( \left( \sin\left( \frac{\pi}{4} \right) - \sin(0) \right) + \left( -\cos\left( \frac{\pi}{4} \right) + \cos(0) \right) \right) \\
&= \frac{1}{3} \cdot \left( \cancel{ \frac{1}{\sqrt{ 2 }} } - 0 + 1 - \cancel{ \frac{1}{\sqrt{ 2 }} } \right) \\
&= \frac{1}{3}
\end{aligned}
$$

En conclusión:
$$
\int_{0}^{\frac{\pi}{4}} \int_{0}^{1} \rho^{2}(\cos(\theta) + \sin(\theta)) d\rho d\theta = \frac{1}{3}
$$

### Parte c
Nuevamente aplicamos polares, ya que expresiones convenientes se presentan tanto en la función como en el dominio.
$$
\begin{aligned}
x = \rho \cos(\theta) \\
y = \rho \sin(\theta)
\end{aligned}
$$
De esta forma, la nueva función es:
$$
f(x, y) = \sqrt{ x^{2} + y^{2} } \implies f(g(\rho, \theta)) = f(\rho \cos(\theta), \rho \sin(\theta)) = \sqrt{ \rho^{2} } = \rho
$$

Luego de representar el dominio para ganar intuición, podemos ver que se trata de una sección del primer cuarto de circunferencia dado por recorrer desde $\theta = 0$ hasta $\theta = \theta_{0}$ (coincidiendo con las rectas $y = 0$ e $y = 2x$).

Resta ver cuanto vale $\theta_{0}$:
$$
x^{2} + y^{2} - 2x = 0 \implies r - 2r \cos(\theta_{0}) = 0 \implies r = 2r \cos(\theta_{0}) \implies 2\cos(\theta_{0}) = 1 \implies \cos(\theta_{0}) = \frac{1}{2}
$$

Entonces, determinamos que $\theta_{0} = \frac{\pi}{3}$ y por lo tanto $0 \leq \theta \leq \frac{\pi}{3}$.

Entonces, la integral a calcular es la siguiente:
$$
\int_{0}^{\frac{\pi}{3}} \int_{0}^{1} \rho^{2} d\rho d\theta
$$

Calculamos la integral interior:
$$
\begin{aligned}
\int_{0}^{1} \rho^{2} d\rho &= \frac{\rho^{3}}{3} |_{0}^{1} \\
&= \frac{1}{3}
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
\int_{0}^{\frac{\pi}{3}} \int_{0}^{1} \rho^{2} d\rho d\theta &= \int_{0}^{\frac{\pi}{6}} \frac{1}{3} d\theta \\
&= \frac{1}{3} \cdot \int_{0}^{\frac{\pi}{3}} 1 d\theta \\
&= \frac{1}{3} \cdot \left( \theta |_{0}^{\frac{\pi}{3}} \right) \\
&= \frac{1}{3} \cdot \frac{\pi}{3} \\
&= \frac{\pi}{9}
\end{aligned}
$$

En conclusión:
$$
\int_{0}^{\frac{\pi}{6}} \int_{0}^{1} \rho^{2} d\rho d\theta = \frac{\pi}{9}
$$

### Parte d
Nuevamente aplicamos polares, ya que expresiones convenientes se presentan tanto en la función como en el dominio.
$$
\begin{aligned}
x = \rho \cos(\theta) \\
y = \rho \sin(\theta)
\end{aligned}
$$
De esta forma, la nueva función es:
$$
f(x, y) = \frac{x^{2}}{x^{2} + y^{2}} \implies f(g(\rho, \theta)) = f(\rho \cos(\theta), \rho \sin(\theta)) = \frac{\rho^{2} \cos^{2}(\theta)}{\rho^{2}} = \cos^{2}(\theta)
$$

Luego de representar el dominio para ganar intuición, podemos ver que se trata de triángulo. En este caso, tenemos que determinar cuidadosamente como recorrerlo utilizando $\rho$ y $\theta$. Es conveniente que la variable externa sea $\theta$, ya que así trazamos rayos para terminar recubriendo el triangulo, cosa que puede ser dificultosa al revés.

Entonces, como se trata de un triángulo delimitado por $y = x$ e $y = -x$, los límites de integración de $\theta$ serán: $-\frac{\pi}{4} \leq \theta \leq \frac{\pi}{4}$. Como es simétrica, podemos considerar $0 \leq \theta \leq \frac{\pi}{4}$ y multiplicar por dos el resultado.

Resta estudiar $\rho$:

Como el triangulo no es una circunferencia, tenemos que delimitar el valor superior de $\rho$ para que no pase el borde demarcado por $x = 1$ del triángulo. Entonces, aprovechemos este borde y el cambio de variables para encontrar el techo:
$$
x = 1 \implies \rho \cos(\theta) = 1 \implies \rho = \frac{1}{\cos(\theta)}
$$

En este caso, consideraremos $0 \leq \rho \leq \frac{1}{\cos(\theta)}$.

Entonces, la integral a calcular es la siguiente:
$$
2 \cdot \int_{0}^{\frac{\pi}{4}} \int_{0}^{\frac{1}{\cos(\theta)}} \rho \cos^{2}(\theta) d\rho d\theta
$$

Calculamos la integral interior:
$$
\begin{aligned}
\int_{0}^{\frac{1}{\cos(\theta)}} \rho \cos^{2}(\theta) d\rho &= \cos^{2}(\theta) \cdot \int_{0}^{\frac{1}{\cos(\theta)}} \rho d\rho \\
&= \cos^{2}(\theta) \cdot \left( \frac{\rho^{2}}{2} |_{0}^{\frac{1}{\cos(\theta)}} \right) \\
&= \cos^{2}(\theta) \cdot \frac{1}{2\cos^{2}(\theta)} \\
&= \frac{1}{2}
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
2 \cdot \int_{0}^{\frac{\pi}{4}} \int_{0}^{\frac{1}{\cos(\theta)}} \rho \cos^{2}(\theta) d\rho d\theta &= 2 \cdot \int_{0}^{\frac{\pi}{4}} \frac{1}{2} d\theta \\
&= 2 \cdot \frac{1}{2} \cdot \int_{0}^{\frac{\pi}{4}} 1 d\theta \\
&= \left( \theta |_{0}^{\frac{\pi}{4}} \right) \\
&= \frac{\pi}{4}
\end{aligned}
$$

En conclusión:
$$
2 \cdot \int_{0}^{\frac{\pi}{4}} \int_{0}^{\frac{1}{\cos(\theta)}} \rho \cos^{2}(\theta) d\rho d\theta = \frac{\pi}{4}
$$

### Parte e
En este caso no aplicaremos polares, sino que el cambio de variables a considerar será el siguiente:
$$
\begin{aligned}
u &= x - y \\
v &= x + y
\end{aligned} \implies \begin{aligned}
x &= \frac{u + v}{2} \\
y &= \frac{v - u}{2}
\end{aligned}
$$
Entonces, podemos expresar las funciones $g$ y $g^{-1}$:
$$
\begin{aligned}
g(u, v) &= \left( \frac{u + v}{2}, \frac{v - u}{2} \right) \\
g^{-1}(x, y) &= \left( x - y, x + y \right)
\end{aligned}
$$

Con el cambio propuesto, la nueva función es:
$$
f(x, y) = (x - y)^{2}\sin^{2}(x + y) \implies f(g(u, v)) = f\left( \frac{u + v}{2}, \frac{v - u}{2} \right) = \dots = u^{2}\sin^{2}(v)
$$

Ahora, veamos cuales son los límites de integración:

En la función original, tenemos que $0 \leq x \leq 2\pi$, $\pi - x \leq y \leq \pi + x$

Como $g^{-1}$ es una transformación lineal, entonces sabemos que transforma vértices en vértices y segmentos en segmentos. Entonces, basta con aplicar $g^{-1}$ a los vértices propuestos para determinar el nuevo dominio:
$$
\begin{aligned}
g^{-1}(0, \pi) &= \left( -\pi, \pi \right) \\
g^{-1}(\pi, 0) &= \left( \pi, \pi \right) \\
g^{-1}(2\pi, \pi) &= \left( \pi, 3\pi \right) \\
g^{-1}(\pi, 2\pi) &= \left( -\pi, 3\pi \right)
\end{aligned}
$$

Es así que logramos determinar los nuevos límites de integración, que como se trata de un rectángulo (de base $2\pi$ y altura $2\pi$) son todos constantes:
$$
-\pi \leq u \leq \pi, \pi \leq v \leq 3\pi
$$

Además, tenemos que calcular el determinante de la Jacobiana de $g$:
$$
J_{g}(x_{0}, y_{0}) = \begin{pmatrix}
\frac{1}{2} & \frac{1}{2} \\
-\frac{1}{2} & \frac{1}{2}
\end{pmatrix} \implies \det(J_{g}) = \frac{1}{4} + \frac{1}{4} = \frac{1}{2}
$$


Entonces, la integral a calcular es la siguiente:
$$
\frac{1}{2} \cdot \int_{-\pi}^{\pi} \int_{\pi}^{3\pi} u^{2}\sin^{2}(v) dv du
$$

Calculamos la integral interior:
$$
\begin{aligned}
\int_{\pi}^{3\pi} u^{2}\sin^{2}(v) dv &= u^{2} \cdot \int_{\pi}^{3\pi} \sin^{2}(v) dv
\end{aligned}
$$
Si aplicamos partes:
$$
\int_{\pi}^{3\pi} \sin^{2}(v) dv = \pi
$$
$$
\implies u^{2} \cdot \int_{\pi}^{3\pi} \sin^{2}(v) dv = u^{2} \cdot \pi
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
\frac{1}{2} \cdot \int_{-\pi}^{\pi} \int_{\pi}^{3\pi} u^{2}\sin^{2}(v) dv du &= \frac{1}{2} \cdot \int_{-\pi}^{\pi} u^{2} \cdot \pi du \\
&= \frac{\pi}{2} \cdot \int_{-\pi}^{\pi} u^{2} du \\
&= \frac{\pi}{2} \cdot \left( \frac{u^{3}}{3} |_{-\pi}^{\pi} \right) \\
&= \frac{\pi}{2} \cdot \left( \frac{\pi^{3}}{3} + \frac{\pi^{3}}{3} \right) \\
&= \frac{\pi}{2} \cdot \frac{2\pi^{3}}{3} \\
&= \frac{\pi^{4}}{3}
\end{aligned}
$$

En conclusión:
$$
\frac{1}{2} \cdot \int_{-\pi}^{\pi} \int_{\pi}^{3\pi} u^{2}\sin^{2}(v) dv du = \frac{\pi^{4}}{3}
$$

---
## Ejercicio 6
Básicamente, para cada uno de los conjuntos $D$ presentados, tenemos que calcular la integral de la función constante 1, correspondiéndose con el área solicitada. Entonces, el problema se reduce a encontrar los extremos de integración.

### Parte a
$$
D = \left\{  (x, y) \in \mathbb{R}^{2} : 0 \leq y \leq \frac{x^{2}}{a^{2}} \leq 1  \right\}
$$
Tenemos que lograr definir la integral $\int \int_{D} 1 dx dy$ (o en su forma inversa).

Primero, analicemos cuales son los límites de integración:
$$
\begin{aligned}
0 \leq y \leq \frac{x^{2}}{a^{2}} \leq 1 &\implies -a \leq x \leq a \\
&\implies -a \leq x \leq a, 0 \leq y \leq \frac{x^{2}}{a^{2}}
\end{aligned}
$$

Entonces, el área de $D$ se corresponde con la siguiente integral:
$$
\int_{-a}^{a} \int_{0}^{\frac{x^{2}}{a^{2}}} 1 dy dx
$$

Calculamos la integral interior:
$$
\begin{aligned}
\int_{0}^{\frac{x^{2}}{a^{2}}} 1 dy &= y |_{0}^{\frac{x^{2}}{a^{2}}} \\
&= \frac{x^{2}}{a^{2}}
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
\int_{-a}^{a} \int_{0}^{\frac{x^{2}}{a^{2}}} 1 dy dx &= 2 \cdot \int_{0}^{a} \int_{0}^{\frac{x^{2}}{a^{2}}} 1 dy dx \\
&= 2 \cdot \int_{0}^{a} \frac{x^{2}}{a^{2}} dx \\
&= 2 \cdot \frac{1}{a^{2}} \cdot \int_{0}^{a} x^{2} dx \\
&= 2 \cdot \frac{1}{a^{2}} \cdot \left( \frac{x^{3}}{3} |_{0}^{a} \right) \\
&= 2 \cdot \frac{1}{a^{2}} \cdot \frac{a^{3}}{3} \\
&= \frac{2a}{3}
\end{aligned}
$$

En conclusión:
$$
A(D) = \int_{0}^{a} \int_{0}^{\frac{x^{2}}{a^{2}}} 1 dy dx = \frac{a}{3}
$$

### Parte b
$$
D = \left\{  (x, y) \in \mathbb{R}^{2} : \sqrt{ x^{2} } \leq y \leq 1  \right\}
$$
Tenemos que lograr definir la integral $\int \int_{D} 1 dx dy$ (o en su forma inversa).

Primero, analicemos cuales son los límites de integración:
$$
\begin{aligned}
\sqrt{ x^{2} } \leq y \leq 1 &\implies -1 \leq x \leq 1 \\
&\implies -1 \leq x \leq 1, \sqrt{ x^{2} } \leq y \leq 1
\end{aligned}
$$

Entonces, el área de $D$ se corresponde con la siguiente integral:
$$
\int_{-1}^{1} \int_{\sqrt{ x^{2} }}^{1} 1 dy dx
$$

Calculamos la integral interior:
$$
\begin{aligned}
\int_{\sqrt{ x^{2} }}^{1} 1 dy &= y |_{\sqrt{ x^{2} }}^{1} \\
&= 1 - \sqrt{ x^{2} }
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
\int_{-1}^{1} \int_{\sqrt{ x^{2} }}^{1} 1 dy dx &= \int_{-1}^{1} 1 - \sqrt{ x^{2} } dx \\
&= \int_{-1}^{1} 1 dx - \int_{-1}^{1} \sqrt{ x^{2} } dx \\
&= \int_{-1}^{1} 1 dx - \int_{-1}^{1} |x| dx \\
&= \int_{-1}^{1} 1 dx - 2 \cdot \int_{0}^{1} |x| dx \\
&= x |_{-1}^{1} - 2 \cdot \left( \frac{x^{2}}{2} |_{0}^{1} \right) \\
&= 1 - (-1) - 2 \cdot \left( \frac{1}{2} - 0 \right) \\
&= 2 - 1 \\
&= 1
\end{aligned}
$$

En conclusión:
$$
A(D) = \int_{-1}^{1} \int_{\sqrt{ x^{2} }}^{1} 1 dy dx = 1
$$

### Parte c
$$
D = \left\{  (x, y) \in \mathbb{R}^{2} : x^{2} + y^{2} \leq r^{2}, x^{2} \geq |r|  \right\} \text{, con } r > 1
$$
Tenemos que lograr definir la integral $\int \int_{D} 1 dx dy$ (o en su forma inversa).

En este caso, conviene el cambio de variable de coordenadas polares:
$$
\begin{aligned}
x = \rho \cos(\theta) \\
y = \rho \sin(\theta)
\end{aligned}
$$

Además, si representamos $D$, podemos ver que se corresponde con una dona. Por lo tanto, podemos recorrer un cuadrante y multiplicar por 4.

Analicemos cuales son los límites de integración:
$$
\begin{aligned}
x^{2} + y^{2} \leq r^{2}, x^{2} \geq |r| &\implies \begin{cases}
\rho \leq r \\
\frac{\sqrt{ r }}{\cos(\theta)} \leq \rho
\end{cases} \\
&\implies \frac{\sqrt{ r }}{\cos(\theta)} \leq r \\
&\implies \frac{1}{\sqrt{ r }} \leq \cos(\theta) \leq 1 \\
&\implies \frac{\sqrt{ r }}{\cos(\theta)} \leq \rho \leq r, 0 \leq \theta \leq \theta_{0}
\end{aligned}
$$

Entonces, el área de $D$ se corresponde con la siguiente integral (no olvidemos multiplicar por el determinante de $g$, que en este caso es $\rho$):
$$
4 \cdot \int_{0}^{\theta_{0}} \int_{\frac{\sqrt{ r }}{\cos(\theta)}}^{r} \rho d\rho d\theta
$$

Calculamos la integral interior:
$$
\begin{aligned}
\int_{\frac{\sqrt{ r }}{\cos(\theta)}}^{r} \rho d\rho &= \frac{\rho^{2}}{2} |_{\frac{\sqrt{ r }}{\cos(\theta)}}^{r} \\
&= \frac{r^{2}}{2} - \frac{\frac{r}{\cos^{2}(\theta)}}{2} \\
&= r \cdot \frac{r - \frac{1}{\cos^{2}(\theta)}}{2}
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
4 \cdot \int_{0}^{\theta_{0}} \int_{\frac{\sqrt{ r }}{\cos(\theta)}}^{r} \rho d\rho d\theta &= 4 \cdot \int_{0}^{\theta_{0}} r \cdot \frac{r - \frac{1}{\cos^{2}(\theta)}}{2} d\theta \\
&= 2 \cdot \int_{0}^{\theta_{0}} r \cdot \left( r - \frac{1}{\cos^{2}(\theta)} \right) d\theta \\
&= 2r \cdot \int_{0}^{\theta_{0}} r - \frac{1}{\cos^{2}(\theta)} d\theta \\
&= 2r \cdot \left( r \cdot \int_{0}^{\theta_{0}} 1 d\theta - \int_{0}^{\theta_{0}} \frac{1}{\cos^{2}(\theta)} d\theta \right) \\
&= 2r \cdot \left( r \cdot (\theta |_{0}^{\theta_{0}}) - (\tan(\theta) |_{0}^{\theta_{0}}) \right) \\
&= 2r \cdot \left( r\theta_{0} - \tan(\theta_{0}) \right)
\end{aligned}
$$

Ahora, determinemos $\tan(\theta_{0})$:
$$
\begin{aligned}
\cos(\theta_{0}) = \frac{1}{\sqrt{ r }} &\implies \sqrt{ 1 - \sin^{2}(\theta_{0}) } = \frac{1}{\sqrt{ r }} \\
&\implies 1 - \sin^{2}(\theta_{0}) = \frac{1}{r} \\
&\implies \sin^{2}(\theta_{0}) = 1 - \frac{1}{r} \\
&\implies \sin(\theta_{0}) = \sqrt{ 1 - \frac{1}{r} } \\
&\implies \tan(\theta_{0}) = \frac{\sin(\theta_{0})}{\cos(\theta_{0})} = \frac{\sqrt{ \frac{r - 1}{r} }}{\frac{1}{\sqrt{ r }}} = \frac{\sqrt{ r }\sqrt{ r - 1 }}{\sqrt{ r }} = \sqrt{ r - 1 }
\end{aligned}
$$

En conclusión:
$$
A(D) = 4 \cdot \int_{0}^{\theta_{0}} \int_{\frac{\sqrt{ r }}{\cos(\theta)}}^{r} \rho d\rho d\theta = 2r \cdot \left( r\theta_{0} - \sqrt{ r - 1 } \right) = 2r^{2}\theta_{0} - 2r\sqrt{ r - 1 }
$$

### Parte d
En este caso, tenemos una región comprendida entre dos funciones.

Luego de dibujar para ganar intuición, básicamente se trata de dos parábolas que se intersecan en dos puntos. Determinemos dichos puntos, entre los cuales variará $y$:
$$
y^{2} = 4 - y^{2} \implies 2y^{2} = 4 \implies y^{2} = 2 \implies y = \pm \sqrt{ 2 }
$$

Entonces, ya sabemos entre que valores se encuentra $y$ (como variable de la integral externa): $-\sqrt{ 2 } \leq y \leq \sqrt{ 2 }$. Como es simetrica, podemos integrar entre $0 \leq y \leq \sqrt{ 2 }$ y duplicar.

Ahora, veamos como varía $x$: básicamente, se encuentra entre las dos parábolas, siendo $4 - y^{2}$ el techo y $y^{2}$ el piso: $y^{2} \leq x \leq 4 - y^{2}$.

Entonces, el área de $D$ se corresponde con la siguiente integral:
$$
2 \cdot \int_{0}^{\sqrt{ 2 }} \int_{y^{2}}^{4 - y^{2}} 1 dx dy
$$

Calculamos la integral interior:
$$
\begin{aligned}
\int_{y^{2}}^{4 - y^{2}} 1 dx &= x |_{y^{2}}^{4 - y^{2}} \\
&= (4 - y^{2}) - (y^{2}) \\
&= 4 - 2y^{2}
\end{aligned}
$$

Proseguimos con la integral exterior:
$$
\begin{aligned}
2 \cdot \int_{0}^{\sqrt{ 2 }} \int_{y^{2}}^{4 - y^{2}} 1 dx dy &= 2 \cdot \int_{0}^{\sqrt{ 2 }} 4 - 2y^{2} dy \\
&= 2 \cdot \left( 4 \cdot \int_{0}^{\sqrt{ 2 }} 1 dy - 2 \cdot \int_{0}^{\sqrt{ 2 }} y^{2} dy \right) \\
&= 4 \cdot \left( 2 \cdot (y |_{0}^{\sqrt{ 2 }}) - \left( \frac{y^{3}}{3} |_{0}^{\sqrt{ 2 }} \right) \right) \\
&= 4 \cdot \left( 2\sqrt{ 2 } - \frac{2\sqrt{ 2 }}{3} \right) \\
&= 4 \cdot \frac{4\sqrt{ 2 }}{3} \\
&= \frac{16\sqrt{ 2 }}{3}
\end{aligned}
$$

En conclusión:
$$
A(D) = 2 \cdot \int_{0}^{\sqrt{ 2 }} \int_{y^{2}}^{4 - y^{2}} 1 dx dy = \frac{16\sqrt{ 2 }}{3}
$$

---
## Ejercicio 7
Consideremos la desigualdad que define a $D$:
$$
0 \leq z \leq \frac{x^{2}}{a^{2}} + \frac{y^{2}}{b^{2}} \leq 1
$$

En este caso, conviene trabajar con coordenadas cilíndricas, considerando $\left( \frac{x}{a} \right)^{2}$ e $\left( \frac{y}{b} \right)^{2}$:
$$
\begin{aligned}
x &= a \rho \cos(\theta) \\
y &= b \rho \sin(\theta) \\
z &= z
\end{aligned}
$$
Ahora, desarrollamos las desigualdades considerando las nuevas variables:
$$
\begin{aligned}
0 \leq z \leq \frac{a^{2} \rho^{2} \cos^{2}(\theta)}{a^{2}} + \frac{b^{2} \rho^{2} \sin^{2}(\theta)}{b^{2}} \leq 1 &\implies 0 \leq z \leq \rho^{2} \cos^{2}(\theta) + \rho^{2} \sin^{2}(\theta) \leq 1 \\
&\implies 0 \leq z \leq \rho^{2} \leq 1
\end{aligned}
$$
De esta forma:
$$
0 \leq z \leq \rho^{2}, 0 \leq \rho \leq 1, 0 \leq \theta \leq 2\pi
$$

Entonces, el volumen a calcular es el siguiente (también multiplicamos por el determinante de la Jacobiana):
$$
\int_{0}^{2\pi} \int_{0}^{1} \int_{0}^{\rho^{2}} ab\rho dz d\rho d\theta
$$

Calculamos la primer integral:
$$
\int_{0}^{\rho^{2}} ab\rho dz = ab\rho \cdot \int_{0}^{\rho^{2}} 1 dz = ab\rho \cdot z |_{0}^{\rho^{2}} = ab\rho^{3}
$$

Calculamos la segunda integral:
$$
\int_{0}^{1} \int_{0}^{\rho^{2}} ab\rho dz d\rho = \int_{0}^{1} ab\rho^{3} d\rho = ab \cdot \frac{\rho^{4}}{4} |_{0}^{1} = \frac{ab}{4}
$$

Calculamos la tercer integral:
$$
\int_{0}^{2\pi} \int_{0}^{1} \int_{0}^{\rho^{2}} ab\rho dz d\rho d\theta = \int_{0}^{2\pi} \frac{ab}{4} d\theta = \frac{ab}{4} \cdot \int_{0}^{2\pi} 1 d\theta = \frac{ab}{4} \cdot \theta |_{0}^{2\pi} = \frac{ab\pi}{2}
$$

En conclusión:
$$
V(D) = \int_{0}^{2\pi} \int_{0}^{1} \int_{0}^{\rho^{2}} \rho dz d\rho d\theta = \frac{ab\pi}{2}
$$

### Ejercicio b
Consideremos la desigualdad que define a $D$:
$$
\sqrt{ x^{2} + y^{2} } \leq z \leq 1
$$

En este caso, conviene trabajar con coordenadas cilíndricas:
$$
\begin{aligned}
x &= \rho \cos(\theta) \\
y &= \rho \sin(\theta) \\
z &= z
\end{aligned}
$$
Ahora, desarrollamos las desigualdades considerando las nuevas variables:
$$
\sqrt{ \rho^{2} \cos^{2}(\theta) + \rho^{2} \sin^{2}(\theta) } \leq z \leq 1 \implies \sqrt{ \rho^{2} } \leq z \leq 1 \implies \rho \leq z \leq 1
$$
De esta forma:
$$
\rho \leq z \leq 1, 0 \leq \rho \leq 1, 0 \leq \theta \leq 2\pi
$$

Entonces, el volumen a calcular es el siguiente (también multiplicamos por el determinante de la Jacobiana):
$$
\int_{0}^{2\pi} \int_{0}^{1} \int_{\rho}^{1} \rho dz d\rho d\theta
$$

Calculamos la primer integral:
$$
\int_{\rho}^{1} \rho dz = \rho \cdot \int_{\rho}^{1} 1 dz = \rho \cdot z |_{\rho}^{1} = \rho (1 - \rho) = \rho - \rho^{2}
$$

Calculamos la segunda integral:
$$
\int_{0}^{1} \int_{\rho}^{1} \rho dz d\rho = \int_{0}^{1} \rho - \rho^{2} d\rho = \int_{0}^{1} \rho d\rho - \int_{0}^{1} \rho^{2} d\rho = \left( \frac{\rho^{2}}{2} |_{0}^{1} \right) - \left( \frac{\rho^{3}}{3} |_{0}^{1} \right) = \frac{1}{2} - \frac{1}{3} = \frac{1}{6}
$$

Calculamos la tercer integral:
$$
\int_{0}^{2\pi} \int_{0}^{1} \int_{\rho}^{1} \rho dz d\rho d\theta = \int_{0}^{2\pi} \frac{1}{6} d\theta = \frac{1}{6} \cdot \int_{0}^{2\pi} 1 d\theta = \frac{1}{6} \cdot \theta |_{0}^{2\pi} = \frac{1}{6} \cdot 2\pi = \frac{\pi}{3}
$$

En conclusión:
$$
V(D) = \int_{0}^{2\pi} \int_{0}^{1} \int_{\rho}^{1} \rho dz d\rho d\theta = \frac{\pi}{3}
$$

### Ejercicio c
Consideremos la desigualdad que define a $D$:
$$
\sqrt{ x^{2} + y^{2} } \leq z \leq 1
$$

En este caso, conviene trabajar con coordenadas cilíndricas:
$$
\begin{aligned}
x &= \rho \cos(\theta) \\
y &= \rho \sin(\theta) \\
z &= z
\end{aligned}
$$
Ahora, desarrollamos las desigualdades considerando las nuevas variables:
$$
\sqrt{ \rho^{2} \cos^{2}(\theta) + \rho^{2} \sin^{2}(\theta) } \leq z \leq 1 \implies \sqrt{ \rho^{2} } \leq z \leq 1 \implies \rho \leq z \leq 1
$$
De esta forma:
$$
\rho \leq z \leq 1, 0 \leq \rho \leq 1, 0 \leq \theta \leq 2\pi
$$

Entonces, el volumen a calcular es el siguiente (también multiplicamos por el determinante de la Jacobiana):
$$
\int_{0}^{2\pi} \int_{0}^{1} \int_{\rho}^{1} \rho dz d\rho d\theta
$$

Calculamos la primer integral:
$$
\int_{\rho}^{1} \rho dz = \rho \cdot \int_{\rho}^{1} 1 dz = \rho \cdot z |_{\rho}^{1} = \rho (1 - \rho) = \rho - \rho^{2}
$$

Calculamos la segunda integral:
$$
\int_{0}^{1} \int_{\rho}^{1} \rho dz d\rho = \int_{0}^{1} \rho - \rho^{2} d\rho = \int_{0}^{1} \rho d\rho - \int_{0}^{1} \rho^{2} d\rho = \left( \frac{\rho^{2}}{2} |_{0}^{1} \right) - \left( \frac{\rho^{3}}{3} |_{0}^{1} \right) = \frac{1}{2} - \frac{1}{3} = \frac{1}{6}
$$

Calculamos la tercer integral:
$$
\int_{0}^{2\pi} \int_{0}^{1} \int_{\rho}^{1} \rho dz d\rho d\theta = \int_{0}^{2\pi} \frac{1}{6} d\theta = \frac{1}{6} \cdot \int_{0}^{2\pi} 1 d\theta = \frac{1}{6} \cdot \theta |_{0}^{2\pi} = \frac{1}{6} \cdot 2\pi = \frac{\pi}{3}
$$

En conclusión:
$$
V(D) = \int_{0}^{2\pi} \int_{0}^{1} \int_{\rho}^{1} \rho dz d\rho d\theta = \frac{\pi}{3}
$$

### Ejercicio d
Consideremos las equivalencias que definen a $D$ (delimitan al conjunto):
$$
z = x^{2}, z = 4 - x^{2} - y^{2}
$$

En este caso, conviene trabajar con coordenadas cilíndricas:
$$
\begin{aligned}
x &= \rho \cos(\theta) \\
y &= \rho \sin(\theta) \\
z &= z
\end{aligned}
$$
Ahora, desarrollamos las desigualdades considerando las nuevas variables:
$$
z = x^{2} \implies z = \rho^{2} \cos^{2}(\theta)
$$
$$
z = 4 - x^{2} - y^{2} \implies z = 4 - \rho^{2} \cos^{2}(\theta) - \rho^{2} \sin^{2}(\theta)
$$
De esta forma:
$$
\rho \leq z \leq 1, 0 \leq \rho \leq 1, 0 \leq \theta \leq 2\pi
$$

Entonces, el volumen a calcular es el siguiente (también multiplicamos por el determinante de la Jacobiana):
$$
\int_{0}^{2\pi} \int_{0}^{1} \int_{\rho}^{1} \rho dz d\rho d\theta
$$

Calculamos la primer integral:
$$
\int_{\rho}^{1} \rho dz = \rho \cdot \int_{\rho}^{1} 1 dz = \rho \cdot z |_{\rho}^{1} = \rho (1 - \rho) = \rho - \rho^{2}
$$

Calculamos la segunda integral:
$$
\int_{0}^{1} \int_{\rho}^{1} \rho dz d\rho = \int_{0}^{1} \rho - \rho^{2} d\rho = \int_{0}^{1} \rho d\rho - \int_{0}^{1} \rho^{2} d\rho = \left( \frac{\rho^{2}}{2} |_{0}^{1} \right) - \left( \frac{\rho^{3}}{3} |_{0}^{1} \right) = \frac{1}{2} - \frac{1}{3} = \frac{1}{6}
$$

Calculamos la tercer integral:
$$
\int_{0}^{2\pi} \int_{0}^{1} \int_{\rho}^{1} \rho dz d\rho d\theta = \int_{0}^{2\pi} \frac{1}{6} d\theta = \frac{1}{6} \cdot \int_{0}^{2\pi} 1 d\theta = \frac{1}{6} \cdot \theta |_{0}^{2\pi} = \frac{1}{6} \cdot 2\pi = \frac{\pi}{3}
$$

En conclusión:
$$
V(D) = \int_{0}^{2\pi} \int_{0}^{1} \int_{\rho}^{1} \rho dz d\rho d\theta = \frac{\pi}{3}
$$




---
## Ejercicio 8
### Parte b
De las desigualdades planteadas, tomamos lo siguiente:
$$
z \geq 0 \land z \leq 6 - x - y \implies 0 \leq z \leq 6 - x - y
$$
$$
y \geq 0 \land y \leq x \land y \leq 2 - x \implies 0 \leq z \leq 6 - x - y
$$



---
## Ejercicio 9
Recordemos como son las coordenadas cilíndricas:
$$
\begin{aligned}
x &= \rho \cos(\theta) \\
y &= \rho \sin(\theta) \\
z &= z
\end{aligned}
$$

Entonces, veamos como cambian las condiciones impuestas:
$$
z \leq 0
$$
$$
x^{2} + y^{2} \leq 4 \implies \rho^{2} \leq 4 \implies \rho \leq 2
$$
$$
x^{2} + y^{2} \geq z^{2} \implies \rho^{2} \geq z^{2} \implies \rho \geq |z|
$$
$$
x^{2} + y^{2} + z^{2} \leq 16 \implies \rho^{2} + z^{2} \leq 16 \implies z^{2} \leq 16 - \rho^{2} \implies z \leq \sqrt{ 16 - \rho^{2} }
$$





