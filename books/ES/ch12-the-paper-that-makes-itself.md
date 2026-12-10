# Capítulo 12 --- El papel que se hace solo

La impresora en la caja de vidrio junto a la línea dos se atasca siempre en el mismo lugar, en la tercera hoja, y la mujer que la arregla ha dejado de molestarse por esto y ha empezado a tratarlo como una característica de la mañana. Se llama Rosanna. Ha trabajado en Vetreria Bosco durante diecinueve años, y durante los últimos once su trabajo ha tenido una sola frase en la descripción: ella consigue que firmen los documentos.

En la mañana que pasé con ella, los documentos eran una nota de entrega para un camión que ya estaba en la puerta, y un registro de lote para un pedido que el auditor de un cliente había solicitado por escrito. La nota de entrega era de una página y necesitaba una firma, la del gerente de almacén, que estaba en el patio con el conductor. El registro de lote tenía cuarenta y una páginas y necesitaba cuatro: el líder de turno que ejecutó el pedido, el gerente de calidad que lo liberó, el gerente de planta que aprobó la desviación, y el representante de calidad del cliente, que firma al final de la última página y cuya firma había sido solicitada once días antes.

El método de Rosanna es una carpeta de cartón con una ruta escrita en lápiz. La carpeta va al patio, regresa, va a calidad, regresa, va al escritorio del gerente de planta, espera, regresa. El día que la seguí, la carpeta salió de la oficina a las 8:40 y regresó a las 15:20 con tres de las cuatro firmas y una mancha de café en la página nueve. La cuarta firma llegó el martes siguiente, por correo electrónico, como una página escaneada, que Rosanna imprimió y grapó a la carpeta, porque la carpeta es el registro y el correo electrónico no lo es.

El MES, mientras tanto, tenía todo el lote. Conocía cada parámetro, cada operador, cada lote de material, cada control en proceso, cada minuto de la corrida. Imprimió las cuarenta y una páginas a las 06:12 de la mañana después de que el lote cerrara, es decir, las imprimió unas nueve horas después del último evento, y las imprimió correctamente, y luego hizo lo único que sabía hacer con un trozo de papel, que es nada.

El papel no necesitaba existir para que la fábrica hiciera los vasos. Necesitaba existir para que la fábrica tuviera permiso para venderlos, y para que el cliente tuviera permiso para usarlos, y para que el auditor pudiera decir, dos años después, que el lote se había hecho como el archivo decía que se haría. Ese es un requisito diferente de la producción, y funciona con un reloj diferente, y la brecha entre los dos relojes es donde trabaja Rosanna.

## Ocho documentos, una verdad

Sigue un solo pedido a través de una fábrica y cuenta los documentos que produce. En la vidriería, el pedido SO-8841 produce ocho que importan.

Una cotización, que es una promesa sobre el precio, con una fecha de validez y un conjunto de exclusiones que nadie lee hasta que hay una discusión. Una confirmación de pedido, que es la aceptación del cliente, y que en la mayoría de las empresas es generada por el ERP y enviada por una persona. Una orden de producción, que es la instrucción de la fábrica a sí misma, y que lleva el enrutamiento, la lista de materiales y la fecha. Una instrucción de trabajo, que es el dibujo, la especificación, la hoja de configuración, el estándar de empaque, y que debe ser la revisión que coincida con el pedido y no la revisión que estaba vigente cuando se abrió el archivo. Un registro de lote, o un registro de producción, que es la evidencia de que la cosa se hizo como se instruyó, con los parámetros, los materiales, los operadores, los controles y las desviaciones. Una nota de entrega, que transfiere la custodia y pone en marcha el reloj de la factura. Una factura, que es el dinero. Y un certificado de conformidad, que es la declaración de la empresa, en su propio nombre, de que los bienes cumplen con la especificación, y que es el documento que un oficial de aduanas o el auditor de un cliente pedirá primero.

El diagrama muestra la columna vertebral de esa cadena, desde la cotización hasta la factura. El certificado de conformidad no es un eslabón más en ella; se ramifica del registro de lote, emitido cuando pasa la última inspección, y es el documento que viaja con los bienes en lugar de con el dinero.

Ocho documentos. Una verdad. La verdad es el pedido, y cada uno de los ocho es una proyección de él en un idioma diferente: comercial, operativa, legal, fiscal. Cuando los ocho coinciden, la empresa es coherente. Cuando no coinciden --- cuando la factura dice 24,000 y la nota de entrega dice 23,760 y el registro de lote dice 23,760 con 240 segundos --- el desacuerdo no es un problema administrativo. Es una empresa que no sabe lo que vendió.

En la mayoría de las plantas, los ocho son producidos por cuatro sistemas y reconciliados por dos personas. El ERP hace la cotización, la confirmación, la factura. El MES hace la orden de producción, el registro de lote. El sistema de ingeniería hace la instrucción de trabajo. La nota de entrega la hace quien esté en el escritorio cuando llega el camión, y el certificado de conformidad lo hace el gerente de calidad en una plantilla que vive en su laptop y tiene un número de versión en el pie de página que nadie actualiza.

La reconciliación es la carpeta de Rosanna. Es una unión manual entre cuatro sistemas, realizada por una persona con un lápiz, y funciona porque ella es cuidadosa, y falla a la tasa que las uniones manuales cuidadosas siempre fallan, que es aproximadamente una vez al mes, y la falla siempre es descubierta por alguien fuera de la empresa.

## Lo que la ley entiende por firmado

La razón por la que existe el papel no es que a las fábricas les guste el papel. Es que el papel es la forma legal de la producción, y la ley ha sido específica sobre esa forma desde el siglo pasado.

En 1997, el regulador de drogas estadounidense, la Food and Drug Administration, emitió una regla conocida como 21 CFR Parte 11, sobre registros electrónicos y firmas electrónicas. Fue escrita porque la industria había comenzado a mantener sus registros en computadoras y las regulaciones, que habían sido escritas para papel, decían cosas como "firmado" y "fechado" y no decían qué significaban esas palabras cuando la firma era una contraseña y la fecha era un reloj del sistema.

La Parte 11 respondió con un conjunto de condiciones. Un registro electrónico que sustituya a un registro en papel debe ser confiable y seguro, lo que en la práctica significa que el sistema está validado. Debe tener un rastro de auditoría: un registro seguro, generado por computadora, con marca de tiempo de quién creó, modificó o eliminó qué, y el rastro no debe poder ser ocultado por las personas que registra. El acceso debe estar controlado, de modo que la persona que puede ingresar un resultado no sea la misma que puede aprobarlo, o si son la misma persona, el sistema puede probar con qué "sombrero" estaban actuando. Y una firma electrónica debe tener dos componentes distintos, un código de identificación y una contraseña, debe registrar el nombre impreso del firmante, la fecha y hora, y el significado de la firma --- revisado, aprobado, liberado --- y debe estar vinculada al registro para que no pueda ser cortada y pegada en otro.

Europa llegó al mismo lugar por un camino diferente. La guía de GMP para productos medicinales tiene un anexo sobre sistemas informatizados, Anexo 11, revisado en 2011, que requiere validación basada en riesgos, acceso controlado, un rastro de auditoría que no pueda desactivarse, copias de seguridad, control de cambios y firmas electrónicas que estén permanentemente vinculadas a su registro y aplicadas por la persona que firma. Junto a ello, un reglamento de 2014, conocido como eIDAS, construyó un marco europeo para la identificación electrónica y los servicios de confianza, con tres niveles de firma, el más alto de los cuales --- la firma electrónica cualificada --- tiene el efecto legal de una firma manuscrita.

Esos tres instrumentos a menudo se citan como si fueran lo mismo, y no lo son. La Parte 11 trata sobre registros que un regulador requiere; el Anexo 11 trata sobre sistemas informáticos en un sistema de calidad farmacéutico; eIDAS trata sobre el peso legal de una firma a través de fronteras. Pero convergen en una oración, y la oración es la razón por la que existe este capítulo.

La oración es: la firma pertenece a una persona.

No a un sistema, no a un proceso, no a un rol. Los dos componentes de la Parte 11 existen precisamente para que la firma no pueda ser delegada a una máquina: un código de identificación y una contraseña son cosas que una persona sabe y se le puede pedir que reproduzca bajo juramento. El Anexo 11 dice que la aplicación debe asegurar que la firma sea aplicada por la persona que firma. eIDAS dice que una firma cualificada requiere un certificado que identifique a una persona natural. En los tres, el firmante es un ser humano con un nombre, y el trabajo del software es hacer que el acto de firmar sea posible, atribuible y difícil de falsificar.

Ahí es donde gran parte del marketing sobre fábricas sin papel se equivoca. No se puede automatizar una firma, porque una firma es un acto de responsabilidad, y la responsabilidad es lo único que no se puede delegar a un sistema que no tiene estatus legal. Lo que se puede automatizar es todo lo que la rodea: la ensamblaje de la evidencia, el enrutamiento a la persona correcta, la verificación de que la revisión es la correcta, la vinculación de la firma al registro y el archivo.

El agente, en otras palabras, no es el firmante. Es el oficinista.

## El oficinista

Un oficinista, en el sentido antiguo, era la persona que preparaba el documento para que el principal pudiera firmarlo. El oficinista reunía los papeles, revisaba la aritmética, escribía la copia limpia y lo ponía frente al hombre con la pluma en el momento en que tenía cuatro minutos. Un buen oficinista hacía que firmar fuera fácil y, por lo tanto, hacía que firmar fuera cuidadoso, porque un principal al que se le entrega un documento que es obviamente correcto lo lee, y un principal al que se le entrega una carpeta con cuarenta y una páginas y una mancha de café lee la última página.

Ese es el modelo, y es la razón por la que el trabajo documental del agente no es una función de impresión.

![Diagrama](../../assets/diagrams/d12-document-chain.ES.svg)

El mecanismo no es glamoroso. Cada documento tiene una plantilla, y la plantilla tiene campos, y los campos están vinculados a datos que ya existen: el pedido, el lote, los lotes de material, los controles, la dirección del cliente, los términos del contrato. El agente llena la plantilla a partir de los datos, no de la memoria de una persona, y renderiza un PDF. El PDF se escribe como PDF/A, el estándar ISO para documentos de archivo, que incrusta las fuentes y prohíbe las dependencias externas que hacen que un PDF de diez años se abra como una página en blanco.

Luego el documento va a una persona, y la persona firma, y la firma es un evento. Tiene una marca de tiempo, un nombre, un significado y un hash del documento al que está adjunta. Si el documento cambia en un solo carácter, el hash cambia, y la firma ya no verifica, y el sistema se niega a presentar la vieja firma como si perteneciera al nuevo texto. Eso es lo que "permanentemente vinculada" significa en la práctica: no una línea en una base de datos, sino un hecho criptográfico.

Y luego el documento se archiva, que es la parte de la que nadie habla y por la que todos pagan. Archivado donde el auditor buscará, bajo el nombre que el auditor buscará, con el período de retención que la regulación requiere, y con una copia en un segundo lugar, porque un registro que existe en un solo lugar es un registro que puede perderse en un solo incendio.

En la vidriería, el primer documento que el agente produjo de principio a fin fue el certificado de conformidad. Es una sola página, y solía tomar al gerente de calidad veinte minutos y una plantilla en su laptop, y a veces se emitía con el número de revisión incorrecto en el pie de página, que es el tipo de error que cuesta una semana en una frontera. El agente ahora lo produce en el momento en que se registra la última inspección, con la revisión tomada del pedido, y el gerente de calidad lo firma en una pantalla que le muestra tres cosas: el pedido, la revisión de la especificación y el resultado de la inspección. Ella firma en unos cuarenta segundos. Solía pasar veinte minutos y firmar sin mirar.

En Aurelia Farmaceutici, cerca de Latina, el mismo acto toma más tiempo y vale más. Marco Rinaldi es el gerente de calidad allí, y cuando libera un lote no firma una página; firma un registro que ya ha sido ensamblado a partir del registro electrónico de lote, los resultados de laboratorio, el registro de desviaciones y la genealogía del material, y la pantalla frente a él no le permitirá continuar hasta que haya elegido un significado. Escribe su código de identificación, luego su contraseña, y el sistema registra los dos por separado, porque la Parte 11 pide dos componentes distintos y una sola contraseña no pasaría la prueba. Luego elige entre liberación, liberación con desviaciones notadas y rechazo pendiente de investigación.

Todo el acto le toma unos noventa segundos, y los noventa segundos son el punto. La evidencia tomó once días en ensamblarse bajo el método anterior, y el ensamblaje lo hacían dos personas con una carpeta, y la carpeta era el único lugar donde el resultado de laboratorio, la desviación y el lote de material estaban alguna vez en la misma habitación. Ahora están en la misma pantalla, y la pantalla es el registro, y el registro no puede ser cambiado después de que él firme sin una nueva firma que diga por qué.

Eso es lo que hace el oficinista. No firma. Hace posible el momento de firmar, y hace que el momento sea lo suficientemente corto como para que una persona ocupada aún pueda ser cuidadosa.

## Control de revisión

El error de documento más costoso en una fábrica no es un error tipográfico. Es el documento correcto en la revisión equivocada.

Una instrucción de trabajo que dice apriete a 12 newton-metros cuando la revisión actual dice 14 no es un error en un documento. Es un error en una máquina, cometido por una persona que hizo lo que el papel decía. La versión industrial clásica es el dibujo que fue reemplazado el lunes e impreso el martes desde una carpeta que se actualizó el miércoles, y la pieza que se hizo el jueves según la revisión del lunes, y el cliente que lo encuentra en la semana nueve.

El control de revisión es un problema resuelto en software, donde se llama control de versiones y cada cambio tiene un autor, un tiempo y un diff. Es un problema no resuelto en la mayoría de las fábricas, donde se llama control de documentos y vive en una unidad compartida con carpetas llamadas *final*, *final 2* y *finale davvero*.

La contribución del agente aquí es pequeña y absoluta. Se niega a imprimir un documento cuya revisión no coincida con el pedido. No advierte. Se niega. Si el pedido se liberó contra la revisión C y el archivo en el servidor es la revisión D, la herramienta devuelve un error y el error va a una persona, porque la discrepancia es una decisión que debe tomar alguien: o el pedido se vuelve a liberar contra D, o D está equivocado. No hay una tercera opción en la que el papel se imprima y la pregunta se diferíe al piso de producción, que es donde siempre se ha diferido la pregunta, y donde siempre ha sido respondida por la persona con menos información y más presión.

Este es un buen ejemplo de lo que "el agente posee la decisión entre ellos" significará en el próximo capítulo. La discrepancia de revisión no es un error de datos ni es un error de producción. Es una decisión sobre cuál verdad es actual, y el trabajo del agente es notarlo, detenerse y ponerlo frente a una persona con las dos versiones lado a lado. Un sistema que imprimiera de todos modos sería más rápido y peor.

## La objeción sobre el registro no leído

La objeción es la mejor que conozco, y me fue planteada por un gerente de calidad que ha pasado treinta años siendo auditado.

*Usted ha hecho que la firma sea barata. Eso es lo opuesto de para lo que sirve una firma. Un registro que se genera en el momento del evento y se firma en cuarenta segundos es un registro que nadie leyó. El sistema antiguo era lento porque debía ser lento: la demora era la revisión. Usted ha reemplazado una firma lenta de una persona cuidadosa por una firma rápida de una persona que está haciendo otras seis cosas.*

Él tiene razón en que una firma rápida puede convertirse en un sello de goma, y lo he visto suceder en empresas que automatizaron el enrutamiento y no la lectura. La firma se recolectaba en un flujo de trabajo, el flujo de trabajo se medía en tiempo de ciclo, y en un año la firma promedio tomaba once segundos, que no es suficiente tiempo para leer una página, y mucho menos cuarenta y una.

La respuesta tiene tres partes, y la primera es una regla de diseño más que una tecnología.

La primera es que la pantalla muestra la diferencia, no el documento. Una persona que firma un registro de lote no necesita leer cuarenta y una páginas, la mayoría de las cuales son datos que el sistema generó y verificó. Necesitan ver lo inusual: las tres desviaciones, los dos valores fuera de tendencia, la sustitución de material, el operador que no estaba en la lista de calificación. Una pantalla de firma que presenta las excepciones es una pantalla que se puede leer en cuarenta segundos y seguir siendo una revisión, porque la revisión nunca fue de las cuarenta y una páginas. Fue de las cuatro cosas que no eran rutinarias.

La segunda es que el significado de la firma es explícito y se elige, no se implica. La Parte 11 requiere que el significado se registre, y la mayoría de los sistemas lo registran como un valor predeterminado: *aprobado*. Un mejor diseño hace que el firmante elija entre *revisado y liberado*, *revisado con las desviaciones notadas* y *rechazado pendiente de investigación*, y la elección es un pequeño acto de juicio que cuesta dos segundos y no se puede hacer por accidente. Una firma con un significado es una firma que ha sido pensada, al menos una vez.

La tercera es la auditoría por muestra nuevamente, y se aplica tanto a los documentos como a las decisiones. Una vez al mes, el gerente de calidad toma tres registros firmados al azar y los lee como si fuera el auditor. Dos veces al año encuentra algo, y el hallazgo no es que el firmante fue descuidado. Es que la pantalla de excepciones no mostró lo que importaba, que es un defecto de diseño, y se corrige, y la corrección se registra. La auditoría es cómo una firma rápida se mantiene honesta.

También hay un residuo aquí, y quiero nombrarlo en lugar de descartarlo. Una firma es un momento de atención humana, y la atención es finita, y cuanto más documentos produce una planta, menos atención recibe cada uno. El agente puede reducir la cantidad de documentos —no produciendo los que nadie lee, fusionando la nota de entrega y el certificado, haciendo que la factura sea una proyección de la nota de entrega en lugar de un acto separado— y esa reducción vale más que cualquier cantidad de optimización de flujos de trabajo. El documento más barato es el que no necesitó existir. El segundo más barato es el que existió durante cuatro minutos y fue firmado por alguien que lo estaba mirando.

## Adónde va el papel

La nota de entrega para el camión del martes salió de la planta a las 16:05, firmada por el gerente de almacén, quien la firmó en la puerta trasera con un bolígrafo prestado por el conductor, porque la impresora se había atascado de nuevo y Rosanna había impreso una copia de antemano y la había puesto en la carpeta, que es el método que nunca ha fallado.

Ese es el estado honesto del papel en la mayoría de las plantas: un híbrido, sostenido por una persona con una carpeta y una buena memoria. El agente no lo abolirá. Mueve el momento de generación de nueve horas después del evento al evento mismo, vincula la firma al texto, rechaza la revisión incorrecta y archiva el resultado donde el auditor buscará. Lo que queda es la parte que no se puede automatizar, que es una persona decidiendo que la cosa es verdadera y poniendo su nombre en ella.

Y cuando la nota está firmada, el camión se va, y la nota se convierte en un hecho en el ERP, y el ERP la convierte en una factura, y la factura se convierte en un pago, y el pago se convierte en la razón por la que la planta abre el lunes. El papel no se queda en la planta. Va al sistema que posee el dinero, y ese sistema responde con pedidos, y los pedidos regresan a la línea como un programa.

Ese apretón de manos —documentos hacia arriba, pedidos hacia abajo, y un límite que ambas partes respetan— es la última pieza de la anatomía, y es el próximo capítulo.
