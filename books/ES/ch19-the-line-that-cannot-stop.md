# Capítulo 19 --- La Línea Que No Puede Detenerse

La sala de embotellado de Acque Alpina tiene un solo sonido a las 15:58, y ese sonido es la línea.

Es el sonido del agua entrando en las botellas a un ritmo sin interrupciones: 24,000 por hora, 400 por minuto, un poco menos de siete por segundo. A ese ritmo, los eventos individuales dejan de ser eventos y se convierten en una textura, como la lluvia en un techo deja de ser gotas. Debajo de la textura hay ruidos separados, si sabes dónde escuchar. El horno de preformas, un túnel de lámparas de cuarzo a 280 grados, respirando. Las válvulas del llenador silbando mientras las botellas suben hacia ellas. Y al final de la sala, el túnel de encogimiento, que suena como un secador de pelo del tamaño de un coche.

La sala huele a plástico caliente, ligeramente dulce, el olor de una bolsa nueva, y debajo de eso, concreto húmedo y piedra fría. El agua sale del suelo a 12 grados y la sala se mantiene a 18, y en julio la diferencia es lo primero que nota un visitante: entras desde el calor y el aire es fresco y ligeramente húmedo, y por un momento crees que estás en una cueva. En cierto sentido lo estás. El manantial está en la montaña detrás de la planta, y la planta está donde está porque un agua mineral natural debe embotellarse en su origen.

Irene Dallago ha sido gerente de calidad aquí durante ocho años. A esta hora está recorriendo la línea con un portapapeles en el que no escribirá. El portapapeles contiene la hoja de laboratorio del día, que ya está en el sistema, y lo lleva porque las manos vacías la hacen parecer una visitante. La línea cambió de formato a las 14:20, del medio litro al litro y medio, lo que tomó cuarenta minutos y ciento sesenta botellas de desecho mientras las válvulas del llenador alcanzaban sus nuevas alturas.

Al final de la línea, después de la etiquetadora y antes de los dos envolvedores retráctiles, la cinta transportadora pasa a través de un detector de metales: un túnel rectangular de acero inoxidable con una pequeña pantalla en su costado y, junto a él, un contenedor con tapa y cerradura. El detector es el último punto de inspección en el edificio. Todo lo anterior es un proceso. El detector es una prueba, y es la única prueba que pasa cada botella.

Dallago se detiene frente a él como se detiene frente a él cuatro veces por turno, y lee la pantalla, que dice lo que siempre dice: una barra verde, un conteo de rechazos desde que comenzó el turno, que es dos, y un pequeño gráfico de la última hora que está plano. Dos rechazos en seis horas a 24,000 por hora no es un número. Es el piso de ruido de una máquina a la que se le pide que mire ciento cuarenta y cuatro mil botellas y encuentre la una en un millón que lleva un fragmento de algo.

Ella se da la vuelta para regresar por la línea, y detrás de ella el detector rechaza una botella.

## La Botella y el Lote

Una línea de embotellado es el flujo continuo más puro de este libro, y la razón no es la velocidad. Es que el producto no puede ser examinado. Un vaso se puede medir y un lote de inyectable se puede analizar, porque un lote es un volumen y un volumen se puede muestrear. Pero una botella de agua es una unidad sellada de un producto que supuestamente no contiene nada, y la única forma de saber que una botella en particular no contiene nada es abrirla, momento en el cual ya no es una botella. Así que la planta prueba el proceso, luego una muestra, y luego libera un lote basándose en un registro.

Eso es lo que convierte al lote en la unidad de todo aquí. Un lote comienza cuando la línea se limpia --- las botellas del formato anterior fuera de la cinta, el llenador a través de su ciclo de limpieza in-place, la primera botella de la nueva corrida verificada y firmada --- y termina cuando la línea se detiene para un cambio de formato, una limpieza, o el final del turno. Un lote tiene entre cuarenta mil y un cuarto de millón de botellas. Su código se imprime en cada tapa mediante el codificador de inyección de tinta, se repite en la etiqueta, se escribe en una etiqueta de palet por el paletizador, y se lleva al sistema de envío cuando el palet sube a un camión.

La cadena desde una botella en una tienda hasta la planta tiene cinco eslabones, y la ley pide dos. La ley alimentaria europea, en el reglamento que ha regido el comercio desde 2002, exige que un negocio sepa quién le suministró y a quién suministró --- un paso atrás, un paso adelante. Una planta que lo cumple puede decirte qué distribuidor recibió un palet. No puede decirte qué tienda, y no puede decirte, en menos de un día, qué otros palets se fabricaron a partir del mismo lote de preformas en el mismo llenador con el mismo lote de tapas. La diferencia no está en la ley. Está en la forma de los datos.

![Diagrama](../../assets/diagrams/d19-recall-trace.ES.svg)

En Acque Alpina la forma es buena, porque la planta vende a tres grupos minoristas y esos grupos auditan. El paletizador escribe la identidad de cada palet en el mismo registro que el lote, el formato, el llenador, la cabeza del taponador, el rollo de la etiquetadora, el lote de preformas, el lote de tapas y la hora. El registro no es un documento. Es un conjunto de relaciones, y es la única razón por la que la tarde del dieciséis de julio es una historia de cuatro horas en lugar de una historia de tres días.

La línea produce tres formatos, y el cambio entre ellos es la principal fuente de tiempo perdido de la planta y su principal fuente de error: cuarenta minutos, ciento sesenta botellas de desecho, y un conjunto de alturas, guías y compensaciones de tiempo que deben estar correctas en la primera botella, porque la primera botella va a un cliente como cualquier otra. El cambio es una receta en el MES, una lista de ajustes con una verificación después de cada uno. Lo que la receta no puede hacer es notar que la pantalla en la línea de producto ha estado en servicio catorce meses cuando su intervalo de reemplazo es doce.

## Tres en Fila

El primer rechazo es a las 16:10:07. El empujador dispara y un litro y medio de agua va al contenedor cerrado con un sonido como si patearan un cubo, y nadie levanta la vista, porque dos rechazos en seis horas es el piso de ruido.

El segundo es a las 16:10:11. Luca Gasperi, el supervisor de línea, está en la empacadora de cajas con un conteo de palets en la mano, y escucha que el empujador dispara dos veces en cuatro segundos y gira la cabeza.

El tercero es a las 16:10:16, y la línea se detiene.

Se detiene porque la lógica del detector no es "rechazar la botella". Es "tres rechazos consecutivos no son tres botellas malas; es un proceso roto o un detector roto, y en ningún caso la línea sigue produciendo mientras alguien lo piensa". Las válvulas del llenador se cierran, la cinta transportadora sigue ocho metros sin nada encima y se detiene, el túnel de encogimiento sigue funcionando unos segundos, y luego eso también se detiene, y la sala es un ventilador y un silbido y once personas mirando hacia arriba.

Gasperi llega al detector en cuarenta segundos. Dallago llega en noventa, desde el otro extremo, y no corre, porque una gerente de calidad que corre hace que todos los demás corran.

"Tres en fila", dice Gasperi.

"¿Dónde está la llave del contenedor?"

"En el panel."

"Ábrelo. No toques lo que hay dentro. Tráeme las tres botellas al banco, erguidas, y fotografía las tapas antes de moverlas."

Él lo hace con guantes puestos, y las tres botellas están sobre un banco de acero inoxidable bajo la ventana, y el agua dentro de ellas es perfectamente clara, que es la broma del oficio: el defecto es invisible, y la única razón por la que alguien sabe que existe es una máquina que puede ver metal.

Dallago lee las tapas. El código de lote es el mismo en las tres, que es lo que esperaba y lo que temía. El código es P-4471, y P-4471 comenzó a las seis de la mañana, y para las cuatro de la tarde tenía doscientos cuarenta mil botellas de largo y una buena parte ya no estaba en el edificio.

"Llama al laboratorio", dice ella. "Debora. Dile que necesito el registro de rechazos del detector para el turno y el registro de válvulas del llenador de la última hora, y dile que traiga las piezas de prueba."

Luego deja de hacer cosas ella misma y empieza a leer.

El agente ha estado trabajando desde las 16:10:16, porque la señal de parada del detector va al controlador de línea y a la red de la planta en el mismo milisegundo. Para las 16:10:19 ha sellado el contenedor de rechazos, por lo que el contenedor no puede vaciarse sin una firma y una lectura de báscula, porque el peso de los rechazos es evidencia. Ha retenido los ocho palets aguas abajo del detector --- cuatro en el muelle, dos en el envolvedor, dos en la cinta --- que son 9,600 botellas, veinticuatro minutos de una línea que produce 400 botellas por minuto, y la única parte del problema que aún está en el edificio. Y ha bloqueado el sistema de envío, porque una retención que existe en un informe es una retención que un hombre servicial con un camión puede deshacer.

Para las 16:11:40 tiene el alcance. Lote P-4471, desde la limpieza de línea a las 06:00 hasta la parada a las 16:10: 240,000 botellas, 200 palets, tres centros de distribución y las tiendas más allá de ellos. Lo sabe porque el paletizador lo escribió, palet por palet, y porque los tres grupos minoristas envían un archivo de recepción diario que llega a las cuatro de la mañana. La trazabilidad no es una búsqueda. Es una lectura.

Dallago está de pie en el banco con tres botellas cuando su teléfono muestra la lista, y la lee dos veces. La lista no dice *240,000 botellas, en riesgo*. Dice *9,600 en la planta, 71,400 en el centro de Bologna desde las 11:20, 58,800 en Verona desde las 13:40, 46,200 en un camión a Padua, y el resto en el almacén de productos terminados.*

"¿Cuánto tarda en retirar esos?", dice Gasperi.

"Esa no es la pregunta todavía." Ella deja el teléfono. "La pregunta es si podemos liberar algo en absoluto, y no puedo responder eso hasta que sepa qué hay en el agua."

A las 16:24 el agente abre un retiro simulado, y esta es la decisión que le cuesta a la planta cuatro horas y le ahorra mucho más.

Un retiro simulado es un simulacro: un código entra en el sistema de trazabilidad, el sistema produce una lista, la lista se verifica contra los documentos, se firma un formulario. Este se ejecuta contra un lote real, con camiones reales en carreteras reales. El agente envía a los tres centros de distribución una solicitud de recuperación para los palets específicos y les pide que los cuenten, los pongan en cuarentena y lo confirmen. Bologna responde en diecinueve minutos. Verona en treinta y cuatro. Padua, cuya carga aún está en un camión, responde a las 17:52, cuando el camión llega y se le dice al conductor que no descargue.

Dallago hace las llamadas ella misma. El agente las redacta, las marca y pone a la gerente de calidad de cada grupo en línea con los datos frente a ella, y ella dice la misma frase tres veces, de tres maneras ligeramente diferentes, porque la frase tiene que ser verdadera y también sobrevivible: "Tenemos un evento de detección de metales en el lote P-4471. Hemos detenido la línea. Estamos reteniendo todo lo que tenemos y les pedimos que retengan lo que tienen. Les llamaré a las ocho de la noche sepa o no algo más."

Nadie discute. Un retiro llamado en la primera hora es un procedimiento; el retiro llamado al tercer día es un escándalo.

A las 16:47 llega la correlación, y es la única parte de la tarde que se parece al trabajo de detective. El registro de rechazos del detector tiene las tres marcas de tiempo, y el controlador de línea tiene el registro de válvulas del llenador con una resolución de diez milisegundos, y los dos juntos dicen algo específico: las tres botellas salieron de la válvula 7, en tres revoluciones consecutivas, que son 4.3 segundos de una máquina que gira catorce veces por minuto. Una válvula que produce tres botellas malas seguidas no es una válvula con un problema. Es una válvula con algo delante.

Esa cosa es una pantalla. Río arriba del tazón del llenador, en la línea que lleva el agua desde el tanque de almacenamiento del manantial, hay una malla de acero inoxidable en una carcasa con una abrazadera, y su trabajo es atrapar exactamente esto. Cuesta sesenta euros, y está en una lista de mantenimiento que dice *inspeccionar trimestralmente, reemplazar anualmente*. Fue instalada hace catorce meses. La última inspección registrada en el sistema tiene once meses, lo que significa que se omitió una inspección, lo que significa que la malla había sido requerida para hacer un año y un cuarto de trabajo.

Un parche de malla del tamaño de una uña se había soltado. Los alambres entraron en el tazón, el control de nivel del tazón los movió por el fondo, y durante nueve segundos tres de ellos entraron en tres botellas en la válvula 7. Luego el nivel subió y el resto del alambre fue adonde va el alambre, que es al desbordamiento y fuera por el drenaje, o a una botella que aún no se ha encontrado.

Esa última posibilidad es la razón por la que la línea permanece detenida. La pantalla se reemplaza para las 17:05, y el detector se valida para las 17:40 con las tres piezas de prueba de la planta --- una esfera ferrosa de 2.0 milímetros, una esfera no ferrosa de 2.5 milímetros y un pasador de acero inoxidable de 3.0 milímetros, cada una pasada tres veces, cada una rechazada, cada una registrada. Pero Dallago no reiniciará hasta que sepa si los ocho palets son la totalidad del producto contaminado o solo la parte que fue atrapada, y la única forma de saberlo es averiguar qué tienen los tres centros de distribución.

La línea se reinicia a las 20:20, cuatro horas y diez minutos después de haberse detenido, con una pantalla nueva, un detector validado, un nuevo código de lote y una gerente de calidad de pie junto a la primera botella.

El retiro simulado cierra a las 20:30. El noventa y seis por ciento de los palets están contabilizados y en cuarentena; el cuatro por ciento restante está en un camión en un patio en Padua y se confirma a las 21:10. Los ocho palets en la planta se destruyen, no se vuelven a inspeccionar, porque una botella que podría contener un alambre no puede ser examinada sin ser abierta, y una botella que ha sido abierta ya no es una botella. A las 21:40 el resto del lote P-4471 se libera, basándose en el reemplazo de la pantalla, la validación del detector y el resultado del laboratorio en las muestras retenidas.

Dallago firma la liberación a las 21:38 y sale a la línea, donde Gasperi está observando el primer palet del nuevo lote salir del envolvedor.

"Cuatro horas", dice él.

"Cuatro horas y diez."

"¿Por un retiro simulado?"

"Por un retiro", dice ella. "La parte simulada fue que nadie tuvo que imprimir un comunicado de prensa."

## Lo que el Registro Habría Dicho

Un MES tradicional habría hecho lo primero correctamente y lo segundo en absoluto.

Lo primero es el rechazo. A las 16:10:16 habría registrado tres rechazos contra la línea, el formato, el lote y el turno, habría generado un evento de calidad con el código que la planta usa para cuerpos extraños, y habría impreso un formulario de no conformidad para que lo firme el líder de turno. Eso es un buen registro, y es para lo que sirve un sistema de registro.

Lo segundo es el alcance, y aquí el registro falla, no porque esté equivocado sino porque es un registro. El MES sabe que el lote P-4471 existe y que un palet llamado algo como 0044712213 se construyó a las 09:40 a partir de él. Lo que no puede hacer es responder la pregunta que la tarde realmente plantea, que es *qué palets, dónde, y pueden recuperarlos antes del viernes*. Esa pregunta vive en el límite entre tres sistemas: la base de datos del paletizador, que sabe lo que construyó; el sistema de envío, que sabe lo que salió; y el ERP, que sabe a quién se le facturó. En una planta donde esos tres nunca se han unido, la respuesta se arma a mano, durante un día y medio.

Y lo tercero, que es el verdadero fracaso, es la decisión de seguir funcionando. La secuencia tradicional es: el detector rechaza, el operador vacía el contenedor, el supervisor mira el rechazo, el turno termina el palet, y la no conformidad se revisa en la reunión matutina. La línea no se detiene, porque detener una línea que produce 400 botellas por minuto es una decisión con un precio, el precio no está en el sobre del operador, y la persona en cuyo sobre está está en casa. Así que se termina el palet, y los palets detrás de él, y para cuando alguien con autoridad ha mirado el problema, el camión se ha ido.

El retiro, cuando llega, toma tres días e incluye producto que nunca fue afectado, porque una trazabilidad que no puede resolver hasta el palet resuelve hasta el lote. La planta destruye buen producto para estar segura sobre el producto malo, y el cliente aprende que la respuesta de este proveedor a una pregunta toma tres días.

Aquí está el registro, tal como estaba al final del turno.

```
16:10:07  detector de metales: 3 rechazos consecutivos, válvula 7, línea detenida a 24,000 bph
16:10:19  acción: contenedor de rechazos sellado; 8 palets retenidos; envío bloqueado al imprimir
16:11:40  lote P-4471 trazado: 240,000 botellas, 200 palets, 3 centros de distribución
16:24:02  retiro simulado abierto contra el lote en vivo; 3 CD solicitados a contar y retener
16:47:30  correlación: rechazos en válvula 7; pantalla en servicio 14 meses, intervalo 12
17:05:12  acción: pantalla reemplazada; detector validado Fe 2.0 / no-Fe 2.5 / SS 3.0
20:30:44  retiro cerrado en 4 h 10 min, 96 por ciento contabilizado; liberación 21:40
```

Siete líneas, y la cuarta es la que costó las cuatro horas. Un agente que hubiera saltado el simulacro habría tenido un registro más corto y una liberación más débil, porque la liberación de 230,400 botellas descansa en saber dónde están las otras 9,600.

La objeción es la que Gasperi hace a las nueve y media, y es la objeción correcta. "Detuvieron una línea por cuatro horas en un simulacro. Si hacemos eso cada vez que un detector estornuda, perdemos un turno al mes."

La respuesta es que la línea no se detuvo por el simulacro. Se detuvo por la causa, y permaneció detenida porque la alternativa era hacer otras 100,000 botellas en un lote que podría tener que regresar. El simulacro se ejecutó en paralelo, por teléfono, mientras se cambiaba la pantalla. Lo que las cuatro horas compraron fue la certeza que permitió a Dallago liberar 230,400 botellas a las 21:40 en lugar de retenerlas hasta el viernes.

## La Aritmética de las Cuatro Horas

Las cuatro horas y diez minutos son 100,000 botellas de una línea que produce 24,000 por hora, y con la contribución que aporta una botella de agua —unos 3.8 céntimos, porque el agua es gratis, la botella son siete y el camión cuatro— eso son €3,800 de producción que no ocurrió.

Contra eso, los ocho palets: 9,600 botellas, destruidas. Al precio al que la planta las factura, unos €0,15 por botella, eso son €1,440 de producto, y cabe dentro de los €3,800.

Y contra eso, el retiro que no ocurrió. Un retiro de un lote, hecho correctamente, cuesta unos €46,000: 240,000 botellas a €0,15 son €36,000 en notas de crédito, y la recuperación, el transporte, la destrucción y una semana de dos personas por teléfono suman otros €10,000. Un retiro descubierto tarde —después de que el producto está en un estante, después de que un cliente haya abierto una botella y encontrado un alambre, después de que la autoridad sanitaria local haya sido informada— cuesta diez veces eso, y la cifra de diez veces no es el dinero. Es la frase en la tarjeta de puntuación de proveedores del grupo minorista.

Las cuatro horas costaron €3,800. El costo alternativo, en el buen caso, €46,000, y en el mal caso un contrato. La planta compró el buen caso por el ocho por ciento del precio del malo, a la luz del día, con el turno aún en el piso.

## Siete Muertes y un Tapón Sellado

La razón por la que una planta de embotellado tiene un detector de metales, un contenedor cerrado y una gerente de calidad que detendrá una línea por cuatro horas no está en la propia historia de la planta. Está en la historia de un estante de farmacia en Chicago.

En la última semana de septiembre de 1982, siete personas en el área de Chicago murieron después de tomar cápsulas de acetaminofén de botellas que habían sido abiertas, dosificadas con cianuro de potasio y puestas de nuevo en el estante. El producto era Tylenol, fabricado por Johnson & Johnson, y era el medicamento de venta libre más exitoso de los Estados Unidos. La empresa retiró 31 millones de botellas, a un costo generalmente estimado en alrededor de cien millones de dólares, retiró el producto a nivel nacional, y no relanzó hasta que diseñó un empaque que no pudiera abrirse sin dejar una marca. El sello a prueba de manipulaciones —el papel de aluminio en el cuello, la banda en la tapa, la caja que se rompe— es el descendiente directo de ese otoño. Antes de 1982, una botella sellada significaba una botella con tapa. Después, una botella sellada significa una botella que te muestra que no ha sido abierta.

La segunda lección llegó treinta años después, en Europa, y fue sobre la cadena más que sobre el empaque. En enero de 2013, inspectores de alimentos irlandeses encontraron ADN de caballo en hamburguesas de res que no debían contener ninguna, y en semanas el mismo hallazgo apareció en productos en Gran Bretaña, Francia y más allá, en una cadena de suministro que pasaba por comerciantes, cámaras frigoríficas e intermediarios en una docena de países. Nadie murió. Lo que murió fue la suposición de que una empresa podía saber qué había en su propio producto confiando en la etiqueta de la empresa de la que compraba. Las pruebas de ADN que siguieron rastrearon la res a través de una cadena que en algunos casos tenía cinco intermediarios entre el matadero y la hamburguesa, y la *trazabilidad* pasó del manual de calidad a la agenda de la junta directiva.

Ambas historias terminan en el mismo lugar, que es una regla que la planta ahora cumple sin pensar: el registro tiene que responder una pregunta en horas, porque la pregunta llega sin previo aviso y la respuesta es el producto. Acque Alpina no es Johnson & Johnson, y un alambre en una botella de agua no es un envenenador en una farmacia, pero la estructura de la tarde es la misma estructura, por lo que Dallago no discute sobre las cuatro horas.

A las diez y diez la sala funciona de nuevo a 24,000 por hora, el nuevo lote está en la cinta, y las tres botellas con el alambre dentro están en una bolsa sellada en un gabinete cerrado con una etiqueta que dice la fecha, la hora, la válvula y el nombre de la persona que las encontró.

Gasperi recorre la línea con una linterna, revisando los protectores que dejó el ajustador, y Dallago regresa a la oficina para escribir la liberación. Ninguno de los dos dice lo que ambos están pensando: la falla ocurrió donde estaba el detector, en un formato que podía ver a través, con la gerente de calidad en el edificio.

La próxima falla, si llega, puede ocurrir en algún lugar sin detector y sin red. Algunas fábricas están al final de un camino, donde la señal se cae cuando llueve y la máquina es el único activo que importa.
