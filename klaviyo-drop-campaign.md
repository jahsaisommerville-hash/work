# Jushowitis FW26 drop: Klaviyo emails and texts

Drop: **Mon Dec 15, 9:00 AM PT**. All times below are Pacific.

**Audience:** a segment called **Drop list**, meaning people whose Shopify tags contain `drop-list`, plus everyone subscribed to email.

**Free-shipping link (applies DROPLIST at checkout):**
`https://jushowitis.com/discount/DROPLIST?redirect=/collections/all`

**Prices:**

| Item | Price |
|---|---|
| Painter Pants | $225 |
| Plaid Hoodie | $175 |
| C'est La Vie Tee | $55 |
| Big Beanie | $35 |

Pants + tee is $280, so it clears the $250 free-shipping threshold.

---

## The drop schedule

| # | When | Channel | Goal |
|---|---|---|---|
| 1 | Fri Dec 12, 11:00 AM | Email | First look |
| 2 | Sun Dec 14, 6:00 PM | Email + text | "Tomorrow, 9 AM" |
| 3 | Mon Dec 15, 8:45 AM | Text | Early access for the list* |
| 4 | Mon Dec 15, 9:00 AM | Email | We're live |
| 5 | Mon Dec 15, 4:00 PM | Email | Selling fast |
| 6 | Tue Dec 16, 12:00 PM | Email + text | Last call for free shipping |

*Send #3 needs the early-access link on the drop page, which I can build. Without it, move that text to 9:00 AM and change the wording to "We're live."

Texts are kept to three, which is enough. If they arrive too often, people text STOP.

---

### 1. First look (email, Fri Dec 12)

**Subject:** Fall/Winter 2026 — first look
**Preview text:** Three pieces. Dec 15, 9 AM PT.

> Fall/Winter 2026 lands Monday, Dec 15 at 9 AM PT.
>
> **Painter Pants:** distressing and paint splatters, baggy fit, double knee.
> **Plaid Hoodie:** custom plaid print, distressed, kangaroo pocket.
> **C'est La Vie Tee:** distressed, faded, boxy fit.
>
> Small run. When it's gone, it's gone.
>
> You're on the list, so shipping's free on orders of $250 or more with **DROPLIST**.
>
> **[See the collection]** → drop page

*Use one photo per piece. Put the hoodie first, since it has the strongest visual.*

---

### 2. Tomorrow (Sun Dec 14)

**Email subject:** Tomorrow. 9 AM PT.
**Preview text:** Set an alarm.

> 15 hours.
>
> The Fall/Winter 2026 collection opens tomorrow at 9 AM PT / 12 PM ET.
> Sizes S–XL. Quantities are limited, and nothing gets restocked.
>
> Your code: **DROPLIST** (free shipping on orders of $250 or more).
>
> **[Set a reminder]** → drop page

**Text:**
> Jushowitis: FW26 drops tomorrow at 9AM PT. Small run, no restocks. List gets free shipping over $250 w/ code DROPLIST. Reply STOP to opt out

---

### 3. Early access (text, Mon Dec 15, 8:45 AM)

> Jushowitis: You're in early. FW26 is open for the list right now, 15 min before everyone else: [early-access link]

---

### 4. We're live (email, Mon Dec 15, 9:00 AM)

**Subject:** FW26 is live
**Preview text:** Painter Pants, Plaid Hoodie, C'est La Vie Tee.

> It's open.
>
> **[Shop Fall/Winter 2026]** → free-shipping link
>
> Free shipping on orders of $250 or more is already applied through that button.
> Pants + tee = $280. You're covered.

---

### 5. Selling fast (email, Mon Dec 15, 4:00 PM)

**Subject:** Sizes are going
**Preview text:** What's left of FW26.

> Some sizes are already gone.
>
> If it's been sitting in your cart, this is the moment.
>
> **[Shop what's left]** → free-shipping link

*Send only to people who haven't ordered: exclude anyone who "Placed Order" since Dec 15.*

---

### 6. Last call (Tue Dec 16, 12:00 PM)

**Email subject:** Last call on free shipping
**Preview text:** DROPLIST ends tonight.

> DROPLIST stops working at midnight.
>
> After that, whatever's left goes back to regular shipping. Nothing gets restocked.
>
> **[Shop now]** → free-shipping link

**Text:**
> Jushowitis: Last call. Free shipping over $250 (DROPLIST) ends at midnight tonight: [free-shipping link]

*To actually end the code at midnight, tell me and I'll set an end date on DROPLIST.*

---

## Automatic messages (turn on once, then they run by themselves)

1. **Welcome:** sent when someone joins the list.
   - Email right away. Subject: "You're on the list."
   - Include the drop date and the DROPLIST code.
2. **Abandoned checkout:** sent when someone starts checkout but doesn't finish.
   - Email after 1 hour, with a picture of what they left.
   - Text after 4 hours, but only during drop week.
3. **Abandoned cart / browse:** sent to people who looked at or added an item and left.
   - Email after 2 hours.
   - Needs the Klaviyo app embed turned on in the theme (see setup).
4. **Thank you:** sent after an order.
   - Email after 1 day: "Thanks for copping. Tag @jushowitis when it lands."
   - Good for getting photos of customers wearing the pieces.

Klaviyo has ready-made versions of all four under **Flows → Create flow → Browse pre-built**. Swap in the wording above.

---

## Setup checklist in Klaviyo

- [ ] **Shopify integration:** in Klaviyo, open Integrations → Shopify and turn on "Sync email subscribers." Shopify customers who signed up then flow into a Klaviyo list.
- [ ] **Theme app embed:** in Shopify, go to Online Store → Themes → Customize → App embeds, and turn on **Klaviyo**. This is currently **off**, which means no browse or cart tracking.
- [ ] **Texting:** in Klaviyo, open Settings → SMS and register a toll-free number. Carrier approval can take days, so start now.
- [ ] **Segment:** create a segment called "Drop list" where Shopify Tags contains `drop-list`.
- [ ] **Send me two IDs:**
  - Klaviyo **public API key**: Settings → Account → API keys. It's 6 characters and safe to share.
  - The **List ID** of the list sign-ups should go to.

  With those, I'll connect the drop page form so phone numbers arrive in Klaviyo with texting permission recorded.
