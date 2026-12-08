# Outbound: email, LinkedIn y WhatsApp

## La lista

1. **Empresas del segmento**, no personas sueltas. Calificalas contra el ICP antes de buscar contactos:
   cada empresa que no es cliente posible y llega a la campaña cuesta datos, envíos y reputación.
2. **Afuera los que no van:** clientes actuales, conversaciones abiertas, competidores y los que pidieron no
   recibir más mensajes.
3. **Las personas:** en cada empresa, el cargo que decide y, si hace falta, el que sufre el problema.
   Filtrá por cargo con una lista de incluir y otra de excluir (juniors, pasantes, áreas que no tienen que
   ver), y asigná a cada persona su "persona" del ICP: el mensaje cambia según quién lo recibe.
4. **El contacto:** buscá el email (y el teléfono si vas a usar WhatsApp) y **validá cada email antes de
   mandar**. Los "catch-all" (dominios que aceptan cualquier dirección) van aparte o no van: son la causa
   habitual del rebote alto.

## La infraestructura de email

- **Nunca desde el dominio principal.** Comprá dominios parecidos (variantes del nombre con otra
  terminación) y redirigilos a la web. Si se queman, la web y el mail del equipo siguen sanos.
- **Varias casillas por dominio**, con nombre y foto de personas reales del equipo.
- **SPF, DKIM y DMARC** en cada dominio. Un solo registro SPF, DMARC que no se quede en `p=none` para
  siempre.
- **Calentamiento:** una casilla nueva no manda en frío hasta dos semanas después de empezar el warmup, y
  el warmup no se apaga cuando arranca la campaña.
- **Cupos conservadores** por casilla y por día:

| Canal | Cuenta | Cupo diario |
| --- | --- | --- |
| Email | Casilla de Google | 20 a 25 |
| Email | Casilla de Microsoft | 12 a 15 |
| LinkedIn | Invitaciones | 10 a 15 |
| LinkedIn | Mensajes directos | 15 a 20 |
| LinkedIn | Interacciones totales | menos de 100 |

- **La capacidad:** contactos × pasos = envíos; envíos ÷ (casillas × cupo) = días que tarda la campaña.
  Con más de 15 días, el copy del final llega viejo; con más de 40, la infraestructura no alcanza.
- **Mientras calientan los dominios**, se puede arrancar a mano: desde la casilla del founder, de a 20 o 30
  por día, y por LinkedIn.

## LinkedIn

- Perfiles de personas reales del equipo, completos y con actividad. Una cuenta nueva o dormida arranca
  con unas semanas de actividad manual antes de automatizar nada.
- Invitación con una nota corta o sin nota (probá las dos), y el primer mensaje recién cuando acepta.
- Retirá las invitaciones pendientes viejas: con demasiadas acumuladas, LinkedIn limita la cuenta.
- El contenido del mismo perfil sube la aceptación: quien recibe la invitación mira el perfil y sus posts
  (ver `contenido-linkedin.md`).

## WhatsApp

En LatAm es donde se cierran las conversaciones. Usalo para seguir a quien ya respondió por email o
LinkedIn, para confirmar una reunión o para retomar a quien dejó de contestar. Con un número de empresa,
mensajes cortos y una pregunta concreta. En frío y en volumen, no: se bloquea el número y daña la marca.

## La secuencia

- **Email:** 3 o 4 pasos en 2 a 3 semanas. El primero hace el trabajo; los siguientes suman un ángulo
  nuevo, no "te escribo de nuevo".
- **LinkedIn:** invitación, mensaje al aceptar y un seguimiento.
- **Multicanal:** mismo segmento por email y LinkedIn, con mensajes distintos, y WhatsApp cuando hay
  respuesta.
- Cada lanzamiento lo aprueba una persona: ver una muestra de los mensajes reales, con los datos de cada
  lead, antes de cargar todo.

## Señales de compra: a quién primero

Una señal cambia **cuándo** y **con qué ángulo** escribirle a alguien. Ordená la lista por señales, no por
orden de llegada:

| Señal | Por qué convierte | Cuándo contactar |
| --- | --- | --- |
| Un usuario o cliente anterior se cambió de empresa | Ya confía en el producto | Entre los días 14 y 45 en el puesto nuevo |
| Liderazgo nuevo en el área (menos de 90 días) | Mandato de resultados rápidos | Entre los días 14 y 45 |
| Visita a páginas de intención (precios, comparativas, demo) | Está evaluando | En 24 a 48 horas |
| Cambio de herramienta o de stack | Proyecto abierto, dolor fresco | Mientras dura la transición |
| Expansión: ronda, país o producto nuevo | Presupuesto y urgencia | 2 a 4 semanas después del anuncio |
| Contrataciones o recortes en el área | Presión para hacer más | Mientras el aviso está abierto |

- Una señal caliente vence en días: si la lista se arma hoy y se carga en tres semanas, ya no vale.
- Varias señales juntas van el mismo día; una sola, en la semana; ninguna, a la campaña fría.
- **La señal define el ángulo, no la primera línea.** "Vi que están contratando" lo reciben todos. Hablá
  del problema que esa señal implica, sin nombrarla.
- Medí la tasa de respuesta por señal: es lo único que justifica seguir buscándola.

## Antes de lanzar

- La lista sin clientes, sin competidores, sin bajas y con los emails validados.
- El copy sin variables vacías ni datos cruzados entre leads (revisá una muestra).
- La capacidad alcanza para el volumen en el plazo.
- Las cuentas sanas (ver los umbrales en `metricas.md`).
