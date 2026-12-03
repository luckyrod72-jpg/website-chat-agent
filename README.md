# B1: Website AI Chat Agent (Make)

## What this does

A chat box on a business's website answers visitor questions using only that business's own information. It remembers the conversation while it lasts, and it checks and books appointments on the business calendar. When it can't answer a question, it says so and offers to take a message instead of making something up. Every booking or message lands in the owner's inbox, so a visitor who would have left with no answer becomes a lead.

## Canvas

![Make scenario canvas](screenshots/01-canvas.png)

## How it works

The source design is Nick Saraev's n8n template "Simple N8N Chat Agent for Your Website". This implementation is built in **Make**. Each n8n piece maps to a Make equivalent, in order:

| # | Step | n8n source | Make implementation |
|---|------|-----------|---------------------|
| 1 | Chat entry | `When chat message received` (n8n chat trigger) | **Webhooks › Custom webhook**. A POST carrying `sessionId` + `message` is a chat turn. A GET with no message returns the test chat page through **Webhook response** (the test harness; see "Test harness" below). |
| 2 | Load memory | `Window Buffer Memory` (last 10 messages) | **Data store › Get a record**, keyed by `sessionId` (a new session simply returns no history), then **Set variable** `transcript`. This keeps a rolling window (the last ~6,000 characters of the conversation) and starts fresh after 60 idle minutes. Session-scoped, not a permanent log. |
| 3 | Agent config | System message inside `AI Agent` | **Set multiple variables** "Agent config". Holds the business FAQ, the answer-only-from-facts rules, today's date and time zone, and the three tool definitions. Edit the FAQ here and nowhere else. |
| 4 | AI agent | `AI Agent` + `OpenAI Chat Model` (legacy model) | **Anthropic Claude › Make an API Call** to `/v1/messages` with native tool use (a current Claude model). The conversation goes in as JSON-escaped text (**JSON › Transform to JSON**). |
| 5 | Decide | Agent's internal tool loop | **Router**. If Claude answered directly, save memory and reply. If it called a tool, an **Iterator** picks out the tool call and a second **Router** sends it to the matching tool route. |
| 6a | Tool: check availability | `Google Calendar` (getAll events) tool | **Google Calendar › Make an API Call**, GET `/calendars/{TEST calendar}/events` for the requested window. Busy events go back to Claude as the tool result. |
| 6b | Tool: book | `Google Calendar1` (create event) tool | **Google Calendar › Make an API Call**, POST `/calendars/{TEST calendar}/events` with `sendUpdates=none`, so no invite goes out. Then the **lead capture** email (step 8). |
| 6c | Tool: take a message (added) | none | **Gmail › Send an email** to the test inbox with the visitor's name, email and question. It backs up the rule "if the facts don't cover it, offer to take a message" with a real capture. |
| 7 | Reply | Agent output to chat | **Anthropic › Make an API Call** a second time, with the tool result (`tool_choice: none`, so it must answer in words). Then **Data store › Add/replace a record** (memory) and **Webhook response** (reply text back to the chat). |
| 8 | Lead capture | none in source | **Gmail › Send an email** to a TEST inbox for every booked visitor: name, email, request, slot, calendar event ID, session ID. |

### What changed from the source, and why

- **Model modernized.** The legacy OpenAI chat model was replaced by a current Claude model, called through the Anthropic connection.
- **Answers only from supplied content.** The source let the bot "do its best" on anything. This version is told never to invent prices, hours, policies or availability, and to offer to take a message instead. Test beat (c) proves this.
- **Check before book, every time.** The agent must check the exact slot before offering or confirming it. It books only after the visitor confirms day, time, name and email.
- **No hard-coded demo data.** The demo's site copy, calendar ID, attendee address and credentials do not carry over. All are placeholders (below).
- **No calendar invites to visitors.** The source added the visitor as an attendee. Here bookings are created with `sendUpdates=none` and no attendees, so tests never email anyone.
- **One tool per turn.** n8n's agent can chain tools in one turn. In Make the loop is explicit: one tool call, then one tool-result answer per visitor message. The system prompt enforces "check first, book on the next turn after confirmation".
- **Memory is a data store, not RAM.** Make scenarios don't stay running between turns, so the n8n buffer window became a small, session-keyed data store record that expires after 60 idle minutes.

### Make-specific gotchas found in testing

- **Quote text arguments in formulas.** For example, `map(x; "text"; "type"; "text")` and `formatDate(now; "dddd, MMMM D, YYYY h:mm A"; "America/Los_Angeles")`. Unquoted arguments are read as empty, and the time zone silently falls back to the org default.
- **Raw calendar ID in the API path.** Use `/v3/calendars/<id>@group.calendar.google.com/events` with a raw `@`. Make encodes the path itself, so a pre-encoded `%40` returns 404.
- **Turn on "Overwrite an existing record"** in every memory-save step. Otherwise the second turn of a conversation fails with a duplicate key error.
- **Schedule.** After importing a blueprint, set the scenario schedule to **Immediately as data arrives**. Otherwise the webhook queues messages ("Accepted") instead of replying.

## What it takes to run

| Account / app | Used for | Placeholder in the blueprint |
|---|---|---|
| Make (any plan with webhooks and data stores) | Runs the scenario | `MAKE_ZONE` |
| Make webhook | Chat entry point | `WEBHOOK_PLACEHOLDER`: create a custom webhook in module 1 |
| Make data store (structure: `transcript` text, `updated` date) | Conversation memory | `DATASTORE_PLACEHOLDER` |
| Anthropic API (Claude) | The agent | `CONNECTION_PLACEHOLDER_ANTHROPIC_CONN`; model `claude-sonnet-5-5` |
| Google Calendar (connection with Calendar permission) | Check and book | `CONNECTION_PLACEHOLDER_GCAL_CONN`, `YOUR_TEST_CALENDAR_ID` |
| Gmail | Lead and message notifications | `CONNECTION_PLACEHOLDER_GMAIL_CONN`, `test-inbox@example.com` |
| Business content | What the agent knows | The FAQ inside the "Agent config" module. The shipped copy is for a fictional test business, "Sprocket & Spoke Bike Works". |

### Test harness

Testing used a page served by the scenario itself: open the webhook URL in a browser. Nothing was embedded on a live site. For a real site, a small chat widget would POST `sessionId` and `message` (form-encoded) to the webhook and show the plain-text reply. Building that live embed is out of scope for B1.

### Files in this package

- `B1-website-chat-agent.blueprint.sanitized.json`: the blueprint exported from Make for the tested scenario, then sanitized. Connections, webhook, data store, calendar ID, inbox address and zone are replaced with the placeholders above. Make's cached per-module UI metadata (`restore`, `expect`, `parameters`, `setupValidation`) is removed because it carries account labels; Make rebuilds it on import. Every module's configuration (module, version, parameters, mapper, filters, routes) and its canvas position are kept unchanged. Import it with Make › scenario › ⋯ › Import blueprint, fill in the placeholders, then set the schedule to Immediately.
- `TEST-RECORD.md`: the final continuous test session, verbatim, with each test beat's result.
- `screenshots/01-canvas.png`: the scenario canvas. The test calendar ID is blurred.
- `screenshots/02-test-conversation.jpg`: the full final test conversation.
- `screenshots/03-test-calendar-booked-slot.png`: the booked slot on the TEST calendar.

## Test result

All four test beats passed in one continuous session (`web-3n8w0oo9`, Dec 2, 2026). See `TEST-RECORD.md` for the details.

- **(a)** It answered a pricing question from the FAQ ($79).
- **(b)** It resolved "that one" from the earlier turn ($110 more for an overhaul).
- **(c)** It declined to invent an e-bike rental rate and offered to take a message.
- **(d)** It checked the TEST calendar, booked Fri Dec 4 at 11:00 AM Pacific, and emailed the lead to the TEST inbox.

## What a production version adds

- **Error handling.** Add error-handler routes on both Claude calls, both Calendar calls and Gmail, so the visitor always gets a polite fallback ("Sorry, I couldn't reach the calendar; can I take your details?") instead of a timeout. Add retries for 429/5xx from the AI provider.
- **Double-booking guard.** Re-check the slot inside the booking route, right before creating the event. Today the check happens one turn earlier.
- **Safer event payload.** Build the calendar event JSON with a JSON module rather than a text template, so names with quotes can't break it.
- **Monitoring.** Make scenario alerts on errors, a daily count of conversations, bookings and messages, and a weekly review of transcripts where the agent declined to answer. Those declined questions are exactly what to add to the FAQ next.
- **Data hygiene.** Run a scheduled cleanup that deletes data-store records older than 24 hours, and include a privacy note on the widget.
- **Abuse limits.** Rate-limit per session/IP and cap message length.
- **A named person responsible for the result.** One owner (for example, the business's front-desk lead) who receives the lead emails, answers taken messages within one business day, keeps the FAQ current, and is accountable for the booking calendar.

## Credit

Implemented from the Maker Zero curriculum by Nick Saraev. Built, tested, and documented by Roderick Adams.
