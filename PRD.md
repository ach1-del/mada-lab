# PRD — MADA LAB (مختبر المدّ)

**Vision.** A small, dense, professional 3D lab: four experiments that exist only as
code. It is the front door of the user's public GitHub work, not a portfolio of images.

**User.** Arabic-reading phone user (375px first), curious, impatient: the first frame
must already move, and switching experiments must be instant.

**Must have**
1. Full-viewport WebGL canvas, one renderer, four swappable scenes.
2. Rail of 4 numbered experiments (Arabic line + English title), keyboard 1–4/arrows.
3. Each scene: own camera framing, OrbitControls (drag to rotate, auto-rotate), pointer
   influence where it makes sense.
4. Vendored three.js 0.180 (no CDN dependency), single index.html for everything else.
5. Identity: ink/paper/amber, Space Grotesk display + Tajawal Arabic, grain overlay,
   no blue-purple gradients, no 3-equal-card grid.

**Scenes**
- 01 TIDE FIELD — 140×140 point grid, vertex-shader two-wave surface + pointer ripple.
- 02 VOXEL BLOOM — ~2k instanced cubes in a sphere, per-instance sine breathing.
- 03 CITY DUSK — instanced box city, fog, low warm sun, slow orbit.
- 04 HARMONIC ROPE — ribbon driven by two transverse harmonics (no chain solver),
  two posts, amber rope.

**Non-functional**
- 60 fps target at pixelRatio ≤ 1.5; pause render when tab hidden.
- `prefers-reduced-motion`: no auto-rotate.
- No network calls except Google Fonts; everything else local.
- Accessibility: real buttons, aria-pressed, visible focus, alt-free canvas with
  aria-label, text contrast ≥ 4.5:1.

**Out of scope (v1).** Games, accounts, backend, leaderboard, sound, Arabic/English
toggle. Games are phase 2 on the same site.

**Success.** Live URL opens on the phone, first scene animates within ~2 s, every rail
row switches scenes, zero console errors.
