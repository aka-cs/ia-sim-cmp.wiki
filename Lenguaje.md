# Un recorrido por el lenguaje Kool Transpiled

KT es un lenguaje de programación orientado a objetos y de tipado seguro, el lenguaje permite a los desarrolladores programar soluciones a diversos problemas. Específicamente nuestro lenguaje posee elementos que facilitan el trabajo con las simulaciones para las cuales este proyecto fue concebido. La ejecución de un programa escrito en KT se hace en el lenguaje python, pues el compilador transforma el código KT en código python.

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

El lenguaje posee inferencia de tipo en la creación de variables, siempre que sea posible extraer dicha información de la expresión que se asigna. Todos los tipos en el lenguaje son pueden ser `null`, cualquier variable tipada permite la asignación del valor `null`.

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

En esta implementación de un `Stack` de `Int` se pueden apreciar los aspectos antes mencionado. Para referirnos a los atributos de las instancias en el lenguaje KT utilizamos la palabra clave `attr` en el momento de su creación, siempre especificando el tipo.

# Clases y objetos

Las clases son los tipos más fundamentales de KT. Una clase es una estructura de datos que combina estados (campos) y acciones (métodos) en una sola unidad. Una clase proporciona una definición para las instancias de la clase, también conocidas como objetos. Las clases admiten la herencia y el polimorfismo, mecanismos mediante los cuales las clases derivadas pueden ampliar y especializar las clases base.

Las nuevas clases se crean utilizando declaraciones de clase. Una declaración de clase comienza con un encabezado. El encabezado especifica:

* El nombre de la clase
* La clase base (cuando hereda de una clase base)

El siguiente código muestra una declaración de una clase simple llamada `Point`:

```kt
class Point {
    fun init(x: Int, y: Int): Void {
        attr X: Int = x;
        attr Y: Int = y;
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
        attr Z: Int = z;
    }
}
```
Una clase hereda los miembros de su clase base. La herencia significa que una clase contiene implícitamente todos los miembros de su clase base. Una clase derivada puede agregar nuevos miembros a los miembros que hereda, pero no puede eliminar la definición de un miembro heredado. En el ejemplo anterior, `Point3D` hereda los miembros `X` e `Y` de `Point`, y cada instancia de `Point3D` contiene tres propiedades, `X`, `Y` y `Z`.

Otra manera de declarar una clase es a partir de una clase base. Utilizando directamente el nombre de la clase base, seguido de `::` y luego el nombre de la nueva clase.

```kt
Point::Point3D {
    fun init(x: Int, y:Int, z: Int): Void {
        super.init(x, y);
        attr Z: Int = z;
    }
}
```

Existe una conversión implícita de un tipo de clase a cualquiera de sus tipos de clase base. Una variable de un tipo de clase puede hacer referencia a una instancia de esa clase o una instancia de cualquier clase derivada. Por ejemplo, dadas las declaraciones de clase anteriores, una variable de tipo `Point` puede hacer referencia a `Point` o `Point3D`:

```kt
var: Point a = Point(10, 20);
var: Point b = Point3D(10, 20, 30);
```

# Bloques de construcción del programa

Los tipos descritos en la sección anterior se crean utilizando estos componentes básicos: miembros, expresiones e instrucciones.

## Members

Los miembros de una clase son miembros de instancia. 

La siguiente lista proporciona una descripción general de los tipos de miembros que puede contener una clase:

* Métodos
* Campos
* Constructores

## Campos

Un campo es una variable que está asociada con una instancia de una clase. Cada instancia de una clase contiene una copia separada de todos los campos de instancia de esa clase.

En el siguiente ejemplo, cada instancia de la clase `Color` tiene una copia separada de los campos de instancia `R`, `G` y `B`.

```kt
class Color {
    fun init(r: Int, g: Int, b: Int): Void {
        attr r: Int = r;
        attr g: Int = g;
        attr b: Int = b;
    }
}
```

## Métodos

Un método es un miembro que implementa un cálculo o una acción que puede realizar un objeto. Se accede a los métodos a través de instancias de la clase.

Los métodos pueden tener una lista de parámetros, que representan valores o referencias de variables pasadas al método. Los métodos tienen un tipo de devolución, que especifica el tipo de valor calculado y devuelto por el método. El tipo de devolución de un método es `Void` si devuelve solamente `null` o no devuelve ningún valor.

El nombre de un método debe ser único en la clase en la que se declara el método.

En el siguiente ejemplo se muestra una clase `Time` cuyas instancias poseen un campo `current_time` y un método `skip` que recibe un `Int` y modifica el campo `current_time` de la instancia sumándole ese valor.

```kt
class Time {
    fun init(initial_time: Int): Void {
        attr current_time: Int = initial_time;
    }

    fun skip(seconds: Int): Void {
        this.current_time = this.current_time + seconds;
    }
}
```

A continuación se muestra un ejemplo de invocación de métodos a partir de una instancia.

```kt
var t = Time(0);
t.current_time; // 0
t.skip(2);
t.current_time; // 2
```

### Parámetros

Los parámetros se utilizan para pasar valores a métodos. Un parámetro corresponde a una variable local que obtiene su valor inicial del argumento que se pasó para el parámetro. Las modificaciones a la variable que representan a un parámetro no afectan el argumento que se pasó para el parámetro.

### Cuerpo del método y variables locales

El cuerpo de un método especifica las instrucciones que se ejecutarán cuando se invoque el método.

El cuerpo de un método puede declarar variables que son específicas de la invocación del método. Estas variables se denominan variables locales. Una declaración de variable local especifica un nombre de variable, un nombre de tipo opcional y un valor inicial. El siguiente ejemplo declara una variable local i con un valor inicial de cero y una variable `j` en cada iteración del ciclo con valor `i * i`.

```kt
fun WriteSquares(): Void {
    var i = 0;
    while (i < 10)
    {
        var j = i * i;
        print(i + " x " + i + " = " + j);
        i = i + 1;
    }
}
```

KT requiere que se asigne una variable local en el momento de su creación.

Un método puede usar declaraciones de retorno para devolver el control a el método donde fue invocado. En un método que devuelve `Void`, las declaraciones de devolución no deben especificar una expresión y en caso de hacerlo esta debe ser `null`, el método puede omitir la declaración de retorno. En un método que devuelve valores no nulos, las declaraciones de devolución deben incluir una expresión que calcule el valor devuelto.

### Anulación de métodos

La declaración de un método en una clase anula todas las declaraciones de ese método en las clases base. Sin embargo la signatura del método tendrá restricciones, tendrá que tener los mismos argumentos, abiertos a contravarianza sobre su tipo, y el tipo de retorno del nuevo método podrá ser el mismo o uno más específico que el método anulado.

```kt
class Point {
    fun init(x: Int, y: Int): Void {
        attr X: Int = x;
        attr Y: Int = y;
    }
}

Point::Point3D {
    fun init(x: Int, y:Int, z: Int): Void {
        super.init(x, y);
        attr Z: Int = z;
    }
}

class PointFactory {
    fun new_point(point: Point3D): Point { return Point(point.X, point.Y); }
}

class Point3DFactory: PointFactory {
    fun new_point(point: Point): Point3D { return Point3D(point.X, point.Y, 0); }
}
```

### Constructores

Un constructor se declara como un método con tipo de retorno `Void` y con el nombre especial `init`. Si no se proporciona un constructor de instancias para una clase, se proporciona automáticamente uno vacío sin parámetros. Si la clase hereda de una clase base y declara un constructor deberá hacer un llamado al constructor de la clase base en su primer enunciado, si no se declara constructor, se utlizará directamente el constructor de la clase padre.

## Declaraciones y enunciados

Las acciones de un programa se expresan mediante sentencias. KT admite varios tipos diferentes de declaraciones, algunas de las cuales se definen en términos de declaraciones incrustadas.

* Un bloque permite que se escriban varias declaraciones en contextos en los que se permite una sola declaración. Un bloque consta de una lista de sentencias escritas entre los delimitadores `{` y `}`.
* Las sentencias de declaración se utilizan para declarar variables locales.
* Las sentencias de expresión se utilizan para evaluar expresiones. Las expresiones que se pueden usar como declaraciones incluyen invocaciones de métodos, asignaciones de objetos, asignaciones usando `=` y los operadores de asignación compuesta y operaciones aritméticas.
* Las declaraciones de selección se utilizan para seleccionar una de varias declaraciones posibles para su ejecución en función del valor de alguna expresión. Este grupo contiene las sentencias `if` y `switch`.
* Las declaraciones de iteración se utilizan para ejecutar repetidamente una declaración incrustada. Este grupo contiene las sentencias `while` y `for`.
* Las declaraciones de salto se utilizan para transferir el control. Este grupo contiene las sentencias `break`, `continue` y `return`.

A continuación se enumeran los tipos de sentencias que se pueden utilizar:

* Declaración de variables locales.
* Declaración de expresión.
* Declaración `if-else`.
* Declaración `switch`.
* Declaración `while`.
* Declaración `for`.
* Declaración `break`.
* Declaración `continue`.
* Declaración `return`.

### Declaración `if-else`

En KT las sentencias condicionales comienzan con la palabra clave `if` seguido de una expresión entre paréntesis, que debe evaluar a una instancia del tipo `Boolean`, seguido de un bloque de código a ejecutar si la condición evalua `true`. La palabra clave `else` puede colocarse al continuación de este bloque, seguida de un bloque de código, que se ejecutará en caso de que la condición evalúe `false`.

```kt
var a: Int = 4;
var b: Int = 5;
if (a > b) {
    print(a + " is greater than " + b);
} else {
    print(b + " is greater or equal than " + a);
}
```

### Declaración `switch`.

KT posee la declaración `switch` para tratar de forma segura a una instancia asociada a un tipo como una instancia de un tipo más específico. La declaración comienza con la palabra clave `switch` seguida de el nombre de una variable y `:`, y luego una serie de declaraciones `case`, cada declaración comienza con la palabra clave `case` seguida de la clase como la que se intentará tratar a la variable y un bloque de código que se ejecutará en caso de que el objeto sea una instancia de esta clase, o de una subclase de esta clase. Solo se ejecutará el primer bloque de código cuya condición evalúe `true`, además se podrá establecer un bloque por defecto, que debe empezar con la palabra clave `default`, seguida de este bloque que se desea ejecutar.

En el ambiente del bloque de código, el objeto será tratado como una instancia de la clase especificada, y se podrá acceder a sus atributos de manera segura. Solo pueden especificarse clases que sean subclases de la clase con la que la variable estaba siendo tratada.

```kt
var point: Point = Point3D(1, 2, 3);
switch point:
    case Point3D {
        print("It's a 3D point, it's Z value is " + point.Z);
    }
    default {
        print("It's just a Point.");
    }
```

### Declaración `while`

Posee la misma sintaxis que la declaración `if`, excepto que la palabra clave para comenzar esta declaración es `while` y no posee una declaración `else`. Esta declaración evalúa la condición, y si evalúa a `true`, ejecuta el bloque de código, luego repite este proceso hasta que la condición evalúe `false`.

```kt
fun countdown(n: Int): Void {
    while (n > 0) {
        print(n - 1);
        n = n - 1;
    }
}
```

### Declaración `for`.

KT posee una declaración `for` para iterar listas y las llaves de los diccionarios. La sintaxis de esta estructura comienza por la palabra clave `for`, seguida entre paréntesis de la palabra clave `var`, un nombre de variable, el caracter `:` y la lista o diccionario a iterar, luego de los paréntesis se encuentra el bloque de código que se ejecutará en ciclo. En este bloque de código, existirá la variable declarada entre paréntisis, su tipo será inferido de la colección, y en cada iteración tomará el próximo valor de la colección hasta recorrerlos todos.

```kt
fun squares(list: List<Int>): List<Int> {
    var new_list: List<Int> = [];
    for (var elem: list) {
        new_list.append(elem * elem);
    }
    return new_list;
}
```

### Declaración `break`.
La declaración `break` solo puede utilizarse en un bloque de código de un ciclo `while` o `for`. Esta declaración se utiliza para terminar la ejecución de dicho ciclo.

```kt
fun first_k_numbers(list: List<Int>, k: Int): List<Int> {
    var new_list: List<Int> = [];
    for (var elem: list) {
        if (k == 0) {
            break;
        }
        new_list.append(elem);
        k = k - 1;
    }
    return new_list;
}
```
### Declaración `continue`.
La declaración `continue` solo puede utilizarse en un bloque de código de un ciclo `while` o `for`. Esta declaración se utiliza para terminar la ejecución de la iteración actual de dicho ciclo.

A continuación se muestra un ejemplo, donde se toman de una lista de enteros solamente los números pares.

```kt
fun even_numbers(list: List<Int>): List<Int> {
    var new_list: List<Int> = [];
    for (var elem: list) {
        if (elem % 2 != 0) {
            continue;
        }
        new_list.append(elem);
    }
    return new_list;
}
```
### Declaración `return`.

La declaración `return` solo puede utilizarse en un bloque de código de un método. Se utiliza para finalizar la ejecución del método y devolver la expresión que se encuentra a la drecha de la palabra clave `return`, en caso de no estar acompañado de una expresión devuelve `null`.