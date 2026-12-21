# Mixam runbook for Stan Quarterly

Everything between "the PDF is done" and "copies arrive." Written against
Mixam's US site as of September 2026 (reorder path re-walked 2 Oct 2026) — their UI changes, so treat the click
paths as a guide and the rules as the durable part.

---

## Let Claude drive the site

Mixam has no API or MCP server (checked December 2026), so ordering is
browser work. It doesn't have to be *your* browser work: rather than
Claude describing fifteen screens for you to reproduce, Claude can drive
Mixam itself in the Claude app's built-in browser pane. Walking the
steps by hand, screenshot by screenshot, is the fallback.

**How it goes:**

1. **You sign in to Mixam once** in the browser pane. Claude never types
   a password.
2. **Claude does the clicking**: opens the order (or the quote
   calculator), sets quantity and the page count from `sq preflight`,
   checks the specification against the last issue's `mixam.md`, sets or
   corrects the delivery address, uploads the print PDF for a new order,
   reads the artwork checks, and picks the ship date. It reads each
   screen itself — no screenshots needed.
3. **Claude stops before anything is placed** and states the item,
   quantity, total, ship date and delivery address. **You say yes** —
   then Claude confirms. Payment uses the card saved on the Mixam
   account; Claude never sees or enters card details.
4. Claude records the order number, file and fingerprint in the content
   repo's `SHIPPED.md` and the issue's `mixam.md`.

A **reorder** (Stan's copy after a proof) is the short case: Reorder on
the proof order clones the file and spec, so it is quantity, delivery
address and confirm. A **new order** (a proof of a new issue) is the
long one: the whole quote calculator plus an upload.

The rules below still apply whoever is clicking — especially the page
count and the delivery address.

---

## The one thing that will bite you

**The page count you type into the calculator is not the number of pages in
your PDF.**

Mixam's own words: if your item has a separate cover, don't include the cover
pages in your total — subtract four. A 28-page file gets entered as 24.

So for a 20-page Fall 2026 PDF:

| Order type | What it means | Enter |
|---|---|---|
| **Self-cover** | Cover printed on the same stock as the inside pages | **20** |
| Add Cover (+4 printed pages) | Separate heavier cover stock | 16 |
| Add Cover, inner cover printing = No | Separate cover, insides of it blank | 18 |

Your Summer issue was a 40-page PDF. Whichever of these you picked then, pick
the same one now, or Fall will come back a different object.

`sq preflight` prints all three numbers at the end of every run, so you never
have to do the arithmetic under pressure. Check what you selected last time
before typing.

---

## Order specification

Set these once, then reorder forever.

| Field | Value | Why |
|---|---|---|
| Product | Magazine | Right category for saddle-stitch with a cover |
| Size | Custom, 6.69 × 10.24 in (170 × 260 mm) | Matches the Summer trim exactly |
| Pages | see table above | |
| Binding | Saddle-stitch (staple) | Correct to ~60 pages; Mixam's calculator will force perfect binding if you exceed the staple limit |
| Color | Full color throughout | Your covers are duotone and the interiors have photos |
| Quantity | Whatever you actually need | It's a one-off for one reader — don't let a price break talk you into 25 |

Mixam's calculator switches you from staple to perfect binding automatically
once page count or paper weight crosses the threshold. If that happens
unexpectedly, your issue got longer than you thought — worth noticing rather
than accepting silently, since perfect binding needs a printed spine and
changes the cover artwork.

**Order a free sample pack** before you commit to a paper. Seeing your Summer
issue's stock next to the alternatives beats guessing from a dropdown.

---

## File requirements

All of this is already handled by the build — listed so you can verify rather
than trust.

- **One multi-page PDF**, covers included, in reading order. Mixam accepts
  other formats but prefers a single PDF.
- **0.125 in bleed** on every page, including inners. Already in the file:
  media box 499.68 × 755.28 pt around a 481.68 × 737.28 pt trim.
- **0.25 in quiet area and gutter** for saddle-stitch. Nothing important
  within a quarter inch of the trim or the fold.
- **Images 150–300 dpi at placed size.** Preflight reports the effective
  figure, not the raw pixel count, which is the number that actually matters.
- **Fonts embedded.**
- **CMYK preferred**, RGB accepted and converted. The build outputs RGB.
  Mixam's profile is GRACoL2006_Coated1v2 if you ever want to soft-proof.

Do not upload the `sq proof` output — that one carries crop marks.

---

## What the interface actually does

Written down from ordering Fall 2026, because the site does several
things that are not where you would look for them.

**The progress bar is the navigation.** Across the top:

```
Cart → Artwork → Payment → Confirm → Printing → Shipped
```

There are no in-page "Continue" or "Next" buttons between these stages.
You click the step itself. That is unusual and it is easy to spend ten
minutes hunting for a button that does not exist. Clicking a step cannot
place or commit anything.

**The artwork upload does not appear until after Cart.** Configure,
add to cart, and only then does the Artwork stage exist. Looking for an
upload control on the calculator page is looking too early.

**Upload processing takes up to fifteen minutes** for a full-colour
issue. The page refreshes itself; nothing to watch.

**The long block of illustrated FAQ at the bottom of the artwork page is
page furniture.** Nothing actionable is down there. Scroll back up.

**Payment comes before Confirm, and paying does not commit you.** Mixam's
own wording: you can cancel before confirming and the payment is refunded
automatically. The press only starts at Confirm.

### The delivery address carries forward silently

The ZIP from the previous order is applied to the new one with no
prompt. On the cart page the only sign is the **tax line** — for Fall
2026 it read `Tax (IN - NORTH MANCHESTER, WABASH)`, which is Stan's
address, on an order meant for Colorado.

**Change it with "Change ZIP Code" in the Your Quote panel**, under the
country dropdown. Check the tax line changed. This is the one mistake on
this page that cannot be undone after Confirm.

### How Mixam splits the PDF

With Add Cover, the single uploaded file is divided like this. Worth
knowing because it is how you verify the blanks landed correctly:

| Mixam calls it | PDF page |
|---|---|
| Outer front cover | 1 |
| Inner front cover | 2 |
| Body page 1 | 3 |
| Body page N | N + 2 |
| Inner back cover | second to last |
| Outer back cover | last |

So for a 40-page file: 36 body pages, and "Body page 35" is the about
page on PDF page 37. A `40 out of 40 positions — 100%` indicator confirms
nothing is missing.

### Warnings

Mixam's low-resolution threshold is **101 ppi**, and it reports the same
condition once per affected page rather than once per image — Fall 2026
showed twenty-three identical warnings for a single 92 ppi cover. To
find out what is actually being flagged, check the file directly rather
than counting the list:

```bash
pdfimages -list out/SQ_Fall_2026_*.pdf | awk 'NR>2 && $13+0 < 101'
```

Warnings do not block printing. The file prints as supplied.

### Decline AI Image Enhance

Mixam offers to upscale low-resolution images automatically. **Do not
take it.** Upscaling does not recover detail that was never captured, it
invents plausible detail, and on a soft-focus photograph that reads as
waxy skin and over-sharpened edges.

It also defeats the point of the proof copy: the copy exists to show what
the artwork genuinely looks like on paper. If the service quietly
improves it, the decision about the second copy is made on a different
image. Check the cover thumbnail before confirming.

### Timing the delivery: it comes UPS, and you choose the ship date

**Mixam ships by UPS, not USPS.** Every order so far has (Ground for the
proof, 3 Day Select for Stan's). A USPS Hold Mail does not touch it: the
box is left at the door while you're away.

**Order to door is about twelve days.** The Fall 2026 proof was
confirmed on a Friday, shipped the next Friday, and was due the
Wednesday after. Holiday weeks will be slower.

**You can pick a later ship date.** The quote and the reorder modal show
price cards by ship date, and the later ones are usually the cheaper.
To have a copy arrive after a trip rather than during it, order early
and choose a card that ships just before you're back. It costs less
than waiting, and the order is in. Note that the ship date also slips
if you confirm after the 4pm CT cut-off.

Once there's a tracking number, a UPS My Choice account (free) can
reroute the box to a UPS Access Point to wait for you. That is a fix
after the fact; the ship date is the plan.

## Order one: the proof copy, to yourself

Do this with the runbook open. It takes about fifteen minutes.

**Before you start**, open Order History and look at the previous issue.
Write down two things: the **cover option** it was ordered with, and the
**paper**. You need the cover option before you can type a page count,
and it is the single easiest thing to get wrong.

1. **Instant Quote Calculator.** Set:

   | Field | Value |
   |---|---|
   | Product | Magazine |
   | Size | Custom — **6.69 × 10.24 in** (170 × 260 mm) |
   | Pages | **see step 2** |
   | Binding | Saddle-stitch (staple) |
   | Colour | Full colour throughout |
   | Paper | same as last issue |
   | Quantity | **1** |

2. **Pages.** Run `sq preflight` and read the three numbers off the end
   of it. Enter the one matching the cover option you just looked up —
   **not** the number of pages in the PDF, unless the order is
   self-cover. Getting this wrong is the mistake that reprints an issue.

3. Add to cart, continue to the **Artwork** tab.

4. **Upload the one PDF.** The file with neither `_proof` nor `_screen`
   in its name. Covers are included in it; do not upload them separately.

5. **Check every page thumbnail is filled.** A grey one marked "Artwork
   Missing" blocks the proof.

6. **Check the bleed guides.** The uploader draws a blue bleed line and a
   green trim line over your pages. Confirm the cover art actually
   reaches the blue line on both covers.

7. **Preview** — the flipbook. Look for pages in the wrong order, a
   missing spread, a gutter mirrored the wrong way.

8. **PDF Proof.** Click Proof, wait for the checkmark, click again to
   open, then **download it and open in Acrobat** — not the browser —
   with Overprint Preview on.

9. **Delivery address: yourself.**

10. **Confirm.** Cut-off is 4pm CT on workdays; after that the ship date
    moves. Away when it would land? Pick a later ship date — see
    *Timing the delivery* above.

## Order two: Stan's copy

Only after the proof copy has arrived and you have read it. If it showed
anything, fix it, rebuild, and get `sq preflight` back to zero FAILs
first.

1. **Order History → find the proof order → Reorder.** This clones the
   whole specification, so you do not re-derive size, binding, paper or
   the page-count arithmetic.

2. **Replace the PDF** if you changed anything. If you did not, leave it.

3. **Change the delivery address to Stan's.** This is the one Mixam
   themselves flag as the common reorder mistake, and a reorder carries
   the old address forward silently.

4. **Check the page count** if the issue changed length. That is a
   specification change, not just a file swap.

5. Proof, then confirm.

If you reordered pages by dragging thumbnails at any point, un-confirming
can revert them — fix page order in the source and re-upload instead.

### The reorder as it actually ran (Fall 2026, 2 Oct 2026)

The click path above is from September. This is what the site did when
Stan's Fall copy was ordered, step by step:

1. **Dashboard → Recent Orders → the proof order → Reorder.** A **modal**
   opens with the spec, Quantity (check it is **1**), and price cards by
   ship date. Pick the cheapest card, then **Add to Cart**.
2. **Cart.** The right-hand "Your Quote" panel shows *Delivery options to
   <old ZIP>*. **Change ZIP Code** opens an "Enter ZIP Code" box. **That box
   only prices shipping**; it is not the address. Enter Stan's ZIP and
   click Apply. The tax line then names his town and county.
3. **Rewards.** "Use Your Mixam Rewards Points": the box takes an **even**
   number. 692 points came to $3.46.
4. **Continue** lands on the pending order (status *Initiated*). The
   **red panel is a tips carousel** with nothing to click. The
   **progress bar at the top is the navigation**. Artwork is already
   ticked, because the reorder cloned the file.
5. **The delivery address is the account's saved one.** The order page's
   Addresses section showed Billing (CB) and **Delivery (Stan's saved
   address)**, each with Edit. Nothing needs typing.
6. Scroll down: "Print my files unchecked" is carried over, then the UPS
   option, then the totals. **Delivery options load with a spinner.** The
   totals box is blank until it finishes.
7. Confirming flips the page to **"Your Order Is Confirmed (ready for
   production)"**, and an email `[Mixam][MX<order>] - Confirmation`
   follows.

**Price, 2 Oct 2026: the print line was $41.00 for one copy**, against
$10.00 for the identical spec on 11 Sep. Total with UPS 3 Day Select and
IN tax came to $55.57 after points. Expect a single copy to cost about
four times what Summer did, until that is explained. Alternatives are
priced in `sq-content/issues/2026-fall/mixam.md`.

## Ordering, step by step

1. **Instant Quote Calculator** — set the spec above, get a price and an
   estimated ship date, add to cart, continue.
2. **Download their template** from the calculator once, for reference. It
   shows bleed, trim, quiet area and gutter for your exact spec. You don't
   need it to lay out, but it's a good sanity check against what the build
   produces.
3. **Artwork tab** — upload the single PDF. Mixam runs its own preflight and
   flags problems. Every page thumbnail must be filled; grey ones marked
   "Artwork Missing" will block the proof.
4. **Check the bleed guides.** The uploader draws a blue bleed line and a
   green trim line over your pages. This is the moment to confirm your cover
   art actually reaches the blue line. Your Summer file had no bleed at all,
   so Mixam either applied a false bleed or the edges got fudged — this time
   the art genuinely extends 9pt past trim, and you should be able to see it.
5. **Preview** — the flipbook view. Good for catching pages in the wrong
   order, a missing spread, a left/right gutter that's mirrored backwards.
6. **PDF Proof** — click Proof, wait for the checkmark, click again to open,
   then **download it and open in Acrobat**, not the browser. Turn on
   Overprint Preview (Edit → Preferences → Page Display → Use Overprint
   Preview → Always). This is the closest you get to seeing the real thing.
7. **Confirm.** Cut-off for confirmed orders is 4pm CT on workdays; confirming
   after that pushes your ship date.

If you need to change something after confirming, you can **un-confirm**,
edit, and re-confirm. Each version needs a print expert's approval, so it
costs you time rather than money. One caveat from their docs: if you manually
reordered pages via the thumbnails, un-confirming can revert them — another
reason to fix page order in the source and re-upload rather than dragging
thumbnails.

---

## Order it twice

Every issue is printed twice, and the first one is a proof:

1. Build the issue and get `sq preflight` to zero FAILs.
2. Order **one copy, delivered to yourself.**
3. Read the physical copy properly when it arrives.
4. Fix whatever it shows, rebuild, then order the copy for Stan.

This is not caution for its own sake. There is a whole category of
problem that no preflight and no on-screen proof can catch, because it
only exists on paper:

- **Colour.** The build outputs RGB and the press is CMYK. Saturated
  single hues move the most, and a cover built around one is exactly the
  case that shifts.
- **Soft images.** Preflight reports effective PPI, but only the print
  tells you whether 125 ppi on a period photograph reads as character or
  as a mistake.
- **The gutter.** Whether the inside margin is genuinely enough once the
  staples are in and the thing does not want to lie flat.
- **Ink density.** Heavy dark pages showing through the leaf behind them.
- **Trim drift.** Where the blade actually fell, against where the art
  assumed it would.

Order the second copy as a **reorder** of the first, so the specification
is cloned rather than re-entered, and change only the delivery address
and the file. See below.

## Making the next issue trivial

**Reorder is the whole trick.** Order History → find Summer 2026 → **Reorder**.
It clones every specification and the uploaded files into a new pending order.
Swap the PDF, adjust nothing else, confirm.

That means you never re-derive the size, binding, paper, or the page-count
arithmetic. Fall becomes: build, preflight, reorder, replace file, proof,
confirm.

Two things to re-check on every reorder, because they're the ones that
silently carry over wrong:

- **Page count**, if the issue got longer or shorter. This is a spec change,
  not just a file swap.
- **Delivery address**, which Mixam explicitly flags as the common reorder
  mistake.

**Keep a note per issue** — order number, page count entered, cover option,
paper, quantity, ship date. Three months is long enough to forget which cover
option you chose, and the whole point of the pipeline is not re-deciding
solved things. Worth a `mixam.md` in each issue folder.

---

## Sanity checklist before every upload

```
sq preflight
```

should show zero FAILs, then confirm by eye:

- [ ] Page count is a multiple of 4
- [ ] Number entered on the calculator matches your cover option, not the raw PDF count
- [ ] Cover art reaches the blue bleed line in the Artwork tab
- [ ] No `# TODO` anywhere — preflight fails on these now
- [ ] All images present, none flagged MISSING
- [ ] Proof downloaded and read in Acrobat with Overprint Preview on
- [ ] Delivery address is right — **yourself for the proof copy, Stan for the real one**

---

## Worth knowing

- **Free sample packs** — order one; useful for choosing paper for Fall.
- **Rewards program** — Mixam runs a points scheme, double points on a first
  order with an account. Marginal at four orders a year, but free.
- **Custom quotes** — if the standard calculator won't do what you want, you
  can email specs and get a price back. Quotes are valid two weeks.
- **Colour will shift.** RGB source, CMYK press. Your Summer cover was a
  green duotone, which is exactly the kind of saturated single-hue that moves
  most between screen and paper. If Fall's cover matters to you, compare the
  printed Summer copy against what you saw on screen and adjust the source
  image, rather than trying to correct it in the pipeline.
