# Servidor MCP de facture.ar

Emití facturas electrónicas de ARCA (ex AFIP) desde Claude, ChatGPT, Cursor, Codex, Gemini CLI, VS Code o cualquier cliente MCP: A, B, C, E y M, con sus notas de crédito y débito, CAE y PDF.

```
https://www.facture.ar/api/mcp
```

Es un servidor alojado por [facture.ar](https://www.facture.ar): no hay que instalar nada ni manejar certificados. Usa Streamable HTTP y OAuth 2.1, con registro automático del cliente. Este repositorio tiene las instrucciones y los ejemplos de conexión; el código del servidor no está acá.

*In English: [below](#in-english).*

## Conectarlo

En todos los casos se abre el navegador para entrar a facture.ar y aprobar el acceso. Si no tenías cuenta, se crea en ese momento, sin tarjeta.

**Claude Code**

```bash
claude mcp add --transport http facturear https://www.facture.ar/api/mcp
```

Después corré `/mcp`, elegí `facturear` e iniciá sesión.

**Claude (web y escritorio)**

Personalizar → Conectores → Agregar → Agregar conector personalizado. Nombre: `Facturear`. URL: `https://www.facture.ar/api/mcp`. Dejá vacíos Client ID y Client Secret.

**ChatGPT**

En [chatgpt.com/plugins](https://chatgpt.com/plugins), tocá + y elegí "Add custom MCP server", con la misma URL y autenticación OAuth. Depende de tu plan de ChatGPT.

**Codex CLI**

```bash
codex mcp add facturear --url https://www.facture.ar/api/mcp
```

**Gemini CLI**

```bash
gemini mcp add --transport http facturear https://www.facture.ar/api/mcp
```

**Cursor**, en `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "facturear": { "url": "https://www.facture.ar/api/mcp" } } }
```

**VS Code**, en `.vscode/mcp.json`:

```json
{ "servers": { "facturear": { "type": "http", "url": "https://www.facture.ar/api/mcp" } } }
```

Los archivos listos para copiar están en [examples](examples).

**Sin navegador** (servidores y scripts): mandá una [API key](https://www.facture.ar/app/api-keys) en el header `Authorization: Bearer`. Con una clave de prueba, todo queda en homologación.

## Qué pedirle

- "¿Qué CUITs tengo configurados en Facturear?"
- "Emití una factura C de prueba de $10.000 a consumidor final por Servicio de consultoría"
- "Armá una factura con este pedido, sin emitirla: 3 sillas a $25.000 cada una"
- "Pasame el PDF de la última factura"

## Herramientas

| Herramienta | Para qué |
| --- | --- |
| `get_profile` | Quién está conectado |
| `get_account` | Plan, uso del mes y cada CUIT con su estado en ARCA |
| `add_cuit` | Dar de alta un CUIT |
| `setup_cuit` | Configurarlo en ARCA, con un link de un solo uso para la clave fiscal |
| `get_cuit_setup_status` | En qué paso está esa configuración |
| `create_invoice` | Emitir una factura, de prueba o real |
| `get_invoice_batch` | Si ARCA la autorizó, o por qué la rechazó |
| `list_invoices` | Buscar facturas |
| `get_invoice` | Ver una factura y su PDF |
| `send_invoice_email` | Mandar el PDF por mail |
| `propose_invoice` | Convertir un documento o un mensaje en un borrador |
| `list_drafts` | Ver los borradores pendientes |
| `issue_drafts` | Emitir los borradores que confirmaste |
| `list_templates` | Plantillas con cliente, lista de precios y CUIT |

En ChatGPT, el CUIT se agrega desde la web. La ficha completa del servidor está en [server-card.json](https://www.facture.ar/.well-known/mcp/server-card.json).

## Seguridad

- La clave fiscal nunca pasa por el chat: se carga en facture.ar, con un link de un solo uso.
- Se puede probar todo en homologación, gratis y sin límite. Esas facturas no tienen valor fiscal.
- Una factura de producción es un comprobante real. Confirmá importe, receptor y tipo antes de emitir. Emitir en producción por MCP necesita un [plan pago](https://www.facture.ar/precios).
- Los agentes conectados se ven y se desconectan en [facture.ar/app/agentes](https://www.facture.ar/app/agentes).

Más detalle en [facture.ar/seguridad](https://www.facture.ar/seguridad).

## Si preferís programar

Hay un SDK para cada lenguaje, sobre la [API REST](https://www.facture.ar/openapi.json):
[Node.js y TypeScript](https://github.com/facturear/facturear-node), [Python](https://github.com/facturear/facturear-python), [PHP](https://github.com/facturear/facturear-php), [.NET](https://github.com/facturear/facturear-dotnet), [Java](https://github.com/facturear/facturear-java), [Kotlin](https://github.com/facturear/facturear-kotlin), [Go](https://github.com/facturear/facturear-go), [Ruby](https://github.com/facturear/facturear-ruby), [Rust](https://github.com/facturear/facturear-rust), [Swift](https://github.com/facturear/facturear-swift), [Visual FoxPro](https://github.com/facturear/facturear-foxpro), [Visual Basic 6 y VBA](https://github.com/facturear/facturear-vb6), y [Delphi y Lazarus](https://github.com/facturear/facturear-delphi).
También hay para versiones viejas: [PHP desde 5.4](https://github.com/facturear/facturear-php-legacy), [Python 2.7](https://github.com/facturear/facturear-python-legacy), [Node.js desde 6](https://github.com/facturear/facturear-node-legacy) y [.NET Framework desde 3.5](https://github.com/facturear/facturear-dotnet-framework).
Cómo instalar cada uno está en [la guía de SDK](https://docs.facture.ar/es/guides/sdks).

## In English

Hosted MCP server to issue Argentine electronic invoices through ARCA (formerly AFIP) from Claude, ChatGPT, Cursor, Codex, Gemini CLI, VS Code or any MCP client. It returns the CAE and the PDF, and handles credit and debit notes, drafts from documents and several CUITs (taxpayer IDs) per account.

- Endpoint: `https://www.facture.ar/api/mcp` (Streamable HTTP).
- Auth: OAuth 2.1 with PKCE and dynamic client registration, or an API key as a bearer token.
- Testing in ARCA homologation is free and unlimited. Issuing real invoices over MCP needs a paid plan.
- The taxpayer's ARCA password never goes through the chat: `setup_cuit` returns a one-time link.

This repository holds the connection guide and examples. The server is a hosted service and its source is not published here.

## Ayuda

- [Guía para conectar agentes](https://docs.facture.ar/es/guides/agentes-ia) y [problemas comunes](https://docs.facture.ar/es/guides/agentes-ia-problemas)
- [Instrucciones para agentes](https://www.facture.ar/llms.txt)
- [facture.ar/soporte](https://www.facture.ar/soporte)

Licencia MIT para el contenido de este repositorio.
