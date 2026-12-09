# Kosika Designs

You ask a question and get back a drawing that explains it. The explanation
is written into the drawing, one step at a time. Hover over a step and the
part it talks about lights up. Kosika checks the drawing's mathematics and
corrects it, and it shows real photos only where they help.

Kosika Designs runs on free and open models only, through Groq and
OpenRouter. Its photos are freely licensed, and each one is credited on the
page.


![A sunflower's seed head, traced and counted](shots/sunflower-fibonacci.jpg)

## Gallery

Kosi, the assistant, is a living white-line cell drawn by
[kosi/kosi-cell.js](kosi/kosi-cell.js): 162 cells on a geodesic body, a
nucleus inside, amber where a cell fires. It changes body with what it is
talking about.

<p><img src="shots/gallery/kosi-shapes.gif" width="300" alt="Kosi changing shape: sphere, amoeba, spiked, torus, cube, twist, seed"></p>

<table>
<tr>
<td><img src="shots/gallery/k-torus.webp" width="190" alt="Kosi as a torus"></td>
<td><img src="shots/gallery/k-cube.webp" width="190" alt="Kosi as a cube"></td>
<td><img src="shots/gallery/k-amoeba.webp" width="190" alt="Kosi as an amoeba"></td>
<td><img src="shots/gallery/k-virus.webp" width="190" alt="Kosi spiked"></td>
</tr>
<tr><td>Maths</td><td>Code</td><td>Life</td><td>An idea, or a bug</td></tr>
</table>

The same white-line look draws mathematics in 3D (the `plot` kind):

<table>
<tr>
<td><img src="shots/gallery/s-gyroid.gif" width="280" alt="A gyroid turning"></td>
<td><img src="shots/gallery/a-light-bending.gif" width="280" alt="Light bending round a mass"></td>
</tr>
<tr><td>A gyroid, found by marching tetrahedra</td><td>Light bending round a mass</td></tr>
</table>

**Spin Kosi yourself, and see every drawing moving, in the
[Kosika Gallery](https://blackhole8080-darkmatter.github.io/kosika-site/gallery/).**

## Pages

Live pages, copied on 9 December 2026 from the project's Claude artifacts.
Each has a note in its corner saying what Kosika made and what is plain page
code.

- [`pages/examples/`](pages/examples/) — three designs turned into working
  apps by `ui_make_app` (a study phone app, a three-page festival site, an
  agent window), plus one design changed twice by words. Every screen was
  drawn by Kosika Designs; the samples behind them are in `ui/samples/`.
- [`pages/new-designs/`](pages/new-designs/) — eleven maths pieces, each from
  one plain ask: implicit and minimal surfaces, a knot, a turned vase, a
  complex function. Kosika maths works out the shape; Designs draws it.

## Try it

Kosika Designs needs the Kosika language next to it, in one folder:

```text
git clone https://github.com/blackhole8080-darkmatter/kosika
git clone https://github.com/blackhole8080-darkmatter/kosika-designs
cd kosika && python -m pip install . && cd ../kosika-designs
python -m pip install numpy pillow scipy      # for the photo finder
.\design.ps1 "how does an LLM work"           # writes design.html
```

The drawing code itself lives in Kosika's standard library
(`kosika/std/designs*.kos`). This repo holds the agents that use it, the
photo finder, the hand-made art, the benchmark and the pictures you see here.
A free Groq key (`GROQ_API_KEY`) is all it needs to talk to a model.

## What it draws

### A cycle, with icons inside its boxes

![The water cycle](shots/water-cycle.png)

Each box gets an emoji that moves the way its thing does. The sun turns, a
cloud drifts and rain drips. When a step is marked, its icon moves faster.

![The water cycle's icons moving](shots/water-cycle-icons.gif)

### A mind map

![A mind map of renewable energy](shots/renewable-energy-mind-map.png)

### A sequence, an orbit and containers

![What happens when you type a URL](shots/sequence-url.png)

A **sequence** puts the actors along the top, each with a dashed lifeline.
Their messages run between the lifelines in time order, one numbered row
each, so a request and its reply read from top to bottom.

![The solar system in order](shots/orbit-solar-system.png)

An **orbit** puts one thing at the centre and the rest on rings, in order
outward from it. Each card is placed round its ring by the golden angle,
so no two land on the same side.

![The architecture of a Kubernetes cluster](shots/containers-kubernetes.png)

**Containers** are boxes holding cards, with links between any two cards.
They suit a system's architecture, a cluster or a cell's organelles.

Kosika also picks these kinds from the question itself. "When I type",
"handshake" or "sequence diagram" gives a sequence. "Solar system",
"planets" or "electron shell" gives an orbit. "Architecture", "cluster" or
"organelles" gives containers.

### A comparison, as a table

![TCP, UDP and QUIC compared](shots/comparison-table.png)

Any question that sets things against each other is drawn as a table,
whatever the planner first chose. That covers "compare", "vs", "difference
between" and "should I learn Rust or Go". Each row is named on the left and
sized to fit its longest cell. When the question asks which to choose, the
last step gives a recommendation and the reason for it.

### Any screen: a website, a phone app, an agent window

Ask for a screen and Kosika designs it. A model writes only what the screen
says and which blocks it is made of (a nav, a hero, cards, a list, a chat,
a tab bar). Kosika checks that description and draws every block itself, in
one design system: one type scale, one spacing scale, one accent with a
partner colour, and its own line icons. So a small or offline model designs
as well as a big one, and every design looks finished.

Designs are vivid by default. They use gradients in the two colours, glass
with a glowing edge, and light that drifts behind the opening. Parts rise in
as you scroll, numbers count up, and charts (line, area, bar, ring) draw
themselves. All motion stops when your device asks for reduced motion. Say
"minimal" in the ask to get the calm, still version.

The model also chooses the look: its own colours, which Kosika keeps
readable, the shape of things, the type, and the moving art behind the
design (orbits, blobs, waves, constellation, prism, rings, grid, aurora).
The art is drawn fresh from the words of the ask, so no two designs are
alike. An art block lets it compose its own moving shapes too.

![A kite festival website with its own colours, type and moving shapes](shots/ui/kite-festival.jpg)

![An AI interface for thinking out loud](shots/ui/ai-interface.jpg)

```text
.\ui.ps1 "a landing page for a quiet coffee shop"
```

![A landing page for Kosika](shots/ui/kosika-site.jpg)

![Three phone screens for a study companion](shots/ui/study-phone.jpg)

![An agent window for a research agent, in dark](shots/ui/research-agent.jpg)

![A summary card artifact](shots/ui/week-artifact.jpg)

Four targets: **web** (in a browser window, responsive), **phone** (one to
three screens side by side), **agent** (sidebar, conversation and a live
panel) and **artifact** (one card). The words of the ask choose the target,
the theme (light unless you say dark) and the accent (ten, each checked for
WCAG contrast in light and dark). Kosika drops blocks that do not belong,
shortens text too long for its place, matches unknown icons to its own, and
lists what it fixed under the design. With no model at all it still lays out
a sensible screen from your words.

The screens above are drawn from the descriptions in `ui/samples/`, with no
model: `python ui/render.py ui/samples/*.json` writes them to `ui/out/`.
Other programs can reuse the parts: `ui_icon(name)`, `ui_tokens_css()` and
the `ui_render` workflow in `kosika/std/designs_ui.kos`.

#### Designs that run

A design can also be the real window of a program. `ui_app` takes a design
and binds its parts to workflows. The place you type sends to one workflow,
and the plan, the numbers and the lists fill in from the answers.
`kosika-native serve PROGRAM.kos --page PAGE.html` shows the window and
runs those workflows. Designs Studio (`ui/apps/studio.kos`) is built this
way. Its window was drawn by Designs, and whatever you ask it is drawn by
Designs too, inside the chat:

```text
.\ui\apps\studio.ps1
```

![Designs Studio, live](shots/ui/studio-live.jpg)

On a narrow screen the sidebar and panel fold away, so the same window
works on a phone.

#### Designs that become apps

Any design can become an app of its own, with no server behind it.
`design_app` takes one sentence; `ui_make_app` takes a design you already
have. Kosika adds what makes every part work: the tab bar switches screens,
lists and cards take new items and remember what is done or removed, forms
check what you type and keep it, search and the chips filter, the chat keeps
its messages, steps move on and bars are set with a tap, and a plan can be
chosen. It is all kept on the device, so the app works offline.

It comes as four files: `index.html`, `manifest.webmanifest`, `sw.js` and
`icon.svg`. Serve the folder, or put it on GitHub Pages, and open it. On an
iPhone, tap Share, then Add to Home Screen, and it opens full screen like
any other app, even with no connection.

`ui/apps/make_app.kos` does it in one step. It asks you before it writes
the files:

```text
kosika run ui/apps/make_app.kos --workflow make_app --input app.json --allow-folder apps --approve --model openai/gpt-oss-120b --model-url https://api.groq.com/openai/v1 --model-protocol openai
```

where `app.json` holds `{"m": {"text": "a phone app to plan my revision week", "target": ""}}`.

![A study app: adding to a list, marking it done, the tutor screen](shots/ui/app-study.jpg)

![The kite festival site as an app](shots/ui/app-kite.jpg)

![An agent window as an app](shots/ui/app-agent.jpg)

#### Prototypes you can tap through

A design can have several screens: up to five phone screens, three web
pages, two agent windows or cards. They link like a prototype. A button, a
card title, a row title or a nav link that ends with ` > ` and a screen's
name opens that screen, so `Start the quiz > Tutor` shows a button that
says "Start the quiz" and opens Tutor. A label that is a screen's name
links there too, and tab bars open the screens of the same names. In the
app the new screen slides in, and Back (or the design's own back icon, or
the phone's swipe back) returns. `ui/samples/study-prototype.json` and
`ui/samples/kite-festival-prototype.json` are examples.

![A study app and a festival site, tapped through screen by screen](shots/ui/prototype.jpg)

### A flow, and when Kosika shows no photo

![Photosynthesis](shots/photosynthesis.png)

Kosika decides when a photo helps. It shows at most four. Some parts never
get a photo:

- graphs, comparisons, timelines and figures of mathematics
- chemicals, gases, energy and particles, which no camera can show
- any part where the matching Wikipedia article's own picture is a drawing
  or is missing

For example, oxygen and glucose get an icon here and no photo.

### A graph, with its mathematics worked and checked

![Dijkstra's shortest path, checked](shots/dijkstra-checked.png)

Kosika works the shortest path itself, one line at a time. It also checks
the handshake lemma and Euler's theorem, and shows the distance table and
the adjacency matrix. If the model's explanation gets a number wrong,
Kosika writes the correction next to it.

### Mathematics written as a paper

![Expanding (x+2)^3, every line checked](shots/paper-expand.png)

The model writes the working. Kosika checks every line against its own
result (`std/math.kos`) and corrects any line that is wrong. The page can
be exported as LaTeX.

### When the answer is words

Some questions are better answered in words than with a drawing. Kosika
answers these in words: something to write (a poem, an email), a greeting,
or a short fact such as the capital of a country.

### A real photo, measured

![Why a sunflower counts in Fibonacci numbers](shots/sunflower-fibonacci.jpg)

Kosika traces the sunflower's spirals on a real photo and counts them. A
count is called Fibonacci only when it is close to Fibonacci numbers.

### Palettes

![Three drawings in six palettes](shots/palettes.jpg)

There are eight palettes. Dark Matter is the default, and Clear is safe for
colour-blind readers (Okabe–Ito). Kosika checks every palette's contrast
against WCAG before using it (`std/designs_palette.kos`).

## The files

Kosika Designs is part of Kosika's standard library, so any program can use
it: `import "std/designs.kos"` and call `design`. Kosika then draws a
diagram, an animated illustration, moving art, or one canvas of all three.

| File | What it does |
| --- | --- |
| `kosika/std/designs.kos` | The front door: chooses how to draw, and answers every place in one shape |
| `kosika/std/designs_main.kos` | Reads the question, plans the diagram and describes it |
| `kosika/std/designs_draw.kos` | Lays out and draws every kind of diagram, checks it, and writes the page |
| `kosika/std/designs_art.kos` | Animated illustrations, with their geometry and motion worked by Kosika |
| `kosika/std/designs_generative.kos` | Moving generative art |
| `kosika/std/designs_palette.kos` | Holds the palettes and checks their contrast |
| `kosika/std/designs_paper.kos` | Writes mathematics as a paper and checks each line |
| `kosika/std/designs_ui.kos` | Designs websites, phone screens, agent windows and artifacts in one design system |
| `explain.kos` (here) | An agent that answers in words and draws a canvas beside them |
| `sunflower.kos`, `studio.kos` (here) | Traces and measures a real sunflower photo |
| `ui.ps1`, `ui/` (here) | Designs a screen from one sentence; sample descriptions, their renderer, and Designs Studio (`ui/apps/`), a window that runs |
| `eyes.py` (here) | Finds freely licensed photos on Wikipedia and Wikimedia Commons |
| `art/` (here) | Hand-made illustrations and their README |

Kosika AI Chat (in the [kosika-app](https://github.com/blackhole8080-darkmatter/kosika-app) repo) shows these drawings as its answers.

Photos in the screenshots are from Wikimedia Commons, under the licences
credited on each page.
