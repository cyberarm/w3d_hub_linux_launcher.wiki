# Most Distributions
Install `wine` and `winetricks` from your package manager. The Launcher will auto detect the system-wide wine installation.

> \[!IMPORTANT]
> ### 
> The Direct 3D Shader Compiler **MUST** be installed otherwise games **WILL** crash immediately after launching.
>
>  It can be installed through the winetricks tool or your wine manager.
>
> For example: `WINEPREFIX="PREFIX_PATH" winetricks d3dcompiler_47`
>
> Bottles Gaming bottle template includes it by default.

# Bazzite and Bazzite-like
Bazzite doesn't offer a system-wide wine installation and recommends using a wine manager such as Lutris, Bottles, etc.

## [Bottles](https://usebottles.com)

Create a new bottle for W3D Hub games

<img alt="Screenshot From 2026-01-14 12-24-29" src="https://github.com/user-attachments/assets/084ea70a-8f25-4424-a5ca-2242cbf561cb" />

Wait for it to fill up

<img alt="Screenshot From 2026-01-14 12-24-37" src="https://github.com/user-attachments/assets/e004696d-05c6-485a-bda7-3da56c57703b" />

Open Options

<img alt="Screenshot From 2026-01-14 12-28-07" src="https://github.com/user-attachments/assets/af424b27-9344-431f-a21c-a8a896de2f5e" />

Browse C:/ Drive

<img alt="Screenshot From 2026-01-14 12-28-14" src="https://github.com/user-attachments/assets/6e9f4994-8366-42d0-948c-346ef7755dea" />

Navigate Up One Level to Get Wine Prefix Path

<img alt="Screenshot From 2026-01-14 12-28-48" src="https://github.com/user-attachments/assets/9a6a85cb-c671-4959-bf95-a6689121846f" />

Navigate Up a Couple Directories to Find Where Bottles Stores Its Runners

<img alt="Screenshot From 2026-01-14 19-30-57" src="https://github.com/user-attachments/assets/ed7a8d67-8def-49c2-9f63-8658ec21022f" />

Navigate Through to find the Runner Used For Your Bottle

<img walt="Screenshot From 2026-01-14 19-31-03" src="https://github.com/user-attachments/assets/ac4b1285-1b6f-4cea-b2f6-46edbda77466" />
<img alt="Screenshot From 2026-01-14 19-31-11" src="https://github.com/user-attachments/assets/d24abe0c-259b-4050-a4f2-064a31e05223" />

Find Wine Executable Path

<img alt="Screenshot From 2026-01-14 19-31-18" src="https://github.com/user-attachments/assets/3be126d7-842a-4ace-9c0f-4c1ab2bbc536" />


Update Launcher's Wine Settings

<img alt="Screenshot From 2026-01-14 12-35-34" src="https://github.com/user-attachments/assets/30e3a10e-e2be-4466-bba8-a6db1fec2497" />

...

# Known Issues
## Game instantly closes when entering an aircraft
Your wine version doesn't implement `__std_smf_hypot3f`, use a newer version of wine.

## Game instantly crashes at start up
You probably don't have the DirectX Shader Compiler installed. See Important note at top of page.

Install `d3dcompiler_47` through your wine manager or winetricks.

## Game colors are washed out or otherwise off
Install `dxvk` through your wine manager or winetricks, if your GPU supports vulkan.