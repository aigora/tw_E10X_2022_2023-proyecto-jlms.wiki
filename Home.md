### JLMS

Para este trabajo se ha empleado el archivo generación.csv que se encontraba en Moodel. Para el correcto estudio se ha convertido a un documento de texto(.txt), se han sustituido algunos espacios y se ha modificado algunos nombres de fuentes de energia para simplificarlos.
Se ha empleado también el fichero palabras posibles que nos a permitido acotar las ordenes que el usuario podía introducir



En caso de escribir 'graficas' se ejecutarán estas lineas de codigo.
(Señalar que cada vez que hagamos un input se ejecutará la función 'guardian_2' que lo contrastará pidiendonos que lo volvamos a escribir si no está dentro de la base de datos)

![wiki_1](https://github.com/aigora/tw_E10X_2022_2023-proyecto-jlms/assets/79969677/44cf8102-83b8-4f46-a7a3-17bca6030a97)

Primero aparece el bucle que terminará cuando al finalizar la función gráfica escribamos 'finalizar', cerrando el programa.Si escribimos atrás repetirá el bucle.
A continuación nos pedirá que intervalo de meses queremos estudiar asociando un número a cada extremo.
Si escribimos primero un mes mayor al otro los cambia de posición para evitar errores.
Se ejecuta la función gráfica.
Por último, nos pregunta si queremos repetir el proceso o finalizar.

## FUNCIONES PRINCIPALES

# Grafica

![Wiki_4](https://github.com/aigora/tw_E10X_2022_2023-proyecto-jlms/assets/79969677/135f24c0-6254-4fa8-ac30-7cb5ce8324f3)

A tabla se le añade un vector con los datos a dibujar y su tamaño.
Introducimos variables, entre las que destaca la matriz donde guardaremos la gráfica.
Calculamos y guardamos el valor por unidad de division mediante la función 'valor_division'.
Dibujamos las unidades.
El primer bucle guarda la altura que tiene cada barra de datos comparando sus valores con el valor de cada división.
El segundo iguala a cero los espacios sin datos para evitar errores.

![Wiki_5](https://github.com/aigora/tw_E10X_2022_2023-proyecto-jlms/assets/79969677/92c14a93-0baa-47c3-9d98-821898a22bd5)

Estos bucles son para rellenar la matriz con la gráfica.
Cuando se ha recorrido una fila complata, se pasa a la siguiente.
Las dos primeras condiciones dibujan los ejes.
La siguiente divide en nueve partes el eje 0Y.

![Wiki_6](https://github.com/aigora/tw_E10X_2022_2023-proyecto-jlms/assets/79969677/7b48428a-7614-46a2-9e96-faa1b5ffddea)

La primera condición dibuja las barras con un grosor de 4 y dejando un espacio de 3, evitando las dos primeras columnas que son el eje 0Y.
Si no se cumplen ninguna de las condiciones anteriores se rellena con un espacio.

![Wiki_7](https://github.com/aigora/tw_E10X_2022_2023-proyecto-jlms/assets/79969677/a831f384-4319-4658-9a06-1488f305245c)

En estos bucles se dibuja la gráfica
En cada fila se compara si hay una de las 9 divisiones.
-En caso afirmativo se calcula el numero de dígitos del valor del dato que entre en ese momento con la función 'digitos_numero'.
Se compara con los dígitos del valor máximo de los datos y se le añaden espacios para que se igualen sus dígitos.
A continuación se escribe el valor de esa altura en la gráfica.
-En caso negativo, se dibujan los espacios necesarios para igualar su número a los dígitos con decimales del dato más alto.
A continuación se dibuja la fila de la matriz correspondiente.
Se añade un cambio de línea y se repite el proceso.

# Valor_division

![Wiki_8](https://github.com/aigora/tw_E10X_2022_2023-proyecto-jlms/assets/79969677/96bfe059-0229-45fb-b679-78bdd231049e)

A valor_division se le añade un vector con los datos a comparar y su tamaño.
Tiene un bucle que compara los datos y va guardando el máximo.
Lo divide por el numero de divisiones de la función.
Devuelve el valor de cada división de la gráfica.

# Digitos_numero

![Wiki_9](https://github.com/aigora/tw_E10X_2022_2023-proyecto-jlms/assets/79969677/09ac3e20-6dc4-46b6-9be8-d7e44b7edf39)

A digitos_numero se le añade el número a estudiar.
EL bucle va dividiendo el número entre múltiplos de 10 finalizando cuando el cociente sea menor a 1.(Primero nos aseguramos que se ejecute una vez).
Devuelve el número de dígitos enteros del número estudiado.

# Enumerar_meses

![Wiki_14](https://github.com/aigora/tw_E10X_2022_2023-proyecto-jlms/assets/79969677/9f6ba276-7504-4c15-9631-30be7cf325af)

A enumerar_meses se le añade una cadena de caracteres.
Va comparando usando la función 'comparar_cadenas' la cadena con los meses del año devolviendo su respectivo número cuando coinciden.

# Limpia_consola

Despeja la consola para que el siguiente mensaje se vea con claridad.

# Elige_un_mes

Se emplea siempre que se quiere seleccionar un mes concreto. En función del mes que se elige la variable 'num' tomara un valor diferente.

# Datos_a_vector

Sirve para guardar variables que sean estructuras del tipo mes en punteros.


# Obtener_palabra

De una lista de palabras saca la palabra que corresponde con la posición dada por un entero.

# Mediaglo

Calcula la media de los valores para fuente de energia para todos los meses, para ello se pide que fuente se quiere estudiar(char tipo[]) y se emplea el vector vect, que es un vector de estructuras.

# Mediaparcia

Funciona igual que la anterior pero se pide al usuario el mes de inicio y final del periodo de estudio. En vez de dividir entre los 10 meses como la media global se dividirá por tantos como halla indicado el usuario.

# Crearfichero

Función que emplea un fichero nuevo. Se emplea en registrarnew.

# Registrarnew

Permite crear un nuevo fichero a través de datos introducidos por el usuario. Para ello se emplean vectores de estructura mes.

# Maximo2

Su funcionamiento es similar a la función maximo, pero esta función lee el fichero y elimina las filas que no nos interesan. El programa necesita como dato la fila que queremos estudiar. Pero como esta ya viene asociada a con la fuente de energía que representa solo necesitaremos indicar la fuente que queremos estudiar y el programa ya seleccionara la fila correspondiente.

# Minimo2 

Su funcionamiento es similar a la función minimo, pero esta función lee el fichero y elimina las filas que no nos interesan. El programa necesita como dato la fila que queremos estudiar. Pero como esta ya viene asociada a con la fuente de energía que representa solo necesitaremos indicar la fuente que queremos estudiar y el programa ya seleccionara la fila correspondiente.

# Mediaglo2

Su funcionamiento es similar a la función mediaglo, pero esta función lee el fichero y elimina las filas que no nos interesan. El programa necesita como dato la fila que queremos estudiar. Pero como esta ya viene asociada a con la fuente de energía que representa solo necesitaremos indicar la fuente que queremos estudiar y el programa ya seleccionara la fila correspondiente

# Immprime_energia

Recibe un numero entero que corresponde al numero que ocupa en una lista la fuente de energía que se quiere estudiar. Esta cifra, a su vez, corresponde con la fila siguiente a la que la fuente seleccionada corresponde en el vector de estructuras.(Esto se debe a que la lista empieza por '1' y las coordenadas de los vectores por el '0'). Recibe también una estructura de tipo energía que es en la que nos basaremos para imprimir la fuente de energía seleccionada.

La función crea un vector auxiliar(val[]) que será necesario par calcular el valor máximo, mínimo y medio, empleando las funciones maximo2, minmo2 y mediaglo2 respectivamente.

Además el programa imprimirá por pantalla los valores de energia para cada mes de la fuente de energía seleccionada


