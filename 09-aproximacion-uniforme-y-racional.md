---
titulo: "Aproximación uniforme, economización de Chebyshev y aproximantes de Padé"
curso: "Análisis numérico"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Aproximación uniforme, economización de Chebyshev y aproximantes de Padé

*Con los mismos siete coeficientes de la serie de eˣ, una fracción se equivoca en x = 1 ocho veces menos que el polinomio de Taylor. En x = 4,7 la misma fracción contesta −1037. Este capítulo busca el polinomio que menos se equivoca en todo un intervalo, enseña a recortar series y construye las fracciones racionales que usan las bibliotecas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma los primeros siete coeficientes de la serie de $e^x$: $1,\ 1,\ \frac12,\ \frac16,\ \frac1{24},\ \frac1{120},\ \frac1{720}$. Sumados como polinomio de Taylor dan, en $x=1$, el valor $2{,}7180556$: un error de $2{,}3\cdot10^{-4}$. Repartidos en un cociente de dos polinomios de grado 3 dan

$$
\frac{1+\frac x2+\frac{x^2}{10}+\frac{x^3}{120}}{1-\frac x2+\frac{x^2}{10}-\frac{x^3}{120}}\quad\Longrightarrow\quad 2{,}7183099\ \text{en }x=1 .
$$

El error es $2{,}8\cdot10^{-5}$, ocho veces menor con la misma información. Ahora evalúa ese cociente en $x=4{,}7$: sale $-1037{,}6$, cuando $e^{4{,}7}=109{,}9$. El denominador pasó por cero un poco antes.

Con polinomios también hay sorpresas. La cúbica de Taylor de $e^x$ es casi perfecta cerca de 0 y se equivoca en $0{,}0516$ en $x=1$. Existe otra cúbica que, en todo $[-1,1]$, nunca se equivoca en más de $0{,}0055$: casi diez veces menos.

*Diagrama: **Dos cúbicas para la misma función.** El error con signo $e^x-p(x)$. Taylor (guiones) gasta toda su precisión en el centro. La mejor cúbica (línea continua) reparte el error en ondas de la misma altura.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-diagrama-1))

La fracción y la cúbica repartida son los dos temas de este capítulo. Los colores y las formas son los de todo el curso ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)): exacto en azul grueso, aproximación con guiones, segundo método en verde, error en negro y cota punteada.

## La norma infinita y la mejor aproximación uniforme

> **Imagínalo así.** Un sastre que hace una sola talla para una fila de personas puede buscar que el ajuste **promedio** sea bueno, o que a **nadie** le quede muy mal. Son dos pedidos distintos y dan dos trajes distintos.

El [cap. 8](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html) midió la distancia entre $f$ y un polinomio con la norma cuadrática, una especie de promedio: admite un error grande si ocurre en un tramo angosto. Quien escribe la función `exp` de una biblioteca promete otra cosa: que en **todo** punto del intervalo el error no pasa de cierta cifra.

**Definición 9.1** (norma infinita y mejor aproximación uniforme). Para $g$ continua en $[a,b]$, su **norma infinita** (*infinity norm*, o *sup norm*) es $\lVert g\rVert_\infty=\max_{a\le x\le b}\lvert g(x)\rvert$. Sea $\mathcal P_n$ el conjunto de los polinomios de grado $\le n$. El número

$$
E_n(f)=\min_{p\in\mathcal P_n}\lVert f-p\rVert_\infty
$$

es el error de la **mejor aproximación uniforme** (*best uniform approximation*) de grado $n$, y un polinomio que lo alcanza es un **polinomio minimax** (*minimax polynomial*): minimiza el máximo.

Geométricamente, $\lVert f-p\rVert_\infty\le E$ dice que la gráfica de $f$ no sale de la banda de semiancho $E$ alrededor de $p$. Buscar el minimax es buscar la banda más angosta.

*Diagrama: **La norma infinita es el semiancho de la banda.** Alrededor de $p(x)=1+x$, la banda más angosta que contiene a $e^x$ en $[-1,1]$ mide $0{,}718$, por culpa de un solo extremo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-diagrama-2))

**Ejemplo 9.2** (la mejor constante). ¿Qué número $c$ aproxima mejor a $e^x$ en $[-1,1]$? La banda horizontal tiene que ir de $e^{-1}$ a $e$, así que $c$ es el punto medio, $\frac{e+e^{-1}}2=1{,}543081$, y $E_0=\frac{e-e^{-1}}2=1{,}175201$. El error vale $-E_0$ en $-1$ y $+E_0$ en $1$: dos puntos, con signos opuestos. Guarda ese detalle.

Que el mínimo existe no es evidente: hay infinitos polinomios.

**Teorema 9.3** (existencia). Toda $f$ continua en $[a,b]$ tiene al menos un polinomio minimax en $\mathcal P_n$.

**Demostración · [Teorema 9.3](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-existe).** La función $F(p)=\lVert f-p\rVert_\infty$ es continua en $\mathcal P_n$, que tiene dimensión $n+1$. Como $F(0)=\lVert f\rVert_\infty$, el mínimo solo puede estar entre los $p$ con $F(p)\le\lVert f\rVert_\infty$, y esos cumplen $\lVert p\rVert_\infty\le\lVert p-f\rVert_\infty+\lVert f\rVert_\infty\le2\lVert f\rVert_\infty$. Es un conjunto cerrado y acotado en dimensión finita, es decir, [compacto](https://aaramirez.github.io/mate-analisis-real/04-compactos-y-conexos.html) (*compact*), y una función continua alcanza su mínimo en él.

∎

El [teorema de Weierstrass](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html) dice además que $E_n(f)\to0$ cuando $n\to\infty$. Lo que falta saber es cómo **reconocer** el mejor.

## El teorema de equioscilación de Chebyshev

En el laboratorio, ajusta a mano una recta para $e^x$. Mira la curva de error de abajo y busca cuántas veces toca su valor máximo.

> **Laboratorio interactivo: Equioscilación: mueve los coeficientes de un polinomio y mira la curva de error hasta que toque n + 2 veces el máximo con signos alternos**
>
> Empieza en la recta $1+x$, con error $0{,}718282$. Baja el error máximo con $a_0$ y $a_1$. Cuando creas que no se puede más, cuenta cuántas veces toca el máximo. Después pulsa «Mostrar la mejor» y prueba con $\lvert x\rvert$ y con grado 2 o 3.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-lab-1

Lo que se ve en el laboratorio se llama **equioscilación** (*equioscillation*): el mejor polinomio tiene un error que sube y baja alcanzando el máximo una y otra vez, con signos alternos. Para grado $n$ lo hace al menos $n+2$ veces. La primera mitad de la prueba es una cota inferior que sirve aunque el polinomio no sea el mejor.

**Teorema 9.4** (cota inferior de la Vallée Poussin). Sean $p\in\mathcal P_n$ y $x_0<x_1<\dots<x_{n+1}$ en $[a,b]$ tales que $f-p$ es distinto de cero en ellos y cambia de signo de cada uno al siguiente. Entonces

$$
E_n(f)\ge\lambda,\qquad\lambda=\min_i\lvert f(x_i)-p(x_i)\rvert .
$$

**Demostración · [Teorema 9.4](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-vallee).** Supón que $q\in\mathcal P_n$ cumple $\lVert f-q\rVert_\infty<\lambda$. En cada $x_i$,

$$
q(x_i)-p(x_i)=\big(f(x_i)-p(x_i)\big)-\big(f(x_i)-q(x_i)\big),
$$

y el segundo paréntesis es, en valor absoluto, menor que el primero. Así, $q-p$ tiene el signo de $f-p$ en cada $x_i$ y cambia de signo $n+1$ veces: tiene $n+1$ ceros. Con grado $\le n$, $q=p$. Pero entonces $\lVert f-q\rVert_\infty\ge\lambda$, contradicción.

∎

**Teorema 9.5** (equioscilación, de Chebyshev). Sea $f$ continua en $[a,b]$, con $f\notin\mathcal P_n$. Un $p\in\mathcal P_n$ es minimax si y solo si hay $n+2$ puntos $x_0<\dots<x_{n+1}$ donde $\lvert f(x_i)-p(x_i)\rvert=\lVert f-p\rVert_\infty$ y el signo de $f-p$ alterna.

**Demostración · [Teorema 9.5](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-equi).** Sea $e=f-p$ y $E=\lVert e\rVert_\infty>0$.

**Suficiencia.** Con esos puntos, $\lambda=E$ en [Teorema 9.4](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-vallee), así que $E_n(f)\ge E=\lVert f-p\rVert_\infty$: ningún polinomio lo hace mejor.

**Necesidad.** Supón que la cadena más larga de puntos con $e=\pm E$ y signos alternos tiene $m\le n+1$. Vamos a mejorar $p$. Parte $[a,b]$ en intervalos tan cortos que $e$ varíe menos que $E/2$ en cada uno. Llama **tocantes** a los que contienen un punto con $\lvert e\rvert=E$: en cada uno, $e$ tiene signo fijo y $\lvert e\rvert\ge E/2$. Recorridos de izquierda a derecha, los tocantes forman $m$ grupos del mismo signo. El último de un grupo y el primero del siguiente no pueden ser vecinos (en el punto común $e$ sería positivo y negativo), así que entre ellos hay un hueco: elige ahí un punto $z_j$, para $j=1,\dots,m-1$. Sea $\sigma$ el signo del primer grupo y

$$
q(x)=\sigma\prod_{j=1}^{m-1}(z_j-x).
$$

Su grado es $m-1\le n$, no se anula en los intervalos tocantes y en cada grupo tiene el mismo signo que $e$. En los intervalos **no** tocantes, $\lvert e\rvert\le M$ para cierto $M<E$. Toma $\varepsilon>0$ con $\varepsilon\lVert q\rVert_\infty<\min(E-M,\ E/2)$. Fuera de los tocantes, $\lvert e-\varepsilon q\rvert\le M+\varepsilon\lVert q\rVert_\infty<E$. En los tocantes, $e$ y $\varepsilon q$ tienen el mismo signo y $\varepsilon\lvert q\rvert<\lvert e\rvert$, luego $\lvert e-\varepsilon q\rvert=\lvert e\rvert-\varepsilon\lvert q\rvert<E$. Entonces $p+\varepsilon q\in\mathcal P_n$ tiene error máximo menor que $E$, y $p$ no era minimax.

∎

*Diagrama: **El paso de mejora**, con una recta. El error toca $\pm E$ solo dos veces; hacen falta tres. El corrector $q$ cambia de signo entre los dos toques, y restar $\varepsilon q$ baja los dos a la vez.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-diagrama-4))

**Corolario 9.6** (unicidad). El polinomio minimax es único.

**Demostración · [Corolario 9.6](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-unico).** Si $E_n=0$, el minimax es $f$. Si no, sean $p$ y $q$ dos minimax y $r=\frac{p+q}2$. Como $\lVert f-r\rVert_\infty\le\frac12\lVert f-p\rVert_\infty+\frac12\lVert f-q\rVert_\infty=E_n$, también $r$ es minimax y tiene $n+2$ puntos con $f-r=\pm E_n$. En cada uno, $f-r$ es el promedio de $f-p$ y $f-q$, que están en $[-E_n,E_n]$: el promedio solo llega al borde si los dos están en él. Entonces $p=q$ en $n+2$ puntos, y $p=q$.

∎

Para rectas y funciones convexas el teorema da la respuesta con regla y compás.

**Ejemplo 9.7** (la mejor recta para eˣ). Sea $f''>0$. La mejor recta tiene la pendiente $m$ de la **cuerda** que une los extremos y pasa a media altura entre esa cuerda y la tangente paralela, que toca en el punto $c$ con $f'(c)=m$. En efecto, con esa pendiente $e=f-p$ es convexa, $e(a)=e(b)$ y su único mínimo está en $c$; la altura media hace que $e(c)=-e(a)$. Son tres puntos alternados. Para $e^x$ en $[-1,1]$: $m=\frac{e-e^{-1}}2=1{,}175201$, $c=\ln m=0{,}161439$ y

$$
p_1(x)=1{,}264279+1{,}175201\,x,\qquad E_1=0{,}278802 .
$$

*Diagrama: **Cuerda, tangente y la recta del medio.** Abajo, el error de la mejor recta: $+E_1$, $-E_1$, $+E_1$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-diagrama-3))

El error de la recta de Taylor $1+x$ era $0{,}718282$: 2,6 veces mayor. Para grado 2 en adelante no hay fórmula; los puntos de equioscilación se buscan por iteración.

## El caso discreto: aproximación minimax sobre una tabla

A veces $f$ es una **tabla**: $N$ puntos $(t_j,y_j)$ con abscisas distintas, y un polinomio de grado $n<N-1$ que debe pasar lo más cerca posible del **peor** de ellos. Con $N=n+2$ puntos todo se resuelve con un sistema lineal. Se llama **referencia** (*reference*) a un conjunto de $n+2$ puntos $t_0<\dots<t_{n+1}$, y su sistema **nivelado** es

$$
p(t_i)+(-1)^iE=y_i,\qquad i=0,\dots,n+1,\tag{9.1}
$$

con $n+2$ incógnitas: los coeficientes de $p$ y el número $E$.

**Proposición 9.8** (el sistema nivelado tiene solución única). [(9.1)](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#eq:an09-nivel) tiene exactamente una solución.

**Demostración · [Proposición 9.8](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-nivelado).** Basta ver que el sistema homogéneo ($y_i=0$) solo tiene la solución nula. Ahí $p(t_i)=-(-1)^iE$. Si $E\neq0$, $p$ cambia de signo $n+1$ veces, lo que un polinomio de grado $\le n$ no puede. Luego $E=0$, $p$ tiene $n+2$ ceros y $p=0$.

∎

**Teorema 9.9** (minimax sobre una tabla). El menor error máximo posible sobre los $N$ puntos es el mayor $\lvert E\rvert$ entre todas las referencias, y lo alcanza el polinomio de esa referencia.

**Demostración · [Teorema 9.9](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-discreto).** Sea $E^*$ ese menor error máximo (existe por el argumento de [Teorema 9.3](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-existe)). La cota de [Teorema 9.4](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-vallee), aplicada a cualquier referencia, da $E^*\ge\lvert E\rvert$. Para la otra desigualdad, si $E^*=0$ no hay nada que probar. Si $E^*>0$, la demostración de necesidad de [Teorema 9.5](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-equi) vale, y más simple, sobre un conjunto finito de puntos, con cada $z_j$ entre los dos puntos de la tabla consecutivos donde cambia el signo del grupo: el mejor $p$ tiene $n+2$ puntos de la tabla con error $\pm E^*$ y signos alternos. Esos puntos son una referencia cuyo sistema nivelado resuelve $p$ con $\lvert E\rvert=E^*$.

∎

**Ejemplo 9.10** (cuatro puntos y una recta). Datos $(0,1)$, $(1,2)$, $(2,2)$, $(3,5)$ y $n=1$. Hay cuatro referencias de tres puntos:

| Referencia (abscisas) | 0, 1, 2 | 0, 1, 3 | 0, 2, 3 | 1, 2, 3 |
|---|---|---|---|---|
| $\lvert E\rvert$ | 0,2500 | 0,1667 | **0,8333** | 0,7500 |

Gana $\{0,2,3\}$, con $y=\frac16+\frac43x$. Sus cuatro residuos $y_j-p(t_j)$ son $0{,}833$; $0{,}5$; $-0{,}833$; $0{,}833$. La recta de mínimos cuadrados del [cap. 8](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html), $0{,}7+1{,}2x$, llega a errar $1{,}1$ en un punto.

> **Laboratorio interactivo: Minimax discreto: arrastra los puntos de una tabla pequeña y mira la recta minimax moverse hasta equilibrar tres errores máximos con signos alternos**
>
> Empieza con los cuatro puntos del ejemplo. Arrastra el punto que no está en la referencia: la recta minimax no se entera hasta que su residuo supera a $E$. Compara con la de mínimos cuadrados, que se mueve siempre.
>
> Arrastra cualquier punto o usa los controles.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-lab-2

Probar todas las referencias cuesta demasiado si $N$ es grande. El **algoritmo de intercambio de Remez** (*Remez exchange algorithm*), publicado por Evgeny Remez en 1934, recorre solo unas pocas: resuelve el sistema de una referencia, busca el punto donde el error es peor y lo mete en la referencia en lugar de un vecino, cuidando que los signos sigan alternando. Cada intercambio sube $\lvert E\rvert$. Sobre un intervalo funciona igual, buscando el máximo en todo $[a,b]$; así se calculó la mejor cúbica del principio.

*Diagrama: **Intercambio de Remez**, en la versión que cambia un punto por vez.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-diagrama-5))

## La propiedad minimal de los polinomios de Chebyshev, demostrada

Un polinomio es **mónico** (*monic*) si su coeficiente principal (*leading coefficient*) es 1. No se puede «achicar» multiplicándolo por una constante. ¿Cuán pequeño puede ser en todo $[-1,1]$? Antes de leer el teorema, inténtalo y apuesta.

> **Laboratorio interactivo: El polinomio más plano: dibuja un polinomio mónico de grado n, predice si le gana al de Chebyshev en norma infinita y compruébalo**
>
> Mueve las raíces para que el máximo de $\lvert p\rvert$ sea lo menor posible. Fíjate en qué les pasa a las ondas cuando vas mejorando. Luego apuesta y pulsa «Comprobar».
>
> Arrastra las raíces a lo largo del eje o usa los dos últimos controles. El coeficiente de xⁿ siempre es 1.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-lab-3

El [cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html) definió los **polinomios de Chebyshev** (*Chebyshev polynomials*) $T_n(\cos\theta)=\cos n\theta$, con $T_{n+1}=2xT_n-T_{n-1}$. Para $n\ge1$ el coeficiente principal de $T_n$ es $2^{n-1}$, así que $T_n/2^{n-1}$ es mónico. Con la equioscilación su propiedad sale en pocas líneas.

**Teorema 9.11** (propiedad minimal de Chebyshev). Para todo polinomio mónico $p$ de grado $n\ge1$, $\lVert p\rVert_\infty\ge2^{1-n}$ en $[-1,1]$, con igualdad solo si $p=T_n/2^{n-1}$.

**Demostración · [Teorema 9.11](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-minimal).** Escribe $p=x^n-q$ con $q\in\mathcal P_{n-1}$: se trata de aproximar $x^n$ con grado $n-1$. Sea $q^*=x^n-T_n/2^{n-1}$, de grado $\le n-1$. Su error $x^n-q^*=T_n/2^{n-1}$ vale $(-1)^k2^{1-n}$ en los $n+1$ puntos $x_k=\cos\frac{k\pi}n$, $k=0,\dots,n$: alcanza el máximo $(n-1)+2$ veces con signos alternos. Por [Teorema 9.5](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-equi), $q^*$ es minimax y $E_{n-1}(x^n)=2^{1-n}$. Luego $\lVert p\rVert_\infty\ge2^{1-n}$, y por [Corolario 9.6](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-unico) la igualdad solo se da con $q=q^*$.

∎

*Diagrama: **Los mónicos más planos.** $T_n/2^{n-1}$ (trazo grueso) toca $\pm2^{1-n}$ exactamente $n+1$ veces. Al lado, $x^n$ (guiones), que llega a 1.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-diagrama-6))

**Corolario 9.12** (en un intervalo cualquiera). En $[a,b]$, el menor máximo de un mónico de grado $n$ es $2\left(\dfrac{b-a}4\right)^n$.

**Demostración · [Corolario 9.12](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-intervalo).** Con $x=\frac{a+b}2+\frac{b-a}2s$, un mónico en $x$ es $\left(\frac{b-a}2\right)^n$ por un mónico en $s\in[-1,1]$. Se multiplica la cota $2^{1-n}$ por ese factor.

∎

De aquí sale lo que el [cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html) usó sin demostrar: entre todas las elecciones de $n+1$ nodos, los ceros de $T_{n+1}$ hacen mínimo el máximo de $\prod(x-x_i)$, que es mónico de grado $n+1$. Por eso interpolar en esos nodos queda **cerca** del minimax, aunque no es el minimax:

| Grado | Minimax $E_n$ | Serie de Chebyshev cortada | Interpolación en nodos de Chebyshev | Taylor |
|---|---|---|---|---|
| 1 | 0,2788 | 0,3219 | 0,3722 | 0,7183 |
| 3 | 0,00553 | 0,00607 | 0,00666 | 0,0516 |
| 5 | $4{,}5\cdot10^{-5}$ | $4{,}8\cdot10^{-5}$ | $5{,}2\cdot10^{-5}$ | 0,0016 |

Error máximo para $e^x$ en $[-1,1]$. La **serie de Chebyshev cortada** es $\sum_{k\le n}c_kT_k$, con los coeficientes de la proyección ortogonal de $f$ respecto del peso $1/\sqrt{1-x^2}$.

## Economización de Chebyshev: cortar una serie de potencias con error controlado

Tienes una serie de Taylor y quieres un polinomio de grado menor. Cortar el último término deja el error tal como Taylor lo reparte: todo en los extremos. Hay un corte mejor. Para quitar $a_Nx^N$, réstale $a_NT_N/2^{N-1}$: la potencia $x^N$ se cancela, los grados menores se corrigen y lo que cambias nunca supera $\lvert a_N\rvert\,2^{1-N}$. Eso es la **economización** (*economization*).

**Teorema 9.13** (economización). Sea $p_N$ de grado $N\ge1$ y coeficiente principal $a_N$, y $p^*=p_N-a_N\,T_N/2^{N-1}$. Entonces $p^*$ es el minimax de $p_N$ en $\mathcal P_{N-1}$ sobre $[-1,1]$, y

$$
\lVert f-p^*\rVert_\infty\le\lVert f-p_N\rVert_\infty+\frac{\lvert a_N\rvert}{2^{N-1}} .
$$

**Demostración · [Teorema 9.13](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-econ).** $p_N-p^*=a_N\,T_N/2^{N-1}$ es $a_N$ veces un mónico de norma $2^{1-N}$, la menor posible por [Teorema 9.11](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-minimal). Como $p_N-q$, con $q\in\mathcal P_{N-1}$, siempre es $a_N$ veces un mónico, ningún $q$ se acerca más a $p_N$. La desigualdad es la triangular: $f-p^*=(f-p_N)+(p_N-p^*)$.

∎

**Ejemplo 9.14** (de grado 5 a grado 3). La serie de grado 5 de $e^x$ erra $0{,}001615$ en $[-1,1]$. Para quitar $\frac{x^5}{120}$ se usa $T_5/16=x^5-\frac54x^3+\frac5{16}x$; el cambio es $\frac1{120\cdot16}=0{,}000521$ y el error queda en $0{,}002136$. Ahora el término de grado 4 es $\frac{x^4}{24}$ y $T_4/8=x^4-x^2+\frac18$; se suma $0{,}005208$. Resultado:

$$
p_3(x)=0{,}994792+0{,}997396\,x+0{,}541667\,x^2+0{,}177083\,x^3,
$$

con error $0{,}007344$. La cúbica de Taylor erra $0{,}051615$, siete veces más, y el minimax, $0{,}005528$.

*Diagrama: **Economizar con presupuesto.** Se baja un grado mientras la suma del error de truncamiento (*truncation error*) y de los recortes siga dentro de la tolerancia.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-diagrama-7))

> **Laboratorio interactivo: Economización: corta la serie de Taylor de eˣ, cambia el término más alto por su expresión en Chebyshev y mira el error subir poco mientras baja el grado**
>
> Empieza en grado 5. Economiza dos veces y compara con Taylor de grado 3. Sigue hasta grado 2: ¿por qué ahora el error sube tanto?
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-lab-4

Dos cuidados. El teorema es para $[-1,1]$: en $[a,b]$ se cambia primero la variable. Y los recortes dejan de ser baratos cuando $N$ es pequeño, porque $2^{1-N}$ ya no achica nada.

> **En la práctica.** Representar funciones por sus coeficientes de Chebyshev es la base de [Chebfun](https://www.chebfun.org/docs/guide/guide04.html), que además calcula mejores aproximaciones con su comando `minimax`. Cortar la cola de esa serie es economizar.

## Aproximación racional de Padé: el sistema de coeficientes y sus polos

Un polinomio no puede imitar una asíntota ni estabilizarse cuando $x$ crece. Un cociente de polinomios sí. El **aproximante de Padé** (*Padé approximant*), que Henri Padé estudió de forma sistemática en su tesis de 1892, es la fracción que copia la mayor cantidad posible de términos de una serie.

**Definición 9.15** (aproximante de Padé [m/k]). Sea $f(x)=c_0+c_1x+c_2x^2+\cdots$. Un **aproximante de Padé $[m/k]$** es $P/Q$, con $\operatorname{gr}P\le m$, $\operatorname{gr}Q\le k$, $Q(0)=1$ y

$$
Q(x)f(x)-P(x)=O(x^{m+k+1}).
$$

Escribe $Q=1+q_1x+\dots+q_kx^k$ y pon $c_j=0$ si $j<0$. Los coeficientes de $x^{m+1},\dots,x^{m+k}$ en $Qf-P$ no dependen de $P$ (grado $\le m$), así que deben anularse solos:

$$
\sum_{j=1}^kc_{m+i-j}\,q_j=-c_{m+i},\qquad i=1,\dots,k .\tag{9.2}
$$

Resuelto ese sistema de $k\times k$, el numerador sale de los coeficientes de $1,\dots,x^m$: $p_i=\sum_{j=0}^{\min(i,k)}q_jc_{i-j}$, con $q_0=1$.

*Diagrama: **El [3/3] de $e^x$ en dos pasos:** un sistema de $3\times3$ para el denominador y sumas para el numerador.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-diagrama-8))

**Ejemplo 9.16** (el [2/2] de eˣ). El sistema es $\frac12q_1+q_2=-\frac16$ y $\frac16q_1+\frac12q_2=-\frac1{24}$, con solución $q_1=-\frac12$, $q_2=\frac1{12}$. El numerador: $p_0=1$, $p_1=\frac12$, $p_2=\frac1{12}$. Así

$$
[2/2]=\frac{1+\frac x2+\frac{x^2}{12}}{1-\frac x2+\frac{x^2}{12}} .
$$

En $x=1$ da $\frac{19}7=2{,}714286$: error $0{,}0040$, contra $0{,}0099$ de Taylor de grado 4, que usa los mismos cinco coeficientes.

**Teorema 9.17** (orden de contacto y unicidad). Si $P/Q$ es un $[m/k]$, entonces $f(x)-P(x)/Q(x)=O(x^{m+k+1})$. Además, dos aproximantes $[m/k]$ son la misma función racional.

**Demostración · [Teorema 9.17](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-contacto).** Como $Q(0)=1$, $1/Q$ está acotada cerca de 0, y $f-P/Q=(Qf-P)/Q=O(x^{m+k+1})$. Si $P_1/Q_1$ y $P_2/Q_2$ son dos aproximantes, el polinomio

$$
P_1Q_2-P_2Q_1=Q_1\,(Q_2f-P_2)-Q_2\,(Q_1f-P_1)
$$

es $O(x^{m+k+1})$ y tiene grado $\le m+k$. Es el polinomio cero, y $P_1/Q_1=P_2/Q_2$.

∎

El teorema no promete que exista.

**Ejemplo 9.18** (un Padé que no existe). Para $f=1+x^2$ y $[1/1]$, [(9.2)](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#eq:an09-pade) dice $c_1q_1=-c_2$, es decir $0\cdot q_1=-1$. No hay solución: el sistema puede ser singular.

El contacto de orden $m+k+1$ es una promesa **local**, en 0. Lejos mandan los **polos** (*poles*), los ceros del denominador. Los de $e^x$ no existen en la función: son del aproximante. El $[1/1]$ tiene uno en $x=2$; el $[2/2]$, en $3\pm1{,}732i$; el $[3/3]$, en $4{,}644$ y en $3{,}68\pm3{,}51i$. El real explica el $-1037$ del principio.

Para evaluar el $[3/3]$ de $e^x$ conviene ver que $Q(x)=P(-x)$: con $U=1+\frac{x^2}{10}$ y $V=x\left(\frac12+\frac{x^2}{120}\right)$ queda $(U+V)/(U-V)$, con muy pocas operaciones.

> **Laboratorio interactivo: Taylor, Chebyshev y Padé del mismo orden para eˣ y para Φ(x): compara las tres curvas de error en un intervalo**
>
> Empieza con $e^x$, orden 6, en $[-1,1]$. Padé le gana a Taylor: ¿le gana a la serie de Chebyshev cortada? Agranda el intervalo hasta 5 y mira quién se rompe primero. Luego cambia a $\Phi$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-lab-5

El resultado conviene decirlo con cuidado: Padé mejora mucho a Taylor **con los mismos datos**, pero la serie de Chebyshev cortada, que mira la función en todo el intervalo, le gana en el orden 6 ($3{,}4\cdot10^{-6}$ contra $2{,}8\cdot10^{-5}$). También se puede buscar el mejor cociente en norma infinita, con su propia versión del algoritmo de Remez ([sección 3.11](https://dlmf.nist.gov/3.11) de la *Digital Library of Mathematical Functions*, DLMF).

> **Laboratorio interactivo: Padé y sus polos: sube el orden del aproximante racional y mira los polos acercarse o alejarse del intervalo de trabajo**
>
> Con $e^x$, sube $m=k$ de 1 a 6 y sigue los polos. Prueba $\tan x$, cuyos polos verdaderos están en $\pm1{,}571$, y $\ln(1+x)$. Por último, $\Phi$ con $m=3$, $k=4$ y $a=1$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-lab-6

Con $\tan x$ los polos del aproximante van a los verdaderos: Padé encuentra singularidades a partir de la serie. Con $\Phi$ y $[3/4]$ aparece otra cosa: un polo y un cero casi iguales en $x\approx-0{,}293$, dentro de $[-1,1]$. Se cancelan salvo en un entorno diminuto, donde la fracción se dispara. Antes de usar un Padé, mira sus polos.

### Práctica (en la terminal): Padé [3/3] de eˣ con SciPy, contra Taylor de grado 6

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), con el entorno activado.

```
# Windows
cd $HOME\numerico
.venv\Scripts\activate

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `pade.py`. Usa `mpmath`, que se instaló junto con `sympy`.

```
import sys
import math
import warnings
import numpy as np
import matplotlib.pyplot as plt
import mpmath
from scipy.interpolate import pade

sys.stdout.reconfigure(encoding="utf-8")

c = [1 / math.factorial(k) for k in range(7)]   # coeficientes de eˣ hasta x⁶
with warnings.catch_warnings():                 # SciPy 1.18 avisa que pade se irá
    warnings.simplefilter("ignore", DeprecationWarning)
    p, q = pade(c, 3)                           # 3 = grado del DENOMINADOR
taylor = np.poly1d(c[::-1])

print("numerador   (de x⁰ a x³):", np.round(p.coeffs[::-1], 8))
print("denominador (de x⁰ a x³):", np.round(q.coeffs[::-1], 8))
pm, qm = mpmath.pade(c, 3, 3)                   # el reemplazo que sugiere SciPy
print("con mpmath:  q =", [round(float(v), 8) for v in qm])

t = np.linspace(-1, 1, 20001)
ep = np.abs(np.exp(t) - p(t) / q(t))
et = np.abs(np.exp(t) - taylor(t))
print(f"\nEn [-1, 1]: Padé [3/3] {ep.max():.2e}   Taylor 6 {et.max():.2e}")

print("\npolos:", np.round(q.r, 4))
print("\n    x     Padé [3/3]     Taylor 6          eˣ")
for x in [1, 3, 4, 4.6, 4.7]:
    print(f"{x:5.1f} {p(x) / q(x):14.4f} {taylor(x):12.4f} {math.exp(x):12.4f}")

s = np.linspace(-1, 6, 3000)
r = p(s) / q(s)
fig, (a, b) = plt.subplots(2, 1, figsize=(8, 7))
a.semilogy(t, ep, label="Padé [3/3]")
a.semilogy(t, et, "--", label="Taylor grado 6")
a.set_title("Error en [-1, 1]")
a.legend()
b.plot(s, np.exp(s), label="eˣ")
b.plot(s, np.where(np.abs(r) < 500, r, np.nan), "--", label="Padé [3/3]")
b.plot(s, taylor(s), ":", label="Taylor grado 6")
b.axvline(max(q.r.real[np.abs(q.r.imag) < 1e-9]), color="gray", lw=0.8)
b.set_ylim(-300, 500)
b.set_title("Lejos del origen: aparece el polo")
b.legend()
fig.tight_layout()
plt.savefig("pade.png", dpi=120)
plt.show()
```

2. Ejecútalo con `python pade.py`. Si tu versión de SciPy ya no trae `pade` (su documentación anuncia que se quita en la 1.20), arma `p` y `q` con `np.poly1d(pm[::-1])` y `np.poly1d(qm[::-1])`.

**Qué observar:** en $[-1,1]$ Padé erra $2{,}80\cdot10^{-5}$ y Taylor $2{,}26\cdot10^{-4}$. Lejos se invierte: en $x=4$ Padé da 77 y Taylor $48{,}6$, contra $54{,}6$; en $4{,}6$ y $4{,}7$ la fracción salta de $1280$ a $-1038$. ¿Entre qué valores de $x$ cambia el ganador?

## El hilo del curso: las aproximaciones racionales de Φ(x) que traen las bibliotecas

**Observación 9.19** (El hilo). Antes, $\Phi$ se sumó con su serie ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)), se invirtió con Newton ([cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)), se leyó de una tabla ([cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)) y se unió con splines ([cap. 7](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html)). Aquí se ve qué se ejecuta cuando pides `scipy.special.ndtr(x)`: cocientes de polinomios con coeficientes calculados de antemano.

Primero, lo que no alcanza. Con orden 7 en $[-1,1]$, Taylor erra $1{,}1\cdot10^{-4}$, Padé $[5/2]$ $2{,}0\cdot10^{-5}$ y Chebyshev $3{,}7\cdot10^{-7}$. Con orden 9 en $[-3,3]$: Taylor 1, Padé $[5/4]$ $0{,}0089$ y Chebyshev $2{,}9\cdot10^{-4}$. Ninguna llega a la doble precisión (*double precision*), y $\Phi$ tiende a 1, cosa que un polinomio no hace.

La salida tiene tres ingredientes: **partir** el dominio en tramos, **factorizar** la parte difícil (aquí $e^{-x^2/2}$) y aproximar lo que queda, que es mucho más suave.

Un clásico es la fórmula 26.2.17 del manual de Abramowitz y Stegun (debida a Zelen y Severo), para $x\ge0$:

$$
\Phi(x)\approx1-\varphi(x)\,(b_1t+b_2t^2+b_3t^3+b_4t^4+b_5t^5),\qquad t=\frac1{1+px},
$$

con $p=0{,}2316419$, $b_1=0{,}319381530$, $b_2=-0{,}356563782$, $b_3=1{,}781477937$, $b_4=-1{,}821255978$ y $b_5=1{,}330274429$. Su error absoluto es menor que $7{,}5\cdot10^{-8}$. No es un polinomio en $x$: es un polinomio en la función racional $t$, multiplicado por $\varphi(x)=e^{-x^2/2}/\sqrt{2\pi}$. Para $x<0$ se usa $\Phi(x)=1-\Phi(-x)$. En $x=1$ da $0{,}8413447404$, contra $0{,}8413447461$.

*Diagrama: **Absoluto y relativo.** El error de la 26.2.17 no pasa de $7{,}5\cdot10^{-8}$, pero la cola $1-\Phi(x)$ se hace tan chica que su error **relativo** crece: $1{,}6\cdot10^{-3}$ en $x=5$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-diagrama-10))

Una biblioteca quiere un error **relativo** pequeño también en la cola. El `ndtr` de SciPy sigue el código de [Cephes](https://github.com/scipy/xsf/blob/main/include/xsf/cephes/ndtr.h): escribe $\Phi$ con la función de error $\operatorname{erf}$ (*error function*) o su complemento $\operatorname{erfc}=1-\operatorname{erf}$ (*complementary error function*), evaluada en $t=x/\sqrt2$, y usa un cociente distinto en cada tramo. Los numeradores y denominadores se evalúan con Horner ([cap. 5](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html)).

*Diagrama: **Qué se ejecuta al pedir Φ(x)**, según el código de Cephes que usa SciPy.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#09-diagrama-9))

Calcular la cola con $\operatorname{erfc}$, sin restar de 1, evita la cancelación (*cancellation*) del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html).

## Ejercicios

**Ejercicio 9.1** ★☆☆. Halla la mejor constante para $x^2$ en $[0,3]$ y su error. ¿En qué puntos equioscila?

**Pista.** La banda horizontal va del mínimo al máximo.

**Solución.** $c=\frac{0+9}2=4{,}5$ y $E_0=4{,}5$. El error $x^2-4{,}5$ vale $-4{,}5$ en 0 y $+4{,}5$ en 3: dos puntos, $n+2$ con $n=0$.

**Ejercicio 9.2** ★☆☆. Encuentra la mejor recta para $x^2$ en $[0,1]$ con la construcción de cuerda y tangente.

**Pista.** La cuerda es $y=x$; ¿dónde tiene $x^2$ pendiente 1?

**Solución.** La tangente paralela toca en $c=\frac12$ y es $y=x-\frac14$. La recta del medio es $p(x)=x-\frac18$, con $E_1=\frac18$: error $+\frac18$ en 0 y en 1, y $-\frac18$ en $\frac12$. Es $\frac18T_2(2x-1)$, como pide [Corolario 9.12](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-intervalo): $2\cdot(1/4)^2=\frac18$.

**Ejercicio 9.3** ★★☆. Economiza $1+x+\frac{x^2}2+\frac{x^3}6$ a grado 2 y acota el error respecto de $e^x$ en $[-1,1]$.

**Pista.** $T_3/4=x^3-\frac34x$. El error de la cúbica es $0{,}051615$.

**Solución.** Se resta $\frac16\left(x^3-\frac34x\right)$: queda $1+\frac98x+\frac{x^2}2$. El cambio es a lo sumo $\frac1{24}=0{,}041667$ y el error, $\le0{,}093282$. Taylor de grado 2 erra $0{,}2183$.

**Ejercicio 9.4** ★★☆. Calcula el $[1/1]$ de $e^x$ y compáralo en $x=0{,}5$ y en $x=1$ con Taylor de grado 2.

**Pista.** El sistema es una sola ecuación: $c_1q_1=-c_2$.

**Solución.** $q_1=-\frac12$, $P=1+\frac x2$: $[1/1]=\dfrac{1+x/2}{1-x/2}$. En $0{,}5$ da $1{,}6667$ (error $0{,}018$), mejor que Taylor, $1{,}625$ (error $0{,}024$). En 1 da 3 (error $0{,}282$), peor que $2{,}5$ (error $0{,}218$): el polo en 2 ya se siente.

**Ejercicio 9.5** ★★☆. Un programa prueba una recta e imprime sus errores en tres puntos crecientes, $+0{,}3124$, $-0{,}2607$, $+0{,}3050$, y el error máximo en todo el intervalo, $0{,}3301$. ¿Entre qué valores está $E_1$? ¿Puede ser ya la mejor recta?

**Pista.** Una cota sale de [Teorema 9.4](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-vallee); la otra, de la definición.

**Solución.** El error alterna de signo en tres puntos, así que $E_1\ge0{,}2607$, el menor en valor absoluto. Y $E_1\le0{,}3301$, el máximo de este polinomio. No es la mejor: en ella habría tres puntos alternados con el mismo error, igual al máximo ([Teorema 9.5](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-equi)).

**Ejercicio 9.6** ★★★. Demuestra que si $f$ es impar en $[-1,1]$, su minimax de grado $n$ también es impar. ¿Qué pasa con $E_1(x^3)$ y $E_2(x^3)$?

**Pista.** Mira $r(x)=-p(-x)$ y usa la unicidad.

**Solución.** $\lVert f-r\rVert_\infty=\max\lvert f(x)+p(-x)\rvert=\max\lvert-f(-x)+p(-x)\rvert=\lVert f-p\rVert_\infty$, así que $r$ también es minimax y, por [Corolario 9.6](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-unico), $p=r$. Para $x^3$ el minimax de grado 2 es impar, luego de grado $\le1$: $E_2=E_1$. Por [Teorema 9.11](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html#an09-minimal) es $\frac34x$, con error $\frac14$.

**Ejercicio 9.7** ★★★. Muestra que $\cos x$ no tiene problema con $[2/2]$, pero que el sistema de $[1/1]$ es singular.

**Pista.** $c_0=1$, $c_1=0$, $c_2=-\frac12$, $c_3=0$, $c_4=\frac1{24}$.

**Solución.** En $[1/1]$: $0\cdot q_1=\frac12$, imposible. En $[2/2]$: $c_2q_1+c_1q_2=-c_3$ da $q_1=0$, y $c_3q_1+c_2q_2=-c_4$ da $q_2=\frac1{12}$. Entonces $P=1-\frac{5}{12}x^2$ y $[2/2]=\dfrac{12-5x^2}{12+x^2}$.

**Ejercicio 9.8** ★☆☆. Una tabla impresa por un programa que evalúa un Padé de $e^x$ dice:

`x = 4.6 1279.5479`

`x = 4.7 -1037.5545`

¿Qué pasó entre los dos puntos? ¿Sirve de algo achicar el paso de la tabla?

**Pista.** Un cociente de polinomios solo cambia de signo pasando por un cero o por un polo.

**Solución.** Valores tan grandes y de signos opuestos delatan un **polo**: el denominador del $[3/3]$ se anula en $x\approx4{,}644$. Achicar el paso no lo arregla: los valores crecen sin límite al acercarse. Hay que usar otro aproximante o reducir el argumento antes de aplicarlo.

## Con la IA

### Prompt para la IA: Ponme a prueba con equioscilación

```
Dame una función convexa sencilla en un intervalo. Yo hallaré la mejor recta y diré en qué puntos equioscila el error. Revisa cada paso y, si fallo, muéstrame con la cota de la Vallée Poussin cuánto me falta. Después cambia a una función que no sea convexa.
```

### Prompt para la IA: Revisa mi aproximante de Padé

```
Te daré los coeficientes de una serie y mi cálculo del aproximante [m/k]: el sistema, el denominador y el numerador. Comprueba que Qf − P empiece en la potencia m+k+1, dime dónde están los polos y en qué intervalo lo usarías.
```

## La idea clave

El mejor polinomio en norma infinita se reconoce por su error, que toca el máximo $n+2$ veces con signos alternos; Chebyshev es el caso en que eso se sabe hacer a mano, y de ahí salen la economización y los buenos nodos. Padé gana precisión con los mismos datos dividiendo polinomios, al precio de vigilar sus polos. **La mejor aproximación uniforme reparte el error por igual: el error equioscila.**

## Pruébate

### Pruébate

- **¿Qué minimiza el polinomio minimax?**
  Respuesta: El máximo de $\lvert f-p\rvert$ en el intervalo, no un promedio.
- **¿Cuántos puntos de equioscilación tiene al menos el mejor polinomio de grado 4?**
  Respuesta: Seis.
- **Un polinomio tiene un error que alterna en $n+2$ puntos pero no llega siempre al máximo. ¿Qué sabes?**
  Respuesta: Que $E_n$ está entre el menor de esos valores y el máximo del error.
- **¿Cuál es el mónico de grado $n$ más plano en $[-1,1]$?**
  Respuesta: $T_n/2^{n-1}$, con máximo $2^{1-n}$.
- **¿Cuánto cambia, a lo sumo, al economizar el término $a_Nx^N$?**
  Respuesta: $\lvert a_N\rvert/2^{N-1}$.
- **En $[m/k]$, ¿de qué tamaño es el sistema lineal?**
  Respuesta: $k\times k$: el numerador sale por sumas.
- **¿Por qué un Padé puede fallar aunque su contacto en 0 sea alto?**
  Respuesta: Porque puede tener un polo en el intervalo, o no existir.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se elige el punto inicial del algoritmo de Remez y qué hace la versión que cambia todos los puntos a la vez?
   Pista: busca «barycentric Remez algorithm».
2. ¿Qué es la curva que dibuja la tabla de Padé cuando hay bloques repetidos?
   Pista: busca «Padé table block structure».
3. ¿Qué son los dobletes de Froissart y cómo se eliminan?
   Pista: busca «Froissart doublets robust Padé».
4. ¿Cómo calcula tu lenguaje la exponencial de una matriz?
   Pista: lee la documentación de `scipy.linalg.expm`.

## Para saber más

### Para saber más

- [Padé approximations, DLMF 3.11(iv)](https://dlmf.nist.gov/3.11) · la sección de referencia del NIST (National Institute of Standards and Technology) sobre aproximación minimax, Chebyshev y Padé, en inglés
- [Remez algorithm](https://en.wikipedia.org/wiki/Remez_algorithm) · el algoritmo de intercambio y sus artículos originales, en inglés
- [Henri Padé](https://mathshistory.st-andrews.ac.uk/Biographies/Pade/) · biografía en MacTutor, en inglés
- [Pafnuty Chebyshev](https://mathshistory.st-andrews.ac.uk/Biographies/Chebyshev/) · biografía en MacTutor, con la memoria sobre mecanismos donde aparecen sus polinomios, en inglés
- [Abramowitz y Stegun, página 932](https://personal.math.ubc.ca/~cbm/aands/page_932.htm) · la fórmula 26.2.17 en el manual escaneado, en inglés
- [scipy.linalg.expm](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.expm.html) · exponencial de matrices con aproximantes de Padé, en inglés
- [Approximation Theory and Approximation Practice](https://www.chebfun.org/ATAP/) · la página del libro de Trefethen, en inglés
