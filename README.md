# PatchPlan

**A free, browser-based planner for DAWless setups, live cases and studio wiring.**

👉 **Open the app:** https://romaerklangteppich.github.io/PatchPlan-For-Synth-Setups/

---

## What it is

If you play live without a computer (DAWless), or you are building a studio desk, you know the routine: which synth fits where in the case, how many jacks the mixer still has free, which MIDI cable goes where, whether you need a TRS adapter or a Y-cable, and how long each cable has to be. Most people do this on paper or in their head, then find out at the gig that one cable is missing.

PatchPlan puts all of that on one screen. You pick your devices, place them to scale in a case, on a desk or in a rack, draw the connections between them, and get a cable list you can shop from and a wiring plan you can print and keep in the case.

## What it makes easier

- **Planning a case before you buy it.** See whether your devices fit, on one level or on several layers, with real dimensions in millimetres.
- **Knowing exactly which cables you need.** Every connection gets a cable type (6.35 mm TS/TRS, 3.5 mm, MIDI DIN, MIDI TRS, Y-cable, CV, USB, network) and an estimated length.
- **Avoiding mistakes in the signal chain.** PatchPlan finds free jacks, chains MIDI through Thru ports, and tells you when a mixer has run out of inputs.
- **Setting up quickly at a gig or after moving.** Print the wiring plan or the cable list and plug everything in by number.

## Main features

### 1 · Devices
- Built-in library of about 180 current synths, drum machines, grooveboxes, MIDI controllers and utilities from makers such as Elektron, Roland, Korg, Arturia, Novation, Sequential, Moog, 1010music, Erica Synths and more.
- Each library entry comes with dimensions and connectors (audio, MIDI, CV/Gate, USB with connector type, network).
- Add devices by search, by pasting a list ("Maker Model", one per line), or by entering them manually.
- Edit any device: dimensions, rack units, connectors (reorder by drag and drop), and an optional product image with automatic background removal.

### 2 · Layout
- Place devices to scale in a **case**, on a **desk**, on a **shelf** or in a **rack**.
- Several locations per project (for example a live case plus a desk at home), each with its own layers (such as "under the false floor" and "top").
- Overlap check, used-area display and the height of the tallest device.
- Jacks and cables can be shown right on the layout.

### 3 · Wiring
- A freeform wiring canvas: drag from an output to an input to create a cable.
- Cables are coloured by type and can be moved by their handles; "Auto arrange" tidies up the graph.
- Cable list with numbering, type and estimated length; links between locations are shown as dashed lines.

### Signal path → Suggestion
- Describe what should go where ("KeyStep > Digitakt > Mixer") and PatchPlan suggests the cables: it picks free jacks, handles stereo pairs and Y-cables, chains MIDI via Thru, and lists what is missing.
- Accept the suggestion and fine-tune it in Wiring.

### Library
- Browse, search and filter the full device library.
- Add your own devices or adjust existing ones; your changes override the built-in entry for you.
- Export and import your own devices as a JSON file to back them up or move them to another browser.

### Export
- Save the project as a `.json` file and open it again later.
- Printable wiring plan (HTML), cable list (CSV for Excel or Numbers), layout and wiring images (PNG) and the wiring as SVG.

## Your data stays with you

PatchPlan runs entirely in your browser. There is no account and no server-side database: projects and your own library entries are stored in your browser's local storage, and nothing is uploaded. To move a project to another computer, save it as a file and open it there.

## Quick start

1. Open the app. An example live case is loaded so you can look around.
2. Click **New project**, give it a name, and choose a DAWless case (with its inner dimensions) or a studio (desk, shelf and rack). You can paste your device list right there.
3. Add or adjust devices in **Devices**.
4. Arrange them in **Layout**.
5. Connect them in **Wiring** or let **Signal path → Suggestion** do it.
6. Export the cable list and the wiring plan.

## Notes

- Dimensions and connectors in the built-in library were collected from manufacturer and retailer specs but are not guaranteed. Entries that are uncertain carry a note. Please check the manufacturer's page before buying a case.
- Product names and trademarks belong to their respective owners. No manufacturer product photos are included.

## Self-hosting

PatchPlan is a single HTML file with no build step and no dependencies. To run your own copy, download `index.html` (and optionally `master.json`, a library file in PatchPlan's export format) and serve them from any static web host, or simply open `index.html` in a browser.

---

PatchPlan by Klangteppich
