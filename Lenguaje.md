# Un recorrido por el lenguaje Kool Transpiled

KT es un lenguaje de programación orientado a objetos y de tipado seguro, el lenguaje permite a los desarrolladores programar soluciones a diversos problemas. Específicamente nuestro lenguaje posee elementos que facilitan el trabajo con las simulaciones para las cuales este proyecto fue concebido (introducir link a la página de la simulación). La ejecución de un programa escrito en KT se hace en el lenguaje python, pues el compilador transforma el código KT en código python.

## Hola Mundo

```
fun main(): void {
    print("Hola Mundo");
}
```

El programa "Hola Mundo" comienza con la declaración de una función cuyo nombre debe ser `main` y y el tipo de retorno debe ser `void`. Esta función es el punto de partida de la ejecución del programa. La función `print` recibe una instancia de la clase `String` e imprime en consola el texto seguido de un salto de línea. Todas las instrucciones deben terminar con un punto y coma.

## Tipos y variables

