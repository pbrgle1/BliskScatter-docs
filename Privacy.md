# Blisk Scatter: privacy

**In short:** Blisk Scatter has no account, no telemetry, no update check and no server of its own. It sends nothing to SittaDesign, and it makes no connection to the internet. If you let an AI agent of your own work with it (experimental, off by default), what the agent reads goes to that agent's AI service.

## What is stored, and where

| What | Where |
|---|---|
| Layers: assets, settings, outlines, splines, painted objects and edits | In your levels |
| Scatter on Material settings | In the material that you chose |
| Copies of the sample assets that you use | `Content/Blisk/Scatter/Samples` in your project |
| Edge Trim textures and material copies; the cutting step in materials | `Content/Blisk/EdgeTrim` in your project; your master materials |
| Your presets and their pictures. A preset also holds the name of the project it was saved in and the paths of its assets. | `Documents\Blisk\Presets` |
| How you left the panel (sizes, tabs, views), the Replace settings, the AI agent switch | Unreal's editor settings files of the project |
| Brush Opacity and Spline Look | Unreal's Editor Preferences |
| Pictures taken for an AI agent (the newest 60) | `Saved/Blisk/Agent` in your project |

## AI agents (experimental)

This is off until you switch it on, for each project. The agent connects to Unreal's own MCP server on your computer. Blisk Scatter's tools let it read:

- the ground and the objects of the open level, with their names, places and sizes, and the ground's heights;
- splines, Blisk layers and their settings, and the names of your presets;
- what you have selected and where your camera looks;
- pictures of the level.

With Unreal's own tools for agents switched on, it can read and change more of your project. What the agent reads goes to the AI service that the agent uses. That service's terms apply.

Unreal may run its server also while the switch is off; agents can then use Unreal's own tools, but not Blisk's.

The server has no password. While it runs, every program on your computer can use it. If your project's engine settings open Unreal's servers to the network, other computers can reach it too; the AI agents page warns you then.

## How to remove it all

- Switch off AI agents on their page.
- Delete `Documents\Blisk\Presets` to remove your presets. Other Blisk products keep their own files in `Documents\Blisk`.
- Delete `Saved/Blisk/Agent` in your project to remove the agent's pictures.
- To remove Blisk from a project: **Switch Off** Edge Trim, stop Scatter on Material, delete or **Bake** the layers, and then switch off the plugin. Read **Sharing and packaging** in the [guide](README.md) first: some assets still use files of the plugin.
