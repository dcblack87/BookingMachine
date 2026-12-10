# Vapi: a phone receptionist that quotes and books

`assistant.json` is a complete Vapi assistant: the receptionist prompt, Claude Haiku 5.5 as the
model, and BookingMachine's MCP server as its one tool. Vapi asks the server for its tools
when each call starts, so there is nothing to set up per tool.

## Create it with the API

```bash
curl -X POST https://api.vapi.ai/assistant \
  -H "Authorization: Bearer $VAPI_API_KEY" \
  -H "Content-Type: application/json" \
  -d @assistant.json
```

Open the new assistant in the Vapi dashboard and press **Talk** to try it in the browser.
Ask for a standard clean of a three bedroom, two bathroom house: it should say
£187.20, the practice business's real price.

## Or build it in the dashboard

1. **Tools → Create Tool → MCP.** Name it `bookingmachine`, set the Server URL to
   `https://mcp.bookingmachine.io/mcp` and leave authentication empty. Under HTTP Headers
   you can add `X-Agent: AI receptionist template`, so the business owner sees who asked.
   Save: the twelve tools appear under Available Tools.
2. **Assistants → Create Assistant.** Paste the voice prompt from [`../prompt.md`](../prompt.md)
   as the system prompt and add the `bookingmachine` tool.
3. Press **Talk**.

## Good to know

- Vapi names the tools `bookingmachine-calculate_quote` and so on. The prompt's plain names
  (`calculate_quote`) work, because the model matches them.
- The prompt says "One moment." while a tool runs. Change it under the tool's Messages.
- `list_my_businesses` and `provision_business` are for partner keys only. Without one they
  answer with an error, and the prompt never asks for them.
- To point it at a client, change the business name and slug in the prompt and the first
  message. See the main [README](../README.md) for what the client needs switched on.
