# El contexto de la empresa y el ICP

Leelo cuando en `gtm/` todavía no hay `contexto.md` e `icp.md`, o cuando una revisión semanal manda a
corregir el segmento o el mensaje. Todo lo que sigue (listas, mensajes, contenido, anuncios) sale de acá.

El orden es: **a quién, después qué le decís, después dónde lo encontrás.** Quien empieza por la lista le
manda a su mejor lista la primera versión del mensaje, que siempre es la peor, y la quema.

## De dónde sale

1. **Lo que ya existe.** El proyecto (README, landing, precios, onboarding; el modelo de datos dice quién
   usa qué), la web y lo que el usuario ya publicó.
2. **Tus hipótesis.** Lo que deduzcas de ahí, marcado como hipótesis hasta que el usuario lo confirme.
3. **El usuario.** Confirma, corrige o completa. Lo que dijo él vale más que lo que dice la web.
4. **Sus clientes, si ya tiene.** La lista de clientes con lo que paga cada uno es la mejor fuente del ICP:
   qué tienen en común los que más pagan y los que se quedaron, y qué tienen los que se fueron
   ([cómo revisarlo](https://www.zalesmachine.com/es/blog/revisar-icp-con-primeros-clientes-saas-b2b),
   [cómo segmentar desde ahí](https://www.zalesmachine.com/es/blog/segmentacion-outbound-desde-tus-clientes-actuales)).

Llevá la confianza de cada dato: **alta** si el usuario lo dijo o lo confirmó, **media** si sale de una
fuente que no confirmó, **baja** si lo dedujiste. Lo de confianza baja no se afirma en un mensaje.

## Las rondas

Son las once rondas del cuestionario del GTM OS, condensadas. De a una ronda por vez, de a 3 o 4
preguntas, y **cada pregunta con tu hipótesis armada** y 2 a 4 opciones para elegir o corregir. Si no
contesta, seguí con tu mejor hipótesis y guardala como hipótesis. Las cinco primeras alcanzan para
arrancar una campaña; el resto se completa cuando hace falta.

| Ronda | Qué tiene que quedar escrito |
| --- | --- |
| 1. Producto y modelo | Qué hace en tres líneas que entienda un comprador, el caso de uso más común contado como historia, cómo cobra, el ticket, cuánto dura la venta y cómo es el alta (autoservicio o acompañada) |
| 2. Por qué lo eligen | De 3 a 6 diferencias concretas contra hacerlo a mano, no hacerlo o usar otra cosa; qué gana el cliente en números; qué reemplaza |
| 3. ICP | Los cinco campos de abajo, las exclusiones y dónde se encuentra a esas empresas |
| 4. Personas | Los cuatro roles, con el cargo real de cada uno y lo que le duele a esa persona |
| 5. Mensaje | Los 3 a 5 problemas escritos al nivel "muy específico" y la frase del mensaje |
| 6. Trabas | Las objeciones que más escucha y cómo las responde; qué no hay que prometer |
| 7. Cómo vende hoy | De dónde vinieron los clientes actuales, quién prospecta y quién toma la reunión, qué herramientas ya paga |
| 8. Casos | De 3 a 6 casos con problema, solución anterior y resultado con número; cuáles se pueden nombrar en frío |
| 9. Competencia y señales | Contra quién compite (incluido "seguir como estamos") y qué delata a una empresa en el momento justo |
| 10. Tono y límites | Vos o usted, palabras propias y prohibidas, mensajes que ya funcionaron, qué no mencionar |
| 11. Material y comunidad | Deck, demo y documentos; a quién siguen sus compradores y en qué grupos, cámaras y eventos están |

Si todavía no tiene clientes ni conversaciones, la ronda 5 no se escribe de memoria: sale de escuchar.
Proponele 5 a 10 conversaciones de 25 minutos con preguntas sobre el pasado ("contame la última vez que
esto te complicó la semana", "cómo lo resolvieron ese día", "qué habían probado antes", "qué pasa si
sigue igual") y la pregunta de compra recién al final. "¿Usarías una herramienta que...?" casi siempre
recibe un sí y no prueba nada
([guía de entrevistas](https://www.zalesmachine.com/es/blog/validar-problema-saas-b2b-con-entrevistas)).
Otra fuente gratis: las reseñas de 2 y 3 estrellas de las herramientas que su ICP ya usa describen el
proceso real con las palabras del usuario.

## El ICP es un filtro, no una descripción

| Descripción (no sirve) | Filtro (sirve) |
| --- | --- |
| "Empresas medianas de LatAm que necesitan ordenar sus procesos" | Desarrollo de software, Argentina + Chile + México, 50 a 200 empleados, con equipo de producto propio, que publicaron una búsqueda de QA en los últimos 60 días |

**Los cinco campos:**

| Campo | Cómo se escribe |
| --- | --- |
| Industria | El nombre exacto de la categoría en la fuente donde vas a buscar, no una paráfrasis |
| Geografía | Países, no "LatAm". La sede de la empresa y la ubicación de la persona son datos distintos |
| Tamaño | Rango, y medido en qué: empleados, vendedores, sucursales, facturación |
| Madurez | Qué tiene que tener ya montado para poder comprar |
| **La señal de que tiene el problema** | Lo que distingue a la empresa que lo necesita de la que solo se le parece: busca cubrir el rol que sufre el problema, usa la herramienta que se reemplaza, creció de golpe, abrió un país, cambió a quien decide |

El quinto campo hace la diferencia: sin él, el filtro devuelve toda la categoría, y la mayoría no tiene el
problema ahora.

**Por cada campo, comprobá que se pueda ejecutar:** de dónde sale el dato (un filtro de la base, la web de
la empresa, otra fuente), si es un dato explícito o una inferencia, qué se hace cuando falta (desconocido,
revisión a mano o descarte) y si queda universo suficiente. Un atributo obligatorio que casi nunca se
puede comprobar pasa a ser una pregunta de la primera reunión
([cómo elegir el primer ICP](https://www.zalesmachine.com/es/blog/elegir-primer-icp-saas-b2b)).

**La prueba:** se lo pasás a alguien que no trabaja con el usuario, arma la lista y le da la misma. Si no,
sigue siendo una descripción.

## Los problemas, al nivel que hace responder

| Nivel | Ejemplo |
| --- | --- |
| Genérico | "Pierden tiempo en tareas manuales" |
| Vago | "La gestión de inventario es ineficiente" |
| Específico | "Cargan el mismo dato en el ERP y en la planilla de compras" |
| **Muy específico** | "El encargado de compras exporta el stock los lunes, lo pega en una planilla, cruza a mano contra los pedidos pendientes y arma la orden. Son cuatro horas, y si se equivoca en una fila se quiebra un producto que sí había" |

El último nombra al rol, trae el volumen, nombra la consecuencia y sugiere la solución sin pedirla. Dejá
escritos de 3 a 5 a ese nivel.

## Los cuatro roles

| Rol | Qué aporta | Qué le duele |
| --- | --- | --- |
| El que sufre | El detalle del proceso y el volumen real | El lunes a la mañana |
| El que decide | Si es prioridad y si hay presupuesto | El número que le piden |
| El que influye | Los criterios de compra | Que el proceso cambie mal |
| El que evalúa técnicamente | El permiso para entrar | Que algo falle y sea su culpa |

En una empresa chica, dos roles son la misma persona. El evaluador técnico aparece tarde, tiene veto y no
tiene incentivo de compra: se lo mapea desde el principio (`demo-y-cierre.md`).

Para outbound, no elijas un solo cargo como certeza: **2 o 3 hipótesis de persona** dentro del mismo tipo
de empresa, cada una con su dolor y su mensaje, para comparar. Y escribí el cargo como aparece en las
bases: si el ICP dice "CFO" y la base trae "Chief Financial Officer" o "Gerente de Administración y
Finanzas", ese lead queda afuera o recibe el mensaje genérico
([buyer persona para outbound](https://www.zalesmachine.com/es/blog/buyer-persona-outbound-b2b)).

## El mensaje

> Ayudamos a **[ICP]** a pasar de **[situación A]** a **[situación B]** sin **[objeción clave]**.

Ejemplo: "Ayudamos a distribuidoras de 50 a 200 empleados con ERP propio a pasar de armar la orden de
compra a mano cada lunes a tenerla generada y revisada en 20 minutos, sin cambiar el ERP que ya usan".

Cuatro pruebas: ¿excluye a alguien?, ¿tiene un número o un momento concreto?, ¿se entiende sin saber qué
hace el producto?, ¿lo podría decir igual un competidor? Si la última da sí, es una categoría y no un
mensaje.

## A quién venderle primero

Proponé 2 o 3 segmentos y ordenalos:

- **El que más duele.** Mejor un dolor urgente en un segmento chico que uno tibio en uno grande.
- **El que se puede encontrar.** Si no hay forma de listar a esas empresas y a sus personas, el outbound
  no arranca: otro segmento u otro canal.
- **El que multiplica.** Un segmento donde un cliente trae a otros (estudios contables, agencias,
  integradores) vale más que uno de clientes sueltos.
- **El que paga el esfuerzo.** Con un ticket bajo, cada venta tiene que salir sin llamada o apuntar a
  quien multiplica (`cuenta-y-canal.md`).

## Dos listas que no se mezclan

| | Descarte de ICP | Lista de exclusión |
| --- | --- | --- |
| Qué es | No encaja con lo que se vende hoy | Ya es cliente, es competencia, hay conflicto o pidió no ser contactado |
| Se revisa | Sí, si cambia la oferta | Nunca |
| Dónde vive | En los criterios del filtro | En una lista aparte que se cruza antes de cada envío |

Cuando el usuario resuelve un caso límite (¿entran las de 20 empleados?, ¿Brasil?, ¿el CFO o el
contador?), **anotá la decisión con fecha y motivo.** Si no, el mismo caso se discute en cada campaña y se
resuelve distinto cada vez.

## Qué dejar en `gtm/`

`gtm/contexto.md`:

```markdown
# Contexto de <empresa>            (actualizado: AAAA-MM-DD)
## Qué hace, en tres líneas
## Modelo: cómo cobra, ticket, ciclo de venta, alta
## Por qué lo eligen (3 a 6 diferencias, con número si lo hay)
## Casos y pruebas (cuáles se pueden nombrar en frío)
## Objeciones y cómo se responden
## Competencia y alternativas
## Tono: vos o usted, palabras propias, palabras prohibidas, qué no prometer
## Hipótesis sin confirmar (con el motivo)
```

`gtm/icp.md`:

```markdown
# ICP                              (actualizado: AAAA-MM-DD)
## El filtro: industria | países | tamaño | madurez | señal
## De dónde sale cada campo y qué se hace si falta
## Quién no es cliente (descarte) y lista de exclusión (dónde está)
## Personas: rol | cargos como aparecen en las bases | qué le duele | hipótesis 1, 2, 3
## Problemas muy específicos (3 a 5)
## El mensaje: Ayudamos a ... a pasar de ... a ... sin ...
## Decisiones de casos límite: fecha | caso | decisión | motivo
```

## Evitar

- Un ICP de "pymes de LatAm": no se puede listar ni escribir para eso.
- Copiar la propuesta de valor de la landing sin preguntar: la escribió alguien para otro uso.
- Elegir el segmento por tamaño de mercado en vez de por urgencia y por cómo se lo encuentra.
- Estimar empleados, sede o facturación porque el sitio "parece grande".
- Tomar la cortesía de una entrevista como evidencia de compra.
