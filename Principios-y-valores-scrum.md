# **Resumen de contenidos**

**Medición y estimación ágil**

Los dos conceptos claves son que no se mide el trabajo ya hecho sino el restante y que se mide empleando unidades relativas.

**Tiempo real y tiempo ideal**

El tiempo ideal es el tiempo de trabajo en condiciones ideales. Por lo tanto, a la hora de estimar es importante ser conscientes de la diferencia entre el tiempo ideal y el tiempo real.

**Principios y valores scrum**

Se dividen en función de si estan detrás de las prácticas ágiles (principios) o de la cultura (valores).

_Principios:_

> * Entrega de valor.
> * Mejora continua.
> * Desarrollo iterativo e incremental.
> * Ritmo de trabajo sostenible
> * Atención continua a la excelencia.
> * Operativa visible
> * Cadencia y sincronización global.
> * Personas sobre procesos.

_Valores:_

> * Asertividad.
> * Valoración del talento.
> * Claridad.
> * Confianza.
> * Estructura des jerarquizada.
> * Propósito común.

**Personas y sus roles**

_Propietario del producto_

Responsable  de la pila, de la entrega temprana y continua de valor y de  representar al cliente.

_Desarrolladores_

Responsable de producir un incremento para el cliente con cada iteración, mantener un ritmo sostenible de trabajo y mejorar sus resultados y métodos.

_Scrum master_

Garantiza que el marco scrum funcione, moderando las reuniones diarias y solucionando los impedimentos. Practico en equipos novatos y en grandes organizaciones.

**Artefactos**

Los artefactos facilitan el desarrollo de los principios ágiles y son:

_Pila del producto_

permite asumir la variabilidad del entorno de negocio. Hace posible el principio de desarrollo iterativo. El propietario y el equipo comparten la visión del producto

Pila del sprint_

Es el artefacto que delimita el trabajo de un incremento. Es una herramienta de comunicación interna

_Incremento_

La presentación de una parte del producto terminada

**Eventos**

_Sprint_

Mejora continua Ritmo de trabajo sostenible Cadencia y sincronización global

_Reunión de planificación del sprint_

Equipo y product owner colaboran de forma directa

_Scrum diario_

En esta reunión el equipo se ubica

_Revisión del sprint_

El equipo vuelve a colaborar directamente con el propietario.

_Retrospectiva del sprint_

Se analizan los métodos de trabajo empleados por el equipo.

**Prácticas para flexibilizar scrum:**

> * Gráfico burn down.
> * Estimación de póquer.
> * Kanban.
> * Trabajo en pareja.
> * Técnicas a prueba de errores.
> * Estimación en la pared.
> * Gráfico de producto.
> * Diagrama de espina.
> * Diagrama de árbol.

# **Glosario de términos**

**ARTEFACTO**: herramienta de scrum que facilita el desarrollo de los principios ágiles.

**PRÁCTICAS PARA FLEXIBILIZAR EL SCRUM**: tienen varias funciones: dar forma a pilas de producto, historias de usuario, representar con imágenes la visión del producto, conducir eventos y reuniones, y estimar tareas.

**GRÁFICA BURN DOWN**: gráfico el cual monitoriza el ritmo de avance para detectar desviaciones que puedan comprometer la entrega final del Sprint. El eje Y representa los días del Sprint; mientras el eje X representa los puntos de trabajo que faltan por realizar.

**ESTIMACIÓN DE PÓQUER**: juego de planificación utilizado para conducir las reuniones en las que se estima el esfuerzo y la duración de las tareas, además de evitar las discusiones sobre las diversas opciones de implementación. Cada participante dispone de un juego de cartas -de valores: ½, 1, 2, 3, 5, 6, 7 e infinito- en el que se muestra el esfuerzo estimado en la estimación de cada tarea. El uso más extendido de este juego es empleando números de Fibonacci en la que se muestra una carta para estimar una tarea, por lo que al aumentar el tamaño de las tareas aumentará el margen de error. También es frecuente utilizar una carta de interrogación para señalar que no se puede realizar una estimación y una carta alusiva que determina la necesidad de un descanso.

**WIP**: consiste en el número máximo de tareas que pueden estar a la vez en la misma fase del proceso (work in process). Gracias a ellos se consigue paliar el efecto negativo de la ausencia de hitos temporales en el tablero Kanban.

**PAIR PROGRAMMING**: también denominado programación en pareja, consiste en asignar una misma tarea a dos personas de forma simultánea y conjunta, en la que se alterna la ejecución y supervisión entre ambos miembros.

**TDD**: consiste en desarrollar en primer lugar las pruebas que el código debe pasar y después el código (test driven development), utilizado en la programación ágil.

**POKA-YOKE**: técnica a prueba de errores utilizados para hacer imposible el error humano o bien resaltar el error de forma evidente una vez se haya producido.

**VERSION BETA**: versión de software que ha pasado la etapa de prueba interna, llamada "Alfa" y ha sido lanzada a los usuarios para pruebas públicas. La versión Beta del software suele ser un prototipo del producto final destinado al lanzamiento público.

**LEY DE PARKINSON**: el trabajo (el alcance y el coste) tiende a expandirse hasta ocupar todo el tiempo disponible.

# **Diagrama conceptual**
![image](https://user-images.githubusercontent.com/101209808/160657674-2e56292c-6c69-42e2-8fa1-47e7039f8fbb.png)

# **Preguntas de comprensión**

> * **¿Qué criterios existen para estimar una tarea siguiendo la estimación de póquer?**
La estimación Póquer se utiliza para planificar el sprint. Cada miembro del equipo dispone de un juego de cartas, el mas usado suele ser el que tiene números en sucesión de Fibonacci. cada miembro del equipo muestra una carta para estimar la duración de la tarea, una vez mostradas las cartas existen distintas alternativas como seleccionar la media de las estimaciones, la mas optimista o la mas conservadora. En el caso que exista mucha dispersión entre alguna de las cartas mostradas se puede preguntar a los miembro del equipo en que se han basado para tomar esa decisión y una vez explicados volver a estimar la duración todos los miembros del equipo. En algunas ocasiones las estimaciones mostradas por el equipo pueden ser muy elevadas e incluso aparecer algún símbolo de infinito, en este caso seria conveniente pedir al product owner que simplifique la tarea en en tareas más pequeñas y volver a valorarlas


> * **¿ Que significa que la línea de avance este por arriba o por abajo de la diagonal de un gráfico burn down?**
Este gráfico se actualiza diariamente con el trabajo que aun queda por realizar para terminar la tarea. La diagonal del gráfico muestra el avance que se tiene que realizar diariamente para realizar la tarea gradualmente y finalizarla en el plazo estimado. Si la línea de avance esta por encima durante varios días, esto significa que el trabajo pendiente de realizar a esa altura del sprint es mayor que lo planificado y que es posible que al finalizar el sprint dicha tarea no se finalice. Esto sucede porque a la hora de estimar la duración de la tarea en el sprint se pensó que la tarea era mas sencilla que en lo que en realidad era. Si por el contrario la línea de avance se encuentra por debajo de la diagonal del gráfico, significa que queda menos trabajo que lo planificado para terminar la tarea y que la tarea se terminará antes que se termine el sprint, en este caso en la estimación de la duración de la tarea se pensó que la tarea era mas difícil que lo que realmente era.

> * **¿Explica el funcionamiento de un diagrama de espina de pez y de árbol?**
El diagrama de espina de pez es un diagrama de causa-efecto que se utiliza para identificar las causas de un problema. El problema se coloca a la derecha del diagrama y desde el problema surge una espina central sobre la cual podrán ir surgiendo espinas mas pequeñas, las cuales son llamadas causas menores. Sobre las espinas mas pequeñas se irán añadiendo las diferentes causas y se realizara una pregunta de porque sucede dicha causa hasta obtener todas las posibles opciones. Estos diagramas permiten ver todas las posibles causas de un problema de una forma muy visual y es bastante útil en el trabajo de equipo. El diagrama de árbol , es otro tipo de diagrama que también nos permite representar un problema. En las raíces del árbol se encuentran las causas del problema, en el tronco se representa el problema principal y en las hojas o ramas se representan los efectos o las consecuencias. De esta forma de un vistazo se puede entender que es lo que esta ocurriendo ( el problema), porque esta ocurriendo ( las causas) y que esta provocando(efectos y consecuencias)

> * **¿ Cuales son las funciones del Scrum master?**
La función del Scrum Master es que la metodología scrum funcione, para ello tendrá que moderar las reuniones de scrum diarias y ayudar a que se resuelvan los problemas que aparecen en las reuniones diarias para que el equipo pueda avanzar según lo planificado, resumiendo se puede decir que las principales funciones del Scrum Master son eliminar los impedimentos y ayudar a ser mas productivo al equipo. En ocasiones el Scrum Master también puede tener otras responsabilidades , como por ejemplo tareas del Product Owner como el product backlog y el sprint backlog pero si el equipo es estable y consolidado es aconsejable distribuir las responsabilidades entre los miembros del equipo.

> * **¿ Que son los puntos de historia?**
Los puntos de historia es una unidad relativa que ayuda a estimar la duración de una tarea comparándola con una tarea ya conocida. Los puntos de historia son diferentes para cada equipo de Scrum , ya que cada equipo determina una tarea referencia con la que se compararan las demás tareas y dependiendo de la dificultad y de la complejidad de la nueva tarea respecto a la tarea referencia se determinan los puntos de historia necesarios. Los puntos de historia sirven para dimensionar la estimación de una tarea y conocer la dificultad que supone dicha tarea para cada miembro del equipo , ya que dependiendo de los conocimientos y experiencia de cada miembro del equipo cada tarea les resultara mas o menos fácil.

# **Enlaces de interés de la página Agile Alliance**

**Daily meeting (Kent McDonald)**: https://www.agilealliance.org/glossary/daily-meeting/#q=~(infinite~false~filters~(postType~(~'page~'post~'aa_book~'aa_event_session~'aa_experience_report~'aa_glossary~'aa_research_paper~'aa_video)~tags~(~'daily*20meeting))~searchTerm~'~sort~false~sortDirection~'asc~page~1)

**Scrum master (Kent McDonald)**: https://www.agilealliance.org/glossary/scrum-master/#q=~(infinite~false~filters~(postType~(~'page~'post~'aa_book~'aa_event_session~'aa_experience_report~'aa_glossary~'aa_research_paper~'aa_video)~tags~(~'scrum*20master))~searchTerm~'~sort~false~sortDirection~'asc~page~1)

**How Do We Know if a Scrum Master is “Good Enough” for Our Teams? (Sarah Baca)**: https://www.agilealliance.org/resources/experience-reports/how-do-we-know-if-a-scrum-master-is-good-enough-for-our-teams/

**Planning Poker (352 Dev Ops)**: https://www.agilealliance.org/glossary/poker/#q=~(infinite~false~filters~(postType~(~'page~'post~'aa_book~'aa_event_session~'aa_experience_report~'aa_glossary~'aa_research_paper~'aa_video)~tags~(~'planning*20poker))~searchTerm~'~sort~false~sortDirection~'asc~page~1)

**Sprint Planning (Kent McDonald)**: https://www.agilealliance.org/glossary/sprint-planning/#q=~(infinite~false~filters~(postType~(~'page~'post~'aa_book~'aa_event_session~'aa_experience_report~'aa_glossary~'aa_research_paper~'aa_video)~tags~(~'sprint*20planning))~searchTerm~'~sort~false~sortDirection~'asc~page~1)

**Iteration (352 Dev Ops)**: https://www.agilealliance.org/glossary/iteration/#q=~(infinite~false~filters~(postType~(~'page~'post~'aa_book~'aa_event_session~'aa_experience_report~'aa_glossary~'aa_research_paper~'aa_video)~tags~(~'iteration))~searchTerm~'~sort~false~sortDirection~'asc~page~1)