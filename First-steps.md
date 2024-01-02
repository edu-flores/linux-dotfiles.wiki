## Debian

### Updates

After a fresh install, it's important to update and upgrade your packages. If you encounter an error related to sources where Debian looks for packages, you can resolve it by running:

```bash
$ su -
# nano /etc/apt/sources.list
```

Then, comment out the first line, which should look something like this:

```bash
#deb cdrom:[Debian GNU/Linux 12.4.0 _Bookworm_ - Official amd64 DVD Binary-1 with firmware 20231210-1>
```

Finally, run `$ apt update && apt upgrade`, and you should be all set.

### Superuser

The `sudo` command may not be initially recognized. To solve this, install it with:

```bash
$ apt install sudo
```

After installation, edit the sudoers file by running `# visudo` and add yourself to it. For example:

```bash
# User privilege specification
root    ALL=(ALL:ALL) ALL
eduardo ALL=(ALL:ALL) ALL
```

### Display

Install [Xorg](https://wiki.debian.org/Xorg) by running:

```bash
# apt install xorg
```

This display manager will help you start your window manager later on. After installing it, you may have the `xrandr` command (if not, install it with `# apt install xrandr`). Use this command to list all connected monitors and their resolutions. You can set your monitors like this:

```bash
xrandr --output DP-1 --rotate left
xrandr --output DP-1 --left-of HDMI-1
```

In the above example, I'm setting my monitor `DP-1` to be left of my `HDMI-1` monitor and then setting it to be vertically oriented.

### GRUB

If you have GRUB installed and want to alter its resolution, you can use the command:

```bash
# nano /etc/default/grub
```

Modify the line where the resolution is set, for example:

```bash
GRUB_GFXMODE="1920x1080"
```

Make sure the resolution is supported by your monitor; otherwise, it may crash. Confirm this using `xrandr`. Finally, run `# update-grub` to save changes.

### Shell

To set your desired shell as the default one, first, confirm that it is installed by running:

```bash
$ cat /etc/shells
```

Afterward, you can do:

```bash
# chsh -s $(which zsh)
```

In the example provided above, I used zsh. Note that for this change to take effect, you may need to reboot.

### Audio

To set up audio, run:

```bash
# apt install alsa-utils pulseaudio playerctl
```

The last package will come in handy when switching audio media through key bindings (e.g., for Spotify). After installing those, you can run:

```bash
$ alsamixer
```

This will open an audio mixer where you can adjust your computer's volume. You may need to reboot your computer after installing the packages.

Finally, pulseaudio may cause some cracking or popping noises when leaving your computer idle for a couple of minutes. To fix this, run:

```bash
$ nano ~/.config/pulse/default.pa
```

Add the following lines to that file (create it if it doesn't exist):

```bash
.include /etc/pulse/default.pa
.nofail
unload-module module-suspend-on-idle
.fail
```