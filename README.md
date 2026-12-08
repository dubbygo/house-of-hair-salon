# House Of Hair Salon — 3D Scroll Demo (NOT published)

A premium 3D scroll website for **House Of Hair Salon, Venkatapura, Bengaluru**.
Open `index.html` directly in a browser (double-click). No server, no publish,
no GitHub/Netlify — screenshot approval comes first. The parent publishes after
inspecting the screenshots.

## Why this one matters

The client replied on WhatsApp and said **YES** to seeing the 3D demo
("Mene apke liye website disging kiya hai aap dekhna cahenge demo 3d website"
→ "Yes"). Hot lead. Monis ordered it "simple nahi, 3D" and added two
instructions: (1) the 3D characters ("putle") must be COLOURFUL, and
(2) the salon must look ZINDA and BUSY — like a real salon with everything
happening at once. A third instruction: make it so good the client says
"mujhe chahiye hi chahiye" — maximum wow factor, the most premium salon in
the area, so the client feels NOT buying the website would be a loss.

## What it is

- **3D salon interior (Three.js r149, bundled locally)** — dark walnut floor,
  charcoal + gold wainscot, reception counter, styling chairs, gold-frame
  mirrors, wash basin, product shelves, plants, pendant lamps, rug, big
  back-wall "HOUSE OF HAIR — HAIR • COLOUR • KERATIN • BRIDAL" sign.
- **Scroll-driven camera (GSAP ScrollTrigger)** — the camera walks through the
  salon as you scroll: entrance / payment counter → style station → haircut
  station → head-massage table → face-wash basin → finale.
- **COLOURFUL characters (Monis's feedback on the AJ demo):** stylists in
  bright magenta, royal blue, emerald and purple; clients in coral, pink and
  yellow. No muted/grey figures.
- **BUSY, lively scenes (Monis's "zinda salon" instruction):**
  1. **Reception checkout** — a happy customer in a royal-blue shirt hands
     over a gold card at the counter; cash notes and a card machine on the
     counter; receptionist in bright orange smiling and nodding.
  2. **Haircut** — royal-blue stylist cutting a caped client's hair with
     animating scissors, clippings on the floor, big gold mirror.
  3. **Head massage** — coral-robed client reclined on the massage table,
     emerald-top stylist massaging the scalp with slow circular hand motion.
  4. **Face wash** — client leaning over the wash basin with white foam on
     the face, purple-top stylist washing with a towel in hand.
  5. **Waiting customers** — two brightly dressed customers on the bench,
     one with a magazine, heads bobbing as if chatting.
  6. **Styling station** — magenta stylist straightening a client's hair
     with a gliding flat iron.
- **Sections:** hero (name big, real address + phone + hours) → services with
  demo prices → haircut scene → gallery (4 AI photos, bundled locally) →
  why choose us → head-massage & face-wash scene → 3 packages → booking
  (demo-only form) → FAQ → big footer.
- Charcoal-black + gold + warm cream palette, rose/magenta accents. Long,
  rich page. Grand hero: "Venkatapura's most premium salon".

## Real business details used (only these)

Verified from the listing only — no service list, price list or rating was
found anywhere for this salon, so all services/prices are generic demo
content (marked DEMO PRICE). Other salons' price lists were explicitly NOT
used.

- Name: House Of Hair Salon
- Address: Venkatapura, 12th Cross Rd, Bengaluru
- Phone: +91 99275 40251 (tel:+919927540251, wa.me/919927540251)
- Hours: 8:00 AM – 9:30 PM daily (real, from the listing)
- Generic demo services (all marked DEMO PRICE): Haircut ₹299, Hair Styling
  ₹499, Hair Colour ₹1,499, Keratin / Smoothening ₹2,499, Hair Spa ₹799,
  Beard Grooming ₹199, Bridal Makeup ₹4,999. Packages: Fresh Cut ₹499,
  Smooth & Shine ₹2,499, Royal Bridal ₹5,999 (all DEMO PRICE).

## Files

- `index.html` — single page (inline CSS/JS), ~56 KB
- `assets/vendor/` — three.min.js (r149 UMD), gsap.min.js, ScrollTrigger.min.js
- `assets/images/` — 4 AI-generated photos (webp, bundled locally):
  gallery-interior, gallery-haircut, gallery-massage, gallery-facewash
- `shot-desktop.jpg` — hero (desktop)
- `shot-phone.jpg` — hero (phone)
- `desk-*.jpg` / `phone-*.jpg` — full scroll-position evidence shots

## Verification

Rendered with headless Chrome via CDP (SwiftShader software WebGL) and
visually inspected. Final pass: **zero console errors**, no horizontal
overflow (desktop 1425 vs 1440 incl. scrollbar; phone 500 vs 500), all 7
services + 3 packages readable, DEMO PRICE tags legible, gallery photos
render, booking form readable (light-panel link contrast fixed once — the
"Call / WhatsApp" link was pale gold on cream), phone layout clean
(single-column).

Two defects found in my own screenshots and fixed with a re-render:
(1) the services + packages sections were missing their closing tags after a
block replacement, which made the panels swallow the rest of the page
(services panel rendered 8,459px tall) — closers restored, HTML validated
with zero nesting errors; (2) the camera sat too close to the stylists'
backs at the reception and haircut stations — pulled back and re-aimed.

## Honest limits

- Characters are stylised low-poly primitives (Three.js capsules/spheres/
  boxes), not realistic humans; faces are simple (eyes only) — but now in
  bright, varied colours as Monis asked.
- The mirror is a painted canvas texture, not a real reflection.
- No real physics or hair simulation; animations are simple loops.
- Screenshots are software-rendered (SwiftShader); on a real phone/GPU the
  scene is smoother and brighter.
- The booking form is demo-only (shows a confirmation, sends nothing).
- At the "why us" scroll position the 3D view is mostly floor + wash basin
  — the panel is the focus there.
- At the "Styled. Smooth. Stunning." scroll position the camera can catch a
  dark void corner beyond the room's right wall — the styling scene itself
  is bright and colourful.
- The fixed scene chip overlaps the hero's "Call / WhatsApp" line slightly
  at the bottom of the first screen.
