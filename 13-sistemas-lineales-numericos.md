---
titulo: "Sistemas lineales en la máquina"
curso: "Análisis numérico"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Sistemas lineales en la máquina

*Resolver Ax = b es el cálculo que más repiten las computadoras. Aquí se cuenta cuánto cuesta, se ve cómo un pivote pequeño borra la solución de un sistema inofensivo, se factoriza la matriz, se mide con un número cuántas cifras pueden perderse, se resuelve por aproximaciones sucesivas y se halla el valor propio dominante multiplicando una y otra vez.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html.

El material de Matemática está en proceso de curado: puede tener errores.

Un sistema de dos ecuaciones que se resuelve de cabeza:

$$
\begin{pmatrix}\varepsilon&1\\1&1\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}=\begin{pmatrix}1\\2\end{pmatrix},\qquad \varepsilon=10^{-17}.\tag{13.1}
$$

(En este capítulo, $\varepsilon$ es solo un número pequeño de la matriz; el épsilon de máquina del [cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html) es $2^{-52}$.) Como $\varepsilon$ casi no se nota, la primera ecuación dice $x_2\approx1$ y la segunda $x_1+x_2=2$. La solución es, con todas las cifras de la máquina, $(1,1)$. Ahora se hace la eliminación de siempre: a la segunda fila se le resta la primera multiplicada por $1/\varepsilon$, y se sustituye hacia atrás. En doble precisión sale $(0,\;1)$. La primera incógnita no tiene ni una cifra correcta.

*Diagrama: **El punto equivocado.** El círculo hueco cumple la primera ecuación y falla la segunda. La solución verdadera (círculo lleno) es el cruce de las dos rectas. La leyenda de colores es la del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html): exacto en color de acento, calculado en color cálido.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-diagrama-1))

No es un sistema difícil: sus dos rectas se cortan con un ángulo franco. Y sin embargo basta **cambiar el orden de las dos ecuaciones** para que la máquina responda $(1,1)$. La culpa es del algoritmo. Hay también sistemas en que la culpa es del problema, y entonces ningún reordenamiento sirve: con la matriz de Hilbert de orden 12, la solución calculada tiene un error relativo de $0{,}7$ (medido en la componente peor, la norma $\lVert\cdot\rVert_\infty$ que se define más abajo) aunque, al sustituirla, las ecuaciones se cumplen con un residuo relativo, en la misma norma, del orden de $10^{-16}$. Este capítulo enseña a distinguir los dos casos.

## La eliminación gaussiana está en Álgebra lineal; aquí, su costo y su error

La eliminación, con sus operaciones de fila, está en [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html). La pregunta de aquí es otra: cuántas operaciones cuesta y qué le hace el redondeo.

> **Imagínalo así.** Dos preguntas que se hacen a cualquier receta de cocina para un banquete: cuánto se tarda si los invitados son diez veces más, y cuánto cambia el plato si las medidas se toman a ojo. La primera es el **costo** (*cost*), la segunda el **error**.

Se cuenta una operación por cada suma, resta, producto o división de punto flotante (en inglés, *flop*).

**Proposición 13.1** (costo de la eliminación). Reducir una matriz $n\times n$ a forma triangular cuesta $\tfrac23n^3-\tfrac12n^2-\tfrac16n$ operaciones. Resolver después los dos sistemas triangulares $Ly=b$ y $Ux=y$, con $L$ de diagonal unidad, cuesta $2n^2-n$.

**Demostración · [Proposición 13.1](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-costo).** En el paso $k$ quedan $m=n-k$ filas por debajo del pivote. Cada una pide una división (el multiplicador) y, en cada una de las $m$ columnas a la derecha, un producto y una resta: $m(1+2m)$ operaciones. Al sumar para $m=1,\dots,n-1$,

$$
\sum_{m=1}^{n-1}(2m^2+m)=\frac{(n-1)n(2n-1)}{3}+\frac{(n-1)n}{2}=\frac23n^3-\frac12n^2-\frac16n.
$$

En $Ly=b$, la incógnita $i$ pide $i-1$ productos y $i-1$ restas: en total $n^2-n$. En $Ux=y$ además se divide por $u_{ii}$: $\sum_i\big(2(n-i)+1\big)=n^2$. La suma es $2n^2-n$.

∎

La consecuencia práctica: el precio está en la eliminación, $\tfrac23n^3$, y las sustituciones son baratas. Multiplicar $n$ por $10$ multiplica por $1000$ el trabajo de eliminar y solo por $100$ el de sustituir. Por eso, si hay varios vectores $b$ con la misma $A$, se elimina **una sola vez** y se guardan los multiplicadores.

*Diagrama: **Quién paga.** En ejes logarítmicos, el exponente es la pendiente: $3$ para factorizar, $2$ para sustituir. Cholesky, que se ve más abajo, cuesta la mitad que LU.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-diagrama-5))

¿Y el error? La parte triangular se puede analizar entera, y el resultado es bueno. La constante $\gamma_m=mu/(1-mu)$, con $u=2^{-53}$, es la del [cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html).

**Proposición 13.2** (la sustitución es estable hacia atrás). Sea $L$ triangular inferior $n\times n$ sin ceros en la diagonal y $nu<1$. Si no hay desbordamiento (*overflow*) ni subdesbordamiento (*underflow*), la solución $\hat y$ que calcula la sustitución hacia adelante cumple exactamente $(L+\Delta L)\,\hat y=b$ con $\lvert\Delta l_{ij}\rvert\le\gamma_n\lvert l_{ij}\rvert$. Lo mismo vale para una matriz triangular superior.

**Demostración · [Proposición 13.2](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-triangular).** La fila $i$ parte de $s=b_i$ y hace, para $j<i$, $s\leftarrow\big(s-l_{ij}\hat y_j(1+\delta_j)\big)(1+\delta'_j)$; al final, $\hat y_i=(s/l_{ii})(1+\eta)$, con todos los $\lvert\delta\rvert,\lvert\eta\rvert\le u$. Desplegando,

$$
\frac{l_{ii}\hat y_i}{1+\eta}=b_i\prod_{k<i}(1+\delta'_k)-\sum_{j<i}l_{ij}\hat y_j(1+\delta_j)\prod_{j\le k<i}(1+\delta'_k).
$$

Se divide todo por $\prod_{k<i}(1+\delta'_k)$. Queda $b_i=\sum_{j\le i}l_{ij}\hat y_j(1+\theta_{ij})$, donde cada $1+\theta_{ij}$ es un producto de a lo sumo $i\le n$ factores $(1+\delta)^{\pm1}$. Falta acotar un producto de $n$ factores $(1+\delta)^{\pm1}$; el [cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html) lo hace con exponentes $+1$. Cada factor está en $[1-u,\,1/(1-u)]$, así que el producto está en $[(1-u)^n,(1-u)^{-n}]$. Por la desigualdad de Bernoulli, $(1-u)^n\ge1-nu$, luego $-nu\le\theta_{ij}\le\frac1{1-nu}-1=\gamma_n$ (es el lema 3.1 de Higham). Basta tomar $\Delta l_{ij}=l_{ij}\theta_{ij}$. Para la superior se recorren las filas de abajo arriba.

∎

Es decir: la respuesta calculada es la **exacta** de un sistema cuya matriz difiere en unas pocas unidades de redondeo, entrada por entrada. Eso es [estabilidad hacia atrás](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html) (*backward stability*). El problema, cuando lo hay, está en la eliminación, que es donde se crean números nuevos.

## Factorización LU y el pivoteo parcial: por qué un pivote pequeño destruye la solución

> **Imagínalo así.** Una cadena de montaje que anota cada operación. Los **multiplicadores** son las instrucciones («a la fila 3, réstale media fila 1») y la matriz triangular es el producto terminado. Guardadas las instrucciones, se aplican a cualquier lado derecho sin repetir el trabajo.

**Definición 13.3** (factorización LU). Una **factorización LU** (*LU factorization*) de $A$ es $A=LU$ con $L$ triangular inferior de unos en la diagonal y $U$ triangular superior. $U$ es el resultado de la eliminación, sus entradas diagonales son los **pivotes** (*pivots*) y $l_{ik}$ es el multiplicador que se usó para anular la posición $(i,k)$.

Con la factorización, $Ax=b$ se resuelve como $Ly=b$ y $Ux=y$. La idea de guardar la eliminación como producto de matrices se asocia a Banachiewicz (1938), entre otros. ¿Cuándo existe sin reordenar filas? Sea $\Delta_k$ el **menor principal** de orden $k$: el determinante de las primeras $k$ filas y columnas (ver [determinantes](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html)), con $\Delta_0=1$.

**Teorema 13.4** (LU sin pivoteo). Si $\Delta_1,\dots,\Delta_{n-1}$ son distintos de cero, $A$ tiene una única factorización $LU$, y sus pivotes son $u_{kk}=\Delta_k/\Delta_{k-1}$.

**Demostración · [Teorema 13.4](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-menores).** Por inducción en el tamaño del bloque principal $A_k$. Para $k=1$, $L=(1)$, $U=(a_{11})$. Supóngase $A_k=L_kU_k$ única, con $k<n$, y escríbase

$$
A_{k+1}=\begin{pmatrix}A_k&c\\r^T&\alpha\end{pmatrix}=\begin{pmatrix}L_k&0\\l^T&1\end{pmatrix}\begin{pmatrix}U_k&v\\0&\mu\end{pmatrix}.
$$

Igualando bloques: $L_kv=c$, $l^TU_k=r^T$ y $\mu=\alpha-l^Tv$. $L_k$ es invertible, y $U_k$ también porque $\det U_k=\det A_k=\Delta_k\ne0$. Las tres ecuaciones tienen exactamente una solución. Además, $\det A_{k+1}=\det U_k\cdot\mu=\Delta_k\,\mu$, así que el nuevo pivote es $\mu=\Delta_{k+1}/\Delta_k$.

∎

Toda matriz estrictamente diagonal dominante por filas ($\lvert a_{ii}\rvert>\sum_{j\ne i}\lvert a_{ij}\rvert$) cumple la hipótesis, de modo que se elimina sin intercambios: cada bloque principal también lo es y por eso es invertible (si $Av=0$ con $v\ne0$, la fila de la componente máxima daría $\lvert a_{ii}\rvert\le\sum_{j\ne i}\lvert a_{ij}\rvert$).

La matriz $\big(\begin{smallmatrix}0&1\\1&1\end{smallmatrix}\big)$ es invertible y no tiene factorización LU: $\Delta_1=0$. El remedio es intercambiar filas. Y el ejemplo del principio dice que hay que hacerlo **también** cuando el pivote no es cero, sino pequeño.

### Qué pasó con el pivote pequeño

Sin reordenar, el multiplicador es $m=1/\varepsilon=10^{17}$, y la segunda fila se vuelve $u_{22}=1-10^{17}$, $y_2=2-10^{17}$. Cerca de $10^{17}$ los dobles van de $16$ en $16$, así que el $1$ y el $2$ **desaparecen** al restarles: es la **absorción** (*absorption*) del cap. 2. Las dos cantidades se guardan como $-10^{17}$, sale $x_2=1$ y luego $x_1=(1-x_2)/\varepsilon=0$.

*Diagrama: **Cómo se pierden los datos.** Los valores exactos de $u_{22}$ y $y_2$ son distintos; guardados, son el mismo número. La información de la segunda ecuación se fue.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-diagrama-2))

Obsérvese que la matriz está **bien condicionada** ($\kappa_\infty\approx4$): pequeños cambios en los datos apenas mueven la solución. El problema es fácil, y aun así el algoritmo lo arruina. Si se intercambian las filas, el multiplicador es $m=\varepsilon$, $u_{22}=1-\varepsilon$, $y_2=1-2\varepsilon$, y todo redondea a $1$: sale $(1,1)$.

> **Laboratorio interactivo: Pivote pequeño: mueve ε en una matriz 2 × 2 y mira la solución sin pivoteo alejarse de la verdadera**
>
> Empieza en $\varepsilon=10^{-4}$: sin pivoteo sale $(1{,}00010001;\;0{,}99989999)$, correcto. Sube $k$ (con $\varepsilon=10^{-k}$) hasta $10$, $16$ y $17$ y observa la tabla de valores guardados. ¿Desde qué $\varepsilon$ se pierde $u_{22}$ el $1$? El error no aparece de golpe: mira $10^{-10}$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-lab-1

La regla que evita esto es el **pivoteo parcial** (*partial pivoting*): antes de eliminar la columna $k$, se sube a la posición $k$ la fila que tenga, en esa columna, la entrada de mayor valor absoluto. Así todos los multiplicadores cumplen $\lvert m\rvert\le1$. El orden de las filas se guarda en una **matriz de permutación** (*permutation matrix*) $P$.

**Teorema 13.5** (PA = LU siempre existe). Para toda matriz cuadrada $A$ hay una permutación $P$, una $L$ triangular inferior de unos en la diagonal y con $\lvert l_{ij}\rvert\le1$, y una $U$ triangular superior, tales que $PA=LU$.

**Demostración · [Teorema 13.5](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-palu).** Por inducción en $n$; para $n=1$ no hay nada que hacer. Sea $P_1$ el intercambio que lleva arriba la entrada de mayor valor absoluto de la primera columna. Si esa entrada es $0$, la columna entera es $0$ y se toman multiplicadores $m=0$; si no, $m_i=(P_1A)_{i1}/(P_1A)_{11}$, con $\lvert m_i\rvert\le1$. Entonces

$$
P_1A=\begin{pmatrix}1&0\\m&I\end{pmatrix}\begin{pmatrix}u_{11}&w^T\\0&S\end{pmatrix},
$$

con $S$ de tamaño $n-1$. Por inducción, $P'S=L'U'$. Se toma $P=\big(\begin{smallmatrix}1&0\\0&P'\end{smallmatrix}\big)P_1$, $L=\big(\begin{smallmatrix}1&0\\P'm&L'\end{smallmatrix}\big)$ y $U=\big(\begin{smallmatrix}u_{11}&w^T\\0&U'\end{smallmatrix}\big)$. Multiplicando por bloques, las dos partes son

$$
PA=\begin{pmatrix}u_{11}&w^T\\P'm\,u_{11}&P'm\,w^T+P'S\end{pmatrix},\qquad LU=\begin{pmatrix}u_{11}&w^T\\P'm\,u_{11}&P'm\,w^T+L'U'\end{pmatrix},
$$

iguales porque $P'S=L'U'$.

∎

*Diagrama: **El algoritmo.** El intercambio se aplica a las tres cosas: la matriz, los multiplicadores ya guardados y la lista de filas.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-diagrama-3))

**Ejemplo 13.6** (tres por tres). Para $A$ con filas $(4,2,0)$, $(2,-3,4)$, $(8,-4,4)$ y $b=(8,8,12)$, el primer pivote es $8$ (fila 3) y, tras eliminar, en la columna 2 se vuelve a intercambiar para usar $4$ en vez de $-2$. Resultan los pivotes $8,4,2$, los multiplicadores $\tfrac12,\tfrac14,-\tfrac12$ y la solución $x=(1,2,3)$.

*Diagrama: **El ejemplo, en matrices.** $P$ no es más que el orden en que quedaron las ecuaciones.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-diagrama-4))

> **Laboratorio interactivo: LU paso a paso: mira la eliminación escribir los multiplicadores en L y los pivotes en U, y el intercambio de filas cuando aparece un pivote mayor**
>
> Avanza con «Un paso» en la matriz 3 × 3. Después elige «pivote ε» y quita el pivoteo: ¿qué multiplicador aparece en $L$ y qué solución sale? Con «un cero en el pivote», sin pivoteo la eliminación se detiene. Compara la matriz de Hilbert con y sin intercambios.
>
> Marco continuo grueso: fila pivote. Marco de guiones: fila que acaba de cambiar. La columna de la izquierda dice qué ecuación original ocupa cada fila (la permutación P).
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-lab-2

El pivoteo parcial mantiene pequeños los multiplicadores, pero no las entradas de $U$. El análisis completo dice (se enuncia; es un resultado clásico, ver Higham, *Accuracy and Stability of Numerical Algorithms*) que, si $3nu<1$, la solución calculada cumple $(A+\Delta A)\hat x=b$ con $\lvert P\,\Delta A\rvert\le\gamma_{3n}\,\lvert\hat L\rvert\,\lvert\hat U\rvert$. Si $\lvert U\rvert$ crece mucho respecto de $A$, la cota es mala. Puede pasar: hay matrices de tamaño $n$, con $\pm1$ y $0$, en que el mayor pivote llega a $2^{n-1}$. Con $n=60$, una de ellas, de $\kappa_2\approx27$, con $b=Ax$ para un $x$ aleatorio, devuelve en doble precisión una solución con error relativo de alrededor de $0{,}2$. Son casos raros en la práctica, pero existen: el pivoteo parcial es muy fiable, no infalible.

## Cholesky para matrices simétricas definidas positivas

> **Imagínalo así.** Sacar la raíz cuadrada de una matriz: igual que $9=3\cdot3$, se busca un factor que, multiplicado por su traspuesto, reconstruya la matriz. Y, como con los números, no todos tienen raíz cuadrada real.

**Definición 13.7** (definida positiva). Una matriz simétrica $A$ es **definida positiva** (*symmetric positive definite*) si $x^TAx>0$ para todo $x\ne0$. Es la forma cuadrática de [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/11-formas-cuadraticas.html).

Aparecen en las ecuaciones normales del [cap. 8](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html), en las matrices de covarianza y en muchas discretizaciones de problemas físicos.

**Teorema 13.8** (factorización de Cholesky). Una matriz simétrica $A$ es definida positiva si y solo si $A=LL^T$ con $L$ triangular inferior de diagonal positiva. En ese caso $L$ es única.

**Demostración · [Teorema 13.8](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-cholesky).** Si $A=LL^T$, entonces $L$ es invertible y $x^TAx=\lVert L^Tx\rVert_2^2>0$ para $x\ne0$. Para el recíproco, inducción en el bloque principal $A_k$, que es definido positivo (se toman vectores con las demás componentes nulas). Para $k=1$, $l_{11}=\sqrt{a_{11}}$. Sea $A_k=L_kL_k^T$ y $A_{k+1}=\big(\begin{smallmatrix}A_k&c\\c^T&\alpha\end{smallmatrix}\big)$. Se busca

$$
L_{k+1}=\begin{pmatrix}L_k&0\\l^T&\lambda\end{pmatrix}.
$$

El producto $L_{k+1}L_{k+1}^T$ exige $L_kl=c$, que determina $l$, y $\lambda^2=\alpha-l^Tl$. Ahora $l^Tl=c^TA_k^{-1}c$, y con $x=(-A_k^{-1}c,\,1)$ se obtiene $x^TA_{k+1}x=\alpha-c^TA_k^{-1}c>0$. Así que $\lambda=\sqrt{\alpha-l^Tl}$ existe y es la única raíz positiva.

∎

De la demostración sale el algoritmo, columna a columna:

$$
l_{jj}=\sqrt{a_{jj}-\sum_{k<j}l_{jk}^2},\qquad
l_{ij}=\frac{a_{ij}-\sum_{k<j}l_{ik}l_{jk}}{l_{jj}}\quad(i>j).\tag{13.2}
$$

*Diagrama: **Cholesky, o la prueba de que no se puede.** El signo del radicando decide. No hay que calcular ningún determinante.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-diagrama-6))

Para costo y error: la columna $j$ cuesta $2j-1$ operaciones por cada una de sus $n-j+1$ entradas, contando la raíz. En total $\sum_j(2j-1)(n-j+1)=\tfrac{n(n+1)(2n+1)}{6}=\tfrac13n^3+O(n^2)$, **la mitad** que LU, y ocupa la mitad de memoria. No necesita pivoteo para ser estable: se demuestra que es estable hacia atrás siempre que termine (se enuncia). Por eso, si se sabe que $A$ es definida positiva, se usa Cholesky.

> **Laboratorio interactivo: Cholesky o fracaso: edita una matriz simétrica y mira la factorización avanzar hasta que una raíz cuadrada negativa revela que no es definida positiva**
>
> Pulsa «Un paso» y sigue los radicandos. Luego desliza $a_{33}$ hacia abajo: ¿en qué valor exacto se rompe la factorización? Prueba la matriz de «todos unos», que tiene $\det=0$, y la de Hilbert, cuyos radicandos son muy pequeños pero positivos.
>
> Edita las casillas blancas; las grises copian por simetría.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-lab-3

**Ejemplo 13.9** (una factorización exacta). Para $A$ con filas $(4,2,-2)$, $(2,5,1)$, $(-2,1,6)$ sale $L$ con filas $(2,0,0)$, $(1,2,0)$, $(-1,1,2)$. Si $a_{33}$ fuera $1$, el último radicando sería $1-1-1=-1$: la matriz no es definida positiva, aunque sus diagonales sean positivas.

## Normas matriciales, número de condición y la cota del error relativo

Falta lo que ni el mejor algoritmo puede arreglar: cuánto se mueve la solución cuando los datos cambian.

> **Imagínalo así.** Una mesa de tres patas casi alineadas. El más pequeño golpe la inclina, por firme que sea el carpintero. La inestabilidad está en la forma de la mesa, no en quien la construyó.

Para medir vectores y matrices hacen falta **normas** (*norms*). Con $\lVert x\rVert_1=\sum\lvert x_i\rvert$, $\lVert x\rVert_2=\sqrt{\sum x_i^2}$ y $\lVert x\rVert_\infty=\max\lvert x_i\rvert$, la norma de una matriz es el mayor estiramiento que produce:

$$
\lVert A\rVert=\max_{x\ne0}\frac{\lVert Ax\rVert}{\lVert x\rVert}.\tag{13.3}
$$

De la definición, $\lVert Ax\rVert\le\lVert A\rVert\,\lVert x\rVert$ y $\lVert AB\rVert\le\lVert A\rVert\,\lVert B\rVert$.

**Proposición 13.10** (la norma infinito y el radio espectral). (a) $\lVert A\rVert_\infty=\max_i\sum_j\lvert a_{ij}\rvert$ (la mayor suma de una fila). (b) $\rho(A)\le\lVert A\rVert$, donde el **radio espectral** (*spectral radius*) $\rho(A)$ es el mayor módulo de sus valores propios.

**Demostración · [Proposición 13.10](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-normas).** (a) Si $\lVert x\rVert_\infty\le1$, $\lvert(Ax)_i\rvert\le\sum_j\lvert a_{ij}\rvert$. Se alcanza con la fila $i$ de suma máxima y $x_j$ igual al signo de $a_{ij}$ (si $a_{ij}=0$, se toma $1$). (b) Si $Av=\lambda v$ con $v\ne0$ (posiblemente complejo), $\lvert\lambda\rvert\,\lVert v\rVert=\lVert Av\rVert\le\lVert A\rVert\,\lVert v\rVert$ (para una matriz real, las normas $1$, $2$ e $\infty$ no cambian si se admiten vectores complejos).

∎

De modo parecido, $\lVert A\rVert_1$ es la mayor suma de una columna. La norma $\lVert A\rVert_2$ es el mayor [valor singular](https://aaramirez.github.io/mate-algebra-lineal-avanzada/12-valores-singulares.html) (*singular value*) $\sigma_{\max}$.

**Definición 13.11** (número de condición). El **número de condición** (*condition number*) de una matriz invertible es $\kappa(A)=\lVert A\rVert\,\lVert A^{-1}\rVert\ge1$. Con la norma 2, $\kappa_2=\sigma_{\max}/\sigma_{\min}$.

**Teorema 13.12** (cota del error con κ). Sea $A$ invertible, $Ax=b$ con $b\ne0$ y $A(x+\delta x)=b+\delta b$. Entonces

$$
\frac{\lVert\delta x\rVert}{\lVert x\rVert}\le\kappa(A)\,\frac{\lVert\delta b\rVert}{\lVert b\rVert}.\tag{13.4}
$$

**Demostración · [Teorema 13.12](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-cota).** Restando, $A\,\delta x=\delta b$, así que $\lVert\delta x\rVert\le\lVert A^{-1}\rVert\,\lVert\delta b\rVert$. Además $\lVert b\rVert=\lVert Ax\rVert\le\lVert A\rVert\,\lVert x\rVert$, o sea $1/\lVert x\rVert\le\lVert A\rVert/\lVert b\rVert$. Se multiplican las dos.

∎

Si también cambia la matriz, hace falta un lema.

**Lema 13.13**. Si $\lVert B\rVert<1$, entonces $I+B$ es invertible y $\lVert(I+B)^{-1}\rVert\le1/(1-\lVert B\rVert)$.

**Demostración · [Lema 13.13](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-neumann).** Para todo $x$, $\lVert(I+B)x\rVert\ge\lVert x\rVert-\lVert Bx\rVert\ge(1-\lVert B\rVert)\lVert x\rVert$. Así $(I+B)x=0$ solo si $x=0$, y la matriz es invertible. Con $x=(I+B)^{-1}y$, la desigualdad da $\lVert(I+B)^{-1}y\rVert\le\lVert y\rVert/(1-\lVert B\rVert)$.

∎

**Teorema 13.14** (cota con perturbación de A y de b). Sean $A$ invertible y $Ax=b$ con $b\ne0$. Si $(A+\delta A)(x+\delta x)=b+\delta b$ y $\kappa\,\lVert\delta A\rVert/\lVert A\rVert<1$, entonces

$$
\frac{\lVert\delta x\rVert}{\lVert x\rVert}\le\frac{\kappa}{1-\kappa\frac{\lVert\delta A\rVert}{\lVert A\rVert}}\left(\frac{\lVert\delta A\rVert}{\lVert A\rVert}+\frac{\lVert\delta b\rVert}{\lVert b\rVert}\right).
$$

**Demostración · [Teorema 13.14](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-cota-a).** Restando $Ax=b$ queda $(A+\delta A)\,\delta x=\delta b-\delta A\,x$, es decir, $A(I+A^{-1}\delta A)\,\delta x=\delta b-\delta A\,x$. Como $\lVert A^{-1}\delta A\rVert\le\kappa\lVert\delta A\rVert/\lVert A\rVert<1$, el lema da

$$
\lVert\delta x\rVert\le\frac{\lVert A^{-1}\rVert\big(\lVert\delta b\rVert+\lVert\delta A\rVert\,\lVert x\rVert\big)}{1-\lVert A^{-1}\rVert\,\lVert\delta A\rVert}.
$$

Se divide por $\lVert x\rVert$, se usa $\lVert b\rVert\le\lVert A\rVert\,\lVert x\rVert$ y $\lVert A^{-1}\rVert=\kappa/\lVert A\rVert$.

∎

*Diagrama: **Residuo pequeño no es error pequeño.** Con rectas casi paralelas, un punto lejano cumple las dos ecuaciones casi igual de bien que la solución.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-diagrama-7))

El **residuo** (*residual*) $r=b-A\hat x$ es lo único que se puede calcular sin conocer $x$. Dice algo, pero algo distinto de lo que se suele creer.

**Proposición 13.15** (el residuo mide el error hacia atrás). Sea $\hat x\ne0$. La menor $\lVert\Delta A\rVert_2$ tal que $(A+\Delta A)\hat x=b$ es $\lVert r\rVert_2/\lVert\hat x\rVert_2$. Si además $A$ es invertible y $b\ne0$, entonces $\dfrac{\lVert\hat x-x\rVert}{\lVert x\rVert}\le\kappa\,\dfrac{\lVert r\rVert}{\lVert b\rVert}$.

**Demostración · [Proposición 13.15](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-residuo).** Si $(A+\Delta A)\hat x=b$, entonces $\Delta A\,\hat x=r$ y $\lVert r\rVert_2\le\lVert\Delta A\rVert_2\lVert\hat x\rVert_2$. La matriz $\Delta A=r\hat x^T/\lVert\hat x\rVert_2^2$ cumple $\Delta A\,\hat x=r$ y su norma es $\lVert r\rVert_2/\lVert\hat x\rVert_2$. La cota es el [Teorema 13.12](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-cota) con $\delta b=-r$, porque $A\hat x=b-r$.

∎

Un residuo pequeño quiere decir que $\hat x$ resuelve **exactamente** un sistema muy parecido: el algoritmo se portó bien. No quiere decir que $\hat x$ esté cerca de $x$; eso depende de $\kappa$. La regla de bolsillo: con un algoritmo estable se pueden perder hasta unas $\log_{10}\kappa$ de las 16 cifras.

**Observación 13.16** (el determinante no mide el condicionamiento). $0{,}1\,I$ de tamaño $100$ tiene determinante $10^{-100}$ y $\kappa=1$. La matriz $\operatorname{diag}(10;\,0{,}1)$ tiene determinante $1$ y $\kappa=100$.

> **Laboratorio interactivo: El número de condición en el plano: deforma una matriz 2 × 2 y mira cómo un círculo de errores en b se vuelve una elipse alargada de errores en x**
>
> Empieza con la matriz de Hilbert de orden 2, $\kappa_2=19{,}281$. Arrastra el error sobre el círculo: ¿en qué dirección de $b$ se amplifica más? Compara el «giro» (círculo que sigue círculo) con «casi paralelas». Lleva dos filas a ser iguales y mira lo que pasa.
>
> Arrastra el punto del círculo (o usa el deslizador de dirección). Cada plano usa su propia escala: mira los números de los ejes.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-lab-4

La matriz de **Hilbert** $h_{ij}=1/(i+j-1)$, la del [cap. 8](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html), es el ejemplo clásico de mal condicionamiento: en orden 12, $\kappa_2\approx1{,}7\cdot10^{16}$ (y $\kappa_\infty\approx4\cdot10^{16}$), mayor que $1/u$. Con los datos redondeados a doble, ningún algoritmo garantiza una cifra de la solución.

*Diagrama: **El error sigue a κ; el residuo no se entera.** Todo en norma infinito: la cota $\kappa_\infty\cdot\varepsilon$ (con $\varepsilon=2^{-52}$) queda por encima del error en todos los órdenes, con una holgura de una o dos potencias de diez.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-diagrama-8))

### Práctica (en la terminal): Hilbert de orden 12 con `scipy.linalg.lu_solve` y el error frente a la solución conocida

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), con el entorno activado:

```
# Windows (PowerShell)
cd $HOME\numerico
.venv\Scripts\activate

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `sistema.py`.

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import numpy as np
import scipy.linalg as sl
import matplotlib.pyplot as plt

u = 2.0**-53
eps = np.finfo(float).eps          # 2^-52, el «épsilon de máquina»
inf = np.inf

print(" n   κ∞         κ∞·ε       error      residuo")
ordenes = range(2, 13)
errores, cotas, residuos = [], [], []
for n in ordenes:
    H = sl.hilbert(n)
    exacta = np.ones(n)            # la solución que conocemos
    b = H @ exacta
    lu, piv = sl.lu_factor(H)
    x = sl.lu_solve((lu, piv), b)
    error = np.linalg.norm(x - exacta, inf) / np.linalg.norm(exacta, inf)
    residuo = np.linalg.norm(b - H @ x, inf) / np.linalg.norm(b, inf)
    kappa = np.linalg.cond(H, inf)
    errores.append(error); cotas.append(kappa * eps); residuos.append(residuo)
    print(f"{n:2d}  {kappa:9.2e}  {kappa*eps:9.2e}  {error:9.2e}  {residuo:9.2e}")

print("\nSolución calculada con n = 12:")
print(np.round(x, 3))

plt.semilogy(ordenes, errores, "o-", label="error relativo")
plt.semilogy(ordenes, cotas, "s--", label="κ·ε")
plt.semilogy(ordenes, [max(r, 1e-18) for r in residuos], "^:", label="residuo relativo")
plt.xlabel("orden n de la matriz de Hilbert")
plt.legend()
plt.savefig("hilbert_lu.png", dpi=120)
plt.show()
```

2. Ejecútalo con `python sistema.py`.

**Qué observar:** el error crece junto con $\kappa\cdot\varepsilon$ y queda por debajo, mientras el residuo relativo se mantiene en el orden de $10^{-16}$. En $n=12$, con NumPy 2.5 y SciPy 1.18, el error relativo en norma $\lVert\cdot\rVert_\infty$ fue $0{,}70$ y la cota, con $\kappa$ en la misma norma, $\kappa_\infty\varepsilon=9{,}4$. El [cap. 8](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html) se abre con este mismo sistema; medido en norma $\lVert\cdot\rVert_2$, el error es $0{,}32$ y le corresponde $\kappa_2\varepsilon\approx3{,}8$: no se mezclan. La solución verdadera es toda unos, y la calculada va de $0{,}3$ a $1{,}6$. Las cifras exactas pueden cambiar con otra biblioteca o máquina; el orden de magnitud, no.

## Jacobi y Gauss-Seidel: el radio espectral decide la convergencia

Para matrices enormes y llenas de ceros, $\tfrac23n^3$ es impagable y la eliminación además rellena los ceros. Los **métodos iterativos** (*iterative methods*) no factorizan: corrigen una aproximación una y otra vez, y cada paso solo cuesta multiplicar por los números distintos de cero.

> **Imagínalo así.** Un grupo que ajusta una reunión: cada persona elige su horario mirando lo que eligieron las otras. Si todas cambian a la vez, con los datos de la ronda anterior, es **Jacobi**. Si cada una usa de inmediato lo que acaban de decidir las anteriores, es **Gauss-Seidel**.

Con $A$ invertible y $a_{ii}\ne0$, en cada fila se despeja la incógnita de la diagonal:

$$
\begin{aligned}
\text{Jacobi:}\quad x_i^{(k+1)}&=\frac{1}{a_{ii}}\Big(b_i-\sum_{j\ne i}a_{ij}x_j^{(k)}\Big),\\
\text{Gauss-Seidel:}\quad x_i^{(k+1)}&=\frac{1}{a_{ii}}\Big(b_i-\sum_{j<i}a_{ij}x_j^{(k+1)}-\sum_{j>i}a_{ij}x_j^{(k)}\Big).
\end{aligned}\tag{13.5}
$$

Gauss lo describió en una carta de 1823 y Seidel lo publicó en 1874. Ambos tienen la forma $x^{(k+1)}=Gx^{(k)}+c$: con $A=D+L_A+U_A$ (diagonal, parte estrictamente inferior y superior), $G_J=-D^{-1}(L_A+U_A)$ y $G_{GS}=-(D+L_A)^{-1}U_A$. La solución exacta cumple $x=Gx+c$, así que el error obedece $e^{(k+1)}=Ge^{(k)}$, o sea $e^{(k)}=G^ke^{(0)}$.

**Teorema 13.17** (el radio espectral decide). Sea $x^*=Gx^*+c$. La iteración $x^{(k+1)}=Gx^{(k)}+c$ converge a $x^*$ desde **cualquier** inicio si y solo si $\rho(G)<1$.

**Demostración · [Teorema 13.17](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-rho).** Converger desde todo inicio es $G^ke\to0$ para todo $e$. **Necesidad.** Sea $Gv=\lambda v$ con $\lvert\lambda\rvert\ge1$ y $v\ne0$, quizá complejo. Si $G^k\operatorname{Re}v\to0$ y $G^k\operatorname{Im}v\to0$, entonces $G^kv=\lambda^kv\to0$, imposible porque $\lvert\lambda\rvert^k\ge1$. Luego alguno de los dos vectores reales no converge.

**Suficiencia.** Se usa la [forma de Jordan](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html) (*Jordan form*): $G=SJS^{-1}$, con $J$ diagonal salvo unos encima de la diagonal dentro de cada bloque. Sea $\eta>0$ tal que $\rho(G)+\eta<1$, y $D_\eta=\operatorname{diag}(1,\eta,\dots,\eta^{n-1})$. Entonces $D_\eta^{-1}JD_\eta$ es $J$ con esos unos cambiados por $\eta$, y su norma infinito es a lo sumo $\rho(G)+\eta$. La norma $\lVert x\rVert_*=\lVert(SD_\eta)^{-1}x\rVert_\infty$ induce para $G$ la norma $\lVert D_\eta^{-1}JD_\eta\rVert_\infty<1$, así que $\lVert G^ke\rVert_*\le(\rho+\eta)^k\lVert e\rVert_*\to0$.

∎

La demostración da $\lVert e^{(k)}\rVert\le C(\rho+\eta)^k$: es una convergencia lineal (*linear convergence*) en promedio, en la que cada paso multiplica el error, a la larga, a lo sumo por algo tan cercano a $\rho$ como se quiera. Para un inicio genérico, $\lVert e^{(k)}\rVert^{1/k}\to\rho$ (se enuncia). Para saber si convergen sin calcular valores propios, hay una condición suficiente.

**Definición 13.18** (diagonal dominante). $A$ es **estrictamente diagonal dominante por filas** (*strictly diagonally dominant*) si $\lvert a_{ii}\rvert>\sum_{j\ne i}\lvert a_{ij}\rvert$ en cada fila.

**Teorema 13.19** (diagonal dominante basta). Si $A$ es estrictamente diagonal dominante por filas, Jacobi y Gauss-Seidel convergen.

**Demostración · [Teorema 13.19](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-dd).** Para Jacobi, la fila $i$ de $G_J$ suma en valor absoluto $\sum_{j\ne i}\lvert a_{ij}\rvert/\lvert a_{ii}\rvert<1$, así que $\lVert G_J\rVert_\infty<1$ y $\rho(G_J)<1$ por el [Proposición 13.10](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-normas). Para Gauss-Seidel, sea $G_{GS}v=\lambda v$ con $v\ne0$, o sea $-U_Av=\lambda(D+L_A)v$. Sea $i$ con $\lvert v_i\rvert=\max_j\lvert v_j\rvert>0$ y sean $\alpha=\sum_{j<i}\lvert a_{ij}\rvert$, $\beta=\sum_{j>i}\lvert a_{ij}\rvert$. La fila $i$ da $\lambda\big(a_{ii}v_i+\sum_{j<i}a_{ij}v_j\big)=-\sum_{j>i}a_{ij}v_j$. Tomando módulos, $\lvert\lambda\rvert(\lvert a_{ii}\rvert-\alpha)\le\beta$. Como $\lvert a_{ii}\rvert>\alpha+\beta$, sale $\lvert\lambda\rvert\le\beta/(\lvert a_{ii}\rvert-\alpha)<1$.

∎

La condición es suficiente, no necesaria. También se demuestra (se enuncia) que Gauss-Seidel converge para toda matriz simétrica definida positiva.

**Proposición 13.20** (el caso 2 × 2). Para $A$ con filas $(a,b)$ y $(c,d)$, con $a,d\ne0$, y $q=\lvert bc/(ad)\rvert$: $\rho(G_J)=\sqrt q$ y $\rho(G_{GS})=q=\rho(G_J)^2$.

**Demostración · [Proposición 13.20](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-dos).** $G_J$ tiene filas $(0,-b/a)$ y $(-c/d,0)$, con $\lambda^2=bc/(ad)$. $G_{GS}$ tiene filas $(0,-b/a)$ y $(0,bc/(ad))$: sus valores propios son $0$ y $bc/(ad)$.

∎

**Ejemplo 13.21** (el mismo sistema, en dos órdenes). Para $4x+y=6$, $2x+3y=8$ es $\rho_J=0{,}4082$ y $\rho_{GS}=0{,}1667$, y la solución es $(1,2)$. Si se escriben las ecuaciones en el otro orden, la matriz tiene filas $(2,3)$ y $(4,1)$, con $\rho_J=2{,}449$ y $\rho_{GS}=6$: los dos métodos divergen. El sistema es el mismo; el método, no.

*Diagrama: **El ritmo.** En ejes logarítmicos, cada método sigue una recta de pendiente $\log_{10}\rho$. Gauss-Seidel, con $\rho_J^2$, va el doble de rápido aquí.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-diagrama-9))

> **Laboratorio interactivo: Jacobi y Gauss-Seidel en el plano: mira las iteraciones acercarse a la intersección de dos rectas o alejarse de ella**
>
> Arrastra el punto de partida y mueve las iteraciones. Elige «las mismas, en el otro orden»: las rectas son las mismas y el recorrido se abre. ¿Qué hacen los dos métodos cuando $\rho=1$? Con las rectas casi paralelas, ¿cuántos pasos faltan para dos cifras?
>
> Arrastra el punto de partida en el plano (o usa los deslizadores). Gauss-Seidel dibuja su camino en escalera: primero corrige x sobre la recta 1, luego y sobre la recta 2.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-lab-5

Para decidir cuándo parar, el cambio entre dos iterados no basta: con $\rho$ cercano a $1$ los pasos son chicos aunque la solución esté lejos (ver el criterio de parada del [cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html)). Los métodos de Krylov (*Krylov methods*), como el gradiente conjugado (*conjugate gradient*), suelen ir más rápido que estos dos, que hoy se usan sobre todo como piezas de otros: suavizadores (*smoothers*) o precondicionadores (*preconditioners*).

## El método de la potencia para el valor propio dominante

Un sistema no es lo único que se pide a una matriz. También sus **valores propios** (*eigenvalues*), cuya teoría está en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html). El más grande se halla sin calcular ningún determinante.

> **Imagínalo así.** Amasar y estirar muchas veces en la misma dirección. Cualquier dibujo sobre la masa termina alineado con la dirección que más se estira: las demás quedan aplastadas en comparación.

El **método de la potencia** (*power iteration*), llamado también de von Mises por su trabajo con Pollaczek-Geiringer de 1929, repite

$$
q_{k+1}=\frac{Aq_k}{\lVert Aq_k\rVert_2}.\tag{13.6}
$$

Cada paso es un producto de matriz por vector. El valor propio se estima con el **cociente de Rayleigh** (*Rayleigh quotient*) $R(q)=q^TAq/q^Tq$.

**Teorema 13.22** (convergencia del método de la potencia). Sea $A$ diagonalizable, con valores propios $\lvert\lambda_1\rvert>\lvert\lambda_2\rvert\ge\dots\ge\lvert\lambda_n\rvert$, $\lambda_1$ real, y vectores propios $v_i$. Si $q_0=\sum c_iv_i$ con $c_1\ne0$, la dirección de $q_k$ tiende a la de $v_1$, con un error $O(\lvert\lambda_2/\lambda_1\rvert^k)$, y $R(q_k)\to\lambda_1$ al mismo ritmo.

**Demostración · [Teorema 13.22](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-potencia)**

$$
A^kq_0=\sum_ic_i\lambda_i^kv_i=c_1\lambda_1^k\Big(v_1+\sum_{i\ge2}\frac{c_i}{c_1}\Big(\frac{\lambda_i}{\lambda_1}\Big)^kv_i\Big).
$$

El paréntesis es $v_1+d_k$ con $\lVert d_k\rVert\le C\lvert\lambda_2/\lambda_1\rvert^k$ para una constante $C$. Como $q_k$ es $A^kq_0$ normalizado, es $\pm(v_1+d_k)/\lVert v_1+d_k\rVert$, que se acerca a $\pm v_1/\lVert v_1\rVert$ a ese ritmo. $R$ es continuo, con derivadas acotadas cerca de $v_1$, no depende de la escala ni del signo, y $R(v_1)=\lambda_1$.

∎

Si $A$ es simétrica, el error del cociente de Rayleigh decae como $\lvert\lambda_2/\lambda_1\rvert^{2k}$: el doble de rápido que la dirección (ejercicio). Las hipótesis importan. Con dos valores propios **dominantes** de igual módulo y distinto signo, o complejos conjugados, el método no converge. Si $c_1=0$, la teoría exacta no sale del subespacio de los demás; en la máquina el redondeo casi siempre introduce una componente $c_1$ diminuta, que crece y gana. Para un valor propio **interior** se aplica la misma idea a $(A-\mu I)^{-1}$ (**iteración inversa**, *inverse iteration*), resolviendo un sistema por paso con la LU ya hecha. El algoritmo QR (*QR algorithm*), que calcula todos a la vez, se presenta en el [cap. 5](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html).

> **Laboratorio interactivo: El método de la potencia: elige la matriz y el vector inicial y mira el vector girar hacia el vector propio dominante a la velocidad que fija |λ₂/λ₁|**
>
> Con $((4,1),(2,3))$ desde $(1,0)$, el cociente de Rayleigh pasa por $5{,}000491$ en $k=8$. Compara la recta punteada de ritmo $0{,}4^k$ con los puntos. Elige la diagonal $(2;\,1{,}9)$: ¿cuántas iteraciones para una cifra más? Pulsa «Empezar en el otro vector propio» y avanza hasta $k=50$: en teoría nunca debería moverse.
>
> Arrastra la punta del vector inicial o usa el deslizador.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-lab-6

> **En la práctica.** Casi nadie escribe estos algoritmos: las bibliotecas lineales de NumPy y SciPy llaman a **LAPACK**, cuyas rutinas `getrf` (LU con pivoteo parcial) y `potrf` (Cholesky) son las que hay detrás de `scipy.linalg.lu_factor` y `cho_factor`. En cambio, sí se decide qué llamar: no calcular $A^{-1}$ para resolver un sistema, avisar que la matriz es definida positiva cuando lo es, y mirar $\kappa$ antes de publicar cifras. Y el método de la potencia está en el corazón de **PageRank**, el orden de páginas web que dio origen al buscador de Google: el vector propio dominante de una matriz enorme de enlaces.

*Diagrama: **Qué método usar.** Mapa del capítulo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#13-diagrama-10))

## Ejercicios

**Ejercicio 13.1** ★☆☆. Factoriza $A$ con filas $(2,1)$ y $(6,4)$ sin pivoteo y con pivoteo parcial. Resuelve con $b=(3,10)$.

**Pista.** El multiplicador sin pivoteo es $3$; con pivoteo, sube la fila de $6$.

**Solución.** Sin pivoteo: $L$ con filas $(1,0)$, $(3,1)$ y $U$ con filas $(2,1)$, $(0,1)$. Con pivoteo: $PA$ con filas $(6,4)$, $(2,1)$; $L$ con filas $(1,0)$, $(\tfrac13,1)$ y $U$ con filas $(6,4)$, $(0,-\tfrac13)$. En los dos casos $x=(1,1)$.

**Ejercicio 13.2** ★☆☆. Sin programar: ¿es definida positiva la matriz simétrica con filas $(9,3,0)$, $(3,5,2)$, $(0,2,1)$? Contesta con Cholesky.

**Pista.** Calcula $l_{11}$, $l_{21}$, $l_{22}$, $l_{32}$ y el último radicando.

**Solución.** $l_{11}=3$, $l_{21}=1$, $l_{31}=0$, $l_{22}=2$, $l_{32}=(2-0)/2=1$, y el último radicando es $1-0-1=0$. No es positivo: la matriz es semidefinida, no definida positiva ($\det A=0$).

**Ejercicio 13.3** ★☆☆. Lee esta salida: `cond(A, inf) = 3.2e+10`, residuo relativo en norma infinito `4e-16`. ¿Cuántas cifras de $x$ se pueden garantizar?

**Pista.** Usa la cota con el residuo del [Proposición 13.15](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-residuo).

**Solución.** El error relativo está acotado por $\kappa\cdot$ residuo $\approx1{,}3\cdot10^{-5}$: unas 4 o 5 cifras garantizadas en norma infinito (las componentes mucho menores que la mayor pueden tener menos). Puede haber más, porque es una cota.

**Ejercicio 13.4** ★★☆. Calcula $\kappa_\infty$ de la matriz $\big(\begin{smallmatrix}1&1\\1&1{,}01\end{smallmatrix}\big)$ y encuentra $\delta b$ que alcance casi la cota del [Teorema 13.12](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-cota) con $b=(2;\,2{,}01)$.

**Pista.** $A^{-1}$ tiene filas $(101,-100)$ y $(-100,100)$. Busca $\delta b$ con signos alternados.

**Solución.** $\lVert A\rVert_\infty=2{,}01$ y $\lVert A^{-1}\rVert_\infty=201$, así que $\kappa_\infty\approx404$. Con $\delta b=t(1,-1)$ es $\delta x=t(201,-200)$, $\lVert\delta x\rVert_\infty=201t$; con $\lVert b\rVert_\infty=2{,}01$ y $\lVert x\rVert_\infty=1$ el cociente es $201t/(t/2{,}01)=404{,}01$: la cota se alcanza.

**Ejercicio 13.5** ★★☆. Demuestra que si $A$ es simétrica y tiene factorización $LU$ sin pivoteo y con todos los pivotes positivos, entonces $A=\tilde L\tilde L^T$ con $\tilde L=L\,\operatorname{diag}(\sqrt{u_{kk}})$, y por tanto es definida positiva.

**Pista.** Escribe $U=DM$ con $D$ diagonal y $M$ de diagonal unidad; usa la unicidad de LU.

**Solución.** $A=LDM$ y $A=A^T=M^TDL^T$. $M^T$ es triangular inferior de diagonal unidad y $DL^T$ triangular superior: por la unicidad del [Teorema 13.4](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html#an13-menores) (los pivotes no nulos implican menores no nulos), $L=M^T$. Entonces $A=LDL^T=(L\sqrt D)(L\sqrt D)^T$.

**Ejercicio 13.6** ★★☆. Para $A$ con filas $(4,1)$ y $(2,3)$, escribe $G_J$ y comprueba que el error en norma infinito baja por un factor $6$ cada dos pasos.

**Pista.** Calcula $G_J^2$.

**Solución.** $G_J$ tiene filas $(0,-\tfrac14)$ y $(-\tfrac23,0)$, y $G_J^2=\tfrac16I$. Así $e^{(k+2)}=e^{(k)}/6$. En un solo paso el factor es $\tfrac23$ o $\tfrac14$ según la componente.

**Ejercicio 13.7** ★★★. Sea $A$ simétrica con $\lvert\lambda_1\rvert>\lvert\lambda_2\rvert\ge\dots$ y $q_0$ con $c_1\ne0$. Demuestra que $R(q_k)-\lambda_1=O(\lvert\lambda_2/\lambda_1\rvert^{2k})$.

**Pista.** Usa una base ortonormal de vectores propios y escribe $R$ como promedio de los $\lambda_i$ con pesos.

**Solución.** Con $v_i$ ortonormales, $R(q_k)=\dfrac{\sum c_i^2\lambda_i^{2k+1}}{\sum c_i^2\lambda_i^{2k}}$. Restando $\lambda_1$, el numerador es $\sum_{i\ge2}c_i^2\lambda_i^{2k}(\lambda_i-\lambda_1)$, de orden $\lvert\lambda_2\rvert^{2k}$, y el denominador es al menos $c_1^2\lambda_1^{2k}$.

**Ejercicio 13.8** ★★★. En el laboratorio de la potencia, con $((2,1),(1,2))$ y $q_0=v_2\propto(1,-1)$ el vector nunca se mueve, y con $((4,1),(2,3))$ y $v_2\propto(1,-2)$ sí termina yendo a $v_1$. Explica la diferencia.

**Pista.** Calcula $Aq_0$ a mano en punto flotante: ¿cuáles operaciones son exactas?

**Solución.** En $(2,1;1,2)$ con $q_0=(a,-a)$, $Aq_0=(2a-a,\;a-2a)=(a,-a)$: todas las operaciones son exactas y nunca aparece componente en $v_1$. En $(4,1;2,3)$ con $(a,-2a)$ hay que calcular $3\cdot(-2a)=-6a$, que en general se redondea; ese error crea una componente en $v_1$ del orden de $u$, que crece como $(5/2)^k$ y alcanza el tamaño del vector en unas $40$ iteraciones.

## Con la IA

### Prompt para la IA: Diagnosticar un sistema que sale mal

```
Voy a pegarte el código con que resuelvo un sistema lineal y la salida que me parece rara. Antes de proponer cambios, dime cómo distinguir si es culpa del algoritmo (pivoteo, fórmula inestable) o del problema (mal condicionamiento), y qué dos números me pides que calcule (número de condición y residuo relativo). No reescribas el código hasta que yo te lo pida.
```

### Prompt para la IA: Inventar matrices que engañen

```
Propón tres matrices 3 × 3 para poner a prueba mi intuición: una con determinante muy chico y bien condicionada, una con determinante 1 y mal condicionada, y una diagonal dominante donde Jacobi converja muy despacio. No me des las respuestas: yo calculo κ y ρ y tú las revisas.
```

## La idea clave

**El número de condición dice cuántas cifras se pueden perder; el pivoteo evita perder más.** LU con pivoteo o Cholesky dan una solución exacta de un sistema casi igual al pedido; si ese sistema es sensible, no hay algoritmo que lo salve.

## Pruébate

### Pruébate

- **¿Cuántas operaciones cuesta aproximadamente una factorización LU y cuántas una de Cholesky?**
  Respuesta: $\tfrac23n^3$ y $\tfrac13n^3$.
- **¿Por qué el pivote $\varepsilon=10^{-17}$ destruye la solución, si la matriz está bien condicionada?**
  Respuesta: El multiplicador $10^{17}$ hace que los datos de la segunda fila se pierdan por absorción: es un defecto del algoritmo.
- **El residuo de tu solución es $10^{-16}$. ¿Es buena?**
  Respuesta: Solo si $\kappa$ es moderado; el error puede ser hasta $\kappa$ veces el residuo relativo.
- **¿Cómo se sabe, sin determinantes, que una matriz simétrica no es definida positiva?**
  Respuesta: Cholesky se topa con un radicando que no es positivo.
- **¿Cuándo convergen Jacobi y Gauss-Seidel desde cualquier inicio?**
  Respuesta: Exactamente cuando el radio espectral de su matriz de iteración es menor que $1$.
- **¿Qué fija la velocidad del método de la potencia?**
  Respuesta: El cociente $\lvert\lambda_2/\lambda_1\rvert$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el pivoteo completo y por qué casi nunca se usa?
2. ¿Qué hace el gradiente conjugado y por qué pide una matriz simétrica definida positiva?
3. ¿Cómo se estima $\kappa$ sin calcular $A^{-1}$?
   Pista: la rutina de LAPACK que estima el número de condición.
4. ¿Qué es el refinamiento iterativo y cómo puede recuperar cifras usando más precisión para el residuo?
5. ¿Por qué PageRank agrega un «factor de amortiguación» antes de aplicar el método de la potencia?

## Para saber más

### Para saber más

- [Condition number](https://en.wikipedia.org/wiki/Condition_number) · definición, normas y ejemplos (en inglés).
- [LU decomposition](https://en.wikipedia.org/wiki/LU_decomposition) · variantes, pivoteo e historia (en inglés).
- [Cholesky decomposition](https://en.wikipedia.org/wiki/Cholesky_decomposition) · algoritmos, estabilidad y aplicaciones (en inglés).
- [Gauss–Seidel method](https://en.wikipedia.org/wiki/Gauss%E2%80%93Seidel_method) · condiciones de convergencia y ejemplos (en inglés).
- [Power iteration](https://en.wikipedia.org/wiki/Power_iteration) · el método y sus usos, incluido PageRank (en inglés).
- [scipy.linalg.lu_factor](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.lu_factor.html) · documentación de la factorización usada en la práctica (en inglés).
- [LAPACK](https://www.netlib.org/lapack/) · la biblioteca que hay debajo (en inglés).
