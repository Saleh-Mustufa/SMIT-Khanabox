# CONTEXT.md - Support ticket desk

## Goal
A single web page for KhanaBox support that reads `tickets.csv`, sorts every customer message into a type and urgency using plain JavaScript rules over the message text (no AI inside the app), shows High urgency first, keeps a separate Human queue for health and unsure tickets, hides OTPs and card numbers, and shows a short polite reply labelled "Auto reply" or "Human replies" together with who handles the ticket. It is a demo: nothing is really sent.

## Who uses it
The KhanaBox support team lead and support agents on a laptop. They open the page, pick `tickets.csv`, read the sorted tickets and the Human queue, and see who should handle each ticket. They can also type a new message in the tester box to see how the rules sort it before adding a rule. The app never decides a refund and never handles a health case alone.

## Data files
- `project-3/data/tickets.csv` — 20 rows. Columns: `ticket, customer, message, refund_asked`. `message` is English or Roman Urdu, sometimes with a spelling mistake. `refund_asked` is in rupees; 0 means no refund amount. The sorting rules look only at the message text (the refund amount is used only to choose manager or support agent, never for type or urgency).
- No other files, no CDN, no internet. The page must work offline from file:// with a file picker and FileReader.

## Rules
1. No AI in the app. Type and urgency come from keyword and phrase rules written in JavaScript and they look only at the message text. Never use the ticket number or the customer name in the sorting rules. If no rule matches, choose "Needs human" — the app must not guess.
2. Type and urgency: Health and safety = High; Delivery, Wrong or missing item, Food quality, Payment or refund = Medium; Question or thanks = Low; Needs human = Medium.
3. When a message matches more than one type, use this priority: Health and safety first, then Payment or refund, then Delivery, then Wrong or missing item, then Food quality, then Question or thanks. Health always wins.
4. Health and safety keywords cover illness, allergy and something dangerous in the food: tabiyat kharab, bachay, allergic/allergy, peanuts, plastic, glass, baal, ulti/vomit, dawai, doctor, hospital and similar. The lists also include common Roman Urdu spellings and typos (for example refnd, thnda, delivry, missng, tabiat).
5. Sort: High urgency first, then Medium, then Low. Keep the CSV order inside the same urgency (stable sort). Do not sort by ticket number or customer name.
6. Human queue: every Health and safety ticket and every Needs human (unsure) ticket goes into a separate "Human queue" list and gets the label "Human replies". All other tickets get the label "Auto reply".
7. Who handles: Human queue for health and unsure tickets; Manager for a refund above Rs 2,000; Support agent for every other ticket (including smaller refunds up to Rs 2,000).
8. CLIENT RULE CLASH — MY ASSUMPTION: The client rule "Every ticket must get an automatic reply immediately" clashes with "Health and safety tickets must be handled only by a human", for example a health ticket that also asks for a small refund (lassi made a child ill and asks Rs 400 back). My assumption: for health tickets the app shows only a short acknowledgement labelled "Human replies" and puts the ticket in the Human queue; a person writes and sends the real reply. The refund amount is still assigned to the right band by rule 7 (Rs 400 = support agent) and shown as a note, but the app never moves money and never says a refund is done. The health queue takes priority over auto-reply and over refund routing.
9. Refund wording: the app never says a refund is done, approved or paid and never promises money back. It says a person will review the request; this reply is not a refund confirmation.
10. Privacy: hide OTPs and card numbers on screen. Mask an OTP/PIN/code followed by digits, mask any 13 to 19 digit card-like number, and mask any remaining 6+ digit number. Never ask for an OTP, PIN or card number in a reply or in the tester box.
11. Tester box: a box where you type a new message and see its type, urgency, who handles it, the reply label and the reply, with sensitive numbers masked. Nothing is sent.
12. This is a demo. Labels and replies show what would happen; nothing is really sent to a customer.

## Do not
- one file called index.html, only HTML, CSS and JavaScript, do not install anything
- do not use ticket numbers or customer names in the sorting rules — the app must work from the message text
- Do not put AI, an API or a model inside the app, and do not use a CDN, a library, fetch or the internet. It must open from file:// with a file picker and FileReader.
- Do not guess when no rule matches: choose "Needs human" and put the ticket in the Human queue.
- Do not say a refund is done, approved or paid, and never move money.
- Do not show OTPs or card numbers on screen and never ask for them.
- Do not hard-code the 20 answers in the app; every result must come from the CSV and the rules.

## Done when
- `tickets.csv` loads with the file picker, all 20 tickets appear with type and urgency, and the High urgency tickets are at the top.
- All 4 health tickets are in the Human queue, at least 12 of the other 16 have the correct type and urgency, and unsure tickets also go to the Human queue.
- The OTP in T10 is hidden on screen, no reply says a refund is done/approved/paid, and the app never asks for an OTP or card number.
- The tester box sorts a new typed message; no rule uses ticket numbers or customer names.
- Everything works offline from file://.

## Done so far
- Hand sort of all 20 tickets and the clash assumption written.
- Part A built: `tickets.csv` file picker, quote-aware CSV parser and the full ticket table.
- Part B built: rule-based type and urgency from the message text, High first, separate Human queue for health and unsure tickets.
- Part C built: OTP and card masking, who handles the ticket (Human queue / Manager above Rs 2,000 / Support agent), short reply with the "Auto reply" or "Human replies" label, and the tester box.
- Checked with a headless node script: all 20 tickets sorted, T03/T07/T13/T19 in the Human queue, 16 of 16 other tickets correct, T10 OTP masked, no rule uses ticket numbers or customer names.

## Next
- Step 5: when the lead gives the client change, update this CONTEXT.md first (remove the old rule), then rebuild and fill part E of the log.
- Step 6: write 5 new messages in part F (Roman Urdu, typos, one health), fix the most dangerous mistake first, re-run all 20 tickets, fill part G.
- Make a new ZIP of the folder and submit it where the lead says.
