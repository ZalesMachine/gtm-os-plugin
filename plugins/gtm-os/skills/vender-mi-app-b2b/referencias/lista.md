# La lista: empresas, personas y contactos

Leelo cuando el usuario ya tiene el ICP y el plan (`gtm/icp.md`, `gtm/plan.md`) y toca armar a quién se
le escribe. El orden no se negocia: empresas, calificación, personas, contacto, validación. Buscar es
barato y enriquecer es caro, así que todo lo que filtra va antes de todo lo que gasta. La lista es la
etapa que se rompe primero y la que no avisa: el error aparece semanas después, en la tasa de respuesta.

## De dónde salen las empresas

| Fuente | Cuándo sirve | Costo |
| --- | --- | --- |
| Clientes actuales del usuario | Siempre primero: industria, tamaño, país y cargo de quien decidió en los que más rindieron | Gratis |
| Bases B2B (Apollo, Amplemarket, Sales Navigator) | ICP que se filtra por industria, tamaño y país | Búsqueda gratis o barata, el contacto se paga |
| Google Maps | Negocios con local: clínicas, talleres, distribuidoras, comercios | Bajo |
| Directorios y cámaras del sector, rankings | Nichos que las bases etiquetan mal | Gratis |
| Sponsors, expositores y oradores de eventos del sector | Empresas que ya pagaron por estar frente a ese mercado | Gratis |
| Bases de startups y rondas (Crunchbase) | Software, fintech, empresas con inversión | Bajo |
| Portales de empleo y páginas de empleos | Cuando una vacante es señal del problema | Bajo |
| Registros públicos y razones sociales | Cuando el comprador no usa LinkedIn | Gratis |

- El input no tiene que ser una base: alcanza con describir qué tipo de empresa sirve, en qué momento
  está, qué señal indica necesidad y qué cargo decide. Una señal propia le gana a un filtro genérico
  ([lista para un ICP nicho](https://www.zalesmachine.com/es/blog/lista-prospectos-b2b-icp-nicho)).
- Que el comprador no use LinkedIn no quiere decir que no tenga mail o teléfono de trabajo. En perfiles
  informales (importadores, vendedores de marketplace) muchas veces el contacto es un info@ y desde ahí
  la persona pasa su WhatsApp
  ([prospectar sin LinkedIn](https://www.zalesmachine.com/es/blog/prospectar-b2b-sin-linkedin)).

## Calificar antes de buscar personas

Tres filtros distintos, guardados por separado:

| Filtro | Qué es | Se revisa |
| --- | --- | --- |
| Exclusión | Clientes, oportunidades abiertas, socios, competencia, bajas | Nunca |
| ICP | No encaja por modelo de negocio o rubro | Sí, por campaña |
| Umbrales | Tamaño, país | Sí |

- **Clasificá por modelo de negocio, no por el rubro declarado.** Leé la web de cada empresa y devolvé
  veredicto (apta, no apta, duda) con la causa en una columna. El umbral lo pone el usuario.
- **Las dudas las resuelve el usuario**, y cada decisión se anota con fecha en `gtm/icp.md`. Sin eso, el
  mismo caso raro se resuelve distinto en cada campaña.
- **Validá el clasificador** contra empresas que ya sabés que entran y contra otras que tienen que
  quedar afuera, antes de correrlo sobre toda la lista
  ([clasificar empresas con IA](https://www.zalesmachine.com/es/blog/clasificar-empresas-icp-con-ia)).
- **Tamaño:** la cantidad de empleados que la empresa declara en LinkedIn suele estar inflada; es más
  confiable la de empleados asociados. Si el tamaño viene en rangos ("51-200") y el rango cruza el
  umbral, marcá la fila para revisar en vez de descartarla.
- **Marcá, no borres.** El archivo completo con el motivo de cada descarte es lo que permite auditar.

## El filtro de cargos, en tres listas

| Lista | Qué lleva | Ejemplo |
| --- | --- | --- |
| Entra | Variantes reales del cargo, en español y en inglés | CFO, Chief Financial Officer, Gerente de Finanzas, Director Financiero |
| Sale | Lo que nunca va aunque contenga una palabra de la primera | Product Owner, Assistant, Intern, Analyst |
| Sale salvo que | Lo que se excluye si no viene con otra palabra | "Partner" sale salvo "Managing" o "Founding" |

- **Frases completas, no palabras sueltas.** "Owner" mete a todos los Product Owner. "Partner" mete a
  cada HR Business Partner. "Director" mete al director de arte. Usá "Business Owner".
- **Ojo con lo que excluís.** En LatAm, "Asesor de Ventas" y "Sales Consultant" son vendedores de la
  empresa, no consultores externos: sacarlos puede ser un error.
- **Probalo contra los títulos reales antes de usarlo** y mirá dos muestras: lo que entró (falsos
  positivos) y lo que quedó afuera (gente del ICP perdida por redacción, como "VP of Revenues" cuando la
  lista dice "Revenue").
- **El chequeo del 10%:** si menos del 10% de las personas se cae por cargo, la búsqueda inicial fue
  demasiado angosta y se están perdiendo cuentas válidas. Se busca amplio y se afina después.
- **A cada persona, su buyer persona.** El orden del mapeo es la prioridad. Nadie que sobrevive al
  filtro queda sin persona: si queda, faltan palabras en el mapeo.

Fuente: [filtro de cargos](https://www.zalesmachine.com/es/blog/filtro-de-cargos-outbound-b2b).

## El contacto: de lo gratis a lo caro

1. **Normalizar, gratis.** Dominio en minúsculas, sin protocolo, sin www y sin ruta. Primer nombre
   limpio (sin apellido, sin emojis, sin "Lic."). Con reglas, no con un modelo fila por fila.
2. **Lo que el usuario ya tiene.** Su CRM y sus campañas anteriores resuelven una parte sin pagar.
3. **Cascada de proveedores.** Uno detrás de otro, cortando en el primer resultado válido, y cada
   proveedor recibe solo lo que el anterior no resolvió. Ninguno cubre bien todas las regiones: probá dos
   sobre las mismas 200 filas y medí. Siempre una prueba de 3 a 5 filas antes de correr todo.
4. **Teléfono, solo para quien lo vaya a usar** (llamada, o WhatsApp después de una respuesta).
5. **Los datos de la empresa se resuelven una vez** en la tabla de empresas y se traen a cada persona. Por
   persona, se paga el mismo dato tantas veces como contactos tenga la empresa.

## Validar siempre

- **El "verificado" del proveedor es su opinión.** De 317 emails que una base daba por verificados, 198
  lo estaban: 17 rebotaban y 102 eran catch-all (medición de ZalesMachine,
  [nota de señales de compra](https://www.zalesmachine.com/es/blog/senales-de-compra-b2b-con-ia)).
- **Encontrar un email no es validarlo.** Cada email lleva estado (encontrado, validado, inválido,
  pendiente, catch-all) y fecha de validación. Nada sin validar pasa al envío.
- **Catch-all aparte.** Un dominio catch-all acepta cualquier dirección: no rebota y tampoco confirma que
  la casilla exista. No se mezcla con los seguros; va en una tanda chica o no va.
- **Pendientes:** se consulta el estado más tarde. Mandarlos a validar de nuevo es pagar doble.
- **Revalidá pasados dos o tres meses.** Con filas viejas, verificá además que la persona siga en la
  empresa.
- **Umbral fijo y escrito.** No se cambia de validador a mitad de camino para ahorrar. Con la lista
  validada, el rebote normal queda entre 0,2% y algo más de 1%; a 3% se frena
  ([validar emails](https://www.zalesmachine.com/es/blog/validar-emails-cold-email)).

## Los errores que no avisan

- **Homónimos.** El proveedor devuelve a alguien que se llama igual en otra empresa: el email existe,
  entrega y nunca rebota. Se detecta cruzando el dominio del email contra el de la empresa, y el prefijo
  del teléfono contra el país.
- **Empresas que se renombraron.** Uní por dominio y usá el perfil de LinkedIn como respaldo, nunca al
  revés.
- **Filtros que fallan abiertos.** Si el dato que miran viene vacío, tienen que frenar la fila, no
  dejarla pasar.
- **Nombres comparados sin normalizar,** o por fragmento: "IT" o "Banco" coinciden adentro de otras
  palabras y descartan empresas buenas. Compará por palabra completa.
- **Variables sin reemplazo.** Todo dato que termina en el mensaje tiene una frase alternativa escrita
  por una persona para cuando falta. Si no, sale "Hola null" o "una empresa de 201-500 employees".

## La lista de exclusión

- **Tres capas, las arma el usuario:** clientes actuales, oportunidades abiertas y lo que quiera proteger
  (socios, ex compañeros, competencia directa). Más quien pidió no recibir mensajes.
- **Por dominio** sale la empresa entera. **Por nombre y apellido** salen los contactos de LinkedIn de
  quien firma: exportá sus contactos y conversaciones abiertas.
- **Se cruza antes de cada carga,** no una vez al arrancar, con dominio y nombre normalizados de los dos
  lados.
- Igual se escapa alguno (grupos con varias marcas, gente que cambió de trabajo). Por eso las respuestas
  las revisa una persona, y el que se escapó entra a la exclusión por nombre
  ([lista de exclusión](https://www.zalesmachine.com/es/blog/lista-de-exclusion-outbound-b2b)).

## Cuando la lista se termina

Subir el volumen sobre un ICP angosto agota la base en días. Ampliá de a una palanca, cada una como
segmento aparte: tamaño de empresa, industrias vecinas, cargos cercanos, ciudades, países. Después, los
mismos prospectos con otro ángulo, a los dos meses o más
([cuando el outbound se queda sin leads](https://www.zalesmachine.com/es/blog/outbound-se-queda-sin-leads)).

## Qué dejar en `gtm/`

`gtm/lista.md`, con los archivos de datos al lado si el usuario trabaja con CSV:

```markdown
# Lista: <segmento> (<fecha>)

## Criterios
- Fuente de empresas:
- Filtros de ICP y umbrales:
- Cargos: entra / sale / sale salvo que
- Exclusión cruzada el: <fecha> (clientes, oportunidades, contactos, bajas)

## Conteos por paso
| Paso | Entran | Quedan | Se caen por |
| --- | --- | --- | --- |
| Empresas encontradas | | | |
| Sin exclusión | | | |
| Aptas por ICP | | | |
| Personas encontradas | | | |
| Pasan el filtro de cargos | | | (menos de 10% caído: búsqueda angosta) |
| Con email encontrado | | | |
| Email validado | | | catch-all aparte: |

## Decisiones de casos límite
- <fecha>: <caso> -> <decisión y motivo>

## Gasto
- <proveedor>: <filas> filas, USD <monto>
```

## Evitar

- Empezar por la lista sin tener el mensaje: se le manda a la mejor lista el peor copy.
- Enriquecer y filtrar después.
- Un solo proveedor de emails, o confiar en su "verificado".
- Mezclar exclusión con descarte de ICP: una empresa descartada puede entrar en la campaña siguiente; un
  cliente, nunca.
- Inventar un vínculo o una fuente. Guardá de dónde salió cada lead y cuándo: es lo que permite responder
  "¿de dónde sacaste mi contacto?" (ver `legal-por-pais.md`).
