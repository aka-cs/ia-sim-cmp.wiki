# Un recorrido por el lenguaje Kool Transpiled

KT es un lenguaje de programación orientado a objetos y de tipado seguro, el lenguaje permite a los desarrolladores programar soluciones a diversos problemas. Específicamente nuestro lenguaje posee elementos que facilitan el trabajo con las simulaciones para las cuales este proyecto fue concebido (introducir link a la página de la simulación). La ejecución de un programa escrito en KT se hace en el lenguaje python, pues el compilador transforma el código KT en código python.

## Hola Mundo

```kt
fun main(): Void {
    print("Hola Mundo");
}
```

El programa "Hola Mundo" comienza con la declaración de una función cuyo nombre debe ser `main` y y el tipo de retorno debe ser `Void`. Esta función es el punto de partida de la ejecución del programa. La función `print` recibe una instancia de la clase `String` e imprime en consola el texto seguido de un salto de línea. Todas las instrucciones deben terminar con un punto y coma.

## Tipos y variables

Un tipo define la estructura y el comportamiento de cualquier dato en KT. La declaración de un tipo puede incluir sus miembros, el tipo base y las operaciones permitidas para ese tipo. Una variable es una etiqueta que hace referencia a una instancia de un tipo específico.

Hay dos grupos de tipos en KT: tipos de valor y tipos de referencia. Las variables de tipos de valor contienen directamente sus datos. Las variables de tipos de referencia almacenan referencias a sus datos, siendo estos últimos conocidos como objetos. Con los tipos de referencia, es posible que dos variables hagan referencia al mismo objeto y que las operaciones en una variable afecten al objeto al que hace referencia la otra variable. Con los tipos de valor, cada variable tiene su propia copia de los datos y no es posible que las operaciones en una afecten a la otra. Solo los tipos `Int`, `Float` y `Boolean` son tratados por valor. El resto de los tipos son tratados siempre por refrencia.

Un identificador es un nombre de variable. Un identificador es una secuencia de caracteres ascii sin espacios en blanco. Existen palabras reservadas en el lenguaje que no pueden ser utilizadas como identificadores.

Los desarrolladores de KT pueden crear nuevos tipos llamados clases (`class`). Estos son tratados siempre por referencia. Un tipo de `class` define una estructura de datos que contiene miembros de datos (campos) y miembros de funciones (métodos, propiedades y otros). Los tipos de clase admiten la herencia única y el polimorfismo, mecanismos mediante los cuales las clases derivadas pueden ampliar y especializar las clases base.

KT admite listas unidimensionales de cualquier tipo. A diferencia de los tipos enumerados anteriormente, las listas poseen genericidad. Por ejemplo, `List<Int>` es una lista unidimensional de `Int` y `List<List<Int>>` es una lista unidimensional de listas unidimensionales de `Int`.

KT admite diccionarios con llave y valor genéricos. La llave solo puede ser un tipo entre `Int`, `Float` y `String`, mientras el valor puede ser cualquier tipo válido en nuestro lenguaje. El tipado se puede establecer como `Dict<Int, List<String>>` para hablar de un diccionario de llaves enteras y con listas de cadenas como valor.

El lenguaje posee inferencia de tipo en la creación de variables y propiedades, siempre que sea posible extraer dicha información de la expresión que se asigna. Todos los tipos en el lenguaje son pueden ser `null`, cualquier variable tipada permite la asignación del valor `null`.

El sistema de tipos está unificado de modo que un valor de cualquier tipo puede tratarse como un `Object`. Cada tipo en KT se deriva directa o indirectamente del tipo de clase de `Object`, y `Object` es la última clase base de todos los tipos.

## Estructura del programa

Los conceptos principales de organización son las clases y las funciones. El ambiente global puede contener definiciones de clases y funciones, a la vez las clases pueden contener métodos que podrán ser llamados a partir de las instancias de estos tipos.

```kt
class IntStackNode {
    fun init(value: Int): Void {
        attr value: Int = value;
        attr prev: IntStackNode = null;
    }
}

class IntStack {
    fun init(): Void {
        attr top: IntStackNode = null;
    }

    fun pop(): Int {
        if (this.top == null) {
            return null;
        }
        var top = this.top;
        this.top = top.prev;
        return top.value;
    }

    fun push(value: Int): Void {
        var top = IntStackNode(value);
        top.prev = this.top;
        this.top = top;
    }
}
```

En esta implementación de un `Stack` de `Int` se pueden apreciar los aspectos antes mencionado. Para referirnos a los atributos de las instancias en el lenguaje KT utilizamos la palabra clave `attr` en el momento de su creación.

# Clases y objetos

Las clases son los tipos más fundamentales de KT. Una clase es una estructura de datos que combina estados (campos) y acciones (métodos) en una sola unidad. Una clase proporciona una definición para las instancias de la clase, también conocidas como objetos. Las clases admiten la herencia y el polimorfismo, mecanismos mediante los cuales las clases derivadas pueden ampliar y especializar las clases base.

Las nuevas clases se crean utilizando declaraciones de clase. Una declaración de clase comienza con un encabezado. El encabezado especifica:

* El nombre de la clase
* La clase base (cuando hereda de una clase base)

El siguiente código muestra una declaración de una clase simple llamada `Point`:

```kt
class Point {
    fun init(x: Int, y: Int): Void {
        attr X = x;
        attr Y = y;
    }
}
```

Las instancias de clases se crean invocando a la clase, utilizando el constructor para inicializar la instancia y devuelve una referencia a la instancia. Las siguientes declaraciones crean dos objetos `Point` y almacenan referencias a esos objetos en dos variables:

```kt
var p1 = Point(0, 0);
var p2 = Point(10, 20);
```

El manejo de la memoria donde se colocan estos objetos ocurre en el lenguaje `python`.

## Clases base

Una declaración de clase puede especificar una clase base. A continuación de el nombre de la clase se escribe dos puntos y el nombre de la clase base. Omitir una especificación de clase base es lo mismo que derivar del tipo de `Object`. En el siguiente ejemplo, la clase base de `Point3D` es `Point`. Desde el primer ejemplo, la clase base de `Point` es `Object`:

```kt
class Point3D: Point {
    fun init(x: Int, y:Int, z: Int): Void {
        super.init(x, y);
        attr Z = z;
    }
}
```
Una clase hereda los miembros de su clase base. La herencia significa que una clase contiene implícitamente todos los miembros de su clase base. Una clase derivada puede agregar nuevos miembros a los miembros que hereda, pero no puede eliminar la definición de un miembro heredado. En el ejemplo anterior, `Point3D` hereda los miembros `X` e `Y` de `Point`, y cada instancia de `Point3D` contiene tres propiedades, `X`, `Y` y `Z`.

Otra manera de declarar una clase es a partir de una clase base. Utilizando directamente el nombre de la clase base, seguido de `::` y luego el nombre de la nueva clase.

```kt
Point::Point3D {
    fun init(x: Int, y:Int, z: Int): Void {
        super.init(x, y);
        attr Z = z;
    }
}
```

Existe una conversión implícita de un tipo de clase a cualquiera de sus tipos de clase base. Una variable de un tipo de clase puede hacer referencia a una instancia de esa clase o una instancia de cualquier clase derivada. Por ejemplo, dadas las declaraciones de clase anteriores, una variable de tipo `Point` puede hacer referencia a `Point` o `Point3D`:

```kt
var: Point a = Point(10, 20);
var: Point b = Point3D(10, 20, 30);
```

# Bloques de construcción del programa