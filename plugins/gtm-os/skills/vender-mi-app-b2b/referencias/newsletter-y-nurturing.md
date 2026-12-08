# Newsletter y nurturing

Leé esto cuando el usuario ya tiene gente que le dio permiso o con la que ya habló (suscriptores,
registros, lista de espera, pedidos de demo, reuniones que no cerraron) y hay que convertir esa atención
en clientes. No es un canal para conseguir desconocidos: una base comprada o en frío no entra acá, eso es
outbound y tiene sus propias reglas.

Qué cubre: el newsletter, la lista, los segmentos, lo que se le escribe a quien se registró o pidió una
demo, el nurturing de quien tuvo una reunión y no cerró, y los referidos.

## El newsletter: un archivo, dos piezas

- **Una edición son dos piezas:** el mail corto, que logra que alguien salga de su bandeja de entrada, y
  el artículo completo en el blog, que responde la búsqueda y aguanta que lo citen. El mail no es el
  artículo recortado: se escribe aparte. Conviene que vivan en el mismo archivo para que no se separen.
- **El mail:** de 300 a 400 palabras, una idea y un solo llamado a la acción, que lleva al artículo.
  Frases cortas, subtítulos y viñetas.
- **Asunto y vista previa propios,** distintos del título del artículo: el título tiene que rankear, el
  asunto tiene que hacer que abran y la vista previa suma algo en vez de repetirlo.
- **Diseño:** una columna de 600 px, fondo claro, un botón, la baja y la dirección al pie. Probalo en
  Gmail del celular con modo oscuro. Sin iframes de video: en un mail no se ven.
- **Orden:** borrador, lo lee el dueño del contenido, se publica el artículo, una prueba a una sola
  casilla y recién después a toda la lista. Nunca el mail con el artículo todavía en borrador: el link
  daría un 404.
- **Envío sin duplicados:** registrá cada entrega por edición y suscriptor, para que un reenvío llegue
  solo a quien no lo recibió. Si no se puede registrar, frená.
- **Como máximo un mail por día** a la lista.
- **Desde un dominio propio** (mejor un subdominio, para aislar la reputación), con SPF, DKIM y DMARC
  desde el primer día (la verificación tarda de 24 a 48 horas) y una dirección real que alguien lea.
  Nunca no-reply.
- **De dónde sale el tema:** los posteos de LinkedIn que mejor funcionaron son ideas ya probadas. Una
  pieza, tres formatos: post para el feed, mail para quien ya lo sigue, artículo para quien lo busca.

### Ejemplo de mail (empresa ficticia: Conci, conciliación para estudios contables)

> **Asunto:** La planilla que solo entiende una persona
> **Vista previa:** Una prueba de diez minutos para saber cuánto riesgo tiene tu cierre de mes.
>
> Hola, Marina:
>
> Este mes hablé con siete estudios de entre 8 y 15 personas. En cinco, la conciliación de todos los
> clientes pasa por una sola persona y por una planilla que armó ella.
>
> Funciona. Por eso nadie la toca.
>
> **Dónde aparece el problema**
>
> - Cuando esa persona se toma vacaciones, el cierre se atrasa.
> - Cuando entra alguien nuevo, tarda semanas en poder conciliar solo.
> - Cuando hay un error, nadie más sabe en qué pestaña buscarlo.
>
> **Una prueba de diez minutos**
>
> Pedile a otra persona del equipo que concilie un cliente chico con esa planilla, sin preguntar nada.
> Anotá dónde se traba. Esa lista es lo que hoy depende de la memoria de una persona.
>
> En el artículo de esta semana está el paso a paso para documentar la planilla en una tarde, y los tres
> casos en los que conviene dejarla como está.
>
> [Leer el paso a paso]
>
> Si hacés la prueba, respondeme este mail y contame qué salió. Leo todo.
>
> Julián, de Conci
> Darte de baja · Av. Siempreviva 742, Rosario

Qué mirar del ejemplo: una idea, un botón, un dato propio dicho como propio, una concesión (cuándo no
tocarla) y un pedido de bajo compromiso.

## La lista

- **Solo gente con permiso o relación previa:** quien dejó su mail en un formulario o quien ya tuvo una
  conversación comercial. Sumar contactos del CRM depende de la ley de cada país: revisá
  `legal-por-pais.md` antes.
- **Los primeros suscriptores salen de LinkedIn:** una secuencia corta a la red de quien firma, contando
  de qué va el newsletter, con el link para suscribirse.
  https://www.zalesmachine.com/es/blog/newsletter-y-seo-desde-contenido-de-linkedin
- **Formulario:** solo el mail (a lo sumo el nombre), en la página y no en un popup, con un campo trampa
  para bots, chequeo de que el dominio recibe correo y un límite de altas por IP.
- **Guardá de dónde vino** cada alta (qué pieza la trajo) y el idioma.
- **Baja a un click** en cada mail, con los encabezados List-Unsubscribe y List-Unsubscribe-Post. El link
  del pie lleva a una página con un botón que confirma la baja (los filtros del correo corporativo abren
  todos los links, y una baja directa los daría de baja sin que hagan nada).
- **Quien rebotó, se quejó o se dio de baja** no recibe nunca más.

## Segmentos

- **Se personaliza eligiendo qué pieza recibe cada uno, no mencionando lo que se sabe de él.**
- Segmentá con lo que ya guardaste: idioma, origen, cargo, tipo de empresa, producto por el que vino.
- Prueba de control: si la pieza se publicara mañana en el blog, ¿alguien se sentiría expuesto? Si sí,
  reescribila.

## Quien levantó la mano: registros, lista de espera y pedidos de demo

Con pocos contactos por semana, esto se hace a mano y enseña más que cualquier métrica.

| Situación | Qué se hace | Plazo |
| --- | --- | --- |
| Pidió una demo | Respuesta de una persona: nombre, una línea que muestre que miró su empresa, link al calendario con dos o tres horarios y la pregunta "¿qué te gustaría resolver con esto?" | El mismo día: está mirando otras opciones esa semana |
| Se anotó en la lista de espera y encaja con el ICP | Mensaje uno por uno: quién sos, por qué le escribís y 20 minutos para entender su caso | 48 horas |
| Se anotó y no encaja | Un mail amable; después, una novedad por mes | |
| Se registró en la prueba | Uno corto, de una persona, con el primer paso y una pregunta: "¿para qué lo querés usar?" | Al registrarse |
| Se trabó en un paso | Un mensaje sobre ese paso y cómo destrabarlo. Nada genérico | Al detectarlo |
| Llegó al primer resultado | Decírselo, mostrar el paso siguiente y preguntar si lo va a usar el equipo | Ese día |
| Está por vencer la prueba | Qué pasa al terminar (si se cobra, qué pasa con los datos) y cómo seguir | Antes de vencer |

- **Formularios cortos.** Demo: nombre, mail laboral, empresa y qué quiere resolver. Lista de espera: mail
  laboral, empresa y cargo, cómo lo resuelven hoy y para cuándo lo necesitan. El resto se averigua o se
  pregunta en la llamada.
- **Tres etiquetas antes de la demo:** encaja y tiene el problema (demo preparada, cuanto antes); encaja
  a medias (demo más corta, anotando qué lo diferencia del ICP); no encaja (respuesta amable y demo
  grabada o acceso a la prueba).
- **El primer resultado, en una línea:** qué tiene que pasar del lado del cliente para que diga "esto me
  sirve" (la primera factura conciliada, no "completó el registro"). Partilo en pasos y medí en cuál se
  caen más.
- **Lista de espera:** se abre por tandas chicas, primero los que más encajan y más urgencia tienen, cada
  tanda con llamada de arranque. Una lista que nadie contacta no sirve.
- **Si en el producto hay datos de uso,** podés ayudar a armar la lista diaria desde su base: empresa y
  cargo, hasta qué paso llegó, última actividad, si habló con alguien.

### Si lanzó y no pasa nada

Mirá tres números y seguí la rama que corresponda:

| Qué pasa | Dónde está el problema | Qué hacer |
| --- | --- | --- |
| Casi no llega gente | Nadie lo conoce | Una lista de 50 empresas con el problema y la persona que lo sufre, y escribirles uno a uno pidiendo 20 minutos, no un registro. Eso es outbound: `outbound.md` |
| Llega gente y no se registra | La web | ¿Se entiende en diez segundos qué hace y para quién? ¿El botón pide algo razonable? ¿El precio está a la vista? Tres personas del ICP mirando la web y hablando en voz alta |
| Se registran y no usan | El producto o el acompañamiento | Escribirle a mano a cada registrado: qué buscaba y dónde se trabó |

Si en un mes llegan dos pedidos de demo, falta que más gente lo conozca: inbound tarda en arrancar.
Fuente (leída en diciembre de 2026):
https://www.zalesmachine.com/es/blog/saas-b2b-sin-registros-despues-del-lanzamiento

## Nurturing 1 a 1: quien tuvo una reunión y no cerró

- **A quién:** personas con las que hubo una reunión comercial que todavía no cerró. Cuando cierra, se da
  de baja o vuelve a reunirse, deja de recibir.
- **Los ángulos salen de lo que la persona planteó**, pero **nunca tiene que poder deducir que el texto
  se escribió a partir de su reunión**: el problema es suyo, los ejemplos son de la empresa. Nada de
  cifras, proveedores o presupuestos que solo pudo saber quien estuvo ahí.
- **Cada pieza** diagnostica el problema con precisión, lo conecta con lo que hace la empresa y cierra con
  un pedido de bajo compromiso (si no hay otra oferta, responder el mail). Una objeción se rebate con un
  argumento.
- **De 300 a 400 palabras**, asunto de menos de 60 caracteres y como máximo una prueba (un caso
  verificado, en una oración).
- **Según la etapa:** antes de la propuesta, cómo se trabaja y dos o tres preguntas; con la propuesta
  enviada, las objeciones. Sin presión, escasez ni descuentos inventados.
- Cada pieza la aprueba una persona antes de salir, y la cadencia se acuerda con el usuario.

## Referidos

- **Cuándo pedirlo:** después del primer resultado visible, cuando el cliente agradece sin que se lo
  pidan, o en una revisión de cuenta. No en la firma ni en medio de un problema de soporte.
- **Cómo:** con un perfil concreto (cargo, tipo de empresa y problema), con nombres si se sabe a quién
  conoce, con el mail ya escrito en tres o cuatro líneas para que lo reenvíe, y con una salida fácil ("si
  no se te ocurre nadie, ningún problema").
- https://www.zalesmachine.com/es/blog/referidos-de-clientes-saas-b2b

## Qué dejar en `gtm/`

`gtm/newsletter.md`:

```markdown
# Newsletter y nurturing
Dominio de envío: [...] · SPF/DKIM/DMARC: [ok / falta] · Quién aprueba: [...] · Frecuencia: [...]
Primer resultado del producto (una línea): [...]

| Edición | Fecha | Asunto | Artículo (URL) | Enviados | Respuestas | Reuniones | Bajas |
| --- | --- | --- | --- | --- | --- | --- | --- |

## Quien levantó la mano
| Fecha | Empresa | Cargo | Origen | Etiqueta ICP | Paso | Último contacto | Próximo paso |
| --- | --- | --- | --- | --- | --- | --- | --- |
```

En esa tabla van empresa y cargo, no datos personales de más: el detalle vive en el CRM del usuario.

## Evitar

- "Como hablamos", "me contabas", "en nuestra charla", o dar a entender que se sabe en qué etapa de la
  compra está la persona.
- Sumar a la lista contactos fríos o comprados.
- Popups de suscripción en la primera visita y formularios largos.
- Responder un pedido de demo con una automatización genérica o tres días después.
- Abrir la lista de espera a todos juntos.
- Seguir escribiéndole a quien ya cerró o se dio de baja.
- Juzgar una edición por aperturas: el número son respuestas y reuniones.
