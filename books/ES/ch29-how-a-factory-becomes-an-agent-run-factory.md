# Capítulo 29 --- Cómo una fábrica se convierte en una fábrica dirigida por agentes

La primera semana no cuesta nada, y eso es lo más importante de ella.

Es el ocho de enero, las ocho menos diez de la mañana, y dos ingenieros están de pie en el aparcamiento de Vetreria Bosco con un cuaderno de papel entre ellos. No se ha instalado ningún software. No se ha pedido ningún servidor. La nube privada que contendrá los datos aún no existe, y la herramienta que leerá la planta aún no existe, y el agente que decidirá aún no existe, y nada de eso es un problema, porque la primera semana no trata sobre ninguno de ellos.

El cuaderno tiene cuatro columnas, dibujadas a mano con una regla: la hora, la decisión, quién la tomó y cuánto tiempo transcurrió desde que la información estuvo disponible hasta que alguien actuó. La cuarta columna es la que estará vacía durante la mayor parte de la semana, porque nadie en la planta sabe la respuesta y nunca se le ha preguntado a nadie.

Los dos ingenieros son Tommaso Rea, a quien este libro ya ha presentado, y una joven de la integradora de sistemas de Bérgamo llamada Federica Nava. Les han dicho que sigan la planta y anoten lo que vean, y que no le expliquen nada a nadie, y que no sugieran nada, y que estén en el edificio para el cambio de turno a las seis de la mañana, el cambio de turno a las dos de la tarde y el cambio de turno a las diez de la noche.

Para el viernes tienen 214 decisiones.

Sesenta y una de ellas son la misma decisión, tomada sesenta y una veces: la proporción de cullet para el siguiente lote, que es nominalmente del 38 por ciento, que la casa de lotes ajusta a ojo y por costumbre, y para la cual nadie ha escrito nunca una regla porque todo el mundo lo sabe. Diecinueve de las 214 no tienen ninguna regla, ni siquiera una costumbre: se toman sobre la marcha cada vez por quien esté allí, y la misma persona las toma de manera diferente un martes y un viernes. Cuarenta y cuatro de ellas son tomadas por personas que no tienen autoridad para tomarlas y se toman de todos modos, porque la persona con la autoridad está en casa.

Y once de ellas no son decisiones en absoluto. Son la ausencia de una decisión: un número que se conocía, una pregunta que nunca se hizo, una acción que todo el mundo asumió que otra persona había tomado. Los ingenieros las escribieron en el cuaderno con un guion en la tercera columna, y el guion es la razón por la que se aprobó el proyecto.

![Diagram](../../assets/diagrams/d23-ninety-days.ES.svg)

## La semana que no instala nada

El estudio es la parte de los noventa días que todo el mundo quiere saltarse, y es la única parte que no se puede saltar, porque todo lo que viene después es una consecuencia de lo que encuentra.

El método no es complicado. Sigues la planta. Te paras en el extremo frío durante un turno y anotas cada vez que alguien toma una decisión que cambia lo que sucede después. Lo haces en tres turnos, porque el turno de noche toma decisiones diferentes del turno de día y la diferencia no está en ningún procedimiento. Preguntas, por cada una, tres preguntas: ¿qué información necesitabas?, ¿cuándo la tuviste? y ¿qué habría costado si te hubieras equivocado.

Al final de la semana tienes una lista, y la lista es el proyecto. No un documento de requisitos, que es una lista de lo que alguien quisiera, sino un inventario de decisiones, que es una lista de lo que la planta realmente hace. Los dos documentos nunca son iguales, y la brecha entre ellos es donde la mayoría del software de fábrica ha fallado durante treinta años: el documento de requisitos describe la planta que el comprador imagina, y el inventario describe la planta que está funcionando.

El inventario de Vetreria Bosco tenía tres tipos de entrada, y los tres tipos corresponden a las tres cosas que se le puede dar a un agente.

El primer tipo es una decisión con una regla que ya se conoce y simplemente no está escrita. La proporción de cullet es una. La regla existe en la cabeza del capataz de la casa de lotes, es correcta la mayor parte del tiempo, y nunca se ha escrito porque escribirla significaría defenderla. Estas decisiones son las más baratas de transferir, porque la planta ya ha acordado la respuesta; simplemente nunca ha registrado el acuerdo.

El segundo tipo es una decisión con una regla que está escrita y es errónea. La secuencia de cambio es una: el procedimiento dice que el juego de moldes está listo cuando sale del almacén, y los hombres que hacen el cambio saben que un juego que ha estado en el almacén durante la noche necesita veinte minutos en el horno de precalentamiento antes de poder usarse, y el procedimiento nunca ha mencionado el horno porque el horno se instaló en 2011 y el procedimiento se escribió en 2004. Una regla que está escrita y es errónea es más peligrosa que una regla que no está escrita, porque tiene autoridad.

El tercer tipo es una decisión sin ninguna regla, que toma una persona, bien o mal, y que es donde vive el verdadero juicio de la planta. Estas son las últimas en transferirse, y algunas nunca deberían transferirse.

La semana cuesta unos 9.000 euros, principalmente en el tiempo de dos personas, y produce un documento de once páginas que la planta usará durante tres años. Es el mejor retorno de la inversión de todo el programa y es la parte que un proveedor intentará comprimir en dos días de talleres, porque un proveedor recibe pago por software y el estudio no es software.

## Una página

La segunda semana produce la herramienta, y la herramienta es más pequeña de lo que cualquiera espera.

Los datos de la planta ya están ahí, en un historiador, en el MES, en el sistema de mantenimiento, en el ERP, y el trabajo de la herramienta no es recopilarlos. El trabajo de la herramienta es exponer las veinte cosas aproximadamente que el agente necesita saber y las seis cosas que puede hacer, en el idioma de la planta, con los nombres de la planta. La lista de capacidades es un portafolio, no una lista de verificación: la planta selecciona las veinte que sustentan su forma de producción y deja el resto en el estante, y la selección es la estrategia.

Las veinte cosas son aburridas: la tasa de extracción, las temperaturas de las zonas, la proporción de cullet del lote actual, el artículo en la línea, los tiempos de ciclo de las estaciones, el plan de cambio para las próximas doce horas, los juegos de moldes y su estado de precalentamiento, las órdenes de trabajo de mantenimiento abiertas en la línea, el técnico de guardia, las fechas de entrega del cliente para los pedidos de la próxima semana. Las seis cosas son las que importan, y están escritas en una página, y la página es el sobre.

Las primeras tres decisiones que el agente puede tomar están en esa página, y son las tres que el estudio encontró que son baratas, frecuentes y reversibles.

La primera es la retención de la tasa de extracción. El agente puede reducir la tasa de extracción hasta un ocho por ciento durante hasta quince minutos cuando una zona se desvía, y no puede tocar un quemador, y no puede hacerlo más de dos veces en una hora sin una persona. La segunda es el cambio. El agente puede mover un cambio hasta cuatro horas, en cualquier dirección, si el movimiento recupera tiempo de línea y no rompe una fecha de entrega al cliente. La tercera es el técnico. El agente puede llamar al técnico de guardia y autorizar hasta 2.000 euros de trabajo, y debe dejar un mensaje con un nombre y una hora si la llamada no es respondida.

Tres decisiones, una página, y un párrafo al final que dice lo que el agente nunca puede hacer, que es más largo que el resto de la página. Nada de gestión de quemadores. Nada de interbloqueo de seguridad. Nada de cambios a una receta validada. Nada de envíos. Nada de promesas al cliente más allá de la fecha ya en el ERP. Nada de dinero más allá de 2.000 euros. Ninguna acción en un lote que no haya sido medido por dos instrumentos, que es la cláusula que llegó después, en mayo, y a la que este capítulo volverá.

La página está firmada por Ferrero, por el propietario y por los líderes de turno, y se publica en la vitrina de vidrio, y es el único documento del proyecto que alguien en el piso lee. Eso no es una crítica a los otros documentos. Es una regla de diseño: si el sobre no cabe en una página, no es un sobre, es una política, y una política es algo con lo que la gente asiente.

## Sombra

La tercera semana es la que cambia las mentes, y las cambia sin hacer nada.

El modo sombra es simple de describir y difícil de vivir. El agente recibe todo, decide todo lo que puede decidir, y anota lo que habría hecho. Un ser humano entonces hace el trabajo como de costumbre, sin mirar la respuesta del agente hasta el final del turno. Al final del turno, se comparan las dos.

Durante tres semanas, nada de lo que el agente decide tiene efecto. La planta funciona exactamente como funcionaba antes. Y cada noche, a las diez y media, Rea y Nava y Gatti se sientan en la vitrina de vidrio y leen dos columnas: lo que hizo la planta, y lo que el agente habría hecho.

La primera semana produce 96 decisiones y 88 acuerdos. Los ocho desacuerdos son el documento por el que se recordará el proyecto, y el más valioso de ellos es el noveno día.

El agente propuso mover el cambio del jueves de las dos de la tarde a las once y media, para recuperar los cuarenta minutos perdidos por una desviación el miércoles por la noche. Tenía razón sobre el horario: el movimiento recuperó el tiempo y no rompió una fecha de entrega al cliente, y la aritmética era limpia. Se equivocó sobre los moldes. El juego para el artículo entrante había salido del almacén a las nueve de esa mañana y todavía estaba en el horno de precalentamiento, y el horario del horno estaba en una etiqueta de papel atada al caballete, y la etiqueta no estaba en ningún sistema, y el agente no sabía que el horno existía. Mover el cambio a las once y media habría puesto un juego de moldes frío en la máquina, y un juego de moldes frío produce vasos con una costura que falla el calibre, y la planta se habría enterado en el extremo frío con 900 vasos ya hechos.

Gatti dijo que no, en la reunión, en una frase: "Los moldes no están calientes".

La cláusula que surgió de ello es la mejor frase del sobre: ningún cambio puede programarse antes de la hora de la etiqueta de precalentamiento más veinte minutos, y la etiqueta se escanea. La cláusula costó una impresora de códigos de barras y dos días del tiempo de un técnico, y cerró un agujero que había estado abierto desde 2011, y nadie había caído en él porque los hombres que hacen el cambio tenían el horno en sus cabezas.

Para eso sirve el modo sombra. No es una prueba del agente. Es una prueba del propio registro de la planta, realizada por un sistema que no tiene vergüenza de hacer la pregunta que la gente es demasiado educada para hacer, que es: ¿dónde está escrito eso?

## Los dos operadores

La sexta semana es el piloto, y para la duodécima el agente tiene autoridad sobre las tres decisiones de la página, y la planta tiene dos opiniones al respecto, y ambas son correctas.

Samuele Rota, que tiene veintitrés años y lleva cuatro meses en la planta, confía completamente en ella, y su confianza es del tipo que debería preocupar a un gerente de planta. Hace lo que los vasos le dicen y no verifica, porque los vasos nunca se han equivocado en su experiencia, y su experiencia tiene cuatro meses de duración. Es el operador que el proveedor pondrá en el caso de estudio.

Elia Gatti, que lleva veintidós años en la planta y tiene autoridad para detener la línea, no confía en ella, y su desconfianza es del tipo que un gerente de planta debería atesorar. Lee el registro cada mañana. Verifica la tasa de extracción contra la temperatura de la zona a mano, dos veces por semana, sin una razón que pueda articular. Ha anulado al agente once veces en tres meses, y nueve de las once anulaciones fueron innecesarias, y lo sabe, y sigue anulando, y las dos que fueron necesarias son la razón por la que se le permite seguir haciéndolo.

La planta necesita a ambos y los necesita en esa proporción: una persona que usará la herramienta a su velocidad, y una persona que no le creerá, y un registro que registre a ambos. Una planta con solo la primera es una planta que se llevará sorpresas. Una planta con solo la segunda es una planta que ha comprado un costoso tablero.

La gestión del cambio es la parte difícil de los noventa días, y es difícil por una razón que ningún plan de proyecto contiene. El agente no amenaza el trabajo del operador. Amenaza la autoridad informal del líder de turno, y la autoridad informal es donde vive el verdadero conocimiento de la planta.

Un líder de turno es la persona que sabe que los moldes necesitan veinte minutos, que la proporción de cullet debería ser 39 en un febrero húmedo, que el técnico llegará a las siete menos diez si le dices que la línea está funcionando. Ese conocimiento es su posición, y no está escrito en ninguna parte, y un sistema que lo escribe y actúa en consecuencia ha, de una manera pequeña y real, tomado algo de él. No lo dirá, porque suena pequeño, y no es pequeño.

La respuesta no es tranquilizarlo. La respuesta es darle el sobre. El líder de turno es la persona que escribe la página, y la persona que puede cambiarla, y la persona a quien se llama cuando el agente quiere una segunda llave. No pierde autoridad ante el agente; sube un nivel, de tomar la decisión a establecer los términos bajo los cuales se toma. Eso es un ascenso, y tiene que describirse como tal, frente al propietario, o no se creerá.

La misma idea tiene cincuenta años y proviene de la planta que todo el mundo cita y nadie copia. En Toyota, en las décadas posteriores a la guerra, Taiichi Ohno construyó una línea donde cualquier trabajador podía tirar de un cordón y detenerla. El cordón no era la innovación; la innovación era lo que sucedía después, que era que el líder de equipo venía, y el problema se arreglaba, y nadie era culpado. Un cordón que detiene una línea y hace que el que tira sea reprendido es un cordón que nadie tira. El andon funciona porque la autoridad para detener se distribuye a la persona más cercana al problema y el soporte está garantizado.

El agente es un andon que se tira solo. Nota, detiene lo que necesita detener, y llama a la persona cuyo trabajo es venir. Lo que nunca debe convertirse es en un cordón que detiene la línea y deja al líder de turno explicándolo por la mañana.

W. Edwards Deming, quien enseñó a los japoneses el control estadístico de procesos en 1950 y pasó el resto de su vida diciendo a los gerentes estadounidenses que lo habían malinterpretado, expresó el argumento en una frase que todo gerente de planta debería tener en la pared: la abrumadora mayoría de los problemas pertenecen al sistema, no a la persona. Un trabajador no puede arreglar un proceso que fue diseñado para producir el defecto. Si eso es cierto, entonces la decisión sistémica pertenece al sistema, y la persona queda libre para la decisión que es genuinamente suya, que es la que el sistema nunca ha visto antes.

## Tres frases

La transición tiene un vocabulario, y tiene tres frases de largo, y la planta las recorre en orden.

La primera es: *qué está tarde, y por qué*. Es una pregunta, y no conlleva ninguna autoridad. Cualquiera puede hacerla, y la respuesta no cuesta nada, y la respuesta es lo primero que una planta descubre sobre sí misma: no que las cosas están tarde, lo que todo el mundo sabía, sino la razón, que generalmente no es la razón de la reunión. En Vetreria Bosco la primera respuesta fue que el 61 por ciento de los retrasos provenía de cuatro decisiones, todas ellas en la casa de lotes, ninguna de ellas en la ruta crítica sobre la que la planta había estado discutiendo durante dos años.

La segunda es: *qué harías tú*. Es una propuesta, y conlleva la autoridad de una opinión. El agente responde con una acción, una razón, una confianza y un costo, y el humano decide. Esta es la frase del piloto, y es la frase en la que la mayoría de las plantas deberían quedarse más tiempo del que quieren, porque es donde la planta aprende lo que el agente sabe y el agente aprende lo que la planta aceptará.

La tercera es: *hazlo y dímelo*. Es una instrucción, y conlleva autoridad. El agente actúa, e informa, y el informe no es una cortesía; es el precio de la autoridad. Una planta que dice *hazlo* sin exigir el *dímelo* no ha transferido autoridad, la ha abandonado.

Las tres frases son también la escalera del sexto capítulo, en la única forma que un gerente de planta usará jamás. L0 es un sistema que ejecuta. L1 es *qué harías tú*. L2 es *hazlo y dímelo*. L3 es *hazlo dentro del sobre y dímelo cuando estés fuera de él*. L4 es una planta que es dueña del resultado, y casi nadie está allí, y los que dicen estarlo generalmente han confundido un buen trimestre con un sistema.

La objeción a todo esto es que noventa días es una ficción, y que una planta real lleva dos años, y que el cronograma es el tipo de cosa que un consultor pone en una propuesta para hacer que la primera factura parezca progreso.

La objeción tiene razón sobre los dos años y está equivocada sobre los noventa días, porque no son lo mismo. Noventa días no es el tiempo para cambiar una fábrica. Es el tiempo para hacer la primera transferencia de autoridad, y para hacerla lo suficientemente pequeña como para que pueda revertirse. Un programa que tarda dos años en llegar a su primera transferencia ha pasado dos años sin evidencia, y un programa sin evidencia es un programa que sobrevive gracias a la creencia del patrocinador, y los patrocinadores cambian de trabajo.

Hay una calificación honesta. Los noventa días asumen que la planta tiene datos: un historiador, un MES, un sistema de mantenimiento, un ERP que se pueda leer. Una planta sin ellos necesita una fase cero, y la fase cero toma el tiempo que tome, y ningún cronograma debería fingir lo contrario. Las plantas de este libro tenían los datos. Por eso estaban en este libro.

## Día noventa

La revisión es el ocho de abril, en la sala de reuniones junto a la oficina de ventas, y dura dos horas, y produce una página.

La latencia mediana de decisión es de cuatro minutos, desde tres horas y cuarenta. La tasa de desecho del artículo de paredes delgadas es del 1.9 por ciento, desde el 3.4. La eficiencia general del equipo es del 74.5 por ciento, desde el 71.4, y la ganancia es casi toda en calidad y en rendimiento, y nada de ella está en disponibilidad, que es el número que la planta había estado persiguiendo durante dos años. Dos cambios a la semana están siendo movidos por el agente, y la planta ha dejado de perder las tardes de jueves por ellos. La proporción de cullet tiene una regla escrita por primera vez desde que se construyó la planta, y la regla es 39 en un mes húmedo y 41 en uno seco, y el capataz de la casa de lotes la escribió, y es suya.

La página también tiene una columna que la planta no esperaba, que es la lista de cosas que no se movieron. El horno sigue siendo el cuello de botella y lo será hasta la reconstrucción. El paletizador todavía se detiene dos veces por semana por un sensor que nadie ha reemplazado. El cliente en Verona todavía está esperando una fecha que la planta no puede prometer, porque la promesa depende de una empresa de transporte que no comparte sus datos. Y Gatti todavía anula al agente aproximadamente una vez por semana, y la recomendación de la revisión, por escrito, es que debería seguir haciéndolo.

La última línea de la página es la que Ferrero lee dos veces. Dice que el sobre es ahora el documento de la planta y no del proveedor, que ha sido enmendado cuatro veces en noventa días, y que las cuatro enmiendas son lo más valioso que el proyecto produjo, porque cada una es un lugar donde la planta descubrió algo sobre sí misma que había estado haciendo por costumbre.

La sala se vacía. Ferrero se queda un momento con la página en la mano, y le hago la pregunta que le he hecho en cada planta, que es qué le diría a un gerente de planta que empezara el lunes.

Ella lo piensa más de lo que espero.

"No empieces con la tecnología", dice. "Empieza con las cuatro decisiones que tomas todos los días y no puedes explicar. Luego averigua quién las toma cuando no estás allí".

Los primeros noventa días terminan allí, con una página, cuatro enmiendas, y un líder de turno que todavía anula al sistema una vez por semana y tiene razón dos veces por temporada.

Un año después, a las 6:38 de la mañana, el teléfono en la pared estará en silencio, porque la llamada que solía llegar a las 6:40 ya ha sido respondida.
