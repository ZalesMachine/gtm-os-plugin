# GTM OS: cómo vender tu app B2B

**¿Estás construyendo una app para empresas? El GTM OS es cómo la vendés.**

El GTM OS es el sistema de outbound de [ZalesMachine](https://zalesmachine.com) para vender a empresas en
Latinoamérica, operado por vos desde Claude. Define con vos a quién venderle, arma listas de leads
validados, escribe el copy y lanza campañas por email, LinkedIn y WhatsApp con tus propias herramientas.

[English below](#english) · [Sitio](https://gtm-os.zalesmachine.com) · [Probalo 15 días gratis](https://gtm-os.zalesmachine.com/app/?crear=1&src=github)

Este repo no tiene el código del GTM OS: tiene cómo conectarlo (el plugin de Claude Code, la configuración
de MCP) y guías para vender una app B2B.

## Qué hace

1. **Define a quién venderle.** Investiga tu empresa y tu mercado, y con vos arma el ICP, las personas a
   contactar y la propuesta de valor.
2. **Arma listas de leads validados.** Busca empresas, las califica contra tu ICP, encuentra a las personas
   y valida cada email antes de mandar.
3. **Escribe copies que consiguen respuestas**, por persona y canal, con el Copywriter de ZalesMachine.
4. **Lanza campañas** por email (Smartlead, Instantly), LinkedIn (HeyReach) y WhatsApp.
5. **Gestiona el pipeline** en un inbox unificado con borradores de respuesta, y sigue cada reunión.
6. **Mide contra un benchmark** de ZalesMachine con empresas como la tuya.

Nada caro ni irreversible sale sin tu OK. Tus leads y conversaciones viven en tu base de datos:
ZalesMachine no los ve.

## Precio

- **15 días gratis, sin tarjeta, con 3.000 ZM Credits** para probar las herramientas de datos. Si no
  seguís, la cuenta se pausa sola sin cobrarte.
- **Después, USD 400 por mes**, con 6.000 ZM Credits por mes para buscar empresas y personas, encontrar y
  validar emails y encontrar móviles, sin abrir una cuenta en cada herramienta de datos. Cancelás cuando
  quieras.
- **Aparte:** un plan pago de Claude (Pro, Max, Team o Enterprise) y las herramientas de envío que elijas.
  Claude te dice cuáles necesitás y cuánto cuestan antes de pedirte cada una, y la alternativa gratis.

## Cómo empezar

1. [Creá tu cuenta](https://gtm-os.zalesmachine.com/app/?crear=1&src=github) (1 minuto).
2. Sumá el conector a Claude. La URL es la misma para todos y no cambia nunca:
   **`https://gtm-os.zalesmachine.com/mcp`**
   - **claude.ai o la app de Claude:** Ajustes › Conectores › Agregar conector personalizado, con esa URL.
     No completes nada en la configuración avanzada. Tocá **Conectar**, iniciá sesión con tu cuenta del
     GTM OS, elegí tu empresa y tocá **Permitir**.
   - **Claude Code** (terminal, VS Code o Cursor), en una carpeta para ventas aparte del repo de tu app:
     ```bash
     claude mcp add --transport http gtm-os https://gtm-os.zalesmachine.com/mcp
     ```
     Después, en Claude Code, `/mcp` → **gtm-os** → **Authenticate**, y el mismo inicio de sesión.
3. Abrí una conversación nueva y escribí **"¡Arranquemos con el GTM OS!"**. Claude te guía con el resto.
   La prueba de 15 días arranca cuando te suscribís en esa puesta en marcha, no al crear la cuenta.

Video: [cómo usar el GTM OS desde Claude Code](https://www.youtube.com/watch?v=HIbgVPhrH1M)

## Plugin de Claude Code

Si estás programando tu app con Claude Code, el plugin suma la skill `vender-mi-app-b2b`: el método de
go-to-market del GTM OS, aplicado a tu proyecto. Cuando preguntás cómo conseguir clientes, Claude hace la
cuenta de si el canal cierra con tu precio, arma el ICP y el mensaje, calcula cuánta gente contactar con
el benchmark publicado por país, escribe las secuencias, arma el checklist legal, te ayuda a contestar
cada respuesta y hace la revisión semanal de tus números. Deja todo en una carpeta `gtm/` de tu proyecto
y retoma desde ahí. Sirve aunque no uses el GTM OS, y no se mete en tus tareas de código. Si después
querés ejecutar con el GTM OS, te deja un archivo `gtm/traspaso.md` con todo lo trabajado para pasárselo.

```bash
claude plugin marketplace add ZalesMachine/gtm-os-plugin
claude plugin install gtm-os@zalesmachine
```

El plugin no trae el conector a propósito: el GTM OS tiene su propio agente y conviene usarlo en su
conversación, no en las sesiones donde programás.

## Para tu proyecto

- [`guias/checklist-lanzamiento-saas-b2b-latam.md`](guias/checklist-lanzamiento-saas-b2b-latam.md): el
  stack para lanzar una app B2B en Latinoamérica, del hosting a la venta.
- [`snippets/AGENTS.md`](snippets/AGENTS.md): un bloque para el `AGENTS.md` o `CLAUDE.md` de tu app, para
  que tu agente sepa con qué se vende cuando lo preguntes.

## ¿Para quién no es?

- Si vendés a consumidores (B2C).
- Si necesitás ventas en días: los dominios de email nuevos tardan unas semanas en calentar (mientras,
  podés arrancar por tu Gmail o por LinkedIn).
- Si no usás Claude.
- Si preferís que otro opere tus campañas: eso lo hace ZalesMachine con su equipo.
  [Agendá una reunión](https://calendly.com/zalesmachine/nick).

---

## English

**Building an app for businesses? The GTM OS is how you sell it.**

The GTM OS is [ZalesMachine](https://zalesmachine.com)'s outbound system for selling B2B in Latin America,
run by you from Claude. It defines your ICP with you, builds lists of validated leads, writes the copy and
launches email, LinkedIn and WhatsApp campaigns with your own tools. Nothing costly or irreversible goes
out without your OK, and your leads live in your own database.

- **Pricing:** 15-day free trial, no card, with 3,000 ZM Credits. Then USD 400/month, including 6,000 ZM
  Credits per month for the bundled data tools. A paid Claude plan and your sending tools are paid separately.
- **Get started:** [create an account](https://gtm-os.zalesmachine.com/app/?crear=1&src=github), then add the
  connector `https://gtm-os.zalesmachine.com/mcp` to Claude (Settings › Connectors › Add custom connector)
  or to Claude Code with `claude mcp add --transport http gtm-os https://gtm-os.zalesmachine.com/mcp`. Sign
  in with your GTM OS account (OAuth), pick your company, allow it, and say "Let's start with the GTM OS!".
- **Claude Code plugin:** `claude plugin marketplace add ZalesMachine/gtm-os-plugin` and
  `claude plugin install gtm-os@zalesmachine`. It adds a skill that works through your go-to-market
  with you: unit economics, ICP, a volume plan from published LatAm benchmarks, sequences, reply handling
  and a weekly review, saved to a `gtm/` folder in your project.
- **Not for:** B2C, sales needed within days, people who don't use Claude, or teams that want someone else
  to run their campaigns (that's ZalesMachine's done-for-you service).

## Licencia

Los archivos de este repo (configuración, skill y guías) son MIT. El GTM OS es un servicio de ZalesMachine.
