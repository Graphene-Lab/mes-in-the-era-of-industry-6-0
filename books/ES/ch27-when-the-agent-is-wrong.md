# Capítulo 27 --- Cuando el Agente Está Equivocado

El número en la pantalla decía 72.42 milímetros, y la especificación decía 72.00 a 72.30, y el vidrio era 72.02.

Eran las diez menos veinte de la mañana del catorce de mayo, en el extremo frío de la línea de conformación en Vetreria Bosco, y el medidor que mide el diámetro del borde de cada cuarto vaso había estado desviándose durante seis semanas de una manera que ningún medidor admite jamás. El medidor no estaba roto. Estaba midiendo, con precisión, con una constante que había sido correcta en marzo y dejó de serlo en abril, y la constante vivía en el MES como un desplazamiento de calibración, y el desplazamiento de calibración había sido actualizado por un laboratorio en Bérgamo el dos de mayo y enviado a la planta como un certificado, que había llegado por correo electrónico, y que una persona había archivado.

El agente retuvo el lote. Lote 24-0514, setenta y dos mil vasos para una cadena de tiendas de artículos para el hogar, pedido SO-9104, ventana de entrega el quince de mayo. El sobre dice que un lote fuera de tolerancia se retiene, y lo dice en una línea, y la línea había sido escrita en un taller en 2023 por cinco personas que todas acordaron que una planta que envía vidrio fuera de tolerancia a una cadena minorista se lo merece.

La retención era correcta según la regla y equivocada sobre el vidrio. Duró treinta horas y cuarenta minutos, y le costó a la empresa cuarenta y seis mil euros, y se envió dos días tarde, y es la razón por la que existe este capítulo.

## Las Treinta Horas

A las 09:40 el medidor marcó el lote. A las 09:41 el agente detuvo la estación de empaque y bloqueó los palets en la impresora de etiquetas, que es el lugar más barato para detener un palet, porque nada se ha impreso y nada ha salido.

A las 10:10 el extremo frío se detuvo, y esta es la parte que nadie había pensado. Un horno de vidrio no puede detenerse, así que la línea sigue haciendo vasos haya o no dónde ponerlos. El área de despacho contiene aproximadamente un turno de producción. Los palets retenidos estaban en ella, y detrás de ellos los palets que no podían ser etiquetados, y para las diez y diez no quedaba espacio en el piso, y la línea se detuvo con el horno a temperatura, que es el estado más costoso que puede tener una vidriería.

A las 11:00 Elia Gatti, que había llegado a las seis y estaba en su segundo café, dijo la frase a la que la revisión volvería. Se la dijo al líder de turno y a la oficina de calidad, y la dijo de la manera llana de un hombre que ha mirado diez millones de vasos: "El medidor está leyendo grueso. El calibre de paso pasa. Algo anda mal con el medidor".

Tenía razón. El calibre de paso en la estación cinco es un anillo de acero por el que un vaso pasa o no, y había pasado cada muestra toda la mañana, y la muestra era un vaso de cada cincuenta, registrado en una hoja de papel. Nadie tenía razón para no creer al medidor, porque el medidor era el instrumento y el calibre de paso era un hábito, y porque la persona que podría haber conectado los dos estaba de pie en el extremo frío con un portapapeles y ningún canal hacia el sistema.

A las 16:20 del día siguiente, un técnico de calidad a quien el gerente de mantenimiento le había pedido que revisara el medidor, a quien Gatti le había pedido, encontró el certificado en la bandeja de entrada de la oficina de calidad, fechado el dos de mayo, con un nuevo desplazamiento de más 0.02 milímetros donde el sistema tenía más 0.40. El sistema había estado sumando cuatro décimas de milímetro a cada medición durante doce días. El lote se liberó a las 18:10, se reinspeccionó a mano a un ritmo de un vaso de cada diez, y se envió el diecisiete.

Aquí está el registro, tal como se leyó en la revisión.

```
05-14 09:40:12  gauge GD-3 rim 72.42 > USL 72.30; lot 24-0514 held
05-14 09:40:12  confidence 0.91; sources: GD-3 (last 400 readings), spec 72.00-72.30
05-14 09:41:30  action: packing stopped; 62 pallets blocked at label print
05-14 10:10:44  dispatch area full; cold end stopped; furnace at temperature
05-15 16:20:07  certificate 2025-05-02 found: offset +0.02, system holds +0.40
05-15 18:10:00  lot released after 10 percent manual re-inspection; zero rejects
```

Seis líneas, y la cuarta es la que costó el día. El agente no detuvo el extremo frío. La planta detuvo el extremo frío, porque no había dónde poner el vidrio, y la decisión de mantener la línea en funcionamiento no fue de nadie, porque nadie había sido consultado.

La aritmética vale la pena seguirla, porque es la aritmética de cada mala decisión en este libro.

Veinticuatro horas de un extremo frío detenido son 48,000 vasos a €0.42 de contribución, que son €20,160. La reinspección manual de 72,000 vasos, en horas extra, en dos turnos, es €6,900. Dos camiones a tarifas premium para recuperar dos días es €4,300. El crédito del cliente por la ventana de entrega perdida es €12,000, lo cual es generoso de su parte y fue negociado por un director de ventas que no lo disfrutó. Dos cambios de configuración fuera de secuencia, para llenar el horario detrás de la línea detenida, son €2,520. El total es €45,880, y el informe de incidentes lo redondeó a €46,000, que es el número que fue al dueño y el número que este capítulo usará.

## Tres Fallas, Una Misma Forma

El primer instinto de la planta, en la semana siguiente, fue decir que el agente había fallado. No lo había hecho. Había hecho exactamente lo que se le dijo, con un hecho que era falso, y el hecho había sido falso en un sistema que nadie había revisado. Eso es una falla de la información de la planta, y el agente fue el lugar donde surgió, lo cual no es lo mismo que el lugar donde comenzó.

Para ver por qué esa distinción importa, ayuda mirar tres fallas donde el software también estaba haciendo lo que se le dijo, y donde el costo no fue de €46,000.

Entre 1985 y 1987, una máquina de radioterapia llamada Therac-25 lesionó a seis pacientes en Estados Unidos y Canadá, y al menos tres de ellos murieron. La máquina tenía dos modos, un modo de electrones de baja energía y un modo de rayos X de alta energía, y una mesa giratoria que rotaba el objetivo correcto hacia el haz. En ciertas secuencias, cuando un operador editaba la receta rápidamente, el software aceptaba el cambio antes de que la mesa giratoria se hubiera movido, y la máquina entregaba un haz de electrones de alta energía sin el difusor que lo hacía seguro, y el paciente recibía una dosis muchas veces la prevista. La consola mostraba un código, y el código era uno que los operadores habían visto antes, y el propio mensaje de la máquina decía *malfuncionamiento* y luego, en algunas ocasiones, permitía que el tratamiento continuara.

El detalle que convirtió a la Therac-25 en un caso de estudio en lugar de un accidente es que la máquina anterior, la Therac-20, tenía bloqueos de hardware que hacían imposible el mismo error. Los bloqueos se eliminaron de la 25 porque el software ahora lo manejaría. El software había sido escrito para la 20, donde existían los bloqueos, y heredó la suposición sin heredar la protección.

En octubre de 2018 y marzo de 2019, dos aviones Boeing 737 MAX se estrellaron, el vuelo 610 de Lion Air desde Yakarta y el vuelo 302 de Ethiopian Airlines desde Adís Abeba, y murieron 346 personas. El sistema involucrado se llamaba MCAS, y su propósito era hacer que un avión con motores grandes montados hacia adelante se comportara en cabeceo como el avión que reemplazaba. MCAS leía un solo sensor de ángulo de ataque. Cuando ese sensor fallaba, el sistema empujaba el morro hacia abajo, repetidamente, y los pilotos no podían ver lo que lo estaba haciendo, porque no había una luz en la cabina que dijera MCAS, y no habían sido entrenados en ello, y el manual no lo describía. Contrarrestaron con el corte de compensación del estabilizador, como les habían enseñado, y el sistema regresaba.

El primero de agosto de 2012, en el mercado de acciones de Nueva York, un corredor llamado Knight Capital implementó nuevo software en ocho servidores. Siete lo recibieron. El octavo mantuvo una versión antigua, en la que una función que había estado inactiva durante años seguía activa, y la función comenzó a enviar órdenes que nadie había tenido la intención de enviar. En unos cuarenta y cinco minutos, la firma perdió 440 millones de dólares, y no sobrevivió como empresa independiente. La causa no fue un error en el nuevo código. Fue una implementación que tenía un límite, y el límite estaba en el lugar equivocado.

Tres fallas, tres industrias, tres décadas, y una misma forma. En cada una de ellas, un sistema recibió autoridad que las personas a su alrededor no podían ver, no podían verificar y no podían recuperar a tiempo. Los bloqueos de la Therac se eliminaron porque se dijo que el software los cubría. La autoridad del MAX estaba oculta para los pilotos que tenían que volarlo. El entorno de prueba de Knight y su entorno de producción estaban separados por un hábito en lugar de por un muro.

La forma tiene un nombre en la literatura de seguridad, y el nombre no es *error de software*. Es *autoridad sin visibilidad*. Un sistema puede estar equivocado, y un sistema equivocado que una persona puede ver es un incidente; un sistema equivocado que una persona no puede ver es una catástrofe, porque la competencia de la persona, que es la última línea de defensa, no tiene con qué trabajar. El operador de la Therac vio un código y no tuvo forma de saber qué significaba. El piloto del MAX vio un avión que se inclinaba hacia abajo y no tuvo forma de saber por qué. El ingeniero de Knight se fue a casa creyendo que ocho servidores tenían el nuevo código.

La retención de Vetreria Bosco es la más leve de las cuatro y la más instructiva, porque nada estaba oculto y nadie murió. El agente dijo lo que estaba haciendo, por qué y con qué confianza. La falla fue que la confianza era sobre la medición y no sobre el instrumento, y que la planta no tenía forma de poner la frase de un hombre — *el calibre de paso pasa* — en el mismo lugar que el número.

## Los Cinco Controles

La revisión tuvo lugar el veintiocho de mayo, en la sala de reuniones junto a la oficina de ventas, con cinco personas: Ferrero, Gatti, Bianchi, el gerente de mantenimiento y el ingeniero que había construido el modelo. Duró dos horas y cuarenta minutos, y produjo cinco cambios, y son los cinco controles que este libro defenderá por el resto de su vida.

![Diagrama](../../assets/diagrams/d22-governance.ES.svg)

El primero es el sobre, que es la lista de lo que el agente puede decidir solo. No cambió en su principio y cambió en una cláusula. Un lote ya no puede ser retenido por un solo instrumento. Una retención requiere corroboración: una segunda medición, de un instrumento diferente, dentro de los sesenta minutos, y si el segundo instrumento no está de acuerdo, la retención se convierte en una decisión humana y la línea sigue funcionando mientras se toma. La cláusula no costó nada escribirla y habría ahorrado €46,000, que es la definición de un buen control.

El segundo es la regla de las dos llaves, que es la lista de lo que necesita una persona. Cualquier acción con un costo superior a €5,000, cualquier acción que detenga la línea por más de una hora, y cualquier acción que toque una promesa al cliente ahora requiere una segunda llave: un humano nombrado, notificado dentro de los quince minutos, que puede aprobar, modificar o rechazar. La regla no es un veto al agente. Es un requisito de que una decisión con un precio grande tenga a dos personas dentro, que es lo que la planta ya hacía para una transferencia bancaria y nunca había hecho para una línea detenida.

El tercero es el registro de decisiones, que es lo que el agente debe poder explicar. El registro ya existía. Lo que cambió es lo que debe contener: las fuentes, con marcas de tiempo; la confianza, y sobre qué es la confianza; las alternativas que se consideraron y por qué se rechazaron; y cualquier disenso humano, registrado como disenso y no como ruido. Ese último punto es el que más le importó a la revisión, porque la frase de Gatti a las once había sido la respuesta correcta y no había dejado rastro. La planta ahora tiene un botón en la caja de vidrio que escribe un disenso en el registro, con un nombre y una hora, y el agente debe reconocerlo antes de actuar sobre el mismo tema nuevamente.

El cuarto es el interruptor de apagado, que es cómo detenerlo. Había uno, en el sentido de que el líder de turno tenía la autoridad para anular al agente, y falló de la manera en que estas cosas fallan: la autoridad era real, el botón era un elemento de menú tres niveles profundos en una pantalla que el líder de turno no usaba, y nadie lo había practicado. Ahora es un botón físico junto a la terminal del MES, rojo, etiquetado en italiano, y hace una cosa: pone al agente en modo solo asesoramiento por el resto del turno, sin discusión y sin confirmación. La planta lo practica dos veces al año, un martes, durante cuatro minutos, como practica la alarma de incendios.

El quinto es la revisión, que es cómo la planta aprende. Una vez al mes, durante una hora, cinco personas miran las diez decisiones con la confianza más baja, cada retención y cada anulación, y hacen una pregunta: ¿fue esto correcto? El presidente no es el ingeniero que construyó al agente, porque un hombre no puede auditar su propio modelo, y las actas van al dueño, quien las lee, que es la única razón por la que cualquier otra persona las toma en serio.

## Lo que el Agente Debe Mostrar

Los controles son el esqueleto. Lo que los hace funcionar es una propiedad que la industria llama observabilidad, y que un gerente de planta llamaría poder ver el funcionamiento.

Tres cosas deben ser visibles para cada decisión, y la retención de Vetreria Bosco falló en las tres de la misma manera.

Las fuentes: qué instrumento, qué registro, qué documento, con una marca de tiempo e identificador. El registro del agente decía *GD-3, últimas 400 lecturas*, lo cual era cierto e insuficiente, porque no decía que la constante de calibración adjunta a GD-3 era un registro con una fecha, y que la fecha era anterior al certificado en la oficina de calidad.

La confianza: 0.91, que sonaba como un número fuerte y era una declaración sobre la dispersión de las últimas cuatrocientas lecturas. No era una declaración sobre si el instrumento estaba diciendo la verdad, y el agente no tenía vocabulario para esa distinción, porque nadie se lo había dado. Una confianza que no dice de qué está segura es un número que se halaga a sí mismo.

Las alternativas: qué más se podría haber hecho. Volver a medir con el calibre de paso. Preguntar al laboratorio. Esperar una hora. El agente no consideró ninguna de ellas, porque ninguna era una herramienta que tuviera.

Ese último punto es donde un protocolo que la mayoría de las plantas nunca han oído se convierte en un instrumento de gobernanza. El Protocolo de Contexto de Modelo, publicado en noviembre de 2024, es una forma de declarar lo que un agente puede tocar: cada capacidad es un servidor con un nombre, un alcance y una credencial, y el agente solo puede llamar a lo que se le ha dado. En Vetreria Bosco, el historiador está expuesto de solo lectura, el sistema de etiquetado está expuesto con un permiso de retención, y los registros de calibración son un tercer servidor que el agente no tenía hasta junio, razón por la cual no miró. El límite no está en el mensaje ni en un documento de política. Está en la lista de servidores, que una persona puede leer, y que dice en lenguaje sencillo lo que el agente puede hacer y, por omisión, lo que no puede.

El protocolo no hace que un agente sea seguro. Hace que la pregunta sea posible de hacer. Una planta que no puede enumerar las herramientas que su agente puede llamar no puede responder la única pregunta que un regulador, un auditor o un líder de turno asustado hará: ¿qué puede hacernos?

El último instrumento es el equipo rojo. Una vez por trimestre, dos personas que no construyeron el sistema pasan un día tratando de hacer que haga algo malo: un certificado falso, un registro obsoleto, un correo electrónico plausible, un sensor que reporta un número que es internamente consistente y externamente falso. El ejercicio en Vetreria Bosco en septiembre produjo cuatro hallazgos, tres de ellos menores, y uno que importaba: el agente aceptaría un certificado de calibración de cualquier remitente, porque el certificado era un documento y el documento era un hecho. Ahora acepta uno de dos direcciones nombradas y verifica el certificado contra el registro del laboratorio.

## La Objeción

La objeción no es que el agente estuviera equivocado. Es que la respuesta al error fue agregar seis reglas, un botón, una reunión mensual, un protocolo y un equipo rojo, y que un sistema que necesita todo eso es un sistema que se ha vuelto más lento que lo que reemplazó.

Hay una versión de esta objeción que es correcta, y es la versión donde los controles se aplican a todo. Una retención que requiere dos instrumentos, una segunda llave, un canal de disenso y una revisión es una retención que toma una hora, y si cada decisión en una planta tomara una hora, la planta se detendría. La respuesta es que los controles no son uniformes. Se gradúan por el precio de estar equivocado, que es el mismo principio que el sobre y el mismo principio que la escalera de autonomía. Un ajuste de velocidad de extracción del cuatro por ciento durante nueve minutos necesita un registro y nada más. Una retención en un lote de cliente necesita un segundo instrumento y un nombre. Una decisión de detener el horno necesita tres personas y una firma.

La segunda versión de la objeción es la honesta, y viene de Gatti, en el pasillo, después de la revisión. "¿Entonces se supone que debo confiar en él de nuevo?"

No lo es, y el capítulo sería deshonesto si fingiera lo contrario. La confianza no es el mecanismo, y una planta que funciona con confianza en un sistema simplemente ha movido el problema. El mecanismo es que el error está acotado, visible y reversible: acotado por un sobre que dice lo que el agente no puede hacer, visible en un registro que una persona puede leer en un minuto, reversible por un botón rojo que se ha presionado en un simulacro. La planta no decidió confiar en el agente. Decidió que un sistema que puede estar equivocado de una manera que es visible, registrada y corregible dentro de una hora es una mejor apuesta que un sistema cuyos errores están distribuidos entre hábitos y nunca se escriben.

Hay una cosa más que decir, y es la cosa que la revisión dijo en voz baja y no puso en las actas. En los tres años antes del agente, la planta tuvo dos envíos defectuosos causados por el mismo medidor y el mismo juicio humano: un lote liberado que debería haber sido retenido, encontrado en el cliente, acreditado. Ninguno de ellos produjo una reunión, porque ninguno fue culpa de nadie en particular, y una falla que pertenece a todos es una falla que no pertenece a nadie. El error del agente produjo una revisión de dos horas, cinco controles y un equipo rojo. Eso no es una razón para estar equivocado. Es una razón para preferir un error que deja un documento.

Ferrero mantuvo al agente. Lo mantuvo con condiciones, y dijo la frase que he escuchado de cada gerente de planta que ha tomado esta decisión y nunca de uno que no lo ha hecho: "Si lo apagamos, volvemos a tener razón por accidente".

Estar equivocado tiene un precio. También lo tiene ser lento, y el precio de ser lento se paga todos los días, en pequeñas cantidades, por personas que nunca ven la factura. El próximo capítulo pone ambos en la misma hoja de cálculo e intenta sumarlos.
