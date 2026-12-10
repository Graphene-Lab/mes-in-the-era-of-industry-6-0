# Apéndice C --- Los Primeros Noventa Días

Una planta que decide pasar de un MES que registra a un agente que decide no comienza con una orden de compra. Comienza con un estudio, y el estudio es barato, y es la única parte del proyecto que no se puede recuperar si se hace mal. Este apéndice es la versión más breve y honesta del método. Está escrito para la persona que tendrá que ejecutarlo.

## Las diez reglas

1. **Estudia la empresa antes de elegir la herramienta.** Una planta que fabrica dos mil vasos por hora y una planta que fabrica una máquina cada tres meses no necesitan las mismas decisiones, y por lo tanto no necesitan el mismo software.
2. **Inventa las decisiones, no los datos.** Para cada decisión: quién la toma, con qué frecuencia, con qué información, cuánto tiempo lleva y cuánto cuesta cuando se retrasa. La lista suele tener entre cuarenta y ochenta elementos. Es la especificación real.
3. **Elige tres decisiones para el primer sobre.** Deben ser frecuentes, medibles, reversibles y costosas cuando se retrasan. Un cambio de producto, una re-secuenciación, un retención de calidad. No un gasto de capital, no un bloqueo de seguridad, no un contrato con el cliente.
4. **Escribe el sobre en una página.** Dinero, tiempo, seguridad, promesa al cliente. Lo que el agente puede hacer, lo que necesita una segunda llave, lo que está prohibido. Si no cabe en una página, no es un sobre; es un manual de políticas.
5. **Construye la herramienta más pequeña que pueda actuar.** Un plugin, los formatos propios de la empresa, las tres decisiones. Resiste el documento de requisitos de cuatrocientas páginas; congela a la empresa en el momento del estudio.
6. **Ejecuta en modo sombra durante al menos dos semanas.** El agente decide, un humano actúa, y las dos decisiones se comparan. El primer desacuerdo es el documento más valioso que el proyecto producirá.
7. **Mide la decisión, no el software.** Tiempo desde el evento hasta la decisión, tiempo desde la decisión hasta la acción, costo de la acción, costo del contrafactual. Si los números no se mueven, el proyecto no ha comenzado.
8. **Dale el sobre al líder de turno, no al agente.** La autoridad informal del líder de turno es donde vive el conocimiento real de la planta. Si el agente lo amenaza, la planta derrotará al agente en silencio.
9. **Mantén a un humano en el bucle para las excepciones.** El agente escala lo que no puede decidir. La lista de escalamiento es un documento vivo; revísala cada mes.
10. **Revisa en el día noventa, y está dispuesto a retirar una decisión del sobre.** La autonomía se gana y se puede retirar. Una planta que no puede retirarla no ha diseñado gobernanza; ha diseñado una dependencia.

## El estudio, en una semana

**Día uno.** Recorre la planta con el gerente de producción. Haz una pregunta en cada estación: ¿qué decides aquí y qué necesitas para decidirlo? Escribe las respuestas con las palabras de la planta, no con palabras de software.

**Día dos.** Siéntate con el planificador durante un ciclo de planificación completo. Observa lo que el sistema propone y lo que el planificador cambia. Cada cambio es una decisión que el sistema no pudo tomar, y cada cambio es un candidato para la herramienta.

**Día tres.** Siéntate con el gerente de calidad y el planificador de mantenimiento. Pide las últimas diez no conformidades y las últimas diez paradas no planificadas. Para cada una, reconstruye la línea de tiempo: ¿cuándo apareció la primera señal, cuándo alguien se dio cuenta, cuándo se tomó la decisión, cuánto costó.

**Día cuatro.** Lee los datos. No los tableros: las etiquetas, los protocolos, el historiador, las tasas de muestreo. Cuenta cuántas etiquetas tienen un propietario, una unidad y un significado. El número suele ser más bajo de lo que la planta espera, y determina el tamaño de la integración.

**Día cinco.** Escribe el inventario de decisiones y el primer sobre. Presenta ambos al gerente de la planta y al propietario en una hora. Si no están de acuerdo con el inventario, el inventario está mal, porque ellos conocen la planta y tú no.

## Los tres mensajes que inician una planta

El primer mensaje es una pregunta: *¿Qué está tarde y por qué?* Enseña al agente a leer la cartera de pedidos, el programa y la planta, y produce una respuesta que un humano puede verificar contra lo que ya sabe.

El segundo mensaje es una propuesta: *¿Qué harías?* Pide una decisión, con alternativas y costos, sin la autoridad para actuar. Este es el modo sombra en su forma más pura, y es donde se prueba el sobre.

El tercer mensaje es una instrucción: *Hazlo, y dímelo.* Es la primera transferencia de autoridad, y debe darse para una decisión, durante una semana, con una revisión al final. Si la revisión es buena, el sobre crece. Si no, la decisión vuelve a un humano y la razón se escribe.

## La tarjeta de puntuación del piloto

Seis números, medidos antes del piloto y al final del mismo, en las mismas unidades y de la misma fuente. Si un número no se puede medir antes del piloto, no se puede reclamar después.

| Medida | Lo que cuenta | Objetivo típico |
| :--- | :--- | :--- |
| Latencia de decisión | Minutos desde la primera señal hasta la decisión, para las tres decisiones en el sobre. | Reducir a la mitad |
| Retrabajo y desecho | Unidades o kilogramos por mil, con los códigos de razón sin cambios. | Reducir del 10 al 20 por ciento |
| Cumplimiento del programa | Órdenes terminadas en la fecha prometida, sin una anulación manual. | Aumentar de 5 a 10 puntos |
| Horas extra | Horas pagadas fuera del plan, por causa. | Estable o a la baja |
| Escalamientos | Decisiones enviadas a un humano, por razón, por semana. | Estable o a la baja, nunca cero |
| Anulaciones | Decisiones que un humano revirtió, con la razón. | A la baja, y cada una revisada |

Las dos últimas son las que dicen la verdad. Un piloto sin escalamientos tiene un sobre demasiado estrecho o un registro incompleto. Un piloto sin anulaciones tiene o un agente muy bueno o una planta que ha dejado de verificar.

## La reunión de revisión

Noventa minutos, cinco personas, una página. La página tiene los seis números, las tres decisiones, las anulaciones y los escalamientos. La reunión responde cuatro preguntas, en este orden.

1. ¿Qué decisión tomó el agente mejor de lo que lo habríamos hecho nosotros, y cuál es la evidencia?
2. ¿Qué decisión tomó peor, y qué aprendimos sobre el sobre?
3. ¿Qué decisión debería pasar al sobre a continuación, y cuál debería salir?
4. ¿Qué dejó de hacer la planta, y quién lo notó?

La cuarta pregunta es la que predice si el cambio sobrevivirá. Una planta que ha dejado de hacer algo --- dejó de imprimir el informe de turno, dejó de llamar al técnico a las tres de la mañana, dejó de conciliar dos hojas de cálculo --- ha cambiado un hábito, y un hábito cambiado es la única prueba de que un sistema ha sido adoptado. Una planta que ha agregado un sistema y no ha cambiado nada ha comprado un tablero con una suscripción.

## Las preguntas para hacerle a un gerente de planta

- ¿Cuáles tres decisiones, si se hubieran tomado cuatro horas antes, habrían ahorrado más dinero el año pasado?
- ¿Qué sabes a las 6:40 de la mañana que el sistema no sabe?
- ¿Qué informes imprimes, firmas y archivas, y quién los lee?
- Cuando la línea se detiene, ¿quién decide qué hacer y cómo lo saben?
- ¿Qué promesa al cliente romperías antes que romper una regla de seguridad?
- ¿Qué nunca dejarías que un sistema decidiera, incluso si tuviera razón siempre?
- ¿Quién en esta planta perderá autoridad si esto funciona, y qué ganará?

La última pregunta es la que decide el proyecto. La tecnología es la parte fácil. La transferencia de autoridad es el trabajo, y se hace una decisión a la vez, en público, con un registro y una razón.
