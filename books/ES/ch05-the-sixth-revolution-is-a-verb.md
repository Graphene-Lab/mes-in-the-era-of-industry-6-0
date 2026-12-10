# Capítulo 5 --- La Sexta Revolución Es un Verbo

Domingo por la tarde en una planta que anodiza perfiles de aluminio es la hora más tranquila de la semana. La prensa de extrusión está fría, las grúas están estacionadas, y los únicos sonidos son el zumbido de la sala de rectificadores y el suspiro periódico de un secador de aire comprimido. La planta está fuera de Lecco, al final de un camino que discurre junto a un arroyo, y en un domingo de octubre de 2024 no hay nadie en el edificio en absoluto.

A las 14:20, el enfriador que sirve a la línea de anodización se dispara por una falla de alta presión. El tanque que debería estar a diecinueve grados comienza a subir. El controlador de la línea se da cuenta, porque eso es lo que hacen los controladores, y escribe la alarma en su propio registro, y enciende una lámpara roja sobre un tanque al lado del cual nadie está parado. El sistema SCADA también se da cuenta, y escribe la alarma en su archivo, e incrementa un contador en una pantalla en una sala de control vacía.

El servicio de monitoreo que la empresa compró dos años antes también se da cuenta, porque fue configurado para vigilar ese controlador, y hace lo que fue configurado para hacer: envía un correo electrónico. El correo electrónico va a una dirección que se creó durante el proyecto, `impianto.alert@` seguido del dominio de la empresa, que reenvía al sistema de tickets del integrador y al buzón del propietario. El ticket del integrador se abre automáticamente y se asigna a una cola que se lee el lunes. El buzón del propietario recibe el mensaje a las 14:21 del domingo, y él no lo ve, porque es domingo, y porque el mensaje tiene una línea de asunto en inglés que comienza con la palabra *warning*, y porque recibe unos cuarenta de ellos a la semana.

A las 6:20 del lunes, el propietario, Enrico Bassi, entra en la planta, huele el tanque antes de verlo, y entiende. El baño está a veintiséis grados y lo ha estado durante horas. La línea no puede arrancar hasta que vuelva a la temperatura, lo que toma cuatro horas, y el lote que estaba en el tanque el viernes tiene que ser decapado y vuelto a ejecutar. El primer metro vendible sale de la línea a las 21:20 del lunes. Desde el disparo hasta el reinicio son treinta y una horas, de las cuales aproximadamente cuatro fueron necesarias y veintisiete fueron el tiempo que tomó para que un mensaje viajara de una máquina a un hombre que no estaba allí.

El sistema lo sabía. Cada parte de él lo sabía. El controlador lo sabía, el SCADA lo sabía, el servicio de monitoreo lo sabía, y el correo electrónico lo sabía. Lo que ninguno de ellos podía hacer era apagar la válvula, llamar al número de mantenimiento, o despertar a una persona. Eran, en el sentido más literal, verbos sin sujeto.

## Cuatro Verbos

El vocabulario de lo que faltaba no fue inventado por la industria del software. Fue inventado por un piloto de combate.

John Boyd voló en la Guerra de Corea y pasó el resto de su carrera pensando por qué algunos pilotos ganan una pelea y otros la pierden, y su respuesta, que presentó durante décadas en una presentación llamada *Patterns of Conflict*, fue que el ganador no es el que tiene la aeronave más rápida sino el que completa un ciclo más rápido: observar, orientar, decidir, actuar, y luego observar de nuevo, con la nueva observación moldeada por la acción recién tomada.

Escuché una vez que un coronel retirado de la fuerza aérea explicaba el bucle, en una sala de conferencias de un hotel en Roma, ante un público de gerentes de manufactura que habían venido para una charla diferente. Lo dibujó en un bloc de papel en unos noventa segundos, y luego dijo lo que hizo que la sala se quedara en silencio. El bucle no son cuatro pasos, dijo. Es un paso que sucede cuatro veces, y si cualquiera de los cuatro es lento, todo es lento, y el enemigo está dentro de tu bucle antes de que hayas terminado de orientarte.

![Diagrama](../../assets/diagrams/d05-agent-loop.ES.svg)

Mira el diagrama. Observa la planta. Entiende la empresa. Decide. Actúa a través de una herramienta. Registra la decisión. Y luego observa de nuevo, con el registro como parte de lo que observas. La forma es la de Boyd, y la diferencia con el tablero es la flecha que sale de la caja marcada *act* y aterriza de nuevo en la planta. En el aparato de la Industria 4.0, esa flecha no existía. El bucle iba del sensor a la pantalla a la persona, y luego se detenía, y la persona iniciaba un bucle diferente en una habitación diferente con un conjunto diferente de herramientas, generalmente un teléfono y una reunión.

Los cuatro verbos son palabras ordinarias, y la ordinariedad es deliberada. La revolución, si esa es la palabra, no está en los sustantivos. Está en el hecho de que un sistema ahora puede realizar los verbos en la planta real, a la velocidad a la que la planta produce eventos, y dejar un registro de haberlo hecho.

## El Largo Linaje

Sería deshonesto presentar esto como algo que apareció de la nada en 2024. La ambición es antigua, y fracasó dos veces antes, y los fracasos son instructivos.

En la década de 1970, un grupo de Stanford construyó un programa llamado MYCIN que podía diagnosticar infecciones sanguíneas y recomendar antibióticos. Funcionaba, en el sentido de que sus recomendaciones fueron juzgadas tan buenas o mejores que las de los médicos que lo probaron, y nunca se usó en un hospital, porque llevaba demasiado tiempo consultarlo, porque los médicos no confiaban en una máquina que no podía explicarse en sus términos, y porque las preguntas legales y éticas no tenían respuestas. El conocimiento en MYCIN estaba escrito a mano: varios cientos de reglas, cada una escrita por una persona que había entrevistado a un experto.

En 1980, un grupo de Carnegie Mellon construyó un programa llamado XCON, más tarde R1, que configuraba pedidos para las computadoras de Digital Equipment Corporation. Este entró en producción, y fue un éxito comercial genuino por un tiempo, supuestamente ahorrando a la empresa decenas de millones de dólares al año al hacer las configuraciones correctamente a la primera. Y luego se convirtió en una carga de mantenimiento, porque cada nueva línea de productos requería nuevas reglas, y las reglas interactuaban, y las personas que entendían las interacciones se jubilaron.

Ambos sistemas eran frágiles de la misma manera. Su conocimiento era un conjunto de reglas escritas a mano, y un sistema basado en reglas es tan bueno como la imaginación de la persona que escribió las reglas. El mundo tiene más casos de los que el escritor de reglas pensó, y cada caso fuera de las reglas es un fallo sin degradación elegante.

Luego llegó el giro estadístico, y el artículo sobre transformers de 2017, y en noviembre de 2022 una interfaz de chat que hizo todo esto visible para personas que no leen artículos. Lo que los modelos de esa generación podían hacer era entender el lenguaje y producirlo. Lo que no podían hacer, al principio, era cualquier otra cosa. En 2023, las interfaces de modelos aprendieron a llamar funciones: a emitir una solicitud estructurada para una acción, hacer que el llamante la realice y recibir el resultado. Para 2024, un modelo podía recibir un conjunto de herramientas y un objetivo, y podía elegir entre las herramientas, en secuencia, ajustándose a medida que llegaban los resultados. En noviembre de 2024, el Protocolo de Contexto de Modelo apareció como una forma común de describir y gobernar esas herramientas, para que un modelo pudiera alcanzar un sistema sin que el sistema tuviera que ser reconstruido para ello.

El linaje importa porque te dice qué cambió. El conocimiento de MYCIN eran reglas. El conocimiento de XCON eran reglas. El conocimiento del modelo es una representación estadística comprimida de una enorme cantidad de texto, que es algo diferente y extraño, y es muy bueno con el lenguaje y muy malo con la aritmética para la que no se le ha dado una herramienta. Lo que los últimos dos años añadieron no es inteligencia. Son manos.

## Qué es AgentBridge

AgentBridge es el nombre que le di a lo que he estado construyendo, y quiero describirlo con precisión, porque la precisión es el argumento.

Es un proceso host con un núcleo dentro. El host posee la conversación, el calendario de trabajo, la memoria y las conexiones con el mundo exterior: una pila SIP para que pueda hacer y recibir llamadas telefónicas en líneas telefónicas ordinarias, un bot de Telegram para que una persona pueda hablar con él desde un teléfono sin instalar nada, y un punto final HTTP que habla la API compatible con OpenAI para que cualquier cliente que pueda hablar con un modelo pueda hablar con él. El núcleo es el bucle: toma un objetivo, mira el estado del mundo, decide qué hacer a continuación, lo hace y mira de nuevo.

Las manos son los plugins. Un plugin es un ensamblado .NET, compilado, que se encuentra en una carpeta llamada `Tools/`. Hereda de una clase base, expone métodos, y esos métodos son las herramientas. La interfaz no se escribe a mano en un archivo de esquema y luego se implementa por separado; se deriva del código mismo. El agente lee la firma, los nombres y tipos de parámetros, y la documentación adjunta al método, y eso es lo que ve cuando decide qué puede hacer. Esto suena como un detalle de ingeniería de software. Es el detalle que hace que el resto funcione, porque significa que la descripción de la herramienta y el comportamiento de la herramienta no pueden divergir. Hay una única fuente de verdad, y es el código compilado.

Cuando el agente llama a una herramienta, la llamada es una invocación de método dentro del mismo proceso. No hay solicitud HTTP, no hay cola de mensajes, no hay serialización de argumentos en una carga y de vuelta, no hay salto de protocolo entre la decisión y la acción. El método se ejecuta en el host, en el mismo espacio de memoria, en microsegundos. Un plugin colocado en la carpeta se descubre y está activo en unos treinta segundos, sin reinicio y sin reimplementación. Cada llamada pasa a través de un sandbox que opera a nivel de aplicación: antes de que se ejecute el cuerpo del método, se verifican los argumentos, se verifican los permisos, se confinan las rutas de archivo, se aplican las cuotas. El sandbox no es un contenedor ni una máquina virtual. Es un límite trazado en el código sobre lo que una herramienta puede tocar, que es el lugar correcto para ello, porque lo que necesita ser limitado no es el proceso sino la intención.

La memoria es determinista. Lo que hizo el agente, cuándo, con qué argumentos y qué regresó se escribe en un almacén que puede leerse y reproducirse, no se mantiene en una ventana de contexto que cambia de forma a medida que crece la conversación. Esto importa más de lo que parece. Un sistema que recuerda manteniendo el pasado reciente en un búfer es un sistema cuya memoria es una función de cuánto ha sucedido desde entonces. Un sistema que recuerda escribiendo lo que hizo es un sistema que puedes auditar el martes por algo que sucedió el domingo.

Y todo se ejecuta donde están los datos: en un servidor en la propia red de la planta, o en la nube privada de la empresa, que es el tema de un capítulo posterior.

Hay tres cosas que no es, y cada una de ellas importa más que la lista de cosas que es. No es un agente de programación. Esta es la primera cosa que la gente asume, porque los agentes más visibles de los últimos dos años escriben software, y porque un sistema que puede llamar herramientas suena como un sistema que puede escribirlas. AgentBridge no escribe software en el piso de la planta ni modifica sus propios plugins. Los plugins son compilados por ingenieros, revisados y versionados, y el agente elige entre ellos. La distinción importa por la misma razón por la que un cirujano no forja el bisturí.

No es un chatbot con una carpeta de plugins. Un chatbot responde; esta cosa actúa, y luego mira lo que sucedió. La diferencia no es la calidad del lenguaje. Es que el bucle se cierra, y que el cierre se registra.

No es un servicio en la nube, y la razón no es ideológica. Los datos de una fábrica son pesados, privados y a menudo regulados, y las decisiones tienen que ocurrir en milisegundos, y ninguna de esas condiciones se cumple enviando la telemetría de la planta a un centro de datos y esperando una respuesta. El agente vive dentro de los muros, y solo se extiende hacia afuera para las cosas que viven fuera de ellos, como el correo electrónico de un cliente o un modelo de lenguaje que es mejor que el de la máquina local.

El Protocolo de Contexto de Modelo está soportado, y vale la pena ser preciso sobre para qué. MCP es una forma de describir herramientas y sus permisos a un modelo, y AgentBridge lo usa para alcanzar sistemas que no posee: un servicio de terceros, la API de un socio, una herramienta que otra persona mantiene. Es interoperabilidad, en el borde. No es el mecanismo interno, porque el mecanismo interno es una llamada a método, y una llamada a método no necesita un protocolo.

## Tres Diferencias

¿Entonces qué hace que esto sea diferente de la Industria 4.0 con un chatbot adjunto? Tres cosas, y no son técnicas.

La primera es la autoridad de decisión dentro de un sobre declarado. Al agente no se le pide que sea sabio. Se le dice, en un documento que firma un gerente de planta, qué puede decidir solo, qué puede decidir y reportar, qué requiere una segunda llave, y qué está prohibido. Dentro de ese sobre actúa sin preguntar. Fuera de él, se detiene y pregunta. El sobre es la innovación, y no es una característica de software; es una decisión de negocio que el software está construido para respetar.

La segunda es la acción sobre el mundo real a través de herramientas. No una recomendación en una ventana de chat, sino un punto de ajuste cambiado, una orden de trabajo reordenada, una requisición de compra creada, una llamada telefónica realizada a un proveedor, un documento generado y enviado. La acción es la prueba. Un sistema que solo puede aconsejar es un sistema cuyo consejo puede ser ignorado, y un consejo que puede ser ignorado es un consejo que será ignorado en el momento exacto en que importa, que es el momento en que la persona está ocupada.

La tercera es la responsabilidad: un registro, una razón y un nombre. Cada acción que el agente toma se escribe con la observación que la desencadenó, las alternativas que consideró, el sobre que consultó y la herramienta que llamó. Una persona puede leer el registro el martes y estar en desacuerdo con el domingo. Y hay un nombre adjunto, que es el nombre de la empresa que lo ejecuta, porque el agente no es una persona jurídica y no puede ser demandado, y fingir lo contrario es cómo un proyecto serio se convierte en un escándalo.

Pon esas tres cosas juntas y tienes algo que la Industria 4.0 no tenía, que es un sistema que puede ser considerado responsable de un resultado. Eso es lo que significa la palabra *agente* en el lenguaje ordinario, antes de que la industria del software la tomara prestada. Un agente es alguien que actúa en tu nombre y responde por lo que hizo.

## La Objeción del Experto Frágil

La objeción es la obvia, y viene en dos mitades.

La primera mitad dice: ya hemos estado aquí antes. Los sistemas expertos prometieron capturar el juicio del mejor ingeniero y fracasaron porque el mundo era más grande que las reglas. Un modelo de lenguaje es una aproximación estadística del texto, y el texto no es la planta. Estará confiadamente equivocado de maneras más difíciles de detectar que una regla faltante, y lo hará a la velocidad de una máquina.

La segunda mitad dice: un modelo que alucina no tiene lugar cerca de un horno.

Ambas mitades son correctas sobre el riesgo, y la arquitectura es la respuesta, así que déjala en el orden en que sucede.

El agente no lee una temperatura de su memoria de lo que suelen ser las temperaturas. Llama a una herramienta, la herramienta lee el sensor, y el número que regresa es el número que el sensor produjo. El trabajo del modelo es decidir *qué* herramienta llamar y *qué* hacer con el resultado; el número en sí nunca es generado por el modelo. Esta es la decisión de diseño más importante del sistema, y es la razón por la que la palabra *alucinación* no se aplica a la medición. Un modelo puede estar equivocado sobre qué herramienta llamar, y el registro lo mostrará, y el sobre limitará el daño. No puede estar equivocado sobre la temperatura, porque no produjo la temperatura.

La fragilidad de MYCIN y XCON provenía del mismo lugar: su conocimiento estaba escrito a mano, en reglas, por personas que tenían que imaginar cada caso de antemano. El conocimiento en una fábrica dirigida por agentes no está escrito en reglas. Está en el propio código de la empresa, en sus propios datos, en sus propios procedimientos, expuestos como herramientas con firmas. Cuando la planta cambia, el código cambia y las herramientas cambian con él, y no hay una base de conocimiento separada que mantener ni un escritor de reglas que mantener en la nómina. Eso no hace que el sistema sea correcto. Lo hace mantenible, que es la diferencia entre un sistema que falla una vez y un sistema que falla para siempre.

Y la última parte de la respuesta es el sobre, que es el tema del próximo capítulo. Un modelo con autoridad ilimitada es peligroso. Un modelo con un sobre, un sandbox, un registro y una persona que puede revocarlo es un colega con un período de prueba. La pregunta no es si el agente puede estar equivocado. Por supuesto que puede. La pregunta es si, cuando está equivocado, la planta se entera en segundos y el registro muestra por qué.

## Lo Inesperado es el Producto

Hay un hábito mental en la manufactura que trata a la fábrica como un proceso que funciona. El proceso se diseña, la línea se equilibra, el programa se emite, y el trabajo de la gerencia es mantener el proceso dentro de su diseño. Desde ese punto de vista, lo inesperado es un defecto: una desviación, un incidente, una pérdida.

He llegado a pensar que es lo contrario. Una fábrica no es un proceso que funciona. Es un proceso que se interrumpe, y las interrupciones es donde se gana o se pierde el dinero. El horno que se desvía. El proveedor que llega tarde. El cliente que llama a las 6:52 y quiere saber sobre el viernes. La herramienta que se rompe a las 2:15 de la mañana. Ninguno de estos está en el diseño. Todos ellos son el trabajo real.

Un sistema que solo ejecuta es ciego a su propio producto, porque su producto es el manejo de la interrupción, y el manejo no está en el plan. Por eso el MES de los últimos treinta años, que fue construido para ejecutar y registrar, tiene tan poco que decir sobre los momentos que determinan el mes. Puede decirte que el pedido llegó tarde. No puede decirte qué hizo al respecto, porque no hizo nada.

El producto del agente son precisamente esos momentos. Está construido para notar la desviación, para saber cuánto costaron las últimas tres desviaciones, para actuar dentro de su sobre, y para escribir lo que hizo. Las treinta y una horas en Lecco son su tema natural: no el tanque, que estaba bien, y no el enfriador, que estaba bien hasta que no lo estuvo, sino las veintisiete horas en las que una planta supo algo e hizo nada.

La palabra para eso no es inteligencia. Es agencia, y es un verbo, por lo que la sexta revolución no es una máquina que puedas fotografiar. Puedes fotografiar el robot. No puedes fotografiar la decisión, excepto en el registro donde fue escrita, que es una mala fotografía y un muy buen registro.

"Decidir" es una palabra fácil de decir. Es la palabra que todos en esta industria usan cuando quieren sonar modernos, y cubre todo desde un termostato hasta una junta directiva. El próximo capítulo la hace precisa, porque un sistema que decide sin un límite no es un agente. Es un peligro con un buen vocabulario.
