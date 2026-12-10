# Capítulo 24 --- El Gemelo y el ¿Qué Pasaría Si

La laptop está en la esquina del escritorio en la caja de vidrio, y durante once minutos nadie dice nada.

Son las dos y veinte de un martes de octubre, y la luz exterior es el blanco plano de una tarde nublada. La línea funciona a 1,940 por hora, un número que nadie en la sala está mirando. El ventilador del archivador gira. La impresora hace clic una vez, sin razón, como hacen las impresoras.

En la pantalla hay una nube de quinientos puntos.

Chiara Ferrero sostiene su taza y se la ha olvidado. Elia Gatti está de espaldas a la ventana, porque no se sienta en esta oficina, y de pie puede observar la línea por encima de la pantalla. Yo estoy en la puerta con el abrigo sobre el brazo, que es donde he aprendido a pararme en las plantas, porque un visitante que se sienta cambia la reunión.

Los puntos son la respuesta a una pregunta que llegó por correo electrónico el lunes y que, en una planta ordinaria, se habría respondido con una reunión el jueves y una prueba de funcionamiento el viernes. Una cadena de tiendas de artículos para el hogar con sede en Bolena quiere cuarenta mil vasos en un nuevo tamaño, veinticuatro centilitros en lugar de treinta, en ámbar en lugar de transparente, entregados en tres semanas. El director comercial ya ha dicho que sí. Eso es lo que hacen los directores comerciales. La pregunta es si la planta puede, y se le ha pedido a la planta que lo responda en un día.

El modelo que lo está respondiendo no se compró. Se ensambló, durante ocho meses, a partir de cosas que la planta ya tenía: la lista de activos del sistema de mantenimiento, la ruta y el tiempo de ciclo de cada artículo del MES, la curva de recocido del lehr del archivo de puesta en marcha, el inventario de moldes, el patrón de turnos, la proporción de cullet de cada lote durante seis años y la tarifa eléctrica. Es un modelo de Vetreria Bosco, no una fotografía de ella. No tiene vidrio. Tiene los tiempos, las temperaturas, las capacidades y las colas, y se alimenta cada noche con lo que la planta realmente hizo, para que en cualquier mañana su idea de la planta tenga un día de antigüedad en lugar de un año.

Once minutos es mucho tiempo en una sala con un ventilador.

Los puntos se resuelven. Cada punto es uno de quinientos futuros, y los ejes son la fecha de entrega en la parte inferior y el costo de la semana en el costado. La mayoría de los puntos están en un nudo apretado a la izquierda. Una cola de ellos se desvía hacia la derecha, hacia finales de mes, y algunos se desvían por la parte superior del gráfico donde el costo deja de ser un número y se convierte en una conversación.

—Entonces —dice Ferrero—, ¿podemos?

—La mayoría de las veces —dice el ingeniero que lo construyó, cuyo nombre es Tommaso Rea y que lleva en la planta desde junio—. Cuatrocientos doce de los quinientos terminan a tiempo. En los otros ochenta y ocho, algo tiene que ceder.

—¿Qué cede?

—El lehr. En setenta y nueve de los ochenta y ocho, es el lehr.

Y ahí está, en una sola oración, lo que la reunión del jueves habría encontrado el viernes por la tarde con tres mil vasos ya en el montón de cullet. El nuevo tamaño no es un problema para el horno, que no le importa en qué forma se sopla el gajo. Es un problema para el túnel de recocido, porque un vaso de veinticuatro centilitros tiene una base más gruesa que uno de treinta, por la sencilla razón de que un vaso más pequeño necesita más peso en la base para mantenerse erguido, y una base más gruesa debe enfriarse más lentamente o lleva tensión que aparece como una grieta tres días después en un almacén en Bolena. Ralentizar la cinta para recocerlo adecuadamente hace que el techo del lehr baje de dos mil por hora a aproximadamente 1,860. No es una catástrofe. Un impuesto del siete por ciento sobre cada hora que se ejecuta el artículo.

La segunda cosa que encontró el modelo es aquella sobre la que nadie había preguntado. La parte cara del pedido no es el tamaño. Es el color. Cambiar de transparente a ámbar no es un cambio de molde de noventa minutos; son cinco horas de purga del forehearth, porque el color vive en el refractario y en el vidrio que está dentro de él, y sale lentamente, en un gradiente, durante las primeras cuatro horas de la nueva producción. Cinco horas a dos mil por hora son diez mil vasos de vidrio de transición que se venderán como segundos o se fundirán de nuevo. El cliente paga por cuarenta mil vasos y la planta fabricará cincuenta mil para entregarlos.

El modelo puso ambos hechos en el mismo lugar, que es lo único que se le ha pedido alguna vez a un modelo y lo que peor se les da a las reuniones.

## El Modelo y el Espejo

La simulación no es nueva. En Houston, en abril de 1970, cuando un tanque de oxígeno explotó en el Apolo 13 y convirtió un aterrizaje lunar en un rescate, los procedimientos que trajeron a la tripulación a casa se escribieron en tierra y se ensayaron en los simuladores antes de leérselos a la tripulación. El absorbente de dióxido de carbono que tuvo que construirse con una manguera de traje y una bolsa de plástico se construyó primero en un simulador, por hombres con los mismos materiales frente a ellos, y luego se describió, paso a paso, por radio. La quemada que llevó la nave alrededor del lado oculto de la luna se ejecutó en el simulador hasta que los números dejaron de moverse. Nadie la voló primero. Para eso sirve una simulación: es un lugar para equivocarse sin costo.

Lo nuevo no es la idea de un modelo. Es la fontanería.

En 2002, Michael Grieves, un ingeniero que trabajaba en la gestión del ciclo de vida del producto, describió lo que llamó un espacio espejado: una representación virtual de un producto físico, vinculada a él, actualizada desde él y utilizada para entenderlo. La idea permaneció en el mundo del PLM durante la mayor parte de una década, y luego la NASA la recogió en sus hojas de ruta tecnológica alrededor de 2010, donde la frase *gemelo digital* aparece en el contexto de naves espaciales que están demasiado lejos para inspeccionarlas. Un gemelo no es una simulación que se ejecuta una vez en la etapa de diseño. Es un modelo que se mantiene fiel por la cosa que modela, continuamente, mientras exista la cosa.

![Diagrama](../../assets/diagrams/d20-twin-loop.ES.svg)


La diferencia importa más de lo que parece. Una simulación responde una pregunta sobre una planta que fue diseñada. Un gemelo responde una pregunta sobre una planta que está en funcionamiento. La simulación se calibra en la puesta en marcha y luego se vuelve lentamente ficción, porque la planta cambia y el modelo no: una bomba se reemplaza con una curva diferente, una transportadora se acorta, un juego de moldes se retira, se introduce un nuevo artículo con un tiempo de ciclo que nadie ingresó. El gemelo se alimenta, así que se desvía por un día y luego vuelve. Su precisión no es una propiedad del modelo. Es una propiedad del bucle.

En Vetreria Bosco el bucle funciona por la noche, cuando la planta está tranquila y el historiador puede leerse sin competir con la línea. El modelo ingiere lo que la planta hizo, lo compara con lo que el modelo predijo, y donde los dos no coinciden, no se ajusta silenciosamente. Informa del desacuerdo, porque un desacuerdo entre una planta y su gemelo es información: o la planta cambió y nadie le dijo al modelo, o el modelo está equivocado sobre la planta, y ambas son cosas que un gerente de planta quiere saber antes de que un cliente pida cuarenta mil vasos en ámbar.

Esa conciliación nocturna es la parte menos glamorosa de todo el aparato, y es la parte que decide si vale la pena tener el gemelo. Un modelo al que se le permite desviarse hacia lo que la planta hizo ayer estará de acuerdo con la planta y no le dirá nada. Un modelo que se corrige a mano, una vez por trimestre, por un ingeniero que tiene otro trabajo, estará en lo correcto sobre el trimestre pasado. El gemelo debe ser corregido por los datos y auditado por una persona, en ese orden, o se convierte en un documento más que describe una planta que ya no existe.

## Una Distribución, No un Número

Lo segundo que hay que entender sobre la respuesta es su forma.

Una persona a quien se le pregunta si la planta puede hacer el pedido le dará un número, porque a una persona se le pide un compromiso y un compromiso es un punto. Sí, podemos, para el veintiocho. El modelo le da una distribución, porque al modelo no se le pide un compromiso; se le pregunta qué pasaría, y lo que pasaría depende de cosas que aún no están decididas: si el procesador de cullet entrega el martes o el miércoles, si la cinta del lehr mantiene su velocidad, si la corrida de ámbar comienza a las seis de la noche o a las diez, si el cliente acepta una entrega parcial.

Así que la respuesta son quinientas corridas, y las corridas difieren en los valores de las cosas que aún no se conocen, y la salida es una forma.

Ferrero mira la cola y hace la pregunta que hace un gerente de planta, que no es "cuál es el promedio" sino "cuál es el peor caso que no es un desastre".

—Ochenta y ocho de quinientos es el diecisiete por ciento. ¿Cómo es una corrida mala?

—De uno a tres días tarde, en unas sesenta. El resto son peores: cuatro días o más, y en once de esos pierdes el pedido por completo, porque la cadena tiene una promoción el cinco de noviembre y una entrega después no les vale nada.

—¿Y la causa en las malas?

—La misma causa siempre. El lehr. El modelo no puede encontrar una corrida donde el lehr esté bien y el pedido llegue tarde.

Este es el momento en que el gemelo gana su lugar en la sala, y no es porque sea inteligente. Es porque convierte una discusión sobre opiniones en una pregunta sobre un mecanismo. El director comercial cree que la planta puede hacerlo porque la planta ha hecho cosas más difíciles. El planificador de producción cree que no puede porque el planificador recuerda septiembre. Ninguno de los dos sabe que en este pedido en particular la restricción vinculante se ha movido del horno, donde la planta ha pasado veinte años construyendo intuición, a un túnel sobre el que nadie ha pensado desde que se instaló.

Gatti, que no ha dicho nada durante quince minutos, hace la pregunta práctica.

—¿Qué pasa si ejecutamos el ámbar por la noche y mantenemos el transparente del tamaño pequeño durante el día? Dos artículos, un lehr.

El ingeniero escribe. Los puntos se reacomodan. Cuatrocientos sesenta y uno terminan a tiempo. La cola se reduce a la mitad. Y aparece un nuevo costo en el modelo que no estaba antes: dos cambios adicionales en la semana, cada uno de noventa minutos, cada uno de tres mil vasos de producción perdida, y un juego de moldes que debe llevarse a temperatura dos veces en lugar de una.

—Ahí está —dice Gatti—. Ese es el que yo habría pasado por alto. Lo habría ejecutado por la noche y me habría creído listo, y luego habría perdido el jueves por los moldes.

El modelo no le dijo que estaba equivocado. Le mostró el precio de tener razón, que es un servicio diferente y más útil.

## El Lote Dorado y el Clima

Hay un lote en la historia de la planta que todos recuerdan y nadie puede reproducir, y merece una sección propia porque es donde el gemelo deja de ser una herramienta de programación y se convierte en algo más cercano a un recuerdo.

En febrero de 2019, la planta ejecutó un lote, B-1874, que salió con una tasa de desecho del 1.1 por ciento frente a un estándar del 2.4. No fue un lote pequeño ni uno de suerte; funcionó durante tres días y el número se mantuvo. El capataz de la época escribió en el libro de turno que el vidrio "corría como aceite", que es el tipo de frase que una planta guarda durante treinta años y no puede usar.

Se le pidió al agente, en el otoño, que descubriera qué era diferente. Recorrió el lote a través del grafo de todo lo registrado sobre él: la proporción de cullet, que era del 36.5 por ciento y más baja de lo que la planta suele manejar; la tasa de extracción, que se mantuvo en el 98 por ciento durante los tres días; el punto de ajuste de la zona cuatro, que era de 1,562 grados y once grados por debajo de donde está ahora; la humedad del lote, que era del 0.4 por ciento porque la arena había llegado seca; la humedad ambiente en la casa de lotes, que era del 31 por ciento porque era febrero y las filtraciones del techo estaban congeladas; y el proveedor de la ceniza de sodio, que era una empresa en Toscana que cerró en 2021.

Seis condiciones. Cuatro de ellas son decisiones que la planta puede tomar el lunes por la mañana: la proporción de cullet, la tasa de extracción, el punto de ajuste y la humedad del lote, que es cuestión de cuánto tiempo la arena permanece en la secadora. Dos de ellas no lo son: el clima en febrero y un proveedor que ya no existe.

La respuesta del agente no fue "ejecutar B-1874 de nuevo". Fue una tabla con seis filas y una columna que decía, para cada una, si la planta podía reproducirla y a qué costo. Esa respuesta vale más que el lote, porque le dice a la planta que el setenta por ciento de su mejor semana fue una decisión y el treinta por ciento fue suerte, y detiene la discusión que se ha estado llevando desde 2019 sobre si el libro de turno tenía razón.

La tentación, y es fuerte, es tomar las cuatro condiciones reproducibles y convertirlas en una regla: ejecutar cada lote con 36.5 de cullet y 1,562 en la zona cuatro. El modelo te permitirá hacerlo, y el modelo te mostrará lo que cuesta, porque la proporción de cullet no es gratis: menos cullet significa más materia prima, y la materia prima es el segundo costo más grande de la planta después de la energía. El lote dorado es un maestro, no una receta. Lo que enseña es cuáles de tus variables realmente importan, y la respuesta generalmente no es la que la planta ha estado discutiendo.

## La Sala de Entrenamiento

A las tres y cuarenta, el mismo modelo está haciendo un trabajo diferente en una sala junto al almacén de moldes, y el trabajo es más barato y más difícil de discutir.

La sala tiene un casco sobre una mesa, dos mandos, una pantalla y una silla atornillada al suelo para que un hombre con casco no se choque contra una pared. Nadir El Amrani tiene veinticuatro años y lleva cinco semanas en la planta, y está aprendiendo a cambiar el termopar en el forehearth, que es un trabajo en el extremo caliente, en una máquina que está a mil quinientos grados, en un espacio donde un error cuesta una quemadura o una semana de vidrio defectuoso.

El procedimiento toma unos cuarenta minutos en el horno real. En el casco toma veinte, y se puede hacer mal cuatro veces sin que nadie resulte herido. El modelo no le muestra un video del procedimiento. Le muestra el forehearth, a la temperatura que realmente tiene, con el escudo donde realmente está, y le permite alcanzar la llave incorrecta y descubrir que la llave incorrecta no encaja, y le pone el valor de torque junto al tornillo en el aire donde ya está su ojo.

Rossi observa la cuarta corrida desde la puerta con los brazos cruzados, y después dice lo único que importa.

—Lo hizo en el orden correcto. El orden es lo importante. El torque lo aprenderá.

Ese es todo el argumento para entrenar en un gemelo en lugar de en una máquina, y no se trata del costo, aunque el costo es real: una hora de horno para entrenamiento es una hora de la vida de la planta, y una sesión de entrenamiento en el forehearth real no se puede programar cuando la línea está haciendo ámbar para Bolonia. Se trata del derecho a equivocarse. Un técnico nuevo en un forehearth real tiene un intento y la mano de un supervisor en su muñeca. En el modelo tiene cuatro intentos, y el quinto es el que cuenta.

La misma sala, el mismo modelo, tres usos en una tarde: una pregunta sobre el próximo mes, una pregunta sobre 2019 y una pregunta sobre un hombre que lleva cinco semanas aquí. Un gemelo no es una pantalla que muestra la planta. Es la planta, en una forma que se puede preguntar, y el preguntar es lo único que lo distingue de un dibujo muy costoso.

## La Objeción

La objeción llega, como suele hacerlo, de la persona con más que perder, y no es estúpida.

—Hicimos esto en 2005 —dice Aldo Bosco. Tiene setenta y un años y todavía viene los martes—. Una empresa de Milán nos construyó un modelo del horno. Costó ciento cuarenta mil euros y estuvo equivocado en un año, y lo usamos dos veces.

Tiene razón sobre el modelo, y la razón por la que estuvo equivocado es la razón por la que este podría estarlo: un modelo que no se alimenta se convierte en un documento. En 2005, el modelo del horno se calibró con tres semanas de datos tomados a mano, y luego la planta reemplazó un termopar, cambió el proveedor de cullet dos veces y reconstruyó el extremo de trabajo, y el modelo siguió prediciendo un horno que había dejado de existir. No era un mal modelo. Era uno no mantenido, y un modelo no mantenido es peor que no tener modelo, porque se cita en las reuniones.

La segunda mitad de la objeción es sobre el dinero, y es más justa de lo que parece. Un gemelo no es gratis. El modelo en Vetreria Bosco costó unos 90,000 euros en construir, la mayor parte en los ocho meses del tiempo de un ingeniero, y cuesta unos 14,000 euros al año mantenerlo alimentado y auditado. Para una planta con una facturación de diez millones, eso es un número real, y hay que defenderlo.

La defensa no son los once minutos. Once minutos es algo agradable de ver, y ninguna planta pagó nunca por algo agradable de ver. La defensa es la cantidad de preguntas que la planta hace con una prueba de funcionamiento porque no tiene otra forma de responderlas. En Vetreria Bosco eso era, antes del gemelo, unas treinta al año: un nuevo artículo, un nuevo molde, un cliente que quiere un embalaje diferente, un cambio en la mezcla de cullet. Cada prueba de funcionamiento cuesta dos cambios y un día de tiempo de línea, que son 2,520 euros en producción perdida antes de que nadie cuente el desecho de la prueba en sí, y cada una se hace en la línea real, a la tasa real, con clientes reales esperando. Treinta de esas al año son 75,000 euros de tiempo de línea gastados en aprender cosas que un modelo podría haberles dicho en once minutos, y eso antes de la prueba que sale mal.

La respuesta más profunda es sobre lo que sabe una planta. Pregúntale a un gerente de planta cuál es la restricción y te lo dirá, y tendrá razón sobre la restricción que ha estado peleando durante dos años y estará equivocado sobre la que se movió el mes pasado. Eso no es una falta de atención. Es lo que es una planta: un sistema de diez mil variables en el que la vinculante se mueve, y el conocimiento de hacia dónde se movió vive en las personas que están en el piso en la hora en que se mueve. Un gemelo es una forma de hacerle una pregunta a la planta que no puede responder de memoria, y la respuesta es tan buena como la disposición de la planta a mantener el modelo honesto.

## Once Minutos

El pedido fue aceptado, el jueves, con una condición que el cliente no vio y no necesitaba ver: la corrida de ámbar comenzaría en la noche del veinticuatro, el pedido transparente para el proveedor de hoteles en Verona se movería dos días a la derecha, y la proporción de cullet se mantendría en 39 durante la semana, que era el número que Rossi y el agente habían acordado en mayo después de la deriva de la zona cuatro.

La semana funcionó a 1,930 por hora, que es el 96.5 por ciento de una tasa que la planta no puede exceder, y se envió el veintiocho, y el desecho en el nuevo artículo fue del 2.6 por ciento frente a un 2.4 predicho. La predicción estuvo equivocada por dos décimas de punto, y el modelo lo dijo en su informe nocturno, y el ingeniero pasó una mañana descubriendo por qué: el juego de moldes para el de veinticuatro centilitros había sido reacondicionado en 2021 y sus canales de enfriamiento eran un cuatro por ciento más estrechos que el dibujo. Nadie había actualizado el registro de activos. El modelo se corrigió, y el siguiente artículo que usó ese juego de moldes se predijo correctamente.

Eso es lo que realmente compraron los once minutos: no la respuesta a una pregunta, sino la corrección de un registro, que estará correcto durante los próximos cinco años.

Un gemelo no es una bola de cristal, y la tentación de tratarlo como tal es la principal forma en que estos proyectos fracasan. No te dice lo que va a pasar. Te dice lo que pasaría bajo suposiciones que puedes inspeccionar, y te muestra cuáles de esas suposiciones es sensible la respuesta, y te dice cuando ha dejado de ser cierto. Una planta que lo usa para evitar una prueba de funcionamiento lo está usando bien. Una planta que lo usa para evitar una decisión lo ha malentendido, porque el modelo correrá gustosamente mil futuros en los que nadie tiene que llamar al cliente.

Lo que el gemelo no puede hacer es decirte por qué el lehr es la restricción. Conoce la curva de recocido, la velocidad de la cinta y el grosor de la base. No sabe que la curva se estableció en 2011 por un hombre que se ha jubilado, que la estableció de manera conservadora debido a un problema de agrietamiento en 2009 que resultó ser un agente desmoldante, y que la planta ha estado pagando un impuesto del siete por ciento sobre artículos pequeños desde entonces por una razón que ya no existe. Ese conocimiento no está en el modelo ni en el MES. Está en las relaciones entre una fecha, una persona, una decisión y un defecto, y la única estructura que mantiene relaciones de ese tipo es un grafo.

El gemelo responde qué pasaría si. El grafo responde por qué.

Ahí es adonde vamos a continuación.
