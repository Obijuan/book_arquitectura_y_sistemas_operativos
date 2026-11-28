# Apéndice A: Codificación, sistemas de numeración y aritmética binaria

Este apéndice es un complemento de la lección 4. Presenta tres temas que en esa lección no se abordan o se tratan de forma muy superficial: la *codificación* de caracteres, la *conversión* entre sistemas de numeración y los *algoritmos* para las operaciones aritméticas.

## A.1 Codificación de la información

La información se comunica por medio *mensajes*, y éstos se construyen a partir de un conjunto finito de símbolos, o *alfabeto*[^1].  El problema de la **codificación** consiste en traducir un mensaje expresado en un determinado alfabeto, $\mathcal{A}$, a otro mensaje expresado en otro alfabeto, $\mathcal{B}$, sin perder información, es decir, conservando la semántica. La traducción inversa se llama *descodificación*. Si los mensajes han de representarse en un ordenador, entonces $\mathcal{B}=\{0,1\}$; hablamos en tal caso de *codificación binaria*, que viene así a ser sinónimo de *representación de la información en el nivel de máquina convencional*.

### Códigos

Para resolver el problema de la codificación se establece un **código**, o correspondencia biunívoca entre los símbolos de los dos alfabetos. Como normalmente tienen diferente número de símbolos, a algunos símbolos del alfabeto que más tenga habrá que hacerle corresponder una secuencia de símbolos del otro. Por ejemplo, si $\mathcal{A}=\{a,b,c\}$ y $\mathcal{B}=\{0,1\}$, podríamos definir el código:

| $\mathcal{A}$  |  $\mathcal{B}$ |
|----------------|----------------|
|  a             |   0            |
|  b             |   1            |
|  c             |   01           |

Ahora bien, tal código no sería útil, porque la descodificación es ambigua. Así, el mensaje codificado "011" puede corresponder a los mensajes originales "abb" o "cb". Esto puede evitarse haciendo que el número de símbolos de $\mathcal{B}$ que corresponden a cada símbolo de $\mathcal{A}$ sean siempre el mismo[^2]. Podríamos establecer, por ejemplo, el código:

| $\mathcal{A}$  |  $\mathcal{B}$ |
|----------------|----------------|
|  a             |   00           |
|  b             |   01           |
|  c             |   11           |

o bien:

| $\mathcal{A}$  |  $\mathcal{B}$ |
|----------------|----------------|
|  a             |   01           |
|  b             |   00           |
|  c             |   10           |

o bien...(hay, en este caso, $V_{4,3}=4!=24$ códigos posibles).

### Códigos BCD

En general, para codificar en binario un conjunto de $m$ símbolos con un código de longitud fija es necesario un número $n$ de bits tal que $2^n ≥ m$. Por tanto, para codificar los diez dígitos decimales hacen falta cuatro bits. Estos códigos se llaman **BCD**; el más común es el llamado BCD natural (o BCD, a secas), en el que cada dígito decimal se representa por su equivalente en el sistema de numeración binario. Pero como cuatro bits permiten codificar dieciséis símbolos, de los que sólo usamos diez, hay $V_{16,10} = 16!/6! ≈ 2.9✕10^{10}$  códigos BCD diferentes; en la tabla A.1 se muestran, junto con el BCD natural, o "8-4-2-1" (los números de esta denominación indican los pesos correspondientes a cada posición, es decir, que, por ejemplo, $1001 = 1✕8 + 0✕4 + 0✕1 + 1✕1 = 9$), otros dos que presentan algunas ventajas para simplificar los algoritmos o los circuitos aritméticos: el código Aiken, que es un código "2-4-2-1", y el llamado "exceso de 3".

![alt text](Tabla-A_01-Tres-codigos-BCD.svg)


### Codificación de caracteres

En nuestra cultura se utilizan alrededor de cien símbolos para la comunicación escrita, o **caracteres**, contando dígitos decimales, letras mayúsculas y minúsculas y símbolos especiales, como ?, !, , \$, etc. Para su codificación binaria son necesarios al menos siete bits ($2^6=64;2^7 = 128$).

En las tablas A.2 a A.5 reproducimos el **código ASCII**, que es el utilizado en los ejemplos de este libro, y en prácticamente todos los ordenadores actuales. Las treinta y dos primeras combinaciones (000 a 037 octal, tabla A.2) y la última fila (177) no codifican símbolos, sino acciones de control para los periféricos y la transmisión: LF (salto a la línea siguiente), CR (retorno a comienzo de línea), STX (comienzo de texto), EOT (fin de transmisión), etc. El código define un significado para la transmisión. Distintos periféricos pueden interpretar las codificaciones de diferentes maneras. Por ejemplo, una determinada impresora que disponga de tres tipos de letras puede "entender" al recibir la codificación octal 016 que a partir de ese momento tiene que escribir con el tipo "grande", al recibir 017 que debe escribir en "pequeña", y al recibir 022 que ha de seguir en "normal". SP ("space", octal 040) sí es un carácter ("invisible"): es el esapcio en blanco.

![alt text](Tabla-A_02-Codigo-ASCII-0-31.svg)

![alt text](Tabla-A_03-Codigo-ASCII-32-63.svg)

![alt text](Tabla-A_04-Codigo-ASCII-64-95.svg)

![alt text](Tabla-A_05-Codigo-ASCII-96-127.svg)

Utilizando un octavo bit puede ampliarse el código para recoger letras con tilde, letras griegas y símbolos útiles para construir sencillas figuras en terminales e impresoras alfanuméricos. Pero, a diferencia del código ASCII de siete bits, para el que la norma de las tablas A.2 a A.5 es universal, en la ampliación a ocho bits coexisten diversos convenios.

### Códigos con paridad

Se han ideado muchos códigos redundantes, que permiten detectar y, en su caso, corregir errores introducidos en la transmisión de información codificada en binario. Lo más sencillo y frecuentemente utilizado para las comunicaciones con terminales relativamente cercanos a la UCP (con probabilidad de errores pequeña) y para comprobar la corrección de informaciones almacenadas en la MP es llevar un *control de paridad*. Consiste en añadir a cada conjunto de bits un bit adicional elegido de tal forma que siempre resulte un número impar de "unos" ("paridad impar") o un número par ("paridad par"). Al recibir un mensaje, se suman los "unos" y se comprueba si el resultado es acorde con la paridad elegida[^3]; si no lo es, se ha alterado un bit en la transmisión (o tres, o cinco...), mientras que si lo es no podemos asegurar nada, puesto que puede haber habido dos alteraciones (o cuatro, o seis...).

Este método sólo se usa cuando se considera que la probabilidad de dos errores en el mismo conjunto de bits comprobado es prácticamente nula.

Cuando la probabilidad de "ráfaga" de errores es significativa se utilizan procedimientos de detección mejores que el del bit de paridad. El CRC (código de redundancia cíclica) es muy utilizado en las comunicaciones con terminales remotos y para el almacenamiento en discos y cintas; remitimos al lector interesado a la bibliografía (apartado A.9).

### Codificación de información numérica

La información de tipo numérico puede codificarse en binario siguiendo distintos métodos, pero los más usuales son dos: o bien codificar cada dígito decimal mediante un código BCD (de modo que un número de n dígitos decimales se codifique con 4n bits), o bien representar el número en el sistema de numeración de base 2. En cualquier caso, hay que añadir convenios para representar números negativos y números no enteros. Estos convenios se han explicado en la lección 4.

## A.2 Sistemas de numeración posicionales

### Bases de numeración

Es bien sabido que nuestro sistema de numeración decimal utiliza diez cifras o dígitos y un convenio que consiste en atribuir a cada dígito un valor que depende de su posición en el conjunto de dígitos que representa al número. Así, por ejemplo:

$$3417 = 3 × 10^3 + 4 × 10^2 + 1 × 10^1 + 7 × 10^0;$$
$$80.51 = 8 × 10^1 + 0 × 10^0 + 5 × 10^{-1} + 1 × 10^{-2}$$

Decimos que este sistema utiliza base 10. La base, $k$, es el cardinal del conjunto de símbolos utilizados para la representación del número. Si $k > 10$, entonces los diez dígitos decimales no son suficientes; es convenio generalizado el utilizar las letras mayúsculas sucesivas del alfabeto, a partir de la A. Así, para $k = 16$ (sistema hexadecimal), el alfabeto es:

$$\{0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F\},$$

y el número AF1C, por ejemplo, tendrá la siguiente representación decimal:

$$10 × 10^3 + 15 × 10^2 + 1 × 10^1 + 12 × 10^0 = 44828$$

En general, si $a_n a_{n-1} ... a_1 a_0 . a_{-1}...a_{-m}$ está escrito en base $k$, entonces su valor en base 10 puede calcularse así:

$$a_n × k^n + a_{n-1} × k^{n-1} + ... + a_1 × k + a_0 + a_{-1} × k^{-1} + ... + a_{-m} x k^{-m}$$

### Cambios de base


🚧 TODO 🚧



[^1]: Aunque esta afirmación es general, en adelante nos limitamos a alfabetos con un número reducido de símbolos simples. Dicho de otro modo, no consideraremos la "información multimedia".

[^2]: Hay otras soluciones, pensadas para problemas de transmisión en los que los símbolos del alfabeto no se  presentan con una distribución de probabilidad univorme e interesa codificar los mensajes con el menor número posible de bits; en estos casos, conviene emplear menos bits para codificar los símbolos más probables: son *códigos con longitud variable*.

[^3]: En realidad, no hace falta sumar: basta con la operación "OR exclusivo" (apartado B.2).