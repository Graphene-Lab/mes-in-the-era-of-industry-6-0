# Apéndice A --- Un glosario del nuevo lenguaje

El vocabulario del software de fabricación es antiguo, tomado prestado y mal traducido. Este glosario define los términos tal como este libro los usa, en lenguaje sencillo, con el capítulo donde el término cumple su función.

**Agente.** Un sistema de software al que se le asigna un objetivo, lo descompone en pasos, elige herramientas, actúa, observa el resultado y ajusta el plan. En este libro, un agente no es un chatbot con un mensaje más largo. Es un sistema con autoridad dentro de un sobre, una memoria y un registro.

**AgentBridge.** El host y los complementos que hacen que un agente se ejecute dentro de una empresa. Se ejecuta en el hardware propio de la empresa, habla la API de OpenAI a los clientes, expone MCP para la interoperabilidad, responde el teléfono a través de SIP y le da al agente bibliotecas compiladas como herramientas. Es el tema de los capítulos 5, 7, 8 y 11.

**Puerta de enlace de API.** La puerta única a través de la cual un cliente llega a los servicios de un sistema. Es donde se pueden aplicar la identidad, los límites de velocidad y la auditoría una sola vez, en lugar de en cada servicio. Capítulo 13.

**Registro de lo construido.** El registro de lo que realmente se fabricó: materiales, parámetros, máquinas, personas, tiempos, resultados. Es lo que un auditor solicita después del hecho. El MES existe para producirlo; el argumento de este libro es que producirlo no es suficiente.

**ATO (ensamblar por pedido).** Una forma de producción en la que el producto se construye a partir de módulos estándar después de que el pedido del cliente fije la configuración. Capítulo 18.

**B2MML.** Lenguaje de marcado de negocios a fabricación, la implementación XML del vocabulario ISA-95. Es cómo un ERP y un MES pueden intercambiar pedidos, programas e informes sin inventar un dialecto privado.

**Registro de lote (EBR y MBR).** El Registro Maestro de Lote es la receta aprobada y sus instrucciones; el Registro Electrónico de Lote es el registro firmado y continuo de una ejecución de la misma. Capítulo 15.

**BOM (lista de materiales).** La lista de piezas que componen un producto, organizada en niveles. Leída hacia arriba describe el producto; leída hacia abajo dice qué comprar y fabricar. En el trabajo de ingeniería por pedido, pertenece al pedido, no al catálogo. Capítulos 2 y 16.

**Cambio de formato.** El trabajo de mover una línea o máquina de un producto, formato o código a otro. En la producción de alto volumen, es una de las pérdidas controlables más grandes. Capítulo 14.

**Cadena crítica.** Un método de planificación que protege las fechas importantes concentrando el margen en la cadena de tareas dependientes, en lugar de en cada tarea. Capítulo 16.

**Sobre de decisión.** El límite escrito de lo que un agente puede decidir sin preguntar: dinero, tiempo, seguridad, promesa al cliente. Es un documento comercial, no una configuración de software. Capítulos 6 y 27.

**Latencia de decisión.** El tiempo entre el momento en que un dato se vuelve conocible y el momento en que se toma una decisión. Es la cantidad que este libro coloca en el centro de la economía. Capítulo 28.

**Gemelo digital.** Un modelo vivo de la planta, alimentado por la planta, utilizado para probar una decisión antes de pagar por ella. No es una imagen en 3D. Capítulo 24.

**Despacho.** Enviar el siguiente trabajo a una estación, un operador o un centro de trabajo, en el orden que el plan pretende. Capítulo 10.

**ECN (aviso de cambio de ingeniería).** El acto formal de cambiar un diseño, con los documentos, las piezas y las unidades ya en producción alineados. Capítulo 16.

**Computación de borde.** Procesamiento en o cerca de la máquina, para que una decisión pueda tomarse en milisegundos y sobrevivir a un enlace roto con la nube. Capítulos 7 y 9.

**ETO (ingeniería por pedido).** Una forma de producción en la que cada pedido es un proyecto con su propio diseño, BOM, enrutamiento e historial. Capítulo 16.

**Genealogía.** La relación padre-hijo entre materiales, componentes y productos terminados: qué lote fue a qué lote, qué componente a qué unidad. Capítulos 15, 18 y 19.

**Lote dorado.** El lote cuyas condiciones produjeron el mejor resultado, capturado para que las condiciones puedan reconocerse y reproducirse. Capítulo 24.

**Historiador.** La base de datos que mantiene datos de proceso con marca de tiempo durante años, a la frecuencia que la planta los produce. Es una memoria, no un juicio. Capítulos 1 y 9.

**IEC 62443.** La familia de estándares para la seguridad de la automatización industrial y los sistemas de control. Es la referencia para segmentación, zonas, conductos y endurecimiento. Capítulo 7.

**ISA-88 / IEC 61512.** El estándar para el control por lotes: recetas, procedimientos, unidades y el modelo que separa el producto de la planta que lo fabrica. Es la gramática detrás del Registro Maestro de Lote. Capítulo 15.

**ISA-95 / IEC 62264.** El estándar que organiza la fábrica en niveles, desde el proceso en el nivel cero hasta el ERP en el nivel cuatro, con operaciones de fabricación en el nivel tres. Publicado en 2000. Capítulos 1 y 2.

**JWT.** Token web JSON, un token firmado que lleva identidad y permisos. Es cómo un agente puede actuar como usuario de un ERP sin recibir la base de datos. Capítulo 13.

**Interruptor de parada.** El control que detiene la autoridad de un agente de inmediato, sin negociar y sin esperar un apagado ordenado. Es el último de los cinco controles en el Capítulo 27, y el que debe probarse antes de ser necesario.

**Grafo de conocimiento.** Una memoria de entidades y relaciones --- pedido, material, máquina, persona, defecto, documento --- que permite que una pregunta camine de un síntoma a una causa. Capítulo 25.

**Ley de Little.** La relación entre trabajo en proceso, rendimiento y tiempo de ciclo: el trabajo en proceso es igual al rendimiento por el tiempo de ciclo. Convierte un hábito de producción en una promesa aritmética. Capítulos 10 y 28.

**MCP (Protocolo de contexto de modelo).** Una forma estándar para que un modelo alcance herramientas y datos fuera de sí mismo. En AgentBridge es un canal de interoperabilidad, no la arquitectura interna, y en este libro también es un límite de gobernanza: define lo que el agente puede tocar. Capítulos 5 y 27.

**MES (sistema de ejecución de fabricación).** Software que rastrea y documenta la transformación de materias primas en productos terminados, en el nivel tres de ISA-95. El acrónimo se acuñó a principios de los años 1990. Capítulos 1 y 2.

**MES-Tool.** El complemento por empresa que le da al agente manos en los propios formatos de datos, protocolos y documentos de esa empresa. Se construye después de un estudio de la empresa, no antes. Capítulo 8.

**MOM (gestión de operaciones de fabricación).** El nombre colectivo para los sistemas en el nivel tres de ISA-95: MES, sistemas de laboratorio, sistemas de almacén, sistemas de mantenimiento. Es lo que el estándar llama la capa antes de que se convierta en un producto. Capítulo 1.

**mTLS (TLS mutuo).** Una conexión en la que ambos lados presentan un certificado, para que un servicio sepa no solo que el canal está cifrado sino quién está al otro extremo. Capítulo 7.

**OEE (efectividad general del equipo).** Disponibilidad por rendimiento por calidad. Definido por Seiichi Nakajima en 1982 como parte del mantenimiento productivo total. La afirmación de que el 85 por ciento es "de clase mundial" es un mito que vale la pena retirar. Capítulos 10 y 14.

**Bucle OODA.** Observar, orientar, decidir, actuar: la descripción de John Boyd de cómo un piloto de caza, o una fábrica, convierte una situación cambiante en acción más rápido que el otro lado. Capítulo 5.

**OPC UA.** El estándar de comunicación industrial independiente de la plataforma, publicado en 2006 y estandarizado como IEC 62541. Es cómo una planta expone sus datos con un nombre y un tipo, no solo un número. Capítulo 9.

**PLC (controlador lógico programable).** La computadora industrial que cierra el bucle de control en el nivel uno, inventada en 1969 para reemplazar paneles de relés. Es rápida, determinista y deliberadamente limitada. Capítulo 2.

**Complemento.** En AgentBridge, un ensamblado .NET compilado en la carpeta `Tools/` cuyos métodos se convierten en las herramientas del agente. Se carga en el proceso, su interfaz se deriva del código, y se puede agregar mientras el sistema se ejecuta. Capítulo 8.

**RAG (generación aumentada por recuperación).** Un patrón en el que se le da a un modelo una selección de documentos antes de que responda. Es útil, y no es lo mismo que una memoria determinista: la selección es una segunda inferencia, y cuesta tokens y tiempo. Capítulo 5.

**RAMI 4.0.** La arquitectura de referencia alemana para Industrie 4.0, publicada como DIN SPEC 91345 en 2016. Le da a la pila un vocabulario, no una decisión. Capítulo 3.

**Equipo rojo.** Atacar deliberadamente un sistema, o sus reglas, para encontrar el caso en el que falla antes de que lo haga un cliente. Capítulo 27.

**SCADA (adquisición de datos y control supervisorio).** El sistema en el nivel dos que supervisa un proceso y lo presenta a un operador. Es una sala de control, no un tomador de decisiones. Capítulo 1.

**SPC (control estadístico de procesos).** El uso de cartas de control, introducido por Walter Shewhart en 1924, para distinguir un proceso que varía de un proceso que ha cambiado. Capítulo 14.

**Tiempo Takt.** El ritmo impuesto por la demanda: tiempo de producción disponible dividido por la cantidad que el cliente requiere. La palabra alemana para el compás de un metrónomo. Capítulo 14.

**Herramienta.** En este libro, la unidad de capacidad que se le da a un agente: un método, una biblioteca, un permiso. Una herramienta no es un script ni un punto final; es una función que el agente puede llamar y cuyo resultado puede ver. Capítulos 5 y 8.

**UNS (espacio de nombres unificado).** Una capa de nombres y datos coherente entre OT e IT, para que cada señal tenga una ruta y un significado. Capítulo 9.

**WIP (trabajo en proceso).** El material que ha entrado en producción y aún no se ha convertido en productos terminados. Su cantidad es una promesa sobre el tiempo. Capítulos 10 y 17.

**21 CFR Parte 11.** La regulación de los Estados Unidos, emitida en 1997, para registros electrónicos y firmas electrónicas en la fabricación regulada. Es por qué un registro electrónico de lote tiene una pista de auditoría y una firma. Capítulo 15.
