# Prototype: rental and repair board

An AI-built proof of concept for the shared rental and repair record. It uses made-up demo data and saves nothing.

![Prototype screenshot](screenshot.png)

**Run it:** download `index.html` and open it in a browser.

## What it shows

| Try this | Result | Part of the solution |
|---|---|---|
| Reserve SKI-01 | Blocked because it is in repair | Repair status controls availability |
| Reserve the same item twice for the same dates | Second booking blocked | No double bookings |
| Check out, then Return damaged | Item moves to In repair | Return inspection |
| Technician: repair done | Item becomes available | Repair handoff |
| Return damaged while the item has a later booking, then Swap | Customer moved to the same type of item at any store | One inventory across three stores |
| Book an item that is already booked for those dates | Blocked, and the same type of item at another store is offered | One inventory across three stores |

It stands in for the recommended platform to demonstrate the rules. It is not connected to Booqable.

See [prompt-log.md](prompt-log.md).
