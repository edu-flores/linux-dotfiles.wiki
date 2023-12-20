## Recommendations

### Window Manager

[i3](https://wiki.debian.org/i3). Install with `# apt install i3 --no-install-recommends`.

### Shell

[Zsh](https://wiki.debian.org/Zsh). For theming, you can use [Powerlevel10k](https://github.com/romkatv/powerlevel10k).

Plugins:
* [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting)
* [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions)

### Others

Web Browser: Chromium

Text Editor: VSCode

Snipping Tool: Flameshot

Status Bar: Polybar

Application Launcher: Rofi

Terminal Emulator: Alacritty

Window Compositor: Picom

Wallpaper Setter: Feh

System Monitor: Btop

### Considerations

To enable apps to open web pages, run `$ nano ~/.config/mimeapps.list` and add:

```
[Default Applications]
x-scheme-handler/https=chromium.desktop
x-scheme-handler/http=chromium.desktop
```

For Rofi, you may need to set up some apps manually for them to appear in the menu. For example:

```bash
# ln -s /usr/share/spotify/spotify.desktop /usr/share/applications
```