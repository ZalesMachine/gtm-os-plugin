# Diagnóstico: cuando los números dan mal

Leelo en la revisión semanal, cuando el usuario pega sus números, o cuando dice "la campaña no
responde". Tu trabajo es decirle qué está roto y qué cambiar primero, con sus números al lado de la
referencia. Nunca diagnostiques sin datos: si falta uno, pedilo. Y nunca empieces por el copy: es lo más
fácil de cambiar y casi nunca es la causa.

Qué números pedirle, contra qué benchmark compararlos y cómo dejar escrita la semana está en
`revision-semanal.md`: este archivo empieza cuando ya tenés los números y uno da mal.

## Primero: ¿hay que frenar hoy?

| Métrica | Bien | Aviso | Frenar |
| --- | --- | --- | --- |
| Rebote | Menos de 2% (con lista validada, 0,2% a 1%) | 2% a 3% | Más de 3%: pausar hoy |
| Quejas de spam | Menos de 0,1% | 0,1% a 0,3% | Más de 0,3% |
| Bajas | Menos de 0,5% | 0,5% a 1% | Más de 1%: el ICP o el mensaje está mal |
| Aceptación en LinkedIn | Más de 30% | 15% a 30% | Menos de 15%: parar y revisar la lista |
| Invitaciones pendientes | Menos de 500 | 500 a 700 | Más de 700: retirar las viejas |

Si algo está en "frenar", eso va primero y el resto del diagnóstico espera.

## El orden de sospecha

Una tasa de respuesta que cae tiene tres causas que dan el mismo número: el dominio está quemado, la
lista está mal o el mensaje es malo. Revisá en este orden y parate en la primera que falle:

1. **Reputación.** Compará cada casilla contra las demás de la misma campaña. Si una rinde la mitad con
   el mismo texto y la misma lista, es esa casilla: se apaga. Si caen todas, el problema está en lo que
   comparten.
2. **Lista.** ¿Se validó antes de mandar o después del rebote? ¿Los catch-all están aparte? ¿El dominio
   de cada email coincide con el de la empresa de la persona? ¿Qué cargos contestaron?
3. **Segmento.** ¿Cada segmento (cargo, industria, tamaño) recibe una propuesta de valor pensada para
   él, o todos el mismo mensaje? Un CFO compra control; un jefe de ventas, pipeline.
4. **Variables.** Buscá mensajes con un campo vacío o con un dato que no corresponde ("una empresa de
   201-500 employees"). Pedile al usuario 5 mensajes tal como salieron.
5. **Recién ahí, el copy.** El supuesto del mensaje ("este lead ya hace X"), ¿se cumple en la lista?

Fuente: [por qué una campaña de outbound no
funciona](https://www.zalesmachine.com/es/blog/por-que-una-campana-de-outbound-no-funciona).

## Síntoma, causa y qué cambiar

| Síntoma | Causa probable | Qué mirar | Qué cambiar |
| --- | --- | --- | --- |
| Cero respuestas, ni negativas | Los emails van a spam | SPF, DKIM y DMARC; calentamiento; respuestas por casilla | Apagar las casillas malas y mandar desde otras sanas. Con casillas nuevas suelen aparecer respuestas que antes no llegaban |
| La respuesta cae de una semana a otra, mismos envíos | Una casilla o un dominio se degradó | Cada casilla contra sus compañeras | Apagarla ese día y guardar los leads |
| Rebote arriba de 3% | Lista sin validar, o validada hace meses | Fecha y estado de validación | Pausar, revalidar todo, sacar catch-all |
| Bajas o quejas altas | Segmento equivocado o tono agresivo | Quiénes se dan de baja: cargo e industria | Corregir el ICP antes de mandar más |
| Responden, pero "no soy yo" o derivan | Filtro de cargos flojo | Cargos de quienes contestaron | Las tres listas de cargos (`lista.md`); pedir la derivación en el último paso |
| Responden cargos que no se parecen entre sí | El decisor no está definido | Persona del ICP | Volver a `gtm/icp.md` |
| Respuesta baja y pareja en todas las casillas | Segmento o mensaje | Si todos reciben el mismo texto; el supuesto | Partir en segmentos; afirmar donde hay señal y preguntar donde no; una sola pregunta fácil |
| El volumen parece estable y las reuniones caen | La secuencia se llenó de seguimientos | Primeros mensajes por semana | Cargar leads nuevos |
| Semanas sin agendar con todo "bien" | La lista se terminó | Leads sin empezar | Ampliar de a una palanca (`lista.md`), no subir el volumen |
| Aceptación baja en LinkedIn | Perfil flojo o lista con perfiles inactivos | Foto, titular, actividad; a quién se invita | Arreglar el perfil; probar sin nota; pasar los inactivos a email |
| Aceptan y no responden | El primer mensaje vende | El texto | Una observación y una pregunta |
| Positivas que no llegan a reunión | Se contesta tarde | Horas hasta la primera respuesta | Alerta y respuesta en menos de 2 horas (`respuestas.md`) |
| Muchas ausencias | Reunión lejana o sin recordatorio | Días entre agendar y reunión | Agendar cerca y mandar recordatorios; no se arregla con más leads |
| Reuniones que no avanzan | No decide, no es ICP, o el mensaje prometió otra cosa | Cargo de quien asistió, si era ICP, por qué no avanzó | Corregir filtro o promesa. Si eran del perfil, el problema está en el cierre |

## Las cinco métricas de cada semana

| Métrica | Qué dice | Si está mal, dónde mirar |
| --- | --- | --- |
| Tasa de respuesta | Si el mensaje llega y le habla a alguien | El orden de sospecha |
| Respuesta a reunión | Si se le escribe a quien corresponde y se contesta a tiempo | Lista, cargos, velocidad |
| Reunión a cierre | Si el producto resuelve lo prometido | La demo y el ICP |
| Ciclo de venta | Cuánta caja hace falta para aguantar | El proceso de compra del cliente |
| Baja de clientes por mes | Si el problema dolía de verdad | El producto, no el canal |

Cinco, no quince. Una tasa de respuesta baja no se arregla mandando más.

## Cambiar de a una cosa

- **Una variable por prueba,** con la misma lista partida en dos y en las mismas fechas. Si cambia el
  mensaje, es una campaña nueva.
- **Se mira la respuesta positiva,** no la total: los "no me interesa" inflan.
- No compares entre remitentes ni entre mercados: pesan tanto como el texto.
- Guardá la cohorte de quienes agendaron: cargo, país, tamaño, texto y paso de la secuencia. Sin eso, la
  campaña siguiente arranca de cero.

## Cuando ya se rompió

- **Emails a spam:** parar, revisar autenticación, bajar el volumen a la mitad y subir de a poco durante
  dos semanas. La reputación mira lo reciente, así que mejora cuando lo malo sale de la ventana. Los
  leads se guardan para casillas sanas. Si el texto habla de plata, pagos o transferencias, revisalo
  también.
- **Rebote alto:** revalidar toda la lista antes de volver a mandar.
- **Cuenta de LinkedIn restringida:** apagar toda automatización, dos semanas de uso manual, contestar
  lo abierto y volver de a poco. La restricción suele durar una semana y no se acorta retirando
  invitaciones.
- **Semanas flojas:** bajar es mejor que apagar. Menos leads nuevos, mismas respuestas atendidas,
  casillas calientes. Volver a prender una campaña lleva de 3 a 4 semanas.

## Cortar, ajustar o seguir

El criterio se escribe antes de arrancar, en `gtm/plan.md`: plazo, esfuerzo máximo y qué tiene que
pasar para seguir. A la fecha, tres respuestas: sigue, se ajusta una cosa, o se corta. Antes de culpar
al canal, descartá segmento, mensaje, volumen (con 40 contactos no hay conclusión) y el tiempo que el
usuario le dedicó de verdad. La cuenta de valor del cliente contra costo se rehace con datos reales (ver
`cuenta-y-canal.md`) ([cuándo cortar un
canal](https://www.zalesmachine.com/es/blog/cuando-cortar-un-canal-de-ventas-saas-b2b)).

## Evitar

- Reescribir el mensaje antes de mirar reputación y lista.
- Subir el volumen para compensar una tasa baja.
- Contar respuestas automáticas como respuestas, o reuniones agendadas como realizadas.
- Cambiar segmento, mensaje y canal a la vez.
- Cortar a la segunda semana, o no cortar nunca.
- Decirle al usuario que "va bien" sin un número al lado.
