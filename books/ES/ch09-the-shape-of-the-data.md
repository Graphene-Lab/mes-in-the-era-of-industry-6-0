# Capítulo 9 --- La forma de los datos

En la sala de embotellado de Acque Alpina, en Trentino, hay una pantalla al final de la línea que Irene Dallago llama el muro de números. Es un monitor grande montado a la altura de los ojos junto al paletizador, y muestra unos cuarenta valores en una cuadrícula, cada uno con un nombre de etiqueta, un valor actual y un pequeño cuadrado de color que es verde a menos que algo esté mal. Veinticuatro mil botellas por hora pasan frente a ella. La línea es ruidosa, la luz es blanca y la pantalla es lo único en la sala que no se mueve.

Pasé una tarde frente a ella con una impresión de la lista de etiquetas del historiador, que tiene cuatrocientas páginas, y jugué un juego que recomiendo a cualquiera que quiera entender por qué fallan los proyectos de integración. Señalé una etiqueta y pregunté qué medía. La mayoría de las veces Irene lo sabía. A veces no lo sabía, y llamaba al técnico de mantenimiento, y él lo sabía. Dos veces tuvimos que llamar a alguien que se había jubilado.

La etiqueta que terminó el juego se llamaba `AI_1047`. Estaba en medio de un grupo de entradas analógicas en la línea de carbonatación, y su valor era cero. Había sido cero durante mucho tiempo. Irene pensó que era un transmisor de presión. El registro de mantenimiento, que es una hoja de cálculo mantenida por el técnico y reconciliada por última vez en 2019, decía que el transmisor en ese bucle había sido reemplazado en 2018 y el nuevo había sido cableado a una entrada diferente, y que el canal antiguo se había dejado en el programa porque eliminarlo requería una descarga, y una descarga requería una parada, y la parada nunca se había programado por esa razón.

Así que `AI_1047` había estado escribiendo un cero cada segundo desde 2018. El historiador había guardado cada uno de ellos. Ocho años, a una muestra por segundo, son unos doscientos cincuenta millones de ceros, y se almacenaban con el mismo cuidado que la temperatura del pasteurizador, comprimidos en el mismo archivo, respaldados en el mismo disco y copiados cada viernes a un disco que alguien se lleva a casa.

Hice la pregunta obvia. «¿Por qué lo guarda el historiador?»

«Porque nadie le dijo que no lo hiciera», dijo Irene.

Esa es la condición de los datos industriales en una frase. La fábrica no carece de datos. Carece de significado, y las dos no son la misma carencia.

## Ocho años de ceros

Los ceros son graciosos durante aproximadamente un minuto, y luego dejan de serlo, porque son un síntoma de un problema estructural que cuesta más que cualquier proyecto individual en este libro.

Un historiador es una máquina para guardar números. Es muy bueno en eso. No sabe qué es un número. Sabe que existe una etiqueta, que tiene un nombre, que tiene un tipo de datos, que tiene una marca de tiempo y que llegó un valor. Guardará el valor ya sea que el transmisor esté vivo, muerto, desconectado o informando un código de falla como un número. Lo guardará ya sea que la etiqueta se haya renombrado en el PLC, en cuyo caso guarda el nombre antiguo y los valores nuevos, o ya sea que la misma señal física se haya asignado a dos etiquetas, en cuyo caso guarda ambas y difieren por un desplazamiento de calibración que nadie recuerda.

He visto una planta donde el mismo caudalímetro estaba asignado a tres etiquetas, y las tres eran utilizadas por tres informes diferentes, y los informes habían estado en desacuerdo durante cuatro años. El desacuerdo se había notado, discutido y resuelto con una regla práctica: usar la del informe de producción, porque es la que ve el cliente. Esa regla es una decisión, y fue tomada por nadie, y vive en la cabeza de un planificador que se jubila el año que viene.

El costo de esto no es el almacenamiento. El almacenamiento es barato, y doscientos cincuenta millones de ceros cuestan menos que la máquina de café. El costo está en cada análisis que tiene que ser dicho, por una persona, cuál de los cuarenta mil números se puede confiar. Esa conversación ocurre en cada planta, cada semana, y es la razón por la que un científico de datos que se une a un fabricante dura aproximadamente un año. Los datos están ahí. Simplemente no significan nada, y la persona que sabe qué significan es la persona que está a punto de jubilarse.

## La libra y el newton

En la mañana del 23 de septiembre de 1999, una nave espacial llamada Mars Climate Orbiter llegó a Marte después de nueve meses de vuelo y no pasó sobre la atmósfera como estaba planeado. Entró en ella. La misión se perdió, y el costo fue de ciento veinticinco millones de dólares.

La causa, cuando se encontró, fue una unidad. Los datos del propulsor que un contratista suministró al equipo de navegación estaban en libras-fuerza por segundo. El software de navegación que los consumía esperaba newton-segundos. Los dos números difieren por un factor de aproximadamente cuatro y medio, y el error, aplicado a cada pequeño disparo del propulsor durante nueve meses de navegación, se acumuló en una trayectoria que estaba lo suficientemente desviada como para destruir la nave espacial. No fue un fallo de la física, ni de la ingeniería, ni de la competencia de nadie en su propio dominio. Fue un fallo en el límite entre dos dominios que cada uno había hecho su trabajo correctamente y no se habían puesto de acuerdo en qué significaba un número.

He pensado en esa misión más que en cualquier otro evento en la historia del software, porque la versión industrial de ello sucede todos los días, en silencio, en una hoja de cálculo que nadie posee.

La cristalería compra cullet por tonelada y el horno se carga por kilogramo, y la conversión es 1,000, y es correcta, y está escrita en tres lugares. La línea de embotellado mide el jarabe en litros por hora y la receta está en gramos por litro, y la densidad es una función de la temperatura, y la función está en un carpeta. El proveedor de un constructor de máquinas cotiza un peso de fundición en kilogramos y el diseño está en milímetros y la densidad del hierro fundido es 7.2 gramos por centímetro cúbico, y la persona que sabe eso es la que ha estado allí más tiempo. Ninguno de estos es un desastre. Cada uno de ellos es un lugar donde un número puede estar equivocado por un factor, y el factor es invisible, porque el número parece un número.

El orbitador de Marte es la versión de esto que salió en los periódicos. La versión de la fábrica es un lote de 2,400 kilogramos que se cargó con 2,400 libras, que es un lote de 1,089 kilogramos, y el reactor no se desbordó, y el rendimiento fue bajo, y la investigación tomó tres semanas y terminó con una nota en un procedimiento. Ese es el costo ordinario de una unidad faltante: no una nave espacial, solo un mal mes.

## Cuatro protocolos y un espacio de nombres

La fábrica ha estado resolviendo el problema del transporte durante cuarenta y cinco años, y lo ha resuelto bien. El problema que no ha resuelto es el problema del significado, y la diferencia entre los dos es la diferencia entre un servicio postal y una libreta de direcciones.

Modbus apareció en 1979, de Modicon, y es la razón por la que una máquina de 1985 aún puede ser leída por un sistema de 2026. Es un protocolo de economía asombrosa: un número de registro, un código de función, un valor, una suma de verificación. No tiene concepto de nombre de etiqueta, unidad o marca de tiempo. Tiene un número y una dirección, y todo lo demás es una convención que dos ingenieros acordaron una vez, en una sala, y escribieron en un documento que ahora está en un cajón.

OPC apareció en 1996 y puso un nombre al registro. Fue construido sobre las tecnologías de Windows de la época, e hizo para los años 1990 lo que Modbus había hecho para los años 1980: hizo que los datos fueran alcanzables por software que no era el propio software de la máquina. Luego, en 2006, llegó OPC UA, estandarizado más tarde como IEC 62541, e hizo tres cosas a la vez. Movió el protocolo fuera de Windows. Agregó seguridad, para que un cliente pudiera autenticarse y un mensaje pudiera cifrarse. Y agregó un modelo de información, que es la parte que importa aquí: OPC UA no solo transporta un valor, transporta el tipo de cosa a la que pertenece el valor, y el tipo puede tener una estructura, y la estructura puede decir que esto es una temperatura en grados Celsius perteneciente a una zona de un horno.

MQTT llegó en 1999, de un problema en oleoductos, y es un protocolo de publicación y suscripción: un dispositivo publica en un tema, y cualquiera que se haya suscrito a ese tema lo recibe. Es ligero, sobrevive a redes malas, y es la razón por la que un sensor con batería puede reportar durante un año. Sobre él, la Fundación Eclipse publicó una especificación llamada Sparkplug, que agrega un modelo de estado y una estructura de temas, para que un suscriptor pueda saber no solo que llegó un valor, sino si el dispositivo que lo envió está en línea, y qué tipo de dispositivo es.

Cuatro protocolos, cuatro épocas, y una planta tendrá los cuatro funcionando a la vez, porque las máquinas duran treinta años y los protocolos no. Eso no es un problema que resolver; es una condición que gestionar. La herramienta de gestión es una convención de nombres, y la industria se ha asentado en un nombre para ello: el espacio de nombres unificado.

La idea es lo suficientemente simple para enunciarla en una oración y lo suficientemente difícil de hacer que la mayoría de las plantas nunca terminan. Cada activo recibe una ruta. Cada señal recibe un nombre dentro de esa ruta. La ruta se construye a partir de la jerarquía propia de la planta --- sitio, área, línea, máquina, componente --- y es la misma ruta en el PLC, en la puerta de enlace, en el historiador y en el agente. Hay un nombre para la temperatura de salida del pasteurizador, y es el mismo nombre en el panel, el registro de lotes y la consulta que el agente escribe a las tres de la mañana.

La razón por la que esto es difícil no es técnica. Es que la convención de nombres obliga a la planta a decidir qué son sus activos. ¿Es el pasteurizador un activo o cuatro? ¿Es la segunda cabeza de llenado un componente del llenador o un activo en sí mismo? La respuesta depende de lo que quieras preguntar, y lo que quieras preguntar depende de lo que quieras decidir, lo que nos lleva de vuelta al inventario de decisiones y las nueve decisiones que mueven el dinero.

![Diagrama](../../assets/diagrams/d09-data-path.ES.svg)

## Tres capas de significado

Así que la forma de los datos tiene tres capas, y una planta que solo tiene la primera es una planta con un historiador y sin memoria.

La primera capa es la señal: un número, en un momento, de un canal. Esto es lo que Modbus te da, y es lo que el historiador almacena, y es necesario e insuficiente.

La segunda capa es la etiqueta: un nombre, una unidad, un tipo, un rango. Esto es lo que OPC UA te da, y es lo que el espacio de nombres unificado organiza. Una etiqueta es una promesa de que el número significa algo específico: esta es una temperatura, en grados Celsius, de la salida del pasteurizador, y se espera que esté entre 72 y 78, y si es 400 el transmisor está roto en lugar de la leche.

La tercera capa es la relación: esta etiqueta pertenece a este activo, este activo estaba ejecutando esta orden, esta orden pertenece a este cliente, este lote consumió este lote de cullet de este proveedor. Esta es la capa que una jerarquía no puede contener, porque una jerarquía es un árbol y el mundo es un grafo. El pasteurizador pertenece a la línea, y la línea pertenece al sitio, y eso es un árbol. Pero el lote que se ejecutó en la línea el martes consumió material de tres lotes, uno de los cuales también se usó en una línea diferente el lunes, y eso es un grafo, y ninguna cantidad de sangría lo convertirá en un árbol.

Esto es lo que la gente quiere decir cuando dice grafo de conocimiento, y la frase ha sido arruinada por proveedores que la usan para significar una base de datos con un logotipo diferente. La definición útil es modesta: un conjunto de objetos y un conjunto de relaciones con nombre entre ellos, consultable en ambas direcciones. ¿Qué lotes usaron cullet de este proveedor? ¿Qué máquinas tocaron este lote? ¿Qué clientes recibieron producto fabricado en el turno de noche del 14 de marzo? Una jerarquía responde a la primera pregunta solo si ya sabes dónde buscar. Un grafo la responde porque la relación es algo que existe, con un nombre, y puede ser atravesada desde cualquiera de los dos extremos.

El agente necesita las tres capas, y las necesita por una razón fácil de pasar por alto. No las necesita para dibujar un gráfico. Las necesita para hacer una inferencia que un humano hace sin darse cuenta. Cuando el horno se desvía y la proporción de cullet es alta, una persona en la planta piensa: el cullet vino del lote que se trituró el lunes, y el cullet del lunes tenía más verde, y el cullet verde cambia el comportamiento de fusión. Esa cadena tiene cuatro eslabones, y cada eslabón es una relación, y el agente solo puede seguirlo si las relaciones están escritas. Si no lo están, el agente tiene una temperatura y un número y ninguna forma de unirlos, y hará lo que hizo el MES: levantar una alarma y esperar.

Hay una cuarta cosa en la forma, y es el tiempo. Una muestra es un valor en un instante. Un evento es un cambio de estado con un principio y un fin: la máquina se detuvo a las 03:12 y arrancó a las 03:21. La mayoría de las plantas almacenan muestras y derivan eventos, y la derivación es donde ocurren las discusiones, porque una parada de nueve minutos y una parada de nueve minutos y un segundo son la misma parada para una persona y dos registros diferentes para un informe. El agente necesita el evento, porque el evento es sobre lo que versa una decisión, y el evento necesita ser almacenado con su razón y no solo con su duración.

La última pieza de la forma es la que convierte los datos en un maestro. En una planta que fabrica el mismo producto bien, algunos lotes son mejores que otros, y la diferencia no es un misterio: es un conjunto de condiciones que estuvieron presentes y no se registraron como importantes. La industria llama al mejor de ellos el lote dorado, un término que proviene de la fermentación y se ha extendido a todo. Un lote dorado es un ejemplo etiquetado, y un ejemplo etiquetado es lo que un modelo necesita. La planta los ha estado generando durante años, en el historiador, sin etiquetar, junto a doscientos cincuenta millones de ceros.

## La objeción sobre los cuarenta mil tags

La objeción es la que escucho de cada gerente de TI que ha pasado por esto antes, y es completamente razonable.

*La semántica es un lujo. Tenemos cuarenta mil tags, seis mil de ellos activos, y ningún presupuesto para nombrarlos. Nos estáis pidiendo que pasemos dos años en un proyecto de nomenclatura antes de obtener una sola decisión. Y el grafo de conocimiento es un diagrama de proveedor que se convierte en una base de datos que nadie consulta.*

Ambas mitades tienen razón, y ambas mitades tienen una respuesta que no es «hazlo de todas formas».

La primera respuesta es que no nombras cuarenta mil tags. Nombras los activos, y luego nombras las señales de las que depende el inventario de decisiones. En Acque Alpina, el inventario arrojó treinta y tres decisiones, y las señales que esas decisiones necesitan sumaron unas cuatrocientas. Cuatrocientos tags con una unidad, un rango y una relación es un mes de trabajo para dos personas, no dos años. Las otras cinco mil seiscientas pueden permanecer en el espacio de nombres con un nombre generado y sin significado declarado, y eso es honesto: están disponibles para una pregunta futura y nadie ha afirmado que signifiquen algo todavía.

La segunda respuesta es que el grafo tiene que ganarse su lugar respondiendo una pregunta que la jerarquía no puede. En la cristalería, la pregunta fue: ¿qué lotes en los últimos noventa días usaron cullet del proveedor cuyo material cambió en marzo? Esa pregunta no tiene respuesta en un árbol, y se respondió en once minutos en un grafo, y la respuesta cambió una decisión de compra. Si una planta no puede nombrar una pregunta como esa, no debería construir un grafo. Debería construir el espacio de nombres y detenerse, y el dinero que ahorra es real.

Hay una tercera respuesta, y es la que yo insistiría. La forma de los datos no es un proyecto con un final. Es un hábito que la planta mantiene, como mantiene un calendario de calibración. Cada máquina nueva añade tags. Cada cliente nuevo añade una relación. Si nadie es dueño de la forma, se degrada, y en cinco años la planta tendrá un segundo `AI_1047`, y será un transmisor diferente, y los ceros serán nuevos.

## Lo que el agente necesita

Quiero cerrar con lo que el agente realmente hace con todo esto, porque la forma es fácil de confundir con una preferencia estética.

A las tres de la mañana, en la cristalería, el agente ve una deriva en la zona cuatro del horno. Tiene una temperatura, que es una señal. Tiene una zona, que es un tag con una unidad y un rango. Tiene el lote que se cargó hace media hora, la proporción de cullet de ese lote, el proveedor de ese cullet, la orden que se está ejecutando, el cliente que espera y las últimas cuatro veces que esto sucedió, con lo que se hizo y lo que costó. Esas son relaciones, y son la diferencia entre una alarma y una decisión.

Nada de eso es posible si el lote es una cadena en un campo de comentarios, el proveedor de cullet es un nombre en una orden de compra que nunca se unió al lote, y la zona se llama `AI_1047`. El agente no es magia. Es un razonador con memoria, y un razonador sin forma es una máquina que produce oraciones seguras sobre nada.

En Acque Alpina, antes de irnos de la sala, Irene le pidió al técnico de mantenimiento que programara la descarga que eliminaría `AI_1047` del programa. Dijo que lo haría, en la parada de verano. Luego dijo algo mejor: «Pero deberíamos revisar cuántos otros son como él».

Revisaron. Había sesenta y uno. Ese es el número que pondría en la primera página de cualquier proyecto de datos: no cuarenta mil tags, no ocho años de historia, sino sesenta y un canales que están escribiendo un número que nadie ha mirado desde 2018. La planta no necesita un lago más grande. Necesita una mentira más pequeña.

Ahora el agente puede ver la planta, y la planta puede ser interrogada en sus propias palabras. La siguiente pregunta es qué observa el agente, con qué frecuencia decide y qué hace a las tres de la mañana cuando nadie está despierto para ser consultado.
