Mehedi Duty Manager — Month display isolation fix

Replace the GitHub Pages index.html with the index.html in this ZIP.

This fix:
- Loads a month using the exact saved month key selected at the moment of change.
- Calculates the visible calendar day count from that key, avoiding a selector/key timing mismatch.
- After cloud pull completes, it redraws only if the user is still viewing the same month. A late cloud response cannot redraw a different selected month.
- Keeps the earlier Total duplicate-fingerprint correction.

Syntax validated with Node. I cannot inspect the user's live browser localStorage or remote Supabase rows from the uploaded HTML alone, so if the December key itself already contains November records in local/cloud storage, this display-race fix may not erase those stored rows; it prevents cross-month loading/rendering caused by the selector/sync flow.
