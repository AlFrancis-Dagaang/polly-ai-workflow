# Jakob's Law: people spend most of their time in other apps, so they expect yours to work the same way

**From the deck:** 50 ms is enough for people to judge a site; simple, familiar layouts were rated most appealing (Tuch et al., Google Research, 2012). Jakob Nielsen, 2000. Example: "Where's my cart?", where the cart icon has moved.

**Ask:** does it behave like apps they already use?

**Look for**
- A control that looks like one thing and does another (a link that acts like a button, a toggle that needs Save).
- A custom widget where the platform or the project's own component exists.
- Unusual placement of search, the account menu, close, back or the row menu.
- Different words or icons for the same thing on different screens of the same app.

**Fix**
- Use the project's own components and patterns, and the platform's native behaviour.
- Put familiar things where people look: search above the list, the row menu at the row's end, close at the top right.
- Use one word and one icon for one thing, everywhere.

**L1A defaults (change freely):** a new control that duplicates an existing console component (the `console/src/components/ui` set, the register's cells, the Approve dialog) is a fail. Match the console before matching other products.

**Doesn't apply:** a real, tested improvement over a convention. Say what you tested; otherwise it's a fail.
