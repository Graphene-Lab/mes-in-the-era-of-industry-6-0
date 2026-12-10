# Capítulo 6 --- Ejecutar o Decidir

Una planta que fabrica tapones de plástico para botellas es un lugar cálido y ruidoso a las 2:40 de la madrugada, con las luces bajas. Las prensas funcionan en fila, cada una cerrando sobre su molde con un golpe que se siente en el suelo antes de oírse, y el aire huele a polipropileno caliente y a la leve dulzura del granulado en las tolvas. Un tapón tarda unos cuatro segundos en nacer. Cuarenta y ocho nacen a la vez, en un molde del tamaño de una maleta, y caen a una caja con un sonido como de granizo.

A las 2:40, la pantalla de la prensa doce muestra una celda roja. La celda está etiquetada como *cycle drift*, y significa que el tiempo entre el cierre del molde y la apertura del molde ha ido aumentando durante unos veinte minutos, lo que significa que el fundido se está espesando, lo que significa que la rosca del tapón se está formando a una presión que el proceso no acepta. El operador en el piso se llama Gabriele, tiene veintinueve años, tiene tres prensas que vigilar, y ya ha visto esta celda antes. La mira, mira la caja llenándose de tapones, y hace lo que la planta le ha enseñado a hacer: camina hasta el final de la fila para encontrar al líder de turno.

El líder de turno se llama Elisa. Está por teléfono con el almacén, porque un camión llegó a la puerta equivocada, y para cuando Gabriele la encuentra y le explica, y ella regresa por la fila para mirar la tendencia, han pasado once minutos. Miran la pantalla juntos. La tendencia sigue subiendo. Elisa hace la aritmética que la pantalla no puede hacer: el cambio de molde es a las cinco, el pedido vence el jueves, detener la prensa para una revisión cuesta unos cuarenta minutos, y la deriva podría cerrarse sola, como sucedió en septiembre. Deciden seguir funcionando y revisar los tapones al final del turno.

A las siete, el control de calidad encuentra que novecientos tapones tienen un diámetro de rosca en el límite inferior de la banda de tolerancia. No son desecho, exactamente. Son un lote que un cliente podría rechazar, y la planta pasará la mañana decidiendo si enviarlos con una nota de concesión. Elisa escribe el episodio en el libro de turno, en tres líneas, y esas tres líneas son el único rastro que dejará.

Doscientos kilómetros lejos, en el mismo grupo, una planta con las mismas prensas, los mismos moldes y el mismo MES está ejecutando el mismo producto en la misma noche. A las 2:41, su prensa doce muestra la misma celda roja, porque el modelo de datos es el mismo y la tendencia es la misma. Y a las 2:41, el agente reduce el ciclo en un tres por ciento, lo que baja la presión del fundido en la puerta, y mantiene ese ajuste durante once minutos, y observa que la tendencia se aplana, y a las 2:58 escribe una nota para el líder de turno que llega a las seis: prensa doce, deriva de ciclo, corregida reduciendo el tres por ciento, cuarenta tapones al contenedor de concesión, pedido 4471 aún para el jueves.

Nadie es despertado. Nada dramático sucede. La diferencia entre las dos plantas es de novecientos tapones y una mañana de discusión, y no es una diferencia de inteligencia, porque ambos sistemas vieron lo mismo al mismo tiempo. Es una diferencia en dónde estaban ubicados el ver y el hacer.

## Cinco Escalones

El vocabulario para esta diferencia proviene de los automóviles, y vale la pena tomarlo prestado con cuidado porque es la taxonomía más clara que alguien ha construido para el problema.

En 2014, una sociedad de ingeniería, SAE International, publicó un estándar que clasificó la automatización de la conducción en seis niveles, desde el cero, donde el humano lo hace todo, hasta el cinco, donde el vehículo lo hace todo en todas partes. Los niveles se revisaron en 2021 y los detalles se han discutido desde entonces, pero la forma de la escalera es ahora propiedad común. Lo que importa de ella no son los automóviles. Es que la industria aceptó una definición de autonomía en la que la pregunta no es *cuánto puede hacer la máquina* sino *quién es responsable cuando lo hace*.

La misma escalera, con los pedales quitados, describe una fábrica.

En el nivel cero, el sistema ejecuta. Recibe una ruta y la sigue: esta orden, esta máquina, esta secuencia, este tiempo estándar. Este es el MES tradicional, y no es una crítica. Ejecutar una ruta correctamente, a escala de una planta, es un logro genuino, y los sistemas que lo hacen son la razón por la cual una fábrica moderna puede prometer una fecha de entrega.

En el nivel uno, el sistema recomienda. Observa la planta y propone: ejecute la 8120 antes que la 8121, porque el troquel llega tarde. Una persona acepta o rechaza. La mayoría de los análisis vendidos a la industria en la última década viven aquí, y es un lugar frustrante para vivir, porque una recomendación que llega en el momento equivocado es peor que ninguna recomendación.

En el nivel dos, el sistema decide e informa. Actúa dentro de un dominio estrecho y bien comprendido, y le dice a una persona lo que hizo después. La corrección a las 2:41 en la segunda planta es nivel dos: una acción pequeña, tomada sin preguntar, reportada antes de que el líder de turno se haya quitado el abrigo.

En el nivel tres, el sistema decide dentro de un sobre, y el sobre se negocia de antemano. Puede actuar en una gama más amplia de situaciones, incluidas las que nadie anticipó, siempre que la acción se mantenga dentro de los límites: tanto dinero, tanto tiempo, tanto riesgo para una promesa al cliente, nada que toque la seguridad. Fuera de los límites se detiene y pregunta. La persona no está en el bucle; la persona está sobre el bucle, observando el bucle en lugar de girarlo.

En el nivel cuatro, el sistema es dueño del resultado. Ejecuta un proceso de principio a fin, incluidas las excepciones, y se mide por el resultado en lugar del cumplimiento. Una persona aún puede revocarlo, y la revocación es el punto: una autoridad que puede ser quitada es diferente de una autoridad que no puede.

![Diagrama](../../assets/diagrams/d06-autonomy-ladder.ES.svg)

He puesto la escalera en el libro porque hace visible un hecho incómodo. La mayoría de las fábricas que se describen a sí mismas como automatizadas están en el nivel cero o nivel uno, y las que están en el nivel dos generalmente están en el nivel dos en una sola función, como una alarma, mientras que el resto de la planta funciona en cero. Los escalones no son un modelo de madurez, en el que se espera que todos suban a la cima. Son una descripción de dónde se encuentra la autoridad, y diferentes procesos merecen respuestas diferentes. Un horno probablemente nunca debería estar en el nivel cuatro. Un generador de informes no tiene razón para estar en el nivel uno.

## El Sobre

El sobre es el documento más importante en una fábrica dirigida por agentes, y no es una configuración de software. Es una página, o un conjunto de páginas, que firma un gerente de planta, y dice cuatro cosas.

Dice lo que el agente puede hacer sin preguntar. En la planta de tapones, eso es: ajustar un tiempo de ciclo hasta en un cinco por ciento, ajustar un tiempo de retención hasta en un diez por ciento, desechar hasta doscientas piezas sin una segunda firma, reordenar órdenes de trabajo dentro de la misma semana si no se afecta ninguna promesa al cliente, y enviar un documento estándar a un cliente.

Dice lo que el agente puede hacer y debe reportar. Eso es: cualquier ajuste entre el cinco y el ocho por ciento, cualquier desecho entre doscientas y mil piezas, cualquier reordenamiento que toque una promesa dentro de una ventana de catorce días. Estas acciones ocurren, y luego una persona las lee, y la lectura no es opcional.

Dice lo que requiere una segunda llave. Eso es: cualquier cambio a la fecha de entrega de un cliente, cualquier compra por encima de dos mil euros, cualquier desviación de un proceso validado en un producto regulado, cualquier acción que afecte un lote ya liberado al almacén. Una segunda llave significa una persona, nombrada, con la autoridad para decir sí, y el registro muestra ambos nombres.

Y dice lo que está prohibido, absolutamente, en cualquier circunstancia. Eso es: anular un bloqueo de seguridad, desactivar un protector, hacer funcionar una máquina fuera de sus límites operativos validados, liberar un lote que ha fallado una especificación, y actuar sobre los datos médicos o personales de una persona. La lista de prohibiciones es corta, y es corta a propósito. Una lista larga de prohibiciones es una señal de que nadie ha pensado en el sobre; es una forma de evitar la decisión prohibiéndolo todo.

Las cuatro dimensiones del sobre son dinero, tiempo, seguridad y la promesa al cliente, y cada cláusula es una respuesta a una de ellas. ¿Cuánto puede gastar? ¿Cuánto tiempo puede tomar, o regalar? ¿Qué puede hacer cerca de una persona? ¿Qué puede hacerle a una promesa que la empresa ha hecho a alguien externo?

Escribir el sobre es difícil, y es difícil de una manera que es buena para la empresa. Obliga a un equipo de gestión a decir, en voz alta, lo que realmente confía que sus propios líderes de turno pueden hacer, lo cual es una pregunta que la mayoría de las plantas nunca han respondido explícitamente.

Estuve en una de esas reuniones en la planta de tapones, en una sala con una pizarra blanca y una máquina de café a la que se le había pedido demasiado. Había cinco personas: el gerente de operaciones, el gerente de calidad y los tres líderes de turno, a quienes habían sacado de los turnos nocturnos para la tarde y no estaban contentos al respecto. La pregunta en la pizarra era cuánto desecho podía aceptar el agente sin preguntar. El gerente de operaciones dijo doscientas piezas, porque ese era el número en el procedimiento. El primer líder de turno dijo cincuenta, porque en su turno un molde malo solía ser un molde malo y doscientas eran muchos tapones. El segundo dijo quinientas, porque detener una prensa para una revisión costaba cuarenta minutos y prefería perder quinientas tapones que cuarenta minutos de un jueves. El tercero no dijo nada por un rato, y luego dijo que dependía del cliente, y que el procedimiento nunca había hecho esa distinción.

Los cuarenta minutos que siguieron valieron más que el software. Al final de ellos, el gerente de operaciones descubrió que sus tres líderes de turno habían estado operando con tres umbrales diferentes durante años, que ninguno de ellos coincidía con el procedimiento, y que la diferencia nunca había aparecido en ningún informe porque los informes contaban desecho, no decisiones. El sobre que firmaron esa tarde tenía una tabla con una columna de cliente, y la tabla provenía de los líderes de turno, no del proveedor.

## Diez Funciones

La tabla es el argumento de este capítulo en forma comprimida. Compara lo que hace un MES tradicional con lo que hace un MES dirigido por agentes, a través de las diez funciones que ocupan la mayor parte del tiempo de decisión de una planta. La columna de la derecha no es una promesa sobre cada planta. Es una descripción de lo que se vuelve posible cuando el sistema que sabe es también el sistema que actúa.

| Función | MES tradicional | MES dirigido por agentes |
|---|---|---|
| Programación | Un plan de capacidad finita, generado nocturna o semanalmente, luego congelado hasta la siguiente ejecución | Un plan que se vuelve a dibujar cuando la realidad no coincide, con el costo de cada cambio hecho explícito |
| Despacho | Órdenes de trabajo en cola en una estación o impresas para una bandeja | Una secuencia elegida contra el estado en vivo de la línea, con la razón dada al operador |
| Calidad | Gráficos SPC, retenciones, registros de desviación y una reunión de disposición | Parámetros correlacionados antes de que aparezca el defecto, un lote retenido temprano, evidencia adjunta a la liberación |
| Mantenimiento | Solicitudes de trabajo, un calendario preventivo y un backlog | Una intervención predicha colocada en el plan de producción, con la pieza ordenada y la ventana reservada |
| Trazabilidad | Una genealogía as-built que responde a una consulta con una lista de lotes | Una reconstrucción que responde a una pregunta en lenguaje y propone el alcance de un retiro |
| Documentos | Plantillas, registros impresos y firmas recopiladas después | El registro, el certificado y la nota de entrega generados en el momento del evento, en el formato del cliente |
| ERP | Un intercambio nocturno de órdenes y confirmaciones, reconciliado a la mañana siguiente | Un bucle cerrado por evento, con diferencias reconciliadas y excepciones escaladas con una recomendación |
| Voz | Nada. Un teléfono en el escritorio, respondido por quien esté más cerca | Llamadas respondidas y realizadas, especificaciones leídas de vuelta, y la conversación registrada como un evento |
| Análisis | Paneles e informes que describen lo que sucedió | Preguntas respondidas en lenguaje, con la acción propuesta y su costo adjunto |
| Excepciones | Una alarma, una persona, una reunión y una nota en el libro de turno | Manejado dentro del sobre, o escalado fuera de él con una recomendación y un plazo |

Lea la columna de la derecha de arriba a abajo y note que no es una lista de características. Es una lista de verbos: volver a dibujar, elegir, correlacionar, colocar, reconstruir, generar, cerrar, responder, proponer, manejar. Cada uno de ellos es algo que la planta ya hace, todos los días, a mano, a una velocidad establecida por lo rápido que una persona puede caminar.

## La Objeción Sobre la Máquina

La objeción es la que más escucho, y generalmente se dice en voz baja, por alguien con treinta años en la planta, después de que la reunión ha terminado y las diapositivas están apagadas. *No quiero que una máquina decida.*

He aprendido a no discutir con ello, porque no es un argumento sobre máquinas. Es una declaración sobre confianza, y la confianza se gana con evidencia en lugar de con arquitectura. Así que déjame intentar responderlo con evidencia en su lugar.

La primera pieza de evidencia es que la fábrica ya delega. Delega a un programador, que es una persona siguiendo una regla que fue escrita hace años por alguien que ya no está allí. Delega a un líder de turno, que decide a las 2:45 con información incompleta y un teléfono en la mano. Delega a un hábito: la forma en que siempre hacemos el cambio de molde, la secuencia que siempre usamos los jueves, el proveedor al que siempre llamamos. Ninguna de estas delegaciones está escrita, ninguna de ellas es auditable, y todas son decisiones que la planta ya ha entregado a algo distinto de la persona que es nominalmente responsable.

La pregunta, por lo tanto, no es si delegar. Es si el delegado puede explicarse a sí mismo, ser interrumpido y ser responsabilizado.

Un hábito no puede explicarse a sí mismo. Una regla puede explicarse a sí misma solo en los términos en que fue escrita, que suelen estar obsoletos. Un líder de turno puede explicarse a sí misma, y este es precisamente su valor: puede decirte por qué lo hizo, puede ser interrumpida en medio de hacerlo, y puede ser responsabilizada después. Ese es el estándar que el agente debe cumplir, y es un estándar más alto que el que aplicamos al programa.

La segunda pieza de evidencia es sobre la alternativa. Cuando el sistema no decide, la decisión no desaparece. Se mueve a la persona con menos información y menos tiempo, que suele ser el operador en el piso a las 2:40 de la mañana, quien ahora está haciendo un juicio sobre la presión del fundido con tres prensas que vigilar y sin registro de lo que sucedió la última vez. Eso no es un arreglo más seguro. Es un arreglo en el que el riesgo es real y el registro falta.

Y la tercera pieza es el sobre mismo. Una máquina que decide dentro de límites que un gerente de planta escribió, con un registro que una persona puede leer, y un interruptor que una persona puede accionar, no es el mismo tipo de cosa que una máquina que decide. Está más cerca de un nuevo empleado con un período de prueba y una descripción de puesto clara. El miedo que expresa la objeción es un miedo a la autoridad no responsable. La respuesta no es retener la autoridad. Es hacerla responsable, lo cual es algo que sabemos cómo hacer, porque lo hacemos con las personas.

Hay un riesgo real al otro lado, y quiero nombrarlo porque es al que la objeción realmente apunta. Lisanne Bainbridge lo describió en 1983: cuanto más automatiza un sistema, más el ser humano se queda con lo residual, lo raro, el caso más difícil, y menos práctica tiene en ello. Una planta que pone a su agente en el nivel tres y a su gente en el nivel cero no ha resuelto el problema. Ha movido la dificultad al momento en que una persona es más necesaria. La respuesta, que el capítulo anterior argumentó extensamente, es que el ser humano conserva el sobre y la excepción, y se le da el ensayo y la explicación que mantienen viva la habilidad. El agente toma el bucle. La persona toma el límite.

## El Testigo y el Supervisor

Hay una frase que he usado en cada reunión sobre este tema durante tres años, y la pondré aquí porque es la versión más corta del argumento.

El MES tradicional es un testigo. El agente es un supervisor.

Un testigo es valioso y está libre de culpa. Vio lo que sucedió, puede ser llamado a testificar, y nadie espera que haya intervenido. Cuando un lote es retirado, el MES puede decirte qué lotes están afectados, y eso es un bien genuino, y es el bien que el software de fabricación de los últimos treinta años fue construido para entregar. Pero un testigo no puede ser culpado por lo que vio. Si la planta ejecutó la secuencia equivocada y envió los tapones equivocados, el MES producirá un registro perfecto del error, y el registro se usará en la reunión donde alguien más es culpado.

Un supervisor es un rol diferente. Un supervisor nota, decide, actúa y explica. Un supervisor puede ser interrumpido, puede ser anulado, y puede estar equivocado. Cuando el turno sale mal, el supervisor está en la sala donde se hace la pregunta, y se espera que la respuesta sea específica: ¿qué viste, qué hiciste, por qué, y qué harías diferente. Ese es un rol incómodo, y es el rol que la fábrica siempre le ha dado a una persona, y es el rol que un sistema ahora puede ocupar, mal al principio y luego mejor, siempre que el sobre esté escrito y el registro se mantenga.

El paso de testigo a supervisor es la totalidad de la Industria 6.0, y es más pequeño y más grande de lo que suena. Más pequeño, porque nada sobre la planta cambia: las prensas, los moldes, los tapones, los clientes son todos los mismos. Más grande, porque la pregunta *quién decidió esto* finalmente tiene una respuesta que no es un encogimiento de hombros, y la respuesta viene con un tiempo, una razón y un nombre.

En la planta de Lombardía, la nota que el agente dejó para el líder de turno a las seis en punto tenía once líneas. Decía lo que había visto, lo que había hecho, lo que no había hecho, y lo que quería que ella revisara. Ella la leyó en aproximadamente un minuto, la inicializó, y fue a mirar la prensa doce. Eso no es una revolución. Es un martes, y es el primer martes en treinta años en que la planta supo a las 2:41 y actuó a las 2:41, y el registro de ambos sobrevivió hasta la mañana.

Para juzgar a un supervisor, tienes que ver el cuerpo: las manos, la memoria, la voz, el papel que produce, la forma en que habla con el ERP. La Parte II abre ese cuerpo, pieza por pieza, comenzando con la habitación donde viven sus datos, que no es una habitación que nadie visite.
