La clase inició hablando sobre la tarea moral que trataba sobre patrones de arquitectura y MVC(model-view-controller)
Los patrones de diseño se aplican en una fase de diseño pero antes del diseño se debe tener una arquitectura de diseño, la arquitectura es la tecnología en la que se va a aplicar el proyecto, la arquitectura involucra definir todos los componentes del sistema. Los patrones de diseño están en un nivel más alto al de los patrones de diseño. Existen diagramas de arquitectura que sirven antes de crear un patrón de arquiectura. El MVC es de los más comunes patrones de arquitectura.

**El MVC se divide en 3 capas:**

**Controller:** envía comando al modelo para actualizar el estado actual del modelo, también puede mandar comandos al view para actualizar lo que el usuario ve. Contiene la lógica de una aplicación y el flujo de interacción del usuario.

**Model:** almacena la data que le llega del controller, cuando un cambio se aplica el controller actualiza el modelo. El modelo usualmente representa la database u otro recurso de persistencia de datos(cuando se actuliza algo se espera que todos los demás vean el cambio reflejado)

**View:** pedir información del modelo que es usada para generar interacción entre el usuario y el sistema.


## ESTRUCTURA DE DATOS
Tipo de dato abstracto: conjunto de objetos que tienen unidas una serie de operaciones....ADT.

Tipo de datos: integers, reals... ATS: Listas, colas, grafos, conjuntos. Los ADTs tienen operaciones como "add, remove, contains"

**Como implementar los ADTs en Java?**

Las clases pueden ser usadas para implementar adt porque ellos esconden los detalles de la implementación
ADT no es un concepto de Orientación a objetos

**Cuales operaciones puedo usar dentro de un ADT?**
Es decisión del programador

**ARRAYS:**
Objetos que tienen un límite.
No tienen Keywords para declararlo.

Formas para crearlo

int[]a;......int a[];....

int [] a = new int[10];

int [] b = {5,4,2,1}