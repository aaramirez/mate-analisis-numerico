---
titulo: "Raíces de polinomios reales"
curso: "Análisis numérico"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Raíces de polinomios reales

*Evaluar un polinomio con las menos operaciones posibles, encerrar y contar sus raíces antes de buscarlas, quitarlas una por una, alcanzar las complejas con una parábola y convertir el problema en uno de valores propios. Y después, un polinomio de grado 20 que enseña hasta dónde se le puede creer a cualquiera de esos métodos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html.

El material de Matemática está en proceso de curado: puede tener errores.

Escribe el polinomio $p(x)=(x-1)(x-2)\cdots(x-20)$. Sus raíces están a la vista: $1,2,\dots,20$. Ahora multiplícalo, dale a la computadora los 21 coeficientes y pídele las raíces con `numpy.roots`. Devuelve $13{,}082$ donde esperas $13$, $13{,}907$ donde esperas $14$, $15{,}081$ donde esperas $15$ (con NumPy 2.5 en la máquina donde se escribió esto; otra versión puede dar otras cifras, no otro panorama). De las 16 cifras con que trabaja la máquina quedan unas dos.

*Diagrama: **Lo que se pide y lo que se recibe.** Arriba, las raíces exactas de $10$ a $20$; abajo, las que devuelve `numpy.roots` a partir de los coeficientes (círculos). Las de la zona central se desplazan hasta casi una décima.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-diagrama-1))

Hay algo peor. Si se evalúa $p(16)$ con los coeficientes en números de doble precisión (*double precision*), el resultado no es $0$ sino $-6\,029\,312\,000$. Antes de culpar a `numpy.roots`, hay que entender tres cosas: cómo se evalúa un polinomio, cómo se buscan sus raíces y cuánto depende la respuesta de los datos. Este capítulo va en ese orden y termina volviendo a este polinomio, que se llama de **Wilkinson**.

Se supone la búsqueda de raíces de una función cualquiera (bisección, Newton, secante) del [cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html), la condición (*condition*) y el error hacia atrás (*backward error*) del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), y la unidad de redondeo (*unit roundoff*) $u=2^{-53}\approx1{,}1\cdot10^{-16}$ del [cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html). En las figuras vale la convención de dibujo del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html): lo exacto en azul grueso, lo aproximado en naranja a guiones, un segundo método en verde y los errores en escala logarítmica.

En todo el capítulo $p(x)=a_nx^n+a_{n-1}x^{n-1}+\dots+a_1x+a_0$, con coeficientes reales y $a_n\ne0$. Que no exista una fórmula con radicales para grado 5 o mayor (lo explica [Álgebra](https://aaramirez.github.io/mate-algebra/14-hacia-galois.html)) obliga a calcular las raíces de forma aproximada.

## La regla de Horner: evaluar un polinomio y su derivada con n multiplicaciones

> **Imagínalo así.** Para calcular cuánto vale $2345$ no se calcula $10^3$, $10^2$ y $10$ por separado. Se lee de izquierda a derecha: $((2\cdot10+3)\cdot10+4)\cdot10+5$. Cada cifra que llega multiplica por $10$ lo acumulado y se suma. Un polinomio es lo mismo con $x$ en lugar de $10$.

Evaluar $p(x_0)$ término por término cuesta del orden de $n^2/2$ multiplicaciones si cada potencia se calcula desde cero. La **regla de Horner** (*Horner's method*) reescribe el polinomio como

$$
p(x)=\big(\dots\big((a_nx+a_{n-1})x+a_{n-2}\big)x+\dots+a_1\big)x+a_0
$$

y lo evalúa de adentro hacia afuera. El mismo recorrido, hecho con lápiz, es la **división sintética** (*synthetic division*) entre $x-x_0$. El esquema lleva el nombre de William Horner (1819), aunque Ruffini lo había publicado antes y se conocía en China siglos atrás.

**Definición 5.1** (esquema de Horner). Para evaluar en $x_0$ se definen $b_n=a_n$ y, para $k=n-1,n-2,\dots,0$,

$$
b_k=a_k+x_0\,b_{k+1}.
$$

Para la derivada se lleva además $d=0$ y, en cada paso, antes de actualizar $b$, $d\leftarrow x_0\,d+b$.

**Teorema 5.2** (Horner y la derivada). Sea $q(x)=b_nx^{n-1}+b_{n-1}x^{n-2}+\dots+b_1$. Entonces

$$
p(x)=(x-x_0)\,q(x)+b_0,\tag{5.1}
$$

de donde $p(x_0)=b_0$ y $p'(x_0)=q(x_0)$. El valor final de $d$ es $q(x_0)$. Calcular $p(x_0)$ usa $n$ multiplicaciones y $n$ sumas.

**Demostración · [Teorema 5.2](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#an05-horner).** Al desarrollar el lado derecho de [(5.1)](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#eq:an05-division), el coeficiente de $x^n$ es $b_n=a_n$; el de $x^k$, con $1\le k\le n-1$, es $b_k-x_0b_{k+1}=a_k$; y el término libre es $b_0-x_0b_1=a_0$. Coinciden los dos polinomios. Al poner $x=x_0$ queda $p(x_0)=b_0$. Derivando, $p'(x)=q(x)+(x-x_0)q'(x)$, así que $p'(x_0)=q(x_0)$. Las actualizaciones de $d$ son exactamente el esquema de Horner aplicado a los coeficientes $b_n,\dots,b_1$ de $q$, luego al final $d=q(x_0)$. El conteo sale de que hay un producto y una suma por cada $k$ de $n-1$ a $0$.

∎

**Ejemplo 5.3** (una tabla completa). Para $p(x)=2x^3-3x^2+4x-5$ en $x_0=2$ la fila de $b$ es $2,\,1,\,6,\,7$ y la de $d$ es $2,\,5,\,16$. Luego $p(2)=7$, $p'(2)=16$ y $p(x)=(x-2)(2x^2+x+6)+7$.

*Diagrama: **La tabla sintética.** Cada producto se escribe en la fila de arriba de la columna siguiente, y $b$ es la suma de las dos filas. La fila $d$ repite la receta sobre la fila $b$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-diagrama-2))

*Diagrama: **El algoritmo.** El orden dentro del ciclo importa: $d$ se actualiza con el $b$ **anterior**.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-diagrama-3))

> **Laboratorio interactivo: Horner animado: escribe los coeficientes y un x y mira la tabla sintética llenarse columna a columna con el valor del polinomio y el de su derivada**
>
> Empieza en $2x^3-3x^2+4x-5$ y $x=2$: la lectura da $p(2)=7$ y $p'(2)=16$. Pulsa «Vaciar» y avanza columna por columna. Después mueve $x$ hasta que $p(x)$ cambie de signo: ahí hay una raíz. Fíjate en la tangente: su pendiente es el número de la fila $d$.
>
> Cambia los coeficientes o x y llena la tabla columna a columna: cada casilla nueva sale de una multiplicación y una suma.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-lab-1

No se puede hacer mejor en general: Pan demostró en 1966 que, sin preparar de antemano los coeficientes, evaluar un polinomio general de grado $n$ exige $n$ multiplicaciones. Y en la máquina Horner tiene una garantía.

**Proposición 5.4** (error de Horner). Si no hay desbordamiento (*overflow*) ni subdesbordamiento (*underflow*) y $2nu<1$, el valor calculado $\hat p$ cumple

$$
\lvert\hat p-p(x_0)\rvert\le\gamma_{2n}\sum_{k=0}^n\lvert a_k\rvert\,\lvert x_0\rvert^k,
\qquad \gamma_m=\frac{mu}{1-mu}.
$$

**Demostración · [Proposición 5.4](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#an05-horner-error).** Cada paso hace un producto y una suma, y cada uno se redondea: $\hat b_k=\big(a_k+x_0\hat b_{k+1}(1+\delta_k)\big)(1+\varepsilon_k)$, con $\lvert\delta_k\rvert,\lvert\varepsilon_k\rvert\le u$. Al desplegar la recurrencia, $\hat b_0=\sum a_kx_0^k\,\pi_k$, donde cada $\pi_k$ es un producto de a lo sumo $2n$ factores $1+\delta$. Para un producto así, $\lvert\pi_k-1\rvert\le\gamma_{2n}$ (es el lema de acumulación del [cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)). Restando $p(x_0)$ y usando la desigualdad triangular queda la cota.

∎

La cota habla de la suma de los **valores absolutos**, no de $\lvert p(x_0)\rvert$. Si los términos son enormes y se cancelan, el error puede tapar por completo al resultado. En el polinomio de Wilkinson en $x=16$ la cota vale $7{,}9\cdot10^{13}$: el $-6\cdot10^9$ obtenido es ruido que cabe de sobra dentro de ella.

## Cotas para las raíces y la regla de los signos de Descartes

> **Imagínalo así.** Antes de buscar unas llaves conviene saber en qué habitación están y cuántas son. Las cotas dicen la habitación (un disco del plano complejo) y la regla de Descartes dice cuántas llaves puede haber a cada lado de la puerta (raíces positivas y negativas).

**Teorema 5.5** (cota de Cauchy). Sea $M=\max_{k<n}\lvert a_k/a_n\rvert$. Toda raíz compleja $z$ de $p$ cumple $\lvert z\rvert\le1+M$.

**Demostración · [Teorema 5.5](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#an05-cauchy).** Si $\lvert z\rvert\le1$ no hay nada que probar. Si $\lvert z\rvert>1$ y $p(z)=0$, entonces $\lvert a_nz^n\rvert=\big\lvert\sum_{k<n}a_kz^k\big\rvert$. Dividiendo por $\lvert a_n\rvert$,

$$
\lvert z\rvert^n\le M\sum_{k=0}^{n-1}\lvert z\rvert^k=M\,\frac{\lvert z\rvert^n-1}{\lvert z\rvert-1}<M\,\frac{\lvert z\rvert^n}{\lvert z\rvert-1}.
$$

Si $M=0$ esto es imposible. Si $M>0$, se cancela $\lvert z\rvert^n$ y queda $\lvert z\rvert-1<M$.

∎

**Corolario 5.6** (cota por abajo). Si $a_0\ne0$, toda raíz cumple $\lvert z\rvert\ge 1/(1+M')$, con $M'=\max_{k>0}\lvert a_k/a_0\rvert$.

**Demostración · [Corolario 5.6](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#an05-cauchy-baja).** Los números $w=1/z$ son las raíces del polinomio invertido $w^np(1/w)=a_0w^n+a_1w^{n-1}+\dots+a_n$. Por la cota de Cauchy, $\lvert w\rvert\le1+M'$.

∎

**Ejemplo 5.7** (la cúbica del capítulo). Para $x^3+x+1$ es $M=M'=1$, así que las raíces cumplen $\tfrac12\le\lvert z\rvert\le2$. En efecto, la raíz real es $-0{,}682328$ y las otras dos, $0{,}341164\pm1{,}161541\,i$, de módulo $1{,}2106$.

La cota de Cauchy es barata pero puede ser muy holgada: para el polinomio de Wilkinson el mayor coeficiente es $1{,}38\cdot10^{19}$ y la cota dice que las raíces están en un disco de ese radio.

La segunda herramienta cuenta signos. En la lista de coeficientes, sin los ceros, sea $V(p)$ el número de veces que dos consecutivos cambian de signo.

**Teorema 5.8** (regla de los signos de Descartes). El número $Z(p)$ de raíces positivas de $p$, contadas con multiplicidad, es $V(p)$ o $V(p)$ menos un número par.

**Demostración · [Teorema 5.8](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#an05-descartes).** Se puede suponer $a_n>0$ y $a_0\ne0$ (sacar un factor $x^m$ no cambia ni $Z$ ni $V$).

**Paridad.** Se escribe $p(x)=\prod_{i=1}^{Z}(x-r_i)\,s(x)$, con $r_i>0$ las raíces positivas. El factor $s$ no tiene raíces positivas ni se anula en $0$, y su coeficiente principal es $a_n>0$; por eso $s>0$ en $[0,\infty)$. Entonces el signo de $a_0=p(0)$ es $(-1)^Z$. Por otro lado, al recorrer los signos desde $a_n>0$ hasta $a_0$ se cambia $V$ veces, así que el signo de $a_0$ es $(-1)^V$. Luego $Z$ y $V$ tienen la misma paridad.

**Desigualdad**, por inducción en $n$. Para $n=0$ es $Z=V=0$. Para el paso, los coeficientes de $p'$ son $ka_k$, con los signos de $a_1,\dots,a_n$: se perdió $a_0$, así que $V(p')\le V(p)$. Por Rolle, entre dos raíces positivas distintas de $p$ hay una de $p'$, y una raíz de multiplicidad $m$ de $p$ lo es de $p'$ con multiplicidad $m-1$; sumando, $Z(p')\ge Z(p)-1$. Entonces $Z(p)\le Z(p')+1\le V(p')+1\le V(p)+1$. Como $Z$ y $V$ tienen la misma paridad, $Z\ne V+1$, y queda $Z\le V$.

∎

Las raíces negativas de $p$ son las positivas de $p(-x)$. La regla da **como máximo** $V$ y puede quedarse corta de a pares: un par de raíces complejas conjugadas «consume» dos cambios sin aportar ninguna real.

*Diagrama: **Contar cambios.** Para $x^5-3x^4-2x^3+x^2+4x-1$ hay tres cambios en $p(x)$ (hay tres raíces positivas: $0{,}245$; $1$; $3{,}407$) y dos en $p(-x)$, pero ninguna raíz negativa: las otras dos son complejas.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-diagrama-4))

Para **separar** las raíces reales, es decir, dar un intervalo para cada una, se busca un cambio de signo de $p$ y se aplica la bisección del [cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html). Una raíz doble no cambia el signo y se escapa. El teorema de Sturm (1829) cuenta exactamente las raíces reales distintas en un intervalo, a costa de una cadena de divisiones de polinomios.

> **Laboratorio interactivo: Cotas y signos: dibuja el polinomio, mira el disco que encierra todas sus raíces y compara los cambios de signo de Descartes con las raíces positivas reales**
>
> Arranca en $x^3+x+1$: cota $2$, ninguna raíz positiva, una negativa. Recorre el menú. ¿En cuál promete Descartes hasta dos raíces positivas y no hay ninguna? ¿En cuál la cota de Cauchy queda más lejos de la raíz mayor? Escribe tus propios coeficientes y busca un caso con tres cambios de signo y una sola raíz positiva.
>
> Elige un polinomio o escribe tus coeficientes. A la izquierda el disco de Cauchy (ninguna raíz sale de él); a la derecha, p sobre la recta real.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-lab-2

## Newton-Horner y la deflación: quitar una raíz encontrada sin perder precisión

> **Imagínalo así.** Quien arma un rompecabezas pone una pieza y sigue con las que quedan, que son menos y por eso más fáciles. Pero si la primera pieza se coloca a medio centímetro de su sitio y las demás se ajustan contra ella, el error viaja.

El método de Newton para un polinomio se llama **Newton-Horner**: cada paso calcula $p(x_m)$ y $p'(x_m)$ con un solo recorrido de la tabla,

$$
x_{m+1}=x_m-\frac{b_0}{d}.
$$

Para $x^3+x+1$ desde $-1$ salen $-0{,}75$; $-0{,}686047$; $-0{,}682340$; $-0{,}682328$. Al terminar, la fila $b$ ya contiene el cociente $q(x)=(p(x)-b_0)/(x-r)$ de [(5.1)](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#eq:an05-division): si $r$ es raíz, las demás raíces de $p$ son las de $q$, de grado uno menos. Eso es la **deflación** (*deflation*). Para la cúbica, $q(x)=x^2-0{,}682328\,x+1{,}465571$, cuyas raíces son $0{,}341164\pm1{,}161541\,i$.

El problema es que $r$ no es exacta. ¿Qué polinomio se está factorizando en realidad?

**Proposición 5.9** (lo que hereda la deflación). Si $\hat r$ aproxima a una raíz $r$ de $p$ y $q$ el cociente que da Horner en $\hat r$, entonces, con aritmética exacta,

$$
(z-\hat r)\,q(z)=p(z)-p(\hat r).
$$

Por tanto las raíces de $q$ son las demás soluciones de $p(z)=p(\hat r)$: el término libre de $p$ quedó perturbado en $-p(\hat r)$. Si $r_j$ es otra raíz simple y $p(\hat r)$ es pequeño, la raíz correspondiente de $q$ es $r_j+\Delta_j$ con

$$
\Delta_j\approx\frac{p(\hat r)}{p'(r_j)}\approx\frac{p'(r)\,(\hat r-r)}{p'(r_j)}.
$$

**Demostración · [Proposición 5.9](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#an05-deflacion).** La identidad es [(5.1)](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#eq:an05-division) con $x_0=\hat r$ y $b_0=p(\hat r)$. Si $q(r_j+\Delta_j)=0$, entonces $p(r_j+\Delta_j)=p(\hat r)$. Por Taylor, $p(r_j+\Delta_j)=p'(r_j)\Delta_j+O(\Delta_j^2)$, y $p(\hat r)=p'(r)(\hat r-r)+O\big((\hat r-r)^2\big)$. Se igualan y se despeja al primer orden.

∎

La fórmula dice cuándo duele: cuando $p'(r)$ es grande (se quita primero una raíz **grande**) y $p'(r_j)$ es pequeño (queda por calcular una raíz pequeña). Con raíces $0{,}01$; $0{,}1$; $1$; $10$ y $100$ es $p'(100)\approx8{,}9\cdot10^7$ y $p'(0{,}01)\approx89$. Si $100$ se quita con error relativo $10^{-6}$, la predicción para el desplazamiento de $0{,}01$ es del orden de $100$: la aproximación de primer orden ya no vale y la raíz se pierde entera. En el orden contrario el desplazamiento de $100$ es del orden de $10^{-14}$.

La regla práctica, para la deflación **hacia adelante** (la de Horner, que empieza por $a_n$), es quitar primero las raíces de **menor** módulo. La división que empieza por el término libre hace lo contrario y prefiere las de mayor módulo. Además, cada raíz se **pule** (*polishing*): se toma como punto de partida y se dan unos pasos de Newton sobre el polinomio **original** $p$, que no ha acumulado errores.

*Diagrama: **Todas las raíces, una a una.** Muller (o Newton desde un inicio complejo) sobre el polinomio deflactado, pulido sobre el original y deflación; una raíz compleja se quita junto con su conjugada. El pulido corrige lo heredado, pero solo si el punto de partida ya está cerca de la raíz correcta.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-diagrama-5))

> **Laboratorio interactivo: Deflación en orden: quita las raíces de menor a mayor módulo y de mayor a menor, y compara la precisión de las que quedan**
>
> Con las raíces $0{,}01$ a $100$ y $\delta=10^{-6}$, el peor error relativo es $10^{-6}$ quitando de menor a mayor y $1{,}8\cdot10^2$ al revés: la raíz $0{,}01$ aparece como un número complejo. Avanza con «raíces ya quitadas» para ver cuándo se estropea. Prueba el conjunto $1$ a $6$, con módulos parecidos, y compara. Activa el pulido y mira qué pasa con la diferencia.
>
> Cada raíz se calcula en el polinomio ya deflactado, se le mete un error relativo δ (como si el método se detuviera ahí) y se quita. El eje horizontal ordena las raíces de menor a mayor módulo.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-lab-3

Con raíces de tamaños parecidos el orden casi no importa; lo que separa las dos curvas es la dispersión de los módulos. Y ninguna deflación arregla un polinomio cuyas raíces son sensibles por sí mismas, que es el caso del final del capítulo.

## El método de Muller: una parábola por tres puntos y las raíces complejas

> **Imagínalo así.** Para adivinar dónde una pelota lanzada tocará el suelo, dos posiciones dan una recta y tres dan una parábola, que sigue mejor la curva. Y si la parábola no llega a tocar el suelo, la fórmula de la cuadrática no se rinde: responde con números complejos.

Newton y la secante, partiendo de números reales con un polinomio real, solo producen números reales: nunca llegarán a $0{,}341164+1{,}161541\,i$. El **método de Muller** (*Muller's method*, 1956) toma los tres últimos iterados, construye la parábola que interpola $f$ en ellos y toma como siguiente iterado la raíz de la parábola más cercana al último.

*Diagrama: **Recta contra parábola.** La secante corta el eje en un número real aunque la función no tenga ahí ninguna raíz. La parábola de Muller no toca el eje y propone un par complejo conjugado.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-diagrama-6))

Sean $z_0,z_1,z_2$ los tres puntos, con $f_i=f(z_i)$, $h_1=z_1-z_0$, $h_2=z_2-z_1$ y las pendientes $\delta_1=(f_1-f_0)/h_1$, $\delta_2=(f_2-f_1)/h_2$.

**Proposición 5.10** (el paso de Muller). La parábola que interpola a $f$ en los tres puntos es $P(z)=f_2+B(z-z_2)+A(z-z_2)^2$ con

$$
A=\frac{\delta_2-\delta_1}{h_1+h_2},\qquad B=\delta_2+Ah_2,
$$

y sus raíces son

$$
z_3=z_2-\frac{2f_2}{B\pm\sqrt{B^2-4Af_2}}.
$$

Se toma el signo que hace **mayor** el módulo del denominador.

**Demostración · [Proposición 5.10](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#an05-muller).** Es $P(z_2)=f_2$. La condición $P(z_1)=f_1$ es $f_2-Bh_2+Ah_2^2=f_1$, o sea $B-Ah_2=\delta_2$, que es la segunda fórmula. En $z_0$, a distancia $h_1+h_2$ a la izquierda de $z_2$: $f_2-B(h_1+h_2)+A(h_1+h_2)^2=f_0$. Como $f_2-f_0=\delta_2h_2+\delta_1h_1$, al sustituir $B$ queda $Ah_1(h_1+h_2)=(\delta_2-\delta_1)h_1$, que da $A$. Para las raíces, con $w=z-z_2$ es $Aw^2+Bw+f_2=0$, y la forma $w=-2f_2/(B\pm\sqrt{B^2-4Af_2})$ es la fórmula de la cuadrática racionalizada del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html): con el denominador de mayor módulo no hay cancelación y se obtiene la raíz más cercana a $z_2$. Además sirve si $A=0$, cuando la parábola es una recta.

∎

Para raíces simples Muller converge con orden aproximado $1{,}84$, la raíz real de $t^3=t^2+t+1$: algo menos que Newton, pero sin derivadas y con una sola evaluación nueva por paso.

**Ejemplo 5.11** (una raíz que sale del eje). Para $x^3+x+1$ desde $0$; $0{,}5$; $1$ (tres números reales), el primer iterado ya es complejo: $-0{,}166667-0{,}799305\,i$. Los siguientes son $0{,}032058-1{,}374741\,i$; $0{,}451503-1{,}122980\,i$; $0{,}348026-1{,}164258\,i$, y en el sexto ya está $0{,}341164-1{,}161541\,i$. La otra raíz compleja es la conjugada.

> **Laboratorio interactivo: Muller paso a paso: mira la parábola que pasa por los tres últimos puntos y su raíz salir del eje real**
>
> Con $x^3+x+1$ desde $0$; $0{,}5$; $1$ pulsa «Un paso» varias veces: a la izquierda, la parábola; a la derecha, los iterados numerados en el plano complejo. Cambia los puntos de partida y observa a cuál de las tres raíces llega. Elige $x^2+1$: ¿cuántos pasos hacen falta y por qué? Con $x^3-2x-5$ los iterados se quedan en el eje.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-lab-4

Con las raíces complejas de un polinomio real, la deflación se hace de a dos: se divide por $(x-z)(x-\bar z)=x^2-2\operatorname{Re}z\,x+\lvert z\rvert^2$, que tiene coeficientes reales.

## Las raíces como valores propios de la matriz compañera

> **Imagínalo así.** Un traductor: si no sabes resolver un problema en un idioma pero tienes una máquina excelente para otro, lo traduces. La matriz compañera traduce «raíces de un polinomio» a «valores propios (*eigenvalues*) de una matriz», para lo cual existen algoritmos muy probados.

**Definición 5.12** (matriz compañera). Sea $p(x)=x^n+c_{n-1}x^{n-1}+\dots+c_0$ un polinomio mónico (*monic*; si no lo es, se divide por $a_n$). Su **matriz compañera** (*companion matrix*) $C$ es la matriz $n\times n$ cuya primera fila es $(-c_{n-1},-c_{n-2},\dots,-c_0)$, con unos en la subdiagonal y ceros en el resto.

**Teorema 5.13** (su polinomio característico). $\det(\lambda I-C)=p(\lambda)$. En consecuencia, los valores propios de $C$ son las raíces de $p$, con las mismas multiplicidades algebraicas. Además, para cada raíz $\lambda$, el vector $v=(\lambda^{n-1},\dots,\lambda,1)^T$ cumple $Cv=\lambda v$.

**Demostración · [Teorema 5.13](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#an05-companera).** Por inducción en $n$; para $n=1$ es $\det(\lambda+c_0)=p(\lambda)$. En $\lambda I-C$ la primera fila es $(\lambda+c_{n-1},c_{n-2},\dots,c_0)$, cada fila $i\ge2$ tiene $-1$ en la columna $i-1$ y $\lambda$ en la columna $i$. Se desarrolla por la última columna, que solo tiene dos entradas no nulas. La de la posición $(n,n)$ es $\lambda$; su menor es la matriz del mismo tipo para $x^{n-1}+c_{n-1}x^{n-2}+\dots+c_1$, así que aporta $\lambda(\lambda^{n-1}+c_{n-1}\lambda^{n-2}+\dots+c_1)$. La de la posición $(1,n)$ es $c_0$; al borrar la fila 1 y la columna $n$ queda una matriz triangular superior con $-1$ en toda la diagonal, de determinante $(-1)^{n-1}$. Con el signo del cofactor, $(-1)^{n+1}$, aporta $c_0$. La suma es $p(\lambda)$.

Para el vector: las filas $2$ a $n$ de $Cv$ copian las primeras $n-1$ entradas de $v$, que son $\lambda$ veces las últimas. La fila 1 da $-\sum c_k\lambda^k$, que es igual a $\lambda^n$ exactamente cuando $p(\lambda)=0$.

∎

*Diagrama: **Del polinomio a la matriz.** Para $x^3+x+1$, la primera fila lleva los coeficientes cambiados de signo y el producto $Cv=\lambda v$ reproduce la ecuación.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-diagrama-7))

Los valores propios no se calculan expandiendo el determinante (eso devolvería el polinomio), sino con el **algoritmo QR** (*QR algorithm*, Francis y Kublanovskaya, 1961): se factoriza $H-\mu I=QR$, se forma $RQ+\mu I$ y se repite. La matriz nueva tiene los mismos valores propios, y sus entradas bajo la diagonal tienden a cero; en la diagonal van apareciendo los valores propios (en aritmética compleja; si se trabaja solo con reales, cada par conjugado queda como un bloque de $2\times2$ en la diagonal). El desplazamiento $\mu$ se elige para acelerar. La teoría de valores propios está en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html) y los métodos numéricos, en el [cap. 13](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html).

> **Laboratorio interactivo: La matriz compañera: edita el polinomio y mira la matriz y sus valores propios caer sobre los ceros en el plano complejo**
>
> La tabla arranca en la compañera de $x^3+x+1$. Cada «barrido» es un paso QR con desplazamiento: mira cómo las entradas bajo la diagonal se anulan y los círculos (la diagonal) caen sobre las cruces (las raíces). Con «Hasta converger» bastan $7$ barridos. Prueba $x^3-1$ y el polinomio de raíces $1$ a $5$.
>
> El coeficiente principal es siempre 1. El grado es el del ejemplo elegido; sube si escribes un coeficiente de una potencia igual o mayor que ese grado.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-lab-5

Esto es lo que hace `numpy.roots`: según su documentación, calcula los valores propios de la compañera. Encuentra todas las raíces a la vez, reales y complejas, sin puntos de partida, a un costo del orden de $n^3$ operaciones y $n^2$ de memoria. El algoritmo QR es estable hacia atrás (*backward stable*) respecto de la matriz: los valores que devuelve son los valores propios exactos de una matriz muy cercana a $C$. Lo que eso significa para el polinomio depende, otra vez, de lo sensibles que sean sus raíces.

## El polinomio de Wilkinson: un problema pésimamente condicionado

> **Imagínalo así.** Una balanza apoyada en la punta de una aguja: cualquier mota de polvo la inclina. No sirve pedirle más cuidado al que la lee. El defecto está en cómo está apoyada, no en el ojo.

¿Cuánto se mueve una raíz cuando cambian un poco los coeficientes?

**Teorema 5.14** (condición de una raíz simple). Sea $r$ una raíz simple de $p$ y $g$ otro polinomio. Para $\lvert\epsilon\rvert$ pequeño, $p+\epsilon g$ tiene una raíz $r(\epsilon)$ cercana a $r$, y

$$
r(\epsilon)=r-\epsilon\,\frac{g(r)}{p'(r)}+O(\epsilon^2).\tag{5.2}
$$

En particular, si $r\ne0$ y cambia solo $a_k$ en $\epsilon a_k$, el cambio relativo de la raíz es, a primer orden, $\lvert\epsilon\rvert\,\kappa_k$, y si cambian todos los coeficientes en a lo sumo $\epsilon\lvert a_k\rvert$, no supera $\lvert\epsilon\rvert\,\kappa$, con

$$
\kappa_k=\frac{\lvert a_kr^k\rvert}{\lvert r\,p'(r)\rvert},\qquad
\kappa=\sum_{k=0}^n\kappa_k=\frac{\sum_k\lvert a_k\rvert\lvert r\rvert^k}{\lvert r\,p'(r)\rvert}.
$$

**Demostración · [Teorema 5.14](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#an05-condicion).** Sea $F(z,\epsilon)=p(z)+\epsilon g(z)$. Es $F(r,0)=0$ y $\partial F/\partial z(r,0)=p'(r)\ne0$, así que por el teorema de la función implícita hay una única función derivable $r(\epsilon)$ con $r(0)=r$ y $F(r(\epsilon),\epsilon)=0$. Derivando en $\epsilon=0$: $p'(r)\,r'(0)+g(r)=0$. Taylor da [(5.2)](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#eq:an05-condicion). Con $g=a_kx^k$ se obtiene $\kappa_k$ al dividir por $\lvert r\rvert$; con $g=\sum_k\theta_ka_kx^k$ y $\lvert\theta_k\rvert\le1$, la desigualdad triangular da $\kappa$.

∎

*Diagrama: **La geometría.** La misma perturbación vertical mueve poco la raíz donde la curva cruza con fuerza y mucho donde cruza casi plana.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-diagrama-8))

Cuando $p'(r)\approx0$, es decir, cerca de una raíz múltiple, la condición explota; en el caso exactamente múltiple, de multiplicidad $m$, la raíz se mueve como $\epsilon^{1/m}$ (lo vio el [cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)). El polinomio de Wilkinson no tiene raíces múltiples, ni siquiera juntas: están separadas por $1$. Lo que pasa es que $\sum\lvert a_k\rvert r^k$ es astronómico comparado con $\lvert r\,p'(r)\rvert$.

James Wilkinson lo estudió entre 1959 y 1963. El coeficiente de $x^{19}$ es $-210$. Ante un cambio en ese solo coeficiente, la raíz $16$ tiene $\kappa_{19}\approx3{,}2\cdot10^{10}$, la mayor de las veinte (no la de $20$, cuya $\kappa_{19}$ es $4{,}5\cdot10^8$). El cambio clásico, $-210-2^{-23}$ (una diferencia absoluta de $1{,}19\cdot10^{-7}$), deja solo diez raíces reales y produce, entre otras, el par $16{,}7307\pm2{,}8126\,i$. Con un cambio relativo de $10^{-9}$ (es decir, $2{,}1\cdot10^{-7}$ en valor absoluto) ese par es $16{,}7483\pm3{,}0804\,i$.

> **Laboratorio interactivo: El polinomio de Wilkinson: perturba un coeficiente en una parte en mil millones y mira cómo se dispersan las raíces en el plano complejo**
>
> Arranca con el cambio relativo $10^{-9}$ en el coeficiente de $x^{19}$: diez raíces reales y cinco pares complejos. Baja el cambio a $10^{-14}$: la raíz $16$ se mueve hasta $16{,}0051$, como predice $16\cdot\kappa_{19}\cdot10^{-14}$. Pulsa «Animar» para ver los caminos: las raíces vecinas avanzan una hacia la otra, chocan y salen del eje. Cambia de coeficiente.
>
> El polinomio es (x−1)(x−2)…(x−20). Se cambia un solo coeficiente y se recalculan las veinte raíces (con el producto sin expandir, para que el cálculo no añada su propio error).
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-lab-6

La fórmula [(5.2)](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#eq:an05-condicion) es de primer orden: con $10^{-9}$ predeciría que la raíz $16$ se mueve unas $500$ unidades, mucho más que la separación entre raíces, y ya no vale. Sirve para avisar, no para calcular el destino.

Guardar los coeficientes en doble precisión ya es perturbarlos: cinco de los veintiún coeficientes de Wilkinson no caben exactos. Por el [Teorema 5.14](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#an05-condicion), el error relativo que cabe esperar en cada raíz es del orden de $u\,\kappa$, aun con un algoritmo perfecto. Y eso es lo que se observa.

*Diagrama: **El error estaba anunciado.** Para cada raíz, el error relativo de `numpy.roots` (puntos) y $u\,\kappa$ (línea). En la raíz $14$, $u\kappa=6{,}0\cdot10^{-3}$ y el error es $6{,}7\cdot10^{-3}$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-diagrama-9))

El mal condicionamiento es del polinomio **escrito en la base de las potencias** $1,x,x^2,\dots$. El mismo polinomio dado como producto $(x-1)\cdots(x-20)$ se evalúa en cada raíz sin problema. Por eso, si las raíces importan, no conviene expandir: el polinomio característico de una matriz, por ejemplo, no es un buen camino hacia sus valores propios, y se calculan los valores propios de la matriz directamente.

### Práctica (en la terminal): Las raíces de Wilkinson con NumPy y con tu propio Muller, contra las exactas de SymPy

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\numerico
.venv\Scripts\activate

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `wilkinson.py`.

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import cmath
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt

x = sp.symbols("x")
W = sp.Poly(sp.prod([x - k for k in range(1, 21)]), x)
exactas = sorted(float(r) for r in sp.roots(W))       # SymPy factoriza: 1, 2, …, 20
c = [int(a) for a in W.all_coeffs()]                  # coeficientes enteros exactos
a = [float(v) for v in c]                             # redondeados a doble

def horner(p, z):
    b, d = p[0], 0
    for coef in p[1:]:
        d = d * z + b
        b = b * z + coef
    return b, d

def muller(p, z0=-0.5, z1=0.0, z2=0.5, tol=1e-14, maxit=200):
    f0, f1, f2 = (horner(p, z)[0] for z in (z0, z1, z2))
    for _ in range(maxit):
        h1, h2 = z1 - z0, z2 - z1
        d1, d2 = (f1 - f0) / h1, (f2 - f1) / h2
        A = (d2 - d1) / (h2 + h1)
        B = A * h2 + d2
        D = cmath.sqrt(B * B - 4 * f2 * A)
        E = B + D if abs(B + D) >= abs(B - D) else B - D   # el denominador grande
        z3 = z2 - 2 * f2 / E
        if abs(z3 - z2) <= tol * max(1, abs(z3)):
            return z3
        z0, z1, z2 = z1, z2, z3
        f0, f1, f2 = f1, f2, horner(p, z3)[0]
    return z2

def deflacionar(p, r):
    b = [p[0]]
    for coef in p[1:-1]:
        b.append(coef + r * b[-1])
    return b

def pulir(p, z, pasos=8):
    for _ in range(pasos):
        v, d = horner(p, z)
        if d == 0:
            break
        z = z - v / d
    return z

actual, halladas = a[:], []
while len(actual) > 2:
    r = muller(actual)
    halladas.append(r)
    actual = deflacionar(actual, r)
halladas.append(-actual[1] / actual[0])
pulidas = [pulir(a, z) for z in halladas]
de_numpy = list(np.roots(a))

def error(lista, r):
    return min(abs(z - r) for z in lista) / r

cond = []
for r in exactas:
    derivada = abs(np.prod([r - s for s in exactas if s != r]))
    cond.append(sum(abs(v) * r ** (20 - i) for i, v in enumerate(c)) / (r * derivada))

print(" raíz   numpy.roots   Muller     Muller pulido  u·condición")
for r, k in zip(exactas, cond):
    print(f"{r:5.0f}   {error(de_numpy, r):9.1e}   {error(halladas, r):9.1e}   "
          f"{error(pulidas, r):9.1e}   {2**-53 * k:9.1e}")

n = np.arange(1, 21)
for nombre, lista, marca in (("numpy.roots", de_numpy, "o"), ("Muller y deflación", halladas, "s")):
    plt.semilogy(n, [max(error(lista, r), 1e-17) for r in exactas], marca, label=nombre)
plt.semilogy(n, 2 ** -53 * np.array(cond), "k:", label="u · condición")
plt.xlabel("raíz exacta")
plt.ylabel("error relativo")
plt.legend()
plt.savefig("wilkinson.png", dpi=120)
plt.show()
```

2. Ejecútalo con `python wilkinson.py`.

**Qué observar:** las tres primeras raíces salen con diez cifras o más y la precisión cae hasta dos o tres cifras en las raíces $13$ a $16$ con `numpy.roots`. La columna `u·condición` sigue a sus errores raíz por raíz (en la $14$, unos $6\cdot10^{-3}$): no falla un algoritmo, sino los datos. Muller y el pulido pueden salir bastante mejor o peor en una raíz concreta, porque al evaluar $p$ en doble hay ruido; ninguno recupera las $16$ cifras. Las cifras exactas dependen de la versión de NumPy y de la máquina.

> **En la práctica.** Las bibliotecas resuelven raíces de polinomios de maneras distintas: `numpy.roots` usa la matriz compañera y `polyroot` de R usa el algoritmo de Jenkins y Traub, según sus documentaciones. En procesamiento de señales, la estabilidad de un filtro digital depende de que las raíces de su denominador estén dentro del círculo unidad, y por eso los filtros de orden alto suelen implementarse como cadena de secciones de grado 2 en lugar de un solo polinomio. En finanzas, la tasa interna de retorno es una raíz de un polinomio en $v=1/(1+i)$; si el flujo cambia de signo una sola vez, Descartes asegura que hay a lo sumo una raíz positiva ([Matemática financiera](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html)).

Con todo lo anterior, el camino se elige según lo que se quiera saber.

*Diagrama: **El mapa del capítulo.** Primero acotar y contar; después, según cuántas raíces hagan falta, el método; y al final, siempre, preguntar cuánto se le puede creer.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#05-diagrama-10))

## Ejercicios

**Ejercicio 5.1** ★☆☆. Con la tabla de Horner, calcula $p(3)$ y $p'(3)$ para $p(x)=x^4-5x^2+4$. Escribe el cociente de $p$ entre $x-3$.

**Pista.** No olvides los coeficientes nulos de $x^3$ y de $x$.

**Solución.** La fila $b$ es $1,3,4,12,40$ y la fila $d$ es $1,6,22,78$. Así $p(3)=40$, $p'(3)=78$ y $p(x)=(x-3)(x^3+3x^2+4x+12)+40$.

**Ejercicio 5.2** ★☆☆. Para $p(x)=x^3-7x+6$, da lo que dicen Descartes y las cotas de Cauchy, y compara con las raíces.

**Pista.** Escribe $p(-x)$ y recuerda que el término en $x^2$ es cero.

**Solución.** Signos de $p$: $+,-,+$, dos cambios: 2 o 0 raíces positivas. $p(-x)=-x^3+7x+6$ tiene un cambio: exactamente una negativa. $M=7$, así que $\lvert z\rvert\le8$; $M'=7/6$, así que $\lvert z\rvert\ge6/13$. Las raíces son $1$, $2$ y $-3$.

**Ejercicio 5.3** ★★☆

`numpy.roots([1, -4, 6, -4, 1])`, es decir, $(x-1)^4$, devolvió en una máquina $1{,}00021915$; $0{,}99999998\pm0{,}00021913\,i$; $0{,}99978088$. ¿Es un error de programación? Explica el tamaño del error.

**Pista.** ¿Qué multiplicidad tiene la raíz y cuánto vale $u^{1/4}$?

**Solución.** No. Con multiplicidad $4$, un cambio relativo $\epsilon$ de los coeficientes mueve la raíz del orden de $\epsilon^{1/4}$. Con $\epsilon\sim u\approx10^{-16}$, $u^{1/4}\approx10^{-4}$, que es el tamaño observado. Las cuatro raíces calculadas forman casi un cuadrado alrededor de $1$, como las raíces cuartas de un número pequeño.

**Ejercicio 5.4** ★★☆. Demuestra que si se aplica Horner otra vez, ahora a la fila $d$ (es decir, a $q$), se obtiene un número $e$ con $p''(x_0)=2e$.

**Pista.** Divide $q$ entre $x-x_0$ y deriva dos veces [(5.1)](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#eq:an05-division).

**Solución.** Sea $q(x)=(x-x_0)s(x)+q(x_0)$. Entonces $p(x)=(x-x_0)^2s(x)+(x-x_0)q(x_0)+b_0$. Al derivar dos veces y poner $x=x_0$ solo sobrevive $2s(x_0)$. El número $s(x_0)$ es lo que da Horner sobre los coeficientes de $s$, que son los de la segunda fila de sumas.

**Ejercicio 5.5** ★★☆. El polinomio $(x-1)(x-1000)=x^2-1001x+1000$ se deflacta por una raíz con error relativo $10^{-6}$. Calcula la raíz que queda si se quita primero $1000$ y si se quita primero $1$, y sus errores relativos.

**Pista.** El cociente es $x+b_1$ con $b_1=-1001+\hat r$.

**Solución.** Con $\hat r=1000{,}001$: la raíz restante es $1001-\hat r=0{,}999$, error relativo $10^{-3}$. Con $\hat r=1{,}000001$: la restante es $999{,}999999$, error relativo $10^{-9}$. El [Proposición 5.9](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html#an05-deflacion) predice lo mismo: $p(1000{,}001)\approx999\cdot10^{-3}$ y $\lvert p'(1)\rvert=999$.

**Ejercicio 5.6** ★★☆. Si $f$ es un polinomio de grado 2, ¿qué hace Muller desde tres puntos distintos cualesquiera? Justifícalo y compruébalo en el laboratorio con $x^2-2x+5$.

**Pista.** ¿Cuál es la parábola que interpola a una parábola?

**Solución.** Por unicidad de la interpolación ([cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)), $P=f$. Entonces las raíces de $P$ son las de $f$ y el primer paso da ya la raíz más cercana a $z_2$ (salvo redondeo). En el laboratorio, desde $0$; $0{,}5$; $1$, hay empate, porque las dos raíces distan lo mismo de $z_2=1$, y se llega a $1-2i$ en un paso; el segundo solo confirma que no cambia.

**Ejercicio 5.7** ★★★. Demuestra que toda raíz de $p$ cumple $\lvert z\rvert\le\max\big(1,\sum_{k<n}\lvert a_k/a_n\rvert\big)$ y da un polinomio donde esta cota sea mejor que la de Cauchy, y otro donde sea peor.

**Pista.** Si $\lvert z\rvert>1$, acota cada $\lvert z\rvert^k$ por $\lvert z\rvert^{n-1}$.

**Solución.** Si $\lvert z\rvert>1$, de $p(z)=0$ sale $\lvert z\rvert^n\le\sum_{k<n}\lvert a_k/a_n\rvert\,\lvert z\rvert^{k}\le\lvert z\rvert^{n-1}\sum_{k<n}\lvert a_k/a_n\rvert$. Se divide por $\lvert z\rvert^{n-1}$. Para $x^2-3$: la nueva da $3$ y Cauchy $4$. Para $x^3-x^2-x-1$: la nueva da $3$ y Cauchy $2$.

**Ejercicio 5.8** ★★★. Calcula a mano $\kappa_{19}$ para la raíz $20$ del polinomio de Wilkinson.

**Pista.** $p'(20)=\prod_{j=1}^{19}(20-j)$.

**Solución.** $p'(20)=19!$ y $a_{19}=-210$. Entonces $\kappa_{19}=\dfrac{210\cdot20^{19}}{20\cdot19!}=\dfrac{210\cdot20^{18}}{19!}\approx4{,}5\cdot10^8$, el valor citado en el texto. Es grande, pero unas setenta veces menor que el de la raíz $16$.

## Con la IA

### Prompt para la IA: Acotar y contar antes de calcular

```
Te doy un polinomio con coeficientes reales. Antes de calcular ninguna raíz, aplica la cota de Cauchy (por arriba y por abajo) y la regla de Descartes, y dime qué configuraciones de raíces reales y complejas son posibles. No uses ningún método numérico hasta que yo te lo pida. Después revisa conmigo cuál configuración se dio y por qué.
```

### Prompt para la IA: Buscar el punto débil de mi deflación

```
Voy a pegarte mi código para hallar todas las raíces de un polinomio con deflación. No lo reescribas. Propón tres polinomios de prueba donde pueda fallar (raíces de tamaños muy distintos, una raíz múltiple, raíces complejas), di qué esperas que ocurra en cada uno y explica por qué con la condición de la raíz. Yo lo ejecutaré y te diré los resultados.
```

## La idea clave

**Hallar raíces de un polinomio puede ser un problema mal condicionado: el mejor algoritmo no recupera cifras que los coeficientes ya perdieron.** Horner, la deflación ordenada, Muller y la matriz compañera son buenas herramientas; la condición $\kappa$ dice de antemano hasta dónde pueden llegar.

## Pruébate

### Pruébate

- **¿Cuántas multiplicaciones usa Horner para $p(x_0)$ en grado $n$, y qué se obtiene además al llevar la fila $d$?**
  Respuesta: $n$ multiplicaciones; la derivada $p'(x_0)$, con $n-1$ más.
- **Un polinomio tiene $V(p)=3$. ¿Cuántas raíces positivas puede tener?**
  Respuesta: Tres o una, contadas con multiplicidad. Nunca cero ni dos.
- **¿En qué orden conviene deflactar con la división de Horner, y qué se hace después con cada raíz?**
  Respuesta: De menor a mayor módulo; y se pule con Newton sobre el polinomio original.
- **¿Por qué Muller puede hallar raíces complejas desde puntos reales y la secante no?**
  Respuesta: Porque la parábola puede no cortar el eje y sus raíces son complejas; la recta siempre lo corta en un número real.
- **¿Qué son los valores propios de la matriz compañera de $p$?**
  Respuesta: Las raíces de $p$, con sus multiplicidades.
- **¿La raíz $16$ de Wilkinson es sensible porque está muy cerca de otra?**
  Respuesta: No: las raíces distan $1$. Es sensible porque en la base de las potencias $\sum\lvert a_k\rvert r^k$ es enorme frente a $\lvert r\,p'(r)\rvert$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el método de Laguerre y por qué se dice que converge desde casi cualquier punto si todas las raíces son reales?
2. ¿Cómo funciona el método de Aberth, que busca todas las raíces a la vez?
   Pista: «Aberth-Ehrlich».
3. ¿Qué es el «balanceo» de una matriz antes de calcular sus valores propios y por qué ayuda con la compañera?
4. ¿Cómo se construye la sucesión de Sturm y por qué contar sus cambios de signo cuenta raíces?
5. ¿Por qué en la base de Bernstein o de Chebyshev las raíces suelen ser menos sensibles que en la de las potencias?
6. ¿Qué es la desigualdad de Fujiwara para acotar raíces y cuánto mejora la de Cauchy en el polinomio de Wilkinson?

## Para saber más

### Para saber más

- [Wilkinson's polynomial](https://en.wikipedia.org/wiki/Wilkinson%27s_polynomial) · el ejemplo, su historia y su análisis de condicionamiento (en inglés).
- [Muller's method](https://en.wikipedia.org/wiki/Muller%27s_method) · la parábola, el paso y el orden de convergencia (en inglés).
- [Descartes' rule of signs](https://en.wikipedia.org/wiki/Descartes%27_rule_of_signs) · demostración y generalizaciones (en inglés).
- [numpy.roots](https://numpy.org/doc/stable/reference/generated/numpy.roots.html) · documentación de la función y de la matriz compañera que usa (en inglés).
- [Digital biquad filter](https://en.wikipedia.org/wiki/Digital_biquad_filter) · por qué los filtros de orden alto se arman con secciones de grado 2 (en inglés).
