This guide walks you through installing MPV and setting up the `ulyssescaballes-mpv.config` for cinematic, artifact-free playback.

## Step 1: Download MPV

To use this configuration, you’ll need a recent build of MPV that supports Vulkan and GPU-next.

We recommend Shinchiro’s Windows builds:

- https://github.com/shinchiro/mpv-winbuild-cmake/releases

Choose the latest `.7z` or `.zip` version, extract it, and locate the `portable_config` folder.

## Step 2: Clone or Download the Config

You can either clone the repository or download it as a ZIP:

```bash
git clone https://github.com/PopeyeURS/ulyssescaballes-mpv.config.git

## Step 3: Place Files in MPV Directory

Copy the following files into your MPV config directory:

- `mpv.conf`  
- `profiles.conf`  
- Any optional `.conf` files or Lua scripts you want to use

### Config Paths

| Platform    | Path                          |
|-------------|-------------------------------|
| Windows     | `%APPDATA%\mpv\` or `portable_config\` |
| Linux/macOS | `~/.config/mpv/`              |

## Step 4: Launch MPV

Once the config is in place, launch MPV with any video file. You should immediately notice:

- Enhanced tone mapping and debanding  
- Styled subtitles  
- Smooth playback with adaptive fidelity

To use a specific profile:

To use a specific profile:

```bash
mpv --profile=realism video.mkv

Optional: Add Lua Scripts
Place Lua scripts in:
portable_config/scripts/

Bind them using  to trigger features like shader recovery or vocal EQ enhancement.
Next Steps
Explore the following Wiki pages to customize and expand your setup:
• 	[[Profiles & Automation]]
• 	[[Shader Pipeline Explained]]
• 	[[Optional Add-ons]]
