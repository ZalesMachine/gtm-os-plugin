# GTM OS: vender tu app B2B

Una skill para Claude que ayuda a vender una app, un SaaS o un servicio B2B, sobre todo en Latinoamérica.
Cuando preguntás cómo conseguir clientes, Claude lee tu proyecto (en Claude Code) o tu web y te ayuda en
cuatro pasos:

1. Propone a quién venderle primero: los segmentos, quién decide la compra y por qué te escucharía.
2. Arma el plan para los primeros 10 clientes: la lista, tu red, y email, LinkedIn y WhatsApp.
3. Escribe los primeros mensajes, cortos y en el tono de cada país.
4. Si querés hacerlo a escala, explica cómo usar el [GTM OS de ZalesMachine](https://gtm-os.zalesmachine.com).
   El GTM OS es un servicio pago, con 15 días gratis. El plan manual funciona sin él.

## Ejemplos

- "Ya tengo la app casi lista. ¿Cómo consigo mis primeros clientes en México?"
- "¿A qué empresas le vendo esto primero y a quién dentro de cada una?"
- "Escribime el primer email y el mensaje de LinkedIn para contadores de Colombia."
- "How do I get my first 10 customers for this B2B SaaS in Latin America?"

## Qué hace y qué no

- Es solo una skill: instrucciones en texto para Claude. No trae servidores, hooks ni scripts, no hace
  llamadas de red y no guarda datos.
- Lee los archivos de tu proyecto solo para entender qué hace el producto. Te pregunta antes de crear un
  archivo.
- No se activa en tareas de código: solo cuando hablás de vender, de clientes o de go-to-market.
- El GTM OS se conecta aparte y solo si vos querés: es un conector de Claude con inicio de sesión
  (`https://gtm-os.zalesmachine.com/mcp`). La skill no lo instala ni lo conecta por su cuenta.

## Soporte

Abrí un issue en https://github.com/ZalesMachine/gtm-os-plugin/issues o escribí a ZalesMachine desde
https://gtm-os.zalesmachine.com.
