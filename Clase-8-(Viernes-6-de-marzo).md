El día de hoy se inició con el segundo quiz, también se asignó la IITE

**SINGLETON:**
No se pueda crear más de una instancia por clase.
Es el unico metodo para crear instancias.
Aplica cuando solo se quiera crear una sola instancia para la clase

**ABSTRACT FACTORY**
Proveer una interfaz para crear familias o relacionar los métodos sin importar el proceso.
Una única instancia "ConcreteFactory" que es el que se encarga de como crear la "ruta" del proceso para que así el resultado sea lo que queremos.
Cuando aplica un abstract Factory?
Cuando quiero generar productos independientemente de como fueron creados
Cuando se quieren configurar diversas familias o productos 

**STRUCTURAL PATTERNS**
Describir las formas en que la constitución de los objetos para obtener nuevas funcionalidades. 
Cambia la composición al tiempo de correr

**FACADE:**
Proveer una interfaz unificada para unirlos en un subsistema.
El se encarga de solucionar los problemas por si solo
Cuando quiero brindar una interfaz sencilla para que el usuario reciba solo el resultado.
Simplificar un proceso para el usuario.
Desacoplar (disminuir el nivel de dependencia entre los subsistemas y clientes)
Consecuencias:
Bajo acoplamiento entre los clientes y los subsistemas.

**ADAPTER**
Hacer que dos clases puedan trabajar en conjunto cuando aún antes no podían hacerlo.
Aplica cuando se quiera usar una interfaz de una clase pero esa interfaz no es compatible con lo que yo necesito.

**PATRONES DE COMPORTAMIENTO**
Describir como debe realizarse la comunicación entre clases y objetos para realizar nuevas funcionalidades.

**OBSERVER**
Dependencia de 1 a muchos donde si ese 1 cambia de estado entonces debe ser notificado a los otros muchos.
Aplica cuando un objeto requiere cambiar y no sabe cuantos otros hay para notificárselo

Consecuencias: 
Desacopla el subject del observer
A veces es un poco complicado que el observador sepa que fue lo que cambió

**TAREA: INVESTIGAR QUÉ ES UN PATRÓN DE ARQUITECTURA(MVC)**
Un patrón de arquitectura proporciona un conjunto de subsistemas predefinidos,especifica sus responsabilidades e incluye reglas y directrices para interactuar entre ellos.

El modelo MCV(model-controller-view) es un estilo de arquitectura de software que separa los datos de una aplicación, la interfaz del usuario y la lógica de control en tres componentes distintos. El modelo es una representación de los datos que maneja el sistema. La interfaz es el intermedio por el cual interactua el usuario y el controlador es el intermediario entre el modelo y la interfaz.