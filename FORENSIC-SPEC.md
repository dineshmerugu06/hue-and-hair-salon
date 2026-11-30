# FORENSIC SPEC — Colors La Garriga → Hue & Hair Salon (#3 Salons)

Reference (verified live, 30 Nov 2026, ~19:10 IST)
- Awwwards nominee page: https://www.awwwards.com/sites/colors-la-garriga
  — "Colors La Garriga", Nominee, Nov 30 2026, by Iker Ezcurra (@ikerezcurra).
- Live site (from that page, link labelled `colorslagarriga.com`):
  https://colorslagarriga.com/ — fetched with curl, HTTP 200, 130,972 bytes.
- Reference description (Awwwards): "Colors is a nightclub in La Garriga, known for its
  iconic LED-lit ceiling. This feature inspires the website's entire visual language,
  allowing every visitor to choose their own colour."

## Stack (from real HTML/CSS/JS, not a summary)
- WordPress 7.1.5 + Oxygen Builder + Breakdance frontend data, Breeze cache.
- Motion engine: MotionPage 3.3.0 — GSAP 3 + ScrollTrigger + SplitText, loaded
  dynamically (`/wp-content/plugins/motionpage/assets/js/gsap/…`, then
  `/wp-content/uploads/clg/colors.js?v=457`, 328,766 bytes / 5,650 lines).
- NO Lenis on the reference (0 mentions), NO Three.js, NO WebGL library — the
  "WebGL" hero and map are hand-rolled 2D-canvas + raw `webgl` contexts in custom
  code (`colors.js`, `/wp-content/uploads/clg/onsom/onsom.js` 26,640 bytes +
  `onsom.css` 5,194 bytes). Page transitions use the View Transitions API +
  sessionStorage snapshot (`clg-next`).
- Our rebuild uses Lenis + GSAP 3.12.5 + ScrollTrigger (vendored locally) instead —
  same scroll-scrubbed feel, own code throughout. Nothing copied from the
  reference's files, assets, or code.

## Design tokens (exact, from `/wp-content/uploads/oxygen/css/variables.css`)
- `--clg-bg:#0a0710` `--clg-bg-2:#120d18` `--clg-surface:#1a1322`
  `--clg-line:rgba(255,255,255,.1)` `--clg-text:#f5f4ef` `--clg-muted:#bbb`
- Accents: green `#5dff4f`, amber `#ffc53a`, magenta `#ff3ccf`, violet `#8b5bff`,
  cyan `#2de2ff`, LED `#ff1f6d`
- Gradient: `linear-gradient(125deg,#ff7a3d 0%,#ff1f6d 52%,#6d2c8a 100%)`
  (stops as `--clg-g1/#ff7a3d`, `--clg-g2/#ff1f6d`, `--clg-g3/#6d2c8a`)
- Layout: gutter `clamp(16px,4vw,56px)`, max width `1320px`, radius `18px`,
  section padding `clamp(88px,12vw,180px)`.
- Type scale (from `selectors.css`, 178,476 bytes): hero display
  `clamp(40px,6.6vw,116px)`, weight 900, line-height 0.95, uppercase,
  letter-spacing -0.01em; H2 `clamp(30px,4.4vw,64px)`; section titles
  `clamp(34px,5vw,64px)` / `clamp(28px,7vw,48px)`; giant numbers
  `clamp(110px,22vw,300px)`; body 16–20px.
- Fonts: **Menda Black** (display, self-hosted woff2 `menda_black.woff2`) +
  **Montserrat variable** (body, self-hosted woff2). Our rebuild: Archivo Black
  (free Menda stand-in, same heavy grotesque role) + Montserrat variable,
  both vendored in `fonts/`.

## Colour themes / "Pick Your Colour" (exact, from the intro script)
8 themes, 3 stops each, persisted in `localStorage` (`clg-theme`), gradient stops
animated with GSAP on switch. Fixed bottom dock: "Tria el teu color" /
"Gamma de colors".
- Colors `#ff7a3d #ff1f6d #6d2c8a` · Posta de sol `#ffd35c #ff8a3d #c2185b`
- Ultraviolat `#ff5ce1 #8b5bff #2a1a6e` · Neó `#3dffb0 #18c8ff #3a2bd9`
- Foc `#ffe14d #ff6a1f #c8102e` · Gel `#e8fbff #5ad1ff #2f5bff`
- Tropical `#d7ff3d #2dffa0 #00a3b4` · Arc de Sant Martí `#ffc53a #ff3ccf #2de2ff`

## Sections in order (home, from real HTML)
1. **Intro overlay** `.clg-intro` — "The Lights Switch On". First visit only
   (`localStorage clg-intro`, skipped on reduced-motion / hash / same-host
   referrer). Vertical logo lights up cycling the 8 themes; image fallback
   timeout 1200 ms.
2. **Header** `.clg-header` — fixed, blurred bg. Nav: Agenda / Espais / FAQs /
   Contacte + phone +34 618 28 65 74. "Next Party Preview": next event computed
   from a JSON party list in Europe/Madrid time (`window.clgAgenda`).
   Mobile: fullscreen menu "under the LED ceiling".
3. **Hero `#inici`** — full viewport. Canvas LED ceiling (`data-clg-led="perspective"`,
   bars flicker via `--lit` keyframes, camera slowly rotates). Eyebrow
   "La disco de La Garriga". Neon split H1 "Benvinguts a Colors" (letters split
   into `.clg-h1neon__t` spans, flicker-in). Lead: "Quan s'encén el sostre,
   La Garriga balla". Info trio: "Divendres i dissabtes — I algunes vigílies de
   festiu…" / "De 23h a 06h — Entrada gratuïta fins a les 2:30h. Després,
   10 € amb una consumició o 15 € amb dues." / "Copes i bon rotllo — Balla a la
   pista, xerra a la terrassa, pica't a la zona de jocs i brinda a la zona VIP."
4. **Doors `#portes`** — "Doors Opening from an LED Bar": scroll-pinned stage,
   doors slide open from a glowing LED bar to reveal the room.
5. **Night `#la-nit`** — "Night Typographic Composition" + "Scrolling Inside
   the Numbers": giant outlined numbers (110–300px) scrolling inside/over
   type lines (`.clg-nlines` / `.clg-nline`, one reversed). Copy repeats the
   hero lead + the two info blocks.
6. **Ambience `#ambient`** — "Spiral Photo Gallery" + "Scroll-Driven 3D Club
   Tour" / "The Dance Floor, Inside the 3D Club": scroll-scrubbed gallery of
   12 real club photos (Oct 2026 `.webp`, 768–1024px) arranged in a spiral /
   3D world (`.clg-crowd__world`), camera rotates `+=360°` over 240 s.
7. **Celebrate `#celebra`** — "This Week's Party Card" + "Fireworks Celebration"
   (canvas `data-clg-fireworks`): card "Aniversaris i esdeveniments — Per a un
   aniversari o un comiat, et reservem la zona VIP. Truca'ns al 618 28 65 74
   o escriu-nos per Instagram." + "Contacta'ns" CTA.
8. **Location `#on-som`** — "Neon Routes to the Club": 290svh sticky track,
   WebGL neon map canvas with glowing route tags (Estació · R3 ~20 min a peu;
   C-17 des de Barcelona, sortida La Garriga Sud; C-17 des de Vic), copy
   "Ens veiem sota els llums", address Carrer de la Priora Xixilona 25,
   08530 La Garriga (Barcelona), "Obrir a Google Maps". Opening-hours board
   ("Horari d'aquesta setmana"): Mon–Thu + Sun "Tancat", Fri–Sat "de 23h a 6h".
9. **Footer** `.clg-footer` — "Footer with Mouse-Reactive Smoke": big logo,
   nav, address, hours, socials (WhatsApp / Instagram / Facebook / TikTok),
   "© 2026 Colors La Garriga · Propietat de Happy Fun Company S.L.", legal links.
   Colour dock lives here too (fixed bottom pill).
10. **Side dots nav** `.clg-dots` — Inici / La nit / L'ambient / Celebra-ho /
    On som (anchor index, active state follows scroll).

## Motion inventory (from `colors.js` behaviour)
- Neon letters flicker in with `--lit` keyframes `[0,1,0.15,1,0.45,1]`.
- LED bars flicker randomly (`steps(3)`, 0.25–0.6 s), camera slow rotate.
- `data-clg-reveal` fade/blur-up on scroll; `data-clg-split` line splits.
- Fireworks canvas burst on the celebrate section; magnetic buttons
  (`data-clg-magnetic`); beams (`data-clg-beams`); footer smoke follows mouse.
- Page transition: LED-ceiling wipe via View Transitions + snapshot; 4 s JS
  fail-safe removes `clg-js`/`clg-pt-in` classes if GSAP fails to load.
- Wide-screen scaler: above 1440px, px values scale with `max(px, min(vw, vh))`.
- Reduced motion respected throughout (intro + transitions skipped).

## Routes (real)
`/`, `/agenda/`, `/espais/`, `/faqs/`, `/contacte/`, `/avis-legal/`,
`/politica-de-privacitat/`, `/politica-de-cookies/`,
`/politica-de-privacitat-xarxes-socials/`. Our rebuild is a single page;
routes become in-page anchors.

## Copy (real, Catalan, home page — translated where mapped)
- Meta: "Discoteca a La Garriga. Obrim divendres i dissabtes de 23h a 6h, amb
  entrada gratuïta fins a les 2:30h. Hits, reggaeton i bon rotllo. Majors de 18."
- Hours board, address, phone, socials as in §Sections. Next parties (Dec 2026):
  "Winter Opening" Fri 2026-12-04 23:00, "2000's Hits" Sat 2026-12-05 23:00.

## Mapping to Hue & Hair Salon (imaginary brand, Hyderabad)
- LED ceiling → the salon's **colour bar**: a ceiling of glowing colour tubes
  over the styling chairs. Same canvas, same flicker, same theme switch.
- Nightclub night → **colour day**: "When the colour bar lights up, Hyderabad shines."
- Next party preview → **next open slot** chip in the header.
- Doors → salon doors opening on scroll to reveal the studio.
- Giant numbers → **48 shades / 08 rituals / 01 colour bar**.
- Spiral gallery → scroll-driven gallery of colour work (generated photos, not
  the reference's club photos).
- Party card + fireworks → **occasion card** (bridal / party colour + styling)
  with a colour-burst canvas.
- Neon routes map → stylised neon **route map** (Metro / road / landmark tags),
  neighbourhood only — Jubilee Hills, Hyderabad. No street address, no phone.
- Hours: Tue–Sun 10:00–20:00, Monday closed (invented brand fact).
- No real prices, no real address/phone, no real staff names anywhere.
  Booking = in-page form (name / service / day) with a local success state,
  no backend. Instagram handle is imaginary: @hueandhair.hyd.

## Could not verify
- Exact easing/duration values inside `colors.js` beyond the greps above
  (file is 328 KB; behaviour summarised from named hooks and keyframes).
- The Awwwards element videos (mp4) are blank placeholders on the nominee page;
  the live site itself was the source of truth instead.
- Sub-pages (`/agenda/` etc.) were not fetched — single-page rebuild, anchors only.
- Menda is a custom font; Archivo Black is a free stand-in, not a match.
