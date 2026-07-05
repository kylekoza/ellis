# MAYDAY! Emergency Shift ✈️

A single-file browser game where you're the captain when everything goes wrong.

Every flight starts calm, then an emergency hits — and each one is modeled on a **real aviation incident**, with its own survival mechanic drawn from what the actual crew did. Land the plane, save every soul, and keep your wings across a seven-flight shift.

Built for Ellis, who loves commercial airplanes and knows more about crash investigations than most adults.

## Play it

No install, no build, no internet required. Just open [`index.html`](index.html) in any modern browser (double-click it, or drag it into a browser window).

Optional local server:

```bash
python3 -m http.server 8321
# then visit http://localhost:8321
```

## How to fly

| Key | Action |
| --- | --- |
| `▲` / `▼` | Pitch nose up / down |
| `W` / `S` | Throttle up / down (when you have engines) |
| `F` | Deploy next flap stage (too fast = flaps jam!) |
| `G` | Gear up / down |
| `SPACE` | Context action — the emergency tells you what it does |
| `R` | Go around (once per flight, needs engines) |
| `A` | Toggle autothrottle (upgrade only) |

Touch controls appear automatically on tablets and phones.

**The goal:** touch down gently, in the green touchdown zone, on the runway. Under ~200 fpm is a landing; feather-soft is a **BUTTER 🧈**. A live checklist on screen walks you through flaps, gear, and speed on every approach.

## The run

A **shift** is 7 flights. Between each one:

1. **Choose your route** — calm / risky / wild destinations, each with a score multiplier and clearly labeled stakes (short runway, night, fog, spreading fire...).
2. **Draft an upgrade** — pick 1 of 3 from cards like carbon brakes, weather radar, a RAT turbine, or a once-per-shift Miracle Charm.

Your **Reputation** is your life bar. Butter landings earn it back; hard landings, overruns, and crashes drain it. Bold calls flown cleanly earn *bonus* reputation — but flub one and it bleeds. Hit zero and you're grounded. Survive to flight 7 and you face a **Legendary** — a famous save with two emergencies stacked at once.

Everyone always survives, every time — even a wrecked aircraft ends with "everyone evacuated down the slides."

## The emergencies

Each incident has a signature mechanic based on the real event:

| Emergency | Inspired by | Your move |
| --- | --- | --- |
| Dual engine failure (bird strike) | US Airways 1549, *Miracle on the Hudson* (2009) | Dead-stick glide; ditch on the river with wings level |
| Fuel exhaustion | Air Canada 143, the *Gimli Glider* (1983) | The sideslip — dump altitude without gaining speed |
| Engine fire | The drill every crew rehearses | Race the fire timer; fire the bottle once it's armed |
| Landing gear jammed | LOT 016's Warsaw belly landing (2011) | Hand-crank the gear, or belly-slide with the nose held high |
| Total hydraulic failure | United 232 at Sioux City (1989) | Fly on engine thrust alone — no pitch control |
| Rapid depressurization | Aloha 243, the "convertible 737" (1988) | Dive against the oxygen clock without overspeeding |
| Volcanic ash (all engines out) | British Airways 9 over Jakarta (1982) | Glide out of the ash, relight the engines, land near-blind |
| Severe windshear | The microburst accidents of the 1980s | Thread between visible downdraft shafts; go around if needed |
| Cracked windshield | British Airways 5390 (1990) | Stay under a shrinking speed limit — flaps are life |

Surviving each one unlocks its **Incident File** — a collectible card with the real history behind it. Butter it for the gold star.

## Progression

- **Rank & fleet** — earn XP to climb from Trainee First Officer to Legend of the Skies, unlocking bigger aircraft (737 → A320 → 757 → 787 → 747 → A380), each with real handling trade-offs.
- **Incident encyclopedia** — collect all 12 files.
- Everything saves to your browser's local storage.

## Tech

Pure HTML, CSS, and vanilla JavaScript in one file. Canvas 2D for rendering, Web Audio for sound. No dependencies, no frameworks, no network calls.
