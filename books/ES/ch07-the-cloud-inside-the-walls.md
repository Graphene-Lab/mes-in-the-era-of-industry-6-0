# Capítulo 7 --- La nube dentro de las paredes

Paolo Valli me lleva por una escalera de servicio detrás del almacén de herramientas en Officine Valli, en Brescia, a las 11:20 de un martes de febrero, y abre una puerta de acero con una llave que guarda en un gancho en su oficina. La escalera es estrecha y la pintura del pasamanos se ha desgastado hasta el metal en el centro, donde cuarenta años de manos lo han sostenido. Al final hay un rellano, un extintor y un olor que reconozco inmediatamente: hormigón frío, polvo y el fino ozono de una sala de baterías.

La habitación tiene unos nueve metros cuadrados. Cuatro racks están contra el fondo, y los ventiladores hacen un sonido como una ducha lejana. Junto a los racks hay un sistema de alimentación ininterrumpida del tamaño de un armario, con una pequeña pantalla verde que informa de la carga en una tipografía que nadie ha actualizado desde los noventa. Sobre la puerta, un cilindro rojo del largo de mi brazo está atornillado a la pared, y su manómetro está en verde. La temperatura es de veintiún grados, y es la única habitación del edificio donde la temperatura nunca cambia.

En la puerta, a la altura de los ojos, hay una tarjeta laminada. Tiene dos nombres y dos números de teléfono, impresos en una tipografía grande y tranquila, del tipo que una persona elige cuando espera que el lector tenga prisa. He visto esta tarjeta antes, en la puerta de un armario al final de un pasillo en una vidriería en la provincia de Bérgamo, y he llegado a pensar en ella como el documento más honesto de la manufactura italiana. Dice, en ocho palabras, que la memoria de la empresa depende de dos personas que podrían estar de vacaciones.

Paolo está en la entrada con las manos en los bolsillos y me deja mirar. El primer rack contiene el ERP, el segundo contiene el servidor de archivos donde viven los dibujos, el tercero contiene una caja de almacenamiento conectado a la red con ocho años de datos de máquinas, y el cuarto contiene las copias de seguridad, que también se copian en un disco que él se lleva a casa los viernes. Sobre el tercer rack hay una pequeña caja gris con una luz verde, y cuando le pregunto qué hace, dice: "La asistencia remota. El contrato de mantenimiento." Lo dice en el tono de un hombre describiendo el medidor de gas.

"¿Con qué frecuencia baja aquí?", pregunto.

Él lo piensa. "Dos veces al año. Cuando el contable necesita la copia de seguridad, y cuando algo se rompe."

La habitación es los metros cuadrados más valiosos de la empresa. Las máquinas de arriba valen más, de la manera en que una casa vale más que la escritura de la misma, pero la escritura es lo que hace que la casa sea tuya. Todo lo que Officine Valli sabe --- qué herramienta cortó qué trabajo, qué cliente paga tarde, qué revisión de qué dibujo fue a qué máquina, cómo se ven las últimas cinco años de horas de husillo --- está en estos cuatro racks, detrás de una puerta cerrada con una llave que cuelga de un gancho en una oficina donde también van los limpiadores.

Ese es el primer hecho de este capítulo, y no es un hecho sobre tecnología. El conocimiento de una fábrica vive en una habitación que nadie visita, y la razón por la que nadie visita es que la habitación funciona. Una habitación que funciona es una habitación que desaparece.

## La habitación que nadie visita

Hay una economía en este abandono, y vale la pena decirlo claramente, porque explica por qué los próximos veinte años de software de fabricación se pelearán por un sótano.

Una empresa como Officine Valli gastará dos millones de euros en un centro de mecanizado sin una reunión, porque un centro de mecanizado hace viruta y la viruta es ingreso. Gastará treinta mil euros en la habitación del sótano después de tres reuniones, porque la habitación no hace nada. La habitación es un centro de costos en las cuentas y una condición de existencia en la realidad, y las cuentas nunca han tenido una línea para condiciones de existencia. Así que la habitación recibe los racks más baratos, el segundo mejor switch, y un SAI que fue dimensionado para una carga más pequeña en 2014 y ha estado pitando una vez al mes desde entonces.

El abandono es racional, y también es la razón por la que la habitación está a punto de convertirse en el espacio más disputado de la planta. Hace diez años la habitación estaba cerrada. Tenía una puerta, la llave estaba en el gancho, y la única forma en que los datos salían era en un disco que Paolo llevaba al contable. Luego, una fibra a la vez, la habitación adquirió una segunda puerta. La caja de asistencia remota. La copia de seguridad a un servicio en la nube que el anterior consultor de TI configuró y no documentó. El panel que instaló un proveedor, que lee del historiador y escribe a un servidor en Fráncfort. La cuenta de correo electrónico que reenvía informes de producción a los teléfonos de tres personas.

Cada una de esas puertas se abrió por una buena razón, por una persona que resolvía un problema esa tarde. Nadie dibujó el edificio con todas las puertas. No hay dibujo. Esa es la condición de la fábrica privada en 2026: una habitación llena de todo lo que sabe, con una cantidad de salidas que nadie ha contado, y una tarjeta laminada que te dice a quién llamar cuando una de ellas resulta ser un error.

La pregunta que este capítulo hace no es si la fábrica debería tener una nube. Es dónde debería estar la nube, y quién tiene la llave.

## Lo que vale la receta

En junio de 2013 estaba en un hotel en Bolonia, en un trabajo que no tenía nada que ver con nada de esto, y leí los periódicos como se leen en un hotel: tarde, en el bar, con el sonido apagado de un televisor montado demasiado alto. La historia de esa semana fueron las revelaciones de un excontratista de la Agencia Nacional de Seguridad de Estados Unidos, y los programas tenían nombres que sonaban a muebles: PRISM, que había estado funcionando desde 2007, y la Sección 702 de la Ley de Vigilancia de Inteligencia Extranjera, que había sido ley desde 2008. The Guardian y The Washington Post publicaron los documentos. Al año siguiente, los dos periódicos compartieron un Premio Pulitzer por el trabajo.

Recuerdo el argumento que siguió, y recuerdo pensando que se estaba llevando a cabo en la moneda equivocada. El argumento era sobre correo electrónico, sobre metadatos, sobre quién llamó a quién. El correo electrónico es lo menos valioso que posee una fábrica. Una filtración de correo electrónico es vergonzosa por una semana. Contiene una negociación, una queja, un chiste sobre un cliente, y nada de eso es la empresa.

La empresa está en la otra habitación. Es la receta: la curva de temperatura para el lehr de recocido, la proporción de cullet que mantiene estable el horno, la presión a la que se forma la rosca de una tapa sin rebaba, la secuencia de adiciones en un reactor que nadie fuera de la planta ha escrito nunca en ese orden. Es la lista de clientes con los precios y el comportamiento de pago adjuntos. Es el registro de lotes, que en una planta farmacéutica es un documento legal y en una planta de alimentos es la diferencia entre un retiro y una mala tarde. Es la curva de rendimiento en una línea de módulos de potencia en Catania, que representa once años de experimentos y vale más, por megabyte, que cualquier otra cosa que la empresa posea.

Una receta es diferente de un secreto en un aspecto importante. Un secreto puede guardarse en una sola cabeza. Una receta tiene que escribirse para usarse, y tiene que escribirse en un lugar donde cuatrocientas personas puedan acceder a él, y el lugar donde cuatrocientas personas pueden acceder es una base de datos, y la base de datos está en una habitación con una puerta.

Por eso la cuestión de la nube no es una cuestión sobre computadoras. Es la cuestión de quién puede leer la receta, y la respuesta tiene que estar disponible sin un abogado. Eso es lo que significa soberanía en una fábrica, y no tiene nada que ver con banderas. Significa que cuando un cliente pregunta dónde están los datos, y un regulador pregunta quién tiene acceso, y un auditor pregunta qué pasó con el registro entre marzo y junio, alguien en el edificio puede responder en una frase. Si la respuesta requiere una llamada al departamento legal de un proveedor, la empresa ya ha perdido algo que no puede recuperar.

## Tres ataques y lo que enseñaron

La segunda razón por la que la habitación importa es que las puertas que se abrieron por conveniencia son también las puertas que se abren desde afuera.

Una vez estuve en un ejercicio de mesa en una planta del Véneto, en una sala de reuniones con un proyector y un plato de galletas, donde un consultor le preguntó a la sala una pregunta sencilla: internet se ha ido por una semana, ¿qué se detiene? El gerente de la planta dijo que la línea funciona. El gerente de mantenimiento dijo que la línea funciona durante cuatro días si las piezas de repuesto están en el armario. El gerente de logística no dijo nada por un momento, y luego dijo que para el miércoles nadie sabría qué enviar, porque las instrucciones de envío venían del ERP, y el ERP estaba en Fráncfort.

Esa respuesta es toda la lección. La planta puede hacer cosas sin internet. No puede decidir qué hacer, para quién, a qué precio, y con qué papeleo. La parte de la fábrica que vive en la nube no son las máquinas. Es la intención.

La historia de los últimos quince años es una historia de esa intención siendo atacada.

En 2010 el mundo supo de Stuxnet, un software que había llegado a una planta de enriquecimiento de uranio y le dijo a un conjunto de centrífugas que funcionaran a una velocidad que las destruiría, mientras reportaba a la sala de control que todo estaba normal. Fue el primer caso ampliamente estudiado de un arma que atacaba un sistema de control en lugar de una computadora, y resolvió una discusión que la industria de automatización había estado teniendo consigo misma desde los años 1990. Un sistema de control es un objetivo. El aislamiento físico es una historia que nos contamos.

En junio de 2017, NotPetya atravesó la red de una empresa de transporte en pocas horas. Maersk perdió gran parte de su tecnología de información —servidores, terminales, los sistemas que reservan contenedores e imprimen conocimientos de embarque— y tuvo que reconstruirlos a partir de copias de seguridad y papel. La propia estimación de la empresa del costo ascendió a cientos de millones de dólares. Lo instructivo de NotPetya no es el malware. Es que la recuperación de la empresa dependió de un solo controlador de dominio en una oficina distante que casualmente estaba desconectado, y del hecho de que alguien había probado una copia de seguridad. El plan de desastre era una habitación, una lista de nombres y una decisión tomada por personas que habían ensayado.

En mayo de 2021, una empresa de oleoductos en Estados Unidos cerró ocho mil ochocientos kilómetros de tubería después de un ataque de ransomware en su red empresarial. El oleoducto en sí no resultó dañado. El sistema de facturación sí. Se pagó un rescate, parte se recuperó después, y durante varios días los conductores del Sureste hicieron fila en las gasolineras porque un país había construido una cadena de suministro física sobre un sistema de facturación.

Tres ataques, tres lecciones, y la tercera es la que importa para una fábrica. La superficie de ataque no es la máquina. Es la conexión entre la máquina y la intención, y esa conexión se agregó una conveniencia a la vez, por personas que resolvían un problema esa tarde.

## La forma de la nube

Así que la nube industrial privada comienza, en la práctica, con un dibujo que nadie ha hecho nunca: el mapa de cada salida del sótano.

La arquitectura que se deriva del mapa no es exótica. En la parte inferior, un gateway de borde está en la planta, en el lado OT de un firewall, y habla los lenguajes de las máquinas: Modbus, OPC UA, lo que los PLC ofrezcan. El gateway hace buffer. Guarda setenta y dos horas de datos en un disco local, y guarda la última versión buena de cada receta y cada instrucción de trabajo, para que si el enlace a la nube falla a las dos de la mañana, la línea aún pueda recibir instrucciones sobre qué fabricar. El gateway es la parte de la nube que vive dentro de las paredes, y es la parte que nunca debe depender de la que no lo hace.

Sobre el gateway, la nube privada: un pequeño clúster, tres nodos y una base de datos, que se ejecuta en el sótano o en un colo a pocos kilómetros, con una segunda copia en otro edificio. Contenedores, orquestados por Kubernetes, para que un servicio pueda moverse de un nodo a otro sin que nadie se dé cuenta, y para que una actualización sea un reemplazo progresivo en lugar de un sábado por la noche. El clúster no es una moda. Es una forma de hacer un sistema que pueda ser reparado por una persona a las tres de la mañana, que es la única prueba de infraestructura que ha importado alguna vez.

Entre las partes, TLS mutuo. Cada servicio presenta un certificado, y cada servicio verifica el certificado del que habla, en ambas direcciones. Este es un pequeño hecho técnico con una gran consecuencia organizativa: no hay llamador anónimo dentro del sistema. Un servicio que no puede probar lo que es no recibe respuesta, lo que significa que un contenedor comprometido no puede pedir silenciosamente al historiador ocho años de datos del horno.

Alrededor de todo ello, segmentación, en el sentido de IEC 62443, la serie de normas para la seguridad de sistemas de automatización y control industrial. La parte que se aplica a un producto como este es 62443-4-1, que trata sobre cómo se construye el software: modelado de amenazas, desarrollo seguro, un proceso de parcheo; y la parte que se aplica a la planta es 62443-3-3, que trata sobre zonas y conductos y niveles de seguridad. El vocabulario es burocrático y la idea es simple: la red de control es una zona, la red empresarial es otra zona, y las únicas cosas que cruzan entre ellas son las cosas que alguien escribió y aprobó.

![Diagrama](../../assets/diagrams/d07-private-cloud.ES.svg)

La razón por la que todo esto vale la pena es una propiedad que la industria llama gravedad de datos, una frase que circula desde aproximadamente 2010. Los datos son pesados. Se acumulan donde se producen, y se vuelven más pesados a medida que se acumulan, porque cada nuevo análisis quiere el historial que ya está allí. Un modelo es ligero. El modelo que lee una curva de horno son unos pocos gigabytes; la curva misma, de mil cuatrocientos sensores muestreados una vez por segundo, son ciento veinte millones de números al día, y ocho años de eso es una habitación.

Así que hay dos formas de unirlos. Puedes enviar los datos al modelo, lo que significa una línea arrendada, un acuerdo legal, una copia que ya no controlas y una factura mensual que crece con el historial que conservas. O puedes enviar el modelo a los datos, lo que significa una descarga y una actualización. La primera es lo que hizo la última década de software industrial, porque era más fácil vender una suscripción que instalar un clúster. La segunda es lo que hace una fábrica cuando ha entendido que su historial es el activo.

El límite IT/OT, en esta arquitectura, no es una preferencia de TI. Es un límite de seguridad. En un lado, un sistema que puede detener una máquina. En el otro, un sistema que puede enviar un correo electrónico. Los dos deben poder intercambiar un conjunto específico y enumerado de mensajes, y nada más, porque el modo de fallo de una red de control se mide en lesiones y el modo de fallo de una red empresarial se mide en facturas. Cada diagrama de arquitectura que he visto que ignoró esta distinción eventualmente la adquirió, generalmente después de un incidente.

## La objeción sobre la competencia

La objeción es la más fuerte del capítulo, y proviene del mejor director de TI que conozco, sobre un café, con la particular monotonía de un hombre que ha limpiado después de los proyectos de otros.

"Nuestro sótano no es una nube. Una nube pública tiene más ingenieros de seguridad de los que tenemos empleados. Si pones los datos de la fábrica en una habitación con una llave en un gancho, no la has hecho soberana. La has convertido en un objetivo con una cerradura que un limpiador puede abrir."

Tiene razón sobre la habitación. Un sótano mal administrado es peor que una nube pública bien administrada, y la mayoría de los sótanos están mal administrados, porque la persona que los administra también administra el ERP, los teléfonos y la impresora del segundo piso. El modo de fallo de la nube privada no es el ataque. Es el abandono: la copia de seguridad que nunca se ha restaurado, el certificado que expiró en marzo, el interruptor con la luz ámbar que todos han decidido ignorar.

Tres cosas responden a la objeción, y ninguna es un eslogan.

La primera es que la cuestión no es dónde están los cables. Es quién tiene las llaves y quién puede ser obligado a entregarlas. Un proveedor de nube pública es una empresa en una jurisdicción, sujeta a las leyes de esa jurisdicción, y la receta de una fábrica es un registro comercial que un tribunal puede ordenar presentar. Eso no es una crítica al proveedor. Es una descripción del acuerdo, y un gerente de planta que no lo ha leído no ha tomado una decisión; ha aceptado un valor predeterminado.

La segunda es que la nube privada, bien hecha, no es algo que una fábrica construya sola. Es un pequeño número de patrones endurecidos, instalados y mantenidos por alguien que lo hace cada semana, con el nombre de la planta en el contrato y el personal de la planta en el manual de procedimientos. El patrón no es "lo haremos nosotros mismos". El patrón es "lo poseeremos y alguien competente lo administrará", que es exactamente cómo la planta trata sus hornos, sus compresores y su supresión de incendios.

La tercera es la honesta, y es la que mi amigo realmente preguntaba. Una nube privada es solo soberana si se prueba. La tarjeta en la puerta no es suficiente. Una vez por trimestre, alguien restaura una copia de seguridad en un clúster vacío y verifica que el historial del horno está allí. Una vez al mes, alguien lee la lista de certificados y ve cuál expira después. Una vez al año, alguien intenta alcanzar el historiador desde una computadora portátil en el estacionamiento y falla. Sin esos tres rituales, la habitación en el sótano es una creencia, y una creencia no es una arquitectura.

Lo que se deriva de todo esto no es que cada byte deba quedarse en casa. Algunos datos pueden salir, y algunos deberían: un paquete de diagnóstico, un punto de referencia anonimizado, una actualización de modelo. El límite se traza por dato, no por ideología, y el dibujo es un documento comercial con una fecha. Ese documento es el producto real de la nube privada. Los racks son solo donde se guarda.

## El Centro

Hay una última razón por la que la nube pertenece dentro de las paredes, y es la razón por la que este capítulo se sitúa al comienzo de la Parte II en lugar de en una sección sobre infraestructura.

El agente necesita cuatro cosas en la misma habitación. Necesita saber qué hizo la máquina, que es telemetría. Necesita saber qué pidió el cliente, que es el pedido. Necesita saber qué exigen la ley y el cliente que se escriba, que es la especificación y el registro. Y necesita saber qué decidió la última vez, y por qué, y qué pasó, que es la memoria.

En una planta que ha comprado cuatro sistemas de cuatro proveedores, esas cuatro cosas viven en cuatro lugares, y la integración entre ellas es un proyecto que toma dieciocho meses y produce un informe en el que nadie confía. En una nube privada, viven en una base de datos, con un reloj, y la unión entre ellas es una consulta. Eso no es una pequeña conveniencia. Es la diferencia entre un sistema que puede correlacionar una deriva del horno con una proporción de cullet y un sistema que solo puede imprimir ambos números en la misma página.

La memoria del agente, en esta arquitectura, es una tabla. Tiene una marca de tiempo, un sujeto, una observación, una acción, una razón y un resultado, y se encuentra en el mismo clúster que los pedidos y la telemetría, para que la pregunta "¿ha sucedido esto antes, y qué hicimos" se responda en milisegundos en lugar de en una reunión. Esa tabla es lo más valioso de la habitación, más valioso que los racks, y es la razón por la que la habitación necesita una cerradura que un limpiador no pueda abrir.

Paolo cierra la puerta tras de nosotros y cuelga la llave en el gancho. En las escaleras me dice que el cilindro fue recertificado el año pasado, y que el SAI pita porque la batería está al ochenta por ciento, y que lo reemplazará en primavera. Luego dice algo que anoto: "Es extraño. La habitación más importante de la empresa, y pienso en ella dos veces al año".

La habitación es donde la fábrica guarda lo que sabe. Pero el conocimiento en una habitación cerrada es solo un registro. Para convertirlo en acción, el agente necesita una forma de llegar a la planta y mover algo, y eso requiere un tipo diferente de objeto: no una base de datos, y no un modelo, sino una herramienta.

Ese es el próximo capítulo.
