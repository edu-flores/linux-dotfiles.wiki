This page is directed to myself, but feel free to use it. I will be posting my findings about Linux here, as well as some considerations to take in order to set up my dotfiles correctly.

## Debian

### Package troubleshooting

After a fresh install, you should update and upgrade your packages. To do this, first you may need to solve an error related to the sources where Debian looks for packages. To do this, you can run:

```
$ su -
# nano /etc/apt/sources.list
```

And then comment the first line. It should look something like this:

```
#deb cdrom:[Debian GNU/Linux 12.4.0 _Bookworm_ - Official amd64 DVD Binary-1 with firmware 20231210-1>
```

Finally run `$ apt update && apt upgrade`, and you should be set.

### Superuser

The sudo command may not be initially recognized. To solve this, you must first install it with `$ apt install sudo`. After this, you can edit the sudoers file by running `# visudo` and adding yourself. Example:

```
# User privilege specification
root    ALL=(ALL:ALL) ALL
eduardo ALL=(ALL:ALL) ALL
```

### GRUB

In case you have GRUB installed and want to alter its resolution, you can do the command `# nano /etc/default/grub`, and modify the line where the resolution is set.

```
GRUB_GFXMODE="1920x1080"
```

### Shell

To properly set your desired shell as the default one, you must first confirm that it is installed. Run `$ cat /etc/shells`. Afterwards you can do:

```
# chsh -s $(which zsh)
```

In the example provided above I used zshell. Note that for this change to take place, you may need to reboot.


copy dotfiles
i3 --no-install-recommends
polybar rofi alacritty picom flameshot feh zsh btop neofetch

Instalar powerlevel10k
Instalar auto sugg y syntx high en .zsh



fix audio crack or pop
~/.config/pulse/default.pa
.include /etc/pulse/default.pa
.nofail
unload-module module-suspend-on-idle
.fail


___

xorg (start i3) xrandr (set displays)

modify grub resolution

alsa-utils pulseaudio ¿? (use alsamixer to increase vol)

xset b off (remove bell in bash)

playerctl (for media keys w/ spotify)

mv Downloads/FiraCodeNerdFont-Regular.ttf /usr/local/share/fonts/ fc-cache

Noto Font by google for emojis

sudo ln -s /usr/share/spotify/spotify.desktop /usr/share/applications Para que aparezca en rofi

ll='ls -la'
ls='ls --color=auto'

crontab -e
0 8,14,20 * * * ~/.config/set_theme.sh

crontab -l

poner que depende de si haces un docuemnts/github/

# Env variables
DISPLAY=:0

# Jobs
0 8,14,20 * * * $HOME/.config/i3/scripts/set_theme.sh
