---
titulo: "Interpolación de Hermite, splines cúbicos y dos variables"
curso: "Análisis numérico"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Interpolación de Hermite, splines cúbicos y dos variables

*Con veintiún puntos de una curva mansa, el polinomio que pasa por todos se equivoca en casi 60 unidades; veinte cúbicas pegadas con cuidado, en tres milésimas. Este capítulo interpola también las pendientes (Hermite), une polinomios de grado bajo con suavidad (splines cúbicos), demuestra que el spline natural es la curva que menos se dobla y lleva la idea a tablas de dos entradas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma $21$ puntos equiespaciados de la función de Runge, $r(x)=1/(1+25x^2)$ en $[-1,1]$, y pide el polinomio que pasa por todos, de grado $20$. El [cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html) dice que existe y es único. También dice lo que ocurre: entre los puntos se aleja de $r$ hasta $59{,}8$, en una función que nunca pasa de $1$. Ahora une **los mismos** $21$ puntos con veinte trozos de grado tres, obligando a que en cada unión coincidan la altura, la pendiente y la segunda derivada. El error máximo es $0{,}0032$: unas diecinueve mil veces menor, con los mismos datos.

*Diagrama: **Los mismos datos, dos interpolantes** (aquí con $11$ puntos, para que la curva verde quepa). Un polinomio de grado $10$ se equivoca hasta en $1{,}92$; el spline cúbico natural, a rayas, en $0{,}022$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-1))

La moraleja no es que los polinomios sean malos, sino que un solo polinomio obliga a que cada dato influya en toda la curva con mucha fuerza. La salida es usar **muchos polinomios de grado bajo** y decidir con qué suavidad se pegan. Antes hace falta otra idea: pedirle a un polinomio no solo valores, también pendientes. La leyenda de colores es la del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html): exacto en azul continuo, aproximación principal en naranja a rayas, segundo método en verde, datos en círculos negros.

## Interpolación de Hermite: valores y derivadas, con diferencias divididas repetidas

> **Imagínalo así.** Para reconstruir el recorrido de un auto, dos fotos dicen dónde estaba a las 10:00 y a las 10:01. Si además cada foto muestra el velocímetro y el rumbo, casi no queda libertad: entre las dos hay pocas maneras suaves de ir. Los valores son las fotos; las derivadas, el velocímetro.

**Definición 7.1** (problema de Hermite). Dados nodos distintos $x_0,\dots,x_n$, valores $y_i$ y pendientes $d_i$, el **polinomio de Hermite** (*Hermite interpolating polynomial*) es un polinomio $H$ de grado $\le 2n+1$ con $H(x_i)=y_i$ y $H'(x_i)=d_i$ para todo $i$.

Son $2n+2$ condiciones y un polinomio de grado $\le 2n+1$ tiene $2n+2$ coeficientes. Que las cuentas cuadren no basta, pero aquí sí hay solución.

**Teorema 7.2** (existencia y unicidad). El problema de Hermite tiene exactamente una solución.

**Demostración · [Teorema 7.2](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-hermite-eu).** *Unicidad.* Sean $H$ y $G$ dos soluciones y $D=H-G$, de grado $\le 2n+1$. En cada nodo $D(x_i)=D'(x_i)=0$, así que $(x-x_i)^2$ divide a $D$. Los $n+1$ factores son coprimos, de modo que $\prod(x-x_i)^2$, de grado $2n+2$, divide a $D$. Solo es posible si $D=0$.

*Existencia.* La aplicación $p\mapsto\bigl(p(x_0),p'(x_0),\dots,p(x_n),p'(x_n)\bigr)$ es lineal, de los polinomios de grado $\le 2n+1$ (dimensión $2n+2$) a $\mathbb R^{2n+2}$. La unicidad dice que es inyectiva; entre espacios de la misma dimensión, inyectiva implica sobreyectiva.

∎

### Cómo se calcula: nodos repetidos

No hace falta resolver ese sistema. La forma de Newton del [cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html) sirve si cada nodo se **escribe dos veces** y, donde la diferencia dividida pediría $0/0$, se pone la derivada:

$$
f[x_i,x_i]=f'(x_i).\tag{7.1}
$$

**Proposición 7.3** (diferencias divididas con nodos repetidos). Sea $f$ derivable en los nodos. Con la lista $z=(x_0,x_0,x_1,x_1,\dots,x_n,x_n)$ y la regla [(7.1)](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#eq:an07-repetido), el polinomio de Newton $\sum_k f[z_0,\dots,z_k]\prod_{j<k}(x-z_j)$ es el de Hermite con $y_i=f(x_i)$ y $d_i=f'(x_i)$.

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-repetidos).** Separa cada par: usa los nodos distintos $x_i$ y $x_i+h$, y sea $p_h$ el polinomio de Newton. Cuando $h\to0$, cada casilla de la tabla tiene límite. Las de orden 1 de un mismo par tienden a $f'(x_i)$ por definición de derivada; las demás de orden 1, al cociente usual. En los órdenes superiores, el primero y el último nodo de la casilla son de pares distintos, así que el denominador tiende a un número no nulo, y por inducción la casilla converge a la de la tabla con repetidos. Por tanto los coeficientes de $p_h$ tienden a los de $p$, el polinomio del enunciado.

Como $p_h(x_i)=f(x_i)$, en el límite $p(x_i)=f(x_i)$. Para la pendiente, el teorema del valor medio da un $c_h$ entre $x_i$ y $x_i+h$ con $p_h'(c_h)=f[x_i,x_i+h]$. El lado derecho tiende a $f'(x_i)$; el izquierdo, a $p'(x_i)$, porque $c_h\to x_i$ y $p_h'\to p'$ uniformemente en un intervalo acotado.

∎

**Ejemplo 7.4** (Φ con dos puntos y dos pendientes). La distribución normal tiene una ventaja: su derivada $\varphi$ es gratis. En $0$ y $1$: $\Phi(0)=0{,}5$, $\Phi(1)=0{,}841345$, $\varphi(0)=0{,}398942$, $\varphi(1)=0{,}241971$. La tabla con nodos repetidos es la figura siguiente, y

$$
H(x)=0{,}5+0{,}398942\,x-0{,}057598\,x^2-0{,}041776\,x^2(x-1).
$$

En $x=0{,}5$ vale $0{,}690294$, contra $\Phi(0{,}5)=0{,}691462$: error $1{,}2\cdot10^{-3}$. La cuerda entre los mismos dos puntos da $0{,}670672$, con error $2{,}1\cdot10^{-2}$: casi dieciocho veces más.

*Diagrama: **Valores y pendientes.** La cuerda (verde) solo usa las alturas; la cúbica de Hermite (a rayas) además sale y llega con la inclinación correcta.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-2))

*Diagrama: **Diferencias divididas repetidas** para $\Phi$ en $0,0,1,1$. La primera fila son los coeficientes (el de orden 1, en naranja por venir de un nodo repetido).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-3))

### El error

**Teorema 7.5** (error de Hermite). Sea $f\in C^{2n+2}[a,b]$ y $H$ su polinomio de Hermite en nodos de $[a,b]$. Para cada $x\in[a,b]$ existe $\xi\in(a,b)$ con

$$
f(x)-H(x)=\frac{f^{(2n+2)}(\xi)}{(2n+2)!}\prod_{i=0}^n(x-x_i)^2 .
$$

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-hermite-error).** Si $x$ es un nodo, los dos lados valen cero. Si no, sea $\omega(t)=\prod(t-x_i)$ y

$$
g(t)=f(t)-H(t)-K\,\omega(t)^2,
$$

con $K$ elegido para que $g(x)=0$. Entonces $g$ se anula en $n+2$ puntos distintos (los nodos y $x$), y por Rolle $g'$ se anula en $n+1$ puntos estrictamente intermedios. Además $g'$ se anula en los $n+1$ nodos. Son $2n+2$ ceros distintos de $g'$. Aplicando Rolle otras $2n+1$ veces, $g^{(2n+2)}$ tiene un cero $\xi$. Como $H^{(2n+2)}=0$ y $(\omega^2)^{(2n+2)}=(2n+2)!$, queda $f^{(2n+2)}(\xi)=K\,(2n+2)!$. Sustituyendo $K$ en $g(x)=0$ sale la fórmula.

∎

**Corolario 7.6** (el caso de dos puntos). Con dos nodos separados $h$ y $H$ cúbico,

$$
\max_{[x_0,x_1]}\lvert f-H\rvert\le\frac{h^4}{384}\max_{[x_0,x_1]}\lvert f^{(4)}\rvert .
$$

**Demostración · [Corolario 7.6](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-hermite-cubico).** En el intervalo, $\lvert(x-x_0)(x-x_1)\rvert\le h^2/4$, máximo en el punto medio. Su cuadrado es a lo sumo $h^4/16$, y $\tfrac1{16\cdot4!}=\tfrac1{384}$.

∎

Para $\Phi$ en $[0,1]$, $\lvert\Phi^{(4)}(x)\rvert=\lvert x^3-3x\rvert\varphi(x)$ llega a $0{,}5506$, y la cota es $1{,}43\cdot10^{-3}$. El error máximo real es $1{,}17\cdot10^{-3}$: cota ajustada.

**Observación 7.7** (El hilo). En el [cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html), la tabla de $\Phi$ en $x=0(0{,}5)3$ con cuatro decimales dio en $x=1{,}2$ el valor $0{,}878060$ por interpolación lineal y $0{,}884864$ con el polinomio de grado $6$. Aquí, con la **misma tabla**, el spline cúbico natural da $s(1{,}2)=0{,}884856$, contra $\Phi(1{,}2)=0{,}884930$: error $7\cdot10^{-5}$, del orden del redondeo de la tabla ($5\cdot10^{-5}$). Y con las pendientes $\varphi(x_i)$ se puede usar Hermite, como arriba.

> **Laboratorio interactivo: Hermite contra Lagrange: fija valores y pendientes en tres puntos, arrastra las pendientes y mira cómo Hermite las respeta y Lagrange no**
>
> Empieza con las pendientes verdaderas y compara los dos errores máximos. Después arrastra un anillo: la cúbica sigue pasando por los tres puntos, pero con la inclinación que le impongas. Prueba «Pendientes cero» y observa que más datos solo ayudan si son correctos.
>
> Arrastra los anillos (o usa los deslizadores): la curva de Hermite pasa por cada punto con la pendiente que le pidas; la parábola de Lagrange solo mira los valores y no cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-lab-1

## Interpolación segmentaria lineal y su error

La manera más vieja de leer «entre renglones» es unir los puntos vecinos con segmentos: **interpolación lineal a trozos** o segmentaria (*piecewise linear interpolation*). En el tramo $[x_i,x_{i+1}]$, con $h_i=x_{i+1}-x_i$,

$$
\ell(x)=y_i+\delta_i\,(x-x_i),\qquad \delta_i=\frac{y_{i+1}-y_i}{h_i}.
$$

**Teorema 7.8** (error de la interpolación lineal). Sea $f\in C^2[a,b]$, con nodos de paso máximo $h$ que cubren $[a,b]$, y $M_2=\max\lvert f''\rvert$. Entonces

$$
\max_{[a,b]}\lvert f-\ell\rvert\le\frac{h^2}{8}\,M_2 .
$$

**Demostración · [Teorema 7.8](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-lineal).** Basta un tramo $[c,d]$ de ancho $\le h$. Para $x\in(c,d)$ sea $g(t)=f(t)-\ell(t)-K(t-c)(t-d)$, con $K$ tal que $g(x)=0$. Como $g$ tiene tres ceros distintos, por Rolle dos veces $g''$ tiene un cero $\xi$: $f''(\xi)=2K$. Entonces

$$
f(x)-\ell(x)=\tfrac12 f''(\xi)\,(x-c)(x-d),
$$

y $\lvert(x-c)(x-d)\rvert\le h^2/4$.

∎

*Diagrama: **La cota $h^2M_2/8$.** Entre la curva y la cuerda, la separación depende de cuánto se dobla la curva ($M_2$) y del ancho al cuadrado.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-4))

La cota no se puede mejorar: con una parábola $f(x)=x^2$ se alcanza en el punto medio. Sirve además para **diseñar tablas**. Para $\Phi$, $M_2=\varphi(1)=0{,}241971$ (el máximo de $\lvert-x\varphi(x)\rvert$ está en $x=1$), y un error menor que $5\cdot10^{-5}$ pide $h\le0{,}0406$: unas $75$ entradas entre $0$ y $3$. Con cúbicas de Hermite basta $h\le0{,}43$, siete tramos. Partir el paso en dos divide el error lineal por $4$ y el de Hermite por $16$.

La lineal es continua pero tiene **quiebres**: su derivada salta en cada nodo. Para dibujar o para estimar pendientes eso molesta.

## Splines cúbicos: condiciones de continuidad y el sistema tridiagonal

Un **junquillo** (*spline*, en inglés) es la regla flexible con que los dibujantes de barcos y aviones trazaban curvas: se la sujeta en puntos con pesas y ella adopta la forma que menos la obliga a doblarse. La versión matemática:

**Definición 7.9** (spline cúbico interpolante). Con nudos (*knots*) $a=x_0<x_1<\dots<x_n=b$, un **spline cúbico** (*cubic spline*) es una función $s$ que es un polinomio de grado $\le3$ en cada $[x_i,x_{i+1}]$, con $s$, $s'$ y $s''$ continuas en todo $[a,b]$. Interpola si $s(x_i)=y_i$.

Contemos: hay $4n$ coeficientes. Interpolar en los dos extremos de cada trozo da $2n$ condiciones; las continuidades de $s'$ y $s''$ en los $n-1$ nudos interiores, $2n-2$. Son $4n-2$: **sobran dos libertades**, que fijan las condiciones de borde de la sección siguiente.

> **Laboratorio interactivo: El junquillo del dibujante: arrastra los puntos y compara el polinomio de grado alto con el spline cúbico que pasa por ellos**
>
> Empieza con los $11$ puntos de Runge. Sube un punto del centro y mira qué le pasa a cada curva junto a los bordes. Con el escalón, fíjate si el spline se sale del rango de los datos.
>
> Arrastra hacia arriba o hacia abajo: se mueve el punto de la columna donde empiezas. Compara lo que hace cada curva lejos del punto que moviste.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-lab-2

### Los momentos

El truco es elegir como incógnitas las segundas derivadas en los nudos, $M_i=s''(x_i)$, que se llaman **momentos** (*moments*). Como $s$ es cúbica a trozos, $s''$ es lineal a trozos y continua: queda determinada por los $M_i$. Integrando dos veces y fijando las constantes con $s(x_i)=y_i$ y $s(x_{i+1})=y_{i+1}$ resulta, en el tramo $i$,

$$
\begin{aligned}
S_i(x)={}&\frac{M_i(x_{i+1}-x)^3+M_{i+1}(x-x_i)^3}{6h_i}\\
&+\Bigl(\frac{y_i}{h_i}-\frac{M_ih_i}{6}\Bigr)(x_{i+1}-x)\\
&+\Bigl(\frac{y_{i+1}}{h_i}-\frac{M_{i+1}h_i}{6}\Bigr)(x-x_i).
\end{aligned}\tag{7.2}
$$

Comprueba que $S_i''(x_i)=M_i$, $S_i''(x_{i+1})=M_{i+1}$, $S_i(x_i)=y_i$ y $S_i(x_{i+1})=y_{i+1}$. Falta que $s'$ no salte.

**Proposición 7.10** (las ecuaciones de los momentos). La derivada $s'$ es continua en el nudo interior $x_i$ si y solo si

$$
h_{i-1}M_{i-1}+2(h_{i-1}+h_i)M_i+h_iM_{i+1}=6(\delta_i-\delta_{i-1}).
$$

**Demostración · [Proposición 7.10](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-sistema).** Derivando [(7.2)](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#eq:an07-trozo) y evaluando en los extremos:

$$
\begin{aligned}
S_i'(x_i)&=\delta_i-\frac{h_i}{6}(2M_i+M_{i+1}),\\
S_{i-1}'(x_i)&=\delta_{i-1}+\frac{h_{i-1}}{6}(M_{i-1}+2M_i).
\end{aligned}
$$

Igualar las dos expresiones y multiplicar por $6$ da la ecuación.

∎

Cada ecuación toca solo tres incógnitas vecinas: la matriz es **tridiagonal** (*tridiagonal*).

*Diagrama: **Un spline por dentro.** Tres cúbicas pegadas, y debajo su segunda derivada: una quebrada continua cuyos vértices son los momentos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-5))

**Ejemplo 7.11** (tasas por edad). Tasas de mortalidad por mil, **inventadas** para el ejemplo: edades $30, 40, 50, 60, 70, 80$ con $1{,}2$; $2{,}1$; $4{,}6$; $10{,}9$; $26{,}4$; $62{,}0$. Con $h=10$ y $M_0=M_5=0$, dividiendo cada fila por $h$:

$$
\begin{pmatrix}4&1&0&0\\1&4&1&0\\0&1&4&1\\0&0&1&4\end{pmatrix}
\begin{pmatrix}M_1\\M_2\\M_3\\M_4\end{pmatrix}=
\begin{pmatrix}0{,}096\\0{,}228\\0{,}552\\1{,}206\end{pmatrix}.
$$

La solución es $M_1=0{,}014153$, $M_2=0{,}039388$, $M_3=0{,}056297$ y $M_4=0{,}287426$. Con [(7.2)](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#eq:an07-trozo) salen las edades que la tabla no trae: $s(35)=1{,}5615$, $s(65)=16{,}5017$ y $s(75)=42{,}4036$. Graduar tasas de verdad, con datos ruidosos, pide además suavizar: es tema de [Matemática actuarial](https://aaramirez.github.io/mate-matematica-actuarial/15-graduacion-de-tasas.html).

> **Laboratorio interactivo: El sistema tridiagonal: mueve un solo dato y mira cambiar todos los momentos del spline, con la matriz y su solución a la vista**
>
> Mueve el dato de la edad 60 y observa las barras: cambian todos los momentos. Pasa después a «Once datos iguales», levanta el del centro y lee la razón entre momentos vecinos.
>
> Mueve un solo dato y mira las barras: cambian **todos** los momentos, no solo los vecinos. La matriz no cambia; cambia el lado derecho.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-lab-3

La influencia de un dato es **global pero se apaga**: con paso constante, cada paso hacia afuera multiplica el efecto aproximadamente por $\sqrt3-2=-0{,}268$, con el signo alternado.

### ¿Tiene siempre solución?

**Lema 7.12** (diagonal estrictamente dominante). Si en cada fila de $A$ se cumple $\lvert a_{ii}\rvert>\sum_{j\ne i}\lvert a_{ij}\rvert$, entonces $A$ es invertible.

**Demostración · [Lema 7.12](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-dominante).** Supón $Av=0$ con $v\neq0$ y toma $i$ con $\lvert v_i\rvert$ máximo. La fila $i$ da $a_{ii}v_i=-\sum_{j\ne i}a_{ij}v_j$, y por tanto

$$
\lvert a_{ii}\rvert\,\lvert v_i\rvert\le\sum_{j\ne i}\lvert a_{ij}\rvert\,\lvert v_j\rvert\le\Bigl(\sum_{j\ne i}\lvert a_{ij}\rvert\Bigr)\lvert v_i\rvert<\lvert a_{ii}\rvert\,\lvert v_i\rvert,
$$

una contradicción.

∎

En las filas interiores la diagonal es $2(h_{i-1}+h_i)$, el doble de la suma de las otras dos: la matriz es **estrictamente diagonal dominante** (*strictly diagonally dominant*). La eliminación en ese caso no necesita intercambiar filas ([cap. 13](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html)) y, al haber una sola entrada bajo la diagonal, cuesta un número de operaciones proporcional a $n$: el **algoritmo de Thomas** (*Thomas algorithm*).

*Diagrama: **Cómo armar un spline**, desde los datos hasta evaluar en un punto.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-6))

## Splines natural, sujeto y no-nudo: qué condición de borde elegir

| Nombre | Condición | Filas extra |
|---|---|---|
| **natural** (*natural*) | $s''(a)=s''(b)=0$ | $M_0=M_n=0$ |
| **sujeto** (*clamped*) | $s'(a)$ y $s'(b)$ dados | ver abajo |
| **no-nudo** (*not-a-knot*) | $s'''$ continua en $x_1$ y $x_{n-1}$ | ver abajo |

Para el sujeto con pendientes $\alpha$ y $\beta$, de las derivadas de la demostración anterior:

$$
\begin{aligned}
2h_0M_0+h_0M_1&=6(\delta_0-\alpha),\\
h_{n-1}M_{n-1}+2h_{n-1}M_n&=6(\beta-\delta_{n-1}).
\end{aligned}
$$

En el no-nudo, $s'''$ es constante en cada tramo, $(M_{i+1}-M_i)/h_i$; pedir que no salte en $x_1$ significa que los dos primeros trozos son **la misma cúbica**, y $x_1$ deja de ser un nudo de verdad. De ahí el nombre.

**Teorema 7.13** (existencia y unicidad del spline). Para datos cualesquiera hay un único spline natural y un único spline sujeto. Si $n\ge3$, también hay un único no-nudo.

**Demostración · [Teorema 7.13](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-unicidad).** *Natural:* con $M_0=M_n=0$ queda el sistema de las filas interiores, estrictamente diagonal dominante. *Sujeto:* las filas extra tienen diagonal $2h$ contra $h$; todo el sistema es dominante. En ambos casos se aplica el [Lema 7.12](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-dominante).

*No-nudo:* la condición en $x_1$ permite despejar $M_0=M_1-\tfrac{h_0}{h_1}(M_2-M_1)$. Al sustituir en la primera fila interior y dividir por $(h_0+h_1)/h_1$ queda

$$
(h_0+2h_1)\,M_1+(h_1-h_0)\,M_2=\frac{6h_1(\delta_1-\delta_0)}{h_0+h_1}.
$$

Como $h_0+2h_1>\lvert h_1-h_0\rvert$, la fila sigue siendo dominante. Con la otra punta ocurre lo mismo, y $n\ge3$ asegura que son dos filas distintas.

∎

### Cuánto se equivoca cada uno

**Teorema 7.14** (orden del spline sujeto (Hall y Meyer, enunciado)). Si $f\in C^4[a,b]$ y $s$ es su spline sujeto con las pendientes de $f$, con $h=\max h_i$,

$$
\max_{[a,b]}\lvert f-s\rvert\le\frac{5}{384}\,h^4\max_{[a,b]}\lvert f^{(4)}\rvert .
$$

No lo demostramos. El no-nudo también es de orden $4$. El natural **no**: impone $s''=0$ en los extremos aunque $f''$ no valga cero allí, y ese error cuesta orden $h^2$ cerca del borde. Con $\Phi$ en $[0,3]$ se ve porque $\Phi''(0)=0$ (la condición es correcta a la izquierda) pero $\Phi''(3)=-0{,}0133$:

| $h$ | lineal | natural | sujeto | no-nudo |
|---|---|---|---|---|
| $1$ | $2{,}4{\cdot}10^{-2}$ | $3{,}1{\cdot}10^{-3}$ | $1{,}5{\cdot}10^{-3}$ | $1{,}2{\cdot}10^{-2}$ |
| $0{,}25$ | $1{,}9{\cdot}10^{-3}$ | $3{,}9{\cdot}10^{-5}$ | $5{,}7{\cdot}10^{-6}$ | $3{,}2{\cdot}10^{-5}$ |
| $0{,}0625$ | $1{,}2{\cdot}10^{-4}$ | $2{,}5{\cdot}10^{-6}$ | $2{,}2{\cdot}10^{-8}$ | $3{,}8{\cdot}10^{-8}$ |
| $0{,}03125$ | $3{,}0{\cdot}10^{-5}$ | $6{,}4{\cdot}10^{-7}$ | $1{,}4{\cdot}10^{-9}$ | $2{,}3{\cdot}10^{-9}$ |

Al partir $h$ por la mitad, en las últimas filas el natural se divide por $4$ y el sujeto por $16$. Lejos del borde el natural es bueno: en $[0{,}5;\,1{,}5]$, con $h=0{,}0625$, su error es $2{,}2\cdot10^{-8}$.

*Diagrama: **Orden de convergencia** para $\Phi$ en $[0,3]$: la pendiente en log-log es el exponente de $h$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-8))

El orden $4$ es asintótico. Con pocos tramos un spline puede ser peor que la línea quebrada: en la función de Runge con $4$ tramos, el natural se equivoca en $0{,}279$ y la lineal en $0{,}180$; con $32$ tramos, $0{,}00066$ contra $0{,}021$.

*Diagrama: **Qué condición elegir**, según lo que se sepa en los extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-7))

> **Laboratorio interactivo: Cambia la condición de borde del spline y mira cómo se mueve la curva cerca de los extremos y cerca del centro**
>
> Con $\Phi$ y tres tramos, compara natural, sujeto y no-nudo: mira el error máximo y el del tercio central. Cambia las pendientes del sujeto por valores falsos. Con las tasas, observa dónde se separan las tres curvas.
>
> Cambia la condición y mira primero los extremos y después el centro. El panel de abajo muestra el error (o, con las tasas, la segunda derivada).
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-lab-4

### Práctica (en la terminal): Spline natural contra sujeto en una tabla de tasas por edad

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), activa el entorno. Las tasas son inventadas.

```
# Windows (PowerShell)
cd $HOME\numerico
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `tasas.py`.

```
import sys
import numpy as np
import matplotlib.pyplot as plt
from scipy.interpolate import CubicSpline

sys.stdout.reconfigure(encoding="utf-8")
edad = np.array([30, 40, 50, 60, 70, 80])
tasa = np.array([1.2, 2.1, 4.6, 10.9, 26.4, 62.0])   # por mil, inventadas

natural = CubicSpline(edad, tasa, bc_type="natural")
sujeto = CubicSpline(edad, tasa, bc_type=((1, 0.05), (1, 4.5)))   # pendientes en los extremos

print("edad   s'' natural   s'' sujeto   diferencia")
for e in edad:
    a, b = natural(e, 2), sujeto(e, 2)
    print(f"{e:4d}   {a:11.6f}   {b:10.6f}   {b - a:10.6f}")
print()
for e in (35, 45, 55, 65, 75):
    print(f"edad {e}: natural {natural(e):8.4f}   sujeto {sujeto(e):8.4f}")

x = np.linspace(30, 80, 501)
fig, (ax1, ax2) = plt.subplots(2, 1, sharex=True)
ax1.plot(x, natural(x), "--", label="natural")
ax1.plot(x, sujeto(x), label="sujeto")
ax1.plot(edad, tasa, "ko")
ax1.legend()
ax2.plot(x, natural(x, 2), "--", x, sujeto(x, 2))
ax2.set_xlabel("edad")
ax2.set_ylabel("s''")
plt.savefig("tasas.png")
plt.show()
```

2. Ejecútalo con `python tasas.py`.
3. Compara las dos columnas de segundas derivadas.
4. Cambia las pendientes del sujeto a $0{,}066$ y $4{,}04$ (las que tiene el natural) y vuelve a correr.

**Qué observar:** la mayor diferencia está en la edad 80 ($0$ del natural contra $0{,}159665$) y se reduce unas cuatro veces por nudo hacia adentro, alternando el signo; en los valores, a los 75 años las dos curvas difieren en $0{,}73$ por mil y a los 35 en $0{,}03$. Con las pendientes del natural, las dos columnas casi coinciden.

Un spline cúbico **puede ondular** y no conserva la **monotonía** (*monotonicity*): con datos $0,0,0,1,1,1$ el natural baja hasta $-0{,}109$ y sube hasta $1{,}109$. Si eso es inaceptable, **PCHIP** (*piecewise cubic Hermite interpolating polynomial*, cúbicas de Hermite a trozos; en SciPy, `PchipInterpolator`) respeta la forma de los datos a cambio de continuidad solo hasta $s'$.

## La propiedad de mínima curvatura del spline natural, demostrada

El junquillo real minimiza su energía de flexión, $\int\kappa^2\,ds$, donde $\kappa=y''/(1+y'^2)^{3/2}$ es la curvatura. En $x$, eso es $\int y''^2/(1+y'^2)^{5/2}\,dx$. Si las pendientes son pequeñas, se **linealiza** a $\int y''^2\,dx$. El spline natural minimiza esta última, no la curvatura exacta.

**Teorema 7.15** (mínima curvatura). Sea $s$ el spline cúbico natural de los datos y $g\in C^2[a,b]$ cualquier función con $g(x_i)=y_i$. Entonces

$$
\int_a^b g''^2=\int_a^b s''^2+\int_a^b(g''-s'')^2 ,
$$

y por tanto $\int s''^2\le\int g''^2$, con igualdad solo si $g=s$.

**Demostración · [Teorema 7.15](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-minima).** Sea $e=g-s$. Desarrollando $g''^2=(s''+e'')^2$, basta ver que $\int s''e''=0$. Por partes,

$$
\int_a^b s''e''=\bigl[s''e'\bigr]_a^b-\int_a^b s'''e' .
$$

El primer término es cero porque $s''(a)=s''(b)=0$. En el segundo, $s'''$ vale una constante $c_i$ en cada tramo, así que

$$
\int_a^b s'''e'=\sum_{i=0}^{n-1}c_i\bigl(e(x_{i+1})-e(x_i)\bigr)=0,
$$

porque $e$ se anula en todos los nudos. Queda la identidad. Si hay igualdad, $\int e''^2=0$; como $e''$ es continua, $e''=0$, $e$ es lineal y se anula en dos puntos: $e=0$.

∎

**Corolario 7.16** (versión sujeta). El spline sujeto cumple lo mismo entre las $g\in C^2$ que interpolan y tienen $g'(a)=\alpha$, $g'(b)=\beta$.

**Demostración · [Corolario 7.16](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-minima-sujeto).** Ahora $e'(a)=e'(b)=0$, así que $[s''e']_a^b=0$. El resto es igual.

∎

Con los cuatro puntos de $\Phi$ en $0,1,2,3$: el natural tiene energía $0{,}0697$; la propia $\Phi$, $0{,}0705$; el polinomio cúbico por los cuatro puntos (que es el no-nudo), $0{,}0954$.

*Diagrama: **Pitágoras para curvas.** La energía de cualquier competidor es la del spline más la de la diferencia.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-9))

El no-nudo y el sujeto con otras pendientes quedan fuera de la competencia del teorema. «El más suave» solo significa esto: no «el más parecido a la función verdadera».

## Interpolación en dos variables: bilineal sobre una rejilla y tablas de doble entrada

Muchas tablas tienen dos entradas: una prima por edad y plazo, un cuantil (*quantile*) por grados de libertad y probabilidad. Sobre una rejilla (*grid*) se trabaja celda por celda. En la celda $[x_0,x_1]\times[y_0,y_1]$, con las fracciones $t=(x-x_0)/(x_1-x_0)$ y $u=(y-y_0)/(y_1-y_0)$, la **interpolación bilineal** (*bilinear interpolation*) es

$$
\begin{aligned}
B(x,y)={}&(1-t)(1-u)\,z_{00}+t(1-u)\,z_{10}\\
&+(1-t)\,u\,z_{01}+t\,u\,z_{11}.
\end{aligned}\tag{7.3}
$$

**Proposición 7.17** (existencia, unicidad y continuidad). $B$ es la única función de la forma $a+bx+cy+dxy$ que toma los cuatro valores en las esquinas. Las de celdas vecinas coinciden en el lado común.

**Demostración · [Proposición 7.17](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-bil).** $B$ tiene esa forma (en $t$ y $u$, que son afines en $x$ e $y$) y en cada esquina un peso vale $1$ y los otros $0$. Si dos funciones de esa forma coinciden en las esquinas, su diferencia en cada lado horizontal es de primer grado en $x$ con dos ceros, luego nula; para $x$ fijo es de primer grado en $y$ y se anula en $y_0$ e $y_1$, luego es cero. Por último, en un lado común, por ejemplo $t=1$, queda $B=(1-u)z_{10}+uz_{11}$: la interpolación lineal de los dos datos compartidos, igual desde las dos celdas.

∎

A pesar del nombre **no es lineal**: el término $dxy$ curva la superficie. Es continua entre celdas, con la derivada a saltos, como la quebrada. Los pesos son áreas:

*Diagrama: **Los cuatro pesos** son positivos, suman $1$ y cada uno es el área opuesta a su esquina.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-10))

**Teorema 7.18** (error de la bilineal). Sea $f$ con derivadas segundas continuas y la celda de lados $h$ (en $x$) y $k$ (en $y$). Entonces

$$
\lvert f-B\rvert\le\frac{h^2}{8}\max\lvert f_{xx}\rvert+\frac{k^2}{8}\max\lvert f_{yy}\rvert .
$$

**Demostración · [Teorema 7.18](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-bil-error).** Sean $L_x$ y $L_y$ la interpolación lineal en cada variable. Entonces $B=L_x(L_yf)$, y

$$
f-B=(f-L_xf)+L_x(f-L_yf).
$$

El primer término es a lo sumo $h^2\max\lvert f_{xx}\rvert/8$ por el [Teorema 7.8](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-lineal) aplicado en $x$. En el segundo, $f-L_yf$ está acotada por $k^2\max\lvert f_{yy}\rvert/8$ en los dos lados verticales, y $L_x$ es un promedio con pesos $1-t$ y $t$, que no aumenta el máximo.

∎

**Ejemplo 7.19** (un cuantil t entre renglones). La tabla de la $t$ de Student da, para $\nu=5$, $2{,}015$ ($p=0{,}95$) y $2{,}571$ ($p=0{,}975$); para $\nu=10$, $1{,}812$ y $2{,}228$. Para $\nu=7$ y $p=0{,}9625$ es $t=0{,}5$ y $u=0{,}4$, con pesos $0{,}3;\ 0{,}3;\ 0{,}2;\ 0{,}2$, y $B=2{,}1838$. El valor exacto es $2{,}0897$. El error, $0{,}09$, es grande porque la tabla es gruesa y el cuantil se curva mucho en $\nu$. Interpolando en $1/\nu$, como aconsejan muchas tablas, sale $2{,}1370$: mitad del error. **Elegir la variable** importa tanto como elegir el método.

> **Laboratorio interactivo: Bilineal sobre una rejilla: arrastra el punto dentro de una celda de una tabla de doble entrada y mira los cuatro pesos y el valor interpolado**
>
> Arrastra el punto hasta una esquina y mira los pesos. Compara el error en la celda de $\nu$ entre 5 y 10 con el de la celda entre 15 y 20, y cambia a $1/\nu$.
>
> Arrastra el punto. Cada esquina pesa lo que mide el rectángulo **opuesto**: su color y su letra lo identifican. Al interpolar en 1/ν, la altura dentro de cada celda se mide en 1/ν, y por eso el punto cambia de sitio.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-lab-5

> **En la práctica.** **Dónde viven estas ideas.** `CubicSpline` de SciPy ofrece estas condiciones de borde (no-nudo si no se pide otra cosa); `spline` de R ofrece la natural y, por defecto, la variante `fmm`, que ajusta una cúbica a los cuatro puntos de cada extremo. Las tipografías describen letras con trozos polinómicos (curvas de Bézier, cuadráticas en TrueType y cúbicas en PostScript), y el diseño por computadora usa **B-splines** (*basis splines*), una base de splines de soporte corto. Las curvas de tasas de interés se suelen construir con splines. La bilineal es uno de los modos habituales para escalar imágenes y leer texturas en las tarjetas gráficas; `RegularGridInterpolator` la aplica a rejillas de cualquier dimensión.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Halla la cúbica con $f(0)=1$, $f'(0)=0$, $f(1)=2$, $f'(1)=3$ con la tabla de nodos repetidos.

**Pista.** Los nodos son $0,0,1,1$; las casillas repetidas llevan la derivada.

**Solución.** Orden 1: $0$; $1$; $3$. Orden 2: $1$; $2$. Orden 3: $1$. Entonces $H=1+0\cdot x+1\cdot x^2+1\cdot x^2(x-1)=x^3+1$.

**Ejercicio 7.2** ★☆☆. ¿Qué paso necesita una tabla de $\Phi$ en $[0,3]$ para que la interpolación lineal se equivoque en menos de $5\cdot10^{-5}$? ¿Y la cúbica de Hermite, con $\max\lvert\Phi^{(4)}\rvert\approx0{,}5506$?

**Pista.** Despeja $h$ de las dos cotas.

**Solución.** Lineal: $h\le\sqrt{8\cdot5\cdot10^{-5}/0{,}241971}\approx0{,}0406$. Hermite: $h\le(384\cdot5\cdot10^{-5}/0{,}5506)^{1/4}=0{,}432$. La segunda tabla es diez veces más corta, pero trae dos columnas.

**Ejercicio 7.3** ★☆☆. Calcula a mano el spline natural por $(0,0)$, $(1,1)$, $(2,0)$.

**Pista.** Solo hay una incógnita, $M_1$.

**Solución.** $4M_1=6(\delta_1-\delta_0)=6(-1-1)$, así que $M_1=-3$. Por [(7.2)](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#eq:an07-trozo), en $[0,1]$: $s=-\tfrac12x^3+\tfrac32x$. En $[1,2]$, por simetría, $s(x)=s(2-x)$.

**Ejercicio 7.4** ★★☆. En la salida de `tasas.py`, las diferencias de segundas derivadas (sujeto menos natural) en las edades $30$ a $80$ son $0{,}005244$; $-0{,}000641$; $-0{,}002679$; $0{,}011359$; $-0{,}042756$; $0{,}159665$. Explica el patrón.

**Pista.** La diferencia de dos splines de los mismos datos es un spline que vale cero en todos los nudos. Calcula cocientes desde la derecha.

**Solución.** La diferencia cumple $M_{i-1}+4M_i+M_{i+1}=0$ en los nudos interiores. Sus soluciones son $Ar^i+Br^{-i}$ con $r=\sqrt3-2$. Desde la derecha, los cocientes son $0{,}159665/(-0{,}042756)=-3{,}73$, $-3{,}76$, $-4{,}24$: tienden a $1/r=-3{,}73$ donde domina el borde derecho, y se desvían hacia la izquierda, donde pesa la perturbación del otro extremo.

**Ejercicio 7.5** ★★☆. Sea $f$ un polinomio cúbico. ¿Qué splines de sus valores coinciden con $f$: sujeto (con $f'$ en los extremos), no-nudo, natural?

**Pista.** Usa la unicidad.

**Solución.** $f$ es un spline cúbico (un solo polinomio) que interpola. Cumple la condición sujeta y la no-nudo, así que por el [Teorema 7.13](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-unicidad) es el spline en ambos casos (no-nudo con $n\ge3$). Cumple la natural solo si $f''(a)=f''(b)=0$; como $f''$ es de primer grado, eso obliga a $f''=0$, es decir, $f$ lineal.

**Ejercicio 7.6** ★★☆. Demuestra que el spline no-nudo con $n=3$ (cuatro puntos) es el polinomio cúbico interpolante.

**Pista.** ¿Cuántos polinomios distintos quedan si $x_1$ y $x_2$ dejan de ser nudos?

**Solución.** En $x_1$ coinciden $s,s',s''$ y $s'''$ de dos cúbicas, luego son la misma. Igual en $x_2$. Entonces $s$ es una sola cúbica en todo el intervalo, que pasa por los cuatro puntos: el polinomio interpolante, único.

**Ejercicio 7.7** ★★★. Sea $s$ el spline sujeto de $f\in C^2$, con sus pendientes. Prueba que $\int(f''-s'')\,\ell=0$ para toda $\ell$ continua y lineal a trozos en los nudos, y deduce que $s''$ es la mejor aproximación de $f''$ en norma cuadrática entre esas funciones.

**Pista.** Integra por partes una vez y usa que $\ell'$ es constante en cada tramo.

**Solución.** Con $e=f-s$: $\int e''\ell=[e'\ell]_a^b-\int e'\ell'=0-\sum_i\ell'_i\bigl(e(x_{i+1})-e(x_i)\bigr)=0$. Como $s''$ es de esa clase, para otra $m$ de la clase se toma $\ell=s''-m$ y resulta $\int(f''-m)^2=\int e''^2+\int\ell^2\ge\int(f''-s'')^2$. Es una proyección ortogonal ([cap. 8](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html)).

**Ejercicio 7.8** ★★★. Para $f(x,y)=x^2+y^2$ en la celda $[0,h]\times[0,k]$, calcula el error máximo de la bilineal y compara con la cota.

**Pista.** La bilineal de una suma de funciones de una variable es la suma de sus lineales.

**Solución.** $B=hx+ky$, así que $B-f=x(h-x)+y(k-y)$, máximo en el centro: $h^2/4+k^2/4$. La cota da $2h^2/8+2k^2/8$, lo mismo: es óptima.

## Con la IA

### Prompt para la IA: Ponme a prueba: armar un spline

```
Dame cuatro puntos con abscisas no equiespaciadas. Yo escribiré el sistema de los momentos para el spline natural y lo resolveré. Señala mi primer error sin darme la solución completa.
```

### Prompt para la IA: Revisa mi demostración de mínima curvatura

```
Voy a explicar por qué el spline natural minimiza la integral del cuadrado de la segunda derivada. Pregúntame dónde uso cada hipótesis (interpolación, continuidad, condición natural) y qué pasaría sin ella.
```

## La idea clave

Un polinomio de grado alto hace que todos los datos tiren de toda la curva. Cortar el intervalo y usar cúbicas unidas con suavidad da un error que baja como $h^4$, se calcula resolviendo un sistema tridiagonal y, en el caso natural, es la curva que menos se dobla en el sentido linealizado. **Muchos polinomios de grado bajo bien pegados aproximan mejor que uno solo de grado alto.**

## Pruébate

### Pruébate

- **¿Qué se pone en la tabla de diferencias divididas cuando dos nodos coinciden?**
  Respuesta: La derivada: $f[x_i,x_i]=f'(x_i)$.
- **¿Cómo cambia el error de la interpolación lineal y el de Hermite cúbico al partir $h$ por la mitad?**
  Respuesta: Se divide por $4$ y por $16$.
- **¿Cuántas condiciones faltan para fijar un spline cúbico interpolante y de dónde salen?**
  Respuesta: Dos; de las condiciones de borde (natural, sujeto o no-nudo).
- **¿Por qué el sistema de los momentos tiene solución única?**
  Respuesta: Es estrictamente diagonal dominante.
- **¿Cuándo pierde orden el spline natural?**
  Respuesta: Cuando $f''$ no vale cero en un extremo: cerca de él el error es de orden $h^2$.
- **¿Qué minimiza el spline natural?**
  Respuesta: $\int s''^2$ entre las funciones $C^2$ que interpolan.
- **¿La interpolación bilineal es lineal?**
  Respuesta: No: es $a+bx+cy+dxy$, lineal en cada variable por separado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una base de B-splines y por qué su matriz de interpolación es de banda?
   Pista: busca «B-spline basis de Boor».
2. ¿Cómo logra PCHIP conservar la monotonía eligiendo las pendientes?
   Pista: busca «Fritsch Carlson monotone cubic interpolation».
3. ¿Qué es un spline de suavizado y en qué se diferencia de interpolar, cuando los datos tienen ruido?
   Pista: busca «smoothing spline».
4. ¿Qué es la interpolación bicúbica y por qué se usa al ampliar imágenes?
   Pista: busca «bicubic interpolation».

## Para saber más

### Para saber más

- [Hermite interpolation](https://en.wikipedia.org/wiki/Hermite_interpolation) · nodos repetidos y derivadas de orden superior, en inglés
- [Spline interpolation](https://en.wikipedia.org/wiki/Spline_interpolation) · el sistema de los splines cúbicos, en inglés
- [Tridiagonal matrix algorithm](https://en.wikipedia.org/wiki/Tridiagonal_matrix_algorithm) · el algoritmo de Thomas, en inglés
- [Bilinear interpolation](https://en.wikipedia.org/wiki/Bilinear_interpolation) · la fórmula y su uso en imágenes, en inglés
- [CubicSpline](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.CubicSpline.html) · las condiciones de borde en SciPy, en inglés
- [Optimal error bounds for cubic spline interpolation](https://doi.org/10.1016/0021-9045%2876%2990040-X) · Hall y Meyer, 1976: la constante 5/384, en inglés
- [splinefun de R](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/splinefun.html) · los métodos fmm y natural, en inglés
- [TrueType, capítulo 1](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM01/Chap1.html) · las curvas cuadráticas de las letras, en el manual de Apple, en inglés
- [Bézier en FontForge](https://fontforge.org/docs/techref/bezier.html) · cuadráticas de TrueType y cúbicas de PostScript, en inglés
- [PchipInterpolator](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.PchipInterpolator.html) · la cúbica que respeta la monotonía, en inglés
- [RegularGridInterpolator](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.RegularGridInterpolator.html) · interpolación sobre rejillas, en inglés
- [Interpolation, sección 3.3](https://dlmf.nist.gov/3.3) · fórmulas de interpolación de la biblioteca digital de funciones matemáticas del NIST (National Institute of Standards and Technology), en inglés
