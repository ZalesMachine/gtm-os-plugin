# Blog, SEO y AEO

Leé esto cuando el canal elegido es SEO y AEO: quien decide **ya está buscando la solución** y hoy
encuentra a otro. SEO es aparecer cuando alguien busca en Google. AEO es que te citen los asistentes de IA
(ChatGPT, Claude, Gemini, Perplexity, Copilot). Casi todo lo que hace citable a una página también la
mejora para quien la lee: no hay trucos.

Decile al usuario el costo de entrada antes de empezar: es el canal más lento (primer resultado en 4 a 6
meses) y el que más compone, porque cada pieza sigue trabajando después de publicada. Si necesita
clientes este trimestre, no es este. Nadie puede prometer plazos de posicionamiento.

Como el usuario tiene su web en código, hay una ventaja: la parte técnica la podés dejar hecha vos en su
repo, en una sesión.

## El único criterio para elegir qué escribir

**¿Podría este artículo haberlo escrito su competidor?** Si sí, no se escribe. Cincuenta artículos
genéricos hechos con IA no mueven nada. El cuello de botella es tener algo que decir que nadie más puede
decir:

| Tipo | Por qué solo él |
| --- | --- |
| El embudo real de su operación, etapa por etapa | Son sus números |
| Qué herramienta rinde cuánto en su caso | Hay que haberlas pagado y medido |
| El costo de la alternativa, con la cuenta hecha | Hay que haberla estudiado en serio |
| El error caro que cometió y cómo se evita | Nadie publica sus errores |
| La comparación honesta, con cuándo no usar lo suyo | El competidor no puede permitírselo |

Si nadie busca la categoría (producto nuevo), los temas salen del **problema** que sí buscan o de la
solución que ya conocen, con las palabras del comprador aunque sean menos sofisticadas. No armes el
contenido alrededor de la marca ni del nombre del founder.
https://www.zalesmachine.com/es/blog/seo-aeo-servicio-que-nadie-busca

## El mapa de búsquedas

- **Cada búsqueda, una sola página.** Antes de escribir, revisá todos los títulos y URLs publicados: si
  ya hay una página que responde esa pregunta, se actualiza esa. Mismo tema no es problema; misma
  pregunta con la misma intención, sí. Si ya pasó: fusionar en una, redirigir la otra y actualizar los
  links internos.
- **De dónde salen los temas** si el sitio es nuevo: preguntas de las demos, objeciones repetidas, cómo
  lo resuelven hoy ("cómo hacer X en planillas" y cuándo deja de alcanzar), comparaciones contra la
  alternativa real (incluida no hacer nada) y tareas del puesto del comprador. No inventes volúmenes de
  búsqueda.
- **Si el sitio ya tiene historial,** empezá por Search Console: consultas con impresiones que ya salen en
  primera página y no eligen.
- **Mirá la intención:** buscá la consulta y fijate qué sale arriba. Singular y plural son búsquedas
  distintas.
- **Las dos formas de buscar:** pocas palabras en Google; una pregunta larga y con contexto a un asistente.
- **El vocabulario cambia por país:** verificá cómo se nombra el puesto o el problema en cada mercado.
- Descartá temas donde el comprador no estaría buscando una solución: traen gente que no es del ICP.

## Los primeros 12 artículos

Orden: primero los más cercanos a una decisión de compra, después los de problema. Proponé los 12 títulos
desde `gtm/icp.md` y que el usuario elija el orden.

| # | Tipo | Título modelo |
| --- | --- | --- |
| 1 | Cuánto cuesta | "Cuánto cuesta [resolver el problema] en [país]", con la cuenta desglosada |
| 2 | Comparación | "[Alternativa que usan hoy] o [categoría]: cuándo conviene cada una" |
| 3 | Cómo elegir | "Cómo elegir [categoría] para [tipo de empresa]", incluyendo a la competencia |
| 4 | Números propios | El que solo él puede escribir |
| 5 | Cómo hacer | El proceso completo, sin reservarse la parte buena |
| 6 a 9 | Uno por problema del ICP | Con las palabras del usuario del producto |
| 10 | Cómo se resuelve hoy | "Cómo hacer [tarea] en planillas y cuándo deja de alcanzar" |
| 11 | Límites | "Cuándo no conviene [categoría]" |
| 12 | Pilar | La guía del tema entero, que linkea a las otras 11 |

**Ritmo:** el que el dueño del contenido pueda leer y aprobar. Un founder solo: un artículo cada dos
semanas, sostenido, y cinco publicados antes de evaluar. Con alguien que aprueba: hasta tres por semana,
en tandas, sin abrir la tanda siguiente hasta que la anterior esté indexada. Nada sale sin revisión y no
se publica relleno para sostener el ritmo.

## La estructura de un artículo

- **Título:** la búsqueda dicha en simple, con la frase buscada al principio, sin el año. Un solo h1.
- **Meta description** de 140 a 155 caracteres, con la búsqueda al principio.
- **Apertura** de una línea que ponga al lector en su situación.
- **"Respuesta rápida"** como segunda sección: 4 a 7 viñetas que respondan la búsqueda entera, cada una
  con su dato. Prueba: quien lee solo eso, ¿se lleva la respuesta? Un "depende" sin decir de qué no sirve.
- **Cada h2 responde la pregunta siguiente** del lector, empezando por la respuesta.
- **Al menos una tabla** donde ordene algo de verdad, como texto y no como imagen.
- **Una sección de límites:** para quién no sirve.
- **Preguntas frecuentes** con las que le hacen a ventas.
- **4 a 8 links internos;** cada pieza a su pilar y el pilar a sus piezas.
- **Una acción al final** relacionada con el tema, no un pitch genérico.
- **Cero cifras inventadas:** cada número con unidad, período, fuente y fecha. Un modelo cita "el plan
  profesional cuesta 44 veces el inicial", no "suele ser caro".
- **Largo:** el necesario para responder entera la búsqueda (de referencia, 1.500 a 2.500 palabras).
- **Autor real,** con nombre, cargo y una página que diga quién es. Fechas verdaderas.

Los casos de cliente son contenido: una página por caso en el HTML del sitio (no un PDF), con industria,
país, tamaño, qué se hizo, el resultado y en cuánto tiempo, ordenados por industria y país.
https://www.zalesmachine.com/es/blog/casos-de-exito-b2b-seo-aeo

## Checklist técnico: lo que podés dejar hecho en el repo

Pedí permiso, revisá cada punto en el código y mostrá el diff antes de aplicar.

| Punto | Qué verificar o hacer | Cómo se prueba |
| --- | --- | --- |
| Render en servidor | El texto del artículo sale en el HTML inicial, sin depender de JavaScript | Pedir el HTML crudo de la página, sin navegador, y buscar un párrafo del texto |
| Metadata para el bot | `title`, `canonical` y description llegan al rastreador (algunos frameworks los mandan en streaming) | Pedir el HTML crudo con el user agent de Googlebot y mirar el `<head>` |
| Canonical | Absoluta, apunta a sí misma, con el dominio definitivo | En el HTML crudo |
| Sitemap | Solo URLs indexables, con la fecha real del último cambio | Abrir `/sitemap.xml` |
| robots.txt | No bloquea rastreadores de búsqueda; declara el sitemap | Tabla de abajo |
| Datos estructurados | JSON-LD `BlogPosting` con autor y fechas que coinciden con lo visible, en el HTML del servidor | Prueba de resultados enriquecidos de Google |
| Open Graph | Título, descripción e imagen por página | Compartir el link |
| Estados | Borrador (invisible), publicado y no listado (indexable, fuera del blog) | En el código del blog |
| `llms.txt` | Qué es la empresa, para quién, cuándo recomendarla y cuándo no, y las páginas clave | Abrir `/llms.txt` |
| IndexNow | Aviso en cada publicación (llega a Bing y otros, no a Google) | Log de la llamada |
| Entidad | Una frase igual en el sitio, los datos estructurados y `llms.txt`: qué es, qué entrega, para quién, dónde | Buscar la frase |

Rastreadores (verificado en la documentación de cada uno según el artículo de ZalesMachine, leído en
diciembre de 2026; volvé a verificar antes de tocar el archivo):

| Rastreador | Para qué | Si se bloquea |
| --- | --- | --- |
| Googlebot | Buscador, AI Overviews y AI Mode | Desaparece de Google |
| Google-Extended | Entrenar Gemini y respaldar respuestas en la app de Gemini | Sigue en el buscador; la app de Gemini deja de usarlo |
| Bingbot | Bing y Copilot | Desaparece de Bing y de Copilot |
| OAI-SearchBot | Búsqueda de ChatGPT | No aparece en las respuestas de ChatGPT |
| GPTBot | Entrenar modelos de OpenAI | No se usa para entrenar; sigue en la búsqueda |
| PerplexityBot | Resultados de Perplexity | No aparece en Perplexity |

Sobre `llms.txt`: cuesta media hora y otros sistemas pueden leerlo, pero Google lo ignora y no define si
lo citan. Sobre el marcado de preguntas frecuentes: Google dejó de mostrar ese resultado enriquecido en
mayo de 2026; la sección sirve igual por las respuestas.
Fuente: https://www.zalesmachine.com/es/blog/seo-aeo-b2b

Lo que hace el usuario (no se puede desde el repo): verificar el dominio entero en Search Console, enviar
el sitemap e importar el sitio en Bing Webmaster Tools.

## La home, si el sitio es nuevo

Cinco bloques: primera pantalla (el problema o el resultado en palabras del comprador, para quién es y un
botón); cómo funciona en tres pasos con capturas reales; para quién sí y para quién no; precio o cómo se
compra; preguntas frecuentes sacadas de las demos. Un solo botón que se repite: agendar una reunión si
se vende con conversación, crear la cuenta si se prueba solo. Sin casos ni logos: no se inventa nada; se
muestra el producto y quién está detrás.
https://www.zalesmachine.com/es/blog/web-de-un-saas-b2b-temprano

## Indexación

- El primer día la URL casi siempre figura como desconocida: no es un error. La ayuda de Search Console
  habla de alrededor de una semana para una página nueva. Preocupate si pasa una semana.
- El día que se publica: devuelve 200, no tiene `noindex`, la canonical apunta a sí misma, está en el
  sitemap y tiene links desde artículos ya indexados.
- "Descubierta, sin indexar": la encontró y todavía no la rastreó. Pedí la indexación y sumá links.
- "Rastreada, sin indexar": la leyó y la descartó. No se vuelve a enviar: se mejora la página (¿repite
  otra?, ¿es un resumen de lo que ya hay?).
- https://www.zalesmachine.com/es/blog/articulo-nuevo-no-indexa-en-google

## Páginas por país

Una página por país solo si tiene sustancia que vale únicamente ahí (leyes, costos, organismos, monedas).
Prueba: cambiá el nombre del país; si el texto sigue siendo cierto, es una página puerta y Google las
trata como spam. Si cambia poco, una sola página con una tabla por país.

## Medir

- A las 8 a 12 semanas: qué artículos traen visitas del ICP, contactos que dicen que llegaron por un
  artículo (pregunta fija en el formulario o en la primera llamada) y citas en asistentes.
- **Impresiones y citas por nombre,** no solo clicks: muchas respuestas se leen dentro del asistente.
- En Search Console, las consultas de ocho palabras o más y las que empiezan como pregunta.
- Bing Webmaster Tools muestra las citas en Copilot. ChatGPT agrega `utm_source=chatgpt.com` a sus links.
- **Un panel fijo de 20 a 30 preguntas** del comprador, hechas una vez por mes a cada asistente: ¿lo
  nombran?, ¿junto a quién?, ¿qué página citan? Se mira la tendencia.
- Posiciones: revisión mensual, no semanal. Una actualización por mes del artículo que más trae.

## Qué dejar en `gtm/`

`gtm/seo/mapa-de-busquedas.md`:

```markdown
# Mapa de búsquedas
Dueño del contenido (quien aprueba): [...] · Ritmo acordado: [...]
Entidad (la frase única): [...]

| # | Búsqueda en Google | Pregunta a un asistente | Tipo | URL | Estado | Publicado | Indexado |
| --- | --- | --- | --- | --- | --- | --- | --- |

## Panel mensual de preguntas (fijo)
| Pregunta | Asistente | ¿Lo nombra? | Junto a quién | Página citada | Fecha |
| --- | --- | --- | --- | --- | --- |

## Checklist técnico
- [ ] Render en servidor  - [ ] Metadata con user-agent del bot  - [ ] Sitemap  - [ ] robots.txt ...
```

Estados: pendiente, planificada, borrador, publicada, indexada. Una pieza no está terminada hasta que
está indexada.

## Evitar

- Dos páginas propias para la misma pregunta.
- Verificar la metadata en el navegador en vez de con el user-agent del bot.
- Publicar algo que nadie leyó como borrador, o cambiar la fecha sin cambiar el contenido.
- Escribir para "awareness": trae visitas que no compran.
- Reescribir o trocear el contenido "para la IA", comprar menciones o pagar herramientas que prometen
  la "posición en la IA".
- Revisar posiciones cada semana y abandonar el canal antes de que arranque.
