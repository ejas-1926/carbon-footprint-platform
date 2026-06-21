# Building a Carbon Footprint Awareness Platform in one evening with AI

*My build-in-public log for PromptWars: Virtual — Challenge 3.*

The brief was deceptively simple: **design a solution that helps individuals understand, track, and reduce their carbon footprint through simple actions and personalised insights.**

The trap in "carbon footprint app" is that most of them die at *understand*. They throw a number at you — "you emit 7.4 tonnes" — and walk away. A number with no context is just guilt. I wanted the whole arc the brief actually asked for: understand → track → **reduce**, with the reduce part feeling possible instead of preachy. Here's how I got there, and where the AI did the heavy lifting.

## The decision that shaped everything: one file, zero build

The challenge rewards a *working, deployed* app, not a repo that needs ten minutes of `npm install` to run. So I made an early call that drove every other decision: ship a **single self-contained `index.html`** — no framework, no bundler, no backend. Vanilla JS, hand-written CSS, inline SVG for the charts.

That sounds retro in 2026, but it bought me three things that mattered on a deadline:

- **Deploy in 60 seconds.** Drag one file onto Netlify Drop and it's live. No build pipeline to debug at 1am.
- **Privacy as a feature.** Nothing leaves the browser. For a tool asking people about their diet, travel and home, "your data never moves" is a real promise, and the architecture makes it true by default.
- **It loads instantly.** No 300KB of framework before the first paint.

I leaned on the AI agent to scaffold the layout and the styling system, then drove the calculation logic and emission factors myself, because that's where correctness actually lives.

## Modelling a footprint without drowning the user

The hardest design problem wasn't code — it was **how much to ask**. A precise carbon audit needs dozens of inputs nobody has the patience for. So I scoped to the five categories that make up the bulk of a personal footprint: ground transport, flights, home energy, food, and goods.

Each input maps to a widely-cited emission factor — roughly 0.19 kg CO₂e per car-kilometre, grid intensity that changes with your region (India's grid is ~0.71 kg/kWh; a solar tariff is near zero), diet bands from lifecycle studies, and consumption bands for everything you buy. I kept the factors in one config object at the top of the script so they're auditable and easy to refine:

```js
var KM = { none:0, two:0.090, petrol:0.192, diesel:0.171, ev:0.053 };
var DIET = { heavy:3.3, medium:2.5, low:1.9, veg:1.7, vegan:1.5 };
```

Everything recomputes live on every input change. Move the "km per week" slider and the headline number, the donut, the gauge and the action plan all update in the same frame. That immediate feedback is the "understand" part — you *see* which lever is heavy.

## Turning insight into a plan you can act on

This is the piece I'm proudest of. Instead of a static list of green tips, the app **generates the action plan from your actual inputs.** Drive a petrol car a lot? It suggests shifting 30% of trips and quantifies the saving. Fly long-haul? "Take one fewer long-haul return flight — −2.1 t." Eat meat daily? "Go meat-free three days a week."

Then the trick that makes it stick: every action is a **checkbox that simulates the future.** Tick the ones you'll actually try and a second number — your *projected* footprint — drops in real time, with the percentage cut spelled out. You're not being lectured; you're watching your own choices move the needle. That reframes the whole thing from "here's how much you've failed" to "here's how light you could be."

## Where the AI helped, and where I had to steer

The agent was genuinely fast at the scaffolding: semantic structure, the responsive two-column layout, the segmented controls, the SVG donut maths (stroke-dasharray on a circle with circumference normalised to 100 — a fiddly bit I'd have fumbled by hand). 

Where I had to take the wheel: **the numbers and the framing.** Left alone, AI reaches for the safe, generic "eco-dashboard" look and round-number factors. I pushed it off the default cream-and-terracotta template toward an "instrument" aesthetic — a deep spruce results panel, a live atmosphere gauge, a grotesque display typeface — and replaced placeholder factors with defensible ones, with an honest methodology note that this is an *awareness estimate, not a certified audit*. Saying that out loud builds more trust than fake precision.

## What I'd build next

- **Tracking over time** — the brief says *track*, and right now it's a snapshot. A tiny local-storage history with a trend line is the obvious next step.
- **Regional factor packs** so the grid and diet numbers reflect where you actually live.
- **Shareable result cards** so reducing your footprint becomes a little bit social.

## The takeaway

The interesting shift in this kind of AI-native build isn't "the AI writes the code." It's that the bottleneck moves to **judgement** — what to measure, what to leave out, how to make a heavy topic feel actionable instead of accusatory. The agent handled the *how*; the job that was left for me was the *what* and the *why*. That's a better division of labour than I expected.

One file, no backend, live in a minute — and hopefully one or two people who close the tab knowing exactly which lever to pull first.

---

*Built for PromptWars: Virtual — Challenge 3 (Carbon Footprint Awareness Platform).*
