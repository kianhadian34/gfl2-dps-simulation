# Driving the live game client — measured procedure (2026-11-30)

**What this owns:** how an agent can read the running GFL2 client and operate its UI itself, so
in-game validation is not bottlenecked on the operator transcribing numbers. It records what was
**measured**, not what was assumed, and it names what is still unproven.

**Why it exists:** every open slice in `docs/validation-plan.md` needs a number read off the live
client. Until this document, that step was performed by the project owner and written into chat by
hand. This is the procedure for doing it directly.

**Evidence status:** all of §1–§5 was executed in one session and is reproducible. Everything is
labelled `[MEASURED]` unless stated `[UNTESTED]`. Nothing here is a game mechanic — it is tooling.

---

## 1. The environment `[MEASURED]`

| Item | Value |
|---|---|
| Client executable | `F:\Exilium Standalone Global\GF2Exilium\GF2 Game\GF2_Exilium.exe` |
| Client build | **3.0.5400** (reported by the ElmoSimulator panel) |
| How it is launched | the ElmoSimulator panel's **Launch game** button (the client is fed by that server) |
| Server | listens on **7001**; database `private PostgreSQL localhost:5432 / elmosimulator` |
| Launcher process | `PCLauncher.exe` at `F:\Exilium Standalone Global\GF2Exilium\PCLauncher.exe` (no window) |
| Windows session | **session 1** (`rdp-tcp#0`) for client, server, and the agent host — *no session isolation from the user* |

**Two top-level windows belong to the client process.** `list_windows` returns both:

| window_id | title | use |
|---|---|---|
| **1378664** | `EXILIUM` | **the render window — capture and click this one** |
| 2754116 | `F:\…\GF2 Game\GF2_Exilium.exe` | not the game surface |

Observed window size: **1455 × 818**. Re-read it from `capture` each run; do not assume it.

> Select the client **by process path**, never by name alone — a Steam retail install is also
> `GF2_Exilium.exe`.

---

## 2. Capture works in the BACKGROUND — zero interference `[MEASURED]`

A capture returns the window's contents while another application is in front. Verified with the
game at z-index 11 and Hermes at 12 — the frame came back fully readable.

```
computer_use  action=capture  mode=vision  pid=<client pid>  window_id=1378664
```

Returns: `width`/`height`, a **text description** of the frame (`vision_analysis`), and a
`screenshot_path` (a shareable PNG). That description is sufficient to read screens, labels,
numbers, and button names — it is the agent's eye.

**`mode="som"` returns `0` elements, every time.** Unity exposes **no accessibility tree**, so
element indices and AX-based clicking do not exist for this client. Do not build a workflow on
element indices.

---

## 3. Input requires the FOREGROUND — this is the one real cost `[MEASURED]`

| Delivery | Result |
|---|---|
| `delivery_mode="background"` | **Silently dropped.** The click is reported as posted (`✅ Posted click to pid …`), and the screen does not change. Unity reads raw input, not window messages. |
| `delivery_mode="foreground"` | **Works.** Uses `SendInput`; observed 3/3 (Challenge, Combat Start, Escape). |

Consequences, stated plainly:

- Every click **fronts the window and moves the real cursor** in the user's active desktop session.
- A validation run is tens of clicks, i.e. seconds of focus theft spread over minutes — not zero.
- If the owner needs uninterrupted use of the machine, the run must wait, or the work must move to
  a VM where the client also runs (the client must still reach the server on **7001**).

**Coordinates are WINDOW-RELATIVE.** The driver translates to screen coordinates itself — a request
for `(1246, 736)` in a 1455×818 window was sent as screen `(1643, 971)`. Always pass coordinates
relative to the captured window, never screen coordinates.

**Every result reports `effect: "unverifiable"` even when the action worked.** Follow the `verdict`
and **re-capture** to confirm; never re-send an input because the effect was unverifiable.

---

## 4. Finding UI targets without an accessibility tree `[MEASURED]`

Since there are no element indices, targets are located by **colour mask + connected components**
on the captured PNG. The host has **PIL 12.3 but no numpy**, so this is pure PIL.

- **Red mask** (`r > 130`, `r > 1.55·g`, `r > 1.55·b`) isolates red/danger buttons —
  `Challenge` resolved to `x1088-1404 y712-760`, centre **(1246, 736)**.
- **Bright/saturated mask** (`max(r,g,b) > 150` and `max−min > 60`) isolates the orange primary
  button — `Combat Start` resolved to `x584-868 y716-776`, centre **(726, 746)**.

Reference implementation (save anywhere; no repo dependency):

```python
#!/usr/bin/env python3
"""Find UI hitboxes in a captured game frame by colour (PIL only, no numpy)."""
import sys
from collections import deque
from PIL import Image

BLOCK = 4  # coarse grid cell, px

def build_mask(px, w, h, mode):
    gw, gh = (w + BLOCK - 1) // BLOCK, (h + BLOCK - 1) // BLOCK
    counts = [[0] * gw for _ in range(gh)]
    for y in range(h):
        row = y // BLOCK
        for x in range(w):
            r, g, b = px[x, y][:3]
            if mode == "red":
                hit = r > 130 and r > g * 1.55 and r > b * 1.55
            else:
                mx, mn = max(r, g, b), min(r, g, b)
                hit = mx > 150 and (mx - mn) > 60
            if hit:
                counts[row][x // BLOCK] += 1
    need = (BLOCK * BLOCK) // 3
    return [[counts[y][x] >= need for x in range(gw)] for y in range(gh)]

def components(grid, gw, gh, min_blocks=3):
    seen = [[False] * gw for _ in range(gh)]
    out = []
    for sy in range(gh):
        for sx in range(gw):
            if not grid[sy][sx] or seen[sy][sx]:
                continue
            q, x0, x1, y0, y1, n = deque([(sx, sy)]), sx, sx, sy, sy, 0
            seen[sy][sx] = True
            while q:
                x, y = q.popleft(); n += 1
                x0, x1, y0, y1 = min(x0, x), max(x1, x), min(y0, y), max(y1, y)
                for dx, dy in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                    nx, ny = x + dx, y + dy
                    if 0 <= nx < gw and 0 <= ny < gh and grid[ny][nx] and not seen[ny][nx]:
                        seen[ny][nx] = True; q.append((nx, ny))
            if n >= min_blocks:
                out.append((n, x0 * BLOCK, y0 * BLOCK, (x1 + 1) * BLOCK, (y1 + 1) * BLOCK))
    out.sort(key=lambda t: -t[0])
    return out

im = Image.open(sys.argv[1]).convert("RGB")
w, h = im.size
grid = build_mask(im.load(), w, h, "bright" if "--bright" in sys.argv else "red")
for n, x0, y0, x1, y1 in components(grid, len(grid[0]), len(grid))[:18]:
    print(f"  x{x0}-{x1} y{y0}-{y1}  {x1-x0:4d}x{y1-y0:<4d} blocks={n:5d}  click=({(x0+x1)//2},{(y0+y1)//2})")
```

Largest blob first is usually the primary button. A **red outline around a selected icon** also
surfaces in the red mask — read the description before clicking a small blob.

---

## 5. The verified navigation path `[MEASURED]`

```
Campaign > Combat Simulation > Target Practice > Set Weakness / Set Skill > Challenge
         > (loading) > Deployment > Combat Start > tactical battle
```

Measured state at each screen:

| Screen | Read from the frame | Coordinates found |
|---|---|---|
| **Target Practice** | `Mech Puppet — <name>`; **Set Weakness** (6 elemental icons, one outlined); **Set Skill** (2 icons); Weakness Challenge Records; Highest Score | **Challenge** `(1246, 736)` |
| **Loading** | `Loading Resources NN%`, a loading tip, bottom progress bar | — |
| **Deployment** | `Deploy 5/5`, `Combat Effectiveness NNNNN`, enemy bar `Lv.65 x196 100%`, `Click tile or drag to deploy` | **Combat Start** `(726, 746)` |
| **Tactical battle** | `01/07 Turn`, objective `0/800`, selected-doll panel (name, HP `x/y`, stats), five skill buttons, **End Action** (`Z`) | — |

**`Escape` closes the enemy intel overlay** (`Click anywhere to exit`). That overlay lists the
puppet's abilities and is a free source of classification text.

---

## 6. What the client told us that the documents did not have `[MEASURED]`

Read directly off the Target Practice and intel screens:

- **Mech Puppet — Frost Master** is **immune to all Phase damage except Freeze**, and **cannot be
  inflicted with Phase weaknesses outside of Freeze**. So a **Burn-weak** dummy — which Vector's
  slices require — is **not** this puppet. The weakness/puppet selection is the open question.
- **Set Skill — "Fire Suppression":** *"Mech Puppet will attack 4 times per turn."*
- **Deep Blocker:** *"Unaffected by control effects like Stun, Taunt, Command Prohibition, or
  Frigid."* — the first in-game evidence that **Command Prohibition** is a real control category,
  which is what `deny_skills` models (`docs/research.md` §3.31), and that an enemy can be immune.
- **Large Target:** *"Cannot take Cover due to its large size."* — an **observable** "large target"
  classification. This is the condition FK4 (Proliferating Despair) is gated on, recorded as an
  unmodelled gap in `docs/dolls/vector.md` G10. It is visible in-game; it is not yet modelled.
- **The default deployment is the starter team** — Makiatto · Nemesis · Groza · Sabrina. **Neither
  Vector nor Qiongjiu is deployed**, so a run started this way measures nothing the validation plan
  claims. The loadout must be set before any slice is attempted.

---

## 7. NOT yet proven `[UNTESTED]`

1. **Reading a floating per-hit damage number from a combat frame.** This is the whole point and it
   has not been done yet. The Damage Stats *dialog* gives per-battle totals only; the per-hit number
   is a transient on the combat screen. Capture rate vs. the number's on-screen lifetime is unknown.
2. **Whether the Set Weakness panel offers Burn** on any puppet (Frost Master refuses it).
3. **Whether an auto-battle toggle exists.** Turn 1 was manual (`End Action` on `Z`); playing seven
   turns by hand is ~35 clicks. A speed/auto control appeared to exist in the top-right but was
   never confirmed.
4. **Deploying a specific doll.** Whether the Refitting Room ("Use Refitting Room settings") or a
   manual tile click is the reliable path to a single-doll test team.

Any claim in §7 must be measured before it is written down as procedure, per the project's evidence
discipline (`docs/project.md` §3.6).

---

## 8. Related documents

- `docs/validation-plan.md` — owns **what** to measure and the predicted numbers. This document
  only owns **how** to reach the client.
- `docs/dolls/vector.md` — owns Vector's data and the `deferredNote` gaps referenced above (G10).
- `docs/research.md` §3.31 — skill denial, which **Deep Blocker** corroborates as a real category.
- `docs/project.md` §1.5 — documentation ownership map.
