# Capítulo 21 --- La microfábrica en una caja

Marta Crippa está de pie detrás de una mesa que ella misma hizo, en un salón que huele a pegamento para alfombras y barniz nuevo, explicando una bisagra. Son las 11:14 del segundo día del Salone del Mobile.

La bisagra es la razón por la que está aquí. Es una bisagra oculta para una puerta de 22 milímetros, y cuesta once euros, y es la diferencia entre una cocina que cierra con un sonido y una cocina que cierra con un ruido. El comprador que tiene delante se encarga de las compras de un grupo hotelero en Bolzano, y tiene cuarenta habitaciones que amueblar y un presupuesto que se fijó en marzo, y no le interesa la bisagra. Le interesa si ella puede entregar cuarenta habitaciones para noviembre.

«Cuarenta habitaciones son cuarenta cocinas», dice ella. «No cuarenta cocinas iguales. Cuarenta armazones iguales con cuarenta frentes diferentes».

«¿Y puede hacerlo?»

«Puedo hacer cuatro por semana. Diez semanas».

Él escribe algo en el reverso de su tarjeta. Detrás de ellos, en el stand de al lado, una empresa que fabrica lámparas está poniendo música, y la música son los mismos cuatro compases que lleva sonando desde las diez, y Marta ha dejado de oírla, que es una forma de resistencia.

Su teléfono está en el bolsillo de su chaqueta, en silencio, y a las 11:20 empieza a vibrar contra su cadera, y ella no lo saca, porque el comprador está a mitad de frase y la frase trata sobre la entrega. Vuelve a vibrar a las 11:21. A las 11:22 lo saca, ve el nombre, y dice: «Disculpe. Es mi taller».

Ivo Sala es el operador de CNC en Legno Vivo, y lleva allí nueve años, y dice cuatro palabras.

«El eje Z está muerto».

## Una máquina, seis personas

Una microfábrica es una fábrica lo suficientemente pequeña para ser el problema de una sola persona.

Legno Vivo tiene seis empleados y unos 1,8 millones de euros de facturación, que obtiene fabricando cocinas y muebles para arquitectos y, ocasionalmente, para un grupo hotelero que quiere cuarenta habitaciones. Tiene dos sedes: el taller detrás de la casa de Marta, donde están la fresadora CNC y los bancos de ensamblaje, y un taller de acabados a seis kilómetros de distancia, en un cobertizo que solía pertenecer a un ebanista, donde se hace el lacado y el chapado porque el olor y el riesgo de incendio no deben estar junto a una casa.

El producto es por encargo y los lotes son pequeños. Una cocina es un lote. Un mostrador de recepción es un lote. Una serie de catorce mesas para un espacio de coworking es un pedido grande, y lleva una semana. Nada se fabrica para stock excepto los armazones estándar, que se cortan en las semanas tranquilas y se almacenan planos, e incluso esos se cortan en tres tamaños en lugar de diez porque tres tamaños cubren la mayor parte de lo que piden los arquitectos.

La restricción es la fresadora. Es una máquina de tres ejes con una mesa de 3,6 por 2 metros y un husillo de 12 kilovatios, costó 180.000 euros, y es la única máquina de la empresa que puede cortar un panel con forma. La sierra puede cortar rectángulos. La encintadora puede encintarlos. La fresadora corta las curvas, los huecos, los alojamientos para bisagras, los pasajes de cables y la forma de una puerta que no es un rectángulo, y sin ella la empresa aún puede hacer cajas. No puede hacer las cosas que compran los arquitectos.

Y la empresa no tiene MES. Eso es lo primero que hay entender de este capítulo, y no es un descuido. Un MES, en el sentido que este libro ha estado usando la palabra, cuesta más que la fresadora, tarda un año en implementarse y requiere que alguien sea su responsable. Una empresa con seis personas no tiene a nadie que sea su responsable. Marta es la dueña, la vendedora, la planificadora, la compradora y la persona que responde al teléfono cuando llama el banco, y no tiene a una persona de sobra, y no tiene un año de sobra.

Lo que tiene en cambio es una suscripción. Hace seis meses empezó a pagar 400 euros al mes por un sistema que vive en el centro de datos de otra persona y hace cuatro cosas: toma las consultas que llegan por correo electrónico y las convierte en presupuestos; toma los pedidos y los convierte en una lista de corte; pone la lista de corte en una secuencia para la fresadora y el taller de acabados; y escribe los documentos: el presupuesto, la confirmación, la nota de entrega, la lista de corte para el banco de trabajo. Está configurado, no programado: Marta construyó ella misma la tabla de tarifas en una tarde, con el precio de un metro cuadrado de cada panel, el costo de una hora de fresadora, el costo de una hora de lacado y un margen por debajo del cual no está dispuesta a bajar.

Eso es lo que parece el clúster de arquitectura de este libro cuando se escala a seis personas. La nube no es una moda; es la única forma en que una empresa de este tamaño puede tener un sistema en absoluto, porque la alternativa es un servidor en la oficina que nadie respalda. La configuración low-code no es un atajo; es la única forma en que el sistema puede hablar su oficio, porque las palabras que importan en su taller son *melamina*, *chapa*, *canto*, *dirección de la veta*, y ningún modelo de datos de ningún proveedor las ha contenido jamás. Y el soporte multisede no es una función empresarial; es la diferencia entre una lista de corte que sabe que los paneles tienen que ir al taller de acabados el jueves y una lista de corte que no lo sabe.

El presupuesto es la parte que paga la suscripción. Marta recibe entre cuatro y nueve consultas por semana, de arquitectos, de un salón de cocinas en Monza que le pasa los trabajos que no quiere, y de la página web. Cada consulta es un dibujo o una fotografía y una frase, y cada una solía llevarle cuarenta minutos para cotizar, por la noche, después de que el taller hubiera cerrado. Ahora el sistema lee el dibujo, extrae los paneles y las operaciones, aplica la tabla de tarifas y produce un presupuesto con su membrete, y ella lo revisa y lo envía. La revisión lleva seis minutos. La diferencia entre cuarenta minutos y seis, cuatro veces por semana, es la diferencia entre una mujer que tiene una tarde y una mujer que no la tiene.

## El eje Z

El código de falla está en la pantalla del control de la fresadora, y Ivo Sala lo lee por encima del ruido del taller, que a las 11:20 es el ruido de un extractor de polvo y un husillo que se detiene.

«Falla de unidad. Eje Z. No hace referencia».

«¿Lo reiniciaste?»

«Dos veces. Vuelve».

«No lo toques más. Voy».

Ella no va. Esa es la decisión que toma en los cuatro segundos después de guardar el teléfono en el bolsillo, de pie detrás de una mesa con un comprador delante y diez mil personas en el salón a su alrededor, y vale la pena detenerse en ella, porque es todo el capítulo.

La aritmética antigua es simple y es la aritmética que todo propietario en Italia hace. La feria cuesta 4.000 euros: el stand, las luces, las muestras, el hotel, el estacionamiento, y produce los contactos del año, es decir, el trabajo para el invierno. Un día en la feria vale más que un día en el taller, y un día en el taller vale 7.200 euros. Así que el propietario no se va de la feria. El propietario se va a casa a las nueve, conduce al taller, mira la máquina en la oscuridad, llama al distribuidor por la mañana y pierde la tarde. Lo que el propietario no puede hacer es estar en ambos lugares, y la máquina no se preocupa por la feria.

El sistema ya está funcionando. El control de la fresadora está en la red del taller, y la alarma llegó al sistema cuatro segundos después de llegar al teléfono de Ivo. Para cuando Marta se ha despedido del comprador de Bolzano y ha caminado hasta el borde del salón donde el ruido es soportable, el sistema ya ha hecho las tres primeras cosas.

Ha detenido el trabajo. El trabajo 2407, una cocina para una villa en Cantù, está al 62 por ciento, lo que significa que los paneles del armazón están cortados y los frentes no. Ha marcado el trabajo como retenido, no como fallido, porque los paneles en la mesa están buenos y un sistema que desecha paneles buenos es un sistema que nunca ha estado en un banco de trabajo.

Ha mirado la semana. Hay cinco trabajos en la fresadora entre ahora y el viernes: 2407, la cocina; 2408, un mostrador de recepción para un estudio dental en Seregno; 2409, catorce encimeras para el espacio de coworking en Milán; 2410, una pared de estanterías para una casa en Brianza; y 2411, una puerta de repuesto para un cliente que lleva esperando desde junio. Ha revisado lo que cada uno necesita de la fresadora y lo que necesita del taller de acabados, y ha descubierto que 2408 y 2409 son rectángulos, lo que significa que la sierra puede cortarlos y la fresadora no tiene que hacerlo.

Ha revisado la pieza. La unidad del eje Z es un servocontrol que el distribuidor de Bolonia tiene en stock, porque es el mismo servocontrol que está en tres mil máquinas de este modelo, y cuesta 2.380 euros y puede estar en un mensajero a las ocho de la mañana y en Brianza a las diez. Ivo ha reemplazado uno antes, en 2021, y le llevó dos horas y una llamada al técnico del distribuidor, y el sistema lo sabe porque la intervención está en el historial de la máquina, que es el único tipo de memoria que hace posible una predicción.

Luego hace las cuatro cosas que una persona habría hecho, en el orden en que una persona las habría hecho, en unos nueve minutos.

Replanifica la semana. La fresadora vuelve mañana al mediodía, si el mensajero es puntual, y lo primero que corta es 2407, porque 2407 es el único trabajo cuya fecha tiene a un tercero detrás: la cocina debe estar en la villa el viernes, el arquitecto tiene un alicatador reservado para el lunes, y una cocina que llega el lunes cuesta el día de un alicatador y la confianza de un cliente. El mostrador de recepción se mueve del jueves por la mañana al jueves por la tarde, que está dentro de su fecha prometida. Las encimeras van a la sierra, que puede cortarlas el viernes por la mañana mientras la fresadora hace los frentes. La pared de estanterías se mueve a la semana siguiente, que está dentro de su fecha prometida. La puerta se mueve al jueves por la noche, que no está dentro de su fecha prometida, y esa es una decisión que el sistema no está autorizado a tomar, así que la marca.

Ordena la pieza, y reserva el mensajero, y pone ambos en la cuenta con el distribuidor que Marta ha usado durante seis años, dentro del límite que ella fijó: 2.500 euros sin una llamada. La unidad cuesta 2.380 euros.

Escribe los dos mensajes. El primero es para Ornella Ferri, la arquitecta que encargó la cocina de Cantù, y dice lo que ha pasado, lo que le cuesta (nada), cuál es la nueva secuencia y a qué hora del viernes estará la cocina en la villa. El segundo es para el estudio dental de Seregno, cuyo mostrador se mueve cuatro horas, y dice lo mismo en una forma más corta. Marta lee ambos en su teléfono, cambia una palabra en el primero —no le gusta la frase *nos disculpamos por las molestias*, y lo ha dicho antes— y los envía. Luego llama ella misma a Ferri, porque una cocina que se ha movido un día es una conversación, y la conversación es suya.

Y cotiza tres trabajos. Hay tres consultas en la bandeja de entrada de la noche anterior: un mostrador de recepción para un estudio de fisioterapia, un juego de estantes para una librería en Lecco y una mesa para una sala de reuniones. El sistema ha cotizado los tres con la tabla de tarifas y ha redactado tres presupuestos, y están en la carpeta de borradores esperando por ella.

Los lee de pie, en el pasillo, con el pulgar, y envía dos y retiene uno, porque el tercero es una mesa con un tablero de 3,4 metros de roble macizo y no le cree al dibujo: un tablero tan largo de roble macizo se abombará, y quiere hablar con el arquitecto antes de ponerle un precio. Ese juicio no está en la tabla de tarifas y nunca estará, y el sistema no pretende lo contrario. Pone el presupuesto en una carpeta llamada *retenido, necesita una llamada* y pone una nota en su pantalla para el lunes.

A las 12:40 está de vuelta en el stand, y el comprador de Bolzano regresa con un colega, y hablan sobre cuarenta habitaciones durante una hora.

El registro del sistema de la mañana es lo suficientemente corto para leerlo en el pasillo.

```
11:20:44  router: falla de unidad del eje Z; trabajo 2407 retenido al 62 por ciento
11:21:10  semana replanificada: 2408 y 2409 a la sierra; 2410 a la semana 32
11:26:30  pieza: unidad en Bolonia, 2.380 EUR, mensajero 10:00 jueves
11:31:02  acción: 2407 primero en la fresadora al reiniciar; espacio de acabado viernes 07:00
11:33:40  2411 puerta: fecha en riesgo por 1 día; marcada, no decidida
11:38:20  presupuestos: 3 consultas cotizadas, 2 enviados, 1 retenido para una llamada
12:04:10  llamadas: Ferri por la propietaria, viernes 15:00 acordado; mensaje a Seregno enviado
```

Siete líneas, y dos de ellas son las que importan. La quinta es una decisión que el sistema se negó a tomar, porque una promesa a un cliente no está dentro de su alcance, y la negativa es lo que hace que el resto del registro sea confiable. La séptima registra quién hizo la llamada, porque la voz en el teléfono tiene que ser la de la propietaria, y un sistema que olvida eso es un sistema que un día dirá algo incorrecto en su nombre.

## Lo que el registro habría hecho

Un MES tradicional no habría hecho nada, porque una microfábrica no compra uno.

Eso no es una broma a expensas del software. Es un hecho económico, y es la razón por la que este capítulo está en el libro. El MES fue diseñado para una planta con un gerente de producción, un gerente de calidad, un planificador de mantenimiento y un departamento de TI, y su precio refleja el costo de atenderlos. Una empresa con seis personas no puede comprar un sistema cuya implementación cuesta más que su máquina, y por lo tanto no compra uno, y por lo tanto todo el aparato de la Industria 4.0 —el historiador, el panel de OEE, la trazabilidad, el motor de programación— ha sido, para la mayoría de las empresas manufactureras en Europa, algo que le sucede a otras personas.

Lo que tiene la microfábrica en cambio es el teléfono de la propietaria y una agenda de papel. El modo de falla de ese arreglo es bien conocido y no es estupidez. Es que la propietaria es el único lugar donde la información se encuentra: el libro de pedidos, la máquina, el proveedor, el cliente, el mensajero. Cuando la propietaria está en una feria, la información deja de encontrarse. La máquina se rompe el miércoles y la decisión espera hasta el miércoles por la noche, y la decisión que espera es siempre la misma decisión: qué cliente decepcionar.

Así que la secuencia sin un sistema es esta. Ivo llama. Marta dice que va, o dice que llamará al distribuidor, y de cualquier manera las siguientes dos horas se pasan en el teléfono en lugar de en el stand. El distribuidor está cerrado para almorzar, o tiene la pieza pero no el mensajero, o tiene el mensajero pero no la pieza hasta el lunes. La cocina se retrasa, porque nadie replanificó la semana y la fresadora cortará en el orden que dice la agenda de papel, y la agenda de papel dice el mostrador primero porque el mostrador se reservó primero. El arquitecto es informado el jueves de que el viernes no es posible, y el arquitecto tiene un alicatador, y el alicatador tiene otro trabajo el lunes, y la cocina llega el martes.

El costo de eso no son los 2.380 euros de la unidad. Es un día de la feria, dos contactos que no se siguieron, una cocina entregada tres días tarde, y una frase en la próxima conversación del arquitecto con un cliente: *son buenos, pero hay que perseguirlos*.

Y hay un segundo costo que es más difícil de ver, que es que la propietaria nunca tiene una tarde. Los cuarenta minutos por presupuesto, cuatro veces por semana, son ciento cuarenta minutos a semana del único tiempo que tiene, y es el tiempo en el que de otro modo habría pensado en el negocio en lugar de trabajar en él. Eso es lo que un sistema le compra a una empresa de este tamaño: no la automatización de una decisión, sino el regreso de las horas en las que se toman decisiones.

## La aritmética de un miércoles

Los números en una empresa de este tamaño son pequeños, y son los únicos números que la propietaria realmente usa.

1,8 millones de euros de facturación en unos 250 días laborables son 7.200 euros al día, y en un taller donde el material es un tercio del precio, el alquiler se paga ya sea que la fresadora funcione o no, y las seis personas están en nómina ya sea que la máquina esté cortando o no, la mayor parte de ese día es contribución. Un día de inactividad por lo tanto no es una pérdida de ganancias; es una pérdida del día, que es peor, porque los costos fijos siguen funcionando mientras la producción no.

La feria cuesta 4.000 euros y es el marketing más barato que hace la empresa, porque los contactos que produce en cinco días son el trabajo para el invierno. Por eso la decisión a las 11:20 importa: irse de la feria para pararse en un taller mirando un eje muerto cuesta 4.000 euros más los contactos, y no arregla la máquina, porque la pieza está en Bolonia de cualquier manera.

La intervención cuesta 2.380 euros por la unidad y unos 300 euros por el mensajero y la gestión de la cuenta, y ocurre en una ventana que ya iba a ser un cambio. El replanificado no cuesta nada excepto el pensamiento, porque el pensamiento es lo que el sistema hizo mientras Marta se despedía del comprador.

Y la relación que se protegió vale unos 90.000 euros en tres años, que es lo que el trabajo de la arquitecta ha valido para Legno Vivo desde 2021: dos cocinas, una biblioteca, un mostrador de recepción, y las referencias que vinieron con ellos. Noventa mil euros en tres años son treinta mil al año, que son cuatro días de la producción del taller, que es menos de una semana. Esa es la aritmética que los propietarios llevan en sus cabezas y nunca escriben: un cliente no vale un trabajo, un cliente vale unos pocos días al año mientras se quede, y el costo de decepcionar a uno se mide en años, no en entregas.

La suscripción del sistema cuesta 4.800 euros al año. Los tres presupuestos que cotizó el miércoles, si dos de ellos se concretan, valen unos 19.000 euros. Ese no es el argumento para la suscripción, porque una suscripción no se paga con una buena semana. El argumento es que el miércoles sucedió en absoluto, y que la propietaria se enteró en un pasillo de la feria y no tuvo que irse.

## La fresadora y el distrito

La máquina en el centro de este capítulo es la razón por la que la pequeña fábrica en esta parte de Italia sigue viva, y su historia es corta.

Brianza, la franja de país al norte de Milán, ha fabricado muebles desde el siglo XVIII, y para mediados del siglo XX se había convertido en la concentración más densa de ebanistas, fabricantes de sillas y tapiceros en Europa. Las empresas eran pequeñas y numerosas, y trabajaban entre sí: un taller con un buen torno fabricaba patas para cuatro vecinos, un taller con una cabina de pulverización lacaba para seis. El distrito no era un plan. Era un conjunto de hábitos, y los hábitos eran la infraestructura.

El Salone del Mobile comenzó en 1961, en Milán, e hizo algo con ese distrito que ninguna política industrial había logrado: puso el pequeño taller frente al mundo una vez al año, e hizo que los compradores del mundo pasaran frente al stand del pequeño taller. Una empresa con seis personas y una buena idea podía ser vista por un comprador de Chicago, y una empresa con seiscientas personas podía ser avergonzada por ello.

La máquina que hizo eso sostenible fue la fresadora CNC. El control numérico llegó en los años 50, en plantas de aeronaves, con cinta perforada y un presupuesto que ningún ebanista podía imaginar. Llegó a la carpintería en los años 70 y al pequeño taller en los años 90, y cuando lo hizo, cambió la economía del lote. Una puerta con forma, un mostrador de recepción curvo, un panel con cien alojamientos para bisagras: esto había sido trabajo de un hombre calificado con una plantilla y un día, y se convirtió en trabajo de una máquina con un archivo y una hora. Lo que la máquina no podía hacer era decidir qué cortar, en qué orden, para qué cliente, a qué precio. Esa parte se quedó con la persona, y la persona se quedó con la empresa, y por eso la empresa se quedó pequeña.

La microfábrica, por lo tanto, no es nostalgia. Es una forma de producción con una base técnica específica: máquinas flexibles baratas más juicio calificado caro, organizado alrededor de una persona que puede tener todo en su cabeza. Lo que este libro ha estado argumentando, capítulo por capítulo, es que ahora se le puede dar a la persona un sistema que sostenga las partes que no puede, y que el sistema no tiene que ser un MES con mayúscula y un año de consultores. Puede ser una suscripción y una tabla de tarifas y una fresadora que reporta su propio código de falla.

A las cuatro de la tarde del viernes, la cocina está en el camión, y Ornella Ferri está en la villa con el alicatador, y el alicatador empieza el lunes. Marta sigue en la feria, en el día cinco, y el comprador de Bolzano ha enviado una orden de compra para las primeras cuatro habitaciones.

Una microfábrica apuesta por la flexibilidad, y gana la apuesta por poder cambiar la semana un miércoles por la mañana sin cerrar el taller. Un fabricante por contrato no puede hacer esa apuesta. Apuesta por el rendimiento, por una sola línea funcionando a un solo número, y una décima de porcentaje es un salario.
