# OctaveFIUBA
Guias para explicar el uso de GNU Octave* a los estudiantes de Ingeniería.

*Creo que se pronuncia "óctav".

Se planea dar un curso **no muy extenso** que abarque desde los primeros pasos con GNU Octave hasta aplicaciones concretas de uso diario, haciendo énfasis en brindar las herramientas teóricas y prácticas necesarias para que los estudiantes no tengan mayor problema en usar el software para resolver cualquier problema que lo amerite en el resto de su carrera y vida profesional.

**Esto es tan sólo un boceto.** Hay que trabajar mucho en armar este contenido, mechar la teoría con la práctica para hacer el curso llevadero y explicar los temas justos y necesarios. Estaría bueno de todas formas, hacer una guia teórico-práctica para que lean aquellos que esten interesados en seguir aprendiendo, más allá del alcance del curso.

Hay un curso de Octave para Ingenieros, muy interesante. Ver <https://staff.ti.bfh.ch/sha1/Octave.html>. Se pueden adaptar muchas cosas de ahí.

## Temas teóricos -- El _(hard) core_ --
  - **Manejo básico de Octave**: GUI, asignación y uso de variables. Vectores  y matrices: forma de definirlas, rangos (funciones `zeros()`, `ones()` no aún), transpuesta y hermítica, operaciones matriciales y escalares (`*` y `.*`), ¿vectores filas o columnas?. Funciones anónimas. Presentación de la documentación de Octave.
  - **Scripts y Funciones**: Para no escribir todo en la consola y reutilizar código. Uso de `clear all` y `clc`. Variables del entorno (_workspace_) y alcance (_scope_). Variables globales (y por qué no usarlas... mucho -- y cuándo sí --).
  - **Trazando gráficos I**: `plot()` y sus parientes. `hold`, `label` y `legend`. Formato de trazos. Imprimir como PNG.
  - **Locuras con vectores**: `ones()`, `zeros()`, `eye()`, `rand()`, y sus parientes. Índices I: (`a(i,j)`, `a(1:end)`, `a(end:-1:1)`). Indices II: Operadores logicos elemento a elemento; `max()`, `min()`, `find()` y cómo usar esos índices. Operadores lógicos sobre vectores (_logical indexing_). A fin de cuentas, vectorización, sin haber explicado el (mal) uso de `for`... ~~si es posible.~~ sí, es posible.
  - **Lógica**: `if` y sus parientes. Operadores booleanos de cortocircuito y diferencia con los de elemento-a-elemento. Sintaxis de `for` y `while`.
  - **Strings**: `printf()` y sus parientes. Formato. Interacción con el usuario.  -- Explicar utilidad de `sprintf` y `legend` --.
  - **Cell arrays**: Uso para almacenar strings. "Vector" de "punteros a funciones", parametrización. Paso de argumentos (de la forma `legend(nombres_plots{:})`).

## Aplicaciones concretas (ejercicios)
  - Suavizado de datos por promedio móvil. Derivada discreta.
  - Ajuste de curvas por cuadrados mínimos. Ajuste de parámetros. Intervalos de confianza.
  - `fminsearch` y optimización.
  - Resolución de EDOs. Graficos. Preguntar qué quieren que se de acá :)
  - Detección de máximos y mínimos. Ej: Cortar una función en tramos monótonos.
  - Strings: implementar función que pase de notación exponencial a múltiplos del SI (kilo, mega) etc.
  - Hallar los primeros N números primos.

## Cosas copadas que vi en lo de Andreas Stahel:
  - Calcular el campo H de una espira en un plano 2-D. Plotear campo vectorial, módulo y líneas.
  - Levantar un CSV y procesar datos.

## Temas matemáticos aplicadas
  - Proba: Dado un conjunto de muestras, halar media, desvio estándar. Histograma. `randn()`. Montecarlo.
  - Matemática: Hallar raíces de polinomios. Hallar raices de funciones. ¿Quién es mayor, e^pi o pi^e? Autovectores, autovalores, diagonalización. Valores singulares. Rango de una matriz. Pseudo-inversa. Operador `\`.

## Posibles "TPs"
  - Análisis de componentes principales (PCA): hallar la "inclinación" de una nube de puntos 2-D.
  - Random Walk: ¿Cuánto tarda un borracho en salir de un grafo? Simulación de un procesos de ramificación (fijarse qué hacer para que sea infinito, en Z). Guardar como imágenes.
  - Demodulación AM y FM. (Explicar para todo público, sin usar FFT).
  - Compresión de audio: Nivelar el sonido de un tipo que a veces grita. Leer wav, procesar, guardar wav.
  - Levantar un CSV con mediciones de un oscilador armónico. Determinar si está sub, sobre o críticamente amortiguado. Hallar los parámetros en cada caso.
  - FFT: Afinador de guitarra. Detección de frecuencia central y armónicos.
  - Hallar centro de masa y momento de inercia de un cuerpo no homogeneo en 1D, 2D y 3D. (Simplemente integrar).
  
## Cosas randoms
  - Logs: importancia de usar `stderr`. Timestamps
  - `error()` y `warning()`.
