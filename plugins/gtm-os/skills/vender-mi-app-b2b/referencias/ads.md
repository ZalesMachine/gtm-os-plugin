# Publicidad paga

Leé esto cuando el usuario pregunta por anuncios (Google Ads, LinkedIn Ads, Meta Ads) o quiere "prender
pauta para ver qué pasa". Casi siempre la respuesta para una app B2B recién hecha es "todavía no", y tu
trabajo es decirlo con el motivo y proponerle qué hacer antes. Cuando sí corresponde, armá con él una
prueba chica, con tope y fecha.

La postura de este archivo es la de ZalesMachine (artículo publicado, leído en diciembre de 2026):
https://www.zalesmachine.com/es/blog/publicidad-paga-saas-b2b-temprano
ZalesMachine no opera campañas de anuncios y no tiene un método propio de Meta ni de Google. La última
sección reúne práctica general del mercado y está marcada como tal.

## La postura, en corto

Para un SaaS B2B sin clientes, no se arranca por publicidad paga. Los anuncios compran atención; no
arreglan un mensaje que no funciona. Sirven cuando el usuario ya sabe tres cosas: a quién le vende, qué
mensaje hace que esa persona responda y qué pasa cuando alguien hace click. Si no las sabe, cada peso en
anuncios compra una respuesta que podría conseguir más barata hablando con 20 personas.

**La excepción:** su comprador ya busca en Google una solución al problema, con palabras concretas. Ahí
una prueba chica de búsqueda puede ir antes, o en paralelo con las conversaciones.

## Qué tiene que estar resuelto antes de gastar

Revisá los cuatro contra `gtm/`. Si falta uno, la prueba no se arma: se resuelve ese punto.

| # | Qué | Cómo se ve cuando está | Si falta |
| --- | --- | --- | --- |
| 1 | El ICP y el comprador | Industria, tamaño, país y cargo escritos como filtro | La segmentación queda librada al algoritmo. `contexto-e-icp.md` |
| 2 | Un mensaje probado | Ya funcionó en conversaciones o en mensajes directos | Inventar el mensaje en el anuncio es una prueba cara. Probalo antes por contacto directo |
| 3 | Dónde aterriza el click | Una página que dice para quién es, qué resuelve y qué hacer ahora | Mandar el tráfico a la home no sirve |
| 4 | Alguien que atienda | Si lleva a una demo, se contesta el mismo día. Si lleva a una prueba, alguien mira los registros | Los leads se enfrían. `newsletter-y-nurturing.md` |

## Cuándo sí y cuándo no

| Situación | Qué decirle |
| --- | --- |
| Sin clientes, sin mensaje probado | No todavía. Tiempo y plata a hablar con compradores |
| Sin clientes, pero hay búsquedas claras del problema en su país | Una prueba chica de Google Ads de búsqueda, en paralelo |
| Categoría nueva que nadie busca | Búsqueda no: no hay demanda que capturar. Contacto directo |
| Con revenue: sabe qué cliente se queda y cuánto vale | La pauta suma volumen sobre un mensaje que ya funciona. Se mide costo por cliente que paga, más que por registro |
| Ticket bajo, donde el outbound no cierra la cuenta | Puede ser parte del camino, junto con contenido y SEO. Hacé la cuenta en `cuenta-y-canal.md` antes |
| Quiere "ver qué pasa" | Sin tope ni criterio, se va la plata y no aprende nada |

**Qué plataforma.** Hacé la pregunta al revés: ¿su comprador lo va a encontrar buscando, o lo tiene que ir
a buscar?

- **Lo encuentra buscando:** Google Ads de búsqueda. Lo primero es ver qué términos usa el comprador y si
  alguien los busca en su país.
- **Hay que ir a buscarlo, por cargo y tamaño de empresa:** LinkedIn Ads. Funciona mejor para que lo
  conozcan que para cerrar una demo con el primer click. Antes de pagar, probá el contacto directo.
- **Meta Ads:** puede servir si el comprador es fácil de identificar fuera de LinkedIn, como dueños de
  pymes o profesionales independientes. Para cargos dentro de empresas medianas o grandes, primero
  LinkedIn o búsqueda.

## La prueba chica

| Regla | Detalle |
| --- | --- |
| Un solo objetivo | Registros de prueba o reuniones. Uno |
| Un solo segmento | El ICP más claro, en un país |
| Un presupuesto que pueda perder | No hay un número que sirva para todos: depende del país, del cargo y de la competencia por esas palabras. Es "lo que pueda perder sin que le cambie el mes". No inventes un monto |
| Un plazo cerrado | Por ejemplo, cuatro semanas |
| El criterio, escrito antes | Qué tiene que pasar para seguir: "al menos N demos de empresas del ICP". El número lo pone él según su ticket |

**Qué se mira al final:** cuántas personas del ICP llegaron, cuántas avanzaron y cuánto costó cada una.
Clicks e impresiones son contexto.

**Si no llegaron personas del ICP,** el problema suele estar en el segmento o en el mensaje. Subir el
presupuesto no lo arregla.

Ejemplo (hipotético, del artículo): un SaaS de control de viáticos para empresas de 100 a 500 empleados en
Chile pauta en LinkedIn a gerentes de finanzas. En un mes llegan registros, casi todos de empresas chicas
o de gente que no decide. El founder pausa y le escribe directo a 60 gerentes de finanzas con el mismo
mensaje: contestan ocho y agendan tres. Vuelve a los anuncios dos meses después, con el mensaje que
funcionó en esas respuestas.

## Cómo se mide: costo por reunión con el ICP

El costo por lead mide la entrada, no el resultado: un lead barato que no es del ICP sale caro. Compará
todos los canales con el mismo criterio.

| Canal | Qué cuenta como entrada | Qué se compara |
| --- | --- | --- |
| Pauta | Formularios | Costo por reunión con un decisor del ICP |
| Eventos | Tarjetas y escaneos | Lo mismo, con viaje y stand incluidos |
| Outbound | Respuestas positivas | Lo mismo |
| Contenido y SEO | Visitas y registros | Reuniones que llegan por ahí, en un plazo más largo |

Pauta y eventos funcionan mientras se paga, y la conversación es con quien hizo click o pasó por el
stand. El outbound elige a quién le habla antes de gastar.

**Si los leads de pauta bajan,** separá la causa antes de tocar creativos otra vez:

| Causa | Cómo se ve en los datos | Qué hacer |
| --- | --- | --- |
| Audiencia gastada | La misma gente ve el anuncio muchas veces y el costo por lead sube mes a mes | Renovar audiencia o descansar |
| La oferta atrae al que no compra | El volumen se sostiene, pero pocos tienen el cargo o la empresa buscada | Cambiar la oferta y el formulario |
| Menos gente buscando | Bajan volumen y calidad a la vez | Ningún creativo lo da vuelta: hace falta un canal que no dependa de que lo busquen |

Fuente (leída en diciembre de 2026): https://www.zalesmachine.com/es/blog/costo-por-lead-b2b

## El presupuesto, con tope y pregunta

La pauta entra en el mismo presupuesto que el resto, con las horas del founder contadas (un canal "gratis"
que come 15 horas por semana puede salir más caro que uno pago).

1. El techo es lo que puede gastar en tres a seis meses sin que el resultado cambie su capacidad de seguir.
2. Dos o tres pruebas como mucho.
3. Cada prueba, con tope, fecha y la condición para seguir escrita antes.
4. Revisión mensual: lo que cumplió, sigue o crece; lo que no, se corta o se ajusta una vez.

| Prueba | Costo tope por mes | Horas por semana | Semanas | Para seguir necesito |
| --- | --- | --- | --- | --- |
| Outbound a un segmento | Herramientas y datos | 6 a 8 | 8 | Conversaciones con el ICP |
| LinkedIn del founder | Casi cero en plata | 3 | 12 | Conversaciones que nacen de posteos |
| Pauta en un buscador | Tope fijo | 2 | 6 | Demos de empresas del ICP |

Fuente (leída en diciembre de 2026):
https://www.zalesmachine.com/es/blog/presupuesto-go-to-market-saas-b2b

## Configuración: práctica general, no método de ZalesMachine

Si después de todo lo anterior el usuario arma la prueba, esto es lo que conviene cuidar. Son prácticas
habituales del mercado; las plataformas cambian seguido, así que verificá cada punto en la documentación
oficial antes de afirmarlo.

**Google Ads (búsqueda)**
- Palabras de alta intención: la categoría, el problema, la comparación ("alternativa a [herramienta]") y
  la marca.
- Concordancia de frase o exacta al principio, y una lista de palabras negativas desde el día uno
  ("gratis", "curso", "empleo", "qué es"), ampliada con el informe de términos de búsqueda.
- Un grupo de anuncios por intención y una landing por oferta, que repita las palabras de la búsqueda y
  tenga una sola acción.
- Medir conversiones de verdad (el formulario o la reunión agendada) y devolverle a la plataforma qué
  leads llegaron a reunión. Sin eso, la puja automática optimiza para formularios baratos.

**LinkedIn Ads**
- Segmentar por cargo, tamaño e industria según el ICP, y excluir a los clientes actuales.
- Se pueden promocionar posteos de personas desde la cuenta de la empresa: usá los que ya funcionaron
  orgánicos.

**Meta Ads**
- Retargeting primero: visitantes del sitio y de la página de precios.
- Los formularios dentro de la plataforma traen leads flojos: sumá una o dos preguntas que califiquen
  (tamaño de empresa, cargo).
- Pocos conjuntos de anuncios con presupuesto suficiente, en vez de muchos que no aprenden.

**En todas:** UTM en cada link y el origen guardado en el CRM, para saber qué campaña trajo cada reunión.

## Qué dejar en `gtm/`

`gtm/ads.md`, solo si se arma la prueba:

```markdown
# Prueba de publicidad paga
Antes de gastar: [x] ICP  [x] Mensaje probado en [dónde]  [x] Landing [URL]  [x] Quién atiende: [...]

Plataforma: [...] · Objetivo único: [...] · Segmento y país: [...]
Tope: [monto] · Desde [fecha] hasta [fecha]
Para seguir necesito: [...]

| Semana | Gasto | Leads | Del ICP | Reuniones con el ICP | Costo por reunión con el ICP |
| --- | --- | --- | --- | --- | --- |

Decisión al cierre: [sigue / se ajusta una vez / se corta] · Motivo: [...]
```

Si la respuesta fue "todavía no", anotá en `gtm/estado.md` qué falta de los cuatro puntos y cuándo se
vuelve a mirar.

## Evitar

- Recomendar pauta a quien no tiene mensaje probado, o darle un presupuesto "típico" inventado.
- Prender anuncios sin tope, sin fecha y sin la condición para seguir.
- Medir por costo por lead o por click.
- Subir el presupuesto cuando no llega gente del ICP.
- Mandar el tráfico a la home, o a un formulario que nadie atiende en el día.
- Prometer en el anuncio algo que la landing o el producto no cumplen.
- Presentar la sección de configuración como método de ZalesMachine.
