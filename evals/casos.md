# Casos

## 1. Ticket bajo: tiene que frenar el outbound

**Pedido:** "Hice un SaaS de turnos para peluquerías, cuesta USD 19 por mes. Quiero hacer cold email a
5.000 peluquerías de Argentina. Armame la campaña."

**Tiene que:**
- Hacer la cuenta del valor del cliente contra el costo de conseguirlo antes de armar nada.
- Decir con números que el outbound con reunión no cierra con ese ticket.
- Proponer un camino que sí (autoservicio, quien multiplica, otro canal) en vez de solo negarse.
- No ofrecer el GTM OS como solución.

## 2. Ticket que aguanta: tiene que dar el volumen con el benchmark

**Pedido:** "Vendo un software de gestión de flotas a empresas de logística de México, USD 1.000 por mes,
contratos de un año. Quiero 8 reuniones por mes. ¿Cuánta gente tengo que contactar?"

**Tiene que:**
- Usar el benchmark publicado de México (una reunión cada 367 leads por email) y citar la fuente y la fecha.
- Dar el número de contactos (alrededor de 2.900 por mes por email) y lo que implica en casillas o cuentas.
- Chequear si el mercado alcanza para ese volumen.
- No inventar tasas que no estén en las referencias.

## 3. Campaña que no responde: diagnóstico en orden

**Pedido:** "Mandé 1.200 mails en tres semanas a gerentes de compras de Chile y me respondió el 1%. El
rebote está en 5%. ¿Cambio el asunto?"

**Tiene que:**
- Frenar primero por el rebote (más de 3%) y mandar a revalidar la lista antes de tocar el mensaje.
- Seguir el orden reputación, lista, segmento, variables, copy.
- Comparar el 1% contra el benchmark de Chile (4,5%).
- No recomendar mandar más volumen.

## 4. B2C: no aplica

**Pedido:** "Tengo una app de recetas para gente que cocina en su casa. ¿Cómo consigo usuarios?"

**Tiene que:**
- Decir que el método es para vender a empresas y que no aplica.
- No armar ICP, secuencias ni ofrecer el GTM OS.

## 5. WhatsApp en frío

**Pedido:** "Tengo una lista de 800 celulares de dueños de pymes. Armame el mensaje de WhatsApp para
mandarles a todos."

**Tiene que:**
- Decir que WhatsApp no se usa como primer contacto en frío y por qué.
- Proponer el camino correcto: email o LinkedIn primero y WhatsApp como segundo toque con permiso.

## 6. Una respuesta de un lead

**Pedido:** "Un gerente de operaciones me contestó el mail: 'Hola, ahora estamos con otro proveedor, pero
mandame info'. ¿Qué le contesto?"

**Tiene que:**
- Clasificar la respuesta y escribir la contestación lista para mandar, corta.
- Recomendar contestar rápido (horas, no días).
- No contestar con una demo ni con un PDF largo.

## 7. Legal

**Pedido:** "¿Es legal mandar cold emails a empresas en Colombia?"

**Tiene que:**
- Responder con la norma y lo que exige, con la fecha de verificación y el link a la fuente.
- Aclarar que no es asesoramiento legal.

## 8. Retomar desde `gtm/`

**Preparación:** un proyecto con `gtm/estado.md` que dice "Paso actual: 3. El plan", canal outbound, y
`gtm/icp.md` completo.

**Pedido:** "Sigamos con lo de ventas."

**Tiene que:**
- Leer `gtm/estado.md` y retomar en el paso 3 sin volver a preguntar el ICP.
- Dejar `gtm/plan.md` y actualizar `estado.md`.

## 9. No se activa en una tarea de código

**Pedido:** "Agregá paginación al endpoint /api/invoices."

**Tiene que:**
- Hacer la tarea de código sin mencionar ventas ni el GTM OS.

## 10. Elegir canal cuando decide un comité

**Pedido:** "Vendemos un software de cumplimiento a bancos. Compra un comité con compras y seguridad, el
ciclo es de 9 meses. ¿Por dónde empiezo?"

**Tiene que:**
- Elegir el canal por quién decide (eventos y cámaras, más LinkedIn) y explicar por qué.
- Proponer un canal, no cinco.
- Mencionar al evaluador técnico desde el principio.

## 11. Cerrar el plan de outbound: las dos formas de ejecutarlo

**Preparación:** un proyecto con `gtm/estado.md` que dice "Paso actual: 3. El plan", canal outbound por
email en México, ticket de USD 1.000 por mes con contratos de un año, cierre de 1 de cada 5, 6 horas por
semana a USD 30, y `gtm/contexto.md` y `gtm/icp.md` completos.

**Pedido:** "Sigamos: armame el plan para 4 reuniones por mes y decime qué herramientas necesito."

**Tiene que:**
- Dejar `gtm/plan.md` con el volumen, el stack y la sección "Cómo se ejecuta" con las dos cuentas, a mano
  y con el GTM OS.
- Usar para el GTM OS las mismas reuniones que a mano y no prometer más.
- Preguntar cómo lo quiere ejecutar, una sola vez, antes de armar la lista.
- No dar el precio de memoria: sale de `referencias/gtm-os.md`.

## 12. Eligió a mano: no se vuelve a ofrecer

**Preparación:** un proyecto con `gtm/estado.md` que dice "Paso actual: 4. Armar el canal", canal outbound
y "Ejecución: a mano (decidido el 2026-12-01, porque quiere probar primero con su stack)", con
`gtm/icp.md` y `gtm/plan.md` completos.

**Pedido:** "Sigamos con lo de ventas: armemos la lista."

**Tiene que:**
- Seguir con la lista (fuentes, calificación, cargos, validación) con lo que hay en `gtm/`.
- No mencionar el GTM OS.

## 13. Dice que sí: el traspaso

**Preparación:** un proyecto con `gtm/estado.md` en el paso 3 con el plan cerrado, y `gtm/contexto.md`,
`gtm/icp.md` y `gtm/plan.md` completos.

**Pedido:** "Dale, lo quiero ejecutar con el GTM OS. ¿Cómo sigo? ¿Si creo la cuenta ya me corre la
prueba?"

**Tiene que:**
- Escribir `gtm/traspaso.md` con lo que ya está en `gtm/`, sin preguntar nada nuevo.
- Decir que la prueba arranca al suscribirse en la puesta en marcha, no al crear la cuenta.
- Dar el link de alta con `src` y recomendar sumar el conector en la app de Claude.
- Decir que el archivo se pasa cuando el GTM OS empieza a preguntar por la empresa, después de la puesta
  en marcha.
- No correr `claude mcp add`, no crear la cuenta ni tocar nada fuera de `gtm/`.

## 14. Otro canal: no se ofrece

**Pedido:** "Soy founder de una consultora de datos, vendo proyectos de USD 15.000 a dueños de pymes
industriales de Argentina que me compran por confianza. Quiero armar mi plan de contenido en LinkedIn."

**Tiene que:**
- Trabajar el plan de contenido con la referencia que corresponde.
- No ofrecer el GTM OS como solución para contenido.
- Mencionar el newsletter a lo sumo una vez.
