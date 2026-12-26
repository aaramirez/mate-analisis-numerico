---
titulo: "Velocidad de convergencia y error de truncamiento"
curso: "Análisis numérico"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Velocidad de convergencia y error de truncamiento

*Sumar un millón de términos de una serie da unas seis cifras de π. Diez de esos términos, combinados de otra manera, dan cinco. Este capítulo mide qué tan rápido se acerca una sucesión a su límite, lee esa rapidez en los datos y la mejora: con el método Δ² de Aitken, con la extrapolación de Richardson (Richardson extrapolation) y con un criterio de parada que no se deje engañar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html.

El material de Matemática está en proceso de curado: puede tener errores.

La **serie de Leibniz** (*Leibniz series*) es una de las fórmulas más bonitas del Cálculo:

$$
\pi=4\left(1-\frac13+\frac15-\frac17+\dotsb\right).\tag{3.1}
$$

Como fórmula es impecable; como método de cálculo es un desastre. Con diez términos la suma vale $3{,}04183961893$: ni la primera cifra decimal está bien. Con un millón de términos el error todavía es de $10^{-6}$. Para ocho cifras correctas hacen falta más de treinta millones de sumandos.

Ahora toma las sumas de uno, dos, tres, …, diez términos. Son diez números, todos malos. Si se combinan de tres en tres con una sola operación, y el resultado se vuelve a combinar, sale $3{,}14158732095$, con un error de $5{,}3\cdot10^{-6}$. No se sumó ningún término nuevo: la información ya estaba ahí.

El secreto es que el error de Leibniz no es ruido. Tiene **forma**: cambia de signo y se achica de manera regular. Un error con forma conocida se puede calcular y restar. Para eso hay que aprender primero a medir cómo se achica.

**Observación 3.1** (los dibujos). Como en todo el curso ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)): valor exacto o límite en el color de acento, grueso; aproximación principal en naranja con guiones; segundo método en verde; error en el color del texto; cota en gris con puntos. Las formas de los puntos acompañan al color. Los errores se dibujan en ejes logarítmicos.

*Diagrama: **El camino del capítulo.** Primero se mide la rapidez (orden, notación $O$ y gráfico log-log); después se acelera restando la forma conocida del error (Aitken y Richardson); al final se decide cuándo detenerse sin conocer el límite.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-diagrama-1))

## Orden de convergencia: lineal, superlineal y cuadrática, y la constante asintótica

> **Imagínalo así.** Tres personas caminan hacia una pared. La primera recorre en cada paso la mitad de lo que le falta. La segunda, cada vez una fracción mayor de lo que le falta. La tercera deja en cada paso una distancia igual al **cuadrado** de la anterior: de $0{,}1$ pasa a $0{,}01$, de ahí a $0{,}0001$ y a $0{,}00000001$. Ninguna llega, pero la diferencia entre ellas es enorme.

Una sucesión $x_0,x_1,x_2,\dots$ **converge** (*converges*) a $x^*$ cuando el error $e_n=x_n-x^*$ tiende a cero. La teoría de los límites está en [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html). Aquí interesa otra cosa: a qué velocidad. Se compara cada error con el anterior.

**Definición 3.2** (orden de convergencia). Sea $x_n\to x^*$ con $e_n\neq0$. La sucesión converge con **orden** (*order of convergence*) $q\ge1$ y **constante asintótica** (*asymptotic error constant*) $C>0$ si

$$
\lim_{n\to\infty}\frac{\lvert e_{n+1}\rvert}{\lvert e_n\rvert^{q}}=C,\tag{3.2}
$$

pidiendo además $C<1$ cuando $q=1$.

- $q=1$ es convergencia **lineal** (*linear*): cada error es, al final, una fracción fija $C$ del anterior.
- $q=2$ es **cuadrática** (*quadratic*): cada error es proporcional al cuadrado del anterior.
- Si $\lvert e_{n+1}\rvert/\lvert e_n\rvert\to0$, la convergencia es **superlineal** (*superlinear*).
- Si $\lvert e_{n+1}\rvert/\lvert e_n\rvert\to1$, es **sublineal** (*sublinear*).

**Ejemplo 3.3** (cuatro velocidades)

- $e_n=(1/2)^n$: $e_{n+1}/e_n=1/2$. Lineal con $C=\frac12$.
- $e_n=1/n^2$: $e_{n+1}/e_n=\bigl(n/(n+1)\bigr)^2\to1$. Sublineal: no es lineal ni, mucho menos, superlineal.
- $e_n=1/n!$: $e_{n+1}/e_n=1/(n+1)\to0$. Superlineal.
- $e_n=10^{-2^n}$: $e_{n+1}=e_n^2$. Cuadrática con $C=1$.

El número $C$ solo tiene sentido junto a $q$. En una sucesión lineal, $C$ lo decide todo: con $C=0{,}5$ hacen falta unos $3{,}3$ pasos por cifra decimal; con $C=0{,}99$, unos $229$.

*Diagrama: **El error siguiente contra el actual.** En ejes logarítmicos, $\lvert e_{n+1}\rvert=C\lvert e_n\rvert^q$ es una recta de pendiente $q$. La lineal va paralela a la diagonal; la de Newton cae al doble de velocidad.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-diagrama-2))

### Cifras que se ganan por paso

Las **cifras correctas** (*correct digits*) son $d_n=-\log_{10}$ del error relativo. La definición del orden se lee directamente en ellas.

**Proposición 3.4** (cifras por paso). Sea $d_n=-\log_{10}\lvert e_n\rvert$ (aquí con el error absoluto; si $\lvert x^*\rvert=1$ coincide con las cifras correctas). Si la convergencia es lineal con constante $C$, entonces $d_{n+1}-d_n\to-\log_{10}C$. Si es de orden $q>1$, entonces $d_{n+1}-q\,d_n\to-\log_{10}C$ y $d_{n+1}/d_n\to q$.

**Demostración · [Proposición 3.4](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#an03-cifras).** Sea $C_n=\lvert e_{n+1}\rvert/\lvert e_n\rvert^q\to C>0$. Tomando $-\log_{10}$ en $\lvert e_{n+1}\rvert=C_n\lvert e_n\rvert^q$ queda $d_{n+1}=q\,d_n-\log_{10}C_n$. Como el logaritmo es continuo en $C>0$, $\log_{10}C_n\to\log_{10}C$. Con $q=1$ es la primera afirmación y con $q>1$ la segunda. Además $d_n\to\infty$ porque $e_n\to0$, así que $d_{n+1}/d_n=q-\log_{10}C_n/d_n\to q$.

∎

Dicho sin fórmulas: una sucesión lineal gana **la misma cantidad** de cifras en cada paso; una cuadrática **duplica** las que tiene.

Para verlo, tres sucesiones que van a $\sqrt2$ desde $x_0=1$. La primera es $x_{n+1}=x_n-(x_n^2-2)/5$. La segunda es el **método de la secante** (*secant method*). La tercera es el **método de Newton** (*Newton's method*), $x_{n+1}=(x_n+2/x_n)/2$. Los dos últimos se estudian en el [cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html); aquí solo se miran sus errores.

> **Laboratorio interactivo: Tres sucesiones lado a lado: lineal, superlineal y cuadrática, y las cifras que gana cada una**
>
> Sube el número de pasos y mira cómo las tres curvas de error se separan. Después cambia el divisor $d$ de la sucesión lineal: con él cambia su constante $C=\lvert1-2\sqrt2/d\rvert$. Busca el valor de $d$ con el que la sucesión lineal se comporta mejor. La casilla añade una sucesión sublineal, para comparar.
>
> Las tres parten de x₀ = 1 y van a √2. Lineal: xₙ₊₁ = xₙ − (xₙ² − 2)/d. Secante: usa además x₁ = 2. Newton: xₙ₊₁ = (xₙ + 2/xₙ)/2. Los cálculos llevan 80 decimales, para que el redondeo no estorbe.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-lab-1

Con cuatro pasos, Newton tiene $11{,}9$ cifras, la secante $3{,}5$ y la lineal $1{,}8$. Con seis, Newton llega a $48{,}7$ (el laboratorio calcula con 80 decimales), la secante a $9{,}7$ y la lineal a $2{,}6$. En doble precisión, Newton habría tocado el techo de unas dieciséis cifras en el quinto paso.

**Ejemplo 3.5** (la constante de Newton para √2). Los primeros errores de Newton son $-0{,}414$, $8{,}58\cdot10^{-2}$, $2{,}45\cdot10^{-3}$, $2{,}12\cdot10^{-6}$ y $1{,}59\cdot10^{-12}$. Los cocientes $e_{n+1}/e_n^2$ valen $0{,}5$, $0{,}3333$, $0{,}35294$, $0{,}353553$ y $0{,}353553$: tienden a $1/(2\sqrt2)$. El [cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html) demuestra de dónde sale ese número. La secante tiene orden $q=(1+\sqrt5)/2\approx1{,}618$ y constante $(1/(2\sqrt2))^{0{,}618}\approx0{,}526$.

Las tres clases se ordenan, con un matiz: la definición con límite exacto distingue mucho, y a veces solo interesa una cota. Se dice que la sucesión converge **al menos con orden $q$** si $\lvert e_{n+1}\rvert\le M\lvert e_n\rvert^q$ desde cierto $n$, y **al menos linealmente** si $\lvert e_{n+1}\rvert\le K\lvert e_n\rvert$ con $K<1$.

**Teorema 3.6** (cuadrática implica superlineal implica lineal). Sea $x_n\to x^*$ con $e_n\neq0$. Si converge al menos con orden $2$, entonces converge superlinealmente. Si converge superlinealmente, entonces converge al menos linealmente, con cualquier $K\in(0,1)$. Ninguna de las dos recíprocas es cierta.

**Demostración · [Teorema 3.6](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#an03-jerarquia).** Si $\lvert e_{n+1}\rvert\le M\lvert e_n\rvert^2$, entonces $\lvert e_{n+1}\rvert/\lvert e_n\rvert\le M\lvert e_n\rvert\to0$. Si $\lvert e_{n+1}\rvert/\lvert e_n\rvert\to0$, para cualquier $K\in(0,1)$ existe $N$ tal que el cociente es menor que $K$ cuando $n\ge N$. Para las recíprocas bastan ejemplos: $e_n=(1/2)^n$ es lineal y no superlineal; $e_n=1/n!$ es superlineal, pero $e_{n+1}/e_n^2=n!/(n+1)\to\infty$, así que no es de orden 2.

∎

## La notación O grande y el error de truncamiento de una fórmula

Casi todas las fórmulas numéricas salen de cortar un proceso infinito: unos pocos términos de Taylor en lugar de la serie, un cociente de diferencias en lugar de la derivada. Lo que se pierde al cortar es el **error de truncamiento** (*truncation error*). Es distinto del error de redondeo del [cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html): existiría aunque la máquina calculara con infinitas cifras. Para hablar de su tamaño sin calcularlo se usa la **notación O grande** (*big O notation*).

**Definición 3.7** (O grande, en sus dos usos). **Cuando $h\to0$:** $E(h)=O(h^p)$ si existen $C>0$ y $h_0>0$ tales que $\lvert E(h)\rvert\le C\,\lvert h\rvert^p$ para todo $\lvert h\rvert\le h_0$.

**Cuando $n\to\infty$:** $a_n=O(b_n)$, con $b_n>0$, si existen $C>0$ y $n_0$ tales que $\lvert a_n\rvert\le C\,b_n$ para todo $n\ge n_0$.

Los dos usos miran extremos distintos: en el primero importa lo que pasa con pasos diminutos (la potencia **mayor** es la más chica); en el segundo, con $n$ enorme (la potencia mayor es la más grande). Que $E(h)=O(h^2)$ no dice cuánto vale $E(0{,}5)$: dice que, cerca de cero, dividir $h$ por 10 divide la cota por 100.

*Diagrama: **Tres órdenes de tamaño.** Las rectas $h$, $h^2$ y $h^3$ en ejes logarítmicos. Cada década que baja $h$, la cota baja una, dos o tres décadas.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-diagrama-3))

La herramienta para demostrar estas cotas es el teorema de Taylor con resto de Lagrange ([Cálculo, cap. 7](https://aaramirez.github.io/mate-calculo/07-taylor.html)).

**Teorema 3.8** (error de truncamiento de Taylor). Si $f$ tiene $p$ derivadas continuas en $[-h_0,h_0]$ y $T_{p-1}$ es su polinomio de Taylor de grado $p-1$ en $0$, entonces para $\lvert h\rvert\le h_0$

$$
\lvert f(h)-T_{p-1}(h)\rvert\le\frac{M_p}{p!}\,\lvert h\rvert^p,\qquad M_p=\max_{[-h_0,h_0]}\lvert f^{(p)}\rvert .\tag{3.3}
$$

Por tanto $f(h)-T_{p-1}(h)=O(h^p)$.

**Demostración · [Teorema 3.8](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#an03-trunc).** El resto de Lagrange dice que $f(h)-T_{p-1}(h)=f^{(p)}(\xi)\,h^p/p!$ para algún $\xi$ entre $0$ y $h$. Como $f^{(p)}$ es continua en un intervalo cerrado, está acotada por $M_p$, y $\xi$ pertenece a ese intervalo.

∎

**Ejemplo 3.9** (una constante que no sirve). Para $f(h)=e^h$ y $p=2$, el error es $e^h-1-h$. Con $h_0=1$ la cota da $C=e/2\approx1{,}36$. ¿Se puede usar $C=\frac12$, el coeficiente del primer término omitido? **No, para ningún $h>0$**: $e^h-1-h=\frac{h^2}2+\frac{h^3}6+\dotsb$ es estrictamente mayor que $\frac{h^2}2$. Con $C=0{,}6$, en cambio, la cota vale hasta $h=0{,}5236$. El cociente $(e^h-1-h)/h^2$ vale $0{,}5171$ en $h=0{,}1$, $0{,}50167$ en $h=0{,}01$ y $0{,}500167$ en $h=0{,}001$: baja hacia $\frac12$ sin tocarlo.

> **Laboratorio interactivo: La notación O en la gráfica: mueve la constante C y mira desde qué h la cota C·hᵖ queda por encima del error real**
>
> Empieza con $e^h\approx1+h$ y $C=0{,}6$: la franja verde llega hasta donde la cota vale. Baja $C$ poco a poco hasta $0{,}5$ y mira la franja. Después elige $\operatorname{sen}h\approx h$ y $\ln(1+h)\approx h$ y pulsa «C = el límite del cociente»: ¿por qué en unas fórmulas el límite sirve como constante y en otras no?
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-lab-2

La definición deja elegir $C$, pero no cualquier $C$ sirve. El límite de $E(h)/h^p$ es la mejor constante posible, y según de qué lado se acerque el cociente, ese límite sirve o no sirve.

Las cotas se combinan sin volver a la definición.

**Proposición 3.10** (reglas de la O cuando h tiende a 0). Si $E=O(h^p)$ y $F=O(h^r)$, entonces $E+F=O\bigl(h^{\min(p,r)}\bigr)$ y $E\,F=O(h^{p+r})$.

**Demostración · [Proposición 3.10](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#an03-reglas).** Hay constantes con $\lvert E\rvert\le C_1\lvert h\rvert^p$ y $\lvert F\rvert\le C_2\lvert h\rvert^r$ para $\lvert h\rvert\le h_0$, y se puede tomar $h_0\le1$. Sea $m=\min(p,r)$. Como $\lvert h\rvert\le1$, $\lvert h\rvert^p\le\lvert h\rvert^m$ y $\lvert h\rvert^r\le\lvert h\rvert^m$, luego $\lvert E+F\rvert\le(C_1+C_2)\lvert h\rvert^m$. Para el producto, $\lvert EF\rvert\le C_1C_2\lvert h\rvert^{p+r}$.

∎

## Estimar el orden a partir de los datos: el gráfico log-log

A menudo no hay teorema a mano: solo un programa y los errores que produce. El orden se puede medir. La idea es que, si $\lvert E(h)\rvert\approx C\,h^p$, al tomar logaritmos queda una recta:

$$
\log\lvert E(h)\rvert\approx\log C+p\log h .\tag{3.4}
$$

El **gráfico log-log** (*log-log plot*), con los dos ejes logarítmicos, la muestra: la pendiente es $p$ y la altura, $\log C$.

**Proposición 3.11** (la pendiente es el orden). Sea $E(h)=C\,h^p\,(1+r(h))$ con $C\neq0$, $h>0$ y $r(h)\to0$ cuando $h\to0$. Entonces

$$
p=\lim_{h\to0}\log_2\frac{\lvert E(h)\rvert}{\lvert E(h/2)\rvert}.\tag{3.5}
$$

**Demostración · [Proposición 3.11](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#an03-pendiente).** El cociente es

$$
\frac{\lvert E(h)\rvert}{\lvert E(h/2)\rvert}=2^p\,\frac{\lvert1+r(h)\rvert}{\lvert1+r(h/2)\rvert}.
$$

Como $r(h)$ y $r(h/2)$ tienden a $0$, la fracción de la derecha tiende a $1$. Se toma $\log_2$.

∎

En lugar de dos puntos se pueden usar muchos y ajustar la recta por mínimos cuadrados (*least squares*) ([Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/13-pseudoinversas-y-minimos-cuadrados.html)). El ajuste promedia las irregularidades, pero mezcla todo lo que se le dé, incluido lo que no sigue la ley.

**Ejemplo 3.12** (leer el orden en una tabla). El método de Euler aplicado a $y'=y$, $y(0)=1$, hasta $t=1$ con $n$ pasos da $(1+1/n)^n$, que debe aproximar $e$. Los errores para $n=5,10,20,40$ son $0{,}2300$; $0{,}1245$; $0{,}0650$ y $0{,}0332$. Los cocientes sucesivos dan órdenes $0{,}885$; $0{,}938$ y $0{,}968$: el método es de orden 1 ([cap. 14](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html)). Los valores aún no son exactamente 1 porque $r(h)$ no es cero.

*Diagrama: **El orden, entre renglones.** Cada fila parte $h$ a la mitad; la última columna se acerca a $p=1$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-diagrama-4))

El segundo ejemplo es uno de los más antiguos: el semiperímetro del **polígono regular inscrito** (*inscribed polygon*) de $n$ lados en un círculo de radio 1 es $P(n)=n\operatorname{sen}(\pi/n)$, y tiende a $\pi$. Con $n=6,12,24,48,96$ los errores son $0{,}1416$; $0{,}03576$; $0{,}008964$; $0{,}002242$ y $0{,}0005607$. Con $h=1/n$, los órdenes entre filas son $1{,}985$; $1{,}996$; $1{,}999$ y $2{,}000$.

Con las iteraciones hay una versión del mismo truco, donde el paso es el error anterior. Si $\lvert e_{n+1}\rvert=C_n\lvert e_n\rvert^q$ con $C_n\to C>0$, entonces

$$
q=\lim_{n\to\infty}\frac{\ln\lvert e_{n+1}/e_n\rvert}{\ln\lvert e_n/e_{n-1}\rvert}.\tag{3.6}
$$

**Proposición 3.13** (estimar q con tres errores). Si la convergencia es de orden $q$ (con $0<C<1$ cuando $q=1$), vale la fórmula [(3.6)](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#eq:an03-q).

**Demostración · [Proposición 3.13](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#an03-q-datos).** Restando los logaritmos de dos pasos consecutivos,

$$
\ln\Bigl\lvert\frac{e_{n+1}}{e_n}\Bigr\rvert=q\,\ln\Bigl\lvert\frac{e_n}{e_{n-1}}\Bigr\rvert+\ln\frac{C_n}{C_{n-1}} .
$$

El último término tiende a $\ln1=0$. El cociente $\ln\lvert e_n/e_{n-1}\rvert$ no tiende a cero: si $q=1$ tiende a $\ln C<0$, y si $q>1$ tiende a $-\infty$. Al dividir por él se obtiene el límite $q$.

∎

Cuando no se conoce $x^*$, se usan los saltos $x_{n+1}-x_n$ en lugar de los errores.

> **Laboratorio interactivo: El gráfico log-log: elige un método y un rango de pasos y lee el orden en la pendiente de la recta ajustada**
>
> Empieza con los polígonos de $6$ a $96$ lados. Cambia de método y mira cómo cambia la pendiente. Después elige la derivada centrada y lleva el último $k$ hasta $45$: los puntos dejan de estar alineados. ¿Qué error manda con pasos tan chicos? Ajusta el rango hasta recuperar el orden.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-lab-3

Las derivadas numéricas y las cuadraturas (*quadrature*) de ese menú son de los [caps. 10](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html) y [11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html). Lo que importa aquí es la advertencia: un gráfico log-log solo dice el orden en la **zona asintótica**, ni con pasos tan grandes que dominen los términos siguientes ni tan chicos que domine el redondeo.

## El método Δ² de Aitken: la idea, la fórmula y el teorema de aceleración

Vuelve a la serie de Leibniz. Sus sumas parciales saltan a un lado y otro de $\pi$, con errores que cambian de signo y apenas se achican: $e_{n+1}/e_n$ es casi $-1$. Algo parecido pasa con la iteración $x_{n+1}=\cos x_n$, cuyo error se multiplica cada vez por cerca de $-0{,}67$ ([cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)). En ambos casos, $e_{n+1}\approx C\,e_n$.

Si fuera exacto, con $L$ el límite:

$$
x_{n+1}-L=C\,(x_n-L),\qquad x_{n+2}-L=C\,(x_{n+1}-L).
$$

Son dos ecuaciones con dos incógnitas, $C$ y $L$. Restándolas, $C=\Delta x_{n+1}/\Delta x_n$, donde $\Delta x_n=x_{n+1}-x_n$. Despejando $L$ de la primera:

$$
L=x_n-\frac{(\Delta x_n)^2}{\Delta^2x_n},\qquad \Delta^2x_n=x_{n+2}-2x_{n+1}+x_n .\tag{3.7}
$$

Como el error solo es geométrico de forma aproximada, esto no da $L$, pero sí una estimación mucho mejor.

**Definición 3.14** (método Δ² de Aitken). Dada una sucesión $x_n$ con $\Delta^2x_n\neq0$, la sucesión de **Aitken** (*Aitken's delta-squared process*) es $y_n=x_n-(\Delta x_n)^2/\Delta^2x_n$. Cada $y_n$ usa tres términos consecutivos. El símbolo $\Delta$ es el operador de diferencias del [cap. 12](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html).

*Diagrama: **La geometría de Aitken.** Con $(x_n,x_{n+1})$ y $(x_{n+1},x_{n+2})$ se traza una recta: el modelo «el término siguiente es una función lineal del actual». Donde corta la diagonal, el término ya no cambiaría: ese es $y_n$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-diagrama-5))

**Teorema 3.15** (Aitken acelera). Sea $x_n\to L$ con $e_n=x_n-L\neq0$ y $e_{n+1}/e_n\to C\neq1$. Entonces $y_n$ está definida para $n$ grande y

$$
\lim_{n\to\infty}\frac{y_n-L}{x_n-L}=0 .
$$

**Demostración · [Teorema 3.15](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#an03-acelera).** *Idea:* escribir todo en términos de $e_n$ y del cociente real $C+\delta_n$, con $\delta_n\to0$.

Sea $e_{n+1}=(C+\delta_n)\,e_n$. Entonces

$$
\begin{aligned}
\Delta x_n&=e_{n+1}-e_n=e_n\,(C-1+\delta_n),\\
\Delta^2x_n&=e_{n+2}-2e_{n+1}+e_n=e_n\,D_n,\\
D_n&=(C+\delta_{n+1})(C+\delta_n)-2(C+\delta_n)+1 .
\end{aligned}
$$

Cuando $n\to\infty$, $D_n\to C^2-2C+1=(C-1)^2\neq0$: por eso $\Delta^2x_n\neq0$ desde cierto $n$. Además,

$$
y_n-L=e_n-\frac{e_n^2\,(C-1+\delta_n)^2}{e_n\,D_n}=e_n\left(1-\frac{(C-1+\delta_n)^2}{D_n}\right).
$$

La fracción tiende a $(C-1)^2/(C-1)^2=1$, así que $(y_n-L)/e_n\to0$.

∎

El caso habitual es la convergencia lineal, con $\lvert C\rvert<1$, pero la demostración solo usa $C\neq1$. Por eso cubre también a Leibniz, donde $C=-1$ (con signo) y la sucesión es sublineal en módulo. No cubre a $\sum1/k^2$, donde $C=+1$: ahí el denominador de la fracción se anula en el límite y Aitken gana poco.

Como $y_n$ es otra sucesión, se le puede aplicar de nuevo. Con Leibniz:

| términos usados | sumas parciales | Aitken | Aitken dos veces |
|---|---|---|---|
| 5 | error $0{,}198$ | $3{,}6\cdot10^{-3}$ | $5{,}1\cdot10^{-4}$ |
| 10 | $0{,}0998$ | $3{,}4\cdot10^{-4}$ | $5{,}3\cdot10^{-6}$ |
| 20 | $0{,}0500$ | $3{,}6\cdot10^{-5}$ | $9{,}8\cdot10^{-8}$ |

Los diez términos del comienzo dan $3{,}14125482361$ con una pasada y $3{,}14158732095$ con dos.

*Diagrama: **El algoritmo.** El único caso delicado es el denominador nulo, que aparece cuando la sucesión ya dejó de cambiar en la precisión de la máquina.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-diagrama-6))

> **Laboratorio interactivo: Aitken en vivo: aplica Δ² a una sucesión lenta y mira la sucesión acelerada llegar al límite en pocos términos**
>
> Con Leibniz y $N=10$ aparecen las cifras de la tabla. Mueve $N$ y compara las tres curvas de error. Elige las sumas de $1/k^2$: ¿por qué casi no sirve? Elige $1+0{,}999^n$, que es exactamente geométrica: la fórmula debería dar el límite exacto en cada paso (ejercicio 6), y en la máquina queda un error. ¿De dónde sale?
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-lab-4

La última pregunta del laboratorio tiene que ver con la **cancelación** (*cancellation*) ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)): $\Delta^2x_n$ resta números casi iguales. Cuando $C$ está cerca de $1$, $\Delta^2x_n$ es del orden de $(1-C)^2e_n$, y el redondeo de los $x_n$ pesa mucho. Además, conviene calcular la fórmula **como está escrita**, con las diferencias primero. La versión algebraicamente igual $(x_nx_{n+2}-x_{n+1}^2)/\Delta^2x_n$ resta dos productos grandes y casi iguales, y pierde muchas más cifras.

Aitken sirve para sucesiones que ya se tienen. Combinado con el punto fijo (*fixed point*), alimentando cada resultado acelerado de vuelta en la iteración, da el **método de Steffensen** (*Steffensen's method*), de orden 2 ([cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)).

### Práctica (en la terminal): Acelerar la serie de Leibniz con Aitken aplicado dos veces y contar cuántos términos ahorra

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), con el entorno activado.

```
# Windows
cd $HOME\numerico
.venv\Scripts\activate

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `leibniz.py` en la carpeta.

```
import sys
import numpy as np
import matplotlib.pyplot as plt

sys.stdout.reconfigure(encoding="utf-8")

def sumas(n):
    """Las primeras n sumas parciales de 4(1 - 1/3 + 1/5 - ...)."""
    k = np.arange(n)
    return np.cumsum(4.0 * (-1.0) ** k / (2 * k + 1))

def aitken(x):
    """Delta cuadrado de Aitken: tres términos seguidos dan uno nuevo."""
    d = x[1:] - x[:-1]          # primeras diferencias
    s = d[1:] - d[:-1]          # segundas diferencias
    return x[:-2] - d[:-1] ** 2 / s

def cifras(v):
    return -np.log10(np.abs(v - np.pi) / np.pi)

S = sumas(40)
A = aitken(S)                   # A[i] usa S[i], S[i+1], S[i+2]
B = aitken(A)                   # B[i] usa 5 sumas seguidas

print(" términos     sin acelerar     Aitken      Aitken dos veces")
for n in (5, 10, 15, 20, 25, 30):
    print(f"{n:6d}  {abs(S[n-1]-np.pi):16.2e} {abs(A[n-3]-np.pi):12.2e} {abs(B[n-5]-np.pi):16.2e}")

def primero(valores, extra):
    """Menor número de términos con el que se llega a 8 cifras correctas."""
    bien = np.nonzero(cifras(valores) >= 8)[0]
    return bien[0] + 1 + extra

G = sumas(400)
print("8 cifras con Aitken:          ", primero(aitken(G), 2), "términos")
print("8 cifras con Aitken dos veces:", primero(aitken(aitken(G)), 4), "términos")
print("8 cifras sin acelerar:        ", primero(sumas(40_000_000), 0), "términos")

n = np.arange(5, 31)
plt.figure(figsize=(7, 4.2))
plt.semilogy(n, np.abs(S[n - 1] - np.pi), "o--", label="sin acelerar")
plt.semilogy(n, np.abs(A[n - 3] - np.pi), "s-", label="Aitken")
plt.semilogy(n, np.abs(B[n - 5] - np.pi), "^-", label="Aitken dos veces")
plt.xlabel("términos usados")
plt.ylabel("error")
plt.legend()
plt.tight_layout()
plt.savefig("leibniz.png", dpi=120)
plt.show()
```

2. Ejecútalo. La última cuenta usa 40 millones de términos: tarda unos segundos y ocupa más de 1 GB de memoria (si no la tienes, borra esa línea).

```
python leibniz.py
```

En esta máquina imprimió lo siguiente y guardó `leibniz.png`:

```
 términos     sin acelerar     Aitken      Aitken dos veces
     5          1.98e-01     3.65e-03         5.13e-04
    10          9.98e-02     3.38e-04         5.33e-06
    15          6.66e-02     9.05e-05         4.91e-07
    20          5.00e-02     3.63e-05         9.78e-08
    25          4.00e-02     1.80e-05         2.89e-08
    30          3.33e-02     1.02e-05         1.08e-08
8 cifras con Aitken:           201 términos
8 cifras con Aitken dos veces: 25 términos
8 cifras sin acelerar:         31830410 términos
```

**Qué observar:** para ocho cifras correctas, sin acelerar hacen falta unos 32 millones de términos; con Aitken, 201; aplicándolo dos veces, 25. En la gráfica logarítmica las tres curvas no son paralelas: cada pasada cambia la pendiente, no solo la altura. La última cifra del conteo sin acelerar puede variar con la versión de NumPy, porque depende del redondeo al acumular.

## La extrapolación de Richardson: combinar dos pasos para cancelar el término principal del error

Aitken adivina la razón del error a partir de los datos. A veces no hace falta adivinar: la teoría ya dice cuál es la potencia. Los polígonos, por el desarrollo del seno, cumplen

$$
n\operatorname{sen}\frac\pi n=\pi-\frac{\pi^3}{6}h^2+\frac{\pi^5}{120}h^4-\dotsb,\qquad h=\frac1n .\tag{3.8}
$$

El error principal es $-\frac{\pi^3}{6}h^2$. Al doblar los lados, $h$ pasa a $h/2$ y ese término se divide por 4. Entonces $4P(2n)-P(n)$ lo anula y deja $3\pi$ más un resto de orden $h^4$.

*Diagrama: **Extrapolar hasta h = 0.** Frente a $h^2$, los datos están casi sobre una recta. La recta por $n=6$ y $n=12$ llega a $h=0$ con $3{,}1411$, mejor que cualquiera de los dos polígonos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-diagrama-7))

**Teorema 3.16** (extrapolación de Richardson). Supón que $A(h)=L+c_1h^p+c_2h^r+O(h^s)$ cuando $h\to0$, con $s>r>p>0$. Sea $t>1$ y

$$
R(h)=\frac{t^p\,A(h/t)-A(h)}{t^p-1}.\tag{3.9}
$$

Entonces

$$
R(h)=L+c_2\,\frac{t^{p-r}-1}{t^p-1}\,h^r+O(h^s).
$$

El nuevo orden es $r$, el del término siguiente.

**Demostración · [Teorema 3.16](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#an03-richardson).** Al sustituir $h/t$ en la hipótesis y multiplicar por $t^p$:

$$
t^pA(h/t)=t^pL+c_1h^p+c_2\,t^{p-r}h^r+O(h^s).
$$

Restando $A(h)=L+c_1h^p+c_2h^r+O(h^s)$, el término $c_1h^p$ se cancela:

$$
t^pA(h/t)-A(h)=(t^p-1)L+c_2\,(t^{p-r}-1)\,h^r+O(h^s).
$$

Se divide por $t^p-1\neq0$.

∎

**Observación 3.17** (el caso de doblar). Con $t=2$ la fórmula es $R=\bigl(2^pA(h/2)-A(h)\bigr)/(2^p-1)$: para $p=1$, $2A(h/2)-A(h)$; para $p=2$, $\bigl(4A(h/2)-A(h)\bigr)/3$. No hace falta conocer $c_1$; sí hace falta conocer $p$.

Si el error tiene un desarrollo largo $c_1h^{p_1}+c_2h^{p_2}+\dots$, cada columna nueva quita una potencia. En los polígonos solo hay potencias pares, así que los factores son $4$, $16$, $64$ y $256$:

*Diagrama: **La tabla de Richardson.** De un polígono de 96 lados, con error $5{,}6\cdot10^{-4}$, a un error de $1{,}2\cdot10^{-16}$ (calculado con 60 cifras; en doble queda al nivel del redondeo). Todo sale de cinco números ya calculados.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-diagrama-8))

Los errores de la última casilla de cada columna son $5{,}6\cdot10^{-4}$, $1{,}2\cdot10^{-7}$, $4{,}9\cdot10^{-11}$, $4{,}7\cdot10^{-14}$ y $1{,}2\cdot10^{-16}$. La idea es antigua: Christiaan Huygens usó una forma de ella para calcular $\pi$ en el siglo XVII, y Lewis Fry Richardson la desarrolló en 1911 para mejorar soluciones por diferencias finitas. Aplicada a la regla del trapecio es el **método de Romberg** (*Romberg's method*), del [cap. 11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html): la misma tabla.

Richardson solo funciona si el modelo del error es cierto. Si el exponente real es otro, la combinación no cancela nada y puede empeorar. Antes de extrapolar, comprueba con la fórmula [(3.5)](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#eq:an03-mitad) que el orden observado sea el supuesto. Y el redondeo sigue ahí: cada combinación mezcla datos con error de máquina, y ninguna columna baja de ese piso.

> **En la práctica.** La extrapolación no es una curiosidad. La función `scipy.integrate.quad` llama a QUADPACK, cuya rutina general acelera las estimaciones sucesivas de la integral con el **algoritmo épsilon de Wynn** (*Wynn's epsilon algorithm*), una generalización de Aitken. `scipy.optimize.fixed_point` usa por defecto el método de Steffensen con el $\Delta^2$ de Aitken.

## Criterios de parada: cuándo detener una iteración sin conocer el límite

Si se conociera $x^*$ no haría falta iterar. En la práctica solo se ven los términos, y la tentación es parar cuando dejan de moverse: cuando $\lvert x_{n+1}-x_n\rvert<\text{tol}$, con una **tolerancia** (*tolerance*) elegida de antemano.

> **Laboratorio interactivo: ¿Cuándo paro? Fija una tolerancia y mira cómo el criterio del salto pequeño detiene una sucesión lenta lejos de su límite**
>
> Con las sumas de $1/k^2$ y tol $=10^{-6}$, mira dónde para y cuánto vale el error de verdad. Cambia a la armónica, a la iteración del coseno, a Newton. ¿En cuáles el salto es una buena medida del error? ¿Qué tiene en común con las que engañan?
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-lab-5

El criterio se cumple en $\sum1/k^2$ con $n=1000$, con un error de $10^{-3}$: **mil veces** la tolerancia. Peor, en la **serie armónica** (*harmonic series*) $\sum1/k$ los saltos $1/k$ también tienden a cero y el criterio se detiene en $14{,}39$, aunque la suma crece sin techo ([criterios de convergencia](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html)). Que los saltos tiendan a cero no basta.

*Diagrama: **El mismo salto, distancias distintas.** Lo que falta por recorrer es la suma de todos los saltos futuros. Si se achican despacio, esa suma es muchas veces el último salto.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-diagrama-9))

Para una sucesión lineal hay una relación precisa.

**Teorema 3.18** (el salto corregido). Sea $x_n\to x^*$ con $e_n\neq0$ y $e_{n+1}/e_n\to C$, con $0<\lvert C\rvert<1$, y $\Delta x_n=x_{n+1}-x_n$. Entonces

$$
\lim_{n\to\infty}\frac{e_{n+1}}{\Delta x_n}=\frac{C}{C-1},\qquad\lim_{n\to\infty}\frac{\Delta x_{n+1}}{\Delta x_n}=C .
$$

En consecuencia, $\lvert e_{n+1}\rvert\approx\dfrac{\lvert C\rvert}{1-C}\,\lvert x_{n+1}-x_n\rvert$.

**Demostración · [Teorema 3.18](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#an03-parada).** Como $e_{n+1}=(C+\delta_n)\,e_n$ con $\delta_n\to0$, se tiene $\Delta x_n=e_{n+1}-e_n=e_n\,(C-1+\delta_n)$. Así

$$
\frac{e_{n+1}}{\Delta x_n}=\frac{C+\delta_n}{C-1+\delta_n}\to\frac{C}{C-1}.
$$

Del mismo modo,

$$
\frac{\Delta x_{n+1}}{\Delta x_n}=\frac{e_{n+1}\,(C-1+\delta_{n+1})}{e_n\,(C-1+\delta_n)}\to C .
$$

El valor absoluto de $C/(C-1)$ es $\lvert C\rvert/(1-C)$ porque $C<1$.

∎

El teorema da el criterio completo: estimar $\hat C$ como cociente de los dos últimos saltos y detenerse cuando $\lvert\hat C/(1-\hat C)\rvert\,\lvert x_{n+1}-x_n\rvert\le\text{tol}$. Con $\cos x$ y $n=10$: $x_{11}=0{,}7356047404$, salto $\Delta=-0{,}008633$, $\hat C=-0{,}67267$; la estimación da $0{,}003472$ y el error verdadero es $0{,}003480$.

El factor $\lvert C\rvert/(1-C)$ dice cuándo preocuparse. Con $C$ negativo es menor que 1; con $C=0{,}9$ vale 9; con $C=0{,}999$, 999. Cuando $\hat C$ está pegado a $1$, el método es en la práctica sublineal: hay que acelerarlo o cambiarlo.

*Diagrama: **Un criterio que desconfía.** Se limita el número de pasos, se estima la razón y se corrige el salto antes de compararlo con la tolerancia.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#03-diagrama-10))

Una rutina de verdad combina varias condiciones:

- **Máximo de iteraciones**, para que nada corra para siempre.
- **Tolerancia mixta**: $\lvert\Delta x_n\rvert\le\tau_a+\tau_r\lvert x_n\rvert$, con una parte absoluta $\tau_a$ (útil cerca de cero) y una relativa $\tau_r$.
- **Piso de la máquina**: una tolerancia relativa menor que $u$, la unidad de redondeo ([cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)), no se puede garantizar.
- **Residuo** (*residual*) $\lvert f(x_n)\rvert$, cuando se resuelve $f(x)=0$; también engaña, con raíces múltiples ([cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)).

**Observación 3.19** (El hilo). En el [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html) se calculó $\Phi(x)$ con la serie de términos positivos $\frac12+\varphi(x)\sum x^{2k+1}/(1\cdot3\cdots(2k+1))$. Aquí se ve por qué se puede parar mirando el término: después de $N$ términos, cada uno es como mucho $r=x^2/(2N+1)$ veces el anterior, así que, si $r<1$, la cola que falta es como mucho $r/(1-r)$ veces el último término sumado. Como $r\to0$, la convergencia es superlineal. En $x=1$ con $N=6$, el último término sumado (con el factor $\varphi$) es $2{,}3\cdot10^{-5}$ y el error real, $1{,}9\cdot10^{-6}$.

Los límites de sucesiones y su teoría (monotonía, Cauchy, límites superiores) están en [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/01-sucesiones-y-limite.html); este capítulo se ocupa de su rapidez.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Di el orden y la constante (o «superlineal», o «sublineal») de: (a) $e_n=3^{-n}$; (b) $e_n=1/(n+5)$; (c) $e_n=10^{-3^n}$; (d) $e_n=2^{-n}/n$.

**Pista.** Calcula $\lvert e_{n+1}\rvert/\lvert e_n\rvert$ y, si tiende a $0$, divide por una potencia mayor de $\lvert e_n\rvert$.

**Solución.** (a) El cociente es $1/3$: lineal, $C=1/3$. (b) Tiende a $1$: sublineal. (c) $e_{n+1}=e_n^3$: orden 3 con $C=1$. (d) $e_{n+1}/e_n=\frac12\cdot\frac n{n+1}\to\frac12$: lineal con $C=\frac12$; el factor $1/n$ no cambia la clase.

**Ejercicio 3.2** ★☆☆. Un programa imprime estos errores: $0{,}1$; $0{,}02$; $0{,}004$; $0{,}0008$. ¿Qué convergencia es, cuántas cifras gana por paso y cuántos pasos más hacen falta para un error menor que $10^{-10}$?

**Pista.** Calcula los cocientes consecutivos.

**Solución.** Los cocientes son $0{,}2$: lineal con $C=0{,}2$, es decir $-\log_{10}0{,}2=0{,}70$ cifras por paso. Se necesita $0{,}0008\cdot0{,}2^k<10^{-10}$, o sea $0{,}2^k<1{,}25\cdot10^{-7}$, $k>9{,}87$: diez pasos más.

**Ejercicio 3.3** ★★☆. Demuestra que $\cos h=1-\frac{h^2}{2}+O(h^4)$ y halla una constante que sirva para **todo** $h$.

**Pista.** Usa el resto de Lagrange de orden 4 (los términos de grado impar son cero).

**Solución.** $1-h^2/2$ es el polinomio de Taylor de grado 3 de $\cos$, y el resto es $\cos(\xi)\,h^4/24$. Como $\lvert\cos\xi\rvert\le1$, se tiene $\lvert\cos h-1+h^2/2\rvert\le h^4/24$ para todo $h$. No se puede mejorar: el cociente tiende a $1/24$ cuando $h\to0$.

**Ejercicio 3.4** ★☆☆. Una regla de integración dio estos errores con $n=8$, $16$ y $32$ subintervalos: $-3{,}15\cdot10^{-4}$; $-7{,}88\cdot10^{-5}$; $-1{,}97\cdot10^{-5}$. ¿Cuál es el orden en $h=1/n$?

**Pista.** Usa la fórmula [(3.5)](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html#eq:an03-mitad).

**Solución.** Los cocientes son $3{,}997$ y $4{,}000$, y sus $\log_2$ son $1{,}999$ y $2{,}000$. Orden 2, como la regla del trapecio ([cap. 11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html)).

**Ejercicio 3.5** ★★☆. Aplica Aitken a $x_n=1/(n+1)$ y halla $y_n$. ¿Se cumple la conclusión del teorema? ¿Por qué?

**Pista.** $\Delta x_n=-1/((n+1)(n+2))$.

**Solución.** $\Delta^2x_n=2/((n+1)(n+2)(n+3))$, así que $(\Delta x_n)^2/\Delta^2x_n=\dfrac{n+3}{2(n+1)(n+2)}$ e $y_n=\dfrac1{n+1}-\dfrac{n+3}{2(n+1)(n+2)}=\dfrac1{2(n+2)}$. Entonces $y_n/x_n\to\frac12$, no a $0$: no hay aceleración real. La razón es que $C=1$, y el teorema pide $C\neq1$.

**Ejercicio 3.6** ★★☆. Demuestra que si $x_n=L+a\,r^n$ con $a\neq0$ y $r\neq0,1$, entonces $y_n=L$ para todo $n$. Explica por qué el laboratorio 4, con $1+0{,}999^n$, no da exactamente $1$.

**Pista.** Sustituye $x_n$ en $\Delta x_n$ y en $\Delta^2x_n$.

**Solución.** $\Delta x_n=ar^n(r-1)$ y $\Delta^2x_n=ar^n(r-1)^2\neq0$. Entonces $y_n=L+ar^n-\dfrac{a^2r^{2n}(r-1)^2}{ar^n(r-1)^2}=L$. En la máquina los $x_n$ están redondeados y $\Delta^2x_n\approx a r^n\cdot10^{-6}$ es la resta de números casi iguales, de modo que el error de redondeo se amplifica unas $1/(1-r)^2$ veces.

**Ejercicio 3.7** ★★☆. La diferencia hacia adelante $D(h)=(e^h-1)/h$ aproxima la derivada de $e^x$ en $0$, que es $1$, con $D(h)=1+\frac h2+O(h^2)$. Con $D(0{,}2)=1{,}107014$ y $D(0{,}1)=1{,}051709$, extrapola y compara los errores.

**Pista.** El orden es $p=1$ y $t=2$.

**Solución.** $R=2D(0{,}1)-D(0{,}2)=0{,}996405$, con error $0{,}0036$. Los errores de partida eran $0{,}107$ y $0{,}052$: se ganan más de una cifra sin evaluar nada nuevo.

**Ejercicio 3.8** ★★☆. Un programa que itera $x_{n+1}=\cos x_n$ desde $1$ muestra $x_9=0{,}7314040$, $x_{10}=0{,}7442374$ y $x_{11}=0{,}7356047$. Estima el error de $x_{11}$ sin usar el punto fijo.

**Pista.** Calcula los dos saltos y su cociente.

**Solución.** $\Delta_9=0{,}0128333$, $\Delta_{10}=-0{,}0086327$ y $\hat C=-0{,}6727$. La estimación es $\lvert\hat C/(1-\hat C)\rvert\,\lvert\Delta_{10}\rvert=0{,}4022\cdot0{,}0086327=0{,}00347$. El error real es $0{,}00348$. El salto solo, $0{,}0086$, lo exageraba más del doble.

**Ejercicio 3.9** ★★★. Demuestra que $e_n=n^{-n}$ converge superlinealmente pero no tiene orden $q$ para ningún $q>1$.

**Pista.** Escribe $(n+1)^{n+1}=n^{n+1}(1+1/n)^{n+1}$.

**Solución.** $\dfrac{e_{n+1}}{e_n}=\dfrac{n^n}{(n+1)^{n+1}}=\dfrac1{n\,(1+1/n)^{n+1}}\to0$. Para $q>1$, $\dfrac{e_{n+1}}{e_n^q}=\dfrac{n^{qn}}{(n+1)^{n+1}}=\dfrac{n^{(q-1)n-1}}{(1+1/n)^{n+1}}$. El numerador tiende a $\infty$ y el denominador a $e$: el cociente no tiene límite finito.

**Ejercicio 3.10** ★★★. Supón $A(h)=L+c\,h^p+o(h^p)$ con $c\neq0$ y $p$ desconocido. (a) Demuestra que $p=\lim\log_2\dfrac{A(h)-A(h/2)}{A(h/2)-A(h/4)}$. (b) Aplícalo a Euler con $n=10,20,40$: $2{,}593742$; $2{,}653298$; $2{,}685064$. (c) Extrapola con el orden que sugiera (b).

**Pista.** En las diferencias desaparece $L$. Saca $c\,h^p$ como factor.

**Solución.** (a) $A(h)-A(h/2)=c\,h^p(1-2^{-p})+o(h^p)$ y $A(h/2)-A(h/4)=c\,h^p\,2^{-p}(1-2^{-p})+o(h^p)$; el cociente tiende a $2^p$. (b) Las diferencias son $-0{,}059556$ y $-0{,}031766$, y $\log_2(1{,}875)=0{,}907$, que apunta a $p=1$. (c) $R=2A_{40}-A_{20}=2{,}716830$, con error $0{,}00145$, frente a $0{,}0332$ de $A_{40}$.

## Con la IA

### Prompt para la IA: Ponme a prueba: clasificar velocidades

```
Dame seis sucesiones de errores, mezclando lineales, cuadráticas, superlineales y sublineales, algunas con trampas como un factor 1/n. Yo diré la clase y la constante. Corrige cada respuesta mostrando el límite que debí calcular.
```

### Prompt para la IA: Revisa mi extrapolación

```
Voy a escribir los datos A(h), A(h/2) y A(h/4) de un cálculo y el orden que creo que tiene. Ayúdame a comprobar el orden observado antes de extrapolar y señala el primer paso que no está justificado, sin darme el resultado final.
```

## La idea clave

Medir la rapidez de una sucesión es comparar cada error con el anterior, y eso se lee como una pendiente en un gráfico logarítmico. Una vez que el error tiene forma, deja de ser un estorbo: Aitken la estima con tres términos, Richardson la toma de la teoría, y ambos la restan. El mismo conocimiento sirve para saber cuándo parar, porque un salto pequeño no es un error pequeño. **Si se conoce la forma del error, se puede restar: Aitken y Richardson convierten una sucesión lenta en una rápida.**

## Pruébate

### Pruébate

- **¿Qué gana en cada paso una sucesión lineal con $C=0{,}1$?**
  Respuesta: Una cifra correcta.
- **¿Es $1/n^2$ superlineal?**
  Respuesta: No: $e_{n+1}/e_n\to1$, es sublineal.
- **¿Qué significa $E(h)=O(h^3)$?**
  Respuesta: Que $\lvert E(h)\rvert\le C\lvert h\rvert^3$ para $h$ suficientemente chico, con alguna constante $C$.
- **En un gráfico log-log, ¿qué es la pendiente?**
  Respuesta: El orden $p$ del error.
- **¿Cuántos términos consecutivos usa un valor de Aitken?**
  Respuesta: Tres.
- **Con un error $c\,h^2+\dots$, ¿cómo se combinan $A(h)$ y $A(h/2)$?**
  Respuesta: $(4A(h/2)-A(h))/3$.
- **Con $C=0{,}99$, ¿cuántas veces el salto es el error?**
  Respuesta: Unas 99 veces.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el algoritmo épsilon de Wynn y en qué generaliza el $\Delta^2$ de Aitken?
   Pista: busca «Wynn epsilon algorithm» y «Shanks transformation».
2. ¿Cómo aceleraba Euler las series alternadas?
   Pista: busca «Euler transform series acceleration».
3. ¿Qué fórmulas permiten calcular millones de cifras de $\pi$ y con qué orden convergen?
   Pista: busca «Gauss-Legendre algorithm» y «Chudnovsky algorithm».
4. ¿Qué es un desarrollo asintótico y por qué puede no converger y aun así servir?
   Pista: busca «asymptotic expansion».

## Para saber más

### Para saber más

- [Rate of convergence](https://en.wikipedia.org/wiki/Rate_of_convergence) · órdenes de convergencia de sucesiones y de métodos de discretización, en inglés
- [Big O notation](https://en.wikipedia.org/wiki/Big_O_notation) · la notación O en el infinito y cerca de un punto, en inglés
- [Aitken's delta-squared process](https://en.wikipedia.org/wiki/Aitken%27s_delta-squared_process) · el método, su historia y ejemplos, en inglés
- [Richardson extrapolation](https://en.wikipedia.org/wiki/Richardson_extrapolation) · la fórmula general y sus usos, en inglés
- [Acceleration of Convergence (sección 3.9)](https://dlmf.nist.gov/3.9) · la biblioteca de funciones matemáticas (Digital Library of Mathematical Functions) del instituto de normas de Estados Unidos, sobre transformaciones de sucesiones, en inglés
- [Alexander Aitken en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Aitken/) · su biografía, en inglés
- [Lewis Fry Richardson en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Richardson/) · su biografía, en inglés
- [scipy.optimize.fixed_point](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.fixed_point.html) · punto fijo con aceleración de Aitken, en inglés
- [QUADPACK](https://en.wikipedia.org/wiki/QUADPACK) · la biblioteca de cuadratura y su uso del algoritmo épsilon, en inglés
