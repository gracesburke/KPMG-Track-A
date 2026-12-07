# Prompt log

Tool: Claude. Date: December 6, 2026.

## Prompt 1 (Grace)

> okay lets build the `process-map`, `solution-and-platform`, `risk-register`, `prototype` and `roadmap`

**Result:** Claude generated `index.html` from the WOC case and the project rubric: shared inventory for three stores, booking with overlap and repair blocking, check-out, clean or damaged return, repair close-out and a manager count.

**Testing by Claude:** an automated browser run blocked a booking on gear in repair and a double booking, moved a damaged return to repair, and released it after repair. No script errors appeared.

## Team iterations

Add each new prompt, what changed and how it was checked.

### Prompt 2 (Jacob): find a replacement when booked gear goes to repair

> Here is our final project rubric and team plan. My job is the prototype: download index.html, make at least one improvement with AI, and log the prompt, the change and how I tested it.

**Problem Jacob found when testing version 1:** when an item came back damaged, the board said "1 upcoming reservation(s) need a replacement item," but did not show which reservation or offer a fix. A store associate would still have to check the other stores by hand, which is the manual step the project is meant to remove.

**Change:**
- A reservation whose item is in repair is highlighted and tagged **Needs replacement**.
- A **Swap to** button finds the same type of item at any of the three stores that is not in repair and has no overlapping booking. It picks an item at the same store first.
- If the pickup store changes, the message tells the associate to let the customer know.
- If no item of that type is free, the row says to call the customer.
- The manager view now counts reservations needing replacement and customers moved to another item.

**Testing:** an automated browser run (Playwright, Chromium):

| Step | Expected | Result |
|---|---|---|
| Book MTB-01 for Ana (today) and Ben (next week) | Both reserved | Pass |
| Book MTB-01 for Cy, overlapping Ben | Blocked as double booking | Pass |
| Book SKI-01 (in repair) | Blocked | Pass |
| Check out Ana, return damaged | MTB-01 in repair; Ben's row flagged | Pass |
| Click Swap | Ben moved to MTB-02 at Park City, store-change note shown, counters update | Pass |
| Book the only tent twice, return the first damaged | Second row says no free item, call the customer | Pass |

No script errors appeared. Screenshot: [screenshot-replacement.png](screenshot-replacement.png).


### Prompt 3 (Jacob): suggest a free item when a booking is blocked

> When I try to book something that's already booked or in repair, it just says blocked. Make it suggest the same kind of item at another store that's free for those dates, with a button to book that one instead.

**Why:** a blocked booking still leaves the associate checking the other stores by hand. With one shared inventory, the system can find the alternative itself.

**Change:**
- A blocked booking (double booking or gear in repair) now checks all three stores for the same type of item that is not in repair and has no overlapping booking, preferring the same store.
- The message names that item and its store and shows a **Book [item] instead** button.
- If the pickup store is different, the confirmation tells the associate to let the customer know.
- If nothing is free, the message says so.
- Bookings saved this way count toward "Customers moved to another item" in the manager view.

**Testing:** automated browser run (Playwright, Chromium):

| Step | Expected | Result |
|---|---|---|
| Book MTB-01 for Ben, then MTB-01 for Jake on the same dates | Blocked, MTB-02 at Park City offered | Pass |
| Click Book MTB-02 instead | Jake reserved on MTB-02, store-change note, counter = 1 | Pass |
| Book MTB-01 again for overlapping dates | Blocked, "No other item of this type is free" | Pass |
| Book SKI-01 (in repair, only pair of skis) | Blocked, no alternative | Pass |
| Re-run the Prompt 2 damaged-return swap | Still works | Pass |

No script errors appeared.
