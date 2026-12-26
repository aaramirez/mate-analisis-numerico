---
titulo: "Representación en punto flotante y error de redondeo"
curso: "Análisis numérico"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Representación en punto flotante y error de redondeo

*Para la máquina, 0,1 + 0,2 no es 0,3, sumar en otro orden cambia el resultado y una serie que crece sin límite se detiene. No son fallos: son las reglas de una aritmética con un número finito de cifras. Este capítulo describe esos números (el estándar IEEE 754), acota el error de cada redondeo con una sola constante, u, y usa esa cota para analizar y arreglar la operación más repetida del cálculo: la suma.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html.

El material de Matemática está en proceso de curado: puede tener errores.

Escribe en cualquier intérprete de Python `0.1 + 0.2 == 0.3` y contesta `False`: la suma da $0{,}30000000000000004$. Prueba `(1e16 + 1) - 1e16` y obtienes $0{,}0$; prueba `(1e16 - 1e16) + 1` y obtienes $1{,}0$. Son las mismas tres cifras en otro orden. Y si sumas $0{,}1$ un millón de veces, en un bucle corriente, sale $100000{,}0000013329$ en lugar de $100\,000$.

Nada de esto es un defecto del procesador: es lo que pasa cuando los números reales, que son infinitos, se guardan con una cantidad fija de bits. El [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html) separó los errores de un cálculo; aquí se estudia uno de ellos, el **redondeo** (*round-off*), con precisión suficiente para demostrar cuánto puede pesar.

## Sistemas de punto flotante: base, mantisa, exponente y el conjunto de números de máquina

> **Imagínalo así.** Una regla que solo tiene marcas, y cuyas marcas no están repartidas por igual: muy juntas cerca de cero y cada vez más separadas al alejarse. Medir con ella es elegir la marca más cercana. El error de la elección no es fijo en milímetros, sino, más o menos, una misma fracción de la longitud medida: fino para lo pequeño, grueso para lo enorme.

La notación científica ya es la idea: $-6{,}022\cdot10^{23}$ tiene un **signo**, unas cifras (la **mantisa**, *mantissa* o *significand*) y un **exponente** (*exponent*). Fijando cuántas cifras y qué exponentes se permiten, queda un conjunto finito.

**Definición 2.1** (sistema de punto flotante). Sean una **base** $\beta\ge2$, una **precisión** $p\ge1$ (número de dígitos de la mantisa) y dos enteros $e_{\min}\le e_{\max}$. El **sistema de punto flotante** (*floating-point system*) $F(\beta,p,e_{\min},e_{\max})$ está formado por el cero y por los números

$$
\begin{aligned}
x&=\pm\,(d_0{,}d_1\dots d_{p-1})_\beta\cdot\beta^{e},\\
0&\le d_i\le\beta-1,\quad d_0\ne0,\\
e_{\min}&\le e\le e_{\max}.
\end{aligned}
$$

La condición $d_0\ne0$ se llama **normalización** (*normalization*) y hace que cada número tenga una sola escritura. Sus elementos son los **números de máquina** (*machine numbers*).

En base 2 el dígito $d_0\ne0$ solo puede ser $1$, así que no hace falta guardarlo: es el **bit implícito** (*implicit bit*). En este curso $p$ lo cuenta; por eso la doble precisión (*double precision*) tiene $p=53$ aunque guarda $52$ bits.

*Diagrama: **El sistema de juguete** $\beta=2$, $p=3$, exponentes de $-1$ a $2$: sus $16$ números positivos, de $0{,}5$ a $7$. En cada tramo $[2^e,2^{e+1})$ hay cuatro, separados $2^{e-2}$; al pasar al tramo siguiente el hueco se duplica. Entre $0$ y $0{,}5$ no hay ninguno.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-diagrama-1))

**Teorema 2.2** (cuántos números tiene el sistema). El sistema $F(\beta,p,e_{\min},e_{\max})$ tiene exactamente

$$
2\,(\beta-1)\,\beta^{p-1}\,(e_{\max}-e_{\min}+1)+1
$$

elementos. En $[\beta^e,\beta^{e+1})$, los consecutivos distan $\beta^{e-p+1}$.

**Demostración · [Teorema 2.2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-cuantos).** Para cada signo y cada exponente, el dígito $d_0$ tiene $\beta-1$ opciones (no puede ser $0$) y cada uno de los otros $p-1$ dígitos tiene $\beta$: hay $(\beta-1)\beta^{p-1}$ mantisas. Ningún número se cuenta dos veces: la mantisa normalizada está en $[1,\beta)$, así que $\lvert x\rvert\in[\beta^e,\beta^{e+1})$, y números de exponentes distintos caen en intervalos disjuntos; con el mismo exponente, mantisas distintas dan números distintos. Multiplicando por $2$ signos y por $e_{\max}-e_{\min}+1$ exponentes, y sumando el cero, sale la fórmula. Dentro de un intervalo, dos mantisas consecutivas difieren en una unidad del último dígito, $\beta^{-(p-1)}$, y al multiplicar por $\beta^e$ quedan separadas $\beta^{e-p+1}$.

∎

En el sistema de juguete, $2\cdot1\cdot4\cdot4+1=33$ números. La doble precisión tiene la misma estructura con $p=53$: cerca de $1{,}84\cdot10^{19}$ valores distintos, muchísimos pero finitos, y repartidos de modo muy desigual.

> **Laboratorio interactivo: La recta de los números de máquina: cambia la base, los dígitos de la mantisa y el rango del exponente y mira cómo se reparten y dónde quedan los huecos**
>
> Empieza con el sistema de juguete. Sube $p$ y mira los huecos cerrarse dentro de cada tramo; baja $e_{\min}$ y mira llenarse la zona cercana a cero; usa «parte de la recta a mirar» para acercarte. El punto $x$ se redondea al número de máquina más cercano, y abajo se ve su error relativo frente a la cota $u$. Marca «con subnormales» (*subnormal numbers*) para adelantar la última sección.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-lab-1

## El estándar IEEE 754: precisión simple y doble, ceros con signo, infinitos y NaN

Antes de 1985 cada fabricante tenía su aritmética, y un mismo programa daba resultados distintos en cada máquina. El estándar **IEEE 754** (*IEEE Standard for Floating-Point Arithmetic*), publicado en 1985 y revisado en 2008 y 2019, fija los formatos, cómo redondear y qué hacer en los casos raros. Los procesadores actuales y las **GPU** (*Graphics Processing Units*, procesadores gráficos) lo siguen en sus formatos principales. Los binarios más usados son:

| Formato | $p$ | Máximo | $\varepsilon$ |
|---|---|---|---|
| **binary64** (doble, *double*) | 53 | $1{,}8\cdot10^{308}$ | $2{,}2\cdot10^{-16}$ |
| **binary32** (simple, *single*) | 24 | $3{,}4\cdot10^{38}$ | $1{,}2\cdot10^{-7}$ |
| **binary16** (media, *half*) | 11 | $65504$ | $9{,}8\cdot10^{-4}$ |
| **bfloat16** (no es de IEEE 754) | 8 | $3{,}4\cdot10^{38}$ | $7{,}8\cdot10^{-3}$ |

Los exponentes van de $-1022$ a $1023$ en doble, de $-126$ a $127$ en simple y en `bfloat16`, y de $-14$ a $15$ en media. El reparto de los bits se ve en la figura siguiente.

En NumPy son `float64` (el de `float` en Python), `float32` y `float16`; `bfloat16` lo ofrecen bibliotecas de aprendizaje automático como PyTorch.

*Diagrama: **Los mismos tres campos.** Signo, exponente y fracción en cuatro formatos. Más bits de exponente dan más alcance; más bits de fracción, más cifras. `bfloat16` conserva el alcance de la precisión simple sacrificando cifras.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-diagrama-2))

El exponente se guarda **sesgado** (*biased*): en lugar de $e$ se almacena el entero sin signo $E=e+1023$ (en doble). Así se evita un signo aparte. Los dos valores extremos de $E$, todo ceros y todo unos, quedan reservados. Para $1\le E\le2046$ el número es

$$
x=(-1)^s\,(1{,}f)_2\cdot2^{E-1023},
$$

donde $f$ son los $52$ bits guardados.

*Diagrama: **Cómo se leen 64 bits.** Primero el exponente: los valores reservados señalan infinitos, NaN, ceros y subnormales; los demás son números normales.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-diagrama-3))

**Ejemplo 2.3** (0,1 no existe en binario). En base 2, $0{,}1=0{,}000110011001100\ldots_2$: la expansión es periódica y no termina, como $\tfrac13=0{,}333\ldots$ en base 10. La doble precisión guarda el número de máquina más cercano, que es

$$
\frac{3602879701896397}{2^{55}}\approx0{,}1000000000000000055511
$$

(el laboratorio y la práctica muestran sus $55$ decimales). Tiene los bits `0x3fb999999999999a`. Lo mismo ocurre con $0{,}2$ y $0{,}3$: cada literal se redondea al leerlo, antes de operar. Por eso $0{,}1+0{,}2$ y $0{,}3$ acaban en dos números de máquina vecinos pero distintos.

> **Laboratorio interactivo: Decodificador IEEE 754: escribe un número y mira sus 64 bits separados en signo, exponente y mantisa, con el número de máquina vecino a cada lado**
>
> Arranca con $0{,}1$: el valor exacto guardado no es $0{,}1$. Compara «0,1 + 0,2» con «0,3» y cuenta en cuántos bits difieren. Con $10^{16}$ mira cuánto distan los vecinos. Los botones de vecino avanzan de número de máquina en número de máquina; cambia a simple y repite.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-lab-2

### Ceros con signo, infinitos y NaN

Los patrones reservados dan a la aritmética valores que no son números corrientes. Hay **dos ceros**, $+0$ y $-0$ (*signed zeros*), que se distinguen por el bit de signo. Hay dos **infinitos** (*infinity*), $+\infty$ y $-\infty$, a donde van a parar los resultados demasiado grandes. Y hay **NaN** (*Not a Number*, «no es un número»), que representa un resultado sin sentido. La ventaja es que el programa no tiene que detenerse: el valor especial viaja por el cálculo y avisa al final. Antes de leer las reglas, apuesta.

> **Laboratorio interactivo: El zoológico de los especiales: combina 0, −0, ∞ y NaN con las cuatro operaciones en una tabla, predice cada resultado y luego destápalo**
>
> Toca una casilla, elige tu predicción y comprueba. Empieza por $1\div(-0)$, $\infty-\infty$ y $0\cdot\infty$. Al final destapa toda la tabla de cada operación y busca el patrón.
>
> Toca una casilla (fila = a, columna = b), elige tu predicción y mira si acertaste.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-lab-3

Las reglas salen de pensar en límites. Un resultado que tendría un límite claro con signo lo conserva: $1/(+0)=+\infty$ y $1/(-0)=-\infty$. Las **formas indeterminadas** de Cálculo ($\infty-\infty$, $0\cdot\infty$, $0/0$, $\infty/\infty$) dan NaN. Y NaN se contagia: las cuatro operaciones con un NaN dan NaN. Además:

- $-0=+0$ es **verdadero** al compararlos, aunque se distingan al dividir.
- NaN no es igual a nada, ni a sí mismo: `x != x` es verdadero solo si $x$ es NaN.
- En Python, `1.0/0.0` **lanza un error** en vez de dar $\infty$; NumPy sigue IEEE 754, devuelve `inf` y avisa.

## El épsilon de máquina y la cota del error relativo de redondeo

La máquina no puede guardar $x$; guarda $fl(x)$, su **redondeo** (*rounding*). El modo por defecto de IEEE 754 es **redondear al más cercano** (*round to nearest*) y, en los empates exactos, al vecino cuya última cifra de la mantisa es par (*ties to even*), para no sesgar siempre hacia el mismo lado.

*Diagrama: **Redondear es elegir el vecino más cercano.** El error nunca supera la mitad del hueco entre los dos vecinos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-diagrama-4))

**Definición 2.4** (épsilon de máquina y unidad de redondeo). El **épsilon de máquina** (*machine epsilon*) es la distancia entre $1$ y el siguiente número de máquina, $\varepsilon=\beta^{1-p}$. La **unidad de redondeo** (*unit roundoff*) es $u=\tfrac12\beta^{1-p}=\varepsilon/2$.

En doble, $\varepsilon=2^{-52}\approx2{,}22\cdot10^{-16}$ y $u=2^{-53}\approx1{,}11\cdot10^{-16}$; en simple, $\varepsilon=2^{-23}\approx1{,}19\cdot10^{-7}$. Cuidado al leer: **otros libros y programas llaman épsilon a $u$**. En este curso $\varepsilon=2\,u$, y `np.finfo(float).eps` es $\varepsilon$. En cifras decimales, $-\log_{10}u\approx15{,}95$: unas dieciséis cifras.

**Teorema 2.5** (cota del error relativo de redondeo). Sea $x\ne0$ un real con $\beta^{e_{\min}}\le\lvert x\rvert$ y $\lvert x\rvert$ no mayor que el mayor número del sistema. Con redondeo al más cercano,

$$
fl(x)=x\,(1+\delta),\qquad\lvert\delta\rvert\le u .
$$

**Demostración · [Teorema 2.5](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-redondeo).** Basta $x>0$, porque el sistema es simétrico. Sea $e$ el entero con $\beta^e\le x<\beta^{e+1}$. En $[\beta^e,\beta^{e+1}]$ los números de máquina están separados $h=\beta^{e-p+1}$ (teorema [Teorema 2.2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-cuantos)), y el extremo $\beta^{e+1}$ también lo es si $e<e_{\max}$; si $e=e_{\max}$, como $x$ no pasa del mayor número, $b$ es a lo sumo ese número. Así, $x$ está entre dos vecinos consecutivos $a\le x\le b$ con $b-a=h$, y el más cercano cumple $\lvert fl(x)-x\rvert\le h/2$. Como $x\ge\beta^e$,

$$
\frac{\lvert fl(x)-x\rvert}{x}\le\frac{\tfrac12\beta^{e-p+1}}{\beta^e}=\tfrac12\beta^{1-p}=u .
$$

Tomando $\delta=(fl(x)-x)/x$ queda la fórmula.

∎

La cota es un **error relativo**: no depende del tamaño de $x$. El hueco absoluto sí: es $2{,}2\cdot10^{-16}$ junto a $1$ y es $2$ junto a $10^{16}$.

*Diagrama: **El hueco relativo.** El cociente hueco$/x$ en doble salta a $\varepsilon$ en cada potencia de $2$ y baja hasta $\varepsilon/2$ antes del siguiente salto. Por eso la cota de $\delta$ es $u$, la mitad del mayor valor.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-diagrama-5))

**Ejemplo 2.6** (el primer entero que no cabe). Todos los enteros hasta $2^{53}=9\,007\,199\,254\,740\,992$ son números de máquina en doble. El siguiente, $2^{53}+1$, necesita $54$ bits y cae justo en el medio de $2^{53}$ y $2^{53}+2$: se redondea al par, $2^{53}$. Por eso `2.0**53 + 1 == 2.0**53` es `True`. Los sistemas que guardan identificadores como números de doble precisión, como JavaScript, pierden unidades a partir de ahí.

## El modelo de la aritmética: fl(x ∘ y) = (x ∘ y)(1 + δ) con |δ| ≤ u

La suma exacta de dos números de máquina casi nunca es de máquina. IEEE 754 exige que $+,-,\times,\div$ y la raíz cuadrada se calculen **como si** se hiciera la operación exacta y después se redondeara (**redondeo correcto**, *correct rounding*). De ahí sale el modelo que se usa en todo el análisis.

**Teorema 2.7** (modelo estándar de la aritmética). Sean $x,y$ números de máquina y $\circ\in\{+,-,\times,\div\}$, con $y\ne0$ si se divide. Si no hay desbordamiento (*overflow*) ni subdesbordamiento (*underflow*),

$$
fl(x\circ y)=(x\circ y)(1+\delta),\qquad\lvert\delta\rvert\le u,\tag{2.1}
$$

y lo mismo $fl(\sqrt x)=\sqrt x\,(1+\delta)$ para $x\ge0$.

**Demostración · [Teorema 2.7](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-modelo).** Por el redondeo correcto, el resultado de máquina es $fl(z)$ con $z$ el resultado exacto de la operación. El teorema [Teorema 2.5](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-redondeo) aplicado a $z$ da $fl(z)=z(1+\delta)$ con $\lvert\delta\rvert\le u$. Si $z=0$, el resultado es $0$ y la igualdad vale con $\delta=0$.

∎

El modelo no promete lo mismo para `sin`, `exp` o `pow`: las bibliotecas suelen acertar con error de poco más de medio hueco, pero el estándar no lo obliga.

**Ejemplo 2.8** (un δ que destruye una raíz). La raíz pequeña de $x^2+10^8x+1=0$ con la fórmula de siempre es $(-b+\sqrt{b^2-4})/2$ (ver el [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)). En doble, $b^2=10^{16}$ y $b^2-4=9999999999999996$ son exactos; la raíz cuadrada verdadera es $10^8-2\cdot10^{-8}$, pero junto a $10^8$ los números de máquina distan $1{,}49\cdot10^{-8}$, así que se redondea a $99999999{,}99999999$ (impreso con 16 cifras). La resta es exacta y deja $-1{,}49\cdot10^{-8}$, que dividido por $2$ da $-7{,}45\cdot10^{-9}$ en vez de $-10^{-8}$: error relativo del $25\,\%$. Cada operación cumplió el modelo; lo que arruina el resultado es que la resta deja a la vista el único $\delta$ de la raíz.

La resta de números cercanos, en efecto, no introduce error: es exacta.

**Teorema 2.9** (Sterbenz). Sean $x,y$ números de máquina positivos (del sistema con subnormales) con $y/2\le x\le2y$. Entonces $x-y$ es un número de máquina: la resta se calcula sin error.

**Demostración · [Teorema 2.9](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-sterbenz).** Por simetría, sea $y\le x\le 2y$ (si $x<y$, entonces $x\le y\le2x$ y se cambian los papeles). Escribe cada número como un entero por una potencia: $x=M_x\beta^{e_x-p+1}$ e $y=M_y\beta^{e_y-p+1}$, con $0<M<\beta^p$ y $e_x\ge e_y$ porque $x\ge y$. Entonces $x-y$ es un múltiplo entero de $q=\beta^{e_y-p+1}$, digamos $x-y=Kq$, con $K\ge0$. Como $x\le2y$, $Kq=x-y\le y=M_yq$, así que $K\le M_y<\beta^p$. Un múltiplo $Kq$ con $K<\beta^p$ y $q\ge\beta^{e_{\min}-p+1}$ es representable (normalizado, o subnormal si es muy pequeño).

∎

La **cancelación catastrófica** (*catastrophic cancellation*) del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html) no es un error de la resta: esta es exacta, pero conserva los errores que sus operandos ya traían, y al quedar un resultado pequeño esos errores pasan a ser grandes en términos relativos.

Encadenando operaciones aparecen productos $(1+\delta_1)(1+\delta_2)\cdots$. Se resumen con una sola letra:

**Lema 2.10** (acumulación de factores). Si $\lvert\delta_i\rvert\le u$ para $i=1,\dots,n$ y $nu<1$, entonces $\prod_{i=1}^n(1+\delta_i)=1+\theta_n$ con $\lvert\theta_n\rvert\le\gamma_n=\dfrac{nu}{1-nu}$.

**Demostración · [Lema 2.10](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-gamma).** Primero, $\lvert\prod(1+\delta_i)-1\rvert\le(1+u)^n-1$: al desarrollar el producto y restar $1$, cada término es un producto de $\delta_i$ cuyo módulo es a lo sumo el término correspondiente de $(1+u)^n-1$. Segundo, $(1+u)^n-1=\sum_{k=1}^n\binom nk u^k\le\sum_{k=1}^n (nu)^k\le\sum_{k\ge1}(nu)^k=\dfrac{nu}{1-nu}$, usando $\binom nk\le n^k$ y $nu<1$.

∎

Para $nu$ pequeño, $\gamma_n=nu+O(u^2)$.

**Observación 2.11** (El hilo). En el [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html) se sumó la serie de $\Phi$. Aquí el modelo explica un detalle: $1-\Phi(10)\approx7{,}6\cdot10^{-24}$ es mucho menor que $u$, así que en doble $\Phi(10)$ **es** $1{,}0$. Si interesa la cola, hay que calcular $1-\Phi$ directamente y no restar.

## La suma deja de ser asociativa: el orden de los sumandos importa

La suma de máquina **sí es conmutativa** ($fl(x+y)=fl(y+x)$, salvo NaN), pero **no asociativa**, porque cada par de paréntesis redondea en momentos distintos.

*Diagrama: **Los mismos tres números, dos resultados.** El $1$ se pierde si se suma a $-10^{16}$, porque allí los números de máquina distan $2$; se salva si los dos números grandes se cancelan primero.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-diagrama-6))

Lo mismo pasa a menor escala: `(0.1 + 0.2) + 0.3` da $0{,}6000000000000001$ y `0.1 + (0.2 + 0.3)` da $0{,}6$. Tampoco vale siempre la distributiva: `100*(0.1+0.2)` es $30{,}000000000000004$ y `100*0.1 + 100*0.2` es $30{,}0$.

**Teorema 2.12** (error de la suma recursiva). Sea $s=x_1+\dots+x_n$ con $x_i$ de máquina y $(n-1)u<1$, y sea $\hat s$ lo que resulta de sumar de izquierda a derecha. Sin desbordamiento ni subdesbordamiento,

$$
\lvert\hat s-s\rvert\le\gamma_{n-1}\sum_{i=1}^n\lvert x_i\rvert=(n-1)\,u\sum_{i=1}^n\lvert x_i\rvert+O(u^2).
$$

**Demostración · [Teorema 2.12](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-suma).** Con $\hat s_1=x_1$ y $\hat s_k=(\hat s_{k-1}+x_k)(1+\delta_k)$, $\lvert\delta_k\rvert\le u$. Deshaciendo la recurrencia,

$$
\hat s=\sum_{i=1}^n x_i\prod_{k=\max(i,2)}^{n}(1+\delta_k).
$$

El producto del sumando $i$ tiene $n-\max(i,2)+1\le n-1$ factores. Por el lema [Lema 2.10](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-gamma) es $1+\theta$ con $\lvert\theta\rvert\le\gamma_{n-1}$. Restando $s=\sum x_i$ y acotando cada $\lvert x_i\theta_i\rvert$ sale la cota.

∎

La demostración dice además **quién paga más**: el primer sumando atraviesa $n-1$ redondeos; el último, uno. Sumando primero los números pequeños, los grandes entran al final, con pocos factores. Por eso con la armónica $\sum1/k$ conviene sumar de $k=n$ hacia atrás. (El orden solo importa cuando los sumandos son distintos: si todos son iguales a $0{,}1$, invertirlo no cambia nada.)

El caso extremo está en la armónica $H_n=\sum_{k=1}^n1/k$. La serie diverge, pero en máquina cada sumando $1/k$ más pequeño que medio hueco de la suma acumulada se pierde al redondear: la suma **deja de moverse**.

### Práctica (en la terminal): El épsilon, 0,1 + 0,2 y la armónica que se detiene

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), con el entorno activado:

```
# Windows
cd $HOME\numerico
.venv\Scripts\activate

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `flotantes.py`.

```
import sys
from decimal import Decimal

import matplotlib.pyplot as plt
import numpy as np

sys.stdout.reconfigure(encoding="utf-8")

eps = np.finfo(float).eps
print("epsilon de máquina (doble):", eps, "= 2**-52:", eps == 2.0**-52)
print("epsilon de máquina (float32):", np.finfo(np.float32).eps)

print("0.1 + 0.2 =", 0.1 + 0.2, "| ¿igual a 0.3?", 0.1 + 0.2 == 0.3)
print("0.1 guardado:", Decimal(0.1))
print("0.3 guardado:", Decimal(0.3))

# La serie armónica en float32: sumar hasta que la suma deje de cambiar
s = np.float32(0.0)
uno = np.float32(1.0)
n = 0
puntos = []
while True:
    n += 1
    nuevo = s + uno / np.float32(n)
    if nuevo == s:
        break
    s = nuevo
    if n & (n - 1) == 0:          # potencias de 2, para el dibujo
        puntos.append((n, float(s)))
print("la suma deja de crecer en el término n =", n, "=", "2**%d" % round(np.log2(n)))
print("valor estancado:", float(s))
print("el término 1/n:", float(uno / np.float32(n)))
print("medio hueco en s:", float(np.spacing(s)) / 2)

k, v = zip(*puntos)
plt.semilogx(k, v, "o-", label="suma en float32")
ks = np.logspace(0, np.log10(k[-1]) + 1, 100)
plt.semilogx(ks, np.log(ks) + 0.5772156649, "--", label="ln n + 0,5772 (lo que debería pasar)")
plt.xlabel("n")
plt.ylabel("suma")
plt.legend()
plt.savefig("armonica.png", dpi=120)
plt.show()
```

2. Ejecútalo (tarda unos segundos).

```
python flotantes.py
```

En esta máquina imprimió esto y guardó `armonica.png`:

```
epsilon de máquina (doble): 2.220446049250313e-16 = 2**-52: True
epsilon de máquina (float32): 1.1920929e-07
0.1 + 0.2 = 0.30000000000000004 | ¿igual a 0.3? False
0.1 guardado: 0.1000000000000000055511151231257827021181583404541015625
0.3 guardado: 0.299999999999999988897769753748434595763683319091796875
la suma deja de crecer en el término n = 2097152 = 2**21
valor estancado: 15.403682708740234
el término 1/n: 4.76837158203125e-07
medio hueco en s: 4.76837158203125e-07
```

**Qué observar:** la suma se detiene en $n=2^{21}=2\,097\,152$. Junto a $15{,}4$ los números `float32` distan $2^{-20}$, porque están en $[8,16)$ y $2^{3-23}=2^{-20}$. El término $2^{-21}$ vale justo medio hueco, el empate se resuelve al par y la suma no cambia; los términos siguientes son aún menores. Ese número depende de $\varepsilon$ (aquí $2^{-23}$): con más bits de mantisa la suma se detiene mucho más tarde, pero se detiene.

## Sumar bien: suma por pares y la suma compensada de Kahan

La cota recursiva crece como $n$. Dos ideas la reducen.

La primera es cambiar el árbol. La **suma por pares** (*pairwise summation*) suma la primera mitad, suma la segunda mitad y luego las dos, recursivamente.

*Diagrama: **Profundidad contra cadena.** En la recursiva el primer número atraviesa $n-1$ sumas; por pares cada uno atraviesa $\lceil\log_2n\rceil$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-diagrama-7))

**Teorema 2.13** (error de la suma por pares). Si $\hat s$ es la suma por pares de $n$ números de máquina y $\lceil\log_2n\rceil u<1$, entonces $\lvert\hat s-s\rvert\le\gamma_{\lceil\log_2n\rceil}\sum\lvert x_i\rvert$.

**Demostración · [Teorema 2.13](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-pares).** El árbol de sumas tiene profundidad $L=\lceil\log_2n\rceil$: cada nivel reduce a la mitad (redondeando hacia arriba) la cantidad de sumandos. Cada operación redondea con un factor $(1+\delta)$, y cada $x_i$ queda multiplicado por los factores de los nodos que hay en su camino hasta la raíz, a lo sumo $L$. Así $\hat s=\sum x_i(1+\theta_i)$ con $\lvert\theta_i\rvert\le\gamma_L$ (lema [Lema 2.10](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-gamma)), y se resta $s$.

∎

`numpy.sum` usa una suma por pares (en bloques) cuando recorre el arreglo en el orden en que está en memoria; la documentación avisa de que la mejora depende del eje elegido.

La segunda idea es **recuperar lo perdido**. La **suma compensada** (*compensated summation*) de **Kahan** (1965) guarda en una variable $c$ lo que se perdió al redondear, y lo devuelve en la vuelta siguiente.

*Diagrama: **Suma de Kahan.** La línea $c=(t-s)-y$ mide lo perdido; $y=x-c$ se lo devuelve al sumando siguiente. Un compilador que «simplifique» el álgebra ($c=0$) la destruye.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-diagrama-8))

En palabras de pseudocódigo: empieza con $s=0$ y $c=0$; para cada $x$, hace $y=x-c$, $t=s+y$, $c=(t-s)-y$, $s=t$. ¿Por qué $(t-s)-y$ mide lo perdido?

**Lema 2.14** (la parte perdida de una suma). En base $2$, con redondeo al más cercano y sin desbordamiento ni subdesbordamiento, sean $a,b$ de máquina con $\lvert a\rvert\ge\lvert b\rvert$, $s=fl(a+b)$, $z=fl(s-a)$ y $t=fl(b-z)$. Entonces $s+t=a+b$ exactamente.

**Demostración · [Lema 2.14](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-fast2sum).** Por simetría de signos, sea $a>0$. **La resta $z$ es exacta.** Si $b\ge0$, entonces $a\le s\le fl(2a)=2a$, y por Sterbenz (teorema [Teorema 2.9](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-sterbenz)) $s-a$ es de máquina. Si $b<0$ y $-b\ge a/2$, la suma $a+b=a-(-b)$ es exacta por Sterbenz, así que $s=a+b$ y $s-a=b$ es de máquina. Si $b<0$ y $-b<a/2$, entonces $a+b>a/2$; el redondeo respeta el orden y $a/2$ es de máquina, así que $a/2\le s\le a$, y Sterbenz vuelve a dar $s-a$ exacta. En todos los casos $z=s-a$ y $b-z=(a+b)-s$.

**El error $(a+b)-s$ es de máquina.** Sea $q$ el hueco de $b$ (la última unidad de su mantisa). Como $\lvert a\rvert\ge\lvert b\rvert$, $a$ y $b$ son múltiplos de $q$; también $s$, porque o $a+b$ es representable o el hueco de $s$ es un múltiplo de $q$. Luego el error es un múltiplo de $q$. Además, $s$ es el número de máquina más cercano a $a+b$ y $a$ es uno de ellos, así que $\lvert(a+b)-s\rvert\le\lvert(a+b)-a\rvert=\lvert b\rvert$. Un múltiplo de $q$ no mayor que $\lvert b\rvert$ es representable. Por tanto $t=fl(b-z)=(a+b)-s$.

∎

En Kahan, con $\lvert s\rvert\ge\lvert y\rvert$, $t-s$ es la $z$ del lema y $c=(t-s)-y=-\big((s+y)-t\big)$: la parte perdida, con el signo cambiado. Restar $c$ del siguiente sumando la devuelve.

**Teorema 2.15** (cota de la suma de Kahan (se enuncia)). La suma compensada cumple

$$
\lvert\hat s-s\rvert\le\big(2u+O(nu^2)\big)\sum_{i=1}^n\lvert x_i\rvert .
$$

La prueba completa está en el artículo de Goldberg citado al final. La clave es que el factor principal **no crece con $n$**.

*Diagrama: **Tres cotas, en doble.** La recursiva crece como $n$, la de pares como $\log_2n$ y la de Kahan casi no crece. Son **cotas**: el error real suele ser bastante menor, porque los redondeos se compensan en parte.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-diagrama-9))

Kahan no es gratis (cuatro operaciones por sumando) ni infalible: si la suma verdadera es muy pequeña frente a $\sum\lvert x_i\rvert$, ninguna suma hecha en la precisión de trabajo la salva: hay que acumular con más precisión o de forma exacta; y si los sumandos traen error, ni eso, porque el problema está mal condicionado. Python trae además `math.fsum`, que da la suma redondeada correctamente, y desde la versión 3.12 la función `sum` de números flotantes ya compensa, así que para ver el redondeo desnudo hay que escribir el bucle.

> **Laboratorio interactivo: Suma un millón de términos (1/k, o 0,1 repetido) de menor a mayor, de mayor a menor y con Kahan, y mira el error acumulado de cada forma**
>
> Elige la serie, la precisión y $n$, y pulsa «Sumar». El laboratorio suma también por pares. «Mayor a menor» es el orden natural $k=1,2,\dots$; «menor a mayor» empieza por $k=n$. El error se mide contra el valor matemático ($H_n$ o $n/10$), así que con `float32` incluye también el de guardar cada sumando.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-lab-4

## Desbordamiento, subdesbordamiento y números subnormales

El alcance de los exponentes es finito. Si el resultado exacto supera el mayor número, hay **desbordamiento** y en el modo por defecto se obtiene $\pm\infty$. Si queda demasiado cerca de cero, hay **subdesbordamiento**.

*Diagrama: **El mapa de la doble precisión.** A la izquierda, redondeo a cero; luego los subnormales; después los normales, con la cota $u$; a la derecha, infinito. La escala no es proporcional.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-diagrama-10))

El desbordamiento a menudo se evita reordenando. Calcular $\sqrt{x^2+y^2}$ con $x=10^{200}$ da $\infty$ porque $x^2$ desborda, aunque la respuesta cabe de sobra. Con $m=\max(\lvert x\rvert,\lvert y\rvert)$ y la identidad $m\sqrt{(x/m)^2+(y/m)^2}$ no desborda; `math.hypot` ya lo hace.

Entre el menor número normal, $2^{-1022}$, y el cero quedaría un vacío gigantesco comparado con el hueco de los normales vecinos. IEEE 754 lo rellena con **números subnormales** (también llamados *denormal numbers*): $(0{,}f)_2\cdot2^{-1022}$, sin bit implícito, todos separados $2^{-1074}$. Van de $2^{-1074}\approx4{,}9\cdot10^{-324}$ hasta casi $2^{-1022}$.

**Proposición 2.16** (subdesbordamiento gradual). En un sistema con subnormales y base $2$, si $x\ne y$ son de máquina, entonces $fl(x-y)\ne0$.

**Demostración · [Proposición 2.16](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-gradual).** Todo número del sistema es un múltiplo entero del menor subnormal $\mu=2^{e_{\min}-p+1}$. Entonces $x-y$ es un múltiplo entero de $\mu$ distinto de cero, con $\lvert x-y\rvert\ge\mu$. Redondear al más cercano no puede llevarlo a $0$, pues $\mu$ es de máquina y el redondeo respeta el orden.

∎

Sin subnormales, la proposición es falsa: dos números normales distintos podrían restarse y dar $0$, y una prueba `if x != y: z / (x - y)` dividiría por cero. El precio es que los subnormales tienen menos bits, así que la cota $u$ **deja de valer** en ellos.

> **Laboratorio interactivo: Bajo cero: desliza x hacia el menor número normal y mira aparecer los subnormales, perder bits de mantisa uno a uno y caer al cero**
>
> Mueve el exponente $e$ de $x=(\pi/2)\cdot2^e$ hacia la izquierda. Al cruzar $-1022$ la mantisa empieza a perder bits y el error relativo sube; más abajo el número cae a cero. Con «sin subnormales» mira cómo todo lo que no llega al menor normal desaparece de golpe.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#02-lab-5

Con subdesbordamiento, el modelo de [(2.1)](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#eq:an02-modelo) se completa con un término absoluto pequeñísimo: para $\times$ y $\div$, $fl(x\circ y)=(x\circ y)(1+\delta)+\eta$, con $\lvert\delta\rvert\le u$ y $\lvert\eta\rvert\le2^{-1075}$ en doble (la mitad del menor subnormal). Para sumas y restas no hace falta, porque un resultado subnormal de una suma es exacto.

> **En la práctica.** **Dónde vive esto hoy.** Los procesadores y GPU implementan IEEE 754 en hardware; el aprendizaje automático usa `float16` y `bfloat16` porque ocupan la cuarta parte que `float64` y van más rápido, y la [precisión mixta](https://pytorch.org/docs/stable/amp.html) de PyTorch mezcla 16 y 32 bits para no perder cifras donde importan. Al repartir una suma entre hilos o núcleos, el orden de las sumas puede cambiar de una ejecución a otra, y con él los últimos dígitos (ver [Computación paralela](https://aaramirez.github.io/computacion-paralela/temario.html)). Un caso documentado de desbordamiento es el primer vuelo del cohete Ariane 5 en 1996: según el [informe de la comisión de investigación](https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf), el fallo se originó al convertir un número de punto flotante de 64 bits en un entero con signo de 16 bits, que no podía representarlo.

## Ejercicios

**Ejercicio 2.1** ★☆☆. ¿Cuántos números tiene $F(10,3,-2,2)$? ¿Cuánto valen $\varepsilon$, $u$ y su menor número positivo?

**Pista.** Usa el teorema [Teorema 2.2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-cuantos) con $\beta=10$, $p=3$.

**Solución.** $2\cdot9\cdot10^2\cdot5+1=9001$. $\varepsilon=10^{-2}$, $u=0{,}005$. El menor positivo normalizado es $1{,}00\cdot10^{-2}=0{,}01$.

**Ejercicio 2.2** ★☆☆. En $F(10,3,-5,5)$ calcula $(a+b)+c$ y $a+(b+c)$ para $a=1{,}00$ y $b=c=0{,}004$.

**Pista.** Redondea cada resultado parcial a tres cifras.

**Solución.** $a+b=1{,}004\to1{,}00$, y otra vez $1{,}00+0{,}004\to1{,}00$. En cambio $b+c=0{,}008$ es exacto y $1{,}00+0{,}008=1{,}008\to1{,}01$. El valor exacto es $1{,}008$: la segunda forma acierta más.

**Ejercicio 2.3** ★★☆. Python imprime que `1e16 + 3.0` es `1.0000000000000004e+16`. Explícalo, y explica por qué `1e16 + 1.0` da `1e+16`.

**Pista.** Junto a $10^{16}$ el hueco es $2$. Mira la paridad de la mantisa en los empates.

**Solución.** $10^{16}=2\cdot(5\cdot10^{15})$, con mantisa par. $10^{16}+1$ está a mitad de camino entre $10^{16}$ y $10^{16}+2$, y gana el par, $10^{16}$. $10^{16}+3$ está a mitad entre $10^{16}+2$ (mantisa impar) y $10^{16}+4$ (par): gana $10^{16}+4$, que se imprime como $1{,}0000000000000004\cdot10^{16}$.

**Ejercicio 2.4** ★★☆. Demuestra que también $\lvert fl(x)-x\rvert\le u\,\lvert fl(x)\rvert$ cuando $x$ está en el rango normal.

**Pista.** El número $fl(x)$ pertenece a un intervalo $[\beta^e,\beta^{e+1})$ y $\lvert fl(x)\rvert\ge\beta^e$.

**Solución.** Sea $x>0$ y $\beta^e\le x<\beta^{e+1}$. Como en la demostración del teorema [Teorema 2.5](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-redondeo), $\lvert fl(x)-x\rvert\le\tfrac12\beta^{e-p+1}$. El redondeo respeta el orden y $\beta^e$ es de máquina, así que $fl(x)\ge\beta^e$. Dividiendo, $\lvert fl(x)-x\rvert/fl(x)\le\tfrac12\beta^{1-p}=u$.

**Ejercicio 2.5** ★★☆. ¿Cuál es el primer entero positivo que no es un número `float32`? ¿Qué devuelve `np.float32(16777216) + np.float32(1)`?

**Pista.** La precisión simple tiene $p=24$.

**Solución.** $2^{24}+1=16\,777\,217$, que necesita $25$ bits. La suma cae a mitad de camino entre $2^{24}$ y $2^{24}+2$ y se redondea al par, $2^{24}$: devuelve $16\,777\,216$.

**Ejercicio 2.6** ★★☆. Se multiplican $n$ números de máquina de izquierda a derecha, sin desbordamiento ni subdesbordamiento. Demuestra que el error relativo del producto es a lo sumo $\gamma_{n-1}$.

**Pista.** Hay $n-1$ multiplicaciones, cada una con su $\delta$.

**Solución.** $\hat P_1=x_1$ y $\hat P_k=\hat P_{k-1}x_k(1+\delta_k)$, así que $\hat P_n=P\prod_{k=2}^n(1+\delta_k)$. Por el lema [Lema 2.10](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-gamma), el producto es $1+\theta_{n-1}$ con $\lvert\theta_{n-1}\rvert\le\gamma_{n-1}$, y $\lvert\hat P-P\rvert/\lvert P\rvert\le\gamma_{n-1}$.

**Ejercicio 2.7** ★★★. Muestra que el lema [Lema 2.14](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html#an02-fast2sum) falla sin la hipótesis $\lvert a\rvert\ge\lvert b\rvert$, con $a=1$ y $b=10^{16}$.

**Pista.** Calcula $s$, $z$ y $t$ en doble, usando que junto a $10^{16}$ el hueco es $2$ y que $10^{16}-1$ es un empate.

**Solución.** $s=fl(10^{16}+1)=10^{16}$ (empate, gana el par). $z=fl(s-a)=fl(10^{16}-1)$: $10^{16}-1$ está a mitad entre $10^{16}-2$ y $10^{16}$ y gana $10^{16}$. Entonces $t=fl(b-z)=0$, pero la parte perdida era $1$.

**Ejercicio 2.8** ★★★. El cálculo de la longitud de un vector con $x=y=10^{200}$ usa `math.sqrt(x*x + y*y)` y devuelve `inf`. Propón una forma que no desborde y comprueba su resultado.

**Pista.** Saca factor $m=\max(\lvert x\rvert,\lvert y\rvert)$ fuera de la raíz.

**Solución.** $\sqrt{x^2+y^2}=m\sqrt{(x/m)^2+(y/m)^2}$. Con $x=y=10^{200}$, $m=10^{200}$ y queda $10^{200}\sqrt2\approx1{,}4142135623730951\cdot10^{200}$, que cabe. (Para $x=y=0$ hay que tratarlo aparte.) Es lo que hace `math.hypot`.

## Con la IA

### Prompt para la IA: Ponme a prueba: ¿qué imprime la máquina?

```
Dame diez expresiones de Python con números de punto flotante (sumas, comparaciones, infinitos, NaN, ceros con signo y enteros grandes convertidos a float). Yo predigo el resultado de cada una antes de ejecutarlas. Corrige cada respuesta explicando qué regla de IEEE 754 se aplica.
```

### Prompt para la IA: Revisa mi análisis de redondeo

```
Voy a escribir la cota del error de un algoritmo corto (un producto escalar o la evaluación de un polinomio) usando el modelo fl(x∘y) = (x∘y)(1+δ). Señala el primer paso no justificado (por ejemplo, reunir factores sin el lema de acumulación, o olvidar el desbordamiento) sin darme la cota final.
```

## La idea clave

Los reales se cambian por un conjunto finito de números, con huecos proporcionales al tamaño. Redondear cuesta a lo sumo un error relativo $u$, y el modelo $fl(x\circ y)=(x\circ y)(1+\delta)$ convierte todo el análisis en álgebra con factores $(1+\delta)$. De ahí salen la suma que depende del orden, la suma de Kahan y el orden correcto para restar. **Cada operación de punto flotante es exacta salvo un error relativo de a lo sumo $u$: con ese modelo se analiza todo algoritmo.**

## Pruébate

### Pruébate

- **¿Cuántos bits de mantisa guarda la doble precisión y cuánto vale $p$?**
  Respuesta: Guarda 52; $p=53$ porque cuenta el bit implícito.
- **¿En qué se diferencian $\varepsilon$ y $u$?**
  Respuesta: $\varepsilon=2^{-52}$ es la distancia de $1$ al siguiente; $u=\varepsilon/2$ es la cota del error relativo de redondeo.
- **¿Por qué `0.1 + 0.2 != 0.3`?**
  Respuesta: Ni $0{,}1$, ni $0{,}2$ ni $0{,}3$ son números de máquina; cada uno se redondea y las dos cuentas acaban en vecinos distintos.
- **¿La suma de máquina es conmutativa? ¿Y asociativa?**
  Respuesta: Conmutativa sí (salvo NaN), asociativa no.
- **¿Qué pasa al sumar 1 a $2^{53}$ en doble?**
  Respuesta: Queda igual: es un empate y gana el vecino par.
- **¿Qué gana Kahan sobre la suma recursiva?**
  Respuesta: Su cota principal es $2u$, casi independiente de $n$, en lugar de $(n-1)u$.
- **¿Para qué sirven los subnormales?**
  Respuesta: Para que $x\ne y$ implique $x-y\ne0$ (subdesbordamiento gradual), a costa de perder bits.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los modos de redondeo dirigidos (hacia $+\infty$, hacia $-\infty$) y cómo los usa la aritmética de intervalos?
   Pista: busca «interval arithmetic rounding modes».
2. ¿Cómo funciona una operación fusionada multiplicar-sumar (**FMA**, *fused multiply-add*) y qué cambia en los errores de un producto escalar?
   Pista: busca «FMA error».
3. ¿Qué aritmética decimal se usa para el dinero y por qué?
   Pista: busca «decimal floating point» y el módulo `decimal` de Python.
4. ¿Cómo se entrena una red neuronal con **FP8** (*8-bit floating point*, punto flotante de 8 bits) sin que los pesos se desborden?
   Pista: busca «FP8 training loss scaling».

## Para saber más

### Para saber más

- [What Every Computer Scientist Should Know About Floating-Point Arithmetic](https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html) · el artículo clásico de David Goldberg, con la suma de Kahan demostrada
- [IEEE 754](https://en.wikipedia.org/wiki/IEEE_754) · el estándar, sus formatos y sus revisiones, en inglés
- [Kahan summation algorithm](https://en.wikipedia.org/wiki/Kahan_summation_algorithm) · el algoritmo, sus variantes y la suma por pares, en inglés
- [Sterbenz lemma](https://en.wikipedia.org/wiki/Sterbenz_lemma) · cuándo una resta es exacta, en inglés
- [Subnormal number](https://en.wikipedia.org/wiki/Subnormal_number) · el subdesbordamiento gradual, en inglés
- [bfloat16](https://cloud.google.com/tpu/docs/bfloat16) · el formato de 16 bits y por qué se usa en aprendizaje automático, en inglés
- [Floating-Point Arithmetic: Issues and Limitations](https://docs.python.org/3/tutorial/floatingpoint.html) · la guía de la documentación de Python, en inglés
- [numpy.finfo](https://numpy.org/doc/stable/reference/generated/numpy.finfo.html) · los parámetros de cada formato de NumPy, en inglés
- [float.exposed](https://float.exposed/) · un explorador de bits en el navegador
- [Informe del vuelo 501 de Ariane 5](https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf) · el informe público de la comisión, en inglés
