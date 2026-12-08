# Outbound: infraestructura, secuencia, señales y lanzamiento

Leelo cuando el canal elegido es outbound y hay que montar el envío, ordenar la secuencia y lanzar. La
lista está en `lista.md`, los textos en `mensajes.md`, WhatsApp en `whatsapp.md`, lo legal en
`legal-por-pais.md` y qué hacer cuando los números dan mal en `diagnostico.md`. Los números de esta
referencia son los que usa ZalesMachine en sus campañas, verificados el 7 de octubre de 2026.

## Arrancar liviano o con infraestructura

| | Liviano | Con secuenciador |
| --- | --- | --- |
| Qué es | La casilla del founder con su dominio y LinkedIn a mano | Dominios secundarios, casillas dedicadas, secuenciador de email y de LinkedIn |
| Volumen | Hasta 50 emails por día, por un tiempo | El que den las casillas |
| Cuándo | Todavía no se sabe si el mensaje y el segmento funcionan | El mensaje ya respondió y se quiere escalar, o los seguimientos a mano no dan más |
| Arranca | Hoy | En 2 a 3 semanas (compra, configuración y calentamiento) |

Proponé las dos en paralelo: el usuario valida el mensaje a mano esta semana y compra los dominios hoy,
porque el calentamiento es tiempo y no se acelera. Desde el dominio principal, solo con la lista validada
y mirando el rebote todos los días: la reputación es por dominio, y si se quema van a spam los emails de
toda la empresa ([por qué no escalar desde el dominio
principal](https://www.zalesmachine.com/es/blog/outbound-desde-dominio-principal)).

## La infraestructura de email, con números

| Pieza | Número |
| --- | --- |
| Dominio secundario (variante de la marca, redirige a la web) | Unos USD 14 |
| Casillas por dominio | 2, de USD 3 a 3,5 por mes cada una |
| Envíos por casilla y por día | 20 a 25 en Google, 12 a 15 en Microsoft |
| Calentamiento antes del primer envío | 2 semanas, y no se apaga al lanzar |
| Rotación de dominios | Desde los 3 meses de uso, como máximo a los 5 o 6 |
| Autenticación | SPF, DKIM y DMARC en cada dominio, alineados con el remitente |
| Formato | Texto plano, sin imágenes, con la menor cantidad de links posible |

**La cuenta de capacidad** (a 20 envíos por casilla):

| Dominios | Casillas | Emails por día | Leads nuevos por mes |
| --- | --- | --- | --- |
| 1 | 2 | 40 | unos 220 |
| 8 | 16 | 320 | unos 1.760 |
| 10 | 20 | 400 | unos 2.200 |
| 16 | 32 | 640 | unos 3.520 |

Contactos por pasos de la secuencia da los envíos; envíos dividido casillas por cupo da los días que
tarda. Con más de 15 días, el mensaje del final llega viejo; con más de 40, la infraestructura no
alcanza para esa lista. Cuántos leads hacen falta para el objetivo del usuario sale de `plan-y-canales.md`.

**Lo que exigen Google y Yahoo** desde febrero de 2024, y que desde 2025 se aplica rechazando
mensajes: dominio autenticado y quejas de spam por debajo de 0,3% (recomendado, menos de
0,1%: una queja cada mil mensajes). A quien manda unos 5.000 mensajes por día a cuentas de Gmail le
piden además DMARC y baja en un clic. Que el SPF "pase" no alcanza si el dominio del remitente no
coincide: se ve bien en la casilla propia y falla en la del otro.

**Mantenerla sana:** inventario de casillas (cuál manda, cuál calienta, cuál está apagada), cada casilla
comparada contra las demás de la misma campaña, y la que baja se apaga ese día: seguir mandando desde
una casilla quemada es tirar leads. Los leads se guardan para cuando haya casillas sanas
([reputación de casillas](https://www.zalesmachine.com/es/blog/reputacion-de-casillas-cold-email)).

## La secuencia de email

| Paso | Cuándo | Qué lleva |
| --- | --- | --- |
| Email 1 | Día 1 | Señal o contexto, propuesta de valor del segmento, prueba, pregunta |
| Email 2 | 3 a 4 días hábiles después, en el mismo hilo | Otro ángulo: un segundo dolor o un caso distinto |
| Email 3 | Una semana después | Algo útil sin pedir nada, o una pregunta de sí o no |
| Email 4 (opcional) | Una semana después | Cierre corto: "si no es prioridad, no te escribo más" |

- "¿Viste mi email anterior?" no es un seguimiento. Cada paso se lee solo y trae algo nuevo.
- **Una respuesta frena todo,** aunque sea un no, y en todos los canales.
- Hasta 100 palabras por email, 75 si va a un C-level. Los textos, en `mensajes.md`.
- Horario laboral del país del lead. En Colombia es ley (ver `legal-por-pais.md`).
- Para probar: tres campañas paralelas con un mensaje fuerte cada una, contra el hilo único, con leads
  distintos y midiendo respuestas positivas
  ([seguimientos](https://www.zalesmachine.com/es/blog/follow-ups-outbound-mismo-asunto-o-campanas-paralelas)).

Fuente: [guía para escribir cold
emails](https://www.zalesmachine.com/es/blog/guia-para-escribir-cold-emails).

## LinkedIn

**Cuándo conviene más que el email:** el email del decisor no aparece o rebota; CEO, fundadores y
directorio; universos de pocos cientos de cuentas. Para miles de contactos en mandos medios, email.
LinkedIn gana en porcentaje y el email en cantidad: compará por costo y tiempo por reunión.

| Paso | Cuándo | Qué hace |
| --- | --- | --- |
| Invitación | Día 1 | Sin nota, o con una nota de hasta 200 caracteres que no vende |
| Primer mensaje | 1 a 2 días hábiles después de que acepta | Una observación sobre su empresa y una pregunta |
| Seguimiento 1 | 3 a 4 días hábiles después | Otro ángulo: un caso parecido al suyo |
| Seguimiento 2 | Una semana después | Algo útil sin pedir nada, o una pregunta de sí o no |
| Sin respuesta | | Se corta en LinkedIn: pasa a email o se pausa unos meses |
| Invitación sin aceptar | 2 a 3 semanas | Se retira y la persona sigue por email |

**Límites por perfil:**

| Criterio | Límite |
| --- | --- |
| Invitaciones | 10 a 15 por día (50 a 75 por semana) |
| Mensajes directos | 15 a 20 por día |
| Interacciones totales | Menos de 100 por día |
| Perfil nuevo o inactivo | Diez días de uso manual antes de automatizar |
| Ritmo | Horario laboral del país del lead, con pausas, nunca en ráfaga |
| Freno | Aceptación por debajo de 15%, o más de 700 invitaciones pendientes |

**Decile al usuario la verdad sobre automatizar:** el acuerdo de usuario de LinkedIn (sección 8.2)
prohíbe los métodos automatizados no autorizados para agregar contactos o mandar mensajes, y ninguna
configuración los vuelve permitidos. Se puede hacer todo a mano. Si automatiza, el riesgo es de su
cuenta y se baja operando con esos límites. Para más volumen se suman perfiles de personas reales; los
inventados están prohibidos y se detectan rápido
([LinkedIn outbound](https://www.zalesmachine.com/es/blog/linkedin-outbound-b2b)).

## Coordinar los canales

- La misma persona no recibe email, LinkedIn y WhatsApp el mismo día.
- Si contesta por un canal, se frena el otro.
- **WhatsApp nunca es el primer contacto en frío:** entra con quien ya respondió y dio su número y su OK
  (ver `whatsapp.md`).

## Señales: a quién primero y con qué ángulo

| Señal | Peso | Vence |
| --- | --- | --- |
| Pidió demo o precio, o visitó precios varias veces en la semana | Muy alto | 24 a 48 horas |
| Un usuario o cliente anterior entró a una empresa objetivo | Alto | Días 14 a 45 en el puesto |
| Liderazgo nuevo en el área, o alguien que cambió de rol adentro | Alto | Días 14 a 45 |
| Ronda de inversión, país o producto nuevo | Medio | 2 a 4 semanas desde el anuncio |
| Vacante abierta para el rol que sufre el problema | Medio | Mientras el aviso esté abierto |
| Interactuó con contenido del usuario en LinkedIn, o fue a un webinar | Medio | 1 a 2 semanas |
| Una visita suelta al sitio, apertura sin respuesta | Bajo | No alcanza sola |

- **Recencia:** una señal de esta semana vale bastante más que una de hace un mes; pasados 30 días casi
  no cuenta. Los pesos son una convención para ordenar, no una medición. Si la lista se arma hoy y se carga en tres semanas, la señal caliente ya venció.
- **Apilar:** tres señales o más, contacto a mano el mismo día. Una, en la semana y con ángulo de señal.
  Ninguna, a la campaña fría. Casi cualquier señal reciente y específica funciona y ninguna cubre toda la
  lista: la pregunta útil es cuántas se pueden apilar
  ([señales de compra](https://www.zalesmachine.com/es/blog/senales-de-compra-b2b-con-ia)).
- **La señal define el ángulo, no la primera línea.** Hablá del problema que la señal implica. La
  excepción medida es la vacante, donde nombrar la cantidad y preguntar funciona: "Vi que tienen siete
  vacantes abiertas, ¿cómo las están gestionando?"
  ([vacantes como señal](https://www.zalesmachine.com/es/blog/vacantes-abiertas-senal-de-compra)).
- **El supuesto del mensaje se verifica.** Escribilo en una oración ("este lead ya hace X"). A los que
  muestran la señal, se les afirma; a los que no, se les pregunta, en otra campaña.
- **Retargeting:** primero los que mostraron interés y se callaron, después los que no respondieron.
  Nunca quien dijo que no o pidió la baja. No más de un par de meses para atrás sin verificar que la
  persona siga en la empresa, y cambiando el ángulo, el caso o el canal, no solo el asunto
  ([retargeting](https://www.zalesmachine.com/es/blog/retargeting-outbound-b2b)).

## Por país y por calendario

- **Una campaña por país,** liberada de a poco, y los resultados leídos por país.
- **El registro sale del país del lead:** vos en Argentina y Uruguay, tú en México, Colombia, Chile y
  Perú, sin regionalismos fuertes. Nunca mezclado.
- **Dos o tres casos por mercado:** el prospecto pregunta quién más de su país lo usa.
- **WhatsApp se habilita país por país,** con un número que parezca un celular local.
- **Estados Unidos es otra campaña** y pide bastante más volumen por reunión (ver `plan-y-canales.md`).
- **Diciembre y enero:** pausá el email solo en los días muertos, usá LinkedIn con un saludo sin
  propuesta, prepará en diciembre la campaña de enero con mensaje nuevo y no relances todos los países el
  mismo día ([outbound en las
  fiestas](https://www.zalesmachine.com/es/blog/outbound-b2b-en-las-fiestas-diciembre-y-enero)).

Fuente: [campaña por país](https://www.zalesmachine.com/es/blog/outbound-b2b-latam-campana-por-pais).

## Antes de lanzar: el preflight y los 5 leads

Nueve chequeos. Con uno en rojo, no sale; los avisos se leen con el usuario y se anota cuál se acepta.

| # | Chequeo | No sale si |
| --- | --- | --- |
| 1 | Contexto | Falta el ICP, la persona o la propuesta de valor del segmento |
| 2 | Segmento | Hay leads sin buyer persona o sin tipo de empresa |
| 3 | Exclusión | Queda un cliente, una oportunidad abierta o una baja |
| 4 | Contacto | Hay emails sin validar, o catch-all mezclados con los seguros |
| 5 | Copy | Variables sin resolver, saludos vacíos, "null", datos cruzados entre leads |
| 6 | Legal | Falta lo que pide el país: baja, identificación, horario |
| 7 | Capacidad | La campaña tardaría más de 40 días, o las casillas no terminaron de calentar |
| 8 | Canal | Un dominio sin SPF, DKIM o DMARC; un perfil de LinkedIn con aviso |
| 9 | Muestra | Nadie leyó 5 mensajes reales, con los datos de cada lead |

**La regla de los 5:** se cargan 5 leads, se mira cómo llegan los mensajes de verdad (a quién, con qué
nombre, con qué dato) y recién después va el resto. Cada lanzamiento lo aprueba una persona.

## Qué dejar en `gtm/`

`gtm/preflight.md`, uno por lanzamiento:

```markdown
# Preflight: <campaña> (<fecha>)
Veredicto: SALE / SALE CON AVISOS / NO SALE

| # | Chequeo | Estado | Nota |
| --- | --- | --- | --- |
| 1 | Contexto | | |
(los nueve)

## Avisos aceptados
- <aviso>: lo aceptó <quién>, porque <motivo>

## Los 5 primeros
- Cargados el <fecha>. Qué se vio: <observaciones>
- Resto cargado el <fecha>

## Capacidad
<contactos> x <pasos> = <envíos>; <casillas> x <cupo> = <por día>; <días>
```

## Evitar

- Lanzar sin calentar, o desde el dominio principal a escala.
- Subir el cupo por casilla en vez de sumar casillas.
- Seguir la secuencia después de una respuesta.
- Nombrar la señal como si fuera personalización ("vi que están creciendo").
- Una campaña para "toda Latinoamérica".
- Cargar toda la lista sin haber visto los 5 primeros.
