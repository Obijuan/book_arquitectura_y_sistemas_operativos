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

El problema general, considerando de momento sólo números enteros, consiste en que, dado un número expresado en base $k$:

$$N_{(k)}=a_p a_{p-1}...a_1 a_0,$$

se desea hallar su representación en base $h$:

$$N_{(h)}=b_q b_{q_1}...b_1 b_0$$

La forma más sencilla de resolverlo (porque estamos acostumbrados a operar con la base 10) es pasar por el intermedio de la base decimal. Así, de $N_{k}$ calcularemos $N_{(10)}$ mediante las potencias sucesivas. Para obtener luego $N_{(h)}$ a partir de $N_{10}$ tendremos en cuenta que

$$N_{(10)}=b_0 + b_1 × h + b_2 × h^2 + ... + b_{q-1} × h^{q-1} + b_q × h^q = b_0 + N1_{10} × h$$

con

$$N1_{10}=b_1 + h × N2_{(10)};$$
$$N2_{10}=b_2 + h × N3_{(10)}, etc.$$

De aquí, $b_0 = N_{(10)}$ módulo $h_{10}$ (resto de la división $N_{(10)}/h$ )  
$b_1 = N1_{10}$ módulo $h_{(10)}$, etc.

Es decir, el procedimiento consiste en dividir sucesivamente el número y los cocientes que vayan resultando por la base a la que queremos pasar, y los dígitos de la representación en esta base serán los restos que vayan resultando.

Por ejemplo, si se trata de representar en el sistema de numeración de base 12 (alfabeto: $\{0,1,2,3,4,5,6,7,8,9,A,B\}$) el número $4432_{5}$ escrito en el sistema de base 5 (alfabeto: $\{0,1,2,3,4\}$) operaremos así:

$$N_{10}=4 × 10^3 + 4 × 10^2 + 3 × 10^1 + 2 × 10^0 = 617$$

$$617 \text{ \% } 12 = 51 + 5/12; b_0=5;$$

$$51 \text{ \% } 12 = 4 + 3/12; b_1=3;$$

$$4 \text{ \% } 12 = 0 + 4/12; b_2=4;$$

Luego $4432_{(5)} = 435_{(12)}$

Otro ejemplo. Conversión de $4664_{(7)}$ a base 12:

$$N_{10}=4 × 7^3 + 6 × 7^2 + 6 × 7^1 + 4 = 1712$$

$$1712 \text{ \% } 12 = 142 + 8/12; b_0=8;$$

$$142 \text{ \% } 12 = 11 + 10/12; b_1=10_{10}=A_{12};$$

$$11 \text{ \% } 12 = 0 + 11/12; b_2=11_{(10)} = B_{12};$$

Luego $4664_{7} = BA8_{12}$

El paso intermedio por el sistema decimal no sería necesario si hiciésemos todas las divisiones en la base $k$ de partida, pero resultaría más incómodo, al no estar acostumbrados a operar en otra base que la decimal.

El procedimiento para la parte fraccionaria es parecido, pero con multiplicaciones sucesivas en lugar de divisiones. En efecto, sea un número fraccionario $M$, entre 0 y 1, expresado en la base $k$:

$$M_{(k)}=0.a_{-1} a_{-2}...$$

del que queremos hallar su representación en base $h$:

$$M_{(k)}=0.b_{-1} b_{-2}...$$

Primero lo pasamos a base 10, y luego tenemos en cuenta que

$$M_{10}=b_{-1} × h^{-1} + b_{-2} × h^{-2} + ...$$

Para hallar $b_{-1}$ haremos:

$$h_{(10)} × M_{(10)} = b_{-1} + M'_{(10)}$$

Por tanto, $b_{-1}$ = (parte entera de $h_{(10)} × M_{(10)}$).

Análogamente, $b_{-2}$ = (parte entera de $h_{(10)} × M_{(10)}$), y así sucesivamente.

Si queremos, por ejemplo, escribir en base 12 el número $M = 0.01_{(5)}$ operaremos de este modo:

$$M_{(10)} = 1 × 5^{-2} = 1/25 = 0.04$$

$$12 × 0.04 = 0.48 = 0 + 0.48; b_{-1}=0$$

$$12 × 0.48 = 5.76 = 5 + 0.76; b_{-2}=5$$

$$12 × 0.76 = 9.12 = 9 + 0.12; b_{-3}=9$$

$$12 × 0.12 = 1.44 = 1 + 0.44; b_{-4}=1$$

$$12 × 0.44 = 5.28 = 5 + 0.28; b_{-5}=5$$

$$12 × 0.28 = 3.36 = 3 + 0.36; b_{-6}=3$$

$$12 × 0.36 = 4.32 = 4 + 0.32; b_{-7}=4$$

Resultando así: $0.01_{(5)} = 0.0591534..._{(12).}$

### Bases octal y hexadecimal

La conversión de una base a otra resulta muy fácil si una de ellas es potencia de la otra, pues en ese caso basta con reagrupar los dígitos.

Sea por ejemplo un número expresado en binario,

$$N_{(2)}=a_p a_{p-1} a_{p-2}...a_1 a_0$$

del que queremos hallar su representación en base 8, o **representación octal** $(2^3=8)$:

$$N_{(8)}=b_q b_{q-1} b_{q-2} ... b_1 b_0$$

Si hacemos la siguiente agrupación:

$$N_{10} = a_0 × 2^0 + a_1 × 2^1 + a_2 × 2^2 + a_3 × 2^3 + a_4 × 2^4 + ... =$$

$$=(a_0 + 2 × a_1 + 4 × a_2 ) + (a_3 + 2 × a_4 + 4 × a_5)×2^3 + (a_6 + 2 × a_7 + 4 × a_8) × 2^6 + ...$$

y llamamos

$$b_0 = (a_0 + 2 × a_1 + 4 × a_2)_{(10)} = (a_2 a_1 a_0)_{(2)}$$

$$b_1 = (a_3 + 2 × a_4 + 4 × a_5)_{(10)} = (a_5 a_4 a_3)_{(2)}$$

$$b_2 = (a_6 + 2 × a_7 + 4 × a_8)_{(10)} = (a_8 a_7 a_6)_{(2)}$$

etc., podemos escribir:

$$N_{(10)} = b_0 + b_1 × 2^3 + b_2 × 2^6 + ... = b_0 × 8^0 + b1 × 8^1 + b_2 × 8^2 + ...$$

Vemos así que los dígitos de la representación octal de un número binario pueden obtenerse directamente, agrupando los bits de tres en tres, y lo mismo ocurre con los números fraccionarios. He aquí un par de ejemplos:

![alt text](Math_01.svg)

Por esta razón, la base octal se puede utilizar como una manera compacta de escribir números binarios, o cualquiera otra información codificada en binario.

Como la unidad de información por encima del bit es el byte, generalmente es más cómodo utilizar la base 16, o **hexadecimal**. Un desarrollo similar al anterior nos conduciría a desarrollo similar al anterior nos conduciría a que la equivalencia se obtiene agrupando los bits de cuatro en cuatro. Así, los dos números anteriores se escribirían del siguiente modo en hexadecimal:

![alt text](Math_02.svg)

La representación hexadecimal es más compacta que la octal; tiene el inconveniente de necesitar, además de los diez dígitos decimales, seis "dígitos" más, A, B, C, D, E, F, cuyos valores decimales respectivos son 10, 11, 12, 13, 14 y 15. Con un poco de práctica, sin embargo, no es difícil interpretar expresiones como "efemil acientos beta y ce" (FABC). Más laborioso, absolutamente inútil y sólo interesante para adictos a pasatiempos extravagantes, sería aprender a operar aritméticamente con esta base.

Para eludir el uso de subíndices, se pueden seguir distintas notaciones. Así, en algunos textos se indica que un número está escrito en hexadecimal poniéndolo entre comillas y con una X delante; en otros se indica lo mismo poniendo una H tras el número. En este libro hemos adoptado una notación que está incluida en las normas IEEE 694 y 754: para indicar que un número está expresado en binario, decimal, octal o hexadecimal, se le antepone un prefijo: "B", "D", "Q", "H", respectivamente, seguido de un apóstrofo. He aquí dos ejemplos de interpretación decimal de un número binario pasando por la representación hexadecimal:

![alt text](Math_03.svg)


## A.3 Algoritmos para operaciones aritméticas

En los apartados siguientes estudiaremos las operaciones aritméticas de una manera *general*. Quiere esto decir que veremos algoritmos para esas operaciones, sin preocuparnos de si esos algoritmos se implementan en hardware, en software o en firmware. Las implementaciones en hardware son propias del nivel de circuito lógico. Las implementaciones en software (o en firmware) son muy dependientes de los formatos y de los recursos de cada máquina (o micromáquina).

Estudiaremos en primer lugar con algún detalle cómo pueden realizarse las operaciones aritméticas básicas cuando la información numérica (operandos y resultado) está representada en punto fijo, y luego, de forma más sucinta, cuando lo está en punto flotante y en BCD. Para ilustrar los algoritmos seguiremos ejemplos muy sencillos, en el sentido de que se refieren a un margen muy reducido (utilizan pocos bits, entre cuatro y seis) de valores representables.

## A.4 Aritmética binaria con punto fijo

En los ejemplos ponemos a la izquierda la operación en decimal, y a la derecha la operación con la representación binaria, siendo el primer bit el de signo.

### Suma de números positivos

La suma binaria se lleva a cabo igual que la decimal: primero se suman los bits de peso cero, luego los de peso 1 más el eventual acarreo (que se habrá producido en el caso de 1+1=10), etc. Por ejemplo:

![alt text](Math_04.svg)

### Suma y resta con complemento a 2

La representación de los números negativos por su complemento conduce a algoritmos más fáciles para la suma y la resta que en el caso de signo y módulo (y, consecuentemente, a circuitos más sencillos en la UAL).

Si N es un número positivo representado en binario con $n$ bits (siendo el primero por la izuiqerda el de signo), tal como se han definido los complementos a 1 y a 2 (apartado 4.2), es fácil ver que

$N + N1 = 2^n -1$ y $N + N2 = 2^n$, donde N1 y N2 son las representaciones en complemento a 1 y a 2, respectivamente, de -N. Por ejemplo:

* con complemento a 1:

 ![alt text](Math_05.svg)

* con complemento a 2:

![](Math_06.svg)

Estudiamos primero la resta con complemento a 2. Sean N y M dos números positivos. La diferencia $D = N - M$ se puede escribir así:

$$D = N - M = N - (2^n-M2) = N + M2 -2^n$$

Caben ahora dos posibilidades: o bien  $N+M2 ≥ 2^n$, en cuyo caso el resultado es positivo y restar $2^n$ de $N+M2$ equivale a quitar el bit de peso $n$, o bien $N+M2<2^n$, lo que sucede cuando $D<0$; la representación de D en complemento a 2 será $D2=2^n-(-D)=N+M2$.

Por otra parte, la operación $L = -N -M$ (siendo N y M, como antes, positivos) será equivalente a:

$$L=-N-M = -(2^n - N2)-(2^n-M2) = N2 + M2 - 2^{n+1}$$

El resultado será siempre negativo (a menos, como veremos luego, que haya desbordamiento), es decir, $N2 + M2 < 2^{n+1}$; su representación en complemento a 2 será:

$$L2=2^n - (-L) = n2 + m2 - 2^n$$

Por consiguiente, para restar dos números basta sumar al minuendo el complemento a 2 del sustraendo e ignorar el posible acarreo de los bits de signo. Ejemplos:

* 25 - 7:

![](Math_07.svg)

* 14 - 30:

![](Math_08.svg)

* -10 - 18:

![](Math_09.svg)

### Detección de desbordamiento

En todos los ejemplos anteriorees hemos supuesto que tanto los operandos como el resultado estaban dentro del margen de números representables, que en el formato de los ejemplos es $-32 ≤ N ≤ 31$ (con complemento a 2). Si no es así, las representaciones son erróneas.

Por ejemplo:

* 15 + 20:

![](Math_10.svg)

* -13 - 27

![](Math_11.svg)

Se observará que este fenómeno, conocido como **desbordamiento**, sólo se produce cuando los dos operandos son del mismo signo (se supone, por supuesto, que éstos están dentro del margen representable). Y su detección es muy fácil: cuando lo hay, el resultado es de signo distinto al de los operandos. Una condición equivalente (y más fácil de comprobar en los circuitos, aunque su enunciado sea más largo) es que el acarreo de la suma de los bits de pesos inmediatamente inferior al de signo es diferente al acarreo de los bits de signo (el que se descarta).

La UAL suele disponer de circuitos que detectan la presencia de desbordamiento y lo indican poniendo una señal o indicador (biestable V del registro de estado de la UCP, apartado 4.4), con lo que el programador, gracias a la existencia de instrucciones de bifurcación condicionadas al valor de ese indicador, puede decidir la acción a tomar. También es frecuente que la aparición de un desbordamiento sea una causa de interrupción interna (apartado 4.6).

Resumiendo y generalizando todo lo anterior, llegamos al algoritmo que se expresa en forma de seudocódigo en el programa A.1

![Programa-A.1. Algoritmo de suma y resta con complemento a 2](Programa-A_1_suma_resta_comp2.svg)


### Suma y resta con complemento a 1

Si el lector se entretiene en hacer un análisis similar al anterior descubrirá que en el caso de utilizar complemento a 1 se hace necesario un paso más: el posible acarreo de los bits de signo no se debe ignorar, sino sumar a los bits de peso 0 para que el resultado sea correcto. He aquí algunos ejemplos:

* 25 - 7:

![](Math_12.svg)

* 14 - 30:

![](Math_13.svg)

* -10 - 18:

![](Math_14.svg)

* -13 - 27:

![](Math_15.svg)

El lector puede comprobar que todos los resultados son correctos salvo el último (resultado correcto D'-40; resultado obtenido D'+23), en el que se produce desbordamiento.

Las condiciones para el desbordamiento son las mismas que antes, y el algoritmo general es el expresado en el programa A.2

![Programa A.2. Algoritmo de suma y resta con complemento a 1.](Programa-A_2_suma_resta_comp1.svg) 

Se puede observar que, efectivamente, hay un paso más que en el algoritmo de complemento a 2. Invitamos al lector a construir el algoritmo de suma y resta para el caso de que los números se representen en signo y magnitud; el resultado es un algoritmo algo más largo que los dos anteriores.

### Multiplicación

Si bien es posible diseñar circuitos que realicen directamente, y en paralelo, la multiplicación y la división (del mismo modo que otros hacen la suma), por razones de economía los operadores de multiplicación y división suelen actuar a base de pasos elementales de sumas o restas, con algoritmos similares a los que utilizamos manualmente.

Consideremos primero el caso de la multiplicación de números positivos. Por ejemplo, la operación 6 x 5 = 30, suponiendo que los operandos se representan en binario con cuatro bits, la realizaríamos así con "papel y lápiz":

```
   0110
  x0101
  -----
   0110
  0000
 0110
0000
-------
0011110
```

Como los operandos de suma no permiten sumar más que dos operandos, habrá que proceder paso a paso, acumulando resultados parciales. El procedimiento puede consistir en ir explorando sucesivamente los bits del multiplicador, de derecha a izquierda, y si el bit de peso $i$ vale 1, entonces sumar (multiplicando x $2^i$) al resultado parcial anterior. Obsérvese que para multiplicar un número binario por $2^i$ basta desplazarlo $i$ posiciones hacia la izquierda. Esto es equivalente a que cada vez que se obtenga un resultado parcial se desplace este resultado a la derecha y se le sume el multiplicando si el siguiente bit del multiplicador es 1. Veamos cómo se ejecutaría con este procedimiento el ejemplo anterior. En cada paso indicamos, subrayándolo, el bit del multiplicador que está siendo analizado:

![](Tabla-01.svg)

Si cada operando está representado con los $n$ bits el resultado se obtiene con $2n$ bits.

También puede procederse al revés: mirar los bits del multiplicador de izquierda a derecha, y desplazar los resultados parciales a la izquierda.

Para los números negativos, una primera solución consiste en pasarlos a positivos, realizar el producto, y, en caso necesario, pasar el resultado a negativo. Pero también se puede modificar el algoritmo anterior de "suma-desplazamiento" para que funcione con números negativos. Vamos a considerar únicamente el caso de que el convenio para la representación sea el de complemento a 2.

Si el multiplicador es negativo podemos seguir el mismo algoritmo, considerando al bit de signo igual que a los demás, pero el resultado final debe corregirse restándole el multiplicando (es decir, sumándole su complemento) de los bits más significativos. Por ejemplo, para el producto $6 × (-5) = -30$ (en binario y con complemento a 2, $0110 × 1011 = 11100010$) las operaciones son:

![](Tabla-02.svg)

La justificación de esa corrección es la siguiente: Llamemos M al multiplicando y -N al multiplicador. Sabemos que si N2 es la representación en complemento a 2, con $n$ bits, de -N entonces $N + N2 = 2^n$. La aplicación del algoritmo nos da $M × N2 = M×(2^n-N) = -M×N + 2^n × M$. Por consiguiente, hay que restar $M×2^n$ (M desplazado $n$ bits a la izquierda) para obtener $-M × N$.

Si el multiplicando es negativo, el bit de signo tiene que ir propagándose hacia la derecha en los sucesivos desplazamientos, pero el "1" del bit de signo debe seguir siempre puesto[^4]. Por ejemplo, para la operación $(-6)×5=-30$ (1010×0101 = 11100010) las operaciones son las siguientes:

![](Tabla-03.svg)

La justificación es que así como para extender la longitud de un número positivo basta con escribir ceros a la izquierda, para extender la de un número negativo representado en complemento a 2 hay que escribir unos a la izquierda. Por ejemplo, si -6 con cuatro bits se representa por 1010, con cinco bits se representa por 11010. La multiplicación del ejemplo anterior con "papel y lápiz" se haría así:

```
    1010
   x0101
   -----
 1111010
   0000
 11010
 0000
 -------
11100010
```

El programa A.3 (página siguiente) presenta el algoritmo general de multiplicación con convenio de complemento a 2.

![Programa A.3. Multiplicación con complemento a 2](Programa-A_3_multiplicacion_comp2.svg)

### Algoritmo de Booth

El algoritmo anterior tiene el inconveniente de que a cada paso por el bucle hay que actuar de distinta forma según que el multiplicando sea positivo o negativo. Cabe pensar que, puesto que el bit de signo de los números positivos es "0", podría hacerse el desplazamiento propagando siempre el bit de signo. Compruébese que no es así desarrollando el ejemplo "7x5" con cuatro bits.

El algoritmo de Booth trata de igual modo a los números positivos y a los negativos, y, además, permite acelerar la ejecución en el caso de que haya grupos de "unos" seguidos. Su principio puede ilustrarse con un ejemplo:

Supongamos que el multiplicador es $N=011110$. En lugar de hacer cuatro sumas, podemos llegar al mismo resultado con una suma y una resta. En efecto, 011110 = 100000 - 000010, y en este caso, $M × N = M × 2^5 - M × 2^2$. Se ve así que el procedimiento puede consistir en ir explorando el multiplicador de derecha a izquierda, y cuando hay un cambio de 0 a 1 restar, y cuando el cambio sea de 1 a 0 sumar. Puede comprobarse que funciona igualmente en caso de que el multiplicando y/o el multiplicador sean negativos, y el algoritmo, en definitiva, es el del programa A.4

![](Programa-A_4_Algoritmo_Booth.svg)  

Como es fácil comprobar, el tiempo de ejecución de este algoritmo depende de cómo estén distribuidos los bits del multiplicador: si hay muchos grupos de "unos" seguidos entonces se ahorra mucho tiempo con relación al primero, pero en el caso peor ("ceros y "unos" alternándose) es más lento. Hay otros algoritmos que aceleran aún más la multiplicación.

### División

Tampoco vamos a detallar los algoritmos de división. Veamos solamente cómo puede especificarse un algoritmo basado en la división con "papel y lápiz" de números binarios positivos. Por ejemplo, para dividir D'103 entre D'5, expresándolos en binario, procedemos así:

```
  (Dividendo)      (Divisor)
  1 1 0 0 1 1 1  │ 1 0 1
- 1 0 1          ├───────────
───────          │ 1 0 1 0 0 (cociente)
  0 0 1 0
    - 0 0 0
    ───────
      0 1 0 1
      - 1 0 1
      ───────
        0 0 0 1
          - 0 0 0
          ───────
            0 0 1 1
              - 0 0 0
              ───────
                0 1 1   (Resto)
```

De esta forma de proceder puede deducirse el algoritmo del programa A.5, en el que suponemos que el dividendo puede ocupar dos palabras de n bits, P1 y P2; tras la ejecución, se obtiene el cociente en P2 y el resto en P1

![Programa A.5. División de números binarios positivos
](Programa-A_5_División_nos_binarios_pos.svg)

## A.5 Aritmética binaria con punto flotante

Las operaciones aritméticas con operandos representados en punto flotante son conceptualmente sencillas, si bien su realización conduce a circuitos o a algoritmos relativamente complicados. Veamos, a grandes rasgos, las fases a realizar para la ejecución de las cuatro operaciones básicas:

### Sumas y restas

1. Si los exponentes son diferentes, entonces modificar la representación cuyo excponente es menor desplazando su mantisa a la derecha en un número de bits igual a la diferencia de exponentes (esto si la base es 2; si fuera 16 el número de desplazamientos de multiplicaría por 4).
2. Sumar o restar las mantisas. En principio, ésta es la mantisa del resultado, siendo el exponente el mayor de los exponentes originales.
3. Si en la operación anterior hubo desbordamiento en la suma de mantisas, desplazar a la derecha el resultado, incrementando el exponente (aquí puede producirse desbordamiento, si el exponente era el máximo representable).
4. Si como consecuencia de la fase 2 la mantisa no está normalizada (es decir, el primer dígito de la mantisa escrita en base $b$ es cero, o igual al bit de signo en el caso de representación en complemento), normalizar mediante desplazamientos a la izquierda y decrementos del exponente. Si $b$ no es potencia de 2 esta operación es más complicada.

### Multiplicación y división

1. En caso de multiplicación, sumar los exponentes (si la representación es en exceso, a la suma hay que restarle el exceso, $2^{e-1}$). En caso de división, restar los exponentes (sumando $2^{e-1}$ si la representación es en exceso). Si la normalización es fraccionaria, en esta fase puede detectarse el desbordamiento.
2. Mutiplicar o dividir las mantisas.
3. Normalizar el resultado.

## A.6 Aritmética decimal con BCD

Sólo comentaremos la adición y la sustracción. En cuanto a la multiplicación y división, baste decir que existen algoritmos basados, como los binarios, en sumas y restas y desplazamientos, con muchas variantes para acelerar la ejecución.

### Suma

El operador básico para trabajar con números representados en BCD es el sumador decimal, que, a partir de dos codificaciones en BCD, produce el resultado y un posible acarreo para la siguiente suma. Su diseño (entendiendo "diseño" en un sentido amplio: puede diseñarse un circuito sumador en BCD, o un algoritmo que realice la suma utilizando un sumador binario) depende del código elegido. Así, con BCD natural se suman directamente en binario las dos codificaciones, pero si el resultado es mayor que 1001 entonces hay que corregirlo sumándole 0110. Veamos algunos ejemplos:

* *Ejemplo 1*:

![](Math_16.svg)

* *Ejemplo 2*:

![](Math_17.svg)

* *Ejemplo 3*:

![](Math_18.svg)

a) 5+6:

![](Math_19.svg)

(Primer dígito: 0001; acarreo: 1)

b) 1+8+acarreo:

![](Math_20.svg)

(Segundo dígito: 0000; acarreo: 1)
Resultado: 100000001
Equivalentemente, puede hacerse primero la suma binaria completa y luego un **ajuste decimal** de cuatro en cuatro bits:

![](Math_21.svg)

* *Ejemplo 4*:

![](Math_22.svg)

Es frecuente que la UAL no tenga cableadas las funciones aritméticas en BCD, pero sí la función que permite hacer el ajuste decimal (instrucción "ADJ") de Algorítmez, tabla 6.3 y apartado 13.3), y la suma en BCD se hace con la instrucción de suma en punto fijo seguida de la instrucción de ajuste. Ello implica la existencia de indicadores de acarreo cada cuatro bits. Normalmente sólo hay uno, "H", para el acarreo de los cuatro bits menos significativos. La suma se hace entonces de ocho en ocho bits con una instrucción ADDC.B (sumar bytes con el acarreo anterior), que pone los indicadores "H" y "C", seguida de la instrucción ADJ que actúa de la siguiente manera:

1. Si H=1 entonces la suma de los cuatro bits menos significativos es mayor que D'15; la corrige sumándole 0110.
2. Si la suma de los cuatro bits menos significativos está comprendida entre D'10 y D'15 la corrige también sumándole 0110; pero además debería haber habido un acarreo (que el sumador binario no ha detectado), por lo que pone H=1 y suma 1 al resultado de la suma de los cuatro bits más significativos.
3. Si C=1 (acarreo en la suma de los ocho bits) corrige la suma de los cuatro bits más significativos, sumándole 0110.
4. Si la suma de esos cuatro bits más significativos está comprendida entre D'10 y D'15 la corrige igualmente, sumándole 0110 y pone C=1.

De este modo, la suma de un número arbitrario de dígitos BCD se hace de ocho en ocho, propagando el acarreo (indicador C), con la instrucción ADDC.B seguida de ADJ. En Algorítmez no existe la instrucción ADDC.B, pero sí ADDC (que suma dieciséis bits). Por esto, en lugar de H se supone la existencia de los indicadores H3, H7 Y H11 (acarreos de las sumas de los bits de pesos 0 a 3, de los bits de pesos 4 a 7 y de los bits de pesos 8 a 11), y lo que hace ADJ es una generalización de lo explicado más arriba: actúa sucesivamente sobre cada uno de los cuatro grupos de cuatro bits, de menor a mayor peso, corrigiendo los resultados y propagando los acarreos.

### Resta

La sustracción utilizzando complemento a 9 o complemento a 10 es similar a la sustracción de números binarios utilizando complemento a 1 o complemento a 2, respectivamente. Veamos algunos ejemplos con el convenio de complemento a 2, respectivamente. Veamos algunos ejemplos con el convenio de complemento a 9, y con los bits más significativos representando al signo: 0000 para positivo y 1001 para negativo (recuérdense los convenios para representar en complemento, explicados en el apartado 4.2):

* *Ejemplo 1*:

![](Math_23.svg)

a)

![](Math_24.svg)

Primer dígito (provisional): 0000; acarreo: 1

b) 

![](Math_25.svg)

Segundo dígito: 0111; acarreo: 1

c) Suma de los bits de signo con el acarreo:

![](Math_26.svg)

Signo: 0000; acarreo: 1

d) corrección del primer dígito:

![](Math_27.svg)

Resultado final: 000001110001


* *Ejemplo 2*:

![](Math_28.svg)

a)

![](Math_29.svg)

Primer dígito (provisional): 1000; acarreo: 0

b) 

![](Math_30.svg)

Segundo dígito: 0010; acarreo: 0

c) Suma de bits de signo:

![](Math_31.svg)

Signo: 1001; acarreo: 0
Resultado final: 100100101000

Con complemento a 10 se opera de la misma manera, pero ignorando el posible acarreo de los bits de signo (como en el caso de complemento a 2 con números binarios).

Las operaciones de corrección varían según el código BCD que se utilice. En estos ejemplos hemos seguido el BCD natural, en el que la suma binaria de los códigos se corrige sumando 0110 al resultado si éste es mayor que 1001. Igual se procede con el de Aiken, sólo que la corrección de sumar 0110 se hace siempre que el resultado es mayor que 0100. Con el código "exceso de 3" la corrección depende del acarreo de la suma de los cuatro bits: si lo hay, se debe sumar 0011, y si no, restar 0011 (sumar 1100 o 1101).

Dejamos como ejercicio al lector la comprobación de que la resta con BCD natural puede también hacerse mediante una resta binaria y una instrucción de ajuste del resultado.

## A.7 Observaciones terminológicas

Hemos utilizado la palabra "codificación" en el sentido amplio que se le da en la teoría de la información. Hay que advertir que en informática es muy frecuente interpretarla en un sentido restringido, para designar el proceso de escribir programas en un determinado lenguaje de máquina o ensamblador (y, a veces, también en un lenguaje de alto nivel). Así, suele decirse "código objeto", o, simplemente, "código", refiriéndose a la codificación en lenguaje de máquina de un determinado algoritmo.

Las siglas "ASCII" y "BCD" provienen, respectivamente, de "American Standard Code for Information Interchange" (norma americana de codificación para el intercambio de información) y "Binary Coded Decimal" (decimal codificado en binario).

La manera de indicar que un número es hexadecimal ("H'..." según las normas IEEE) es muy variable. Por ejemplo, "H'4A" se representa como "0x4A" en el lenguaje C, como "$4A" en Turbo Pascal, como "4AH" en Módula-2, y como "4Ah" en el ensamblador de Microsoft para los microprocesadores 80x86.

## A.8 Notas históricas

El sistema de numeración decimal con posiciones significativas, acompañado de la idea de un símbolo para el cero, tiene una larga historia[^5]. Utilizado por los babilonios y los hindúes hace miles de años, se introdujo en occidente por mediación de los árabes españoles. Otras civilizaciones también inventaron sistemas posicionales: los mayas tenían veinte símbolos y los sumerios sesenta (utilizaban bases veinte y sesenta, respectivamente). La sustracción por adición del complemento tiene igualmente un antecedente milenario: es el método seguido para restar con los ábacos. Pueden encontrarse muchos más datos sobre éstos y otros asuntos relativos a los orígenes remotos de la informática en Corge (1975).

La introducción del sistema de numeración binario se atribuye generalmente a Leibniz, aunque algunos antropólogos lo han encontrado en tribus de Australia, Africa y Nueva Guinea. En cualquier caso, su aplicación al cálculo mecánico fue estudiada por los franceses Valtat (1936) y Couffignas del alemán Zuse (apartado 1.7), en 1939 (Zuse, 1962). Estas máquinas utilizaban la representación en punto flotante, pero el primero en introducir tal representación para el cálculo automático (aunque en decimal) fue torres Quevedo (1914). Curiosamente, von Neumann, que abogab a por el sistema binario para las aplicaciones de cálculo científico en contra de la "tradicción" de las máquinas de las máquinas calculadoras diseñadas en Norteamérica de trabajar en decimal, no era partidario del punto flotante.  (Evidentemente, su longitud de palabra de cuarenta bits le bastaba para representar en punto fijo las magnitudes que necesitaba tratar).

## A.9 Orientaciones bibliográficas

Un estudio completo de la teoría de la codificación puede encontrarse en el libro de Hamming (1980). Al lector interesado en un resumen práctico puede resultarle más interesante un libro sobre comunicaciones entre ordenadores, como el de Tanenbaum (1988).

Sobre algoritmos para operaciones aritméticas las referencias clásicas son los libros de Knuth (1968, 1969), y, más recientes, los de Scott (1985) y Swartzlander (1990). Lamagna (1982) describe algoritmos para operaciones más complejas (cálculo de potencias, evaluación de polinomios y multiplicación de polinomios y de matrices). Presentaciones resumidas y con consideraciones sobre las tecnologías de implementación hardware pueden encontrarse en Golberg (1990) y en el Capítulo 4 de Hennesy y Patterson (1994).

El sistema de numeración posicional es el habitual para el diseño de las UAL o de los algoritmos. Pero también se ha estudiado la posible aplicación de otros sistemas, como el de residuos, que tiene potencialidades para conseguir ejecuciones más rápidas (Taylor, 1984).

En D'Cruz *et al.* (1989) puede encontrarse un resumen de los trabajos para la normalización de extensiones del código ASCII a ocho o más bits.


[^1]: Aunque esta afirmación es general, en adelante nos limitamos a alfabetos con un número reducido de símbolos simples. Dicho de otro modo, no consideraremos la "información multimedia".

[^2]: Hay otras soluciones, pensadas para problemas de transmisión en los que los símbolos del alfabeto no se  presentan con una distribución de probabilidad univorme e interesa codificar los mensajes con el menor número posible de bits; en estos casos, conviene emplear menos bits para codificar los símbolos más probables: son *códigos con longitud variable*.

[^3]: En realidad, no hace falta sumar: basta con la operación "OR exclusivo" (apartado B.2).

[^4]: De aquí el interés de la instrucción SHRA (desplazamiento aritmético a la derecha, figura 4.7).

[^5]: Suele decirse que la elección de diez como base de numeración se explica por el hecho de que el hombre tiene diez dedos en sus manos. Sin embargo, esto no nos conduciría a elegir la base diez, sino la once.