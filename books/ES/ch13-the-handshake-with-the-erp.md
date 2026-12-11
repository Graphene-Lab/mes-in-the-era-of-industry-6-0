# Capítulo 13 --- El apretón de manos con el ERP

Paolo Valli está de pie frente a la pantalla en la oficina sobre la tienda en Officine Valli, en Brescia, con una taza de café en una mano y una impresión en la otra. Son las 7:10 de un lunes de noviembre, y está haciendo lo que los dueños de talleres de trabajo hacen los lunes por la mañana: reconciliar las historias que no coinciden.

La primera historia está en Odoo. Hay nueve órdenes de fabricación abiertas, tres de ellas para el mismo cliente, un constructor de hornos industriales en Parma. La segunda historia está en la impresión, que es una lista de picking del viernes por la tarde, y dice que la carcasa de cojinete para el trabajo 4471 fue recibida y guardada. La tercera historia está en el estante, donde hay doce carcasas de cojinete y la lista de picking dice cuarenta, y la discrepancia no es un misterio: la recepción fue registrada el viernes a las 16:40, cuando llegó el camión, y el material todavía estaba en el pallet junto a la puerta porque el conductor de la montacargas se había ido a casa.

En esto, una cuarta historia llega por correo electrónico a las 7:12. El cliente en Parma ha adelantado una fecha de entrega una semana, porque una línea en su propia planta se ha retrasado y necesitan el patín antes de lo que pensaban. El correo electrónico es cortés y no es una solicitud.

Y una quinta historia ya está en Odoo, ingresada el viernes por el técnico de mantenimiento: el centro de mecanizado de cinco ejes está reservado para un servicio de husillo el jueves de ocho a dos.

Cinco historias, ninguna falsa, y un hombre con una taza de café. Esta es la condición ordinaria del límite entre el ERP y la planta, y ha sido la condición ordinaria desde que el primer sistema MRP imprimió su primer informe de excepciones en la década de 1970.

El agente lee las cinco en unos cuatro segundos, porque cuatro de ellas están en la misma base de datos y la quinta es un correo electrónico que ha sido analizado en una solicitud de cambio. Luego hace lo que una persona hace con una pizarra y un teléfono, y lo hace en una forma que Paolo puede verificar.

Propone una nueva secuencia. El trabajo 4471 se mueve al miércoles, lo cual es posible porque las carcasas de cojinete pueden ser guardadas para las nueve y el centro de cinco ejes está libre hasta el jueves. El trabajo 4468, que iba a ejecutarse en el centro de cinco ejes el jueves por la mañana, se mueve al centro de tres ejes, porque su tolerancia lo permite y el montaje ya está cargado. El trabajo 4473, que es aquel sobre el cual el cliente en Parma no preguntó, se retrasa dos días, y el agente lo dice explícitamente, con el nombre del cliente y la cláusula de penalidad, porque una propuesta que oculta su costo no es una propuesta.

Luego hace algo que he llegado a considerar como la marca de un sistema que ha sido construido adecuadamente. Dice lo que no puede decidir. El retraso en el 4473 toca una promesa dentro de la ventana de catorce días, y el sobre en Officine Valli dice que una promesa dentro de catorce días le pertenece a Paolo. Así que el agente propone, valora el retraso en cuatrocientos euros de buena voluntad y una llamada telefónica, y espera.

Paolo lee la propuesta durante unos noventa segundos. Acepta los primeros dos movimientos, rechaza el tercero, y escribe una razón: el cliente en el 4473 es aquel que paga a los treinta días y nunca se queja, y Paolo preferiría absorber dos días de horas extra antes que hacer esa llamada. El rechazo se registra con su nombre y su razón, y la próxima vez que el agente vea un conflicto similar sabrá que este cliente vale la pena protegerlo.

Ese es el apretón de manos. No un tubo, no un lote nocturno, no una especificación de interfaz en un carpeta. Una propuesta, un costo, una decisión y un registro.

## Lo que Odoo realmente tiene

El ERP en esta escena es Odoo, que fue fundado en 2005 por Fabien Pinckaers, comenzó su vida bajo otro nombre, y ha pasado veinte años convirtiéndose en el ERP que los fabricantes pequeños y medianos realmente instalan. Es de código abierto en su edición comunitaria y modular de una manera que importa para este capítulo: las funciones de fabricación no son un monolito sino un conjunto de aplicaciones que pueden instalarse juntas o por separado.

El núcleo es la aplicación de Fabricación, y está organizada alrededor de los objetos que un taller realmente usa. Una orden de fabricación es la instrucción para fabricar una cantidad de un producto para una fecha, y es la unidad de la que todo lo demás depende. Una lista de materiales es la lista de componentes y operaciones que la orden consume, y Odoo las soporta en varios niveles, incluidos kits que se ensamblan en la entrega en lugar de en el taller. Un centro de trabajo es un recurso con una capacidad y un costo, y una orden de trabajo es una operación de una orden de fabricación asignada a un centro de trabajo, con una duración y una secuencia. La aplicación Shop Floor es la vista de tableta de esas órdenes de trabajo, donde un operador registra un inicio, una pausa, una cantidad y un desecho, y donde ocurre el seguimiento del tiempo. El Programa Maestro de Producción es el plan grueso que se sitúa por encima de las órdenes y responde a la pregunta de cuánto de qué, en qué semana.

Alrededor del núcleo, cuatro aplicaciones más importan aquí. Calidad tiene puntos de control, controles de calidad y alertas de calidad: un punto de control es un paso en el proceso donde debe ocurrir un control, un control es la medición, y una alerta es lo que el sistema hace cuando la medición falla. Mantenimiento conserva el plan preventivo y las solicitudes, que es de donde vino el servicio de husillo del jueves. PLM conserva el lado de ingeniería, con órdenes de cambio de ingeniería que conectan una revisión de un dibujo con el producto y la lista de materiales. Y Código de barras es la aplicación que convierte un escáner portátil en una interfaz, que en un taller de trabajo es a menudo la diferencia entre un registro que existe y un registro que se escribe en una tarjeta al final del turno.

Dos cosas más pertenecen a esta lista, y una de ellas es una pequeña broma que Odoo le juega a toda la industria. La primera es la caja IoT, un dispositivo pequeño que conecta máquinas y balanzas a Odoo, y que la propia documentación de Odoo archiva bajo el encabezado MES. Eso no es una afirmación de que Odoo sea un sistema de ejecución de fabricación en el sentido de este libro. Es una admisión de que el límite es donde está el trabajo, y que una empresa que vende un ERP eventualmente será requerida para alcanzar la máquina, y lo alcanzará con una caja.

La segunda es que todo esto es una sola base de datos, y ese es el hecho que hace posible el apretón de manos. La orden, la lista de materiales, el centro de trabajo, la ventana de mantenimiento, el stock, el costo y el cliente están en las mismas tablas, y los eventos de la planta pueden unirse a ellas sin un proyecto de integración. Cuando el agente propone mover el trabajo 4471 al miércoles, no está reconciliando dos sistemas. Está leyendo un sistema y un estante.

## Hacia abajo y hacia arriba

La interfaz entre el ERP y la planta tiene un vocabulario, y el vocabulario es más antiguo que la mayoría del software que lo usa.

ISA-95, publicado en 2000 y estandarizado internacionalmente como IEC 62264, define los objetos que cruzan el límite entre el Nivel 3, donde viven las operaciones de fabricación, y el Nivel 4, donde vive la empresa. Una orden de producción va hacia abajo. Un programa de producción va hacia abajo. Un desempeño de producción sube, con las cantidades, los tiempos, los consumos, el desecho y los resultados de calidad. Un lote de material va hacia abajo como una promesa y sube como un hecho. El estándar es seco y vale la pena leerlo, porque resuelve argumentos que de otro modo se repiten cada seis meses: una orden no es un programa, un consumo no es un desecho, y una orden de trabajo no es un centro de trabajo.

Existe una forma XML de ese vocabulario, llamada B2MML, mantenida por MESA International, que codifica los objetos ISA-95 como esquemas para que dos sistemas puedan intercambiar una orden sin una reunión. La mayoría de las integraciones modernas no usan B2MML directamente; usan una API REST y JSON, y el vocabulario sobrevive en los nombres de campo. Lo que importa no es el sobre. Es que ambos lados estén de acuerdo en qué es una orden y cuándo deja de serlo.

Hacia abajo, el tráfico es pequeño y es principalmente intención: órdenes, cantidades, fechas, prioridades, la lista de materiales, el enrutamiento, la especificación del cliente, el estándar de costos. Hacia arriba, el tráfico es grande y es principalmente evidencia: qué se consumió, qué se produjo, qué se desechó, cuándo se detuvo la máquina, qué operador había iniciado sesión, qué parámetros se registraron, qué control aprobó o falló, y cuánto costó todo.

El mecanismo que lo transporta es una API, y la forma en que el agente usa esa API es la parte de este capítulo que pondría frente a un auditor.

El agente no escribe en la base de datos. No tiene conexión SQL, no tiene credenciales para el servidor de base de datos, y no tiene capacidad para insertar una fila. Se autentica como un usuario con nombre --- un usuario creado para él, con un nombre que dice lo que es, y un conjunto de derechos de acceso que una persona otorgó deliberadamente --- y presenta un token en cada llamada. En una implementación donde Odoo está respaldado por una puerta de enlace de API, ese token es un JWT, un JSON Web Token, firmado por la puerta de enlace y de vida corta, para que un token robado expire en minutos. En una implementación donde el agente habla con Odoo directamente, el token es la clave API que Odoo emite para ese usuario en sus versiones recientes, presentada como un token portador en cada solicitud. De cualquier manera, el efecto es el mismo: cada llamada llega a Odoo como una solicitud de un usuario, y Odoo aplica las reglas que la empresa ha escrito para ese usuario.

Esa última frase es todo el argumento, y merece ser desglosada. Cuando el agente registra un consumo de cuarenta carcasas de cojinete contra el trabajo 4471, Odoo hace lo que hace para un ser humano que registra el mismo consumo. Verifica que el usuario pueda escribir en esa orden. Verifica que la ubicación tenga el stock. Crea el movimiento de stock, actualiza la valoración y escribe el asiento contable si la empresa está configurada para hacerlo. Aplica las reglas multi-empresa si el grupo tiene más de una entidad legal. Y escribe una línea en el rastro de auditoría con el nombre del usuario y la hora.

Una escritura directa en la base de datos no hace nada de eso. Establece un número en una columna, y el número ahora es verdadero en la base de datos y falso en todas partes: el stock está mal, la valoración está mal, el asiento contable no existe, y el rastro de auditoría dice que algo cambió, si es que dice algo. He visto una planta donde una integración escribió consumos directamente durante dos años, y el inventario de fin de año estaba fuera por una cantidad que tomó a tres personas seis semanas encontrar, y la causa fue una regla de redondeo que Odoo aplica y la integración no.

![Diagrama](../../assets/diagrams/d13-erp-boundary.ES.svg)

## Las partes que se pueden reemplazar

El apretón de manos no es un programa. Es un conjunto de servicios con un contrato cada uno: la puerta de enlace de API que autentica al agente, el historiador que responde lo que la planta midió, el motor de documentos que convierte una orden en un PDF, el puente de voz que convierte una llamada en una transcripción, la instancia de Odoo que posee la transacción. Cada uno de ellos puede ser reemplazado sin reescribir a los demás, y eso es lo que la componibilidad significa en la práctica. También es por lo que la palabra microservicio no es una moda en este capítulo: un servicio es lo suficientemente pequeño para ser entendido, reemplazado y probado por una persona, y el contrato entre dos servicios es lo único que tiene que mantenerse estable.

La interoperabilidad es la misma idea vista desde afuera. La planta no compra un monolito y se adapta a él; mantiene Odoo para el dinero, el historiador para el proceso, el motor de documentos para la ley, y le pide al agente que los componga. La composición es el producto. Los servicios son las partes.

## Los tres dueños

Las disputas del límite son siempre las mismas tres, y la tabla es la forma más corta de resolverlas.

| Objeto | El ERP posee | El MES posee | El agente posee |
|---|---|---|---|
| Orden | La promesa comercial: cantidad, precio, fecha, cliente, términos | El enrutamiento y las operaciones que la satisfarán | La elección de qué orden se ejecuta a continuación cuando dos no pueden ambas |
| Consumo | El movimiento de stock, la valoración, el costo | El material realmente tomado, por lote, en la máquina | La sustitución cuando el lote especificado no está ahí |
| Desecho | La consecuencia financiera y la nota de crédito | El evento, el código de razón, la cantidad, la evidencia | La decisión de detener, retrabajar o aceptar, dentro del sobre |
| Programa | La fecha que se le prometió al cliente | La secuencia que se puede ejecutar esta semana | El redibujo cuando la realidad no está de acuerdo |
| Calidad | La especificación y la liberación | La medición y el registro de desviación | La retención, cuando un parámetro sale de la banda |
| Costo | El estándar, el real, la variación | Las horas, los consumos, el tiempo de inactividad | El intercambio entre dos costos, con precio |
| Registro | Retención y la entidad legal | La genealogía tal como construida | El ensamblaje del documento y la solicitud de firma |

Lee las tres columnas de izquierda a derecha y la regla aparece sin ser declarada. El ERP posee la transacción. El MES posee el evento. El agente posee la decisión entre ellos.

Una transacción es una cosa que tiene una consecuencia financiera y una identidad legal: una orden, una factura, un movimiento de stock, un pago. Pertenece al ERP porque el ERP es donde se cuenta el dinero y donde mira el auditor, y porque una transacción que existe en dos sistemas es una transacción que eventualmente se contará dos veces.

Un evento es una cosa que sucedió en un lugar y un tiempo: una máquina arrancó, un lote se cargó, un control falló, un pallet se envolvió. Pertenece al MES porque el MES es donde está el reloj de la planta, y porque la resolución del evento es más fina que la resolución de la transacción. El ERP no necesita saber que el horno se desvió durante nueve minutos. Necesita saber que la orden se completó el viernes y costó lo que costó.

Una decisión es una cosa que tiene una razón: ejecutar esto antes que aquello, retener este lote, llamar a este cliente, sustituir este lote. Pertenece al agente, porque el agente es el único de los tres que puede ver la transacción, el evento y la razón al mismo tiempo, y porque una decisión que no se registra en ninguna parte es una decisión que se tomará de nuevo, peor, por alguien que no sabe que se tomó antes.

Las disputas se disuelven cuando preguntas cuál de los tres es un objeto dado. El programa es el caso clásico. El ERP posee la fecha, porque la fecha es una promesa con un precio adjunto. El MES posee la secuencia, porque la secuencia depende de un montaje, una herramienta y una máquina que el ERP nunca ha visto. El agente posee el redibujo, porque el redibujo es una decisión que intercambia una contra la otra, y el intercambio debe ser hecho por algo que pueda ver ambos lados y explicarse después. Una planta que deja que el ERP posea la secuencia obtiene un plan que es comercialmente correcto y físicamente imposible. Una planta que deja que el MES posea la fecha obtiene una promesa que el piso de la tienda se hizo a sí mismo.

## La objeción sobre el oficinista

La objeción es la que recibo de cada arquitecto de integración, y se entrega con el cansancio particular de una persona a quien le han pedido hacer hablar a dos sistemas durante veinte años.

*Si el agente actúa como un usuario a través de una API, has construido el oficinista de entrada de datos más caro de la historia. Escribe a la velocidad de un endpoint REST. No puede hacer nada que una persona con un inicio de sesión no pudiera hacer. Y cuando la API no tiene el endpoint que necesitas --- y nunca lo tiene --- pasarás tres meses escribiendo un módulo para agregar uno. ¿Por qué no escribir directamente en la base de datos y listo?*

La primera mitad es cierta y no es un insulto. Un oficinista es exactamente lo que el agente es en el límite, y un buen oficinista vale mucho. El valor no está en el tecleo. Está en el hecho de que el tecleo ocurre en el momento del evento, con la evidencia adjunta, en el orden correcto, sin ser olvidado un viernes por la tarde.

La segunda mitad es donde la objeción se vuelve útil. La API es más lenta que una escritura en la base de datos, y es más estrecha, y a veces le falta la única llamada que necesitas. Eso es un costo real, y la respuesta no es evitarla. La respuesta es que el endpoint faltante es una decisión que el proveedor aún no ha tomado, y la forma de obtenerlo es un módulo, un controlador, o una conversación con el proveedor, todo lo cual deja las reglas intactas. Un desvío deja las reglas atrás, y las reglas son la empresa.

Hay una tercera cosa que decir, y es sobre la responsabilidad. Cuando el agente escribe a través de la API, el rastro de auditoría dice que un usuario con nombre hizo una cosa con nombre en un momento con nombre. Cuando una integración escribe en la base de datos, el rastro de auditoría dice que un proceso se ejecutó, y el proceso no tiene un nombre que un tribunal acepte. Una fábrica que no puede decir quién cambió la cifra de stock no ha automatizado nada. Ha eliminado a una persona de un registro.

El límite honesto es este: un agente con una cuenta de usuario es un usuario, y a un usuario se le puede dar demasiado. La disciplina es crear la cuenta con los derechos mínimos que las herramientas necesitan, revisar esos derechos cuando las herramientas cambian, y tratar la contraseña de la cuenta como un secreto con una fecha de rotación, que es la misma disciplina que una empresa aplica a un administrador humano y aplica menos confiablemente a un robot. El sobre de un capítulo anterior tiene una línea para esto: lo que el agente puede hacer sin preguntar. Los derechos de acceso son la forma técnica de esa línea, y deberían ser escritos por la misma persona que escribió el sobre.

## El límite como contrato

Una integración, al final, es un contrato, y un contrato tiene tres partes.

Tiene un vocabulario: las palabras que ambos lados usan para los objetos que cruzan, definidas una vez, con una unidad y una dirección. Orden, operación, consumo, desecho, costo, lote, liberación. Un contrato cuyo vocabulario es ambiguo es un contrato que será litigado, y el litigio se llama una reunión de reconciliación.

Tiene un reloj: el momento en que cada lado es autoritativo. El ERP es autoritativo para la fecha hasta que el MES informe una finalización; después de eso, el MES es autoritativo para lo que se hizo, y el ERP es autoritativo para lo que costó. Un contrato sin un reloj produce dos sistemas que cada uno tiene razón y no están de acuerdo.

Y tiene un rastro de auditoría: un registro de qué cruzó, cuándo, en qué dirección, y bajo cuya autoridad. No un archivo de registro que se rota en siete días. Un registro con la retención que la regulación requiere, unido a la orden a la que pertenece, para que la pregunta *por qué esta factura dice 23,760* pueda ser respondida siguiendo el rastro hasta la nota de entrega y el registro del lote y los nueve minutos en que la línea se ralentizó.

Paolo acepta el plan a las 7:31. Las carcasas de cojinete se guardan a las 8:05, que es cuando llega el conductor de la montacargas, y el agente nota el movimiento de stock y confirma que el trabajo 4471 puede comenzar el miércoles. El cliente en Parma recibe una confirmación a las 8:12, por correo electrónico, con la nueva fecha. El servicio de husillo del jueves se queda donde estaba, y la máquina de tres ejes recibe un trabajo que no esperaba, y el montaje se carga el martes por la tarde porque el agente lo movió allí.

Nada de esto es dramático. Es un lunes por la mañana en un taller de trabajo con nueve órdenes y cinco máquinas, y la diferencia entre este lunes y los lunes anteriores es que las cinco historias se reconciliaron en veintiún minutos por una persona con una taza de café, en lugar de dos horas por una persona con una pizarra, y que la razón del rechazo en el 4473 está escrita y estará allí la próxima vez.

La anatomía está completa. La nube guarda los datos, la herramienta le da manos al agente, los datos tienen una forma, el ciclo corre a la velocidad de la planta, la voz llega a las personas, el papel se hace solo, y el ERP y la planta se dan la mano en un límite que ambos pueden defender.

Lo que queda es ver el cuerpo entero en movimiento, en diez fábricas, en diez formas de producción, en diez mañanas cuando lo inesperado llegó. La primera de ellas es una vidriera en la provincia de Bérgamo, a las 03:12, con un horno que ha comenzado a desviarse.
