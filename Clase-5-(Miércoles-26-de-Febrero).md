* En esta clase se inició con un quiz relacionada con los conceptos de POO.

***

Luego se empezó con el tema de **Diagramas de Clases y Patrones de Diseño**.
Existen muchas formas en las que se pueden realizar los trabajos:
* Administración de Proyectos.
* Development methodologies.
* Standards and frameworks.

***
UML(Unified Modeling Language) Lenguaje estándar para escribir planos de softwares. Notación formal para el desarrollo de software.

Los tres métodos más utilizados para modelado de POO eran:
* Booch
* OOSE(object Oriented Software Engineering)
* OMT
Booch,Jacobson y James Rumbaugh luego se unieron para adoptar UML. La primera versión de UML que se creo fue en 1996.
El modelado de software es un diagrama en el que se especifica el cómo se va a solucionar un problema o crear un y entender el comportamiento del sistema.
* Para comunicar la estructura deseada 
¿Por qué se modela el software?
* Para visualizar y controlar la arquitectura del sistema.
* Para entender el sistema que estamos construyendo.e de mode
* Para manejar el riesgos.

***
El modelado se utiliza también en:
* Arquitectura
* Electrónica
* Sociología
* Economía

***

Los tres modelos de UML están compuestos por el 
* modelo funcional 
* modelo de objetos
* modelos dinámicos
* diagrama de clases

***

**Diagrama de clases: **
* Conocido como vista estática
* Captura la estructura de un objeto.
* No contiene información relacionada con el comportamiento dinámico

***

Una clase se representa como:
____________________________________
Class Name
___________________________________
Atributos
__________________________________
Operaciones o Métodos
_________________________________

***

Relaciones en un diagrama de clases:
* Asociación
* Dependencia
* Generalización(El triángulo va en la clase padre)
* Realización
* Uso

***

**Multiplicidad:**
Cuantificar la relación entre clases

***
También se dejó una tarea moral que es buscar la diferencia entre composición y agregación.
SDLC (software Development Life Cycle)

***

**Diferencia entre composición y agregación:**
Ambos son muestra del uso de relaciones estructurales; por una parte la agregación es un tipo de asociación que indica que una clase es parte de otra, los componentes son compartidos por varios compuestos. La destrucción del compuesto no conlleva la destrucción de los componentes; por otra parte la composición es una forma fuerte donde la vida de la clase definida debe coincidir con la vida de la clase contenedor. Los componentes constituyen una parte del objeto compuesto. De esta forma, los componentes no pueden ser compartidos por varios objetos compuestos. La supresión del objeto compuesto conlleva la supresión de los componentes.

La representación de la agregación es con un rombo transparente, mientras que la de la composición es con un rombo negro; la cardinalidad en la agregación puede ser cualquiera, mientras que en la composición es 0...1 o 1; en la agregación no se destruyen los componentes al destruir el compuesto, mientras que en la composición si; en la agregación las asociaciones comparten los componentes, mientras que en la composición no.