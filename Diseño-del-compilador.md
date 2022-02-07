# Uso del compilador

Para el uso del compilador es necesario tener instalado python 3.10. El archivo principal para la ejecución del mismo es `__main__.py` localizado en el directorio `src` y recibe como argumento la dirección del archivo que se desea compilar. El resultado de esta operación se encuentra en el archivo `__main__.py` del directorio `out`, ambos se pueden ejecutar pasando el nombre del directorio que los contiene al interprete de python, como por ejemplo:

```bash
python out
```

# Arquitectura del compilador

El proceso de compilación se desarrolla en 3 fases:

1. Análisis sintáctico: comprobación del código fuente hasta su representación en un árbol de derivación. Incluye desde la definición de la gramática hasta la construcción del lexer y el parser.
2. Análisis semántico: revisión de las sentencias aceptadas en la fase anterior mediante la validación de que los predicados semánticos se cumplan.
3. Transpilación de código: después de la validación del programa fuente se genera el código python que se desea ejecutar.

Para el desarrollo del compilador se implementó un generador de parsers LR(1) que se usa en la etapa de análisis sintáctico.

## Análisis sintáctico

El análisis sintáctico se divide en 2 fases, análisis léxico y parsing.

### Análisis léxico 

En esta fase se procesa el código de izquierda a derecha y se agrupan las secuencias de caracteres en tokens. Los espacios en blanco y saltos de línea que no se asocian a un token son ignorados, igualmente en algunas circunstancias los comentarios son ignorados, en otras se transpilan a comentarios de python.

Para esto es necesario saber asociar una secuencia de caracteres con un tipo de token, de esta forma se pueden generar nuevos de tokens de este tipo. Para esto se hace uso de expresiones regulares, las cuales son analizadas por un parser de expresiones regulares que se crea mediante el generador de parsers LR(1) mencionado anteriormente.

Los tokens obtenidos almacenan el texto correspondiente y el tipo de token, pero también poseen información sobre la línea en donde se encuentran y la columna donde empiezan, de esta forma si se detectan errores durante el proceso de parsing o de análisis semántico se puede mostrar un mensaje de error donde se ve la parte del código donde se encuentra el error

Una vez terminado el análisis se devuelve una lista de tokens para que el parser se encargue de analizarlo.

### Parsing

El proceso de parsing consiste en analizar la secuencia de tokens obtenida en el proceso anterior y producir un árbol de derivación. 

El parser se implementó utilizando el generador de parsers LR(1) que permite la generación de gramáticas atributadas, luego se asocian los tokens con los terminales de la gramática y se declaran las producciones de los no terminales, los atributos correspondientes a las mismas se usan para construir los nodos del árbol deseado. Cada uno de estos nodos posee diferentes tipos, dependiendo de su función y de las estructuras que representan.

## Análisis semántico

El objetivo del análisis semántico es validar que los predicados semánticos se cumplan, para esto se analizan los nodos del árbol obtenido durante el proceso de parsing. Esto se logra mediante el empleo del patrón visitor, que permite asociar una función que se encarga de revisar un nodo dependiendo del tipo del mismo.

Antes de comenzar a revisar cada nodo, se realiza un primer recorrido buscando las declaraciones de clases, luego se analizan los miembros de las mismas, es decir los métodos y atributos, luego se revisa que la clase es consistente con las clases de las que hereda, si es que hereda de alguna. Luego se buscan las definiciones de las funciones y se analizan.

Para almacenar los resultados obtenidos se hace uso de Scope, lo cual permite almacenar en un diccionario las diferentes funciones, variables o clases en el espacio actual y que permite la jerarquía entre espacios. Por ejemplo, el Scope asociado al programa es el Scope "padre" del Scope de una función declarada en el mismo, de esta forma la función puede acceder a las definiciones que se encuentran en este. Los Scope se usan de igual manera para almacenar los tipos de las variables y asegurarse de que estas se usan debidamente.

Después de haber analizado las declaraciones de funciones y de clases, y haberles creado las instancias pertinentes de Scope se pasa a analizar el contenido de los mismos.

KT también posee clases y funciones por defecto, escritas en python, por lo que se realiza una análisis de las mismas y se convierten en entidades que se agregan al Scope global, de esta forma un programador de KT puede usar los mismos y el análisis sintáctico realizará los chequeos pertinentes.

Si al revisar todos los nodos no se encuentra ningún error se considera que el programa cumple los predicados semánticos y está listo para ser transpilado.

## Transpilación de código

Una vez realizado el análisis semántico se procede a transpilar el código al lenguaje python, para esto se hace uso una vez más del patrón visitor para llamar a la función correspondiente a cada línea del árbol. Cada una de estas funciones es responsable de generar las líneas de código transpilado correspondientes a su nodo con la indentación correspondiente para no generar errores de compilación o resultados inesperados a la hora de ejecutar el código. 

Una vez se termina este proceso se agrega el directorio `builtin` al directorio `out` con las clases y funciones que forman parte del lenguaje y se colocan los `import` pertinentes al código transpilado para que este pueda hacer uso de las funcionalidades por defecto del lenguaje, por último el código obtenido se coloca en `out` en el archivo `__main__.py`,

