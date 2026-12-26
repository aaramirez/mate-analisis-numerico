---
titulo: "Teoría de los errores"
curso: "Análisis numérico"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Teoría de los errores

*La computadora resuelve una ecuación de segundo grado y se equivoca en un 25 %, sin avisar. Este capítulo explica de dónde vienen los errores de un cálculo, cómo se miden y se propagan, por qué un problema delicado y un algoritmo malo son dos cosas distintas, y cómo se reescribe una fórmula para que no destruya sus propias cifras.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html.

El material de Matemática está en proceso de curado: puede tener errores.

Pide a una computadora, en la aritmética habitual de 16 cifras, las raíces de $x^2+10^8x+1=0$ con la fórmula que aprendiste en el colegio. Una raíz es enorme, cerca de $-10^8$, y la otra es minúscula. La raíz minúscula que devuelve es

$$
\hat x=-7{,}450580596923828\cdot10^{-9},
$$

cuando la verdadera es $x=-1{,}0000000000000001\cdot10^{-8}$. El error es del $25\,\%$. No hay mensaje de advertencia, el programa no falla y las dieciséis cifras de la respuesta parecen muy seguras. Solo ocurre que casi todas son falsas.

*Diagrama: **Qué le pasa a la raíz.** Junto a $10^8$ los números que la máquina puede guardar están separados $1{,}49\cdot10^{-8}$ entre sí. La raíz cuadrada de $b^2-4$ cae entre dos de ellos y se redondea; al restar $b$ solo queda ese redondeo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-diagrama-1))

La culpa no es de la computadora, que hizo lo que pudo con cada operación. Es de la **fórmula**, que resta dos números casi iguales. Otra fórmula, algebraicamente idéntica, da $-10^{-8}$ con todas sus cifras. Y este no es el único caso: en la última sección, una serie que converge para todo $x$ calculará una probabilidad y devolverá $-417{,}2$.

Para no dejarse engañar hay que saber tres cosas: de dónde sale el error, cuánto puede crecer y qué parte es culpa del problema y qué parte del método. Se supone que conoces el teorema de [Taylor](https://aaramirez.github.io/mate-calculo/07-taylor.html), el teorema del valor medio y el álgebra lineal básica. No hace falta saber programar: cada cálculo se explica paso a paso.

## Del modelo al número: error de modelo, de datos, de truncamiento y de redondeo

> **Imagínalo así.** Una receta para hornear un pan. La receta ya simplifica lo que pasa en el horno (**modelo**); la balanza y el termómetro miden con su propia imprecisión (**datos**); amasas diez minutos en lugar de hacerlo «hasta el punto exacto» (**truncamiento**: cortas un proceso infinito); y anotas los gramos sin decimales (**redondeo**). El pan sale distinto del ideal por las cuatro cosas a la vez.

Cuando un número sale de una máquina y se lo compara con la realidad, la diferencia se reparte en cuatro partes:

**Definición 1.1** (las cuatro fuentes de error)

- **Error de modelo** (*modeling error*): lo que separa la realidad de las ecuaciones que la describen. Por ejemplo, suponer que no hay aire.
- **Error de datos** (*data error*): lo que separa los datos usados de los verdaderos, por medir o por haber redondeado antes de empezar.
- **Error de truncamiento** (*truncation error*): el que se comete al reemplazar un proceso infinito o continuo (una serie, una integral, una derivada) por uno con un número finito de pasos.
- **Error de redondeo** (*round-off error*): el que aparece porque la máquina guarda los números con una cantidad limitada de cifras (aritmética de **punto flotante**, *floating point*; se estudia en el [cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)).

*Diagrama: **Del fenómeno al número.** Cada flecha agrega un error distinto. Los dos primeros no los arregla ningún algoritmo; los dos últimos son asunto del análisis numérico.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-diagrama-2))

La descomposición es una suma exacta. Si $R$ es el valor real, $M$ el que predice el modelo con los datos verdaderos, $M_d$ el del modelo con los datos medidos, $A$ el del método aplicado con aritmética exacta y $C$ el número calculado, entonces

$$
\begin{aligned}
C-R&=\underbrace{(M-R)}_{\text{modelo}}+\underbrace{(M_d-M)}_{\text{datos}}\\
&\quad+\underbrace{(A-M_d)}_{\text{truncamiento}}+\underbrace{(C-A)}_{\text{redondeo}},
\end{aligned}\tag{1.1}
$$

porque los términos intermedios se cancelan. Como cada sumando tiene signo, a veces se compensan entre sí, y un resultado bueno por casualidad no demuestra que el método sea bueno.

**Ejemplo 1.2** (cuánto cae un objeto en 3 segundos). Las cifras son inventadas para que las cuatro fuentes se vean. Con resistencia del aire (velocidad límite de $50$ m/s), en $3$ s el objeto cae $R=41{,}809212$ m. El modelo sin aire, $d=gt^2/2$ con $g=9{,}81$, da $M=44{,}145$ m: el error de modelo es $+2{,}336$ m. El cronómetro marcó $3{,}02$ s, y el error de datos es $+0{,}5906$ m. Un método de Euler de $n=100$ pasos, que supone la velocidad constante dentro de cada paso, añade $-0{,}4474$ m de truncamiento. Con seis cifras, el redondeo agrega apenas $0{,}0024$ m.

> **Laboratorio interactivo: Del modelo al número: elige un cálculo de ejemplo, mueve el paso y la precisión y mira una barra que separa el error total en error de modelo, de datos, de truncamiento y de redondeo**
>
> Cambia el número de pasos $n$ (más pasos es un paso $h$ más chico) y las cifras con que opera la máquina. Arriba, la barra repartida dice qué parte pesa cada fuente; abajo, el tamaño de cada una en escala logarítmica. Prueba pocas cifras y muchísimos pasos: ¿qué error crece cuando achicas el paso?
>

>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-lab-1

La moraleja del laboratorio: achicar el paso reduce el truncamiento, pero cada paso redondea y los redondeos se acumulan. A partir de cierto punto, **más pasos empeoran el resultado**. El mismo fenómeno vuelve en la [derivación numérica](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html), y allí se mide con un teorema.

> **En la práctica.** **Dónde vive cada idea.** Un parte del tiempo tiene error de modelo (las ecuaciones de la atmósfera simplifican), de datos (las estaciones no cubren todo), de truncamiento (la atmósfera se corta en celdas) y de redondeo. En aprendizaje automático, entrenar con números de 16 bits (`bfloat16`, `float16`) es decidir cuánto error de redondeo se tolera a cambio de velocidad.

### La leyenda de los dibujos del curso

Desde aquí, figuras y laboratorios usan siempre la misma convención, que los demás capítulos solo recuerdan. El color nunca va solo: lo acompaña una forma, un tipo de línea o un rótulo.

*Diagrama: **La leyenda del curso.** El valor exacto es grueso y continuo; la aproximación, a guiones; la cota, a puntos. Los errores se dibujan en **escala logarítmica** (*logarithmic scale*), con marcas $10^k$: cada marca es diez veces la anterior.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-diagrama-3))

## Error absoluto, error relativo y cifras significativas

Un error de un metro es enorme al medir una mesa e insignificante al medir la distancia entre dos ciudades. Por eso se mide de dos maneras.

**Definición 1.3** (error absoluto y error relativo). Sea $x$ el valor exacto y $\hat x$ una aproximación. El **error absoluto** (*absolute error*) es $\lvert\hat x-x\rvert$. Si $x\neq0$, el **error relativo** (*relative error*) es $\lvert\hat x-x\rvert/\lvert x\rvert$.

El absoluto tiene las unidades de $x$; el relativo no tiene unidades y dice qué fracción del valor está mal. Cuando $x=0$ el relativo no existe, y cerca de $0$ es grande aunque el absoluto sea diminuto. Observa que $\hat x=x(1+\delta)$ con $\lvert\delta\rvert$ igual al error relativo: esa forma, «el valor exacto multiplicado por uno más algo pequeño», es la que se usa en todo el curso.

**Exactitud no es precisión.** La **exactitud** (*accuracy*) dice cuán cerca está $\hat x$ de $x$; la **precisión** (*precision*) dice con cuántas cifras se escribe $\hat x$. La respuesta del inicio tenía 16 cifras de precisión y ni una correcta.

**Definición 1.4** (cifras correctas). En este curso, el **número de cifras correctas** de $\hat x$ es $-\log_{10}$ de su error relativo. Las **cifras significativas** (*significant figures*) de un número son sus dígitos a partir del primero distinto de cero: $0{,}0025$ tiene dos.

La regla escolar, «si redondeas a $s$ cifras, el error es como mucho media unidad de la última», se vuelve una cota relativa:

**Proposición 1.5** (redondear a s cifras). Sea $x\neq0$ y $\hat x$ su redondeo a $s$ cifras significativas. Entonces

$$
\frac{\lvert\hat x-x\rvert}{\lvert x\rvert}\le 5\cdot10^{-s}.
$$

**Demostración · [Proposición 1.5](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#an01-redondeo).** Escribe $x=m\cdot10^{e}$ con $1\le\lvert m\rvert<10$ y $e$ entero. Con $s$ cifras, la última posición guardada de $x$ vale $10^{e-s+1}$, y redondear al más cercano comete un error de a lo sumo la mitad: $\lvert\hat x-x\rvert\le\tfrac12\,10^{e-s+1}$. Como $\lvert x\rvert\ge10^{e}$,

$$
\frac{\lvert\hat x-x\rvert}{\lvert x\rvert}\le\frac{\tfrac12\,10^{e-s+1}}{10^{e}}=5\cdot10^{-s}.
$$

∎

**Ejemplo 1.6** (tres aproximaciones de π). $22/7$ tiene error relativo $4{,}0\cdot10^{-4}$ (unas $3{,}4$ cifras correctas); $3{,}14$, $5{,}1\cdot10^{-4}$ (unas $3{,}3$); $355/113$, $8{,}5\cdot10^{-8}$ (unas $7{,}1$). La fracción $22/7=3{,}142857\ldots$ se escribe con infinitas cifras de precisión y solo tres de exactitud.

*Diagrama: **Error relativo y cifras correctas.** En escala logarítmica, moverse una década a la izquierda es ganar una cifra.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-diagrama-4))

Las cifras correctas no son un número entero ni dicen qué dígitos coinciden: $0{,}999999$ y $1{,}000000$ no comparten ningún dígito y difieren en $10^{-6}$. Por eso se comparan errores, no dígitos.

## Propagación del error en sumas, productos y funciones: la fórmula con la derivada

Mides un largo y un tiempo y calculas algo con ellos. ¿Cuánto error del resultado viene de cada medida? La respuesta es la derivada: si $y=f(x)$, un cambio pequeño $\Delta x$ produce $\Delta y\approx f'(x)\,\Delta x$. La derivada es el **factor de amplificación**.

*Diagrama: **La derivada amplifica.** La banda de incertidumbre de la entrada, pasada por la curva, se vuelve una banda en la salida. La tangente (a guiones) la predice; la curva real se desvía un poco.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-diagrama-5))

**Teorema 1.7** (propagación de primer orden). Sea $f$ de clase $C^2$ en un entorno de la caja $Q=\prod_i[\hat x_i-\varepsilon_i,\;\hat x_i+\varepsilon_i]$, con $\hat x=(\hat x_1,\dots,\hat x_n)$ los valores medidos, y sea $x\in Q$ el valor verdadero. Si $M$ acota el valor absoluto de todas las derivadas segundas de $f$ en $Q$, entonces

$$
\lvert f(x)-f(\hat x)\rvert\le\sum_{i=1}^n\Bigl\lvert\frac{\partial f}{\partial x_i}(\hat x)\Bigr\rvert\varepsilon_i+\frac M2\Bigl(\sum_i\varepsilon_i\Bigr)^2.\tag{1.2}
$$

**Demostración · [Teorema 1.7](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#an01-propagacion).** *Idea:* se reduce a una variable recorriendo el segmento de $\hat x$ a $x$ y se usa Taylor con el resto de Lagrange.

Sea $d=x-\hat x$, con $\lvert d_i\rvert\le\varepsilon_i$, y $g(t)=f(\hat x+td)$ para $t\in[0,1]$. El segmento está en $Q$ porque $Q$ es convexa. Por Taylor hay un $\tau\in(0,1)$ con

$$
g(1)=g(0)+g'(0)+\tfrac12g''(\tau).
$$

Por la regla de la cadena, $g'(0)=\sum_i\partial_if(\hat x)\,d_i$ y $g''(\tau)=\sum_{i,j}\partial_{ij}f(\hat x+\tau d)\,d_id_j$. Entonces $f(x)-f(\hat x)=g'(0)+\tfrac12g''(\tau)$. Al tomar valor absoluto y usar la desigualdad triangular, $\lvert g'(0)\rvert\le\sum\lvert\partial_if(\hat x)\rvert\varepsilon_i$ y $\lvert g''(\tau)\rvert\le M\sum_{i,j}\varepsilon_i\varepsilon_j=M(\sum_i\varepsilon_i)^2$.

∎

En la práctica se usa solo la suma del primer término, la **cota de primer orden** (*first-order bound*). No es exacta: se desprecia un resto del tamaño de $\varepsilon^2$. Para las cuatro operaciones sí hay fórmulas exactas:

**Proposición 1.8** (sumas, productos y cocientes). Sean $\hat x=x(1+\delta_x)$, $\hat y=y(1+\delta_y)$ con $\lvert\delta_x\rvert\le\epsilon_x$, $\lvert\delta_y\rvert\le\epsilon_y$ y $x,y\neq0$.

1. **Suma y resta:** $\lvert(\hat x\pm\hat y)-(x\pm y)\rvert\le\lvert x\rvert\epsilon_x+\lvert y\rvert\epsilon_y$. Si $x\pm y\neq0$, el error relativo es a lo sumo $\dfrac{\lvert x\rvert\epsilon_x+\lvert y\rvert\epsilon_y}{\lvert x\pm y\rvert}$.
2. **Suma de dos números del mismo signo:** el error relativo de $x+y$ es a lo sumo $\max(\epsilon_x,\epsilon_y)$.
3. **Producto:** el error relativo de $xy$ es a lo sumo $\epsilon_x+\epsilon_y+\epsilon_x\epsilon_y$.
4. **Cociente:** si $\epsilon_y<1$, el error relativo de $x/y$ es a lo sumo $(\epsilon_x+\epsilon_y)/(1-\epsilon_y)$.

**Demostración · [Proposición 1.8](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#an01-operaciones)**

1. $(\hat x\pm\hat y)-(x\pm y)=x\delta_x\pm y\delta_y$, y se aplica la desigualdad triangular. 2. Si $x$ e $y$ tienen el mismo signo, $\lvert x+y\rvert=\lvert x\rvert+\lvert y\rvert$, así que la cota de 1 es un promedio de $\epsilon_x$ y $\epsilon_y$ con pesos positivos, que no supera al mayor. 3. $\hat x\hat y=xy(1+\delta_x)(1+\delta_y)$, y $(1+\delta_x)(1+\delta_y)-1=\delta_x+\delta_y+\delta_x\delta_y$. 4. $\hat x/\hat y=\dfrac xy\cdot\dfrac{1+\delta_x}{1+\delta_y}$, y $\dfrac{1+\delta_x}{1+\delta_y}-1=\dfrac{\delta_x-\delta_y}{1+\delta_y}$, con numerador $\le\epsilon_x+\epsilon_y$ y denominador $\ge1-\epsilon_y$.

∎

La regla para recordar: **en sumas y restas se suman errores absolutos; en productos y cocientes, errores relativos** (a primer orden). El punto 1 esconde el peligro: si $x-y$ es pequeño, el denominador es pequeño y el error relativo se dispara. Ese es el tema de la quinta sección.

**Ejemplo 1.9** (la gravedad con un péndulo). Un péndulo de largo $L$ y período $T$ da $g=4\pi^2L/T^2$. Se mide $L=0{,}994\pm0{,}001$ m y $T=2{,}00\pm0{,}01$ s. El valor es $g=9{,}8104$ m/s². Las derivadas parciales son $\partial g/\partial L=4\pi^2/T^2=9{,}870$ y $\partial g/\partial T=-8\pi^2L/T^3=-9{,}810$, así que la cota de primer orden es $9{,}870\cdot0{,}001+9{,}810\cdot0{,}01=0{,}1080$. En relativo, $0{,}001/0{,}994+2\cdot0{,}01/2=0{,}0110$: el tiempo, que entra al cuadrado, pesa diez veces más que el largo. Recorriendo toda la caja, la desviación real máxima es $0{,}1088$, apenas mayor que la cota de primer orden: esa diferencia es el término que se despreció.

Con esto, el resultado se escribe $g=9{,}8\pm0{,}1$ m/s². Publicar $9{,}810386774682822$ sería mentir con decimales.

> **Laboratorio interactivo: Calculadora de propagación: elige f(x, y), los valores medidos y sus errores, y mira los pasos con las derivadas parciales hasta la cota del error del resultado**
>
> Elige $f$ en el menú (arranca con el péndulo), cambia los valores y errores y sigue los cinco pasos. El último compara la cota con la mayor desviación real dentro de los márgenes. Multiplica los errores por un factor grande y mira cómo la cota de primer orden deja de ser fiable. Prueba $x-y$ con dos valores muy parecidos.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-lab-2

## Condicionamiento de un problema y estabilidad de un algoritmo: dos cosas distintas

El error de un resultado tiene dos culpables muy diferentes. El primero es el **problema**: algunas preguntas son delicadas por sí mismas, y cambiar un poco el dato cambia mucho la respuesta. El segundo es el **algoritmo**: un procedimiento puede añadir errores que la pregunta no pedía.

> **Imagínalo así.** Mira una brújula cerca del polo magnético: la aguja responde con giros enormes a un movimiento de centímetros. Es el problema, y ninguna brújula mejor lo cura. En cambio, una regla mal calibrada da resultados malos en un problema fácil: es el instrumento.

**Definición 1.10** (número de condición). El **número de condición** (*condition number*) relativo de $f$ en $x$ (con $x\neq0$, $f(x)\neq0$) es el factor máximo por el que se amplifica un error relativo pequeño del dato:

$$
\kappa_f(x)=\lim_{\delta\to0}\ \sup_{0<\lvert h\rvert\le\delta\lvert x\rvert}
\frac{\lvert f(x+h)-f(x)\rvert/\lvert f(x)\rvert}{\lvert h\rvert/\lvert x\rvert}.
$$

Un problema con $\kappa$ moderado está **bien condicionado** (*well-conditioned*); con $\kappa$ grande, **mal condicionado** (*ill-conditioned*).

**Teorema 1.11** (condición de una función derivable). Si $f$ es derivable en $x$, con $x\neq0$ y $f(x)\neq0$, entonces

$$
\kappa_f(x)=\Bigl\lvert\frac{x\,f'(x)}{f(x)}\Bigr\rvert.\tag{1.3}
$$

**Demostración · [Teorema 1.11](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#an01-kappa).** El cociente de la definición es $\dfrac{\lvert x\rvert}{\lvert f(x)\rvert}\cdot\dfrac{\lvert f(x+h)-f(x)\rvert}{\lvert h\rvert}$. Por la definición de derivada, el segundo factor tiende a $\lvert f'(x)\rvert$ cuando $h\to0$; entonces, para todo $\eta>0$ existe $\delta$ tal que, si $0<\lvert h\rvert\le\delta\lvert x\rvert$, ese factor está entre $\lvert f'(x)\rvert-\eta$ y $\lvert f'(x)\rvert+\eta$. El supremo queda en el mismo intervalo, y al hacer $\eta\to0$ resulta $\lvert x f'(x)/f(x)\rvert$.

∎

| Problema | $\kappa$ | Lectura |
|---|---|---|
| $\sqrt x$, cualquier $x>0$ | $0{,}5$ | el error relativo se divide a la mitad |
| $\ln x$ en $x=1{,}01$ | $100{,}5$ | se pierden unas 2 cifras |
| $\tan x$ en $x=1{,}57$ | $1971{,}6$ | se pierden unas 3 cifras |
| $\Phi(x)$ en $x=-1$ | $1{,}525$ | bien condicionado |
| $\Phi(x)$ en $x=-5$ | $25{,}93$ | la cola es más sensible |

Aquí $\Phi$ es la función de distribución normal, el ejemplo que recorre el curso. Con $\kappa=10^k$ se pierden unas $k$ cifras **aunque el algoritmo sea perfecto**: el dato ya traía un error, y ningún procedimiento lo quita.

> **Laboratorio interactivo: El número de condición de una función: arrastra x y mira cuánto se amplifica un error relativo pequeño en f(x)**
>
> Elige una función, arrastra el punto sobre la curva (o usa los controles) y compara la predicción $\kappa\times$ error con lo que cambia de verdad. Arranca con $\ln x$ en $1{,}01$. Busca dónde $\kappa$ se hace enorme: en $\ln x$, en $x-1$, en $\tan x$ y en $\operatorname{sen}x$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-lab-3

La condición es del **problema**. La estabilidad es del **algoritmo**:

**Definición 1.12** (estabilidad hacia atrás). Un algoritmo que calcula $\hat y$ como aproximación de $f(x)$ es **estable hacia atrás** (*backward stable*) si $\hat y=f(\hat x)$ exactamente para algún dato $\hat x$ cercano a $x$: con error relativo del orden de la unidad de redondeo $u=2^{-53}\approx1{,}1\cdot10^{-16}$ (la unidad de redondeo, [cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)). La distancia relativa $\lvert\hat x-x\rvert/\lvert x\rvert$ más pequeña posible es el **error hacia atrás** (*backward error*).

Un algoritmo estable responde exactamente una pregunta casi igual a la que hiciste. La idea se popularizó con los trabajos de James H. Wilkinson sobre álgebra lineal. Las dos cualidades se combinan así:

*Diagrama: **Dos preguntas distintas.** ¿El problema es sensible? ¿El algoritmo es cuidadoso? Las cuatro combinaciones ocurren.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-diagrama-6))

La raíz del inicio cae en la casilla de «error evitable». Su raíz $r$ cambia con $b$ según $r'(b)=-r/(2r+b)$ (derivando $r^2+br+1=0$), y por el [Teorema 1.11](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#an01-kappa) la condición respecto de $b$ es $\lvert b/(2r+b)\rvert\approx1$: el problema es **perfectamente bien condicionado**. Todo el error del $25\,\%$ es del algoritmo.

## La cancelación catastrófica: la fórmula cuadrática y cómo reescribirla

La **cancelación catastrófica** (*catastrophic cancellation*) es la pérdida de cifras al restar dos números próximos que ya traían error. Con $x=1{,}23456$ e $y=1{,}23411$, ambos con seis cifras buenas, $x-y=0{,}00045$ tiene apenas una o dos: las cifras comunes desaparecen y lo que queda es, sobre todo, error.

Un matiz importante: **la resta no crea el error**. Restar dos números de máquina muy próximos es exacto (lema de Sterbenz, que se demuestra en el [cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)). Lo que hace es destapar el que ya traían los operandos, amplificado por la [Proposición 1.8](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#an01-operaciones) con un denominador pequeño.

En la cuadrática, con $a=c=1$ y $b=10^8$, $D=b^2-4=10^{16}-4$ y $\sqrt D=10^8-2\cdot10^{-8}-\ldots$ La máquina guarda el número más cercano, $10^8-1{,}49\cdot10^{-8}$, un error relativo de apenas $5\cdot10^{-17}$, excelente. Pero $-b+\sqrt D$ elimina las 16 cifras comunes y solo deja ese redondeo: $-1{,}49\cdot10^{-8}$ en lugar de $-2\cdot10^{-8}$.

La cura es algebra elemental: multiplicar por el conjugado.

**Proposición 1.13** (la fórmula reescrita). Sea $ax^2+bx+c=0$ con $a\neq0$, $b>0$ y $D=b^2-4ac\ge0$. Las dos raíces son

$$
q=-\frac{b+\sqrt D}{2},\qquad x_1=\frac qa,\qquad x_2=\frac cq .\tag{1.4}
$$

En particular, $x_2=\dfrac{2c}{-b-\sqrt D}$ es igual a $\dfrac{-b+\sqrt D}{2a}$, y el denominador $b+\sqrt D$ es una suma de dos números no negativos.

**Demostración · [Proposición 1.13](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#an01-cuadratica).** Como $b>0$, $q<0$, y $x_1=(-b-\sqrt D)/(2a)$ es una de las raíces de la fórmula clásica. Para la otra, por las relaciones entre raíces y coeficientes (Viète) $x_1x_2=c/a$, así que $x_2=c/(a x_1)=c/q$. Comprobación directa:

$$
\begin{aligned}
\frac{-b+\sqrt D}{2a}&=\frac{(-b+\sqrt D)(-b-\sqrt D)}{2a(-b-\sqrt D)}\\
&=\frac{b^2-D}{2a(-b-\sqrt D)}=\frac{2c}{-b-\sqrt D}.
\end{aligned}
$$

Por el punto 2 de la [Proposición 1.8](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#an01-operaciones), sumar $b$ y $\sqrt D$, del mismo signo, no amplifica sus errores relativos; dividir tampoco (punto 4). Ninguna operación de [(1.4)](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#eq:an01-q) resta números próximos después de calcular $D$.

∎

Si $b<0$ se cambia el signo: $q=-(b+\operatorname{signo}(b)\sqrt D)/2$, con $\operatorname{signo}(b)=1$ si $b\ge0$ y $-1$ si $b<0$.

*Diagrama: **Las raíces sin cancelación.** El signo se elige para que la suma nunca reste.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-diagrama-7))

> **Laboratorio interactivo: La fórmula cuadrática: mueve b frente a a·c y mira cómo la fórmula de siempre pierde cifras mientras la reescrita no**
>
> Mueve el exponente $\beta$ de $b=10^\beta$ y cambia $a$ y $c$. La curva naranja es la fórmula del colegio; la verde, la reescrita. La referencia se calcula en doble-doble (dos números de máquina para guardar 32 cifras). ¿Cuántas cifras pierde cada vez que multiplicas $b$ por 10?
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-lab-4

Con $a=c=1$, los errores relativos de la raíz chica son:

| $b$ | de siempre | reescrita |
|---|---|---|
| $10^4$ | $1{,}1\cdot10^{-9}$ | $5{,}7\cdot10^{-17}$ |
| $10^6$ | $7{,}6\cdot10^{-6}$ | $8{,}9\cdot10^{-17}$ |
| $10^8$ | $0{,}255$ | $7{,}9\cdot10^{-17}$ |

Queda una cancelación que [(1.4)](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#eq:an01-q) no arregla: si $b^2\approx4ac$, el discriminante mismo pierde cifras. Allí las raíces casi coinciden y el problema **sí** está mal condicionado. Además, $b^2$ puede desbordar (*overflow*) aunque las raíces sean moderadas ([cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)).

Otras reescrituras del mismo estilo:

| Expresión con problema | Cuándo | Reescritura |
|---|---|---|
| $\sqrt{x+1}-\sqrt x$ | $x$ grande | $1/(\sqrt{x+1}+\sqrt x)$ |
| $1-\cos x$ | $x$ pequeño | $2\operatorname{sen}^2(x/2)$ |
| $e^x-1$ | $x$ pequeño | `expm1(x)` |
| $\ln(1+x)$ | $x$ pequeño | `log1p(x)` |

En doble precisión (*double precision*), $1-\cos(10^{-8})$ da $0$ y $2\operatorname{sen}^2(5\cdot10^{-9})$ da $5\cdot10^{-17}$, que es lo correcto. Las funciones `expm1` y `log1p` existen en casi todos los lenguajes justo por esto.

## Métodos para estimar errores: cotas a priori, a posteriori y el error hacia atrás

Saber que hay error no basta: hay que ponerle número sin conocer la respuesta. Hay tres maneras.

**Cota a priori** (*a priori bound*): se calcula **antes** de resolver, a partir del problema y del método. Por ejemplo, con la serie de $e^x$ en $x=1$, el resto de Taylor da $\lvert e-S_n\rvert\le3/(n+1)!$. Para garantizar $10^{-6}$ basta llegar hasta $n=9$, sin haber sumado nada ($3/10!=8{,}3\cdot10^{-7}$). Es segura, pero a menudo pesimista: el error real con $n=9$ es $3{,}0\cdot10^{-7}$.

**Cota a posteriori** (*a posteriori bound*): se calcula **después**, mirando el resultado. La más útil para ecuaciones usa el **residuo** (*residual*) $f(\hat x)$, que dice cuánto falta para que $\hat x$ cumpla la ecuación:

**Proposición 1.14** (cota del error con el residuo). Sea $f$ derivable en un intervalo $I$ que contiene a una raíz $x^*$ y a $\hat x$, con $\lvert f'\rvert\ge m>0$ en $I$. Entonces

$$
\lvert\hat x-x^*\rvert\le\frac{\lvert f(\hat x)\rvert}{m}.\tag{1.5}
$$

**Demostración · [Proposición 1.14](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#an01-residuo).** Por el teorema del valor medio, $f(\hat x)-f(x^*)=f'(\xi)(\hat x-x^*)$ para algún $\xi$ entre ambos, y $f(x^*)=0$. Entonces $\lvert f(\hat x)\rvert=\lvert f'(\xi)\rvert\,\lvert\hat x-x^*\rvert\ge m\,\lvert\hat x-x^*\rvert$.

∎

Ojo: un residuo pequeño **no** basta si $m$ es pequeño (una raíz casi doble). Ese es el mismo aviso que dará la matriz de Hilbert en el [cap. 13](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html).

**Error hacia atrás**: en vez de preguntar cuánto erró la respuesta, se pregunta **qué problema resolvió exactamente**. Para la raíz falsa $\hat x=-7{,}45\cdot10^{-9}$, existe un $c'$ tal que $\hat x$ es raíz exacta de $x^2+10^8x+c'$: es $c'=-(\hat x^2+10^8\hat x)=0{,}745\ldots$ Le pediste $c=1$ y contestó $c=0{,}745$: un error hacia atrás del $25\,\%$, escandaloso para un algoritmo estable, que debería dar algo cercano a $10^{-16}$. Este diagnóstico no necesita conocer la raíz verdadera.

El error hacia atrás y la condición se combinan en la desigualdad central del capítulo:

**Teorema 1.15** (adelante ≲ condición × atrás). Sea $f$ de clase $C^2$ cerca de $x$, con $x\neq0$ y $f(x)\neq0$, y sea $\hat y=f(\hat x)$ con $\hat x=x(1+\eta)$. Entonces

$$
\frac{\lvert\hat y-f(x)\rvert}{\lvert f(x)\rvert}=\kappa_f(x)\,\lvert\eta\rvert+O(\eta^2).\tag{1.6}
$$

**Demostración · [Teorema 1.15](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#an01-adelante).** Por Taylor, $f(x+x\eta)=f(x)+f'(x)\,x\eta+\tfrac12f''(\xi)\,x^2\eta^2$ con $\xi$ entre $x$ y $\hat x$. Restando $f(x)$ y dividiendo por $f(x)$:

$$
\frac{\hat y-f(x)}{f(x)}=\frac{x f'(x)}{f(x)}\,\eta+\frac{x^2f''(\xi)}{2f(x)}\,\eta^2.
$$

Como $f''$ está acotada cerca de $x$, el último término es $O(\eta^2)$, y el primero tiene valor absoluto $\kappa_f(x)\lvert\eta\rvert$ por el [Teorema 1.11](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#an01-kappa).

∎

El **error hacia adelante** (*forward error*) es el de la respuesta. Se lee así: *error adelante ≲ condición × error hacia atrás*. Un algoritmo estable controla el segundo factor; el primero es del problema.

**Ejemplo 1.16** (√2 ≈ 1,4). Con $x=2$ e $\hat y=1{,}4$, el dato que da exactamente $1{,}4$ es $\hat x=1{,}96$. El error hacia atrás es $0{,}04/2=0{,}02$; el error hacia adelante es $\lvert1{,}4-\sqrt2\rvert/\sqrt2=0{,}01005$. El cociente es $0{,}5025$, muy cerca de $\kappa=\tfrac12$.

*Diagrama: **Las dos distancias.** El algoritmo (a guiones) lleva $x$ a $\hat y$; el dato $\hat x$ es el que la función exacta habría llevado allí.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-diagrama-8))

> **Laboratorio interactivo: Error hacia adelante y hacia atrás: mueve el resultado calculado y mira en la recta qué dato exacto lo produce y a qué distancia queda del dato original**
>
> Arrastra el punto $\hat y$ de la recta de abajo (o usa el deslizador): arriba aparece el dato $\hat x$ que lo produce. Compara los dos errores con $\kappa$. Elige «raíz chica de la cuadrática»: ahí el resultado de la máquina corresponde a una ecuación con otro término independiente.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-lab-5

## El hilo del curso: evaluar Φ(x) con la serie de Taylor y mirar dónde falla

**Observación 1.17** (El hilo). La **función de distribución normal** (*normal cumulative distribution function*) es $\Phi(x)=\frac1{\sqrt{2\pi}}\int_{-\infty}^xe^{-t^2/2}\,dt$, con densidad $\varphi(x)=\frac1{\sqrt{2\pi}}e^{-x^2/2}$ (ver [Probabilidad](https://aaramirez.github.io/mate-probabilidad/09-modelos-continuos.html)). No tiene fórmula con funciones elementales. En este capítulo se calcula con series; después se invertirá, se tabulará, se interpolará, se aproximará y se integrará.

Integrando término a término la serie de $e^{-t^2/2}$ desde $0$ (la [convergencia es uniforme](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html) en cada intervalo acotado) y sumando $\Phi(0)=\tfrac12$:

$$
\Phi(x)=\frac12+\varphi(0)\sum_{n=0}^{\infty}\frac{(-1)^n\,x^{2n+1}}{2^n\,n!\,(2n+1)}.\tag{1.7}
$$

Converge para **todo** $x$ real. Como es alternante, cuando los términos decrecen el error de cortar es menor que el primer término omitido ([criterio de Leibniz](https://aaramirez.github.io/mate-sucesiones-y-series/05-criterios-de-convergencia.html)). Para calcularla no hace falta factorial: cada término sale del anterior, $t_{n+1}=-t_n\,x^2/(2n+2)$, y se suma $t_n/(2n+1)$ hasta que la suma no cambia. En [doble precisión](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html):

| $x$ | término mayor | suma | error |
|---|---|---|---|
| 1 | $0{,}40$ | $0{,}84134$ | $9\cdot10^{-17}$ |
| 5 | $2{,}5\cdot10^{3}$ | $0{,}99999971$ | $3\cdot10^{-13}$ |
| 8 | $2{,}8\cdot10^{11}$ | $1{,}000029$ | $3\cdot10^{-5}$ |
| 10 | $1{,}2\cdot10^{19}$ | $-417{,}2$ | $4\cdot10^{2}$ |

Hicieron falta $14$, $58$, $114$ y $158$ términos. En $x=8$ la «probabilidad» es mayor que 1; en $x=10$ es negativa. La serie es correcta y la cota de truncamiento es diminuta: lo que falla es el redondeo.

*Diagrama: **La joroba de los términos.** Para $x$ grande los términos crecen mucho antes de decrecer. Como la suma final es menor que 1, los gigantes deben cancelarse unos con otros.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-diagrama-9))

Cada término se calcula con un error relativo del orden de $u\approx10^{-16}$, es decir, un error **absoluto** de $u$ por su tamaño. Con un término de $2{,}8\cdot10^{11}$ quedan errores de unos $3\cdot10^{-5}$: justo el error de la tabla. Es la cancelación de la sección anterior, ahora repartida entre cientos de sumandos. El problema, en cambio, está bien condicionado: en $x=8$, $\kappa=x\varphi/\Phi$ es de apenas $4\cdot10^{-14}$. La culpa, otra vez, es del algoritmo.

Entonces se cambia de serie, por una sin restas:

**Proposición 1.18** (la serie de términos positivos). Para todo $x$ real,

$$
\Phi(x)=\frac12+\varphi(x)\sum_{n=0}^{\infty}\frac{x^{2n+1}}{1\cdot3\cdot5\cdots(2n+1)}.\tag{1.8}
$$

**Demostración · [Proposición 1.18](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#an01-positiva).** *Idea:* los dos lados resuelven la misma ecuación diferencial con el mismo valor inicial.

Sea $S(x)$ la suma. El cociente de términos consecutivos es $x^2/(2n+3)\to0$, así que converge para todo $x$ y se puede derivar término a término: $S'(x)=1+\sum_{n\ge1}x^{2n}/(1\cdot3\cdots(2n-1))=1+x\,S(x)$. Sea ahora $G(x)=(\Phi(x)-\tfrac12)/\varphi(x)$. Como $\Phi'=\varphi$ y $\varphi'=-x\varphi$,

$$
G'(x)=\frac{\varphi}{\varphi}-\frac{(\Phi-\tfrac12)\,\varphi'}{\varphi^2}=1+x\,G(x).
$$

Entonces $W=G-S$ cumple $W'=xW$ con $W(0)=0$. La derivada de $W(x)e^{-x^2/2}$ es cero, así que esa función es constante e igual a $0$: $W\equiv0$.

∎

Para $x>0$ todos los sumandos son positivos: por el punto 2 de la [Proposición 1.8](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#an01-operaciones) no se amplifican errores al sumar. En $x=10$ la suma es enorme, pero la multiplica una $\varphi$ diminuta. El error se mantiene cerca de $u$.

*Diagrama: **Dos algoritmos, un problema.** La serie alternante pierde cifras exponencialmente; la positiva no.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#01-diagrama-10))

Queda una lección. $\Phi(10)$ se redondea a $1$, correcto en doble precisión, pero si lo que te interesa es la **cola** $1-\Phi(10)=7{,}6\cdot10^{-24}$, la resta da $0$: cancelación de nuevo. Hay que calcular la cola directamente, $1-\Phi(x)=\Phi(-x)$, con una función pensada para eso (`scipy.special.ndtr(-x)`).

### Práctica (en la terminal): Evaluar Φ(x) con la serie de Taylor y compararla con SciPy

Vas a crear la carpeta de prácticas del curso, `numerico`, con su entorno virtual. Todas las prácticas la usan. Necesitas Python 3.10 o más reciente.

```
# Windows
mkdir $HOME\numerico
cd $HOME\numerico
python -m venv .venv
.venv\Scripts\activate
pip install numpy scipy matplotlib sympy

# macOS y Linux
mkdir -p ~/numerico
cd ~/numerico
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy matplotlib sympy
```

1. Guarda este programa como `serie_phi.py` dentro de la carpeta.

```
import sys
import numpy as np
from scipy.special import ndtr
import matplotlib.pyplot as plt

sys.stdout.reconfigure(encoding="utf-8")

def phi(x):
    return np.exp(-x * x / 2) / np.sqrt(2 * np.pi)

def serie_alternante(x):
    suma, termino, n, mayor = 0.0, x, 0, 0.0
    while True:
        a = termino / (2 * n + 1)
        nueva = suma + a
        mayor = max(mayor, abs(a) * phi(0))
        if nueva == suma:
            return 0.5 + phi(0) * suma, n, mayor
        suma, n = nueva, n + 1
        termino *= -x * x / (2 * n)

def serie_positiva(x):
    suma, termino, n = 0.0, x, 0
    while suma + termino != suma:
        suma += termino
        n += 1
        termino *= x * x / (2 * n + 1)
    return 0.5 + phi(x) * suma, n

print(" x   método      términos  mayor      resultado             error")
for x in [1.0, 5.0, 10.0]:
    v, n, m = serie_alternante(x)
    print(f"{x:2.0f}   alternante  {n:8d}  {m:8.1e}  {v:<20.15g}  {abs(v - ndtr(x)):.1e}")
    w, k = serie_positiva(x)
    print(f"{x:2.0f}   positiva    {k:8d}  {'':8}  {w:<20.15g}  {abs(w - ndtr(x)):.1e}")

print("\nCola derecha 1 - Φ(x):")
for x in [5.0, 10.0]:
    print(f"x = {x:2.0f}   1 - serie positiva = {1 - serie_positiva(x)[0]:.6e}   ndtr(-x) = {ndtr(-x):.6e}")

xs = np.linspace(1, 10, 181)
for f, nombre, estilo in [(serie_alternante, "alternante", "--"), (serie_positiva, "positiva", "-")]:
    plt.semilogy(xs, [max(abs(f(x)[0] - ndtr(x)), 1e-17) for x in xs], estilo, label=nombre)
plt.xlabel("x")
plt.ylabel("error")
plt.legend()
plt.savefig("serie_phi.png", dpi=120)
plt.show()
```

2. Ejecútalo con el entorno activado.

```
python serie_phi.py
```

En esta máquina imprimió lo siguiente y guardó `serie_phi.png` (las últimas cifras de los errores pueden cambiar con la versión de las bibliotecas):

```
 x   método      términos  mayor      resultado             error
 1   alternante        14   4.0e-01  0.841344746068543     1.1e-16
 1   positiva          15            0.841344746068543     1.1e-16
 5   alternante        58   2.5e+03  0.999999713348116     3.1e-13
 5   positiva          52            0.999999713348428     2.2e-16
10   alternante       158   1.2e+19  -417.203948032789     4.2e+02
10   positiva         118            1                     0.0e+00

Cola derecha 1 - Φ(x):
x =  5   1 - serie positiva = 2.866516e-07   ndtr(-x) = 2.866516e-07
x = 10   1 - serie positiva = 0.000000e+00   ndtr(-x) = 7.619853e-24
```

3. Agrega $x=8$ a la primera lista y vuelve a ejecutar.

**Qué observar:** para $x=1$ las dos series coinciden con SciPy hasta la última cifra. Para $x=5$ la alternante ya pierde unas tres cifras en $\Phi$, y eso es mucho más grave en $1-\Phi$. Para $x=10$ los términos, de tamaño $10^{19}$, se cancelan entre sí y no queda ninguna cifra: sale $-417$. La serie positiva no falla, pero la cola $1-\Phi(10)$ solo sale bien con `ndtr(-x)`.

## Ejercicios

**Ejercicio 1.1** ★☆☆. Da el error absoluto, el relativo y las cifras correctas de: (a) $\hat x=2{,}718$ para $e=2{,}718281828\ldots$; (b) $\hat x=1001$ para $x=1000$; (c) $\hat x=0{,}0011$ para $x=0{,}001$.

**Pista.** Divide por el valor exacto y toma $-\log_{10}$.

**Solución.** (a) absoluto $2{,}8\cdot10^{-4}$, relativo $1{,}0\cdot10^{-4}$, unas $4{,}0$ cifras. (b) $1$ y $10^{-3}$: $3$ cifras. (c) $10^{-4}$ y $0{,}1$: $1$ cifra. El menor error absoluto es el peor en relativo.

**Ejercicio 1.2** ★☆☆. Calcula $\kappa$ para $f(x)=x^p$, para $f(x)=e^x$ y para $f(x)=\ln x$. ¿Cuál está siempre bien condicionada y cuál se degrada cerca de un punto?

**Pista.** Usa [(1.3)](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#eq:an01-kappa).

**Solución.** $\kappa_{x^p}=\lvert p\rvert$: constante. $\kappa_{e^x}=\lvert x\rvert$: empeora con $\lvert x\rvert$ grande. $\kappa_{\ln x}=1/\lvert\ln x\rvert$: enorme cerca de $x=1$, donde $\ln x\approx0$.

**Ejercicio 1.3** ★★☆. Un cilindro tiene radio $r=5{,}0\pm0{,}05$ cm y altura $h=10{,}0\pm0{,}1$ cm. Estima el volumen $V=\pi r^2h$ con su cota de primer orden y escríbelo con las cifras que se sostienen.

**Pista.** En un producto se suman errores relativos, y $r$ cuenta dos veces.

**Solución.** $V=250\pi=785{,}4$ cm³. Error relativo $\le2\cdot0{,}01+0{,}01=0{,}03$, o sea $23{,}6$ cm³. Se escribe $V=785\pm24$ cm³, o $(7{,}9\pm0{,}2)\cdot10^2$ cm³.

**Ejercicio 1.4** ★★☆. Un programa calcula `sqrt(1e8+1) - sqrt(1e8)` y muestra `5.000000055588316e-05`. La forma $1/(\sqrt{x+1}+\sqrt x)$ da `4.9999999875e-05`. ¿Cuántas cifras correctas tiene la primera salida y por qué?

**Pista.** Toma la segunda como valor de referencia y recuerda que $\sqrt{10^8}=10^4$ es exacto.

**Solución.** El error relativo es $(5{,}000000056-4{,}999999988)/5{,}0\approx1{,}4\cdot10^{-8}$: unas $7{,}9$ cifras. Se restan dos números cercanos a $10^4$ que coinciden en unas $8$ cifras; el redondeo de $\sqrt{10^8+1}$, del orden de $10^4u\approx10^{-12}$, se vuelve importante frente a la diferencia $5\cdot10^{-5}$.

**Ejercicio 1.5** ★★☆. Un solucionador devuelve $\hat x=1{,}4142$ como raíz de $x^2-2=0$. Da su error hacia atrás respecto del término independiente y una cota a posteriori del error con [(1.5)](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#eq:an01-residuo) en $I=[1{,}4;\;1{,}5]$.

**Pista.** El residuo es $\hat x^2-2$, y $f'(x)=2x\ge2{,}8$ en $I$.

**Solución.** $\hat x^2=1{,}99996164$, así que $\hat x$ es raíz exacta de $x^2-1{,}99996164$: error hacia atrás relativo $1{,}9\cdot10^{-5}$. La cota es $\lvert f(\hat x)\rvert/m=3{,}84\cdot10^{-5}/2{,}8=1{,}37\cdot10^{-5}$; el error real es $1{,}36\cdot10^{-5}$.

**Ejercicio 1.6** ★★☆. Demuestra que si $f$ es derivable en $x$ y $g$ lo es en $f(x)$, con $x$, $f(x)$ y $g(f(x))$ no nulos, entonces $\kappa_{g\circ f}(x)=\kappa_g(f(x))\,\kappa_f(x)$. ¿Qué dice sobre componer un paso mal condicionado con uno bien condicionado?

**Pista.** Regla de la cadena en [(1.3)](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#eq:an01-kappa).

**Solución.** $\kappa_{g\circ f}=\Bigl\lvert\dfrac{x\,g'(f(x))\,f'(x)}{g(f(x))}\Bigr\rvert=\Bigl\lvert\dfrac{f(x)\,g'(f(x))}{g(f(x))}\Bigr\rvert\cdot\Bigl\lvert\dfrac{x\,f'(x)}{f(x)}\Bigr\rvert$. Las condiciones se multiplican. Si un algoritmo introduce un paso intermedio con $\kappa$ mucho mayor que el del problema total, ese paso amplifica su redondeo y el algoritmo es inestable aunque la pregunta fuera fácil.

**Ejercicio 1.7** ★★★. ¿Cuántos términos de [(1.7)](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#eq:an01-alterna) bastan para calcular $\Phi(1)$ con error menor que $10^{-8}$? Justifica con una cota a priori.

**Pista.** Con $x=1$ los términos decrecen desde el principio. El error es menor que el primer término omitido por $\varphi(0)$.

**Solución.** El término $n$ es $\varphi(0)/(2^n\,n!\,(2n+1))$. Para $n=7$ vale $4{,}1\cdot10^{-8}$ y para $n=8$, $2{,}3\cdot10^{-9}$. Sumando $n=0,\dots,7$ (ocho términos), el primer omitido es $n=8$: error $\le2{,}3\cdot10^{-9}<10^{-8}$. Con siete términos la cota es $4{,}1\cdot10^{-8}$, que no alcanza.

**Ejercicio 1.8** ★★★. Sea $r$ una raíz de $x^2+bx+1=0$ con $b>2$. Demuestra que su condición respecto de $b$ es $\kappa=b/\sqrt{b^2-4}$. Evalúa en $b=10^8$ y en $b=2{,}000001$ e interpreta.

**Pista.** Deriva $r^2+br+1=0$ respecto de $b$ y usa $2r+b=\pm\sqrt{b^2-4}$.

**Solución.** Derivando, $2rr'+r+br'=0$, así que $r'=-r/(2r+b)$. Entonces $\kappa=\lvert b\,r'/r\rvert=b/\lvert2r+b\rvert=b/\sqrt{b^2-4}$. Con $b=10^8$, $\kappa\approx1$: bien condicionada. Con $b=2{,}000001$, $\sqrt{b^2-4}=0{,}002$ y $\kappa\approx1000$: las raíces casi coinciden, y ahí el problema mismo es sensible.

## Con la IA

### Prompt para la IA: ¿Problema o algoritmo?

```
Dame cuatro cálculos cortos (por ejemplo, restar dos números próximos, un logaritmo cerca de 1, una raíz cuadrada). Yo diré si la dificultad es del problema (condición) o del algoritmo (estabilidad). Calcula el número de condición de cada uno solo después de mi respuesta y corrígeme.
```

### Prompt para la IA: Revisa mi reescritura

```
Te voy a dar una expresión que sufre cancelación y mi forma de reescribirla. Comprueba que sea algebraicamente equivalente, dime en qué rango de x sirve y qué operación podría seguir cancelando, sin darme la solución completa.
```

## La idea clave

El error del resultado es el condicionamiento del problema por la inestabilidad del algoritmo: hay que mirar las dos cosas. La desigualdad [(1.6)](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html#eq:an01-adelante) lo resume. La condición la impone la pregunta, y si es enorme, ningún método la salva: hay que mejorar los datos o cambiar la pregunta. El error hacia atrás lo pone el método, y se corrige reescribiendo: la raíz minúscula con $c/q$, la campana con la serie de términos positivos. Una respuesta numérica sin una idea de su error es un número con dieciséis cifras de adorno.

## Pruébate

### Pruébate

- **¿Qué error no puede reducir ningún algoritmo?**
  Respuesta: El de modelo y el de datos: ya están en la pregunta que se le hace.
- **¿Qué diferencia hay entre precisión y exactitud?**
  Respuesta: La precisión son las cifras con que se escribe un número; la exactitud, cuán cerca está del valor verdadero.
- **¿Cuánto vale el número de condición de $\sqrt x$?**
  Respuesta: $1/2$, para todo $x>0$.
- **¿Por qué falla $(-b+\sqrt D)/(2a)$ cuando $b\gg\lvert ac\rvert$?**
  Respuesta: $\sqrt D$ es casi $b$: la resta elimina las cifras comunes y deja el redondeo de $\sqrt D$.
- **¿Qué significa que un algoritmo sea estable hacia atrás?**
  Respuesta: Que su resultado es la respuesta exacta para un dato casi igual al dado.
- **¿Por qué la serie alternante de $\Phi(10)$ sale negativa?**
  Respuesta: Sus términos llegan a $10^{19}$ y sus errores de redondeo, del orden de $10^{3}$, no se cancelan.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la aritmética de intervalos y cómo calcula cotas garantizadas sin derivadas?
   Pista: busca «interval arithmetic» y «dependency problem».
2. ¿Qué pasó en 1991 con el reloj de la batería Patriot en Dhahran, según el informe de la oficina de auditoría de Estados Unidos (GAO, *Government Accountability Office*)?
   Pista: busca «GAO Patriot missile software problem IMTEC-92-26».
3. ¿Qué es la suma exacta de Shewchuk, que usa `math.fsum`?
   Pista: busca «Shewchuk adaptive precision summation».
4. ¿Cómo se estima el número de cifras correctas sin conocer el valor exacto, con redondeo aleatorio?
   Pista: busca «stochastic arithmetic» y «CESTAC method».

## Para saber más

### Para saber más

- [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html) · el artículo clásico de David Goldberg, en inglés
- [James Hardy Wilkinson](https://history.computer.org/pioneers/wilkinson.html) · su biografía, con su trabajo sobre el error hacia atrás, en inglés
- [Condition number](https://en.wikipedia.org/wiki/Condition_number) · definiciones y ejemplos, en inglés
- [Catastrophic cancellation](https://en.wikipedia.org/wiki/Catastrophic_cancellation) · por qué restar números próximos destapa errores, en inglés
- [Numerical stability](https://en.wikipedia.org/wiki/Numerical_stability) · estabilidad hacia adelante y hacia atrás, en inglés
- [Digital Library of Mathematical Functions, sección 7.6](https://dlmf.nist.gov/7.6) · las dos series de la última sección, escritas para la función de error, en inglés
- [scipy.special.ndtr](https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.ndtr.html) · la Φ de la práctica, en inglés
- [math.expm1 y math.log1p](https://docs.python.org/3/library/math.html) · funciones de la biblioteca estándar que evitan cancelaciones, en inglés
