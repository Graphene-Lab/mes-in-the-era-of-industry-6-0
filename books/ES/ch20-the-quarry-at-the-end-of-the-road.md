# Capítulo 20 --- La cantera al final del camino

La cantera todavía está en sombra a las 5:50 de la mañana, y lo único que se mueve es el agua.

Baja por el banco a través de un tubo de plástico negro, se divide en un colector y cae sobre el corte en dos láminas delgadas que se vuelven blancas donde golpean la piedra. La sierra de hilo es un bucle de acero con cuentas de diamante ensartadas como un rosario, que corre entre dos volantes a cuarenta metros de distancia, y emite un sonido que no es un sonido de corte: un zumbido bajo y uniforme, el sonido de una máquina haciendo algo lenta y correctamente. El agua lleva el polvo como un lodo gris que los hombres llaman marmettola, y el lodo corre por el canal que han cortado en el piso del banco y va a un pozo de sedimentación, y para las seis el pozo tiene el color de la leche.

Giulio Fanti es el gerente del sitio, y ha estado en esta montaña durante veintiséis años. Camina el banco cada mañana antes de que el sol salga sobre la cresta, y lo camina como un hombre camina un techo que ha reparado: sin mirar la vista, mirando los bordes. Hay cuatro sierras en tres bancos. Dos están cortando, una se está moviendo, y una, en el banco superior, ha estado inactiva desde el martes porque el bloque que estaba cortando resultó tener una línea de fractura y el cliente no lo aceptaría.

El bloque bajo la sierra esta mañana mide 6.4 metros de largo, 3.2 de ancho y un poco más de 3 de alto, y es el que va para el estudio en Milán. Tiene un número tizado en su cara, un destino y un valor de unos €28,000, que es lo que vale un bloque de ese tamaño y esa blancura cuando sale de la montaña en una pieza y sube a un camión sin una grieta. La sierra ha estado cortándolo durante diecinueve horas. Le quedan dos días más.

Nello Tosi está en el panel de control, que es una caja de acero inoxidable bajo una capucha de plástico, y está observando el amperímetro, la velocidad del hilo y el agua, en ese orden, porque ese es el orden en que fallan las tres cosas. Ha estado operando sierras durante once años, y puede oír un mal corte desde la cabina de un camión.

«El agua está baja a la izquierda», dice cuando Fanti sube por la rampa.

«Abra la válvula un cuarto».

«Ya lo hice. Es el filtro».

El filtro es una pantalla en una carcasa del tamaño de una lata de pintura, y es el tipo de pieza que se limpia los viernes, y hoy es miércoles. Tosi lo limpia de todas formas, y las láminas recuperan su ancho completo, y el zumbido vuelve a lo que era, y los dos hombres se quedan allí un minuto en el ruido y la humedad.

Esto es toda la mañana de la cantera: una máquina cortando piedra a quince centímetros por hora, un hombre escuchándola, y un filtro que necesita limpieza.

## El banco y el bloque

La extracción es la forma más antigua de producción en este libro y la menos indulgente, y vale la pena decir claramente qué la diferencia de una fábrica.

Una fábrica decide qué hacer. Una cantera decide qué puede hacer con lo que la montaña le da. El bloque no se diseña; se encuentra. Se corta libre del banco en tres pasadas --- dos verticales, una horizontal debajo --- y si vale €28,000 o €4,000 o nada en absoluto lo decide lo que hay dentro, lo que nadie puede ver hasta que está fuera. Una fractura, una veta de hierro que se oxidará y manchará, un bolsillo de arcilla: cualquiera de estas cosas convierte un bloque en un montón de escombros en el patio, y los escombros se venden por tonelada a una empresa que hace carbonato de calcio, a un precio que no paga el corte.

Así que la cantera funciona con una aritmética extraña. Está limitada por activos: cuatro sierras, tres bancos, un camino. Es lenta: un corte toma dos días, y la máquina que hace el corte no puede apresurarse sin arruinar el hilo y la piedra. Es pesada: el bloque que sale del banco pesa veinte toneladas y es movido por una grúa que cuesta más por día que la sierra. Y es remota: el sitio está a nueve kilómetros por un camino construido para camiones, y en la cima de ese camino no hay fibra, ni cable, ni vecino.

La lejanía no es un detalle. Es la razón por la que existe este capítulo. Una cantera es una fábrica al final de un camino, y todo lo que la planta moderna da por sentado --- un enlace rápido a un centro de datos, una persona que pueda llegar en veinte minutos, un proveedor que está a una hora de distancia --- es lento, costoso o inexistente. La persona más cercana que puede diagnosticar un cojinete está en Pisa, a una hora bajando la montaña, y el almacén más cercano que tiene la pieza cierra a las cinco.

Esa es la condición bajo la cual se deben tomar las decisiones aquí, y moldea lo que un sistema puede ser. Un sistema que vive en la nube y necesita un enlace es un sistema que queda ciego cada vez que llueve lo suficiente como para derribar la antena, lo que en esta montaña ocurre varias veces al mes. Un sistema que vive en el banco y no necesita nada es un sistema que puede actuar a las 4 a.m. en una tormenta, y no puede saber nada de lo que el resto de la empresa sabe.

El compromiso es el que este libro ha estado construyendo desde la nube privada: poner la percepción y los reflejos en el borde, poner la memoria y el juicio en la nube, y dejar que los dos discrepen con elegancia cuando el enlace está caído. En Cave di Carrara el borde es una computadora industrial sin ventilador en la oficina del sitio, con dos terabytes de disco y una copia del modelo que vigila las sierras. Almacena en búfer cada forma de onda que recopila. Cuando el enlace está activo envía resúmenes y recibe actualizaciones; cuando el enlace está caído sigue decidiendo, y anota qué decidió y por qué, y sube todo cuando el enlace regresa.

El enlace en sí es un router 4G con una antena direccional en el techo de la oficina, apuntando a un mástil en el valle, más un salto de microondas que instaló un propietario anterior y nadie ha reemplazado. En un buen día entrega cuatro megabits y una latencia de doscientos milisegundos. En un mal día no entrega nada durante seis horas. La cantera ha aprendido a tratar la conectividad como un barco trata el clima: no como un servicio que está encendido o apagado, sino como una condición que es buena, mala o imposible, y que debe planificarse en los tres estados.

## Nueve días

La firma de vibración de la sierra 3 cambia el veintiséis de julio, a las 4:12 de la mañana, y lo primero que lo nota es el borde.

La polea principal de la sierra gira a trescientas revoluciones por minuto, y lleva un cojinete del tamaño de un plato de cena. El borde muestra el acelerómetro de la polea veinte mil veces por segundo y calcula un espectro cada diez minutos, y durante once semanas el espectro ha tenido un pico a 87 hercios que se sitúa en 1.2 milímetros por segundo y no se mueve. A las 4:12 el pico está en 1.9. A las 4:22 está en 2.4. A las 4:40 la velocidad general cruza los 4.5 milímetros por segundo, que es la banda de alarma que la planta fijó con su contratista de mantenimiento dos años antes, y el borde hace tres cosas en nueve segundos.

Reduce la tasa de corte en un quince por ciento, que es el único parámetro que se le permite tocar en una sierra, y aumenta el flujo de agua en un diez por ciento, que cuesta casi nada y gana tiempo. Activa la alarma en el panel de la cabina y en el teléfono del capataz de turno, que está en casa en Carrara y no responde. Y escribe una nota que dice, en las propias palabras de la planta, *saw 3 pulley bearing, outer race, rising; cut rate reduced; link down; data buffered.*

El enlace está caído. Lo ha estado desde las 23:40 de la noche anterior, cuando una tormenta llegó sobre la cresta y la antena perdió el mástil. Esta es la sexta interrupción del mes y la más larga. El borde no sabe si la pieza está en stock en Pisa, si la grúa está reservada para el apagón, ni cuánto cuesta si se retrasa la fecha límite del estudio. Sabe una cosa: que el cojinete está fallando y que continuar a la tasa de corte completa convertirá un reemplazo de cojinete en un reemplazo de volante, y actúa en consecuencia, y registra que actuó sin la nube.

Fanti se entera a las 5:55, desde el panel, porque el panel es donde el borde pone sus alarmas y el panel está en la cabina donde está un hombre. Lee las cuatro líneas, mira el bloque, y hace la aritmética que hace un gerente de sitio: un quince por ciento menos en la tasa de corte en un corte de dos días son siete horas, y siete horas en este bloque no es nada, y una polea atascada en medio del corte es un hilo atascado en un canal y un bloque con un golpe y una grúa que tiene que subir por el camino.

«Déjelo en ochenta y cinco», le dice a Tosi. «Y no toque el agua».

A las 11:38 el enlace regresa. El borde sube doce horas de datos almacenados en búfer, y la nube, que ha estado esperando, hace en noventa segundos lo que el borde no pudo: compara el espectro con las once semanas de historia, encuentra el pico de 87 hercios creciendo a un ritmo que coincide con las dos fallas de cojinetes que el grupo ha tenido desde 2019, y le pone una fecha. Nueve días. No «pronto», no «monitorear»: el cuatro de agosto, más o menos un día, con la falla segura y el momento no.

Luego hace el resto del trabajo, que es donde vive realmente el argumento de este capítulo.

La pieza es un cojinete de rodillos esféricos, y el distribuidor local en Pisa tiene uno, porque la otra cantera del grupo en la misma provincia ordenó dos en primavera y usó uno. El agente lo reserva a €3,100 con entrega en diez días, que cae el cinco de agosto, dos días después de la fecha más temprana que permite la predicción, y lo resuelve moviendo la entrega y no la falla: el distribuidor puede tenerlo en Carrara el treinta y uno si va en el camión nocturno desde el distribuidor en Bolonia, lo que cuesta otros €240 y elimina el riesgo por completo.

La grúa es la restricción que nadie fuera del oficio considera. Un bloque de veinte toneladas y un volante que pesa cuatro toneladas necesitan una grúa móvil, y el operador de grúa en Carrara está reservado para las primeras dos semanas de agosto por todas las canteras de la montaña, porque agosto es cuando las canteras cierran y hacen su mantenimiento. El agente reserva la grúa para el cuatro de agosto a las siete de la mañana, que es el primer día del apagón, y la reserva por un día completo en lugar de las cuatro horas que debería tomar el trabajo, porque un cojinete que no sale de su eje es una grúa que tiene que quedarse.

El apagón es la tercera cosa. La cantera cierra durante dos semanas en agosto, del cuatro al dieciocho, y la sierra que se necesita para el bloque del estudio es la sierra que necesita el cojinete. El agente toma el bloque del estudio y otro más de la sierra 3 el dos de agosto, mueve ambos cortes a la cantera asociada en Torano, que tiene una sierra del mismo tamaño y un espacio libre porque su propio apagón de agosto comienza una semana después, y reserva el transporte, que para un bloque de 6.4 metros de largo significa un remolque de plataforma baja y un escolta.

Y la cuarta cosa es el teléfono, que es la parte que mantiene el contrato.

Bianca Sarti dirige el estudio en Milán que encargó el bloque, y tiene un vestíbulo que entregar en septiembre y un cliente a quien le han dicho que la piedra viene. La llaman a las 12:20 del veintiséis de julio, por Fanti, con el resumen del agente frente a él.

«El bloque está bien», dice. «La sierra que lo está cortando no. Estamos moviendo el corte a Torano el dos, y el bloque estará en su patio el nueve de septiembre, que es la fecha del pedido».

«¿Qué le pasa a la sierra?»

«Un cojinete. Le quedan nueve días y lo cambiamos en el apagón, que es cuando cambiamos todo».

«¿Y si falla antes?»

«Entonces falla en una sierra que no está cortando su bloque».

Esa es la frase para la que sirvió toda la mañana. La secuencia tradicional habría hecho que Fanti dijera otra cosa, o no dijera nada, y Sarti se habría enterado en septiembre.

Aquí está lo que escribió el sistema ese día, en dos máquinas en dos lugares.

```
04:12:40  saw 3 pulley: 87 Hz peak 1.2 to 1.9 mm/s; link down since 23:40
04:12:49  action (edge, local): cut rate -15 percent, water +10 percent
04:13:02  alarm to panel and foreman; raw data buffered since 23:40
11:38:20  link restored; buffer uploaded; 11 weeks of spectra compared
11:41:05  diagnosis: outer race, failure 4 Aug +/- 1 day; part reserved EUR 3,100
11:52:30  action: crane booked 4 Aug 07:00, full day, EUR 2,800
12:05:10  action: 2 blocks to Torano 2 Aug; studio date held at 9 Sept
```

Lean la segunda línea contra la cuarta. La decisión que más importó, la que evitó que el cojinete se atascara durante las ocho horas que el enlace estuvo caído, fue tomada por el borde, solo, sin conocimiento de la grúa ni del estudio ni del precio de un bloque. Las decisiones que necesitaban a la empresa —el diagnóstico, la pieza, la grúa, el reencaminamiento, el cliente— fueron tomadas por la nube veinte minutos después de que el enlace regresara. Ninguna máquina pudo haber hecho el trabajo de la otra, y el diseño del sistema es la admisión de eso: el borde posee los reflejos, la nube posee el contexto, y el registro almacenado en búfer es la costura entre ellos.

## Lo que el registro habría esperado

Un MES tradicional en una cantera suele ser un módulo de mantenimiento y un informe de producción, y habría hecho para lo que fue construido: habría esperado.

El monitor de vibración, si lo hubiera habido, habría enviado su alarma al sistema de mantenimiento y abierto una orden de trabajo con prioridad *alta*, y la orden de trabajo se habría quedado en una cola detrás de otras once hasta que un planificador la viera, lo que ocurre los lunes. La alarma habría dicho *saw 3, vibration high*. No habría dicho *bearing, outer race, nine days*, porque esa frase requiere once semanas de historia, un modelo y una comparación con dos fallas anteriores, y el módulo de mantenimiento no tiene nada de eso. Almacena la alarma y almacena la orden de trabajo y almacena el cierre, y entre la alarma y el cierre hay un ser humano con una lista.

La segunda falla es peor, y es la falla del límite. Un sistema tradicional en la cantera está conectado a la red de la empresa, y la red de la empresa está conectada a la nube, y cuando el enlace está caído el sistema es una pantalla con una cruz roja. La tormenta a las 23:40 se habría llevado el monitoreo con ella, y la sierra habría funcionado a tasa completa hasta que la polea se atascara, lo que según la evidencia de la falla de 2019 toma unos seis días desde el primer cambio en el espectro. Seis días de una sierra parada en medio de la temporada, un bloque con un golpe, una pérdida de €28,000 solo en el bloque, y un técnico llevado desde Pisa a tarifas de emergencia un domingo.

La tercera falla es la que cuesta el contrato en lugar del bloque. Un sistema que sabe que un cojinete está fallando pero no para qué sirve el cojinete no puede reencaminar un corte, no puede reservar una grúa en un apagón que está a cuatro semanas, y no puede decirle a un estudio en Milán una frase verdadera en julio. Esos tres actos no son monitoreo. Son decisiones, y requieren que el horario, el proveedor, el calendario y el cliente estén en el mismo lugar al mismo tiempo, que es la definición de lo que este libro ha estado describiendo.

## La aritmética de un cojinete

Los números aquí son lo suficientemente pequeños como para verificarse en el reverso de una nota de entrega, razón por la que vale la pena verificarlos.

El cojinete, la grúa y la mano de obra suman €7,400: €3,100 por la pieza, €2,800 por la grúa y su operador por el día, y €1,500 por los dos ajustadores y las horas extra que conlleva un trabajo de apagón. Ese es el costo total de la intervención, y es un costo programado, en una semana en que la cantera está cerrada de todos modos y los ajustadores estarían en la montaña haciendo otros trabajos.

La falla cuesta más. Una polea atascada arruina el bloque que está cortando, que son €28,000, y detiene una sierra durante seis días mientras se encuentra una pieza y se trae una grúa por el camino. La contribución del sitio es de aproximadamente €23,000 al día en sus bancos, así que seis días son €140,000 de producción que no ocurre, y eso antes de contar el bloque y antes de informar al cliente. Los €28,000 y los €140,000 no son aditivos en un sentido estricto, porque el bloque es parte de la producción, pero el orden de magnitud es correcto y la dirección no tiene duda.

Siete mil cuatrocientos contra ciento cuarenta mil. La intervención cuesta el cinco por ciento de la falla, y ocurre en una semana en que la sierra iba a estar detenida de todos modos.

Hay un quinto número, que no va en la tabla porque no es dinero. Una sierra de hilo que se atasca bajo carga puede lanzar su hilo, y un hilo que se lanza es un hilo a la altura del pecho de un hombre moviéndose a treinta metros por segundo. La cantera no ha tenido una lesión grave por un hilo lanzado en once años, y la razón es en parte que los hombres se paran donde se les dice que se paren, y en parte que las máquinas se detienen antes de llegar a ese punto. Un sistema que predice un cojinete es también, de una manera pequeña y poco glamorosa, un sistema de seguridad, y los hombres en el banco lo saben, razón por la cual nadie discute el quince por ciento.

## Un bloque en Polvaccio

El oficio en esta montaña es más antiguo que cualquier máquina en ella, y la razón por la que un bloque vale €28,000 ha sido la misma durante quinientos años.

Miguel Ángel fue a Carrara él mismo en 1497 para elegir la piedra para la Piedad, y el bloque que eligió provino de una cantera llamada Polvaccio, sobre el pueblo. Tenía veintidós años y el contrato era con un cardenal francés, y la obra terminada, tallada en Roma entre 1498 y 1499, es la única pieza que firmó. El punto de la historia no es la escultura. Es la selección. Un escultor de ese período elegía su propio bloque, en persona, en la montaña, porque el bloque determinaba lo que se podía tallar: una veta en el lugar equivocado, un defecto bajo la superficie, y la figura tendría que ser más pequeña, o más delgada, o abandonada. La piedra era la restricción, y el primer acto del artista era leerla.

El problema de la cantera no ha cambiado en cinco siglos. Lo que ha cambiado es quién lee la piedra. En 1497 era un escultor con un martillo y toda una vida de mirar. Hoy es un hombre con un teléfono y un sistema que ha visto cuatro mil bloques, y la contribución del sistema no es que sea más sabio que el escultor. Es que nunca olvida un bloque, y el escultor olvida todo excepto los que talló.

La segunda historia es más reciente y mucho peor, y trata sobre lo que sucede cuando nadie es dueño de la historia de un activo.

El diecisiete de octubre de 2000, un tren descarriló en Hatfield, al norte de Londres, a aproximadamente ciento quince millas por hora. Cuatro personas murieron y más de setenta resultaron heridas. La causa inmediata fue un riel que se fracturó en un conjunto de agujas, y la fractura había comenzado como agrietamiento de la esquina del calibre —una forma de fatiga por contacto rodante que se comprende bien y puede encontrarse mediante inspección si se sabe dónde buscar. La investigación pública que siguió encontró que el régimen de mantenimiento había sido fragmentado entre el propietario de la infraestructura y sus contratistas, que las inspecciones se habían reducido, y que el conocimiento del estado del activo estaba distribuido entre organizaciones de tal manera que ninguna de ellas podía verlo por sí sola. El propietario de la infraestructura se declaró en quiebra en menos de un año.

La lección no trata sobre trenes, ni sobre negligencia en el sentido ordinario. Es que un activo tiene una historia, que la historia es lo único que predice la falla, y que una historia dividida entre tres organizaciones con tres bases de datos no es una historia. El cojinete de la sierra 3 también tiene una historia: once semanas de espectros, dos fallas anteriores en el grupo, un intervalo de reemplazo, un filtro que se limpia los viernes. Cuando esas cosas viven en un solo lugar, el cojinete anuncia su muerte nueve días antes. Cuando viven en cuatro lugares, la polea se atasca un martes y todos se sorprenden, y la sorpresa es la única parte nueva de todo ello.

A las cuatro de la tarde del cuatro de agosto, la grúa levanta el volante de la sierra 3 y lo coloca en el patio, y los ajustadores extraen el cojinete con un extractor hidráulico que ha estado en la caja de herramientas del grupo desde 2011. La pista está azul y picada, y uno de los rodillos tiene una zona plana del tamaño de una uña. Fanti lo fotografía, y la fotografía pasa al registro junto con el espectro que lo predijo, que es la única forma en que una predicción se convierte en conocimiento.

El bloque para Milán está en Torano, medio cortado, y estará en el patio del estudio el nueve de septiembre.

No toda fábrica es una cantera. Algunas son seis personas en un cobertizo detrás de una casa, con una máquina que costó más que la casa, y un hombre en una feria comercial en Milán cuando la máquina se detiene.
