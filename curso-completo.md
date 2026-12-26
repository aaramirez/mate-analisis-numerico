# Análisis numérico

> Calcular con números de máquina y saber cuánto se equivoca el resultado: errores y punto flotante, raíces de ecuaciones, interpolación y aproximación, derivación e integración numéricas, diferencias finitas, sistemas lineales y problemas de valor inicial.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-analisis-numerico/

---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · El error

Antes de calcular hay que saber de dónde vienen los errores, cómo se propagan y qué tan rápido se acercan los métodos a la respuesta.

### 01. Teoría de los errores

Los tipos de error de un cálculo, cómo se miden y por qué un problema mal condicionado no se arregla con un buen algoritmo.

- Del modelo al número: error de modelo, de datos, de truncamiento y de redondeo
- Error absoluto, error relativo y cifras significativas
- Propagación del error en sumas, productos y funciones: la fórmula con la derivada
- Condicionamiento de un problema y estabilidad de un algoritmo: dos cosas distintas
- La cancelación catastrófica: la fórmula cuadrática y cómo reescribirla
- Métodos para estimar errores: cotas a priori, a posteriori y el error hacia atrás
- El hilo del curso: evaluar Φ(x) con la serie de Taylor y mirar dónde falla

**Laboratorios**

- La fórmula cuadrática: mueve b frente a a·c y mira cómo la fórmula de siempre pierde cifras mientras la reescrita no
- El número de condición de una función: arrastra x y mira cuánto se amplifica un error relativo pequeño en f(x)
- Del modelo al número: elige un cálculo de ejemplo, mueve el paso y la precisión y mira una barra que separa el error total en error de modelo, de datos, de truncamiento y de redondeo
- Calculadora de propagación: escribe f(x, y), los valores medidos y sus errores, y mira los pasos con las derivadas parciales hasta la cota del error del resultado
- Error hacia adelante y hacia atrás: mueve el resultado calculado y mira en la recta qué dato exacto lo produce y a qué distancia queda del dato original

**Prácticas**

- Evalúa en Python la serie de Taylor de Φ(x) para x = 1, 5 y 10 sumando términos hasta que no cambie la suma, y compárala con `scipy.special.ndtr`. Qué observar: para x grande los términos alternan, se cancelan y el resultado pierde todas las cifras.

**La idea clave:** El error del resultado es el condicionamiento del problema por la inestabilidad del algoritmo: hay que mirar las dos cosas.

### 02. Representación en punto flotante y error de redondeo

Cómo guarda la máquina los números reales, qué es el épsilon de máquina y qué leyes de la aritmética deja de cumplir.

- Sistemas de punto flotante: base, mantisa, exponente y el conjunto de números de máquina
- El estándar IEEE 754: precisión simple y doble, ceros con signo, infinitos y NaN
- El épsilon de máquina y la cota del error relativo de redondeo
- El modelo de la aritmética: fl(x ∘ y) = (x ∘ y)(1 + δ) con |δ| ≤ u
- La suma deja de ser asociativa: el orden de los sumandos importa
- Sumar bien: suma por pares y la suma compensada de Kahan
- Desbordamiento, subdesbordamiento y números subnormales

**Laboratorios**

- La recta de los números de máquina: cambia la base, los dígitos de la mantisa y el rango del exponente y mira cómo se reparten y dónde quedan los huecos
- Suma un millón de términos (1/k, o 0,1 repetido) de menor a mayor, de mayor a menor y con Kahan, y mira el error acumulado de cada forma
- Decodificador IEEE 754: escribe un número y mira sus 64 bits separados en signo, exponente y mantisa, con el número de máquina vecino a cada lado
- El zoológico de los especiales: combina 0, −0, ∞ y NaN con las cuatro operaciones en una tabla, predice cada resultado y luego destápalo
- Bajo cero: desliza x hacia el menor número normal y mira aparecer los subnormales, perder bits de mantisa uno a uno y caer al cero

**Prácticas**

- Calcula en Python `np.finfo(float).eps`, verifica que 0.1 + 0.2 != 0.3 y suma la serie armónica en `float32` hasta que deje de crecer. Qué observar: en qué término se estanca la suma y por qué ese número depende del épsilon de máquina.

**La idea clave:** Cada operación de punto flotante es exacta salvo un error relativo de a lo sumo u: con ese modelo se analiza todo algoritmo.

### 03. Velocidad de convergencia y error de truncamiento

Medir qué tan rápido se acerca una sucesión a su límite y acelerarla con el método de Aitken y la extrapolación de Richardson.

- Orden de convergencia: lineal, superlineal y cuadrática, y la constante asintótica
- La notación O grande y el error de truncamiento de una fórmula
- Estimar el orden a partir de los datos: el gráfico log-log
- El método Δ² de Aitken: la idea, la fórmula y el teorema de aceleración
- La extrapolación de Richardson: combinar dos pasos para cancelar el término principal del error
- Criterios de parada: cuándo detener una iteración sin conocer el límite
- Los límites de sucesiones y su teoría están en Sucesiones y series; aquí se mide la rapidez

**Laboratorios**

- Tres sucesiones lado a lado (lineal, superlineal y cuadrática): mira cuántas cifras correctas gana cada una por paso
- Aitken en vivo: aplica Δ² a una sucesión lenta y mira la sucesión acelerada llegar al límite en pocos términos
- La notación O en la gráfica: mueve la constante C y mira desde qué h la cota C·h² queda por encima del error real de una fórmula
- El gráfico log-log: elige un método y un rango de pasos, mira los errores alinearse y lee el orden en la pendiente de la recta ajustada
- ¿Cuándo paro? Fija una tolerancia y mira cómo el criterio |xₙ₊₁ − xₙ| < tol detiene una sucesión lenta lejos de su límite verdadero

**Prácticas**

- Acelera en Python la serie de Leibniz para π con Aitken aplicado dos veces y compara el error con el de la serie sin acelerar. Qué observar: cuántos términos ahorras para obtener ocho cifras correctas.

**La idea clave:** Si se conoce la forma del error, se puede restar: Aitken y Richardson convierten una sucesión lenta en una rápida.

## Parte 2 · Ecuaciones no lineales

Encontrar el x que anula una función: métodos que encierran la raíz, métodos que iteran y la teoría que dice cuándo convergen.

### 04. Ecuaciones no lineales de una variable

Bisección, punto fijo, Newton y secante, con su teorema de convergencia y su orden.

- La idea de Newton como tangente y la bisección como intervalos encajados vienen de Cálculo en una variable; aquí, su convergencia
- Bisección: convergencia garantizada y lineal, con la cota del error
- Iteración de punto fijo: el teorema de la contracción en un intervalo, demostrado
- El método de Newton: convergencia cuadrática local, demostrada con Taylor
- Secante y regula falsi: Newton sin derivada y el orden áureo
- Raíces múltiples: por qué Newton se vuelve lineal y cómo corregirlo
- Métodos lentos y rápidos combinados: la idea del método de Brent y el método de Steffensen
- El hilo del curso: el cuantil de la normal, resolviendo Φ(x) = p con Newton

**Laboratorios**

- Newton en la gráfica: arrastra el punto inicial y mira las tangentes acercarse a la raíz, o escapar a otra
- La telaraña del punto fijo: cambia g(x) y el punto inicial y mira cuándo la iteración converge, oscila o diverge según |g′|
- Cuatro métodos frente a la misma ecuación: cifras correctas por iteración en una tabla que se llena paso a paso
- Bisección como juego: predice en qué mitad queda la raíz, mira encogerse el intervalo y compara las iteraciones con la cota log₂((b − a)/tol)
- Raíces múltiples: cambia la multiplicidad m de la raíz y mira cómo Newton pasa de cuadrático a lineal y cómo la corrección xₙ − m·f/f′ lo devuelve a cuadrático
- El cuantil de la normal: elige p y mira a Newton resolver Φ(x) = p, con la tangente de cada paso y la tabla de residuos

**Prácticas**

- Programa en Python bisección, Newton y secante para Φ(x) = 0,975 y compara con `scipy.optimize.brentq` y `scipy.stats.norm.ppf`. Qué observar: el número de evaluaciones de cada método y el orden estimado con los errores sucesivos.

**La idea clave:** Una raíz se encuentra con un método seguro para acercarse y uno rápido para terminar.

### 05. Raíces de polinomios reales

Evaluar con Horner, acotar y separar raíces, deflactar y encontrar raíces complejas con el método de Muller.

- La regla de Horner: evaluar un polinomio y su derivada con n multiplicaciones
- Cotas para las raíces y la regla de los signos de Descartes
- Newton-Horner y la deflación: quitar una raíz encontrada sin perder precisión
- El método de Muller: una parábola por tres puntos y las raíces complejas
- Las raíces como valores propios de la matriz compañera
- El polinomio de Wilkinson: un problema pésimamente condicionado

**Laboratorios**

- El polinomio de Wilkinson: perturba un coeficiente en una parte en mil millones y mira cómo se dispersan las raíces en el plano complejo
- Muller paso a paso: mira la parábola que pasa por los tres últimos puntos y su raíz salir del eje real
- Horner animado: escribe los coeficientes y un x y mira la tabla sintética llenarse columna a columna con el valor del polinomio y el de su derivada
- Cotas y signos: dibuja el polinomio, mira el disco que encierra todas sus raíces y compara los cambios de signo de Descartes con las raíces positivas reales
- La matriz compañera: edita el polinomio y mira la matriz y sus valores propios caer sobre los ceros en el plano complejo
- Deflación en orden: quita las raíces de menor a mayor módulo y de mayor a menor, y compara la precisión de las que quedan

**Prácticas**

- Calcula en Python las raíces de un polinomio de grado 20 con `numpy.roots` y con Muller programado por ti, y compáralas con las exactas de SymPy. Qué observar: qué raíces pierden más cifras y por qué coincide con el condicionamiento.

**La idea clave:** Hallar raíces de un polinomio puede ser un problema mal condicionado: el mejor algoritmo no recupera cifras que los coeficientes ya perdieron.

## Parte 3 · Interpolar y aproximar

Reemplazar una función difícil o una tabla por un polinomio, un trozo de polinomio o una fracción, y acotar lo que se pierde.

### 06. Interpolación polinómica: Lagrange y Newton

Existencia y unicidad del polinomio interpolante, sus dos formas de escribirlo y la fórmula del error.

- El problema de interpolar: n + 1 puntos y un polinomio de grado n
- Existencia y unicidad, demostradas con la matriz de Vandermonde
- La forma de Lagrange y la forma baricéntrica
- La forma de Newton y las diferencias divididas
- El error de interpolación: el teorema con el término f⁽ⁿ⁺¹⁾(ξ), demostrado
- Redes equiespaciadas: las fórmulas de Newton hacia adelante y hacia atrás
- El fenómeno de Runge y los nodos de Chebyshev
- Interpolación inversa: buscar el x de un valor dado de la tabla

**Laboratorios**

- Arrastra los nodos de interpolación y mira el polinomio y la curva de error cambiar en vivo
- Runge contra Chebyshev: sube el grado con nodos equiespaciados y con nodos de Chebyshev y compara el error máximo
- Diferencias divididas: agrega puntos uno a uno y mira la tabla crecer en diagonal y el polinomio de Newton cambiar solo en su último término
- Vandermonde frente a baricéntrica: sube el número de nodos y compara el número de condición de la matriz con la estabilidad de la fórmula baricéntrica
- El término del error: mueve x entre los nodos y mira el producto ∏(x − xᵢ) y la cota con f⁽ⁿ⁺¹⁾ encerrar el error real
- Interpolación inversa: elige un valor de la tabla de Φ, intercambia los ejes y mira la estimación del x frente al verdadero según cuántos puntos uses

**Prácticas**

- Interpola en Python una tabla de Φ(x) en [−8, 8] con 5, 10 y 20 nodos usando `scipy.interpolate.BarycentricInterpolator` y grafica el error. Qué observar: con nodos equiespaciados el error crece en los bordes al subir el grado y con nodos de Chebyshev no.

**La idea clave:** El error de interpolar depende de la función y de dónde se ponen los nodos: los nodos se pueden elegir.

### 07. Interpolación de Hermite, splines cúbicos y dos variables

Interpolar también las derivadas, unir polinomios de grado bajo con suavidad y llevar la idea a tablas de dos entradas.

- Interpolación de Hermite: valores y derivadas, con diferencias divididas repetidas
- Interpolación segmentaria lineal y su error
- Splines cúbicos: condiciones de continuidad y el sistema tridiagonal
- Splines natural, sujeto y no-nudo: qué condición de borde elegir
- La propiedad de mínima curvatura del spline natural, demostrada
- Interpolación en dos variables: bilineal sobre una rejilla y tablas de doble entrada

**Laboratorios**

- El junquillo del dibujante: arrastra los puntos y compara el polinomio de grado alto con el spline cúbico que pasa por ellos
- Cambia la condición de borde del spline y mira cómo se mueve la curva cerca de los extremos y cerca del centro
- Hermite contra Lagrange: fija valores y pendientes en tres puntos, arrastra las pendientes y mira cómo Hermite las respeta y Lagrange no
- El sistema tridiagonal: mueve un solo dato y mira cambiar todos los momentos del spline, con la matriz y su solución a la vista
- Bilineal sobre una rejilla: arrastra el punto dentro de una celda de una tabla de doble entrada y mira los cuatro pesos y el valor interpolado

**Prácticas**

- Ajusta en Python `scipy.interpolate.CubicSpline` con bordes natural y sujeto a una tabla de tasas por edad y compara las segundas derivadas. Qué observar: dónde se nota la diferencia entre las dos condiciones de borde.

**La idea clave:** Muchos polinomios de grado bajo bien pegados aproximan mejor que uno solo de grado alto.

### 08. Teoría de la aproximación: la norma cuadrática

La mejor aproximación en la norma cuadrática, discreta y continua, y los polinomios ortogonales que la hacen estable.

- Aproximar no es interpolar: normas, la mejor aproximación y su existencia
- El teorema de Weierstrass y la demostración con polinomios de Bernstein
- Mínimos cuadrados discretos: las ecuaciones normales y su mal condicionamiento
- Mínimos cuadrados continuos y la matriz de Hilbert
- Polinomios ortogonales: Gram-Schmidt, la recurrencia de tres términos, Legendre y Chebyshev
- El error de la aproximación y la desigualdad de Bessel
- Las inversas generalizadas y la geometría del ajuste están en Álgebra lineal avanzada; el modelo estadístico, en Modelos lineales

**Laboratorios**

- Polinomios de Bernstein: sube n y mira cómo la aproximación se pega, despacio, a una función continua con esquinas
- Ajusta una nube de puntos con polinomios de grado creciente en la base de monomios y en la de Legendre, y mira el número de condición de cada sistema
- Gram-Schmidt animado: ortogonaliza 1, x, x², x³ en [−1, 1] paso a paso y mira aparecer los polinomios de Legendre
- La matriz de Hilbert: sube n y mira el número de condición dispararse y la solución calculada de Hc = b alejarse de la verdadera
- Bessel en barras: agrega coeficientes de Legendre uno a uno y mira la suma de sus cuadrados acercarse a ‖f‖² mientras baja el error

**Prácticas**

- Construye en Python la matriz de Hilbert de orden 2 a 14 y calcula su número de condición con `numpy.linalg.cond`, luego ajusta con `numpy.polynomial.legendre.legfit`. Qué observar: cuántas cifras se pierden con monomios y cuántas con Legendre.

**La idea clave:** Una base ortogonal convierte un sistema mal condicionado en cálculos independientes, uno por coeficiente.

### 09. Aproximación uniforme, economización de Chebyshev y aproximantes de Padé

La mejor aproximación en la norma infinita, cómo recortar una serie sin perder precisión y las fracciones racionales que usan las bibliotecas.

- La norma infinita y la mejor aproximación uniforme
- El teorema de equioscilación de Chebyshev
- El caso discreto: aproximación minimax sobre una tabla
- La propiedad minimal de los polinomios de Chebyshev, demostrada
- Economización de Chebyshev: cortar una serie de potencias con error controlado
- Aproximación racional de Padé: el sistema de coeficientes y sus polos
- El hilo del curso: las aproximaciones racionales de Φ(x) que traen las bibliotecas

**Laboratorios**

- Equioscilación: mueve los coeficientes de un polinomio y mira la curva de error hasta que toque n + 2 veces el máximo con signos alternos
- Taylor, Chebyshev y Padé del mismo orden para eˣ y para Φ(x): compara las tres curvas de error en un intervalo
- Minimax discreto: arrastra los puntos de una tabla pequeña y mira la recta minimax moverse hasta equilibrar tres errores máximos con signos alternos
- El polinomio más plano: dibuja un polinomio mónico de grado n, predice si le gana al de Chebyshev en norma infinita y compruébalo
- Economización: corta la serie de Taylor de eˣ, cambia el término más alto por su expresión en Chebyshev y mira el error subir poco mientras baja el grado
- Padé y sus polos: sube el orden del aproximante racional y mira los polos acercarse o alejarse del intervalo de trabajo

**Prácticas**

- Calcula en Python el aproximante de Padé [3/3] de eˣ con `scipy.interpolate.pade` y compáralo con la serie de Taylor de grado 6. Qué observar: dónde gana cada uno y qué pasa cerca de los polos del aproximante.

**La idea clave:** La mejor aproximación uniforme reparte el error por igual: el error equioscila.

## Parte 4 · Derivar, integrar y sumar

Las fórmulas que reemplazan el límite por una cuenta finita, con su error y la forma de mejorarlo.

### 10. Derivación numérica

Fórmulas de diferencias a partir de la interpolación y el equilibrio entre el error de truncamiento y el de redondeo.

- Derivar el polinomio interpolante: fórmulas hacia adelante, hacia atrás y centradas
- El error de truncamiento de cada fórmula
- El dilema del paso h: si es grande trunca, si es pequeño redondea
- El paso óptimo y la curva en V del error
- Richardson aplicado a la derivada
- Derivadas de orden superior y el paso complejo

**Laboratorios**

- La curva en V: mueve h de 10⁻¹ a 10⁻¹⁶ y mira el error total de la diferencia hacia adelante y de la centrada
- Richardson en una tabla: mira cómo cada columna gana dos órdenes de precisión
- Tres secantes: elige la fórmula hacia adelante, hacia atrás o centrada y mira la recta que usa cada una sobre la curva frente a la tangente verdadera
- Predice el orden: apuesta el orden del error de cada fórmula de una lista y compruébalo con la razón de errores al partir h a la mitad
- El paso complejo: baja h y compara f′ por diferencia centrada y por Im f(x + ih)/h, y mira cuál no pierde cifras

**Prácticas**

- Deriva en Python Φ(x) en x = 0,5 con diferencias hacia adelante y centradas para h = 10⁻ᵏ, k = 1 a 15, y compara con la densidad normal. Qué observar: el h donde el error es mínimo y que coincide con la raíz del épsilon para una fórmula y su raíz cúbica para la otra.

**La idea clave:** En derivación numérica achicar el paso ayuda hasta que el redondeo toma el control.

### 11. Integración numérica: de Newton-Cotes a Gauss

Trapecio, Simpson, reglas compuestas, Romberg y cuadratura gaussiana, cada una con su error demostrado.

- Integrar el polinomio interpolante: las fórmulas de Newton-Cotes
- Rectángulos, trapecio y Simpson, con la fórmula de su error
- Reglas compuestas y el orden de convergencia
- Romberg: Richardson sobre la regla del trapecio
- Cuadratura adaptativa: más puntos donde la función cambia
- Cuadratura gaussiana: nodos en las raíces de los polinomios ortogonales y grado de exactitud 2n − 1
- Integrales impropias y singularidades
- El hilo del curso: Φ(x) como integral, por Simpson y por Gauss-Legendre; la integración por Monte Carlo está en Simulación

**Laboratorios**

- Arrastra los extremos y el número de subintervalos y mira las áreas del trapecio y de Simpson sobre la curva, con el error de cada una
- Gauss contra Newton-Cotes: con el mismo número de evaluaciones, compara el error en funciones suaves y en una con un pico
- Cuadratura adaptativa: fija la tolerancia y mira cómo los subintervalos se parten una y otra vez cerca del pico de la función
- Los nodos de Gauss: sube n y mira los nodos (raíces de Legendre) y los pesos como barras, y comprueba que integra exactos los polinomios hasta grado 2n − 1
- Una singularidad: integra 1/√x en [0, 1] con trapecio, con Gauss y tras un cambio de variable, y mira cuál converge y a qué ritmo

**Prácticas**

- Integra en Python la densidad normal de 0 a x con `scipy.integrate.quad`, con Simpson compuesto y con `numpy.polynomial.legendre.leggauss`. Qué observar: cuántas evaluaciones necesita cada método para doce cifras.

**La idea clave:** Una regla de integración es exacta en polinomios de cierto grado y su error lo dicta la derivada siguiente.

### 12. Diferencias finitas y ecuaciones en diferencias

El cálculo de los operadores Δ, ∇ y E, la suma como antidiferencia y la teoría de las ecuaciones lineales en diferencias.

- Los operadores Δ, ∇, E y δ, y sus propiedades
- Diferencias de orden superior y la tabla de diferencias: detectar errores en una tabla
- La relación E = eʰᴰ entre la traslación y la derivada
- Cálculo de sumas: la antidiferencia, la suma por partes y los factoriales descendentes
- Ecuaciones lineales en diferencias: teoría general y espacio de soluciones
- Coeficientes constantes: la ecuación característica y el método del operador inverso
- Estabilidad de una recurrencia: por qué una fórmula exacta puede dar basura en la máquina
- Las recurrencias como objeto combinatorio están en Matemáticas discretas; las rentas variables, en Matemática financiera

**Laboratorios**

- La tabla de diferencias: introduce un error en un dato y mira cómo se abre en abanico con coeficientes binomiales
- Una recurrencia inestable: calcula ∫₀¹ xⁿeˣ⁻¹ dx hacia adelante y hacia atrás y mira cuál explota
- Los cuatro operadores: aplica Δ, ∇, δ y E a una sucesión de valores y mira el resultado de cada uno alineado con su posición en la tabla
- Sumar como integrar: escribe un polinomio en factoriales descendentes y mira su antidiferencia y la suma telescópica paso a paso
- La ecuación característica: mueve los coeficientes de una recurrencia de segundo orden y mira las raíces en el plano y la forma de la solución: crece, decae u oscila

**Prácticas**

- Resuelve en SymPy con `rsolve` una ecuación en diferencias de segundo orden con coeficientes constantes y verifica la solución iterándola en Python. Qué observar: en qué término la iteración numérica se separa de la fórmula cerrada y por qué depende de las raíces características.

**La idea clave:** Una ecuación en diferencias se resuelve como una diferencial: con la ecuación característica; y se computa en la dirección en que es estable.

## Parte 5 · Sistemas y evolución en el tiempo

Los dos problemas que más cálculo consumen: resolver sistemas lineales y seguir una ecuación diferencial paso a paso.

### 13. Sistemas lineales en la máquina

Eliminación con pivoteo, factorizaciones LU y de Cholesky, número de condición y métodos iterativos.

- La eliminación gaussiana está en Álgebra lineal; aquí, su costo y su error
- Factorización LU y el pivoteo parcial: por qué un pivote pequeño destruye la solución
- Cholesky para matrices simétricas definidas positivas
- Normas matriciales, número de condición y la cota del error relativo
- Jacobi y Gauss-Seidel: el radio espectral decide la convergencia
- El método de la potencia para el valor propio dominante

**Laboratorios**

- Pivote pequeño: mueve ε en una matriz 2 × 2 y mira la solución sin pivoteo alejarse de la verdadera
- Jacobi y Gauss-Seidel en el plano: mira las iteraciones acercarse a la intersección de dos rectas o alejarse de ella
- LU paso a paso: mira la eliminación escribir los multiplicadores en L y los pivotes en U, y el intercambio de filas cuando aparece un pivote mayor
- Cholesky o fracaso: edita una matriz simétrica y mira la factorización avanzar hasta que una raíz cuadrada negativa revela que no es definida positiva
- El número de condición en el plano: deforma una matriz 2 × 2 y mira cómo un círculo de errores en b se vuelve una elipse alargada de errores en x
- El método de la potencia: elige la matriz y el vector inicial y mira el vector girar hacia el vector propio dominante a la velocidad que fija |λ₂/λ₁|

**Prácticas**

- Resuelve en Python un sistema con la matriz de Hilbert de orden 12 con `scipy.linalg.lu_solve` y mide el error frente a la solución conocida. Qué observar: que el error relativo es cercano al número de condición por el épsilon de máquina.

**La idea clave:** El número de condición dice cuántas cifras se pueden perder; el pivoteo evita perder más.

### 14. Problemas de valor inicial: Euler, Runge-Kutta y estabilidad

Seguir la solución de y′ = f(t, y) paso a paso, con el error local, el global y la región de estabilidad.

- La existencia y unicidad de la solución están en Ecuaciones diferenciales ordinarias; aquí, cómo calcularla
- El método de Euler desde Taylor: error local y error global
- Métodos de Runge-Kutta: el de orden 4 y los pares encajados con control del paso
- Métodos multipaso de Adams y su relación con las ecuaciones en diferencias
- Estabilidad absoluta: la ecuación de prueba y′ = λy
- Problemas rígidos y el método de Euler implícito

**Laboratorios**

- Euler y RK4 sobre el mismo campo de pendientes: mueve el paso y mira las trayectorias aproximadas separarse de la exacta
- La región de estabilidad: mueve hλ en el plano complejo y mira cuándo Euler explícito explota y el implícito no
- Error local frente a global: mira el error que comete Euler en un solo paso y cómo los errores de cada paso se acumulan hasta el final del intervalo
- Adams contra Runge-Kutta: con el mismo número de evaluaciones de f, compara el error de Adams-Bashforth y de RK4 y mira cómo el multipaso necesita un arranque
- Control del paso: fija la tolerancia de un par encajado y mira los pasos acortarse donde la solución se curva y alargarse donde es suave
- Un problema rígido: resuelve y′ = −1000(y − cos t) con Euler explícito e implícito y agranda el paso hasta ver dónde el explícito oscila

**Prácticas**

- Integra en Python una ecuación rígida con `scipy.integrate.solve_ivp` usando `RK45` y `Radau` y compara el número de pasos. Qué observar: cuántos pasos más necesita el método explícito y que no es por precisión sino por estabilidad.

**La idea clave:** Un método de pasos debe ser consistente y estable para converger: la estabilidad la dicta una ecuación en diferencias.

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

---

# Ecuaciones no lineales de una variable

*Resolver f(x) = 0 sin fórmula es moverse a pasos hacia la respuesta. Un mismo método de Newton llega a la raíz en seis pasos o se escapa hasta un número de 261 cifras según dónde empiece. Este capítulo demuestra la bisección, el punto fijo, Newton y la secante, con su convergencia y su orden, corrige las raíces múltiples y termina calculando el cuantil (quantile) de la normal.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html.

El material de Matemática está en proceso de curado: puede tener errores.

Se busca el número $x$ tal que $\Phi(x)=0{,}975$, donde $\Phi$ es la función de distribución normal estándar. No hay fórmula para despejarlo, así que se usa el método de Newton: se parte de un punto $x_0$, se sigue la tangente hasta la altura buscada y se repite.

Desde $x_0=1$ salen $1{,}5523612586$, $1{,}8474840499$, $1{,}9488434743$, $1{,}9598441223$, $1{,}9599639705$ y $1{,}9599639845$: seis pasos y el resultado ya no cambia. Desde $x_0=3$, casi a la misma distancia de la respuesta que $x_0=1$, salen $-2{,}34$, después $34{,}7$ y después $-7{,}14\cdot10^{260}$.

*Diagrama: **El mismo método, dos puntos de partida.** Desde $x_0=0$ las tangentes forman una escalera que llega a la raíz $1{,}959964$. Desde $x_0=3$ la primera tangente es casi horizontal y manda el iterado a $-2{,}34$; desde ahí se va a $34{,}7$ y a $-7\cdot10^{260}$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-1))

Este capítulo trata de esas dos preguntas: **cuándo** un método llega y **con qué rapidez**. La búsqueda de **raíces** (*root finding*) de una ecuación $f(x)=0$ se resuelve casi siempre así: se produce una sucesión $x_0,x_1,x_2,\dots$ que se acerca a una solución $x^*$ y se la corta cuando el error es aceptable. El **error** del paso $n$ es $e_n=x_n-x^*$, y el orden de convergencia mide cómo se achica ([cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html)). Los dibujos siguen la convención del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html): la función exacta en azul grueso, la aproximación en naranja a guiones y el segundo método en verde.

## La idea de Newton como tangente y la bisección como intervalos encajados vienen de Cálculo en una variable; aquí, su convergencia

De [Cálculo en una variable](https://aaramirez.github.io/mate-calculo/04-derivada.html) vienen dos ideas. La primera: cerca de un punto, una función se parece a su recta tangente, y la raíz de la tangente es una buena candidata a raíz de la función. La segunda: si $f$ es continua en $[a,b]$ y $f(a)f(b)<0$, hay un $x^*$ en el intervalo con $f(x^*)=0$ (teorema de Bolzano, *Bolzano's theorem*); partiendo el intervalo por la mitad una y otra vez se obtienen intervalos encajados que la atrapan.

Las dos ideas tienen carácter opuesto. Los intervalos encajados **garantizan** el resultado pero avanzan despacio. La tangente avanza muy rápido **si** se parte cerca, y no promete nada si no. El mapa del capítulo ordena las decisiones.

*Diagrama: **Qué método usar.** Con dos puntos de signo opuesto hay garantía (bisección o Brent); con derivada y buen punto inicial, Newton; sin derivada, secante o Steffensen. Si la raíz es múltiple, hay que corregir.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-2))

## Bisección: convergencia garantizada y lineal, con la cota del error

> **Imagínalo así.** Buscar una palabra en un diccionario de papel: abres por la mitad, miras si la palabra va antes o después y te quedas con esa mitad. Cada vez que abres, el espacio que queda por revisar se reduce a la mitad, sea cual sea la palabra.

El método de **bisección** (*bisection*) parte de $[a_0,b_0]=[a,b]$ con $f(a)f(b)<0$. En cada paso calcula el punto medio $m_n=a_n+(b_n-a_n)/2$ y se queda con la mitad en cuyos extremos $f$ cambia de signo. Si $f(m_n)=0$, se ha terminado.

*Diagrama: **El algoritmo de bisección.** Solo necesita el signo de $f$. El punto medio se calcula como $a+(b-a)/2$, que en la máquina no se sale del intervalo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-3))

**Teorema 4.1** (convergencia de la bisección). Sea $f$ continua en $[a,b]$ con $f(a)f(b)<0$. Los intervalos $[a_n,b_n]$ tienen longitud $(b-a)/2^n$, contienen una raíz $x^*$ de $f$ y los puntos medios cumplen

$$
\lvert m_n-x^*\rvert\le\frac{b-a}{2^{n+1}}.\tag{4.1}
$$

Para que la longitud sea menor o igual que una tolerancia (*tolerance*) $\mathrm{tol}$ bastan $n\ge\log_2\dfrac{b-a}{\mathrm{tol}}$ pasos.

**Demostración · [Teorema 4.1](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-bisec).** Cada paso conserva una mitad, así que $b_n-a_n=(b-a)/2^n$, y conserva el cambio de signo (o encuentra un cero exacto). Los $a_n$ son no decrecientes y acotados por $b$, así que tienen un límite $x^*$; como $b_n-a_n\to0$, los $b_n$ tienden al mismo límite. Por continuidad, $f(a_n)f(b_n)\to f(x^*)^2$, y como $f(a_n)f(b_n)<0$ para todo $n$, resulta $f(x^*)^2\le0$, o sea $f(x^*)=0$. Además $x^*\in[a_n,b_n]$ para cada $n$, y el punto medio dista de cualquier punto del intervalo a lo sumo la mitad de su longitud: de ahí [(4.1)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-cota-bisec). Por último, $(b-a)/2^n\le\mathrm{tol}$ equivale a $2^n\ge(b-a)/\mathrm{tol}$.

∎

La cota no depende de $f$. Para $[0,4]$ y $\mathrm{tol}=10^{-10}$ hacen falta $\lceil\log_2(4\cdot10^{10})\rceil=36$ pasos, sea la ecuación fácil o difícil. Cada paso gana un bit, es decir unas $0{,}3$ cifras decimales. El error es **lineal** en promedio: la cota se multiplica por $C=\tfrac12$ en cada paso (el error real puede subir y bajar).

**Observación 4.2** (lo que la bisección no ve). Hace falta un cambio de signo. Una raíz doble, como la de $(x-1)^2$, no lo tiene. Y en la máquina conviene comparar signos, no el producto $f(a)f(b)$: con valores muy chicos el producto se vuelve cero por **subdesbordamiento** (*underflow*, [cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)).

Antes de mirar la curva, juega a ser la bisección.

> **Laboratorio interactivo: Bisección como juego: predice en qué mitad queda la raíz, mira encogerse el intervalo y compara las iteraciones con la cota log₂((b − a)/tol)**
>
> Arriba se ven los extremos del intervalo, con el signo de $f$, y el punto medio (línea a rayas). La curva está oculta: decide si la raíz está a la izquierda o a la derecha del punto medio y pulsa el botón. Abajo, cada barra es un intervalo, cada una la mitad de la anterior. La lectura da la cota de pasos para la tolerancia elegida; pulsa «Terminar sin apostar» para llegar al final y ver la curva. Cambia la ecuación y la tolerancia y comprueba que el número de pasos solo depende del ancho inicial y de la tolerancia.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-lab-1

## Iteración de punto fijo: el teorema de la contracción en un intervalo, demostrado

Muchas ecuaciones se pueden escribir como $x=g(x)$. Un número con $g(x^*)=x^*$ es un **punto fijo** (*fixed point*) de $g$, y la **iteración de punto fijo** (*fixed-point iteration*) es $x_{n+1}=g(x_n)$. Para resolver $\cos x=x$ basta apretar muchas veces la tecla del coseno (en radianes): desde $x_0=1$ salen $0{,}5403$, $0{,}8576$, $0{,}6543$, $0{,}7935$, …, acercándose a $0{,}739085$.

**Definición 4.3** (contracción). Una función $g\colon[a,b]\to[a,b]$ es una **contracción** (*contraction*) si existe $L<1$ con $\lvert g(x)-g(y)\rvert\le L\lvert x-y\rvert$ para todos $x,y\in[a,b]$. Si $g$ es derivable y $\lvert g'(x)\rvert\le L<1$ en todo el intervalo, el teorema del valor medio da esa desigualdad.

**Teorema 4.4** (la contracción en un intervalo). Sea $g\colon[a,b]\to[a,b]$ una contracción con constante $L$. Entonces:

1. $g$ tiene un único punto fijo $x^*$ en $[a,b]$;
2. para todo $x_0\in[a,b]$, la sucesión $x_{n+1}=g(x_n)$ converge a $x^*$, con $\lvert e_n\rvert\le L^n\lvert e_0\rvert$;
3. se cumplen las cotas

$$
\lvert x_n-x^*\rvert\le\frac{L^n}{1-L}\lvert x_1-x_0\rvert,
\qquad
\lvert x_n-x^*\rvert\le\frac{L}{1-L}\lvert x_n-x_{n-1}\rvert.\tag{4.2}
$$

**Demostración · [Teorema 4.4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-fijo).** *Existencia.* La función $h(x)=g(x)-x$ es continua, $h(a)=g(a)-a\ge0$ y $h(b)=g(b)-b\le0$, porque $g$ no sale de $[a,b]$. Por el valor intermedio, $h$ tiene un cero.

*Unicidad.* Si $s$ y $t$ son puntos fijos, $\lvert s-t\rvert=\lvert g(s)-g(t)\rvert\le L\lvert s-t\rvert$, y con $L<1$ esto obliga a $s=t$.

*Convergencia.* $\lvert x_{n+1}-x^*\rvert=\lvert g(x_n)-g(x^*)\rvert\le L\lvert x_n-x^*\rvert$. Por inducción, $\lvert e_n\rvert\le L^n\lvert e_0\rvert\to0$.

*Cota a priori.* $\lvert x_0-x^*\rvert\le\lvert x_0-x_1\rvert+\lvert x_1-x^*\rvert\le\lvert x_1-x_0\rvert+L\lvert x_0-x^*\rvert$, así que $\lvert e_0\rvert\le\lvert x_1-x_0\rvert/(1-L)$; se sustituye en $\lvert e_n\rvert\le L^n\lvert e_0\rvert$.

*Cota a posteriori.* $\lvert e_n\rvert\le L\lvert e_{n-1}\rvert\le L\bigl(\lvert x_{n-1}-x_n\rvert+\lvert e_n\rvert\bigr)$; se despeja $\lvert e_n\rvert$.

∎

La primera cota de [(4.2)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-cotas-fijo) sirve **antes** de calcular (cuántos pasos hacen falta); la segunda, **mientras** se calcula (cuándo parar). El caso general, en un espacio métrico completo, está en [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html).

*Diagrama: **La contracción.** La gráfica de $g=\cos$ no sale del cuadrado $[0,1]^2$, así que cruza la diagonal. Como $\lvert g'\rvert\le\operatorname{sen}1<1$, dos puntos cualesquiera se acercan al aplicar $g$: por eso solo hay un cruce.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-4))

**Ejemplo 4.5** (el coseno). En $[0,1]$, $g(x)=\cos x$ toma valores en $[\cos1,1]=[0{,}5403;\ 1]\subset[0,1]$ y $\lvert g'(x)\rvert=\operatorname{sen}x\le\operatorname{sen}1=0{,}8415=L$. Hay un único punto fijo, $x^*=0{,}7390851332$. Con $x_0=1$ se tiene $\lvert x_1-x_0\rvert=0{,}4597$, y la cota a priori garantiza un error menor que $10^{-6}$ con $n=87$. En realidad bastan $32$ pasos, porque cerca de $x^*$ la pendiente es $\operatorname{sen}x^*=0{,}6736$, menor que $L$.

El teorema pide que $g$ sea contracción en todo el intervalo. Cerca de un punto fijo basta mirar un número.

**Corolario 4.6** (atractores y repulsores). Sea $g$ de clase $C^1$ cerca de un punto fijo $x^*$. Si $\lvert g'(x^*)\rvert<1$, la iteración converge a $x^*$ desde todo $x_0$ suficientemente cercano, y $e_{n+1}/e_n\to g'(x^*)$. Si $\lvert g'(x^*)\rvert>1$, hay un entorno de $x^*$ del que la iteración sale, salvo que caiga exactamente en $x^*$.

**Demostración · [Corolario 4.6](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-local).** Si $\lvert g'(x^*)\rvert<1$, por continuidad hay $\delta>0$ y $L<1$ con $\lvert g'\rvert\le L$ en $I=[x^*-\delta,x^*+\delta]$. Para $x\in I$, $\lvert g(x)-x^*\rvert\le L\lvert x-x^*\rvert\le\delta$: $g$ lleva $I$ en $I$ y se aplica el [Teorema 4.4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-fijo). Además $e_{n+1}=g'(\xi_n)e_n$ con $\xi_n$ entre $x_n$ y $x^*$, así que $e_{n+1}/e_n\to g'(x^*)$. Si $\lvert g'(x^*)\rvert>1$, hay un entorno con $\lvert g'\rvert\ge L>1$, donde $\lvert g(x)-x^*\rvert\ge L\lvert x-x^*\rvert$: la distancia crece en progresión geométrica mientras no se salga.

∎

El signo de $g'(x^*)$ dice si el error cambia de lado en cada paso, y su módulo cuánto se achica. Con $\lvert g'(x^*)\rvert=1$ no se puede decidir, y con $g'(x^*)=0$ la convergencia es más que lineal. El dibujo de la iteración es la **telaraña** (*cobweb plot*): de $x_n$ se sube a la gráfica de $g$, se cruza a la diagonal y se vuelve a empezar; se usa mucho en [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/09-mapas-unidimensionales.html).

> **Laboratorio interactivo: La telaraña del punto fijo: cambia g(x) y el punto inicial y mira cuándo la iteración converge, oscila o diverge según |g′|**
>
> Elige $g$ en el menú y mueve $x_0$ y el número de iteraciones. A la izquierda, la escalera entre la gráfica de $g$ y la diagonal; a la derecha, la distancia al punto fijo en escala logarítmica. Con «$1+c(x-1)$», mueve $c=g'$ de $-1{,}6$ a $1{,}6$: la iteración diverge alternando, converge en espiral, converge en escalera y vuelve a divergir. Con la logística $rx(1-x)$, sube $r$ por encima de $3$. Con $2/x$ no hay ni convergencia ni divergencia.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-lab-2

## El método de Newton: convergencia cuadrática local, demostrada con Taylor

El **método de Newton** (*Newton's method*, también de Newton-Raphson) sustituye $f$ por su tangente en $x_n$ y toma la raíz de la tangente:

$$
x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}.\tag{4.3}
$$

Isaac Newton usó la idea para polinomios hacia 1669, y Joseph Raphson la publicó en 1690 en una forma más cercana a la actual.

**Teorema 4.7** (convergencia cuadrática local de Newton). Sea $f$ de clase $C^2$ cerca de $x^*$, con $f(x^*)=0$ y $f'(x^*)\neq0$ (raíz **simple**, *simple root*). Existe $\delta>0$ tal que, si $\lvert x_0-x^*\rvert\le\delta$, la sucesión [(4.3)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-newton) está definida, converge a $x^*$ y

$$
e_{n+1}=\frac{f''(\xi_n)}{2f'(x_n)}\,e_n^2,
\qquad
\lim_{n\to\infty}\frac{e_{n+1}}{e_n^2}=\frac{f''(x^*)}{2f'(x^*)},\tag{4.4}
$$

con $\xi_n$ entre $x_n$ y $x^*$ (el límite, si ningún $e_n$ es cero).

**Demostración · [Teorema 4.7](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-newton-local).** Se elige $\delta_0>0$ de modo que en $I=[x^*-\delta_0,x^*+\delta_0]$ se tenga $\lvert f'\rvert\ge\mu>0$ y $\lvert f''\rvert\le M$. Para $x_n\in I$, la fórmula de [Taylor](https://aaramirez.github.io/mate-calculo/07-taylor.html) alrededor de $x_n$, evaluada en $x^*$, dice

$$
0=f(x^*)=f(x_n)+f'(x_n)(x^*-x_n)+\frac{f''(\xi_n)}{2}(x^*-x_n)^2.
$$

Dividiendo por $f'(x_n)$ y usando que $x_n-f(x_n)/f'(x_n)=x_{n+1}$,

$$
0=x^*-x_{n+1}+\frac{f''(\xi_n)}{2f'(x_n)}\,e_n^2,
$$

que es la primera igualdad. Sea $K=M/(2\mu)$ y $\delta=\min\{\delta_0,\,1/(2K)\}$ (con $\delta=\delta_0$ si $K=0$). Si $\lvert e_n\rvert\le\delta$, entonces $\lvert e_{n+1}\rvert\le K\lvert e_n\rvert\cdot\lvert e_n\rvert\le\tfrac12\lvert e_n\rvert$. Así los iterados no salen del entorno y $e_n\to0$. Como $\xi_n$ queda entre $x_n$ y $x^*$, también $\xi_n\to x^*$, y la continuidad de $f'$ y $f''$ da el límite.

∎

**Cuadrática** quiere decir que el número de cifras correctas se duplica, más o menos, en cada paso. Con $\Phi(x)-0{,}975$ la constante es $\lvert f''/(2f')\rvert$; como $\varphi'(x)=-x\varphi(x)$, en la raíz vale $x^*/2=0{,}980$. Los errores desde $x_0=1$ lo muestran:

| $n$ | error $\lvert e_n\rvert$ | $\lvert e_{n+1}\rvert/\lvert e_n\rvert^2$ |
|---|---|---|
| 0 | $0{,}96$ | $0{,}44$ |
| 1 | $0{,}41$ | $0{,}67$ |
| 2 | $0{,}11$ | $0{,}89$ |
| 3 | $0{,}011$ | $0{,}98$ |
| 4 | $1{,}2\cdot10^{-4}$ | $0{,}98$ |
| 5 | $1{,}4\cdot10^{-8}$ |  |
| 6 | $4{,}4\cdot10^{-16}$ |  |

El paso 6 ya está en el nivel del redondeo, y ahí el cociente deja de tener sentido.

**Ejemplo 4.8** (la raíz de 2). Con $f(x)=x^2-2$, [(4.3)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-newton) es $x_{n+1}=\dfrac{x_n+2/x_n}{2}$. Desde $x_0=1$: $1{,}5$; $1{,}416666\ldots$; $1{,}4142156862$; $1{,}4142135623746899$. Es el caso $g'(x^*)=0$ del punto fijo, y se vuelve a mirar en el [cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html).

El teorema es **local**: dice que hay un entorno bueno, no cuál es. Desde $x_0=3$ se está fuera de él; para $\Phi(x)=0{,}975$, Newton converge (comprobado numéricamente) si $x_0$ está entre $-1{,}136$ y $2{,}913$. A veces la forma de $f$ da una garantía mayor.

**Proposición 4.9** (Newton sin escapes en un tramo cóncavo). Sea $f$ de clase $C^1$ en un intervalo, creciente con $f'>0$ y cóncava, con una raíz $x^*$, y sea $x_0<x^*$ del intervalo. Entonces $x_n$ es creciente, no pasa de $x^*$ y converge a $x^*$.

**Demostración · [Proposición 4.9](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-monotona).** Como $x_0<x^*$, $f(x_0)<0$, así que $x_1=x_0-f(x_0)/f'(x_0)>x_0$. La concavidad dice que la curva queda por debajo de su tangente: $0=f(x^*)\le f(x_0)+f'(x_0)(x^*-x_0)=f'(x_0)(x^*-x_1)$, y como $f'>0$, $x_1\le x^*$. Por inducción, $x_0\le x_n\le x_{n+1}\le x^*$. Una sucesión creciente y acotada converge, a un $s\le x^*$. Entonces $x_{n+1}-x_n=-f(x_n)/f'(x_n)\to0$, de modo que $f(s)/f'(s)=0$ y $s=x^*$.

∎

*Diagrama: **Por qué no puede escapar.** En un tramo cóncavo la curva está debajo de la tangente, así que la tangente llega al eje antes que la curva: $x_1$ queda entre $x_0$ y $x^*$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-5))

Como $\Phi$ es cóncava en $[0,\infty)$, para todo $p>\tfrac12$ Newton desde $x_0=0$ sube a la raíz sin escapar; por simetría, lo mismo pasa con $p<\tfrac12$.

> **Laboratorio interactivo: Newton en la gráfica: arrastra el punto inicial y mira las tangentes acercarse a la raíz, o escapar a otra**
>
> Elige $f$ en el menú y arrastra $x_0$ sobre el dibujo (o usa el deslizador). La tabla da los iterados, el valor de $f$ y la distancia a la raíz más cercana al último. Con $\Phi$ prueba $x_0=1$, $3$ y $2{,}9$. Con $x^3-2x+2$ desde $x_0=0$ los iterados alternan entre $0$ y $1$ para siempre. Con $\arctan x$, busca el valor de $x_0$ donde Newton pasa de converger a alejarse. Con $x^3-x$, mueve $x_0$ alrededor de $0{,}45$ y mira a qué raíz va.
>
> Arrastra sobre el dibujo (o mueve el deslizador) para cambiar x₀. Los números marcan los iterados sobre el eje.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-lab-3

## Secante y regula falsi: Newton sin derivada y el orden áureo

Newton pide $f'$, que a veces no se tiene. El **método de la secante** (*secant method*) la reemplaza por la pendiente de la cuerda entre los dos últimos puntos:

$$
x_{n+1}=x_n-f(x_n)\,\frac{x_n-x_{n-1}}{f(x_n)-f(x_{n-1})}.\tag{4.5}
$$

Cada paso cuesta **una** evaluación de $f$ (la otra ya se tenía), contra dos de Newton ($f$ y $f'$). Se escribe $f[u,v]=\dfrac{f(u)-f(v)}{u-v}$ para la pendiente de la cuerda y $f[u,v,w]=\dfrac{f[u,v]-f[v,w]}{u-w}$ para la **diferencia dividida** (*divided difference*) de segundo orden; si $f\in C^2$, el valor medio da $f[u,v]=f'(\eta)$ y $f[u,v,w]=f''(\zeta)/2$ con $\eta,\zeta$ entre los puntos (la teoría está en el [cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)).

**Teorema 4.10** (orden de la secante). Sea $f\in C^2$ cerca de una raíz simple $x^*$.

1. Mientras $x_{n-1}\neq x_n$ y la cuerda no sea horizontal,

$$
e_{n+1}=\frac{f[x_{n-1},x_n,x^*]}{f[x_{n-1},x_n]}\;e_n\,e_{n-1}.\tag{4.6}
$$

2. Si $x_0$ y $x_1$ están lo bastante cerca de $x^*$, la sucesión converge.
3. Si además $f''(x^*)\neq0$, con $\tau=\dfrac{1+\sqrt5}{2}=1{,}618\ldots$ y $C=\left\lvert\dfrac{f''(x^*)}{2f'(x^*)}\right\rvert$, y ningún $e_n$ es cero,

$$
\lim_{n\to\infty}\frac{\lvert e_{n+1}\rvert}{\lvert e_n\rvert^{\tau}}=C^{\,\tau-1}.
$$

**Demostración · [Teorema 4.10](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-secante-orden).** *(1)* De [(4.5)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-secante), y como $f(x_n)=f[x_n,x^*]\,e_n$,

$$
e_{n+1}=e_n-\frac{f(x_n)}{f[x_{n-1},x_n]}
=e_n\,\frac{f[x_{n-1},x_n]-f[x_n,x^*]}{f[x_{n-1},x_n]}.
$$

El numerador es $(x_{n-1}-x^*)\,f[x_{n-1},x_n,x^*]=e_{n-1}\,f[x_{n-1},x_n,x^*]$, por la definición de la segunda diferencia.

*(2)* En un entorno de $x^*$ el cociente de [(4.6)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-error-secante) está acotado por una constante $K$. Si $d_n=K\lvert e_n\rvert$, entonces $d_{n+1}\le d_nd_{n-1}$. Con $d_0,d_1\le q<1$ (y $q$ chico para no salir del entorno) resulta $d_n\le q^{F_n}$, con $F_0=F_1=1$ y $F_{n+1}=F_n+F_{n-1}$ los números de Fibonacci. Como $F_n\to\infty$, $d_n\to0$.

*(3)* Sea $C_n=\left\lvert f[x_{n-1},x_n,x^*]/f[x_{n-1},x_n]\right\rvert\to C>0$. Se define $y_n=\ln\lvert e_{n+1}\rvert-\tau\ln\lvert e_n\rvert$. Por [(4.6)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-error-secante), $\ln\lvert e_{n+1}\rvert=\ln\lvert e_n\rvert+\ln\lvert e_{n-1}\rvert+\ln C_n$, y por eso

$$
y_n=(1-\tau)\ln\lvert e_n\rvert+\ln\lvert e_{n-1}\rvert+\ln C_n .
$$

Como $\tau^2=\tau+1$, se cumple $(1-\tau)(-\tau)=1$, y lo anterior es $y_n=(1-\tau)\,y_{n-1}+\ln C_n$. Aquí $\lvert1-\tau\rvert=0{,}618<1$: es una recurrencia que contrae, con término independiente convergente, así que $y_n$ tiende a la solución de $y=(1-\tau)y+\ln C$, que es $y=\ln C/\tau$. Como $1/\tau=\tau-1$, al tomar exponencial queda el límite.

∎

El orden $\tau\approx1{,}618$ es el **orden áureo**: menor que el $2$ de Newton, pero con pasos a mitad de precio, de modo que, si $f'$ cuesta lo mismo que $f$, dos pasos de secante (orden $\tau^2\approx2{,}618$) rinden más que uno de Newton por el mismo trabajo. El precio es que tampoco garantiza nada lejos de la raíz: para $\Phi(x)=0{,}975$, desde $0$ y $3$ pasa por $2{,}86$; $-1{,}29$; $2{,}75$; $2{,}65$; $0{,}63$ antes de encarrilarse.

La **regula falsi** (*false position*) combina la cuerda con la garantía de la bisección: usa la secante entre los extremos de un intervalo con cambio de signo, y se queda con la parte que conserva el cambio.

**Proposición 4.11** (la regula falsi es lineal). Sea $f\in C^2$ con $f'>0$ y $f''>0$ en $[a,b]$ y $f(a)<0<f(b)$. La regula falsi deja fijo el extremo $b$, y sus aproximaciones $c_n$ crecen hacia $x^*$ con

$$
\frac{e_{n+1}}{e_n}\to 1-\frac{f'(x^*)}{f[x^*,b]}\in(0,1).
$$

**Demostración · [Proposición 4.11](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-regula).** Con $f$ convexa la cuerda queda por encima de la curva, así que en el corte $c$ de la cuerda se tiene $f(c)<0$: el nuevo intervalo es $[c,b]$, con $c>a$ y $c<x^*$. Por inducción $b$ no cambia y $c_n$ crece, acotada por $x^*$. La iteración es $c_{n+1}=g(c_n)$ con $g(x)=x-f(x)\dfrac{b-x}{f(b)-f(x)}$, continua; el límite $s$ cumple $g(s)=s$, o sea $f(s)=0$ y $s=x^*$. Derivando y usando $f(x^*)=0$,

$$
g'(x^*)=1-\frac{f'(x^*)(b-x^*)}{f(b)}=1-\frac{f'(x^*)}{f[x^*,b]}.
$$

La convexidad estricta da $0<f'(x^*)<f[x^*,b]$, así que $g'(x^*)\in(0,1)$, y por el [Corolario 4.6](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-local) ese es el límite del cociente.

∎

Si $f$ es cóncava y creciente, como $\Phi-0{,}975$ a la derecha de cero, el extremo fijo es $a$. En $[0,3]$ la constante vale $1-\varphi(x^*)\,x^*/0{,}475=0{,}759$: cada paso apenas quita una cuarta parte del error, **peor que la bisección**. La variante de Illinois corrige el defecto dividiendo por dos el valor de $f$ del extremo que se queda dos veces seguidas.

*Diagrama: **Secante y regula falsi.** Las mismas cuerdas al principio. La secante usa siempre los dos últimos puntos; la regula falsi conserva el extremo $2$ y avanza cada vez menos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-6))

La forma de ver el orden es dibujar el error del paso siguiente contra el actual en ejes logarítmicos: si $\lvert e_{n+1}\rvert\approx C\lvert e_n\rvert^q$, los puntos caen en una recta de pendiente $q$.

*Diagrama: **El orden es una pendiente.** Errores de $\Phi(x)=0{,}975$: regula falsi en $[0,3]$ (pendiente $1$), secante desde $0$ y $3$ (pendiente $1{,}62$) y Newton desde $0$ (pendiente $2$).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-7))

> **Laboratorio interactivo: Cuatro métodos frente a la misma ecuación: cifras correctas por iteración en una tabla que se llena paso a paso**
>
> Elige la ecuación y pulsa «Una iteración más». La tabla da las **cifras correctas** ($-\log_{10}$ del error relativo) de bisección, regula falsi, secante y Newton, y el dibujo, el error en escala logarítmica. Compara las curvas rectas de los métodos lineales con las que caen como un acantilado. Pasa a $\Phi(x)-0{,}975$, donde la secante da tumbos y la regula falsi casi no avanza. Recuerda contar evaluaciones: Newton gasta dos por iteración.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-lab-4

## Raíces múltiples: por qué Newton se vuelve lineal y cómo corregirlo

**Definición 4.12** (multiplicidad). $x^*$ es una raíz de **multiplicidad** $m$ (*multiplicity*) de $f$ si $f(x)=(x-x^*)^m h(x)$ con $h$ continua y $h(x^*)\neq0$. Si $m\ge2$ es una **raíz múltiple** (*multiple root*): $f'(x^*)=0$ y el teorema de Newton no se aplica.

**Teorema 4.13** (Newton en raíces múltiples). Sea $f(x)=(x-x^*)^mh(x)$ con $h$ de clase $C^3$, $h(x^*)\neq0$ y $m\ge2$, y $x_0$ cercano a $x^*$.

1. Newton converge linealmente, con $e_{n+1}/e_n\to 1-\dfrac1m$.
2. La iteración $x_{n+1}=x_n-m\,\dfrac{f(x_n)}{f'(x_n)}$ converge cuadráticamente.
3. Newton aplicado a $u=f/f'$ converge cuadráticamente, sin conocer $m$.

**Demostración · [Teorema 4.13](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-multiples).** Con $e=x-x^*$, $f'(x)=e^{m-1}\bigl(m\,h(x)+e\,h'(x)\bigr)$, así que

$$
u(x)=\frac{f(x)}{f'(x)}=\frac{e\,h(x)}{m\,h(x)+e\,h'(x)}.\tag{4.7}
$$

*(1)* El error de Newton es $e-u(x)=e\left(1-\dfrac{h}{m\,h+e\,h'}\right)$. El paréntesis tiende a $1-1/m$, que es menor que $1$: cerca de $x^*$ el error se multiplica por un factor menor que $1$, converge y el cociente tiende a $1-1/m$.

*(2)* El nuevo error es

$$
e-m\,u(x)=e\,\frac{m\,h+e\,h'-m\,h}{m\,h+e\,h'}=e^2\,\frac{h'(x)}{m\,h(x)+e\,h'(x)},
$$

y la fracción tiende a $h'(x^*)/\bigl(m\,h(x^*)\bigr)$: el error se eleva al cuadrado.

*(3)* Por [(4.7)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-u), $u$ es de clase $C^2$ cerca de $x^*$, $u(x^*)=0$ y $u'(x^*)=1/m\neq0$. Es una raíz simple de $u$, y se aplica el [Teorema 4.7](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-newton-local).

∎

La parte (2) exige saber $m$; si no se sabe, se puede estimar con el cociente de pasos sucesivos, que tiende a $1-1/m$. La parte (3) no lo pide, pero usa $f''$. La parte (1) avisa además de una trampa: como $e_n-e_{n+1}\approx e_n/m$, el error de $x_n$ es unas $m$ veces el paso que sale de él, y el de $x_{n+1}$, unas **$m-1$ veces** ese paso.

**Observación 4.14** (lo que se puede saber de una raíz múltiple). La máquina no calcula $f(x)$ sino un valor con un ruido del orden de $u$ ([cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)). En una raíz de multiplicidad $m$, $\lvert f(x)\rvert\approx\lvert h(x^*)\rvert\,\lvert e\rvert^m$ queda bajo ese ruido cuando $\lvert e\rvert$ es del orden de $u^{1/m}$: el signo calculado deja de informar. Con $u\approx1{,}1\cdot10^{-16}$, son $5\cdot10^{-6}$ para $m=3$ y $2\cdot10^{-3}$ para $m=6$. Por eso **un residuo (*residual*) $\lvert f(x_n)\rvert$ pequeño no prueba que se esté cerca** ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)).

*Diagrama: **Raíz múltiple contra ruido.** Las rectas $\lvert x-x^*\rvert^m$ en ejes logarítmicos se hunden en el ruido $u$ antes cuanto mayor es $m$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-8))

> **Laboratorio interactivo: Raíces múltiples: cambia la multiplicidad m de la raíz y mira cómo Newton pasa de cuadrático a lineal y cómo la corrección xₙ − m·f/f′ lo devuelve a cuadrático**
>
> La función es $(x-1)^m(x+2)$. Mueve $m$: con $m=1$ Newton es rápido; desde $m=2$ la curva naranja es una recta y el cociente de errores se acerca a $1-1/m$. Cambia después el factor $k$ de $x-k\,f/f'$ sin tocar $m$ y mira qué pasa si es menor o mayor que $m$. Marca «evaluar el polinomio expandido»: aparece la línea de puntos $u^{1/m}$, por debajo de la cual el cálculo es ruido.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-lab-5

## Métodos lentos y rápidos combinados: la idea del método de Brent y el método de Steffensen

El **método de Brent** (*Brent's method*, publicado por Richard Brent en 1973 sobre ideas de Dekker) une las dos virtudes. Mantiene siempre un intervalo con cambio de signo, y en cada paso propone un punto rápido: por **interpolación cuadrática inversa** (*inverse quadratic interpolation*), es decir la parábola $x=q(y)$ por los tres últimos puntos evaluada en $y=0$, o por secante si solo hay dos. Si el punto cae mal o avanza demasiado poco, toma el punto medio.

*Diagrama: **Interpolación cuadrática inversa.** La parábola acostada corta el eje en un solo punto, aquí $2{,}105$, más cerca de la raíz $1{,}960$ que la cuerda ($2{,}152$).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-9))

*Diagrama: **La idea de Brent.** Proponer rápido, aceptar solo si es seguro, y si no, biseccionar.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-diagrama-10))

El resultado es seguro como la bisección (Brent probó que, en el peor caso, usa del orden del cuadrado de las evaluaciones de la bisección) y en funciones suaves es casi tan rápido como la secante. Es lo que hacen `scipy.optimize.brentq` y `uniroot` de R: para $\Phi(x)=0{,}975$ en $[0,4]$ usa $10$ evaluaciones, contra $37$ de la bisección con tolerancia $10^{-10}$.

El **método de Steffensen** (*Steffensen's method*, 1933) logra orden $2$ sin derivada, con dos evaluaciones de $f$ por paso:

$$
x_{n+1}=x_n-\frac{f(x_n)^2}{f\bigl(x_n+f(x_n)\bigr)-f(x_n)}.\tag{4.8}
$$

**Teorema 4.15** (Steffensen es cuadrático). Si $f\in C^2$ cerca de una raíz simple $x^*$ y $x_0$ está lo bastante cerca, [(4.8)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-steffensen) converge (cerca de $x^*$ el denominador solo se anula si ya se llegó) y $e_{n+1}/e_n^2\to\dfrac{(1+f'(x^*))\,f''(x^*)}{2f'(x^*)}$.

**Demostración · [Teorema 4.15](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-steff).** Sea $D=f[x_n,x_n+f(x_n)]$, la pendiente de la cuerda, que es el denominador dividido por $f(x_n)$; tiende a $f'(x^*)\neq0$ cuando $x_n\to x^*$. Entonces $e_{n+1}=e_n-f(x_n)/D=e_n\bigl(D-f[x_n,x^*]\bigr)/D$. Por la definición de segunda diferencia,

$$
D-f[x_n,x^*]=\bigl(x_n+f(x_n)-x^*\bigr)\,f[x^*,x_n,x_n+f(x_n)].
$$

Como $f(x_n)=f[x_n,x^*]\,e_n$, el paréntesis es $e_n\bigl(1+f[x_n,x^*]\bigr)$. Queda

$$
e_{n+1}=\frac{\bigl(1+f[x_n,x^*]\bigr)\,f[x^*,x_n,x_n+f(x_n)]}{D}\,e_n^2 .
$$

El coeficiente está acotado cerca de $x^*$, lo que da convergencia como en el [Teorema 4.7](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-newton-local), y su límite es el enunciado.

∎

Aplicado a $f(x)=g(x)-x$, Steffensen es la aceleración de Aitken del [cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html) aplicada a $x$, $g(x)$ y $g(g(x))$ y repetida desde el nuevo punto. Para $\cos x=x$ desde $x_0=1$, los errores son $0{,}26$; $0{,}011$; $1{,}8\cdot10^{-5}$; $4{,}9\cdot10^{-11}$: el punto fijo necesitaba $32$ pasos para $10^{-6}$. Como los demás métodos abiertos, puede fallar lejos de la raíz o si $f(x_n)$ es grande.

## El hilo del curso: el cuantil de la normal, resolviendo Φ(x) = p con Newton

**Observación 4.16** (El hilo). En el [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html) se evaluó $\Phi(x)$ con su serie y se vio dónde falla. Aquí se **invierte**: dado $p\in(0,1)$, se busca el **cuantil** $x^*=\Phi^{-1}(p)$, raíz de $f(x)=\Phi(x)-p$, con $f'(x)=\varphi(x)=e^{-x^2/2}/\sqrt{2\pi}$.

La iteración de Newton es

$$
x_{n+1}=x_n-\frac{\Phi(x_n)-p}{\varphi(x_n)},
$$

y con $x_0=0$ la [Proposición 4.9](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-monotona) asegura que converge para todo $p$. Para $p=0{,}975$ salen $1{,}190648$; $1{,}658624$; $1{,}892671$; $1{,}955809$; $1{,}959947$ y $1{,}959964$: el valor crítico del intervalo de confianza (*confidence interval*) del $95\,\%$, $1{,}959963984540$. Con $p$ cercano a $1$ los primeros pasos son lentos, porque $\varphi$ es muy chica allí.

Hay además una cuestión de condicionamiento ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)): como $\dfrac{dx}{dp}=\dfrac1{\varphi(x)}$, un error de redondeo en $\Phi$ se amplifica por $1/\varphi$. Para $p=1-10^{-10}$ (cuantil $6{,}3613409$), resolver $\Phi(x)=p$ con $\Phi(x)=\tfrac12\bigl(1+\operatorname{erf}(x/\sqrt2)\bigr)$ deja un error de $1{,}5\cdot10^{-8}$; resolver la **cola** $1-\Phi(x)=10^{-10}$ con $\tfrac12\operatorname{erfc}(x/\sqrt2)$, que no resta números cercanos a $1$, deja $4\cdot10^{-16}$. La raíz es la misma; la ecuación elegida no.

> **Laboratorio interactivo: El cuantil de la normal: elige p y mira a Newton resolver Φ(x) = p, con la tangente de cada paso y la tabla de residuos**
>
> Mueve $p$ y el punto inicial $x_0$ (también arrastrando sobre el dibujo). La tabla muestra cada iterado, el **residuo** $\Phi(x_n)-p$ y el tamaño del paso. Con $x_0=0$ los iterados avanzan hacia la raíz sin pasarse; con «desde 3» se escapan. Prueba $p=0{,}999$ y mira cuántos pasos más cuesta.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#04-lab-6

### Práctica (en la terminal): Bisección, Newton y secante para Φ(x) = 0,975, contra brentq y norm.ppf

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), activa el entorno.

```
# Windows
cd $HOME\numerico
.venv\Scripts\activate

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `cuantil.py` dentro de la carpeta.

```
import sys
import math
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import brentq
from scipy.special import ndtr
from scipy.stats import norm

sys.stdout.reconfigure(encoding="utf-8")
P = 0.975
RAIZ = norm.ppf(P)          # referencia
TOL = 1e-10
contador = 0

def f(x):                   # f(x) = Φ(x) − p, contando evaluaciones
    global contador
    contador += 1
    return ndtr(x) - P

def df(x):                  # f'(x) = φ(x)
    global contador
    contador += 1
    return math.exp(-x * x / 2) / math.sqrt(2 * math.pi)

def biseccion(a, b):
    fa = f(a)
    it = []
    while b - a > TOL:
        m = a + (b - a) / 2
        fm = f(m)
        it.append(m)
        if fa * fm <= 0:
            b = m
        else:
            a, fa = m, fm
    return it

def newton(x):
    it = [x]
    while True:
        paso = f(x) / df(x)
        x = x - paso
        it.append(x)
        if abs(paso) < TOL:
            return it

def secante(x0, x1):
    f0, f1 = f(x0), f(x1)
    it = [x0, x1]
    while abs(x1 - x0) > TOL:
        x0, x1 = x1, x1 - f1 * (x1 - x0) / (f1 - f0)
        f0, f1 = f1, f(x1)
        it.append(x1)
    return it

def orden(it):              # q ≈ ln(e3/e2) / ln(e2/e1) con los últimos errores que no son redondeo
    e = [abs(x - RAIZ) for x in it]
    e = [v for v in e if v > 1e-13]
    return [math.log(e[i + 1] / e[i]) / math.log(e[i] / e[i - 1]) for i in range(1, len(e) - 1)][-3:]

curvas = {}
for nombre, metodo in [("bisección [0, 4]", lambda: biseccion(0.0, 4.0)),
                       ("Newton desde 1", lambda: newton(1.0)),
                       ("secante desde 0 y 3", lambda: secante(0.0, 3.0))]:
    contador = 0
    it = metodo()
    curvas[nombre] = [abs(x - RAIZ) for x in it]
    print(f"{nombre:22s} x = {it[-1]:.15f}  evaluaciones = {contador:2d}  error = {abs(it[-1] - RAIZ):.1e}")
    if not nombre.startswith("bis"):
        print(" " * 23 + "órdenes estimados:", " ".join(f"{q:.2f}" for q in orden(it)))

x, info = brentq(f, 0.0, 4.0, xtol=1e-14, full_output=True)
print(f"{'brentq [0, 4]':22s} x = {x:.15f}  evaluaciones = {info.function_calls:2d}  error = {abs(x - RAIZ):.1e}")
print(f"{f'norm.ppf({P})':22s} x = {RAIZ:.15f}")

for nombre, e in curvas.items():
    plt.semilogy([max(v, 1e-17) for v in e], marker="o", label=nombre)
plt.xlabel("iteración")
plt.ylabel("error |x_n − x*|")
plt.legend()
plt.tight_layout()
plt.savefig("cuantil.png", dpi=120)
plt.show()
```

2. Ejecútalo con el entorno activado.

```
python cuantil.py
```

En esta máquina imprimió lo siguiente y guardó `cuantil.png` (las últimas cifras pueden cambiar con la versión de SciPy):

```
bisección [0, 4]       x = 1.959963984496426  evaluaciones = 37  error = 4.4e-11
Newton desde 1         x = 1.959963984540054  evaluaciones = 14  error = 2.2e-16
                       órdenes estimados: 1.80 1.96 2.00
secante desde 0 y 3    x = 1.959963984540053  evaluaciones = 18  error = 6.7e-16
                       órdenes estimados: 1.65 1.61 1.62
brentq [0, 4]          x = 1.959963984540054  evaluaciones = 10  error = 4.4e-16
norm.ppf(0.975)        x = 1.959963984540054
```

3. Cambia `P` a `0.9999` y vuelve a ejecutar. Newton desde $1$ necesita más pasos ($24$ evaluaciones en lugar de $14$) porque $\varphi$ es chica cerca del cuantil $3{,}719$, y los errores finales ya no llegan a $10^{-16}$: el redondeo de $\Phi$ se amplifica por $1/\varphi$.

**Qué observar:** los órdenes estimados se acercan a $2$ (Newton) y a $1{,}62$ (secante). La secante usa más evaluaciones que Newton porque su arranque es malo: los primeros pasos dan tumbos. `brentq` es el que menos evaluaciones gasta y además garantiza el resultado. Las evaluaciones de Newton cuentan $f$ y $f'$.

> **En la práctica.** **Dónde vive cada idea.** `scipy.optimize.brentq` y `uniroot` de R usan variantes del método de Brent; `scipy.optimize.newton` es Newton cuando se le da $f'$ y secante cuando no. Los cuantiles de las distribuciones, como los de la [transformada inversa](https://aaramirez.github.io/mate-simulacion/03-transformada-inversa.html) en simulación, se calculan con aproximaciones racionales ([cap. 9](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html)) a veces seguidas de un paso de Newton para pulir. La tasa interna de retorno (*internal rate of return*) de un flujo de fondos es otra raíz de esta clase ([Matemática financiera](https://aaramirez.github.io/mate-matematica-financiera/14-depreciacion-y-calculo-de-la-tasa.html)).

## Ejercicios

**Ejercicio 4.1** ★☆☆. ¿Cuántos pasos de bisección en $[1,2]$ garantizan un intervalo de longitud a lo sumo $10^{-12}$? ¿Y si el intervalo es $[0,100]$?

**Pista.** Usa $n\ge\log_2\bigl((b-a)/\mathrm{tol}\bigr)$.

**Solución.** $\log_2(10^{12})=39{,}86$: $40$ pasos. Con $[0,100]$, $\log_2(10^{14})=46{,}51$: $47$ pasos. Un intervalo $100$ veces más ancho cuesta solo $7$ pasos más.

**Ejercicio 4.2** ★☆☆. Haz a mano dos pasos de Newton para $x^2-5=0$ desde $x_0=2$ y estima cuántas cifras correctas tiene $x_2$.

**Pista.** $x_{n+1}=(x_n+5/x_n)/2$. Compara con $\sqrt5=2{,}2360679775$.

**Solución.** $x_1=(2+2{,}5)/2=2{,}25$; $x_2=(2{,}25+2{,}2222222)/2=2{,}2361111$. El error de $x_2$ es $4{,}3\cdot10^{-5}$, relativo $1{,}9\cdot10^{-5}$: unas $4{,}7$ cifras. El de $x_1$ era $1{,}4\cdot10^{-2}$.

**Ejercicio 4.3** ★☆☆. Haz un paso de la secante para $\Phi(x)=0{,}975$ desde $x_0=0$ y $x_1=3$, con $\Phi(0)=0{,}5$ y $\Phi(3)=0{,}998650$.

**Pista.** Aplica [(4.5)](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#eq:an04-secante) con $f=\Phi-0{,}975$.

**Solución.** $f(0)=-0{,}475$ y $f(3)=0{,}023650$. Entonces $x_2=3-0{,}023650\cdot\dfrac{3}{0{,}023650+0{,}475}=2{,}8577$. La cuerda casi no se movió: $f$ es muy plana a la derecha.

**Ejercicio 4.4** ★★☆. Una ejecución de Newton imprime estos errores: $0{,}300$; $0{,}200$; $0{,}133$; $0{,}0889$; $0{,}0593$. ¿Qué pasa y cómo lo corriges?

**Pista.** Calcula los cocientes $e_{n+1}/e_n$ y compara con $1-1/m$.

**Solución.** Los cocientes son $0{,}667$: convergencia lineal con $1-1/m=2/3$, o sea una raíz de multiplicidad $m=3$. Se corrige con $x_{n+1}=x_n-3f/f'$ o con Newton sobre $f/f'$. El error del último iterado es unas $m-1=2$ veces el último paso.

**Ejercicio 4.5** ★★☆. Para $x^3-x-1=0$ hay dos reescrituras: $x=(x+1)^{1/3}$ y $x=x^3-1$. ¿Cuál sirve para iterar en $[1,2]$? Demuéstralo.

**Pista.** Comprueba que la función lleva $[1,2]$ en sí mismo y acota la derivada.

**Solución.** $g(x)=(x+1)^{1/3}$ es creciente con $g([1,2])=[1{,}260;\ 1{,}442]\subset[1,2]$, y $g'(x)=\tfrac13(x+1)^{-2/3}\le\tfrac13 2^{-2/3}=0{,}21$. Es una contracción y la iteración converge a $1{,}3247180$, ganando más de media cifra por paso. La otra, $g(x)=x^3-1$, tiene $g'(x^*)=3x^{*2}=5{,}26>1$: por el [Corolario 4.6](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html#an04-local), repele.

**Ejercicio 4.6** ★★☆. Un programa imprime los errores de un método para $\cos x=x$: $5{,}40\cdot10^{-2}$; $2{,}79\cdot10^{-3}$; $3{,}42\cdot10^{-5}$; $2{,}11\cdot10^{-8}$; $1{,}59\cdot10^{-13}$. Estima el orden y di de qué método se trata.

**Pista.** $q\approx\ln(e_{n+1}/e_n)/\ln(e_n/e_{n-1})$.

**Solución.** Las tres estimaciones son $1{,}48$; $1{,}68$ y $1{,}60$, alrededor de $1{,}62$: es la secante. Newton daría valores cercanos a $2$ y un método lineal, cercanos a $1$.

**Ejercicio 4.7** ★★★. Demuestra que para $f(x)=x^2-a$ con $a>0$, Newton converge a $\sqrt a$ desde **todo** $x_0>0$.

**Pista.** Calcula $x_1-\sqrt a$ como un cuadrado, y mira el signo de $x_{n+1}-x_n$.

**Solución.** $x_{n+1}-\sqrt a=\dfrac{(x_n-\sqrt a)^2}{2x_n}\ge0$, así que desde $x_1$ se está en $x_n\ge\sqrt a$. Allí $x_{n+1}-x_n=(a-x_n^2)/(2x_n)\le0$. La sucesión decrece y está acotada por $\sqrt a$, luego converge a un $s\ge\sqrt a>0$ que cumple $s=(s+a/s)/2$, es decir $s^2=a$.

**Ejercicio 4.8** ★★★. Sea $f$ de clase $C^3$ con raíz simple $x^*$ y $f''(x^*)=0$. Demuestra que Newton tiene orden al menos $3$, con $e_{n+1}/e_n^3\to\dfrac{f'''(x^*)}{3f'(x^*)}$. Compruébalo con $\arctan x$.

**Pista.** El error de Newton es $e-f/f'=\bigl(e\,f'(x)-f(x)\bigr)/f'(x)$. Desarrolla $f$ y $f'$ alrededor de $x^*$.

**Solución.** Con $a=f'(x^*)$ y $c=f'''(x^*)$: $f(x)=ae+\tfrac c6e^3+o(e^3)$ y $f'(x)=a+\tfrac c2e^2+o(e^2)$. Entonces $e\,f'-f=\left(\tfrac c2-\tfrac c6\right)e^3+o(e^3)=\tfrac c3e^3+o(e^3)$, y al dividir por $f'\to a$ sale el límite. Para $\arctan$, $a=1$ y $c=-2$: $e_{n+1}\approx-\tfrac23e_n^3$.

## Con la IA

### Prompt para la IA: Ponme a prueba: qué método elegir

```
Dame cinco problemas de búsqueda de raíces con sus condiciones (si hay derivada, si hay cambio de signo, si la raíz puede ser múltiple, cuánto cuesta evaluar f). Yo diré qué método usaría y por qué. Corrige cada respuesta y señala la hipótesis de teorema que no verifiqué.
```

### Prompt para la IA: Revisa mi demostración de convergencia

```
Voy a escribir mi demostración de que una iteración de punto fijo concreta converge. Señala el primer paso que no está justificado, por ejemplo que g lleve el intervalo en sí mismo o que la cota de la derivada valga en todo el intervalo, sin darme la demostración corregida.
```

## La idea clave

Ningún método es a la vez seguro y rápido por sí solo. La bisección y la contracción prometen llegar, con un número de pasos que se puede calcular de antemano, pero ganan cifras de una en una o menos. Newton, la secante y Steffensen las multiplican, pero solo cerca de la raíz y si esta es simple. **Una raíz se encuentra con un método seguro para acercarse y uno rápido para terminar.**

## Pruébate

### Pruébate

- **¿Cuántas cifras decimales gana cada paso de bisección?**
  Respuesta: Unas $0{,}3$: un bit por paso.
- **¿Qué garantiza la convergencia del punto fijo en $[a,b]$?**
  Respuesta: Que $g$ lleve $[a,b]$ en sí mismo y sea una contracción, con $\lvert g'\rvert\le L<1$.
- **¿Qué significa que Newton sea cuadrático?**
  Respuesta: Que el error siguiente es proporcional al cuadrado del actual: las cifras correctas casi se duplican.
- **¿Por qué la regula falsi es lenta en una función convexa?**
  Respuesta: Un extremo queda fijo y la convergencia es lineal.
- **¿Cuál es el orden de la secante?**
  Respuesta: $(1+\sqrt5)/2\approx1{,}618$.
- **¿Basta que $\lvert f(x_n)\rvert$ sea diminuto para estar cerca de la raíz?**
  Respuesta: No: en una raíz múltiple o en una función muy plana el residuo es chico lejos de la raíz.
- **¿Qué hace Brent cuando la interpolación propone un punto malo?**
  Respuesta: Toma el punto medio del intervalo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dibujo aparece al colorear los puntos complejos según a qué raíz de $z^3-1$ lleva Newton?
   Pista: busca «Newton fractal».
2. ¿Cómo garantiza el teorema de Kantoróvich la convergencia de Newton mirando solo el punto inicial?
   Pista: busca «Kantorovich theorem Newton».
3. ¿Qué son los métodos de Halley y de Householder, de orden $3$ o más, y cuándo compensan?
   Pista: busca «Halley's method» y «Householder's method».
4. ¿Cómo calculan los procesadores raíces cuadradas y divisiones con Newton?
   Pista: busca «Newton-Raphson division» y «fast inverse square root».

## Para saber más

### Para saber más

- [Bisection method](https://en.wikipedia.org/wiki/Bisection_method) · el método, su cota y variantes, en inglés
- [Newton's method](https://en.wikipedia.org/wiki/Newton%27s_method) · historia, convergencia y casos en que falla, en inglés
- [Secant method](https://en.wikipedia.org/wiki/Secant_method) · la secante y su orden áureo, en inglés
- [Brent's method](https://en.wikipedia.org/wiki/Brent%27s_method) · cómo combina bisección, secante e interpolación inversa, en inglés
- [Steffensen's method](https://en.wikipedia.org/wiki/Steffensen%27s_method) · orden dos sin derivadas, en inglés
- [Ecuaciones no lineales, §3.8 de la biblioteca digital de funciones matemáticas](https://dlmf.nist.gov/3.8) · los métodos de este capítulo, del instituto de estándares de Estados Unidos, en inglés
- [scipy.optimize.brentq](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.brentq.html) · el método de Brent de SciPy, en inglés
- [uniroot en R](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/uniroot.html) · la búsqueda de raíces de R, en inglés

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

---

# Interpolación polinómica: Lagrange y Newton

*Veinte valores exactos de Φ, una curva suave que va de 0 a 1, y el polinomio que pasa por los veinte puntos sube hasta 3,72. Este capítulo construye el polinomio interpolante de tres maneras, demuestra cuánto se equivoca y enseña a elegir dónde poner los nodos para que no se desboque.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma $\Phi(x)$, la probabilidad normal acumulada, en el intervalo $[-8,8]$. Es una curva mansa: sube de 0 a 1 sin una sola ondulación. Calcula sus valores exactos en 5 puntos equiespaciados y traza el polinomio que pasa por ellos: se equivoca, a lo sumo, en $0{,}219$. Con más datos debería ser mejor. Con 10 puntos el error máximo es $0{,}613$. Con 20 es $2{,}72$: el «polinomio de probabilidad» llega a valer $3{,}72$ y $-2{,}72$.

*Diagrama: **Más datos, peor respuesta.** $\Phi$ (trazo grueso) y el polinomio de grado 19 que pasa por sus valores en 20 nodos equiespaciados (guiones). En el centro coinciden; cerca de los extremos el polinomio se desboca.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-1))

El polinomio pasa exactamente por los 20 puntos: el problema está **entre** ellos. Este capítulo explica por qué y cómo evitarlo. Los colores y las formas son los de todo el curso ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)): la función en trazo grueso, la aproximación con guiones, un segundo método en verde y los nodos como círculos negros.

## El problema de interpolar: n + 1 puntos y un polinomio de grado n

> **Imagínalo así.** Unir las estrellas de una constelación con un solo trazo sin esquinas. Pasar por todas es fácil; lo que el trazo hace entre dos estrellas lo decide la regla que uses para dibujar, no las estrellas.

Tienes una tabla: valores $y_0,\dots,y_n$ en puntos distintos $x_0,\dots,x_n$. Quieres un valor en un $x$ que no está en la tabla, o una función sencilla que la sustituya para derivarla ([cap. 10](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html)) o integrarla ([cap. 11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html)). Los polinomios son los candidatos naturales: se evalúan con sumas y productos, que es lo único que la máquina sabe hacer.

**Definición 6.1** (polinomio interpolante). Sean $x_0,\dots,x_n$ números distintos, los **nodos** (*nodes*), y $y_0,\dots,y_n$ sus **datos**. Un **polinomio interpolante** (*interpolating polynomial*) es un polinomio $p_n$ de grado a lo sumo $n$ tal que $p_n(x_i)=y_i$ para $i=0,\dots,n$. Si $y_i=f(x_i)$, se dice que $p_n$ interpola a $f$. **Interpolar** (*interpolate*) es evaluar $p_n$ entre los nodos; evaluarlo fuera del intervalo que los contiene es **extrapolar** (*extrapolate*).

Las cuentas cuadran: un polinomio de grado $\le n$ tiene $n+1$ coeficientes y hay $n+1$ condiciones. Dos puntos fijan una recta, tres una parábola (o una recta, si están alineados: por eso se dice «a lo sumo»).

*Diagrama: **Por tres puntos pasa una sola parábola**, pero infinitas cúbicas (guiones): a $p_2$ se le suma cualquier múltiplo de $\omega_3(x)=(x-x_0)(x-x_1)(x-x_2)$, que se anula en los tres nodos. Fijar el grado es lo que hace única la respuesta.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-2))

**Ejemplo 6.2** (interpolación lineal en la tabla de Φ). La **tabla de Φ** de este curso da $\Phi$ en $x=0(0{,}5)3$ (desde 0 hasta 3 con paso $0{,}5$) con cuatro decimales: 0,5000; 0,6915; 0,8413; 0,9332; 0,9772; 0,9938; 0,9987. Para $\Phi(1{,}2)$, la recta por $(1;\ 0{,}8413)$ y $(1{,}5;\ 0{,}9332)$ da

$$
0{,}8413+\frac{0{,}9332-0{,}8413}{0{,}5}\,(1{,}2-1)=0{,}87806 .
$$

El valor verdadero es $0{,}884930$: el error es $0{,}0069$.

**Observación 6.3** (El hilo). En los capítulos anteriores $\Phi$ se calculó con su serie ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)) y se invirtió con Newton ([cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)). Aquí solo se conoce su **tabla**, como en los apéndices de un libro de estadística, y hay que leer entre renglones. El [cap. 7](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html) pasa un spline por la misma tabla.

En el laboratorio, mueve los nodos y observa dos cosas: el error es siempre cero en ellos y lo que pasa entre ellos cambia mucho con su posición.

> **Laboratorio interactivo: Arrastra los nodos de interpolación y mira el polinomio y la curva de error cambiar en vivo**
>
> Empieza con la función de Runge y 6 nodos equiespaciados: el error máximo es $0{,}432692$. Arrastra los nodos para bajarlo. Después prueba $x^3-x/2$ con 4 o más nodos: ¿qué queda del error?
>
> Arrastra un nodo a lo ancho (su altura la fija la función) o usa los dos últimos controles.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-lab-1

## Existencia y unicidad, demostradas con la matriz de Vandermonde

Escribe $p_n(x)=a_0+a_1x+\dots+a_nx^n$. Las condiciones $p_n(x_i)=y_i$ son un sistema lineal en los coeficientes:

$$
\begin{pmatrix}1&x_0&\cdots&x_0^n\\ 1&x_1&\cdots&x_1^n\\ \vdots&&&\vdots\\ 1&x_n&\cdots&x_n^n\end{pmatrix}
\begin{pmatrix}a_0\\a_1\\\vdots\\a_n\end{pmatrix}=
\begin{pmatrix}y_0\\y_1\\\vdots\\y_n\end{pmatrix}.\tag{6.1}
$$

La matriz $V$ es la **matriz de Vandermonde** (*Vandermonde matrix*) de los nodos.

**Teorema 6.4** (determinante de Vandermonde)

$$
\det V(x_0,\dots,x_n)=\prod_{0\le i<j\le n}(x_j-x_i).
$$

**Demostración · [Teorema 6.4](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-det).** *Idea:* mirar el determinante como un polinomio en el último nodo y usar sus raíces.

Por inducción en $n$. Para $n=0$ los dos lados valen 1 (el producto vacío). Supón la fórmula cierta para $n$ nodos $x_0,\dots,x_{n-1}$ distintos y define $D(t)=\det V(x_0,\dots,x_{n-1},t)$. Al desarrollar por la última fila, $(1,t,\dots,t^n)$, se ve que $D$ es un polinomio en $t$ de grado a lo sumo $n$ y que el coeficiente de $t^n$ es el cofactor de esa posición, $\det V(x_0,\dots,x_{n-1})$.

Si $t=x_i$ con $i<n$, la matriz tiene dos filas iguales y $D(x_i)=0$. Así, $D$ tiene las $n$ raíces distintas $x_0,\dots,x_{n-1}$, y por tanto

$$
D(t)=\det V(x_0,\dots,x_{n-1})\,\prod_{i=0}^{n-1}(t-x_i).
$$

Con $t=x_n$ y la hipótesis de inducción queda el producto completo. Si los nodos anteriores no son distintos, los dos lados de la fórmula son cero.

∎

**Teorema 6.5** (existencia y unicidad). Para nodos distintos $x_0,\dots,x_n$ y datos cualesquiera hay **exactamente un** polinomio $p_n$ de grado $\le n$ con $p_n(x_i)=y_i$.

**Demostración · [Teorema 6.5](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-unico).** **Con Vandermonde.** Los nodos son distintos, así que ningún factor de [Teorema 6.4](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-det) es cero y $\det V\neq0$. El sistema [(6.1)](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#eq:an06-vandermonde) tiene una y solo una solución ([sistemas lineales](https://aaramirez.github.io/mate-algebra-lineal/01-sistemas-lineales.html), [determinantes](https://aaramirez.github.io/mate-algebra-lineal/04-determinantes.html)).

**Unicidad sin determinantes.** Si $p$ y $q$ cumplen las condiciones, $d=p-q$ tiene grado $\le n$ y se anula en $n+1$ puntos distintos. Un polinomio no nulo de grado $\le n$ tiene a lo sumo $n$ raíces, así que $d\equiv0$. La existencia sin determinantes sale de la fórmula de Lagrange de la sección siguiente.

∎

El teorema dice que el polinomio es **uno**. Lo que viene son distintas maneras de escribirlo; en aritmética exacta dan el mismo valor, y en la máquina no.

Resolver [(6.1)](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#eq:an06-vandermonde) es la peor de esas maneras. Cuesta del orden de $n^3$ operaciones y, en la base de las potencias $1,x,x^2,\dots$, la matriz está mal condicionada: las columnas $x^9$ y $x^{10}$ se parecen demasiado en $[-1,1]$. Su número de condición (*condition number*) $\kappa_2$ ([cap. 13](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html)) con nodos equiespaciados vale $63{,}8$ para grado 5, $1{,}4\cdot10^4$ para grado 10 y $8{,}3\cdot10^8$ para grado 20.

## La forma de Lagrange y la forma baricéntrica

La idea de Lagrange es construir primero las respuestas a las preguntas más simples: ¿qué polinomio vale 1 en $x_j$ y 0 en los demás nodos?

**Definición 6.6** (base de Lagrange). El $j$-ésimo **polinomio de Lagrange** (*Lagrange basis polynomial*) es

$$
L_j(x)=\prod_{k\neq j}\frac{x-x_k}{x_j-x_k}.
$$

*Diagrama: **La base de Lagrange** con nodos 0, 1, 2 y 3. Cada $L_j$ vale 1 en su nodo y 0 en los otros tres. Entre nodos puede ser negativo. La suma de los cuatro es 1.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-3))

**Proposición 6.7** (fórmula de Lagrange). El polinomio interpolante es $p_n(x)=\displaystyle\sum_{j=0}^ny_j\,L_j(x)$.

**Demostración · [Proposición 6.7](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-lagrange).** Cada $L_j$ tiene grado $n$. En $x=x_i$ con $i\neq j$ el producto contiene el factor $x_i-x_i=0$; en $x=x_j$ todos los factores valen 1. Así, $L_j(x_i)$ es 1 si $i=j$ y 0 si no, y la suma vale $y_i$ en $x_i$. Por [Teorema 6.5](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-unico), ese es $p_n$.

∎

**Ejemplo 6.8** (tres puntos a mano). Por $(0,1)$, $(1,3)$ y $(3,2)$, en $x=2$: $L_0(2)=\frac{(1)(-1)}{(-1)(-3)}=-\frac13$, $L_1(2)=\frac{(2)(-1)}{(1)(-2)}=1$ y $L_2(2)=\frac{(2)(1)}{(3)(2)}=\frac13$. Entonces $p_2(2)=-\frac13+3+\frac23=\frac{10}3$.

Tal cual está escrita, la fórmula cuesta del orden de $n^2$ operaciones **en cada** $x$. Se puede reorganizar para pagar $n^2$ una sola vez. Define $\omega_{n+1}(x)=\prod_{i=0}^n(x-x_i)$, el **polinomio nodal** (*nodal polynomial*), y los **pesos baricéntricos** (*barycentric weights*)

$$
w_j=\frac1{\prod_{k\neq j}(x_j-x_k)} .\tag{6.2}
$$

**Teorema 6.9** (fórmulas baricéntricas). Para $x$ distinto de los nodos,

$$
p_n(x)=\omega_{n+1}(x)\sum_{j=0}^n\frac{w_j}{x-x_j}\,y_j
\qquad\text{y}\qquad
p_n(x)=\frac{\displaystyle\sum_j\frac{w_j}{x-x_j}\,y_j}{\displaystyle\sum_j\frac{w_j}{x-x_j}} .
$$

**Demostración · [Teorema 6.9](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-bari).** Como $L_j(x)=w_j\prod_{k\neq j}(x-x_k)=\omega_{n+1}(x)\,\dfrac{w_j}{x-x_j}$, sumar $y_jL_j$ da la primera. Aplicada a los datos $y_j=1$, cuyo interpolante es la constante 1, da

$$
1=\omega_{n+1}(x)\sum_j\frac{w_j}{x-x_j}.
$$

Al dividir la primera fórmula por esta identidad, $\omega_{n+1}$ se cancela y queda la segunda.

∎

La segunda forma es la que usan las bibliotecas, como `scipy.interpolate.BarycentricInterpolator`: con los pesos calculados, cada evaluación cuesta del orden de $n$. Además, multiplicar todos los pesos por el mismo número no cambia el cociente. Para nodos equiespaciados bastan $w_j=(-1)^j\binom nj$, y para los de Chebyshev (que aparecen más abajo), $w_j=(-1)^j\operatorname{sen}\frac{(2j+1)\pi}{2n+2}$.

**Ejemplo 6.10** (los mismos tres puntos). Los pesos son $w_0=\frac13$, $w_1=-\frac12$, $w_2=\frac16$. En $x=2$, los cocientes $w_j/(x-x_j)$ valen $\frac16$, $-\frac12$, $-\frac16$. Numerador: $\frac16-\frac32-\frac13=-\frac53$. Denominador: $-\frac12$. Cociente: $\frac{10}3$.

### Dos cosas distintas: el problema y el algoritmo

¿Cuánto cambia el polinomio si los datos cambian un poco? Si $\tilde y_j=y_j+\delta_j$, entonces $\tilde p(x)-p(x)=\sum\delta_jL_j(x)$, así que

$$
\max_{[a,b]}\lvert\tilde p-p\rvert\le\Lambda_n\max_j\lvert\delta_j\rvert,
\qquad \Lambda_n=\max_{x\in[a,b]}\sum_{j=0}^n\lvert L_j(x)\rvert .\tag{6.3}
$$

$\Lambda_n$ es la **constante de Lebesgue** (*Lebesgue constant*): el número de condición del problema de interpolar ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)). Depende solo de los nodos.

| Número de nodos | 5 | 10 | 20 | 40 |
|---|---|---|---|---|
| $\Lambda$, equiespaciados | 2,2 | 18 | 5890 | $2{,}4\cdot10^9$ |
| $\Lambda$, de Chebyshev | 2,0 | 2,4 | 2,9 | 3,3 |

Con nodos equiespaciados $\Lambda_n$ crece exponencialmente, esencialmente como $2^n$. Con nodos de Chebyshev crece como un logaritmo. Una $\kappa_2(V)$ enorme no dice que interpolar sea difícil, sino que las potencias son una mala base. La forma baricéntrica es estable con nodos de Chebyshev; con nodos equiespaciados ningún algoritmo arregla un $\Lambda_n$ grande.

> **Laboratorio interactivo: Vandermonde frente a baricéntrica: sube el número de nodos y compara el número de condición de la matriz con la estabilidad de la fórmula baricéntrica**
>
> Los datos salen de un polinomio conocido, así que el error que ves es solo de cálculo. Sube los nodos con $T_{n-1}$, cambia a Chebyshev y compara los dos métodos. Después elige $x^3-x/2$: ¿un $\kappa$ grande garantiza un desastre?
>
> Los datos son los valores de un polinomio q de grado menor que n, así que el interpolante exacto es q: todo lo que se vea es error de cálculo. Tₙ₋₁(x) = cos((n − 1) arccos x) nunca pasa de 1 en valor absoluto en [−1, 1].
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-lab-2

Con nodos de Chebyshev y datos $T_{n-1}$, a los 45 nodos la baricéntrica se equivoca en el orden de $10^{-14}$ y Vandermonde en el orden de 1 (las cifras cambian con la máquina). Con los datos de la cúbica, en cambio, los dos aciertan: $\kappa$ mide el **peor** caso, y estos datos no lo son.

## La forma de Newton y las diferencias divididas

La fórmula de Lagrange tiene un defecto: si llega un punto nuevo, cambian todos los $L_j$. Newton escribe el polinomio de modo que cada punto **agregue un término** y deje los anteriores como estaban.

**Definición 6.11** (diferencia dividida). La **diferencia dividida** (*divided difference*) $f[x_0,\dots,x_k]$ es el coeficiente de $x^k$ del polinomio de grado $\le k$ que interpola a $f$ en $x_0,\dots,x_k$.

Como el polinomio es único, $f[x_0,\dots,x_k]$ no depende del **orden** de los nodos.

**Teorema 6.12** (forma de Newton)

$$
p_n(x)=\sum_{k=0}^nf[x_0,\dots,x_k]\prod_{i=0}^{k-1}(x-x_i).
$$

**Demostración · [Teorema 6.12](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-newton).** Por inducción. Para $n=0$, $p_0=f(x_0)=f[x_0]$. Sea $n\ge1$. La diferencia $d=p_n-p_{n-1}$ tiene grado $\le n$ y se anula en $x_0,\dots,x_{n-1}$, donde los dos interpolan lo mismo. Entonces $d(x)=c\,(x-x_0)\cdots(x-x_{n-1})$. El coeficiente de $x^n$ de $d$ es $c$, y también es el de $p_n$, porque $p_{n-1}$ no llega a ese grado. Luego $c=f[x_0,\dots,x_n]$.

∎

Falta calcular los coeficientes sin resolver nada.

**Teorema 6.13** (recurrencia de las diferencias divididas). $f[x_i]=f(x_i)$ y, para $k\ge1$,

$$
f[x_0,\dots,x_k]=\frac{f[x_1,\dots,x_k]-f[x_0,\dots,x_{k-1}]}{x_k-x_0}.
$$

**Demostración · [Teorema 6.13](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-recurrencia).** Sean $q$ el interpolante en $x_0,\dots,x_{k-1}$ y $r$ el interpolante en $x_1,\dots,x_k$. Considera

$$
s(x)=\frac{(x-x_0)\,r(x)-(x-x_k)\,q(x)}{x_k-x_0}.
$$

Tiene grado $\le k$. En $x_0$ vale $q(x_0)$; en $x_k$ vale $r(x_k)$; en un nodo intermedio $x_i$ vale $\frac{(x_i-x_0)-(x_i-x_k)}{x_k-x_0}f(x_i)=f(x_i)$. Así, $s$ es el interpolante en los $k+1$ nodos, y su coeficiente de $x^k$ es el de $r$ menos el de $q$, dividido por $x_k-x_0$.

∎

Los cálculos se ordenan en una **tabla triangular** (*divided difference table*):

*Diagrama: **Tabla de diferencias divididas** de la tabla de $\Phi$ en 0; 0,5; 1 y 1,5. Cada casilla usa sus dos vecinas de la izquierda. La diagonal de arriba da los coeficientes de Newton partiendo de $x=0$; la de abajo, partiendo de $1{,}5$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-4))

El programa no necesita guardar el triángulo: un solo arreglo que se sobrescribe **de abajo hacia arriba** basta. Si se recorriera de arriba hacia abajo, cada casilla usaría un valor ya cambiado.

*Diagrama: **El algoritmo.** Calcular los coeficientes cuesta del orden de $n^2$ operaciones; evaluar, del orden de $n$, anidando los productos como en Horner ([cap. 5](https://aaramirez.github.io/mate-analisis-numerico/05-raices-de-polinomios.html)).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-5))

En el laboratorio se agregan los puntos en el orden que quieras. Arranca con 1 y 1,5, el segmento del [Ejemplo 6.2](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-ej-recta), que da $0{,}87806$. Agrega $0{,}5$ y $2$: el cúbico da $0{,}884448$. Con los siete puntos, $0{,}884864$.

> **Laboratorio interactivo: Diferencias divididas: agrega puntos uno a uno y mira la tabla crecer en diagonal y el polinomio de Newton cambiar solo en su último término**
>
> Pulsa los botones en distinto orden. Cada punto añade una fila a la tabla y un término al polinomio; los anteriores no se tocan. Con los siete puntos, el coeficiente final no depende del orden.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-lab-3

## El error de interpolación: el teorema con el término f⁽ⁿ⁺¹⁾(ξ), demostrado

Entre los nodos, ¿cuánto se separa $p_n$ de $f$? La respuesta se parece al resto de [Taylor](https://aaramirez.github.io/mate-calculo/07-taylor.html).

**Teorema 6.14** (error de interpolación). Sea $f$ con $n+1$ derivadas en $[a,b]$, con nodos distintos en $[a,b]$, y sea $x\in[a,b]$. Existe $\xi$ en el menor intervalo que contiene a $x$ y a los nodos tal que

$$
f(x)-p_n(x)=\frac{f^{(n+1)}(\xi)}{(n+1)!}\,\omega_{n+1}(x).
$$

**Demostración · [Teorema 6.14](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-error).** *Idea:* fabricar una función con $n+2$ ceros y aplicar Rolle hasta que quede uno.

Si $x$ es un nodo, los dos lados son cero. Si no, $\omega_{n+1}(x)\neq0$; sea $K=\dfrac{f(x)-p_n(x)}{\omega_{n+1}(x)}$ y

$$
g(t)=f(t)-p_n(t)-K\,\omega_{n+1}(t).
$$

$g$ se anula en los $n+1$ nodos y, por la elección de $K$, también en $t=x$: tiene $n+2$ ceros distintos. Por el teorema de Rolle, entre dos ceros consecutivos hay un cero de $g'$; así $g'$ tiene al menos $n+1$, $g''$ al menos $n$, y $g^{(n+1)}$ al menos uno, $\xi$. Ahora, $p_n^{(n+1)}=0$ y $\omega_{n+1}^{(n+1)}=(n+1)!$, porque su término principal es $t^{n+1}$. Entonces

$$
0=g^{(n+1)}(\xi)=f^{(n+1)}(\xi)-K\,(n+1)!,
$$

y de ahí sale $K$.

∎

*Diagrama: **La cascada de Rolle** con tres nodos: $g$ tiene cuatro ceros (el hueco es el punto $x$), y cada derivada pierde a lo sumo uno.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-6))

El error tiene dos factores. El primero, $f^{(n+1)}(\xi)/(n+1)!$, depende de la **función**, y $\xi$ es desconocido: en la práctica se acota por el máximo de la derivada. El segundo, $\omega_{n+1}(x)$, depende solo de los **nodos**. Ese es el que se puede elegir.

**Ejemplo 6.15** (eˣ con tres nodos). Con nodos 0; 0,5 y 1, en $x=0{,}25$: $p_2(0{,}25)=1{,}271756$, $e^{0{,}25}=1{,}284025$ y el error es $0{,}012270$. Aquí $\omega_3(0{,}25)=0{,}046875$ y $f'''=e^x$ está entre $1$ y $e$ en $[0,1]$, así que el error debe estar entre $\frac{0{,}046875}6=0{,}0078$ y $\frac{0{,}046875\,e}6=0{,}0212$. Está.

**Corolario 6.16** (valor medio para diferencias divididas). Si $f$ tiene $n$ derivadas en un intervalo que contiene a $x_0,\dots,x_n$, hay un $\xi$ en él con $f[x_0,\dots,x_n]=\dfrac{f^{(n)}(\xi)}{n!}$.

**Demostración · [Corolario 6.16](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-medio).** $f-p_n$ tiene $n+1$ ceros; al aplicar Rolle $n$ veces, $(f-p_n)^{(n)}$ se anula en algún $\xi$. Y $p_n^{(n)}$ es la constante $n!\,f[x_0,\dots,x_n]$.

∎

Así, las diferencias divididas son derivadas medidas con datos. Además, si se agrega $x$ como nodo nuevo, la forma de Newton da $f(x)-p_n(x)=f[x_0,\dots,x_n,x]\,\omega_{n+1}(x)$: el **término siguiente** de la tabla estima el error.

> **Laboratorio interactivo: El término del error: mueve x entre los nodos y mira el producto ∏(x − xᵢ) y la cota con f⁽ⁿ⁺¹⁾ encerrar el error real**
>
> Empieza con $e^x$, 3 nodos y $x=0{,}5$. Mueve $x$: el error real queda siempre dentro del intervalo que da el teorema, y $f^{(n+1)}(\xi)$ cambia con $x$. Prueba la función de Runge y mira qué le pasa a la cota.
>
> Mueve x con el deslizador o arrastrando sobre la gráfica de ω.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-lab-4

### Por qué Φ converge, pero tarde

$\Phi$ es **entera** (*entire*: su serie converge en todas partes), y para ella la fórmula del error da una buena noticia. Sus derivadas son $\Phi^{(n+1)}=(-1)^nHe_n\,\varphi$, con $He_n$ los polinomios de Hermite, y la desigualdad de Cramér las acota por $0{,}44\sqrt{n!}$. En $[-8,8]$ cada factor de $\omega_{n+1}$ es a lo sumo 16, luego

$$
\lvert\Phi(x)-p_n(x)\rvert\le\frac{0{,}44\sqrt{n!}\,16^{n+1}}{(n+1)!}\;\xrightarrow[n\to\infty]{}\;0
$$

con **cualquier** colocación de nodos. Pero «tiende a cero» no dice cuándo: para $n=19$ la cota es del orden de $10^{14}$. Con nodos equiespaciados el error sube, con altibajos, hasta $3{,}6$ con 26 nodos y recién después baja ($1{,}23$ con 40). Con 60 nodos, en aritmética exacta, es $0{,}0097$; en doble precisión, varias décimas (cambia de una ejecución a otra). Con 100, exacto $1{,}5\cdot10^{-10}$ y en doble, del orden de $10^8$ o $10^9$ (con SciPy 1.18): la constante de Lebesgue amplifica el redondeo de los datos.

## Redes equiespaciadas: las fórmulas de Newton hacia adelante y hacia atrás

Las tablas impresas tienen paso constante $h$. Entonces las divisiones de la tabla se pueden sacar afuera y quedan puras restas.

**Definición 6.17** (diferencias hacia adelante y hacia atrás). Con $f_i=f(x_0+ih)$: $\Delta f_i=f_{i+1}-f_i$ y $\nabla f_i=f_i-f_{i-1}$. Las de orden $k$ se obtienen repitiendo la operación: $\Delta^kf_i=\Delta(\Delta^{k-1}f_i)$. Su álgebra es el tema del [cap. 12](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html).

**Proposición 6.18** (diferencias divididas con paso constante). $f[x_i,\dots,x_{i+k}]=\dfrac{\Delta^kf_i}{k!\,h^k}$.

**Demostración · [Proposición 6.18](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-dd-delta).** Por inducción en $k$; para $k=0$ no hay nada que probar. Con la recurrencia y $x_{i+k}-x_i=kh$,

$$
f[x_i,\dots,x_{i+k}]=\frac{\Delta^{k-1}f_{i+1}-\Delta^{k-1}f_i}{(k-1)!\,h^{k-1}\cdot kh}=\frac{\Delta^kf_i}{k!\,h^k}.
$$

∎

**Teorema 6.19** (fórmulas de Newton con paso constante). Con $x=x_0+sh$,

$$
p_n(x_0+sh)=\sum_{k=0}^n\frac{s(s-1)\cdots(s-k+1)}{k!}\,\Delta^kf_0 .
$$

Y con $x=x_n+sh$,

$$
p_n(x_n+sh)=\sum_{k=0}^n\frac{s(s+1)\cdots(s+k-1)}{k!}\,\nabla^kf_n .
$$

**Demostración · [Teorema 6.19](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-adelante).** En la forma de Newton con nodos $x_0,x_1,\dots$, el producto es $\prod_{i<k}(x-x_i)=h^ks(s-1)\cdots(s-k+1)$; con [Proposición 6.18](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-dd-delta) se cancelan las $h^k$.

Para la segunda, toma los nodos en el orden $x_n,x_{n-1},\dots$ (las diferencias divididas no dependen del orden). Entonces $\prod_{j<k}(x-x_{n-j})=h^ks(s+1)\cdots(s+k-1)$, y $f[x_{n-k},\dots,x_n]=\Delta^kf_{n-k}/(k!\,h^k)$, con $\Delta^kf_{n-k}=\nabla^kf_n$.

∎

**Hacia adelante** (*forward*) conviene al principio de la tabla y **hacia atrás** (*backward*) al final: así los primeros términos usan los puntos más cercanos.

**Ejemplo 6.20** (las dos puntas de la tabla de Φ). Con $h=0{,}5$, para $\Phi(0{,}25)$ es $s=0{,}5$ y las diferencias de arriba son $\Delta f_0=0{,}1915$, $\Delta^2f_0=-0{,}0417$, $\Delta^3f_0=-0{,}0162$. Con grado 3:

$$
0{,}5+0{,}5\,(0{,}1915)-0{,}125\,(-0{,}0417)+0{,}0625\,(-0{,}0162)=0{,}59995,
$$

contra $0{,}598706$. Para $\Phi(2{,}75)$, hacia atrás desde $x_n=3$ con $s=-0{,}5$, el grado 1 da $0{,}99625$; el 3, $0{,}99673$; el 6, $0{,}99733$; el valor es $0{,}997020$. En las puntas, más puntos no siempre ayudan.

Un error de redondeo en un dato se propaga por las diferencias altas y las hace crecer en vez de decrecer: es la señal para dejar de agregar términos ([cap. 12](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html)).

## El fenómeno de Runge y los nodos de Chebyshev

En 1901 Carl Runge mostró una función suave para la que subir el grado con nodos equiespaciados es catastrófico:

$$
r(x)=\frac1{1+25x^2},\qquad x\in[-1,1].
$$

Es el **fenómeno de Runge** (*Runge's phenomenon*). A diferencia de $\Phi$, $r$ tiene singularidades complejas en $\pm0{,}2\,i$, muy cerca del intervalo, y sus derivadas crecen como $(n+1)!\,5^{n+1}$. Con nodos equiespaciados el error **no tiende a cero** cerca de $\pm1$ (aproximadamente para $\lvert x\rvert>0{,}73$): crece sin límite.

El otro factor del error, $\omega_{n+1}$, sí está en nuestras manos. ¿Qué nodos hacen más pequeño su máximo?

**Definición 6.21** (polinomios y nodos de Chebyshev). El **polinomio de Chebyshev** (*Chebyshev polynomial*) $T_k$ es el que cumple $T_k(\cos\theta)=\cos k\theta$; satisface $T_0=1$, $T_1=x$ y $T_{k+1}=2xT_k-T_{k-1}$. Los **nodos de Chebyshev** (*Chebyshev nodes*) de primera clase son los ceros de $T_{n+1}$:

$$
x_k=\cos\frac{(2k+1)\pi}{2(n+1)},\qquad k=0,\dots,n.
$$

La recurrencia sale de $\cos(k+1)\theta+\cos(k-1)\theta=2\cos\theta\cos k\theta$, y muestra que $T_k$ es un polinomio de grado $k$, con coeficiente principal $2^{k-1}$ para $k\ge1$.

*Diagrama: **Proyectar ángulos iguales.** Los nodos de Chebyshev son las sombras de puntos repartidos parejo en una semicircunferencia: se apiñan en los bordes, justo donde el polinomio se desbocaba.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-7))

**Teorema 6.22** (el polinomio nodal de Chebyshev). Con los nodos de Chebyshev, $\omega_{n+1}=2^{-n}\,T_{n+1}$ y por tanto $\displaystyle\max_{[-1,1]}\lvert\omega_{n+1}\rvert=2^{-n}$.

**Demostración · [Teorema 6.22](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-omega).** $2^{-n}T_{n+1}$ tiene grado $n+1$, coeficiente principal 1 y los ceros $x_k$: es $\omega_{n+1}$. Y $\lvert T_{n+1}(\cos\theta)\rvert=\lvert\cos(n+1)\theta\rvert\le1$, con igualdad en $\theta=0$.

∎

Ningún polinomio de grado $n+1$ con coeficiente principal 1 tiene un máximo menor que $2^{-n}$ en $[-1,1]$; se demuestra en el [cap. 9](https://aaramirez.github.io/mate-analisis-numerico/09-aproximacion-uniforme-y-racional.html). Son, en ese sentido, los mejores nodos posibles para el factor $\omega$. En un intervalo $[a,b]$ se usan $\frac{a+b}2+\frac{b-a}2x_k$.

*Diagrama: **El factor que se puede elegir**, con 11 nodos. Equiespaciados: $\lvert\omega\rvert$ llega a $0{,}0085$ junto a los bordes. Chebyshev: todas las ondas miden lo mismo, $2^{-10}\approx0{,}00098$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-8))

> **Laboratorio interactivo: Runge contra Chebyshev: sube el grado con nodos equiespaciados y con nodos de Chebyshev y compara el error máximo**
>
> Empieza en grado 5 y sube. En grado 5 ganan los equiespaciados ($0{,}433$ contra $0{,}556$), y también en el 7; del 8 en adelante gana Chebyshev. Cambia a $\Phi$ en $[-3,3]$, $[-5,5]$ y $[-8,8]$, y a $\lvert x\rvert$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-lab-5

*Diagrama: **Error máximo contra grado.** Para Runge, equiespaciados diverge (de $0{,}43$ en grado 5 a $1{,}05\cdot10^5$ en grado 40) y Chebyshev converge ($2{,}9\cdot10^{-4}$). Para $\Phi$, equiespaciados sube antes de bajar.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-9))

Con Chebyshev, el error de Runge baja a razón geométrica: entre los grados 20 y 40 pasa de $0{,}0153$ a $0{,}000289$, un factor de $\approx1{,}22$ por grado, que es $0{,}2+\sqrt{1{,}04}$, un número fijado por la posición de las singularidades. No toda función es tan amable: con $\lvert x\rvert$, que no es derivable en 0, la convergencia es lenta. Y para Runge en grado 5 Chebyshev es **peor**: el teorema minimiza el máximo de $\omega$, no el error de cada función. Otra salida es renunciar a un solo polinomio y pegar varios de grado bajo: los splines del [cap. 7](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html). El pico de Runge vuelve al integrar ([cap. 11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html)).

### Práctica (en la terminal): Interpolar una tabla de Φ en [−8, 8] con SciPy

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), con el entorno activado.

```
# Windows
cd $HOME\numerico
.venv\Scripts\activate

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `tabla_phi.py`.

```
import sys
import numpy as np
import matplotlib.pyplot as plt
from scipy.interpolate import BarycentricInterpolator
from scipy.special import ndtr

sys.stdout.reconfigure(encoding="utf-8")

a = 8.0
t = np.linspace(-a, a, 20001)

def equiespaciados(n):
    return np.linspace(-a, a, n)

def chebyshev(n):
    k = np.arange(n)
    return -a * np.cos((2 * k + 1) * np.pi / (2 * n))

fig, ejes = plt.subplots(2, 1, sharex=True, figsize=(8, 7))
for eje, (nombre, nodos) in zip(ejes, [("equiespaciados", equiespaciados),
                                       ("de Chebyshev", chebyshev)]):
    print(f"Nodos {nombre}")
    for n in (5, 10, 20):
        x = nodos(n)
        p = BarycentricInterpolator(x, ndtr(x))
        error = np.abs(p(t) - ndtr(t))
        k = error.argmax()
        print(f"  n = {n:2d}: error máximo {error[k]:.3g} "
              f"en x = {abs(t[k]):.2f} (o su simétrico)")
        eje.semilogy(t, error + 1e-17, label=f"{n} nodos")
    eje.set_title(f"Nodos {nombre}")
    eje.set_ylabel("|p(x) − Φ(x)|")
    eje.set_ylim(1e-7, 10)
    eje.legend(loc="lower right")
ejes[1].set_xlabel("x")
fig.tight_layout()
plt.savefig("tabla_phi.png", dpi=120)
plt.show()
```

2. Ejecútalo con `python tabla_phi.py`. Con equiespaciados imprime los errores máximos 0,219, 0,613 y 2,72; con Chebyshev, 0,24, 0,0553 y 0,0021.

**Qué observar:** con nodos equiespaciados el error máximo sube con el número de nodos y se concentra junto a los bordes (en $\lvert x\rvert\approx7{,}8$ con 20). Con nodos de Chebyshev baja. Con 5 nodos Chebyshev todavía no gana. Cambia a 40 y 60 nodos y compara con lo dicho sobre el redondeo.

## Interpolación inversa: buscar el x de un valor dado de la tabla

¿Para qué $x$ vale $\Phi(x)=0{,}975$? El verdadero es $1{,}959964$. La **interpolación inversa** (*inverse interpolation*) es un truco barato: si $f$ es monótona, intercambia las columnas de la tabla y trata a $x$ como función de $y$. Luego evalúa en $y=0{,}975$. No hay que resolver ninguna ecuación.

Con los dos puntos que rodean al valor sale $1{,}975$. ¿Mejora con más? Con 3, 4, 5 y 6 puntos se obtiene $1{,}9710$; $1{,}9496$; $1{,}9508$ y $2{,}0101$. El último es el **peor**.

*Diagrama: **Cambiar los ejes cambia el problema.** $\Phi$ es plana cerca de 1; su inversa, en el mismo lugar, sube casi en vertical y sus nodos en $y$ quedan muy desparejos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-diagrama-10))

La razón está en la fórmula del error, aplicada a $\Phi^{-1}$. Su derivada es $1/\varphi(x)$: vale $2{,}5$ en $y=0{,}5$ y $17$ en $y=0{,}975$, y se va a infinito cuando $y\to1$. $\Phi^{-1}$ tiene singularidades en $y=0$ y $y=1$, a un paso de los datos, y ningún polinomio en $y$ las imita. Los nodos tampoco se pueden elegir: son los de la tabla.

El otro camino es construir $p(x)$ sobre la tabla directa y **resolver** $p(x)=0{,}975$ con un método del [cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html). Con 6 puntos da $1{,}960520$, error $5{,}6\cdot10^{-4}$. Tampoco se puede esperar mucho más: un error de redondeo de $5\cdot10^{-5}$ en la tabla se divide por $\varphi(1{,}96)\approx0{,}058$ y se vuelve hasta $9\cdot10^{-4}$ en $x$. Ese es el [condicionamiento](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html) de invertir.

> **Laboratorio interactivo: Interpolación inversa: elige un valor de la tabla de Φ, intercambia los ejes y mira la estimación del x frente al verdadero según cuántos puntos uses**
>
> Empieza con $y=0{,}975$ y 2 puntos. Sube a 6 y mira la gráfica de abajo. Repite con $y=0{,}9$ y con $y=0{,}995$, y compara la inversa con resolver $p(x)=y$.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#06-lab-6

La interpolación inversa de grado bajo, en cambio, es muy útil dentro de un buscador de raíces: con dos puntos es la secante y con tres es un ingrediente del método de Brent ([cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)).

> **En la práctica.** La forma baricéntrica es la base de [Chebfun](https://www.chebfun.org/), que representa funciones por sus valores en puntos de Chebyshev y opera con ellas como si fueran números. Fuera de los reales, la interpolación sobre cuerpos finitos sostiene los códigos de [Reed–Solomon](https://en.wikipedia.org/wiki/Reed%E2%80%93Solomon_error_correction) (discos compactos, códigos QR) y el [reparto de secretos de Shamir](https://en.wikipedia.org/wiki/Shamir%27s_secret_sharing), donde el secreto es $p(0)$ y se recupera con la fórmula de Lagrange.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Halla el polinomio interpolante de $(-1,2)$, $(0,1)$ y $(2,5)$ con la tabla de diferencias divididas.

**Pista.** Calcula $f[-1,0]$, $f[0,2]$ y después $f[-1,0,2]$.

**Solución.** $f[-1,0]=-1$, $f[0,2]=2$, $f[-1,0,2]=\frac{2-(-1)}3=1$. Entonces $p_2(x)=2-(x+1)+(x+1)x=x^2+1$.

**Ejercicio 6.2** ★☆☆. Al ejercicio anterior se le agrega el punto $(1,4)$. Halla $p_3$ sin rehacer las cuentas.

**Pista.** Con Newton solo falta un coeficiente y el nodo nuevo puede ir al final.

**Solución.** $f[2,1]=1$, $f[0,2,1]=-1$, $f[-1,0,2,1]=-1$. Así, $p_3(x)=x^2+1-(x+1)\,x\,(x-2)$. Comprobación: $p_3(1)=2+2=4$.

**Ejercicio 6.3** ★★☆. Acota el error al interpolar $\operatorname{sen}x$ con los nodos $0,\ \pi/4,\ \pi/2$ en $[0,\pi/2]$.

**Pista.** Con $x=\pi/4+th$ y $h=\pi/4$, $\omega_3=h^3\,t(t-1)(t+1)$.

**Solución.** El máximo de $\lvert t^3-t\rvert$ en $[-1,1]$ es $\frac2{3\sqrt3}$ (en $t=\pm1/\sqrt3$). Como $\lvert f'''\rvert\le1$, el error es a lo sumo $\frac{h^3}6\cdot\frac{2}{3\sqrt3}\approx0{,}0311$. El máximo real es $0{,}0235$.

**Ejercicio 6.4** ★★☆. Demuestra que $\sum_{j=0}^nx_j^m\,L_j(x)=x^m$ para $0\le m\le n$. ¿Qué dice con $m=0$?

**Pista.** ¿Qué polinomio interpola los datos $y_j=x_j^m$?

**Solución.** $x^m$ tiene grado $\le n$ y toma esos valores: por unicidad es el interpolante, y por la fórmula de Lagrange es la suma. Con $m=0$: $\sum L_j=1$.

**Ejercicio 6.5** ★★☆. Prueba que con nodos equiespaciados los pesos [(6.2)](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#eq:an06-pesos) son proporcionales a $(-1)^j\binom nj$.

**Pista.** Separa el producto en los $k<j$ y los $k>j$.

**Solución.** $\prod_{k\neq j}(x_j-x_k)=h^n\,j!\,(-1)^{n-j}(n-j)!$. Su inverso es $\dfrac{(-1)^{n-j}}{h^n\,n!}\dbinom nj$, proporcional a $(-1)^j\binom nj$.

**Ejercicio 6.6** ★★★. Demuestra que $f[x_0,\dots,x_n]=\sum_jw_j\,f(x_j)$ y deduce que $\sum_jw_j=0$ si $n\ge1$.

**Pista.** Mira el coeficiente de $x^n$ en la fórmula de Lagrange.

**Solución.** Cada $L_j$ tiene coeficiente principal $w_j$, así que el de $p_n$ es $\sum w_jf(x_j)$, que es la diferencia dividida por definición. Con $f\equiv1$ y $n\ge1$ el interpolante es la constante 1, sin término en $x^n$: $\sum w_j=0$.

**Ejercicio 6.7** ★★☆. Un programa imprime el error máximo para Runge:

`grado 20: equiespaciados 59.8223, Chebyshev 0.0153337`

`grado 40: equiespaciados 104668, Chebyshev 0.000289461`

Estima el factor por grado de cada familia y predice Chebyshev en grado 60.

**Pista.** Si el error es $C\rho^n$, el cociente entre los dos grados es $\rho^{20}$.

**Solución.** Equiespaciados: $(104668/59{,}82)^{1/20}\approx1{,}45$, crece. Chebyshev: $(0{,}000289/0{,}0153)^{1/20}\approx0{,}82$, es decir, se divide por $1{,}22$. En grado 60: $0{,}000289\cdot0{,}01888\approx5{,}5\cdot10^{-6}$.

**Ejercicio 6.8** ★★★. ¿Cuántos nodos de Chebyshev bastan en $[-1,1]$ para garantizar un error $\le10^{-6}$ al interpolar $e^x$?

**Pista.** Usa $\lvert f^{(n+1)}\rvert\le e$ y [Teorema 6.22](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html#an06-omega).

**Solución.** El error es a lo sumo $\dfrac{e}{(n+1)!\,2^n}$. Vale $8{,}4\cdot10^{-6}$ para $n=6$ y $5{,}3\cdot10^{-7}$ para $n=7$: bastan 8 nodos.

## Con la IA

### Prompt para la IA: Ponme a prueba: la tabla de diferencias

```
Dame cuatro puntos con números pequeños. Yo construiré la tabla de diferencias divididas y el polinomio de Newton. Después agrega un quinto punto y pídeme solo lo que cambia. Corrige cada casilla y dime en cuál me equivoqué primero.
```

### Prompt para la IA: Explícame el fenómeno de Runge con otro ejemplo

```
Explícame con una función distinta de 1/(1+25x²) por qué interpolar con nodos equiespaciados puede fallar. Separa el papel de las derivadas de la función y el del polinomio nodal, y di qué puedo comprobar yo en Python.
```

## La idea clave

Por $n+1$ puntos pasa exactamente un polinomio de grado $\le n$; Lagrange, la baricéntrica y Newton son tres maneras de escribirlo. Su error es el producto de algo que pone la función, $f^{(n+1)}(\xi)/(n+1)!$, por algo que ponen los nodos, $\omega_{n+1}(x)$. **El error de interpolar depende de la función y de dónde se ponen los nodos: los nodos se pueden elegir.**

## Pruébate

### Pruébate

- **¿Cuántos polinomios de grado $\le3$ pasan por 4 puntos con abscisas distintas?**
  Respuesta: Exactamente uno.
- **¿Y de grado $\le4$?**
  Respuesta: Infinitos: se suma cualquier múltiplo de $\omega_4$.
- **¿Qué ventaja tiene Newton sobre Lagrange al llegar un dato nuevo?**
  Respuesta: Se agrega un término y los anteriores no cambian.
- **¿Qué es $f[x_0,x_1]$?**
  Respuesta: La pendiente de la cuerda, $\frac{f(x_1)-f(x_0)}{x_1-x_0}$.
- **¿Qué factor del error depende de los nodos?**
  Respuesta: $\omega_{n+1}(x)$; el punto $\xi$ también, pero no se controla.
- **¿Una $\kappa$ enorme en la matriz de Vandermonde prueba que interpolar está mal condicionado?**
  Respuesta: No: eso lo mide la constante de Lebesgue, que con nodos de Chebyshev es pequeña.
- **¿Por qué la interpolación inversa de $\Phi$ empeora cerca de 1?**
  Respuesta: Porque $\Phi^{-1}$ tiene derivadas que crecen sin límite al acercarse a $y=1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los nodos de Chebyshev de segunda clase y por qué Chebfun los prefiere?
   Pista: busca «Chebyshev points of the second kind».
2. ¿Cómo se actualizan los pesos baricéntricos al agregar un nodo sin recalcularlos todos?
   Pista: está en el artículo de Berrut y Trefethen.
3. ¿Qué son los puntos de Leja y por qué el orden de los nodos importa en la forma de Newton con muchos puntos?
   Pista: busca «Leja points Newton interpolation».
4. ¿Cómo dice la teoría de variable compleja para qué funciones converge la interpolación equiespaciada?
   Pista: busca «Runge region potential theory interpolation».

## Para saber más

### Para saber más

- [Barycentric Lagrange Interpolation](https://people.maths.ox.ac.uk/trefethen/barycentric.pdf) · el artículo de Berrut y Trefethen en SIAM Review, en inglés
- [BarycentricInterpolator](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.BarycentricInterpolator.html) · la clase de SciPy de la práctica, en inglés
- [Runge's phenomenon](https://en.wikipedia.org/wiki/Runge%27s_phenomenon) · el fenómeno y sus remedios, en inglés; para leer más sobre dónde converge y dónde no, «On the Runge example», The American Mathematical Monthly 94 (Epperson, 1987)
- [Approximation Theory and Approximation Practice](https://www.chebfun.org/ATAP/) · la página del libro de Trefethen sobre Chebyshev, en inglés
- [DLMF, sección 3.3: interpolación](https://dlmf.nist.gov/3.3) · fórmulas de referencia del NIST, en inglés

---

# Interpolación de Hermite, splines cúbicos y dos variables

*Con veintiún puntos de una curva mansa, el polinomio que pasa por todos se equivoca en casi 60 unidades; veinte cúbicas pegadas con cuidado, en tres milésimas. Este capítulo interpola también las pendientes (Hermite), une polinomios de grado bajo con suavidad (splines cúbicos), demuestra que el spline natural es la curva que menos se dobla y lleva la idea a tablas de dos entradas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html.

El material de Matemática está en proceso de curado: puede tener errores.

Toma $21$ puntos equiespaciados de la función de Runge, $r(x)=1/(1+25x^2)$ en $[-1,1]$, y pide el polinomio que pasa por todos, de grado $20$. El [cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html) dice que existe y es único. También dice lo que ocurre: entre los puntos se aleja de $r$ hasta $59{,}8$, en una función que nunca pasa de $1$. Ahora une **los mismos** $21$ puntos con veinte trozos de grado tres, obligando a que en cada unión coincidan la altura, la pendiente y la segunda derivada. El error máximo es $0{,}0032$: unas diecinueve mil veces menor, con los mismos datos.

*Diagrama: **Los mismos datos, dos interpolantes** (aquí con $11$ puntos, para que la curva verde quepa). Un polinomio de grado $10$ se equivoca hasta en $1{,}92$; el spline cúbico natural, a rayas, en $0{,}022$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-1))

La moraleja no es que los polinomios sean malos, sino que un solo polinomio obliga a que cada dato influya en toda la curva con mucha fuerza. La salida es usar **muchos polinomios de grado bajo** y decidir con qué suavidad se pegan. Antes hace falta otra idea: pedirle a un polinomio no solo valores, también pendientes. La leyenda de colores es la del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html): exacto en azul continuo, aproximación principal en naranja a rayas, segundo método en verde, datos en círculos negros.

## Interpolación de Hermite: valores y derivadas, con diferencias divididas repetidas

> **Imagínalo así.** Para reconstruir el recorrido de un auto, dos fotos dicen dónde estaba a las 10:00 y a las 10:01. Si además cada foto muestra el velocímetro y el rumbo, casi no queda libertad: entre las dos hay pocas maneras suaves de ir. Los valores son las fotos; las derivadas, el velocímetro.

**Definición 7.1** (problema de Hermite). Dados nodos distintos $x_0,\dots,x_n$, valores $y_i$ y pendientes $d_i$, el **polinomio de Hermite** (*Hermite interpolating polynomial*) es un polinomio $H$ de grado $\le 2n+1$ con $H(x_i)=y_i$ y $H'(x_i)=d_i$ para todo $i$.

Son $2n+2$ condiciones y un polinomio de grado $\le 2n+1$ tiene $2n+2$ coeficientes. Que las cuentas cuadren no basta, pero aquí sí hay solución.

**Teorema 7.2** (existencia y unicidad). El problema de Hermite tiene exactamente una solución.

**Demostración · [Teorema 7.2](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-hermite-eu).** *Unicidad.* Sean $H$ y $G$ dos soluciones y $D=H-G$, de grado $\le 2n+1$. En cada nodo $D(x_i)=D'(x_i)=0$, así que $(x-x_i)^2$ divide a $D$. Los $n+1$ factores son coprimos, de modo que $\prod(x-x_i)^2$, de grado $2n+2$, divide a $D$. Solo es posible si $D=0$.

*Existencia.* La aplicación $p\mapsto\bigl(p(x_0),p'(x_0),\dots,p(x_n),p'(x_n)\bigr)$ es lineal, de los polinomios de grado $\le 2n+1$ (dimensión $2n+2$) a $\mathbb R^{2n+2}$. La unicidad dice que es inyectiva; entre espacios de la misma dimensión, inyectiva implica sobreyectiva.

∎

### Cómo se calcula: nodos repetidos

No hace falta resolver ese sistema. La forma de Newton del [cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html) sirve si cada nodo se **escribe dos veces** y, donde la diferencia dividida pediría $0/0$, se pone la derivada:

$$
f[x_i,x_i]=f'(x_i).\tag{7.1}
$$

**Proposición 7.3** (diferencias divididas con nodos repetidos). Sea $f$ derivable en los nodos. Con la lista $z=(x_0,x_0,x_1,x_1,\dots,x_n,x_n)$ y la regla [(7.1)](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#eq:an07-repetido), el polinomio de Newton $\sum_k f[z_0,\dots,z_k]\prod_{j<k}(x-z_j)$ es el de Hermite con $y_i=f(x_i)$ y $d_i=f'(x_i)$.

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-repetidos).** Separa cada par: usa los nodos distintos $x_i$ y $x_i+h$, y sea $p_h$ el polinomio de Newton. Cuando $h\to0$, cada casilla de la tabla tiene límite. Las de orden 1 de un mismo par tienden a $f'(x_i)$ por definición de derivada; las demás de orden 1, al cociente usual. En los órdenes superiores, el primero y el último nodo de la casilla son de pares distintos, así que el denominador tiende a un número no nulo, y por inducción la casilla converge a la de la tabla con repetidos. Por tanto los coeficientes de $p_h$ tienden a los de $p$, el polinomio del enunciado.

Como $p_h(x_i)=f(x_i)$, en el límite $p(x_i)=f(x_i)$. Para la pendiente, el teorema del valor medio da un $c_h$ entre $x_i$ y $x_i+h$ con $p_h'(c_h)=f[x_i,x_i+h]$. El lado derecho tiende a $f'(x_i)$; el izquierdo, a $p'(x_i)$, porque $c_h\to x_i$ y $p_h'\to p'$ uniformemente en un intervalo acotado.

∎

**Ejemplo 7.4** (Φ con dos puntos y dos pendientes). La distribución normal tiene una ventaja: su derivada $\varphi$ es gratis. En $0$ y $1$: $\Phi(0)=0{,}5$, $\Phi(1)=0{,}841345$, $\varphi(0)=0{,}398942$, $\varphi(1)=0{,}241971$. La tabla con nodos repetidos es la figura siguiente, y

$$
H(x)=0{,}5+0{,}398942\,x-0{,}057598\,x^2-0{,}041776\,x^2(x-1).
$$

En $x=0{,}5$ vale $0{,}690294$, contra $\Phi(0{,}5)=0{,}691462$: error $1{,}2\cdot10^{-3}$. La cuerda entre los mismos dos puntos da $0{,}670672$, con error $2{,}1\cdot10^{-2}$: casi dieciocho veces más.

*Diagrama: **Valores y pendientes.** La cuerda (verde) solo usa las alturas; la cúbica de Hermite (a rayas) además sale y llega con la inclinación correcta.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-2))

*Diagrama: **Diferencias divididas repetidas** para $\Phi$ en $0,0,1,1$. La primera fila son los coeficientes (el de orden 1, en naranja por venir de un nodo repetido).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-3))

### El error

**Teorema 7.5** (error de Hermite). Sea $f\in C^{2n+2}[a,b]$ y $H$ su polinomio de Hermite en nodos de $[a,b]$. Para cada $x\in[a,b]$ existe $\xi\in(a,b)$ con

$$
f(x)-H(x)=\frac{f^{(2n+2)}(\xi)}{(2n+2)!}\prod_{i=0}^n(x-x_i)^2 .
$$

**Demostración · [Teorema 7.5](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-hermite-error).** Si $x$ es un nodo, los dos lados valen cero. Si no, sea $\omega(t)=\prod(t-x_i)$ y

$$
g(t)=f(t)-H(t)-K\,\omega(t)^2,
$$

con $K$ elegido para que $g(x)=0$. Entonces $g$ se anula en $n+2$ puntos distintos (los nodos y $x$), y por Rolle $g'$ se anula en $n+1$ puntos estrictamente intermedios. Además $g'$ se anula en los $n+1$ nodos. Son $2n+2$ ceros distintos de $g'$. Aplicando Rolle otras $2n+1$ veces, $g^{(2n+2)}$ tiene un cero $\xi$. Como $H^{(2n+2)}=0$ y $(\omega^2)^{(2n+2)}=(2n+2)!$, queda $f^{(2n+2)}(\xi)=K\,(2n+2)!$. Sustituyendo $K$ en $g(x)=0$ sale la fórmula.

∎

**Corolario 7.6** (el caso de dos puntos). Con dos nodos separados $h$ y $H$ cúbico,

$$
\max_{[x_0,x_1]}\lvert f-H\rvert\le\frac{h^4}{384}\max_{[x_0,x_1]}\lvert f^{(4)}\rvert .
$$

**Demostración · [Corolario 7.6](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-hermite-cubico).** En el intervalo, $\lvert(x-x_0)(x-x_1)\rvert\le h^2/4$, máximo en el punto medio. Su cuadrado es a lo sumo $h^4/16$, y $\tfrac1{16\cdot4!}=\tfrac1{384}$.

∎

Para $\Phi$ en $[0,1]$, $\lvert\Phi^{(4)}(x)\rvert=\lvert x^3-3x\rvert\varphi(x)$ llega a $0{,}5506$, y la cota es $1{,}43\cdot10^{-3}$. El error máximo real es $1{,}17\cdot10^{-3}$: cota ajustada.

**Observación 7.7** (El hilo). En el [cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html), la tabla de $\Phi$ en $x=0(0{,}5)3$ con cuatro decimales dio en $x=1{,}2$ el valor $0{,}878060$ por interpolación lineal y $0{,}884864$ con el polinomio de grado $6$. Aquí, con la **misma tabla**, el spline cúbico natural da $s(1{,}2)=0{,}884856$, contra $\Phi(1{,}2)=0{,}884930$: error $7\cdot10^{-5}$, del orden del redondeo de la tabla ($5\cdot10^{-5}$). Y con las pendientes $\varphi(x_i)$ se puede usar Hermite, como arriba.

> **Laboratorio interactivo: Hermite contra Lagrange: fija valores y pendientes en tres puntos, arrastra las pendientes y mira cómo Hermite las respeta y Lagrange no**
>
> Empieza con las pendientes verdaderas y compara los dos errores máximos. Después arrastra un anillo: la cúbica sigue pasando por los tres puntos, pero con la inclinación que le impongas. Prueba «Pendientes cero» y observa que más datos solo ayudan si son correctos.
>
> Arrastra los anillos (o usa los deslizadores): la curva de Hermite pasa por cada punto con la pendiente que le pidas; la parábola de Lagrange solo mira los valores y no cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-lab-1

## Interpolación segmentaria lineal y su error

La manera más vieja de leer «entre renglones» es unir los puntos vecinos con segmentos: **interpolación lineal a trozos** o segmentaria (*piecewise linear interpolation*). En el tramo $[x_i,x_{i+1}]$, con $h_i=x_{i+1}-x_i$,

$$
\ell(x)=y_i+\delta_i\,(x-x_i),\qquad \delta_i=\frac{y_{i+1}-y_i}{h_i}.
$$

**Teorema 7.8** (error de la interpolación lineal). Sea $f\in C^2[a,b]$, con nodos de paso máximo $h$ que cubren $[a,b]$, y $M_2=\max\lvert f''\rvert$. Entonces

$$
\max_{[a,b]}\lvert f-\ell\rvert\le\frac{h^2}{8}\,M_2 .
$$

**Demostración · [Teorema 7.8](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-lineal).** Basta un tramo $[c,d]$ de ancho $\le h$. Para $x\in(c,d)$ sea $g(t)=f(t)-\ell(t)-K(t-c)(t-d)$, con $K$ tal que $g(x)=0$. Como $g$ tiene tres ceros distintos, por Rolle dos veces $g''$ tiene un cero $\xi$: $f''(\xi)=2K$. Entonces

$$
f(x)-\ell(x)=\tfrac12 f''(\xi)\,(x-c)(x-d),
$$

y $\lvert(x-c)(x-d)\rvert\le h^2/4$.

∎

*Diagrama: **La cota $h^2M_2/8$.** Entre la curva y la cuerda, la separación depende de cuánto se dobla la curva ($M_2$) y del ancho al cuadrado.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-4))

La cota no se puede mejorar: con una parábola $f(x)=x^2$ se alcanza en el punto medio. Sirve además para **diseñar tablas**. Para $\Phi$, $M_2=\varphi(1)=0{,}241971$ (el máximo de $\lvert-x\varphi(x)\rvert$ está en $x=1$), y un error menor que $5\cdot10^{-5}$ pide $h\le0{,}0406$: unas $75$ entradas entre $0$ y $3$. Con cúbicas de Hermite basta $h\le0{,}43$, siete tramos. Partir el paso en dos divide el error lineal por $4$ y el de Hermite por $16$.

La lineal es continua pero tiene **quiebres**: su derivada salta en cada nodo. Para dibujar o para estimar pendientes eso molesta.

## Splines cúbicos: condiciones de continuidad y el sistema tridiagonal

Un **junquillo** (*spline*, en inglés) es la regla flexible con que los dibujantes de barcos y aviones trazaban curvas: se la sujeta en puntos con pesas y ella adopta la forma que menos la obliga a doblarse. La versión matemática:

**Definición 7.9** (spline cúbico interpolante). Con nudos (*knots*) $a=x_0<x_1<\dots<x_n=b$, un **spline cúbico** (*cubic spline*) es una función $s$ que es un polinomio de grado $\le3$ en cada $[x_i,x_{i+1}]$, con $s$, $s'$ y $s''$ continuas en todo $[a,b]$. Interpola si $s(x_i)=y_i$.

Contemos: hay $4n$ coeficientes. Interpolar en los dos extremos de cada trozo da $2n$ condiciones; las continuidades de $s'$ y $s''$ en los $n-1$ nudos interiores, $2n-2$. Son $4n-2$: **sobran dos libertades**, que fijan las condiciones de borde de la sección siguiente.

> **Laboratorio interactivo: El junquillo del dibujante: arrastra los puntos y compara el polinomio de grado alto con el spline cúbico que pasa por ellos**
>
> Empieza con los $11$ puntos de Runge. Sube un punto del centro y mira qué le pasa a cada curva junto a los bordes. Con el escalón, fíjate si el spline se sale del rango de los datos.
>
> Arrastra hacia arriba o hacia abajo: se mueve el punto de la columna donde empiezas. Compara lo que hace cada curva lejos del punto que moviste.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-lab-2

### Los momentos

El truco es elegir como incógnitas las segundas derivadas en los nudos, $M_i=s''(x_i)$, que se llaman **momentos** (*moments*). Como $s$ es cúbica a trozos, $s''$ es lineal a trozos y continua: queda determinada por los $M_i$. Integrando dos veces y fijando las constantes con $s(x_i)=y_i$ y $s(x_{i+1})=y_{i+1}$ resulta, en el tramo $i$,

$$
\begin{aligned}
S_i(x)={}&\frac{M_i(x_{i+1}-x)^3+M_{i+1}(x-x_i)^3}{6h_i}\\
&+\Bigl(\frac{y_i}{h_i}-\frac{M_ih_i}{6}\Bigr)(x_{i+1}-x)\\
&+\Bigl(\frac{y_{i+1}}{h_i}-\frac{M_{i+1}h_i}{6}\Bigr)(x-x_i).
\end{aligned}\tag{7.2}
$$

Comprueba que $S_i''(x_i)=M_i$, $S_i''(x_{i+1})=M_{i+1}$, $S_i(x_i)=y_i$ y $S_i(x_{i+1})=y_{i+1}$. Falta que $s'$ no salte.

**Proposición 7.10** (las ecuaciones de los momentos). La derivada $s'$ es continua en el nudo interior $x_i$ si y solo si

$$
h_{i-1}M_{i-1}+2(h_{i-1}+h_i)M_i+h_iM_{i+1}=6(\delta_i-\delta_{i-1}).
$$

**Demostración · [Proposición 7.10](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-sistema).** Derivando [(7.2)](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#eq:an07-trozo) y evaluando en los extremos:

$$
\begin{aligned}
S_i'(x_i)&=\delta_i-\frac{h_i}{6}(2M_i+M_{i+1}),\\
S_{i-1}'(x_i)&=\delta_{i-1}+\frac{h_{i-1}}{6}(M_{i-1}+2M_i).
\end{aligned}
$$

Igualar las dos expresiones y multiplicar por $6$ da la ecuación.

∎

Cada ecuación toca solo tres incógnitas vecinas: la matriz es **tridiagonal** (*tridiagonal*).

*Diagrama: **Un spline por dentro.** Tres cúbicas pegadas, y debajo su segunda derivada: una quebrada continua cuyos vértices son los momentos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-5))

**Ejemplo 7.11** (tasas por edad). Tasas de mortalidad por mil, **inventadas** para el ejemplo: edades $30, 40, 50, 60, 70, 80$ con $1{,}2$; $2{,}1$; $4{,}6$; $10{,}9$; $26{,}4$; $62{,}0$. Con $h=10$ y $M_0=M_5=0$, dividiendo cada fila por $h$:

$$
\begin{pmatrix}4&1&0&0\\1&4&1&0\\0&1&4&1\\0&0&1&4\end{pmatrix}
\begin{pmatrix}M_1\\M_2\\M_3\\M_4\end{pmatrix}=
\begin{pmatrix}0{,}096\\0{,}228\\0{,}552\\1{,}206\end{pmatrix}.
$$

La solución es $M_1=0{,}014153$, $M_2=0{,}039388$, $M_3=0{,}056297$ y $M_4=0{,}287426$. Con [(7.2)](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#eq:an07-trozo) salen las edades que la tabla no trae: $s(35)=1{,}5615$, $s(65)=16{,}5017$ y $s(75)=42{,}4036$. Graduar tasas de verdad, con datos ruidosos, pide además suavizar: es tema de [Matemática actuarial](https://aaramirez.github.io/mate-matematica-actuarial/15-graduacion-de-tasas.html).

> **Laboratorio interactivo: El sistema tridiagonal: mueve un solo dato y mira cambiar todos los momentos del spline, con la matriz y su solución a la vista**
>
> Mueve el dato de la edad 60 y observa las barras: cambian todos los momentos. Pasa después a «Once datos iguales», levanta el del centro y lee la razón entre momentos vecinos.
>
> Mueve un solo dato y mira las barras: cambian **todos** los momentos, no solo los vecinos. La matriz no cambia; cambia el lado derecho.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-lab-3

La influencia de un dato es **global pero se apaga**: con paso constante, cada paso hacia afuera multiplica el efecto aproximadamente por $\sqrt3-2=-0{,}268$, con el signo alternado.

### ¿Tiene siempre solución?

**Lema 7.12** (diagonal estrictamente dominante). Si en cada fila de $A$ se cumple $\lvert a_{ii}\rvert>\sum_{j\ne i}\lvert a_{ij}\rvert$, entonces $A$ es invertible.

**Demostración · [Lema 7.12](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-dominante).** Supón $Av=0$ con $v\neq0$ y toma $i$ con $\lvert v_i\rvert$ máximo. La fila $i$ da $a_{ii}v_i=-\sum_{j\ne i}a_{ij}v_j$, y por tanto

$$
\lvert a_{ii}\rvert\,\lvert v_i\rvert\le\sum_{j\ne i}\lvert a_{ij}\rvert\,\lvert v_j\rvert\le\Bigl(\sum_{j\ne i}\lvert a_{ij}\rvert\Bigr)\lvert v_i\rvert<\lvert a_{ii}\rvert\,\lvert v_i\rvert,
$$

una contradicción.

∎

En las filas interiores la diagonal es $2(h_{i-1}+h_i)$, el doble de la suma de las otras dos: la matriz es **estrictamente diagonal dominante** (*strictly diagonally dominant*). La eliminación en ese caso no necesita intercambiar filas ([cap. 13](https://aaramirez.github.io/mate-analisis-numerico/13-sistemas-lineales-numericos.html)) y, al haber una sola entrada bajo la diagonal, cuesta un número de operaciones proporcional a $n$: el **algoritmo de Thomas** (*Thomas algorithm*).

*Diagrama: **Cómo armar un spline**, desde los datos hasta evaluar en un punto.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-6))

## Splines natural, sujeto y no-nudo: qué condición de borde elegir

| Nombre | Condición | Filas extra |
|---|---|---|
| **natural** (*natural*) | $s''(a)=s''(b)=0$ | $M_0=M_n=0$ |
| **sujeto** (*clamped*) | $s'(a)$ y $s'(b)$ dados | ver abajo |
| **no-nudo** (*not-a-knot*) | $s'''$ continua en $x_1$ y $x_{n-1}$ | ver abajo |

Para el sujeto con pendientes $\alpha$ y $\beta$, de las derivadas de la demostración anterior:

$$
\begin{aligned}
2h_0M_0+h_0M_1&=6(\delta_0-\alpha),\\
h_{n-1}M_{n-1}+2h_{n-1}M_n&=6(\beta-\delta_{n-1}).
\end{aligned}
$$

En el no-nudo, $s'''$ es constante en cada tramo, $(M_{i+1}-M_i)/h_i$; pedir que no salte en $x_1$ significa que los dos primeros trozos son **la misma cúbica**, y $x_1$ deja de ser un nudo de verdad. De ahí el nombre.

**Teorema 7.13** (existencia y unicidad del spline). Para datos cualesquiera hay un único spline natural y un único spline sujeto. Si $n\ge3$, también hay un único no-nudo.

**Demostración · [Teorema 7.13](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-unicidad).** *Natural:* con $M_0=M_n=0$ queda el sistema de las filas interiores, estrictamente diagonal dominante. *Sujeto:* las filas extra tienen diagonal $2h$ contra $h$; todo el sistema es dominante. En ambos casos se aplica el [Lema 7.12](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-dominante).

*No-nudo:* la condición en $x_1$ permite despejar $M_0=M_1-\tfrac{h_0}{h_1}(M_2-M_1)$. Al sustituir en la primera fila interior y dividir por $(h_0+h_1)/h_1$ queda

$$
(h_0+2h_1)\,M_1+(h_1-h_0)\,M_2=\frac{6h_1(\delta_1-\delta_0)}{h_0+h_1}.
$$

Como $h_0+2h_1>\lvert h_1-h_0\rvert$, la fila sigue siendo dominante. Con la otra punta ocurre lo mismo, y $n\ge3$ asegura que son dos filas distintas.

∎

### Cuánto se equivoca cada uno

**Teorema 7.14** (orden del spline sujeto (Hall y Meyer, enunciado)). Si $f\in C^4[a,b]$ y $s$ es su spline sujeto con las pendientes de $f$, con $h=\max h_i$,

$$
\max_{[a,b]}\lvert f-s\rvert\le\frac{5}{384}\,h^4\max_{[a,b]}\lvert f^{(4)}\rvert .
$$

No lo demostramos. El no-nudo también es de orden $4$. El natural **no**: impone $s''=0$ en los extremos aunque $f''$ no valga cero allí, y ese error cuesta orden $h^2$ cerca del borde. Con $\Phi$ en $[0,3]$ se ve porque $\Phi''(0)=0$ (la condición es correcta a la izquierda) pero $\Phi''(3)=-0{,}0133$:

| $h$ | lineal | natural | sujeto | no-nudo |
|---|---|---|---|---|
| $1$ | $2{,}4{\cdot}10^{-2}$ | $3{,}1{\cdot}10^{-3}$ | $1{,}5{\cdot}10^{-3}$ | $1{,}2{\cdot}10^{-2}$ |
| $0{,}25$ | $1{,}9{\cdot}10^{-3}$ | $3{,}9{\cdot}10^{-5}$ | $5{,}7{\cdot}10^{-6}$ | $3{,}2{\cdot}10^{-5}$ |
| $0{,}0625$ | $1{,}2{\cdot}10^{-4}$ | $2{,}5{\cdot}10^{-6}$ | $2{,}2{\cdot}10^{-8}$ | $3{,}8{\cdot}10^{-8}$ |
| $0{,}03125$ | $3{,}0{\cdot}10^{-5}$ | $6{,}4{\cdot}10^{-7}$ | $1{,}4{\cdot}10^{-9}$ | $2{,}3{\cdot}10^{-9}$ |

Al partir $h$ por la mitad, en las últimas filas el natural se divide por $4$ y el sujeto por $16$. Lejos del borde el natural es bueno: en $[0{,}5;\,1{,}5]$, con $h=0{,}0625$, su error es $2{,}2\cdot10^{-8}$.

*Diagrama: **Orden de convergencia** para $\Phi$ en $[0,3]$: la pendiente en log-log es el exponente de $h$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-8))

El orden $4$ es asintótico. Con pocos tramos un spline puede ser peor que la línea quebrada: en la función de Runge con $4$ tramos, el natural se equivoca en $0{,}279$ y la lineal en $0{,}180$; con $32$ tramos, $0{,}00066$ contra $0{,}021$.

*Diagrama: **Qué condición elegir**, según lo que se sepa en los extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-7))

> **Laboratorio interactivo: Cambia la condición de borde del spline y mira cómo se mueve la curva cerca de los extremos y cerca del centro**
>
> Con $\Phi$ y tres tramos, compara natural, sujeto y no-nudo: mira el error máximo y el del tercio central. Cambia las pendientes del sujeto por valores falsos. Con las tasas, observa dónde se separan las tres curvas.
>
> Cambia la condición y mira primero los extremos y después el centro. El panel de abajo muestra el error (o, con las tasas, la segunda derivada).
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-lab-4

### Práctica (en la terminal): Spline natural contra sujeto en una tabla de tasas por edad

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), activa el entorno. Las tasas son inventadas.

```
# Windows (PowerShell)
cd $HOME\numerico
.venv\Scripts\Activate.ps1

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `tasas.py`.

```
import sys
import numpy as np
import matplotlib.pyplot as plt
from scipy.interpolate import CubicSpline

sys.stdout.reconfigure(encoding="utf-8")
edad = np.array([30, 40, 50, 60, 70, 80])
tasa = np.array([1.2, 2.1, 4.6, 10.9, 26.4, 62.0])   # por mil, inventadas

natural = CubicSpline(edad, tasa, bc_type="natural")
sujeto = CubicSpline(edad, tasa, bc_type=((1, 0.05), (1, 4.5)))   # pendientes en los extremos

print("edad   s'' natural   s'' sujeto   diferencia")
for e in edad:
    a, b = natural(e, 2), sujeto(e, 2)
    print(f"{e:4d}   {a:11.6f}   {b:10.6f}   {b - a:10.6f}")
print()
for e in (35, 45, 55, 65, 75):
    print(f"edad {e}: natural {natural(e):8.4f}   sujeto {sujeto(e):8.4f}")

x = np.linspace(30, 80, 501)
fig, (ax1, ax2) = plt.subplots(2, 1, sharex=True)
ax1.plot(x, natural(x), "--", label="natural")
ax1.plot(x, sujeto(x), label="sujeto")
ax1.plot(edad, tasa, "ko")
ax1.legend()
ax2.plot(x, natural(x, 2), "--", x, sujeto(x, 2))
ax2.set_xlabel("edad")
ax2.set_ylabel("s''")
plt.savefig("tasas.png")
plt.show()
```

2. Ejecútalo con `python tasas.py`.
3. Compara las dos columnas de segundas derivadas.
4. Cambia las pendientes del sujeto a $0{,}066$ y $4{,}04$ (las que tiene el natural) y vuelve a correr.

**Qué observar:** la mayor diferencia está en la edad 80 ($0$ del natural contra $0{,}159665$) y se reduce unas cuatro veces por nudo hacia adentro, alternando el signo; en los valores, a los 75 años las dos curvas difieren en $0{,}73$ por mil y a los 35 en $0{,}03$. Con las pendientes del natural, las dos columnas casi coinciden.

Un spline cúbico **puede ondular** y no conserva la **monotonía** (*monotonicity*): con datos $0,0,0,1,1,1$ el natural baja hasta $-0{,}109$ y sube hasta $1{,}109$. Si eso es inaceptable, **PCHIP** (*piecewise cubic Hermite interpolating polynomial*, cúbicas de Hermite a trozos; en SciPy, `PchipInterpolator`) respeta la forma de los datos a cambio de continuidad solo hasta $s'$.

## La propiedad de mínima curvatura del spline natural, demostrada

El junquillo real minimiza su energía de flexión, $\int\kappa^2\,ds$, donde $\kappa=y''/(1+y'^2)^{3/2}$ es la curvatura. En $x$, eso es $\int y''^2/(1+y'^2)^{5/2}\,dx$. Si las pendientes son pequeñas, se **linealiza** a $\int y''^2\,dx$. El spline natural minimiza esta última, no la curvatura exacta.

**Teorema 7.15** (mínima curvatura). Sea $s$ el spline cúbico natural de los datos y $g\in C^2[a,b]$ cualquier función con $g(x_i)=y_i$. Entonces

$$
\int_a^b g''^2=\int_a^b s''^2+\int_a^b(g''-s'')^2 ,
$$

y por tanto $\int s''^2\le\int g''^2$, con igualdad solo si $g=s$.

**Demostración · [Teorema 7.15](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-minima).** Sea $e=g-s$. Desarrollando $g''^2=(s''+e'')^2$, basta ver que $\int s''e''=0$. Por partes,

$$
\int_a^b s''e''=\bigl[s''e'\bigr]_a^b-\int_a^b s'''e' .
$$

El primer término es cero porque $s''(a)=s''(b)=0$. En el segundo, $s'''$ vale una constante $c_i$ en cada tramo, así que

$$
\int_a^b s'''e'=\sum_{i=0}^{n-1}c_i\bigl(e(x_{i+1})-e(x_i)\bigr)=0,
$$

porque $e$ se anula en todos los nudos. Queda la identidad. Si hay igualdad, $\int e''^2=0$; como $e''$ es continua, $e''=0$, $e$ es lineal y se anula en dos puntos: $e=0$.

∎

**Corolario 7.16** (versión sujeta). El spline sujeto cumple lo mismo entre las $g\in C^2$ que interpolan y tienen $g'(a)=\alpha$, $g'(b)=\beta$.

**Demostración · [Corolario 7.16](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-minima-sujeto).** Ahora $e'(a)=e'(b)=0$, así que $[s''e']_a^b=0$. El resto es igual.

∎

Con los cuatro puntos de $\Phi$ en $0,1,2,3$: el natural tiene energía $0{,}0697$; la propia $\Phi$, $0{,}0705$; el polinomio cúbico por los cuatro puntos (que es el no-nudo), $0{,}0954$.

*Diagrama: **Pitágoras para curvas.** La energía de cualquier competidor es la del spline más la de la diferencia.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-9))

El no-nudo y el sujeto con otras pendientes quedan fuera de la competencia del teorema. «El más suave» solo significa esto: no «el más parecido a la función verdadera».

## Interpolación en dos variables: bilineal sobre una rejilla y tablas de doble entrada

Muchas tablas tienen dos entradas: una prima por edad y plazo, un cuantil (*quantile*) por grados de libertad y probabilidad. Sobre una rejilla (*grid*) se trabaja celda por celda. En la celda $[x_0,x_1]\times[y_0,y_1]$, con las fracciones $t=(x-x_0)/(x_1-x_0)$ y $u=(y-y_0)/(y_1-y_0)$, la **interpolación bilineal** (*bilinear interpolation*) es

$$
\begin{aligned}
B(x,y)={}&(1-t)(1-u)\,z_{00}+t(1-u)\,z_{10}\\
&+(1-t)\,u\,z_{01}+t\,u\,z_{11}.
\end{aligned}\tag{7.3}
$$

**Proposición 7.17** (existencia, unicidad y continuidad). $B$ es la única función de la forma $a+bx+cy+dxy$ que toma los cuatro valores en las esquinas. Las de celdas vecinas coinciden en el lado común.

**Demostración · [Proposición 7.17](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-bil).** $B$ tiene esa forma (en $t$ y $u$, que son afines en $x$ e $y$) y en cada esquina un peso vale $1$ y los otros $0$. Si dos funciones de esa forma coinciden en las esquinas, su diferencia en cada lado horizontal es de primer grado en $x$ con dos ceros, luego nula; para $x$ fijo es de primer grado en $y$ y se anula en $y_0$ e $y_1$, luego es cero. Por último, en un lado común, por ejemplo $t=1$, queda $B=(1-u)z_{10}+uz_{11}$: la interpolación lineal de los dos datos compartidos, igual desde las dos celdas.

∎

A pesar del nombre **no es lineal**: el término $dxy$ curva la superficie. Es continua entre celdas, con la derivada a saltos, como la quebrada. Los pesos son áreas:

*Diagrama: **Los cuatro pesos** son positivos, suman $1$ y cada uno es el área opuesta a su esquina.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-diagrama-10))

**Teorema 7.18** (error de la bilineal). Sea $f$ con derivadas segundas continuas y la celda de lados $h$ (en $x$) y $k$ (en $y$). Entonces

$$
\lvert f-B\rvert\le\frac{h^2}{8}\max\lvert f_{xx}\rvert+\frac{k^2}{8}\max\lvert f_{yy}\rvert .
$$

**Demostración · [Teorema 7.18](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-bil-error).** Sean $L_x$ y $L_y$ la interpolación lineal en cada variable. Entonces $B=L_x(L_yf)$, y

$$
f-B=(f-L_xf)+L_x(f-L_yf).
$$

El primer término es a lo sumo $h^2\max\lvert f_{xx}\rvert/8$ por el [Teorema 7.8](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-lineal) aplicado en $x$. En el segundo, $f-L_yf$ está acotada por $k^2\max\lvert f_{yy}\rvert/8$ en los dos lados verticales, y $L_x$ es un promedio con pesos $1-t$ y $t$, que no aumenta el máximo.

∎

**Ejemplo 7.19** (un cuantil t entre renglones). La tabla de la $t$ de Student da, para $\nu=5$, $2{,}015$ ($p=0{,}95$) y $2{,}571$ ($p=0{,}975$); para $\nu=10$, $1{,}812$ y $2{,}228$. Para $\nu=7$ y $p=0{,}9625$ es $t=0{,}5$ y $u=0{,}4$, con pesos $0{,}3;\ 0{,}3;\ 0{,}2;\ 0{,}2$, y $B=2{,}1838$. El valor exacto es $2{,}0897$. El error, $0{,}09$, es grande porque la tabla es gruesa y el cuantil se curva mucho en $\nu$. Interpolando en $1/\nu$, como aconsejan muchas tablas, sale $2{,}1370$: mitad del error. **Elegir la variable** importa tanto como elegir el método.

> **Laboratorio interactivo: Bilineal sobre una rejilla: arrastra el punto dentro de una celda de una tabla de doble entrada y mira los cuatro pesos y el valor interpolado**
>
> Arrastra el punto hasta una esquina y mira los pesos. Compara el error en la celda de $\nu$ entre 5 y 10 con el de la celda entre 15 y 20, y cambia a $1/\nu$.
>
> Arrastra el punto. Cada esquina pesa lo que mide el rectángulo **opuesto**: su color y su letra lo identifican. Al interpolar en 1/ν, la altura dentro de cada celda se mide en 1/ν, y por eso el punto cambia de sitio.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#07-lab-5

> **En la práctica.** **Dónde viven estas ideas.** `CubicSpline` de SciPy ofrece estas condiciones de borde (no-nudo si no se pide otra cosa); `spline` de R ofrece la natural y, por defecto, la variante `fmm`, que ajusta una cúbica a los cuatro puntos de cada extremo. Las tipografías describen letras con trozos polinómicos (curvas de Bézier, cuadráticas en TrueType y cúbicas en PostScript), y el diseño por computadora usa **B-splines** (*basis splines*), una base de splines de soporte corto. Las curvas de tasas de interés se suelen construir con splines. La bilineal es uno de los modos habituales para escalar imágenes y leer texturas en las tarjetas gráficas; `RegularGridInterpolator` la aplica a rejillas de cualquier dimensión.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Halla la cúbica con $f(0)=1$, $f'(0)=0$, $f(1)=2$, $f'(1)=3$ con la tabla de nodos repetidos.

**Pista.** Los nodos son $0,0,1,1$; las casillas repetidas llevan la derivada.

**Solución.** Orden 1: $0$; $1$; $3$. Orden 2: $1$; $2$. Orden 3: $1$. Entonces $H=1+0\cdot x+1\cdot x^2+1\cdot x^2(x-1)=x^3+1$.

**Ejercicio 7.2** ★☆☆. ¿Qué paso necesita una tabla de $\Phi$ en $[0,3]$ para que la interpolación lineal se equivoque en menos de $5\cdot10^{-5}$? ¿Y la cúbica de Hermite, con $\max\lvert\Phi^{(4)}\rvert\approx0{,}5506$?

**Pista.** Despeja $h$ de las dos cotas.

**Solución.** Lineal: $h\le\sqrt{8\cdot5\cdot10^{-5}/0{,}241971}\approx0{,}0406$. Hermite: $h\le(384\cdot5\cdot10^{-5}/0{,}5506)^{1/4}=0{,}432$. La segunda tabla es diez veces más corta, pero trae dos columnas.

**Ejercicio 7.3** ★☆☆. Calcula a mano el spline natural por $(0,0)$, $(1,1)$, $(2,0)$.

**Pista.** Solo hay una incógnita, $M_1$.

**Solución.** $4M_1=6(\delta_1-\delta_0)=6(-1-1)$, así que $M_1=-3$. Por [(7.2)](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#eq:an07-trozo), en $[0,1]$: $s=-\tfrac12x^3+\tfrac32x$. En $[1,2]$, por simetría, $s(x)=s(2-x)$.

**Ejercicio 7.4** ★★☆. En la salida de `tasas.py`, las diferencias de segundas derivadas (sujeto menos natural) en las edades $30$ a $80$ son $0{,}005244$; $-0{,}000641$; $-0{,}002679$; $0{,}011359$; $-0{,}042756$; $0{,}159665$. Explica el patrón.

**Pista.** La diferencia de dos splines de los mismos datos es un spline que vale cero en todos los nudos. Calcula cocientes desde la derecha.

**Solución.** La diferencia cumple $M_{i-1}+4M_i+M_{i+1}=0$ en los nudos interiores. Sus soluciones son $Ar^i+Br^{-i}$ con $r=\sqrt3-2$. Desde la derecha, los cocientes son $0{,}159665/(-0{,}042756)=-3{,}73$, $-3{,}76$, $-4{,}24$: tienden a $1/r=-3{,}73$ donde domina el borde derecho, y se desvían hacia la izquierda, donde pesa la perturbación del otro extremo.

**Ejercicio 7.5** ★★☆. Sea $f$ un polinomio cúbico. ¿Qué splines de sus valores coinciden con $f$: sujeto (con $f'$ en los extremos), no-nudo, natural?

**Pista.** Usa la unicidad.

**Solución.** $f$ es un spline cúbico (un solo polinomio) que interpola. Cumple la condición sujeta y la no-nudo, así que por el [Teorema 7.13](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html#an07-unicidad) es el spline en ambos casos (no-nudo con $n\ge3$). Cumple la natural solo si $f''(a)=f''(b)=0$; como $f''$ es de primer grado, eso obliga a $f''=0$, es decir, $f$ lineal.

**Ejercicio 7.6** ★★☆. Demuestra que el spline no-nudo con $n=3$ (cuatro puntos) es el polinomio cúbico interpolante.

**Pista.** ¿Cuántos polinomios distintos quedan si $x_1$ y $x_2$ dejan de ser nudos?

**Solución.** En $x_1$ coinciden $s,s',s''$ y $s'''$ de dos cúbicas, luego son la misma. Igual en $x_2$. Entonces $s$ es una sola cúbica en todo el intervalo, que pasa por los cuatro puntos: el polinomio interpolante, único.

**Ejercicio 7.7** ★★★. Sea $s$ el spline sujeto de $f\in C^2$, con sus pendientes. Prueba que $\int(f''-s'')\,\ell=0$ para toda $\ell$ continua y lineal a trozos en los nudos, y deduce que $s''$ es la mejor aproximación de $f''$ en norma cuadrática entre esas funciones.

**Pista.** Integra por partes una vez y usa que $\ell'$ es constante en cada tramo.

**Solución.** Con $e=f-s$: $\int e''\ell=[e'\ell]_a^b-\int e'\ell'=0-\sum_i\ell'_i\bigl(e(x_{i+1})-e(x_i)\bigr)=0$. Como $s''$ es de esa clase, para otra $m$ de la clase se toma $\ell=s''-m$ y resulta $\int(f''-m)^2=\int e''^2+\int\ell^2\ge\int(f''-s'')^2$. Es una proyección ortogonal ([cap. 8](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html)).

**Ejercicio 7.8** ★★★. Para $f(x,y)=x^2+y^2$ en la celda $[0,h]\times[0,k]$, calcula el error máximo de la bilineal y compara con la cota.

**Pista.** La bilineal de una suma de funciones de una variable es la suma de sus lineales.

**Solución.** $B=hx+ky$, así que $B-f=x(h-x)+y(k-y)$, máximo en el centro: $h^2/4+k^2/4$. La cota da $2h^2/8+2k^2/8$, lo mismo: es óptima.

## Con la IA

### Prompt para la IA: Ponme a prueba: armar un spline

```
Dame cuatro puntos con abscisas no equiespaciadas. Yo escribiré el sistema de los momentos para el spline natural y lo resolveré. Señala mi primer error sin darme la solución completa.
```

### Prompt para la IA: Revisa mi demostración de mínima curvatura

```
Voy a explicar por qué el spline natural minimiza la integral del cuadrado de la segunda derivada. Pregúntame dónde uso cada hipótesis (interpolación, continuidad, condición natural) y qué pasaría sin ella.
```

## La idea clave

Un polinomio de grado alto hace que todos los datos tiren de toda la curva. Cortar el intervalo y usar cúbicas unidas con suavidad da un error que baja como $h^4$, se calcula resolviendo un sistema tridiagonal y, en el caso natural, es la curva que menos se dobla en el sentido linealizado. **Muchos polinomios de grado bajo bien pegados aproximan mejor que uno solo de grado alto.**

## Pruébate

### Pruébate

- **¿Qué se pone en la tabla de diferencias divididas cuando dos nodos coinciden?**
  Respuesta: La derivada: $f[x_i,x_i]=f'(x_i)$.
- **¿Cómo cambia el error de la interpolación lineal y el de Hermite cúbico al partir $h$ por la mitad?**
  Respuesta: Se divide por $4$ y por $16$.
- **¿Cuántas condiciones faltan para fijar un spline cúbico interpolante y de dónde salen?**
  Respuesta: Dos; de las condiciones de borde (natural, sujeto o no-nudo).
- **¿Por qué el sistema de los momentos tiene solución única?**
  Respuesta: Es estrictamente diagonal dominante.
- **¿Cuándo pierde orden el spline natural?**
  Respuesta: Cuando $f''$ no vale cero en un extremo: cerca de él el error es de orden $h^2$.
- **¿Qué minimiza el spline natural?**
  Respuesta: $\int s''^2$ entre las funciones $C^2$ que interpolan.
- **¿La interpolación bilineal es lineal?**
  Respuesta: No: es $a+bx+cy+dxy$, lineal en cada variable por separado.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una base de B-splines y por qué su matriz de interpolación es de banda?
   Pista: busca «B-spline basis de Boor».
2. ¿Cómo logra PCHIP conservar la monotonía eligiendo las pendientes?
   Pista: busca «Fritsch Carlson monotone cubic interpolation».
3. ¿Qué es un spline de suavizado y en qué se diferencia de interpolar, cuando los datos tienen ruido?
   Pista: busca «smoothing spline».
4. ¿Qué es la interpolación bicúbica y por qué se usa al ampliar imágenes?
   Pista: busca «bicubic interpolation».

## Para saber más

### Para saber más

- [Hermite interpolation](https://en.wikipedia.org/wiki/Hermite_interpolation) · nodos repetidos y derivadas de orden superior, en inglés
- [Spline interpolation](https://en.wikipedia.org/wiki/Spline_interpolation) · el sistema de los splines cúbicos, en inglés
- [Tridiagonal matrix algorithm](https://en.wikipedia.org/wiki/Tridiagonal_matrix_algorithm) · el algoritmo de Thomas, en inglés
- [Bilinear interpolation](https://en.wikipedia.org/wiki/Bilinear_interpolation) · la fórmula y su uso en imágenes, en inglés
- [CubicSpline](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.CubicSpline.html) · las condiciones de borde en SciPy, en inglés
- [Optimal error bounds for cubic spline interpolation](https://doi.org/10.1016/0021-9045%2876%2990040-X) · Hall y Meyer, 1976: la constante 5/384, en inglés
- [splinefun de R](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/splinefun.html) · los métodos fmm y natural, en inglés
- [TrueType, capítulo 1](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM01/Chap1.html) · las curvas cuadráticas de las letras, en el manual de Apple, en inglés
- [Bézier en FontForge](https://fontforge.org/docs/techref/bezier.html) · cuadráticas de TrueType y cúbicas de PostScript, en inglés
- [PchipInterpolator](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.PchipInterpolator.html) · la cúbica que respeta la monotonía, en inglés
- [RegularGridInterpolator](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.RegularGridInterpolator.html) · interpolación sobre rejillas, en inglés
- [Interpolation, sección 3.3](https://dlmf.nist.gov/3.3) · fórmulas de interpolación de la biblioteca digital de funciones matemáticas del NIST (National Institute of Standards and Technology), en inglés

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

---

# Derivación numérica

*Para derivar en la máquina se toma un paso h muy pequeño y se divide una resta. Con h igual a 10⁻⁸ salen ocho cifras; con h igual a 10⁻¹⁶, mucho más pequeño, la derivada de Φ da cero. Este capítulo deduce las fórmulas de diferencias, mide sus dos errores y encuentra el paso que los equilibra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html.

El material de Matemática está en proceso de curado: puede tener errores.

La definición de derivada parece un programa: toma $h$ pequeño y calcula $\dfrac{f(x+h)-f(x)}{h}$. Cuanto más pequeño $h$, mejor. Pruébalo con $\Phi$, la probabilidad normal acumulada, en $x=0{,}5$, donde la derivada exacta es la densidad $\varphi(0{,}5)=0{,}352065\ldots$ En doble precisión (*double precision*), con `scipy.special.ndtr`:

| $h$ | cociente calculado |
|---|---|
| $10^{-1}$ | $0{,}342844$ |
| $10^{-8}$ | $0{,}35206532$ |
| $10^{-15}$ | $0{,}333067$ |
| $10^{-16}$ | $0$ |

Con $h=10^{-8}$ hay ocho cifras buenas. Con $h=10^{-15}$, apenas una. Con $h=10^{-16}$, la derivada de una curva que sube con pendiente $0{,}35$ **es cero**. El límite de la definición existe; la máquina no lo puede tomar.

*Diagrama: **Muy de cerca, la curva es una escalera.** La función exacta (trazo grueso) frente a los valores que guarda la máquina (círculos) en una ventana de ancho $4\cdot10^{-15}$. Varios $x$ vecinos comparten el mismo $\Phi(x)$: su diferencia es cero.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-1))

Los números de máquina tienen huecos ([cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)). Cerca de $0{,}69$, el valor de $\Phi(0{,}5)$, los huecos miden $1{,}1\cdot10^{-16}$. Si $h$ es tan pequeño que $\Phi$ sube menos que eso, la resta da cero; si sube unas pocas veces eso, la resta solo puede dar múltiplos enteros del hueco, y dividir por $h$ agranda ese error de escalón. Este capítulo construye las fórmulas, mide cuánto se equivocan cuando $h$ es grande y cuando es pequeño, y elige el paso. Los colores y las formas son los de todo el curso ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)).

**Observación 10.1** (El hilo). Antes, $\Phi$ se calculó con su serie ([cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html)), se invirtió con Newton ([cap. 4](https://aaramirez.github.io/mate-analisis-numerico/04-raices-de-una-variable.html)), se leyó en una tabla ([cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)) y se suavizó con un spline ([cap. 7](https://aaramirez.github.io/mate-analisis-numerico/07-hermite-y-splines.html)). Aquí se **deriva**, y la respuesta se conoce: $\Phi'=\varphi$. En el [cap. 11](https://aaramirez.github.io/mate-analisis-numerico/11-integracion-numerica.html) se recorre el camino contrario.

## Derivar el polinomio interpolante: fórmulas hacia adelante, hacia atrás y centradas

> **Imagínalo así.** El velocímetro que no tienes. Con el cuentakilómetros en dos momentos calculas la velocidad media entre ellos. Puedes mirar el minuto siguiente, el anterior, o uno a cada lado del instante que te interesa. Son tres preguntas distintas que aspiran a la misma respuesta.

Si de $f$ solo conoces algunos valores, o cada valor cuesta una ejecución de un programa, una idea sencilla es sustituir $f$ por el polinomio que interpola esos valores ([cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)) y derivar el polinomio. Con nodos $x_0,\dots,x_n$ y la base de Lagrange $L_j$,

$$
f'(x)\approx p_n'(x)=\sum_{j=0}^nf(x_j)\,L_j'(x).\tag{10.1}
$$

Los números $L_j'(x)$ no dependen de $f$: son los **pesos** de la fórmula.

**Definición 10.2** (fórmulas de diferencias). Sea $h>0$, el **paso** (*step size*). La **diferencia hacia adelante** (*forward difference*), la **diferencia hacia atrás** (*backward difference*) y la **diferencia centrada** (*central difference*) de $f$ en $x$ son

$$
\begin{aligned}
D_+f(x)&=\frac{f(x+h)-f(x)}h,\\
D_-f(x)&=\frac{f(x)-f(x-h)}h,\\
D_0f(x)&=\frac{f(x+h)-f(x-h)}{2h}.
\end{aligned}
$$

El conjunto de puntos que usa una fórmula es su **plantilla** (*stencil*).

**Proposición 10.3** (las tres salen de interpolar). $D_+f(x)$ y $D_-f(x)$ son la derivada de la recta que interpola a $f$ en $x, x+h$ y en $x-h, x$. $D_0f(x)$ es la derivada en $x$ de la parábola que interpola en $x-h$, $x$, $x+h$.

**Demostración · [Proposición 10.3](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-deriva).** La recta por dos puntos tiene como derivada constante la pendiente de la cuerda, que es $D_+$ o $D_-$. Para la parábola, pon $s=t-x$; la que toma los valores $f_-, f_0, f_+$ en $s=-h,0,h$ es

$$
p(s)=f_0+\frac{f_+-f_-}{2h}\,s+\frac{f_+-2f_0+f_-}{2h^2}\,s^2,
$$

como se comprueba sustituyendo los tres valores de $s$. Su derivada en $s=0$ es el coeficiente de $s$: $D_0f(x)$. El valor central $f_0$ tiene peso cero.

∎

*Diagrama: **Plantillas y pesos.** Cada fila es una fórmula: qué puntos usa y por cuánto multiplica cada valor. Las dos últimas aparecen más abajo.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-2))

*Diagrama: **La fórmula centrada es la tangente de una parábola.** La parábola por tres puntos (verde) tiene en el centro una tangente (guiones) paralela a la secante de los extremos (guiones largos).* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-3))

**Ejemplo 10.4** (derivar la tabla de Φ). Con la tabla de este curso, $\Phi(0)=0{,}5000$, $\Phi(0{,}5)=0{,}6915$, $\Phi(1)=0{,}8413$ y $h=0{,}5$, en $x=0{,}5$:

$$
\begin{aligned}
D_+&=\frac{0{,}8413-0{,}6915}{0{,}5}=0{,}2996,\\
D_-&=\frac{0{,}6915-0{,}5000}{0{,}5}=0{,}3830,\\
D_0&=\frac{0{,}8413-0{,}5000}{1}=0{,}3413.
\end{aligned}
$$

La derivada verdadera es $0{,}3521$. Las dos de un lado se equivocan en sentidos opuestos, y la centrada, que es su promedio, queda mucho más cerca.

En los extremos de una tabla no hay puntos a ambos lados. Entonces se usan tres puntos hacia el mismo lado:

$$
D_{3}f(x)=\frac{-3f(x)+4f(x+h)-f(x+2h)}{2h}.\tag{10.2}
$$

Es la derivada en $x$ de la parábola por $x$, $x+h$ y $x+2h$ (ejercicio 2). Con la tabla, en $x=0$ da $0{,}4247$, contra $\varphi(0)=0{,}3989$. La misma receta produce fórmulas con más puntos, nodos desiguales o derivadas más altas; con paso constante, el álgebra de esos pesos está en el [cap. 12](https://aaramirez.github.io/mate-analisis-numerico/12-diferencias-finitas.html).

## El error de truncamiento de cada fórmula

Primero, sin redondeo (*round-off*): aritmética exacta y $h>0$. Lo que separa a la fórmula de la derivada es el **error de truncamiento** (*truncation error*), el precio de cambiar un límite por un cociente. Se dice que la fórmula es **de orden** $p$ si ese error es $O(h^p)$ ([cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html)): al dividir $h$ por 10, el error se divide por $10^p$, aproximadamente.

Antes de leer el teorema, **apuesta**. El laboratorio tiene nueve fórmulas, incluidas dos de segunda derivada y alguna con trampa.

> **Laboratorio interactivo: Predice el orden: apuesta el orden del error de cada fórmula de una lista y compruébalo con la razón de errores al partir h a la mitad**
>
> Elige una fórmula y una función, y pulsa tu apuesta. Aparecen los errores con $h=0{,}2$; $0{,}1$; $0{,}05$ y $0{,}025$ y el cociente entre filas. No te fíes del aspecto: cuenta los puntos, pero mira también **dónde** están.
>
> ¿Cuál es el orden p del error, es decir, el error se comporta como h elevado a p? Apuesta:
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-lab-1

Un solo teorema cubre las fórmulas de primera derivada.

**Teorema 10.5** (error de la derivada en un nodo). Sea $f$ con $n+1$ derivadas en un intervalo que contiene a los nodos distintos $x_0,\dots,x_n$, y sea $p_n$ su interpolante. Para cada nodo $x_i$ existe un $\xi$ en el intervalo tal que

$$
f'(x_i)-p_n'(x_i)=\frac{f^{(n+1)}(\xi)}{(n+1)!}\prod_{j\ne i}(x_i-x_j).
$$

**Demostración · [Teorema 10.5](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-errorgen).** *Idea:* como en el error de interpolación ([cap. 6](https://aaramirez.github.io/mate-analisis-numerico/06-interpolacion-polinomica.html)), se fabrica una función con muchos ceros; aquí uno de ellos es un cero de la derivada.

Sea $\omega(t)=\prod_{j}(t-x_j)$. Como $x_i$ es una raíz simple, $\omega'(x_i)=\prod_{j\ne i}(x_i-x_j)\neq0$. Define

$$
g(t)=f(t)-p_n(t)-K\,\omega(t),\qquad K=\frac{f'(x_i)-p_n'(x_i)}{\omega'(x_i)}.
$$

$g$ se anula en los $n+1$ nodos, y la elección de $K$ hace además $g'(x_i)=0$. Por Rolle, $g'$ tiene un cero **estrictamente** entre cada par de nodos consecutivos: son $n$ ceros, ninguno igual a un nodo. Con $x_i$ suman $n+1$ ceros distintos de $g'$. Aplicando Rolle $n$ veces más, $g^{(n+1)}$ tiene un cero $\xi$. Como $p_n^{(n+1)}=0$ y $\omega^{(n+1)}=(n+1)!$, queda $f^{(n+1)}(\xi)=K\,(n+1)!$.

∎

*Diagrama: **La cascada de Rolle** con tres nodos: $g'$ gana un cero en el nodo donde se deriva.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-4))

**Corolario 10.6** (los errores de las fórmulas). Con las derivadas que aparecen continuas, para algún $\xi$ entre los puntos de la plantilla:

$$
\begin{aligned}
D_+f(x)&=f'(x)+\tfrac h2\,f''(\xi),\\
D_-f(x)&=f'(x)-\tfrac h2\,f''(\xi),\\
D_0f(x)&=f'(x)+\tfrac{h^2}{6}\,f'''(\xi),\\
D_3f(x)&=f'(x)-\tfrac{h^2}{3}\,f'''(\xi).
\end{aligned}
$$

**Demostración · [Corolario 10.6](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-errores).** Basta calcular $\prod_{j\ne i}(x_i-x_j)$ en [Teorema 10.5](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-errorgen). En $D_+$ el otro nodo es $x+h$: el producto es $-h$, así que $f'-D_+=-\frac h2f''(\xi)$. En $D_-$ es $+h$. En $D_0$ los otros son $x\mp h$: $(h)(-h)=-h^2$, y $f'-D_0=-\frac{h^2}6f'''(\xi)$. En $D_3$ son $x+h$ y $x+2h$: $(-h)(-2h)=2h^2$, y $f'-D_3=\frac{h^2}{3}f'''(\xi)$.

∎

La centrada gana un orden porque sus errores de un lado y del otro se compensan. Con $f$ cinco veces derivable, la misma cuenta con los nodos $x\pm h$, $x\pm 2h$ (el producto es $4h^4$) da la **fórmula de cinco puntos**, de orden 4:

$$
\begin{aligned}
12h\,D_5f(x)&=f(x-2h)-8f(x-h)\\
&\quad+8f(x+h)-f(x+2h),\\
D_5f(x)&=f'(x)-\frac{h^4}{30}f^{(5)}(\xi).
\end{aligned}\tag{10.3}
$$

*Diagrama: **El orden es la pendiente.** En ejes logarítmicos ([cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html)) el error de $e^x$ en $1$ es una recta cuya inclinación dice $p$.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-5))

Ahora mira las mismas fórmulas como rectas sobre la curva.

> **Laboratorio interactivo: Tres secantes: elige la fórmula hacia adelante, hacia atrás o centrada y mira la recta que usa cada una sobre la curva frente a la tangente verdadera**
>
> Empieza con $\Phi$, $x=0{,}5$ y $h=0{,}5$. Cambia de fórmula, arrastra $x$ y achica $h$. Prueba $x^3-x$ y $1/(1+25x^2)$: ¿puede una fórmula de un lado ganarle a la centrada en algún punto particular?
>
> Arrastra sobre la gráfica para mover x.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-lab-2

## El dilema del paso h: si es grande trunca, si es pequeño redondea

Ahora entra la máquina. Cada valor de $f$ llega con un error: $\hat f(y)=f(y)+e(y)$, con $\lvert e(y)\rvert\le\varepsilon_f$. Para una función bien programada, $\varepsilon_f\approx u\,\lvert f(x)\rvert$, con $u=2^{-53}\approx1{,}1\cdot10^{-16}$ la unidad de redondeo ([cap. 2](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)).

**Teorema 10.7** (el error total). Supón $h$ exacto, el cociente sin redondeo propio y $\lvert f''\rvert\le M_2$, $\lvert f'''\rvert\le M_3$ cerca de $x$. Entonces

$$
\begin{aligned}
\lvert D_+\hat f(x)-f'(x)\rvert&\le\frac{M_2}{2}h+\frac{2\varepsilon_f}{h},\\
\lvert D_0\hat f(x)-f'(x)\rvert&\le\frac{M_3}{6}h^2+\frac{\varepsilon_f}{h}.
\end{aligned}
$$

**Demostración · [Teorema 10.7](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-redondeo).** Separa: $D_+\hat f-f'=(D_+f-f')+D_+e$. El primer sumando es el truncamiento, acotado por [Corolario 10.6](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-errores). El segundo es $\dfrac{e(x+h)-e(x)}h$, de valor absoluto a lo sumo $2\varepsilon_f/h$. Para $D_0$ el numerador sigue acotado por $2\varepsilon_f$, pero se divide por $2h$.

∎

Los dos sumandos tiran en sentidos contrarios: el truncamiento baja con $h$ y el redondeo **sube** con $1/h$. La resta de dos números próximos no crea error (es exacta por [Sterbenz](https://aaramirez.github.io/mate-analisis-numerico/02-punto-flotante.html)): lo que hace es dejar solo el que ya traían $\hat f(x+h)$ y $\hat f(x)$, y ese resto se divide por un número diminuto. Es la [cancelación catastrófica](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html) (*catastrophic cancellation*).

*Diagrama: **Por qué el redondeo crece.** La misma incertidumbre en los datos pesa poco si están lejos y muchísimo si están juntos.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-6))

Hay otro detalle: la máquina no suma $h$ exactamente. El paso que de verdad se da es $(x+h)-x$, y con $x=0{,}5$ y $h=10^{-16}$ vale $1{,}11\cdot10^{-16}$. Un truco habitual es calcular ese $\tilde h=(x+h)-x$ y dividir por él (ejercicio 4). Arregla el divisor, no el ruido de $f$.

En el laboratorio mueve $h$ por quince órdenes de magnitud.

> **Laboratorio interactivo: La curva en V: mueve h de 10⁻¹ a 10⁻¹⁶ y mira el error total de la diferencia hacia adelante y de la centrada**
>
> Empieza con $h=10^{-5}$: la centrada se equivoca en $1{,}71\cdot10^{-13}$. Baja $h$ y sube $h$. Busca el fondo de cada curva y mira qué tan irregular es el lado izquierdo. Cambia a «Φ en x = 1»: el fondo de la centrada se mueve.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-lab-3

## El paso óptimo y la curva en V del error

La forma de V se entiende con las cotas: una recta de pendiente positiva (truncamiento) más otra de pendiente $-1$ (redondeo).

**Teorema 10.8** (el paso que minimiza la cota). Sean $a,b>0$ y $p\ge1$, y $E(h)=a\,h^p+b/h$. $E$ tiene un único mínimo en $h>0$:

$$
h^*=\Bigl(\frac{b}{p\,a}\Bigr)^{1/(p+1)},\qquad E(h^*)=\Bigl(1+\frac1p\Bigr)\frac{b}{h^*}.
$$

**Demostración · [Teorema 10.8](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-optimo).** $E'(h)=p\,a\,h^{p-1}-b/h^2$ se anula solo cuando $h^{p+1}=b/(pa)$; antes es negativa y después positiva, de modo que es el mínimo. Allí $a\,h^{*p}=b/(p\,h^*)$, y al sumar $b/h^*$ sale el valor.

∎

**Corolario 10.9** (pasos óptimos). Para la adelantada, con $a=M_2/2$, $b=2\varepsilon_f$; para la centrada, con $a=M_3/6$, $b=\varepsilon_f$:

$$
\begin{aligned}
h^*_+&=2\sqrt{\varepsilon_f/M_2},&E^*_+&=2\sqrt{M_2\,\varepsilon_f};\\
h^*_0&=\bigl(3\varepsilon_f/M_3\bigr)^{1/3},&E^*_0&=\tfrac32\,\varepsilon_f/h^*_0.
\end{aligned}
$$

**Demostración · [Corolario 10.9](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-pasos).** Se sustituyen $a$, $b$ y $p$ ($1$ y $2$) en [Teorema 10.8](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-optimo).

∎

Con $\varepsilon_f\approx u\lvert f\rvert$, la adelantada usa $h^*\approx2\sqrt{u\lvert f/f''\rvert}$, del orden de $\sqrt\varepsilon\approx1{,}5\cdot10^{-8}$, con $\varepsilon=2^{-52}$; la centrada, del orden de $\sqrt[3]\varepsilon\approx6\cdot10^{-6}$. Los mejores errores son del orden de $\varepsilon^{1/2}$ y $\varepsilon^{2/3}$: la adelantada no puede dar mucho más de la **mitad** de las cifras de la máquina; la centrada, unas dos terceras partes.

**Ejemplo 10.10** (la cuenta para Φ en 0,5). Aquí $\Phi=0{,}6915$, $M_2\approx\lvert\Phi''(0{,}5)\rvert=0{,}176$, $M_3\approx0{,}264$ y $\varepsilon_f\approx7{,}7\cdot10^{-17}$. La adelantada tiene $h^*\approx4{,}2\cdot10^{-8}$ y cota $7{,}4\cdot10^{-9}$; la centrada, $h^*\approx9{,}6\cdot10^{-6}$ y cota $1{,}2\cdot10^{-11}$. Lo observado con las potencias de 10:

| $h$ | adelante | centrada |
|---|---|---|
| $10^{-1}$ | $9{,}2\cdot10^{-3}$ | $4{,}4\cdot10^{-4}$ |
| $10^{-5}$ | $8{,}8\cdot10^{-7}$ | $1{,}7\cdot10^{-13}$ |
| $10^{-8}$ | $5{,}4\cdot10^{-9}$ | $5{,}4\cdot10^{-9}$ |
| $10^{-12}$ | $1{,}4\cdot10^{-5}$ | $1{,}4\cdot10^{-5}$ |
| $10^{-15}$ | $1{,}9\cdot10^{-2}$ | $1{,}9\cdot10^{-2}$ |

*Diagrama: **Anatomía de la V** para $\Phi$ en $0{,}5$: dos rectas y su suma. La cota de la centrada toca fondo más abajo y con un $h$ más grande.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-7))

La cota no es el error. El redondeo de cada valor es como tirar un dado: puede ayudar. En una malla fina de $h$ aparece algún paso «con suerte» (en una malla de 200 pasos por década entre $10^{-9}$ y $10^{-7}$, la adelantada llega a $1{,}1\cdot10^{-10}$ cerca de $h=1{,}9\cdot10^{-8}$, muy por debajo de la cota), y su vecino puede ser cien veces peor. No se elige $h$ buscando esa suerte: en un problema real no conoces la respuesta.

Dos advertencias. Las fórmulas suponen $x$ de tamaño cercano a 1; si $x$ es grande, escala el paso, por ejemplo $h=\sqrt[3]\varepsilon\,\max(\lvert x\rvert,1)$. Y si $f$ tiene **ruido** (datos medidos, una simulación, una tabla de 4 decimales), $\varepsilon_f$ es ese ruido y $h^*$ crece mucho: con la tabla de $\Phi$, $\varepsilon_f=5\cdot10^{-5}$ y el paso óptimo de la centrada es $\approx0{,}08$.

*Diagrama: **Qué fórmula y qué paso.** El paso complejo (*complex step*) se ve en la última sección.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-8))

### Práctica (en la terminal): La curva en V en Python: derivar Φ con h = 10⁻ᵏ

En la carpeta `numerico` del [cap. 1](https://aaramirez.github.io/mate-analisis-numerico/01-teoria-de-errores.html), con el entorno activado.

```
# Windows
cd $HOME\numerico
.venv\Scripts\activate

# macOS y Linux
cd ~/numerico
source .venv/bin/activate
```

1. Guarda este programa como `derivar.py`.

```
import sys
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import ndtr

sys.stdout.reconfigure(encoding="utf-8")

x = 0.5
exacta = np.exp(-x * x / 2) / np.sqrt(2 * np.pi)   # la densidad normal
eps = np.finfo(float).eps
hs, adelante, centrada = [], [], []

print(" h        error adelante   error centrada")
for k in range(1, 16):
    h = 10.0 ** -k
    da = (ndtr(x + h) - ndtr(x)) / h
    dc = (ndtr(x + h) - ndtr(x - h)) / (2 * h)
    hs.append(h)
    adelante.append(abs(da - exacta))
    centrada.append(abs(dc - exacta))
    print(f"1e-{k:02d}   {adelante[-1]:14.2e}   {centrada[-1]:14.2e}")

print("raíz de épsilon:", f"{eps ** 0.5:.2e}")
print("raíz cúbica de épsilon:", f"{eps ** (1 / 3):.2e}")
complejo = ndtr(x + 1e-20j).imag / 1e-20
print("paso complejo, h = 1e-20:", f"{abs(complejo - exacta):.2e}")

plt.loglog(hs, adelante, "o--", label="adelante")
plt.loglog(hs, centrada, "s-", label="centrada")
plt.axvline(eps ** 0.5, color="gray", linestyle=":")
plt.axvline(eps ** (1 / 3), color="gray", linestyle=":")
plt.gca().invert_xaxis()
plt.xlabel("h")
plt.ylabel("error")
plt.legend()
plt.savefig("derivar.png", dpi=120)
plt.show()
```

2. Ejecútalo con `python derivar.py`.

**Qué observar:** la columna de la adelantada toca fondo en $h=10^{-8}$ ($5{,}4\cdot10^{-9}$), junto a $\sqrt\varepsilon=1{,}5\cdot10^{-8}$; la centrada, en $h=10^{-5}$ ($1{,}7\cdot10^{-13}$), junto a $\sqrt[3]\varepsilon=6{,}1\cdot10^{-6}$. Después, los dos errores suben. La última línea, del orden de $10^{-17}$, se explica al final del capítulo. Las cifras pequeñas pueden variar con la versión de SciPy.

## Richardson aplicado a la derivada

Si el error tuviera forma conocida, se podría restar. La tiene.

**Teorema 10.11** (desarrollo del error centrado). Si $f$ tiene $2m+3$ derivadas continuas cerca de $x$, entonces

$$
D_0(h)=f'(x)+\sum_{k=1}^{m}\frac{f^{(2k+1)}(x)}{(2k+1)!}\,h^{2k}+O\bigl(h^{2m+2}\bigr).
$$

**Demostración · [Teorema 10.11](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-desarrollo).** Por [Taylor](https://aaramirez.github.io/mate-calculo/07-taylor.html),

$$
f(x\pm h)=\sum_{j=0}^{2m+2}\frac{f^{(j)}(x)}{j!}(\pm h)^j+O\bigl(h^{2m+3}\bigr).
$$

Al restar se cancelan las potencias pares y las impares se duplican. Dividiendo por $2h$ queda la suma, y el resto pasa a ser $O(h^{2m+2})$.

∎

Solo hay potencias **pares**. Para $m\ge2$, $D_0(h)=f'+a_2h^2+a_4h^4+\dots$ y $D_0(h/2)=f'+a_2h^2/4+a_4h^4/16+\dots$ Cuatro veces la segunda menos la primera elimina $a_2$:

$$
R(h)=\frac{4D_0(h/2)-D_0(h)}{3}=f'(x)-\frac{a_4}{4}h^4+\dots\tag{10.4}
$$

Es **extrapolación de Richardson** (*Richardson extrapolation*, [cap. 3](https://aaramirez.github.io/mate-analisis-numerico/03-convergencia-y-aceleracion.html)): Lewis Fry Richardson usó diferencias centradas y sus errores en $h^2$ en 1911, y con J. Arthur Gaunt desarrolló la idea en 1927. Escrita en los puntos, $R(h)$ es exactamente la fórmula de cinco puntos [(10.3)](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#eq:an10-cinco) con paso $h/2$.

Se puede repetir. Con $T_{k,0}=D_0(h/2^k)$ se llena una tabla triangular:

$$
T_{k,j}=\frac{4^j\,T_{k,j-1}-T_{k-1,j-1}}{4^j-1}.\tag{10.5}
$$

**Teorema 10.12** (cada columna gana dos órdenes). Bajo las hipótesis de [Teorema 10.11](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-desarrollo), con $j\le m$, $T_{k,j}=f'(x)+O\bigl(h_k^{2j+2}\bigr)$, donde $h_k=h/2^k$.

**Demostración · [Teorema 10.12](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-columnas).** Por inducción se prueba algo más: $T_{k,j}=f'+\sum_{i>j}^{m}c_{j,i}h_k^{2i}+O(h_k^{2m+2})$, con $c_{j,i}$ independientes de $k$. Para $j=0$ es el teorema anterior. Supón la fórmula para $j-1$. Como $h_{k-1}=2h_k$, el término $i$ de $T_{k-1,j-1}$ es $c_{j-1,i}4^ih_k^{2i}$, y en [(10.5)](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#eq:an10-tabla) queda

$$
c_{j-1,i}\,\frac{4^j-4^i}{4^j-1}\,h_k^{2i}.
$$

Es cero para $i=j$; los demás forman los $c_{j,i}$. La constante $f'$ sale intacta porque los pesos suman 1.

∎

**Ejemplo 10.13** (eˣ en 1). Con $h=0{,}4$ y $0{,}2$: $D_0=2{,}791351$ y $2{,}736440$, con errores $0{,}073$ y $0{,}018$. La combinación $\frac{4(2{,}736440)-2{,}791351}{3}=2{,}718136$ tiene error $1{,}5\cdot10^{-4}$: cien veces menor, sin evaluar en ningún punto nuevo.

*Diagrama: **La receta de la tabla.** Cada casilla nueva combina dos de la columna anterior, la de su fila y la de arriba.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-9))

> **Laboratorio interactivo: Richardson en una tabla: mira cómo cada columna gana dos órdenes de precisión**
>
> Empieza con $e^x$, $h=0{,}4$ y 4 filas: la última casilla se equivoca en $1{,}2\cdot10^{-12}$. Sube a 8 filas y mira dónde las columnas dejan de mejorar. Cambia la primera columna a «hacia adelante»: ¿cuánto gana ahora cada columna?
>
> Cada línea es una columna: la 0 con guiones, las siguientes continuas, rotuladas con su número.
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-lab-4

Richardson no elimina el redondeo. En $R(h)$ un ruido $\varepsilon_f$ pesa a lo sumo $3\varepsilon_f/h$ (ejercicio 7), poco más que en $D_0$. La ventaja es que con un $h$ **grande**, donde el redondeo es inofensivo, ya se obtiene mucha precisión. Para la primera columna hacia adelante el error tiene todas las potencias, los factores son $2^j$ y cada columna gana solo un orden. Las bibliotecas automatizan esta idea: [`scipy.differentiate.derivative`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.differentiate.derivative.html) usa plantillas de orden alto (8 por omisión), reduce el paso en cada iteración y estima el error con la diferencia entre dos iteraciones.

## Derivadas de orden superior y el paso complejo

**Teorema 10.14** (segunda derivada centrada). Si $f$ tiene cuatro derivadas continuas,

$$
\frac{f(x+h)-2f(x)+f(x-h)}{h^2}=f''(x)+\frac{h^2}{12}f^{(4)}(\xi).
$$

**Demostración · [Teorema 10.14](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-segunda).** Por Taylor con resto,

$$
f(x\pm h)=f\pm hf'+\frac{h^2}{2}f''\pm\frac{h^3}{6}f'''+\frac{h^4}{24}f^{(4)}(\xi_\pm).
$$

Al sumar se van los términos impares: $f(x+h)+f(x-h)=2f+h^2f''+\frac{h^4}{24}\bigl(f^{(4)}(\xi_+)+f^{(4)}(\xi_-)\bigr)$. El promedio de los dos valores de $f^{(4)}$ está entre ellos, y por el teorema del valor intermedio es $f^{(4)}(\xi)$. Se resta $2f$ y se divide por $h^2$.

∎

Aquí el numerador tiene ruido hasta $4\varepsilon_f$ y se divide por $h^2$. Minimizando $\frac{M_4}{12}h^2+\frac{4\varepsilon_f}{h^2}$ sale $h^*=(48\varepsilon_f/M_4)^{1/4}$ y error $2\sqrt{M_4\varepsilon_f/3}$ (ejercicio 6). Para $\Phi$ en $0{,}5$, $h^*\approx3\cdot10^{-4}$: se observa $2{,}8\cdot10^{-9}$ con $h=10^{-4}$ y $0{,}18$, tan grande como la propia $\lvert\Phi''\rvert$, con $h=10^{-8}$.

Cada orden de derivada encarece el redondeo. Con fórmulas centradas de orden 2 la regla aproximada para la derivada $k$-ésima es:

| Derivada | Paso | Mejor error |
|---|---|---|
| $k=1$ | $\sim\varepsilon^{1/3}$ | $\sim\varepsilon^{2/3}$ |
| $k=2$ | $\sim\varepsilon^{1/4}$ | $\sim\varepsilon^{1/2}$ |
| $k$ | $\sim\varepsilon^{1/(k+2)}$ | $\sim\varepsilon^{2/(k+2)}$ |

Por eso derivar datos ruidosos dos o tres veces casi nunca sirve sin suavizarlos antes ([cap. 8](https://aaramirez.github.io/mate-analisis-numerico/08-aproximacion-por-minimos-cuadrados.html)).

### El paso complejo: derivar sin restar

Toda la desgracia viene de la resta. Hay una fórmula que no la tiene: evaluar $f$ en un número complejo.

**Teorema 10.15** (paso complejo). Sea $f$ analítica (*analytic*: serie de potencias convergente) en un disco de radio $\rho$ alrededor de $x$, con valores reales en el eje real. Para $0<h<\rho$,

$$
\frac{\operatorname{Im}f(x+ih)}{h}=f'(x)-\frac{h^2}{6}f'''(x)+\frac{h^4}{120}f^{(5)}(x)-\cdots
$$

En particular, el error es $O(h^2)$.

**Demostración · [Teorema 10.15](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-complejo).** En el disco, $f(x+z)=\sum_ka_kz^k$, con $a_k=f^{(k)}(x)/k!$ reales porque las derivadas se toman en el eje real. Con $z=ih$, las potencias pares de $i$ son reales y las impares imaginarias: $i^{2m+1}=(-1)^mi$. La serie converge absolutamente, así que se pueden separar las partes:

$$
\operatorname{Im}f(x+ih)=\sum_{m\ge0}(-1)^ma_{2m+1}h^{2m+1}.
$$

Se divide por $h$. Lo que queda después del primer término es $h^2$ por una serie acotada.

∎

*Diagrama: **Dos puntos que se restan, o uno fuera del eje.** La centrada resta dos valores casi iguales; el paso complejo lee la parte imaginaria de un solo valor.* ([ver el diagrama](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-diagrama-10))

Como no hay resta, $h$ puede ser ridículamente pequeño: con $h=10^{-20}$ el término $h^2$ es $10^{-40}$ y queda solo el redondeo de evaluar $f$. En Python, `ndtr(0.5 + 1e-20j).imag / 1e-20` devuelve $\varphi(0{,}5)$ con error de unos $6\cdot10^{-17}$ (con SciPy 1.18). Lyness y Moler propusieron usar variable compleja para derivar en 1967, y Squire y Trapp popularizaron en 1998 esta forma tan corta.

> **Laboratorio interactivo: El paso complejo: baja h y compara f′ por diferencia centrada y por Im f(x + ih)/h, y mira cuál no pierde cifras**
>
> Empieza con $\Phi$ y $h=10^{-8}$. Baja hasta $10^{-30}$. Prueba la función $e^x/(\operatorname{sen}^3x+\cos^3x)$ y después «x·|x|»: ¿qué falla allí?
>
> Se usa en la página: https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#10-lab-5

La última opción es la letra pequeña. El código calcula $x\lvert x\rvert$ usando el **módulo** para $\lvert z\rvert$, que no es una función analítica: $\operatorname{Im}(z\lvert z\rvert)/h=\lvert z\rvert\to1$, cuando la derivada en 1 es $2$. El método pide que la función sea analítica **y** que el código la calcule con operaciones analíticas: `abs`, `max`, comparaciones o conjugados lo rompen sin avisar. Y pide que la parte imaginaria se calcule con pequeño error relativo, lo que suele pasar con sumas, productos y funciones elementales, pero no está garantizado para cualquier programa.

> **En la práctica.** [`scipy.optimize.approx_fprime`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.approx_fprime.html) usa la diferencia hacia adelante con paso $\sqrt\varepsilon$ por omisión. PyTorch ofrece [`gradcheck`](https://docs.pytorch.org/docs/stable/generated/torch.autograd.gradcheck.gradcheck.html) para comparar un gradiente programado con diferencias finitas. La [diferenciación automática](https://docs.jax.dev/en/latest/notebooks/autodiff_cookbook.html) (*automatic differentiation*) de JAX o PyTorch **no** es una diferencia finita: aplica la regla de la cadena a las operaciones del programa, sin paso $h$ y sin error de truncamiento.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Con $\Phi(0{,}5)=0{,}6915$, $\Phi(1)=0{,}8413$ y $\Phi(1{,}5)=0{,}9332$, estima $\Phi'(1)$ con las tres fórmulas. La verdadera es $0{,}2420$. ¿Cuál acierta más, y por cuánto?

**Pista.** $h=0{,}5$; la centrada usa $\Phi(1{,}5)$ y $\Phi(0{,}5)$.

**Solución.** $D_+=0{,}1838$, $D_-=0{,}2996$ y $D_0=0{,}2417$. Los errores son $0{,}058$, $0{,}058$ y $0{,}0003$: la centrada es casi 200 veces mejor. El ejercicio 8 explica por qué tanto.

**Ejercicio 10.2** ★★☆. Halla $\alpha,\beta,\gamma$ tales que $\frac{\alpha f(x)+\beta f(x+h)+\gamma f(x+2h)}{h}$ sea exacta para $f=1$, $f=t$ y $f=t^2$, y compruébalo con [(10.2)](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#eq:an10-tres).

**Pista.** Toma $x=0$: las tres condiciones dan un sistema lineal.

**Solución.** Con $x=0$: $\alpha+\beta+\gamma=0$, $\beta+2\gamma=1$ y $\beta+4\gamma=0$. Sale $\gamma=-\frac12$, $\beta=2$, $\alpha=-\frac32$: es $(-3f_0+4f_1-f_2)/(2h)$. Como es lineal y exacta en $1,t,t^2$, coincide con la derivada de la parábola interpolante.

**Ejercicio 10.3** ★★☆. Un programa imprime, para una fórmula aplicada a $e^x$ en $1$:

`h=1e-1: 4.53e-03 h=1e-2: 4.53e-05 h=1e-3: 4.53e-07`

`h=1e-4: 4.53e-09 h=1e-5: 5.86e-11 h=1e-6: 1.63e-10 h=1e-7: 5.86e-11 h=1e-8: 6.60e-09`

¿Qué orden tiene? ¿Dónde empieza a mandar el redondeo?

**Pista.** Mira los cocientes entre pasos consecutivos.

**Solución.** El error se divide por 100 al dividir $h$ por 10: orden 2 (es la centrada). De $10^{-4}$ a $10^{-5}$ baja solo 77 veces y después ya no sigue la ley: el redondeo domina desde $h\approx10^{-5}$, cerca de $\sqrt[3]\varepsilon$.

**Ejercicio 10.4** ★☆☆. En doble precisión, ¿cuánto vale $(1+10^{-15})-1$? ¿Qué error relativo tendría dividir por $10^{-15}$ en vez de por ese valor?

**Pista.** Cerca de 1 los números de máquina distan $\varepsilon=2^{-52}\approx2{,}2\cdot10^{-16}$.

**Solución.** Vale $5\varepsilon\approx1{,}1102\cdot10^{-15}$. Dividir por $10^{-15}$ agranda el cociente un 11 %. Por eso se divide por $\tilde h=(x+h)-x$.

**Ejercicio 10.5** ★★☆. Un sensor de temperatura tiene ruido de a lo sumo $0{,}05$ °C, y $\lvert T''\rvert\le0{,}2$ °C/min². ¿Qué separación conviene entre dos lecturas para estimar $T'$ hacia adelante, y con qué cota?

**Pista.** $\varepsilon_f=0{,}05$ en [Corolario 10.9](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-pasos).

**Solución.** $h^*=2\sqrt{0{,}05/0{,}2}=1$ minuto, con cota $2\sqrt{0{,}2\cdot0{,}05}=0{,}2$ °C/min. Leer cada segundo daría un ruido de $2\cdot0{,}05\cdot60=6$ °C/min.

**Ejercicio 10.6** ★★☆. Demuestra que el mínimo de $E(h)=\frac{M_4}{12}h^2+\frac{4\varepsilon_f}{h^2}$ es $2\sqrt{M_4\varepsilon_f/3}$.

**Pista.** Deriva, o usa que $A+B\ge2\sqrt{AB}$ con igualdad si $A=B$.

**Solución.** Por esa desigualdad, $E\ge2\sqrt{\frac{M_4h^2}{12}\cdot\frac{4\varepsilon_f}{h^2}}=2\sqrt{M_4\varepsilon_f/3}$, con igualdad cuando $h^4=48\varepsilon_f/M_4$.

**Ejercicio 10.7** ★★★. Demuestra que un ruido de a lo sumo $\varepsilon_f$ en los valores de $f$ cambia $R(h)$ de [(10.4)](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#eq:an10-rich) en a lo sumo $3\varepsilon_f/h$, y que $R(h)$ es $D_5$ con paso $h/2$.

**Pista.** Escribe $D_0(h/2)=\frac{f(x+h/2)-f(x-h/2)}{h}$.

**Solución.** El ruido en $D_0(h/2)$ es a lo sumo $2\varepsilon_f/h$ y en $D_0(h)$, $\varepsilon_f/h$; en total $(4\cdot2+1)\varepsilon_f/(3h)=3\varepsilon_f/h$. Con $k=h/2$, $R=\frac13\Bigl[\frac{4(f_{1}-f_{-1})}{2k}-\frac{f_2-f_{-2}}{4k}\Bigr]=\frac{f_{-2}-8f_{-1}+8f_1-f_2}{12k}$, con $f_j=f(x+jk)$.

**Ejercicio 10.8** ★★★. Para $\Phi$ en $x=1$, la centrada se equivoca en $4{,}03\cdot10^{-7}$ con $h=0{,}1$ y en $4{,}03\cdot10^{-11}$ con $h=0{,}01$. Explica ese orden 4 y estima el paso óptimo. Datos: $\Phi'''(x)=(x^2-1)\varphi(x)$ y $\Phi^{(5)}(1)=-0{,}4839$.

**Pista.** Usa [Teorema 10.11](https://aaramirez.github.io/mate-analisis-numerico/10-derivacion-numerica.html#an10-desarrollo) y mira $\Phi'''(1)$.

**Solución.** $\Phi'''(1)=0$, así que el término en $h^2$ desaparece y manda $\frac{h^4}{120}\Phi^{(5)}(1)$: con $h=0{,}1$ vale $4{,}03\cdot10^{-7}$ en valor absoluto. Como el truncamiento es $O(h^4)$, $h^*\sim\varepsilon^{1/5}\approx7\cdot10^{-4}$, y con $h=10^{-3}$ el error observado es $3{,}8\cdot10^{-15}$. Es una casualidad del punto: en $x=0{,}5$ no ocurre.

**Ejercicio 10.9** ★★☆. Calcula el paso complejo para $f(x)=x^2$ y $f(x)=x^3$. ¿Cuál es exacto?

**Pista.** Desarrolla $(x+ih)^n$.

**Solución.** $\operatorname{Im}(x+ih)^2/h=2x$: exacto. $\operatorname{Im}(x+ih)^3/h=3x^2-h^2$: con $h=10^{-8}$ el sobrante, $10^{-16}$, queda por debajo del redondeo de $3x^2$ si $x$ es cercano a 1.

## Con la IA

### Prompt para la IA: Ponme a prueba: el paso óptimo

```
Dame una función, un punto y el tamaño del ruido con que se evalúa. Yo estimaré el paso óptimo y el error mínimo para la diferencia adelantada y la centrada. Corrige mi estimación paso a paso y propón después un caso donde la regla falle.
```

### Prompt para la IA: Revisa mi derivada numérica

```
Te paso una función de Python que calcula un gradiente con diferencias finitas. Dime qué paso usa, si escala con el tamaño de las variables, qué orden tiene y cómo comprobarlo con una prueba numérica. No la reescribas antes de explicarme el problema.
```

## La idea clave

Las fórmulas de diferencias son derivadas de un polinomio interpolante, y su error de truncamiento baja como $h^p$. El redondeo, en cambio, crece como $\varepsilon_f/h$: la suma tiene forma de V, con fondo cerca de $\sqrt\varepsilon$ para la adelantada y de $\sqrt[3]\varepsilon$ para la centrada. Richardson compra órdenes sin achicar $h$, y el paso complejo evita la resta cuando la función lo permite. **En derivación numérica achicar el paso ayuda hasta que el redondeo toma el control.**

## Pruébate

### Pruébate

- **¿De qué dos errores se compone el error de una diferencia en la máquina?**
  Respuesta: Truncamiento (baja con $h$) y redondeo (sube como $1/h$).
- **¿Qué orden tienen la adelantada y la centrada?**
  Respuesta: 1 y 2.
- **¿Qué paso aproximado conviene para la centrada en doble precisión, con $x$ cerca de 1?**
  Respuesta: Alrededor de $\sqrt[3]\varepsilon\approx6\cdot10^{-6}$.
- **¿La resta $f(x+h)-f(x)$ introduce error?**
  Respuesta: No: entre números próximos es exacta. Deja al descubierto el error que ya traían los valores.
- **¿Qué hace una columna más de la tabla de Richardson con diferencias centradas?**
  Respuesta: Elimina la siguiente potencia par del error: gana dos órdenes.
- **¿Por qué el paso complejo admite $h=10^{-20}$?**
  Respuesta: Porque no resta valores casi iguales.
- **Si tus datos tienen 4 decimales, ¿conviene un paso muy pequeño?**
  Respuesta: No: el ruido domina y el paso óptimo es grande.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo calcula los pesos de una fórmula con nodos cualesquiera el algoritmo de Fornberg?
   Pista: busca «Fornberg finite difference weights».
2. ¿Qué son el modo directo y el modo inverso de la diferenciación automática, y cuál usa el entrenamiento de una red neuronal?
   Pista: la guía de JAX enlazada arriba.
3. ¿Qué relación hay entre el paso complejo y los números duales?
   Pista: busca «dual numbers» y piensa en un $h$ con $h^2=0$.
4. ¿Cómo se deriva una función de la que solo tienes mediciones ruidosas?
   Pista: busca «Savitzky–Golay filter».
5. ¿Cómo se calcula numéricamente el gradiente de una función de un millón de variables, y por qué las diferencias no sirven?
   Pista: cuenta evaluaciones.

## Para saber más

### Para saber más

- [Derivación, sección 3.4](https://dlmf.nist.gov/3.4) · fórmulas de varios puntos con su resto, en la biblioteca digital de funciones matemáticas (Digital Library of Mathematical Functions, DLMF) del NIST (National Institute of Standards and Technology), en inglés
- [Numerical differentiation](https://en.wikipedia.org/wiki/Numerical_differentiation) · panorama, con el método de variable compleja, en inglés
- [Richardson extrapolation](https://en.wikipedia.org/wiki/Richardson_extrapolation) · la idea general, en inglés
- [Finite difference coefficient](https://en.wikipedia.org/wiki/Finite_difference_coefficient) · tablas de pesos para más puntos, en inglés
- [scipy.differentiate.derivative](https://docs.scipy.org/doc/scipy/reference/generated/scipy.differentiate.derivative.html) · derivación adaptativa en SciPy, en inglés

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
