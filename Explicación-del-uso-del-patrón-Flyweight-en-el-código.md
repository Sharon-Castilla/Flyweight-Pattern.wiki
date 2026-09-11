# Explicación del uso del patrón Flyweight en el código

## Patrón Flyweight aplicado al Ejército de Gunters

El patrón de diseño Flyweight se utiliza cuando una aplicación necesita crear una gran cantidad de objetos que comparten información común. Su objetivo es reducir el consumo de memoria compartiendo el estado que es igual para muchos objetos y separándolo del estado que es diferente para cada uno.

En este proyecto se simula un ejército de 1000000 Gunters del Rey Helado ya que con esta cantidad es mas evidente la diferencia en el consumo de memoria, en caso que se requiera simular unicamente los 100000 Gunters iniciales que se piden en el ejercicio seguir los siguientes pasos: 
1. Dirigirse al archivo Main,java.
2. Ubicar la linea que dice **private static final int TOTAL_GUNTERS = 1000000;** ubicada justo despues de declarar la clase main.
3. Modificar el numero 1000000 por el numero deseado.
4. Ejecutar nuevamente el proyecto.

Ya que solo hay dos combinaciones posibles de información compartida (con o sin sombrero), el patrón Flyweight permite reutilizar esos objetos en lugar de crear uno nuevo para cada pingüino.

## Identificación del estado intrínseco y extrínseco

La implementación del patrón parte de identificar qué información puede compartirse y cuál es propia de cada objeto.

**Estado intrínseco (compartido):**

* Tipo del Gunter (`Normal` o `Con sombrero`).
* Sonido del Gunter (`Wenk`).

Estos datos no cambian entre los Gunters del mismo tipo, por lo que se almacenan en la clase **Gunter** y son compartidos por todas las posiciones que utilizan ese tipo.

**Estado extrínseco (no compartido):**

* Coordenada `x`.
* Coordenada `y`.

Cada pingüino ocupa una posición diferente en el iceberg, por lo que estas coordenadas pertenecen a la clase **PosicionGunter** y se envían al Flyweight cuando se activa el Gunter.

## Implementación de las clases del patrón

### Gunter (Flyweight)

La clase **Gunter** representa el objeto Flyweight. Contiene únicamente el estado intrínseco (`tipo` y `sonido`) y el método `hacerSonido(int x, int y)`, que recibe la posición como parámetro para imprimir el mensaje correspondiente.

Su responsabilidad es almacenar la información compartida entre todos los Gunters del mismo tipo.

### PosicionGunter (Contexto)

La clase **PosicionGunter** representa el contexto del patrón. Cada instancia almacena las coordenadas `x` y `y` junto con una referencia a un objeto `Gunter`.

El método `activar()` utiliza esa referencia para llamar al método `hacerSonido()`, enviando su propia posición como estado extrínseco.

De esta manera existen 1000000 objetos `PosicionGunter`, pero todos reutilizan únicamente dos objetos `Gunter`.

### FabricaGunter (Fábrica Flyweight)

La clase **FabricaGunter** administra un `HashMap` que funciona como un pool de objetos Flyweight.

Cuando el programa solicita un Gunter mediante `obtenerGunter(String tipo)`:

* Si ese tipo ya existe en el `HashMap`, devuelve la misma instancia.
* Si no existe, crea un nuevo objeto `Gunter`, lo almacena en el `HashMap` y luego lo reutiliza en las siguientes solicitudes.

Gracias a este mecanismo solo se crean dos objetos Flyweight durante toda la ejecución del programa.

### Main (Cliente)

La clase **Main** es el cliente del patrón y ejecuta dos versiones del sistema:

1. **Versión con Flyweight:** crea 1000000 objetos `PosicionGunter` reutilizando únicamente dos objetos `Gunter`.
2. **Versión sin Flyweight:** crea 1000000 objetos `GunterCompleto`, donde cada objeto almacena tanto el estado intrínseco como el extrínseco.

Al finalizar cada ejecución se imprime la memoria consumida y la cantidad de objetos creados para comparar ambas implementaciones.

## Comparación entre la versión con y sin Flyweight

En la versión con Flyweight el ejército se representa mediante dos objetos `Gunter` compartidos y 1000000 objetos `PosicionGunter`, cada uno con una ubicación distinta.

En la versión sin Flyweight se crean 1000000 objetos `GunterCompleto`, y cada uno almacena nuevamente el tipo, el sonido y la posición, duplicando la información compartida en todas las instancias.

Por esta razón la implementación con Flyweight requiere menos objetos que contienen información repetida y reduce el consumo de memoria.

Para ver los resultados obtenidos en el consumo de memoria, dirigirse a la pagina de [resultados](https://github.com/Sharon-Castilla/Flyweight-Pattern/wiki/Resultados) de la wiki.

## Beneficios obtenidos

La implementación del patrón Flyweight aporta las siguientes ventajas en este proyecto:

* Reduce la cantidad de objetos que almacenan información compartida.
* Evita duplicar el estado intrínseco de los Gunters.
* Permite simular un ejército de 100000 pingüinos utilizando únicamente dos objetos Flyweight.
* Disminuye el consumo de memoria respecto a la versión tradicional sin reutilización.

En conclusión, el patrón Flyweight es adecuado para este problema porque permite representar una gran cantidad de objetos similares compartiendo su información común, manteniendo únicamente como información individual la posición de cada Gunter en el ejército.
