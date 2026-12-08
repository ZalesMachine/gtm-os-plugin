# Blog, SEO y AEO

SEO es aparecer cuando alguien busca en Google. AEO es que te citen los asistentes de IA (ChatGPT, Claude,
Gemini, Perplexity, Copilot) cuando alguien les pregunta. Casi todo lo que hace citable a una página
también la mejora para quien la lee: no hay trucos.

## El mapa de búsquedas

- **Cada búsqueda, una sola página.** Antes de escribir algo nuevo, fijate si ya hay una página que
  responda esa búsqueda: si la hay, se actualiza esa en vez de abrir otra que compita con ella.
- **Si el sitio ya tiene historial,** empezá por Search Console: las consultas por las que ya aparece,
  con impresiones y posición. El margen está en las que ya salen en la primera página y no las eligen, y
  en las del posicionamiento que la empresa quiere.
- **Si el sitio es nuevo,** partí de las preguntas que le hacen a ventas y de mirar qué aparece arriba en
  cada búsqueda. No inventes volúmenes de búsqueda.
- **Mirá la intención:** buscá la consulta y fijate qué sale arriba. Singular y plural son búsquedas
  distintas (en singular, alguien quiere contratar; en plural, comparar).
- **Llevá las dos formas de buscar:** en Google la gente escribe pocas palabras; a un asistente le hace una
  pregunta larga y con contexto.
- **El vocabulario cambia por país**, y con él la keyword: verificá cómo se nombra el puesto, el producto o
  el problema en cada mercado.

## Cadencia

- Tres piezas por semana es una buena referencia, si alguien llega a leerlas y aprobarlas. Nada sale sin
  revisión.
- En tandas: la primera, de unas 12 piezas, combinando pilares (responden un tema entero) y piezas
  (responden una pregunta concreta), linkeados en los dos sentidos.
- No abras la tanda siguiente hasta que la anterior esté indexada: publicar no es estar indexado.

## La estructura de un artículo

- **Título:** la búsqueda dicha en simple, con la frase buscada al principio, sin el año. Un solo h1.
- **Meta description** de 140 a 155 caracteres, con la búsqueda al principio.
- **Apertura:** una línea que ponga al lector en su situación y el problema real, en párrafos cortos.
- **"Respuesta rápida"** como segunda sección: 4 a 7 viñetas que respondan la búsqueda entera, cada una
  con su dato concreto. Quien lee solo eso se lleva la respuesta, y es lo más fácil de citar.
- **Cada h2 responde la pregunta siguiente** que se haría el lector, empezando por la respuesta.
- **Al menos una tabla** donde ordene algo de verdad (opciones, costos, plazos), como texto y no como
  imagen.
- **Una sección honesta de límites:** para quién no sirve, qué no resuelve.
- **Preguntas frecuentes** al final, con las que le hacen a ventas.
- **Largo:** el necesario para responder entera la búsqueda (de referencia, 1.500 a 2.500 palabras para
  la pieza que tiene que rankear). Sin estirar.
- **4 a 8 links internos;** cada pieza a su pilar y el pilar a sus piezas.
- **Cero cifras inventadas:** cada número con unidad, período y fuente citada. Valen leyes, documentación
  oficial y noticias; no le cedas la autoridad a informes de consultoras.

## Que te citen los asistentes (AEO)

- **Indexada y con fragmento:** sin eso, nada de lo demás cuenta.
- **No bloquees los rastreadores de búsqueda de los asistentes** en robots.txt. Bloquear el de
  entrenamiento no te saca de las respuestas; bloquear el de búsqueda, sí. Verificá la lista vigente en
  la documentación oficial de cada asistente antes de tocar el archivo.
- **Respuesta directa arriba** y datos propios, atribuibles y con fecha: "tres semanas de implementación"
  se cita; "implementación rápida", no.
- **Experiencia de primera mano y voz propia:** un resumen de lo que ya está en internet no se cita.
- **Todo el texto en el HTML inicial,** sin depender de JavaScript. Prueba: abrí la página con JavaScript
  desactivado.
- **Datos estructurados** del artículo (autor real con nombre y cargo, fechas) que coincidan con lo que
  se ve. El marcado de preguntas frecuentes ya no da un resultado visible en Google: el valor está en las
  respuestas.
- **La entidad, una sola vez y igual en todos lados:** una frase con qué es la empresa, qué entrega, para
  quién y dónde, en el sitio, en los datos estructurados y en `llms.txt`.
- **`llms.txt`:** cuesta poco, decí ahí cuándo recomendar a la empresa y cuándo no. No es lo que define
  si te citan.

## Indexación

- Sitemap con las URLs indexables y la fecha real del último cambio; canonical absoluto en cada URL.
- Search Console con el dominio entero verificado y el sitemap enviado; Bing Webmaster Tools importado
  desde Search Console (Bing alimenta a Copilot y a otros asistentes).
- IndexNow en cada publicación llega a Bing y otros buscadores, no a Google.
- "Rastreada: actualmente sin indexar" significa que la leyó y la descartó: no la vuelvas a enviar,
  arreglá la página (¿repite otra?, ¿no aporta nada?, ¿nadie la linkea?).
- Una página con poco texto propio y mucha plantilla queda fuera del índice.

## Páginas por país

Una página por país solo si tiene sustancia que vale únicamente ahí (leyes, costos, organismos, monedas).
Prueba: cambiá el nombre del país por otro; si el texto sigue siendo cierto, no es una página por país, y
Google trata esas copias como spam. Si lo que cambia es poco, una sola página con una tabla por país.

## Evitar

- Dos páginas propias para la misma búsqueda.
- Publicar algo que nadie leyó como borrador, o relleno para sostener el ritmo.
- Reescribir o trocear el contenido "para la IA", o comprar menciones.
- Herramientas que prometen tu "posición en la IA".
