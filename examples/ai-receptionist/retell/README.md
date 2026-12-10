# Retell: a phone receptionist that quotes and books

Retell connects an agent to a remote MCP server and lets you pick which of its tools the
agent may call. Set it up in the dashboard; it takes a few minutes.

## Set it up

1. **Create a single-prompt agent.** Paste the voice prompt from [`../prompt.md`](../prompt.md)
   as the prompt. Set the welcome message to
   "Hi, thanks for calling Fresh Start Cleaning. I can give you a price or book you in. What
   can I help with?"
2. **MCPs → Add MCP.**
   - Name: `bookingmachine`
   - URL: `https://mcp.bookingmachine.io/mcp`
   - Headers (optional): `X-Agent: AI receptionist template` and `X-Agent-Client: Retell`,
     so the business owner sees who asked.
   - Save.
3. **Add Tools** on the saved server, one at a time:
   - `get_business_profile`
   - `list_services`
   - `get_service_requirements`
   - `calculate_quote`
   - `check_availability`
   - `hold_slot`
   - `release_hold`
   - `create_booking`
   - `get_booking`
   - `list_reviews`

   Leave out `list_my_businesses` and `provision_business`: they are for partner keys.
   For `calculate_quote`, `check_availability` and `create_booking`, turn on **Talk While
   Waiting** with a short line such as "One moment."
4. Test it with **Test Audio**. Ask for a standard clean of a three bedroom, two bathroom
   house: it should say £187.20, the practice business's real price.

## Good to know

- Retell gives each tool call at least a minute; BookingMachine answers in well under that.
- To point it at a client, change the business name and slug in the prompt and the welcome
  message. See the main [README](../README.md) for what the client needs switched on.
