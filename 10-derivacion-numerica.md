---
titulo: "Derivación numérica"
curso: "Análisis numérico"
posicion: "Capítulo 10 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Derivación numérica

*Para derivar en la máquina se toma un paso h muy pequeño y se divide una resta. Con h igual a 10⁻⁸ salen ocho cifras; con h igual a 10⁻¹⁶, mucho más pequeño, la derivada de Φ da cero. Este capítulo deduce las fórmulas de diferencias, mide sus dos errores y encuentra el paso que los equilibra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html.

El material de Matemática está en proceso de curado: puede tener errores.

La definición de derivada parece un programa: toma $h$ pequeño y calcula $\dfrac{f(x+h)-f(x)}{h}$. Cuanto más pequeño $h$, mejor. Pruébalo con $\Phi$, la probabilidad normal acumulada, en $x=0{,}5$, donde la derivada exacta es la densidad $\varphi(0{,}5)=0{,}352065\ldots$ En doble precisión (*double precision*), con `scipy.special.ndtr`:

| $h$ | cociente calculado |
|---|---|
| $10^{-1}$ | $0{,}342844$ |
| $10^{-8}$ | $0{,}35206532$ |
| $10^{-15}$ | $0{,}333067$ |
| $10^{-16}$ | $0$ |

Con $h=10^{-8}$ hay ocho cifras buenas. Con $h=10^{-15}$, apenas una. Con $h=10^{-16}$, la derivada de una curva que sube con pendiente $0{,}35$ **es cero**. El límite de la definición existe; la máquina no lo puede tomar.

*Diagrama: **Muy de cerca, la curva es una escalera.** La función exacta (trazo grueso) frente a los valores que guarda la máquina (círculos) en una ventana de ancho $4\cdot10^{-15}$. Varios $x$ vecinos comparten el mismo $\Phi(x)$: su diferencia es cero.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-1))

Los números de máquina tienen huecos ([cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)). Cerca de $0{,}69$, el valor de $\Phi(0{,}5)$, los huecos miden $1{,}1\cdot10^{-16}$. Si $h$ es tan pequeño que $\Phi$ sube menos que eso, la resta da cero; si sube unas pocas veces eso, la resta solo puede dar múltiplos enteros del hueco, y dividir por $h$ agranda ese error de escalón. Este capítulo construye las fórmulas, mide cuánto se equivocan cuando $h$ es grande y cuando es pequeño, y elige el paso. Los colores y las formas son los de todo el curso ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)).

**Observación 10.1** (El hilo). Antes, $\Phi$ se calculó con su serie ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)), se invirtió con Newton ([cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)), se leyó en una tabla ([cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)) y se suavizó con un spline ([cap. 7](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html)). Aquí se **deriva**, y la respuesta se conoce: $\Phi'=\varphi$. En el [cap. 11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html) se recorre el camino contrario.

## Derivar el polinomio interpolante: fórmulas hacia adelante, hacia atrás y centradas

> **Imagínalo así.** El velocímetro que no tienes. Con el cuentakilómetros en dos momentos calculas la velocidad media entre ellos. Puedes mirar el minuto siguiente, el anterior, o uno a cada lado del instante que te interesa. Son tres preguntas distintas que aspiran a la misma respuesta.

Si de $f$ solo conoces algunos valores, o cada valor cuesta una ejecución de un programa, una idea sencilla es sustituir $f$ por el polinomio que interpola esos valores ([cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)) y derivar el polinomio. Con nodos $x_0,\dots,x_n$ y la base de Lagrange $L_j$,

$$
f'(x)\approx p_n'(x)=\sum_{j=0}^nf(x_j)\,L_j'(x).\tag{10.1}
$$

Los números $L_j'(x)$ no dependen de $f$: son los **pesos** de la fórmula.

**Definición 10.2** (fórmulas de diferencias). Sea $h>0$, el **paso** (*step size*). La **diferencia hacia adelante** (*forward difference*), la **diferencia hacia atrás** (*backward difference*) y la **diferencia centrada** (*central difference*) de $f$ en $x$ son

$$
\begin{aligned}
D_+f(x)&=\frac{f(x+h)-f(x)}h,\\
D_-f(x)&=\frac{f(x)-f(x-h)}h,\\
D_0f(x)&=\frac{f(x+h)-f(x-h)}{2h}.
\end{aligned}
$$

El conjunto de puntos que usa una fórmula es su **plantilla** (*stencil*).

**Proposición 10.3** (las tres salen de interpolar). $D_+f(x)$ y $D_-f(x)$ son la derivada de la recta que interpola a $f$ en $x, x+h$ y en $x-h, x$. $D_0f(x)$ es la derivada en $x$ de la parábola que interpola en $x-h$, $x$, $x+h$.

**Demostración · [Proposición 10.3](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-deriva).** La recta por dos puntos tiene como derivada constante la pendiente de la cuerda, que es $D_+$ o $D_-$. Para la parábola, pon $s=t-x$; la que toma los valores $f_-, f_0, f_+$ en $s=-h,0,h$ es

$$
p(s)=f_0+\frac{f_+-f_-}{2h}\,s+\frac{f_+-2f_0+f_-}{2h^2}\,s^2,
$$

como se comprueba sustituyendo los tres valores de $s$. Su derivada en $s=0$ es el coeficiente de $s$: $D_0f(x)$. El valor central $f_0$ tiene peso cero.

∎

*Diagrama: **Plantillas y pesos.** Cada fila es una fórmula: qué puntos usa y por cuánto multiplica cada valor. Las dos últimas aparecen más abajo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-2))

*Diagrama: **La fórmula centrada es la tangente de una parábola.** La parábola por tres puntos (verde) tiene en el centro una tangente (guiones) paralela a la secante de los extremos (guiones largos).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-3))

**Ejemplo 10.4** (derivar la tabla de Φ). Con la tabla de este curso, $\Phi(0)=0{,}5000$, $\Phi(0{,}5)=0{,}6915$, $\Phi(1)=0{,}8413$ y $h=0{,}5$, en $x=0{,}5$:

$$
\begin{aligned}
D_+&=\frac{0{,}8413-0{,}6915}{0{,}5}=0{,}2996,\\
D_-&=\frac{0{,}6915-0{,}5000}{0{,}5}=0{,}3830,\\
D_0&=\frac{0{,}8413-0{,}5000}{1}=0{,}3413.
\end{aligned}
$$

La derivada verdadera es $0{,}3521$. Las dos de un lado se equivocan en sentidos opuestos, y la centrada, que es su promedio, queda mucho más cerca.

En los extremos de una tabla no hay puntos a ambos lados. Entonces se usan tres puntos hacia el mismo lado:

$$
D_{3}f(x)=\frac{-3f(x)+4f(x+h)-f(x+2h)}{2h}.\tag{10.2}
$$

Es la derivada en $x$ de la parábola por $x$, $x+h$ y $x+2h$ (ejercicio 2). Con la tabla, en $x=0$ da $0{,}4247$, contra $\varphi(0)=0{,}3989$. La misma receta produce fórmulas con más puntos, nodos desiguales o derivadas más altas; con paso constante, el álgebra de esos pesos está en el [cap. 12](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html).

## El error de truncamiento de cada fórmula

Primero, sin redondeo (*round-off*): aritmética exacta y $h>0$. Lo que separa a la fórmula de la derivada es el **error de truncamiento** (*truncation error*), el precio de cambiar un límite por un cociente. Se dice que la fórmula es **de orden** $p$ si ese error es $O(h^p)$ ([cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html)): al dividir $h$ por 10, el error se divide por $10^p$, aproximadamente.

Antes de leer el teorema, **apuesta**. El laboratorio tiene nueve fórmulas, incluidas dos de segunda derivada y alguna con trampa.

> **Laboratorio interactivo: Predice el orden: apuesta el orden del error de cada fórmula de una lista y compruébalo con la razón de errores al partir h a la mitad**
>
> Elige una fórmula y una función, y pulsa tu apuesta. Aparecen los errores con $h=0{,}2$; $0{,}1$; $0{,}05$ y $0{,}025$ y el cociente entre filas. No te fíes del aspecto: cuenta los puntos, pero mira también **dónde** están.
>
> ¿Cuál es el orden p del error, es decir, el error se comporta como h elevado a p? Apuesta:
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-lab-1

Un solo teorema cubre las fórmulas de primera derivada.

**Teorema 10.5** (error de la derivada en un nodo). Sea $f$ con $n+1$ derivadas en un intervalo que contiene a los nodos distintos $x_0,\dots,x_n$, y sea $p_n$ su interpolante. Para cada nodo $x_i$ existe un $\xi$ en el intervalo tal que

$$
f'(x_i)-p_n'(x_i)=\frac{f^{(n+1)}(\xi)}{(n+1)!}\prod_{j\ne i}(x_i-x_j).
$$

**Demostración · [Teorema 10.5](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-errorgen).** *Idea:* como en el error de interpolación ([cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)), se fabrica una función con muchos ceros; aquí uno de ellos es un cero de la derivada.

Sea $\omega(t)=\prod_{j}(t-x_j)$. Como $x_i$ es una raíz simple, $\omega'(x_i)=\prod_{j\ne i}(x_i-x_j)\neq0$. Define

$$
g(t)=f(t)-p_n(t)-K\,\omega(t),\qquad K=\frac{f'(x_i)-p_n'(x_i)}{\omega'(x_i)}.
$$

$g$ se anula en los $n+1$ nodos, y la elección de $K$ hace además $g'(x_i)=0$. Por Rolle, $g'$ tiene un cero **estrictamente** entre cada par de nodos consecutivos: son $n$ ceros, ninguno igual a un nodo. Con $x_i$ suman $n+1$ ceros distintos de $g'$. Aplicando Rolle $n$ veces más, $g^{(n+1)}$ tiene un cero $\xi$. Como $p_n^{(n+1)}=0$ y $\omega^{(n+1)}=(n+1)!$, queda $f^{(n+1)}(\xi)=K\,(n+1)!$.

∎

*Diagrama: **La cascada de Rolle** con tres nodos: $g'$ gana un cero en el nodo donde se deriva.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-4))

**Corolario 10.6** (los errores de las fórmulas). Con las derivadas que aparecen continuas, para algún $\xi$ entre los puntos de la plantilla:

$$
\begin{aligned}
D_+f(x)&=f'(x)+\tfrac h2\,f''(\xi),\\
D_-f(x)&=f'(x)-\tfrac h2\,f''(\xi),\\
D_0f(x)&=f'(x)+\tfrac{h^2}{6}\,f'''(\xi),\\
D_3f(x)&=f'(x)-\tfrac{h^2}{3}\,f'''(\xi).
\end{aligned}
$$

**Demostración · [Corolario 10.6](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-errores).** Basta calcular $\prod_{j\ne i}(x_i-x_j)$ en [Teorema 10.5](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-errorgen). En $D_+$ el otro nodo es $x+h$: el producto es $-h$, así que $f'-D_+=-\frac h2f''(\xi)$. En $D_-$ es $+h$. En $D_0$ los otros son $x\mp h$: $(h)(-h)=-h^2$, y $f'-D_0=-\frac{h^2}6f'''(\xi)$. En $D_3$ son $x+h$ y $x+2h$: $(-h)(-2h)=2h^2$, y $f'-D_3=\frac{h^2}{3}f'''(\xi)$.

∎

La centrada gana un orden porque sus errores de un lado y del otro se compensan. Con $f$ cinco veces derivable, la misma cuenta con los nodos $x\pm h$, $x\pm 2h$ (el producto es $4h^4$) da la **fórmula de cinco puntos**, de orden 4:

$$
\begin{aligned}
12h\,D_5f(x)&=f(x-2h)-8f(x-h)\\
&\quad+8f(x+h)-f(x+2h),\\
D_5f(x)&=f'(x)-\frac{h^4}{30}f^{(5)}(\xi).
\end{aligned}\tag{10.3}
$$

*Diagrama: **El orden es la pendiente.** En ejes logarítmicos ([cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html)) el error de $e^x$ en $1$ es una recta cuya inclinación dice $p$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-5))

Ahora mira las mismas fórmulas como rectas sobre la curva.

> **Laboratorio interactivo: Tres secantes: elige la fórmula hacia adelante, hacia atrás o centrada y mira la recta que usa cada una sobre la curva frente a la tangente verdadera**
>
> Empieza con $\Phi$, $x=0{,}5$ y $h=0{,}5$. Cambia de fórmula, arrastra $x$ y achica $h$. Prueba $x^3-x$ y $1/(1+25x^2)$: ¿puede una fórmula de un lado ganarle a la centrada en algún punto particular?
>
> Arrastra sobre la gráfica para mover x.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-lab-2

## El dilema del paso h: si es grande trunca, si es pequeño redondea

Ahora entra la máquina. Cada valor de $f$ llega con un error: $\hat f(y)=f(y)+e(y)$, con $\lvert e(y)\rvert\le\varepsilon_f$. Para una función bien programada, $\varepsilon_f\approx u\,\lvert f(x)\rvert$, con $u=2^{-53}\approx1{,}1\cdot10^{-16}$ la unidad de redondeo ([cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)).

**Teorema 10.7** (el error total). Supón $h$ exacto, el cociente sin redondeo propio y $\lvert f''\rvert\le M_2$, $\lvert f'''\rvert\le M_3$ cerca de $x$. Entonces

$$
\begin{aligned}
\lvert D_+\hat f(x)-f'(x)\rvert&\le\frac{M_2}{2}h+\frac{2\varepsilon_f}{h},\\
\lvert D_0\hat f(x)-f'(x)\rvert&\le\frac{M_3}{6}h^2+\frac{\varepsilon_f}{h}.
\end{aligned}
$$

**Demostración · [Teorema 10.7](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-redondeo).** Separa: $D_+\hat f-f'=(D_+f-f')+D_+e$. El primer sumando es el truncamiento, acotado por [Corolario 10.6](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-errores). El segundo es $\dfrac{e(x+h)-e(x)}h$, de valor absoluto a lo sumo $2\varepsilon_f/h$. Para $D_0$ el numerador sigue acotado por $2\varepsilon_f$, pero se divide por $2h$.

∎

Los dos sumandos tiran en sentidos contrarios: el truncamiento baja con $h$ y el redondeo **sube** con $1/h$. La resta de dos números próximos no crea error (es exacta por [Sterbenz](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)): lo que hace es dejar solo el que ya traían $\hat f(x+h)$ y $\hat f(x)$, y ese resto se divide por un número diminuto. Es la [cancelación catastrófica](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html) (*catastrophic cancellation*).

*Diagrama: **Por qué el redondeo crece.** La misma incertidumbre en los datos pesa poco si están lejos y muchísimo si están juntos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-6))

Hay otro detalle: la máquina no suma $h$ exactamente. El paso que de verdad se da es $(x+h)-x$, y con $x=0{,}5$ y $h=10^{-16}$ vale $1{,}11\cdot10^{-16}$. Un truco habitual es calcular ese $\tilde h=(x+h)-x$ y dividir por él (ejercicio 4). Arregla el divisor, no el ruido de $f$.

En el laboratorio mueve $h$ por quince órdenes de magnitud.

> **Laboratorio interactivo: La curva en V: mueve h de 10⁻¹ a 10⁻¹⁶ y mira el error total de la diferencia hacia adelante y de la centrada**
>
> Empieza con $h=10^{-5}$: la centrada se equivoca en $1{,}71\cdot10^{-13}$. Baja $h$ y sube $h$. Busca el fondo de cada curva y mira qué tan irregular es el lado izquierdo. Cambia a «Φ en x = 1»: el fondo de la centrada se mueve.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-lab-3

## El paso óptimo y la curva en V del error

La forma de V se entiende con las cotas: una recta de pendiente positiva (truncamiento) más otra de pendiente $-1$ (redondeo).

**Teorema 10.8** (el paso que minimiza la cota). Sean $a,b>0$ y $p\ge1$, y $E(h)=a\,h^p+b/h$. $E$ tiene un único mínimo en $h>0$:

$$
h^*=\Bigl(\frac{b}{p\,a}\Bigr)^{1/(p+1)},\qquad E(h^*)=\Bigl(1+\frac1p\Bigr)\frac{b}{h^*}.
$$

**Demostración · [Teorema 10.8](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-optimo).** $E'(h)=p\,a\,h^{p-1}-b/h^2$ se anula solo cuando $h^{p+1}=b/(pa)$; antes es negativa y después positiva, de modo que es el mínimo. Allí $a\,h^{*p}=b/(p\,h^*)$, y al sumar $b/h^*$ sale el valor.

∎

**Corolario 10.9** (pasos óptimos). Para la adelantada, con $a=M_2/2$, $b=2\varepsilon_f$; para la centrada, con $a=M_3/6$, $b=\varepsilon_f$:

$$
\begin{aligned}
h^*_+&=2\sqrt{\varepsilon_f/M_2},&E^*_+&=2\sqrt{M_2\,\varepsilon_f};\\
h^*_0&=\bigl(3\varepsilon_f/M_3\bigr)^{1/3},&E^*_0&=\tfrac32\,\varepsilon_f/h^*_0.
\end{aligned}
$$

**Demostración · [Corolario 10.9](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-pasos).** Se sustituyen $a$, $b$ y $p$ ($1$ y $2$) en [Teorema 10.8](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-optimo).

∎

Con $\varepsilon_f\approx u\lvert f\rvert$, la adelantada usa $h^*\approx2\sqrt{u\lvert f/f''\rvert}$, del orden de $\sqrt\varepsilon\approx1{,}5\cdot10^{-8}$, con $\varepsilon=2^{-52}$; la centrada, del orden de $\sqrt[3]\varepsilon\approx6\cdot10^{-6}$. Los mejores errores son del orden de $\varepsilon^{1/2}$ y $\varepsilon^{2/3}$: la adelantada no puede dar mucho más de la **mitad** de las cifras de la máquina; la centrada, unas dos terceras partes.

**Ejemplo 10.10** (la cuenta para Φ en 0,5). Aquí $\Phi=0{,}6915$, $M_2\approx\lvert\Phi''(0{,}5)\rvert=0{,}176$, $M_3\approx0{,}264$ y $\varepsilon_f\approx7{,}7\cdot10^{-17}$. La adelantada tiene $h^*\approx4{,}2\cdot10^{-8}$ y cota $7{,}4\cdot10^{-9}$; la centrada, $h^*\approx9{,}6\cdot10^{-6}$ y cota $1{,}2\cdot10^{-11}$. Lo observado con las potencias de 10:

| $h$ | adelante | centrada |
|---|---|---|
| $10^{-1}$ | $9{,}2\cdot10^{-3}$ | $4{,}4\cdot10^{-4}$ |
| $10^{-5}$ | $8{,}8\cdot10^{-7}$ | $1{,}7\cdot10^{-13}$ |
| $10^{-8}$ | $5{,}4\cdot10^{-9}$ | $5{,}4\cdot10^{-9}$ |
| $10^{-12}$ | $1{,}4\cdot10^{-5}$ | $1{,}4\cdot10^{-5}$ |
| $10^{-15}$ | $1{,}9\cdot10^{-2}$ | $1{,}9\cdot10^{-2}$ |

*Diagrama: **Anatomía de la V** para $\Phi$ en $0{,}5$: dos rectas y su suma. La cota de la centrada toca fondo más abajo y con un $h$ más grande.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-7))

La cota no es el error. El redondeo de cada valor es como tirar un dado: puede ayudar. En una malla fina de $h$ aparece algún paso «con suerte» (en una malla de 200 pasos por década entre $10^{-9}$ y $10^{-7}$, la adelantada llega a $1{,}1\cdot10^{-10}$ cerca de $h=1{,}9\cdot10^{-8}$, muy por debajo de la cota), y su vecino puede ser cien veces peor. No se elige $h$ buscando esa suerte: en un problema real no conoces la respuesta.

Dos advertencias. Las fórmulas suponen $x$ de tamaño cercano a 1; si $x$ es grande, escala el paso, por ejemplo $h=\sqrt[3]\varepsilon\,\max(\lvert x\rvert,1)$. Y si $f$ tiene **ruido** (datos medidos, una simulación, una tabla de 4 decimales), $\varepsilon_f$ es ese ruido y $h^*$ crece mucho: con la tabla de $\Phi$, $\varepsilon_f=5\cdot10^{-5}$ y el paso óptimo de la centrada es $\approx0{,}08$.

*Diagrama: **Qué fórmula y qué paso.** El paso complejo (*complex step*) se ve en la última sección.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-8))

### Práctica (en la terminal): La curva en V en Python: derivar Φ con h = 10⁻ᵏ

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), con el entorno activado.

```
# Windows
cd $HOME\numerico
.venv\Scripts\activate

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `derivar.py`.

```
import sys
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import ndtr

sys.stdout.reconfigure(encoding="utf-8")

x = 0.5
exacta = np.exp(-x * x / 2) / np.sqrt(2 * np.pi)   # la densidad normal
eps = np.finfo(float).eps
hs, adelante, centrada = [], [], []

print(" h        error adelante   error centrada")
for k in range(1, 16):
    h = 10.0 ** -k
    da = (ndtr(x + h) - ndtr(x)) / h
    dc = (ndtr(x + h) - ndtr(x - h)) / (2 * h)
    hs.append(h)
    adelante.append(abs(da - exacta))
    centrada.append(abs(dc - exacta))
    print(f"1e-{k:02d}   {adelante[-1]:14.2e}   {centrada[-1]:14.2e}")

print("raíz de épsilon:", f"{eps ** 0.5:.2e}")
print("raíz cúbica de épsilon:", f"{eps ** (1 / 3):.2e}")
complejo = ndtr(x + 1e-20j).imag / 1e-20
print("paso complejo, h = 1e-20:", f"{abs(complejo - exacta):.2e}")

plt.loglog(hs, adelante, "o--", label="adelante")
plt.loglog(hs, centrada, "s-", label="centrada")
plt.axvline(eps ** 0.5, color="gray", linestyle=":")
plt.axvline(eps ** (1 / 3), color="gray", linestyle=":")
plt.gca().invert_xaxis()
plt.xlabel("h")
plt.ylabel("error")
plt.legend()
plt.savefig("derivar.png", dpi=120)
plt.show()
```

2. Ejecútalo con `python derivar.py`.

**Qué observar:** la columna de la adelantada toca fondo en $h=10^{-8}$ ($5{,}4\cdot10^{-9}$), junto a $\sqrt\varepsilon=1{,}5\cdot10^{-8}$; la centrada, en $h=10^{-5}$ ($1{,}7\cdot10^{-13}$), junto a $\sqrt[3]\varepsilon=6{,}1\cdot10^{-6}$. Después, los dos errores suben. La última línea, del orden de $10^{-17}$, se explica al final del capítulo. Las cifras pequeñas pueden variar con la versión de SciPy.

## Richardson aplicado a la derivada

Si el error tuviera forma conocida, se podría restar. La tiene.

**Teorema 10.11** (desarrollo del error centrado). Si $f$ tiene $2m+3$ derivadas continuas cerca de $x$, entonces

$$
D_0(h)=f'(x)+\sum_{k=1}^{m}\frac{f^{(2k+1)}(x)}{(2k+1)!}\,h^{2k}+O\bigl(h^{2m+2}\bigr).
$$

**Demostración · [Teorema 10.11](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-desarrollo).** Por [Taylor](https://aaramirez.github.io/mate-calculo/07-taylor.html),

$$
f(x\pm h)=\sum_{j=0}^{2m+2}\frac{f^{(j)}(x)}{j!}(\pm h)^j+O\bigl(h^{2m+3}\bigr).
$$

Al restar se cancelan las potencias pares y las impares se duplican. Dividiendo por $2h$ queda la suma, y el resto pasa a ser $O(h^{2m+2})$.

∎

Solo hay potencias **pares**. Para $m\ge2$, $D_0(h)=f'+a_2h^2+a_4h^4+\dots$ y $D_0(h/2)=f'+a_2h^2/4+a_4h^4/16+\dots$ Cuatro veces la segunda menos la primera elimina $a_2$:

$$
R(h)=\frac{4D_0(h/2)-D_0(h)}{3}=f'(x)-\frac{a_4}{4}h^4+\dots\tag{10.4}
$$

Es **extrapolación de Richardson** (*Richardson extrapolation*, [cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html)): Lewis Fry Richardson usó diferencias centradas y sus errores en $h^2$ en 1911, y con J. Arthur Gaunt desarrolló la idea en 1927. Escrita en los puntos, $R(h)$ es exactamente la fórmula de cinco puntos [(10.3)](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#eq:an10-cinco) con paso $h/2$.

Se puede repetir. Con $T_{k,0}=D_0(h/2^k)$ se llena una tabla triangular:

$$
T_{k,j}=\frac{4^j\,T_{k,j-1}-T_{k-1,j-1}}{4^j-1}.\tag{10.5}
$$

**Teorema 10.12** (cada columna gana dos órdenes). Bajo las hipótesis de [Teorema 10.11](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-desarrollo), con $j\le m$, $T_{k,j}=f'(x)+O\bigl(h_k^{2j+2}\bigr)$, donde $h_k=h/2^k$.

**Demostración · [Teorema 10.12](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-columnas).** Por inducción se prueba algo más: $T_{k,j}=f'+\sum_{i>j}^{m}c_{j,i}h_k^{2i}+O(h_k^{2m+2})$, con $c_{j,i}$ independientes de $k$. Para $j=0$ es el teorema anterior. Supón la fórmula para $j-1$. Como $h_{k-1}=2h_k$, el término $i$ de $T_{k-1,j-1}$ es $c_{j-1,i}4^ih_k^{2i}$, y en [(10.5)](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#eq:an10-tabla) queda

$$
c_{j-1,i}\,\frac{4^j-4^i}{4^j-1}\,h_k^{2i}.
$$

Es cero para $i=j$; los demás forman los $c_{j,i}$. La constante $f'$ sale intacta porque los pesos suman 1.

∎

**Ejemplo 10.13** (eˣ en 1). Con $h=0{,}4$ y $0{,}2$: $D_0=2{,}791351$ y $2{,}736440$, con errores $0{,}073$ y $0{,}018$. La combinación $\frac{4(2{,}736440)-2{,}791351}{3}=2{,}718136$ tiene error $1{,}5\cdot10^{-4}$: cien veces menor, sin evaluar en ningún punto nuevo.

*Diagrama: **La receta de la tabla.** Cada casilla nueva combina dos de la columna anterior, la de su fila y la de arriba.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-9))

> **Laboratorio interactivo: Richardson en una tabla: mira cómo cada columna gana dos órdenes de precisión**
>
> Empieza con $e^x$, $h=0{,}4$ y 4 filas: la última casilla se equivoca en $1{,}2\cdot10^{-12}$. Sube a 8 filas y mira dónde las columnas dejan de mejorar. Cambia la primera columna a «hacia adelante»: ¿cuánto gana ahora cada columna?
>
> Cada línea es una columna: la 0 con guiones, las siguientes continuas, rotuladas con su número.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-lab-4

Richardson no elimina el redondeo. En $R(h)$ un ruido $\varepsilon_f$ pesa a lo sumo $3\varepsilon_f/h$ (ejercicio 7), poco más que en $D_0$. La ventaja es que con un $h$ **grande**, donde el redondeo es inofensivo, ya se obtiene mucha precisión. Para la primera columna hacia adelante el error tiene todas las potencias, los factores son $2^j$ y cada columna gana solo un orden. Las bibliotecas automatizan esta idea: [`scipy.differentiate.derivative`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.differentiate.derivative.html) usa plantillas de orden alto (8 por omisión), reduce el paso en cada iteración y estima el error con la diferencia entre dos iteraciones.

## Derivadas de orden superior y el paso complejo

**Teorema 10.14** (segunda derivada centrada). Si $f$ tiene cuatro derivadas continuas,

$$
\frac{f(x+h)-2f(x)+f(x-h)}{h^2}=f''(x)+\frac{h^2}{12}f^{(4)}(\xi).
$$

**Demostración · [Teorema 10.14](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-segunda).** Por Taylor con resto,

$$
f(x\pm h)=f\pm hf'+\frac{h^2}{2}f''\pm\frac{h^3}{6}f'''+\frac{h^4}{24}f^{(4)}(\xi_\pm).
$$

Al sumar se van los términos impares: $f(x+h)+f(x-h)=2f+h^2f''+\frac{h^4}{24}\bigl(f^{(4)}(\xi_+)+f^{(4)}(\xi_-)\bigr)$. El promedio de los dos valores de $f^{(4)}$ está entre ellos, y por el teorema del valor intermedio es $f^{(4)}(\xi)$. Se resta $2f$ y se divide por $h^2$.

∎

Aquí el numerador tiene ruido hasta $4\varepsilon_f$ y se divide por $h^2$. Minimizando $\frac{M_4}{12}h^2+\frac{4\varepsilon_f}{h^2}$ sale $h^*=(48\varepsilon_f/M_4)^{1/4}$ y error $2\sqrt{M_4\varepsilon_f/3}$ (ejercicio 6). Para $\Phi$ en $0{,}5$, $h^*\approx3\cdot10^{-4}$: se observa $2{,}8\cdot10^{-9}$ con $h=10^{-4}$ y $0{,}18$, tan grande como la propia $\lvert\Phi''\rvert$, con $h=10^{-8}$.

Cada orden de derivada encarece el redondeo. Con fórmulas centradas de orden 2 la regla aproximada para la derivada $k$-ésima es:

| Derivada | Paso | Mejor error |
|---|---|---|
| $k=1$ | $\sim\varepsilon^{1/3}$ | $\sim\varepsilon^{2/3}$ |
| $k=2$ | $\sim\varepsilon^{1/4}$ | $\sim\varepsilon^{1/2}$ |
| $k$ | $\sim\varepsilon^{1/(k+2)}$ | $\sim\varepsilon^{2/(k+2)}$ |

Por eso derivar datos ruidosos dos o tres veces casi nunca sirve sin suavizarlos antes ([cap. 8](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html)).

### El paso complejo: derivar sin restar

Toda la desgracia viene de la resta. Hay una fórmula que no la tiene: evaluar $f$ en un número complejo.

**Teorema 10.15** (paso complejo). Sea $f$ analítica (*analytic*: serie de potencias convergente) en un disco de radio $\rho$ alrededor de $x$, con valores reales en el eje real. Para $0<h<\rho$,

$$
\frac{\operatorname{Im}f(x+ih)}{h}=f'(x)-\frac{h^2}{6}f'''(x)+\frac{h^4}{120}f^{(5)}(x)-\cdots
$$

En particular, el error es $O(h^2)$.

**Demostración · [Teorema 10.15](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-complejo).** En el disco, $f(x+z)=\sum_ka_kz^k$, con $a_k=f^{(k)}(x)/k!$ reales porque las derivadas se toman en el eje real. Con $z=ih$, las potencias pares de $i$ son reales y las impares imaginarias: $i^{2m+1}=(-1)^mi$. La serie converge absolutamente, así que se pueden separar las partes:

$$
\operatorname{Im}f(x+ih)=\sum_{m\ge0}(-1)^ma_{2m+1}h^{2m+1}.
$$

Se divide por $h$. Lo que queda después del primer término es $h^2$ por una serie acotada.

∎

*Diagrama: **Dos puntos que se restan, o uno fuera del eje.** La centrada resta dos valores casi iguales; el paso complejo lee la parte imaginaria de un solo valor.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-10))

Como no hay resta, $h$ puede ser ridículamente pequeño: con $h=10^{-20}$ el término $h^2$ es $10^{-40}$ y queda solo el redondeo de evaluar $f$. En Python, `ndtr(0.5 + 1e-20j).imag / 1e-20` devuelve $\varphi(0{,}5)$ con error de unos $6\cdot10^{-17}$ (con SciPy 1.18). Lyness y Moler propusieron usar variable compleja para derivar en 1967, y Squire y Trapp popularizaron en 1998 esta forma tan corta.

> **Laboratorio interactivo: El paso complejo: baja h y compara f′ por diferencia centrada y por Im f(x + ih)/h, y mira cuál no pierde cifras**
>
> Empieza con $\Phi$ y $h=10^{-8}$. Baja hasta $10^{-30}$. Prueba la función $e^x/(\operatorname{sen}^3x+\cos^3x)$ y después «x·|x|»: ¿qué falla allí?
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-lab-5

La última opción es la letra pequeña. El código calcula $x\lvert x\rvert$ usando el **módulo** para $\lvert z\rvert$, que no es una función analítica: $\operatorname{Im}(z\lvert z\rvert)/h=\lvert z\rvert\to1$, cuando la derivada en 1 es $2$. El método pide que la función sea analítica **y** que el código la calcule con operaciones analíticas: `abs`, `max`, comparaciones o conjugados lo rompen sin avisar. Y pide que la parte imaginaria se calcule con pequeño error relativo, lo que suele pasar con sumas, productos y funciones elementales, pero no está garantizado para cualquier programa.

> **En la práctica.** [`scipy.optimize.approx_fprime`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.approx_fprime.html) usa la diferencia hacia adelante con paso $\sqrt\varepsilon$ por omisión. PyTorch ofrece [`gradcheck`](https://docs.pytorch.org/docs/stable/generated/torch.autograd.gradcheck.gradcheck.html) para comparar un gradiente programado con diferencias finitas. La [diferenciación automática](https://docs.jax.dev/en/latest/notebooks/autodiff_cookbook.html) (*automatic differentiation*) de JAX o PyTorch **no** es una diferencia finita: aplica la regla de la cadena a las operaciones del programa, sin paso $h$ y sin error de truncamiento.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Con $\Phi(0{,}5)=0{,}6915$, $\Phi(1)=0{,}8413$ y $\Phi(1{,}5)=0{,}9332$, estima $\Phi'(1)$ con las tres fórmulas. La verdadera es $0{,}2420$. ¿Cuál acierta más, y por cuánto?

**Pista.** $h=0{,}5$; la centrada usa $\Phi(1{,}5)$ y $\Phi(0{,}5)$.

**Solución.** $D_+=0{,}1838$, $D_-=0{,}2996$ y $D_0=0{,}2417$. Los errores son $0{,}058$, $0{,}058$ y $0{,}0003$: la centrada es casi 200 veces mejor. El ejercicio 8 explica por qué tanto.

**Ejercicio 10.2** ★★☆. Halla $\alpha,\beta,\gamma$ tales que $\frac{\alpha f(x)+\beta f(x+h)+\gamma f(x+2h)}{h}$ sea exacta para $f=1$, $f=t$ y $f=t^2$, y compruébalo con [(10.2)](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#eq:an10-tres).

**Pista.** Toma $x=0$: las tres condiciones dan un sistema lineal.

**Solución.** Con $x=0$: $\alpha+\beta+\gamma=0$, $\beta+2\gamma=1$ y $\beta+4\gamma=0$. Sale $\gamma=-\frac12$, $\beta=2$, $\alpha=-\frac32$: es $(-3f_0+4f_1-f_2)/(2h)$. Como es lineal y exacta en $1,t,t^2$, coincide con la derivada de la parábola interpolante.

**Ejercicio 10.3** ★★☆. Un programa imprime, para una fórmula aplicada a $e^x$ en $1$:

`h=1e-1: 4.53e-03 h=1e-2: 4.53e-05 h=1e-3: 4.53e-07`

`h=1e-4: 4.53e-09 h=1e-5: 5.86e-11 h=1e-6: 1.63e-10 h=1e-7: 5.86e-11 h=1e-8: 6.60e-09`

¿Qué orden tiene? ¿Dónde empieza a mandar el redondeo?

**Pista.** Mira los cocientes entre pasos consecutivos.

**Solución.** El error se divide por 100 al dividir $h$ por 10: orden 2 (es la centrada). De $10^{-4}$ a $10^{-5}$ baja solo 77 veces y después ya no sigue la ley: el redondeo domina desde $h\approx10^{-5}$, cerca de $\sqrt[3]\varepsilon$.

**Ejercicio 10.4** ★☆☆. En doble precisión, ¿cuánto vale $(1+10^{-15})-1$? ¿Qué error relativo tendría dividir por $10^{-15}$ en vez de por ese valor?

**Pista.** Cerca de 1 los números de máquina distan $\varepsilon=2^{-52}\approx2{,}2\cdot10^{-16}$.

**Solución.** Vale $5\varepsilon\approx1{,}1102\cdot10^{-15}$. Dividir por $10^{-15}$ agranda el cociente un 11 %. Por eso se divide por $\tilde h=(x+h)-x$.

**Ejercicio 10.5** ★★☆. Un sensor de temperatura tiene ruido de a lo sumo $0{,}05$ °C, y $\lvert T''\rvert\le0{,}2$ °C/min². ¿Qué separación conviene entre dos lecturas para estimar $T'$ hacia adelante, y con qué cota?

**Pista.** $\varepsilon_f=0{,}05$ en [Corolario 10.9](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-pasos).

**Solución.** $h^*=2\sqrt{0{,}05/0{,}2}=1$ minuto, con cota $2\sqrt{0{,}2\cdot0{,}05}=0{,}2$ °C/min. Leer cada segundo daría un ruido de $2\cdot0{,}05\cdot60=6$ °C/min.

**Ejercicio 10.6** ★★☆. Demuestra que el mínimo de $E(h)=\frac{M_4}{12}h^2+\frac{4\varepsilon_f}{h^2}$ es $2\sqrt{M_4\varepsilon_f/3}$.

**Pista.** Deriva, o usa que $A+B\ge2\sqrt{AB}$ con igualdad si $A=B$.

**Solución.** Por esa desigualdad, $E\ge2\sqrt{\frac{M_4h^2}{12}\cdot\frac{4\varepsilon_f}{h^2}}=2\sqrt{M_4\varepsilon_f/3}$, con igualdad cuando $h^4=48\varepsilon_f/M_4$.

**Ejercicio 10.7** ★★★. Demuestra que un ruido de a lo sumo $\varepsilon_f$ en los valores de $f$ cambia $R(h)$ de [(10.4)](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#eq:an10-rich) en a lo sumo $3\varepsilon_f/h$, y que $R(h)$ es $D_5$ con paso $h/2$.

**Pista.** Escribe $D_0(h/2)=\frac{f(x+h/2)-f(x-h/2)}{h}$.

**Solución.** El ruido en $D_0(h/2)$ es a lo sumo $2\varepsilon_f/h$ y en $D_0(h)$, $\varepsilon_f/h$; en total $(4\cdot2+1)\varepsilon_f/(3h)=3\varepsilon_f/h$. Con $k=h/2$, $R=\frac13\Bigl[\frac{4(f_{1}-f_{-1})}{2k}-\frac{f_2-f_{-2}}{4k}\Bigr]=\frac{f_{-2}-8f_{-1}+8f_1-f_2}{12k}$, con $f_j=f(x+jk)$.

**Ejercicio 10.8** ★★★. Para $\Phi$ en $x=1$, la centrada se equivoca en $4{,}03\cdot10^{-7}$ con $h=0{,}1$ y en $4{,}03\cdot10^{-11}$ con $h=0{,}01$. Explica ese orden 4 y estima el paso óptimo. Datos: $\Phi'''(x)=(x^2-1)\varphi(x)$ y $\Phi^{(5)}(1)=-0{,}4839$.

**Pista.** Usa [Teorema 10.11](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-desarrollo) y mira $\Phi'''(1)$.

**Solución.** $\Phi'''(1)=0$, así que el término en $h^2$ desaparece y manda $\frac{h^4}{120}\Phi^{(5)}(1)$: con $h=0{,}1$ vale $4{,}03\cdot10^{-7}$ en valor absoluto. Como el truncamiento es $O(h^4)$, $h^*\sim\varepsilon^{1/5}\approx7\cdot10^{-4}$, y con $h=10^{-3}$ el error observado es $3{,}8\cdot10^{-15}$. Es una casualidad del punto: en $x=0{,}5$ no ocurre.

**Ejercicio 10.9** ★★☆. Calcula el paso complejo para $f(x)=x^2$ y $f(x)=x^3$. ¿Cuál es exacto?

**Pista.** Desarrolla $(x+ih)^n$.

**Solución.** $\operatorname{Im}(x+ih)^2/h=2x$: exacto. $\operatorname{Im}(x+ih)^3/h=3x^2-h^2$: con $h=10^{-8}$ el sobrante, $10^{-16}$, queda por debajo del redondeo de $3x^2$ si $x$ es cercano a 1.

## Con la IA

### Prompt para la IA: Ponme a prueba: el paso óptimo

```
Dame una función, un punto y el tamaño del ruido con que se evalúa. Yo estimaré el paso óptimo y el error mínimo para la diferencia adelantada y la centrada. Corrige mi estimación paso a paso y propón después un caso donde la regla falle.
```

### Prompt para la IA: Revisa mi derivada numérica

```
Te paso una función de Python que calcula un gradiente con diferencias finitas. Dime qué paso usa, si escala con el tamaño de las variables, qué orden tiene y cómo comprobarlo con una prueba numérica. No la reescribas antes de explicarme el problema.
```

## La idea clave

Las fórmulas de diferencias son derivadas de un polinomio interpolante, y su error de truncamiento baja como $h^p$. El redondeo, en cambio, crece como $\varepsilon_f/h$: la suma tiene forma de V, con fondo cerca de $\sqrt\varepsilon$ para la adelantada y de $\sqrt[3]\varepsilon$ para la centrada. Richardson compra órdenes sin achicar $h$, y el paso complejo evita la resta cuando la función lo permite. **En derivación numérica achicar el paso ayuda hasta que el redondeo toma el control.**

## Pruébate

### Pruébate

- **¿De qué dos errores se compone el error de una diferencia en la máquina?**
  Respuesta: Truncamiento (baja con $h$) y redondeo (sube como $1/h$).
- **¿Qué orden tienen la adelantada y la centrada?**
  Respuesta: 1 y 2.
- **¿Qué paso aproximado conviene para la centrada en doble precisión, con $x$ cerca de 1?**
  Respuesta: Alrededor de $\sqrt[3]\varepsilon\approx6\cdot10^{-6}$.
- **¿La resta $f(x+h)-f(x)$ introduce error?**
  Respuesta: No: entre números próximos es exacta. Deja al descubierto el error que ya traían los valores.
- **¿Qué hace una columna más de la tabla de Richardson con diferencias centradas?**
  Respuesta: Elimina la siguiente potencia par del error: gana dos órdenes.
- **¿Por qué el paso complejo admite $h=10^{-20}$?**
  Respuesta: Porque no resta valores casi iguales.
- **Si tus datos tienen 4 decimales, ¿conviene un paso muy pequeño?**
  Respuesta: No: el ruido domina y el paso óptimo es grande.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo calcula los pesos de una fórmula con nodos cualesquiera el algoritmo de Fornberg?
   Pista: busca «Fornberg finite difference weights».
2. ¿Qué son el modo directo y el modo inverso de la diferenciación automática, y cuál usa el entrenamiento de una red neuronal?
   Pista: la guía de JAX enlazada arriba.
3. ¿Qué relación hay entre el paso complejo y los números duales?
   Pista: busca «dual numbers» y piensa en un $h$ con $h^2=0$.
4. ¿Cómo se deriva una función de la que solo tienes mediciones ruidosas?
   Pista: busca «Savitzky–Golay filter».
5. ¿Cómo se calcula numéricamente el gradiente de una función de un millón de variables, y por qué las diferencias no sirven?
   Pista: cuenta evaluaciones.

## Para saber más

### Para saber más

- [Derivación, sección 3.4](https://dlmf.nist.gov/3.4) · fórmulas de varios puntos con su resto, en la biblioteca digital de funciones matemáticas (Digital Library of Mathematical Functions, DLMF) del NIST (National Institute of Standards and Technology), en inglés
- [Numerical differentiation](https://en.wikipedia.org/wiki/Numerical_differentiation) · panorama, con el método de variable compleja, en inglés
- [Richardson extrapolation](https://en.wikipedia.org/wiki/Richardson_extrapolation) · la idea general, en inglés
- [Finite difference coefficient](https://en.wikipedia.org/wiki/Finite_difference_coefficient) · tablas de pesos para más puntos, en inglés
- [scipy.differentiate.derivative](https://docs.scipy.org/doc/scipy/reference/generated/scipy.differentiate.derivative.html) · derivación adaptativa en SciPy, en inglés
