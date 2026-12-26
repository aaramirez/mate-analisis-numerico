---
titulo: "Interpolación polinómica: Lagrange y Newton"
curso: "Análisis numérico"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Interpolación polinómica: Lagrange y Newton

*Veinte valores exactos de Φ, una curva suave que va de 0 a 1, y el polinomio que pasa por los veinte puntos sube hasta 3,72. Este capítulo construye el polinomio interpolante de tres maneras, demuestra cuánto se equivoca y enseña a elegir dónde poner los nodos para que no se desboque.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma $\Phi(x)$, la probabilidad normal acumulada, en el intervalo $[-8,8]$. Es una curva mansa: sube de 0 a 1 sin una sola ondulación. Calcula sus valores exactos en 5 puntos equiespaciados y traza el polinomio que pasa por ellos: se equivoca, a lo sumo, en $0{,}219$. Con más datos debería ser mejor. Con 10 puntos el error máximo es $0{,}613$. Con 20 es $2{,}72$: el «polinomio de probabilidad» llega a valer $3{,}72$ y $-2{,}72$.

*Diagrama: **Más datos, peor respuesta.** $\Phi$ (trazo grueso) y el polinomio de grado 19 que pasa por sus valores en 20 nodos equiespaciados (guiones). En el centro coinciden; cerca de los extremos el polinomio se desboca.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-1))

El polinomio pasa exactamente por los 20 puntos: el problema está **entre** ellos. Este capítulo explica por qué y cómo evitarlo. Los colores y las formas son los de todo el curso ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)): la función en trazo grueso, la aproximación con guiones, un segundo método en verde y los nodos como círculos negros.

## El problema de interpolar: n + 1 puntos y un polinomio de grado n

> **Imagínalo así.** Unir las estrellas de una constelación con un solo trazo sin esquinas. Pasar por todas es fácil; lo que el trazo hace entre dos estrellas lo decide la regla que uses para dibujar, no las estrellas.

Tienes una tabla: valores $y_0,\dots,y_n$ en puntos distintos $x_0,\dots,x_n$. Quieres un valor en un $x$ que no está en la tabla, o una función sencilla que la sustituya para derivarla ([cap. 10](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html)) o integrarla ([cap. 11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html)). Los polinomios son los candidatos naturales: se evalúan con sumas y productos, que es lo único que la máquina sabe hacer.

**Definición 6.1** (polinomio interpolante). Sean $x_0,\dots,x_n$ números distintos, los **nodos** (*nodes*), y $y_0,\dots,y_n$ sus **datos**. Un **polinomio interpolante** (*interpolating polynomial*) es un polinomio $p_n$ de grado a lo sumo $n$ tal que $p_n(x_i)=y_i$ para $i=0,\dots,n$. Si $y_i=f(x_i)$, se dice que $p_n$ interpola a $f$. **Interpolar** (*interpolate*) es evaluar $p_n$ entre los nodos; evaluarlo fuera del intervalo que los contiene es **extrapolar** (*extrapolate*).

Las cuentas cuadran: un polinomio de grado $\le n$ tiene $n+1$ coeficientes y hay $n+1$ condiciones. Dos puntos fijan una recta, tres una parábola (o una recta, si están alineados: por eso se dice «a lo sumo»).

*Diagrama: **Por tres puntos pasa una sola parábola**, pero infinitas cúbicas (guiones): a $p_2$ se le suma cualquier múltiplo de $\omega_3(x)=(x-x_0)(x-x_1)(x-x_2)$, que se anula en los tres nodos. Fijar el grado es lo que hace única la respuesta.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-2))

**Ejemplo 6.2** (interpolación lineal en la tabla de Φ). La **tabla de Φ** de este curso da $\Phi$ en $x=0(0{,}5)3$ (desde 0 hasta 3 con paso $0{,}5$) con cuatro decimales: 0,5000; 0,6915; 0,8413; 0,9332; 0,9772; 0,9938; 0,9987. Para $\Phi(1{,}2)$, la recta por $(1;\ 0{,}8413)$ y $(1{,}5;\ 0{,}9332)$ da

$$
0{,}8413+\frac{0{,}9332-0{,}8413}{0{,}5}\,(1{,}2-1)=0{,}87806 .
$$

El valor verdadero es $0{,}884930$: el error es $0{,}0069$.

**Observación 6.3** (El hilo). En los capítulos anteriores $\Phi$ se calculó con su serie ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)) y se invirtió con Newton ([cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)). Aquí solo se conoce su **tabla**, como en los apéndices de un libro de estadística, y hay que leer entre renglones. El [cap. 7](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html) pasa un spline por la misma tabla.

En el laboratorio, mueve los nodos y observa dos cosas: el error es siempre cero en ellos y lo que pasa entre ellos cambia mucho con su posición.

> **Laboratorio interactivo: Arrastra los nodos de interpolación y mira el polinomio y la curva de error cambiar en vivo**
>
> Empieza con la función de Runge y 6 nodos equiespaciados: el error máximo es $0{,}432692$. Arrastra los nodos para bajarlo. Después prueba $x^3-x/2$ con 4 o más nodos: ¿qué queda del error?
>
> Arrastra un nodo a lo ancho (su altura la fija la función) o usa los dos últimos controles.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-lab-1

## Existencia y unicidad, demostradas con la matriz de Vandermonde

Escribe $p_n(x)=a_0+a_1x+\dots+a_nx^n$. Las condiciones $p_n(x_i)=y_i$ son un sistema lineal en los coeficientes:

$$
\begin{pmatrix}1&x_0&\cdots&x_0^n\\ 1&x_1&\cdots&x_1^n\\ \vdots&&&\vdots\\ 1&x_n&\cdots&x_n^n\end{pmatrix}
\begin{pmatrix}a_0\\a_1\\\vdots\\a_n\end{pmatrix}=
\begin{pmatrix}y_0\\y_1\\\vdots\\y_n\end{pmatrix}.\tag{6.1}
$$

La matriz $V$ es la **matriz de Vandermonde** (*Vandermonde matrix*) de los nodos.

**Teorema 6.4** (determinante de Vandermonde)

$$
\det V(x_0,\dots,x_n)=\prod_{0\le i<j\le n}(x_j-x_i).
$$

**Demostración · [Teorema 6.4](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-det).** *Idea:* mirar el determinante como un polinomio en el último nodo y usar sus raíces.

Por inducción en $n$. Para $n=0$ los dos lados valen 1 (el producto vacío). Supón la fórmula cierta para $n$ nodos $x_0,\dots,x_{n-1}$ distintos y define $D(t)=\det V(x_0,\dots,x_{n-1},t)$. Al desarrollar por la última fila, $(1,t,\dots,t^n)$, se ve que $D$ es un polinomio en $t$ de grado a lo sumo $n$ y que el coeficiente de $t^n$ es el cofactor de esa posición, $\det V(x_0,\dots,x_{n-1})$.

Si $t=x_i$ con $i<n$, la matriz tiene dos filas iguales y $D(x_i)=0$. Así, $D$ tiene las $n$ raíces distintas $x_0,\dots,x_{n-1}$, y por tanto

$$
D(t)=\det V(x_0,\dots,x_{n-1})\,\prod_{i=0}^{n-1}(t-x_i).
$$

Con $t=x_n$ y la hipótesis de inducción queda el producto completo. Si los nodos anteriores no son distintos, los dos lados de la fórmula son cero.

∎

**Teorema 6.5** (existencia y unicidad). Para nodos distintos $x_0,\dots,x_n$ y datos cualesquiera hay **exactamente un** polinomio $p_n$ de grado $\le n$ con $p_n(x_i)=y_i$.

**Demostración · [Teorema 6.5](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-unico).** **Con Vandermonde.** Los nodos son distintos, así que ningún factor de [Teorema 6.4](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-det) es cero y $\det V\neq0$. El sistema [(6.1)](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#eq:an06-vandermonde) tiene una y solo una solución ([sistemas lineales](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html), [determinantes](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html)).

**Unicidad sin determinantes.** Si $p$ y $q$ cumplen las condiciones, $d=p-q$ tiene grado $\le n$ y se anula en $n+1$ puntos distintos. Un polinomio no nulo de grado $\le n$ tiene a lo sumo $n$ raíces, así que $d\equiv0$. La existencia sin determinantes sale de la fórmula de Lagrange de la sección siguiente.

∎

El teorema dice que el polinomio es **uno**. Lo que viene son distintas maneras de escribirlo; en aritmética exacta dan el mismo valor, y en la máquina no.

Resolver [(6.1)](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#eq:an06-vandermonde) es la peor de esas maneras. Cuesta del orden de $n^3$ operaciones y, en la base de las potencias $1,x,x^2,\dots$, la matriz está mal condicionada: las columnas $x^9$ y $x^{10}$ se parecen demasiado en $[-1,1]$. Su número de condición (*condition number*) $\kappa_2$ ([cap. 13](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html)) con nodos equiespaciados vale $63{,}8$ para grado 5, $1{,}4\cdot10^4$ para grado 10 y $8{,}3\cdot10^8$ para grado 20.

## La forma de Lagrange y la forma baricéntrica

La idea de Lagrange es construir primero las respuestas a las preguntas más simples: ¿qué polinomio vale 1 en $x_j$ y 0 en los demás nodos?

**Definición 6.6** (base de Lagrange). El $j$-ésimo **polinomio de Lagrange** (*Lagrange basis polynomial*) es

$$
L_j(x)=\prod_{k\neq j}\frac{x-x_k}{x_j-x_k}.
$$

*Diagrama: **La base de Lagrange** con nodos 0, 1, 2 y 3. Cada $L_j$ vale 1 en su nodo y 0 en los otros tres. Entre nodos puede ser negativo. La suma de los cuatro es 1.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-3))

**Proposición 6.7** (fórmula de Lagrange). El polinomio interpolante es $p_n(x)=\displaystyle\sum_{j=0}^ny_j\,L_j(x)$.

**Demostración · [Proposición 6.7](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-lagrange).** Cada $L_j$ tiene grado $n$. En $x=x_i$ con $i\neq j$ el producto contiene el factor $x_i-x_i=0$; en $x=x_j$ todos los factores valen 1. Así, $L_j(x_i)$ es 1 si $i=j$ y 0 si no, y la suma vale $y_i$ en $x_i$. Por [Teorema 6.5](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-unico), ese es $p_n$.

∎

**Ejemplo 6.8** (tres puntos a mano). Por $(0,1)$, $(1,3)$ y $(3,2)$, en $x=2$: $L_0(2)=\frac{(1)(-1)}{(-1)(-3)}=-\frac13$, $L_1(2)=\frac{(2)(-1)}{(1)(-2)}=1$ y $L_2(2)=\frac{(2)(1)}{(3)(2)}=\frac13$. Entonces $p_2(2)=-\frac13+3+\frac23=\frac{10}3$.

Tal cual está escrita, la fórmula cuesta del orden de $n^2$ operaciones **en cada** $x$. Se puede reorganizar para pagar $n^2$ una sola vez. Define $\omega_{n+1}(x)=\prod_{i=0}^n(x-x_i)$, el **polinomio nodal** (*nodal polynomial*), y los **pesos baricéntricos** (*barycentric weights*)

$$
w_j=\frac1{\prod_{k\neq j}(x_j-x_k)} .\tag{6.2}
$$

**Teorema 6.9** (fórmulas baricéntricas). Para $x$ distinto de los nodos,

$$
p_n(x)=\omega_{n+1}(x)\sum_{j=0}^n\frac{w_j}{x-x_j}\,y_j
\qquad\text{y}\qquad
p_n(x)=\frac{\displaystyle\sum_j\frac{w_j}{x-x_j}\,y_j}{\displaystyle\sum_j\frac{w_j}{x-x_j}} .
$$

**Demostración · [Teorema 6.9](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-bari).** Como $L_j(x)=w_j\prod_{k\neq j}(x-x_k)=\omega_{n+1}(x)\,\dfrac{w_j}{x-x_j}$, sumar $y_jL_j$ da la primera. Aplicada a los datos $y_j=1$, cuyo interpolante es la constante 1, da

$$
1=\omega_{n+1}(x)\sum_j\frac{w_j}{x-x_j}.
$$

Al dividir la primera fórmula por esta identidad, $\omega_{n+1}$ se cancela y queda la segunda.

∎

La segunda forma es la que usan las bibliotecas, como `scipy.interpolate.BarycentricInterpolator`: con los pesos calculados, cada evaluación cuesta del orden de $n$. Además, multiplicar todos los pesos por el mismo número no cambia el cociente. Para nodos equiespaciados bastan $w_j=(-1)^j\binom nj$, y para los de Chebyshev (que aparecen más abajo), $w_j=(-1)^j\operatorname{sen}\frac{(2j+1)\pi}{2n+2}$.

**Ejemplo 6.10** (los mismos tres puntos). Los pesos son $w_0=\frac13$, $w_1=-\frac12$, $w_2=\frac16$. En $x=2$, los cocientes $w_j/(x-x_j)$ valen $\frac16$, $-\frac12$, $-\frac16$. Numerador: $\frac16-\frac32-\frac13=-\frac53$. Denominador: $-\frac12$. Cociente: $\frac{10}3$.

### Dos cosas distintas: el problema y el algoritmo

¿Cuánto cambia el polinomio si los datos cambian un poco? Si $\tilde y_j=y_j+\delta_j$, entonces $\tilde p(x)-p(x)=\sum\delta_jL_j(x)$, así que

$$
\max_{[a,b]}\lvert\tilde p-p\rvert\le\Lambda_n\max_j\lvert\delta_j\rvert,
\qquad \Lambda_n=\max_{x\in[a,b]}\sum_{j=0}^n\lvert L_j(x)\rvert .\tag{6.3}
$$

$\Lambda_n$ es la **constante de Lebesgue** (*Lebesgue constant*): el número de condición del problema de interpolar ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)). Depende solo de los nodos.

| Número de nodos | 5 | 10 | 20 | 40 |
|---|---|---|---|---|
| $\Lambda$, equiespaciados | 2,2 | 18 | 5890 | $2{,}4\cdot10^9$ |
| $\Lambda$, de Chebyshev | 2,0 | 2,4 | 2,9 | 3,3 |

Con nodos equiespaciados $\Lambda_n$ crece exponencialmente, esencialmente como $2^n$. Con nodos de Chebyshev crece como un logaritmo. Una $\kappa_2(V)$ enorme no dice que interpolar sea difícil, sino que las potencias son una mala base. La forma baricéntrica es estable con nodos de Chebyshev; con nodos equiespaciados ningún algoritmo arregla un $\Lambda_n$ grande.

> **Laboratorio interactivo: Vandermonde frente a baricéntrica: sube el número de nodos y compara el número de condición de la matriz con la estabilidad de la fórmula baricéntrica**
>
> Los datos salen de un polinomio conocido, así que el error que ves es solo de cálculo. Sube los nodos con $T_{n-1}$, cambia a Chebyshev y compara los dos métodos. Después elige $x^3-x/2$: ¿un $\kappa$ grande garantiza un desastre?
>
> Los datos son los valores de un polinomio q de grado menor que n, así que el interpolante exacto es q: todo lo que se vea es error de cálculo. Tₙ₋₁(x) = cos((n − 1) arccos x) nunca pasa de 1 en valor absoluto en [−1, 1].
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-lab-2

Con nodos de Chebyshev y datos $T_{n-1}$, a los 45 nodos la baricéntrica se equivoca en el orden de $10^{-14}$ y Vandermonde en el orden de 1 (las cifras cambian con la máquina). Con los datos de la cúbica, en cambio, los dos aciertan: $\kappa$ mide el **peor** caso, y estos datos no lo son.

## La forma de Newton y las diferencias divididas

La fórmula de Lagrange tiene un defecto: si llega un punto nuevo, cambian todos los $L_j$. Newton escribe el polinomio de modo que cada punto **agregue un término** y deje los anteriores como estaban.

**Definición 6.11** (diferencia dividida). La **diferencia dividida** (*divided difference*) $f[x_0,\dots,x_k]$ es el coeficiente de $x^k$ del polinomio de grado $\le k$ que interpola a $f$ en $x_0,\dots,x_k$.

Como el polinomio es único, $f[x_0,\dots,x_k]$ no depende del **orden** de los nodos.

**Teorema 6.12** (forma de Newton)

$$
p_n(x)=\sum_{k=0}^nf[x_0,\dots,x_k]\prod_{i=0}^{k-1}(x-x_i).
$$

**Demostración · [Teorema 6.12](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-newton).** Por inducción. Para $n=0$, $p_0=f(x_0)=f[x_0]$. Sea $n\ge1$. La diferencia $d=p_n-p_{n-1}$ tiene grado $\le n$ y se anula en $x_0,\dots,x_{n-1}$, donde los dos interpolan lo mismo. Entonces $d(x)=c\,(x-x_0)\cdots(x-x_{n-1})$. El coeficiente de $x^n$ de $d$ es $c$, y también es el de $p_n$, porque $p_{n-1}$ no llega a ese grado. Luego $c=f[x_0,\dots,x_n]$.

∎

Falta calcular los coeficientes sin resolver nada.

**Teorema 6.13** (recurrencia de las diferencias divididas). $f[x_i]=f(x_i)$ y, para $k\ge1$,

$$
f[x_0,\dots,x_k]=\frac{f[x_1,\dots,x_k]-f[x_0,\dots,x_{k-1}]}{x_k-x_0}.
$$

**Demostración · [Teorema 6.13](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-recurrencia).** Sean $q$ el interpolante en $x_0,\dots,x_{k-1}$ y $r$ el interpolante en $x_1,\dots,x_k$. Considera

$$
s(x)=\frac{(x-x_0)\,r(x)-(x-x_k)\,q(x)}{x_k-x_0}.
$$

Tiene grado $\le k$. En $x_0$ vale $q(x_0)$; en $x_k$ vale $r(x_k)$; en un nodo intermedio $x_i$ vale $\frac{(x_i-x_0)-(x_i-x_k)}{x_k-x_0}f(x_i)=f(x_i)$. Así, $s$ es el interpolante en los $k+1$ nodos, y su coeficiente de $x^k$ es el de $r$ menos el de $q$, dividido por $x_k-x_0$.

∎

Los cálculos se ordenan en una **tabla triangular** (*divided difference table*):

*Diagrama: **Tabla de diferencias divididas** de la tabla de $\Phi$ en 0; 0,5; 1 y 1,5. Cada casilla usa sus dos vecinas de la izquierda. La diagonal de arriba da los coeficientes de Newton partiendo de $x=0$; la de abajo, partiendo de $1{,}5$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-4))

El programa no necesita guardar el triángulo: un solo arreglo que se sobrescribe **de abajo hacia arriba** basta. Si se recorriera de arriba hacia abajo, cada casilla usaría un valor ya cambiado.

*Diagrama: **El algoritmo.** Calcular los coeficientes cuesta del orden de $n^2$ operaciones; evaluar, del orden de $n$, anidando los productos como en Horner ([cap. 5](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html)).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-5))

En el laboratorio se agregan los puntos en el orden que quieras. Arranca con 1 y 1,5, el segmento del [Ejemplo 6.2](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-ej-recta), que da $0{,}87806$. Agrega $0{,}5$ y $2$: el cúbico da $0{,}884448$. Con los siete puntos, $0{,}884864$.

> **Laboratorio interactivo: Diferencias divididas: agrega puntos uno a uno y mira la tabla crecer en diagonal y el polinomio de Newton cambiar solo en su último término**
>
> Pulsa los botones en distinto orden. Cada punto añade una fila a la tabla y un término al polinomio; los anteriores no se tocan. Con los siete puntos, el coeficiente final no depende del orden.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-lab-3

## El error de interpolación: el teorema con el término f⁽ⁿ⁺¹⁾(ξ), demostrado

Entre los nodos, ¿cuánto se separa $p_n$ de $f$? La respuesta se parece al resto de [Taylor](https://aaramirez.github.io/mate-calculo/07-taylor.html).

**Teorema 6.14** (error de interpolación). Sea $f$ con $n+1$ derivadas en $[a,b]$, con nodos distintos en $[a,b]$, y sea $x\in[a,b]$. Existe $\xi$ en el menor intervalo que contiene a $x$ y a los nodos tal que

$$
f(x)-p_n(x)=\frac{f^{(n+1)}(\xi)}{(n+1)!}\,\omega_{n+1}(x).
$$

**Demostración · [Teorema 6.14](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-error).** *Idea:* fabricar una función con $n+2$ ceros y aplicar Rolle hasta que quede uno.

Si $x$ es un nodo, los dos lados son cero. Si no, $\omega_{n+1}(x)\neq0$; sea $K=\dfrac{f(x)-p_n(x)}{\omega_{n+1}(x)}$ y

$$
g(t)=f(t)-p_n(t)-K\,\omega_{n+1}(t).
$$

$g$ se anula en los $n+1$ nodos y, por la elección de $K$, también en $t=x$: tiene $n+2$ ceros distintos. Por el teorema de Rolle, entre dos ceros consecutivos hay un cero de $g'$; así $g'$ tiene al menos $n+1$, $g''$ al menos $n$, y $g^{(n+1)}$ al menos uno, $\xi$. Ahora, $p_n^{(n+1)}=0$ y $\omega_{n+1}^{(n+1)}=(n+1)!$, porque su término principal es $t^{n+1}$. Entonces

$$
0=g^{(n+1)}(\xi)=f^{(n+1)}(\xi)-K\,(n+1)!,
$$

y de ahí sale $K$.

∎

*Diagrama: **La cascada de Rolle** con tres nodos: $g$ tiene cuatro ceros (el hueco es el punto $x$), y cada derivada pierde a lo sumo uno.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-6))

El error tiene dos factores. El primero, $f^{(n+1)}(\xi)/(n+1)!$, depende de la **función**, y $\xi$ es desconocido: en la práctica se acota por el máximo de la derivada. El segundo, $\omega_{n+1}(x)$, depende solo de los **nodos**. Ese es el que se puede elegir.

**Ejemplo 6.15** (eˣ con tres nodos). Con nodos 0; 0,5 y 1, en $x=0{,}25$: $p_2(0{,}25)=1{,}271756$, $e^{0{,}25}=1{,}284025$ y el error es $0{,}012270$. Aquí $\omega_3(0{,}25)=0{,}046875$ y $f'''=e^x$ está entre $1$ y $e$ en $[0,1]$, así que el error debe estar entre $\frac{0{,}046875}6=0{,}0078$ y $\frac{0{,}046875\,e}6=0{,}0212$. Está.

**Corolario 6.16** (valor medio para diferencias divididas). Si $f$ tiene $n$ derivadas en un intervalo que contiene a $x_0,\dots,x_n$, hay un $\xi$ en él con $f[x_0,\dots,x_n]=\dfrac{f^{(n)}(\xi)}{n!}$.

**Demostración · [Corolario 6.16](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-medio).** $f-p_n$ tiene $n+1$ ceros; al aplicar Rolle $n$ veces, $(f-p_n)^{(n)}$ se anula en algún $\xi$. Y $p_n^{(n)}$ es la constante $n!\,f[x_0,\dots,x_n]$.

∎

Así, las diferencias divididas son derivadas medidas con datos. Además, si se agrega $x$ como nodo nuevo, la forma de Newton da $f(x)-p_n(x)=f[x_0,\dots,x_n,x]\,\omega_{n+1}(x)$: el **término siguiente** de la tabla estima el error.

> **Laboratorio interactivo: El término del error: mueve x entre los nodos y mira el producto ∏(x − xᵢ) y la cota con f⁽ⁿ⁺¹⁾ encerrar el error real**
>
> Empieza con $e^x$, 3 nodos y $x=0{,}5$. Mueve $x$: el error real queda siempre dentro del intervalo que da el teorema, y $f^{(n+1)}(\xi)$ cambia con $x$. Prueba la función de Runge y mira qué le pasa a la cota.
>
> Mueve x con el deslizador o arrastrando sobre la gráfica de ω.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-lab-4

### Por qué Φ converge, pero tarde

$\Phi$ es **entera** (*entire*: su serie converge en todas partes), y para ella la fórmula del error da una buena noticia. Sus derivadas son $\Phi^{(n+1)}=(-1)^nHe_n\,\varphi$, con $He_n$ los polinomios de Hermite, y la desigualdad de Cramér las acota por $0{,}44\sqrt{n!}$. En $[-8,8]$ cada factor de $\omega_{n+1}$ es a lo sumo 16, luego

$$
\lvert\Phi(x)-p_n(x)\rvert\le\frac{0{,}44\sqrt{n!}\,16^{n+1}}{(n+1)!}\;\xrightarrow[n\to\infty]{}\;0
$$

con **cualquier** colocación de nodos. Pero «tiende a cero» no dice cuándo: para $n=19$ la cota es del orden de $10^{14}$. Con nodos equiespaciados el error sube, con altibajos, hasta $3{,}6$ con 26 nodos y recién después baja ($1{,}23$ con 40). Con 60 nodos, en aritmética exacta, es $0{,}0097$; en doble precisión, varias décimas (cambia de una ejecución a otra). Con 100, exacto $1{,}5\cdot10^{-10}$ y en doble, del orden de $10^8$ o $10^9$ (con SciPy 1.18): la constante de Lebesgue amplifica el redondeo de los datos.

## Redes equiespaciadas: las fórmulas de Newton hacia adelante y hacia atrás

Las tablas impresas tienen paso constante $h$. Entonces las divisiones de la tabla se pueden sacar afuera y quedan puras restas.

**Definición 6.17** (diferencias hacia adelante y hacia atrás). Con $f_i=f(x_0+ih)$: $\Delta f_i=f_{i+1}-f_i$ y $\nabla f_i=f_i-f_{i-1}$. Las de orden $k$ se obtienen repitiendo la operación: $\Delta^kf_i=\Delta(\Delta^{k-1}f_i)$. Su álgebra es el tema del [cap. 12](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html).

**Proposición 6.18** (diferencias divididas con paso constante). $f[x_i,\dots,x_{i+k}]=\dfrac{\Delta^kf_i}{k!\,h^k}$.

**Demostración · [Proposición 6.18](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-dd-delta).** Por inducción en $k$; para $k=0$ no hay nada que probar. Con la recurrencia y $x_{i+k}-x_i=kh$,

$$
f[x_i,\dots,x_{i+k}]=\frac{\Delta^{k-1}f_{i+1}-\Delta^{k-1}f_i}{(k-1)!\,h^{k-1}\cdot kh}=\frac{\Delta^kf_i}{k!\,h^k}.
$$

∎

**Teorema 6.19** (fórmulas de Newton con paso constante). Con $x=x_0+sh$,

$$
p_n(x_0+sh)=\sum_{k=0}^n\frac{s(s-1)\cdots(s-k+1)}{k!}\,\Delta^kf_0 .
$$

Y con $x=x_n+sh$,

$$
p_n(x_n+sh)=\sum_{k=0}^n\frac{s(s+1)\cdots(s+k-1)}{k!}\,\nabla^kf_n .
$$

**Demostración · [Teorema 6.19](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-adelante).** En la forma de Newton con nodos $x_0,x_1,\dots$, el producto es $\prod_{i<k}(x-x_i)=h^ks(s-1)\cdots(s-k+1)$; con [Proposición 6.18](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-dd-delta) se cancelan las $h^k$.

Para la segunda, toma los nodos en el orden $x_n,x_{n-1},\dots$ (las diferencias divididas no dependen del orden). Entonces $\prod_{j<k}(x-x_{n-j})=h^ks(s+1)\cdots(s+k-1)$, y $f[x_{n-k},\dots,x_n]=\Delta^kf_{n-k}/(k!\,h^k)$, con $\Delta^kf_{n-k}=\nabla^kf_n$.

∎

**Hacia adelante** (*forward*) conviene al principio de la tabla y **hacia atrás** (*backward*) al final: así los primeros términos usan los puntos más cercanos.

**Ejemplo 6.20** (las dos puntas de la tabla de Φ). Con $h=0{,}5$, para $\Phi(0{,}25)$ es $s=0{,}5$ y las diferencias de arriba son $\Delta f_0=0{,}1915$, $\Delta^2f_0=-0{,}0417$, $\Delta^3f_0=-0{,}0162$. Con grado 3:

$$
0{,}5+0{,}5\,(0{,}1915)-0{,}125\,(-0{,}0417)+0{,}0625\,(-0{,}0162)=0{,}59995,
$$

contra $0{,}598706$. Para $\Phi(2{,}75)$, hacia atrás desde $x_n=3$ con $s=-0{,}5$, el grado 1 da $0{,}99625$; el 3, $0{,}99673$; el 6, $0{,}99733$; el valor es $0{,}997020$. En las puntas, más puntos no siempre ayudan.

Un error de redondeo en un dato se propaga por las diferencias altas y las hace crecer en vez de decrecer: es la señal para dejar de agregar términos ([cap. 12](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html)).

## El fenómeno de Runge y los nodos de Chebyshev

En 1901 Carl Runge mostró una función suave para la que subir el grado con nodos equiespaciados es catastrófico:

$$
r(x)=\frac1{1+25x^2},\qquad x\in[-1,1].
$$

Es el **fenómeno de Runge** (*Runge's phenomenon*). A diferencia de $\Phi$, $r$ tiene singularidades complejas en $\pm0{,}2\,i$, muy cerca del intervalo, y sus derivadas crecen como $(n+1)!\,5^{n+1}$. Con nodos equiespaciados el error **no tiende a cero** cerca de $\pm1$ (aproximadamente para $\lvert x\rvert>0{,}73$): crece sin límite.

El otro factor del error, $\omega_{n+1}$, sí está en nuestras manos. ¿Qué nodos hacen más pequeño su máximo?

**Definición 6.21** (polinomios y nodos de Chebyshev). El **polinomio de Chebyshev** (*Chebyshev polynomial*) $T_k$ es el que cumple $T_k(\cos\theta)=\cos k\theta$; satisface $T_0=1$, $T_1=x$ y $T_{k+1}=2xT_k-T_{k-1}$. Los **nodos de Chebyshev** (*Chebyshev nodes*) de primera clase son los ceros de $T_{n+1}$:

$$
x_k=\cos\frac{(2k+1)\pi}{2(n+1)},\qquad k=0,\dots,n.
$$

La recurrencia sale de $\cos(k+1)\theta+\cos(k-1)\theta=2\cos\theta\cos k\theta$, y muestra que $T_k$ es un polinomio de grado $k$, con coeficiente principal $2^{k-1}$ para $k\ge1$.

*Diagrama: **Proyectar ángulos iguales.** Los nodos de Chebyshev son las sombras de puntos repartidos parejo en una semicircunferencia: se apiñan en los bordes, justo donde el polinomio se desbocaba.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-7))

**Teorema 6.22** (el polinomio nodal de Chebyshev). Con los nodos de Chebyshev, $\omega_{n+1}=2^{-n}\,T_{n+1}$ y por tanto $\displaystyle\max_{[-1,1]}\lvert\omega_{n+1}\rvert=2^{-n}$.

**Demostración · [Teorema 6.22](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-omega).** $2^{-n}T_{n+1}$ tiene grado $n+1$, coeficiente principal 1 y los ceros $x_k$: es $\omega_{n+1}$. Y $\lvert T_{n+1}(\cos\theta)\rvert=\lvert\cos(n+1)\theta\rvert\le1$, con igualdad en $\theta=0$.

∎

Ningún polinomio de grado $n+1$ con coeficiente principal 1 tiene un máximo menor que $2^{-n}$ en $[-1,1]$; se demuestra en el [cap. 9](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html). Son, en ese sentido, los mejores nodos posibles para el factor $\omega$. En un intervalo $[a,b]$ se usan $\frac{a+b}2+\frac{b-a}2x_k$.

*Diagrama: **El factor que se puede elegir**, con 11 nodos. Equiespaciados: $\lvert\omega\rvert$ llega a $0{,}0085$ junto a los bordes. Chebyshev: todas las ondas miden lo mismo, $2^{-10}\approx0{,}00098$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-8))

> **Laboratorio interactivo: Runge contra Chebyshev: sube el grado con nodos equiespaciados y con nodos de Chebyshev y compara el error máximo**
>
> Empieza en grado 5 y sube. En grado 5 ganan los equiespaciados ($0{,}433$ contra $0{,}556$), y también en el 7; del 8 en adelante gana Chebyshev. Cambia a $\Phi$ en $[-3,3]$, $[-5,5]$ y $[-8,8]$, y a $\lvert x\rvert$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-lab-5

*Diagrama: **Error máximo contra grado.** Para Runge, equiespaciados diverge (de $0{,}43$ en grado 5 a $1{,}05\cdot10^5$ en grado 40) y Chebyshev converge ($2{,}9\cdot10^{-4}$). Para $\Phi$, equiespaciados sube antes de bajar.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-9))

Con Chebyshev, el error de Runge baja a razón geométrica: entre los grados 20 y 40 pasa de $0{,}0153$ a $0{,}000289$, un factor de $\approx1{,}22$ por grado, que es $0{,}2+\sqrt{1{,}04}$, un número fijado por la posición de las singularidades. No toda función es tan amable: con $\lvert x\rvert$, que no es derivable en 0, la convergencia es lenta. Y para Runge en grado 5 Chebyshev es **peor**: el teorema minimiza el máximo de $\omega$, no el error de cada función. Otra salida es renunciar a un solo polinomio y pegar varios de grado bajo: los splines del [cap. 7](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html). El pico de Runge vuelve al integrar ([cap. 11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html)).

### Práctica (en la terminal): Interpolar una tabla de Φ en [−8, 8] con SciPy

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), con el entorno activado.

```
# Windows
cd $HOME\numerico
.venv\Scripts\activate

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `tabla_phi.py`.

```
import sys
import numpy as np
import matplotlib.pyplot as plt
from scipy.interpolate import BarycentricInterpolator
from scipy.special import ndtr

sys.stdout.reconfigure(encoding="utf-8")

a = 8.0
t = np.linspace(-a, a, 20001)

def equiespaciados(n):
    return np.linspace(-a, a, n)

def chebyshev(n):
    k = np.arange(n)
    return -a * np.cos((2 * k + 1) * np.pi / (2 * n))

fig, ejes = plt.subplots(2, 1, sharex=True, figsize=(8, 7))
for eje, (nombre, nodos) in zip(ejes, [("equiespaciados", equiespaciados),
                                       ("de Chebyshev", chebyshev)]):
    print(f"Nodos {nombre}")
    for n in (5, 10, 20):
        x = nodos(n)
        p = BarycentricInterpolator(x, ndtr(x))
        error = np.abs(p(t) - ndtr(t))
        k = error.argmax()
        print(f"  n = {n:2d}: error máximo {error[k]:.3g} "
              f"en x = {abs(t[k]):.2f} (o su simétrico)")
        eje.semilogy(t, error + 1e-17, label=f"{n} nodos")
    eje.set_title(f"Nodos {nombre}")
    eje.set_ylabel("|p(x) − Φ(x)|")
    eje.set_ylim(1e-7, 10)
    eje.legend(loc="lower right")
ejes[1].set_xlabel("x")
fig.tight_layout()
plt.savefig("tabla_phi.png", dpi=120)
plt.show()
```

2. Ejecútalo con `python tabla_phi.py`. Con equiespaciados imprime los errores máximos 0,219, 0,613 y 2,72; con Chebyshev, 0,24, 0,0553 y 0,0021.

**Qué observar:** con nodos equiespaciados el error máximo sube con el número de nodos y se concentra junto a los bordes (en $\lvert x\rvert\approx7{,}8$ con 20). Con nodos de Chebyshev baja. Con 5 nodos Chebyshev todavía no gana. Cambia a 40 y 60 nodos y compara con lo dicho sobre el redondeo.

## Interpolación inversa: buscar el x de un valor dado de la tabla

¿Para qué $x$ vale $\Phi(x)=0{,}975$? El verdadero es $1{,}959964$. La **interpolación inversa** (*inverse interpolation*) es un truco barato: si $f$ es monótona, intercambia las columnas de la tabla y trata a $x$ como función de $y$. Luego evalúa en $y=0{,}975$. No hay que resolver ninguna ecuación.

Con los dos puntos que rodean al valor sale $1{,}975$. ¿Mejora con más? Con 3, 4, 5 y 6 puntos se obtiene $1{,}9710$; $1{,}9496$; $1{,}9508$ y $2{,}0101$. El último es el **peor**.

*Diagrama: **Cambiar los ejes cambia el problema.** $\Phi$ es plana cerca de 1; su inversa, en el mismo lugar, sube casi en vertical y sus nodos en $y$ quedan muy desparejos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-10))

La razón está en la fórmula del error, aplicada a $\Phi^{-1}$. Su derivada es $1/\varphi(x)$: vale $2{,}5$ en $y=0{,}5$ y $17$ en $y=0{,}975$, y se va a infinito cuando $y\to1$. $\Phi^{-1}$ tiene singularidades en $y=0$ y $y=1$, a un paso de los datos, y ningún polinomio en $y$ las imita. Los nodos tampoco se pueden elegir: son los de la tabla.

El otro camino es construir $p(x)$ sobre la tabla directa y **resolver** $p(x)=0{,}975$ con un método del [cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html). Con 6 puntos da $1{,}960520$, error $5{,}6\cdot10^{-4}$. Tampoco se puede esperar mucho más: un error de redondeo de $5\cdot10^{-5}$ en la tabla se divide por $\varphi(1{,}96)\approx0{,}058$ y se vuelve hasta $9\cdot10^{-4}$ en $x$. Ese es el [condicionamiento](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html) de invertir.

> **Laboratorio interactivo: Interpolación inversa: elige un valor de la tabla de Φ, intercambia los ejes y mira la estimación del x frente al verdadero según cuántos puntos uses**
>
> Empieza con $y=0{,}975$ y 2 puntos. Sube a 6 y mira la gráfica de abajo. Repite con $y=0{,}9$ y con $y=0{,}995$, y compara la inversa con resolver $p(x)=y$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-lab-6

La interpolación inversa de grado bajo, en cambio, es muy útil dentro de un buscador de raíces: con dos puntos es la secante y con tres es un ingrediente del método de Brent ([cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)).

> **En la práctica.** La forma baricéntrica es la base de [Chebfun](https://www.chebfun.org/), que representa funciones por sus valores en puntos de Chebyshev y opera con ellas como si fueran números. Fuera de los reales, la interpolación sobre cuerpos finitos sostiene los códigos de [Reed–Solomon](https://en.wikipedia.org/wiki/Reed%E2%80%93Solomon_error_correction) (discos compactos, códigos QR) y el [reparto de secretos de Shamir](https://en.wikipedia.org/wiki/Shamir%27s_secret_sharing), donde el secreto es $p(0)$ y se recupera con la fórmula de Lagrange.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Halla el polinomio interpolante de $(-1,2)$, $(0,1)$ y $(2,5)$ con la tabla de diferencias divididas.

**Pista.** Calcula $f[-1,0]$, $f[0,2]$ y después $f[-1,0,2]$.

**Solución.** $f[-1,0]=-1$, $f[0,2]=2$, $f[-1,0,2]=\frac{2-(-1)}3=1$. Entonces $p_2(x)=2-(x+1)+(x+1)x=x^2+1$.

**Ejercicio 6.2** ★☆☆. Al ejercicio anterior se le agrega el punto $(1,4)$. Halla $p_3$ sin rehacer las cuentas.

**Pista.** Con Newton solo falta un coeficiente y el nodo nuevo puede ir al final.

**Solución.** $f[2,1]=1$, $f[0,2,1]=-1$, $f[-1,0,2,1]=-1$. Así, $p_3(x)=x^2+1-(x+1)\,x\,(x-2)$. Comprobación: $p_3(1)=2+2=4$.

**Ejercicio 6.3** ★★☆. Acota el error al interpolar $\operatorname{sen}x$ con los nodos $0,\ \pi/4,\ \pi/2$ en $[0,\pi/2]$.

**Pista.** Con $x=\pi/4+th$ y $h=\pi/4$, $\omega_3=h^3\,t(t-1)(t+1)$.

**Solución.** El máximo de $\lvert t^3-t\rvert$ en $[-1,1]$ es $\frac2{3\sqrt3}$ (en $t=\pm1/\sqrt3$). Como $\lvert f'''\rvert\le1$, el error es a lo sumo $\frac{h^3}6\cdot\frac{2}{3\sqrt3}\approx0{,}0311$. El máximo real es $0{,}0235$.

**Ejercicio 6.4** ★★☆. Demuestra que $\sum_{j=0}^nx_j^m\,L_j(x)=x^m$ para $0\le m\le n$. ¿Qué dice con $m=0$?

**Pista.** ¿Qué polinomio interpola los datos $y_j=x_j^m$?

**Solución.** $x^m$ tiene grado $\le n$ y toma esos valores: por unicidad es el interpolante, y por la fórmula de Lagrange es la suma. Con $m=0$: $\sum L_j=1$.

**Ejercicio 6.5** ★★☆. Prueba que con nodos equiespaciados los pesos [(6.2)](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#eq:an06-pesos) son proporcionales a $(-1)^j\binom nj$.

**Pista.** Separa el producto en los $k<j$ y los $k>j$.

**Solución.** $\prod_{k\neq j}(x_j-x_k)=h^n\,j!\,(-1)^{n-j}(n-j)!$. Su inverso es $\dfrac{(-1)^{n-j}}{h^n\,n!}\dbinom nj$, proporcional a $(-1)^j\binom nj$.

**Ejercicio 6.6** ★★★. Demuestra que $f[x_0,\dots,x_n]=\sum_jw_j\,f(x_j)$ y deduce que $\sum_jw_j=0$ si $n\ge1$.

**Pista.** Mira el coeficiente de $x^n$ en la fórmula de Lagrange.

**Solución.** Cada $L_j$ tiene coeficiente principal $w_j$, así que el de $p_n$ es $\sum w_jf(x_j)$, que es la diferencia dividida por definición. Con $f\equiv1$ y $n\ge1$ el interpolante es la constante 1, sin término en $x^n$: $\sum w_j=0$.

**Ejercicio 6.7** ★★☆. Un programa imprime el error máximo para Runge:

`grado 20: equiespaciados 59.8223, Chebyshev 0.0153337`

`grado 40: equiespaciados 104668, Chebyshev 0.000289461`

Estima el factor por grado de cada familia y predice Chebyshev en grado 60.

**Pista.** Si el error es $C\rho^n$, el cociente entre los dos grados es $\rho^{20}$.

**Solución.** Equiespaciados: $(104668/59{,}82)^{1/20}\approx1{,}45$, crece. Chebyshev: $(0{,}000289/0{,}0153)^{1/20}\approx0{,}82$, es decir, se divide por $1{,}22$. En grado 60: $0{,}000289\cdot0{,}01888\approx5{,}5\cdot10^{-6}$.

**Ejercicio 6.8** ★★★. ¿Cuántos nodos de Chebyshev bastan en $[-1,1]$ para garantizar un error $\le10^{-6}$ al interpolar $e^x$?

**Pista.** Usa $\lvert f^{(n+1)}\rvert\le e$ y [Teorema 6.22](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-omega).

**Solución.** El error es a lo sumo $\dfrac{e}{(n+1)!\,2^n}$. Vale $8{,}4\cdot10^{-6}$ para $n=6$ y $5{,}3\cdot10^{-7}$ para $n=7$: bastan 8 nodos.

## Con la IA

### Prompt para la IA: Ponme a prueba: la tabla de diferencias

```
Dame cuatro puntos con números pequeños. Yo construiré la tabla de diferencias divididas y el polinomio de Newton. Después agrega un quinto punto y pídeme solo lo que cambia. Corrige cada casilla y dime en cuál me equivoqué primero.
```

### Prompt para la IA: Explícame el fenómeno de Runge con otro ejemplo

```
Explícame con una función distinta de 1/(1+25x²) por qué interpolar con nodos equiespaciados puede fallar. Separa el papel de las derivadas de la función y el del polinomio nodal, y di qué puedo comprobar yo en Python.
```

## La idea clave

Por $n+1$ puntos pasa exactamente un polinomio de grado $\le n$; Lagrange, la baricéntrica y Newton son tres maneras de escribirlo. Su error es el producto de algo que pone la función, $f^{(n+1)}(\xi)/(n+1)!$, por algo que ponen los nodos, $\omega_{n+1}(x)$. **El error de interpolar depende de la función y de dónde se ponen los nodos: los nodos se pueden elegir.**

## Pruébate

### Pruébate

- **¿Cuántos polinomios de grado $\le3$ pasan por 4 puntos con abscisas distintas?**
  Respuesta: Exactamente uno.
- **¿Y de grado $\le4$?**
  Respuesta: Infinitos: se suma cualquier múltiplo de $\omega_4$.
- **¿Qué ventaja tiene Newton sobre Lagrange al llegar un dato nuevo?**
  Respuesta: Se agrega un término y los anteriores no cambian.
- **¿Qué es $f[x_0,x_1]$?**
  Respuesta: La pendiente de la cuerda, $\frac{f(x_1)-f(x_0)}{x_1-x_0}$.
- **¿Qué factor del error depende de los nodos?**
  Respuesta: $\omega_{n+1}(x)$; el punto $\xi$ también, pero no se controla.
- **¿Una $\kappa$ enorme en la matriz de Vandermonde prueba que interpolar está mal condicionado?**
  Respuesta: No: eso lo mide la constante de Lebesgue, que con nodos de Chebyshev es pequeña.
- **¿Por qué la interpolación inversa de $\Phi$ empeora cerca de 1?**
  Respuesta: Porque $\Phi^{-1}$ tiene derivadas que crecen sin límite al acercarse a $y=1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los nodos de Chebyshev de segunda clase y por qué Chebfun los prefiere?
   Pista: busca «Chebyshev points of the second kind».
2. ¿Cómo se actualizan los pesos baricéntricos al agregar un nodo sin recalcularlos todos?
   Pista: está en el artículo de Berrut y Trefethen.
3. ¿Qué son los puntos de Leja y por qué el orden de los nodos importa en la forma de Newton con muchos puntos?
   Pista: busca «Leja points Newton interpolation».
4. ¿Cómo dice la teoría de variable compleja para qué funciones converge la interpolación equiespaciada?
   Pista: busca «Runge region potential theory interpolation».

## Para saber más

### Para saber más

- [Barycentric Lagrange Interpolation](https://people.maths.ox.ac.uk/trefethen/barycentric.pdf) · el artículo de Berrut y Trefethen en SIAM Review, en inglés
- [BarycentricInterpolator](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.BarycentricInterpolator.html) · la clase de SciPy de la práctica, en inglés
- [Runge's phenomenon](https://en.wikipedia.org/wiki/Runge%27s_phenomenon) · el fenómeno y sus remedios, en inglés; para leer más sobre dónde converge y dónde no, «On the Runge example», The American Mathematical Monthly 94 (Epperson, 1987)
- [Approximation Theory and Approximation Practice](https://www.chebfun.org/ATAP/) · la página del libro de Trefethen sobre Chebyshev, en inglés
- [DLMF, sección 3.3: interpolación](https://dlmf.nist.gov/3.3) · fórmulas de referencia del NIST, en inglés
