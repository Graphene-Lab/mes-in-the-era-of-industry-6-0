# Capítulo 15 --- El lote que no se puede deshacer

La sala de reactores de Aurelia Farmaceutici está iluminada como un quirófano a las 2:40 de un jueves por la mañana y no hue a nada, que es precisamente el propósito.

La sala tiene cuatro reactores, y no son bonitos. El R-3 es un recipiente revestido de vidrio de cuatro metros de altura con una camisa alrededor, una boca de hombre en la parte superior, un conjunto de válvulas agrupadas en su base y un pequeño panel sobre un pedestal a su lado que muestra el número de lote, la temperatura de la camisa, la temperatura del producto, la velocidad del agitador y una tira de líneas de tendencia que se desplazan de derecha a izquierda como el monitor de un paciente. El suelo es epoxi, las paredes son lavables hasta una altura de dos metros, y la luz es blanca y uniforme y no tiene sombra. La sala se mantiene a una presión inferior a la del corredor, de modo que el aire se mueve hacia adentro y nada sale de ella. No hay olor porque el recipiente está cerrado y el aire se depura, y la ausencia de olor es lo más caro del edificio.

Ilaria Conti es la operadora del R-3 esta noche. Lleva nueve años en Aurelia y seis en reactores, y trabaja como trabajan los operadores experimentados, es decir, lee más la tendencia que el número. A las 02:29 la tendencia, que había estado plana en 61,4 durante cuarenta minutos, levanta la cabeza, y el panel emite una alarma de dos tonos que todos en el edificio pueden oír a través de una puerta cerrada y que a nadie le gusta. Ella mira el número: 62,1 grados. El límite superior en el registro maestro de lotes es 62,0.

El lote es AB-2417, 2.400 kilogramos de un intermedio que se convertirá en un inyectable, y vale 380.000 € solo en materiales, antes de que nadie cuente el tiempo del reactor ni las cuatro semanas de programación que lo pusieron allí. El rango validado para el paso es de 58 a 62 grados, establecido por tres ejecuciones de validación en 2021 y escrito en el registro maestro de lotes en una tabla con borde.

Conti hace lo que dice el procedimiento. Toma el teléfono del pedestal y llama al líder de turno, cuyo nombre es Tomasi, quien está en el edificio de servicios a doscientos metros de distancia, porque el circuito de agua helada ha estado haciendo ruido toda la semana y Tomasi ha estado durmiendo allí para escucharlo. El teléfono suena seis veces y no contesta nada. Llama de nuevo, y a las 02:40, en el sexto timbre de la segunda llamada, él responde.

—R-3, ocho décimas por encima, once minutos —dice ella.

—Manténgalo. Ya voy.

—Ya está mantenido —dice ella, y entonces mira el panel adecuadamente por primera vez desde las 02:29, y ve que es cierto, y que no ha tocado nada.

## La receta y el registro

Una planta de lotes no fabrica cosas. Fabrica cantidades.

La distinción suena filosófica y es enteramente práctica. En una vidriería, un vidrio defectuoso se puede retirar de una cinta transportadora y tirar a un contenedor, y la línea sigue funcionando. En un reactor, el producto son 2.400 kilogramos de líquido en un recipiente, y todo es una sola cosa. No se puede clasificar. No se puede sacar la parte que estuvo demasiado caliente. Si el material está mal, el material está mal, y las únicas preguntas que quedan son si se puede corregir retrocediendo un paso, o si debe destruirse, y ambas cuestiones cuestan dinero en cantidades lo suficientemente grandes como para tener una reunión al respecto.

El documento que rige el lote es el registro maestro de lotes: la receta escrita como un conjunto de instrucciones y un conjunto de parámetros críticos, con los rangos dentro de los cuales cada parámetro debe permanecer, los materiales y sus cantidades, el equipo, los puntos de muestreo y las pruebas. Para cada lote, el maestro se copia en un registro ejecutado, y el registro ejecutado se llena a medida que avanza el lote: quién agregó qué, cuándo, a qué temperatura, con qué resultado. En una planta de papel, ese registro es una carpeta que sigue al lote por el edificio y se firma en cada paso. En una planta como Aurelia, es electrónico, y la versión electrónica tiene tres propiedades que la de papel nunca tuvo. Es contemporáneo, porque los valores llegan de los instrumentos en lugar de de una pluma. Es completo, porque nada puede dejarse en blanco. E inmutable, porque una vez que una entrada está firmada, la única forma de cambiarla es agregar otra entrada que diga qué se cambió y por qué, con un nombre y una marca de tiempo adjuntos.

Esa última propiedad es la esencia del 21 CFR Parte 11, la regulación estadounidense de 1997 que dice qué debe ser un registro electrónico si ha de ocupar el lugar de un papel firmado. La regla no trata sobre software. Trata sobre la sala del tribunal: un auditor, un inspector o un abogado del demandante debe poder mirar el registro y ver no solo lo que sucedió, sino quién dijo que sucedió, cuándo, y si alguien lo ha tocado desde entonces. Un registro que se puede editar en silencio no es un registro. Es un borrador.

![Diagrama](../../assets/diagrams/d15-batch-states.ES.svg)

El diagrama de la vida de un lote es corto e implacable. Un lote está en proceso, y luego está terminado o en espera. Una espera no es una pausa; es un cambio de estado que saca el material del flujo y lo coloca en algún lugar al que el proceso no puede llegar. Desde la espera pasa a cuarentena, que es un lugar físico y un estado al mismo tiempo, y desde la cuarentena pasa a revisión, donde una persona con un título decide si se libera o se rechaza. La liberación lo envía al siguiente paso. El rechazo lo envía a la destrucción, con un testigo y un certificado, porque una planta farmacéutica no tira las cosas en silencio.

Entre en proceso y terminado no hay una rama que diga *probablemente esté bien*. Ese es el diseño, y es la razón por la que la industria es lenta, y es la razón por la que la industria es de confianza.

## Once minutos

Lo que sucedió en la pantalla mientras Conti marcaba tomó noventa segundos y produjo cuatro cosas.

La primera fue la espera. A las 02:29:14 el estado del lote cambió de en proceso a espera, y la válvula de descarga en la base del R-3 fue bloqueada a nivel de control, lo que significaba que incluso un comando manual desde el panel habría sido rechazado. El punto de ajuste de la camisa bajó tres grados al mismo tiempo. El bloqueo es la parte que importa. Un estado en una pantalla es una etiqueta; una válvula bloqueada es un hecho.

La segunda fue el ensayo. El sistema de gestión de información de laboratorio de la planta contiene los resultados de cada muestra, y había una muestra en proceso de AB-2417 tomada a las 01:50, antes de la excursión, que había dado un 98,9 por ciento de pureza con impurezas del 0,11 por ciento. Ese resultado no era prueba de que el lote fuera bueno, porque precedía a los once minutos. Pero era un fuerte previo, y cambiaba la pregunta de *¿este material está destruido?* a *¿cuánto nos costaron once minutos a ocho décimas de grado?*.

La tercera fue la genealogía. Dos lotes de origen alimentaron AB-2417: el lote de principio activo API-3391 y el lote de solvente SOL-7720. Ambos habían sido liberados, ambos tenían certificados, y ambos estaban ahora implicados en una investigación que, en el peor de los casos, podría tener que llegar hasta todos los lotes que hubieran usado los mismos dos lotes. El agente ensambló esa lista en menos de un minuto, que es el tipo de cosa que le toma tres días a un departamento de calidad cuando los vínculos viven en tres hojas de cálculo y una de ellas está en la computadora de alguien.

La cuarta fue la desviación. Una desviación es el registro formal de una partida del registro maestro de lotes, y tiene un número, una descripción, una causa raíz, una evaluación del impacto en el producto y una disposición. A las 02:30:40 el agente abrió DEV-1187 y escribió las primeras cuatro secciones a partir de los datos que tenía: qué sucedió, cuándo, durante cuánto tiempo, contra qué límite, con qué materiales, con qué ensayo. Dejó la causa raíz y la disposición vacías, porque esos son juicios, y dejó la línea de aprobación vacía, porque esa es una firma.

Luego, a las 03:20, llama a Marco Rinaldi. Espera hasta las tres y veinte porque el lote está en espera y bloqueado, el laboratorio no abrirá antes de las seis, y una llamada a las dos y media no compraría nada más que un hombre despierto en la oscuridad.

Rinaldi es el gerente de aseguramiento de calidad, y lleva veintiséis años haciendo esto, y responde el teléfono a las 03:20 en su cocina con la luz apagada, porque ha aprendido a tomar estas llamadas de pie y no encender la luz hasta que sabe lo grave que es.

—Rinaldi.

—Buenos días. Lote AB-2417 en R-3, excursión de temperatura. Ocho décimas de grado por encima del límite superior durante once minutos, de 02:29 a 02:40. El lote está en espera y la válvula está bloqueada. El ensayo en proceso a las 01:50 fue noventa y ocho punto nueve. Los dos lotes de origen son API-3391 y SOL-7720, ambos liberados. La desviación está abierta como DEV-1187.

—¿Quién más lo sabe?

—Tomasi está de camino a la sala. El gerente de planta no ha sido llamado. El lote no está en la secadora, y no estará.

Rinaldi se queda en la cocina oscura un momento. La distinción que el agente acaba de hacer —el lote no está en la secadora, y no estará— es la diferencia entre un evento y una catástrofe, y la escucha.

—¿Qué quiere de mí?

—Una decisión a las siete y cuarto. El procedimiento validado permite el reprocesamiento por la ruta RP-4, que devuelve el material al paso de cristalización. La alternativa es la destrucción. He redactado la evaluación de impacto y necesito su firma, no su opinión a las tres de la mañana.

—Siete y cuarto —dice Rinaldi, y cuelga, y no se vuelve a la cama.

## Lo que el registro de lotes habría dicho

Un MES tradicional habría registrado la excursión, y la habría registrado bien.

A las 02:29 habría escrito la temperatura en el historiador, marcado el límite y generado una alarma. A las 02:29:30 habría producido un registro de no conformidad con el número de lote y el parámetro. Y luego, a las 02:30, habría impreso un formulario de desviación —tres páginas, en el formato de la planta, con el número de lote llenado y el resto en blanco— y habría dejado el lote exactamente donde estaba: en proceso.

Esa es la frase que importa. En proceso no es una decisión; es la ausencia de una. El material permanece en el recipiente, el recipiente permanece ocupado, y el lote conserva su lugar en el flujo mientras un ser humano decide qué es. En una planta con cuatro reactores y una campaña programada al día, un lote que se queda en proceso es un reactor que no se puede usar, lo que es un lote aguas abajo que no puede iniciar, lo que es una fecha de entrega al cliente que se mueve. El lote no es lo único en espera. La planta lo está.

Así que el lote se habría quedado. Conti habría terminado su turno a las seis y escrito una nota de entrega. Tomasi habría llegado, mirado la tendencia, llamado al departamento de calidad y dejado un mensaje. Alguien de QA habría venido a las ocho, leído el papel, llamado al laboratorio para el ensayo, encontrado que el ensayo era de antes de la excursión y pedido otro, y el segundo ensayo se habría tomado a las nueve y dado resultado a las once. La desviación se habría escrito por la tarde, a mano, de memoria, por una persona reconstruyendo once minutos a partir de una línea de tendencia y una nota de turno. El lote aguas abajo, que estaba programado para el mismo reactor al mediodía, se habría pospuesto al día siguiente, y la campaña se habría retrasado un día, y el cliente se habría enterado el viernes.

Nada de esto es negligencia. Cada paso es lo que hace una organización cuidadosa cuando tiene un registro y no manos. El MES habría registrado la excursión perfectamente, y el registro habría sido exactamente lo que el auditor quería ver, y habría sido escrito por una planta que ya había perdido seis horas y un día de campaña.

Aquí está el registro, tal como estaba a las siete y cuarto.

```
02:29:07  R-3 producto 62.1 C, límite 62.0; pendiente +0.07 C por min
02:29:14  AB-2417 a ESPERA; válvula de descarga bloqueada; punto de ajuste de camisa -3 C
02:29:31  LIMS ensayo 01:50 98.9 por ciento; impurezas 0.11 por ciento
02:30:02  genealogía: API-3391 y SOL-7720, ambos liberados; lista hacia adelante construida
02:30:40  DEV-1187 abierto; evaluación de impacto redactada; causa raíz dejada en blanco
02:40:12  pico 62.8 C, girando; 11 min por encima del límite; ningún inicio aguas abajo
03:20:05  llamada a QA Rinaldi, 4 min 10 s; decisión fijada para 07:15
```

Siete líneas, y seis de ellas fueron escritas antes de que un ser humano hubiera terminado de marcar. La séptima es la llamada, y la aprobación que la siguió a las 07:15 no está en el registro en absoluto, porque el registro registra lo que hizo el agente, y la firma es lo que hizo el hombre.

La objeción es la que todo gerente de calidad plantea, y es la objeción correcta. Un sistema que pone un lote en espera es un sistema que ha decidido que el lote es sospechoso, y si se equivoca, ha detenido un lote de 380.000 € por una falsa alarma, y en una planta con cuatro reactores una falsa alarma no es gratis. ¿Qué si el termopar está a la deriva? ¿Qué si la excursión es un artefacto del instrumento, y el agente acaba de poner en cuarentena un lote perfectamente bueno y le ha costado un día a la empresa?

La respuesta está en la segunda línea y la tercera. La espera es reversible, y se revierte por una persona con una firma, y el ensayo es lo que le dice a la persona si debe revertirla. La asimetría es el argumento: una espera que no debería haber sucedido cuesta horas, y un lote que debería haber sido puesto en espera y no lo fue cuesta un retiro del mercado. Una planta que se equivoca en dirección a la precaución pierde tiempo. Una planta que se equivoca en la otra dirección pierde la empresa. Cualquier sistema que decida bajo incertidumbre tiene que estar construido para fallar en la dirección barata, y esa es una frase que pertenece al sobre, no al código.

El agente no sabía qué era la molécula. Sabía un límite, una duración, un ensayo, dos números de lote y una ruta validada llamada RP-4, y actuó dentro de un sobre escrito: puede poner un lote en espera y bloquear una válvula sin preguntar, porque una espera es reversible; no puede liberar un lote, firmar una desviación o autorizar un reprocesamiento, porque esos son irreversibles o son el nombre de alguien. Entre los dos, puede redactar. Redactar es el trabajo que consume las seis horas, y redactar es la parte que no tiene firma.

## La aritmética de una espera

Una espera cuesta dinero en dos monedas, y la planta siente la segunda más.

La primera es la ocupación. Un reactor en Aurelia cuesta unos 9.000 € por hora mantenerlo ocupado, cuando se cuentan los servicios públicos, la mano de obra, el tiempo de laboratorio, la depreciación y el programa que desplaza. La espera en AB-2417 duró cuatro horas y cuarenta y seis minutos, de 02:29 a 07:15, lo que son 42.900 €. El camino tradicional, seis horas y un día de campaña, es más de 54.000 € antes de que nadie cuente el lote aguas abajo que se movió.

La segunda moneda es el lote mismo. Reprocesar 2.400 kilogramos por la ruta RP-4 cuesta 22.000 €, principalmente en solvente, energía y el segundo paso a través de la cristalización. Destruir el lote cuesta 380.000 €, que es el material, y el tiempo del reactor, y las cuatro semanas de programación, y la asignación al cliente que debe renegociarse. La brecha entre esos dos números es 358.000 €, y es la razón por la que existe el procedimiento validado: alguien, hace años, realizó los estudios que demostraron que el material podía retroceder un paso y salir bien, y escribió la ruta, y la ruta es ahora un documento que una planta puede usar a las tres de la mañana.

Y luego está el número que hace que la espera sea barata. Si AB-2417 hubiera seguido adelante, y entrado en la secadora, y en viales, y en un envío, y si la excursión se hubiera encontrado en la próxima auditoría en lugar de a las 02:40, el retiro del producto terminado habría superado los 4 millones de €. No el lote: el producto hecho a partir del lote, en cada almacén y cada farmacia hospitalaria que lo hubiera recibido, más la investigación, más el aviso al regulador, más la frase en el próximo informe de inspección que dice que los propios registros de la empresa mostraban una excursión en la que no actuó.

Cuatro millones contra cuarenta y tres mil. Esa es toda la aritmética del capítulo, y no está cerca.

## La memoria de un desastre

El registro de lotes es un documento aburrido, y es aburrido a propósito, y la razón es una botella de elixir vendida en los Estados Unidos en 1937.

El elixir era sulfanilamida, un medicamento que había estado disponible en tabletas y polvo, disuelto en dietilenglicol para que pudiera venderse como un líquido agradable para niños. El dietilenglicol es un solvente, y también es un veneno, y la empresa que fabricó el elixir, una pequeña firma en Tennessee, lo probó para sabor, apariencia y fragancia. No lo probó para toxicidad, porque en 1937 la ley no lo requería. Para cuando las botellas fueron recuperadas, 107 personas habían muerto, muchas de ellas niños, y la reacción pública produjo la Ley Federal de Alimentos, Medicamentos y Cosméticos de 1938, que requería que un fabricante demostrara que un medicamento era seguro antes de venderlo, y que daba a los inspectores el derecho de entrar en una fábrica y mirar los registros.

Veinticuatro años después, la lección se enseñó una segunda vez, en una clave diferente. La talidomida se había vendido en Europa desde finales de los años 1950 como sedante y como tratamiento para las náuseas matutinas, y causó graves defectos de nacimiento en miles de niños. Estados Unidos se libró de lo peor, en gran parte porque una oficial médica de la Administración de Alimentos y Medicamentos, Frances Kelsey, seguía pidiendo más datos al fabricante y no aprobaba la solicitud. En 1961 el medicamento fue retirado en Alemania, y en 1962 el Congreso estadounidense aprobó la enmienda Kefauver-Harris, que requería prueba de eficacia además de seguridad, y consentimiento informado de los pacientes en ensayos clínicos.

La regulación, en esta industria, es la memoria de un desastre. El registro maestro de lotes, la desviación, la espera, la firma con un nombre y una marca de tiempo, la regla de que un registro no puede editarse sin dejar un rastro de la edición: nada de esto existe porque alguien en un comité le gustara la documentación. Existen porque ciento siete personas murieron por un solvente que sabía bien, y porque un sedante que pasó todas las pruebas que su época sabía cómo realizar dañó a niños que no habían nacido cuando fue aprobado.

La planta de Latina funciona con esa memoria. El rango validado de 58 a 62 grados no es una preferencia; es el residuo de estudios que establecieron dónde es estable la molécula y dónde comienza a degradarse, y la banda es estrecha porque los estudios fueron honestos sobre los bordes. Los once minutos importan porque el registro de ellos sobrevivirá a todos en el edificio, y porque la pregunta que hace un inspector no es *¿tuvieron una excursión?* —todas las plantas tienen excursiones— sino *¿qué hicieron cuando tuvieron una, y quién decidió, y dónde está el papel*.

A las 07:15, Rinaldi se sentó en su escritorio con el borrador en la pantalla. Leyó la evaluación de impacto dos veces, cambió una frase sobre el intervalo de muestreo y firmó. La firma es electrónica, con un nombre, un rol, una marca de tiempo y un hash, y es lo único en toda la noche que la ley considera una decisión. Todo lo anterior fue preparación. El agente había hecho la preparación en cuatro horas y cuarenta y seis minutos, la mayor parte en los primeros noventa segundos, y el hombre había tomado la decisión en once minutos, que es la división correcta del trabajo y la que la industria ha estado tratando de alcanzar durante treinta años sin decirlo nunca del todo.

El lote regresó a la cristalización a las 09:00. El lote aguas abajo que había sido programado para el mediodía tomó el reactor a las nueve, lo que significó que la campaña no se retrasó, lo que significó que el cliente en Alemania no se enteró de nada de esto. La desviación se cerró once días después con una causa raíz que no tenía nada que ver con el reactor: una válvula de camisa sucia que había sido lenta para modular desde la ventana de mantenimiento de marzo, y que un técnico encontró porque la tendencia tenía un hombro, y porque el agente había escrito el hombro.

Un lote se mide en kilogramos, y uno malo es un peso que o se reprocesa o se destruye. Una máquina se mide en meses: un contrato, una fecha de entrega, una cláusula de penalización y un cliente que espera algo que nunca se ha construido antes.

Cuatrocientos kilómetros al norte de Latina, en Bolonia, una empresa llamada Bertolini Impianti está construyendo una máquina de empaque por 9,4 millones de €, y tiene noventa días para hacerlo, y una fundición en Módena está a punto de llegar tarde.
