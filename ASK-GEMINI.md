<!-- بسم اللّه الرحمن الرحیم -->

# Ask

Redesign this one page. Keep its behavior. The starting markup is the live page, with shared widgets replaced by small stand-ins that keep the same inputs and outputs.

## Keep

- Right-to-left layout. Persian copy stays Persian.
- Dark and light both work. The accent is the only brand color, through `--accent-color` and `color-mix()` from it. Do not hardcode a brand blue or purple.
- Text sizes only through `--c-font-size-1` … `--c-font-size-5`.
- Fonts stay self-hosted (the files already in this project). No CDN, no Google Fonts, no Tailwind CDN.
- Icons are Font Awesome Free class names already in the markup (`fa-solid` / `fa-regular`). No emoji as the main icon. No second icon pack.
- Do not add an npm package unless you say so in `GEMINI-CHANGES.md` and explain why the page cannot do without it.
- Every card, row, heading, chip, and empty state keeps a right-click menu, and a tooltip that appears after the pointer rests about two seconds. Dialog actions stay above the body. The help circle stays at the physical top-left.
- Errors stay in the error panel: what failed, why, and what to do next. Do not replace that with a one-line banner.

## Stand-ins

Restyle a stand-in this page mounts. Do not invent a second contract. The subject and organization trees keep search and the categorize-by-type switch. The top bar (`data-demo-harness`) switches demo state. Leave it working. It is not part of the page you are redesigning.

## Write this file

Create `GEMINI-CHANGES.md` at the project root. Describe:

- what changed visually
- what behavior changed
- any new state
- anything you removed
- any data or call you wish existed — as a suggestion, not a demand

Do not rename the calls in `API.md`. Do not add a real network.
