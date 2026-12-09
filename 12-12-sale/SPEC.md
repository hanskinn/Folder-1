GOAL:    a shopper sees the 12.12 sale, reads the terms (15% off, no minimum, dates, code) and
         remembers the code SITEWIDE15 to use tomorrow
OUTPUT:  HyperFrames, 1080 x 1920, 30 fps
TIME:    16.4s x 30fps = 492 frames; no music track yet (silent for the storyboard stage)
LOOK:    ground: flat #141311 (near-black warm charcoal), 2% fibre grain, no gradient —
         a stand-in for the brand's own lifestyle photography (swap in a real photo plate later);
         ink: #F7F3EE (off-white) for all read text, outline only (no filled badge fills);
         accent: #D8B26B (warm brass/gold) on exactly one word or number per frame, never on body copy;
         display face: Playfair Display 700 (serif, rhymes with the KV's "Sale" lockup),
         -1% tracking, hero size 13% of frame height (250px); the KV itself (assets/kv/1212-sitewide-kv.png)
         is used verbatim wherever its own copy appears — never redrawn or re-set in a web font;
         body face: Inter 700, 4% of frame height (77px), +4% tracking (brand's own pill badges use this);
         medium: flat ground standing in for photography, no 3D, no glass — serif/script type and outline
         pill badges on a dark field, matching the KV's own treatment;
         light/depth: soft drop shadow under all white type (2px/6px blur/35% black, matching the KV),
         no vignette, no glow; grain only, 2%
OBJECTS: the brand's real FRWD logo (assets/logo/frwd-logo.png, white-on-transparent), performed in on
         the end card — never redrawn from memory;
         the brand's real 12.12 Sitewide Sale KV (assets/kv/1212-sitewide-kv.png) used whole and
         unedited as the hero of frame 1;
         an outline pill badge (1.5px #F7F3EE stroke, transparent fill, #F7F3EE or accent text) for every
         other callout — matches the KV's own "12.12" and "15% OFF" badges, never the earlier filled-dark pill;
         no product photography beyond the KV itself — this brief has none
MOTION:  enter: scale 0.85→1 + opacity 0→1, 0.35s, power4.out (hero text only);
         secondary tag/badge: slides up 40px + fades in, starts 0.12s after hero, 0.3s, power3.out;
         exit: hero scales 1→1.06 + fades out, 0.22s, power2.in;
         hold: each frame's full message sits on screen with no motion for at least 1.1s before its exit;
         no springs, no continuous loops, nothing drifts after landing
SHOTS:   01 HOOK      0.0–3.2s   the brand's own KV (12.12 badge, "Sitewide Sale" script+serif lockup,
                      "15% OFF" pill) scales and fades in as one piece, then holds;
                      reads: the whole headline offer, in the brand's own hand; hands off to the countdown
         02 TOMORROW  3.2–5.6s   "SALE STARTS" tag rises, "TOMORROW" lands big in the accent colour;
                      reads: when it begins; hands off to the catch
         03 CATCH     5.6–8.0s   "NO MINIMUM SPEND" lands as one bold serif line, no hero number this time;
                      reads: the offer has no catch; hands off to the window
         04 WINDOW    8.0–10.6s  "3–13 DECEMBER" outline pill badge, "shop the whole window" tag above it;
                      reads: when the discount is valid; hands off to the code
         05 CODE      10.6–13.4s "SITEWIDE15" in the outline dashed pill, "use this code at checkout" tag above;
                      reads: the exact code to type; hands off to the close
         06 END CARD  13.4–16.4s the real FRWD logo performs in (fades/scales from the mark), "12.12 SALE"
                      + "SITEWIDE15" recap line beneath, held to the end; reads: who, what to type,
                      nothing moves after
BANNED:  dark/navy void ground, glow/bloom/neon/particles, purple-blue gradients, glass cards,
         cream paper with serif display, italic accents, "01/02" numbered labels, monospace caption
         chips, logo docked in a small corner, everything centred with identical fade-up motion,
         three-card rows, KPI-style grids
QA:      frame 1 at 1.6s — the KV fully landed and legible, readable on a phone at arm's length;
         frame 3 at 6.8s — "NO MINIMUM SPEND" is one line, not wrapped, inside the 80% title-safe box;
         frame 5 at 12.0s — code pill fully legible, no clipping at the action-safe edges;
         frame 6 at 15.0s — logo + recap both settled, nothing still animating
