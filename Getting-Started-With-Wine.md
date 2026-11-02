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

# [Bazzite and Bazzite-like](https://github.com/cyberarm/w3d_hub_linux_launcher/wiki/Getting-Started-With-Wine:-Bazzite-and-Bazzite%E2%80%90like)
Bazzite doesn't offer a system-wide wine installation and recommends using a wine manager such as Lutris, Bottles, etc.

# Known Issues
## Game instantly closes when entering an aircraft
Your wine version doesn't implement `__std_smf_hypot3f`, use a newer version of wine.

## Game instantly crashes at start up
You probably don't have the DirectX Shader Compiler installed. See Important note at top of page.

Install `d3dcompiler_47` through your wine manager or winetricks.

## Game colors are washed out or otherwise off
Install `dxvk` through your wine manager or winetricks, if your GPU supports vulkan.

Try setting down anti-aliasing in settings.