# Motion By Jeske - AE MCP

Let your AI app (Claude, Cursor, VS Code, Windsurf and more) work inside After Effects. It builds real, editable layers and plain keyframes, and checks its own work with preview pictures.

Free tool by Motion By Jeske - https://motionbyjeske.nl
Needs: After Effects 2024 or newer, Mac or Windows.

## Install

Pick the one that fits your app.

### Option A: Claude Desktop (easiest, no terminal)
1. Open the Claude Desktop app. Double-click `MotionByJeske_AEMCP.mcpb` (or drag it into the Claude window) and click **Install**.
2. In After Effects: **Settings > Scripting & Expressions > "Allow Scripts to Write Files and Access Network"** - turn it ON. (On Windows: Edit > Preferences.)
3. Restart After Effects. Open **Window > MotionByJeske_AEMCP_Panel.jsx** and drag its tab into your workspace.

Mint dot in the panel = connected. Red = your AI app is not running the server (open the app, or restart it).

### Option B: Cursor, Windsurf, VS Code, Claude Code (npm)
You need Node.js 18 or newer (https://nodejs.org, LTS). Check with `node -v`.

Run one line in Terminal (Command Prompt on Windows), for your app:

```
npx -y @motionby-jeske/ae-mcp@latest configure claude-code
npx -y @motionby-jeske/ae-mcp@latest configure cursor
npx -y @motionby-jeske/ae-mcp@latest configure windsurf
npx -y @motionby-jeske/ae-mcp@latest configure vscode
```

Then:
1. Turn on the After Effects scripting setting (step 2 above).
2. Fully quit and reopen After Effects and your AI app. The panel installs itself.
3. Open **Window > MotionByJeske_AEMCP_Panel.jsx** in After Effects.

Per app:
- **Cursor:** Settings > MCP should show `motionbyjeske-ae`.
- **Windsurf:** press Refresh in the MCP panel.
- **VS Code:** open Copilot Chat in Agent mode, run "MCP: List Servers", then "Start Server".
- **Claude Code:** start a new session and type `/mcp`.

Options (add at the end of the line):
- `--no-images` - if your app does not show preview pictures. The pictures are saved as files and your AI gets the file location.
- `--compact` or `--full` - Cursor, Windsurf and VS Code get a short tool list by default, because they limit how many tools are allowed. Your AI reaches the rest through one extra tool (`ae_do`). Claude Code gets all tools.

If the panel is missing in After Effects, run `npx -y @motionby-jeske/ae-mcp@latest install-panel`.

## Your first build
Open a new chat and ask in your own words, for example:
- "Make a 1080p comp, 5 seconds, with the title 'Summer Sale' popping in word by word."
- "Add a lower third with my name and 'Video Editor', in olive green."
- "Make a ball hop over the title, then check if everything is centered."
- "Turn the wiggle on this layer into keyframes."

Tip: "After building, use check_layout and preview_frame to check your work before telling me it's done."

## The panel
- **Last action / Show log** - what your AI did, step by step (OK / ERR).
- **Auto-run** - turn off to pause your AI.
- **Undo last** - same as Cmd+Z (Ctrl+Z). Every AI action is one undo step.
- **Backup project** - saves a copy in a `MotionByJeske_Backups` folder next to your .aep (last 25 kept). Save your project once first.
- **Self-test** - runs every tool on a temporary comp and lists anything that fails.
- **Reload tools** - loads a tools update right away.

## Updates
When there is a new version, your AI tells you and the panel shows **Update now**. Click it, then restart After Effects and your AI app. This works the same in every app.
If it says "Update failed", download the new file from https://motionbyjeske.nl. For npm installs you can also run the same install line again.

## Tools (83)
Your AI can use all of these. In compact mode a short list is shown and the rest runs through `ae_do`.
- **Inspect:** get_project_info, get_comp_info, get_layer_info, check_layout, list_properties, get_property, find_layers, list_fonts, list_effects
- **See:** preview_frame, contact_sheet (several frames in one picture), audit_build
- **Create:** create_comp, add_text_layer, style_text, add_shape_layer, add_solid, add_null, add_camera, add_light, import_file, build_from_spec, build_from_recording
- **Edit:** set_layer_props, set_property, align_layer, center_anchor, duplicate_layer, delete_layer, reorder_layer, precompose, split_layer, set_track_matte, add_mask, replace_source, distribute_layers, sequence_layers
- **Animate (plain keyframes):** set_keyframes, set_ease, get_keyframes, clear_keyframes, delete_keyframe, shift_keyframes, copy_keyframes, animate_preset, animate_layers, stagger_layers, motion_curve, motion_preset, add_text_animator
- **Expressions (only when you ask):** set_expression, get_expressions, remove_expression, bake_expression (expression to keyframes), add_expression_control, link_properties
- **Effects and styles:** apply_effect, set_effect_props, remove_effect, list_effect_props, apply_preset (.ffx), add_shape_modifier, set_layer_style
- **Audio:** set_audio_level, audio_to_keyframes
- **Comp and render:** set_comp_settings, add_marker, add_to_render_queue
- **Safety:** undo, save_project, backup_project, list_backups, restore_backup, self_test, check_after_effects, install_status
- **Speed:** batch (many steps, one call, one undo step)
- **Other:** run_script, get_build_guide, update_now, ae_tools, ae_do, call_tool

### HTML to After Effects
`scripts/MotionByJeske_RecordHTML.py page.html out.json [seconds] [fps] [w] [h]` plays a web page frame by frame and records every element (GSAP, CSS, any JS animation). `build_from_recording` then builds it in After Effects as editable layers with plain keyframes. Needs Python, Playwright and Chrome.

## Something not working?
- **Panel not in the Window menu:** restart After Effects once more. Still missing? File > Scripts > Install ScriptUI Panel and pick the panel file.
- **Red dot:** your AI app is closed or the server is off. Claude Desktop: Settings > Extensions. Other apps: check that `motionbyjeske-ae` is running in the MCP settings.
- **"npx" not found:** install Node.js first, then open a new Terminal window.
- **It can't save files or previews:** turn on "Allow Scripts to Write Files and Access Network".
- **After Effects not responding:** close any pop-up window in After Effects.

## Uninstall
- Claude Desktop: Settings > Extensions, remove Motion By Jeske AE MCP.
- Other apps: remove `motionbyjeske-ae` in the app's MCP settings. Claude Code: `claude mcp remove motionbyjeske-ae`.

## License
Free for your own personal and commercial work. Please do not share or resell the files. Read `MotionByJeske_AEMCP_License.txt` for details.

Questions? contact@motionbyjeske.nl

Not made by or connected to Adobe or Anthropic. After Effects is a trademark of Adobe. Claude is a trademark of Anthropic.
