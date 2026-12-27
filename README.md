<p align="center">
  <img src="docs/media/icon.png" width="110" alt="Agentville icon">
</p>

<h1 align="center">Agentville</h1>

<p align="center">
  <b>Watch Claude Code work inside a 3D city built from your code.</b><br>
  <sub>A VS Code extension · Works with Claude Code</sub>
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=fguerreir0.agentville"><img src="https://img.shields.io/badge/VS%20Code%20Marketplace-install-3df2ff" alt="Get it on the VS Code Marketplace"></a>
  <a href="https://open-vsx.org/extension/fguerreir0/agentville"><img src="https://img.shields.io/open-vsx/v/fguerreir0/agentville?label=Open%20VSX&color=3df2ff" alt="Open VSX version"></a>
  <a href="https://open-vsx.org/extension/fguerreir0/agentville"><img src="https://img.shields.io/open-vsx/dt/fguerreir0/agentville?label=installs&color=ff8a4c" alt="Installs"></a>
  <img src="https://img.shields.io/badge/price-free%20%C2%B7%20Pro%20%E2%82%AC0%2C99%20once-46ff9a" alt="Free, with Pro for €0,99 once">
</p>

<p align="center">
  <a href="https://fguerreir0.github.io/agentville/"><b>Website</b></a> ·
  <a href="#install"><b>Install</b></a> ·
  <a href="#themes"><b>Themes</b></a> ·
  <a href="#help"><b>Help</b></a>
</p>

![Claude and its subagents walking the streets of a city built from a real repo](docs/media/demo.gif)

Your folders become districts and your files become buildings. While Claude Code works, you
see it walk to each file it reads, light up each file it edits, and run commands at the bank.
Subagents get their own colored orbs. When Claude needs your permission, it turns amber with
a **!**, so you never miss it.

---

<h2 align="center">🎆 Ring in the new year: the New Year theme</h2>

<p align="center">
  <img src="docs/media/newyear.gif" alt="The New Year theme: a ball on a tall mast in the middle of the city, next year shining under it, fireworks bursting over buildings outlined in gold" width="760">
</p>

<p align="center">
  A gold-and-silver night over your code. A <b>ball on a tall mast</b> rises from a plaza in the
  middle of the city, with next year shining under it, and fireworks burst over the roofs. In the
  last minute of the year the ball comes down, and at midnight the whole city lights up.<br><br>
  And in <b>every theme</b>, on December 31 and January 1, rockets go up over your city.<br><br>
  <b>⚙ → Theme → New Year</b>
</p>

---

## Install

1. **Install Agentville from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=fguerreir0.agentville).**
   In VS Code, open the Extensions view (`Ctrl+Shift+X`, or `Cmd+Shift+X` on a Mac), search
   **Agentville** and click **Install**.

   It's also on [Open VSX](https://open-vsx.org/extension/fguerreir0/agentville) as a `.vsix`: download it, then in the Extensions view click
   **⋯** → **Install from VSIX…** and pick the file.

   > **Don't double-click the `.vsix`.** On Windows with Visual Studio installed, that opens
   > Visual Studio's installer, which fails with *"One or more extensions are for Visual
   > Studio Code"*. Install it from inside VS Code as above.
2. Click **Install** when it offers to set up its Claude Code plugin.
3. Start Claude Code in the folder you have open. That's it.

You need [Claude Code](https://code.claude.com) and VS Code 1.99 or later. Once installed,
Agentville keeps itself up to date.

## What you see

| When Claude… | In the city |
|---|---|
| reads a file | walks to that building, which glows cyan |
| edits a file | sparks on the roof; the building stays amber |
| searches | a violet ring sweeps the folder |
| runs a command | walks to the bank; the command scrolls on its ticker |
| uses the web | walks to the radar dish, which fires |
| starts a subagent | a smaller orb in its own color appears |
| needs your permission | turns amber with a bouncing **!** |
| a file has errors (the Problems panel) | its building throbs red until they're fixed |

<table>
  <tr>
    <td width="50%"><img src="docs/media/streets.png" alt="Two subagents walking the streets between buildings"><br><sub>Subagents walking the streets</sub></td>
    <td width="50%"><img src="docs/media/waiting.png" alt="Claude waiting for permission"><br><sub>Waiting for your permission</sub></td>
  </tr>
</table>

## Themes

Four looks, one click away in the **⚙** menu.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/media/landmarks.png" alt="The city in the Midnight theme: deep blue, cyan outlines"><br><b>Midnight</b><br><sub>Deep blue night, cyan outlines</sub></td>
    <td width="50%" align="center"><img src="docs/media/theme-miami.png" alt="The city in the Miami theme: purple sky, turquoise buildings and a striped sun"><br><b>Miami</b> · Pro<br><sub>A neon coast: the sun sinks at dusk, a moon rises at night</sub></td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/media/theme-christmas.jpg" alt="The city in the Christmas theme: a giant tree in the middle, snow and fairy lights"><br><b>Christmas</b> · Pro<br><sub>A giant tree, fairy lights and snow</sub></td>
    <td width="50%" align="center"><img src="docs/media/theme-newyear.jpg" alt="The city in the New Year theme: a ball on a mast in the middle, next year in gold, fireworks"><br><b>New Year</b> · Pro<br><sub>A ball drop, next year in gold, fireworks</sub></td>
  </tr>
</table>

### Your own agents

Defined your own Claude Code agents, in `~/.claude/agents` or your project's `.claude/agents`?
Each one walks the city as itself: in the color its file sets, with its model on its label
(`hopper · opus`), and a bigger orb for Opus, a smaller one for Haiku. The panel lists your agents
and how often each one worked this session. Add or change one and the city knows at once.

### A city that lives

Even when Claude is quiet, the city goes on. Each part has its own switch in the **⚙** menu,
under **City life**:

- **Construction:** a new file's building rises from the ground, a deleted one comes down,
  and buildings grow or shrink as their files do.
- **Git** (Pro): a soft light floats over every file with uncommitted changes, a commit sets off
  fireworks over HQ, and the branch name stands on HQ's plaza.
- **Trails** (Pro): the streets agents walk most glow, like worn paths, and the districts where they
  spend their time warm up.
- **Traffic:** little lights travel the streets.
- **Lights:** a building stays lit for a couple of minutes after it's read or edited.
- **Day & night** (Pro): the sky follows the time of day.

## Choose your view

<table>
  <tr>
    <td width="68%" valign="top"><img src="docs/media/subagents.png" alt="The big view: the city in an editor tab with the chat beside it"></td>
    <td width="32%" valign="top"><img src="docs/media/sidebar.png" alt="The small view: the city as a minimap in the Explorer side bar"></td>
  </tr>
  <tr>
    <td valign="top"><b>Big: an editor tab, with the chat.</b> The city fills a tab beside your code, and you can talk to Claude right there.</td>
    <td valign="top"><b>Small: in the Explorer.</b> A minimap under your folders, for when you run Claude Code in a terminal.</td>
  </tr>
</table>

Agentville starts in the Explorer. Switch any time with the **⚙** button in the city (it
remembers your choice), or **Agentville: Switch View** from the Command Palette. Either way,
the city follows Claude Code wherever it runs.

### Chat with Claude, right beside the city (Pro)

In the big view, Agentville has its own chat panel: pick the model and mode, approve edits
with a diff, and see time, tokens and cost for every run. Click any building to open the file
or ask Claude about it.

The chat runs Claude Code on **your own Anthropic API key**, which you create in the
[Claude Console](https://platform.claude.com/settings/keys); Anthropic bills its usage to
you, separately from any Claude plan. The key stays in your system keychain. The city doesn't
need a key: it follows Claude Code wherever you run it.

**Why an API key and not my Claude plan?** The chat is built on Anthropic's Claude Agent SDK,
and [Anthropic's terms](https://code.claude.com/docs/en/legal-and-compliance) don't allow
third-party products built on it to run on Free, Pro or Max plan logins: they have to use API
keys. Your plan keeps working in Claude Code itself, in the terminal or the Claude Code panel,
and Agentville's city shows those sessions just the same.

<img src="docs/media/permission.png" alt="A permission card with a diff">

### Controls

| | |
|---|---|
| **Drag** · **scroll** · **right-drag** | orbit · zoom · pan |
| **Click an agent** | follow it |
| **Double-click an agent** | (Pro) ride along in the close-up, just behind it between the buildings (drag, scroll or Esc to leave) |
| **Busiest** | (Pro) keep the camera on whichever agent is doing the most, in the close-up too |
| **Camera icon** | share your city: save a picture of it, signed, to post anywhere |
| **Frame icon** | reset the view |

## Privacy

Your code never leaves your machine. The plugin only talks to VS Code on your own computer,
and only sends file paths and tool names, never file contents or Claude's output. It never
slows Claude down. The plugin is open source: [`plugin/`](plugin/).

## Does it increase my Claude usage?

The city, no: it only listens to events Claude Code already sends and never calls the model.
The chat runs on your own API key, billed by Anthropic per use, with nothing added to your
prompts. It helps you keep that in check: the cost of every run, a budget per conversation,
and Haiku for quick questions.

## Pricing

**Free, for good:** the city (up to 2,000 buildings) in the Midnight theme, its agents and
subagents, following them, construction, traffic and lights, and **Share your city**.

**Pro, €0,99 once:** the Miami and Christmas themes (and every theme to come), the close-up,
the chat, **Busiest**, Git markers and fireworks, trails, day and night, cities of up to
20,000 buildings, and pictures without the signature. Every Pro extra is yours to try for a
week of use. No subscription.

## Help

**Nothing shows up?** Run **Agentville: Show Log** from the Command Palette: it tells you what
it received and why anything was ignored. Most often the fix is one of these:

- Start Claude Code from the same folder VS Code has open.
- Run **Agentville: Install Claude Code Plugin**, then start a new Claude session.

**Want the latest version now?** **Check for updates** at the bottom of the **⚙** menu, or
**Agentville: Check for Updates** from the Command Palette.

Still stuck, or have an idea? [Open an issue](https://github.com/FGuerreir0/agentville/issues/new/choose).
More about Agentville on the [website](https://fguerreir0.github.io/agentville/).

## Support

Questions about your license or a purchase: **alcoda.support@gmail.com**. Bugs and ideas:
[open an issue](https://github.com/FGuerreir0/agentville/issues/new/choose).

---

<sub>Agentville is an independent project, not affiliated with or endorsed by Anthropic.
Claude and Claude Code are trademarks of Anthropic.</sub>
