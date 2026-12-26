---
titulo: "Ecuaciones no lineales de una variable"
curso: "Análisis numérico"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Ecuaciones no lineales de una variable

*Resolver f(x) = 0 sin fórmula es moverse a pasos hacia la respuesta. Un mismo método de Newton llega a la raíz en seis pasos o se escapa hasta un número de 261 cifras según dónde empiece. Este capítulo demuestra la bisección, el punto fijo, Newton y la secante, con su convergencia y su orden, corrige las raíces múltiples y termina calculando el cuantil (quantile) de la normal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html.

El material de Matemática está en proceso de curado: puede tener errores.

Se busca el número $x$ tal que $\Phi(x)=0{,}975$, donde $\Phi$ es la función de distribución normal estándar. No hay fórmula para despejarlo, así que se usa el método de Newton: se parte de un punto $x_0$, se sigue la tangente hasta la altura buscada y se repite.

Desde $x_0=1$ salen $1{,}5523612586$, $1{,}8474840499$, $1{,}9488434743$, $1{,}9598441223$, $1{,}9599639705$ y $1{,}9599639845$: seis pasos y el resultado ya no cambia. Desde $x_0=3$, casi a la misma distancia de la respuesta que $x_0=1$, salen $-2{,}34$, después $34{,}7$ y después $-7{,}14\cdot10^{260}$.

*Diagrama: **El mismo método, dos puntos de partida.** Desde $x_0=0$ las tangentes forman una escalera que llega a la raíz $1{,}959964$. Desde $x_0=3$ la primera tangente es casi horizontal y manda el iterado a $-2{,}34$; desde ahí se va a $34{,}7$ y a $-7\cdot10^{260}$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-1))

Este capítulo trata de esas dos preguntas: **cuándo** un método llega y **con qué rapidez**. La búsqueda de **raíces** (*root finding*) de una ecuación $f(x)=0$ se resuelve casi siempre así: se produce una sucesión $x_0,x_1,x_2,\dots$ que se acerca a una solución $x^*$ y se la corta cuando el error es aceptable. El **error** del paso $n$ es $e_n=x_n-x^*$, y el orden de convergencia mide cómo se achica ([cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html)). Los dibujos siguen la convención del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html): la función exacta en azul grueso, la aproximación en naranja a guiones y el segundo método en verde.

## La idea de Newton como tangente y la bisección como intervalos encajados vienen de Cálculo en una variable; aquí, su convergencia

De [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/04-derivada.html) vienen dos ideas. La primera: cerca de un punto, una función se parece a su recta tangente, y la raíz de la tangente es una buena candidata a raíz de la función. La segunda: si $f$ es continua en $[a,b]$ y $f(a)f(b)<0$, hay un $x^*$ en el intervalo con $f(x^*)=0$ (teorema de Bolzano, *Bolzano's theorem*); partiendo el intervalo por la mitad una y otra vez se obtienen intervalos encajados que la atrapan.

Las dos ideas tienen carácter opuesto. Los intervalos encajados **garantizan** el resultado pero avanzan despacio. La tangente avanza muy rápido **si** se parte cerca, y no promete nada si no. El mapa del capítulo ordena las decisiones.

*Diagrama: **Qué método usar.** Con dos puntos de signo opuesto hay garantía (bisección o Brent); con derivada y buen punto inicial, Newton; sin derivada, secante o Steffensen. Si la raíz es múltiple, hay que corregir.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-2))

## Bisección: convergencia garantizada y lineal, con la cota del error

> **Imagínalo así.** Buscar una palabra en un diccionario de papel: abres por la mitad, miras si la palabra va antes o después y te quedas con esa mitad. Cada vez que abres, el espacio que queda por revisar se reduce a la mitad, sea cual sea la palabra.

El método de **bisección** (*bisection*) parte de $[a_0,b_0]=[a,b]$ con $f(a)f(b)<0$. En cada paso calcula el punto medio $m_n=a_n+(b_n-a_n)/2$ y se queda con la mitad en cuyos extremos $f$ cambia de signo. Si $f(m_n)=0$, se ha terminado.

*Diagrama: **El algoritmo de bisección.** Solo necesita el signo de $f$. El punto medio se calcula como $a+(b-a)/2$, que en la máquina no se sale del intervalo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-3))

**Teorema 4.1** (convergencia de la bisección). Sea $f$ continua en $[a,b]$ con $f(a)f(b)<0$. Los intervalos $[a_n,b_n]$ tienen longitud $(b-a)/2^n$, contienen una raíz $x^*$ de $f$ y los puntos medios cumplen

$$
\lvert m_n-x^*\rvert\le\frac{b-a}{2^{n+1}}.\tag{4.1}
$$

Para que la longitud sea menor o igual que una tolerancia (*tolerance*) $\mathrm{tol}$ bastan $n\ge\log_2\dfrac{b-a}{\mathrm{tol}}$ pasos.

**Demostración · [Teorema 4.1](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-bisec).** Cada paso conserva una mitad, así que $b_n-a_n=(b-a)/2^n$, y conserva el cambio de signo (o encuentra un cero exacto). Los $a_n$ son no decrecientes y acotados por $b$, así que tienen un límite $x^*$; como $b_n-a_n\to0$, los $b_n$ tienden al mismo límite. Por continuidad, $f(a_n)f(b_n)\to f(x^*)^2$, y como $f(a_n)f(b_n)<0$ para todo $n$, resulta $f(x^*)^2\le0$, o sea $f(x^*)=0$. Además $x^*\in[a_n,b_n]$ para cada $n$, y el punto medio dista de cualquier punto del intervalo a lo sumo la mitad de su longitud: de ahí [(4.1)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-cota-bisec). Por último, $(b-a)/2^n\le\mathrm{tol}$ equivale a $2^n\ge(b-a)/\mathrm{tol}$.

∎

La cota no depende de $f$. Para $[0,4]$ y $\mathrm{tol}=10^{-10}$ hacen falta $\lceil\log_2(4\cdot10^{10})\rceil=36$ pasos, sea la ecuación fácil o difícil. Cada paso gana un bit, es decir unas $0{,}3$ cifras decimales. El error es **lineal** en promedio: la cota se multiplica por $C=\tfrac12$ en cada paso (el error real puede subir y bajar).

**Observación 4.2** (lo que la bisección no ve). Hace falta un cambio de signo. Una raíz doble, como la de $(x-1)^2$, no lo tiene. Y en la máquina conviene comparar signos, no el producto $f(a)f(b)$: con valores muy chicos el producto se vuelve cero por **subdesbordamiento** (*underflow*, [cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)).

Antes de mirar la curva, juega a ser la bisección.

> **Laboratorio interactivo: Bisección como juego: predice en qué mitad queda la raíz, mira encogerse el intervalo y compara las iteraciones con la cota log₂((b − a)/tol)**
>
> Arriba se ven los extremos del intervalo, con el signo de $f$, y el punto medio (línea a rayas). La curva está oculta: decide si la raíz está a la izquierda o a la derecha del punto medio y pulsa el botón. Abajo, cada barra es un intervalo, cada una la mitad de la anterior. La lectura da la cota de pasos para la tolerancia elegida; pulsa «Terminar sin apostar» para llegar al final y ver la curva. Cambia la ecuación y la tolerancia y comprueba que el número de pasos solo depende del ancho inicial y de la tolerancia.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-lab-1

## Iteración de punto fijo: el teorema de la contracción en un intervalo, demostrado

Muchas ecuaciones se pueden escribir como $x=g(x)$. Un número con $g(x^*)=x^*$ es un **punto fijo** (*fixed point*) de $g$, y la **iteración de punto fijo** (*fixed-point iteration*) es $x_{n+1}=g(x_n)$. Para resolver $\cos x=x$ basta apretar muchas veces la tecla del coseno (en radianes): desde $x_0=1$ salen $0{,}5403$, $0{,}8576$, $0{,}6543$, $0{,}7935$, …, acercándose a $0{,}739085$.

**Definición 4.3** (contracción). Una función $g\colon[a,b]\to[a,b]$ es una **contracción** (*contraction*) si existe $L<1$ con $\lvert g(x)-g(y)\rvert\le L\lvert x-y\rvert$ para todos $x,y\in[a,b]$. Si $g$ es derivable y $\lvert g'(x)\rvert\le L<1$ en todo el intervalo, el teorema del valor medio da esa desigualdad.

**Teorema 4.4** (la contracción en un intervalo). Sea $g\colon[a,b]\to[a,b]$ una contracción con constante $L$. Entonces:

1. $g$ tiene un único punto fijo $x^*$ en $[a,b]$;
2. para todo $x_0\in[a,b]$, la sucesión $x_{n+1}=g(x_n)$ converge a $x^*$, con $\lvert e_n\rvert\le L^n\lvert e_0\rvert$;
3. se cumplen las cotas

$$
\lvert x_n-x^*\rvert\le\frac{L^n}{1-L}\lvert x_1-x_0\rvert,
\qquad
\lvert x_n-x^*\rvert\le\frac{L}{1-L}\lvert x_n-x_{n-1}\rvert.\tag{4.2}
$$

**Demostración · [Teorema 4.4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-fijo).** *Existencia.* La función $h(x)=g(x)-x$ es continua, $h(a)=g(a)-a\ge0$ y $h(b)=g(b)-b\le0$, porque $g$ no sale de $[a,b]$. Por el valor intermedio, $h$ tiene un cero.

*Unicidad.* Si $s$ y $t$ son puntos fijos, $\lvert s-t\rvert=\lvert g(s)-g(t)\rvert\le L\lvert s-t\rvert$, y con $L<1$ esto obliga a $s=t$.

*Convergencia.* $\lvert x_{n+1}-x^*\rvert=\lvert g(x_n)-g(x^*)\rvert\le L\lvert x_n-x^*\rvert$. Por inducción, $\lvert e_n\rvert\le L^n\lvert e_0\rvert\to0$.

*Cota a priori.* $\lvert x_0-x^*\rvert\le\lvert x_0-x_1\rvert+\lvert x_1-x^*\rvert\le\lvert x_1-x_0\rvert+L\lvert x_0-x^*\rvert$, así que $\lvert e_0\rvert\le\lvert x_1-x_0\rvert/(1-L)$; se sustituye en $\lvert e_n\rvert\le L^n\lvert e_0\rvert$.

*Cota a posteriori.* $\lvert e_n\rvert\le L\lvert e_{n-1}\rvert\le L\bigl(\lvert x_{n-1}-x_n\rvert+\lvert e_n\rvert\bigr)$; se despeja $\lvert e_n\rvert$.

∎

La primera cota de [(4.2)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-cotas-fijo) sirve **antes** de calcular (cuántos pasos hacen falta); la segunda, **mientras** se calcula (cuándo parar). El caso general, en un espacio métrico completo, está en [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html).

*Diagrama: **La contracción.** La gráfica de $g=\cos$ no sale del cuadrado $[0,1]^2$, así que cruza la diagonal. Como $\lvert g'\rvert\le\operatorname{sen}1<1$, dos puntos cualesquiera se acercan al aplicar $g$: por eso solo hay un cruce.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-4))

**Ejemplo 4.5** (el coseno). En $[0,1]$, $g(x)=\cos x$ toma valores en $[\cos1,1]=[0{,}5403;\ 1]\subset[0,1]$ y $\lvert g'(x)\rvert=\operatorname{sen}x\le\operatorname{sen}1=0{,}8415=L$. Hay un único punto fijo, $x^*=0{,}7390851332$. Con $x_0=1$ se tiene $\lvert x_1-x_0\rvert=0{,}4597$, y la cota a priori garantiza un error menor que $10^{-6}$ con $n=87$. En realidad bastan $32$ pasos, porque cerca de $x^*$ la pendiente es $\operatorname{sen}x^*=0{,}6736$, menor que $L$.

El teorema pide que $g$ sea contracción en todo el intervalo. Cerca de un punto fijo basta mirar un número.

**Corolario 4.6** (atractores y repulsores). Sea $g$ de clase $C^1$ cerca de un punto fijo $x^*$. Si $\lvert g'(x^*)\rvert<1$, la iteración converge a $x^*$ desde todo $x_0$ suficientemente cercano, y $e_{n+1}/e_n\to g'(x^*)$. Si $\lvert g'(x^*)\rvert>1$, hay un entorno de $x^*$ del que la iteración sale, salvo que caiga exactamente en $x^*$.

**Demostración · [Corolario 4.6](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-local).** Si $\lvert g'(x^*)\rvert<1$, por continuidad hay $\delta>0$ y $L<1$ con $\lvert g'\rvert\le L$ en $I=[x^*-\delta,x^*+\delta]$. Para $x\in I$, $\lvert g(x)-x^*\rvert\le L\lvert x-x^*\rvert\le\delta$: $g$ lleva $I$ en $I$ y se aplica el [Teorema 4.4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-fijo). Además $e_{n+1}=g'(\xi_n)e_n$ con $\xi_n$ entre $x_n$ y $x^*$, así que $e_{n+1}/e_n\to g'(x^*)$. Si $\lvert g'(x^*)\rvert>1$, hay un entorno con $\lvert g'\rvert\ge L>1$, donde $\lvert g(x)-x^*\rvert\ge L\lvert x-x^*\rvert$: la distancia crece en progresión geométrica mientras no se salga.

∎

El signo de $g'(x^*)$ dice si el error cambia de lado en cada paso, y su módulo cuánto se achica. Con $\lvert g'(x^*)\rvert=1$ no se puede decidir, y con $g'(x^*)=0$ la convergencia es más que lineal. El dibujo de la iteración es la **telaraña** (*cobweb plot*): de $x_n$ se sube a la gráfica de $g$, se cruza a la diagonal y se vuelve a empezar; se usa mucho en [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html).

> **Laboratorio interactivo: La telaraña del punto fijo: cambia g(x) y el punto inicial y mira cuándo la iteración converge, oscila o diverge según |g′|**
>
> Elige $g$ en el menú y mueve $x_0$ y el número de iteraciones. A la izquierda, la escalera entre la gráfica de $g$ y la diagonal; a la derecha, la distancia al punto fijo en escala logarítmica. Con «$1+c(x-1)$», mueve $c=g'$ de $-1{,}6$ a $1{,}6$: la iteración diverge alternando, converge en espiral, converge en escalera y vuelve a divergir. Con la logística $rx(1-x)$, sube $r$ por encima de $3$. Con $2/x$ no hay ni convergencia ni divergencia.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-lab-2

## El método de Newton: convergencia cuadrática local, demostrada con Taylor

El **método de Newton** (*Newton's method*, también de Newton-Raphson) sustituye $f$ por su tangente en $x_n$ y toma la raíz de la tangente:

$$
x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}.\tag{4.3}
$$

Isaac Newton usó la idea para polinomios hacia 1669, y Joseph Raphson la publicó en 1690 en una forma más cercana a la actual.

**Teorema 4.7** (convergencia cuadrática local de Newton). Sea $f$ de clase $C^2$ cerca de $x^*$, con $f(x^*)=0$ y $f'(x^*)\neq0$ (raíz **simple**, *simple root*). Existe $\delta>0$ tal que, si $\lvert x_0-x^*\rvert\le\delta$, la sucesión [(4.3)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-newton) está definida, converge a $x^*$ y

$$
e_{n+1}=\frac{f''(\xi_n)}{2f'(x_n)}\,e_n^2,
\qquad
\lim_{n\to\infty}\frac{e_{n+1}}{e_n^2}=\frac{f''(x^*)}{2f'(x^*)},\tag{4.4}
$$

con $\xi_n$ entre $x_n$ y $x^*$ (el límite, si ningún $e_n$ es cero).

**Demostración · [Teorema 4.7](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-newton-local).** Se elige $\delta_0>0$ de modo que en $I=[x^*-\delta_0,x^*+\delta_0]$ se tenga $\lvert f'\rvert\ge\mu>0$ y $\lvert f''\rvert\le M$. Para $x_n\in I$, la fórmula de [Taylor](https://aaramirez.github.io/mate-calculo/07-taylor.html) alrededor de $x_n$, evaluada en $x^*$, dice

$$
0=f(x^*)=f(x_n)+f'(x_n)(x^*-x_n)+\frac{f''(\xi_n)}{2}(x^*-x_n)^2.
$$

Dividiendo por $f'(x_n)$ y usando que $x_n-f(x_n)/f'(x_n)=x_{n+1}$,

$$
0=x^*-x_{n+1}+\frac{f''(\xi_n)}{2f'(x_n)}\,e_n^2,
$$

que es la primera igualdad. Sea $K=M/(2\mu)$ y $\delta=\min\{\delta_0,\,1/(2K)\}$ (con $\delta=\delta_0$ si $K=0$). Si $\lvert e_n\rvert\le\delta$, entonces $\lvert e_{n+1}\rvert\le K\lvert e_n\rvert\cdot\lvert e_n\rvert\le\tfrac12\lvert e_n\rvert$. Así los iterados no salen del entorno y $e_n\to0$. Como $\xi_n$ queda entre $x_n$ y $x^*$, también $\xi_n\to x^*$, y la continuidad de $f'$ y $f''$ da el límite.

∎

**Cuadrática** quiere decir que el número de cifras correctas se duplica, más o menos, en cada paso. Con $\Phi(x)-0{,}975$ la constante es $\lvert f''/(2f')\rvert$; como $\varphi'(x)=-x\varphi(x)$, en la raíz vale $x^*/2=0{,}980$. Los errores desde $x_0=1$ lo muestran:

| $n$ | error $\lvert e_n\rvert$ | $\lvert e_{n+1}\rvert/\lvert e_n\rvert^2$ |
|---|---|---|
| 0 | $0{,}96$ | $0{,}44$ |
| 1 | $0{,}41$ | $0{,}67$ |
| 2 | $0{,}11$ | $0{,}89$ |
| 3 | $0{,}011$ | $0{,}98$ |
| 4 | $1{,}2\cdot10^{-4}$ | $0{,}98$ |
| 5 | $1{,}4\cdot10^{-8}$ |  |
| 6 | $4{,}4\cdot10^{-16}$ |  |

El paso 6 ya está en el nivel del redondeo, y ahí el cociente deja de tener sentido.

**Ejemplo 4.8** (la raíz de 2). Con $f(x)=x^2-2$, [(4.3)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-newton) es $x_{n+1}=\dfrac{x_n+2/x_n}{2}$. Desde $x_0=1$: $1{,}5$; $1{,}416666\ldots$; $1{,}4142156862$; $1{,}4142135623746899$. Es el caso $g'(x^*)=0$ del punto fijo, y se vuelve a mirar en el [cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html).

El teorema es **local**: dice que hay un entorno bueno, no cuál es. Desde $x_0=3$ se está fuera de él; para $\Phi(x)=0{,}975$, Newton converge (comprobado numéricamente) si $x_0$ está entre $-1{,}136$ y $2{,}913$. A veces la forma de $f$ da una garantía mayor.

**Proposición 4.9** (Newton sin escapes en un tramo cóncavo). Sea $f$ de clase $C^1$ en un intervalo, creciente con $f'>0$ y cóncava, con una raíz $x^*$, y sea $x_0<x^*$ del intervalo. Entonces $x_n$ es creciente, no pasa de $x^*$ y converge a $x^*$.

**Demostración · [Proposición 4.9](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-monotona).** Como $x_0<x^*$, $f(x_0)<0$, así que $x_1=x_0-f(x_0)/f'(x_0)>x_0$. La concavidad dice que la curva queda por debajo de su tangente: $0=f(x^*)\le f(x_0)+f'(x_0)(x^*-x_0)=f'(x_0)(x^*-x_1)$, y como $f'>0$, $x_1\le x^*$. Por inducción, $x_0\le x_n\le x_{n+1}\le x^*$. Una sucesión creciente y acotada converge, a un $s\le x^*$. Entonces $x_{n+1}-x_n=-f(x_n)/f'(x_n)\to0$, de modo que $f(s)/f'(s)=0$ y $s=x^*$.

∎

*Diagrama: **Por qué no puede escapar.** En un tramo cóncavo la curva está debajo de la tangente, así que la tangente llega al eje antes que la curva: $x_1$ queda entre $x_0$ y $x^*$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-5))

Como $\Phi$ es cóncava en $[0,\infty)$, para todo $p>\tfrac12$ Newton desde $x_0=0$ sube a la raíz sin escapar; por simetría, lo mismo pasa con $p<\tfrac12$.

> **Laboratorio interactivo: Newton en la gráfica: arrastra el punto inicial y mira las tangentes acercarse a la raíz, o escapar a otra**
>
> Elige $f$ en el menú y arrastra $x_0$ sobre el dibujo (o usa el deslizador). La tabla da los iterados, el valor de $f$ y la distancia a la raíz más cercana al último. Con $\Phi$ prueba $x_0=1$, $3$ y $2{,}9$. Con $x^3-2x+2$ desde $x_0=0$ los iterados alternan entre $0$ y $1$ para siempre. Con $\arctan x$, busca el valor de $x_0$ donde Newton pasa de converger a alejarse. Con $x^3-x$, mueve $x_0$ alrededor de $0{,}45$ y mira a qué raíz va.
>
> Arrastra sobre el dibujo (o mueve el deslizador) para cambiar x₀. Los números marcan los iterados sobre el eje.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-lab-3

## Secante y regula falsi: Newton sin derivada y el orden áureo

Newton pide $f'$, que a veces no se tiene. El **método de la secante** (*secant method*) la reemplaza por la pendiente de la cuerda entre los dos últimos puntos:

$$
x_{n+1}=x_n-f(x_n)\,\frac{x_n-x_{n-1}}{f(x_n)-f(x_{n-1})}.\tag{4.5}
$$

Cada paso cuesta **una** evaluación de $f$ (la otra ya se tenía), contra dos de Newton ($f$ y $f'$). Se escribe $f[u,v]=\dfrac{f(u)-f(v)}{u-v}$ para la pendiente de la cuerda y $f[u,v,w]=\dfrac{f[u,v]-f[v,w]}{u-w}$ para la **diferencia dividida** (*divided difference*) de segundo orden; si $f\in C^2$, el valor medio da $f[u,v]=f'(\eta)$ y $f[u,v,w]=f''(\zeta)/2$ con $\eta,\zeta$ entre los puntos (la teoría está en el [cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)).

**Teorema 4.10** (orden de la secante). Sea $f\in C^2$ cerca de una raíz simple $x^*$.

1. Mientras $x_{n-1}\neq x_n$ y la cuerda no sea horizontal,

$$
e_{n+1}=\frac{f[x_{n-1},x_n,x^*]}{f[x_{n-1},x_n]}\;e_n\,e_{n-1}.\tag{4.6}
$$

2. Si $x_0$ y $x_1$ están lo bastante cerca de $x^*$, la sucesión converge.
3. Si además $f''(x^*)\neq0$, con $\tau=\dfrac{1+\sqrt5}{2}=1{,}618\ldots$ y $C=\left\lvert\dfrac{f''(x^*)}{2f'(x^*)}\right\rvert$, y ningún $e_n$ es cero,

$$
\lim_{n\to\infty}\frac{\lvert e_{n+1}\rvert}{\lvert e_n\rvert^{\tau}}=C^{\,\tau-1}.
$$

**Demostración · [Teorema 4.10](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-secante-orden).** *(1)* De [(4.5)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-secante), y como $f(x_n)=f[x_n,x^*]\,e_n$,

$$
e_{n+1}=e_n-\frac{f(x_n)}{f[x_{n-1},x_n]}
=e_n\,\frac{f[x_{n-1},x_n]-f[x_n,x^*]}{f[x_{n-1},x_n]}.
$$

El numerador es $(x_{n-1}-x^*)\,f[x_{n-1},x_n,x^*]=e_{n-1}\,f[x_{n-1},x_n,x^*]$, por la definición de la segunda diferencia.

*(2)* En un entorno de $x^*$ el cociente de [(4.6)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-error-secante) está acotado por una constante $K$. Si $d_n=K\lvert e_n\rvert$, entonces $d_{n+1}\le d_nd_{n-1}$. Con $d_0,d_1\le q<1$ (y $q$ chico para no salir del entorno) resulta $d_n\le q^{F_n}$, con $F_0=F_1=1$ y $F_{n+1}=F_n+F_{n-1}$ los números de Fibonacci. Como $F_n\to\infty$, $d_n\to0$.

*(3)* Sea $C_n=\left\lvert f[x_{n-1},x_n,x^*]/f[x_{n-1},x_n]\right\rvert\to C>0$. Se define $y_n=\ln\lvert e_{n+1}\rvert-\tau\ln\lvert e_n\rvert$. Por [(4.6)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-error-secante), $\ln\lvert e_{n+1}\rvert=\ln\lvert e_n\rvert+\ln\lvert e_{n-1}\rvert+\ln C_n$, y por eso

$$
y_n=(1-\tau)\ln\lvert e_n\rvert+\ln\lvert e_{n-1}\rvert+\ln C_n .
$$

Como $\tau^2=\tau+1$, se cumple $(1-\tau)(-\tau)=1$, y lo anterior es $y_n=(1-\tau)\,y_{n-1}+\ln C_n$. Aquí $\lvert1-\tau\rvert=0{,}618<1$: es una recurrencia que contrae, con término independiente convergente, así que $y_n$ tiende a la solución de $y=(1-\tau)y+\ln C$, que es $y=\ln C/\tau$. Como $1/\tau=\tau-1$, al tomar exponencial queda el límite.

∎

El orden $\tau\approx1{,}618$ es el **orden áureo**: menor que el $2$ de Newton, pero con pasos a mitad de precio, de modo que, si $f'$ cuesta lo mismo que $f$, dos pasos de secante (orden $\tau^2\approx2{,}618$) rinden más que uno de Newton por el mismo trabajo. El precio es que tampoco garantiza nada lejos de la raíz: para $\Phi(x)=0{,}975$, desde $0$ y $3$ pasa por $2{,}86$; $-1{,}29$; $2{,}75$; $2{,}65$; $0{,}63$ antes de encarrilarse.

La **regula falsi** (*false position*) combina la cuerda con la garantía de la bisección: usa la secante entre los extremos de un intervalo con cambio de signo, y se queda con la parte que conserva el cambio.

**Proposición 4.11** (la regula falsi es lineal). Sea $f\in C^2$ con $f'>0$ y $f''>0$ en $[a,b]$ y $f(a)<0<f(b)$. La regula falsi deja fijo el extremo $b$, y sus aproximaciones $c_n$ crecen hacia $x^*$ con

$$
\frac{e_{n+1}}{e_n}\to 1-\frac{f'(x^*)}{f[x^*,b]}\in(0,1).
$$

**Demostración · [Proposición 4.11](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-regula).** Con $f$ convexa la cuerda queda por encima de la curva, así que en el corte $c$ de la cuerda se tiene $f(c)<0$: el nuevo intervalo es $[c,b]$, con $c>a$ y $c<x^*$. Por inducción $b$ no cambia y $c_n$ crece, acotada por $x^*$. La iteración es $c_{n+1}=g(c_n)$ con $g(x)=x-f(x)\dfrac{b-x}{f(b)-f(x)}$, continua; el límite $s$ cumple $g(s)=s$, o sea $f(s)=0$ y $s=x^*$. Derivando y usando $f(x^*)=0$,

$$
g'(x^*)=1-\frac{f'(x^*)(b-x^*)}{f(b)}=1-\frac{f'(x^*)}{f[x^*,b]}.
$$

La convexidad estricta da $0<f'(x^*)<f[x^*,b]$, así que $g'(x^*)\in(0,1)$, y por el [Corolario 4.6](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-local) ese es el límite del cociente.

∎

Si $f$ es cóncava y creciente, como $\Phi-0{,}975$ a la derecha de cero, el extremo fijo es $a$. En $[0,3]$ la constante vale $1-\varphi(x^*)\,x^*/0{,}475=0{,}759$: cada paso apenas quita una cuarta parte del error, **peor que la bisección**. La variante de Illinois corrige el defecto dividiendo por dos el valor de $f$ del extremo que se queda dos veces seguidas.

*Diagrama: **Secante y regula falsi.** Las mismas cuerdas al principio. La secante usa siempre los dos últimos puntos; la regula falsi conserva el extremo $2$ y avanza cada vez menos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-6))

La forma de ver el orden es dibujar el error del paso siguiente contra el actual en ejes logarítmicos: si $\lvert e_{n+1}\rvert\approx C\lvert e_n\rvert^q$, los puntos caen en una recta de pendiente $q$.

*Diagrama: **El orden es una pendiente.** Errores de $\Phi(x)=0{,}975$: regula falsi en $[0,3]$ (pendiente $1$), secante desde $0$ y $3$ (pendiente $1{,}62$) y Newton desde $0$ (pendiente $2$).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-7))

> **Laboratorio interactivo: Cuatro métodos frente a la misma ecuación: cifras correctas por iteración en una tabla que se llena paso a paso**
>
> Elige la ecuación y pulsa «Una iteración más». La tabla da las **cifras correctas** ($-\log_{10}$ del error relativo) de bisección, regula falsi, secante y Newton, y el dibujo, el error en escala logarítmica. Compara las curvas rectas de los métodos lineales con las que caen como un acantilado. Pasa a $\Phi(x)-0{,}975$, donde la secante da tumbos y la regula falsi casi no avanza. Recuerda contar evaluaciones: Newton gasta dos por iteración.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-lab-4

## Raíces múltiples: por qué Newton se vuelve lineal y cómo corregirlo

**Definición 4.12** (multiplicidad). $x^*$ es una raíz de **multiplicidad** $m$ (*multiplicity*) de $f$ si $f(x)=(x-x^*)^m h(x)$ con $h$ continua y $h(x^*)\neq0$. Si $m\ge2$ es una **raíz múltiple** (*multiple root*): $f'(x^*)=0$ y el teorema de Newton no se aplica.

**Teorema 4.13** (Newton en raíces múltiples). Sea $f(x)=(x-x^*)^mh(x)$ con $h$ de clase $C^3$, $h(x^*)\neq0$ y $m\ge2$, y $x_0$ cercano a $x^*$.

1. Newton converge linealmente, con $e_{n+1}/e_n\to 1-\dfrac1m$.
2. La iteración $x_{n+1}=x_n-m\,\dfrac{f(x_n)}{f'(x_n)}$ converge cuadráticamente.
3. Newton aplicado a $u=f/f'$ converge cuadráticamente, sin conocer $m$.

**Demostración · [Teorema 4.13](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-multiples).** Con $e=x-x^*$, $f'(x)=e^{m-1}\bigl(m\,h(x)+e\,h'(x)\bigr)$, así que

$$
u(x)=\frac{f(x)}{f'(x)}=\frac{e\,h(x)}{m\,h(x)+e\,h'(x)}.\tag{4.7}
$$

*(1)* El error de Newton es $e-u(x)=e\left(1-\dfrac{h}{m\,h+e\,h'}\right)$. El paréntesis tiende a $1-1/m$, que es menor que $1$: cerca de $x^*$ el error se multiplica por un factor menor que $1$, converge y el cociente tiende a $1-1/m$.

*(2)* El nuevo error es

$$
e-m\,u(x)=e\,\frac{m\,h+e\,h'-m\,h}{m\,h+e\,h'}=e^2\,\frac{h'(x)}{m\,h(x)+e\,h'(x)},
$$

y la fracción tiende a $h'(x^*)/\bigl(m\,h(x^*)\bigr)$: el error se eleva al cuadrado.

*(3)* Por [(4.7)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-u), $u$ es de clase $C^2$ cerca de $x^*$, $u(x^*)=0$ y $u'(x^*)=1/m\neq0$. Es una raíz simple de $u$, y se aplica el [Teorema 4.7](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-newton-local).

∎

La parte (2) exige saber $m$; si no se sabe, se puede estimar con el cociente de pasos sucesivos, que tiende a $1-1/m$. La parte (3) no lo pide, pero usa $f''$. La parte (1) avisa además de una trampa: como $e_n-e_{n+1}\approx e_n/m$, el error de $x_n$ es unas $m$ veces el paso que sale de él, y el de $x_{n+1}$, unas **$m-1$ veces** ese paso.

**Observación 4.14** (lo que se puede saber de una raíz múltiple). La máquina no calcula $f(x)$ sino un valor con un ruido del orden de $u$ ([cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)). En una raíz de multiplicidad $m$, $\lvert f(x)\rvert\approx\lvert h(x^*)\rvert\,\lvert e\rvert^m$ queda bajo ese ruido cuando $\lvert e\rvert$ es del orden de $u^{1/m}$: el signo calculado deja de informar. Con $u\approx1{,}1\cdot10^{-16}$, son $5\cdot10^{-6}$ para $m=3$ y $2\cdot10^{-3}$ para $m=6$. Por eso **un residuo (*residual*) $\lvert f(x_n)\rvert$ pequeño no prueba que se esté cerca** ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)).

*Diagrama: **Raíz múltiple contra ruido.** Las rectas $\lvert x-x^*\rvert^m$ en ejes logarítmicos se hunden en el ruido $u$ antes cuanto mayor es $m$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-8))

> **Laboratorio interactivo: Raíces múltiples: cambia la multiplicidad m de la raíz y mira cómo Newton pasa de cuadrático a lineal y cómo la corrección xₙ − m·f/f′ lo devuelve a cuadrático**
>
> La función es $(x-1)^m(x+2)$. Mueve $m$: con $m=1$ Newton es rápido; desde $m=2$ la curva naranja es una recta y el cociente de errores se acerca a $1-1/m$. Cambia después el factor $k$ de $x-k\,f/f'$ sin tocar $m$ y mira qué pasa si es menor o mayor que $m$. Marca «evaluar el polinomio expandido»: aparece la línea de puntos $u^{1/m}$, por debajo de la cual el cálculo es ruido.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-lab-5

## Métodos lentos y rápidos combinados: la idea del método de Brent y el método de Steffensen

El **método de Brent** (*Brent's method*, publicado por Richard Brent en 1973 sobre ideas de Dekker) une las dos virtudes. Mantiene siempre un intervalo con cambio de signo, y en cada paso propone un punto rápido: por **interpolación cuadrática inversa** (*inverse quadratic interpolation*), es decir la parábola $x=q(y)$ por los tres últimos puntos evaluada en $y=0$, o por secante si solo hay dos. Si el punto cae mal o avanza demasiado poco, toma el punto medio.

*Diagrama: **Interpolación cuadrática inversa.** La parábola acostada corta el eje en un solo punto, aquí $2{,}105$, más cerca de la raíz $1{,}960$ que la cuerda ($2{,}152$).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-9))

*Diagrama: **La idea de Brent.** Proponer rápido, aceptar solo si es seguro, y si no, biseccionar.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-10))

El resultado es seguro como la bisección (Brent probó que, en el peor caso, usa del orden del cuadrado de las evaluaciones de la bisección) y en funciones suaves es casi tan rápido como la secante. Es lo que hacen `scipy.optimize.brentq` y `uniroot` de R: para $\Phi(x)=0{,}975$ en $[0,4]$ usa $10$ evaluaciones, contra $37$ de la bisección con tolerancia $10^{-10}$.

El **método de Steffensen** (*Steffensen's method*, 1933) logra orden $2$ sin derivada, con dos evaluaciones de $f$ por paso:

$$
x_{n+1}=x_n-\frac{f(x_n)^2}{f\bigl(x_n+f(x_n)\bigr)-f(x_n)}.\tag{4.8}
$$

**Teorema 4.15** (Steffensen es cuadrático). Si $f\in C^2$ cerca de una raíz simple $x^*$ y $x_0$ está lo bastante cerca, [(4.8)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-steffensen) converge (cerca de $x^*$ el denominador solo se anula si ya se llegó) y $e_{n+1}/e_n^2\to\dfrac{(1+f'(x^*))\,f''(x^*)}{2f'(x^*)}$.

**Demostración · [Teorema 4.15](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-steff).** Sea $D=f[x_n,x_n+f(x_n)]$, la pendiente de la cuerda, que es el denominador dividido por $f(x_n)$; tiende a $f'(x^*)\neq0$ cuando $x_n\to x^*$. Entonces $e_{n+1}=e_n-f(x_n)/D=e_n\bigl(D-f[x_n,x^*]\bigr)/D$. Por la definición de segunda diferencia,

$$
D-f[x_n,x^*]=\bigl(x_n+f(x_n)-x^*\bigr)\,f[x^*,x_n,x_n+f(x_n)].
$$

Como $f(x_n)=f[x_n,x^*]\,e_n$, el paréntesis es $e_n\bigl(1+f[x_n,x^*]\bigr)$. Queda

$$
e_{n+1}=\frac{\bigl(1+f[x_n,x^*]\bigr)\,f[x^*,x_n,x_n+f(x_n)]}{D}\,e_n^2 .
$$

El coeficiente está acotado cerca de $x^*$, lo que da convergencia como en el [Teorema 4.7](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-newton-local), y su límite es el enunciado.

∎

Aplicado a $f(x)=g(x)-x$, Steffensen es la aceleración de Aitken del [cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html) aplicada a $x$, $g(x)$ y $g(g(x))$ y repetida desde el nuevo punto. Para $\cos x=x$ desde $x_0=1$, los errores son $0{,}26$; $0{,}011$; $1{,}8\cdot10^{-5}$; $4{,}9\cdot10^{-11}$: el punto fijo necesitaba $32$ pasos para $10^{-6}$. Como los demás métodos abiertos, puede fallar lejos de la raíz o si $f(x_n)$ es grande.

## El hilo del curso: el cuantil de la normal, resolviendo Φ(x) = p con Newton

**Observación 4.16** (El hilo). En el [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html) se evaluó $\Phi(x)$ con su serie y se vio dónde falla. Aquí se **invierte**: dado $p\in(0,1)$, se busca el **cuantil** $x^*=\Phi^{-1}(p)$, raíz de $f(x)=\Phi(x)-p$, con $f'(x)=\varphi(x)=e^{-x^2/2}/\sqrt{2\pi}$.

La iteración de Newton es

$$
x_{n+1}=x_n-\frac{\Phi(x_n)-p}{\varphi(x_n)},
$$

y con $x_0=0$ la [Proposición 4.9](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-monotona) asegura que converge para todo $p$. Para $p=0{,}975$ salen $1{,}190648$; $1{,}658624$; $1{,}892671$; $1{,}955809$; $1{,}959947$ y $1{,}959964$: el valor crítico del intervalo de confianza (*confidence interval*) del $95\,\%$, $1{,}959963984540$. Con $p$ cercano a $1$ los primeros pasos son lentos, porque $\varphi$ es muy chica allí.

Hay además una cuestión de condicionamiento ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)): como $\dfrac{dx}{dp}=\dfrac1{\varphi(x)}$, un error de redondeo en $\Phi$ se amplifica por $1/\varphi$. Para $p=1-10^{-10}$ (cuantil $6{,}3613409$), resolver $\Phi(x)=p$ con $\Phi(x)=\tfrac12\bigl(1+\operatorname{erf}(x/\sqrt2)\bigr)$ deja un error de $1{,}5\cdot10^{-8}$; resolver la **cola** $1-\Phi(x)=10^{-10}$ con $\tfrac12\operatorname{erfc}(x/\sqrt2)$, que no resta números cercanos a $1$, deja $4\cdot10^{-16}$. La raíz es la misma; la ecuación elegida no.

> **Laboratorio interactivo: El cuantil de la normal: elige p y mira a Newton resolver Φ(x) = p, con la tangente de cada paso y la tabla de residuos**
>
> Mueve $p$ y el punto inicial $x_0$ (también arrastrando sobre el dibujo). La tabla muestra cada iterado, el **residuo** $\Phi(x_n)-p$ y el tamaño del paso. Con $x_0=0$ los iterados avanzan hacia la raíz sin pasarse; con «desde 3» se escapan. Prueba $p=0{,}999$ y mira cuántos pasos más cuesta.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-lab-6

### Práctica (en la terminal): Bisección, Newton y secante para Φ(x) = 0,975, contra brentq y norm.ppf

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), activa el entorno.

```
# Windows
cd $HOME\numerico
.venv\Scripts\activate

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `cuantil.py` dentro de la carpeta.

```
import sys
import math
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import brentq
from scipy.special import ndtr
from scipy.stats import norm

sys.stdout.reconfigure(encoding="utf-8")
P = 0.975
RAIZ = norm.ppf(P)          # referencia
TOL = 1e-10
contador = 0

def f(x):                   # f(x) = Φ(x) − p, contando evaluaciones
    global contador
    contador += 1
    return ndtr(x) - P

def df(x):                  # f'(x) = φ(x)
    global contador
    contador += 1
    return math.exp(-x * x / 2) / math.sqrt(2 * math.pi)

def biseccion(a, b):
    fa = f(a)
    it = []
    while b - a > TOL:
        m = a + (b - a) / 2
        fm = f(m)
        it.append(m)
        if fa * fm <= 0:
            b = m
        else:
            a, fa = m, fm
    return it

def newton(x):
    it = [x]
    while True:
        paso = f(x) / df(x)
        x = x - paso
        it.append(x)
        if abs(paso) < TOL:
            return it

def secante(x0, x1):
    f0, f1 = f(x0), f(x1)
    it = [x0, x1]
    while abs(x1 - x0) > TOL:
        x0, x1 = x1, x1 - f1 * (x1 - x0) / (f1 - f0)
        f0, f1 = f1, f(x1)
        it.append(x1)
    return it

def orden(it):              # q ≈ ln(e3/e2) / ln(e2/e1) con los últimos errores que no son redondeo
    e = [abs(x - RAIZ) for x in it]
    e = [v for v in e if v > 1e-13]
    return [math.log(e[i + 1] / e[i]) / math.log(e[i] / e[i - 1]) for i in range(1, len(e) - 1)][-3:]

curvas = {}
for nombre, metodo in [("bisección [0, 4]", lambda: biseccion(0.0, 4.0)),
                       ("Newton desde 1", lambda: newton(1.0)),
                       ("secante desde 0 y 3", lambda: secante(0.0, 3.0))]:
    contador = 0
    it = metodo()
    curvas[nombre] = [abs(x - RAIZ) for x in it]
    print(f"{nombre:22s} x = {it[-1]:.15f}  evaluaciones = {contador:2d}  error = {abs(it[-1] - RAIZ):.1e}")
    if not nombre.startswith("bis"):
        print(" " * 23 + "órdenes estimados:", " ".join(f"{q:.2f}" for q in orden(it)))

x, info = brentq(f, 0.0, 4.0, xtol=1e-14, full_output=True)
print(f"{'brentq [0, 4]':22s} x = {x:.15f}  evaluaciones = {info.function_calls:2d}  error = {abs(x - RAIZ):.1e}")
print(f"{f'norm.ppf({P})':22s} x = {RAIZ:.15f}")

for nombre, e in curvas.items():
    plt.semilogy([max(v, 1e-17) for v in e], marker="o", label=nombre)
plt.xlabel("iteración")
plt.ylabel("error |x_n − x*|")
plt.legend()
plt.tight_layout()
plt.savefig("cuantil.png", dpi=120)
plt.show()
```

2. Ejecútalo con el entorno activado.

```
python cuantil.py
```

En esta máquina imprimió lo siguiente y guardó `cuantil.png` (las últimas cifras pueden cambiar con la versión de SciPy):

```
bisección [0, 4]       x = 1.959963984496426  evaluaciones = 37  error = 4.4e-11
Newton desde 1         x = 1.959963984540054  evaluaciones = 14  error = 2.2e-16
                       órdenes estimados: 1.80 1.96 2.00
secante desde 0 y 3    x = 1.959963984540053  evaluaciones = 18  error = 6.7e-16
                       órdenes estimados: 1.65 1.61 1.62
brentq [0, 4]          x = 1.959963984540054  evaluaciones = 10  error = 4.4e-16
norm.ppf(0.975)        x = 1.959963984540054
```

3. Cambia `P` a `0.9999` y vuelve a ejecutar. Newton desde $1$ necesita más pasos ($24$ evaluaciones en lugar de $14$) porque $\varphi$ es chica cerca del cuantil $3{,}719$, y los errores finales ya no llegan a $10^{-16}$: el redondeo de $\Phi$ se amplifica por $1/\varphi$.

**Qué observar:** los órdenes estimados se acercan a $2$ (Newton) y a $1{,}62$ (secante). La secante usa más evaluaciones que Newton porque su arranque es malo: los primeros pasos dan tumbos. `brentq` es el que menos evaluaciones gasta y además garantiza el resultado. Las evaluaciones de Newton cuentan $f$ y $f'$.

> **En la práctica.** **Dónde vive cada idea.** `scipy.optimize.brentq` y `uniroot` de R usan variantes del método de Brent; `scipy.optimize.newton` es Newton cuando se le da $f'$ y secante cuando no. Los cuantiles de las distribuciones, como los de la [transformada inversa](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html) en simulación, se calculan con aproximaciones racionales ([cap. 9](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html)) a veces seguidas de un paso de Newton para pulir. La tasa interna de retorno (*internal rate of return*) de un flujo de fondos es otra raíz de esta clase ([Matemática financiera](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html)).

## Ejercicios

**Ejercicio 4.1** ★☆☆. ¿Cuántos pasos de bisección en $[1,2]$ garantizan un intervalo de longitud a lo sumo $10^{-12}$? ¿Y si el intervalo es $[0,100]$?

**Pista.** Usa $n\ge\log_2\bigl((b-a)/\mathrm{tol}\bigr)$.

**Solución.** $\log_2(10^{12})=39{,}86$: $40$ pasos. Con $[0,100]$, $\log_2(10^{14})=46{,}51$: $47$ pasos. Un intervalo $100$ veces más ancho cuesta solo $7$ pasos más.

**Ejercicio 4.2** ★☆☆. Haz a mano dos pasos de Newton para $x^2-5=0$ desde $x_0=2$ y estima cuántas cifras correctas tiene $x_2$.

**Pista.** $x_{n+1}=(x_n+5/x_n)/2$. Compara con $\sqrt5=2{,}2360679775$.

**Solución.** $x_1=(2+2{,}5)/2=2{,}25$; $x_2=(2{,}25+2{,}2222222)/2=2{,}2361111$. El error de $x_2$ es $4{,}3\cdot10^{-5}$, relativo $1{,}9\cdot10^{-5}$: unas $4{,}7$ cifras. El de $x_1$ era $1{,}4\cdot10^{-2}$.

**Ejercicio 4.3** ★☆☆. Haz un paso de la secante para $\Phi(x)=0{,}975$ desde $x_0=0$ y $x_1=3$, con $\Phi(0)=0{,}5$ y $\Phi(3)=0{,}998650$.

**Pista.** Aplica [(4.5)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-secante) con $f=\Phi-0{,}975$.

**Solución.** $f(0)=-0{,}475$ y $f(3)=0{,}023650$. Entonces $x_2=3-0{,}023650\cdot\dfrac{3}{0{,}023650+0{,}475}=2{,}8577$. La cuerda casi no se movió: $f$ es muy plana a la derecha.

**Ejercicio 4.4** ★★☆. Una ejecución de Newton imprime estos errores: $0{,}300$; $0{,}200$; $0{,}133$; $0{,}0889$; $0{,}0593$. ¿Qué pasa y cómo lo corriges?

**Pista.** Calcula los cocientes $e_{n+1}/e_n$ y compara con $1-1/m$.

**Solución.** Los cocientes son $0{,}667$: convergencia lineal con $1-1/m=2/3$, o sea una raíz de multiplicidad $m=3$. Se corrige con $x_{n+1}=x_n-3f/f'$ o con Newton sobre $f/f'$. El error del último iterado es unas $m-1=2$ veces el último paso.

**Ejercicio 4.5** ★★☆. Para $x^3-x-1=0$ hay dos reescrituras: $x=(x+1)^{1/3}$ y $x=x^3-1$. ¿Cuál sirve para iterar en $[1,2]$? Demuéstralo.

**Pista.** Comprueba que la función lleva $[1,2]$ en sí mismo y acota la derivada.

**Solución.** $g(x)=(x+1)^{1/3}$ es creciente con $g([1,2])=[1{,}260;\ 1{,}442]\subset[1,2]$, y $g'(x)=\tfrac13(x+1)^{-2/3}\le\tfrac13 2^{-2/3}=0{,}21$. Es una contracción y la iteración converge a $1{,}3247180$, ganando más de media cifra por paso. La otra, $g(x)=x^3-1$, tiene $g'(x^*)=3x^{*2}=5{,}26>1$: por el [Corolario 4.6](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-local), repele.

**Ejercicio 4.6** ★★☆. Un programa imprime los errores de un método para $\cos x=x$: $5{,}40\cdot10^{-2}$; $2{,}79\cdot10^{-3}$; $3{,}42\cdot10^{-5}$; $2{,}11\cdot10^{-8}$; $1{,}59\cdot10^{-13}$. Estima el orden y di de qué método se trata.

**Pista.** $q\approx\ln(e_{n+1}/e_n)/\ln(e_n/e_{n-1})$.

**Solución.** Las tres estimaciones son $1{,}48$; $1{,}68$ y $1{,}60$, alrededor de $1{,}62$: es la secante. Newton daría valores cercanos a $2$ y un método lineal, cercanos a $1$.

**Ejercicio 4.7** ★★★. Demuestra que para $f(x)=x^2-a$ con $a>0$, Newton converge a $\sqrt a$ desde **todo** $x_0>0$.

**Pista.** Calcula $x_1-\sqrt a$ como un cuadrado, y mira el signo de $x_{n+1}-x_n$.

**Solución.** $x_{n+1}-\sqrt a=\dfrac{(x_n-\sqrt a)^2}{2x_n}\ge0$, así que desde $x_1$ se está en $x_n\ge\sqrt a$. Allí $x_{n+1}-x_n=(a-x_n^2)/(2x_n)\le0$. La sucesión decrece y está acotada por $\sqrt a$, luego converge a un $s\ge\sqrt a>0$ que cumple $s=(s+a/s)/2$, es decir $s^2=a$.

**Ejercicio 4.8** ★★★. Sea $f$ de clase $C^3$ con raíz simple $x^*$ y $f''(x^*)=0$. Demuestra que Newton tiene orden al menos $3$, con $e_{n+1}/e_n^3\to\dfrac{f'''(x^*)}{3f'(x^*)}$. Compruébalo con $\arctan x$.

**Pista.** El error de Newton es $e-f/f'=\bigl(e\,f'(x)-f(x)\bigr)/f'(x)$. Desarrolla $f$ y $f'$ alrededor de $x^*$.

**Solución.** Con $a=f'(x^*)$ y $c=f'''(x^*)$: $f(x)=ae+\tfrac c6e^3+o(e^3)$ y $f'(x)=a+\tfrac c2e^2+o(e^2)$. Entonces $e\,f'-f=\left(\tfrac c2-\tfrac c6\right)e^3+o(e^3)=\tfrac c3e^3+o(e^3)$, y al dividir por $f'\to a$ sale el límite. Para $\arctan$, $a=1$ y $c=-2$: $e_{n+1}\approx-\tfrac23e_n^3$.

## Con la IA

### Prompt para la IA: Ponme a prueba: qué método elegir

```
Dame cinco problemas de búsqueda de raíces con sus condiciones (si hay derivada, si hay cambio de signo, si la raíz puede ser múltiple, cuánto cuesta evaluar f). Yo diré qué método usaría y por qué. Corrige cada respuesta y señala la hipótesis de teorema que no verifiqué.
```

### Prompt para la IA: Revisa mi demostración de convergencia

```
Voy a escribir mi demostración de que una iteración de punto fijo concreta converge. Señala el primer paso que no está justificado, por ejemplo que g lleve el intervalo en sí mismo o que la cota de la derivada valga en todo el intervalo, sin darme la demostración corregida.
```

## La idea clave

Ningún método es a la vez seguro y rápido por sí solo. La bisección y la contracción prometen llegar, con un número de pasos que se puede calcular de antemano, pero ganan cifras de una en una o menos. Newton, la secante y Steffensen las multiplican, pero solo cerca de la raíz y si esta es simple. **Una raíz se encuentra con un método seguro para acercarse y uno rápido para terminar.**

## Pruébate

### Pruébate

- **¿Cuántas cifras decimales gana cada paso de bisección?**
  Respuesta: Unas $0{,}3$: un bit por paso.
- **¿Qué garantiza la convergencia del punto fijo en $[a,b]$?**
  Respuesta: Que $g$ lleve $[a,b]$ en sí mismo y sea una contracción, con $\lvert g'\rvert\le L<1$.
- **¿Qué significa que Newton sea cuadrático?**
  Respuesta: Que el error siguiente es proporcional al cuadrado del actual: las cifras correctas casi se duplican.
- **¿Por qué la regula falsi es lenta en una función convexa?**
  Respuesta: Un extremo queda fijo y la convergencia es lineal.
- **¿Cuál es el orden de la secante?**
  Respuesta: $(1+\sqrt5)/2\approx1{,}618$.
- **¿Basta que $\lvert f(x_n)\rvert$ sea diminuto para estar cerca de la raíz?**
  Respuesta: No: en una raíz múltiple o en una función muy plana el residuo es chico lejos de la raíz.
- **¿Qué hace Brent cuando la interpolación propone un punto malo?**
  Respuesta: Toma el punto medio del intervalo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dibujo aparece al colorear los puntos complejos según a qué raíz de $z^3-1$ lleva Newton?
   Pista: busca «Newton fractal».
2. ¿Cómo garantiza el teorema de Kantoróvich la convergencia de Newton mirando solo el punto inicial?
   Pista: busca «Kantorovich theorem Newton».
3. ¿Qué son los métodos de Halley y de Householder, de orden $3$ o más, y cuándo compensan?
   Pista: busca «Halley's method» y «Householder's method».
4. ¿Cómo calculan los procesadores raíces cuadradas y divisiones con Newton?
   Pista: busca «Newton-Raphson division» y «fast inverse square root».

## Para saber más

### Para saber más

- [Bisection method](https://en.wikipedia.org/wiki/Bisection_method) · el método, su cota y variantes, en inglés
- [Newton's method](https://en.wikipedia.org/wiki/Newton%27s_method) · historia, convergencia y casos en que falla, en inglés
- [Secant method](https://en.wikipedia.org/wiki/Secant_method) · la secante y su orden áureo, en inglés
- [Brent's method](https://en.wikipedia.org/wiki/Brent%27s_method) · cómo combina bisección, secante e interpolación inversa, en inglés
- [Steffensen's method](https://en.wikipedia.org/wiki/Steffensen%27s_method) · orden dos sin derivadas, en inglés
- [Ecuaciones no lineales, §3.8 de la biblioteca digital de funciones matemáticas](https://dlmf.nist.gov/3.8) · los métodos de este capítulo, del instituto de estándares de Estados Unidos, en inglés
- [scipy.optimize.brentq](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.brentq.html) · el método de Brent de SciPy, en inglés
- [uniroot en R](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/uniroot.html) · la búsqueda de raíces de R, en inglés
