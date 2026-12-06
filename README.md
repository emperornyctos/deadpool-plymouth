# deadpool plymouth theme (｡•̀ᴗ-)✧

a clean and lightweight boot splash for debian using gif frames.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4f50c48d-53b7-4e4e-9207-b9b32c6fb6bb" />

## features (ﾉ◕ヮ◕)ﾉ*:･ﾟ✧

- animated logo from gif frames
- dark background
- thin 2px red progress bar
- light on ram and boot time (12 fps)
- password prompt support for encrypted disks

## requirements (・ω・)b

```bash
sudo apt install plymouth plymouth-themes
```

## install on debian (•̀ᴗ•́)و

1. copy the theme folder:
```bash
sudo cp -r deadpool /usr/share/plymouth/themes/
```

2. make sure `quiet splash` is in `/etc/default/grub`:
```ini
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash"
```

3. update grub:
```bash
sudo update-grub
```

4. set the theme and rebuild initramfs:
```bash
sudo plymouth-set-default-theme -R deadpool
sudo update-initramfs -u -k all
```

## use your own gif (つ✧ω✧)つ

extract frames from any gif with ffmpeg:
```bash
ffmpeg -y -i logo.gif -vf "fps=12,scale=220:-1:flags=lanczos" -start_number 0 frame-%d.png
```

then update `frame_count` in `deadpool.script` and run `sudo update-initramfs -u -k all` again.
