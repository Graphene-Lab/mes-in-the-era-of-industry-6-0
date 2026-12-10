# Capítulo 18 --- La Configuración que se Envía Sola

La línea en Elmec ya está funcionando a las 6:55 de un miércoles por la mañana, y las primeras cuatro unidades en ella no son el mismo producto.

Se ven iguales desde la puerta. Un controlador de potencia es una caja gris del tamaño de una caja de zapatos con un bloque de terminales en un extremo y un ventilador en el otro, y a seis metros nadie podría distinguir uno de otro. De cerca son cuatro cosas diferentes. La unidad uno tiene un módulo de 48 voltios y un conector codificado para el arnés de un cliente alemán. La unidad dos es la misma tarjeta con un módulo de 24 voltios y una codificación diferente, para un constructor de máquinas en Vicenza. La unidad tres tiene el recinto encapsulado para una aplicación ferroviaria, por lo que tarda más en construirse y por lo que no se puede abrir. La unidad cuatro es una variante que se introdujo en marzo y se retirará en septiembre, porque el producto del cliente en el que se instala tiene un ciclo de vida de dieciocho meses y esta es la segunda mitad del mismo.

Nadia Corrà dirige las operaciones en Elmec, y a esta hora está de pie en el extremo de kitting con una impresión de la secuencia del día y una taza de café que no terminará. La secuencia es el documento más importante de la línea, más importante que cualquier instrucción de trabajo, porque la línea es de modelo mixto y el orden de las unidades determina si fluye o tropieza. La unidad ferroviaria tarda cuarenta segundos más que la alemana. También necesita un dispositivo de prueba diferente, y el cambio de dispositivo tarda noventa segundos. Si tres unidades ferroviarias llegan seguidas, la línea se queda sin material en la estación de prueba y el búfer se llena al frente. Si están espaciadas, los noventa segundos son absorbidos por las unidades circundantes y nadie lo nota.

La secuencia de la semana es de 312 unidades, cuatro variantes, tres clientes; el rebanado de hoy es de 104, y fue construido por el agente a las 5:40 a partir del libro de pedidos y el stock de componentes. Corrà lo verifica contra el plan de dispositivos en la pared, lo encuentra correcto, y firma la parte superior de la impresión con un bolígrafo, que es un ritual que mantiene porque el supervisor de línea quiere ver una firma en papel aunque la secuencia esté en la pantalla.

A las 14:12, la unidad SN-8842 falla la prueba final, y Elisa Marchetti, que ha estado operando la estación de prueba durante cuatro años, tarda unos nueve segundos en ver por qué.

## Un Producto, Cuatro Productos

El ensamblaje por pedido es la forma de producción que la industria electrónica inventó y luego exportó a todo lo demás, y su lógica vale la pena enunciarla claramente porque es la lógica de la mayoría de los bienes en una casa moderna.

La empresa no construye según un pronóstico de productos terminados, porque un controlador terminado para un cliente alemán no vale nada para un cliente ferroviario. Construye módulos para stock, y ensambla la unidad terminada cuando llega el pedido, a partir de una configuración que el cliente eligió. La configuración es una lista corta: voltaje, codificación del conector, recinto, recubrimiento, versión de firmware, etiqueta. Cuatro variantes en el libro actual, y el número podría ser cuarenta si el departamento de ventas tuviera su manera, y la razón por la que es cuatro es que cada variante cuesta algo en configuración, en dispositivos de prueba, en capacitación, y en el riesgo de que una unidad reciba la incorrecta.

La configuración vive en el ERP, como un conjunto de opciones adjuntas a una línea de pedido. La línea no lee el ERP. La línea lee una instrucción de trabajo, y la instrucción de trabajo tiene que ser la configuración traducida en lo que una persona hace con sus manos: este conector, este torque, este firmware, esta prueba, esta etiqueta. La traducción es donde las plantas de configuración por pedido viven o mueren. Si la instrucción dice codificación A y el contenedor contiene codificación B, la unidad se construirá correctamente según la especificación equivocada, y pasará todas las pruebas que no verifiquen la codificación, y fallará en el arnés del cliente, seis semanas después, de una manera que cuesta un retiro del mercado.

![Diagrama](../../assets/diagrams/d18-variant-config.ES.svg)

Lo segundo que hace diferente esta forma de producción es la genealogía. En una vidriería, la trazabilidad a nivel de lote es suficiente. En un controlador, el auditor del cliente preguntará qué módulo de potencia entró en el número de serie 8842, y la respuesta tiene que ser un número de serie, no un lote, porque los módulos están serializados por el proveedor y el retiro del mercado del proveedor, cuando llega, se especifica en números de serie. Así que cada unidad lleva un registro: el número de serie de la tarjeta, el número de serie del módulo, el lote del conector, la versión de firmware, los resultados de la prueba, el operador, la fecha. Ese registro es la memoria del producto, y es lo único que se interpone entre un componente defectuoso y un retiro de todo.

Lo tercero es el cambio. El producto vive dieciocho meses. En ese tiempo la tarjeta pasa por tres revisiones, el firmware por cinco, el conector por dos, y el cliente cambia una etiqueta dos veces. Cada cambio es un ECN, y cada ECN tiene una efectividad: desde este número de serie en adelante, o desde esta fecha, o cuando se agote el stock antiguo. La línea tiene que construir la versión antigua y la nueva en el mismo turno, a veces en la misma hora, y la instrucción en la pantalla tiene que ser correcta para la unidad frente al operador, no para la unidad que estaba allí hace diez minutos.

La regla de calidad es parte de la configuración, que es la parte que los dibujos nunca muestran. La variante alemana se prueba a 1,500 voltios e inspecciona la codificación del conector. La variante ferroviaria recibe la misma prueba más un barrido de vibración y una verificación por rayos X para detectar vacíos en el encapsulado, en tres puntos por unidad. La variante de Vicenza omite la vibración y añade una prueba de encendido de cuatro horas, porque la máquina en la que se instala funciona caliente. Una unidad probada con la regla equivocada no es una unidad con un defecto. Es una unidad con una prueba faltante, y la prueba faltante es lo que un auditor encuentra seis meses después, en un registro que dice que la prueba se hizo, porque la prueba que se hizo fue la equivocada.

Y lo cuarto es el equilibrio. Una línea de modelo mixto está equilibrada a través de la secuencia, no dentro de la unidad. Ciento cuatro unidades en un turno de siete horas y media es una cada cuatro minutos y veinte segundos, y ese es el takt. Pero las variantes no cuestan el mismo número de segundos: la unidad ferroviaria tarda cuarenta segundos más que la alemana, y su cambio de dispositivo tarda noventa segundos más. Ponga tres unidades ferroviarias seguidas y la línea consume el margen de las unidades circundantes; distríbuyalas y el promedio se mantiene. Este es un problema de programación, no un problema de estudio de tiempos y movimientos, y es la razón por la que la impresión de la secuencia en Elmec tiene una firma.

## La Codificación Equivocada

La unidad SN-8842 es una variante ferroviaria, y el arnés no se encaja. Marchetti lo empuja una vez, mira el conector, y mira de nuevo, porque el conector tiene la forma equivocada. No roto: equivocado. La codificación en la carcasa es un par de crestas moldeadas que solo dejan entrar el conector correcto, y las crestas en esta unidad están en la posición que pertenece a la variante alemana.

Ella retira la unidad del dispositivo y la lleva al extremo de kitting, donde el carrete de conectores sigue en el estante con su etiqueta hacia afuera. La etiqueta dice CN-5518, codificación B, 312 piezas, recibido esta mañana a las 06:40. La instrucción de trabajo para la variante ferroviaria dice codificación A. El contenedor en el estante está en la posición donde vive la codificación A, y ha estado allí desde las 06:40, y ha estado alimentando la línea desde las 07:10.

Corrà está en la estación de prueba en noventa segundos, porque Marchetti la llamó por la línea interna y dijo cuatro palabras: "Codificación equivocada. Carrete completo."

"Detenga la línea," dice Corrà.

El supervisor de línea detiene la línea. La transportadora sigue funcionando unos segundos sin nada encima y luego se detiene, y el sonido de una línea detenida en una planta de electrónica es el sonido de una docena de personas respirando y un ventilador.

"¿Dónde están los envíos?"

"Dos en el muelle," dice el supervisor. "Vicenza y el alemán. El ferroviario va el viernes."

"Nadie los toca."

A las 14:13 el agente ya está trabajando, y lo que hace en los siguientes veinticinco minutos es la razón por la que existe este capítulo.

Lo primero es el rastreo. El carrete CN-5518 llegó a las 06:40 y fue kiteado a las 06:55, y cada unidad que ha usado un conector de él, o está kiteada para usar uno, está vinculada al lote por un registro de genealogía que se escribe en el momento del ensamblaje y no en el momento del envío. El agente recorre el vínculo en ambas direcciones: del lote a las unidades, de las unidades a los pedidos, de los pedidos a los clientes, y de las unidades a los dos pallets en el muelle. Tarda once minutos, y produce una lista de 312 unidades: 210 que aún no han llegado a la estación de ensamblaje y pueden ser re-kiteadas desde el stock, 40 que están construidas y pueden ser retrabajadas, y 62 que están encapsuladas en el recinto ferroviario y no pueden abrirse sin destruirlas.

Lo segundo es la detención. A las 14:14 los dos envíos en el muelle son retenidos, y el sistema de envío se niega a imprimir las notas de entrega, y un mensaje va al teléfono del gerente del almacén, porque una retención que existe solo en una base de datos es una retención que un conductor de montacargas puede deshacer siendo servicial.

Renzo, quien dirige el almacén, está en la puerta del muelle a las 14:16 con las notas de entrega en la mano y una expresión que Corrà ha visto antes, que es la expresión de un hombre cuyo camión está reservado para las cuatro y a quien le han dicho que el camión no va.

"Dos horas," dice. "Puedo retenerlos dos horas."

"Puede retenerlos hasta que calidad los libere."

"¿Y si calidad está al almuerzo?"

"Entonces esperan a que calidad termine el almuerzo."

Lo tercero es la sustitución. Hay stock del conector correcto, lote CN-5502, suficiente para 210 unidades, y el agente re-kitea la línea desde él y re-secuencia el día para que las unidades ya construidas regresen primero por la estación de prueba, porque la prueba es lo que demuestra la sustitución, y la fecha del cliente depende de la prueba, no del ensamblaje.

Lo cuarto es el teléfono. Tres clientes son llamados entre las 14:26 y las 14:31, y a ninguno se le cuenta una historia. Al cliente alemán se le dice que dos pallets están retenidos, que las unidades serán re-probadas y enviadas el viernes en lugar del jueves, y que la falla es un conector que no se acopla con su arnés, que es la falla que habrían encontrado en su inspección de entrada. Al cliente en Vicenza se le dice lo mismo, con una fecha. Al cliente ferroviario se le dice que 62 unidades son chatarra y serán reconstruidas, y que la fecha se mueve cuatro días, y que la reconstrucción ya está en la línea.

Lo quinto es el documento. A las 14:38 la instrucción de trabajo para la variante ferroviaria pasa a la revisión D, con la codificación señalada en un cuadro en lugar de una línea de texto, y la recepción de conectores gana un paso: codificación verificada contra la instrucción de trabajo en la entrada de mercancías, mediante fotografía, antes de que el carrete vaya al estante. Ese paso es el que habría evitado toda la tarde, y es la única parte de la respuesta que aún importará dentro de un año.

## Lo que el Rastreo Habría Tomado

Un MES tradicional habría detectado el defecto, y lo habría detectado en el lugar correcto.

A las 14:12 la unidad fallida habría sido registrada contra la estación de prueba, con un código de defecto, y la unidad habría ido a un área de cuarentena con una etiqueta roja. El MES habría sabido que SN-8842 falló, y habría sabido la prueba que falló, y habría producido un registro de no conformidad con el número de serie y el código. Ese es el comportamiento correcto, y es el comportamiento por el que la planta pagó.

Lo que no habría sabido es el alcance. La pregunta a las 14:13 no es *qué le pasa a esta unidad*; es *qué otras unidades tienen el mismo conector*, y esa pregunta requiere un vínculo de un lote de componentes a un número de serie, y el vínculo tiene que existir para cada unidad, y tiene que ser consultable en la dirección del lote. En una planta donde la genealogía vive en el MES para la tarjeta y en una hoja de cálculo para el conector y en otra hoja de cálculo para el recinto, la pregunta es respondida por tres personas abriendo tres archivos y emparejándolos a mano, y la respuesta llega en tres días, y para entonces los pallets ya se han enviado.

Así que la secuencia tradicional es esta. La línea se detiene, el supervisor llama al almacén, el almacén dice que los pallets salieron a las 14:05, el gerente de calidad abre el procedimiento de retiro, y la empresa pasa los siguientes tres días reconstruyendo cuáles de las 312 unidades tienen el conector equivocado, mientras los clientes los instalan. El retiro cuesta €28,000 en fletes y notas de crédito, y cuesta algo que no aparece en las cuentas, que es la frase en la tarjeta de puntuación del proveedor del cliente que dice *contención: tres días*.

Aquí está el registro.

```
14:12:07  SN-8842 falla prueba final: conector no se encaja, codificación B, WI dice A
14:13:20  lote CN-5518, 312 piezas, recibido 06:40; posición de contenedor A, etiqueta B
14:14:30  acción: ambos envíos retenidos; notas de entrega bloqueadas en impresión
14:24:10  genealogía cerrada: 312 unidades; 210 a re-kitear, 40 retrabajo, 62 chatarra
14:25:02  acción: línea re-kiteada desde CN-5502; retrabajo y reconstrucción secuenciados
14:26:40  llamadas: tres clientes, de 2 a 4 min cada uno; fechas reafirmadas por escrito
14:38:15  WI-214 rev D emitida; QR-88 rev C añade verificación de codificación en entrada de mercancías
```

Siete líneas, y la tercera es la que ahorró los €28,000. El resto es lo que hace una buena planta; la retención es lo que hace un buen sistema, porque la retención es la decisión que debe tomarse en los cuatro minutos entre el descubrimiento y el camión.

La objeción es la que viene del almacén, y es práctica. Un sistema que puede bloquear una nota de entrega es un sistema que puede detener los ingresos de la empresa, y el gerente del almacén lleva veinte años en este negocio y ha visto lo que pasa cuando una retención de software está equivocada: un camión se queda en la puerta, la línea del cliente se detiene, y nadie puede encontrar a la persona que puede liberar la retención.

La respuesta es que la retención no es del agente para liberar, y no es del gerente del almacén para anular. Pertenece al gerente de calidad, cuyo nombre está en la liberación, y la liberación es una firma, y la firma tarda noventa segundos porque el gerente de calidad está en el edificio y tiene un teléfono. La retención es barata porque es reversible en noventa segundos, y el retiro es caro porque no es reversible en absoluto. Esa asimetría es la misma que en la planta por lotes, en una moneda diferente: un pallet retenido cuesta un día, y un defecto enviado cuesta un cliente.

## La Aritmética de 312

La aritmética de la tarde es pequeña, que es exactamente por qué vale la pena hacerla, porque los números pequeños son los que una planta puede permitirse hacer bien.

La exposición es de 312 unidades a €210 cada una, que son €65,520 de producto que podría tener que ser reemplazado. Ese es el número que habría estado en riesgo si el rastreo hubiera tomado tres días, y el número no es la pérdida; es el tamaño de la pregunta.

La pérdida, en el evento, es el retrabajo y la chatarra. Cuarenta unidades son retrabajadas a unos €55 cada una, que son €2,200, y 62 unidades son desechadas al costo de material de unos €90 cada una, que son €5,580, excepto que el número del agente para la chatarra es €3,100, porque la mayoría de las 62 se recuperan: el módulo, el disipador y el recinto se desmontan y vuelven al stock, y solo la tarjeta y el conector se pierden. Así que la tarde le cuesta a la planta unos €5,300 en retrabajo y chatarra, más las horas extra del viernes para reconstruir las 62, que está dentro del presupuesto de la semana porque la línea iba a funcionar el viernes de todas formas.

El contrafactual es el retiro del mercado. Un retiro de las unidades enviadas cuesta €28,000 en fletes y notas de crédito, y esa es la versión optimista, porque asume que los clientes aún no han instalado las unidades. Si lo han hecho, el número incluye un técnico, una parada de producción en la planta del cliente, y el tipo de conversación que cambia una relación de proveedores.

Once minutos de rastreo contra tres días. Cinco mil euros contra veintiocho. Esa es la aritmética, y no es la aritmética de una decisión heroica. Es la aritmética de una consulta que pudo ser respondida porque los datos se habían mantenido en la forma correcta.

## Una Máquina con Opciones

La idea de que una fábrica puede ensamblar un producto según la configuración del cliente, a partir de módulos estándar, a un precio y una velocidad que un producto a medida nunca podría igualar, suele fecharse a un martes de agosto de 1981.

El 12 de agosto de 1981, IBM anunció la Personal Computer, el modelo 5150. No fue la primera computadora personal ni fue la mejor, pero fue la primera que una gran empresa respaldó, y fue construida de una manera que cambió la manufactura. La máquina era una caja estándar con un conjunto de ranuras, y el cliente elegía la memoria, las unidades de disco, la pantalla y las tarjetas de adaptador, y la fábrica ensamblaba la combinación elegida a partir de módulos que se fabricaban en volumen. Las opciones eran pocas según los estándares modernos, y la idea era enorme: el producto era una plataforma, y la configuración era el pedido.

Tres años después, en 1984, un estudiante en Texas inició una empresa que vendía computadoras ensambladas después de que llegaba el pedido, y el modelo se extendió hasta convertirse en la forma predeterminada de comprar una máquina. La idea de Dell no fue la computadora. Fue la secuencia: mantener los módulos, tomar el pedido, construir la unidad, enviarla, y dejar que la configuración del cliente sea el único inventario que llevas. Es la misma idea que la de Elmec, y tiene la misma debilidad, que es que una planta que construye después del pedido no tiene un búfer de productos terminados detrás del cual esconderse cuando un componente está equivocado. El búfer es la información.

El controlador de Elmec es una 5150 en una caja gris. Los módulos son estándar, la configuración es el pedido, y la planta no tiene un almacén de unidades terminadas al cual recurrir, porque una unidad terminada para el cliente alemán es una unidad muerta para el cliente ferroviario. Lo que tiene en su lugar es una genealogía, una instrucción de trabajo que cambia con el número de serie, y una regla de calidad que es diferente para cada variante, porque la prueba de la variante ferroviaria incluye un paso de vibración que la alemana no necesita.

A las 16:40 la línea está funcionando de nuevo, y la secuencia se ha reconstruido alrededor de las 210 unidades re-kiteadas y las 40 que regresaron por la estación de prueba. Corrà firma una segunda impresión, y Marchetti pasa la primera unidad ferroviaria por el dispositivo, y el arnés se encaja con un clic que todos en la sala escuchan. Los dos pallets en el muelle siguen ahí, y estarán ahí hasta el viernes, y el cliente alemán tiene la fecha por escrito.

La electrónica se puede retrabajar. Un conector se desmonta de una tarjeta, una tarjeta va a un contenedor, una unidad se reconstruye el viernes, y la pérdida es un número en un informe y una lección en una instrucción de trabajo.

Una botella de agua no se puede retrabajar. Si algo está mal dentro de una botella sellada en un pallet en un supermercado en Trentino, no hay retrabajo, ni sustitución, ni viernes. Hay un retiro del mercado, y un equipo de cámaras, y un teléfono que no deja de sonar.
