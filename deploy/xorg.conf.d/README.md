# Xorg config for the Pi's SPI TFT panel

These files belong in `/etc/X11/xorg.conf.d/` on the Raspberry Pi (requires `sudo`). They are not
picked up automatically from this repo — copy them over manually (or via a deploy script) and reboot
(or restart the X session) for changes to take effect.

```bash
sudo cp deploy/xorg.conf.d/*.conf /etc/X11/xorg.conf.d/
sudo reboot
```

## 99-no-dpms.conf

Fixes the display freezing ~10 minutes after start (until the touchscreen was tapped), seen on a
fresh Debian Trixie install. X's DPMS `Standby` timeout (default 600s) was firing, and since this
panel can't actually signal power state (`FBIOBLANK: Invalid argument` in the Xorg log), X just
stopped repainting instead of truly blanking — the backlight stayed on showing a stale frame. Any
touch generated an input event that woke DPMS and forced one repaint, which looked like "it only
updates when I touch it." Zeroing all four timeouts prevents DPMS from ever auto-triggering.

## 99-fbdev-tft.conf

Forces the `fbdev` X driver to write directly into `/dev/fb1` (the panel's real framebuffer) instead
of using its `ShadowFB` mode. Not confirmed to be the cause of any observed bug on its own, but kept
since the panel's own `fbtft`/`fb_ili9486` kernel driver already handles flushing to the SPI bus on
its own timer (`fps=` module option), so writing directly avoids an unnecessary extra buffering layer.
