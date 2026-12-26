---
titulo: "Diferencias finitas y ecuaciones en diferencias"
curso: "Análisis numérico"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Diferencias finitas y ecuaciones en diferencias

*Una recurrencia de dos líneas con solución exacta $3^{-n}$ devuelve, en el término 30, un número trescientos mil millones de veces demasiado grande. Este capítulo construye el cálculo de las sucesiones (diferencias, sumas y ecuaciones en diferencias) y explica cuándo una fórmula correcta no se puede computar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma esta regla: cada término es diez tercios del anterior menos el de antes,

$$
x_{n+2}=\frac{10}{3}\,x_{n+1}-x_n,\qquad x_0=1,\quad x_1=\frac13 .\tag{12.1}
$$

Con esos dos datos la solución exacta es $x_n=3^{-n}$: compruébalo, $\frac{10}3\cdot\frac13-1=\frac19$. Ahora hazlo en una máquina, término por término:

| $n$ | calculado | exacto $3^{-n}$ |
|---|---|---|
| 10 | $1{,}6935\cdot10^{-5}$ | $1{,}6935\cdot10^{-5}$ |
| 15 | $6{,}98\cdot10^{-8}$ | $6{,}97\cdot10^{-8}$ |
| 17 | $8{,}86\cdot10^{-9}$ | $7{,}74\cdot10^{-9}$ |
| 20 | $3{,}03\cdot10^{-8}$ | $2{,}87\cdot10^{-10}$ |
| 30 | $1{,}77\cdot10^{-3}$ | $4{,}86\cdot10^{-15}$ |

No hay ningún error de programación. La regla es correcta, los datos son correctos hasta la última cifra que la máquina puede guardar y, sin embargo, la sucesión da la vuelta y **crece**.

*Diagrama: **Lo que pasó.** La máquina sigue la solución que se pidió hasta que la tapa otra, diminuta al principio, que la misma regla permite y que crece como $3^n$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-diagrama-1))

Para entenderlo hace falta una teoría de las ecuaciones que relacionan términos de una sucesión, las **ecuaciones en diferencias** (*difference equations*). Se parecen a las ecuaciones diferenciales: antes de resolverlas hay que aprender a «derivar» y a «integrar» sucesiones.

**Observación 12.1** (los dibujos). Como en todo el curso ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)): valor exacto en el color de acento, grueso; aproximación principal en naranja con guiones; segundo método en verde; error en el color del texto y cota en gris con puntos. Los errores se dibujan en ejes logarítmicos.

## Los operadores Δ, ∇, E y δ, y sus propiedades

> **Imagínalo así.** Una libreta con el saldo de cada día. «Cuánto cambió respecto a mañana», «cuánto cambió respecto a ayer» y «cuál es el saldo de mañana» son tres preguntas sobre la misma columna de números. Cada pregunta es un **operador**: recibe una columna y devuelve otra.

Sea $f$ una función, o una sucesión $f_i=f(x_0+ih)$ medida con **paso** (*step*) $h$.

**Definición 12.2** (los cuatro operadores)

- **Diferencia hacia adelante** (*forward difference*): $\Delta f(x)=f(x+h)-f(x)$.
- **Diferencia hacia atrás** (*backward difference*): $\nabla f(x)=f(x)-f(x-h)$.
- **Diferencia central** (*central difference*): $\delta f(x)=f\bigl(x+\tfrac h2\bigr)-f\bigl(x-\tfrac h2\bigr)$. Usa los **puntos medios**.
- **Traslación** (*shift operator*): $Ef(x)=f(x+h)$. La identidad se escribe $I$.

**Ejemplo 12.3** (el mismo número en tres sitios). Con $f(x)=x^2$ y $h=1$: $\Delta f(x)=2x+1$, $\nabla f(x)=2x-1$ y $\delta f(x)=2x$. En $x=3$ valen $7$, $5$ y $6$. Pero $\Delta f(3)$, $\nabla f(4)$ y $\delta f(3{,}5)$ son el mismo número, $16-9=7$: la resta es una sola y cada operador la anota en un renglón distinto.

*Diagrama: **Dónde se anota cada diferencia.** Las tres restan $y_2-y_1$. Cambia el nodo al que se la asigna, y de eso depende qué tan bien aproxime a una derivada ([cap. 10](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html)).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-diagrama-2))

Los operadores son **lineales** y se pueden componer, sumar y elevar a potencias: $\Delta^2=\Delta\Delta$. Por eso hay un álgebra.

**Proposición 12.4** (relaciones entre los operadores). Sobre las funciones definidas en toda la recta:

1. $\Delta=E-I$, $\nabla=I-E^{-1}$ y $\delta=E^{1/2}-E^{-1/2}$, con $E^{t}f(x)=f(x+th)$.
2. Todos conmutan entre sí.
3. $\nabla=E^{-1}\Delta$ y $\delta=E^{-1/2}\Delta$.
4. Para $k\ge0$:

$$
\Delta^kf(x)=\sum_{j=0}^{k}(-1)^{k-j}\binom kj f(x+jh).\tag{12.2}
$$

**Demostración · [Proposición 12.4](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-algebra).** 1 es la definición escrita con $E$. 2: cada operador es un polinomio en las traslaciones $E^t$, y $E^sE^t=E^{s+t}=E^tE^s$. 3: $E^{-1}\Delta=E^{-1}(E-I)=I-E^{-1}=\nabla$ y, del mismo modo, $E^{-1/2}(E-I)=E^{1/2}-E^{-1/2}=\delta$. 4: como $E$ e $I$ conmutan, vale el binomio de Newton, $\Delta^k=(E-I)^k=\sum_j\binom kjE^j(-I)^{k-j}$, y $E^jf(x)=f(x+jh)$.

∎

La regla del producto se parece a la del Cálculo, con una traslación de más.

**Proposición 12.5** (diferencia de un producto). $\Delta(fg)(x)=f(x)\,\Delta g(x)+g(x+h)\,\Delta f(x)$.

**Demostración · [Proposición 12.5](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-producto).** Se resta y suma $f(x)g(x+h)$:

$$
\begin{aligned}
\Delta(fg)(x)&=f(x+h)g(x+h)-f(x)g(x)\\
&=\bigl[f(x+h)-f(x)\bigr]g(x+h)+f(x)\bigl[g(x+h)-g(x)\bigr].
\end{aligned}
$$

∎

> **Laboratorio interactivo: Los cuatro operadores: aplícalos a una sucesión de valores y mira cada resultado alineado con su posición en la tabla**
>
> Al cargar está la tabla de $\Phi$ del curso. Cambia el operador y mira dónde cae el resultado. Sube el orden a $3$ y mueve el primer dato usado. Con $2^x$, compara la columna de $\Delta^k$ con la de los datos: ¿qué función se parece a su propia derivada?
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-lab-1

## Diferencias de orden superior y la tabla de diferencias: detectar errores en una tabla

Si se restan datos vecinos, luego las restas vecinas, y así sucesivamente, sale una **tabla de diferencias** (*difference table*) triangular. Es la versión con paso constante de las diferencias divididas del [cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html): $f[x_i,\dots,x_{i+k}]=\Delta^kf_i/(k!\,h^k)$.

**Observación 12.6** (El hilo). La tabla de $\Phi$ en $x=0(0{,}5)3$ se leyó entre renglones con polinomios ([cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)) y con un spline ([cap. 7](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html)). Aquí se le calculan todas las diferencias, que son los coeficientes de la **fórmula de Newton hacia adelante**, y se usa otra tabla de $\Phi$, más fina, para cazar errores.

*Diagrama: **La tabla triangular de $\Phi$,** en diezmilésimas. La diagonal de arriba da las diferencias hacia adelante del primer dato; la de abajo, las diferencias hacia atrás del último.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-diagrama-3))

Con $x=x_0+sh$, la fórmula de Newton es la «serie binomial» de la traslación.

**Proposición 12.7** (Newton hacia adelante). El polinomio de grado $\le n$ que pasa por $(x_0+ih,f_i)$, $i=0,\dots,n$, es

$$
p(x_0+sh)=\sum_{k=0}^{n}\binom sk\,\Delta^kf_0,\qquad\binom sk=\frac{s(s-1)\dotsm(s-k+1)}{k!}.\tag{12.3}
$$

**Demostración · [Proposición 12.7](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-newton).** El lado derecho es un polinomio en $s$ de grado $\le n$. En $s=i$ entero, con $0\le i\le n$, los términos con $k>i$ se anulan y queda $\sum_{k\le i}\binom ik\Delta^kf_0=(I+\Delta)^if_0=E^if_0=f_i$. Por la unicidad del interpolante ([cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)), es $p$.

∎

Para $\Phi(1{,}2)$ se tiene $s=2{,}4$. Las sumas parciales de [(12.3)](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#eq:an12-newton) son $0{,}5$; $0{,}9596$; $0{,}8895$; $0{,}8859$; $0{,}8850$; $0{,}884866$ y $0{,}884864$. El valor exacto es $0{,}884930$: con datos de cuatro decimales no se puede pedir mucho más.

### Los polinomios se delatan

**Proposición 12.8** (diferencias de un polinomio). Si $p$ tiene grado $n$ y coeficiente principal $a_n$, entonces $\Delta^np(x)=n!\,a_nh^n$ para todo $x$, y $\Delta^{n+1}p=0$.

**Demostración · [Proposición 12.8](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-polinomio).** Para $p$ de grado $n\ge1$, $\Delta p(x)=p(x+h)-p(x)$. Los términos $a_nx^n$ se cancelan y el término de grado $n-1$ que queda es $n\,a_nh\,x^{n-1}$. Así, cada $\Delta$ baja el grado en uno y multiplica el coeficiente principal por $(\text{grado})\cdot h$. Tras $n$ pasos queda la constante $n!\,a_nh^n$, y su diferencia es cero.

∎

Para una función suave que no es polinomio hay un «teorema del valor medio» de orden $k$.

**Teorema 12.9** (valor medio para diferencias). Si $f\in C^k$, existe $\xi\in[x,x+kh]$ con $\Delta^kf(x)=h^kf^{(k)}(\xi)$.

**Demostración · [Teorema 12.9](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-valormedio).** Por el teorema fundamental, $\Delta f(x)=\int_0^hf'(x+t_1)\,dt_1$. Aplicando $\Delta$ de nuevo dentro de la integral, $k$ veces:

$$
\Delta^kf(x)=\int_0^h\!\!\dotsm\!\int_0^h f^{(k)}(x+t_1+\dotsb+t_k)\,dt_1\dotsm dt_k .
$$

El integrando es continuo, así que su promedio sobre el cubo $[0,h]^k$, de volumen $h^k$, es un valor suyo (teorema del valor intermedio): $f^{(k)}(\xi)$.

∎

Si $h^k\lvert f^{(k)}\rvert$ es pequeño, las diferencias altas deberían ser casi cero. Lo que se ve en su lugar es **ruido de redondeo** (*round-off noise*).

**Proposición 12.10** (cuánto ruido cabe). Si cada dato tiene un error de redondeo de a lo sumo $\eta$, la diferencia $\Delta^k$ cambia como máximo en $2^k\eta$.

**Demostración · [Proposición 12.10](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-ruido).** $\Delta^k$ es lineal: basta aplicarlo a los errores $\epsilon_j$. Por [(12.2)](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#eq:an12-binomial), $\lvert\Delta^k\epsilon\rvert\le\sum_j\binom kj\lvert\epsilon_j\rvert\le2^k\eta$.

∎

En una tabla de $\Phi$ con $h=0{,}1$ y cuatro decimales, $\eta$ es media diezmilésima: en $\Delta^4$ cabe un ruido de hasta $8$ diezmilésimas, y el que aparece llega a $5$.

### Un error se abre en abanico

Ahora supón que **un** dato está mal escrito: en lugar de $y_m$ pusieron $y_m+\epsilon$.

**Teorema 12.11** (el abanico binomial). El cambio que un error $\epsilon$ en $y_m$ produce en $\Delta^ky_j$ es

$$
(-1)^{k-m+j}\binom{k}{m-j}\,\epsilon\qquad(0\le m-j\le k),
$$

y es cero en las demás posiciones. En particular, en la cuarta diferencia aparece $\epsilon\,(1,-4,6,-4,1)$.

**Demostración · [Teorema 12.11](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-abanico).** La diferencia es lineal, así que el cambio es $\Delta^ke_j$, donde $e$ vale $\epsilon$ en la posición $m$ y cero en las otras. En [(12.2)](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#eq:an12-binomial), con $x$ en el nodo $j$, el único sumando no nulo es el de $j+i=m$, o sea $i=m-j$, con coeficiente $(-1)^{k-i}\binom ki$.

∎

*Diagrama: **El abanico.** Cada columna es una fila del triángulo de Pascal con signos alternados.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-diagrama-4))

Ese dibujo es una firma. El ruido es desordenado y la función cambia despacio; un error aislado deja un grupo grande, simétrico y alternado, centrado en el dato culpable.

*Diagrama: **Cazar un error.** El centro del abanico señala el dato; su tamaño, el error.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-diagrama-5))

> **Laboratorio interactivo: La tabla de diferencias: introduce un error en un dato y mira cómo se abre en abanico con coeficientes binomiales**
>
> Con el polinomio cúbico, $\Delta^4$ es cero en todas partes salvo por el abanico. Cambia el dato, el tamaño y el orden. Luego pasa a la tabla de $\Phi$, donde además hay ruido: ¿desde qué $\lvert\epsilon\rvert$ se distingue el error? El **modo detective** esconde uno para que lo encuentres.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-lab-2

**Observación 12.12** (donde no sirve). Un error cerca del borde deja el abanico incompleto, y varios errores juntos se superponen. Y si la función no es suave a la escala de $h$, sus diferencias altas no son pequeñas: con $h=0{,}5$, las de $\Phi$ no se apagan y un error de $0{,}001$ pasaría inadvertido.

## La relación E = eʰᴰ entre la traslación y la derivada

Sea $D=d/dx$. El teorema de Taylor dice que

$$
f(x+h)=f(x)+hf'(x)+\frac{h^2}{2!}f''(x)+\dotsb
$$

Si la serie de la exponencial se escribe con el operador $hD$ en lugar de un número, sale exactamente el lado derecho.

**Teorema 12.13** (E = e^{hD})

$$
E=e^{hD}=\sum_{k=0}^{\infty}\frac{h^k}{k!}D^k\tag{12.4}
$$

es exacta sobre los polinomios, donde la suma es finita, y sobre las funciones analíticas que coinciden en $[x,x+h]$ con una función holomorfa en un disco de centro $x$ y radio $R>\lvert h\rvert$.

**Demostración · [Teorema 12.13](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-ehd).** Para un polinomio de grado $n$, $D^kp=0$ si $k>n$, y el desarrollo de Taylor de grado $n$ es exacto (su resto contiene $p^{(n+1)}=0$): $p(x+h)=\sum_{k\le n}h^kp^{(k)}(x)/k!$. Con esa hipótesis, la serie de Taylor en $x$ converge a $f(x+h)$ ([Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html)), y esa serie es [(12.4)](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#eq:an12-ehd) aplicada a $f$.

∎

*Diagrama: **Trasladar sumando derivadas.** Con suficientes términos de $e^{hD}$ el polinomio de Taylor llega a $f(x+h)$, pero no mejora en cada paso: aquí el de grado $3$ queda más lejos que el de grado $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-diagrama-6))

Fuera de esas hipótesis puede fallar: para $f(x)=e^{-1/x^2}$, con $f(0)=0$, todas las derivadas en $0$ son nulas y la serie da $0$, no $f(h)$.

De $E=I+\Delta$ salen $\Delta=e^{hD}-I$, $\nabla=I-e^{-hD}$ y $\delta=2\operatorname{senh}(hD/2)$. También se puede despejar la derivada.

**Corolario 12.14** (la derivada en diferencias). Sobre los polinomios,

$$
hD=\ln(I+\Delta)=\Delta-\frac{\Delta^2}2+\frac{\Delta^3}3-\frac{\Delta^4}4+\dotsb
$$

**Demostración · [Corolario 12.14](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-derivada).** Sobre los polinomios de grado $\le n$, $(hD)^{n+1}=0$ y $\Delta^{n+1}=0$, así que todas las series son sumas finitas. La identidad $\ln\bigl(1+(e^z-1)\bigr)=z$ es una igualdad de series de potencias en $z$; al truncarla en grado $n$ se puede sustituir $z=hD$, porque los términos sobrantes contienen $(hD)^{n+1}=0$.

∎

Cortar la serie tras uno, dos o tres términos da fórmulas de derivación de orden $1$, $2$ y $3$. El [cap. 10](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html) estudia las de orden $1$ y $2$ con su error y el redondeo.

## Cálculo de sumas: la antidiferencia, la suma por partes y los factoriales descendentes

Aquí $h=1$. En el Cálculo, integrar es buscar una primitiva ([teorema fundamental](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html)). Sumar es lo mismo con $\Delta$ en lugar de $D$.

**Definición 12.15** (antidiferencia). $F$ es una **antidiferencia** (*antidifference* o *indefinite sum*) de $f$ si $\Delta F=f$.

**Teorema 12.16** (teorema fundamental de las sumas). Si $\Delta F=f$ y $a<b$ son enteros, entonces

$$
\sum_{k=a}^{b-1}f(k)=F(b)-F(a).\tag{12.5}
$$

El extremo de arriba queda **excluido**. Dos antidiferencias de $f$ difieren en una función de período $1$ (sobre los enteros, en una constante).

**Demostración · [Teorema 12.16](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-tfs).** $\sum_{k=a}^{b-1}\bigl[F(k+1)-F(k)\bigr]$ es **telescópica** (*telescoping*): cada $F(k)$ intermedio aparece una vez con $+$ y otra con $-$. Si $\Delta F=\Delta G$, entonces $\Delta(F-G)=0$, es decir, $(F-G)(x+1)=(F-G)(x)$.

∎

Falta saber hallar $F$. Las potencias $x^n$ no sirven: $\Delta x^2=2x+1$. Las que sí se comportan como potencias son otras.

**Definición 12.17** (factorial descendente). El **factorial descendente** (*falling factorial*) es $x^{\underline n}=x(x-1)\dotsm(x-n+1)$, con $x^{\underline0}=1$.

**Proposición 12.18** (la regla de la potencia). $\Delta x^{\underline n}=n\,x^{\underline{n-1}}$. Por tanto $x^{\underline{n+1}}/(n+1)$ es una antidiferencia de $x^{\underline n}$.

**Demostración · [Proposición 12.18](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-potencia).** $(x+1)^{\underline n}=(x+1)\,x^{\underline{n-1}}$ y $x^{\underline n}=x^{\underline{n-1}}(x-n+1)$. Al restar queda $x^{\underline{n-1}}\bigl[(x+1)-(x-n+1)\bigr]=n\,x^{\underline{n-1}}$.

∎

Todo polinomio se escribe en factoriales descendentes, por ejemplo $x^2=x^{\underline2}+x^{\underline1}$ y $x^3=x^{\underline3}+3x^{\underline2}+x^{\underline1}$. Los coeficientes son los [números de Stirling de segunda especie](https://dlmf.nist.gov/26.8), tabulados en la biblioteca digital de funciones matemáticas (DLMF, *Digital Library of Mathematical Functions*).

**Ejemplo 12.19** (suma de cuadrados). Para $f(x)=x^2$ una antidiferencia es $F(x)=\frac13x^{\underline3}+\frac12x^{\underline2}$. Entonces $\sum_{k=0}^{9}k^2=F(10)-F(0)=240+45=285$.

> **Laboratorio interactivo: Sumar como integrar: escribe un polinomio en factoriales descendentes y mira su antidiferencia y la suma telescópica paso a paso**
>
> Al cargar, $f(x)=x^2$ de $0$ a $9$. Baja el paso del cálculo a $1$, avanza paso a paso y mueve el término resaltado: el escalón mide exactamente $f(x)$. Prueba $x^3$ y después un polinomio con coeficientes negativos.
>
> Polinomio f(x) = a₃x³ + a₂x² + a₁x + a₀ (enteros de −9 a 9).
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-lab-3

Las potencias de base $a$ son aún más fáciles: $\Delta a^x=(a-1)a^x$, así que $a^x/(a-1)$ es una antidiferencia. Para productos está la integración por partes de las sumas.

**Teorema 12.20** (suma por partes)

$$
\sum_{k=a}^{b-1}u_k\,\Delta v_k=u_bv_b-u_av_a-\sum_{k=a}^{b-1}v_{k+1}\,\Delta u_k .\tag{12.6}
$$

**Demostración · [Teorema 12.20](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-partes).** Por [Proposición 12.5](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-producto), $\Delta(u_kv_k)=u_k\Delta v_k+v_{k+1}\Delta u_k$. Se suma de $a$ a $b-1$ y se aplica [(12.5)](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#eq:an12-tfs) al lado izquierdo, que da $u_bv_b-u_av_a$. Al despejar queda [(12.6)](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#eq:an12-partes).

∎

*Diagrama: **La suma por partes es un área.** La región en forma de L se cubre con franjas horizontales y verticales.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-diagrama-7))

**Ejemplo 12.21** (una suma con dos factores). Para $\sum_{k=0}^{9}k\,2^k$, toma $u_k=k$ y $v_k=2^k$, con $\Delta v_k=2^k$. Entonces la suma vale $10\cdot2^{10}-0-\sum_{k=0}^{9}2^{k+1}=10240-2046=8194$.

## Ecuaciones lineales en diferencias: teoría general y espacio de soluciones

**Definición 12.22** (ecuación lineal en diferencias). Una **ecuación lineal en diferencias** (*linear difference equation*) de orden $k$ es

$$
a_k(n)x_{n+k}+\dotsb+a_1(n)x_{n+1}+a_0(n)x_n=g(n),\qquad n\ge0,\tag{12.7}
$$

con $a_k(n)\neq0$ y $a_0(n)\neq0$. Es **homogénea** (*homogeneous*) si $g=0$.

La condición $a_k\neq0$ permite avanzar; la condición $a_0\neq0$ permite retroceder. Los **valores iniciales** (*initial values*) son $x_0,\dots,x_{k-1}$.

**Teorema 12.23** (existencia, unicidad y dimensión). Dados $x_0,\dots,x_{k-1}$ hay exactamente una sucesión que cumple [(12.7)](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#eq:an12-general). Las soluciones de la homogénea forman un espacio vectorial de dimensión $k$. Toda solución de la completa es una solución particular más una de la homogénea.

**Demostración · [Teorema 12.23](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-dimension).** Como $a_k(n)\neq0$, la ecuación despeja $x_{n+k}$ a partir de los $k$ anteriores, y por inducción existe y es única. La homogénea es lineal: sumas y múltiplos de soluciones son soluciones. La aplicación que lleva una solución $x$ al vector $(x_0,\dots,x_{k-1})\in\mathbb R^k$ es lineal, inyectiva (por la unicidad) y sobreyectiva (por la existencia): es un isomorfismo y la dimensión es $k$. Finalmente, si $x$ y $y$ resuelven la completa, $x-y$ resuelve la homogénea.

∎

Es la misma estructura que en las [ecuaciones diferenciales lineales](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html). Basta hallar $k$ soluciones independientes y una particular.

## Coeficientes constantes: la ecuación característica y el método del operador inverso

Con coeficientes constantes, la homogénea se escribe $p(E)x=0$, donde $p(r)=a_kr^k+\dotsb+a_0$ con $a_k\neq0\neq a_0$. La **ecuación característica** (*characteristic equation*) es $p(r)=0$.

**Teorema 12.24** (raíces simples y dobles). 1. $p(E)\,r^n=p(r)\,r^n$. Así, $r^n$ es solución si y solo si $p(r)=0$.
2. Si $r$ es raíz doble, $n\,r^n$ también es solución.
3. Si hay $k$ raíces distintas, sus potencias forman una base. Con orden $2$ y raíz doble, $(A+Bn)r^n$ es la solución general.

**Demostración · [Teorema 12.24](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-caracteristica).** 1: $p(E)r^n=\sum_ja_jr^{n+j}=r^n\sum_ja_jr^j$. 2: $p(E)(nr^n)=\sum_ja_j(n+j)r^{n+j}=r^n\bigl[n\,p(r)+r\,p'(r)\bigr]$, que es cero porque en una raíz doble $p(r)=p'(r)=0$. 3: por [Teorema 12.23](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-dimension) basta que sean independientes, es decir, que sus primeros $k$ valores lo sean. Para raíces distintas $r_i$ la matriz con entradas $r_i^n$, $0\le n<k$, es de Vandermonde, con determinante $\prod_{i<j}(r_j-r_i)\neq0$. Para la raíz doble, los vectores $(1,r)$ y $(0,r)$ son independientes porque $r\neq0$.

∎

Una raíz de multiplicidad $m$ aporta $r^n,nr^n,\dots,n^{m-1}r^n$. Si $p$ es real y las raíces complejas son $\rho e^{\pm i\theta}$, las combinaciones reales son $\rho^n(A\cos n\theta+B\operatorname{sen}n\theta)$.

*Diagrama: **Las raíces deciden la forma.** El módulo dice si crece o decae; el signo o el ángulo, si oscila.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-diagrama-8))

**Ejemplo 12.25** (Fibonacci). $x_{n+2}=x_{n+1}+x_n$ tiene $r^2-r-1=0$, con raíces $1{,}6180$ y $-0{,}6180$. Con $x_0=0$, $x_1=1$ resulta $x_n=\bigl(1{,}6180^n-(-0{,}6180)^n\bigr)/\sqrt5$.

Fibonacci como objeto de conteo está en [Matemáticas discretas](https://aaramirez.github.io/matematicas-discretas/04-recurrencias.html), y las rentas variables, en [Matemática financiera](https://aaramirez.github.io/mate-matematica-financiera/08-rentas-variables.html).

> **Laboratorio interactivo: La ecuación característica: mueve los coeficientes de una recurrencia de segundo orden y mira las raíces en el plano y la forma de la solución**
>
> Empieza con el ejemplo de la apertura. Prueba los otros botones y busca, con los deslizadores, dónde las raíces dejan de ser reales y dónde cruzan la circunferencia de radio $1$. Cambia $x_1$ en el primer ejemplo, apenas, y mira qué pasa con la fórmula.
>
> Recurrencia xₙ₊₂ = p·xₙ₊₁ + q·xₙ. Ecuación característica: r² = p·r + q.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-lab-4

### El operador inverso

Para una particular de $p(E)x=g$ se usa el **operador inverso** (*inverse operator*): se escribe formalmente $x=\dfrac1{p(E)}\,g$ y se calcula ese «cociente» según la forma de $g$.

**Proposición 12.26** (dos reglas del operador inverso). 1. Si $g(n)=b^n$ y $p(b)\neq0$, $x_n=b^n/p(b)$ es particular. Si $b$ es raíz simple, lo es $x_n=n\,b^{n-1}/p'(b)$.
2. Si $g$ es un polinomio y $p(1)\neq0$, se escribe $p(E)=p(I+\Delta)$ y se desarrolla $1/p(1+z)=\sum c_jz^j$; entonces $x=\sum_jc_j\Delta^jg$, que es una suma finita.

**Demostración · [Proposición 12.26](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-inverso).** 1: $p(E)b^n=p(b)b^n$. Si $p(b)=0$, por el cálculo de [Teorema 12.24](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-caracteristica), $p(E)(nb^n)=b^{n+1}p'(b)$; se divide por $b\,p'(b)$. 2: sea $q(z)=p(1+z)$ y $c(z)$ el desarrollo truncado de $1/q(z)$ en grado $d$, el de $g$. Entonces $q(z)c(z)=1+z^{d+1}R(z)$. Al sustituir $z=\Delta$ y aplicar a $g$, el segundo término se anula porque $\Delta^{d+1}g=0$: $p(E)\,c(\Delta)g=g$.

∎

**Ejemplo 12.27** (una ecuación, tres lados derechos). Para $p(r)=r^2-5r+6=(r-2)(r-3)$:

- con $g=4^n$: $p(4)=2$, particular $4^n/2$;
- con $g=2^n$ (resonancia, *resonance*): $p'(2)=-1$, particular $-n\,2^{n-1}$;
- con $g=n$: $p(1+z)=2-3z+z^2$ y $1/p(1+z)=\frac12+\frac34z+\dotsb$, así que la particular es $\frac n2+\frac34$.

*Diagrama: **El método completo.** Primero las raíces, luego la particular y al final las constantes.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-diagrama-9))

## Estabilidad de una recurrencia: por qué una fórmula exacta puede dar basura en la máquina

Ahora se explica la apertura. La solución general de [(12.1)](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#eq:an12-rec) es $x_n=A\,3^n+B\,3^{-n}$. Los datos $x_0=1$, $x_1=\frac13$ piden $A=0$. Pero cada operación de la máquina redondea ([cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)), y un redondeo en el paso $n$ es lo mismo que cambiar un poco el dato desde el que se sigue: introduce una pizca de $3^n$. En este cálculo el resultado se comporta como $3^{-n}+A\,3^n$ con $A\approx8{,}6\cdot10^{-18}$. Ojo: no basta con culpar a que $\frac13$ no sea exacto. Cada producto y cada resta redondean, y aportan errores del mismo tamaño.

**Teorema 12.28** (cómo crece una perturbación). Sea $x_{n+2}=p\,x_{n+1}+q\,x_n$ con raíces distintas $\lvert r_1\rvert>\lvert r_2\rvert>0$, y $\hat x_n$ la sucesión calculada, con $\hat x_{n+2}=p\,\hat x_{n+1}+q\,\hat x_n+\eta_n$ y datos exactos. El error $e_n=\hat x_n-x_n$ es

$$
e_n=\sum_{k=0}^{n-2}\eta_k\,g_{n-1-k},\qquad g_m=\frac{r_1^m-r_2^m}{r_1-r_2}.\tag{12.8}
$$

**Demostración · [Teorema 12.28](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-estabilidad).** El error cumple $e_{n+2}=p\,e_{n+1}+q\,e_n+\eta_n$ con $e_0=e_1=0$. La sucesión $g_m$ resuelve la homogénea y tiene $g_0=0$, $g_1=1$. Sea $s_n$ el lado derecho de [(12.8)](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#eq:an12-error), con $s_0=s_1=0$. Como $g_0=0$, se pueden alargar o acortar las sumas en ese término, y queda

$$
\begin{aligned}
s_{n+2}-p\,s_{n+1}-q\,s_n&=\eta_n\,(g_1-p\,g_0)\\
&\quad+\sum_{k=0}^{n-1}\eta_k\,\bigl(g_{n+1-k}-p\,g_{n-k}-q\,g_{n-1-k}\bigr).
\end{aligned}
$$

Cada paréntesis de la suma es cero y el primer término es $\eta_n$. Así, $s$ cumple la misma recurrencia que $e$, con los mismos datos, y por [Teorema 12.23](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-dimension) son iguales.

∎

Como $g_m\approx r_1^m/(r_1-r_2)$, el error crece como $r_1^n$ **sea cual sea** la solución buscada. Si la que se quiere es $B\,r_2^n$, el error relativo crece como $\lvert r_1/r_2\rvert^n$. Aquí $\lvert r_1/r_2\rvert=9$ y con $u\approx1{,}1\cdot10^{-16}$ se pierden todas las cifras cuando $u\,9^n\approx1$, es decir, $n\approx17$. Es lo que muestra la tabla.

**Definición 12.29** (solución dominante y dominada). La solución asociada a la raíz de mayor módulo es **dominante** (*dominant*); las otras, **dominadas** (*recessive* o *minimal*). Calcular hacia adelante es **inestable** (*unstable*) cuando la solución que se quiere es la dominada.

Si en cambio se piden $x_0=1$, $x_1=3$, la solución $3^n$ es la dominante, el error relativo se queda en el nivel de $u$ y la misma regla funciona bien. La inestabilidad es de la pareja (recurrencia, solución), no de la fórmula.

### El mismo mal en una integral

Considera $I_n=\int_0^1x^ne^{x-1}\,dx$. Integrando por partes, $I_n=1-n\,I_{n-1}$, con $I_0=1-1/e$. Parece el método ideal: una resta por término.

> **Laboratorio interactivo: Una recurrencia inestable: calcula ∫₀¹ xⁿeˣ⁻¹ dx hacia adelante y hacia atrás y mira cuál explota**
>
> Al cargar, hacia adelante hasta $n=20$ y hacia atrás desde $I_{40}=0$. Cambia el valor inventado para empezar hacia atrás, incluso a $10$, y mira si $I_{20}$ lo nota. Baja el punto de partida hasta $21$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-lab-5

Lo que sabemos de antemano de la integral: el integrando es positivo y, como $x\le e^{x-1}\le1$ en $[0,1]$,

$$
\frac1{n+2}\le I_n\le\frac1{n+1}.
$$

Hacia adelante la máquina da $I_{18}=-0{,}029$ e $I_{20}=-30{,}19$. El valor correcto de $I_{20}$ es $0{,}045545$.

**Teorema 12.30** (el error de I_n en cada dirección). Sin contar redondeos nuevos:

1. Hacia adelante, un error $\epsilon_0$ en $I_0$ produce en $I_n$ el error $(-1)^n\,n!\,\epsilon_0$.
2. Hacia atrás con $I_{n-1}=(1-I_n)/n$, un error $\epsilon_N$ en $I_N$ produce en $I_m$ ($m<N$) el error $(-1)^{N-m}\,\dfrac{m!}{N!}\,\epsilon_N$.

**Demostración · [Teorema 12.30](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-integral).** Los errores cumplen la recurrencia homogénea, porque los unos se cancelan al restar. Hacia adelante, $\epsilon_n=-n\,\epsilon_{n-1}$; por inducción, $\epsilon_n=(-1)^nn!\,\epsilon_0$. Hacia atrás, $\epsilon_{n-1}=-\epsilon_n/n$; al bajar de $N$ a $m$ se divide por $N(N-1)\dotsm(m+1)=N!/m!$.

∎

El $I_0$ guardado en la máquina difiere del exacto en $-1{,}2\cdot10^{-17}$, y $20!\approx2{,}4\cdot10^{18}$: el producto es $-30$. Hacia atrás, empezar con $I_{40}=0$ (un error menor que $1/41$) deja en $I_{20}$ un error de unos $10^{-31}$: se obtiene $0{,}045544884$ con todas las cifras. No hace falta saber nada de $I_{40}$.

*Diagrama: **Misma ecuación, dirección contraria.** Ir hacia adelante multiplica el error; ir hacia atrás lo divide.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#12-diagrama-10))

Cuando no hay una fórmula para la dirección estable, el [algoritmo de Miller](https://dlmf.nist.gov/3.6) repite la idea: recurrir hacia atrás desde muy lejos con un valor inventado y normalizar. En el [cap. 14](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html) reaparece: un método multipaso es una recurrencia, y sus raíces deciden si el error de arranque muere o explota.

### Práctica (en la terminal): Resolver una ecuación en diferencias con rsolve y ver en qué término la iteración se separa de la fórmula

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), con el entorno activado.

```
# Windows
cd $HOME\numerico
.venv\Scripts\activate

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `recurrencia.py` en la carpeta.

```
import sys
import matplotlib.pyplot as plt
import sympy as sp

sys.stdout.reconfigure(encoding="utf-8")

def resolver(x0, x1):
    """Fórmula cerrada de x(n+2) - (10/3) x(n+1) + x(n) = 0."""
    n = sp.symbols("n", integer=True)
    y = sp.Function("y")
    ec = y(n + 2) - sp.Rational(10, 3) * y(n + 1) + y(n)
    return n, sp.rsolve(ec, y(n), {y(0): x0, y(1): x1})

def iterar(x0, x1, N):
    """La misma recurrencia, término a término, en doble precisión."""
    x = [float(x0), float(x1)]
    for _ in range(N - 1):
        x.append(10 / 3 * x[-1] - x[-2])
    return x

casos = {"x1 = 1/3 (solución 3^-n)": sp.Rational(1, 3), "x1 = 3   (solución 3^n)": sp.Integer(3)}
for nombre, x1 in casos.items():
    n, formula = resolver(1, x1)
    num = iterar(1, x1, 30)
    exacta = [float(formula.subs(n, k)) for k in range(31)]
    rel = [abs(a - b) / abs(b) for a, b in zip(num, exacta)]
    print(nombre, " fórmula de rsolve:", formula)
    print("   n      iterada       fórmula     error relativo")
    for k in (5, 10, 15, 16, 17, 18, 20, 25, 30):
        print(f"{k:4d}  {num[k]:12.4e}  {exacta[k]:12.4e}  {rel[k]:10.1e}")
    separa = next((k for k in range(31) if rel[k] > 0.01), None)
    print("   primer n con error relativo mayor que 1 %:", separa)
    if x1 == sp.Rational(1, 3):
        plt.semilogy(range(31), [abs(v) for v in num], "o--", label="iterada")
        plt.semilogy(range(31), exacta, "-", label="fórmula 3^-n")

plt.xlabel("n")
plt.ylabel("|x_n|")
plt.legend()
plt.tight_layout()
plt.savefig("recurrencia.png", dpi=120)
plt.show()
```

2. Ejecútalo.

```
python recurrencia.py
```

En esta máquina imprimió esto y guardó `recurrencia.png`:

```
x1 = 1/3 (solución 3^-n)  fórmula de rsolve: 3**(-n)
   n      iterada       fórmula     error relativo
   5    4.1152e-03    4.1152e-03     5.1e-13
  10    1.6935e-05    1.6935e-05     3.0e-08
  15    6.9815e-08    6.9692e-08     1.8e-03
  16    2.3601e-08    2.3231e-08     1.6e-02
  17    8.8555e-09    7.7435e-09     1.4e-01
  18    5.9170e-09    2.5812e-09     1.3e+00
  20    3.0309e-08    2.8680e-10     1.0e+02
  25    7.2954e-06    1.1802e-12     6.2e+06
  30    1.7728e-03    4.8569e-15     3.7e+11
   primer n con error relativo mayor que 1 %: 16
x1 = 3   (solución 3^n)  fórmula de rsolve: 3**n
   n      iterada       fórmula     error relativo
   5    2.4300e+02    2.4300e+02     0.0e+00
  10    5.9049e+04    5.9049e+04     0.0e+00
  15    1.4349e+07    1.4349e+07     0.0e+00
  16    4.3047e+07    4.3047e+07     0.0e+00
  17    1.2914e+08    1.2914e+08     0.0e+00
  18    3.8742e+08    3.8742e+08     0.0e+00
  20    3.4868e+09    3.4868e+09     0.0e+00
  25    8.4729e+11    8.4729e+11     0.0e+00
  30    2.0589e+14    2.0589e+14     0.0e+00
   primer n con error relativo mayor que 1 %: None
```

**Qué observar:** con $x_1=\frac13$ el error relativo se multiplica por cerca de $9=r_1/r_2$ en cada paso y supera el $1\%$ en $n=16$. Con $x_1=3$, la misma recurrencia da cifras sin error visible: ahora la solución pedida es la dominante. Las últimas cifras del primer caso pueden variar con la máquina.

> **En la práctica.** Las **máquinas diferenciales** (*difference engines*) de Charles Babbage se diseñaron para tabular polinomios solo con sumas, usando [el método de las diferencias finitas](https://www.computerhistory.org/babbage/engines/): si $\Delta^4p=0$, la tabla se construye sumando columnas. Los **filtros digitales** (*digital filters*) recursivos, como los de [`scipy.signal.lfilter`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.lfilter.html), son ecuaciones en diferencias lineales, y su estabilidad depende de que las raíces estén dentro de la circunferencia de radio $1$ (ver [Introduction to Digital Filters](https://ccrma.stanford.edu/~jos/filters/)). Al evaluar funciones especiales por recurrencia hay que elegir la dirección según cuál solución se busca ([DLMF, §3.6](https://dlmf.nist.gov/3.6)). Y `numpy.diff` calcula $\Delta^k$ sobre un arreglo.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Los valores de una sucesión en $n=0,\dots,4$ son $1, 3, 7, 13, 21$. Haz la tabla de diferencias y escribe el polinomio que la genera.

**Pista.** Usa [(12.3)](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#eq:an12-newton) con $x_0=0$ y $h=1$.

**Solución.** $\Delta$: $2,4,6,8$; $\Delta^2$: $2,2,2$; $\Delta^3=0$. $p(n)=1+2n+2\binom n2=n^2+n+1$.

**Ejercicio 12.2** ★☆☆. La cuarta diferencia de una tabla de un polinomio cúbico, en las posiciones $j=0,\dots,7$, salió $0,0,3,-12,18,-12,3,0$. ¿Qué dato está mal y por cuánto?

**Pista.** Compara con $\epsilon(1,-4,6,-4,1)$ y recuerda que en $\Delta^4y_j$ el dato malo es $m=j+4$ al entrar el abanico.

**Solución.** $\epsilon=3$. El primer valor no nulo está en $j=2$, así que el dato malo es $m=2+4=6$; el centro del abanico, $j=4$, está dos renglones antes.

**Ejercicio 12.3** ★☆☆. Halla con factoriales descendentes una fórmula cerrada de $\sum_{k=0}^{n-1}k^2$.

**Pista.** $k^2=k^{\underline2}+k^{\underline1}$.

**Solución.** $F(x)=\frac13x^{\underline3}+\frac12x^{\underline2}$ y $F(0)=0$, así que la suma es $F(n)=\frac{n(n-1)(n-2)}3+\frac{n(n-1)}2=\frac{n(n-1)(2n-1)}6$.

**Ejercicio 12.4** ★★☆. Demuestra con suma por partes que $\sum_{k=0}^{n-1}k\,2^k=(n-2)\,2^n+2$.

**Pista.** Repite [Ejemplo 12.21](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-ej-partes) con $n$ genérico.

**Solución.** Con $u_k=k$, $v_k=2^k$: la suma es $n\,2^n-\sum_{k=0}^{n-1}2^{k+1}=n\,2^n-(2^{n+1}-2)=(n-2)2^n+2$. Con $n=10$ da $8194$.

**Ejercicio 12.5** ★★☆. Resuelve $x_{n+2}-4x_{n+1}+4x_n=0$ con $x_0=1$, $x_1=6$.

**Pista.** La raíz es doble.

**Solución.** $(r-2)^2=0$, así que $x_n=(A+Bn)2^n$. $A=1$ y $2(1+B)=6$ da $B=2$: $x_n=(1+2n)\,2^n$.

**Ejercicio 12.6** ★★☆. ¿Desde qué $N$ garantiza el teorema que, empezando con $I_N=0$, se obtiene $I_{10}$ con error menor que $10^{-10}$?

**Pista.** El error inicial es a lo sumo $1/(N+1)$; aplica [Teorema 12.30](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-integral).

**Solución.** La cota es $\frac{10!}{N!\,(N+1)}$. Con $N=17$ vale $5{,}7\cdot10^{-10}$ y con $N=18$, $3{,}0\cdot10^{-11}$: basta $N=18$.

**Ejercicio 12.7** ★★★. La recurrencia $x_{n+2}=2{,}5\,x_{n+1}-x_n$, con $x_0=1$, $x_1=0{,}5$, tiene solución $2^{-n}$ y una raíz $2$. Un programa la itera $60$ veces y da exactamente $2^{-n}$. Explica por qué no explota.

**Pista.** ¿Qué números aparecen? ¿Se redondea alguno?

**Solución.** Todos los datos son potencias de $2$ o $2{,}5$, exactos en binario. En cada paso $2{,}5\cdot2^{-n-1}=5\cdot2^{-n-2}$ y $5\cdot2^{-n-2}-4\cdot2^{-n-2}=2^{-n-2}$: ambos caben sin redondear. Sin perturbaciones no hay semilla de $2^n$. La inestabilidad existe: basta cambiar $x_1$ en una unidad de la última cifra para verla.

**Ejercicio 12.8** ★★★. Una tabla equiespaciada tiene $\Delta^5y=0$ en todas partes y $\Delta^4y\neq0$ en alguna. Demuestra que sus datos salen de un polinomio de grado exactamente $4$ y halla su coeficiente principal en términos de $\Delta^4y$.

**Pista.** Si $\Delta^5y=0$, $\Delta^4y$ es constante. Usa [Proposición 12.7](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-newton) y [Proposición 12.8](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-polinomio).

**Solución.** $\Delta^4y$ es constante, digamos $c\neq0$. El polinomio $p(x_0+sh)=\sum_{k\le4}\binom sk\Delta^ky_0$ coincide con los datos: ambos cumplen $\Delta^5=0$ y tienen las mismas cinco primeras filas, y por [Teorema 12.23](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-dimension) (orden $5$) son la misma sucesión. Su grado es $4$ y, por [Proposición 12.8](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html#an12-polinomio), $4!\,a_4h^4=c$: $a_4=c/(24h^4)$.

## Con la IA

### Prompt para la IA: Practicar el operador inverso

```
Dame una ecuación en diferencias de segundo orden con coeficientes constantes y lado derecho de la forma b a la n o un polinomio, a veces con resonancia. Yo la resolveré paso a paso. Señala mi primer error sin darme la solución completa.
```

### Prompt para la IA: ¿Es estable?

```
Invéntame una recurrencia de segundo orden con dos raíces reales y datos iniciales. Yo diré si calcularla hacia adelante es estable y por qué. Pregúntame cuál es la solución dominante y cuántos pasos aguanta en doble precisión antes de perder todas las cifras.
```

## La idea clave

Las sucesiones tienen su cálculo: $\Delta$ hace de derivada, la antidiferencia de integral y la ecuación característica resuelve las lineales con coeficientes constantes. Pero la fórmula correcta no basta: **una ecuación en diferencias se resuelve como una diferencial, con la ecuación característica, y se computa en la dirección en que es estable.**

## Pruébate

### Pruébate

- **¿Qué relación hay entre $\Delta$ y $E$?**
  Respuesta: $\Delta=E-I$.
- **¿Qué valen las diferencias de orden $4$ de un polinomio cúbico?**
  Respuesta: Cero.
- **¿Cómo aparece un error aislado $\epsilon$ en la cuarta diferencia?**
  Respuesta: Como $\epsilon(1,-4,6,-4,1)$.
- **¿Qué se suma en $F(b)-F(a)$?**
  Respuesta: $f(a),\dots,f(b-1)$: el extremo de arriba queda fuera.
- **¿Qué solución agrega una raíz doble $r$?**
  Respuesta: $n\,r^n$.
- **¿Cuándo es inestable calcular hacia adelante?**
  Respuesta: Cuando la solución buscada es la dominada por otra raíz de mayor módulo.
- **¿Por qué recurrir hacia atrás arregla $I_n$?**
  Respuesta: Porque el error se divide en cada paso en lugar de multiplicarse.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el determinante de Casorati y a qué objeto de las ecuaciones diferenciales se parece?
   Pista: busca «Casoratian».
2. ¿Cómo se resuelve una ecuación en diferencias con la transformada Z?
   Pista: busca «Z-transform difference equation».
3. ¿Qué hace el algoritmo de Gosper con las sumas hipergeométricas?
   Pista: busca «Gosper algorithm».
4. ¿Cómo estima una biblioteca el nivel de ruido de una función evaluada en máquina con su tabla de diferencias?
   Pista: busca «estimating computational noise difference table».
5. ¿Qué dice el teorema de Poincaré-Perron sobre recurrencias con coeficientes variables?
   Pista: busca «Poincaré-Perron theorem».

## Para saber más

### Para saber más

- [Finite difference](https://en.wikipedia.org/wiki/Finite_difference) · operadores y relaciones, en inglés
- [Linear recurrence with constant coefficients](https://en.wikipedia.org/wiki/Linear_recurrence_with_constant_coefficients) · la teoría y los casos de raíces, en inglés
- [Summation by parts](https://en.wikipedia.org/wiki/Summation_by_parts) · la fórmula y sus usos, en inglés
- [Falling and rising factorials](https://en.wikipedia.org/wiki/Falling_and_rising_factorials) · notación y propiedades, en inglés
- [Linear Difference Equations, DLMF §3.6](https://dlmf.nist.gov/3.6) · soluciones dominantes y recesivas, y el algoritmo de Miller, en inglés
- [rsolve](https://docs.sympy.org/latest/modules/solvers/solvers.html) · resolver recurrencias en SymPy, en inglés
- [numpy.diff](https://numpy.org/doc/stable/reference/generated/numpy.diff.html) · diferencias de un arreglo, en inglés
