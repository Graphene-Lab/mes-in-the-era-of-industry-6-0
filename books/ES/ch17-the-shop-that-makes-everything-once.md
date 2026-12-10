# Capítulo 17 --- El Taller Que Hace Todo Una Sola Vez

El centro de mecanizado de cinco ejes en Officine Valli comienza a cantar a las 10:20 de un martes por la mañana, y luego deja de cantar.

Un centro de mecanizado a dieciocho mil revoluciones por minuto tiene un sonido que los hombres del taller pueden oír a través de sus protectores auditivos, un chillido alto y limpio que se sitúa por encima del ruido del refrigerante, los compresores y las otras cuatro máquinas. Gianni Boselli ha estado configurando esta máquina durante once años, y conoce ese chillido como un conductor conoce el sonido de su propio motor. A las 10:19 cambia: un aleteo, luego una aspereza, luego un chirrido que dura aproximadamente un segundo y medio. Él acciona el botón de retención de avance antes de que lo haga la máquina, y la herramienta se detiene en el corte, a medio camino de un bolsillo en un bloque de acero.

La alarma en la pantalla dice falla de orientación del husillo. Boselli abre la puerta, y hay un olor a aislamiento caliente y grasa quemada, que es el olor de un cojinete que acaba de decir la verdad. El husillo es el corazón de una máquina de cinco ejes, y no es una pieza que puedas cambiar como una broca. Es una unidad que sale de la cabeza sobre un palet, regresa a un especialista, y vuelve a casa semanas después, o se cambia por una unidad reconstruida si tienes suerte y el distribuidor tiene una.

Paolo Valli está en la oficina encima del taller cuando la máquina se detiene, y sabe que se ha detenido porque la oficina está más silenciosa. Él es dueño de Officine Valli desde hace veintidós años, y el taller son cinco máquinas y once personas y un almacén de herramientas y un patio con una montacargas, y fabrica piezas para las máquinas de otros: bloques hidráulicos, insertos de troquel, soportes, carcasas, las piezas de acero que sostienen otras piezas de acero. Hay catorce trabajos en la cola esta mañana, y dos de ellos están prometidos para esta semana.

Él baja las escaleras de dos en dos, lo cual a los cincuenta y seis no debería hacer, y se para junto a la máquina con Boselli y mira la alarma.

"¿Cojinete?", dice.

"Cojinete", dice Boselli.

"¿Cuánto tiempo?"

"Dos semanas si va a Milán. Cinco días si el distribuidor tiene una unidad reconstruida."

"¿Y si no tiene?"

"Entonces dos semanas."

Valli mira el tablero de la cola en la pared, que es una pizarra blanca con catorce filas de tiras magnéticas, y la pantalla en el escritorio junto a ella, que es el MES, y que conoce los mismos catorce trabajos de una manera diferente. La pizarra dice lo que los hombres creen. La pantalla dice lo que el sistema cree. Esta mañana, por una vez, están de acuerdo: el taller ha perdido su única máquina de cinco ejes, y cinco de los catorce trabajos no se pueden hacer en ningún otro lugar.

## Catorce Trabajos y Cinco Máquinas

Un taller de trabajos es la forma más antigua de manufactura que sigue siendo competitiva, y la menos comprendida por la industria del software.

La lógica es simple. Alguien necesita cuarenta piezas de algo, o tres, o una, y la cosa no es estándar, y el volumen no justifica una línea dedicada, y la tolerancia es lo suficientemente ajustada como para que no pueda ser hecha por cualquiera con un taladro y buen ojo. Así que el trabajo va a un taller que posee máquinas de propósito general y personas calificadas, y el taller lo hace, y luego hace algo completamente diferente, y luego hace algo más.

Ese es todo el negocio, y todo lo difícil se deriva de ello. Catorce trabajos en la cola significan catorce rutas diferentes. El trabajo 4509 va de la sierra al fresadora de tres ejes al taladro al rectificador a inspección. El trabajo 4512 va de la sierra al de cinco ejes, luego al electroerosión por hilo, luego a inspección. El trabajo 4518 necesita el de cinco ejes dos veces, una para cada cara, con un cambio de sujeción en medio. Las mismas cinco máquinas aparecen en casi todas las rutas, en un orden diferente, con una configuración diferente, para un cliente diferente, a una tolerancia diferente.

El impuesto sobre todo esto es el ajuste. Cambiar una máquina de un trabajo a otro significa cambiar la sujeción, las herramientas, el programa y los desplazamientos, y toma entre cuarenta minutos y tres horas dependiendo de cuánto tengan en común los dos trabajos. Un taller que ejecuta catorce trabajos a la semana y configura cada máquina para cada trabajo pasa un tercio de su vida configurando. Un taller que agrupa trabajos por familia de sujeción --- todos los trabajos que sostienen la pieza en el mismo tornillo de banco, todos los trabajos que usan la misma tumba --- gasta menos. La agrupación no es un detalle. Es la diferencia entre un taller que gana dinero y un taller que está ocupado.

La segunda dificultad es que el trabajo en proceso no es una línea. Es un esparcimiento. Hay canastas de piezas en el piso, en estantes, en el banco junto al rectificador, en la sala de inspección, en un palet junto a la puerta esperando el camión del cliente. Una pieza puede estar en cualquiera de esos lugares, y el único registro de dónde está puede ser una etiqueta escrita a mano, y la etiqueta puede estar equivocada. En una planta que fabrica un solo producto, el WIP es un número. En un taller de trabajos, el WIP es una geografía, y conocer la geografía es la mayor parte de la habilidad del programador.

La tercera dificultad es la que nadie nota hasta que un cliente llama. Cada trabajo lleva un paquete: el dibujo, el programa NC, el plan de inspección, el certificado de material. En un taller con catorce códigos en la cola, la revisión equivocada en la máquina no es un error administrativo; es una pieza desechada y una conversación. Y porque un cliente puede preguntar, dos años después, qué lote de acero se usó en las cuarenta piezas entregadas en marzo, el taller tiene que responder al nivel del trabajo, y a menudo del número de serie. La mayoría de los talleres de trabajos responden esa pregunta desde una carpeta. La carpeta funciona hasta que la persona que la llevaba se jubila.

La cuarta dificultad es que el cliente no está comprando un producto. El cliente está comprando una fecha. Un taller que dice que sí a todo y entrega tarde es un taller que no tendrá clientes en tres años, y un taller que dice que no demasiado seguido es un taller que no tendrá clientes en uno. La cotización es el momento en que la capacidad del taller, su habilidad y su honestidad se encuentran, y generalmente la hace una persona, por teléfono, en cuatro minutos, de memoria.

![Diagrama](../../assets/diagrams/d17-job-routing.ES.svg)

Por eso el MES tradicional lucha aquí más que en cualquier otro lugar. El MES fue diseñado alrededor de la idea de que un producto tiene una ruta y la ruta se repite. Un taller de trabajos tiene una ruta por trabajo, y la ruta cambia cuando el cliente cambia una dimensión, y la misma máquina funciona de manera diferente en diferentes códigos porque el material es diferente y la sujeción es diferente y el hombre es diferente. Un OEE promediado entre catorce trabajos no es una medición; es un rumor.

## La Cola

Para las 10:24 el taller sabe tres cosas.

La primera es que el husillo irá a Milán en la furgoneta de la tarde, y el especialista llamará el miércoles con un diagnóstico, y el mejor caso es una unidad reconstruida de intercambio en cinco días. La segunda es que los trabajos 4512 y 4518 están prometidos para el viernes y el jueves, y ambos parecen necesitar el de cinco ejes. La tercera es que hay otros doce trabajos, y algunos se pueden mover y algunos no, y nadie en el taller tiene toda la imagen en su cabeza a la vez, incluido Valli, que ha estado haciendo esto durante veintidós años y es honesto sobre los límites de su memoria.

Lo que sucede después sucede en la pantalla de la oficina y en la pizarra blanca, y luego en el piso, y luego por teléfono, y toma unos veinte minutos en total.

El agente toma los catorce trabajos y los ordena por lo que necesitan. Nueve de ellos se pueden hacer en las máquinas de tres ejes, porque su tolerancia es lo suficientemente laxa y su geometría es lo suficientemente simple, y el agente verifica cada uno contra la capacidad de la máquina en lugar de contra la descripción del trabajo, que es la diferencia entre una promesa y una suposición. Cinco no se pueden: 4509, 4512, 4514, 4521 y 4523. De esos cinco, dos son lo suficientemente pequeños para hacerse afuera, en un taller asociado en Vobarno que ha hecho trabajo para Valli antes, y un tercero, 4512, está prometido para el viernes y va con ellos, porque el de tres ejes no puede alcanzar su quinta cara sin una configuración que tomaría más tiempo que la espera. Quedan dos trabajos para esperar el husillo, y ambos están prometidos para la semana que viene.

Luego hace la parte que ninguna pizarra blanca puede hacer. Agrupa los nueve trabajos reenrutados por sujeción, y encuentra que seis configuraciones los cubrirán en lugar de once, porque cuatro de los trabajos sostienen la pieza en el mismo tornillo de banco y dos más comparten una tumba. Seis configuraciones en lugar de once es cinco veces cuarenta minutos, que son tres horas y veinte minutos de tiempo de máquina que el taller no sabía que tenía.

Luego mira los dos trabajos prometidos. El trabajo 4518, para un cliente en Bolonia, es uno de los nueve, pero necesita una modificación de sujeción antes de poder ejecutarse en el de tres ejes, y el agente pone esa modificación en el banco de Boselli para las once y el trabajo en la máquina para el miércoles por la mañana. El trabajo 4512, para Franco Zani en Lumezzane, no se puede mover: es un bloque hidráulico con cinco caras y un alisado que debe ser cierto a cuatro centésimas. Así que va a Vobarno con los dos trabajos pequeños, en la furgoneta a las dos, y regresa el viernes por la mañana para inspección.

A las 10:26 el agente llama a Zani. Dice lo que es en la primera frase --- el sistema del taller, llamando por instrucción de Paolo, con Paolo en el edificio --- porque el sobre lo requiere, y porque un cliente al que se le dice quién llama es un cliente que puede decidir si le importa.

"Franco. El de cinco ejes está caído. El husillo."

"¿Cuánto tiempo?"

"Cinco días, quizás dos semanas. Su bloque va a Vobarno esta tarde. Regresa el viernes por la mañana, y lo inspeccionaré yo mismo, y estará en su puerta el viernes por la tarde."

"El viernes es el viernes, quien sea que llame."

"El viernes es el viernes", dice el agente, "y si no lo es, lo sabrá el jueves al mediodía, no el viernes a las cuatro."

Hay una pausa. Zani ha estado comprando en este taller durante nueve años, y ha oído promesas de él antes, y las ha oído cumplir y las ha oído romper.

"Envíeme la confirmación por escrito", dice.

A las 10:31 el agente llama a Bolonia, y las noticias allí son mejores, porque el agente ha verificado que la modificación de sujeción funcionará, y el trabajo estará en el de tres ejes para el miércoles por la mañana y terminado el jueves. A las 10:41 cotiza el trabajo 4520, una consulta urgente que llegó por correo electrónico a las 9:50 para un cliente en Módena que quiere treinta piezas en diez días, y la cotización que envía dice catorce días, con una nota que dice por qué: el de cinco ejes está caído hasta el ocho, y la pieza necesita dos operaciones en él, y el taller no prometerá una fecha que no pueda cumplir. El cliente en Módena llama de vuelta a las 11:20 y acepta los catorce días, porque una fecha que es real vale más que una fecha que es temprana.

## Lo que la Cola Habría Dicho

Un MES tradicional habría marcado la máquina como caída, y habría tenido razón.

A las 10:21 el de cinco ejes habría pasado a un estado llamado *caído*, y cada trabajo enrutado a través de él habría pasado a un estado llamado *retrasado*, y la cola se habría congelado en la forma que tenía a las 10:20. El tablero habría mostrado la cascada en rojo. Los dos trabajos prometidos habrían mostrado como en riesgo, y los otros doce habrían mostrado como bloqueados, y el taller habría tenido una imagen perfecta de un problema y ninguna imagen de una solución.

Entonces el taller habría esperado a Valli. Él habría bajado de la máquina, mirado la pantalla, y comenzado a replanificar a mano, lo que significa con un lápiz y la pizarra blanca y un teléfono, y le habría tomado la mayor parte del día. Él habría llegado. Lo ha hecho antes, y es bueno en ello, y el taller ha sobrevivido veintidós años gracias a su capacidad para hacer exactamente esto. Pero lo habría hecho una vez, el martes, y el plan habría sido una instantánea, y para el miércoles por la mañana la instantánea habría estado equivocada de nuevo, porque el rectificador se habría caído o un cliente habría movido una fecha.

Y los dos trabajos prometidos probablemente habrían enviado tarde. No porque Valli no hubiera podido resolverlo, sino porque la solución requería tres cosas que no podía hacer a la vez: verificar nueve trabajos contra la capacidad de las máquinas de tres ejes, encontrar la agrupación de configuraciones, y hacer dos llamadas telefónicas antes de que los clientes empezaran a llamarlo. Él habría hecho la primera, se habría quedado sin tiempo para la segunda, y habría hecho las llamadas a las cuatro de la tarde, que es cuando un cliente ya ha empezado a preocuparse.

Aquí está el registro.

```
10:20:41  5-axis: spindle orientation fault; axis stopped; 14 jobs in queue
10:21:10  at risk: 4512 (Lumezzane, Friday), 4518 (Bologna, Thursday)
10:21:52  action: 9 jobs re-routed to 3-axis after capability check
10:22:30  action: setups grouped by fixture; 6 setups instead of 11
10:23:15  outsource: 4512, 4509, 4514 to Vobarno; van at 14:00
10:26:40  call Zani, 3 min 10 s; Friday held; Bologna called at 10:31
10:41:02  quote 4520: 14 days, not 10; reason stated; accepted 11:20
```

Siete líneas. Las interesantes son la segunda y la última. La segunda es la lista de lo que está en riesgo, que es la única parte del registro que un cliente vería jamás, y la última es una negativa, que es lo más difícil para que un sistema escriba y lo más valioso que puede producir.

La objeción viene del propio Valli, y la hace antes de firmar cualquier cosa. Un sistema que re-ruta trabajos, agrupa configuraciones, envía sus trabajos a un socio y cotiza a sus clientes en su nombre es un sistema que está dirigiendo su taller. ¿Qué queda para él?

Lo que queda es la parte que realmente hace. Él decide, en los primeros cinco minutos, que el husillo va a Milán y no al distribuidor, porque Milán es más barato y puede vivir con cinco días. Él decide que Vobarno es aceptable para 4512, porque conoce a Contini desde hace quince años y sabe lo que regresa de ese taller. Él decide que la cotización de catorce días es la respuesta correcta para Módena, porque conoce al cliente y sabe que una segunda demora le costaría la cuenta. El agente hace la aritmética y hace las llamadas; Valli hace los tres juicios que la aritmética no puede hacer, y los hace en el tiempo que toma bajar las escaleras.

La distinción es la que este libro sigue retomando. El sistema no sabe lo que vale un cliente, ni qué socio es confiable, ni cuándo una fecha vale más que un descuento. Él conoce la cola, la capacidad de las máquinas, las familias de configuración y las promesas que se han hecho. Eso es mucho, y no es juicio. Es la materia prima del juicio, entregada en veinte minutos en lugar de un día.

## La Aritmética de un Husillo

Una falla de husillo es un evento pequeño con una factura grande, y la factura tiene tres líneas.

La primera línea es la máquina. Un centro de mecanizado de cinco ejes gana aproximadamente 180 euros por hora en contribución cuando está cortando, y no cortará durante seis días laborables, que son aproximadamente noventa y seis horas en dos turnos, y eso son 17,280 euros. La mayor parte de eso no se pierde, porque la mayor parte del trabajo se mueve a las otras máquinas, y las otras máquinas no estaban llenas. Pero algo se pierde, y la parte que se pierde es la parte que solo esta máquina podía hacer.

La segunda línea es el re-enrutamiento. Nueve trabajos en las máquinas de tres ejes, agrupados en seis configuraciones en lugar de once, cuestan 1,900 euros más en tiempo de configuración y trabajo de sujeción que el plan original. Esos 1,900 euros recuperan los dos trabajos prometidos, que de otro modo habrían llegado tarde, y dos trabajos tarde en Officine Valli cuestan aproximadamente 12,000 euros en penalizaciones y expediciones, que es lo que los clientes cobran cuando una línea se detiene porque un bloque de acero no está allí. El taller también ahorra los 9,600 euros que habría gastado en flete aéreo y horas extra para recuperar las fechas, por lo que el neto del re-enrutamiento es una ganancia de aproximadamente 7,700 euros, antes de que nadie cuente a los clientes que no se fueron.

La tercera línea es la externalización. Los tres trabajos que fueron a Vobarno cuestan 2,400 euros más que hacerlos en casa, y uno de ellos es un pedido de 34,000 euros de un cliente que ha estado con el taller durante nueve años. Pagar 2,400 euros para proteger un pedido de 34,000 euros no es una decisión que necesite una reunión. Es una decisión que necesita que alguien la tome antes de las dos, porque la furgoneta sale a las dos.

Suma las tres líneas y el evento le cuesta al taller unos pocos miles de euros netos, contra una pérdida que habría sido de cinco cifras y dos clientes. Esa es la aritmética de un taller de trabajos en un martes malo, y es la razón por la que el dueño tiene una pizarra blanca: los números son lo suficientemente pequeños para hacerse a mano y lo suficientemente grandes para importar, y el único recurso escaso es la hora en que tienen que hacerse.

## Un Valle de Pequeñas Empresas

El taller de trabajos no es una reliquia. Es la forma organizativa que hizo rica a una parte de Italia, y la mejor descripción de ella fue escrita por dos académicos estadounidenses que vinieron a ver Emilia-Romagna y se fueron a casa con una teoría.

En 1984 Michael Piore y Charles Sabel publicaron *The Second Industrial Divide*, y el argumento era que el futuro de la manufactura no era necesariamente la gran planta integrada que Ford y Sloan habían construido. Había otro modelo, visible en los pueblos entre Bolonia y Rímini, donde una máquina de embalaje no era hecha por una empresa sino por cuarenta: una empresa que la diseñaba, una empresa que fundía los bastidores, una empresa que hacía las cajas de cambios, una empresa que hacía la chapa, una empresa que cableaba los paneles, una empresa que rectificaba los ejes, y una red de relaciones lo suficientemente densa como para que un diseñador pudiera llevar un dibujo por la ciudad y tener un prototipo en una semana. Lo llamaron especialización flexible, y la frase no era un cumplido a lo pequeño. Era una observación sobre la coordinación: muchas empresas pequeñas, cada una con una habilidad estrecha, coordinadas por el mercado y el hábito en lugar de por la jerarquía, pueden ser más rápidas y adaptables que una gran empresa que lo posee todo.

El valle del embalaje alrededor de Bolonia es la prueba, y es por qué una empresa como Bertolini puede construir una máquina en noventa días, y por qué un taller como Officine Valli puede existir en absoluto: porque siempre hay alguien dentro de treinta kilómetros que puede rectificar un eje, fundir un bastidor, cablear un gabinete, o tomar tres trabajos un viernes cuando tu husillo muere. La densidad es el activo. Un taller de trabajos en un lugar sin otros talleres de trabajos es un taller de trabajos sin opciones.

La misma densidad es por qué el software tiene que ser diferente. En una planta que lo posee todo, un programa es un documento interno. En un distrito, un programa es un conjunto de promesas a otras empresas, y las promesas las hacen personas que se conocen desde hace veinte años y que recordarán, en marzo, si llamaste el martes. Cuando el agente llamó a Vobarno a las 10:23 y preguntó si Contini podía tomar tres trabajos, estaba haciendo lo que Valli habría hecho, con la misma voz, a la misma hora, y la respuesta llegó en cuatro minutos porque la relación ya existía. El software no creó la relación. La hizo usable a la velocidad a la que llegó la crisis.

A las cuatro de la tarde la furgoneta baja la colina con tres trabajos, y Boselli comienza la modificación de sujeción para Bolonia, y Valli se para en la pizarra blanca con un marcador en la mano y no escribe nada, porque la pizarra ya está correcta. El de cinco ejes está bajo una lámina de plástico con su cabeza abierta, esperando un palet que llegará el jueves.

Un taller de trabajos hace lo que el cliente pide, uno a la vez, en máquinas que están reservadas, para personas que lo necesitan el viernes. Una línea de configuración-para-pedido hace una cosa en mil variantes, en una línea que funciona todo el día, para tres clientes que cada uno quiere su propia versión de ella y no aceptarán la de nadie más.

Elmec, en Treviso, tiene 312 unidades de un controlador de potencia en la línea hoy, en cuatro variantes, y un lote de conectores con la clavija incorrecta acaba de llegar al extremo de kitting.
