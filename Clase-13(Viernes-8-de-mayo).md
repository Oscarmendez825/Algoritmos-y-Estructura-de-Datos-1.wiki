Clase Repaso Semana 5
# Patrones de Diseño

***
* Son una regularidad discernible
* Los diseñadores expertos usan soluciones con las que hayan trabajado en el pasado
* 1994 sale el primer catálogo de patrones de diseño

## Los patrones de diseño tienen 2 clasificaciones:
* De propósito: para qué están hechos
* Alcance: se aplica para clases o objetos

### Patrones creacionales
* Encapsulan el conocimiento sobre las clases concretas que usa el sistema
* Abstraer el proceso de instanciación
### Patrones Estructurales
* Forma en la que los objetos *  las clases hacen composición para formar estructuras más grandes o realizar nuevas funcionalidades
### Patrones Comportamiento
* Comunicación entre los objetos y las clases
### Ejemplos
### Creacionales
* **Singleton:** Asegurarse que para cada clase haya una única instancia
* **Abstract Factory:** Provee una interfaz para una familia de productos de una clase específica
### Estructurales
* **Facade:** Proveer una interfaz unificada para cada uno de los subsistemas. Define el nivel más alto de la interfaz que hace un subsistema más fácil de usar.
* **Adapter:** Convertir la interfaz de una clase en otra que el cliente espera. Acoplar incompatibilidad de clases.
* **Observer:** Dependencia de uno a muchos. Cuando ocurre un cambio tiene que notificar el cambio
## Patrones de arquitectura
Antes de crear un sistema debo saber con qué se va a trabajar.
### MVC(MODEL VIEW CONTROLLER)
* **Controller:** envía comandos al model
* **Model:** Almacenar información
* **View: ** Mostrar la información