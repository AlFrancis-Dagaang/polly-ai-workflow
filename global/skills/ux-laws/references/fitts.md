# Fitts's Law: the bigger and closer a target, the faster and easier it is to hit

**From the deck:** 49% of 1,333 people observed held their phone in one hand, so the thumb did the tapping (Hoober, 2013). Paul Fitts, 1954; time = a + b · log2(distance ÷ size + 1). Example: closing a pop-up whose close button is tiny and far.

**Ask:** is the main action big and close?

**Look for**
- The main action smaller or fainter than a secondary one.
- Controls under about 24 × 24 CSS pixels, or crowded so a tap can hit the wrong one.
- The action far from the thing it acts on (a button at the far end of a wide row).
- On a phone: the main action at the top, out of thumb reach.
- A destructive action next to a frequent one.

**Fix**
- Make the main action the biggest target near its subject.
- Give targets at least 24 × 24 CSS pixels (44 on touch where you can) and space between them.
- Keep a destructive action apart from the frequent one, behind a confirmation that names the record.
- On a narrow screen, put the main action where the thumb rests.

**L1A defaults (change freely):** a row's Approve or Link control under 28px high, or touching another control, is a fail.

**Doesn't apply:** keyboard-only tools. Still check that focus order reaches the main action first.
