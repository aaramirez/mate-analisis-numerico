---
titulo: "Problemas de valor inicial: Euler, Runge-Kutta y estabilidad"
curso: "Análisis numérico"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Problemas de valor inicial: Euler, Runge-Kutta y estabilidad

*La solución es una curva mansa, casi un coseno, y cien pasos de Euler responden con un número de noventa y seis cifras. Este capítulo sigue la solución de y′ = f(t, y) paso a paso: mide el error de cada paso y el de todos juntos, construye Runge-Kutta y Adams, y explica cuándo un método explota aunque sea preciso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma la ecuación $y'=-1000\,(y-\cos t)$ con $y(0)=0$. Dice algo sencillo: $y$ corre a toda velocidad hacia $\cos t$ y después lo sigue. En $t=1$ vale $0{,}541143$. El método más simple que existe avanza con la pendiente del punto en que está, $y_{n+1}=y_n+h\,f(t_n,y_n)$. Con cien pasos de tamaño $h=0{,}01$ responde $-2{,}66\cdot10^{95}$.

No es un error de programa ni de redondeo. Con $h=0{,}0019$ el mismo método se equivoca en apenas $5\cdot10^{-7}$. Con $h=0{,}0021$, un diez por ciento más, se va a $-5\cdot10^{19}$.

*Diagrama: **Un paso un poco largo.** La solución exacta, en azul, se pega enseguida a $\cos t$. Euler con $h=0{,}0021$, a rayas, salta de un lado al otro y cada salto es $1{,}1$ veces el anterior.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-diagrama-1))

Para explicarlo hacen falta dos ideas distintas, y este capítulo las separa. Una es cuánto se equivoca un método **cuando el paso tiende a cero** (error y orden, *order*). La otra es qué hace **con el paso que de verdad usas** (estabilidad).

Aquí la pregunta no es si la solución existe: que un **problema de valor inicial** (*initial value problem*), $y'=f(t,y)$ con $y(t_0)=y_0$, tiene una y solo una solución cuando $f$ es continua y Lipschitz en $y$ (si lo es solo localmente, en un intervalo alrededor de $t_0$) se demuestra en [Ecuaciones diferenciales ordinarias](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html). Aquí se calcula. La leyenda de colores es la del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html): exacto en azul continuo, aproximación principal en naranja a rayas, segundo método en verde, error en negro.

## El método de Euler desde Taylor: error local y error global

> **Imagínalo así.** Caminas con niebla y una brújula que marca hacia dónde sube el sendero justo donde estás. Avanzas un tramo en línea recta, vuelves a mirar y avanzas otro. Cada tramo te separa un poco del sendero; desde donde caíste, la brújula te indica la dirección de **otro** sendero, parecido. El error final no es el de un tramo: es la suma de todas esas separaciones, estiradas o encogidas por el terreno.

Se parte $[t_0,T]$ en $N$ pasos de tamaño $h=(T-t_0)/N$, con $t_n=t_0+nh$. Por [Taylor](https://aaramirez.github.io/mate-calculo/07-taylor.html),

$$
y(t+h)=y(t)+h\,y'(t)+\frac{h^2}{2}\,y''(\xi),\qquad \xi\in(t,t+h).\tag{14.1}
$$

Como $y'(t)=f(t,y(t))$, al tirar el último término queda el **método de Euler** (*Euler method*), que Leonhard Euler publicó en sus *Institutionum calculi integralis* (1768-1770):

$$
y_{n+1}=y_n+h\,f(t_n,y_n),\qquad n=0,1,\dots,N-1.\tag{14.2}
$$

En pseudocódigo: parte de $(t_0,y_0)$; repite $N$ veces «calcula la pendiente $f(t,y)$, súmale $h$ por esa pendiente a $y$ y suma $h$ a $t$».

**Definición 14.1** (métodos de un paso, error local y orden). Un **método de un paso** (*one-step method*) es $y_{n+1}=y_n+h\,\Phi(t_n,y_n,h)$. El **error global** (*global error*) es $e_n=y_n-y(t_n)$. El **error local de truncamiento** (*local truncation error*) es lo que la solución exacta deja sin cumplir en un paso,

$$
d_{n+1}=y(t_{n+1})-y(t_n)-h\,\Phi(t_n,y(t_n),h).
$$

Dividido por el paso es $\tau_{n+1}=d_{n+1}/h$. El método es **consistente** (*consistent*) si $\max\lvert\tau_n\rvert\to0$ cuando $h\to0$, y de **orden** $p$ si $\max\lvert\tau_n\rvert\le Ch^p$, es decir, $\lvert d_n\rvert\le Ch^{p+1}$.

Atención al vocabulario: algunos libros llaman error local a $d$ y otros a $\tau$. Aquí $d=O(h^{p+1})$ y $\tau=O(h^p)$, y el global resultará $O(h^p)$: hay unos $1/h$ pasos y cada uno aporta del orden de $h^{p+1}$.

**Teorema 14.2** (error local de Euler). Si $y\in C^2[t_0,T]$ y $M=\max\lvert y''\rvert$, entonces $\lvert d_{n+1}\rvert\le\frac{h^2}{2}M$. Euler es de orden $1$.

**Demostración · [Teorema 14.2](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-local).** Aquí $\Phi=f$ y $f(t_n,y(t_n))=y'(t_n)$. Por [(14.1)](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#eq:an14-taylor), $d_{n+1}=y(t_{n+1})-y(t_n)-h\,y'(t_n)=\frac{h^2}2y''(\xi)$.

∎

Saber cuánto falla un paso no basta: el paso siguiente arranca desde un punto equivocado. Lo que controla esa herencia es una desigualdad.

**Lema 14.3** (Gronwall discreto). Sean $a_n\ge0$, $L>0$, $h>0$ y $\tau\ge0$ con $a_{n+1}\le(1+hL)\,a_n+h\tau$ para todo $n$. Entonces

$$
a_n\le e^{nhL}a_0+\frac{\tau}{L}\bigl(e^{nhL}-1\bigr).
$$

**Demostración · [Lema 14.3](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-gronwall).** Sea $q=1+hL$. Por inducción, $a_n\le q^na_0+h\tau\,(1+q+\dots+q^{n-1})$: vale para $n=0$ y, si vale para $n$, se multiplica por $q$ y se suma $h\tau$. La suma geométrica es $(q^n-1)/(q-1)=(q^n-1)/(hL)$. Como $1+x\le e^x$, se tiene $q^n\le e^{nhL}$.

∎

(El nombre viene de la versión integral que Thomas H. Gronwall publicó en 1919.)

**Teorema 14.4** (convergencia de un método de un paso). Supón que $\Phi$ es Lipschitz en $y$ con constante $L$: $\lvert\Phi(t,u,h)-\Phi(t,v,h)\rvert\le L\lvert u-v\rvert$, y que $\lvert\tau_n\rvert\le\tau(h)$. Si $y_0=y(t_0)$, entonces para $t_n\le T$

$$
\lvert y_n-y(t_n)\rvert\le\frac{\tau(h)}{L}\bigl(e^{L(t_n-t_0)}-1\bigr).
$$

En particular, consistente implica convergente, y orden $p$ implica error global $O(h^p)$.

**Demostración · [Teorema 14.4](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-convergencia).** *Idea:* restar lo que cumple el método de lo que cumple la solución exacta.

Se tiene $y_{n+1}=y_n+h\Phi(t_n,y_n,h)$ y $y(t_{n+1})=y(t_n)+h\Phi(t_n,y(t_n),h)+h\tau_{n+1}$. Restando,

$$
e_{n+1}=e_n+h\bigl[\Phi(t_n,y_n,h)-\Phi(t_n,y(t_n),h)\bigr]-h\tau_{n+1},
$$

de modo que $\lvert e_{n+1}\rvert\le(1+hL)\lvert e_n\rvert+h\,\tau(h)$. El [Lema 14.3](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-gronwall) con $a_0=0$ y $nh=t_n-t_0$ da la cota. Si $\tau(h)\to0$, el lado derecho tiende a cero en todo $[t_0,T]$.

∎

**Corolario 14.5** (convergencia de Euler). Si $f$ es Lipschitz en $y$ con constante $L$ y $\lvert y''\rvert\le M$, entonces $\lvert e_n\rvert\le\frac{hM}{2L}\bigl(e^{L(t_n-t_0)}-1\bigr)$.

Para $y'=y$, $y(0)=1$ en $[0,1]$, Euler da $y_n=(1+h)^n$ (el ejemplo del [cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html)). Los errores $y_N-e$ con $N=5,10,20,40$ son $-0{,}23$; $-0{,}1245$; $-0{,}0650$ y $-0{,}0332$: partir el paso divide el error casi por dos. Eso es orden $1$. Con $N=10$ la cota del corolario vale $0{,}05\,e\,(e-1)=0{,}233$, casi el doble del error real: la cota es segura, no ajustada.

*Diagrama: **Local y global.** En cada paso Euler cambia de curva solución ($d_1,d_2,d_3$). El error global $e_3$ es lo que esos saltos valen al final; aquí crecen porque las curvas de $y'=y$ se abren. En el dibujo cada salto se mide desde el punto de Euler: se parece a $d$, pero no es la $d$ de la definición, que parte de la solución exacta.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-diagrama-2))

> **Laboratorio interactivo: Error local frente a global: mira el error que comete Euler en un solo paso y cómo los errores de cada paso se acumulan hasta el final del intervalo**
>
> Empieza con $y'=y$ y diez pasos. Compara la suma de los errores locales con el error global y explica la diferencia con «lo que llega de cada uno al final». Pasa a $y'=-y$ y repite: ¿los errores viejos se amplifican o se apagan? Aquí el salto se mide como calculada − exacta y desde el punto que calculó Euler: se parece a $-d$, pero no es la $d$ de la definición.
>
> Cada curva gris es la solución de la ecuación que sale de un punto de Euler. El salto de una a la siguiente es el error local de ese paso. Al final del intervalo, los saltos se suman.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-lab-1

**El redondeo también cuenta.** En la máquina, cada paso añade un error del orden de $u\lvert y\rvert$ ([cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)), y son $N=(T-t_0)/h$ pasos. El error total es, a grandes rasgos, $C_1h+C_2u/h$, mínimo cerca de $h\approx\sqrt u$: la misma curva en V de la [derivación numérica](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html). Un método de orden alto llega a la precisión pedida con pasos grandes, mucho antes de que el redondeo importe.

## Métodos de Runge-Kutta: el de orden 4 y los pares encajados con control del paso

Un orden mayor podría salir de más términos de Taylor, pero eso pide derivar $f$. La idea de Carl Runge (1895), que Wilhelm Kutta amplió en 1901, es **evaluar $f$ varias veces** dentro del paso y promediar. Un **método de Runge-Kutta** (*Runge-Kutta method*) de $s$ etapas (*stages*) calcula pendientes $k_1,\dots,k_s$, cada una en un punto construido con las anteriores, y avanza con $y_{n+1}=y_n+h\sum b_ik_i$.

**Proposición 14.6** (las condiciones de orden 2). Sea $k_1=f(t,y)$, $k_2=f(t+ch,\,y+ch\,k_1)$ y $\Phi=b_1k_1+b_2k_2$, con $f\in C^2$. El método es de orden $2$ si

$$
b_1+b_2=1,\qquad b_2\,c=\tfrac12 .
$$

**Demostración · [Proposición 14.6](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-rk2).** Sea todo evaluado en $(t,y(t))$. Derivando la ecuación, $y''=f_t+f_y f$, así que

$$
\frac{y(t+h)-y(t)}{h}=f+\frac h2\,(f_t+f_yf)+O(h^2).
$$

Por Taylor en dos variables, $k_2=f+ch\,f_t+ch\,f_yf+O(h^2)$, y por tanto

$$
\Phi=(b_1+b_2)\,f+b_2c\,h\,(f_t+f_yf)+O(h^2).
$$

La diferencia de las dos líneas es $\tau$: vale $O(h^2)$ con las dos condiciones.

∎

Con $c=1$, $b_1=b_2=\frac12$ es el **método de Heun** (*Heun's method*): predice con Euler y promedia las dos pendientes. Con $c=\frac12$, $b_1=0$, es el **punto medio** (*midpoint method*). En $y'=y$, Heun se equivoca en $0{,}0156$; $0{,}0042$; $0{,}0011$ y $0{,}00028$ con $5,10,20,40$ pasos: se divide por casi cuatro.

El más famoso es el **RK4 clásico**:

$$
\begin{aligned}
k_1&=f(t_n,y_n),\\
k_2&=f\bigl(t_n+\tfrac h2,\;y_n+\tfrac h2k_1\bigr),\\
k_3&=f\bigl(t_n+\tfrac h2,\;y_n+\tfrac h2k_2\bigr),\\
k_4&=f(t_n+h,\;y_n+hk_3),\\
y_{n+1}&=y_n+\tfrac h6\,(k_1+2k_2+2k_3+k_4).
\end{aligned}\tag{14.3}
$$

*Diagrama: **Cuatro pendientes, un paso.** Para $y'=y$ con $h=1$: el promedio ponderado llega a $2{,}708$, a una centésima de $e$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-diagrama-3))

**Observación 14.7** (Simpson escondido). Si $f$ no depende de $y$, entonces $k_2=k_3$ y [(14.3)](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#eq:an14-rk4) es la regla de Simpson en $[t_n,t_{n+1}]$ ([cap. 11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html)). Por ejemplo, $y'=\varphi(t)$ con $y(0)=\frac12$ calcula la $\Phi(t)$ que recorre el curso.

**Teorema 14.8** (RK4 sobre la ecuación lineal). Para $y'=\lambda y$, un paso de RK4 es $y_{n+1}=R(z)\,y_n$ con $z=h\lambda$ y

$$
R(z)=1+z+\frac{z^2}{2}+\frac{z^3}{6}+\frac{z^4}{24}.
$$

En un intervalo fijo $[0,T]$, el error global es $O(h^4)$.

**Demostración · [Teorema 14.8](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-rk4-orden).** Con $f=\lambda y$: $hk_1=z\,y_n$, $hk_2=(z+\frac{z^2}2)y_n$, $hk_3=(z+\frac{z^2}2+\frac{z^3}4)y_n$ y $hk_4=(z+z^2+\frac{z^3}2+\frac{z^4}4)y_n$. Al sumar con pesos $1,2,2,1$ y dividir por $6$ sale $R(z)$.

Sean $a=R(z)$ y $b=e^z$. Son los cinco primeros términos de la [serie](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html) de $b$, así que para $\lvert z\rvert\le Z$ hay una constante $K$ con $\lvert a-b\rvert\le K\lvert z\rvert^5$, y además $\lvert a\rvert,\lvert b\rvert\le e^{\lvert z\rvert}$. Entonces

$$
a^n-b^n=(a-b)\sum_{k=0}^{n-1}a^kb^{n-1-k},
$$

y para $nh\le T$ resulta $\lvert a^n-b^n\rvert\le K\lvert z\rvert^5\,n\,e^{(n-1)\lvert z\rvert}\le K\lvert\lambda\rvert^5Te^{\lvert\lambda\rvert T}h^4$.

∎

Para una $f$ general suficientemente derivable RK4 también es de orden $4$; las condiciones son ocho y no las demostramos. En $y'=y$, los errores de RK4 con $5,10,20,40$ pasos son $-3{,}07\cdot10^{-5}$, $-2{,}08\cdot10^{-6}$, $-1{,}36\cdot10^{-7}$ y $-8{,}67\cdot10^{-9}$: cada vez se dividen casi por $16$. Comparar métodos por pasos es engañoso, porque un paso de RK4 cuesta cuatro evaluaciones de $f$. **Se compara por evaluaciones.** Aun así, $40$ evaluaciones de RK4 ($N=10$) se equivocan en $2\cdot10^{-6}$ y $40$ de Euler en $0{,}033$.

> **Laboratorio interactivo: Euler y RK4 sobre el mismo campo de pendientes: mueve el paso y mira las trayectorias aproximadas separarse de la exacta**
>
> Empieza con la logística $y'=y(1-y)$, $y(0)=0{,}1$. Sube $n$ de $5$ a $20$ y anota cuánto baja cada error. Cambia a otra ecuación y arrastra el valor inicial: busca un caso en que Euler salga del dibujo y RK4 no.
>
> Arrastra el punto de la izquierda (o usa el deslizador) para cambiar y₀. Cada paso de Euler usa 1 pendiente; cada paso de RK4, 4.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-lab-2

### Pares encajados y control del paso

¿Qué $h$ elegir? Lo natural es pedir una **tolerancia** (*tolerance*) y que el programa elija. Para eso necesita **estimar** su propio error. Un **par encajado** (*embedded pair*) calcula con las mismas pendientes dos resultados: $y$, de orden $p$, y $\hat y$, de orden $q<p$. Su diferencia es, en el término principal, el error local del peor de los dos. El caso mínimo es Euler dentro de Heun: $y-\hat y=\frac h2(k_2-k_1)$.

**Proposición 14.9** (el paso que cumple la tolerancia). Supón que el error estimado de un paso es $E(h)=Ch^{q+1}$, con $C>0$. El paso que da exactamente $E=\varepsilon_{\mathrm{tol}}$ es

$$
h_{\text{nuevo}}=h\left(\frac{\varepsilon_{\mathrm{tol}}}{E(h)}\right)^{1/(q+1)}.
$$

**Demostración · [Proposición 14.9](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-paso).** $E(h_{\text{nuevo}})=Ch_{\text{nuevo}}^{q+1}=Ch^{q+1}\cdot\varepsilon_{\mathrm{tol}}/E(h)=\varepsilon_{\mathrm{tol}}$.

∎

En la práctica $C$ cambia a lo largo de la curva, así que se multiplica por un factor de seguridad (*safety factor*) como $0{,}9$ y se limita cuánto puede crecer o encoger el paso.

*Diagrama: **El lazo adaptativo.** Si el error estimado cabe en la tolerancia, se avanza; si no, se repite con un paso menor.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-diagrama-4))

El par más usado hoy es el de **Dormand y Prince** (1980), de órdenes $5$ y $4$: es el `RK45` de SciPy y el `ode45` de MATLAB. Cuesta seis evaluaciones nuevas por paso y avanza con el resultado de orden $5$.

> **Laboratorio interactivo: Control del paso: fija la tolerancia de un par encajado y mira los pasos acortarse donde la solución se curva y alargarse donde es suave**
>
> Con el salto de la logística, mira dónde caen los pasos cortos y los rechazos. Después prueba el pico de Runge y Van der Pol con la tolerancia más floja y compara el error máximo con la tolerancia pedida.
>
> El par es el de Dormand y Prince (órdenes 5 y 4), el que usa RK45 en SciPy. Cada círculo es un paso aceptado; cada cruz, uno rechazado y repetido más corto.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-lab-3

Dos advertencias. La tolerancia controla el error **de cada paso**, no el global: con un problema que amplifica, el global puede ser mucho mayor. Y la estimación puede engañarse, como la cuadratura adaptativa del [cap. 11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html), si los puntos de prueba no ven un detalle estrecho.

## Métodos multipaso de Adams y su relación con las ecuaciones en diferencias

RK4 evalúa $f$ cuatro veces y olvida todo al terminar el paso. Un **método multipaso** (*multistep method*) reutiliza las pendientes de pasos anteriores. John Couch Adams diseñó estos métodos para un problema de capilaridad que estudiaba Francis Bashforth, y se publicaron en el libro de este en 1883. Parten de la identidad

$$
y(t_{n+1})=y(t_n)+\int_{t_n}^{t_{n+1}}f(t,y(t))\,dt ,\tag{14.4}
$$

y sustituyen $f$ por el polinomio que interpola sus últimos valores conocidos. Escribe $f_n=f(t_n,y_n)$. En un método multipaso, $d_{n+1}$ es lo que sobra al poner los valores exactos en la fórmula: $y(t_{n+1})$ menos el lado derecho.

**Teorema 14.10** (Adams-Bashforth de dos pasos). Al integrar en [(14.4)](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#eq:an14-integral) la recta por $(t_{n-1},f_{n-1})$ y $(t_n,f_n)$ resulta

$$
y_{n+1}=y_n+\frac h2\,\bigl(3f_n-f_{n-1}\bigr).
$$

Si $y\in C^3$, su error local es $d_{n+1}=\frac5{12}h^3y'''(t_n)+o(h^3)$: es de orden $2$.

**Demostración · [Teorema 14.10](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-ab2).** La recta es $p(t_n+sh)=f_n+s\,(f_n-f_{n-1})$. Entonces

$$
\int_{t_n}^{t_{n+1}}p=h\int_0^1\bigl[f_n+s\,(f_n-f_{n-1})\bigr]ds=h\Bigl(\tfrac32f_n-\tfrac12f_{n-1}\Bigr).
$$

Para el error se ponen los valores exactos, $f=y'$. Por Taylor, $y'(t_n-h)=y'-hy''+\frac{h^2}2y'''+o(h^2)$, todo en $t_n$, así que

$$
h\Bigl(\tfrac32y'-\tfrac12y'(t_n-h)\Bigr)=hy'+\frac{h^2}2y''-\frac{h^3}4y'''+o(h^3).
$$

Como $y(t_{n+1})-y(t_n)=hy'+\frac{h^2}2y''+\frac{h^3}6y'''+o(h^3)$, la resta es $\bigl(\tfrac16+\tfrac14\bigr)h^3y'''=\tfrac5{12}h^3y'''$.

∎

*Diagrama: **Extrapolar la pendiente.** La recta por los dos últimos datos se prolonga un paso; el área bajo ella es el incremento de $y$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-diagrama-5))

Con cuatro datos sale **Adams-Bashforth 4**, de orden $4$:

$$
y_{n+1}=y_n+\frac h{24}\,(55f_n-59f_{n-1}+37f_{n-2}-9f_{n-3}).\tag{14.5}
$$

Cuesta **una** evaluación por paso. A cambio, no sabe empezar: al principio solo hay $y_0$. Los tres primeros valores se calculan con un **arranque** (*starting procedure*), normalmente RK4. Si en la interpolación se incluye además $f_{n+1}$, resultan los métodos **implícitos** (*implicit*) de Adams-Moulton (con dos datos, la regla del trapecio). Los programas suelen predecir con Bashforth y corregir con Moulton (*predictor-corrector*).

> **Laboratorio interactivo: Adams contra Runge-Kutta: con el mismo número de evaluaciones de f, compara el error de Adams-Bashforth y de RK4 y mira cómo el multipaso necesita un arranque**
>
> Empieza con $40$ evaluaciones en la logística. Cambia el arranque a Euler y mira qué pasa con el orden. Luego elige $y'=-10(y-\cos t)$ con pocas evaluaciones.
>
> Los dos métodos gastan las mismas evaluaciones de f. Los anillos son los tres valores de arranque que Adams-Bashforth no puede calcular solo.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-lab-4

*Diagrama: **Error contra trabajo** en la logística, en $t=5$. La pendiente en ejes logarítmicos es el orden con el signo cambiado.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-diagrama-6))

### La estabilidad es una ecuación en diferencias

Aplica cualquier método multipaso a $y'=\lambda y$ y sale una recurrencia lineal de coeficientes constantes, como las del [cap. 12](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html). Sus soluciones son combinaciones de $\xi^n$, con $\xi$ raíz del polinomio característico. Una de las raíces imita a $e^{h\lambda}$; las demás son **parásitas** (*parasitic roots*): las puso el método, no el problema. El redondeo y el arranque siempre las encienden.

**Definición 14.11** (condición de la raíz). Un método $\sum_{j=0}^k\alpha_jy_{n+j}=h\sum_{j=0}^k\beta_jf_{n+j}$ es **cero-estable** (*zero-stable*) si las raíces de $\rho(\xi)=\sum\alpha_j\xi^j$ cumplen $\lvert\xi\rvert\le1$ y las de módulo $1$ son simples.

**Teorema 14.12** (equivalencia de Dahlquist (enunciado)). Un método multipaso lineal consistente, con arranque convergente, converge si y solo si es cero-estable.

Germund Dahlquist lo publicó en 1956. Para métodos de un paso $\rho(\xi)=\xi-1$ siempre cumple la condición, y por eso el [Teorema 14.4](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-convergencia) solo pidió consistencia (y que $\Phi$ fuera Lipschitz).

**Ejemplo 14.13** (más preciso y completamente inútil). El método $y_{n+2}=-4y_{n+1}+5y_n+h\,(4f_{n+1}+2f_n)$ es de orden $3$, mayor que el de Adams-Bashforth 2. Pero $\rho(\xi)=\xi^2+4\xi-5=(\xi-1)(\xi+5)$. Con $y'=y$ en $[0,1]$ y los dos valores iniciales exactos, con $h=0{,}1$ termina en $y_{10}=-0{,}127$ (debía ser $2{,}718$), y con $h=0{,}05$, en $y_{20}=-1{,}62\cdot10^6$. **Afinar el paso lo empeora.**

*Diagrama: **La condición de la raíz.** Las raíces con $h=0$ deben caer en el disco de radio $1$. La $-5$ multiplica cualquier perturbación por $5$ en cada paso.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-diagrama-7))

Es el mismo fenómeno que la recurrencia $x_{n+2}=\frac{10}3x_{n+1}-x_n$ del [cap. 12](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html): la solución que quieres está dominada por otra que el redondeo introduce. Allí el modo que crece es parte de la recurrencia que se itera, y hacia adelante no hay cómo evitarlo; aquí lo añade el método: ninguna solución de $y'=y$ lo contiene.

## Estabilidad absoluta: la ecuación de prueba y′ = λy

La cero-estabilidad habla de $h\to0$. Para saber qué pasa con un $h$ **concreto** se usa la **ecuación de prueba** (*test equation*) $y'=\lambda y$, con $\lambda$ complejo. Su solución se multiplica en cada paso por $e^{h\lambda}$ y, si $\operatorname{Re}\lambda<0$, se apaga. ¿Se apaga también la numérica?

**Definición 14.14** (función y región de estabilidad). Un método de un paso aplicado a $y'=\lambda y$ da $y_{n+1}=R(z)\,y_n$, con $z=h\lambda$. $R$ es su **función de estabilidad** (*stability function*) y $\{z\in\mathbb C:\lvert R(z)\rvert\le1\}$ su **región de estabilidad absoluta** (*region of absolute stability*). El método es **A-estable** (*A-stable*) si la región contiene todo el semiplano $\operatorname{Re}z\le0$.

> **Laboratorio interactivo: La región de estabilidad: mueve hλ en el plano complejo y mira cuándo Euler explícito explota y el implícito no**
>
> Arrastra $z$ por el eje real hacia la izquierda y anota dónde empieza a crecer cada método. Sube después por el eje imaginario. Por último, ve al lado derecho, donde la solución exacta crece, y mira qué hace el implícito.
>
> Arrastra el anillo. Abajo, el tamaño de la solución numérica de y′ = λy, y(0) = 1, tras n pasos: si la curva sube, explota.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-lab-5

El **Euler implícito** o hacia atrás (*backward Euler*) usa la pendiente del punto de **llegada**:

$$
y_{n+1}=y_n+h\,f(t_{n+1},y_{n+1}).\tag{14.6}
$$

La incógnita está en los dos lados.

**Teorema 14.15** (tres funciones de estabilidad). Euler explícito: $R(z)=1+z$, estable en el disco $\lvert1+z\rvert\le1$. Euler implícito: $R(z)=1/(1-z)$, estable en $\lvert z-1\rvert\ge1$, y por tanto A-estable. RK4: el polinomio del [Teorema 14.8](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-rk4-orden), cuyo intervalo real de estabilidad es $[-2{,}7853;\,0]$.

**Demostración · [Teorema 14.15](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-R).** *Euler:* $y_{n+1}=y_n+h\lambda y_n=(1+z)\,y_n$. *Implícito:* $y_{n+1}=y_n+z\,y_{n+1}$, así que $y_{n+1}=y_n/(1-z)$, y $\lvert1/(1-z)\rvert\le1$ equivale a $\lvert1-z\rvert\ge1$. Si $\operatorname{Re}z\le0$, entonces $\operatorname{Re}(1-z)\ge1$, luego $\lvert1-z\rvert\ge1$.

*RK4, eje real:* sea $x<0$. Se tiene $R(x)\ge\frac14$ siempre, porque $R(x)=\frac14+\frac13\bigl(x+\frac32\bigr)^2+\frac1{24}x^2(x+2)^2$ (basta desarrollar). Entonces solo hay que ver $R(x)\le1$, es decir $\frac{x}{24}(x^3+4x^2+12x+24)\le0$. Como $x<0$, equivale a $g(x)=x^3+4x^2+12x+24\ge0$. La derivada $3x^2+8x+12$ no tiene raíces reales, así que $g$ crece y tiene un solo cero, $x=-2{,}7853$ (se halla con los métodos del [cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)).

∎

Los intervalos reales de Adams son mucho más cortos: $[-1,0]$ para AB2 y $[-0{,}3;\,0]$ para AB4. Más pasos y más orden, menos estabilidad.

*Diagrama: **Sobre el eje real.** Estable es quedarse entre $-1$ y $1$. Los dos polinomios se escapan; las curvas implícitas, no. El trapecio tiende a $-1$: no explota, pero apenas apaga.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-diagrama-8))

**Proposición 14.16** (ningún Runge-Kutta explícito es A-estable). La función de estabilidad de un método de Runge-Kutta explícito consistente es un polinomio no constante, y su región de estabilidad es acotada.

**Demostración · [Proposición 14.16](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-explicito).** Con $f=\lambda y$, cada $hk_i$ es $z$ por una combinación de $y_n$ y de los $hk_j$ anteriores, así que por inducción es un polinomio en $z$ por $y_n$. Luego $R$ es un polinomio. La consistencia da $R(z)=1+z+\dots$, no constante, y un polinomio no constante cumple $\lvert R(z)\rvert\to\infty$ cuando $\lvert z\rvert\to\infty$.

∎

Dahlquist demostró en 1963 la versión para métodos multipaso lineales: ninguno explícito es A-estable, y uno implícito A-estable tiene orden a lo sumo $2$.

## Problemas rígidos y el método de Euler implícito

Ahora se entiende el primer ejemplo. La solución de $y'=-1000(y-\cos t)$, $y(0)=0$, es

$$
y(t)=\frac{10^6\cos t+10^3\operatorname{sen}t}{10^6+1}-\frac{10^6}{10^6+1}\,e^{-1000t}.\tag{14.7}
$$

Tiene dos escalas de tiempo: un **transitorio** (*transient*) que muere en milésimas y una parte lenta, casi $\cos t$. Restando dos soluciones de Euler, su diferencia obedece $\delta_{n+1}=(1-1000h)\,\delta_n$: es la ecuación de prueba con $\lambda=-1000$. Para que no crezca hace falta $\lvert1-1000h\rvert\le1$, es decir, $h\le0{,}002$. Con $h=0{,}01$ el factor es $-9$, y $9^{100}\approx3\cdot10^{95}$.

Un problema es **rígido** (*stiff*) cuando la **estabilidad**, y no la precisión, es lo que obliga a usar pasos diminutos en un método explícito. No hay una definición única; el síntoma es claro: la solución es suave y el paso permitido no. El término lo introdujeron Curtiss y Hirschfelder en 1952. Aparece cuando conviven escalas muy distintas: reacciones químicas rápidas y lentas, circuitos, la ecuación del calor discretizada en el espacio.

> **Laboratorio interactivo: Un problema rígido: resuelve y′ = −1000(y − cos t) con Euler explícito e implícito y agranda el paso hasta ver dónde el explícito oscila**
>
> Sube el paso de a un escalón desde $0{,}0019$ y mira el factor por paso de cada método. Activa el trapecio implícito con $h=0{,}01$ y observa el arranque.
>
> Arriba, el arranque (donde vive el transitorio). Abajo, el error en todo el intervalo. Agranda el paso de a un escalón.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-lab-6

**Teorema 14.17** (Euler implícito no sufre la rigidez). Sea $y'=\lambda(y-g(t))$ con $\lambda<0$, $\lvert y''\rvert\le M$ en $[t_0,T]$ e $y_0$ exacto. El Euler implícito cumple, **para todo** $h>0$,

$$
\lvert e_n\rvert\le\frac M2\,h\,(t_n-t_0)\qquad\text{y}\qquad\lvert e_n\rvert\le\frac{Mh}{2\lvert\lambda\rvert}.
$$

**Demostración · [Teorema 14.17](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-rigido).** Taylor alrededor de $t_{n+1}$, mirando hacia atrás, da

$$
y(t_{n+1})=y(t_n)+h\,y'(t_{n+1})-\frac{h^2}2y''(\xi).
$$

Se resta esto de [(14.6)](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#eq:an14-implicito). Los términos con $g$ se cancelan y queda $e_{n+1}=e_n+h\lambda e_{n+1}+\frac{h^2}2y''(\xi)$. Con $a=h\lvert\lambda\rvert$,

$$
\lvert e_{n+1}\rvert\le\frac{\lvert e_n\rvert+h^2M/2}{1+a}.
$$

Primera cota: como $1+a\ge1$, cada paso suma a lo sumo $h^2M/2$. Segunda: el punto fijo de $b\mapsto(b+h^2M/2)/(1+a)$ es $b^*=h^2M/(2a)=hM/(2\lvert\lambda\rvert)$. Si $\lvert e_n\rvert\le b^*$, también $\lvert e_{n+1}\rvert\le b^*$.

∎

La cota no empeora al crecer $\lvert\lambda\rvert$: mejora. Eso sí, con [(14.7)](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#eq:an14-exacta) desde $y(0)=0$ la $M$ es enorme por el transitorio. Si se arranca en un $t_0$ posterior, con error inicial $e_0$, la misma demostración da $\lvert e_n\rvert\le\lvert e_0\rvert/(1+h\lvert\lambda\rvert)^n+Mh/(2\lvert\lambda\rvert)$, con la $M$ de la parte lenta.

Y **estable no es exacto**: Euler implícito sigue siendo de orden $1$. Con $h$ grande el transitorio se ve borroso, y una oscilación que debería mantenerse se amortigua. La **regla del trapecio** (*trapezoidal rule*), de orden $2$, es A-estable, pero $R(z)\to-1$ cuando $z\to-\infty$: el transitorio rígido no se apaga, se queda alternando de signo. Los métodos **BDF** (*backward differentiation formulas*), como $y_{n+2}-\frac43y_{n+1}+\frac13y_n=\frac23hf_{n+2}$, y los Runge-Kutta implícitos como **Radau** sí lo aplastan.

El precio de ser implícito es resolver una ecuación en cada paso. Aquí es lineal y se despeja. En general se usa **Newton** ([cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)) sobre $w-y_n-hf(t_{n+1},w)=0$; en un sistema, cada iteración pide resolver un sistema lineal con la **jacobiana** (*Jacobian matrix*) ([cap. 13](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html)). La iteración de punto fijo no sirve: solo está garantizada si $h$ por la constante de Lipschitz es menor que $1$ (y en esta ecuación lineal converge solo si $h\lvert\lambda\rvert<1$), justo la restricción que se quería evitar.

*Diagrama: **Explícito o implícito.** La señal de rigidez es que al aflojar la tolerancia el número de pasos casi no baja.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-diagrama-9))

### Práctica (en la terminal): Explícito contra implícito en una ecuación rígida

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), activa el entorno, guarda el programa como `rigida.py` y ejecútalo. A `solve_ivp` se le piden las tolerancias relativa (*relative tolerance*, `rtol`) y absoluta (*absolute tolerance*, `atol`).

```
# Windows (PowerShell)
cd $HOME\numerico
.venv\Scripts\Activate.ps1
python rigida.py

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
python rigida.py
```

```
import sys
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

sys.stdout.reconfigure(encoding="utf-8")

def f(t, y):
    return -1000 * (y - np.cos(t))

def exacta(t):
    return (1e6 * np.cos(t) + 1e3 * np.sin(t)) / (1e6 + 1) - 1e6 / (1e6 + 1) * np.exp(-1000 * t)

print("método  rtol   pasos  evals   error en t=1")
for rtol in (1e-2, 1e-6):
    for metodo in ("RK45", "Radau", "BDF"):
        s = solve_ivp(f, (0, 1), [0.0], method=metodo, rtol=rtol, atol=rtol * 1e-3)
        pasos = np.diff(s.t)
        error = abs(s.y[0, -1] - exacta(1))
        print(f"{metodo:6s} {rtol:.0e} {len(pasos):5d} {s.nfev:6d}   {error:.1e}")
        if rtol == 1e-6:
            plt.semilogy(s.t[1:], pasos, "--" if metodo == "RK45" else "-", label=metodo)

plt.axhline(0.0033, color="gray", linestyle=":", label="h = 0,0033")
plt.xlabel("t")
plt.ylabel("tamaño del paso")
plt.legend()
plt.savefig("rigida.png")
plt.show()
```

1. Compara los pasos de `RK45` con las dos tolerancias.
2. Compara las evaluaciones de los tres métodos.
3. Cambia $1000$ por $100000$ en `f` y en `exacta` (allí, $10^6$ pasa a $10^{10}$ y $10^3$ a $10^5$) y vuelve a correr.

**Qué observar:** con $\texttt{rtol}=10^{-6}$, `RK45` usa $378$ pasos y `Radau` $57$ (los números dependen de la versión de SciPy). Al aflojar a $10^{-2}$, `Radau` baja a $10$ pasos y `RK45` solo a $306$: el explícito no está limitado por la precisión sino por la estabilidad. Su paso ronda $0{,}003$, cerca de $3{,}3/1000$, el borde de la región de Dormand y Prince sobre el eje real. Con $100000$, `RK45` pasa a unos $30\,000$ pasos (el paso permitido es cien veces menor) y `Radau` sigue en $56$.

> **En la práctica.** **Dónde viven estas ideas.** `solve_ivp` de SciPy usa `RK45` si no se pide otra cosa y ofrece `Radau`, `BDF` y LSODA (*Livermore Solver for Ordinary Differential Equations*, que cambia solo entre método explícito e implícito) para problemas rígidos. La biblioteca SUNDIALS (*SUite of Nonlinear and DIfferential/ALgebraic equation Solvers*) trae en su solucionador CVODE (*C-language Variable-coefficient ODE solver*) fórmulas de Adams-Moulton y BDF de orden y paso variables. Los simuladores de circuitos de la familia SPICE (*Simulation Program with Integrated Circuit Emphasis*) integran con reglas implícitas (trapecio o Gear, un nombre de BDF; ver el [manual de ngspice](https://ngspice.sourceforge.io/docs/ngspice-html-manual/manual.xhtml)). Un resorte muy duro integrado con un método explícito de paso fijo «explota» por lo mismo: $\lvert R(z)\rvert>1$.

## Ejercicios

**Ejercicio 14.1** ★☆☆. Haz a mano dos pasos de Euler con $h=0{,}5$ para $y'=t+y$, $y(0)=1$, y compara con la solución $y=2e^t-t-1$.

**Pista.** La segunda pendiente es $f(0{,}5;\,y_1)$.

**Solución.** $y_1=1+0{,}5\cdot1=1{,}5$ e $y_2=1{,}5+0{,}5\cdot2=2{,}5$. La exacta es $2e-2=3{,}4366$: $e_2=-0{,}9366$.

**Ejercicio 14.2** ★☆☆. Se integra $y'=-50y$. ¿Cuál es el mayor $h$ estable con Euler, con AB2 y con RK4?

**Pista.** $z=-50h$ debe quedar en el intervalo real de cada método.

**Solución.** Euler: $50h\le2$, $h\le0{,}04$. AB2: $50h\le1$, $h\le0{,}02$. RK4: $50h\le2{,}7853$, $h\le0{,}0557$. Por evaluación gana AB2 ($0{,}02$) frente a RK4 ($0{,}014$) y ambos pierden frente a Euler ($0{,}04$).

**Ejercicio 14.3** ★★☆. Un programa imprime los errores de un método en $t=1$ con $N=5,10,20,40$: $-3{,}07\cdot10^{-5}$; $-2{,}08\cdot10^{-6}$; $-1{,}36\cdot10^{-7}$; $-8{,}67\cdot10^{-9}$. Estima el orden y el error con $N=80$.

**Pista.** Toma $\log_2$ de los cocientes sucesivos.

**Solución.** Los cocientes son $14{,}8$; $15{,}3$ y $15{,}7$, con logaritmos $3{,}88$; $3{,}93$ y $3{,}97$: orden $4$. Con $N=80$, cerca de $-8{,}67\cdot10^{-9}/16=-5{,}4\cdot10^{-10}$.

**Ejercicio 14.4** ★★☆. Demuestra que el punto medio es de orden $2$ y que su función de estabilidad es $R(z)=1+z+z^2/2$.

**Pista.** Usa el [Proposición 14.6](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#an14-rk2) y aplica el método a $f=\lambda y$.

**Solución.** $b_1=0$, $b_2=1$, $c=\frac12$ cumplen $b_1+b_2=1$ y $b_2c=\frac12$. Con $f=\lambda y$: $k_2=\lambda\bigl(1+\frac z2\bigr)y_n$, y $y_{n+1}=y_n+hk_2=(1+z+\frac{z^2}2)y_n$.

**Ejercicio 14.5** ★★☆. Demuestra que para RK4 $\lvert R(iy)\rvert^2=1-\frac{y^6}{72}+\frac{y^8}{576}$ y deduce hasta dónde es estable sobre el eje imaginario.

**Pista.** Separa parte real e imaginaria.

**Solución.** La parte real es $1-\frac{y^2}2+\frac{y^4}{24}$ y la imaginaria $y-\frac{y^3}6$. Al elevar al cuadrado y sumar se cancelan los términos en $y^2$ y $y^4$ y queda la expresión pedida. $\lvert R\rvert\le1$ equivale a $y^8/576\le y^6/72$, es decir $y^2\le8$: $\lvert y\rvert\le2\sqrt2$.

**Ejercicio 14.6** ★★★. Halla el intervalo real de estabilidad de Adams-Bashforth de dos pasos.

**Pista.** El polinomio es $\xi^2-(1+\frac32z)\,\xi+\frac z2$. Las dos raíces de $\xi^2+b\xi+c$ tienen módulo $\le1$ si y solo si $\lvert c\rvert\le1$ y $\lvert b\rvert\le1+c$.

**Solución.** Aquí $c=z/2$ y $b=-(1+\frac32z)$. La condición $\lvert1+\frac32z\rvert\le1+\frac z2$ son dos: $1+\frac32z\le1+\frac z2$ da $z\le0$, y $-(1+\frac z2)\le1+\frac32z$ da $z\ge-1$. Con $z\in[-1,0]$ también $\lvert c\rvert\le1$. El intervalo es $[-1,0]$.

**Ejercicio 14.7** ★★★. Demuestra que la regla del trapecio es A-estable. ¿Qué le pasa a un transitorio muy rígido?

**Pista.** $R(z)=(1+z/2)/(1-z/2)$. Compara las distancias de $z/2$ a $-1$ y a $1$.

**Solución.** $\lvert R\rvert\le1$ equivale a $\lvert z/2+1\rvert\le\lvert z/2-1\rvert$: $z/2$ no está más lejos de $-1$ que de $1$, es decir, $\operatorname{Re}z\le0$. Cuando $z\to-\infty$, $R\to-1$: el transitorio se conserva casi entero y cambia de signo en cada paso.

**Ejercicio 14.8** ★★★. Con $y'=y$ y $y_0=1$, demuestra que el error de Euler en $t=1$ es $(1+h)^{1/h}-e=-\frac{e}{2}h+O(h^2)$ y úsalo para mejorar el resultado con Richardson.

**Pista.** Desarrolla $\ln(1+h)/h$ y recuerda el [cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html).

**Solución.** $\ln(1+h)/h=1-\frac h2+O(h^2)$, así que $(1+h)^{1/h}=e\,(1-\frac h2+O(h^2))$. Como el término principal es lineal en $h$, $2A(h/2)-A(h)$ lo elimina: con $N=10$ y $20$, $2\cdot2{,}653298-2{,}593742=2{,}712853$, con error $-0{,}0054$ frente a $-0{,}065$.

## Con la IA

### Prompt para la IA: ¿Precisión o estabilidad?

```
Describe tres corridas de un integrador (pasos, rechazos, tolerancia, forma de la solución). Yo diré en cada una si el paso lo limita la precisión o la estabilidad. Corrígeme después de mi respuesta y pídeme qué experimento lo confirmaría.
```

### Prompt para la IA: Revisa mi demostración de convergencia

```
Voy a demostrar que Heun converge con orden 2 usando el Gronwall discreto. Pregúntame dónde uso la condición de Lipschitz y la regularidad de la solución, y señala el primer paso que no esté justificado.
```

## La idea clave

Un método de pasos debe ser consistente y estable para converger: la estabilidad la dicta una ecuación en diferencias. La consistencia dice que cada paso se parece a la ecuación; la estabilidad, que los errores de un paso no se multiplican sin control en los siguientes. Con $h\to0$ se mira la condición de la raíz; con el $h$ que de verdad usas, $\lvert R(h\lambda)\rvert$.

### El curso completo, en una mirada

Este capítulo junta casi todo lo anterior. Paso a paso se integra (cap. 11) una interpolación (cap. 6), con error de truncamiento de cierto orden (cap. 3) y redondeo (cap. 2); la propagación es un asunto de condición y estabilidad (cap. 1); lo implícito pide Newton (cap. 4) y sistemas lineales (cap. 13).

*Diagrama: **Las cinco partes del curso.** Cada una responde una pregunta sobre un cálculo que no se puede hacer exacto.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/14-problemas-de-valor-inicial.html#14-diagrama-10))

La costumbre que queda es una: junto a cada número, preguntar **cuánto puede estar equivocado y por qué**. Si la respuesta es «el problema es así de sensible», se cambia la pregunta; si es «el método», se cambia el método.

## Pruébate

### Pruébate

- **¿De qué orden son el error local $d$ y el global de un método de orden $p$?**
  Respuesta: $d=O(h^{p+1})$ y el global $O(h^p)$.
- **¿Cuántas evaluaciones de $f$ cuesta un paso de RK4 y uno de Adams-Bashforth 4?**
  Respuesta: Cuatro y una; Adams necesita además un arranque.
- **¿Qué calcula un par encajado?**
  Respuesta: Dos aproximaciones de distinto orden con las mismas pendientes, para estimar el error y elegir el paso.
- **¿Qué pide la condición de la raíz?**
  Respuesta: Raíces de $\rho$ en el disco unidad, y simples las del borde.
- **¿Por qué Euler explota en $y'=-1000(y-\cos t)$ con $h=0{,}01$?**
  Respuesta: El factor por paso es $1-10=-9$.
- **¿Ser A-estable garantiza exactitud?**
  Respuesta: No: solo que lo que debe apagarse no crece.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un integrador simpléctico y por qué conserva la energía de una órbita mejor que RK4?
   Pista: busca «symplectic integrator».
2. ¿Qué es la región de estabilidad A(α) de los métodos BDF de orden mayor que 2?
   Pista: busca «A(alpha)-stability BDF».
3. ¿Cómo decide LSODA, sin que se lo digan, que un problema se volvió rígido?
   Pista: busca «LSODA automatic stiffness switching Petzold».
4. ¿Cómo convierte el método de disparo un problema de contorno en uno de valor inicial?
   Pista: busca «shooting method boundary value problem».

## Para saber más

### Para saber más

- [Euler method](https://en.wikipedia.org/wiki/Euler_method) · el método y su error, en inglés
- [Runge-Kutta methods](https://en.wikipedia.org/wiki/Runge%E2%80%93Kutta_methods) · tablas de coeficientes y condiciones de orden, en inglés
- [Linear multistep method](https://en.wikipedia.org/wiki/Linear_multistep_method) · Adams, BDF y las barreras de Dahlquist, en inglés
- [Stiff equation](https://en.wikipedia.org/wiki/Stiff_equation) · ejemplos de rigidez y regiones de estabilidad, en inglés
- [Dormand-Prince method](https://en.wikipedia.org/wiki/Dormand%E2%80%93Prince_method) · el par de RK45, en inglés
- [Ordinary Differential Equations](https://dlmf.nist.gov/3.7) · métodos numéricos en la biblioteca digital de funciones matemáticas del NIST (National Institute of Standards and Technology), en inglés
- [solve_ivp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html) · los métodos de SciPy y sus tolerancias, en inglés
- [CVODE, fundamentos matemáticos](https://sundials.readthedocs.io/en/latest/cvode/Mathematics_link.html) · Adams y BDF en SUNDIALS, en inglés
