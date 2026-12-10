# Capítulo 8 --- La herramienta es el oficio

Un lunes de abril paso la mañana en Vetreria Bosco, al final de la línea dos con una libreta, y el jueves paso la mañana en un taller fuera de Reggio Emilia donde una empresa construye una máquina de llenado de propósito especial cada trimestre, tres millones de euros cada una. Para el viernes tengo dos páginas de notas que, a primera vista, parecen escritas sobre dos planetas diferentes.

En la vidriera los números llegan en un torrente. Dos mil vasos por hora, tres turnos, cuarenta y ocho mil al día. Trescientas etiquetas en el historiador, la mayoría muestreadas una vez por segundo. El horno reporta sus cinco zonas cada segundo, las máquinas de formado reportan un peso de gajo cada ciclo, el lehr reporta una temperatura cada diez segundos, y la estación de inspección rechaza un vaso y escribe un código de razón unas once veces por minuto. El cuello de botella se mueve. Chiara Ferrero recorre la línea conmigo y dice: «Era el lehr a las nueve. Ahora es la estación tres. A las once será el extremo de empaque, porque el paletizador es viejo». Cada veinte minutos la restricción está en otro lugar, y cada veinte minutos alguien tiene que notarlo.

En el constructor de máquinas los números llegan a cuenta gotas. Una máquina, cuatro mil líneas de lista de materiales, un trimestre, una cadena crítica que pasa por un proveedor hidráulico en Parma. Los datos no son una señal. Es una fecha, una revisión, una orden de compra, una fotografía de un colector con una fuga, y un correo electrónico de un cliente preguntando si la semana once sigue siendo la semana once. El cuello de botella no se mueve cada veinte minutos. Se mueve cuando un proveedor llama.

Hice las mismas cuatro preguntas en ambos lugares, y obtuve respuestas opuestas a las cuatro. ¿Cuál es el ciclo de una decisión? En la vidriera, de segundos a minutos. En el constructor de máquinas, de días a semanas. ¿Qué tan denso es el dato? En la vidriera, cien mil números por hora. En el constructor de máquinas, unos pocos cientos de documentos por proyecto y casi ninguna telemetría. ¿Quién decide? En la vidriera, el líder de turno y el técnico del horno. En el constructor de máquinas, el gerente de proyecto y el cliente. ¿Cuánto cuesta una decisión tardía? En la vidriera, unos cientos de vasos y un cliente que llama. En el constructor de máquinas, una semana de pagos por penalización en un contrato de millones.

Mismas preguntas. Respuestas opuestas. Dos empresas, a ciento cincuenta kilómetros de distancia, ambas fabricando cosas con sus manos, y ningún software en la tierra podría configurarse para servir a ambas sin convertirse en un producto diferente en cada una.

## Dos tipos de segundo

Lo primero que un estudio debe establecer es la unidad de tiempo en la que la planta realmente vive, porque todo lo demás se deriva de ello.

En Vetreria Bosco la unidad es el segundo. Un vaso sale de la máquina IS cada 1.8 segundos, y si una estación se retrasa por una décima de segundo, toda la línea pierde el ritmo, y una línea que ha perdido el ritmo produce vasos con un espesor de pared que deriva. Las decisiones de la planta son, por lo tanto, sobre intervalos muy cortos: si se frena la tracción, si se espera nueve minutos, si se mueve un cambio de las dos de la tarde a las once y media. Un sistema que responde estas preguntas en quince minutos no es lento. Es irrelevante.

En el constructor de máquinas la unidad es la semana. Una unidad hidráulica que llega tres semanas tarde no requiere una decisión en el próximo segundo; requiere una decisión en los próximos dos días, y la decisión es una negociación con un cliente, un re-secuenciamiento de un salón de ensamblaje, y una llamada telefónica a un segundo proveedor. Un sistema que responde en quince minutos no es rápido. Es prematuro, porque la respuesta debe ser acordada con tres personas que no están en el edificio.

Por eso la frase «tiempo real» es una de las más engañosas en el software de fabricación. Cada proveedor lo promete. Lo que una planta necesita no es la latencia más corta posible. Es la latencia que coincide con la decisión, y la disciplina de no responder más rápido de lo que la organización puede absorber. Una vidriera que recibe una respuesta en nueve minutos está bien servida. Un constructor de máquinas que recibe una respuesta en nueve minutos la ignorará, porque la respuesta no ha sido discutida con el cliente, y una respuesta ignorada es peor que ninguna respuesta: enseña a la gente que el sistema no entiende su trabajo.

Escribí las dos unidades de tiempo en la parte superior de mi libreta, en la misma columna, y tracé una línea entre ellas, porque todo lo que vino después dependió de esa línea.

## El inventario de decisiones

Lo segundo que un estudio debe establecer es qué decide realmente la planta, que casi nunca es lo que sus procedimientos dicen que decide.

Tengo una página en la libreta a la que he llegado a llamar el inventario de decisiones. Tiene cinco columnas: la decisión, la persona que la toma, cuánto tiempo toma, cuánto cuesta cuando es tardía, y qué información desearía tener la persona. Es una página aburrida. También es la única página que ha cambiado un proyecto.

En la vidriera, el inventario arrojó cuarenta y una decisiones. Nueve de ellas representaban la mayor parte del dinero. La más grande no era el horno. Era la elección de qué orden ejecutar cuando una deriva obliga a una ralentización: hay tres órdenes en la cola, las tres están prometidas, y el líder de turno tiene que decidir qué cliente recibe el retraso. Ella toma esa decisión unas dos veces por semana, le lleva once minutos, y cuando se equivoca el costo es una llamada de un cliente y a veces una nota de crédito. La información que desearía tener no era una temperatura. Era la cláusula de penalización en cada uno de los tres contratos.

En el constructor de máquinas, el inventario arrojó veintiséis decisiones. La más grande era la fecha de congelación: el momento después del cual el diseño deja de cambiar, para que el taller pueda construir. El gerente de ingeniería lo toma una vez por máquina, le lleva una semana de discusiones, y cuando se equivoca el costo es ya sea un rediseño en la semana ocho o un cliente que quería una función que era posible en la semana tres. La información que desearía tener era una lista de qué cambios abiertos afectarían realmente al bastidor que ya se había ordenado.

Ninguna de esas decisiones está en ninguna lista de características de un MES. Ambas son la razón por la que la planta compraría uno.

El inventario también es un filtro, y esta es la parte que ahorra dinero. Una planta con cuarenta y una decisiones no necesita cuarenta y una automatizaciones. Necesita las nueve que mueven el dinero, y necesita que estén bien, y las otras treinta y dos pueden quedarse donde están, en el libro de turno y en la cabeza de la gente, porque el costo de equivocarse es pequeño y el costo de automatizarlas no lo es. He visto proyectos morir de ambición: un alcance de doscientas decisiones, un presupuesto para veinte, y una entrega que no satisface a nadie. El inventario es cómo encuentras las veinte.

## Qué es una herramienta

Hay una razón por la que la palabra en el título es *herramienta* y no *módulo* o *conector*, y viene del taller más que del software.

La caja de herramientas de un ebanista contiene un cepillo, un cincel, un calibrador de marcado, una escuadra. Cada una es una forma que se adapta a una mano y a una tarea. Ninguna es general. Un cincel es un mal martillo y un martillo es un mal cincel, y la razón por la que un ebanista posee ambos es que el trabajo está hecho de momentos diferentes, y cada momento tiene una forma. La artesanía no está en la madera ni en el brazo. Está en el ajuste entre la herramienta y el momento, y un ebanista que tiene que conformarse con una herramienta general es un ebanista más lento que su abuelo.

La herramienta que estoy describiendo se llama, en AgentBridge, un plugin, y mecánicamente es el objeto menos impresionante de este libro. Es un ensamblado .NET compilado, un archivo con extensión `.dll`, colocado en una carpeta llamada `Tools/`. El host vigila la carpeta. Cuando aparece un nuevo ensamblado, el host lo carga, lee sus métodos públicos, y deriva de ellos la interfaz que el agente usará: el nombre de la herramienta, los parámetros que toma, los tipos que retorna, la descripción que el modelo leerá cuando decida si llamarla. No hay archivo de registro, ningún esquema que mantener, ningún servicio que iniciar. El tiempo entre dejar el archivo y que el agente pueda llamarlo es de unos treinta segundos.

Ese es todo el truco, y vale la pena ser preciso sobre por qué importa. La interfaz se deriva del código, lo que significa que el código es la única fuente de verdad. No hay un segundo documento que se quede desactualizado, ningún esquema YAML que diga que un parámetro es una cadena cuando el método toma un entero, ningún salto de protocolo entre el agente y la función que quiere ejecutar. El agente llama al método en el mismo proceso, en la misma memoria, con los mismos tipos, y la llamada toma microsegundos en lugar de los decenas de milisegundos de un viaje de ida y vuelta por la red. Cuando el ingeniero de la planta cambia un parámetro, el agente ve el cambio en la siguiente carga, porque nunca hubo una copia.

![Diagrama](../../assets/diagrams/d08-plugin-anatomy.ES.svg)

Alrededor de cada llamada hay un sandbox. La herramienta declara lo que puede tocar —qué base de datos, qué ruta de archivo, qué dirección de red— y el host hace cumplir la declaración. Una herramienta que intenta abrir una conexión que no declaró falla, y la falla se registra con la misma marca de tiempo que la llamada. Esta no es una característica de seguridad añadida al final. Es lo que hace posible dejar que el propio ingeniero de la planta escriba una herramienta: el radio de explosión está escrito en la primera página del código fuente.

Vi el sandbox siendo probado por un hombre que nunca había escrito un plugin antes. Se llama Elia, tiene veintiséis años, es el segundo técnico de mantenimiento en la vidriera, y le habían dado el trabajo porque era la única persona en el edificio que podía leer un programa de PLC sin maldecir. Se sentó en una laptop en la oficina junto a la línea dos, con el ventilador encendido porque la ventana no se abre, y escribió una herramienta que devuelve la última vez que se cambió un molde en cualquiera de las cuatro máquinas de formado. Le tomó dos tardes, la mayor parte de las cuales pasó en la consulta de la base de datos en lugar de en la herramienta.

La herramienta declaró que necesitaba acceso de lectura a una tabla y nada más. Cuando Elia, al probarla, dejó una línea que abría un archivo en la unidad compartida de la planta, la llamada falló con un mensaje que nombraba el archivo y la declaración, y la falla apareció en el registro junto a las llamadas exitosas. Él leyó el mensaje, borró la línea, y dejó caer el ensamblado en `Tools/` de nuevo. Treinta segundos después, el agente podía responder una pregunta que antes requería caminar hasta la máquina y mirar una hoja laminada sujeta al protector.

Ese es todo el programa de entrenamiento para un autor de herramientas, y es más corto que el programa de entrenamiento para la terminal MES de al lado. Es corto porque la falla es legible. Un sistema que te dice exactamente qué rechazó y por qué puede ser aprendido por una persona con un problema específico y dos tardes. Un sistema que falla con un rastro de pila y un ticket de soporte no puede.

Una herramienta, en este sentido, no es un programa pequeño que lo hace todo. Es una forma para una decisión. En la vidriera conté once herramientas en el primer lanzamiento: leer las zonas del horno, leer la proporción de cullet por lote, leer el tiempo de takt por estación, proponer un cambio en la tasa de tracción, proponer un movimiento de cambio, leer las tres órdenes abiertas con sus penalizaciones, escribir una nota para el líder de turno, llamar al técnico del horno, y dos más que he olvidado. Ninguna es inteligente. Juntas son la diferencia entre un sistema que puede ver la deriva y un sistema que puede hacer algo al respecto.

## Hablando el idioma de la planta

Lo último que un estudio debe establecer es el vocabulario, y es el que los consultores omiten porque parece un detalle.

Cada planta tiene sus propias palabras. En la vidriera, un lote de cullet no es «material reciclado»; es *rottame*, y se clasifica por color y por origen, y la clasificación importa porque cullet verde en un lote de flint es un defecto. Un turno no es «turno A»; es *mattina*, *pomeriggio*, *notte*, y el turno de noche tiene sus propias convenciones sobre quién llama a quién. Un rechazo no es «fallo de calidad»; es uno de diecinueve códigos de razón, y el decimonoveno, *altro*, es adonde va todo cuando nadie quiere elegir.

En el constructor de máquinas, un subconjunto no es un «componente»; es un *gruppo*, y la palabra conlleva una implicación sobre quién es responsable de él. Un cambio no es un «ECO»; es una *variante*, y hay dos tipos, uno que el cliente paga y uno que la empresa absorbe, y la diferencia es todo el argumento.

Una herramienta que habla el idioma del proveedor obliga a la planta a traducirse a sí misma. He visto esto suceder, y es costoso de una manera que nunca aparece en el presupuesto de un proyecto. El operador lee «fallo de calidad» en una pantalla, piensa «eso no es lo que esto es», elige el código más cercano, y los datos se convierten en una mentira que todos han acordado decir. Seis meses después, el gerente de calidad ejecuta un gráfico de Pareto y encuentra que la razón principal de desecho es *otro*, al treinta y uno por ciento, y nadie puede decir qué es, porque el sistema no tenía una palabra para ello.

La herramienta es donde vive el vocabulario. Sus parámetros llevan los nombres de las palabras de la planta, sus códigos de razón son los diecinueve de la planta, sus turnos son *mattina* y *pomeriggio* y *notte*. Esto suena a cosmética. No lo es. Es la diferencia entre un sistema que registra lo que sucedió y un sistema al que se le puede hacer una pregunta en el idioma en el que se usará la respuesta. Cuando el agente decide reducir la tasa de tracción, no escribe «ajuste aplicado al parámetro de proceso». Escribe lo que el líder de turno habría escrito, en el libro de turno, en las palabras que usa la planta, y por eso el líder de turno lo lee.

## La objeción sobre la escala

La objeción es práctica y proviene de cualquiera que haya dirigido un negocio de software. *Si cada empresa obtiene su propia herramienta, no hay producto. Hay una consultoría con un compilador. Ninguna planta ejecuta el mismo software, el soporte es una pesadilla, y la factura nunca termina.*

Es una objeción seria, y la respuesta honesta tiene tres partes.

La primera es que la alternativa tampoco termina nunca. Un documento de requisitos de cuatrocientas páginas no es gratis. Toma un año escribirlo, queda obsoleto el día que se firma, y produce una implementación que la planta no puede cambiar sin llamar al proveedor. He leído esos documentos. Están escritos en voz pasiva, describen una empresa que no existe, y su función real es proteger a ambas partes de la discusión que deberían estar teniendo. La herramienta personalizada cuesta menos que el documento, porque el documento es una descripción de una herramienta y la herramienta es la herramienta.

La segunda es que la herramienta es pequeña porque el host es grande. Las once herramientas de la vidriera sumaron alrededor de mil novecientas líneas de código. Las del constructor de máquinas sumaron veintitréscientas. Eso no es un producto; es una página de aritmética. Lo que lo hace posible es que todo lo difícil —el modelo, la memoria, el programador, el puente de voz, el motor de documentos, el sandbox, el registro de auditoría— está en la plataforma, compartida por cada cliente, mantenida una vez. La escala está en el host. El ajuste está en la herramienta. Una empresa que intentara hacer esto sin un host compartido estaría escribiendo un sistema operativo de fábrica para cada cliente, y moriría, y lo merecería.

La tercera parte es la disciplina, y es la parte que pondría en un contrato. Una herramienta que crece más allá de cierto tamaño es una señal de que el estudio estuvo mal, no de que la herramienta necesita crecer. Mi regla general es dos mil líneas y veinte herramientas para un primer lanzamiento, y una revisión trimestral de dos días después. Si una planta necesita más que eso, el problema no es la herramienta. Es un proceso que nadie ha decidido, y la herramienta se ve obligada a decidirlo por accidente, en código, sin una reunión. Así es como el software a medida se convierte en una prisión: no por estar adaptado, sino por estar adaptado a un proceso que nunca fue diseñado.

Así que la respuesta a la objeción es que la herramienta personalizada no es lo opuesto a un producto. Es la última milla de un producto, y la última milla es donde siempre ha estado todo el valor y todo el costo. Un traje de talla estándar no le queda a nadie y cuesta poco. Un traje hecho a la medida le queda a una persona y cuesta más. Lo que la industria ha estado vendiendo durante treinta años es un traje de talla estándar con el número de teléfono de un sastre, y el número de teléfono es la consultoría que nunca termina.

## La costura

Hay una cosa más que decir sobre las herramientas, y es la razón por la que pertenecen a la anatomía de un decisor en lugar de a un capítulo sobre integración.

Una herramienta es una costura. De un lado está la empresa: sus palabras, sus formatos, sus reglas, su historia, su idea de lo que es un turno. Del otro lado está el agente: un razonador general con memoria, sin conocimiento local y sin manos. La herramienta es el único lugar donde los dos se encuentran, y porque es el único lugar, también es el lugar donde se puede inspeccionar el límite. Puedes leer la herramienta. Puedes ver lo que puede tocar. Puedes cambiarla sin cambiar al agente, y puedes cambiar al agente sin cambiar la herramienta, y la costura se mantiene.

Este es el significado práctico de la frase en el título. El oficio no es el software. El oficio es saber cuáles son las nueve decisiones que mueven el dinero, cómo las llama la planta, y qué habría hecho una persona. La herramienta es donde ese conocimiento se escribe en una forma que una máquina puede ejecutar. Una empresa que ha hecho el estudio puede construir la herramienta en un mes. Una empresa que no ha hecho el estudio pasará un año construyendo una herramienta para las nueve decisiones equivocadas, y será una herramienta muy buena.

En la vidriera, la primera herramienta que vi dejar caer en la carpeta fue la que lee la proporción de cullet por lote. Apareció en la carpeta, y medio minuto después devolvió un número que el líder de turno había estado estimando a ojo durante años. Ella lo miró, y luego dijo lo que toda planta dice cuando los datos finalmente llegan en su propio idioma: «Eso no es lo que pensaba».

La herramienta lee datos. Pero los datos, antes de ser leídos, tienen que tener una forma, y la mayor parte de la forma en una fábrica está mal. El próximo capítulo trata sobre la forma.
