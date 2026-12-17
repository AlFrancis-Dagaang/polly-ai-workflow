# Doherty Threshold: answer in under 0.4 seconds, or show that you are working

**From the deck:** 53% of mobile visits are abandoned when a page takes longer than 3 seconds to load (Google, 2016). Doherty and Thadani, IBM, 1982; instant, noticed, "is it broken?" at 0, 0.4 s, 1 s, 3 s+. Examples: a feed that shows its shape at once and fills in; a Like heart that turns red before the server answers.

**Ask:** under 0.4 s, or a visible "working"?

**Look for**
- A click with no change on screen for more than about half a second.
- A blank area while data loads, or a bare "Loading…".
- A save, send or approve with no sign it started, or one that lets people tap twice.
- A long wait (a poll, an external call) with no stated state: sent, working, done, failed.
- A failure that leaves the screen as it was.

**Fix**
- Respond at once to the tap (a pressed state, a disabled button, the optimistic result).
- Show the shape of what is loading (skeleton rows), not a blank.
- For waits past about 1 s, say what is happening ("Checking Jira…") and what comes next; on failure say what went wrong and how to retry.
- Disable the control while its request is in flight.

**L1A defaults (change freely):** any call to Jira, AWS or the Ask L1A chat that shows no state for more than 1 s is a fail.

**Doesn't apply:** static content with no request. Mark n/a. You cannot measure speed from source; say which timing you only inferred.
