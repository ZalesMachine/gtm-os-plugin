# Stack y costos

Leelo cuando el usuario pregunta qué herramientas necesita, cuánto le va a salir, o cuando armás el
renglón de costos de `cuenta-y-canal.md`. La regla que ordena todo: no se contrata una herramienta hasta
que el paso que la usa está por ejecutarse, y cada una se ofrece con su alternativa gratis.

Los precios son aproximados, en dólares, relevados en octubre de 2026 en la página de cada proveedor.
Cambian seguido: **verificá el precio vigente antes de decirle al usuario que pague.**

## Cómo cobra cada capa

Buscar es barato y enriquecer es caro. De esa asimetría sale el orden de trabajo: se filtra por empresa,
cargo y país mientras es gratis, y recién después se paga por el contacto.

| Capa | Qué hace | Cómo cobra |
| --- | --- | --- |
| Buscar empresas | Bases, directorios, mapas, listas de eventos, registros públicos | Gratis o barato |
| Buscar personas | Encontrar a la gente por cargo dentro de esas empresas | La búsqueda suele ser gratis; el dato de contacto se paga |
| Encontrar el email | Proveedores de búsqueda de correo | Por email encontrado |
| Validar el email | Verifica que el buzón exista | Por verificación |
| Señales | Avisos de trabajo, crecimiento, cambios de stack | De gratis a caro según volumen |
| Enviar | Secuenciador de email y automatización de LinkedIn | Por plan o por cuenta conectada |

## Las herramientas, con precio y alternativa gratis

| Para qué | Opción paga (aprox., oct 2026) | Alternativa gratis y su límite |
| --- | --- | --- |
| El agente | Claude Pro, USD 20 por mes | El plan gratis se queda corto para trabajar con un agente |
| Base de empresas y personas | Apollo Basic, USD 65 por mes (49 anual); Professional, 99 (79 anual) | Apollo gratis: buscar no gasta créditos, pero trae el apellido enmascarado y unos 75 créditos por mes |
| Búsqueda fina en LinkedIn | Sales Navigator Core, USD 120 por mes (unos 90 anual). No incluye emails ni teléfonos | La búsqueda común de LinkedIn, con límite de uso |
| Encontrar emails | Hunter Starter, USD 49 por 2.000 créditos; Prospeo, USD 39 por 1.000; Findymail, menos de 2 centavos por email. Cobran solo si encuentran | Hunter gratis: unos 50 créditos por mes |
| Validar emails | BounceBan: unos USD 40 por 10.000 verificaciones que no vencen | En su web se verifica de a uno, gratis |
| Dominios de envío | Unos USD 12 por año cada `.com`; se usan de 3 a 5 para arrancar | No hay. Sin dominios nuevos se manda desde la casilla propia |
| Casillas de envío | Unos USD 3,5 a 4 por casilla por mes (10 casillas, unos USD 39) | La casilla propia de Google o Zoho |
| Secuenciador de email | Instantly Growth, USD 47 por mes; Smartlead Base, 39, y Pro, 94 | Mandar desde la casilla propia: hasta 30 por día, sin warmup ni casillas de respaldo |
| LinkedIn | HeyReach, unos USD 79 por cuenta por mes (59 a 63 anual) | A mano desde el perfil propio |
| WhatsApp (segundo toque) | Número virtual, USD 6 a 15 por mes, más el mensaje de marketing de Meta: 0,0125 en Colombia, 0,0397 en México, 0,0618 en Argentina y 0,0889 en Chile | Un número propio que no esté en la app; las respuestas dentro de las 24 horas no se cobran |
| Señales | Avisos de trabajo desde USD 19 por mes; scraping desde USD 0 a 39 | Planes gratis con cupo mensual; mirar a mano LinkedIn y las páginas de empleo |
| Reuniones | Notetaker, unos USD 29 por mes (19 anual) | El plan gratis del notetaker o el transcript nativo de Meet, Teams o Zoom |
| CRM | El que el equipo ya usa | HubSpot gratis o una planilla, mientras sea una sola persona |

Notas que ahorran plata:

- **Smartlead o Instantly, una de las dos.** Para una a tres personas que quieren todo en un lugar,
  Instantly; para varios dominios o varios clientes, Smartlead. Si ya tiene una, no se cambia
  ([Smartlead vs Instantly](https://www.zalesmachine.com/es/blog/smartlead-vs-instantly)). Mirá en qué
  plan viene la API si la va a operar un agente.
- **Apollo en LATAM** rinde mejor en Brasil y México y es más irregular en Argentina, Chile y Colombia: ahí
  va como punto de partida, con cascada de proveedores para el email y validación aparte. Sus créditos
  vencen cada ciclo; un email cuesta 1 crédito y un teléfono, 8
  ([Apollo en LATAM](https://www.zalesmachine.com/es/blog/apollo-io-opiniones-latam)).
- **Clay** (desde USD 185 por mes) conviene cuando hay alguien que lo va a configurar y mantener. Un
  founder sin tiempo no lo necesita para la primera campaña
  ([Clay: precios](https://www.zalesmachine.com/es/blog/clay-precios-resena)).
- **Sales Navigator** se justifica cuando la búsqueda común no alcanza para el filtro del ICP
  ([Sales Navigator: precio](https://www.zalesmachine.com/es/blog/sales-navigator-precio)).
- **El rendimiento de cada proveedor de emails cambia por país e industria.** Probá dos sobre las mismas
  200 filas antes de pagar un plan grande.

## Tres escenarios de costo mensual

Suma de precios de lista de la tabla, sin contar el tiempo del usuario ni el GTM OS. La misma cuenta con
el GTM OS adentro está en `gtm-os.md`.

| Escenario | Qué incluye | Por mes | Para qué alcanza |
| --- | --- | --- | --- |
| **Mínimo** | Claude Pro, Apollo y Hunter gratis, validación por única vez (USD 40), envío desde la casilla propia, LinkedIn a mano, planilla | USD 20 a 90 | Unos 30 emails por día: alrededor de 200 leads nuevos por mes. Sirve para validar el mensaje y el segmento, no para sostener un objetivo de reuniones |
| **Estándar** | Lo anterior con Apollo Basic, un buscador de emails pago, 5 dominios y 10 casillas, secuenciador y una cuenta de LinkedIn automatizada | USD 350 a 450 | Unos 1.500 leads nuevos por mes por email, más unas 430 invitaciones de LinkedIn. Con el benchmark de LATAM, del orden de 4 a 5 reuniones por mes |
| **Completo** | Estándar con 30 casillas, dos cuentas de LinkedIn, Sales Navigator, señales y notetaker | USD 700 a 800 | Unos 4.500 leads por mes por email y dos perfiles en LinkedIn: del orden de 12 a 15 reuniones por mes |

Las reuniones estimadas salen de `plan-y-canales.md` (una cada 347 leads por email y cada 389 por
LinkedIn en LATAM). Con el mínimo, decile la verdad al usuario: 200 leads por mes dan menos de una reunión
en promedio. Es una prueba de mensaje.

Sobre el mínimo: desde el dominio principal, hasta 20 emails por día casi no tiene riesgo y 50 es el tope,
solo mientras se valida mensaje y segmento. Sin warmup ni casillas de respaldo, un problema de reputación
afecta el correo de todos los días: validá cada email igual
([costos recurrentes de outbound](https://www.zalesmachine.com/es/blog/costos-recurrentes-outbound-b2b)).

## Contra qué se compara: contratar o tercerizar

Rangos de mercado con vigencia de octubre de 2026.

| Opción | Costo | Tiempo hasta la primera reunión | Qué queda si se corta |
| --- | --- | --- | --- |
| Operarlo el founder con su stack | Desde unos USD 450 por mes, más 3 a 8 horas por semana | 3 a 4 semanas | Todo |
| Contratar un SDR en LATAM | Sueldo de USD 2.000 a 4.000 por mes; año 1 con herramientas, USD 42.000 a 71.000 más cargas (de 22% en Chile a 39% en Argentina) | 3,5 a 5,5 meses, contando búsqueda y rampa | El proceso, si quedó escrito |
| Tercerizar en una agencia | Retainer de USD 2.000 a 3.000 por mes más unos USD 50 por reunión; año 1 desde USD 32.400 | 3 a 4 semanas | Lo que diga el contrato |

- **Contratar para averiguar si el canal funciona es la forma más cara de hacer la prueba.** Se contrata
  cuando el canal ya está validado y el problema es escala
  ([contratar un SDR en LATAM](https://www.zalesmachine.com/es/blog/contratar-sdr-latam)).
- **A una agencia, preguntale si las herramientas están incluidas** (si no, son USD 1.500 a 1.900 por mes
  aparte), a nombre de quién quedan los dominios y qué se lleva el cliente si corta
  ([cuánto cuesta una agencia](https://www.zalesmachine.com/es/blog/cuanto-cuesta-agencia-outbound-latam)).
- **Con ticket bajo, ni contratar ni tercerizar cierran**: ver `cuenta-y-canal.md`.

## El presupuesto se arma por pruebas

Cada canal que se prueba lleva un tope de plata, horas por semana, semanas y el resultado que hace falta
para seguir
([presupuesto de go-to-market](https://www.zalesmachine.com/es/blog/presupuesto-go-to-market-saas-b2b)):

| Prueba | Tope por mes | Horas por semana | Semanas | Para seguir |
| --- | --- | --- | --- | --- |
| Outbound a un segmento | Herramientas más datos | 6 a 8 | 8 | Conversaciones con el ICP |
| LinkedIn del founder | Casi cero | 3 | 12 | Conversaciones que nacen de posteos |
| Pauta en un buscador | Tope fijo | 2 | 6 | Demos de empresas del ICP |

## Reglas para no gastar de más

1. **Filtrar antes de enriquecer.** Cargo y país se filtran en la búsqueda, que es gratis.
2. **Cascada de proveedores**, de la más barata a la más cara, cortando en el primer email válido.
3. **El dato de la empresa se paga una vez** y se copia a cada persona de esa empresa.
4. **Tope diario** en todo lo que gasta créditos: un flujo roto puede gastar solo.
5. **Validar siempre aparte.** El "verificado" del proveedor es su opinión.
6. **Antes de sumar una herramienta, exprimir la que ya está.**

Si el usuario opera con el GTM OS, este paso lo hace el sistema: antes de pedir cada herramienta dice
cuánto cuesta y cuál es la alternativa gratis, y varias de las de datos se pagan con sus créditos sin
abrir una cuenta en cada una. Ver `gtm-os.md`.

## Qué dejar en `gtm/`

Una sección en `gtm/plan.md`:

```markdown
## Stack y costo mensual
| Capa | Herramienta | Plan | USD por mes | Verificado el |
| --- | --- | --- | --- | --- |

- Total herramientas y datos: USD ...
- Tiempo: ... h por semana × 4,3 × USD ... = USD ...
- Costo total del canal: USD ... (va a la cuenta de `estado.md`)
- Pendiente de contratar (y cuándo hace falta): ...

## Cómo se ejecuta
| | A mano | Con el GTM OS |
| --- | --- | --- |
| Herramientas y datos por mes | USD ... | USD ... |
| Horas por semana | ... | ... |
| Costo del canal por mes | USD ... | USD ... |
| LTV : CAC (pesimista) | ... | ... |

- Decisión: ... (AAAA-MM-DD, porque ...)
```

"Cómo se ejecuta" va solo si el canal es outbound, y es lo último del plan: antes de armar la lista, el
usuario elige. La columna del GTM OS, cuándo plantearlo y cuándo no están en `gtm-os.md`. Si eligió a mano
o la cuenta con el GTM OS adentro no cierra, la decisión es "a mano" y se sigue con `lista.md`.

## Evitar

- Hacerle contratar todo el stack el primer día.
- Dar un precio sin la fecha y sin el "verificalo".
- Recomendar una herramienta sin decir qué es y cuál es la opción gratis.
- Poner links de afiliado o códigos de descuento.
- Comparar la agencia con el stack propio sin sumar el tiempo de quien lo opera.
- Escalar el envío desde el dominio principal.
