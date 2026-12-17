# Prompt notes

How `REBOOKING_SPEC.md` was produced.

## Inputs given to Claude

1. **Agent Minutes Readout:** step times from call logs CL-001 to CL-060, with the abandoned and blank-timer rows excluded.
2. **Storm Travel Waiver Fare Rules Bulletin (Denver, November 2026).**
3. **My decisions:**
   - **What the assistant suggests on its own:** usable flights per 2.1–2.4, the `waiver_eligible` flag, fare treatment, the split option, and the documentation line.
   - **What the agent confirms:** that the customer accepts the flight, any party split, the fare difference on non-covered bookings, and delayed flights.
   - **Seating ladder for a family of four:** together on the earliest flight, then the same flight with one adult apart, then together on a later flight, then a split as the last resort. No child ever flies alone.

## Prompt

> Write the rebooking assistant spec as one Markdown file, `REBOOKING_SPEC.md`, at the repo root. A developer will build the service straight from it, so keep it precise and testable.
>
> **Sections:**
> 1. **Goal:** cut average handle time from 14.4 min toward 7, focusing on Find Open Flights (5.4), Check Waiver Rules (3.0) and Reseat Party (7.1 for parties of 3+). Use the numbers from my readout.
> 2. **Inputs:** only the fields the bulletin names: `waiver_eligible`, `fare_class`, `fare_paid_usd` and `earliest_acceptable_departure` from `cancelled_bookings_denver_storm.csv`, plus `flight_status`, `departure_datetime` and `fare_class_open` from `flight_seat_availability.csv`.
> 3. **Flight selection rules:** each rule numbered and citing its clause (2.1–2.4).
> 4. **Fare treatment:** eligible bookings (3.1–3.4) and non-eligible bookings (4.1–4.3, as a table).
> 5. **What the assistant suggests on its own vs. what the agent must confirm:** two lists, based on my decisions.
> 6. **Party seating ladder:** my four steps in order, plus the guardrails (no child alone, nothing before `earliest_acceptable_departure`, delayed flights flagged).
> 7. **When no flight works:** handoffs to Revenue Management (2.5, 4.3) and to a supervisor for fare disputes.
> 8. **Documentation line:** `STORM WAIVER DEN NOV26` plus the original confirmation number, on each flight of a split, and never on non-eligible bookings (3.6, 4.4).
> 9. **Acceptance checks:** one testable example per rule (for example, "a flight departing before `earliest_acceptable_departure` is never shown").
> 10. **Open questions.**
>
> **Don't invent:**
> - No data fields, systems, APIs or screens beyond what the bulletin and readout name.
> - No new fare rules, exceptions, refunds or alternate-airport handling.
> - No numbers beyond the ones in my readout.
> - Nothing about passenger ages or which party members are children, since the data doesn't include it.
> - If something is needed but not in the sources, put it under Open questions instead of guessing.
>
> Cite a bulletin clause, call log ID or INT-ROSALIND-01 timestamp for every rule.

## Change from the first draft of the prompt

- Renamed the output file from `SPEC.md` to `REBOOKING_SPEC.md` at the repo root, to match the kickoff.

## Checks on the output

- **Every rule cites a source.** All rule IDs (F, W, E, N, A, S, G, H, D) carry a bulletin clause, call log ID, INT timestamp or Readout reference.
- **No invented fields.** Fields the rules need but the bulletin doesn't name (origin and destination, party size, seat adjacency, fare amount, confirmation number, child flag) are in Open questions OQ-1 to OQ-3, not in the rules.
- **Numbers match the readout:** 14.4, 5.4, 3.0 (2.6 eligible / 4.6 not), 2.2 (7.1 for parties of 3+), and 22.4 min with 8.8 min hold for split-party calls.
- **Gap found while checking:** Bulletin 2.1 starts the travel window on 18 Nov, but logs CL-001 and CL-031 suggest same-day rebooking on 15–17 Nov. This is raised as OQ-4 rather than settled in the spec.
