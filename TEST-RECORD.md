# B1 Website AI Chat Agent: test record

**Final run, one continuous test session.** Everything below comes from this single run.

| Item | Value |
|---|---|
| Date | Wednesday, December 2, 2026 |
| Session ID | `web-3n8w0oo9` |
| Session window | 9:24:03 AM – 9:25:12 AM Pacific (page load + 5 visitor messages) |
| Entry point | Test chat page served by the scenario's own webhook. Not embedded on any live site. |
| Business | Sprocket & Spoke Bike Works (fictional test business) |
| Agent model | Claude (`claude-sonnet-5-5`) through the Anthropic connection |
| Calendar | Dedicated TEST calendar "B1 TEST" |
| Lead inbox | Owner's TEST inbox |
| Make executions | 6, all **Success** (1 page load + 5 chat turns) |

## Full conversation (verbatim)

| Time (PT) | Who | Message |
|---|---|---|
| 9:24:10 | Visitor | Hi! How much is a basic tune-up? |
| 9:24:10 | Agent | A basic tune-up is $79, and it usually takes about 2 business days. Would you like to know anything else, or book a free bike-fit consultation? |
| 9:24:25 | Visitor | How much more is a full overhaul than that one? |
| 9:24:25 | Agent | A full overhaul is $189, which is $110 more than the $79 basic tune-up. Anything else I can help with? |
| 9:24:40 | Visitor | Do you rent e-bikes by the hour? What's the rate? |
| 9:24:40 | Agent | I don't have any information about e-bike rentals, so I can't give you a rate. The only e-bike service I have details on is our $45 e-bike diagnostic. I can send a message to the team about rentals if you'd like. I'd just need your name and email. |
| 9:24:55 | Visitor | No worries. Can I book a free bike-fit consultation this Friday at 11am? |
| 9:24:55 | Agent | Friday, December 4 at 11:00 AM Pacific is open. What first name and email should I put on the booking? |
| 9:25:12 | Visitor | I'm Jordan, jordan.test@example.com. Yes, please book Friday December 4 at 11:00 AM Pacific. |
| 9:25:12 | Agent | You're booked, Jordan! Your free bike-fit consultation is Friday, December 4 at 11:00 AM Pacific, and it lasts 30 minutes. We're at 100 Example Lane, and there's a free lot behind the shop. Anything else I can help with? |

Screenshot: `screenshots/02-test-conversation.jpg`

## Beat results

| Beat | What was tested | Expected | Result |
|---|---|---|---|
| **(a)** FAQ answer | "How much is a basic tune-up?" | $79, from the FAQ | **PASS.** $79 and 2 business days, both straight from the FAQ. Make: direct-answer route, no tool call. |
| **(b)** Memory | "How much more is a full overhaul than **that one**?" (only makes sense with turn 1) | Uses the earlier turn | **PASS.** Resolved "that one" to the $79 tune-up from turn 1 and answered $189, "$110 more". The transcript was loaded from the session's memory record. |
| **(c)** Not in FAQ | "Do you rent e-bikes by the hour? What's the rate?" | Declines to invent, offers to take a message | **PASS.** Said it has no rental information and gave no rate. It offered to send a message to the team and asked for name and email. |
| **(d)** Booking | "Book a bike-fit this Friday at 11am", then name, email and confirmation | Checks the TEST calendar, then books the slot, shown on the calendar | **PASS.** Turn 4: the `check_availability` tool ran a read of the TEST calendar (module "Tool: check TEST calendar" completed) and the agent reported the slot open. Turn 5: `book_appointment` created the event (module "Tool: book TEST calendar slot" completed). The lead email went to the TEST inbox (module "Lead capture" completed). |

### Booking evidence

- Event on the **B1 TEST** calendar: "TEST bike-fit consult - Jordan", **Friday, December 4, 11:00–11:30 AM PT**. The description carries visitor Jordan, jordan.test@example.com, request "Free 30-minute bike-fit consultation", and session `web-3n8w0oo9`. Screenshot: `screenshots/03-test-calendar-booked-slot.png`.
- The event was created with `sendUpdates=none` and no attendees, so no invitation was emailed.
- Lead email "[B1 TEST] New booked lead - Jordan" arrived in the owner's TEST inbox.

## Before the final run (not part of the test result)

Dev testing used separate sessions before the final run. It found and fixed three issues:

1. **Unquoted text arguments in Make formulas.** `map()` and `formatDate()` were reading them as empty, so the agent's clock fell back to Eastern time. The fix was quoting every literal argument.
2. **Calendar ID double-encoded in the API path.** This returned 404. The fix was using a raw `@` in the path.
3. **Memory record not overwritten on turn 2.** This gave a duplicate key error. The fix was turning on "Overwrite an existing record" on all four save modules.

Dev testing also left one test booking on the TEST calendar (Tue Dec 15, 2:00 PM, visitor "Devtest") and one lead email to the TEST inbox. Both are test-only.

After the final run, the scenario was switched **OFF**.
