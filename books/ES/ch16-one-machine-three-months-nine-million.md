# Capítulo 16 --- Una máquina, tres meses, nueve millones

Hay un agujero en el salón de ensamblaje de Bertolini Impianti. Son las 6:55 de un lunes en la octava semana, y el agujero es donde debería estar el marco fundido.

El agujero es la bahía tres, y no es un agujero en el suelo. Es un agujero con forma de máquina: un rectángulo de tiza en el concreto de once metros por tres, dos caballetes de acero en los extremos, un juego de pernos de anclaje en mangas de papel, y sobre él, estacionada y esperando, una grúa pórtico con su gancho a la altura del pecho. Alrededor del agujero, el salón está lleno. La bahía uno tiene una envolvedora medio construida, con sus paneles de acero inoxidable apoyados contra un caballete en el orden en que se instalarán. La bahía dos tiene una máquina en medio de su fase eléctrica, un hombre en una escalera con una bandeja de cables, y el olor a aceite de corte que proviene del área de mecanizado al final del edificio. La bahía cuatro tiene una máquina casi terminada, envuelta en film estirable desde la cintura hacia abajo como algo que se prepara para un viaje.

Sofia Bertolini recorre el salón a esta hora porque el salón le dice la verdad de una manera que el informe del proyecto no lo hace. Ella tiene treinta y cuatro años y ha estado gestionando estos proyectos durante seis años, y ha aprendido que el informe es un resumen de intenciones mientras que el piso es un resumen de hechos. La bahía tres es un hecho. El marco que va allí es una fundición, cinco toneladas de hierro fundido, encargada en febrero a una fundición en Módena, prometida para el final de la séptima semana, y no está allí.

Una máquina de embalaje como la de la bahía tres no es un producto en el sentido en que un vaso es un producto. Es un proyecto con un número de serie. Son nueve millones cuatrocientos mil euros, toma noventa días desde la liberación de los dibujos hasta la prueba de aceptación en fábrica, y se está construyendo para una empresa alimentaria en Baviera que pretende ponerla en una planta que actualmente es un campo con una losa. La máquina llenará, sellará y embalará en cartón ocho mil bandejas por hora. Será la única de su tipo, porque la bandeja del cliente no es como otras bandejas, y la línea del cliente no es como otras líneas, y toda la razón por la que existe Bertolini es que alguien tiene que construir lo que aún no existe.

A las 6:55 la máquina está en plazo. Bertolini lo sabe porque lo verificó a las 6:40, y el cronograma lo decía, y el cronograma ha estado en lo correcto durante ocho semanas, lo cual en este negocio es una especie de milagro. A las 9:20 suena el teléfono y el milagro termina.

## Una orden, una lista de materiales

La forma de producción se llama ingeniería-por-encargo, y el nombre es preciso de una manera en que la mayoría de los nombres en la manufactura no lo son. El cliente no ordena una máquina de un catálogo. El cliente ordena una máquina que tiene que ser diseñada, y el diseño es parte de la orden, y la orden es una sola unidad.

Todo sobre la planta se deriva de eso. No existe algo como una lista de materiales estándar, porque no existe una máquina estándar. Hay una lista de materiales para la orden 214, y tiene 4,300 líneas, y 900 de ellas son únicas para esta máquina, y algunas de ellas se crearon el mes pasado. El enrutamiento también es único: la secuencia de operaciones que convierte el acero y los componentes comprados en la máquina 214 existe una sola vez, para esta orden, y nunca se usará de nuevo en esa forma exacta.

Esto cambia lo que el software tiene que hacer. En una vidriera, el MES protege un ritmo; en una planta como Bertolini, no hay ritmo que proteger, porque no hay repetición. Lo que hay, en cambio, es una cadena de dependencias, y el trabajo del sistema es saber qué eslabón es portante. El marco es un eslabón. La caja de cambios es un eslabón. La aprobación del cliente de los dibujos eléctricos es un eslabón. La grúa que levanta el marco hacia la bahía es un eslabón, y está reservada para un día específico, y si el marco no está, la grúa tampoco está, porque va a otro trabajo.

La disciplina que nombra esto es la cadena crítica, que Eliyahu Goldratt describió a finales de los años 1990 como una aplicación de su teoría de restricciones a la gestión de proyectos. La idea es simple e incómoda. Cada tarea en un plan de proyecto lleva un margen de seguridad oculto, porque la persona que la estima sabe que las cosas salen mal y rellena la estimación. Cuando las tareas están encadenadas, los márgenes no se suman a seguridad; se suman a retraso, porque una tarea que termina temprano es seguida por una tarea que comienza tarde, y el margen se consume por el espacio entre ellas en lugar de por el trabajo. El método de la cadena crítica extrae los márgenes de las tareas individuales y los coloca en un solo búfer al final de la cadena, y luego gestiona el búfer como un número: cuánto se ha consumido, por quién y por qué.

Para la máquina 214, la cadena crítica va desde la liberación de los dibujos a través de la fabricación, el ensamblaje y la prueba de aceptación en fábrica. El marco está en ella, y el marco no tiene holgura, que es una forma educada de decir que cualquier día que el marco llegue tarde es un día que la máquina llega tarde.

![Diagrama](../../assets/diagrams/d16-project-phases.ES.svg)

Lo otro que es diferente aquí es el documento. En una planta que fabrica mil piezas idénticas, el dibujo es una referencia. En una planta que fabrica una sola máquina, el dibujo es el producto, y la máquina es el dibujo hecho físico. Así que la documentación no es papeleo alrededor del trabajo; es el trabajo. Hay 1,900 dibujos para la máquina 214, y cada uno tiene una revisión, y la revisión en el piso de la planta debe ser la revisión en la oficina, o un hombre perforará un agujero donde el diseño anterior tenía un saliente.

Eso es lo que es un cambio de ingeniería: una decisión de hacer el dibujo diferente, tomada después de que el trabajo ha comenzado. Llega como un ECN, un aviso de cambio de ingeniería, con un número, una razón y una efectividad, y la efectividad es la parte difícil. Un cambio que es fácil en la semana dos es costoso en la semana nueve, porque para la semana nueve el material ya está cortado. El trabajo del sistema es saber, para cada cambio, qué piezas físicas toca y cuáles no, y hacer que la respuesta sea cierta en el piso antes de que sea cierta en la pantalla.

Y lo último es el número de serie. La máquina 214 es una unidad con una sola historia, y la historia es el registro as-built: cada subconjunto, cada prueba, cada no conformidad, cada retrabajo, cada certificado, vinculado al número y guardado durante veinte años, porque el cliente venderá bandejas durante veinte años y llamará a Bertolini cada vez que algo chirríe.

## La fundición en Módena

El teléfono suena a las 9:20, y es Bassi, quien posee la fundición en Módena, y tiene sesenta y un años y ha estado fundiendo para Bertolini durante diecinueve años.

—Sofia. El marco se ha agrietado en el molde.

—Dilo de nuevo.

—Se agrietó durante el enfriamiento. Una grieta por calor, en la tercera pata. No es una grieta pequeña, es una pata. Tenemos que rehacer el patrón y volver a verter. Tres semanas.

—Bassi, la máquina está en el salón. La bahía está vacía. La grúa está reservada para el jueves.

—Lo siento. Tres semanas.

Ella cuelga el teléfono y se queda de pie en el pasillo con la mano aún sobre él. Tres semanas en un proyecto de noventa días es un tercio del proyecto. Hace la aritmética que todo gerente de proyectos hace en los primeros diez segundos, que es la aritmética de la cláusula de penalización: 2 por ciento del valor del contrato por semana de retraso, con un tope del 10 por ciento. Dos por ciento de €9.4 millones es €188,000 a la semana, y tres semanas son €564,000, y eso antes de que nadie cuente la línea del cliente inactiva en un campo en Baviera.

Klaus Wagner está en el salón cuando ella regresa. Wagner es el ingeniero residente del cliente, enviado desde Baviera durante la duración de la construcción, y tiene una oficina del tamaño de un armario junto al salón de ensamblaje y la costumbre de aparecer exactamente en el momento equivocado, que es su trabajo.

—¿El marco? —dice.

—Grieta por calor. Tres semanas.

Wagner mira la bahía tres por un rato. No es un hombre teatral, y no dice nada sobre penalizaciones, porque no tiene que hacerlo.

—Entonces llegamos tarde —dice.

—Entonces llegamos tarde —dice Bertolini—, a menos que no lleguemos.

A las 9:24, mientras los dos siguen de pie junto al rectángulo de tiza, el agente llama al móvil de Wagner. Llama al ingeniero del cliente y no al gerente de la planta, porque la primera decisión que debe tomarse es la del cliente. En los cuatro minutos desde la llamada de Bassi, ha hecho cinco cosas: ha confirmado el retraso por escrito con la fundición, ha reconstruido la secuencia de ensamblaje alrededor del marco faltante, ha calculado lo que la nueva secuencia hace a la prueba de aceptación en fábrica, ha abierto una segunda fuente para fundiciones, y ha redactado el cambio que el retraso hace posible.

La re-secuenciación es la parte que importa y la parte que es difícil de explicarle a alguien que no ha construido una máquina. El ensamblaje de la 214 estaba planeado como una secuencia: marco primero, luego el tren de transmisión, luego los gabinetes eléctricos, luego los hidráulicos, luego los protectores, luego la prueba. Con el marco faltante, el primer paso no puede comenzar, y un plan que respete la secuencia se detiene. Pero la secuencia no es el único orden en que se puede hacer el trabajo. Los gabinetes eléctricos se pueden construir y cablear en el banco, porque se atornillan al marco al final. La unidad de potencia hidráulica se puede ensamblar y probar en su propio patín. Los paneles protectores se pueden cortar y pintar. Lo que no se puede hacer es la alineación del tren de transmisión, que necesita que el marco esté allí y esté nivelado.

Así que el agente no detiene el proyecto. Mueve 340 horas de trabajo fuera de la cadena crítica y hacia el banco, donde pueden ejecutarse en paralelo con la fundición, y deja la alineación y el ensamblaje final donde están, al final, esperando el marco. El efecto en la fecha de la prueba no es de tres semanas. Son nueve días, porque nueve días es la cantidad de trabajo que realmente no se puede mover.

A las 9:41 abre una segunda fuente. Hay una fundición en Brescia, Corradi, que ya ha fundido para Bertolini antes y tiene capacidad en julio, y el agente le envía los dibujos para los próximos tres marcos de esta familia, no el de Módena, y pide una cotización y una fecha. La cotización regresa a €7,000 más por marco. Ese es el precio de no tener un único punto de falla, y es un precio que se ve diferente el día en que el único punto falla.

A las 10:05 abre el ECN-311. El soporte del cojinete en el extremo de transmisión ha sido objeto de una larga discusión entre el departamento de ingeniería de Bertolini y el del cliente, porque el diseño original tiene un modo de vibración en la parte superior del rango de velocidad, y la solución es un soporte más pesado que habría requerido remecanizar el marco. El marco se está recasteando de todos modos. El cambio se puede hacer por el costo de una revisión de dibujo y un nuevo patrón, en lugar del costo de un retrabajo.

Wagner toma la llamada de pie en el salón, y hace tres preguntas, y la tercera es la que importa.

—Si aceptamos nueve días, ¿qué le digo a mi junta?

—Diles que la prueba es el veintiuno de junio y la entrega es el veintiséis, que es la fecha del contrato, porque usaremos la holgura en la fase de envío e instalación. Y diles que el soporte del cojinete está revisado, y que el modo de vibración se ha ido, sin costo.

Hay una pausa en la línea, y Bertolini, que está observando el rostro de Wagner, ve el momento en que la aritmética cae. Nueve días en la prueba, cero días en la entrega, y un defecto arreglado gratis es una mejor historia que tres semanas de retraso y un problema de vibración descubierto en Baviera.

—Envíame el hito revisado por escrito —dice Wagner—. Hoy.

## Lo que el diagrama de Gantt habría dicho

Un MES tradicional habría hecho lo que hacen los sistemas de proyectos, que es colorear la barra de rojo.

A las 9:20, la tarea del marco se habría movido, la fecha de finalización se habría deslizado, y cada tarea dependiente se habría deslizado con ella, y el diagrama de Gantt habría mostrado una cascada de barras rojas que terminan en una prueba de aceptación en fábrica tres semanas más tarde de lo planeado. Eso no es nada. Una cascada de barras rojas es una declaración verdadera sobre el plan, y es la declaración que un gerente de proyectos necesita para empezar a trabajar.

Pero el gráfico habría sido una imagen de la consecuencia, no una propuesta sobre la causa. No habría sabido que 340 horas del ensamblaje podrían moverse al banco, porque ese conocimiento vive en el enrutamiento y en las cabezas de los ajustadores, y el enrutamiento en el sistema decía *marco primero*. No habría llamado a la fundición en Brescia, porque la fundición es un registro de proveedor, no una decisión. No habría abierto el ECN, porque el ECN es una conversación entre dos departamentos de ingeniería. Y no habría llamado a Wagner, porque el ingeniero del cliente es una persona, y el sistema no tenía teléfono.

Así que la gerente de proyectos habría regresado del salón, habría mirado las barras rojas, y habría empezado a llamar por teléfono. Habría pasado dos días por teléfono: con la fundición, para ver si tres semanas podían ser dos; con el cliente, para pedir una extensión; con su propio gerente de producción, para ver si la bahía podía usarse para otra cosa mientras tanto. Dos días no es una exageración; es lo que produce la aritmética de un proyecto como este, porque cada llamada tiene que prepararse, y cada respuesta cambia el plan, y el plan tiene que ser redibujado antes de la siguiente llamada.

Al final de los dos días, habría obtenido la mayor parte de lo que el agente obtuvo en cuarenta y cinco minutos, y lo habría obtenido más tarde, y el retraso habría sido de tres semanas en lugar de nueve días, y la penalización habría sido de €564,000, y el soporte del cojinete seguiría siendo el antiguo.

Aquí está el registro.

```
09:22:14  marco FC-214-01: grieta por calor en la fundición; la fundición cotiza 21 días
09:22:40  cadena crítica: holgura del marco 0; FAT W11 expuesta; penalización 564k
09:23:05  acción: 340 h de ensamblaje movidas al banco; secuencia de bahía 3 reconstruida
09:23:31  acción: FAT del 12 de junio al 21 de junio; entrega del 26 de junio mantenida con holgura de envío
09:24:02  llamada: Wagner, 6 min 20 s; hito revisado propuesto, por escrito a seguir
09:41:10  segunda fuente: Corradi, Brescia; marcos 2 a 4 a +7k cada uno
10:05:22  ECN-311 abierto: soporte de cojinete rev C; cambio de patrón, sin retrabajo
```

Siete líneas, y las dos primeras son la situación y las últimas cinco son la respuesta. Una persona que las lea al final del día puede reconstruir toda la decisión, que es la prueba que aplicaría a cualquier registro.

La objeción aquí es diferente de las de los capítulos anteriores, y proviene del departamento de ingeniería. Un sistema que re-secuencia el ensamblaje, califica una segunda fundición y abre un cambio de ingeniería en la primera hora es un sistema que está tomando tres decisiones que pertenecen a tres personas diferentes. El gerente de producción es dueño de la secuencia. El gerente de compras es dueño de la segunda fuente. El ingeniero jefe es dueño del ECN. ¿Qué le da a un agente el derecho de tocar las tres?

Nada, a menos que el sobre lo diga, y el sobre en Bertolini está escrito de una manera que vale la pena describir porque es el más conservador de este libro. El agente puede re-secuenciar el trabajo dentro del salón siempre que no cambie una fecha de prueba o una promesa al cliente; esa es la autoridad delegada del gerente de producción, ejercida cada hora. Puede solicitar una cotización a un proveedor aprobado pero no hacer un pedido por encima de €25,000; los marcos de Corradi fueron enviados al gerente de compras a las 11:00 con una recomendación adjunta. Y puede abrir un ECN pero no aprobar uno; el ECN-311 fue enviado al ingeniero jefe a las 10:40, y él lo firmó a las 14:20 después de cambiar una tolerancia.

Lo que el agente hizo en la primera hora no fue decidir tres cosas. Preparó tres decisiones, en la forma en que cada propietario podía tomarlas, e hizo la parte que es trabajo puro: la aritmética de la nueva secuencia, los dibujos para la cotización, el borrador del cambio. Las decisiones las toman personas, el mismo día, a las horas en que las habrían tomado de todos modos. La diferencia es que se toman el lunes en lugar del miércoles.

## La aritmética de tres semanas

La cláusula de penalización es la aritmética más fácil del libro, y vale la pena hacerla lentamente porque explica por qué los gerentes de proyectos envejecen.

El contrato es de €9.4 millones. La cláusula dice el 2 por ciento del valor del contrato por cada semana de retraso, con un tope del 10 por ciento. El 2 por ciento de €9.4 millones es €188,000, y tres semanas son €564,000. El tope es de €940,000, así que un retraso de tres semanas está dentro del tope y no hay alivio en ello: el cliente toma el dinero y el proveedor toma la pérdida.

En contra de eso, la re-secuenciación cuesta €38,000 en horas extra, porque el trabajo en el banco tiene que hacerse por las noches para mantener a los ajustadores libres para el marco cuando llegue, y €11,000 en flete urgente, porque dos componentes comprados tienen que ser volados en lugar de enviados. Eso son €49,000, y recupera nueve días de la fecha de la prueba y las tres semanas de la fecha de entrega.

La segunda fundición cuesta €7,000 más por marco, y hay cuatro marcos en la familia de máquinas, así que €28,000 por máquina, y elimina la condición que produjo la crisis. Si eso es barato o caro depende de la frecuencia con que una fundición agrieta una fundición de cinco toneladas, y la respuesta en Bertolini fue una vez en diecinueve años, lo que suena a nunca hasta que eres el proyecto donde ocurrió la vez.

Y luego está el número que nunca aparece en el contrato: la línea del cliente. La máquina llena ocho mil bandejas por hora, y la planta en Baviera es un campo con una losa encima, y cada semana que la máquina llega tarde es una semana que el lanzamiento del cliente se mueve, y un lanzamiento que se mueve cuesta dinero que ninguna cláusula de penalización recuperará jamás. Por eso Wagner no grita por los €564,000. No está protegiendo la penalización. Está protegiendo una fecha que ya le ha prometido a alguien más.

## Cuatro millones de ladrillos

La cúpula de Santa María del Fiore en Florencia es la cúpula de mampostería más grande jamás construida, y se construyó sin lo que todos asumían que una cúpula necesitaba.

Filippo Brunelleschi la comenzó en 1420 y la terminó en 1436, y tiene cuarenta y cinco metros de ancho en la base y se eleva a una altura que ningún centrado, ningún andamio de madera, podría haber alcanzado desde el piso de la catedral. La forma convencional de construir un arco o una cúpula es construir un marco de madera debajo, colocar la piedra sobre el marco y quitar el marco cuando el mortero haya fraguado. Para la cúpula de Florencia, ese marco habría requerido un bosque y una fortuna, y Brunelleschi no lo construyó. Construyó la cúpula en cursos de piedra colocados en un patrón de espina de pez, cada curso sosteniendo al que está encima y siendo sostenido por el que está debajo, y construyó dos capas, una interna y una externa, unidas entre sí por nervios, de modo que todo era una cadena de dependencias en la que cada elemento estaba sostenido por los elementos a su alrededor.

Cuatro millones de ladrillos, más o menos, y ni uno solo podría colocarse en el orden incorrecto. La cúpula es un proyecto, no un producto: tiene una cadena crítica, y la cadena pasa por los cursos, y si un curso llega tarde, todo espera, porque el curso siguiente no tiene nada sobre qué apoyarse.

Los hombres que la construyeron entendieron algo que el diagrama de Gantt redescubrió cinco siglos después: en un proyecto, la secuencia es el producto. No se puede paralelizar la colocación de un curso, pero se puede paralelizar casi todo lo demás, y el arte está en saber cuál es cuál. Brunelleschi pasó años antes de que se colocara el primer ladrillo en modelos, en dibujos y en discusiones con los guardianes de la catedral, y las discusiones eran sobre la secuencia, porque la secuencia era lo único que podía fallar.

La máquina 214 es una cúpula con un número de serie. El marco es el curso que debe estar allí antes de que se pueda colocar el siguiente, y los gabinetes eléctricos son las piedras que se pueden cortar y labrar en el patio mientras el curso espera. La diferencia es que Brunelleschi no tenía teléfono, ni fundición en Brescia, ni forma de saber a las nueve de la mañana que la fundición se había roto, ni forma de mover 340 horas de trabajo a un banco en la misma hora. Tenía un modelo y una cadena de dependencias y una vida, y los usó lo suficientemente bien para terminar.

Bertolini también tiene un modelo, y está en la nube, y conoce el enrutamiento, la holgura, la cláusula de penalización y el número de teléfono del ingeniero del cliente. Eso no es lo mismo que ser Brunelleschi. Es lo mismo que tener un secretario muy bueno que nunca duerme, y en un negocio de proyectos el secretario es donde está el dinero.

La prueba de la 214 ocurre el 21 de junio, y la máquina se envía el 26 de junio, y el lanzamiento del cliente no se mueve. En el salón, la bahía tres está vacía durante otras tres semanas y luego no lo está, y la grúa regresa un jueves, y el marco entra, y los ajustadores hacen en nueve días lo que el plan les había dado tres semanas para hacer, porque el trabajo en el banco ya está hecho.

Algunos talleres hacen una máquina al año. Otros hacen todo una vez, en lotes de uno, en máquinas que ya están reservadas, para clientes que lo necesitan el viernes.

Officine Valli, en Brescia, tiene catorce trabajos en su cola y cinco máquinas, y a las 10:20 de un martes por la mañana, una de ellas pierde su husillo.
