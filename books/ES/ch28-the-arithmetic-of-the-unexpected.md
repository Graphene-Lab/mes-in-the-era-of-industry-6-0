# Capítulo 28 --- La aritmética de lo inesperado

Renata Sala ha sido la controladora en Vetreria Bosco durante nueve años, y tiene una hoja de cálculo con cuatro números, y la pone en el proyector a las ocho y media de un jueves de noviembre con la expresión de una mujer a quien le han pedido hacer algo que considera ligeramente indecente.

La sala es la sala de reuniones junto a la oficina de ventas, con una mesa demasiado larga para ella y una ventana que da al estacionamiento. Aldo Bosco está a la cabeza de la mesa porque es dueño de la empresa. Chiara Ferrero está frente a él. Yo estoy al final, con una libreta, que es donde he pasado la mayor parte de este libro.

Los cuatro números son los que la planta usa para describir un mal día, y Sala los ha tomado de las cuentas en lugar de de un folleto, que es la razón por la que vale la pena escribirlos.

Una hora de parada en frío cuesta €840, porque la línea produce 2,000 vasos por hora y cada uno lleva aproximadamente €0.42 de contribución. Un pedido tardío cuesta aproximadamente €12,000 en créditos, que es el número que el cliente del catorce de mayo negoció y que el director de ventas ahora ha puesto en cada contrato. Un lote retenido, en la planta farmacéutica cerca de Latina que este libro visitó en un capítulo anterior, cuesta €9,000 por hora en ocupación, que es el reactor, los servicios públicos, el laboratorio y el programa que desplaza. Un retiro de un lote de agua embotellada cuesta aproximadamente €46,000, y el mismo retiro encontrado tarde cuesta diez veces eso, y las diez veces no es el dinero.

"Entonces esos son los cuatro", dice Sala. "Tiempo de inactividad, retraso, retención, retiro. Cada planta en la que he trabajado tiene esos cuatro números en algún lado, y ninguno de ellos está en el presupuesto como una partida, porque no son costos. Son la ausencia de ingresos, que es algo diferente y mucho más fácil de ignorar."

Bosco hace la pregunta que siempre hace. "¿Y el quinto?"

"El quinto es el que no tenemos", dice ella. "El costo de una decisión que llega cuatro horas tarde."

## El quinto número

El quinto número no es un costo. Es una tasa, y tiene una unidad que ninguna planta en Italia mide actualmente: euros por minuto de latencia de decisión.

La definición es intencionalmente estrecha. La latencia de decisión es el intervalo entre el momento en que la planta podría haber sabido algo y el momento en que la planta actuó al respecto. No el momento en que se enteró, que suele ser el mismo que el momento en que podría haber sabido, y no el momento en que alguien escribió un informe al respecto, que suele ser mucho más tarde y no vale nada. El intervalo entre saber y hacer.

Cada planta mide la primera mitad de ese intervalo obsesivamente. El historiador marca con timestamp un sensor al milisegundo, el MES registra el rechazo al segundo, la alarma llega con cuatro decimales. La segunda mitad no la mide nadie, y es la mitad que cuesta, porque la primera mitad es una propiedad del instrumento y la segunda mitad es una propiedad de la organización.

En Vetreria Bosco, antes del agente, la segunda mitad era de aproximadamente tres horas y cuarenta minutos, como mediana, en los eventos de un año. No fue culpa de nadie y no fue un escándalo. Fue el tiempo que tomó para que un número en una pantalla se convirtiera en una frase en una sala con una persona en ella que tenía la autoridad para actuar: el líder de turno notando, el líder de turno decidiendo si llamar al gerente de planta, el gerente de planta estando en una reunión, el técnico de mantenimiento durmiendo en Nembro.

Después del agente, la mediana es de cuatro minutos, y los cuatro minutos se pasan casi todos trabajando en lugar de decidiendo: la tasa de extracción se mueve en el cuarto segundo y el efecto se confirma en el cuarto minuto.

Eso es todo el cambio, expresado como un solo número, y es el número del que trata este capítulo.

Las tres horas y cuarenta minutos no fueron medidas por nadie hasta que Sala las midió, en octubre, con una hoja de cálculo y mal genio. El método fue burdo y cualquiera puede copiarlo. Tomó las últimas veinte interrupciones del año del registro de incidentes, y para cada una encontró dos marcas de tiempo: el primer momento en que existían los datos que habrían justificado actuar, que suele ser el historiador, y el momento en que la planta actuó realmente, que suele ser una orden de trabajo, un registro telefónico o una parada de línea. La diferencia, veinte veces, es la distribución.

La mediana resultó ser de tres horas y cuarenta minutos. El percentil noventa y cinco resultó ser de once horas, y las once horas fueron todas del mismo tipo de evento: algo que comenzó en el turno de noche y fue atendido por el turno de día. Ese es el número que debería haber asustado a la planta, y no lo hizo, porque nunca había existido. Una planta que conoce su mediana de latencia cree que es receptiva. Una planta que ve su cola sabe que una noche de cada veinte, la decisión llega después de que el turno que podría haberla tomado se ha ido a casa.

La métrica tiene una virtud que importa más que su precisión: es el único número de este libro que una planta puede calcular el día que decide empezar, sin comprar nada, y estará equivocado en una dirección interesante. Cada planta que ha hecho el ejercicio ha encontrado que su latencia es más larga de lo que sus gerentes creían y más corta de lo que sus operadores temían, y que el desacuerdo entre esas dos creencias es en sí mismo un hallazgo.

## La escalera

La siguiente pregunta obvia es cuánto cuesta un minuto de latencia, y la respuesta obvia —que es una constante— es incorrecta, y el error es lo más útil del capítulo.

Toma la noche del doce de mayo, que este libro ya ha descrito, cuando el termopar en la zona cuatro subió 6.2 grados en dieciocho minutos. Tres versiones del mismo evento, a tres latencias, cuestan tres cantidades muy diferentes.

A los cuatro minutos, la planta reduce la tasa de extracción en un cuatro por ciento durante nueve minutos, retiene, y pierde 300 vasos de producción, que son €126. La opción que se usó estaba disponible porque alguien decidió temprano.

A tres horas y media, que era la mediana histórica, la deriva ha llegado a más once grados, los vasos que salen del lehr tienen una deriva dimensional que el medidor de extremo frío detecta en lotes, y aproximadamente 4,000 vasos van al montón de cullet a €0.42, que son €1,680. Ese es el número que la planta solía pagar, cuatro o cinco veces al año, y nunca apareció en ninguna parte como una partida.

A los once días, el horno tiene que detenerse. Una reconstrucción cuesta €2.4 millones y once días de producción perdida, y el segundo número es el más grande, porque once días a 2,000 vasos por hora son otros €221,760 de contribución que no existen.

Tres puntos, y el costo por minuto de latencia en cada uno de ellos es de €31, €8 y €151. El del medio es más barato por minuto que el primero, que es el tipo de hecho que hace que una controladora deje la pluma, y no es un error. Es la forma de la cosa.

El costo de la latencia no es una curva. Es una escalera, y los escalones son los puntos en los que la pérdida cambia de tipo. En el primer escalón, estás perdiendo tasa: una línea funcionando al 96 por ciento en lugar del 100. En el segundo, estás perdiendo producto: vidrio que vuelve al montón de cullet. En el tercero, estás perdiendo el activo: un horno que tiene que ser reconstruido, un contrato que tiene que ser renegociado, un cliente al que hay que informar.

Entre los escalones, el tiempo es barato. En el escalón, es catastrófico, y la catástrofe no es proporcional al retraso, porque lo que cambia en el escalón no es la cantidad de la pérdida sino su categoría. Una planta puede perder tasa todo el día. No puede perder un horno.

Por eso la pregunta útil no es "¿cuánto cuesta un minuto?" sino "¿qué tan lejos estoy del siguiente escalón". Un líder de turno con cuatro horas de latencia en una deriva que tiene una solución de nueve minutos disponible no está en peligro. El mismo líder de turno con cuatro horas de latencia en un cojinete que ha estado funcionando caliente desde el martes está a un turno de un escalón, y la diferencia entre esas dos situaciones es invisible en todos los tableros que la industria haya construido, porque el tablero muestra el valor y no la distancia al borde.

El agente vive en la parte plana de la escalera, y ese es el punto. No hace que los escalones sean más pequeños. Hace que lleguen con menos frecuencia, porque una decisión tomada a los cuatro minutos es una decisión tomada antes de que la pérdida haya cambiado de tipo.

## La Ley de Little como dinero

El segundo lugar donde la latencia se convierte en dinero es aquel en el que los contadores ya creen, y vale la pena tomarlo en serio porque es la única parte de este argumento contra la que un banco prestará.

En 1961, John Little, entonces en el Case Institute of Technology en Cleveland, demostró una relación que se había usado informalmente durante décadas: el número promedio de elementos en un sistema es igual a la tasa a la que llegan multiplicada por el tiempo promedio que pasan allí. En una fábrica, eso es WIP igual a rendimiento por tiempo de ciclo, y es cierto para cualquier cola, desde un supermercado hasta un reactor.

La relación es trivial y sus consecuencias no lo son. Si la planta no puede prometer una fecha en la que confíe, compensa con inventario: productos terminados guardados para que un cliente pueda ser servido desde el stock en lugar de desde el programa. En Vetreria Bosco, el stock terminado estaba funcionando a nueve días de ventas, y la propia nota de Sala en el archivo decía, en la prosa plana de una controladora, *mantenido para cubrir la incertidumbre de la programación*. Nueve días de una facturación de €10.4 millones son €256,000 de stock, a costo, sentado en un almacén, y aproximadamente tres de esos nueve días existen porque la planta no confía en sus propias fechas.

En la planta farmacéutica, la misma ley opera sobre un artículo mucho más costoso. Un lote de 2,400 kilogramos que vale €380,000 permanece en cuarentena mientras se revisa y libera el registro del lote, y la revisión toma días porque el registro se ensambla a mano desde cuatro sistemas. Cuarenta lotes al año, catorce días en cuarentena, es un promedio de aproximadamente €580,000 de material esperando una firma, y la firma está esperando un documento, y el documento está esperando a una persona que está esperando una reunión.

Acortar la revisión de catorce días a cuatro, y la planta no se vuelve más rentable de ninguna manera que se muestre en la cuenta de operaciones. Se vuelve menos hambrienta de efectivo, que es lo mismo visto desde una silla diferente.

El argumento del capital de trabajo es real y es modesto, y vale la pena enunciarlo con modestia, porque es el argumento que es creído por personas que no creen los otros. En Vetreria Bosco, la liberación de tres días de stock es €85,000 a costo y aproximadamente €5,100 al año al costo de capital de la planta. En la planta farmacéutica es €35,000 al año. Ninguno de esos números cambiará una empresa. Juntos con el resto, cambian el signo de una hoja de cálculo.

## La cola

Ahora la parte de la aritmética que importa, y la parte que una controladora no pondrá en una diapositiva sin que se lo pidan dos veces.

El año promedio en Vetreria Bosco está bien. La planta hace vidrio, envía la mayoría a tiempo, pierde unos pocos por ciento en chatarra, paga sus penalizaciones, y termina el año con un número con el que el dueño puede vivir. Si modelas el promedio, el agente es una inversión modesta con un retorno modesto, y una junta cuidadosa lo pondría en la pila marcada *más tarde*.

El promedio no es donde está el dinero. El dinero está en la cola, y la cola tiene una propiedad que la hace invisible a la contabilidad: es rara, es grande, y no está en el presupuesto, porque un presupuesto es un plan para un año que aún no ha sucedido y la cola es el año que sale mal.

El once de marzo de 2011, a las 14:46 de la tarde, un terremoto de magnitud 9.0 golpeó frente a la costa de Tōhoku, y el tsunami que siguió eliminó distritos industriales enteros del mapa. Toyota detuvo la producción en Japón. También lo hizo todo el mundo. La parte interesante es lo que sucedió después.

Toyota supo, en cuestión de días, cuáles de sus piezas provenían de qué proveedor, y cuáles de esos proveedores habían sido afectados, y qué planta podía fabricar la pieza en su lugar. Había construido ese mapa después de un incendio en 1997 en la planta de un proveedor que fabricaba un pequeño resorte de válvula, un incendio que había detenido las propias líneas de Toyota en un día y le enseñó cuán poco sabía sobre su propia cadena. Otros fabricantes, con la misma lógica just-in-time y un mapa peor, pasaron semanas descubriendo qué les faltaba. La lección que la industria tomó de 2011 no fue que just-in-time estaba mal. Fue que una cadena que no puedes ver es una cadena que no puedes rescatar.

Esa es la misma lección que la escalera, en una moneda diferente. El evento no es el costo. El tiempo entre el evento y la decisión es el costo, y la cola es donde ese tiempo es más largo, porque la cola es el evento para el que nadie tiene un procedimiento.

La hoja de cálculo de Sala tiene una fila para ello, al final, en una fuente un tamaño más pequeña.

Un evento de horno en once años a €2.4 millones es €218,000 al año de pérdida esperada, y no aparece en ningún presupuesto, porque la planta no tiene una línea llamada *pérdida esperada* y no sabría qué poner en ella. Un retiro encontrado tarde, a diez veces €46,000, es €460,000, y la planta nunca ha tenido uno. Una penalización del tamaño que pagó Bertolini Impianti, €564,000 por tres semanas en una máquina de €9.4 millones, es un número que una empresa de ese tamaño sobrevive una vez.

Suma el caso de tres años y se ve así, en miles de euros, neto de todo.

| | Año 1 | Año 2 | Año 3 |
|---|---|---|---|
| Caso conservador, neto | −205 | +97 | +145 |
| Caso base, neto | −133 | +169 | +217 |
| Conservador, acumulado | −205 | −109 | +36 |
| Base, acumulado | −133 | +35 | +252 |

El caso conservador asume que la planta captura un cuarto de sus propias pérdidas evitables en el primer año, y la mitad para el tercero. El caso base asume que captura el cuarenta por ciento y luego el sesenta y cinco. La inversión es de €344,000 en el primer año, la mayor parte en la nube privada, la herramienta y el estudio, y €114,000 al año después de eso. El grupo de pérdidas evitables es de €480,000 al año, tomado del propio registro de incidentes de la planta durante tres años, y no es una estimación de un consultor: es lo que la planta realmente gastó en tiempos de inactividad, créditos, chatarra excesiva, envíos urgentes y horas extra de recuperación.

El caso conservador se recupera en unos treinta meses y termina tres años con treinta y seis mil euros de ganancia. Eso no es una razón para hacer nada. Es una razón para decir no, y una gerente de planta que no pueda decirlo en voz alta no ha entendido sus propios números.

El caso base se recupera en veintiún meses y termina tres años con un cuarto de millón de euros de ganancia, lo cual es una buena inversión y no una transformación.

La razón para hacerlo es la fila que no está en la tabla, porque la tabla es un promedio y la fila es una cola. Si el agente mueve un evento de horno de *once días y €2.4 millones* a *nueve minutos y €126*, una vez en once años, el valor esperado de esa sola línea es de €218,000 al año, y es más grande que todo el caso conservador. Si convierte un retiro tardío en uno puntual, ha pagado tres años del programa en una tarde.

No compras esto por el promedio. Lo compras por la mala noche, y la mala noche es precisamente lo que un presupuesto no puede contener.

## La objeción

La objeción viene de Sala, y es la mejor del libro, porque va dirigida al método y no a la máquina.

"Este es un documento de ventas. Has elegido el grupo, elegido la tasa de captura, elegido los tres años, y la respuesta salió positiva. Puedo hacer que la misma hoja de cálculo diga cualquier cosa cambiando uno de esos tres números, y también puede hacerlo la próxima persona que entre aquí con un producto."

Ella tiene razón, y la respuesta no es que sus números estén equivocados. La respuesta es de dónde tienen que venir los números.

El grupo no es una estimación. Es el propio registro de incidentes de la planta, hacia atrás, durante tres años: cada parada con una duración, cada nota de crédito con un cliente, cada hora de horas extra de recuperación, cada camión expedito. Si el modelo no reproduce esos tres años cuando se ejecuta sobre ellos, el modelo está equivocado y el programa no comienza. Esa es la primera prueba, y es una prueba que la planta puede ejecutar antes de comprar nada, con una hoja de cálculo y dos personas y una semana.

La tasa de captura tampoco se elige. Se mide, en modo sombra, antes de que se transfiera cualquier autoridad, que es el tema del próximo capítulo. La planta ejecuta el agente durante tres semanas con un humano actuando en cada decisión, y cuenta con qué frecuencia la decisión del agente habría sido mejor, peor o igual. Ese recuento, y no una suposición, es la tasa de captura, y si resulta ser del diez por ciento, el programa es más pequeño de lo que dice la tabla.

El tercer número, el horizonte, es una elección, y es la única. Tres años se elige porque la nube privada y la herramienta tienen una vida más larga que eso y la planta tiene la intención de conservarlas, y porque un caso de cinco años halagaría la respuesta y un caso de un año haría que cualquier cambio pareciera imposible. Una planta que quiera un caso de un año no debería hacer esto, y debería decirlo, y debería gastar el dinero en un segundo horno en su lugar.

La objeción debajo de la objeción es la que importa, y no se trata de aritmética. Es que una gerente de planta que pone un número en la cola ha aceptado ser juzgada por la cola, y la cola es lo único que no puede controlar. Si el horno no falla en los próximos tres años, el agente parecerá una forma cara de ahorrar €126 nueve veces, y la persona que lo aprobó tendrá que defenderlo en una reunión donde alguien dirá, con la confianza de una persona que nunca ha estado en el piso a las tres de la mañana, que no pasó nada.

La respuesta honesta a eso es la que dio Ferrero en la reunión, y no es un número. "Hemos estado comprando seguros durante once años y llamándolo mantenimiento. La diferencia es que este nos dice lo que hizo."

Hay un límite más, y pertenece a un capítulo sobre aritmética. El modelo no puede poner precio a lo que la mayor parte de este libro ha tratado, que es la diferencia entre una planta que sabe y una planta que actúa, y el efecto de esa diferencia en las personas que están en ella. Un líder de turno que es despertado dos veces al mes en lugar de dos veces por noche no es una línea en una hoja de cálculo. Un gerente de calidad que puede responder una pregunta en cuarenta segundos en lugar de un día tampoco lo es. La controladora lo sabe, y lo dijo en la reunión a su manera, y luego volvió a la hoja de cálculo, porque alguien tiene que hacerlo.

La aritmética justifica el cambio. No lo explica, y una planta que compre solo basándose en la aritmética se decepcionará en el segundo año, cuando las pérdidas fáciles se hayan ido y lo que queda es un sistema que debe ser alimentado, auditado y discutido. El método es lo que hace que el segundo año funcione, y el método es una secuencia de pequeñas transferencias de autoridad, cada una ganada, y se tardan noventa días en hacer la primera.
