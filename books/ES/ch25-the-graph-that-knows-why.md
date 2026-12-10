# Capítulo 25 --- El gráfico que sabe por qué

"¿Por qué subió el desecho en marzo?"

La pregunta se formula a las ocho y cuarto de un martes de abril, en el cubículo de vidrio junto a la línea de conformación, por Ilaria Bianchi, quien lleva cuatro años dirigiendo calidad en Vetreria Bosco y lo pregunta con la voz plana de alguien que ya lo ha hecho dos veces y ha obtenido dos respuestas distintas.

La primera respuesta vino de la reunión de turno, y fue el cullet. Siempre es el cullet. Desde que el procesador del valle comenzó a enviar más vidrio de envase y menos vidrio plano, la planta ha aprendido a sospechar de la casa de lotes como un hombre con una rodilla mala sospecha del clima. La segunda respuesta vino de mantenimiento, y fueron los moldes, que son viejos, y que todos coinciden en que deberían reemplazarse, y que no se reemplazarán este año porque un juego cuesta €34,000.

Bianchi no cree en ninguna de las dos, y tiene una razón: el desecho no aumentó en la casa de lotes. Aumentó en una sección.

Ella escribe la pregunta como se la diría a un colega, y la respuesta tarda cuarenta segundos, y la mayoría de esos segundos se pasan mostrando su trabajo.

El recorrido es así. Desecho en la sección tres, en marzo, por código de defecto. El aumento más grande no está en piedras o cordones, que son defectos de fundición, sino en grietas y fisuras encontradas en el extremo frío, con un alza de 1.3 puntos. Esos defectos se atribuyen al artículo, y el artículo es un vaso de pared delgada con un muro de 2.8 milímetros que la planta ha estado fabricando desde enero. La ruta del artículo lo lleva por la sección tres y ninguna otra sección, porque la sección tres es la única configurada para la pared delgada. El defecto comienza el siete de marzo y está plano antes de eso. El seis de marzo hay una orden de trabajo de mantenimiento en la sección tres: se limpió el circuito de enfriamiento del molde. La orden de trabajo se cerró en cuarenta minutos con la nota *completado, sin desviación*. El circuito tiene un manómetro y no tiene caudalímetro, por lo que el único registro del flujo es la posición de una válvula que un técnico ajustó a ojo después de la limpieza, y la posición que fijó fue un cuatro por ciento menor que la posición que había tenido desde que se puso en servicio la sección.

Tres candidatos regresan con la respuesta. El evento de mantenimiento, con una confianza de 0.58. El lote de cullet, con 0.21, porque la proporción se mantuvo en 39 todo el mes y el gráfico puede ver que los registros de lotes son planos. Un nuevo operador en el extremo frío en la segunda semana, con 0.06, que el gráfico marca como una correlación y se niega explícitamente a llamar causa, porque los defectos no siguen sus turnos. Y un resto de 0.15 para las causas que el gráfico no puede ver.

Bianchi lo lee dos veces y luego hace lo que importa, que no es aceptarlo. Camina hasta la sección tres con un caudalímetro prestado del taller de mantenimiento, y mide el circuito, y el flujo está un cuatro por ciento bajo, y se queda allí un momento con el instrumento en la mano sintiendo la satisfacción particular de alguien cuya sospecha ha sido confirmada por un número.

El desecho en abril es del 1.9 por ciento. Nadie en la planta recuerda la reunión.

## La forma de una relación

Un gráfico no es un cuadro. La palabra se usa para ambos, y la confusión le cuesta a las plantas una gran cantidad de dinero, así que vale la pena ser preciso.

Un cuadro es una imagen de un número. Un gráfico, en el sentido que este capítulo usa, es un conjunto de cosas y un conjunto de conexiones entre ellas: nodos y aristas. Los nodos en Vetreria Bosco son pedidos, artículos, lotes, materiales, máquinas, secciones, moldes, personas, turnos, defectos, órdenes de trabajo, documentos y clientes. Las aristas son las relaciones: este lote se fabricó en esta sección, a partir de este lote de cullet, por esta cuadrilla, bajo esta revisión de esta instrucción de trabajo, y produjo estos defectos, que fueron encontrados por este inspector en esta estación.

El MES ya tiene la mayoría de esos hechos, y esta es la parte que sorprende a las personas que nunca han abierto uno: los datos nunca faltaban. Lo que faltaba era la capacidad de ir de un hecho a otro sin que un ser humano llevara el hilo. En una base de datos relacional, los hechos están en tablas, y unir tres tablas es una consulta que alguien tiene que escribir. En un gráfico, están como relaciones, y unirlas es lo que hace la estructura.

La jerarquía que la planta ya tiene, ISA-95, responde a una pregunta diferente. Te dice dónde pertenece una cosa: esta sección es parte de esta línea, que es parte de este sitio, que es parte de esta empresa. Eso es un árbol, y un árbol es muy bueno para la propiedad y muy malo para la causa, porque la causa no respeta la propiedad. El defecto está en la sección, el circuito de enfriamiento se limpió bajo una orden de trabajo, la orden de trabajo cita un procedimiento, el procedimiento se revisó en 2019, la revisión cambió la posición recomendada de la válvula, y el técnico que hizo la limpieza había sido entrenado en la revisión de 2016. Cada una de esas cosas pertenece a una rama diferente del árbol. El gráfico es la única estructura en la que están adyacentes.

![Diagrama](../../assets/diagrams/d21-knowledge-graph.ES.svg)

La relación que llevó la respuesta en Vetreria Bosco no era la interesante. Era una arista simple entre una orden de trabajo y una sección, con una fecha, y la razón por la que nunca se había usado es que nadie había necesitado hacer una pregunta que cruzara de calidad a mantenimiento y viceversa en menos de un día. El gerente de calidad le preguntó a mantenimiento, mantenimiento le preguntó al técnico, el técnico recordó haber limpiado el circuito pero no la válvula, y la respuesta murió en el pasillo entre dos departamentos que están a cuarenta metros de distancia.

Un gráfico es una memoria de relaciones, y las relaciones es donde viven las causas. Esa oración es todo el argumento técnico, y todo lo demás en este capítulo es una consecuencia de ella.

La industria tiene un segundo nombre para la misma idea, aplicada a la fontanería en lugar de a la pregunta. Lo llama data fabric: una capa semántica sobre los sistemas que ya existen, para que el historiador, el MES, el sistema de mantenimiento y el ERP se presenten como un conjunto de cosas y un conjunto de relaciones, en lugar de cuatro vocabularios y una carpeta de exportaciones. La tela no es un producto que instalas y olvidas. Es el acuerdo sobre cómo se llama una cosa, mantenido por alguien, que es el trabajo menos glamoroso de la planta y el que decide si todo esto funciona.

## El proceso que no estaba escrito

La segunda cosa que el gráfico guarda es el proceso tal como se ejecuta realmente, que no es el proceso del procedimiento.

Este es el trabajo que la industria llama inteligencia de procesos, y comienza con un registro de eventos: cada escaneo, cada firma, cada inicio y parada, con una marca de tiempo y una persona adjunta. El registro ya existe, porque el MES lo escribe, y nadie lo lee como un todo, porque leerlo como un todo produce un diagrama con cuatrocientas cajas que ningún ser humano puede usar.

Cuando el agente leyó el registro en Vetreria Bosco, encontró que el proceso tal como se ejecuta tiene un 38 por ciento más de pasos que el proceso documentado. Parte de eso es desperdicio: un doble escaneo en el paletizador que un supervisor introdujo en 2020 para detectar un error de etiquetado y nunca eliminó; un pesaje manual en el extremo frío que duplica una lectura de báscula; una segunda firma en un documento que no ha requerido dos firmas desde una auditoría en 2018.

Y parte de ello es lo opuesto al desperdicio. Es la parte del proceso que lleva la calidad, hecha por personas que la inventaron porque funcionó, y que no está escrita en ninguna parte.

El ejemplo más claro es el inspector del extremo frío. El procedimiento dice: inspeccionar el primer pallet después de cada cambio, tomar una muestra de un vaso cada cincuenta, registrar el código de defecto. Lo que el inspector realmente hace, y lo que el registro muestra como un pequeño desvío en la secuencia de escaneos, es caminar el largo del lehr una vez por hora y golpear el tercer rodillo con una vara de latón, escuchando. El rodillo es el que lleva los vasos fuera del túnel de recocido, y cuando su cojinete comienza a fallar, se ralentiza por unas pocas revoluciones por minuto, y los vasos comienzan a deformarse por una fracción de milímetro, y el inspector lo oye dos días antes de que el indicador lo vea. Lo ha estado haciendo durante once años. No aparece en ningún procedimiento. Cuando se jubile, desaparecerá, y la planta no sabrá lo que perdió hasta la primera semana mala.

Un mapa de procesos que solo eliminara desperdicio habría borrado ese paseo, porque un paseo sin un escaneo al final parece nada. El gráfico lo conserva, porque el gráfico registra lo que sucedió en lugar de lo que debería haber sucedido, y la diferencia entre esos dos es donde vive el conocimiento real de una planta.

## La pregunta en una oración

El tercer cambio es el más pequeño de describir y el más grande de vivir: la planta dejó de pedir informes y empezó a hacer preguntas.

Antes, el ritual era mensual. Alguien en la oficina ejecutaba una consulta, la exportaba, creaba un archivo, formateaba un cuadro y lo presentaba en una reunión donde los primeros diez minutos se gastaban en establecer qué significaban los números y los siguientes veinte en discutir si eran correctos. El informe era un destino. Fue diseñado una vez, para una pregunta que alguien tuvo en 2019, y siguió produciéndose cada mes porque existía.

Ahora Bianchi hace una pregunta en italiano, en el lenguaje que usaría en la máquina de café, y obtiene una respuesta con su recorrido adjunto. No un tablero: una página, con tres oraciones al principio, un cuadro que la pregunta requiere, y una lista de lo que se verificó y se encontró que no importaba. Si hace una pregunta diferente el jueves, obtiene una página diferente, y la página se desecha, porque la página nunca fue el punto. El punto era la respuesta, y la respuesta era para una persona, en un día, sobre una decisión.

Esto es lo que significa decir que un tablero es una salida y no un destino. La herramienta de inteligencia empresarial que la planta ya posee, Power BI, sigue en el edificio, y sigue siendo útil, y ahora es lo que el agente escribe cuando alguien necesita una vista que se mirará cada mañana durante un mes. La diferencia es quién la construye. Una vista que se usará cuarenta veces al año vale una tarde del tiempo de un analista. Una vista que se usará una vez vale cuatro segundos, y cuatro segundos es lo que ahora cuesta.

La página generada tiene una propiedad que el informe antiguo no tenía, y es la razón por la que la planta confía en ella: muestra la pregunta a la que respondió. Si Bianchi pregunta por qué aumentó el desecho en marzo, la página dice *desecho, sección tres, marzo, contra febrero y contra el mismo artículo en enero*, y si quería algo más, puede ver, en la primera línea, que pidió algo más. Un informe oculta su pregunta. Una respuesta generada no puede, porque la pregunta es lo único que la hizo.

A las cinco y cuarenta del mismo martes, la oficina de ventas hace una pregunta propia, y es del tipo que solía costar un día. Un cliente en Verona quiere saber si los doce mil vasos del pedido pueden llegar una semana antes, porque la apertura de un hotel se movió. La ruta antigua es una llamada telefónica a la planta, un paseo al cubículo de vidrio, una mirada al programa, una segunda llamada telefónica, y una promesa basada en lo que el planificador puede ver en una pantalla. La nueva ruta es una oración escrita en un cuadro, y la respuesta regresa en nueve segundos con el recorrido adjunto: el pedido puede moverse cuatro días, no siete, porque la corrida ámbar del veinticuatro está fija por el cambio de color, y la única forma de ganar los otros tres días es dividir la entrega, lo cual el almacén del cliente no aceptará porque tiene un solo muelle.

El gerente de ventas lo lee, llama al cliente y dice cuatro días. No sabe cómo lo sabe la planta. No necesita saberlo. Lo que necesita es que la respuesta llegara con una razón que pueda repetir por teléfono, y que la razón sea la misma que la planta daría si el ingeniero del cliente llamara de vuelta en una hora y hiciera una pregunta más difícil.

Ese es el significado práctico del acceso en lenguaje natural a una fábrica, y es mucho más aburrido de lo que la frase sugiere. Nadie está chateando con la planta. Un hombre está haciendo una pregunta que siempre ha hecho, y obteniendo una respuesta en segundos en lugar de un día, y la respuesta no es un párrafo de prosa sino un recorrido con números.

## Dos mapas

La idea de que una relación puede ser evidencia es más antigua que el software por un siglo y medio, y llegó dos veces en la misma década, en dos ciudades, en dos formas que siguen siendo las dos formas del argumento.

En Londres, a finales del verano de 1854, un brote de cólera mató a más de quinientas personas en Soho en diez días. La teoría aceptada era la miasma: enfermedad transportada por el aire viciado. John Snow, un médico que había pasado años en las propiedades anestésicas del éter y el cloroformo, no lo creía, e hizo algo que hace un gráfico: dibujó las relaciones. Marcó las muertes en un mapa de las calles, y marcó las bombas, y las marcas formaron una forma. Las muertes se agrupaban alrededor de la bomba en Broad Street, y se diluían a medida que crecía la distancia desde ella, y donde no se diluían, había una razón. Los trabajadores de la cervecería en Broad Street fueron en gran parte salvados, y la cervecería tenía su propio pozo. El asilo en Poland Street tenía su propia bomba, y sus internos morían a una tasa más baja. Una viuda en Hampstead murió, y le había gustado el sabor del agua de Broad Street y se la hacían llevar.

Snow no detuvo el brote. El mango de la bomba de Broad Street fue retirado el ocho de septiembre, por instrucción de la junta parroquial, y para entonces la epidemia ya estaba en declive, y el declive ha sido reclamado por ambos bandos desde entonces. Lo que Snow hizo fue diferente y más duradero: hizo visible una relación, e hizo que la explicación competidora pagara un precio. La teoría de la miasma no podía decir por qué la cervecería se salvó. La teoría del agua sí podía.

Siete años antes, en Viena, Ignaz Semmelweis había hecho lo mismo con una tabla en lugar de un mapa. En el Hospital General, la primera clínica de obstetricia, atendida por estudiantes de medicina que llegaban a la sala desde la sala de autopsias, tenía una tasa de mortalidad por fiebre puerperal varias veces mayor que la segunda clínica, atendida por parteras. Semmelweis buscó la diferencia, y la diferencia no era el aire, el hacinamiento o el clima, porque esos eran los mismos a ambos lados del pasillo. La diferencia era lo que los estudiantes llevaban en las manos. En mayo de 1847 les ordenó lavarse con cal clorada, y la mortalidad en la primera clínica cayó de aproximadamente el 18 por ciento en abril a aproximadamente el 1 por ciento en agosto. Fue ignorado, luego resistido, luego despedido, y murió en un manicomio a los cuarenta y siete.

Ambos hombres hicieron lo mismo, y es lo que trata este capítulo. No recopilaron más datos. Conectaron los datos que tenían, a lo largo de una relación que nadie había pensado en dibujar: una muerte con una calle, una muerte con una sala, una sala con una práctica. La relación fue el descubrimiento.

## La objeción

La objeción es la que todo estadístico en la sala hará, y merece ser hecha en voz alta.

Un gráfico te encontrará una historia. Dale suficientes aristas y suficiente tiempo, y conectará un aumento de desecho con una orden de mantenimiento, y también con la fase de la luna, y la conexión con la orden de mantenimiento se verá tan convincente como la conexión con la luna, porque ambas son líneas trazadas entre dos puntos. La planta actuará entonces basándose en la historia, y la historia estará equivocada, y el error será más difícil de desalojar que la ignorancia, porque tendrá un diagrama.

Este es el argumento más fuerte contra todo lo de este capítulo, y la respuesta no es que el gráfico sea cuidadoso. La respuesta es que el gráfico está obligado a mostrar cuatro cosas cada vez, y tres de ellas no son la respuesta.

La primera es la confianza, y no es un adorno. El 0.58 junto al evento de mantenimiento es una declaración sobre cuánta de la varianza explica la relación, y se calcula, y a veces está equivocado, y sigue siendo mejor que una frase en una reunión que no lleva ningún número.

La segunda son las alternativas, clasificadas, con sus propias confianzas, para que la persona que lee pueda ver que el cullet fue considerado y clasificado en 0.21 en lugar de ignorado. Una respuesta única es una afirmación. Una lista clasificada es un argumento.

La tercera es el registro negativo: lo que se verificó y se encontró que no importaba. Humedad, el lote de arena, el lehr, el juego de moldes, los turnos del nuevo operador. Esa lista es la parte más valiosa de la página y la parte que un informe humano nunca contiene, porque un informe humano describe lo que el autor cree y no lo que el autor descartó.

La cuarta es el requisito de que cada causa termine en un nodo en el que alguien pueda actuar. Una causa que termina en "el mercado" o "el clima" no es un hallazgo; es un encogimiento de hombros con un gráfico. El evento de mantenimiento termina en una válvula, y una válvula se puede ajustar, y un procedimiento se puede corregir, y se puede comprar un caudalímetro por €1,400, que es lo que la planta hizo en abril.

Esa cuarta propiedad tiene un nombre en la industria, y el nombre es analítica prescriptiva, que es una frase grandiosa para la oración que viene después de *por qué*. El diagnóstico no vale nada por sí solo. Lo que la planta compró en abril no fue el conocimiento de que el flujo de enfriamiento era bajo; fueron cuatro acciones con un precio y un responsable, en el orden en que deben tomarse, y la última de ellas fue una orden de compra que una persona firmó.

Hay un límite, y es honesto declararlo. El gráfico sabe lo que la planta registró. En el límite de la empresa se queda ciego: el horno del procesador de cullet, la planta de lavado de la cantera de arena, el almacén del cliente. Cuando la causa está afuera, el gráfico solo puede decir que las variables propias de la planta no explican la varianza, y un resto de 0.15 que dice *no aquí* es una respuesta útil, y no es lo mismo que una respuesta.

## El recorrido

Los cuarenta segundos de Bianchi cambiaron un ajuste de válvula, una revisión de procedimiento y una orden de compra, y el desecho de la planta en abril fue del 1.9 por ciento contra el 3.4 en marzo, lo que, a 2,000 vasos por hora, son unos 250,000 vasos al año que ya no se fabrican dos veces.

Pero el número no es la razón por la que he dedicado un capítulo a esto. La razón es la forma de la pregunta. Durante treinta años, la fábrica ha podido responder *qué*, *cuándo* y *cuánto*, y los ha respondido con una competencia que este libro ha dedicado mucho espacio a admirar. *Por qué* era la pregunta que no podía responder, porque *por qué* no es una columna. Es un camino, y un camino está hecho de relaciones, y las relaciones siempre estuvieron allí, en once sistemas, esperando algo que pudiera recorrerlas.

Lo que el agente agregó no fue inteligencia en el sentido que significan los folletos. Fue la paciencia para recorrer un camino de once aristas, en cuarenta segundos, sin aburrirse en la arista cuatro, y la disciplina para decir cuán seguro estaba cuando llegó.

Hay una cosa más que el recorrido produjo, y es la que lleva al próximo capítulo. Cuando Bianchi hizo su pregunta, la respuesta llegó a una pantalla en una oficina, a las ocho y cuarto, y la leyó con las dos manos libres, porque no sostenía nada. El hombre que podría haberle dicho lo mismo en once segundos estaba en la sección tres con una vara de latón en la mano, golpeando el tercer rodillo del lehr, escuchando un cojinete, y llevaba guantes.

El gráfico es invisible. El operador necesita verlo, con ambas manos libres, de pie frente a la máquina que describe.
