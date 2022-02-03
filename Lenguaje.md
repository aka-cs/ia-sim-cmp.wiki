# Un recorrido por el lenguaje Kool Transpiled

KT es un lenguaje de programación orientado a objetos y de tipado seguro, el lenguaje permite a los desarrolladores programar soluciones a diversos problemas. Específicamente nuestro lenguaje posee elementos que facilitan el trabajo con las simulaciones para las cuales este proyecto fue concebido (introducir link a la página de la simulación). La ejecución de un programa escrito en KT se hace en el lenguaje python, pues el compilador transforma el código KT en código python.

## Hola Mundo

```kotlin
fun main(): void {
    print("Hola Mundo");
}
```

El programa "Hola Mundo" comienza con la declaración de una función cuyo nombre debe ser `main` y y el tipo de retorno debe ser `void`. Esta función es el punto de partida de la ejecución del programa. La función `print` recibe una instancia de la clase `String` e imprime en consola el texto seguido de un salto de línea. Todas las instrucciones deben terminar con un punto y coma.

## Tipos y variables

Un tipo define la estructura y el comportamiento de cualquier dato en KT. La declaración de un tipo puede incluir sus miembros, el tipo base y las operaciones permitidas para ese tipo. Una variable es una etiqueta que hace referencia a una instancia de un tipo específico.

Hay dos grupos de tipos en KT: tipos de valor y tipos de referencia. Las variables de tipos de valor contienen directamente sus datos. Las variables de tipos de referencia almacenan referencias a sus datos, siendo estos últimos conocidos como objetos. Con los tipos de referencia, es posible que dos variables hagan referencia al mismo objeto y que las operaciones en una variable afecten al objeto al que hace referencia la otra variable. Con los tipos de valor, cada variable tiene su propia copia de los datos y no es posible que las operaciones en una afecten a la otra. Solo los tipos `Int`, `Float` y `Boolean` son tratados por valor. El resto de los tipos son tratados siempre por refrencia.

Un identificador es un nombre de variable. Un identificador es una secuencia de caracteres ascii sin espacios en blanco. Existen palabras reservadas en el lenguaje que no pueden ser utilizadas como identificadores.

Los desarrolladores de KT pueden crear nuevos tipos llamados clases (`class`). Estos son tratados siempre por referencia. Un tipo de `class` define una estructura de datos que contiene miembros de datos (campos) y miembros de funciones (métodos, propiedades y otros). Los tipos de clase admiten la herencia única y el polimorfismo, mecanismos mediante los cuales las clases derivadas pueden ampliar y especializar las clases base.

KT admite listas unidimensionales de cualquier tipo. A diferencia de los tipos enumerados anteriormente, las listas poseen genericidad. Por ejemplo, `list<Int>` es una lista unidimensional de `Int` y `list<list<Int>>` es una lista unidimensional de listas unidimensionales de `Int`.

KT admite diccionarios con llave y valor genéricos. La llave solo puede ser un tipo entre `Int`, `Float` y `String`, mientras el valor puede ser cualquier tipo válido en nuestro lenguaje. El tipado se puede establecer como `dict<Int, list<String>>` para hablar de un diccionario de llaves enteras y con listas de cadenas como valor.

Los tipos básicos no son nulleables, ni las listas o diccionarios, cualquier variable tipada con alguna otra clase permite la asignación del valor `null`.

El sistema de tipos está unificado de modo que un valor de cualquier tipo puede tratarse como un `Object`. Cada tipo en KT se deriva directa o indirectamente del tipo de clase de `Object`, y `Object` es la última clase base de todos los tipos.

## Estructura del programa