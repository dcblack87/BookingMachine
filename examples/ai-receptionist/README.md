# AI receptionist for cleaners (and other local services)

A free, open template for a voice or chat agent that gives callers the business's **real
price**, offers **real free times** and **sends a booking request**, without a spreadsheet
of prices in the prompt and without making anything up.

It works because the agent does not work anything out itself. It asks BookingMachine,
through one MCP server, and BookingMachine answers with the business's own pricing rules and
its own calendar. Change a price in BookingMachine and the agent quotes the new one on the
next call.

| Platform | What you get | Folder |
| --- | --- | --- |
| Vapi | A phone assistant you create with one API call | [`vapi/`](vapi/) |
| Retell | A phone agent set up in the dashboard | [`retell/`](retell/) |
| n8n | A chat agent workflow to import (website chat, WhatsApp, anything n8n connects to) | [`n8n/`](n8n/) |
| Anything else that speaks MCP | The prompt and the server address | [`prompt.md`](prompt.md) |

The MCP server is `https://mcp.bookingmachine.io/mcp`: Streamable HTTP, no sign-in.

## Try it first on the practice business

Everything here ships pointed at `fresh-start-cleaning`, a practice business that takes
every request and emails nobody. Ask for a standard clean of a three bedroom, two bathroom
house and the agent should say **£187.20**: £120 for the clean, plus £36 for three
bedrooms and £31.20 for two bathrooms, worked out by the business's own rules.

## How a call goes

1. The agent reads the business: services, opening hours, timezone, currency.
2. It asks only the questions that change the price (bedrooms, bathrooms, extras), then gets
   the real total from `calculate_quote`.
3. It offers free times from `check_availability` and holds the one the caller picks.
4. It takes the caller's name, email and phone, reads everything back and asks for a yes.
5. It sends the booking request. The customer confirms it from the email they get, so an
   agent can never book someone who did not agree.

The agent never takes payment. If a business takes a deposit or needs a signature at booking,
the server hands back the booking page address and the agent sends the caller there.

## Point it at a client

Your client needs a BookingMachine account with their services and prices set up.

- **Quotes and free times** work on every plan, including Free, from the moment the business
  is set up.
- **Booking in the call** needs a paid plan, and the owner turns it on under
  **Settings → AI visibility**. Until then the agent gives the real price and times, then
  sends the caller to the booking page to finish.

Then change the business name and the slug in the prompt. The slug is the last part of the
client's booking page address: `bookingmachine.io/book/<slug>`.

Bookings that come through an agent are marked as such, and the owner sees every AI agent
that asked about them in the last 30 days. Add the header `X-Agent: <your agency or product
name>` so they see yours.

## The tools

| Tool | What it does |
| --- | --- |
| `get_business_profile` | Name, address, phone, opening hours, timezone, currency |
| `list_services` | What the business sells, with starting prices and durations |
| `get_service_requirements` | The questions a service asks, and how each answer changes the price |
| `calculate_quote` | The real price for the caller's answers |
| `check_availability` | Free start times, each with an id to hold or book |
| `hold_slot` / `release_hold` | Keep a time for a few minutes while the caller decides, or let it go |
| `create_booking` | Send the booking request (the customer confirms by email) |
| `get_booking` | Whether a request has been confirmed |
| `list_reviews` | What customers have said |

Full descriptions and schemas: [docs/mcp.md](../../docs/mcp.md) and
[bookingmachine.io/developers/mcp-tools](https://bookingmachine.io/developers/mcp-tools).

## Questions

Open an issue in this repository, or email team@bookingmachine.io.
