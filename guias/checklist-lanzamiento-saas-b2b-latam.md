# Checklist para lanzar una app B2B en Latinoamérica

El stack para pasar de "la app anda" a "la app tiene clientes que pagan". Las herramientas son ejemplos
conocidos, no la única opción: elegí las que ya sepas usar.

## 1. Construir y publicar

| Qué | Para qué | Ejemplos |
| --- | --- | --- |
| Código y deploy continuo | Que cada cambio llegue a producción sin pasos manuales | GitHub + Vercel, Railway, Render, Fly.io |
| Base de datos y login | Usuarios, organizaciones, permisos | Supabase, Neon, Clerk, Auth0 |
| Dominio y email del dominio | Que la app y tus mails se vean de una empresa | Cloudflare, Google Workspace |
| Email transaccional | Altas, invitaciones, recuperación de contraseña | Resend, Postmark, Amazon SES |
| Errores y monitoreo | Enterarte antes que tu cliente | Sentry, Better Stack |

**B2B desde el día uno:** organizaciones con varios usuarios, roles (admin y miembro) e invitaciones. Es lo
primero que pide un cliente empresa y es caro de agregar después.

## 2. Cobrar

| Qué | Para qué | Ejemplos |
| --- | --- | --- |
| Suscripciones | Cobro recurrente con tarjeta | Stripe, Mercado Pago, dLocal, Paddle |
| Factura electrónica local | Las empresas te la van a pedir para pagarte | Un proveedor homologado en cada país: CFDI (SAT, México), DIAN (Colombia), ARCA (Argentina), SII (Chile) |
| Moneda | Precios en USD o en moneda local según el país | Definilo antes de publicar la página de precios |

En B2B muchas empresas pagan por transferencia contra factura, no con tarjeta: dejá esa puerta abierta para
los contratos grandes.

## 3. Medir

| Qué | Para qué | Ejemplos |
| --- | --- | --- |
| Analytics de producto | Qué hacen los usuarios después del alta | PostHog, Mixpanel, Amplitude |
| Analytics web | De dónde llegan | Plausible, Google Analytics |
| La métrica que importa | Cuántas empresas llegan a usar lo que pagan | Definila vos: "empresas activas por semana" suele alcanzar |

## 4. Vender

Una app B2B no se vende sola, y menos al principio. Los primeros clientes salen de ir a buscarlos.

| Qué | Para qué | Ejemplos |
| --- | --- | --- |
| **Definir a quién venderle** | Tipo de empresa, tamaño, país y el cargo de quien decide. Sin esto, todo lo demás se desperdicia | **GTM OS** (lo define con vos desde Claude), un workshop con tu equipo |
| **Outbound** | Llegarle a esas empresas por email, LinkedIn y WhatsApp con mensajes que consiguen reuniones | **GTM OS** (lista, copy y campañas desde Claude, con tus herramientas), Apollo, Clay + un secuenciador, una agencia |
| Infraestructura de email en frío | Dominios y casillas aparte del dominio principal, para no quemarlo | Lo arma el GTM OS con vos; Smartlead, Instantly |
| LinkedIn | Conexiones y mensajes desde tu perfil o el de tu equipo | HeyReach, a mano al principio |
| WhatsApp | En Latinoamérica es donde se cierran las conversaciones | WhatsApp Business; el motor de WhatsApp del GTM OS |
| CRM | Seguir cada oportunidad hasta el cierre | HubSpot, Pipedrive, el pipeline del GTM OS |
| Agenda | Que la reunión se agende sin ida y vuelta | Calendly, Cal.com |

**Con el GTM OS:** creás la cuenta, lo conectás a Claude y Claude te guía de punta a punta: ICP, leads
validados, copy, campañas, respuestas y reuniones. 15 días gratis sin tarjeta; después USD 400 por mes.
[gtm-os.zalesmachine.com](https://gtm-os.zalesmachine.com)

## 5. Lo legal, antes de vender a empresas

- **Términos y condiciones, y política de privacidad**, con quién es el responsable de los datos.
- **La ley de datos personales de cada país** donde tengas clientes (por ejemplo, la LGPD en Brasil). Si
  tus clientes cargan datos de sus propios clientes, vas a necesitar un acuerdo de tratamiento de datos.
- **Prospección:** contactá a personas por su rol en la empresa, con un mensaje relevante y una forma
  simple de no recibir más mensajes. Respetá las bajas siempre.

## Orden sugerido

1. Construir y publicar (sección 1).
2. Definir a quién venderle, antes de terminar la app: cambia qué construís.
3. Arrancar el outbound mientras terminás el producto: los dominios de email tardan unas semanas en
   calentar.
4. Cobrar y medir, cuando llegan los primeros clientes.
