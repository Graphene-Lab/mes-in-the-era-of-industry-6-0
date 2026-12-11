# Capítulo 10 --- El Supervisor Que Nunca Duerme

A las tres de la mañana, Vetreria Bosco es un edificio con tres personas dentro y un fuego que no se ha apagado desde 2019.

El turno de noche es pequeño porque la línea no necesita manos, solo atención. Un hombre vigila las máquinas de formado, otro conduce la carretilla elevadora entre el lehr y el extremo de embalaje, y uno se sienta en la caja de vidrio junto a la línea dos con las luces apagadas y el monitor encendido, por lo que la caja parece, desde el suelo, como un acuario con un televisor dentro. El horno está en el extremo lejano, detrás de una pared de acero con una ventana, y a través de la ventana el color es el color de un sol bajo, naranja que se vuelve blanco en el medio, y no cambia, y ese es el punto.

A las 03:12 el termopar en la zona cuatro marca 6.2 grados por encima de lo que marcaba hace dieciocho minutos, y sigue subiendo. Nada en el edificio anuncia esto. La pantalla en la caja de vidrio tiene un número que se ha movido seis grados, y el hombre frente a la pantalla está mirando el paletizador, porque el paletizador ha estado haciendo un ruido.

Lo que sucede después toma unos cuatro segundos y es invisible desde el suelo. El agente lee la zona, compara la pendiente contra las últimas cuatro ocurrencias de la misma pendiente, encuentra que el lote cargado a las 02:40 es B-2291, encuentra que B-2291 tiene una proporción de cullet del 41 por ciento contra un objetivo del 38, y concluye que la deriva es consistente con un fundido que está funcionando caliente porque el vidrio reciclado en el lote tiene un comportamiento de fusión diferente de la mezcla virgen. Reduce la tasa de extracción en un cuatro por ciento, lo que ralentiza la línea por un pelo, y mantiene ese ajuste durante nueve minutos, que es lo que cerró la deriva en tres de los cuatro casos anteriores. También mueve el cambio programado para las dos de la tarde a las once y media, porque la línea ralentizada estará por delante del plan para entonces, y reequilibra dos estaciones que de otro modo se quedarían sin material.

A las 03:21 la zona está en más 0.4 grados y estable. No se desecha vidrio. La orden SO-8841, veinticuatro mil vasos para un proveedor de hoteles en Verona, sigue a tiempo para el viernes. A las 03:22 el agente escribe una nota para el líder de turno, de seis líneas, y envía un mensaje al móvil del técnico del horno: un teléfono que suena a las 03:22 no es una emergencia, así que le pide que llame a las cinco y que venga a hacer una revisión a las siete.

Nadie es despertado. Eso es todo el evento, y contaré la mañana adecuadamente en el capítulo sobre la vidriería. Aquí solo quiero la forma de la cosa que lo produjo, porque la forma es el argumento: un bucle que se ejecuta a la frecuencia que la planta necesita, decide dentro de un sobre, y deja un registro que una persona puede leer en un minuto.

## El Plan Es una Hipótesis

Lo primero que hay que entender sobre el bucle es que el programa no es un hecho. Es una hipótesis, y como toda hipótesis está equivocado de una manera específica, y la pregunta útil es qué tan rápido se entera la planta.

Un programa de producción se construye a partir de cinco restricciones. Capacidad: lo que cada centro de trabajo puede hacer en el tiempo disponible, neto de mantenimiento y cambio. Material: lo que hay en stock, lo que está pedido, lo que está atrasado. Mano de obra: quién está calificado para qué operación en qué turno. Prioridad: qué orden importa más cuando dos no pueden ser ambas primeras. Y cambio: el costo, en tiempo y desecho, de mover una línea de un producto a otro.

Cada una de esas cinco es una estimación. La capacidad es una estimación porque el tiempo estándar se midió en 2019 en una máquina que desde entonces ha sido reconstruida. El material es una estimación porque la confirmación del proveedor es una promesa, no un hecho. La mano de obra es una estimación porque la persona que estaba calificada está de vacaciones y la persona que no está calificada está aprendiendo. La prioridad es una estimación porque la cláusula de penalización en el contrato no es lo mismo que la urgencia real del cliente. El cambio es una estimación porque los últimos tres cambios salieron mal por razones que nadie anotó.

Por lo tanto, un programa que se genera el domingo y se congela hasta el viernes es una hipótesis que ha estado aislada de la evidencia durante cinco días. Esto no es una crítica a los planificadores que los construyen. Es una descripción de la aritmética: un plan construido a partir de cinco estimaciones, ejecutado durante una semana, estará equivocado para el miércoles, y la respuesta de la planta siempre ha sido dejar que los líderes de turno lo arreglen localmente, con una pizarra y un teléfono, lo cual es una buena respuesta e invisible.

La contribución del agente no es una mejor estimación. Es un bucle más corto entre la estimación y la evidencia. Cuando la línea se ralentiza a las 03:12, el plan se vuelve a dibujar a las 03:12, no en la próxima reunión de planificación, y el redibujo incluye el costo del cambio: nueve minutos de producción perdida, un cambio movido, dos estaciones reequilibradas, ningún desecho. El plan sigue siendo una hipótesis. Es una hipótesis que ha sido probada contra la noche.

Hay una disciplina dentro de esto que es fácil de perder. Un programador que vuelve a dibujar el plan cada cuatro segundos no es mejor que uno que lo vuelve a dibujar semanalmente; es peor, porque produce un plan al que nadie puede comprometerse, y una planta que no puede comprometerse con un plan no puede prometer una fecha. El bucle tiene una cadencia, y la cadencia la establece la decisión, no los datos. La deriva del horno se vigila cada segundo y se decide en minutos. La secuencia semanal se vuelve a dibujar cuando un cliente cambia una fecha, lo que sucede unas pocas veces por semana. El plan anual se vuelve a dibujar cuando cambia el año. Tres relojes, funcionando a tres velocidades, y el arte está en no dejar que el reloj rápido sobrescriba al lento.

## Tres Números y un Mito

El bucle necesita un marcador, y la fábrica tiene tres números que ha estado usando durante un siglo, cada uno de los cuales generalmente se cita de una manera que lo hace inútil.

El primero es la eficiencia general del equipo, que Seiichi Nakajima formalizó a principios de los años 1980 como parte del mantenimiento productivo total. OEE es un producto de tres ratios: disponibilidad, que es el tiempo que la máquina pudo funcionar dividido por el tiempo que estaba programada para funcionar; rendimiento, que es la producción real dividida por la producción teórica en el ciclo estándar; y calidad, que es las unidades buenas dividido por el total de unidades. Multiplica los tres y obtienes un número entre cero y uno.

El número es honesto y el punto de referencia no lo es. Nakajima propuso el 85 por ciento como objetivo para una planta bien administrada, y la industria convirtió el objetivo en una calificación, y la calificación en una comparación, y la comparación en una diapositiva. He estado en reuniones donde un gerente de planta se disculpó por un OEE del 71 por ciento sin que nadie preguntara qué fabrica la planta. Un taller de trabajos con catorce códigos en la cola y un ajuste en cada trabajo no alcanzará el 85 por ciento, y no debería intentarlo, porque los ajustes son el negocio. Una línea de embotellado que funciona un producto durante tres semanas puede alcanzar el 92 por ciento y seguir perdiendo dinero, porque el producto no se vende. El número mide el equipo. No mide la planta.

El segundo es el control estadístico de procesos, que Walter Shewhart publicó en Bell Labs en 1924, y que se basa en una distinción que la mayoría de las fábricas aún confunden. Un límite de especificación es lo que el cliente aceptará. Un límite de control es lo que el proceso realmente hace, calculado a partir de su propia variación. Un proceso puede estar perfectamente bajo control y producir nada más que desecho, si está centrado en el valor equivocado. Un proceso puede estar fuera de control y producir solo piezas buenas, por un tiempo, porque la excursión aún no ha alcanzado el límite. El trabajo del gráfico no es decirte si la pieza es buena. Es decirte si el proceso ha cambiado, que es una pregunta diferente y la que importa a las 03:12.

El tercero es la Ley de Little, que John Little demostró en 1961 y que dice, en su forma industrial, que la cantidad de trabajo en proceso es igual al rendimiento multiplicado por el tiempo que cada unidad pasa en el sistema. Reordenado, dice algo que todo planificador sabe en sus huesos y ningún informe declara nunca: si hay quinientas unidades en proceso y la planta completa cien al día, entonces la unidad promedio tardará cinco días, y ninguna cantidad de urgencia cambiará eso, porque la aritmética no es cuestión de opinión. El trabajo en proceso no es una medida de ocupación. Es una promesa sobre el tiempo, y la promesa se hace ya sea que alguien lo intente o no.

Tres números, y una cuarta cosa que no es un número. En 1984 Eliyahu Goldratt publicó una novela sobre un gerente de planta con un matrimonio fallido y un cuello de botella, y la oración que sobrevivió de ella es la de la hora: una hora perdida en el cuello de botella es una hora perdida para toda la planta, y una hora ahorrada en cualquier otro lugar es un espejismo. La vidriería tiene un horno y cuatro máquinas de formado, y el horno es el cuello de botella de la manera en que un corazón es un cuello de botella. La decisión del agente a las 03:12 no fue sobre las máquinas de formado. Fue sobre proteger la cosa que todo lo demás espera.

## El Bucle

![Diagrama](../../assets/diagrams/d10-supervisor-loop.ES.svg)

Aquí está el registro que el agente escribió, completo, a las 03:22. He mantenido las marcas de tiempo y no he eliminado nada.

```
03:12:07  zona del horno 4: +6.2 C en 18 min, aún aumentando
03:12:09  lote B-2291, proporción de cullet del 41 por ciento contra un objetivo del 38
03:12:11  acción: tasa de extracción -4 por ciento, mantener 9 min
03:12:14  acción: cambio 14:00 movido a 11:30; estaciones 3 y 5 reequilibradas
03:21:40  deriva cerrada en +0.4 C; sin desecho; SO-8841 aún a tiempo para el viernes
03:22:02  técnico del horno notificado; llamar a las 05:00, revisión a las 07:00
```

Seis líneas. Una persona las lee en unos cuarenta segundos. Todo lo que la planta necesita saber sobre la noche está en ellas, y nada más lo está, que es la parte más difícil del diseño.

El bucle que las produjo tiene cuatro pasos y una rama, y son los mismos en cada planta que he visitado, sea cual sea el producto. Observa: lee la planta a la frecuencia que necesita la decisión. Piensa: coloca la lectura en contexto, lo que significa el lote, la orden, el cliente y las últimas cuatro veces que esto sucedió. Actúa: hazlo, a través de una herramienta, con una marca de tiempo. Registra: escribe el registro, dile a la persona que necesita saberlo, y conserva el resultado para que la próxima ocurrencia sea más barata. La rama sale del bucle cuando el pensamiento alcanza una condición que el sobre no cubre.

Los primeros tres pasos son los de John Boyd, comprimidos, y los he descrito en un capítulo anterior. El cuarto es el que la fábrica siempre ha hecho a mano, en una libreta verde, y nunca en el sistema. Lo que quiero señalar aquí es la cosa que es fácil de perder en el diagrama: el bucle no termina. A las 03:21:40 la deriva se cierra, y la entrada se escribe, y el bucle regresa a percibir, y percibirá de nuevo en un segundo, y lo hará durante años. Una persona no puede ejecutar este bucle. No porque una persona sea lenta, sino porque una persona tiene que dormir, y el bucle no, y la diferencia entre un bucle que funciona durante ocho horas y un bucle que funciona durante ocho mil no es una diferencia de grado.

Hay una segunda cosa en el diagrama, y es la flecha que sale del bucle hacia una persona. Esa flecha es el sobre. La mayor parte del tiempo el bucle se cierra sobre sí mismo, y nadie está involucrado, y ese es el diseño funcionando. A veces el bucle alcanza una condición que no está autorizado a manejar, y entonces se detiene y llama a alguien, y ese alguien está nombrado de antemano, y la llamada es el resultado más importante de la noche.

## Un Agente o Varios

El bucle que he descrito es un agente. Una planta también puede ejecutar varios: un agente de programación que posee la secuencia, un agente de calidad que posee las retenciones y las investigaciones, un agente de mantenimiento que posee los activos, y un agente supervisor que les da objetivos y arbitra cuando no están de acuerdo. La industria llama a este arreglo orquestración multiagente, y la herramienta que lo ensambla un estudio de agentes. Es una arquitectura real, y tiene un uso real: cuando los sobres son genuinamente diferentes, y cuando los especialistas necesitan memorias, herramientas y reglas de revisión diferentes, separarlos es más claro que un agente con ochenta herramientas.

En Vetreria Bosco la elección fue la otra. La razón no es que la planta sea pequeña. Es que las decisiones están acopladas: el movimiento de cambio que protege el horno es la misma decisión que protege la orden, y la orden es la misma decisión que decide si se puede cambiar la proporción de cullet. Dos agentes con dos sobres tendrían que negociar ese acoplamiento, y la negociación sería un nuevo proceso con su propia latencia y sus propios modos de fallo. Un agente con una memoria y un solo registro mantuvo el acoplamiento dentro de una sola decisión. Una empresa que ejecuta cuatro agentes no obtiene cuatro veces la inteligencia; obtiene cuatro opiniones y una reunión.

La regla que le daría a una planta es la que el libro da para las herramientas: divida cuando el sobre se divide. Si el agente de calidad puede retener un lote y el agente de programación no puede, el límite es real y la separación es honesta. Si ambos pueden hacer todo, la separación es un diagrama, no una arquitectura. Y cualquiera que sea la forma elegida, la orquestración tiene que estar escrita: quién da el objetivo, quién arbitra, qué sucede cuando dos agentes proponen acciones incompatibles, y cuál es el registro que lee un auditor. Un sistema multiagente sin esa página no es una arquitectura. Es una discusión con un presupuesto de tokens.

## Lo Que Puede que Nunca Haga Solo

El sobre en la vidriería tiene cuatro líneas que el agente no puede cruzar, y quiero enunciarlas porque son la razón por la que un gerente de planta firmó la página.

No puede tocar un bloqueo de seguridad, un protector o un sistema de gestión de quemadores, en ninguna circunstancia, por ninguna razón, incluso si la razón es buena. No puede cambiar una fecha de entrega que se le haya dado a un cliente, aunque puede proponer una nueva fecha y preparar la llamada. No puede comprometer dinero más allá de un umbral que el propietario estableció, que en Bosco es de dos mil euros, y que cubre la llamada del técnico a las 05:00 y no cubre una pieza del horno. Y no puede liberar un lote que haya fallado una especificación, ni anular una retención de calidad, ni hacer nada en absoluto a un registro que ya haya sido firmado.

Todo lo demás está dentro. Puede ralentizar la línea hasta en un ocho por ciento. Puede desechar hasta trescientos vasos sin una segunda firma. Puede reordenar órdenes de trabajo dentro de la semana si ninguna promesa al cliente se ve afectada. Puede mover un cambio hasta por cuatro horas. Puede llamar a un proveedor, un técnico o un cliente, y puede enviar un documento.

Las cuatro prohibiciones no son un comentario sobre la competencia del agente. Son un comentario sobre lo que es una planta. Una fábrica es un lugar donde ciertas decisiones han sido retiradas de las manos de las personas más cercanas a ellas, a propósito, porque el costo de un error no se mide en dinero. El bloqueo de seguridad existe porque una persona una vez metió la mano en una máquina, y el bloqueo es la memoria de eso. Un agente que pueda anularlo es un agente que puede olvidar.

La regla de escalamiento es la otra mitad, y es donde vive la aritmética del turno de noche. En Bosco el agente despierta a alguien unas dos veces al mes. Antes, el líder del turno de noche era llamado unas dos veces por noche, por cosas que iban desde un problema real del horno hasta un paletizador que necesitaba un reinicio. Las llamadas no disminuyeron porque la planta se volviera más segura. Disminuyeron porque la mayoría de las llamadas no eran decisiones; eran solicitudes de permiso para hacer lo que la persona en el piso ya sabía cómo hacer. El agente tiene ese permiso de antemano, por escrito, con límites, y por eso el teléfono suena cuando algo está realmente fuera de los límites, que es decir cuando importa.

## La Objeción Sobre el Supervisor No Vigilado

La objeción es aguda, y proviene de un gerente de calidad, que es de donde suele venir.

*Un supervisor que nunca duerme es un supervisor que nadie vigila. Has reemplazado una nota a las 6:40 con un registro a las 3:12 que nadie lee, y has eliminado lo único que hacía seguro el viejo arreglo: una persona que estaba despierta y a quien se le podía hacer una pregunta. Un agente que tiene razón noventa y ocho de cada cien veces enseña a todos a dejar de leer las otras dos.*

Él está describiendo un modo de fallo real, y tiene un nombre en otras industrias: complacencia por la automatización. Cuanto mejor es un sistema, menos atención recibe, y menos atención recibe, más tiempo le toma a alguien notar cuando está equivocado. La cabina de vuelo es el caso clásico, y el quirófano es el segundo, y la fábrica es el tercero.

Tres cosas lo responden, y ninguna de ellas es una promesa de que el agente tendrá razón.

La primera es que el registro es corto y se lee en un momento fijo. Seis líneas, a las seis, antes de la reunión de turno, por una persona cuyo trabajo esa mañana incluye leerlos. Un registro que se lee en un momento fijo es un objeto diferente de un registro que está disponible. El primero es un hábito. El segundo es una esperanza.

La segunda es la auditoría de muestra, que es un ritual y no un informe. Una vez al mes, el gerente de la planta toma tres decisiones del registro al azar y las lee en voz alta en la reunión, y la pregunta no es si el resultado fue bueno. La pregunta es si la decisión fue la que una persona competente habría tomado con la misma información. Dos veces al año la respuesta es no, y el sobre cambia, o la herramienta cambia, o la correlación que el agente creía resulta ser una coincidencia que se ha repetido. La auditoría es cómo la planta mantiene la habilidad de juzgar, que es lo que la complacencia por la automatización destruye.

La tercera es la que pondría en el contrato. El agente debe poder decir lo que no hizo. A las 03:12 consideró detener el horno y lo rechazó, y el rechazo está en el registro con su razón, que es que una parada cuesta once días y una reconstrucción, y la deriva era consistente con una condición conocida del lote. Un supervisor que solo informa las acciones tomadas es un supervisor que no se puede auditar, porque las decisiones interesantes son las que no se tomaron. El registro tiene una línea para esas, y la línea es la razón por la que confío en el resto.

Hay un residuo que nada de esto elimina. Una planta que funciona en nivel tres durante cinco años tendrá líderes de turno que nunca han gestionado una deriva del horno manualmente, de la manera en que un piloto que vuela aproximaciones automatizadas tiene menos práctica en la manual. Esa es la ironía de Bainbridge, y no desaparece; se gestiona, mediante ensayos, mediante la auditoría de muestra, y por el hecho de que el sobre mantiene a una persona en la sala para las decisiones que importan. Lo que la planta obtiene a cambio es una noche en la que la deriva se cierra a las 03:21 en lugar de descubrirse a las 06:40, y cuatro mil vasos que nunca se hicieron mal.

## Las Seis

A las seis, la líder de turno llega con su abrigo puesto y lee la nota antes de leer la pantalla, que es el orden inverso al que solía usar. La nota dice qué sucedió, qué se hizo, qué revisará el técnico a las siete, y en qué debería mirar primero. Ella mira la zona cuatro, que está plana, y el tablero de cambios, que ahora dice las once y media, y luego va a la reunión y dice que la línea está bien.

La reunión dura once minutos. Nadie menciona la noche, porque la noche se ha resuelto, y la resolución ha dejado un rastro, que es la diferencia entre esta mañana y la mañana del primer capítulo de este libro. El rastro son seis líneas en un registro, y seguirá estando allí dentro de cinco años, y la próxima vez que la zona cuatro se desvíe a las tres de la mañana, el agente lo leerá antes de decidir.

Eso es lo que es un bucle: no un sistema que siempre tiene razón, sino un sistema en el que la última vez está disponible para la próxima vez, a la velocidad a la que la decisión debe tomarse. La planta siempre ha tenido la última vez. La guardaba en una libreta verde, y en la cabeza del hombre que se jubila.

El agente puede actuar sobre las máquinas, porque una máquina acepta un número. Una persona no. Una persona tiene que ser informada, y discutida, y se le debe pedir que confirme, y el instrumento más antiguo para eso es un teléfono, que ha estado sonando en las fábricas desde antes de que las fábricas tuvieran electricidad.

Ese es el próximo capítulo.
