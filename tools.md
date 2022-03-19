# aircrack-ng
## introduction
Aircrack-ng is a complete suite of tools to assess WiFi network security.

All tools are command line which allows for heavy scripting. A lot of GUIs have taken advantage of this feature. It works primarily on Linux but also Windows, macOS, FreeBSD, OpenBSD, NetBSD, as well as Solaris and even eComStation 2.

It focuses on different areas of WiFi security:
- Monitoring: Packet capture and export of data to text files for further processing by third party tools.
- Attacking: Replay attacks, deauthentication, fake access points and others via packet injection.
- Testing: Checking WiFi cards and driver capabilities (capture and injection).
- Cracking: WEP and WPA PSK (WPA 1 and 2).

We also maintain patches for:
- Packet injection for Linux drivers
- HostAPd and Freeradius, called WPE (Wireless Pawn Edition) patches, to attack WPA Enterprise.

## links
- [download page for program and driver patches](https://www.aircrack-ng.org/doku.php?id=Main#download)
- [injection test to make sure drivers are patched](https://www.aircrack-ng.org/doku.php?id=injection_test)
- [tutorial: how to crack WPA/WPA2](https://www.aircrack-ng.org/doku.php?id=cracking_wpa)

## install
update apt package source and install available upgrades
`sudo apt-get update && sudo apt-get upgrade`

install aircrack-ng tools
`sudo apt-get install -y aircrack-ng`

## getting started
check for connected wireless interfaces
`iwconfig`

start `wlan0` interface
`airmon-ng start wlan0`

this command may return error: `command failed: unknown error 524`
it can be ignored (?)

kill running processes
`airmon-ng check kill`

listen to nearby devices
`airodump-ng wlan0mon`

# imagemadick
## about
ImageMagick is a suite of command-line utilities for modifying and working with images. ImageMagick can quickly perform operations on an image from a terminal, perform batch processing of many images, or be integrated into a bash script.

ImageMagick can perform a wide variety of operations. This guide will introduce you to ImageMagick’s syntax and basic operations and show you how to combine operations and perform batch processing of many images.

## install
`sudo apt-get install imagemagick`

## use
### convert
convert png to jpg
`convert image.png image.jpg`

specify compression level for jpeg images
`convert image.png -quality 95 image.jpg`
*1 <= level <= 100*

resize image
`convert image.png -resize 200x100 image.png`

force resize (disregards aspect ratio)
`convert image.png -resize 200x100! image.png`
*you can input height, width, or heightxwidth*

rotate image
`convert image.jpg -rotate 90 image-rotated.jpg`

apply effects, ex. charcoal, implode
`convert image.jpg -charcoal 2 image-charcoal.jpg`
*`charcoal` is the effect and `2` is the strength*

**these operations can be combined**
`convert image.png -resize 400x400 -rotate 180 -charcoal 4 -quality 95 image.jpg`

batch processing
`for file in *.png; do convert $file -rotate 90 rotated-$file; done`
*the makings of a meme virus payload?*

### identify
print image specific properties (format, colorspace, channel information etc.)
`identify -verbose image.png`

## links
- [how to geek article](https://www.howtogeek.com/109369/how-to-quickly-resize-convert-modify-images-from-the-linux-terminal/)

# xclip
## install
`sudo apt-get install xclip`

## links
- [a quick guide to .bashrc](https://www.marquette.edu/high-performance-computing/bashrc.php)

## use

### optional: alias in `~/.bashrc`
`~/.bashrc` stores your users bash profile.
1. backup `~/.bashrc`
```bash
mkdir backup
cp ~/.bashrc backup/bashrc.b
```
2. edit `~/.bashrc`
`nano ~/.bashrc`
append the following:
```bash
# xclip alias shortcuts
alias "cc=xclip -selection clipboard"
alias "ct=xclip"
alias "v=xclip -o"
```

*Note: you will need to reload your bash profile. (Restart terminal ez)* 

# gh - github helper
## install
```bash
# download gh source code, sign and install
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null
sudo apt update
sudo apt install gh
```

## use
cache github login credentials
```bash
gh auth login
```

## links
- [install on linux](https://github.com/cli/cli/blob/trunk/docs/install_linux.md)

# feh
## install
it comes on most base Linux distros, [download](https://feh.finalrewind.org/feh-3.8.tar.bz2) source if you want (v3.8)
## use

## links
- [opensource article](https://opensource.com/article/17/7/4-lightweight-image-viewers-linux-desktop)
- [developer site](https://feh.finalrewind.org/)

