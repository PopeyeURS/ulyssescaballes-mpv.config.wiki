
---

## ✅ Page 3: Profiles & Automation (title: `Profiles & Automation`)

```markdown
# Profiles & Automation

This page explains how playback profiles and Lua automation work together to deliver adaptive, cinematic fidelity in your MPV setup.

## Profiles (`profiles.conf`)

Profiles allow you to tailor playback for different content types. Each profile adjusts tone mapping, shader stacks, scaling algorithms, and interpolation settings.

| Profile Name         | Purpose                                                  |
|----------------------|----------------------------------------------------------|
| `8k`                 | Optimized for ultra-high-res HDR60 playback              |
| `realism`            | Cinematic tone mapping and full shader stack for 1080p–4K |
| `anime`              | Genre-specific enhancements for line art and upscaling   |
| `sports`             | High-motion clarity for fast-paced content               |
| `webtorrent-entries` | Disables memo script for WebTorrent playback             |

### How to Use a Profile

```bash
mpv --profile=realism video.mkv