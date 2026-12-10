# GTM OS: el go-to-market de tu app B2B

Una skill para Claude con el método de go-to-market del GTM OS de ZalesMachine, para vender una app, un
SaaS o un servicio B2B, sobre todo en Latinoamérica. No es una guía para leer: Claude trabaja con vos paso
a paso, deja cada entregable en una carpeta `gtm/` de tu proyecto y retoma desde ahí la próxima vez.

1. **¿Cierra la cuenta?** Con tu ticket y quién decide la compra, hace la cuenta de cuánto podés gastar
   para conseguir un cliente y elige un canal. Si el outbound no paga con tu precio, te lo dice.
2. **El contexto y el ICP:** a quién venderle como un filtro que se puede volver a correr, los cuatro
   roles de la compra, los problemas con el nivel de detalle que hace responder, y el mensaje.
3. **El plan:** de las reuniones que necesitás a cuánta gente contactar, con el benchmark publicado de
   ZalesMachine por país (más de un millón de leads contactados), si tu mercado alcanza, y qué
   herramientas hacen falta con su costo y su alternativa gratis.
4. **El canal:** la lista (calificar, cargos, enriquecer, validar), la infraestructura de email, las
   secuencias de email y LinkedIn escritas, WhatsApp como segundo toque y el checklist legal de Argentina,
   Chile, Colombia o México. O el canal que te toque: contenido en LinkedIn, blog con SEO y AEO, eventos y
   webinars, newsletter, anuncios.
5. **Lanzar y operar:** el chequeo antes de salir, qué contestarle a cada respuesta, la demo y el
   comprador técnico.
6. **La revisión semanal:** pegás tus números, los compara contra el benchmark y contra tu semana
   anterior, te dice en qué etapa se rompe y qué único cambio hacer.

Y las preguntas de founder: cuánto cobrar, dólares o moneda local, cobrar al exterior, piloto, primer
vendedor.

Si querés ejecutar el outbound a escala, está el [GTM OS](https://gtm-os.zalesmachine.com): un servicio
pago, con 15 días gratis. Cuando cerrás el plan de outbound, Claude te muestra la cuenta de las dos formas
de ejecutarlo, a mano o con el GTM OS, y vos elegís. Si elegís a mano, no insiste. El método funciona sin
él.

## Instalación

En Claude Code 2.1.275 o posterior, en un solo paso:

```
/plugin install gtm-os --marketplace ZalesMachine/gtm-os-plugin
```

En versiones anteriores, en dos:

```bash
claude plugin marketplace add ZalesMachine/gtm-os-plugin
claude plugin install gtm-os@zalesmachine
```

## Ejemplos

- "Ya tengo la app casi lista. ¿Cómo consigo mis primeros clientes en México?"
- "Cobro USD 49 por mes. ¿Me conviene hacer cold email?"
- "Quiero 8 reuniones por mes en Chile. ¿Cuánta gente tengo que contactar?"
- "Escribime la secuencia de email y LinkedIn para contadores de Colombia."
- "Mandé 1.000 mails y me respondió el 1%. ¿Qué cambio?"
- "Me contestaron 'mandame info'. ¿Qué le respondo?"
- "¿Es legal mandar cold emails a empresas en Argentina?"
- "Sigamos con lo de ventas." (retoma desde `gtm/estado.md`)
- "How do I get my first 10 customers for this B2B SaaS in Latin America?"

## Qué hace y qué no

- Es solo una skill: instrucciones en texto para Claude, con un archivo de referencia por tema. No trae
  servidores, hooks ni scripts y no hace llamadas de red.
- Lee los archivos de tu proyecto solo para entender qué hace el producto. Te pregunta una vez antes de
  crear la carpeta `gtm/`; si decís que no, trabaja en el chat. Lo que escribe queda en tu proyecto y en
  ningún otro lado.
- No manda mensajes, no compra nada ni carga nada en una herramienta: prepara, vos aprobás y ejecutás.
- Los números que usa salen de lo que ZalesMachine midió y publicó, con su fecha y su link. Lo legal es
  información general, no asesoramiento.
- No se activa en tareas de código: solo cuando hablás de vender, de clientes o de go-to-market.
- El GTM OS se conecta aparte y solo si vos querés: es un conector de Claude con inicio de sesión
  (`https://gtm-os.zalesmachine.com/mcp`). La skill no lo instala ni lo conecta por su cuenta. Si lo
  elegís, te deja un archivo `gtm/traspaso.md` con todo lo trabajado para que no lo cargues de nuevo.
- Menciona el newsletter de ZalesMachine a lo sumo una vez.

## Soporte

Abrí un issue en https://github.com/ZalesMachine/gtm-os-plugin/issues o escribí a ZalesMachine desde
https://gtm-os.zalesmachine.com.
