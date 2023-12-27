## Interface

If you haven't installed any [DE](https://wiki.debian.org/DesktopEnvironment) such as Gnome or KDE, after booting up your computer, you will be greeted by the TTY. Here, you can run `$ startx` to initiate your [WM](https://wiki.debian.org/WindowManager) like i3.

To run this command automatically after a successful login, copy this code either into `~/.bash_profile` or `~/.zprofile`, depending on which shell runs after startup.

```bash
if [ -z "$DISPLAY" ] && [ "$(tty)" = "/dev/tty1" ]; then
    startx
fi
```

## Fonts

You can download fonts with the extension `.ttf` and move them to the appropriate directory to use them.

```bash
# mv Downloads/FiraCodeNerdFont-Regular.ttf /usr/local/share/fonts/
```

I recommend downloading a [Nerd Font](https://github.com/ryanoasis/nerd-fonts) because they contain many useful glyphs. Similarly, install the Noto Font by Google for emojis.

## Mimetypes

To enable apps to open web pages, run `$ nano ~/.config/mimeapps.list` and add:

```bash
[Default Applications]
x-scheme-handler/https=chromium.desktop
x-scheme-handler/http=chromium.desktop
```

## Bell

You can mute your terminal/shell bell with commands. For example, for bash:

`$ xset b off`

## Extra

For Rofi, you may need to set up some apps manually for them to appear in the menu. For example:

```bash
# ln -s /usr/share/spotify/spotify.desktop /usr/share/applications
```

To display a calendar, the package `ncal` may not be installed by default, run: 

```bash
# apt install ncal
```