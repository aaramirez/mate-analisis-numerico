---
titulo: "Integración numérica: de Newton-Cotes a Gauss"
curso: "Análisis numérico"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Integración numérica: de Newton-Cotes a Gauss

*Veintiún valores de una función positiva que nunca pasa de 1, combinados con la regla que integra su polinomio interpolante, dan un área de −5,37. Con los nodos en otro lugar, los mismos veintiún cálculos aciertan tres decimales. Este capítulo construye las reglas de cuadratura, demuestra cuánto se equivoca cada una y enseña dónde poner los puntos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma la función de Runge, $r(x)=1/(1+25x^2)$, en $[-1,1]$. Es positiva, no pasa de 1 y su integral tiene fórmula: $\frac25\arctan5=0{,}549360$. Ahora calcúlala como parece natural: evalúa $r$ en puntos equiespaciados, pasa un polinomio por ellos e integra el polinomio, que es cosa de sumar potencias. Con 3 puntos sale $1{,}358974$; con 5, $0{,}474801$; con 11, $0{,}934660$. Con 21 puntos el «área» de esta curva positiva es $-5{,}369910$.

*Diagrama: **Integrar el polinomio equivocado.** La función de Runge (trazo grueso) y el polinomio de grado 10 que pasa por 11 valores equiespaciados (guiones). El área bajo el polinomio, con su signo, es $0{,}93$; bajo la función, $0{,}55$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-diagrama-1))

La máquina no redondeó mal. Es el fenómeno de Runge (*Runge's phenomenon*) del [cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html), ahora dentro de una integral. Con 21 evaluaciones en otros puntos, los de Gauss, el resultado es $0{,}549605$: el error está en la cuarta cifra decimal. Este capítulo explica las dos cosas. Se llama **cuadratura** (*quadrature*) a aproximar una integral con una suma de valores de la función,

$$
\int_a^bf(x)\,dx\;\approx\;Q(f)=\sum_{i=0}^{n}w_i\,f(x_i),\tag{11.1}
$$

donde los $x_i$ son los **nodos** (*nodes*) y los $w_i$ los **pesos** (*weights*). Cada método de este capítulo es una elección de nodos y pesos. En todo el capítulo el **error** es $E=I-Q$, la integral menos la regla. Los colores son los del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html): función en azul grueso, aproximación a guiones, segundo método en verde y nodos en negro.

## Integrar el polinomio interpolante: las fórmulas de Newton-Cotes

> **Imagínalo así.** Para saber cuánta agua pasó por un río en un día nadie mide todo el tiempo: se toman unas pocas lecturas y se decide qué pasó entre ellas. Cada manera de rellenar esos huecos da una regla distinta con las mismas lecturas.

La idea más directa: sustituye $f$ por su polinomio interpolante (*interpolating polynomial*) y usa la [integral exacta del polinomio](https://aaramirez.github.io/mate-calculo/09-teorema-fundamental.html). Con la forma de Lagrange, $p_n=\sum f(x_i)L_i$ ([cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)), queda una suma como [(11.1)](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#eq:an11-regla) con

$$
w_i=\int_a^bL_i(x)\,dx .\tag{11.2}
$$

**Definición 11.1** (reglas de Newton-Cotes y grado de exactitud). La regla de **Newton-Cotes** (*Newton-Cotes rule*) cerrada de $n+1$ puntos es la regla [(11.1)](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#eq:an11-regla) con nodos $x_i=a+ih$, $h=(b-a)/n$, y los pesos [(11.2)](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#eq:an11-pesos). Una regla tiene **grado de exactitud** (*degree of exactness*) $d$ si $Q(p)=\int_a^bp$ para todo polinomio $p$ de grado $\le d$, y no para todos los de grado $d+1$.

Los pesos no dependen de $f$: se calculan una vez. Para $n=1,2,3,4$:

| Puntos | Regla | Pesos | Grado |
|---|---|---|---|
| 2 | trapecio | $\frac h2\,(1,1)$ | 1 |
| 3 | Simpson | $\frac h3\,(1,4,1)$ | 3 |
| 4 | tres octavos | $\frac{3h}8\,(1,3,3,1)$ | 3 |
| 5 | Boole | $\frac{2h}{45}\,(7,32,12,32,7)$ | 5 |

**Proposición 11.2** (grado de exactitud de Newton-Cotes). La regla de $n+1$ puntos es exacta hasta grado $n$. Si $n$ es par, lo es además hasta grado $n+1$.

**Demostración · [Proposición 11.2](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-grado).** Si $p$ tiene grado $\le n$, es su propio polinomio interpolante, así que $Q(p)=\int p_n=\int p$.

Sea $n$ par, $c=(a+b)/2$ y $p$ de grado $n+1$. Entonces $p(x)=\alpha(x-c)^{n+1}+q(x)$ con $q$ de grado $\le n$, y basta ver que la regla integra bien $g(x)=(x-c)^{n+1}$. La integral de $g$ es cero porque $g$ es impar respecto de $c$. Los nodos son simétricos respecto de $c$, y los pesos también: $L_{n-i}(x)=L_i(a+b-x)$. Como $g(x_{n-i})=-g(x_i)$, los términos de $Q(g)$ se cancelan de a pares y el del centro es $g(c)=0$. Luego $Q(g)=0$.

∎

Por eso Simpson, con tres puntos, integra exactas las cúbicas. Y por eso conviene usar un número impar de puntos.

¿Por qué no subir $n$? Además de Runge, hay un problema en los pesos. Con 9 puntos aparecen pesos **negativos**, y vuelven con 11 o más (con 10, por una vez, son todos positivos).

*Diagrama: **Los nueve pesos de Newton-Cotes** en $[-1,1]$: tres son negativos. Con nueve nodos de Gauss (abajo) todos son positivos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-diagrama-2))

Los pesos suman $b-a$ (la regla integra la constante 1). Si cada dato trae un error de tamaño $\delta$, la suma puede errar en $\delta\sum\lvert w_i\rvert$. Con pesos positivos eso es $\delta(b-a)$, lo mejor posible. Con signos mezclados, $\sum\lvert w_i\rvert/(b-a)$ vale $1{,}45$ con 9 puntos, $3{,}06$ con 11 y $544$ con 21: la regla amplifica el redondeo y los errores de medición. Por eso no se usan reglas de Newton-Cotes de grado alto. La salida es otra: grado bajo en muchos tramos cortos.

## Rectángulos, trapecio y Simpson, con la fórmula de su error

En un solo tramo de ancho $h$ hay cuatro reglas básicas. El **rectángulo** (*rectangle rule*) usa el valor en un extremo, $h\,f(a)$. El **punto medio** (*midpoint rule*) usa $h\,f(c)$ con $c$ el centro. El **trapecio** (*trapezoidal rule*) usa la cuerda, $\frac h2[f(a)+f(b)]$. **Simpson** (*Simpson's rule*) usa la parábola por los extremos y el centro.

*Diagrama: **Cuatro maneras de rellenar el hueco.** En cada panel, la función es la curva gruesa y la región a guiones es lo que la regla integra.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-diagrama-3))

La regla que hoy se llama de Simpson lleva el nombre de Thomas Simpson (1710–1761); Johannes Kepler ya la había deducido en 1615 para medir el volumen de toneles.

**Teorema 11.3** (errores del rectángulo, el punto medio y el trapecio). Sea $I=\int_a^bf$ y $h=b-a$. Con $f$ de clase $C^1$ en la primera fórmula y $C^2$ en las otras, hay puntos $\xi\in[a,b]$ (distintos en cada una) con

$$
\begin{aligned}
I-h\,f(a)&=\frac{h^2}{2}f'(\xi),\\
I-h\,f(c)&=\frac{h^3}{24}f''(\xi),\\
I-\frac h2\big[f(a)+f(b)\big]&=-\frac{h^3}{12}f''(\xi).
\end{aligned}
$$

**Demostración · [Teorema 11.3](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-simples).** *Idea:* escribir el error puntual como (algo acotado) por (un polinomio que no cambia de signo).

Usamos este hecho: si $g$ es continua, $\omega\ge0$ es integrable y $m\le g\le M$, entonces $\int g\,\omega=\mu\int\omega$ con $\mu\in[m,M]$ (basta integrar $m\,\omega\le g\,\omega\le M\,\omega$).

**Rectángulo.** La función $g(x)=\dfrac{f(x)-f(a)}{x-a}$, con $g(a)=f'(a)$, es continua y por el valor medio toma valores de $f'$. Entonces $I-hf(a)=\int_a^bg(x)(x-a)\,dx=\mu\,h^2/2$, con $\mu$ entre el mínimo y el máximo de $f'$; como $f'$ es continua, $\mu=f'(\xi)$.

**Punto medio.** Por Taylor en $c$, $f(x)=f(c)+f'(c)(x-c)+g(x)(x-c)^2$, donde $g$ es continua y vale $f''/2$ en algún punto. El término lineal integra cero, y $\int(x-c)^2=h^3/12$. Queda $\mu\,h^3/12$ con $\mu=f''(\xi)/2$.

**Trapecio.** Por el [error de interpolación](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html), $f(x)-p_1(x)=g(x)(x-a)(x-b)$, donde $g$ toma valores de $f''/2$ y se extiende continua a los extremos. Aquí $(x-a)(x-b)\le0$ y $\int(x-a)(x-b)\,dx=-h^3/6$. Luego $I-Q=-\mu\,h^3/6=-h^3f''(\xi)/12$.

∎

Los signos dicen algo: si $f$ es convexa ($f''>0$), el trapecio se pasa y el punto medio se queda corto, y este último yerra aproximadamente la mitad si el intervalo es corto. Para Simpson aparece la sorpresa de la sección anterior: el error depende de la derivada **cuarta**.

**Teorema 11.4** (error de Simpson). Sea $f\in C^4[a,b]$, $c=(a+b)/2$ y $h=(b-a)/2$. Hay $\xi\in[a,b]$ con

$$
\int_a^bf-\frac h3\big[f(a)+4f(c)+f(b)\big]=-\frac{h^5}{90}f^{(4)}(\xi).
$$

**Demostración · [Teorema 11.4](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-simpson).** *Idea:* usar una cúbica que además copie la pendiente en el centro; la regla no la distingue de $f$.

Sea $p_2$ el polinomio que interpola $f$ en $a$, $c$ y $b$, y

$$
H(x)=p_2(x)+\lambda\,(x-a)(x-c)(x-b),\qquad\lambda=\frac{f'(c)-p_2'(c)}{(c-a)(c-b)}.
$$

Así $H$ coincide con $f$ en los tres nodos y además $H'(c)=f'(c)$: es una [interpolación de Hermite](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html) (*Hermite interpolation*) con pendiente solo en el centro. Simpson es exacta en $H$, porque $H$ tiene grado $\le3$, y coincide con $f$ en $a$, $c$ y $b$. Luego $\int H=Q(H)=Q(f)$ y el error es $\int(f-H)$.

Sea $\omega(t)=(t-a)(t-c)^2(t-b)$. Para $x\neq a,c,b$, sea $g=f-H-K\,\omega$, con $K$ tal que $g(x)=0$. La función $g$ tiene cuatro ceros. Por Rolle, $g'$ tiene tres ceros intermedios y además se anula en $c$; aplicando Rolle tres veces más, hay $\xi_x$ con $g^{(4)}(\xi_x)=0$. Luego $f(x)-H(x)=f^{(4)}(\xi_x)\,\omega(x)/24$, igualdad que en los nodos es trivial. Como $\omega\le0$ en $[a,b]$, si $m\le f^{(4)}\le M$ entonces

$$
\frac{M}{24}\,\omega\le f-H\le\frac{m}{24}\,\omega .
$$

Con $t=x-c$,

$$
\int_a^b(x-a)(x-c)^2(x-b)\,dx=\int_{-h}^h(t^2-h^2)\,t^2\,dt=-\frac{4h^5}{15}.
$$

Se integra la doble desigualdad y, por el valor intermedio, el error es $\dfrac{f^{(4)}(\xi)}{24}\left(-\dfrac{4h^5}{15}\right)=-\dfrac{h^5}{90}f^{(4)}(\xi)$.

∎

**Ejemplo 11.5** (la probabilidad de estar entre 0 y 1). Con $\varphi(x)=e^{-x^2/2}/\sqrt{2\pi}$ se quiere $\int_0^1\varphi=0{,}341345$. El punto medio da $\varphi(0{,}5)=0{,}352065$ (error $-0{,}0107$); el trapecio, $0{,}320457$ (error $+0{,}0209$); Simpson, $0{,}341529$ (error $-0{,}00018$). Aquí $f''<0$, así que los signos salen al revés que en una convexa. Simpson combina las otras dos: $S=\frac23M+\frac13T$.

## Reglas compuestas y el orden de convergencia

Un tramo ancho tiene un error grande; la solución es cortar $[a,b]$ en $n$ subintervalos de ancho $h=(b-a)/n$ y aplicar la regla en cada uno. Son las **reglas compuestas** (*composite rules*). Con $x_i=a+ih$:

$$
\begin{aligned}
T(h)&=\frac h2\big[f(x_0)+f(x_n)\big]\\
&\quad+h\big[f(x_1)+\dots+f(x_{n-1})\big],
\end{aligned}\tag{11.3}
$$

$$
S(h)=\frac h3\big[f(x_0)+4f(x_1)+2f(x_2)+4f(x_3)+\dots+4f(x_{n-1})+f(x_n)\big].\tag{11.4}
$$

Simpson necesita $n$ par, porque cada parábola ocupa dos subintervalos.

**Teorema 11.6** (errores compuestos). Con $f\in C^2$ para el trapecio y $f\in C^4$ y $n$ par para Simpson, hay $\xi,\eta\in[a,b]$ con

$$
\begin{aligned}
I-T(h)&=-\frac{(b-a)\,h^2}{12}f''(\xi),\\
I-S(h)&=-\frac{(b-a)\,h^4}{180}f^{(4)}(\eta).
\end{aligned}
$$

**Demostración · [Teorema 11.6](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-compuestas).** El error del trapecio es la suma de los errores de los $n$ tramos, $-\frac{h^3}{12}\sum_{j=1}^nf''(\xi_j)$ por [Teorema 11.3](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-simples). El promedio de los $f''(\xi_j)$ está entre el mínimo y el máximo de $f''$, así que, por el valor intermedio, es $f''(\xi)$. La suma vale entonces $n\,f''(\xi)$, y $nh=b-a$. Para Simpson hay $n/2$ parejas de subintervalos, cada una con error $-\frac{h^5}{90}f^{(4)}(\eta_j)$ por [Teorema 11.4](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-simpson). La suma es $-\frac n2\cdot\frac{h^5}{90}f^{(4)}(\eta)=-\frac{(b-a)h^4}{180}f^{(4)}(\eta)$.

∎

El **orden de convergencia** (*order of convergence*) del trapecio compuesto es 2: al doblar $n$, el error se divide por 4. El de Simpson es 4: se divide por 16. En un gráfico [log-log](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html) son rectas de pendiente 2 y 4.

*Diagrama: **El orden se ve como pendiente.** Error al integrar $\varphi$ en $[0,1]$: con 32 subintervalos, el trapecio queda en $2\cdot10^{-5}$ y Simpson en $2{,}6\cdot10^{-9}$, con los mismos 33 valores.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-diagrama-4))

**Corolario 11.7** (el término principal del trapecio). Si $f\in C^2$, entonces $\displaystyle I-T(h)=-\frac{h^2}{12}\big[f'(b)-f'(a)\big]+o(h^2)$.

**Demostración · [Corolario 11.7](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-asintotico).** En la demostración anterior, $I-T=-\frac{h^2}{12}\sum_jh\,f''(\xi_j)$. Como $\xi_j$ está en el subintervalo $j$, la suma es una suma de Riemann de $f''$ y tiende a $\int_a^bf''=f'(b)-f'(a)$.

∎

La fórmula predice el error sin conocer la integral. Para $\varphi$ en $[0,1]$ con $n=16$ da $7{,}877\cdot10^{-5}$ y el error real es $7{,}878\cdot10^{-5}$. También anuncia algo: si $f'(a)=f'(b)$, el término en $h^2$ desaparece. Si además $f$ es periódica y suave y se integra un período completo, el trapecio converge más rápido que cualquier potencia de $h$.

El redondeo también cuenta, pero poco: con pesos positivos el error de sumar no pasa de unas cuantas unidades de redondeo por $\int\lvert f\rvert$ (más el de la suma larga, [cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)). Integrar es estable; derivar ([cap. 10](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html)) no.

En el laboratorio, arrastra los extremos, cambia $n$ y mira las dos áreas.

> **Laboratorio interactivo: Arrastra los extremos y el número de subintervalos y mira las áreas del trapecio y de Simpson sobre la curva, con el error de cada una**
>
> Empieza con $\varphi$ en $[0,1]$ y $n=2$: trapecio $0{,}336261$ y Simpson $0{,}341529$. Sube $n$ y sigue los dos puntos en el gráfico de errores. Elige $x^3$: ¿qué le pasa a Simpson? Elige $\sqrt x$ con extremo en 0: ¿se conservan las pendientes 2 y 4?
>
> Arrastra los extremos (los círculos negros sobre el eje) o usa los deslizadores. El error es la integral menos la regla.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-lab-1

## Romberg: Richardson sobre la regla del trapecio

El término principal del error del trapecio tiene forma conocida. La fórmula de Euler y Maclaurin, hallada por ambos hacia 1735, dice que hay más: es un desarrollo en potencias **pares** de $h$.

**Teorema 11.8** (Euler-Maclaurin (sin demostración)). Si $f\in C^{2m+2}[a,b]$, entonces

$$
T(h)=I+\sum_{k=1}^{m}\frac{B_{2k}}{(2k)!}\Big[f^{(2k-1)}(b)-f^{(2k-1)}(a)\Big]h^{2k}+O\big(h^{2m+2}\big),
$$

con $B_2=\frac16$, $B_4=-\frac1{30},\dots$ los números de Bernoulli.

Los coeficientes no dependen de $h$. Entonces se puede aplicar la [extrapolación de Richardson](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html) (*Richardson extrapolation*): combinar $T(h)$ y $T(h/2)$ cancela el término en $h^2$, y repetir cancela el de $h^4$, el de $h^6$, y así. Eso es el **método de Romberg** (*Romberg's method*), publicado por Werner Romberg en 1955. Es lo mismo que se hizo con los polígonos de $\pi$ en el [cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html).

**Definición 11.9** (tabla de Romberg). $R_{k,0}=T\big((b-a)/2^k\big)$ y, para $1\le j\le k$,

$$
R_{k,j}=\frac{4^jR_{k,j-1}-R_{k-1,j-1}}{4^j-1}.\tag{11.5}
$$

**Proposición 11.10** (la primera columna extrapolada es Simpson). Para $k\ge1$, $R_{k,1}$ (la columna $j=1$) es la regla de Simpson compuesta con $2^k$ subintervalos.

**Demostración · [Proposición 11.10](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-r1).** Sea $h=(b-a)/2^k$. El trapecio grueso, de paso $2h$, usa los puntos de índice par:

$$
\begin{aligned}
T(h)&=h\Big[\tfrac{f_0+f_n}2+\sum_{\text{pares}}f_i+\sum_{\text{impares}}f_i\Big],\\
T(2h)&=2h\Big[\tfrac{f_0+f_n}2+\sum_{\text{pares}}f_i\Big],
\end{aligned}
$$

donde las sumas van sobre $0<i<n=2^k$. Entonces

$$
\frac{4T(h)-T(2h)}3=\frac h3\Big[f_0+f_n+2\sum_{\text{pares}}f_i+4\sum_{\text{impares}}f_i\Big],
$$

que es [(11.4)](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#eq:an11-simpson).

∎

La columna $j=2$ es la regla de Boole compuesta. Desde la tercera ya no salen reglas de Newton-Cotes. Además, cada trapecio nuevo reutiliza el anterior: $T(h/2)=\tfrac12T(h)+\tfrac h2\sum(\text{valores en los puntos medios})$, así que ninguna evaluación se repite.

*Diagrama: **La tabla de Romberg para $\int_0^1\varphi$.** Cada casilla usa la de su izquierda y la de arriba a la izquierda. Con 17 evaluaciones, la última yerra en $2\cdot10^{-13}$; el mejor trapecio de la primera columna, en $8\cdot10^{-5}$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-diagrama-5))

*Diagrama: **El algoritmo de Romberg.** Se agrega una fila por vez y se para cuando dos valores diagonales coinciden dentro de la tolerancia.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-diagrama-6))

Romberg funciona porque $f$ es suave. Si una derivada no existe (como en $\sqrt x$ en 0), el desarrollo en $h^2$ es falso y extrapolar deja de acelerar: las columnas siguen convergiendo, pero todas al ritmo lento. Compruébalo en la columna del trapecio: con $f$ suave, los cocientes entre diferencias consecutivas deben acercarse a 4.

## Cuadratura adaptativa: más puntos donde la función cambia

La función de Runge es casi plana en las orillas y tiene un pico en el centro. Con subintervalos iguales, el pico obliga a usar pasos cortos también donde no hacen falta. La **cuadratura adaptativa** (*adaptive quadrature*) reparte el trabajo: estima el error en cada tramo y parte solo los que fallan.

> **Imagínalo así.** Revisar un documento largo: se hojean rápido las páginas en orden y se vuelve sobre las que tienen tachones. El esfuerzo va donde está la dificultad, y no se sabe dónde está hasta mirar.

¿Cómo estimar un error sin conocer la integral? Calcula Simpson en un tramo, $S_1$, y otra vez en sus dos mitades, $S_2$.

**Proposición 11.11** (estimación del error). Si $f^{(4)}$ es constante en el tramo, entonces $I-S_2=(S_2-S_1)/15$.

**Demostración · [Proposición 11.11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-estim).** Con $h$ el semiancho del tramo y $K=-f^{(4)}/90$, [Teorema 11.4](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-simpson) da $I-S_1=Kh^5$. En cada mitad el semiancho es $h/2$, así que $I-S_2=2K(h/2)^5=Kh^5/16$. Restando, $S_2-S_1=(I-S_1)-(I-S_2)=15\,(I-S_2)$.

∎

Si $f^{(4)}$ cambia poco, la igualdad es aproximada. De ahí sale el algoritmo: aceptar el tramo si $\lvert S_2-S_1\rvert\le15\,\mathrm{tol}$, y entregar $S_2+(S_2-S_1)/15$, que ya es un paso de Richardson; si no, partirlo y dar a cada mitad $\mathrm{tol}/2$.

*Diagrama: **Simpson adaptativo.** La función se llama a sí misma sobre las mitades que todavía no cumplen.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-diagrama-7))

> **Laboratorio interactivo: Cuadratura adaptativa: fija la tolerancia y mira cómo los subintervalos se parten una y otra vez cerca del pico de la función**
>
> Empieza con Runge y $\mathrm{tol}=10^{-6}$: 121 evaluaciones, 30 tramos y error $6{,}3\cdot10^{-10}$. Sube el nivel desde 0 para ver las particiones. Prueba $\sqrt x$, donde repartir los puntos rinde mucho; después $\mathrm{tol}=10^{-3}$ con Runge y el pico de ancho $0{,}01$.
>
> Cada barra de abajo es un subintervalo final; su altura es cuántas veces se partió a la mitad. El nivel 0 es el intervalo entero.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-lab-2

Con $\mathrm{tol}=10^{-6}$, Simpson compuesto necesita 125 evaluaciones para igualar ese error: casi nada se gana. Con $10^{-8}$ y $10^{-10}$ la adaptativa usa 361 y 1121, frente a 345 y 1269. Runge no es bastante desigual para lucirse. Una derivada que se dispara en un solo punto sí: con $\sqrt x$ en $[0,1]$ y $\mathrm{tol}=10^{-6}$, 105 evaluaciones dan un error de $2\cdot10^{-8}$, y Simpson compuesto con esas 105, de $8\cdot10^{-5}$.

La estimación, además, se puede **engañar**. Con $\mathrm{tol}=10^{-3}$, en Runge el algoritmo para con 9 evaluaciones y un error de $0{,}026$, veintiséis veces la tolerancia. Peor: toma $f(x)=1+e^{-((x-0{,}3)/0{,}01)^2}$ en $[0,1]$. Las cinco primeras muestras valen casi exactamente 1, así que $S_1$ y $S_2$ coinciden, el algoritmo termina y responde $1{,}000000$. La integral es $1{,}017725$.

*Diagrama: **Lo que no se muestrea no existe.** Los cinco puntos caen fuera del pico de ancho $0{,}01$. Ninguna tolerancia lo arregla: hay que dividir de antemano o decirle al programa dónde mirar.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-diagrama-8))

Las bibliotecas profesionales son más cuidadosas, pero tienen la misma limitación. `scipy.integrate.quad` llama a QUADPACK, que en cada tramo usa una pareja de reglas de Gauss y Kronrod de 21 puntos y admite un argumento `points` con los lugares difíciles.

## Cuadratura gaussiana: nodos en las raíces de los polinomios ortogonales y grado de exactitud 2n − 1

Hasta aquí los nodos estaban dados y solo se elegían los pesos. Carl Friedrich Gauss, en un trabajo fechado en 1814, eligió **las dos cosas**. Con $n$ nodos hay $2n$ incógnitas, así que se puede pedir exactitud para $1,x,\dots,x^{2n-1}$.

Trabaja en $[-1,1]$. Con $n=2$, por simetría, los nodos son $\pm t$ y los pesos iguales. Integrar 1 pide $w+w=2$, o sea $w=1$; integrar $x^2$ pide $2t^2=\frac23$. Sale $t=1/\sqrt3$, y las potencias impares salen solas:

$$
\int_{-1}^1f(x)\,dx\approx f\!\left(-\tfrac1{\sqrt3}\right)+f\!\left(\tfrac1{\sqrt3}\right).
$$

Dos evaluaciones, exacta en cúbicas: lo que Simpson hace con tres.

*Diagrama: **La cuerda bien puesta.** La recta por los dos puntos de Gauss de una cúbica deja áreas de más y de menos que se compensan exactamente. La cuerda por los extremos no.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-diagrama-9))

Los números $\pm1/\sqrt3$ son las raíces de $P_2(x)=\frac12(3x^2-1)$, un **polinomio de Legendre** (*Legendre polynomial*). No es casualidad. Los $P_k$ son ortogonales: $\int_{-1}^1P_jP_k=0$ si $j\neq k$, y cada $P_n$ tiene $n$ raíces reales, simples e interiores a $(-1,1)$ ([cap. 8](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html)). Jacobi reformuló en 1826 la idea de Gauss con esos polinomios.

**Teorema 11.12** (cuadratura de Gauss-Legendre). Sean $x_1,\dots,x_n$ las raíces de $P_n$ y $w_i=\int_{-1}^1L_i$, con $L_i$ los polinomios de Lagrange de esos nodos. La regla $G_n(f)=\sum w_if(x_i)$ es exacta para todo polinomio de grado $\le2n-1$.

**Demostración · [Teorema 11.12](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-gauss).** *Idea:* dividir por $P_n$ y usar que el cociente es invisible para la integral y para la regla.

Sea $p$ de grado $\le2n-1$. Al dividir, $p=q\,P_n+r$ con $q$ y $r$ de grado $\le n-1$. Primero, $\int qP_n=0$: $q$ es combinación de $P_0,\dots,P_{n-1}$, todos ortogonales a $P_n$. Entonces $\int p=\int r$. Segundo, $p(x_i)=r(x_i)$ porque $P_n(x_i)=0$, así que $G_n(p)=G_n(r)$. Y la regla integra exacto a $r$, que tiene grado $\le n-1$ y es su propio interpolante. Luego $G_n(p)=\int r=\int p$.

∎

**Teorema 11.13** (pesos positivos y grado máximo). Los pesos de Gauss son positivos. Además, ninguna regla de $n$ nodos, cualesquiera que sean sus nodos y pesos, es exacta para todos los polinomios de grado $2n$.

**Demostración · [Teorema 11.13](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-positivos).** $L_i^2$ tiene grado $2n-2$, así que la regla lo integra exacto. Como $L_i(x_j)$ vale 1 si $j=i$ y 0 si no, $w_i=\sum_jw_jL_i(x_j)^2=\int_{-1}^1L_i^2>0$.

Para lo segundo, toma $p(x)=\prod_{i=1}^n(x-x_i)^2$, de grado $2n$. La regla da $p$ evaluado en sus ceros, es decir 0, y la integral de $p$ es positiva.

∎

Para otro intervalo se traslada: $x=\frac{a+b}2+\frac{b-a}2t$, y los pesos se multiplican por $\frac{b-a}2$. Con tres nodos salen $0$ y $\pm\sqrt{3/5}$, con pesos $\frac89$ y $\frac59$.

**Teorema 11.14** (error de Gauss). Si $f\in C^{2n}[-1,1]$ y $\omega_n=\prod(x-x_i)$, hay $\xi\in[-1,1]$ con

$$
\int_{-1}^1f-G_n(f)=\frac{f^{(2n)}(\xi)}{(2n)!}\int_{-1}^1\omega_n^2 .
$$

**Demostración · [Teorema 11.14](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-error-gauss).** Sea $H$ el polinomio de grado $\le2n-1$ que copia a $f$ y a $f'$ en los nodos (Hermite). La regla es exacta en $H$ y $H(x_i)=f(x_i)$, así que $\int H=G_n(H)=G_n(f)$. Por el [error de Hermite](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html), para cada $x$ es $f(x)-H(x)=\dfrac{f^{(2n)}(\xi_x)}{(2n)!}\,\omega_n(x)^2$. Si $m\le f^{(2n)}\le M$, entonces

$$
\frac{m}{(2n)!}\,\omega_n^2\le f-H\le\frac{M}{(2n)!}\,\omega_n^2 .
$$

Se integra y, por el valor intermedio, sale la fórmula.

∎

**Teorema 11.15** (Gauss converge siempre). Si $f$ es continua en $[-1,1]$, entonces $G_n(f)\to\int_{-1}^1f$.

**Demostración · [Teorema 11.15](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-converge).** Por [Weierstrass](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html), dado $\varepsilon>0$ hay un polinomio $p$ con $\lvert f-p\rvert\le\varepsilon$. Si $2n-1$ alcanza su grado, $G_n(p)=\int p$, y entonces

$$
\Big\lvert\int f-G_n(f)\Big\rvert\le\int\lvert f-p\rvert+\sum_iw_i\,\lvert p-f\rvert(x_i)\le2\varepsilon+2\varepsilon,
$$

porque los pesos son positivos y suman 2.

∎

Newton-Cotes no tiene este teorema: sus pesos cambian de signo y la suma de sus valores absolutos crece sin límite. Con $\varphi$ en $[0,1]$, los errores de Gauss con $n=1,\dots,6$ son del orden de $10^{-2}$, $10^{-4}$, $10^{-6}$, $10^{-9}$, $10^{-12}$ y $10^{-13}$: cada nodo agrega dos o tres cifras.

> **Laboratorio interactivo: Los nodos de Gauss: sube n y mira los nodos (raíces de Legendre) y los pesos como barras, y comprueba que integra exactos los polinomios hasta grado 2n − 1**
>
> Empieza con $n=3$ e integra $x^k$ en $[0,1]$. Sube $k$ hasta que aparezca el primer error: ¿en qué grado, y cuánto vale? Repite con $n=5$ y $n=10$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-lab-3

Los nodos se apiñan en los extremos, como los de Chebyshev. En las bibliotecas se calculan con Newton sobre $P_n$ o como valores propios (*eigenvalues*) de una matriz tridiagonal (*tridiagonal matrix*) (método de Golub y Welsch, 1969). En NumPy es `numpy.polynomial.legendre.leggauss`.

> **Laboratorio interactivo: Gauss contra Newton-Cotes: con el mismo número de evaluaciones, compara el error en funciones suaves y en una con un pico**
>
> Empieza con Runge y 11 evaluaciones: Newton-Cotes da $0{,}934660$ y Gauss $0{,}562458$. Sube a 21. Cambia a $e^x$: ¿también allí gana Gauss? ¿Por cuánto?
>
> Todo en [−1, 1]; el error es la integral menos la regla. El polinomio a rayas es el que integra Newton-Cotes. Simpson compuesto solo existe con un número impar de puntos.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-lab-4

Con la función de Runge, Gauss converge despacio, con la razón geométrica que dictan los polos en $\pm0{,}2i$. La **regla** práctica: para funciones suaves y caras de evaluar, Gauss; para datos en una rejilla fija, trapecio o Simpson; para lo desconocido y desigual, una adaptativa.

## Integrales impropias y singularidades

Las reglas anteriores suponen $f$ acotada y suave en un intervalo acotado. Las [integrales impropias](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html) (*improper integrals*) rompen una de las dos cosas. El ejemplo de cabecera es

$$
\int_0^1\frac{dx}{\sqrt x}=2 .
$$

El trapecio pide $f(0)$, que no existe. El parche de poner $f(0)=0$ da un error de $0{,}73$ con 4 subintervalos, $0{,}37$ con 16 y $0{,}18$ con 64: se divide por 2 al multiplicar $n$ por 4, o sea orden $\frac12$. Gauss no evalúa en los extremos y le va mejor, pero el error con 4, 8 y 16 nodos es $0{,}194$, $0{,}102$ y $0{,}053$: orden 1, muy lejos de lo que hace con funciones suaves. Los teoremas anteriores no valen porque las derivadas no están acotadas.

El remedio es quitar la singularidad (*singularity*) **antes** de calcular. Con un **cambio de variable** (*change of variables*) $x=t^2$, $dx=2t\,dt$:

$$
\int_0^1\frac{g(x)}{\sqrt x}\,dx=2\int_0^1g(t^2)\,dt .\tag{11.6}
$$

El integrando nuevo es tan suave como $g$. Con $g=1$ es la constante 2 y cualquier regla acierta.

*Diagrama: **La misma área, otra variable.** A la izquierda, $1/\sqrt x$ se dispara en 0. A la derecha, tras $x=t^2$, el integrando es la constante 2.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-diagrama-10))

Con un intervalo infinito se hace lo mismo. Con $t=x+\dfrac{s}{1-s}$,

$$
\int_x^\infty f(t)\,dt=\int_0^1f\!\left(x+\frac s{1-s}\right)\frac{ds}{(1-s)^2},
$$

un intervalo finito y sin extremos que evaluar si se usa Gauss. Otros recursos: **restar la singularidad** (integrar a mano la parte mala y numéricamente el resto), o usar reglas de Gauss con un peso que la incluya (Gauss-Jacobi, Gauss-Hermite).

> **Laboratorio interactivo: Una singularidad: integra 1/√x en [0, 1] con trapecio, con Gauss y tras un cambio de variable, y mira cuál converge y a qué ritmo**
>
> Empieza con $g=1$ y 16 puntos. Sigue las pendientes en el gráfico log-log. Cambia a $g(x)=\cos x$: ¿el cambio de variable sigue siendo exacto?
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#11-lab-5

## El hilo del curso: Φ(x) como integral, por Simpson y por Gauss-Legendre

**Observación 11.16** (El hilo). $\Phi$ se calculó con su serie ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)), se decidió cuándo parar la suma ([cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html)), se invirtió con Newton ([cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)), se interpoló de una tabla ([cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)) y con splines ([cap. 7](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html)), se aproximó con racionales ([cap. 9](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html)) y se derivó ([cap. 10](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html)). Aquí se calcula por su definición: $\Phi(x)=\frac12+\int_0^x\varphi$.

Para doce cifras de $\int_0^x\varphi$ se necesitan estas evaluaciones de $\varphi$:

| $x$ | Gauss-Legendre | Simpson compuesto | `quad` |
|---|---|---|---|
| 1 | 6 | 299 | 21 |
| 3 | 11 | 519 | 21 |
| 5 | 14 | 185 | 63 |
| 8 | 18 | 21 | 105 |

La columna de Simpson sorprende: $x=8$ es la más barata. Los términos de [Teorema 11.8](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-em) dependen de las derivadas impares en los extremos; en 0 son todas nulas porque $\varphi$ es par, y en 8 son casi nulas. Es el fenómeno de las funciones periódicas, otra vez.

La cola derecha, $1-\Phi(x)=\int_x^\infty\varphi$, es la que importa en riesgo. Restar $\Phi(x)$ de 1 cancela ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)): en $x=5$ quedan unas 8 cifras y en $x=8$, restando a 1 el valor de $\Phi$ calculado con 40 nodos de Gauss, sale $-3{,}3\cdot10^{-15}$ en esta máquina, negativo, cuando el valor es $6{,}22\cdot10^{-16}$. Integrar la cola directamente, con el cambio de la sección anterior y 20 nodos de Gauss, da error relativo $6\cdot10^{-12}$ en $x=8$.

Otra forma de estimar áreas es sortear puntos al azar: el método de Monte Carlo, que es de [Simulación](https://aaramirez.github.io/mate-simulacion/01-por-que-simular.html). En una variable no compite con estas reglas.

### Práctica (en la terminal): Contar evaluaciones: quad, Simpson y Gauss para Φ

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), con el entorno activado.

```
# Windows
cd $HOME\numerico
.venv\Scripts\activate

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `integrar.py`.

```
import sys
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad
from scipy.special import ndtr

sys.stdout.reconfigure(encoding="utf-8")

def phi(t):
    return np.exp(-t * t / 2) / np.sqrt(2 * np.pi)

def simpson(f, a, b, n):          # n par: n + 1 evaluaciones
    y = f(np.linspace(a, b, n + 1))
    h = (b - a) / n
    return h / 3 * (y[0] + y[-1] + 4 * y[1:-1:2].sum() + 2 * y[2:-1:2].sum())

def gauss(f, a, b, n):            # n nodos: n evaluaciones
    z, w = np.polynomial.legendre.leggauss(n)
    return (b - a) / 2 * np.dot(w, f((a + b) / 2 + (b - a) / 2 * z))

fig, eje = plt.subplots(figsize=(7, 4.5))
for x in (1.0, 3.0, 5.0):
    exacto = ndtr(x) - 0.5        # integral de phi de 0 a x
    tol = 1e-12 * exacto          # doce cifras
    r, est, info = quad(phi, 0, x, epsabs=0, epsrel=1e-13, full_output=1)
    n = 2
    while abs(simpson(phi, 0, x, n) - exacto) > tol:
        n += 2
    m = 1
    while abs(gauss(phi, 0, x, m) - exacto) > tol:
        m += 1
    print(f"x = {x:g}: integral = {exacto:.13f}")
    print(f"  quad      {info['neval']:4d} evaluaciones, error {abs(r - exacto):.1e}")
    print(f"  Simpson   {n + 1:4d} evaluaciones (n = {n})")
    print(f"  Gauss     {m:4d} evaluaciones")
    if x == 1.0:
        ks = 2 ** np.arange(1, 10)
        eje.loglog(ks + 1, [abs(simpson(phi, 0, x, k) - exacto) for k in ks], "o--", label="Simpson")
        ms = np.arange(1, 9)
        eje.loglog(ms, [abs(gauss(phi, 0, x, k) - exacto) + 1e-17 for k in ms], "s-", label="Gauss")

eje.set_xlabel("evaluaciones de φ")
eje.set_ylabel("error en ∫ de 0 a 1")
eje.legend()
fig.tight_layout()
plt.savefig("integrar.png", dpi=120)
plt.show()
```

2. Ejecútalo con `python integrar.py`. Con $x=1$ salen 21, 299 y 6 evaluaciones (el número de `quad` depende de la versión de SciPy).

**Qué observar:** cuántas evaluaciones necesita cada método para doce cifras, y que `quad` no baja de 21, que es una pareja de Gauss y Kronrod completa. Agrega $x=8$ y explica el número de Simpson.

> **En la práctica.** **Dónde viven estas ideas.** [QUADPACK](https://en.wikipedia.org/wiki/QUADPACK), una biblioteca en Fortran descrita en un libro de 1983, está debajo de `scipy.integrate.quad` y de la función `integrate` de R. La cuadratura de Gauss elige los puntos donde se evalúa cada elemento en los programas de [elementos finitos](https://ww8central.ww.uni-erlangen.de/courses/fem101/fem/element_stiffness_matrix.html) (*finite elements*), y en estadística la cuadratura de Gauss-Hermite sirve para integrar verosimilitudes (*likelihoods*) sobre efectos aleatorios (*random effects*), como hace [lme4](https://cran.r-project.org/web/packages/lme4/lme4.pdf) con `nAGQ`. En finanzas, las colas de la normal como las de este capítulo aparecen al valorar opciones, tema de [Finanzas cuantitativas](https://aaramirez.github.io/finanzas-cuantitativas/temario.html).

## Ejercicios

**Ejercicio 11.1** ★☆☆. Aproxima $\ln2=\int_1^2dx/x$ con un trapecio y con Simpson de un solo tramo. ¿Con qué signo sale cada error?

**Pista.** Los valores son $1$, $2/3$ y $1/2$.

**Solución.** $T=\frac12(1+\frac12)=0{,}75$ y $S=\frac{1/2}3\left(1+4\cdot\frac23+\frac12\right)=\frac{25}{36}=0{,}694444$. Con $\ln2=0{,}693147$, los errores son $-0{,}0569$ y $-0{,}0013$: $1/x$ es convexa y su derivada cuarta es positiva.

**Ejercicio 11.2** ★☆☆. Halla $A$, $B$, $C$ para que $\int_0^1f\approx Af(0)+Bf(\tfrac12)+Cf(1)$ sea exacta en $1$, $x$, $x^2$. ¿Qué pasa con $x^3$ y $x^4$?

**Pista.** Tres ecuaciones: $A+B+C=1$, $\frac B2+C=\frac12$, $\frac B4+C=\frac13$.

**Solución.** $B=\frac23$, $C=\frac16$, $A=\frac16$: es Simpson. En $x^3$ da $\frac1{12}+\frac16=\frac14$, exacto. En $x^4$ da $\frac1{24}+\frac16=\frac5{24}$ en vez de $\frac15$: el grado es 3.

**Ejercicio 11.3** ★★☆. ¿Cuántos subintervalos garantizan con el trapecio un error $\le10^{-6}$ en $\int_0^1\varphi$?

**Pista.** $\varphi''(x)=(x^2-1)\varphi(x)$; en $[0,1]$ su módulo es máximo en 0.

**Solución.** $\lvert f''\rvert\le\varphi(0)=0{,}398942$, así que basta $0{,}398942/(12n^2)\le10^{-6}$, o sea $n\ge183$. El término principal de [Corolario 11.7](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-asintotico), $\varphi(1)/(12n^2)$, indica que con $n=143$ ya se cumple: la cota es pesimista.

**Ejercicio 11.4** ★★☆. Un programa imprime para $1/\sqrt x$ con $f(0)=0$:

`n=64: error 0.182554`

`n=256: error 0.091273`

¿Qué orden tiene? ¿Cuántos subintervalos harían falta para un error de $10^{-3}$?

**Pista.** Si $E\approx Cn^{-p}$, el cociente entre los dos errores es $4^p$.

**Solución.** El cociente es $2{,}000$, así que $p=\frac12$ y $C\approx0{,}182554\cdot8=1{,}4604$. Para $10^{-3}$: $n\approx(1460{,}4)^2\approx2{,}1\cdot10^6$. Un cambio de variable lo resuelve con un punto.

**Ejercicio 11.5** ★★☆. Demuestra que $T(h/2)=\tfrac12\big[T(h)+M(h)\big]$, con $M(h)$ el punto medio compuesto.

**Pista.** Separa los nodos de la rejilla fina en los viejos y los nuevos.

**Solución.** $T(h/2)$ suma $\frac h2$ por los nodos viejos con sus medios pesos en los extremos, que es $\frac12T(h)$, más $\frac h2$ por los valores en los puntos medios, que es $\frac12M(h)$.

**Ejercicio 11.6** ★★☆. El trapecio sobre $e^{\cos x}$ en $[0,2\pi]$ da errores $-3{,}4\cdot10^{-2}$, $-1{,}3\cdot10^{-6}$ y $-6{,}5\cdot10^{-12}$ con $n=4,8,12$. ¿Contradice el orden 2?

**Pista.** Mira [Teorema 11.8](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-em) con $f$ periódica.

**Solución.** No: el teorema da $E=O(h^2)$ como cota, y aquí todos los corchetes $f^{(2k-1)}(2\pi)-f^{(2k-1)}(0)$ son cero, de modo que el error es $O(h^{2m+2})$ para todo $m$.

**Ejercicio 11.7** ★★★. Demuestra que los nodos de Gauss son simétricos respecto de 0 y que $w$ es igual en $x_i$ y en $-x_i$.

**Pista.** $P_n(-x)=(-1)^nP_n(x)$.

**Solución.** Por la paridad, si $x_i$ es raíz también $-x_i$. El polinomio de Lagrange del nodo $-x_i$ es $L(x)=L_i(-x)$, porque vale 1 en $-x_i$ y 0 en las demás raíces. Integrando en $[-1,1]$, con $x\to-x$, sale el mismo peso.

**Ejercicio 11.8** ★★★. Prueba que si $f\in C^4$, entonces $I-S(h)=-\dfrac{h^4}{180}\big[f'''(b)-f'''(a)\big]+o(h^4)$.

**Pista.** Igual que en [Corolario 11.7](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html#an11-asintotico): cada parábola ocupa un tramo de ancho $2h$.

**Solución.** $I-S=-\frac{h^5}{90}\sum_{j=1}^{n/2}f^{(4)}(\eta_j)=-\frac{h^4}{180}\sum_j2h\,f^{(4)}(\eta_j)$, y la suma es de Riemann y tiende a $f'''(b)-f'''(a)$.

## Con la IA

### Prompt para la IA: Ponme a prueba: elige la regla

```
Dame cinco integrales con distintas dificultades (suave, pico, singularidad, periódica, datos en rejilla). Yo diré qué método usaría y por qué. Corrígeme y dime qué habría pasado con la elección contraria.
```

### Prompt para la IA: Revisa mi demostración del error de Simpson

```
Te escribiré la demostración del error de Simpson usando interpolación de Hermite. Señala los pasos que no estén justificados, en especial dónde uso que un polinomio no cambia de signo, sin darme la solución completa.
```

## La idea clave

Toda regla de cuadratura es una suma de valores con pesos; las buenas salen de integrar un polinomio que interpola o de elegir también los nodos. **Una regla de integración es exacta en polinomios de cierto grado y su error lo dicta la derivada siguiente.** Trapecio: exacta hasta grado 1, error con $f''$. Simpson: hasta 3, con $f^{(4)}$. Gauss con $n$ nodos: hasta $2n-1$, con $f^{(2n)}$. Si esa derivada no está acotada, hay que quitar la singularidad (cambio de variable, resta o un peso).

## Pruébate

### Pruébate

- **¿Hasta qué grado es exacta Simpson?**
  Respuesta: Hasta 3, aunque use una parábola: la simetría cancela el término cúbico.
- **Si doblas $n$, ¿por cuánto se divide el error del trapecio y el de Simpson?**
  Respuesta: Por 4 y por 16, si la función es suave.
- **¿Por qué no usar Newton-Cotes con 30 puntos?**
  Respuesta: Tiene pesos negativos y grandes, amplifica el redondeo y puede no converger.
- **¿Qué es la columna $j=1$ de Romberg?**
  Respuesta: La regla de Simpson compuesta.
- **¿Cuántos nodos de Gauss integran exacto un polinomio de grado 9?**
  Respuesta: Cinco, porque $2\cdot5-1=9$.
- **¿Por qué una adaptativa puede fallar sin avisar?**
  Respuesta: Porque solo ve los puntos que muestrea; un pico entre ellos no existe para ella.
- **¿Cómo se quita la singularidad de $g(x)/\sqrt x$?**
  Respuesta: Con $x=t^2$, que la convierte en $2g(t^2)$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo eligen las reglas de Gauss-Kronrod los puntos que agregan y por qué permiten estimar el error?
   Pista: busca «Gauss-Kronrod quadrature» y la documentación de QUADPACK.
2. ¿Qué es la cuadratura de Clenshaw-Curtis y por qué compite con la de Gauss?
   Pista: busca «Trefethen Is Gauss quadrature better than Clenshaw-Curtis».
3. ¿Qué es la cuadratura tanh-sinh y por qué tolera singularidades en los extremos?
   Pista: busca «tanh-sinh quadrature double exponential».
4. ¿Qué pasa al integrar en muchas dimensiones con una rejilla?
   Pista: busca «curse of dimensionality quadrature» y «sparse grids».

## Para saber más

### Para saber más

- [DLMF, sección 3.5: cuadratura](https://dlmf.nist.gov/3.5) · reglas, errores y Gauss en la referencia del NIST, en inglés
- [scipy.integrate.quad](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.quad.html) · la función de la práctica y lo que hace QUADPACK, en inglés
- [leggauss de NumPy](https://numpy.org/doc/stable/reference/generated/numpy.polynomial.legendre.leggauss.html) · nodos y pesos de Gauss-Legendre, en inglés
- [Newton–Cotes formulas](https://en.wikipedia.org/wiki/Newton%E2%80%93Cotes_formulas) · tablas de pesos y por qué no subir el grado, en inglés
- [Gaussian quadrature](https://en.wikipedia.org/wiki/Gaussian_quadrature) · historia, Golub-Welsch y otros pesos, en inglés
- [Romberg's method](https://en.wikipedia.org/wiki/Romberg%27s_method) · la tabla y ejemplos, en inglés
