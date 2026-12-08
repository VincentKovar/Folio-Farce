# Folio & Farce

**A comedy outlining and writing-prompt studio for writers.**

Created by **[Vincent Kovar](https://github.com/VincentKovar)**

> [!NOTE]
> **An outliner, not a ghostwriter:** Folio & Farce is strictly an **outlining and writing-prompt tool**. It **does not do the writing for you**, nor is it intended to. It hands you comedic friction—flawed characters, conflicting goals, beat structures, and blank Markdown drafting scaffolds—so *you* can write the scenes, jokes, and dialogue in your own voice.

<img width="800" alt="Writer's wooden desk with brass plot wheel, beat index cards, fountain pen, and script pages" src="src/assets/images/writers_desk_banner_1796688508153.jpg" />

Folio & Farce builds a structured comedy outline from a few choices: how many characters, which storytelling medium, and which comedic subgenre. Lock the cards you love, edit any detail inline, reroll the ones you don't, and copy or download the result as a ready-to-write Markdown template.

## Where it comes from

In the pulp era, writers kept plot machines on their desks. Lester Dent's famous master fiction formula, Erle Stanley Gardner's plot wheel, and William Wallace Cook's *Plotto* all treated story structure as a set of parts you could shuffle, swap, and rebuild. Folio & Farce borrows that tactile index-card workflow and points it at comedy. Instead of murders and mysteries, the parts are character flaws, secret agendas, farcical collisions, and running gags.

<img width="600" alt="Screenshot Folio and Farce Plot Generator" src="https://github.com/user-attachments/assets/3b4080d8-80ac-437f-9c2f-5e9247e6435f" />

## What it does

- **Generates a complete comedy outline:** working title, logline, primary setting, comedic engine, cast roster, medium-specific beat sheet, and running gags.
- **Tailors the structure to your medium:** Novel / Book, Feature Screenplay, Stage Play, Fiction Podcast, TV Sitcom Pilot, or Short Sketch. Each includes its own beat breakdown and format cues (chapter word counts, screenplay sluglines and page ranges, stage doors/props, audio foley cues, or sketch heightening beats).
- **Blends comedic subgenres:** pick a primary and an optional secondary twist from Satire, Slapstick & Physical Farce, Screwball, Dark Comedy, Mockumentary, Absurdist, Fish-Out-of-Water, Comedy of Manners, Parody, and Buddy / Road Chaos.
- **Scales the cast:** 1 to 6 characters, each with an archetype, a comedic flaw, and a conflicting secret goal.
- **Takes a premise seed:** enter your own constraint or pull a random seed to spark the premise.
- **Locks, edits, and rerolls cards:** lock the title, setting, any character, any beat, or any running gag, edit cards directly inline, and reroll either a single card or all unlocked cards at once.
- **Exports ready-to-write Markdown:** edit the generated Markdown live, toggle between raw source and formatted preview, **Copy to Clipboard**, or download a `.md` outline complete with blank writer prompts and a medium-specific opening scaffold.
- **Saves a local library:** bookmark favorite outlines in your browser to reload, copy, or remix later.

<img width="640" alt="Tactile cream story index cards beside a mechanical typewriter and fountain pen" src="src/assets/images/comedy_index_cards_1796688507635.jpg" />

<details>
<summary>Sample exported Markdown outline (Feature Screenplay)</summary>

```markdown
# The Mandatory Waiver

**Medium:** Feature Screenplay | **Subgenre:** Satire × Slapstick & Physical Farce | **Cast Size:** 3 Characters

> **Logline:** Barnaby Pimblett, an overconfident middle manager, collides with Margo Vance (neurotic perfectionist) inside a glass-walled wellness startup headquarters during a mandatory "radical transparency" retreat—turning a small vanity crisis into a full-blown satire + slapstick catastrophe.

## Setting & Comedic Engine

- **Primary Setting:** A glass-walled wellness startup headquarters during a mandatory "radical transparency" retreat
- **Comedic Engine:** Exaggerates institutional hypocrisy, bureaucracy, tech/corporate jargon, or social prestige until it collapses under its own logic. Blended with Slapstick & Physical Farce: Kinetic, breathless, precision-timed physical escalation.
- **Format Guidance:** Visual storytelling with Cold Open, Act breaks, slugline cues, and set-piece payoffs.

## Cast & Character Flaws

### 1. Barnaby Pimblett — *Overconfident Middle Manager*
- **Comedic Flaw:** Cannot admit not knowing what common acronyms mean
- **Secret Goal / Stakes:** Needs to retrieve an incriminating receipt before midnight
- **Voice & Mannerisms:** _[Add signature catchphrases, rhythm, or physical tics]_

...

## Cold Open & Slugline Starter

*Writer Prompt:* Open mid-action on a visual irony before cutting to the main title card.

INT. GLASS-WALLED WELLNESS STARTUP HEADQUARTERS - DAY

[Opening action introducing Barnaby Pimblett...]

                    BARNABY PIMBLETT
          [Opening line establishing the comedic delusion]
```

</details>

## Two ways to generate

| Mode | What it is | Needs an API key? |
|---|---|---|
| **Writer's Room AI** | Uses the Gemini API to generate a fresh, premise-aware outline that respects your locked cards | Yes |
| **Fiction Factory Deck** | Assembles an outline from built-in decks of names, archetypes, flaws, goals, settings, and gags | No |

The Deck mode works fully offline, so you can outline and export without any API setup.

## Getting started

### Prerequisites & package manager

Requires **[Node.js](https://nodejs.org/) 22+** (or **[Bun](https://bun.sh/)**). The repo includes a `bun.lock` file because it was started with Bun, and all scripts work with standard npm as well.

| Task | npm | Bun |
|---|---|---|
| Install dependencies | `npm install` | `bun install` |
| Start dev server | `npm run dev` | `bun run dev` |
| Build for production | `npm run build` | `bun run build` |
| Start production server | `npm start` | `bun start` |

Use one package manager consistently so lockfiles don't conflict.

```bash
# 1. Install dependencies
npm install

# 2. (Optional) Add your Gemini key for Writer's Room AI
cp .env.example .env
# then edit .env and set GEMINI_API_KEY (and optionally PORT, defaults to 3000)

# 3. Start the app
npm run dev
```

Then open <http://localhost:3000>.

If you skip the API key, switch the studio toggle to **Fiction Factory Deck** and everything works offline.

### Other scripts

| Command | Purpose |
|---|---|
| `npm run build` | Build the front end into `dist/` with Vite |
| `npm start` | Run the production Express server (`node server.ts`, requires `npm run build` first and Node.js 22+) |
| `npm run lint` | Type-check the codebase with TypeScript |
| `npm run clean` | Remove build output |

## Project structure

```text
server.ts                      Express server and Gemini API routes
src/
  App.tsx                      App state, generation, and locking logic
  components/                  Config studio, story deck, library, Markdown panel
  lib/comedyCatalog.ts         Mediums, beat templates, and subgenre definitions
  lib/fictionFactoryDeck.ts    Offline card-deck generator
  lib/markdownExporter.ts      Medium-aware Markdown outline export
  types/plot.ts                Shared TypeScript types
```

## Built with

React, TypeScript, Vite, Tailwind CSS, Express, and the Google Gemini API.

## Notes

- Saved outlines live in your browser's `localStorage`, so they stay on your device and are cleared if you clear site data.
- Your `GEMINI_API_KEY` stays on the Express server and is never sent to the browser.

## Credits

- **Creator:** [Vincent Kovar](https://github.com/VincentKovar)
- **Inspiration:** The plot machines of Lester Dent, Erle Stanley Gardner, and William Wallace Cook (*Plotto*), reworked for comedy outlining.

## License

[MIT](LICENSE)
