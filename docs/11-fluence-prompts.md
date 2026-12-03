# 11 — Fluence: rename, visuals, negotiation, brand nudge (v3)

Feedback on 2026-12-03 after the live test:
1. A neutral payment nudge to the brand.
2. More visual: the brand's profile on each deal, and a preview of the creator's Instagram / TikTok / YouTube on the account page.
3. Negotiation.
4. A new demo: Bhroovi Gupta, a budding creator, gets three brand DMs and doesn't know how to price them. Fluence takes her from message to payment.
5. New name **Fluence**, about 40% more feminine.

Each prompt says "only add" so the existing flows keep working.

## F1 — Rename to Fluence and soften the look
```
Rename the product from Deal Desk to Fluence everywhere: app name, header, page titles, landing page, owner dashboard, invoice pages (footer "Sent with Fluence") and email subjects. Restyle it to feel about 40% softer and more feminine while staying clean and modern. Colours: page background warm ivory #FBF6F3; cards white; primary deep berry #9B2C5E for buttons and links (white text); soft blush #F6DDE4 for chips, tags and selected states; rose #E07A95 for small accents and the progress highlights; text plum-black #2A1A22; muted text #7A6670; borders 1px #EADCE1. Keep red flags clearly red (#C62828) and paid/success green (#2E7D5B). No drop shadows anywhere. Corners: cards 16px, buttons and inputs 10px, chips fully rounded. Type: headings in "Fraunces" from Google Fonts (weight 600, the page title can use Fraunces italic), body text stays the current sans-serif. Logo: the word "Fluence" in Fraunces italic with a small blush dot after it. Landing page headline: "Know your worth. Get paid for it." Subline: "Fluence reads your brand DMs, prices the deal, helps you negotiate, checks the contract and makes sure you get paid." IMPORTANT: only names, colours, fonts, corners and the landing text change. Every page, button and flow must keep working exactly as now.
```

## F2 — Make it visual: creator profile previews, brand panel, DM screenshots
```
Make Fluence more visual. Only add; keep all flows working as now.
1) Account / profile page: a header like a social profile: round profile photo (I upload it), my name, a short bio, city and my niches as blush chips. Below it, one preview card for each platform I have added (Instagram, TikTok, YouTube; show only the ones I added): the platform's icon, @handle linking to my real profile in a new tab, followers, engagement, and a 3-column grid of up to 6 post thumbnails I upload, styled like that platform's profile grid. If I paste a public post URL, try the platform's official oEmbed to show the post; if that fails, show my uploaded thumbnail. Show the same compact profile card at the top of the Deals page.
2) New deal from a message: next to the paste box, let me upload 1-3 screenshots of the DM (PNG/JPG up to 5MB each). If I upload screenshots and leave the text box empty, send the images to the AI (same key, vision) to copy out ONLY the message text into the box, so I can check and edit it before clicking "Read this message". The AI still reads the deal from the text only. Save the screenshots with the deal.
3) Each deal page starts with a Brand panel: brand logo or profile screenshot (upload), brand name, @handle with a link, agency name if any, contact name, and the original DM screenshot(s) shown as a phone-style message bubble next to the pasted text.
4) A stage tracker at the top of each deal: Message, Quote, Negotiation, Contract, Agreed, Invoiced, Paid. Done stages filled berry, current stage rose, later stages outlined.
5) Deals list: each row shows the brand logo (or the brand's initials in a blush circle), the brand name, deal type, final or fair amount and a coloured status chip.
```

## F3 — Negotiation
```
Add a Negotiation section to each deal, between the quote and the contract check. Only add; keep everything else working as now.
1) "My numbers": Target (default the Fair quote), Walk-away (default Low) and Stretch ask (default High), all editable, shown as a horizontal bar. The brand's latest offer is marked on the bar.
2) Rounds: a timeline where I log each round as "Brand offered" or "I countered": amount (or "no fee" / the gift), any terms changed (deliverables, exclusivity days, usage, payment days, posting date) and the message text. Show the gap between the brand's offer and my target in dollars and percent.
3) Where the offer sits, worked out by the app (not the AI): below my walk-away, between walk-away and target, or at or above target. Suggested next move by fixed rules: below walk-away, counter at target and offer one trade-off; between, counter halfway between their offer and my target, rounded to $25; at or above target, accept. For Gifted deals with no fee, suggest "Ask for a fee" at the Fair quote.
4) Trade-offs I can tick, each priced by the existing quote formula: shorter exclusivity, no usage rights / organic only, one fewer Story, add one Story, later posting date instead of same-day. The asks I added from the contract check ("Add to my reply") also appear here as tickable items.
5) "Draft my counter": the same reply drafter (Friendly, Direct, Firm) writes a short message with my counter amount and the ticked trade-offs. The only dollar amounts allowed are the brand's latest offer and my counter; check this. Buttons: Copy, and "Log as sent" (adds an "I countered" round and sets status Replied). Never send anything.
6) "Accept this offer": saves the final fee and terms, marks the deal Agreed, and the invoice amount prefills from this final agreed fee (not the quote). Show the final fee on the deal card and in the Deals list.
```

## F4 — Neutral brand nudge and a clean demo start
```
Two additions. Only add; keep everything working as now.
1) Brand payment nudge. On any unpaid invoice, even before it is due, add "Nudge the brand": a short, neutral, friendly reminder with no pressure words (no "late", "overdue", "final", no legal wording), for example: "Hi {contact first name}, a quick reminder that invoice {number} for {amount} is due on {due date}. You can pay here: {share link}. Thank you!" Buttons: Copy, "Copy for Instagram DM" (plain text, no subject), "Open in my email app" (mailto with subject "Invoice {number} from {my name}"), and "Mark as sent" (logs it in the Timeline with the date). The number, amount and dates must match the invoice exactly. Use this same neutral tone for the 3-days-before and 1-day-after reminder steps; firmer tones only from day 7. On the brand's public invoice page show a calm line under the amount: "Due in X days", "Due today" or "Payment was due on {date}", never "overdue".
2) Clean demo start. In my Settings add "Start fresh": after I type DELETE, it deletes all of MY deals, invoices, reminders, contracts and timeline entries (my profile stays) and clears the demo date. Also remove the sample customer accounts and sample deals the builder created earlier.
```

## v3 demo (60 seconds) — "Bhroovi gets paid"

| Time | Screen | Voice-over |
| --- | --- | --- |
| 0:00–0:07 | Bhroovi's Instagram profile, then her three brand DMs | "I'm Bhroovi Gupta. I'm a budding creator in New York, and brands have started DMing me." |
| 0:07–0:14 | The jewelry DM: "help me with the commercials" | "They ask me to name my price. Nobody in this industry shares rates, so I had no idea what to say, and I was undercharging." |
| 0:14–0:20 | Fluence home, her profile card with the Instagram grid | "So we built Fluence." |
| 0:20–0:28 | Upload the DM screenshot → text appears → deal card: 1 Reel, 4 Stories, 30 days exclusive, same-day | "I drop in the screenshot. It reads the deal and flags the exclusivity and the same-day shoot." |
| 0:28–0:34 | Quote $475 / $575 / $750 | "It prices it from my own numbers: $575 is fair." |
| 0:34–0:42 | Negotiation: brand offers $400 → below walk-away → counter $575 with shorter exclusivity → brand $525 → accept | "They offer $400. Fluence helps me counter, and we land on $525." |
| 0:42–0:47 | Contract check: HIGH "paid in 90 days", "Add to my reply" | "It checks the contract in plain English." |
| 0:47–0:54 | Invoice, pay up front → brand's pay page → "Nudge the brand" → Mark as paid | "The brand gets a pay-up-front invoice, and a friendly nudge, until it's paid." |
| 0:54–0:58 | Dashboard: earned this year | "Every deal, priced fairly and paid." |
| 0:58–1:00 | Fluence logo | "Fluence. Know your worth. Get paid for it." |

Honest notes: the quote uses placeholder rates (say "early estimate"); Fluence doesn't hold money; the brand offers in the negotiation scene are made up for the demo. Say so if asked.
