---
titulo: "Teoría de la aproximación: la norma cuadrática"
curso: "Análisis numérico"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Teoría de la aproximación: la norma cuadrática

*Un sistema de doce ecuaciones cuya solución son doce unos, y la computadora contesta 0,304 y 1,595 aunque su respuesta cumple las ecuaciones hasta la última cifra. Ese sistema aparece al buscar el polinomio que mejor aproxima una función. Este capítulo define qué es «la mejor» aproximación, demuestra que los polinomios pueden acercarse a cualquier función continua, y muestra que con polinomios ortogonales el mismo problema se vuelve doce divisiones sin peligro.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma la matriz de $12\times12$ con entradas $h_{ij}=1/(i+j-1)$, la **matriz de Hilbert** (*Hilbert matrix*), y como lado derecho $b$ la suma de cada fila. La solución del sistema $Hc=b$ se conoce de antemano: doce unos. Pídesela a `numpy.linalg.solve` y, en una máquina con doble precisión (*double precision*), las primeras tres componentes salen bien, y después llegan $1{,}004$; $0{,}973$; $1{,}119$; $0{,}671$; $1{,}595$; $0{,}304$; $1{,}509$… Las cifras exactas cambian con la biblioteca; el desastre, no. Lo raro es que el vector calculado $\hat c$ cumple las ecuaciones casi a la perfección: $\lVert b-H\hat c\rVert/\lVert b\rVert$ es del orden de $10^{-16}$.

*Diagrama: **Las doce componentes de la solución calculada** de $Hc=b$ (círculos naranjas) contra la verdadera, doce unos (línea azul). El **residuo** (*residual*) es diminuto; el error, no.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-diagrama-1))

Este sistema no es un capricho. Es el que hay que resolver para hallar el polinomio de grado $11$ que mejor aproxima una función en $[0,1]$, escrito con las potencias $1,x,\dots,x^{11}$. La salida es cambiar las potencias por otros polinomios, los **ortogonales**, con los que la misma pregunta se responde con doce divisiones independientes. La leyenda de colores es la del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html): exacto en azul continuo, aproximación principal en naranja a rayas, segundo método en verde, datos en círculos negros.

## Aproximar no es interpolar: normas, la mejor aproximación y su existencia

> **Imagínalo así.** Con las fotos de un viaje puedes pegar un hilo que pase por cada punto, aunque haya fotos movidas: eso es **interpolar**. O puedes trazar el camino más sencillo que quede cerca de todas: eso es **aproximar**. Para decir cuál camino es el más cercano hace falta primero decidir qué significa «cerca».

Interpolar ([cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)) exige $p(x_i)=y_i$. **Aproximar** (*approximation*) solo pide que la diferencia $f-p$ sea pequeña, y la medida de «pequeño» es una **norma** (*norm*): un número $\lVert g\rVert\ge0$ que vale cero solo si $g=0$, que cumple $\lVert\lambda g\rVert=\lvert\lambda\rvert\,\lVert g\rVert$ y la desigualdad triangular $\lVert g+h\rVert\le\lVert g\rVert+\lVert h\rVert$. Para funciones continuas en $[a,b]$ se usan tres:

$$
\begin{aligned}
\lVert g\rVert_1&=\int_a^b\lvert g(x)\rvert\,dx,\\
\lVert g\rVert_2&=\Bigl(\int_a^b g(x)^2\,dx\Bigr)^{1/2},\\
\lVert g\rVert_\infty&=\max_{[a,b]}\lvert g(x)\rvert .
\end{aligned}
$$

Con datos en puntos, las integrales son sumas y el máximo es el mayor valor absoluto. La norma $2$ es la de **mínimos cuadrados** (*least squares*) y es el tema de este capítulo; la norma $\infty$, del [cap. 9](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html).

Cambiar de norma cambia la respuesta. Para aproximar los datos $0,0,3$ por una sola constante $c$: la norma $\infty$ pide $c=1{,}5$ (el punto medio de los extremos), la norma $2$ pide $c=1$ (la media) y la norma $1$ pide $c=0$ (la mediana).

*Diagrama: **Una constante para tres datos, con tres normas.** Cada curva muestra el tamaño del error según $c$; el mínimo de cada una está en un sitio distinto.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-diagrama-2))

**Definición 8.1** (mejor aproximación). Sea $E$ un espacio con norma, $V$ un subespacio y $f\in E$. Un $p^*\in V$ es una **mejor aproximación** (*best approximation*) de $f$ en $V$ si $\lVert f-p^*\rVert\le\lVert f-p\rVert$ para todo $p\in V$.

**Teorema 8.2** (existencia). Si $V$ tiene dimensión finita, toda $f\in E$ tiene al menos una mejor aproximación en $V$.

**Demostración · [Teorema 8.2](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#an08-existencia).** Como $0\in V$, la mejor aproximación, si existe, está en $K=\{p\in V:\lVert f-p\rVert\le\lVert f\rVert\}$. $K$ no es vacío. Es acotado, porque $\lVert p\rVert\le\lVert p-f\rVert+\lVert f\rVert\le2\lVert f\rVert$, y es cerrado, porque $p\mapsto\lVert f-p\rVert$ es continua (por la desigualdad triangular, $\bigl\lvert\lVert f-p\rVert-\lVert f-q\rVert\bigr\rvert\le\lVert p-q\rVert$). En dimensión finita, cerrado y acotado implica **compacto** (*compact*; [compactos](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html); todas las normas de un espacio de dimensión finita son equivalentes). Una función continua en un compacto alcanza su mínimo en algún $p^*\in K$, y los $p$ fuera de $K$ son peores.

∎

La existencia sale de la compacidad; la **unicidad** depende de la norma.

**Proposición 8.3** (unicidad en la norma cuadrática). Si la norma viene de un producto interno (*inner product*), $\lVert g\rVert^2=\langle g,g\rangle$, la mejor aproximación es única.

**Demostración · [Proposición 8.3](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#an08-unicidad).** Sean $p$ y $q$ dos mejores aproximaciones con error $\mu$. La **ley del paralelogramo** (sale de desarrollar los productos) con $u=f-p$ y $v=f-q$ dice

$$
\Bigl\lVert\tfrac{u+v}2\Bigr\rVert^2+\Bigl\lVert\tfrac{u-v}2\Bigr\rVert^2=\frac{\lVert u\rVert^2+\lVert v\rVert^2}2=\mu^2 .
$$

Pero $\tfrac{u+v}2=f-\tfrac{p+q}2$ y $\tfrac{p+q}2\in V$, así que el primer término es al menos $\mu^2$. El segundo es entonces cero: $u=v$, es decir, $p=q$.

∎

En la norma $\infty$ la unicidad puede fallar (ejercicio 8), aunque para polinomios en un intervalo sí se cumple (cap. 9).

## El teorema de Weierstrass y la demostración con polinomios de Bernstein

¿Se puede acercar un polinomio tanto como se quiera a **cualquier** función continua, aunque tenga esquinas? Weierstrass demostró en 1885 que sí. En 1912 Sergei Bernstein dio una prueba que además **construye** el polinomio, con una idea de probabilidad.

**Definición 8.4** (polinomio de Bernstein). Para $f$ continua en $[0,1]$, el **polinomio de Bernstein** (*Bernstein polynomial*) de grado $n$ es

$$
B_nf(x)=\sum_{k=0}^n f\Bigl(\frac kn\Bigr)\,b_{k,n}(x),\qquad b_{k,n}(x)=\binom nk x^k(1-x)^{n-k}.
$$

Lee $b_{k,n}(x)$ así: si una moneda sale cara con probabilidad $x$ y la tiras $n$ veces, es la probabilidad de $k$ caras. $B_nf(x)$ es el **promedio** de $f(k/n)$ con esos pesos. La frecuencia $k/n$ casi siempre cae cerca de $x$, y por eso el promedio queda cerca de $f(x)$.

*Diagrama: **Los pesos de Bernstein en $x=0{,}3$.** Con $n$ grande casi toda la masa queda cerca de $x$; lo que cae fuera de la banda $\lvert k/n-x\rvert\le\delta$ es la parte que la demostración controla.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-diagrama-3))

**Lema 8.5** (las tres sumas). Para todo $x\in[0,1]$:

$$
\begin{aligned}
\sum_k b_{k,n}(x)&=1,\\
\sum_k \frac kn\,b_{k,n}(x)&=x,\\
\sum_k\Bigl(\frac kn-x\Bigr)^2 b_{k,n}(x)&=\frac{x(1-x)}n .
\end{aligned}
$$

**Demostración · [Lema 8.5](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#an08-momentos).** La primera es el binomio de Newton: $(x+(1-x))^n=1$. Para la segunda usa $k\binom nk=n\binom{n-1}{k-1}$: la suma $\sum k\,b_{k,n}$ vale $nx\sum_j b_{j,n-1}(x)=nx$. Del mismo modo, $\sum k(k-1)b_{k,n}=n(n-1)x^2$. Entonces

$$
\begin{aligned}
\sum(k-nx)^2b_{k,n}&=\sum\bigl[k(k-1)+k-2nxk+n^2x^2\bigr]b_{k,n}\\
&=n(n-1)x^2+nx-2n^2x^2+n^2x^2\\
&=nx(1-x).
\end{aligned}
$$

Se divide por $n^2$.

∎

**Teorema 8.6** (Weierstrass, por Bernstein). Si $f$ es continua en $[0,1]$, entonces $\lVert f-B_nf\rVert_\infty\to0$. Por tanto, en cualquier $[a,b]$ y para todo $\varepsilon>0$ hay un polinomio $q$ con $\lVert f-q\rVert_\infty<\varepsilon$.

**Demostración · [Teorema 8.6](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#an08-weierstrass).** Sean $M=\max\lvert f\rvert$ y $\eta>0$. Como $f$ es uniformemente continua, hay $\delta>0$ con $\lvert f(s)-f(t)\rvert<\eta/2$ si $\lvert s-t\rvert<\delta$. Por la primera suma,

$$
\lvert f(x)-B_nf(x)\rvert\le\sum_k\Bigl\lvert f(x)-f\Bigl(\frac kn\Bigr)\Bigr\rvert\,b_{k,n}(x).
$$

Separa los $k$ en dos grupos. Los **cercanos**, con $\lvert k/n-x\rvert<\delta$, aportan a lo sumo $\eta/2$. Los **lejanos** cumplen $1\le(k/n-x)^2/\delta^2$ y aportan a lo sumo

$$
2M\sum_{\text{lejanos}}b_{k,n}(x)\le\frac{2M}{\delta^2}\cdot\frac{x(1-x)}n\le\frac{M}{2n\delta^2},
$$

porque $x(1-x)\le\tfrac14$. Si $n>M/(\eta\,\delta^2)$, esto es menor que $\eta/2$. La cota no depende de $x$, así que la convergencia es uniforme. En $[a,b]$ se aplica lo anterior a $g(t)=f(a+(b-a)t)$; la composición de un polinomio con un cambio afín es un polinomio.

∎

La desigualdad de la demostración es la de Chebyshev de probabilidad aplicada a la moneda. Weierstrass tiene una versión más general en [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html) (teorema de Stone-Weierstrass).

> **Laboratorio interactivo: Polinomios de Bernstein: sube n y mira cómo la aproximación se pega, despacio, a una función continua con esquinas**
>
> Empieza en $n=10$ con $\lvert x-\tfrac12\rvert$: el error máximo es $0{,}1230$. Multiplica $n$ por $10$ dos veces y mira por cuánto se divide. Después cambia de función.
>
> El polinomio B_nf promedia los valores f(k/n) con los pesos de una moneda tirada n veces. Los puntos pequeños son esos valores (si n ≤ 60).
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-lab-1

La velocidad es el precio. Si $f$ cumple $\lvert f(s)-f(t)\rvert\le L\lvert s-t\rvert$, la desigualdad de Cauchy-Schwarz y la tercera suma dan

$$
\begin{aligned}
\lvert f(x)-B_nf(x)\rvert&\le L\sum_k\Bigl\lvert\frac kn-x\Bigr\rvert b_{k,n}\\
&\le L\sqrt{\sum_k\Bigl(\frac kn-x\Bigr)^2 b_{k,n}}\le\frac{L}{2\sqrt n}.
\end{aligned}\tag{8.1}
$$

Para $\lvert x-\tfrac12\rvert$ la esquina alcanza ese ritmo: el error en $\tfrac12$ es $0{,}1230$, $0{,}0398$ y $0{,}0126$ con $n=10$, $100$ y $1000$, muy cerca de $1/\sqrt{2\pi n}$. Para ganar una cifra hay que multiplicar el grado por $100$. Con funciones suaves mejora, pero poco: para $f(x)=x^2$ se calcula $B_nf(x)=x^2+x(1-x)/n$, error de orden $1/n$ con un polinomio que podía ser exacto. Por eso **Bernstein sirve para demostrar, no para calcular**. Su base, en cambio, está en el corazón del diseño por computadora.

*Diagrama: **Cuánto tarda Bernstein**, en ejes logarítmicos. Con la esquina, pendiente $-\tfrac12$; con $x^2$, pendiente $-1$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-diagrama-4))

## Mínimos cuadrados discretos: las ecuaciones normales y su mal condicionamiento

Ahora los datos son $m+1$ puntos $(x_i,y_i)$, con más puntos que incógnitas y quizá con ruido. Se elige una **base** $\varphi_0,\dots,\varphi_n$ (por ejemplo $\varphi_j(x)=x^j$) y se busca $p=\sum_jc_j\varphi_j$ que minimice

$$
S(c)=\sum_{i=0}^m\bigl(y_i-p(x_i)\bigr)^2=\lVert y-Ac\rVert_2^2,\qquad A_{ij}=\varphi_j(x_i).
$$

$A$ es la **matriz de diseño** (*design matrix*): una fila por dato y una columna por función de la base.

**Teorema 8.7** (ecuaciones normales). $c$ minimiza $S$ si y solo si

$$
A^{\mathsf T}A\,c=A^{\mathsf T}y .
$$

La solución es única si las columnas de $A$ son independientes; para polinomios de grado $n$, si hay al menos $n+1$ abscisas distintas.

**Demostración · [Teorema 8.7](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#an08-normales).** Sea $r=y-Ac$. Para cualquier desplazamiento $d$,

$$
\lVert y-A(c+d)\rVert^2=\lVert r\rVert^2-2\,d^{\mathsf T}A^{\mathsf T}r+\lVert Ad\rVert^2 .
$$

Si $A^{\mathsf T}r=0$, el lado derecho es al menos $\lVert r\rVert^2$: $c$ es mínimo. Si $A^{\mathsf T}r\ne0$, toma $d=t\,A^{\mathsf T}r$: la expresión vale $\lVert r\rVert^2-2t\lVert A^{\mathsf T}r\rVert^2+t^2\lVert AA^{\mathsf T}r\rVert^2$, menor que $\lVert r\rVert^2$ para $t>0$ pequeño. Unicidad: con columnas independientes, $A^{\mathsf T}Ac=0$ implica $\lVert Ac\rVert^2=0$ y $c=0$. Para monomios, $Ac=0$ significa que un polinomio de grado $\le n$ tiene $n+1$ raíces distintas, así que es nulo.

∎

La ecuación $A^{\mathsf T}(y-Ac)=0$ dice que el **residuo** es perpendicular a las columnas de $A$: $Ac$ es la proyección de $y$ sobre ellas. La geometría y las pseudoinversas están en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html).

**Ejemplo 8.8** (una recta por cuatro puntos). Con $(0,1)$, $(1,2)$, $(2,2)$, $(3,5)$ y base $1,x$:

$$
\begin{pmatrix}4&6\\6&14\end{pmatrix}\begin{pmatrix}c_0\\c_1\end{pmatrix}=\begin{pmatrix}10\\21\end{pmatrix}.
$$

La solución es $c_0=0{,}7$ y $c_1=1{,}2$, con residuos $0{,}3$; $0{,}1$; $-1{,}1$; $0{,}7$. Suman cero (la columna de unos) y también da cero $\sum x_ir_i$.

*Diagrama: **La recta de mínimos cuadrados** y sus residuos: se minimiza la suma de las **áreas** de los cuadrados, no la de los segmentos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-diagrama-5))

### Por qué las ecuaciones normales son peligrosas

El **número de condición** (*condition number*) en norma $2$ de una matriz con columnas independientes es $\kappa_2(A)=\sigma_{\max}/\sigma_{\min}$, donde $\sigma_{\max}$ y $\sigma_{\min}$ son el máximo y el mínimo de $\lVert Av\rVert_2$ con $\lVert v\rVert_2=1$. Mide cuánto puede amplificarse un error relativo ([cap. 13](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html)).

**Teorema 8.9** (las ecuaciones normales elevan la condición al cuadrado). Si las columnas de $A$ son independientes, $\kappa_2(A^{\mathsf T}A)=\kappa_2(A)^2$.

**Demostración · [Teorema 8.9](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#an08-cuadrado).** $M=A^{\mathsf T}A$ es simétrica, así que tiene una base ortonormal (*orthonormal*) de valores propios (*eigenvalues*) $\lambda_k$ con vectores $v_k$, y $\lambda_k=v_k^{\mathsf T}Mv_k=\lVert Av_k\rVert^2>0$. Para $v=\sum\alpha_kv_k$ unitario, $\lVert Av\rVert^2=v^{\mathsf T}Mv=\sum\lambda_k\alpha_k^2$, un promedio de los $\lambda_k$: su máximo es $\lambda_{\max}$ y su mínimo $\lambda_{\min}$. Luego $\kappa_2(A)^2=\lambda_{\max}/\lambda_{\min}$. Además $\lVert Mv\rVert^2=\sum\lambda_k^2\alpha_k^2$ tiene extremos $\lambda_{\max}^2$ y $\lambda_{\min}^2$, así que $\kappa_2(M)=\lambda_{\max}/\lambda_{\min}$.

∎

Si $\kappa_2(A)=10^k$, resolver las ecuaciones normales en doble precisión, con unas $16$ cifras, puede perder del orden de $2k$: con $k=8$ no queda nada. La alternativa es no formar nunca $A^{\mathsf T}A$: se usa la **factorización QR** (*QR factorization*) $A=QR$, con $Q$ de columnas ortonormales y $R$ triangular, y entonces $\lVert y-Ac\rVert^2$ es $\lVert Q^{\mathsf T}y-Rc\rVert^2$ más una constante, con $\kappa_2(R)=\kappa_2(A)$. Lo que hacen `numpy.linalg.lstsq` (con la descomposición en valores singulares, *singular values*) y `lm` de R (con $QR$) sigue esa regla. El modelo estadístico del ajuste está en [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/02-modelo-lineal-como-proyeccion.html).

Aun mejor que arreglar el algoritmo es arreglar la base. El mismo espacio de polinomios se puede escribir con monomios o con los polinomios de Legendre $P_k$ (se construyen más abajo) sobre $[-1,1]$: se lleva $x$ a $t\in[-1,1]$ con un cambio afín. En el laboratorio se ve cuánto cambia $\kappa$.

> **Laboratorio interactivo: Ajusta una nube de puntos con polinomios de grado creciente en la base de monomios y en la de Legendre, y mira el número de condición de cada sistema**
>
> Sube el grado con la nube en $[-1,1]$, donde ambas bases se portan bien al principio. Pasa a las edades $30$ a $80$ sin reescalar y mira cuándo las dos curvas dejan de coincidir.
>
> Los dos ajustes resuelven las ecuaciones normales AᵀA c = Aᵀy. Cambia solo la base. La referencia se calcula aparte con una factorización QR.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-lab-2

*Diagrama: **Cómo ajustar por mínimos cuadrados** sin perder cifras de más.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-diagrama-6))

## Mínimos cuadrados continuos y la matriz de Hilbert

Si en lugar de datos hay una función $f$ en $[a,b]$, se minimiza $\int_a^b\bigl(f-\sum c_j\varphi_j\bigr)^2dx$. El mismo argumento de las ecuaciones normales, con el **producto interno** $\langle g,h\rangle=\int_a^bgh\,w\,dx$ (con un peso $w>0$), da

$$
G\,c=d,\qquad G_{ij}=\langle\varphi_i,\varphi_j\rangle,\quad d_i=\langle\varphi_i,f\rangle.\tag{8.2}
$$

$G$ es la **matriz de Gram** (*Gram matrix*), simétrica y definida positiva (*positive definite*) si la base es independiente: $v^{\mathsf T}Gv=\lVert\sum v_j\varphi_j\rVert^2>0$ para $v\ne0$.

Con $\varphi_j=x^j$, $w=1$ y $[0,1]$, $G_{ij}=\int_0^1x^{i+j}dx=1/(i+j+1)$: la matriz de Hilbert (con índices desde $0$), que David Hilbert estudió en 1894 precisamente a propósito de esta pregunta.

**Ejemplo 8.10** (la parábola para la exponencial). Para $f(x)=e^x$ en $[0,1]$, $d=(e-1,\;1,\;e-2)$ y la solución de la matriz de Hilbert de orden $3$ es

$$
\begin{aligned}
c_0&=39e-105=1{,}012991,\\
c_1&=588-216e=0{,}851125,\\
c_2&=210e-570=0{,}839184 .
\end{aligned}
$$

Observa los factores: con $e\approx2{,}718$ (error $3\cdot10^{-4}$) saldrían $1{,}002$; $0{,}912$; $0{,}780$. Un dato con cuatro cifras da coeficientes con apenas una o dos.

Las columnas de la base de monomios se parecen demasiado entre sí en $[0,1]$: $x^8,x^9,x^{10}$ son casi la misma curva, y separar sus aportes pide restar números casi iguales ([cancelación](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), *cancellation*).

*Diagrama: **Por qué Hilbert está mal condicionada.** Arriba, potencias altas casi iguales; abajo, los polinomios de Legendre de los mismos grados, bien distintos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-diagrama-7))

El número de condición crece sin freno: $\kappa_2$ de orden $3$ es $524$; de orden $8$, $1{,}5\cdot10^{10}$; de orden $12$, $1{,}7\cdot10^{16}$ (calculados con $60$ cifras). Como la unidad de redondeo (*unit round-off*) es $u\approx10^{-16}$, desde el orden $13$ ni siquiera el número de condición calculado en doble precisión es de fiar: para el orden $14$ el verdadero es $1{,}85\cdot10^{19}$, y NumPy dice $6\cdot10^{17}$.

> **Laboratorio interactivo: La matriz de Hilbert: sube n y mira el número de condición dispararse y la solución calculada de Hc = b alejarse de la verdadera**
>
> Sube $n$ de uno en uno desde $4$. Vigila a la vez el residuo y el error: uno casi no se mueve y el otro explota.
>
> Se resuelve H c = b con eliminación y pivoteo, en doble precisión. La solución verdadera es c = (1, 1, …, 1).
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-lab-3

El residuo pequeño del experimento inicial no garantiza nada: cuando $\kappa$ es enorme, vectores muy distintos cumplen las ecuaciones casi igual de bien. Es un error hacia atrás (*backward error*) pequeño con un error hacia adelante (*forward error*) grande ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)); la cota que los une es del [cap. 13](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html).

## Polinomios ortogonales: Gram-Schmidt, la recurrencia de tres términos, Legendre y Chebyshev

Si la base cumpliera $\langle\varphi_i,\varphi_j\rangle=0$ para $i\ne j$, la matriz $G$ sería **diagonal** y [(8.2)](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#eq:an08-gram) se resolvería coeficiente por coeficiente: $c_j=\langle f,\varphi_j\rangle/\langle\varphi_j,\varphi_j\rangle$. Funciones así se llaman **ortogonales** (*orthogonal*). El procedimiento de **Gram-Schmidt** (*Gram-Schmidt process*) las fabrica a partir de $1,x,x^2,\dots$: a cada potencia se le restan sus proyecciones sobre las anteriores.

$$
p_k=x^k-\sum_{j<k}\frac{\langle x^k,p_j\rangle}{\langle p_j,p_j\rangle}\,p_j .\tag{8.3}
$$

**Proposición 8.11** (Gram-Schmidt). Cada $p_k$ es **mónico** (su coeficiente principal, *leading coefficient*, es $1$), de grado $k$ y ortogonal a todos los anteriores.

**Demostración · [Proposición 8.11](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#an08-gs-orto).** Por inducción. Si $p_0,\dots,p_{k-1}$ son mónicos y ortogonales, no son nulos y $\langle p_j,p_j\rangle>0$. Para $i<k$,

$$
\begin{aligned}
\langle p_k,p_i\rangle&=\langle x^k,p_i\rangle-\sum_{j<k}\frac{\langle x^k,p_j\rangle}{\langle p_j,p_j\rangle}\,\langle p_j,p_i\rangle\\
&=\langle x^k,p_i\rangle-\langle x^k,p_i\rangle=0 .
\end{aligned}
$$

Lo que se resta a $x^k$ tiene grado menor que $k$: $p_k$ es mónico de grado $k$ y no es nulo.

∎

El mismo argumento vale en [dimensión finita](https://aaramirez.github.io/mate-algebra-lineal-avanzada/08-gram-schmidt-y-proyecciones.html). Con $w=1$ en $[-1,1]$ salen $1,\;x,\;x^2-\tfrac13,\;x^3-\tfrac35x$.

> **Laboratorio interactivo: Gram-Schmidt animado: ortogonaliza 1, x, x², x³ en [−1, 1] paso a paso y mira aparecer los polinomios de Legendre**
>
> Avanza paso a paso. En cada resta se anula la proyección sobre uno de los polinomios anteriores. Al final, normaliza para que valgan $1$ en $x=1$ y cambia el peso.
>
> Cada paso resta a la potencia su proyección sobre un polinomio anterior. El último paso reescala todos para que valgan 1 en x = 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-lab-4

Calcular [(8.3)](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#eq:an08-gs) tal cual es caro e inestable. Hay un atajo:

**Teorema 8.12** (recurrencia de tres términos). Los polinomios ortogonales mónicos cumplen $p_0=1$, $p_1=x-\alpha_0$ y, para $k\ge1$,

$$
p_{k+1}=(x-\alpha_k)\,p_k-\beta_k\,p_{k-1},
$$

con

$$
\alpha_k=\frac{\langle xp_k,p_k\rangle}{\langle p_k,p_k\rangle},\qquad\beta_k=\frac{\langle p_k,p_k\rangle}{\langle p_{k-1},p_{k-1}\rangle}.
$$

**Demostración · [Teorema 8.12](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#an08-tres).** $xp_k-p_{k+1}$ tiene grado $\le k$, porque los dos son mónicos de grado $k+1$; se escribe como $\sum_{j\le k}a_jp_j$, con $a_j=\langle xp_k-p_{k+1},p_j\rangle/\lVert p_j\rVert^2$. Como $p_{k+1}$ es ortogonal a $p_j$, $a_j=\langle xp_k,p_j\rangle/\lVert p_j\rVert^2$. Aquí está la clave: $\langle xp_k,p_j\rangle=\langle p_k,xp_j\rangle$. Si $j<k-1$, $xp_j$ tiene grado $<k$ y es ortogonal a $p_k$: $a_j=0$. Para $j=k-1$, $xp_{k-1}=p_k+(\text{grado}<k)$, así que $\langle p_k,xp_{k-1}\rangle=\lVert p_k\rVert^2$ y $a_{k-1}=\beta_k$. Y $a_k=\alpha_k$.

∎

Solo hacen falta los **dos** anteriores. La misma recurrencia sirve sobre un conjunto de puntos, con sumas en lugar de integrales.

### Legendre

**Definición 8.13** (polinomios de Legendre). Los **polinomios de Legendre** (*Legendre polynomials*) son

$$
P_k(x)=\frac1{2^kk!}\,\frac{d^k}{dx^k}(x^2-1)^k .
$$

**Teorema 8.14** (ortogonalidad y norma). $P_k(1)=1$, y en $[-1,1]$ con $w=1$,

$$
\int_{-1}^1P_jP_k\,dx=0\ (j\ne k),\qquad\int_{-1}^1P_k^2\,dx=\frac{2}{2k+1}.
$$

**Demostración · [Teorema 8.14](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#an08-leg-orto).** Sea $u=(x^2-1)^k$: se anula con orden $k$ en $\pm1$, así que sus derivadas de orden $<k$ valen cero allí. Para $q$ de grado $<k$, integrando por partes $k$ veces sin términos de borde, $\int u^{(k)}q=(-1)^k\int u\,q^{(k)}=0$. Entonces $P_k$ es ortogonal a todo polinomio de grado menor, en particular a $P_j$.

Norma: el coeficiente principal de $P_k$ es $a_k=(2k)!/(2^kk!^2)$, y $\int P_k^2=a_k\int P_kx^k$. Integrando por partes como antes, $\int P_kx^k=\frac{(-1)^kk!}{2^kk!}\int u=2^{-k}\int_{-1}^1(1-x^2)^k\,dx$. Para calcularla, sea $I_k=\int_{-1}^1(1-x^2)^k\,dx$, con $I_0=2$. Al integrar por partes, el término de borde es cero, y con $x^2=1-(1-x^2)$ queda

$$
\begin{aligned}
I_k&=2k\int_{-1}^1x^2(1-x^2)^{k-1}\,dx\\
&=2k\,(I_{k-1}-I_k).
\end{aligned}
$$

Luego $I_k=\frac{2k}{2k+1}\,I_{k-1}$ y, al iterar,

$$
I_k=2\prod_{j=1}^k\frac{2j}{2j+1}=\frac{2^{2k+1}\,k!^2}{(2k+1)!} .
$$

Al multiplicar por $2^{-k}$ y por $a_k$ queda $2/(2k+1)$.

$P_k(1)$: por la regla de Leibniz para $(x-1)^k(x+1)^k$, en $x=1$ solo sobrevive la derivada que gasta las $k$ sobre $(x-1)^k$: $k!\,2^k$.

∎

Como $P_k=a_kp_k$, donde $p_k$ es el mónico, la recurrencia con $\alpha_k=0$ (por paridad) y $\beta_k=k^2/(4k^2-1)$ se traduce en

$$
(k+1)P_{k+1}=(2k+1)\,x\,P_k-k\,P_{k-1}.
$$

Así se evalúan $P_k(x)$ en la práctica. Los primeros son $1$, $x$, $\tfrac12(3x^2-1)$ y $\tfrac12(5x^3-3x)$.

### Chebyshev

Con el peso $w(x)=1/\sqrt{1-x^2}$ salen los **polinomios de Chebyshev** (*Chebyshev polynomials*) $T_k(\cos\theta)=\cos k\theta$, que ya usamos para elegir nodos en el [cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html). Con $x=\cos\theta$, $dx/\sqrt{1-x^2}=-d\theta$ y

$$
\int_{-1}^1T_jT_k\,w\,dx=\int_0^\pi\cos j\theta\,\cos k\theta\,d\theta=\begin{cases}0&j\ne k,\\ \pi&j=k=0,\\ \pi/2&j=k\ge1.\end{cases}
$$

Su recurrencia es $T_{k+1}=2xT_k-T_{k-1}$. Su propiedad de ser los mónicos más pequeños en norma $\infty$ es del [cap. 9](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html).

### Los ceros

**Teorema 8.15** (ceros de los polinomios ortogonales). $p_k$ tiene $k$ raíces reales, distintas, en el interior de $(a,b)$.

**Demostración · [Teorema 8.15](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#an08-ceros).** Sean $x_1,\dots,x_m$ los puntos de $(a,b)$ donde $p_k$ **cambia de signo**, y $q=\prod(x-x_i)$. Si $m<k$, $q$ tiene grado menor que $k$ y $\langle p_k,q\rangle=0$. Pero $p_kq$ no cambia de signo y no es idénticamente nulo, así que $\int p_kq\,w\ne0$: contradicción. Luego $m\ge k$, y un polinomio de grado $k$ no tiene más de $k$ raíces: son exactamente $k$, simples y en $(a,b)$.

∎

Esos ceros son los nodos de la cuadratura (*quadrature*) de Gauss ([cap. 11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html)).

*Diagrama: **Ceros de los polinomios de Legendre**, de grado $1$ a $8$: todos dentro de $(-1,1)$ y amontonados hacia los extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-diagrama-8))

### Práctica (en la terminal): Hilbert contra Legendre: cuántas cifras se pierden

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), con el entorno activado, guarda el programa como `hilbert.py` y ejecútalo. El programa resuelve $Hc=b$ para los órdenes $2$ a $14$, ajusta un polinomio conocido (todos los coeficientes $1$) con las ecuaciones normales en monomios y con `legfit` en Legendre, y cuenta cifras correctas.

```
# Windows (PowerShell)
cd $HOME\numerico
.venv\Scripts\Activate.ps1
python hilbert.py

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
python hilbert.py
```

```
import sys
import numpy as np
import matplotlib.pyplot as plt
from numpy.polynomial import legendre, polynomial

sys.stdout.reconfigure(encoding="utf-8")

def cifras(c, exacto):
    e = np.linalg.norm(c - exacto) / np.linalg.norm(exacto)
    return max(0.0, -np.log10(e + 1e-17))

print(" n  cond(H)    cifras H·c=b | cond(AᵀA) mono  cifras | cond(V) Legendre  cifras")
m = 200
x = np.linspace(0, 1, m)     # puntos en [0, 1]
t = 2 * x - 1                # los mismos, llevados a [-1, 1]
filas = []
for n in range(2, 15):
    H = np.array([[1 / (i + j + 1) for j in range(n)] for i in range(n)])
    unos = np.ones(n)
    c_h = np.linalg.solve(H, H @ unos)

    # datos de un polinomio conocido: todos sus coeficientes valen 1
    A = polynomial.polyvander(x, n - 1)
    y = A @ unos
    c_mono = np.linalg.solve(A.T @ A, A.T @ y)        # ecuaciones normales

    V = legendre.legvander(t, n - 1)
    y_leg = V @ unos
    c_leg = legendre.legfit(t, y_leg, n - 1)

    fila = (n, np.linalg.cond(H), cifras(c_h, unos),
            np.linalg.cond(A.T @ A), cifras(c_mono, unos),
            np.linalg.cond(V), cifras(c_leg, unos))
    filas.append(fila)
    print("%2d  %8.1e     %5.1f    |    %8.1e   %5.1f  |    %8.2f     %5.1f" % fila)

f = np.array(filas)
plt.semilogy(f[:, 0], f[:, 1], "o-", label="cond(H), Hilbert")
plt.semilogy(f[:, 0], f[:, 3], "s--", label="cond(AᵀA), monomios")
plt.semilogy(f[:, 0], f[:, 5], "^-", label="cond(V), Legendre")
plt.xlabel("orden n")
plt.ylabel("número de condición")
plt.legend()
plt.savefig("hilbert.png")
plt.show()
```

1. Lee las tres columnas de cifras fila por fila.
2. Sustituye `np.linalg.solve(A.T @ A, A.T @ y)` por `np.linalg.lstsq(A, y, rcond=None)[0]` y vuelve a correr.

**Qué observar:** con monomios y con Hilbert las cifras correctas bajan de unas $15$ a casi ninguna hacia el orden $13$; con Legendre $\kappa$ queda cerca de $5$ y se conservan unas $14$ o $15$ cifras. Con `lstsq` los monomios resisten mucho más (unas $9$ cifras en el orden $12$), porque no elevan $\kappa$ al cuadrado. Los últimos dígitos dependen de tu máquina y de la versión de NumPy.

## El error de la aproximación y la desigualdad de Bessel

Sea $\{p_k\}$ ortogonal, con $p_k$ de grado $k$, $c_k=\langle f,p_k\rangle/\lVert p_k\rVert^2$ y $f_n=\sum_{k\le n}c_kp_k$.

**Teorema 8.16** (mejor aproximación y Bessel). $f_n$ es la mejor aproximación de $f$ en el espacio de polinomios de grado $\le n$, y

$$
\lVert f-f_n\rVert^2=\lVert f\rVert^2-\sum_{k=0}^nc_k^2\lVert p_k\rVert^2 .
$$

En particular, $\sum_{k=0}^nc_k^2\lVert p_k\rVert^2\le\lVert f\rVert^2$ (**desigualdad de Bessel**, *Bessel's inequality*).

**Demostración · [Teorema 8.16](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#an08-bessel).** $e=f-f_n$ cumple $\langle e,p_k\rangle=\langle f,p_k\rangle-c_k\lVert p_k\rVert^2=0$. Para cualquier $q=\sum d_kp_k$,

$$
\lVert f-q\rVert^2=\Bigl\lVert e+\sum(c_k-d_k)p_k\Bigr\rVert^2=\lVert e\rVert^2+\sum(c_k-d_k)^2\lVert p_k\rVert^2,
$$

porque $e$ es ortogonal a cada $p_k$ (Pitágoras). El mínimo es $q=f_n$. Con $q=0$ sale $\lVert f\rVert^2=\lVert e\rVert^2+\sum c_k^2\lVert p_k\rVert^2$.

∎

*Diagrama: **Pitágoras en el espacio de funciones.** $f_n$ es la sombra de $f$ sobre los polinomios; el error es perpendicular.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-diagrama-9))

Con Legendre, $\lVert P_k\rVert^2=\tfrac2{2k+1}$ y por tanto

$$
c_k=\frac{2k+1}2\int_{-1}^1fP_k\,dx,\qquad\sum_{k\le n}\frac{2c_k^2}{2k+1}\le\lVert f\rVert^2 .
$$

Se suman $c_k^2\lVert P_k\rVert^2$, no $c_k^2$ a secas. Y **agregar un grado no cambia los coeficientes anteriores**.

**Ejemplo 8.17** (la exponencial en la base de Legendre). Para $f=e^x$ en $[-1,1]$ es $\lVert e^x\rVert^2=\operatorname{senh}2=3{,}626860$, y los coeficientes y el error $E_n=\lVert e^x-f_n\rVert_2$ son:

| $n$ | $c_n$ | $E_n$ |
|---|---|---|
| $0$ | $1{,}175201$ | $0{,}930$ |
| $1$ | $1{,}103638$ | $0{,}229$ |
| $2$ | $0{,}357814$ | $0{,}038$ |
| $3$ | $0{,}070456$ | $0{,}0047$ |
| $4$ | $0{,}009965$ | $0{,}00047$ |
| $5$ | $0{,}001100$ | $0{,}000039$ |

La recta, $f_1=1{,}1752+1{,}1036\,x$, se equivoca hasta en $0{,}439$ en $x=1$; el cap. 9 baja ese máximo a $0{,}279$ cambiando de norma.

¿Llega el error a cero? Sí, y la razón es Weierstrass.

**Corolario 8.18** (Parseval para funciones continuas). Si $f$ es continua en $[-1,1]$, $\lVert f-f_n\rVert_2\to0$ y $\sum_{k\ge0}c_k^2\lVert P_k\rVert^2=\lVert f\rVert^2$.

**Demostración · [Corolario 8.18](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#an08-parseval).** Dado $\eta>0$, hay un polinomio $q$ de algún grado $N$ con $\lVert f-q\rVert_\infty<\eta$. Entonces $\lVert f-q\rVert_2\le\sqrt2\,\eta$, y como $f_n$ es la mejor en norma $2$, para $n\ge N$ es $\lVert f-f_n\rVert_2\le\sqrt2\,\eta$. La identidad del teorema de Bessel da la igualdad en el límite.

∎

La velocidad depende de la suavidad de $f$: para $e^x$ el error cae más rápido que cualquier potencia de $n$; para una esquina, como $n^{-3/2}$; para un salto, apenas como $n^{-1/2}$.

*Diagrama: **Error cuadrático según el grado**, con ejes logarítmicos, para tres funciones: suave, con esquina y con salto.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-diagrama-10))

> **Laboratorio interactivo: Bessel en barras: agrega coeficientes de Legendre uno a uno y mira la suma de cₖ²·‖Pₖ‖² acercarse a ‖f‖² mientras baja el error**
>
> Agrega grados uno a uno con $e^x$; después prueba $\lvert x\rvert$ y el escalón. Mira cuánto le falta a la suma para llegar a $\lVert f\rVert^2$.
>
> La parte naranja de cada barra es lo que agrega el nuevo coeficiente: c_k² · 2/(2k+1). La línea azul es ‖f‖², el techo de la desigualdad de Bessel.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html#08-lab-5

Ojo al calcular el error: restar $\lVert f\rVert^2-\sum c_k^2\lVert p_k\rVert^2$ es una resta de números casi iguales y pierde cifras cuando el error es pequeño. El laboratorio integra $(f-f_n)^2$ directamente.

Las inversas generalizadas y la geometría del ajuste están en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html); el modelo estadístico, en [Modelos lineales](https://aaramirez.github.io/mate-modelos-lineales/02-modelo-lineal-como-proyeccion.html).

> **En la práctica.** **Dónde viven estas ideas.** `numpy.linalg.lstsq` y `scipy.linalg.lstsq` llaman a LAPACK (*Linear Algebra PACKage*), y `lm` de R usa una factorización $QR$. `numpy.polynomial` trae bases de Legendre, Chebyshev y otras, con sus funciones `fit`. Los polinomios de Bernstein son la base de las **curvas de Bézier** con las que se describen letras tipográficas y formas en programas de diseño; Paul de Casteljau dio en 1959 un algoritmo estable para evaluarlas.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Ajusta a mano una recta a $(0,1)$, $(1,3)$, $(2,4)$ con las ecuaciones normales y comprueba que los residuos suman cero.

**Pista.** $A^{\mathsf T}A$ tiene entradas $\sum1$, $\sum x$, $\sum x^2$.

**Solución.** $A^{\mathsf T}A=\bigl(\begin{smallmatrix}3&3\\3&5\end{smallmatrix}\bigr)$, $A^{\mathsf T}y=(8,11)$. Sale $c_0=\tfrac76$, $c_1=\tfrac32$. Residuos: $-\tfrac16$, $\tfrac13$, $-\tfrac16$: suman cero.

**Ejercicio 8.2** ★☆☆. ¿Qué grado $n$ garantiza que $B_n(x^2)$ esté a menos de $10^{-3}$ de $x^2$ en $[0,1]$?

**Pista.** El error es exactamente $x(1-x)/n$.

**Solución.** El máximo de $x(1-x)/n$ es $1/(4n)$. Hace falta $1/(4n)<10^{-3}$, es decir, $n\ge251$. Para una función que es ella misma un polinomio de grado $2$.

**Ejercicio 8.3** ★☆☆. Halla la recta que mejor aproxima $x^2$ en $[0,1]$ en norma cuadrática.

**Pista.** Usa la matriz de Hilbert de orden $2$ y $d_i=\int_0^1x^{i+2}dx$.

**Solución.** $d=(\tfrac13,\tfrac14)$ y $H_2^{-1}=\bigl(\begin{smallmatrix}4&-6\\-6&12\end{smallmatrix}\bigr)$. Sale $c=(-\tfrac16,\,1)$: la recta $x-\tfrac16$. El error $x^2-x+\tfrac16$ es ortogonal a $1$ y a $x$.

**Ejercicio 8.4** ★★☆. En `hilbert.py`, en la fila $n=12$, las cifras con `solve` en monomios son cerca de $1$ y con `lstsq` cerca de $9$. ¿Qué predice la teoría?

**Pista.** Compara $\kappa_2(A)$ con $\kappa_2(A^{\mathsf T}A)$, que imprime la tabla.

**Solución.** $\kappa_2(A^{\mathsf T}A)\approx1{,}8\cdot10^{16}$, así que $\kappa_2(A)\approx1{,}3\cdot10^8$. Con $u\approx10^{-16}$, las ecuaciones normales pueden perder las $16$ cifras; un método que trabaja con $A$, unas $8$: quedan unas $8$, que es lo observado.

**Ejercicio 8.5** ★★☆. Calcula $P_4$ con la recurrencia y sus cuatro raíces.

**Pista.** $4P_4=7xP_3-3P_2$; es una ecuación bicuadrada.

**Solución.** $P_4=\tfrac18(35x^4-30x^2+3)$. Las raíces son $x^2=(15\pm2\sqrt{30})/35$: $x\approx\pm0{,}339981$ y $\pm0{,}861136$, los nodos de Gauss de cuatro puntos ([cap. 11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html)).

**Ejercicio 8.6** ★★☆. Comprueba con Bessel el error de $f_2$ para $e^x$ usando $c_0,c_1,c_2$ del ejemplo con siete cifras. ¿Cuántas cifras pierdes en la resta?

**Pista.** $2c_0^2+\tfrac23c_1^2+\tfrac25c_2^2$ y se resta de $\operatorname{senh}2$.

**Solución.** La suma da $2{,}762195+0{,}812012+0{,}051212=3{,}625419$; la diferencia con $3{,}626860$ es $0{,}001441$ y su raíz, $0{,}0380$. Se pierden unas tres cifras: de siete quedan unas cuatro.

**Ejercicio 8.7** ★★★. Demuestra que si $n=2m$, $B_n\bigl(\lvert x-\tfrac12\rvert\bigr)$ vale $\binom{2m}m/2^{2m+1}$ en $x=\tfrac12$, y compruébalo con $n=10$.

**Pista.** Por simetría solo hacen falta los $k<m$. Prueba que $(m-k)\binom{2m}k=m\bigl[\binom{2m-1}k-\binom{2m-1}{k-1}\bigr]$ y la suma se telescopa.

**Solución.** El valor es $\sum_k\frac{\lvert k-m\rvert}{2m}\binom{2m}k4^{-m}=\frac1{m\,4^m}\sum_{k<m}(m-k)\binom{2m}k$. Con $k\binom{2m}k=2m\binom{2m-1}{k-1}$ y la regla de Pascal sale la identidad de la pista; al sumar de $0$ a $m-1$ queda $m\binom{2m-1}{m-1}=\frac m2\binom{2m}m$. El valor es $\binom{2m}m/(2\cdot4^m)$. Con $m=5$: $252/2048=0{,}123047$.

**Ejercicio 8.8** ★★★. Aproxima $f(x)=1$ en $[0,1]$ por múltiplos $c\,x$ en norma $\infty$. Halla todas las mejores aproximaciones y compara con la norma $2$.

**Pista.** El error en $x=0$ no depende de $c$.

**Solución.** En $x=0$ el error es $1$, así que $\lVert1-cx\rVert_\infty\ge1$; vale $1$ si $\lvert1-cx\rvert\le1$ en todo $[0,1]$, es decir, $0\le c\le2$: **infinitas** mejores aproximaciones. En norma $2$, $c=\int x/\int x^2=\tfrac32$, única, como promete la proposición de unicidad.

## Con la IA

### Prompt para la IA: Ponme a prueba: la recurrencia de tres términos

```
Dame un peso y un intervalo distintos de los de Legendre. Yo calcularé los tres primeros polinomios ortogonales mónicos con la recurrencia. Señala mi primer error sin darme la solución.
```

### Prompt para la IA: Revisa mi prueba de Weierstrass

```
Voy a explicar la demostración con polinomios de Bernstein. Pregúntame dónde uso la continuidad uniforme, la varianza de la binomial y que la función está acotada, y qué fallaría sin cada una.
```

## La idea clave

Aproximar en la norma cuadrática es proyectar: el residuo queda perpendicular al espacio. Resolver la proyección con potencias da una matriz como la de Hilbert, casi singular; con polinomios ortogonales la matriz es diagonal y cada coeficiente se calcula solo, con la recurrencia de tres términos. **Una base ortogonal convierte un sistema mal condicionado en cálculos independientes, uno por coeficiente.**

## Pruébate

### Pruébate

- **¿Qué diferencia a interpolar de aproximar?**
  Respuesta: Interpolar obliga a pasar por los datos; aproximar solo pide que la diferencia sea pequeña en una norma.
- **¿Qué garantiza que exista la mejor aproximación?**
  Respuesta: La dimensión finita del subespacio: el conjunto de candidatos es compacto.
- **¿A qué ritmo converge Bernstein en una función con una esquina?**
  Respuesta: Como $1/\sqrt n$.
- **¿Qué relación hay entre $\kappa_2(A^{\mathsf T}A)$ y $\kappa_2(A)$?**
  Respuesta: Es su cuadrado.
- **¿Por qué la matriz de Gram de los monomios en $[0,1]$ es la de Hilbert?**
  Respuesta: Porque $\int_0^1x^{i+j}dx=1/(i+j+1)$.
- **¿Cuántos polinomios anteriores pide la recurrencia?**
  Respuesta: Dos.
- **¿Cuándo es una igualdad la desigualdad de Bessel?**
  Respuesta: Cuando se suman todos los términos y la familia es completa: con polinomios y $f$ continua, por Weierstrass.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Müntz sobre qué potencias bastan para aproximar toda función continua?
   Pista: busca «Müntz-Szász theorem».
2. ¿Cómo construyen la factorización $QR$ las reflexiones de Householder y por qué son más estables que Gram-Schmidt clásico?
   Pista: busca «Householder QR stability».
3. ¿Qué es la regularización de Tikhonov y cómo alivia un sistema como el de Hilbert?
   Pista: busca «Tikhonov regularization ridge».
4. ¿Cómo evalúa de Casteljau una curva de Bézier sin formar los coeficientes binomiales?
   Pista: busca «de Casteljau algorithm».

## Para saber más

### Para saber más

- [Least squares](https://en.wikipedia.org/wiki/Least_squares) · historia (Legendre en 1805, Gauss en 1809) y método, en inglés
- [Bernstein polynomial](https://en.wikipedia.org/wiki/Bernstein_polynomial) · la demostración de Weierstrass y propiedades, en inglés
- [Hilbert matrix](https://en.wikipedia.org/wiki/Hilbert_matrix) · la matriz, su origen en 1894 y su condición, en inglés
- [Orthogonal Polynomials, sección 18.3](https://dlmf.nist.gov/18.3) · definiciones de las familias clásicas en la biblioteca digital de funciones matemáticas del NIST (National Institute of Standards and Technology), en inglés
- [Recurrence relations, sección 18.9](https://dlmf.nist.gov/18.9) · las recurrencias de tres términos, en inglés
- [numpy.polynomial.legendre.legfit](https://numpy.org/doc/stable/reference/generated/numpy.polynomial.legendre.legfit.html) · ajuste en la base de Legendre, en inglés
- [numpy.linalg.lstsq](https://numpy.org/doc/stable/reference/generated/numpy.linalg.lstsq.html) · mínimos cuadrados sin formar las ecuaciones normales, en inglés
- [Bézier curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve) · curvas de diseño con la base de Bernstein, en inglés
