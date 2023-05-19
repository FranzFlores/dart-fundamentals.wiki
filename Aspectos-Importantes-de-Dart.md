# Definición
Dart es un lenguaje orientado a objetos que está pensado para ser fácil de aprender y pueda ser usado en dispositivos móviles y de escritorio. Es principalmente usado en el framework de desarrollo de aplicaciones móviles Flutter.
Algunas de las características de dart son:
* Está optimizado para el UI (User Interface).
* Permite el hot reload (realizar cambios en caliente).

# Tipos de datos 
## Básicos
* **int:** Representa números enteros (positivos y negativos).
* **double:** Representa números decimales o de coma flotante.
* **num:** Es un tipo abstracto que puede representar tanto enteros como decimales.
* **bool:** Representa valores booleanos(Verdadero o Falso).
* **String:** Representa cadenas de texto.
* **dynamic:** Representa cualquier tipo de dato en tiempo de ejecución, lo que significa que él compilador no hará una verificación en tiempo de compilación, sin embargo, se recomienda su uso limitado. Por defecto es null.

## Compuestos
* **List:** Representa una colección ordenada de elementos. Se pueden tener elementos duplicados. Usa [ ]. 
* **Set:** Representa una colección no ordenada de elementos únicos. Usa { }.
* **Map:** Representa una colección de pares clave-valor (similares a objetos de JS). Usa { }.
* **Iterable:** Representa una secuencia de elementos que se pueden recorrer en orden. Se suele usar para representar colecciones de datos como listas, conjuntos o mapas. Usa ( ).

# Variables
* **Tipo estático:** Se definen usando la sintaxis de tipo explícito y el valor asignado a la variable debe ser del mismo tipo o compatible con el tipo de la variable. Se comprueban en tiempo de compilación y no se pueden cambiar en tiempo de ejecución. 
* **Tipo dinámico:** Se definen utilizando la sintaxis de tipo implícito y pueden contener cualquier tipo de datos. Los tipos de variables dinámicas se comprueban en tiempo de ejecución y se pueden cambiar en tiempo de ejecución.
* **Modificadores de Variable:** Permiten definir variable con distintas características:
  * **var:** Se utiliza para declarar una variable con un tipo de dato implícito, es decir, se determina automáticamente a partir del valor que se le asigna.
  * **final:** Se utiliza para declarar una variable que solo se puede asignar una vez y no puede cambiar su valor después de la asignación. Estas variables se inicializan cuando se declaran o en el constructor de la clase en la que se declaran.
  * **const:** Se utiliza para declarar una variable que es inmutable, es decir, que no se puede cambiar en tiempo de ejecución. Estas variables deben ser inicializadas con un valor constante en tiempo de compilación.
  * **late:** Se utiliza para indicar que una variable será inicializada en algún momento antes de ser utilizada por primera vez en el código. Se diferencia de las anteriores debido a que no indica nada acerca del tipo de dato de la variable. Se debe inicializarla antes de usarse por primera vez.

# Operadores Matemáticos
Un operador es un símbolo que dice al compilador que debe realizar una tarea matemática, relacional o lógica y produce un resultado.

| Operador |      Operación Matemática  |
|----------|:-------------:|
| +        |  Suma         |
| -        |    Resta      |
| *        | Multiplicación |
| /        | División  |
| %        | Residuo |
| ~/       | División entera (resultado redondeado hacia abajo).|
| ++       | Incremento en 1 |
| --       | Decremento en 1 |

# Operadores Lógicos

| Operador |      Operación Lógica  |
|----------|:-------------:|
| >        |  Mayor que      |
| <        |  Menor que      |
| >=       |  Mayor o igual que |
| <=       | Menor o igual que  |
| ==       | Igual que      |
| !-       |  Diferente que  |
| ??       | Null-aware (nulo consciente) |

# Condicionales
Existen dos tipos de condicionales en dart:
* **if:** Se utiliza para evaluar una expresión booleana y ejecutar un bloque de código si la expresión es verdadera.
* **switch:** Se utiliza para evaluar una expresión y ejecutar diferentes bloques de código según el valor de la expresión.

# Bucles
Existen tres tipos de bucles en dart:
* **for:** Se utiliza para iterar sobre una colección de elementos o realizar una tarea repetitiva un número específico de veces. Pueden ser de 3 tipos:
  * **for clásico:** Se utiliza para iterar sobre una colección de elementos en orden secuencial.
  * **for-in:** Se utiliza para iterar sobre una colección de elementos sin la necesidad de especificar una variable de índice o una condición de salida explícita
  * **forEach():** Es un método que se puede utilizar en una lista o en cualquier objeto iterable para ejecutar una función en cada elemento de la colección. En dart es síncrono aunque si se usa él método de la clase Stream será asíncrono.
* **while:** Se utiliza para realizar una tarea repetitiva mientras se cumple una condición específica.
* **do-while:** Es similar al bucle while, pero la evaluación de la condición se realiza después de la primera ejecución del código, lo que garantiza que el código se ejecute al menos una vez.

# Palabras Reservadas (break y continue)
* **break:** Se utiliza dentro de las estructuras de control para cancelar la ejecución en caso de que se cumpla una condición específica. En él caso de los bucles, la ejecución se detiene y sigue con la siguiente instrucción después del bucle.
* **continue:** Se utiliza dentro de las estructuras de control para saltar a la siguiente iteración del bucle inmediatamente cuando se cumple una condición específica.

# Labels
Es una característica de dart que permite etiquetar a las estructuras de flujo para facilitar su control desde otro lugar en el código. Para ello, se debe agregar una etiqueta seguida de dos puntos (:) antes de la estructura. Se recomienda su uso solo en casos estrictamente necesarios. 

# Funciones
Una función es una sección de código que se puede llamar o invocar desde otro lugar en el programa para realizar una tarea específica. Dentro de dart, las funciones son objetos de _primera clase_ es posible:
* Pasar una función como argumento de otra función.
* Asignar una función a una variable
* Devolver como valor dentro de otra función.

Algunas de las características de las funciones son las siguientes:
* En caso de que no retornen ningún valor se definen con **void**. Caso contrario se usa él tipo de dato que retornan.
* Pueden ser anónimas, es decir, sin un nombre específico.

## Argumentos 
Un argumento es un valor que se pasa a una función para ser usado dentro de la misma. Existen tres tipos de argumentos en dart: 
* **Posicionales:** Se pasan a la función de acuerdo a su posición en la lista de argumentos. Son obligatorios.
* **Con nombre:** Se pasan a la función usando su nombre y valor correspondiente. Son útiles en funciones con múltiples argumentos y es necesario especificar él tipo de dato que tiene él argumento.
* **Opcionales:** Son argumentos que se pueden omitir al momento de llamar a la función. Pueden ser de dos tipos:
  * **Con valor por defecto:** Son argumentos que tienen un valor predeterminado si no se proporciona ningún valor. Se usará dicho valor por defecto en la función.
  * **Con operador nulo:** Son argumentos que pueden ser nulos y opcionales.

## Funciones flecha
* También son llamadas funciones lambda.
* Son usadas para escribir él código de manera más concisa y legible.
* Son útiles para ser pasadas como argumento en otras funciones como en los métodos map(), forEach(), etc.

## Funciones callback
* Es una función que se pasa como argumento a otra función y que se ejecuta después de que se complete la operación de la función principal.
* Son usadas comúnmente para manejar eventos y respuestas de operaciones asíncronas como peticiones HTTP.


# Tipos no comunes
## Queue
Es una estructura de datos que representa una cola o fila, la cual es una colección ordenada de datos en la cual los elementos se insertan en un extremo y se eliminan desde el otro extremo. Sigue un ordenamiento FIFO (primero en entrar, primero en salir).

## Enum
Es un tipo de dato que representa un conjunto fijo de constantes con nombre. Cada constante de un enum es un valor que representa una opción posible dentro de un conjunto. Son usados para mejorar la legibilidad y la claridad del código

# Operaciones asíncronas
La palabra reservada _Future_ se utiliza para trabajar con operaciones asíncronas, es decir, representa un valor que  estará disponible en algún momento en el futuro.
En Dart, hay dos formas principales de procesar operaciones asíncronas:

* **Future y async/await:** Mediante las palabras clave async y await es posible escribir código que se ejecutará de forma asíncrona sin tener que utilizar callbacks o promesas explícitamente. Es recomendado porque es más fácil de leer.

* **Stream:** Un Stream es una secuencia de eventos, y se utiliza para representar flujos de datos que se emiten de forma asíncrona. Mediante Stream es posible manejar operaciones asíncronas que emiten múltiples valores, como las actualizaciones de una conexión a una base de datos en tiempo real. Algo a destacar en los stream es que no puede retornar valor sino emitirlo. Además para indicar que se usa un stream se puede usar la palabra reservada _async*_

# Clases
Una clase se define como una plantilla que se utiliza para crear objetos que encapsulan datos y comportamientos (atributos y métodos).

## Constructores
Un constructor se utiliza para inicializar los valores de las propiedades de una clase cuando se crea un objeto a partir de ella. Existen tres tipos de constructores:

* **Constructor por defecto:** Es el constructor que se crea automáticamente cuando se define una clase y no se tiene otro constructor. El constructor por defecto no toma ningún parámetro y se utiliza para inicializar las propiedades de la clase con valores predeterminados.
* **Constructor con nombre:** Se utiliza para crear objetos de una clase utilizando un nombre personalizado en lugar de utilizar el nombre de la clase.
* **Constructor con parámetros opcionales:** Se utiliza para crear objetos de una clase con parámetros opcionales. Los parámetros opcionales pueden ser nombrados o posicionales.
* **Constructor factory:** Es un tipo especial de constructor que permite retornar una instancia de una clase que ya ha sido creada previamente, es decir, no crea una nueva instancia de la clase sino que devuelve una instancia existente de la clase.En caso de que no exista una instancia, se creará una nueva. _No pueden modificar los atributos de la instancia que están retornando._

Dentro de los constructores es posible incluir aserciones que son afirmaciones que permiten asegurar que una condición sea verdadera en tiempo de ejecución. Es útil para detectar errores en él código y garantiza que se cumplan condiciones del programa.

### SuperConstructor
En Dart, el super constructor hace referencia a un constructor que llama al constructor de la clase padre, desde la subclase, de esta manera, es posible inicializar los atributos de la clase padre, antes de agregar funcionalidades a una subclase.



## Métodos estáticos
* Es un método de una clase que se puede invocar sin necesidad de crear una instancia de la clase, es decir, un método estático pertenece a la clase en sí misma en lugar de pertenecer a una instancia de la clase.
* Son útiles para implementar funcionalidades que no dependen de ninguna propiedad o estado de una instancia de la clase.

# Patrón de diseño Sigleton
Se utiliza para garantizar que una clase tenga una única instancia, y que esta instancia sea accesible desde cualquier punto de la aplicación. No permite que se tengan más instancias de esa clase. Algunos de los usos más comunes son:

* Acceder a una base de datos o a una API externa de forma única desde diferentes partes de la aplicación.
* Acceder a configuraciones de la aplicación que deben ser únicas.
* Implementar un registro global de eventos o acciones realizadas en la aplicación.

# Herencia
En Dart, se permite realizar la herencia, que es un mecanismo que permite a una clase heredar propiedades y métodos de otra clase existente. Para ello, se utiliza la palabra reservada **extends**.

# Clases Abstractas
En Dart, una clase abstracta es una clase que no se puede instanciar directamente, sino que se utiliza como una clase base para otras clases. Se encarga de definir la  estructura o la interfaz que deben seguir las clases derivadas, pero no proporciona una implementación completa de sus métodos.

Algunas ventajas de usar clases abstractas son:
* Permiten compartir código en común a todas las clases que las implementan, haciendo que se reduzca la posibilidad de duplicación de código y permitiendo un mejor mantenimiento.
* Permiten definir una estructura común para definir una jerarquía de clases, haciendo que él código sea más fácil de entender.
* Permite usar POO para definir soluciones a problemas complejos.

# Override
La palabra reservada override en Dart se utiliza para indicar que un método en una subclase está sobrescribiendo un método con el mismo nombre y parámetros en la superclase. Es usado en POO, debido a que garantiza que él método de la subclase se implemente adecuadamente.

# Mixin
En Dart, un mixin es una manera de reutilizar y compartir código entre varias clases sin necesidad de heredar una clase padre común. Se suele usar para  agregar una funcionalidad específica a una clase sin tener que crear una jerarquía de herencia compleja.
Algunas características de los mixins son:
* No se pueden instanciar directamente al igual que las clases abstractas.
* Se pueden implementar mediante la herencia mixta (implements y with)
* **Importante:** Si se implementa él mixin usando la palabra reservada implements es necesario implementar todos los métodos definidos en el mixin, pero al usar with no es necesario implementar todos los métodos. 













