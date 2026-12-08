# La cuenta y el canal

Leelo antes que cualquier otra referencia, apenas sepas qué vende el usuario, a qué precio y a quién. Acá
se decide si el canal que quiere usar puede pagar su costo y cuál conviene según quién decide la compra. Si
la cuenta no cierra, decilo y proponé el camino que sí: es más útil que armarle una campaña que pierde
plata.

## La cuenta, en cuatro renglones

```
Costo del canal por mes   ÷  reuniones calificadas por mes  =  costo por reunión
Costo por reunión         ÷  tasa de cierre                 =  CAC (costo de conseguir un cliente)
Ticket mensual            ×  meses que se queda             =  LTV (lo que deja un cliente)
LTV                       ÷  CAC                            =  el veredicto
```

Pedile al usuario seis datos. Si no tiene alguno, proponé una hipótesis conservadora y anotala como
hipótesis.

| Dato | Cómo conseguirlo |
| --- | --- |
| Ticket mensual (o total, si es pago único) | El precio que ya cobró o el que va a probar |
| Meses que se queda un cliente | Su historial; sin historial, 12 como hipótesis |
| Herramientas, datos y proveedores por mes | Ver `stack-y-costos.md` |
| **Su tiempo:** horas por semana × 4,3 × costo por hora | La hora vale lo que deja de hacer, nunca cero |
| Reuniones calificadas por mes | El embudo de `plan-y-canales.md`, con el benchmark de su país |
| Tasa de cierre de reunión a cliente | Su historial; para outbound, más baja que la de sus referidos |

## El veredicto

| LTV : CAC | Qué decirle |
| --- | --- |
| Menos de 1 | No cierra: cada cliente cuesta más de lo que deja. Ejecutar mejor no lo arregla. Cambiar de canal o subir el ticket |
| 1 a 3 | Ajustado: funciona, sin margen para errores. Arrancar chico y medir |
| 3 a 5 | Sano. Es la banda donde conviene estar |
| Más de 5 | Muy bueno, y una señal de que el canal aguanta más inversión de la que tiene |

Cuatro reglas para que el número signifique algo:

- **La cuenta tiene que poder decir que no.** Si siempre da que sí, está mal hecha.
- **Un solo eje.** El veredicto sale del LTV sobre CAC. No lo mezcles con lo que cuesta un lead en otro
  canal: una reunión más cara puede valer la pena si está mejor calificada.
- **Cero no es vacío.** Si todavía no cerró ningún cliente, el veredicto es rojo y es información. Si falta
  un dato, el veredicto queda pendiente; no lo completes con optimismo.
- **El peor caso.** Hacé la cuenta con el escenario pesimista del plan y una tasa de cierre conservadora.
  Si cierra ahí, cierra.

Después mirá **la caja**: cuántos meses pasan desde la reunión hasta que firma y en qué mes lo cobrado
alcanza a lo invertido. Un canal puede dar bien en el papel y hundirse porque la plata entra en el mes 9 y
el usuario llegaba hasta el 6.

## Ejemplo resuelto

Un founder en Argentina opera él mismo outbound por email. Paga USD 450 por mes entre herramientas y datos
y le dedica 6 horas por semana, que valúa en USD 30: 6 × 4,3 × 30 = USD 774. Costo del canal: USD 1.224 por
mes. Contacta 1.400 leads nuevos por mes; con una reunión cada 303 leads (email en Argentina, benchmark de
ZalesMachine, febrero de 2025 a octubre de 2026) le daría 4,6, y planifica con 4. Costo por reunión: USD
306. Cierra 1 de cada 8: CAC de USD 2.448.

| Lo que vende | LTV | LTV : CAC | Veredicto |
| --- | --- | --- | --- |
| USD 49 por mes, 12 meses | USD 588 | 0,24 | No cierra |
| USD 300 por mes, 18 meses | USD 5.400 | 2,2 | Ajustado |
| USD 800 por mes, 18 meses | USD 14.400 | 5,9 | Muy bueno |

El costo por reunión es casi el mismo en las tres filas. Lo que cambia es cuánto deja la cuenta.

## Ticket bajo y microSaaS

El costo por reunión no baja porque el ticket sea chico: encontrar, contactar y agendar a un decisor cuesta
parecido venda lo que venda
([outbound con ticket bajo](https://www.zalesmachine.com/es/blog/outbound-b2b-ticket-bajo)).

- **El techo de CAC.** Como regla de arranque, hasta un tercio de lo que deja el cliente. USD 20 por mes
  durante 12 meses deja USD 240: techo de USD 80. USD 49 por mes deja USD 588: techo de unos USD 196. Son
  ejemplos de [cómo vender un microSaaS](https://www.zalesmachine.com/es/blog/como-vender-un-microsaas),
  no datos medidos.
- **Con ese techo, tercerizar o contratar no cierra.** Un retainer de agencia de USD 2.000 a 3.000 por mes
  (precios de octubre de 2026) pide 25 clientes nuevos por mes con un techo de USD 80.
- **Lo que suele quedar** son canales que cuestan tiempo y no plata (SEO y AEO, contenido, comunidades,
  marketplaces de integraciones) y un producto que el cliente pueda probar y pagar sin hablar con nadie.
- **Antes de descartar outbound, mirá si la cuenta vale más de lo que parece:** recompra, varias sedes o
  equipos que compran lo mismo, o empresas que revenden o implementan para otros. Si existe ese tipo de
  cuenta, la lista se arma solo con ellas.
- **Subir el precio es una salida legítima.** Con USD 20 por mes hacen falta 50 clientes para USD 1.000 de
  ingreso mensual; con USD 60, unos 17
  ([cuánto cobrar un microSaaS](https://www.zalesmachine.com/es/blog/cuanto-cobrar-un-microsaas-hecho-con-ia)).
  Ver `founder.md`.

## El canal se elige por quién decide la compra

| Si el que decide es... | El canal es... | Por qué |
| --- | --- | --- |
| Un comité, con compras y varios interesados | Eventos y cámaras, más LinkedIn | La confianza se arma en persona y el ciclo es largo |
| Un director que ya está buscando solución | SEO y AEO | Está buscando el problema ahora |
| Un gerente de área con presupuesto propio | Outbound | Se le llega directo y decide sin comité |
| El fundador o el dueño | Contenido en LinkedIn | Compra por confianza en la persona |
| Todavía no se sabe | Outbound | Es el único que contesta en dos o tres semanas |

## Los cinco canales, comparados

| Canal | Primer resultado | Costo de arranque | Qué hay que tener antes | Cuándo no |
| --- | --- | --- | --- | --- |
| SEO y AEO | 4 a 6 meses | Bajo | Algo que solo el usuario puede escribir | Si necesita clientes este trimestre |
| Contenido en LinkedIn | 2 a 3 meses | Bajo | Una persona dispuesta a poner la cara | Si nadie quiere exponerse |
| Eventos y cámaras | 1 evento | Medio | Presupuesto y alguien que vaya | Si el ICP no se junta en ningún lado |
| Webinars | 3 a 4 semanas | Bajo | Algo que enseñar y cómo convocar | Si no hay cómo llenar la sala |
| Outbound | 2 a 3 semanas | Medio | El mensaje y datos de contacto | Si el ticket no aguanta el costo por reunión |

SEO y contenido componen: cada pieza sigue trabajando meses después. Outbound y eventos rinden rápido y se
cortan el mes que se dejan de hacer. Con caja para seis meses, empezar por uno que compone es mejor negocio
a dos años; si hay que vender este trimestre, outbound.

## Uno, tres meses, con el criterio escrito

- **Un canal.** Tres a la vez no le dan a ninguno los tres a seis meses que necesita. El segundo se suma
  cuando el primero está saturado: más esfuerzo ya no da más resultado.
- **El criterio se escribe antes de arrancar:** plazo, esfuerzo máximo en horas y plata, qué número tiene
  que dar para seguir y qué se va a mirar si no da. Si no está escrito, el día de la evaluación se negocia
  hacia abajo.
- **En la fecha, tres respuestas posibles:** seguir, ajustar una sola cosa con un plazo corto, o cortar.
  Antes de cortar, descartá la ejecución: segmento, mensaje, volumen (con 40 contactos no hay conclusión) y
  las horas que de verdad se le dedicaron
  ([cuándo cortar un canal](https://www.zalesmachine.com/es/blog/cuando-cortar-un-canal-de-ventas-saas-b2b)).
- **Compará canales por costo por reunión con un decisor del ICP,** no por costo por lead: un lead barato
  que no es ICP sale caro
  ([costo por lead B2B](https://www.zalesmachine.com/es/blog/costo-por-lead-b2b)).

## Cuándo no hacer outbound

- Ninguna cuenta compra más de una vez ni compra volumen, y el ticket es bajo.
- La cuenta da menos de 1 en el escenario pesimista.
- Es B2C, o el comprador no se puede identificar por empresa y cargo.
- El mercado entero son pocas decenas de cuentas que ya conocen al usuario: ahí va relación directa y
  referidos.
- No hay nadie con 3 a 5 horas por semana para contestar respuestas el mismo día.

En esos casos proponé el canal de la tabla que sí encaja, o alianzas con quien ya le vende a ese cliente.

## Qué dejar en `gtm/`

Las secciones "La cuenta" y "El canal" de `gtm/estado.md` (el archivo completo está en `SKILL.md`):

```markdown
## La cuenta (escenario pesimista)
- Ticket y meses: USD ... × ... = LTV USD ...
- Costo del canal por mes: herramientas USD ... + tiempo USD ... = USD ...
- Reuniones por mes: ... | Costo por reunión: USD ...
- Tasa de cierre: 1 de cada ... (dato / hipótesis) | CAC: USD ...
- LTV : CAC = ... | Veredicto: ...
- Mes en que se recupera lo invertido: ...

## El canal
- Quién decide la compra:
- Canal elegido y por qué este:
- Responsable:
- Arranque: AAAA-MM-DD | Evaluación: AAAA-MM-DD
- Para seguir tiene que dar:
- Si no da, se mira:
```

## Evitar

- Dejar el tiempo del usuario en cero: el CAC da bárbaro y es mentira.
- Usar la tasa de cierre de los referidos para proyectar outbound.
- Comparar el costo de una reunión contra la primera factura y no contra lo que deja la cuenta.
- Abrir tres canales "para probar".
- Presentar hipótesis como datos: cada número lleva de dónde salió.
- Armar la campaña igual cuando la cuenta dio que no.
