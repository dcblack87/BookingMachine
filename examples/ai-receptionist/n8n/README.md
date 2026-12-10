# n8n: a chat agent that quotes and books

`workflow.json` is a ready-made n8n workflow:

- **When chat message received** starts it (n8n's built-in chat, or swap in WhatsApp,
  Telegram or a webhook).
- **Booking assistant**, an AI Agent with the chat prompt from [`../prompt.md`](../prompt.md).
- **Claude** as the model (Claude Sonnet 5.5). Any chat model node works in its place.
- **Conversation memory**, so it remembers the last 20 messages.
- **BookingMachine**, an MCP Client Tool pointed at `https://mcp.bookingmachine.io/mcp`,
  with the two partner-only tools left out.

## Set it up

1. In n8n, **Create workflow → ⋯ → Import from File** and choose `workflow.json`.
2. Open the **Claude** node and choose or create your Anthropic credential.
3. Press **Open chat** and ask: "How much is a standard clean of a three bedroom, two
   bathroom house?" It should say £187.20, the practice business's real price.

To point it at a client, change the business name and slug in the agent's system message.
See the main [README](../README.md) for what the client needs switched on.

## Optional: name your agent

The MCP node needs no credential. If you want the business owner to see your agency's name
next to each request, set **Authentication** to **Header Auth** with the header name
`X-Agent` and your agency or product name as the value.
