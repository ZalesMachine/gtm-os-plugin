# El plan: del objetivo al volumen

Leelo cuando la cuenta ya cerró (`cuenta-y-canal.md`) y hay que traducir "quiero X clientes" a cuántas
personas contactar por mes, por qué canal, con cuánta infraestructura y en qué plazo. Los números de base
son los del benchmark publicado por ZalesMachine; cuando el usuario tenga 300 leads contactados o más, sus
propias tasas reemplazan al benchmark.

## El benchmark: cuántos leads hacen una reunión

Campañas reales de ZalesMachine a LATAM, medidas **por lead contactado** (no por mensaje), del 10 de
febrero de 2025 al 7 de octubre de 2026. Fuente y definiciones:
[benchmark de outbound B2B en LATAM 2026](https://www.zalesmachine.com/es/blog/benchmark-outbound-b2b-latam-2026).

| País | Email: responde | Email: leads por reunión | LinkedIn: acepta | LinkedIn: responde | LinkedIn: leads por reunión |
| --- | --- | --- | --- | --- | --- |
| Argentina | 6,0% | 303 | 36,3% | 11,8% | 393 |
| México | 4,0% | 367 | 22,3% | 7,2% | 366 |
| Chile | 4,5% | 561 | 36,6% | 10,8% | 408 |
| LATAM (todos) | 4,7% | 347 | 29,5% | 8,9% | 389 |
| Estados Unidos | 2,0% | 1.682 | 12,7% | 2,3% | 1.856 |

Cómo leerlo:

- **"Responde" incluye las negativas.** En email, una de cada cinco respuestas es un interesado (20,5%), y
  el 30% de los interesados termina en reunión. En LinkedIn agenda el 15% de los interesados: la charla es
  más informal y cuesta más llevarla a una fecha.
- **El 25% mejor de las campañas** llega a 6,5% de respuesta por email, 38,4% de aceptación en LinkedIn y
  35,3% de respuesta entre los que aceptan. Es el techo razonable, no el punto de partida.
- **En LinkedIn**, una de cada tres personas que acepta responde, y se agenda una reunión cada 115
  conexiones aceptadas.
- **Email y LinkedIn terminan parecidos por lead** y rinden más juntos: LinkedIn abre la conversación y el
  email la formaliza.
- **Estados Unidos pide 4,8 veces más leads** por reunión, por los dos canales. Diez reuniones por mes por
  email son unos 3.500 leads en LATAM y unos 17.000 en Estados Unidos.
- **Las reuniones se cumplen:** 94,5% de asistencia, y el 88,4% se presentó y era del ICP. Sale de agendar
  solo con quien pidió la reunión.
- **WhatsApp como segundo toque** (con quien ya respondió y dio su OK): 69% lee y 17,7% responde. Dato
  preliminar, 260 leads desde septiembre de 2026. Nunca como primer contacto en frío.
- **Colombia, Perú y el resto** no tienen fila propia por tamaño de muestra: usá la fila de LATAM. Para
  Colombia hay una señal chica: el email trajo casi todas las reuniones
  ([leads B2B en Colombia](https://www.zalesmachine.com/es/blog/generacion-de-leads-b2b-colombia)).

## El embudo inverso

Se arranca por el final y se divide hacia atrás. Las tasas de reunión a cliente son del usuario; si no las
tiene, hipótesis conservadoras y anotadas como tales.

```
Ingreso nuevo que quiere por mes   ÷  ticket                       =  clientes nuevos
Clientes nuevos                    ÷  tasa de cierre               =  reuniones hechas
Reuniones hechas                   ÷  0,945 (asistencia)           =  reuniones agendadas
Reuniones agendadas                ×  leads por reunión (tabla)    =  leads nuevos a contactar por mes
```

Tres escenarios, siempre: **base** con la fila del país, **pesimista** con 33% más de leads por reunión
(la tasa a tres cuartos) y **optimista** con 20% menos. Es una convención para planificar, no una
medición. La cuenta de `cuenta-y-canal.md` se hace con el pesimista.

**Y una línea más, la conservadora:** unos 870 leads por reunión por email y unos 1.270 por LinkedIn, para
cualquier país de LATAM. La tabla de arriba suma todos los leads de todas las campañas, y ahí pesan más
las cuentas que mejor rinden. La empresa típica necesita más leads que ese promedio: esos dos números son
la mediana entre empresas, y según a quién le escriba puede ser menos o bastante más. El GTM OS planifica
con esa mediana para un perfil parecido al del usuario, y por eso su número suele salir más alto que el
base de este plan. Para Estados Unidos no hay línea conservadora: la diferencia es todavía mayor.

No dimensiones las casillas con la conservadora. Usala para dos chequeos: que el universo alcance también
con ese volumen, y qué da la cuenta del paso 1. Si con la conservadora la cuenta baja de 1, decíselo así:
"el plan cierra si rendís como el promedio publicado; con el resultado de una empresa típica, no".

### Ejemplo resuelto

Un SaaS de USD 500 por mes quiere 1 cliente nuevo por mes en México y estima cerrar 1 de cada 4 reuniones.
Necesita 4 reuniones hechas, que son 4,2 agendadas (4 ÷ 0,945); la tabla usa 4 para que la cuenta se
siga fácil.

| | Pesimista | Base | Optimista |
| --- | --- | --- | --- |
| Leads por reunión (email, México) | 489 | 367 | 294 |
| Leads nuevos por mes | 1.960 | 1.470 | 1.175 |
| Leads nuevos por día hábil (21) | 93 | 70 | 56 |
| Emails por día (3 por lead en la secuencia) | 280 | 210 | 168 |
| Casillas (20 a 25 por día en Google) | 13 | 10 | 8 |
| Dominios (2 casillas por dominio) | 7 | 5 | 4 |

Con la línea conservadora serían 4 × 870 = 3.480 leads por mes, 2,4 veces el base: el universo tiene que
aguantar ese ritmo y la cuenta del paso 1 se vuelve a mirar con ese volumen.

Si reparte con LinkedIn: una cuenta sostiene de 10 a 15 invitaciones por día (`outbound.md`), unas 215 a
320 por mes, que en México son entre 0,6 y 0,9 reuniones por cuenta por mes (366 leads por reunión). Con
una cuenta de LinkedIn y el resto por email, el volumen de email baja cerca de un 20%.

Lo que el ejemplo enseña: 4 reuniones por mes no son "unos mails por día". Son 5 dominios, 10 casillas en
warmup dos semanas antes y una lista de unas 1.500 personas validadas cada mes.

## El chequeo de que el mercado alcance

Contá el universo antes de comprometer el volumen: empresas que pasan el filtro del ICP × personas
contactables por empresa (2 a 4: el que decide, el que sufre y quien influye).

- **Si el plan de 6 meses consume más que el universo**, el mercado es chico para ese volumen. Bajá el
  objetivo, sumá un segundo país o trabajá más personas por cuenta.
- **En mercados chicos el volumen está adentro de cada cuenta**: pocas empresas con comités de tres o
  cuatro personas con dolores distintos. Y un mail malo se reenvía: lista más cuidada y texto más
  específico ([outbound en mercados chicos](https://www.zalesmachine.com/es/blog/outbound-en-mercados-chicos)).
- **No recontactes** a quien dijo que no ni a quien ya recibió la secuencia completa hace pocas semanas.

Tamaño del universo por país, para tener el orden de magnitud (datos oficiales verificados el 7 de
octubre de 2026):

| País | El dato | Fuente |
| --- | --- | --- |
| Argentina | 481.015 empleadores; 20.850 con más de 50 empleados y 10.335 con más de 100 (junio de 2026) | [Argentina](https://www.zalesmachine.com/es/blog/generacion-de-leads-b2b-argentina) |
| México | 6.138.075 establecimientos; 52.918 privados de 51 personas o más (DENUE 05/2026). Cuenta establecimientos, no empresas | [México](https://www.zalesmachine.com/es/blog/generacion-de-leads-b2b-mexico) |
| Chile | 1.582.805 empresas; 38.354 medianas y 17.988 grandes, clasificadas por ventas (año comercial 2024) | [Chile](https://www.zalesmachine.com/es/blog/generacion-de-leads-b2b-chile) |
| Colombia | 1.698.940 con matrícula renovada; 16.259 medianas y 5.938 grandes (enero a agosto de 2026) | [Colombia](https://www.zalesmachine.com/es/blog/generacion-de-leads-b2b-colombia) |

El mercado de empresas medianas y grandes de cada país se cuenta en decenas de miles, no en millones. Un
ICP angosto dentro de eso puede ser de pocos cientos de cuentas: contalo.

## Un país por campaña

- **Una campaña por país, liberada de a poco**, para medir cada mercado desde el primer día.
- **El registro sale del país del lead:** vos en Argentina y Uruguay; tú en México, Chile y Perú; en
  Colombia, usted en el primer contacto. Nunca mezclado en un mismo mensaje.
- **El país cambia más que el pronombre:** la propuesta de valor, el caso que se cita, la fecha comercial
  y si WhatsApp está habilitado
  ([una campaña por país](https://www.zalesmachine.com/es/blog/outbound-b2b-latam-campana-por-pais)).
- **Chile:** el email cuesta más (561 leads por reunión) y LinkedIn acepta tanto como Argentina. Dale más
  peso a LinkedIn en la secuencia.
- **México:** LinkedIn acepta menos (22,3%) pero convierte igual que el email.
- **Estados Unidos desde LATAM:** más dominios y casillas, un perfil de LinkedIn con actividad (lo revisan
  antes de aceptar) y casi cinco veces el volumen. Sin resultados probados en LATAM, arrancá por LATAM
  ([Estados Unidos desde LATAM](https://www.zalesmachine.com/es/blog/outbound-b2b-estados-unidos-desde-latam)).

## Los plazos

Qué esperar y cuándo
([cuánto tarda el outbound](https://www.zalesmachine.com/es/blog/cuanto-tarda-el-outbound-b2b-en-dar-resultados)):

| Momento | Qué pasa |
| --- | --- |
| Semanas 1 a 3 | ICP, lista y warmup de dominios nuevos. No sale ningún mail: es el único tramo sin señal |
| Semana 4 | Primeros envíos y primeras respuestas |
| Meses 2 a 4 | Ajuste de lista, texto y volumen con lo que respondió la gente. Las reuniones llegan durante el ajuste |

- Medí desde el primer envío: enviados, respuestas, interesados y reuniones, por canal y por campaña.
- Como comparación, un SDR contratado tarda entre tres meses y medio y cinco meses y medio en dar la
  primera reunión buena, contando búsqueda, onboarding y rampa.
- **Diciembre y enero:** pausá el email solo en los días muertos, usá LinkedIn con un saludo sin propuesta,
  prepará la campaña de enero en diciembre y no relances todos los países el mismo día
  ([outbound en las fiestas](https://www.zalesmachine.com/es/blog/outbound-b2b-en-las-fiestas-diciembre-y-enero)).
  Antes de fijar fechas, revisá los feriados del país del lead.

## Cuando el número no se mueve

Si el usuario está muy por debajo del benchmark, mandar más casi nunca lo arregla. Separá en tres tramos
([reuniones por cada 100 leads](https://www.zalesmachine.com/es/blog/reuniones-por-cada-100-leads-en-outbound-b2b)):
la lista (llega a quien no compra), el seguimiento (hubo interés y se apagó) y la confianza (leyó, entró
al perfil y lo encontró vacío). El orden completo está en `diagnostico.md`.

## Qué dejar en `gtm/`

`gtm/plan.md`:

```markdown
# Plan
- Fecha: AAAA-MM-DD | País: ... | Canal: ...
- Objetivo: ... clientes nuevos por mes a USD ...
- Tasa de cierre: 1 de cada ... (dato / hipótesis)
- Reuniones agendadas por mes: ...

| | Pesimista | Base | Optimista |
| --- | --- | --- | --- |
| Leads por reunión | | | |
| Leads nuevos por mes | | | |
| Emails por día | | | |
| Casillas y dominios | | | |
| Cuentas de LinkedIn | | | |

- Universo: ... empresas × ... personas = ... contactos. Alcanza para ... meses.
- Línea conservadora (empresa típica): ... leads por mes. El universo alcanza para ... meses y la cuenta
  da ...
- Fuente de las tasas: benchmark de ZalesMachine (feb 2025 a oct 2026) / datos propios desde AAAA-MM-DD
- Primer envío previsto: AAAA-MM-DD | Evaluación: AAAA-MM-DD
```

## Evitar

- Planificar por mensajes enviados: una secuencia de cinco pasos hace parecer que se contactó cinco veces
  más gente.
- Usar tasas de Estados Unidos, o de inbound, para un plan de outbound en LATAM.
- Prometerle al usuario el cuartil superior.
- Mezclar países en una campaña y leer el promedio.
- Fijar el volumen sin haber contado el universo.
- Presentar el benchmark como garantía: es el promedio de campañas que funcionaron y de las que no.
