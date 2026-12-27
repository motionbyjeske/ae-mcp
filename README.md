<p align="center">
  <img src="assets/banner.png" alt="AE MCP by Motion By Jeske - your AI, working inside After Effects" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/DOWNLOAD-free-6B7A00?style=for-the-badge&labelColor=10130A" alt="Download free"></a>
  <a href="https://www.npmjs.com/package/@motionby-jeske/ae-mcp"><img src="https://img.shields.io/npm/v/@motionby-jeske/ae-mcp?style=for-the-badge&labelColor=10130A&color=6B7A00&label=npm" alt="npm version"></a>
  <a href="https://motionbyjeske.nl"><img src="https://img.shields.io/badge/WEBSITE-motionbyjeske.nl-6B7A00?style=for-the-badge&labelColor=10130A" alt="Website"></a>
</p>

<p align="center">
  <b>Let your AI app (Claude, Cursor, VS Code, Windsurf and more) work inside After Effects.</b><br>
  It builds real, editable layers with plain keyframes, and checks its own work with preview pictures.<br>
  <sub>Free tool by <a href="https://motionbyjeske.nl">Motion By Jeske</a> · After Effects 2024 or newer · Mac and Windows</sub>
</p>

<p align="center">
  <a href="#install">Install</a> &nbsp;·&nbsp; <a href="#your-first-build">First build</a> &nbsp;·&nbsp; <a href="#updates">Updates</a> &nbsp;·&nbsp; <a href="#something-not-working">Help</a> &nbsp;·&nbsp; <a href="#license">License</a>
</p>

<p align="center">
  <img src="assets/features.png" alt="Build, Animate, Check, Stay in control" width="100%">
</p>

## See it work

You type what you want. Your AI builds it in After Effects, and the panel shows every action as it happens.

<p align="center">
  <img src="assets/panel.gif" alt="An AI app building an animated title in After Effects while the AE MCP panel logs each action" width="720">
</p>

- **Builds in After Effects.** Comps, text, shapes, solids, effects, masks, track mattes and animations, as normal layers you can keep editing.
- **Plain keyframes.** Pop-ins, word pops, type-ons, slides, lower thirds, overshoot, elastic and bounce easing, not hidden expressions.
- **Checks its own work.** Your AI looks at small preview frames and checks alignment before it says it is done.
- **You stay in control.** Pause with Auto-run, undo with one click (every action is one undo step), run a self-test, or back up your project first.
- **159 tools** for inspecting, creating, editing, animating, effects, masks, 3D cameras, looks (glow, vignette, film grain), transitions (push, whip, zoom through, wipe), audio, rendering and safety.
- **Brings in films made in code (new).** An HTML, CSS or GSAP film becomes an editable After Effects project: real text, shapes, glows, eased keyframes and one null per 3D move. [How it works](#films-made-in-code).
- **Takes turns.** A lock file keeps two AI apps from sending commands to After Effects at the same time.

## Install

New to MCP? An MCP is a small helper that lets your AI app control another program, here After Effects. You set it up once, it takes about five minutes.

### Option A: Claude Desktop (easiest, no terminal)
1. Download `MotionByJeske_AEMCP.mcpb` from the [latest release](../../releases/latest).
2. Open Claude Desktop. Double-click the file (or drag it into the Claude window) and click **Install**.
3. Do the two After Effects steps below.

### Option B: Cursor, Windsurf, VS Code, Claude Code
1. Install [Node.js](https://nodejs.org/en) (the LTS version, free, one time). Check with `node -v`: you need v18 or higher.
2. Open Terminal (Mac: Cmd + Space, type `Terminal`. Windows: Start key, type `cmd`).
3. Paste the line for your app and press Enter:

```bash
# Claude Code
npx -y @motionby-jeske/ae-mcp@latest configure claude-code

# Cursor
npx -y @motionby-jeske/ae-mcp@latest configure cursor

# Windsurf
npx -y @motionby-jeske/ae-mcp@latest configure windsurf

# VS Code
npx -y @motionby-jeske/ae-mcp@latest configure vscode
```
Use only the line for the app you use.

**Compact or full mode?** All 159 tools are listed individually only in full mode. Cursor, Windsurf and VS Code limit how many tools one server can show, so the lines above set up **compact mode**: about 25 core tools. Your AI switches groups of tools on with `tool_packs`, and can run any tool by name with `ae_do` (`ae_tools` lists them). Nothing is missing. Claude Desktop and Claude Code get all 159 directly.

To list all tools in Cursor, Windsurf or VS Code, add `--full` (some apps may hide tools past their limit):

```bash
# Cursor
npx -y @motionby-jeske/ae-mcp@latest configure cursor --full

# Windsurf
npx -y @motionby-jeske/ae-mcp@latest configure windsurf --full

# VS Code
npx -y @motionby-jeske/ae-mcp@latest configure vscode --full
```
Not sure which mode you are in? Look for `--compact` in your `mcp.json`. Reload your app after switching.

### In After Effects (both options)
1. Open **Settings > Scripting & Expressions** (Windows: Edit > Preferences) and turn on **Allow Scripts to Write Files and Access Network**.
2. Fully quit and reopen After Effects and your AI app, then open **Window > MotionByJeske_AEMCP_Panel.jsx** and drag the tab into your workspace.

A **mint dot** in the panel means connected. A **red dot** means your AI app is not running the server yet: open the app, or restart it.

Panel missing? Run:
```bash
npx -y @motionby-jeske/ae-mcp@latest install-panel
```

## Your first build

Open a new chat and ask in your own words:

> Make a 1080p comp, 5 seconds, with the title "Summer Sale" popping in word by word.

> Add a lower third with my name and "Video Editor", in olive green.

> Make a ball hop over the title, then check if everything is centered.

## Films made in code
Did your AI make a film in HTML, CSS, GSAP or WebGL? Bring it into After Effects and edit it by hand. Three steps, and your AI does them for you:

1. `export_film` plays the film and takes it apart.
2. `build_from_scene` rebuilds it in After Effects.
3. `check_film` compares the result with the original film, side by side and with a score.

**What you can edit afterwards:** text (also typing, counters and several lines), movements with a few eased keyframes, one null per moving group, boxes that change size or color, windows and cards with moving content, your own photos and clips, glows, shadows, blur and spotlights, moving drawings, and scene wipes as animated masks. Anything After Effects cannot draw the same way, like a canvas animation, stays a picture or a small movie, so the look does not change.

**What you need:** Node.js, [Playwright](https://playwright.dev) in the film's folder (`npm install playwright`, then `npx playwright install chromium`) and [ffmpeg](https://ffmpeg.org). An HTML film must be playable by time: a `window.seek(seconds)` function, GSAP or CSS animations.

**Good to know:** tested on a Mac. A 25 second film at 60 fps took about 3.5 minutes to export and half a minute to 2 minutes to build. WebGL films only work when they are made with the engine this was built for; HTML films work best. If a font is not installed, that text stays a picture until you install it and build again.

**Ready-made prompt:** in Claude, pick `convert_film` from the prompts of this MCP, or paste this:

```text
Turn this film made in code into an editable After Effects project with the Motion By Jeske MCP.

Film: /path/to/the/film/folder
Save in: a new folder next to it

After Effects is open with an empty project. First call the get_build_guide tool
and follow its section 3b:
export_film (whole film), build_from_scene, check_film. Don't read the film's code and don't
write your own exporter. You may install missing free Google Fonts. Fix only what check_film
shows as clearly different. Then save the project and tell me what is editable and what is not.
```

## Updates

The AE MCP checks for new versions by itself. When one is available, click **Update** in the panel in After Effects and your tools and panel update themselves. Restart After Effects afterwards.

New versions are listed on the [releases page](../../releases). Watch this repo (Watch > Custom > Releases) to get an email when one is out.

## Something not working?

- **Panel not in the Window menu:** restart After Effects once more, or use File > Scripts > Install ScriptUI Panel.
- **Red dot:** your AI app is closed or the server is off.
- **`npx` not found:** install Node.js first, then open a new Terminal window.
- **Can't save files or previews:** turn on "Allow Scripts to Write Files and Access Network".

Full install guide and more help: **[motionbyjeske.nl](https://motionbyjeske.nl)** · Questions: contact@motionbyjeske.nl

## License

AE MCP is **free to use** for your own personal and commercial work. It is **not open source**: please do not redistribute or resell the files, and send others to the download page instead. This repository only contains the readme and the release downloads, not the source code. See [LICENSE.txt](LICENSE.txt) for the full terms.

<br>

<p align="center">
  <sub>Made by <a href="https://motionbyjeske.nl"><b>M O T I O N</b> <i>by Jeske.</i></a><br>
  Not made by or connected to Adobe or Anthropic. After Effects is a trademark of Adobe. Claude is a trademark of Anthropic.</sub>
</p>
