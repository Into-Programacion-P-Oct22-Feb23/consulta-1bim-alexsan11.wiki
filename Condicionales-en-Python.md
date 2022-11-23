 __*Condicionales-en-Python*__

* Las sentencias condicionales te permiten controlar el flujo lógico de los programas, de una manera clara y compacta.
* Son ramificaciones que modifican cómo tu código es ejecutado y permiten el manejo de la toma de decisiones.
* Este tutorial trata acerca de las bases de las sentencias if, if..else, y elif en el lenguaje de programación Python.

__*Sentencia if*__

* La palabra reservada if , da inicio al condicional if.
* La siguiente parte es la condición. Esta puede evaluar si la declaración es verdadera o falsa. En Python estas son definidas por las palabras reservadas (True or False).  
* Paréntesis (()) Los paréntesis son opcionales, no obstante, ayudan a mejorar la legibilidad del código cuando más de una condición está presente.
* Dos puntos : cuya función es separar la condición de la declaración de ejecución siguiente.
* Una nueva línea.
*Un nivel de indentación de cuatro espacios, que es una convención en Python. El nivel de indentación es asociado con la estructura de la declaración que sigue.
*Finalmente, la estructura de la sentencia. Este es el código que será ejecutado, únicamente si la sentencia a ser evaluada es verdadera. Es posible tener múltiples líneas en la estructura de código que pueden ser ejecutadas; en este caso es necesario tener cautela en cuanto a que todas las líneas tengan el mismo nivel de indentación.

 __*Sentencias if..else*__

1. "Cuando la expresión if se evalúa como True, entonces ejecuta el código que le sigue. Pero si se evalúa como False, entonces ejecuta el código que sigue después de la sentencia else ."
2. La sentencia else está escrito en una nueva línea, posterior a la última línea del código indentado, y no puede ser escrita por sí misma. Una sentencia else tiene como prerrequisito una sentencia if, siendo a la vez, parte de él.
3. El siguiente código también necesita ser indentado 4 espacios para definirlo como parte de la cláusula else.
4. El código posterior a la sentencia condicional else se ejecuta sí y solo sí la primera parte, del condicional if se evalúa como False. Si tu sentencia en la condicional if se evalúa como True, será ese bloque de código el que se ejecutará y el código que sigue a else no se ejecutará nunca.

__*Cómo funciona elif*__

En vez de decir: "Si la primera condición es verdadera, realiza esto, si no, realiza esto otro", ahora le indicamos al programa, "Si esto no es verdadero, intenta esto otro, y si todas las condiciones fallan en ser verdaderas, entonces haz esto.

elif es lo que buscamos.

__*Conclusión*__

Estos son los principios básicos de los condicionales if,if..else y elif en Python. Dependiendo del contexto, las sentencias condicionales pueden volverse más avanzados y complejos. Las sentencias condicionales pueden ser anidados dentro de otras sentencias condicionales, dependiendo de las características del problema que intentes resolver, y de la lógica detrás de su solución.
