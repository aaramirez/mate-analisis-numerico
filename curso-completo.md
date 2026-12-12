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
- Suma un millón de veces 0,1 en orden ascendente, descendente y con Kahan, y mira el error acumulado de cada forma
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

- Interpola en Python una tabla de Φ(x) con 5, 10 y 20 nodos usando `scipy.interpolate.BarycentricInterpolator` y grafica el error. Qué observar: con nodos equiespaciados el error crece en los bordes al subir el grado y con nodos de Chebyshev no.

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

- Deriva en Python Φ(x) en x = 1 con diferencias hacia adelante y centradas para h = 10⁻ᵏ, k = 1 a 15, y compara con la densidad normal. Qué observar: el h donde el error es mínimo y que coincide con la raíz del épsilon para una fórmula y su raíz cúbica para la otra.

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
