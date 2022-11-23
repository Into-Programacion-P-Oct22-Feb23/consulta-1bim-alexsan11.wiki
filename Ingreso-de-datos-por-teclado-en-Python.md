__*¿Cómo ingresar datos por teclado en python?*__

Cuando queremos que el usuario ingrese un valor para que nuestro programa se ponga en marcha, lo hacemos mediante un __*input()*__. Para esto no es obligación definir algún tipo de variable, lo hacemos cuando sea necesario.

__*¿Qué es la función input en python?*__

La función input(), es aquella que nos permite obtener los datos de cualquier tipo que el cliente o usuario ingresan por medio del teclado. Al momento en el que el programa llega a esta parte se detiene, este esperando a que se ingrese algún dato, se reanudará al momento de presionar la tecla intro.

__*¿Como pedir datos con input?*__

Para pedir datos por teclado en [python](https://byspel.com/category/python/) solo debemos seguir con la siguiente sintaxis.
EJEMPLO:

nombre_variable= input("Mensaje en pantalla") 

Si deseamos pedir número por teclado para realizar operaciones es recomendable especificar el tipo de variable, es decir, indicar si esta es de tipo entera (int) o flotante (Float). Cabe resaltar que si no se define algún tipo de variable esta será tomada como cadena. Para eso lo podemos hacer de la siguiente manera.

Si es entero:
nombre_variable= int(input("Ingresa un entero"))
