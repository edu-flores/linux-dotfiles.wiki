## Debian

### Updates

After a fresh install, you should update and upgrade your packages. To do this, first you may need to solve an error related to sources where Debian looks for packages. To do this, you can run:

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

The `sudo` command may not be initially recognized. To solve this, you must first install it with `$ apt install sudo`. After this, you can edit the sudoers file by running `# visudo` and adding yourself to it. Example:

```
# User privilege specification
root    ALL=(ALL:ALL) ALL
eduardo ALL=(ALL:ALL) ALL
```

### Display

Install [Xorg](https://wiki.debian.org/Xorg) by running `# apt install xorg`. This display manager will help you start your window manager later on. After installing it, you probably have the `xrandr` command (if not, install it with `# apt install xrandr`). Use this command to list all connected monitors and their resolutions. You can set your monitors like this:

```
xrandr --output DP-1 --rotate left
xrandr --output DP-1 --left-of HDMI-1
```

In the above example, I'm setting my monitor `DP-1` to be left of my `HDMI-1` monitor, and then setting it to be vertically oriented.

### GRUB

In case you have GRUB installed and want to alter its resolution, you can do the command `# nano /etc/default/grub`, and modify the line where the resolution is set.

```
GRUB_GFXMODE="1920x1080"
```

The resolution should be supported by your monitor, otherwise, it may crash. Be sure to use `xrandr` to confirm this.

### Shell

To properly set your desired shell as the default one, you must first confirm that it is installed. Run `$ cat /etc/shells`. Afterwards you can do:

```
# chsh -s $(which zsh)
```

In the example provided above I used zshell. Note that for this change to take place, you may need to reboot.

### Audio

To set up audio, do `# apt install alsa-utils pulseaudio playerctl`. This last package will come in handy when switching audio media through key bindings (eg. for Spotify). After installing those, you can run `$ alsamixer`, which will bring an audio mixer where you can lower or increase your computer's volume.

Finally, pulseaudio may cause some cracking or popping noises when leaving your computer idle for a couple of minutes. To fix this, run `$ nano ~/.config/pulse/default.pa` and add the following lines to that file (you can create it if it doesn't exists):

```
.include /etc/pulse/default.pa
.nofail
unload-module module-suspend-on-idle
.fail
```


i3 --no-install-recommends
polybar rofi alacritty picom flameshot feh zsh btop neofetch

Instalar powerlevel10k
Instalar auto sugg y syntx high en .zsh



___

startx 

xset b off (remove bell in bash)


mv Downloads/FiraCodeNerdFont-Regular.ttf /usr/local/share/fonts/ fc-cache

Noto Font by google for emojis

sudo ln -s /usr/share/spotify/spotify.desktop /usr/share/applications Para que aparezca en rofi

poner que depende de si haces un docuemnts/github/
