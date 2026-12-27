# Changelog

## 1.2.0 (2026-12-27)

- Agentville is on the **VS Code Marketplace**: search for it in the Extensions view.
- New theme, **New Year** (Pro): a gold-and-silver night, a ball on a tall mast in the middle of
  the city with next year shining under it, and fireworks. In the last minute of the year the
  ball comes down, and at midnight the whole city lights up.
- **Fireworks in every theme** on December 31 and January 1: rockets go up over your city.
- **Your own agents** (`~/.claude/agents`, or a project's `.claude/agents`) walk the city as
  themselves: in the color their file sets, with their model on their label and an orb sized by
  it. The panel lists them with how often each worked this session.

## 1.1.1 (2026-12-19)

- Closer to VS Code's guidelines for extensions: dialogs only when there's a choice to make
  (plain answers are notifications again), a **Don't Show Again** on every notification, and
  no prices in the city's celebration or in the recap at the end of the Pro trial.
- The Marketplace lists Agentville as **Free** (the city is free; Pro is optional).

## 1.1.0 (2026-12-19)

- **Agentville is free, for good.** The city (up to 2,000 buildings), its agents, following
  them, construction, traffic, lights and Share your city never stop working, in the Midnight
  theme. **Pro** (€0,99, once) adds the Miami and Christmas themes and every theme to come, the
  close-up, the chat, Busiest, Git markers and fireworks, trails, day and night, cities of up
  to 20,000 buildings, and pictures without the signature.
- The free week is now a week of Pro. When it ends, nothing stops: a recap shows what your
  agents did that week, with a picture of your city.
- Buying is quicker: back in VS Code after the checkout, Agentville asks for the key, and
  fills it in from the clipboard when you've copied it.

## 1.0.10 (2026-12-18)

- 1,000 downloads on Open VSX, thank you! To celebrate, Agentville now costs **€0,99, once**
  (it was €2,99). Still a free week first, and still no subscription. The city celebrates
  with fireworks the first time you open it.
- **Share your city:** the camera button saves a picture of your city, signed in a corner,
  ready to post.
- After a few days and a few sessions, Agentville asks once whether you'd rate it on Open VSX
  (ask later, or never again, as you like).

## 1.0.9 (2026-11-29)

- New theme, **Christmas** (⚙ → Theme): a winter night with snow, buildings outlined in warm
  fairy lights, and a giant Christmas tree in a plaza in the middle of the city, with a
  twinkling garland and a star. Agents with nothing to do gather around the tree.

## 1.0.8 (2026-11-23)

- A **Check for updates** button at the bottom of the ⚙ menu, next to the version.
- Commands answer in a dialog: checking for updates shows its progress and what it found,
  and installing the plugin says when it's already installed.
- Miami at night: the moon shows a different phase each time the city opens.

## 1.0.7 (2026-11-23)

- Simpler camera controls: **Busiest** and a reset icon. Click an agent to follow it;
  double-click it for the close-up.
- Miami: the sun sinks into the horizon at sunrise and sunset and turns yellow toward noon;
  at night a moon takes its place.
- The ⚙ menu scrolls when the view is too short for it; bigger icons in the Explorer.

## 1.0.6 (2026-11-23)

- Agentville keeps itself up to date when you installed it from a `.vsix` file: once a day it
  looks for a new version on Open VSX, installs it (checked against its SHA-256), and offers to
  reload the window, never while a Claude session is running. Setting `agentville.autoUpdate`:
  `install` (default), `install-and-reload`, or `off`. Or run **Agentville: Check for Updates**.
  Installs from your editor's extension gallery are still updated by the editor.
- New camera button, **Busiest**: it follows whichever agent is doing the most right now, and
  moves on when another one gets clearly busier (in the close-up too).
- Explorer view: long agent names and statuses no longer squeeze each other or get cut in half;
  with more agents than fit, the last line says how many more.
- Store page: install steps for VS Code.

## 1.0.5 (2026-11-21)

- Themes, from the ⚙ menu: **Midnight** (the original look) and **Miami**, a neon coast at
  sunset with a purple sky, pink and turquoise glow, and a striped sun on the horizon.

## 1.0.4 (2026-11-20)

- Nothing runs when VS Code starts: Agentville checks for its Claude Code plugin only the
  first time you open the city.
- Updating the Claude Code plugin now asks first, like installing it.
- The license activation is named with a random id made once per install, instead of
  anything derived from the machine.
- Store listing: plainer description and keywords.

## 1.0.3 (2026-11-20)

- Windows: finds Claude Code when npm or nvm only put shims on the PATH (`claude`,
  `claude.cmd`), and when Claude Code's own folder isn't on the PATH VS Code sees. Installing
  the plugin and the chat no longer fail there; no need to set `agentville.claudePath`.
- New setting, **Hidden files** in the ⚙ menu (`agentville.showHiddenFiles`): also turn files
  and folders whose names start with a dot (`.github`, `.env`, `.superpowers`…) into
  buildings. Off by default; generated folders such as `.git` always stay out.
- Files with errors (the same ones as in the Problems panel) turn their building red, with a
  slow throb, until they're fixed; hovering one shows how many.
- Adding your API key for the first time gets a proper thank-you, and the city celebrates at HQ.
- Shell commands show what they touch: cyan lasers to the files and folders a command names,
  and, when it finishes, amber lasers to the files it changed on disk, which keep the edit mark.
- The Explorer view no longer starts zoomed out into the dark when it was collapsed at startup,
  and it frames the city closer.
- City life, each part with its own switch in the ⚙ menu: buildings rise for new files, come
  down for deleted ones and grow with their files; Git markers over uncommitted files,
  fireworks on a commit and the branch at HQ; worn paths where agents walk and districts that
  warm up; traffic on the streets; buildings that stay lit after use; a sky that follows the
  time of day.
- **Close-up**: a camera that rides along just behind Claude (or the agent you follow), at
  street height, turning with it, and moving in whenever a building would block the view.
- The city now starts in the Explorer, under your folders. Switching to the editor tab (with
  the chat) from the ⚙ menu is remembered, so it opens there from then on.

## 1.0.2 (2026-11-19)

- Store page: support contact instead of a donation link.

## 1.0.1 (2026-11-19)

- Store page: install instructions for VS Code, Cursor and Windsurf.

## 1.0.0 (2026-11-19)

First release, on [Open VSX](https://open-vsx.org/extension/fguerreir0/agentville) for Cursor,
Windsurf and VSCodium. The VS Code Marketplace listing is on its way.

- A live 3D city of your workspace: folders become districts, files become buildings, with
  wide streets between them.
- Claude and its subagents as orbs that walk the streets to read, edit, search, run commands
  and reach the web. Four landmarks stand on blocks of their own: the HQ tower, the bank, the
  radar dish and the rocket launch site, and each comes alive while an agent is there.
- Follow an agent with the camera; leave it alone for a moment and it slowly circles them.
- Built-in chat running your installed Claude Code on your own Anthropic API key: model,
  effort, permission mode, budget, history, and permission cards with diffs. Time, tokens and
  cost for every run, and the context window.
- Two views, one or the other: an editor tab with the chat, or a small minimap in the Explorer
  under your folders, for Claude Code sessions you run in a terminal.
- The Claude Code plugin ships inside the extension, installed and kept up to date with one
  click.
- Settings from the ⚙ button: view, opening on session start, idle camera, glow, buildings.
- Free for a week of use, then €2,99 once for a lifetime license for 1.x.
