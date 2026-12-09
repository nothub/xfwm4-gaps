This builds xfwm4 .deb packages with a [gaps patch by Joel Carnat](https://gitlab.xfce.org/xfce/xfwm4/-/issues/707).

---

Install .deb package:
```
sudo apt install --reinstall ./xfwm4_*_amd64.deb
```

---

The patch adds 4 options:
  - `gaps_inner` (`int`, default `4`)
  - `gaps_outer` (`int`, default `8`)
  - `gaps_maxed` (`bool`, default `true`)
  - `tile_ratio` (`int`, default `50`)

Change them in xfce4-settings-editor or with:
```
xfconf-query -c xfwm4 -p /general/gaps_inner -s 8
xfconf-query -c xfwm4 -p /general/gaps_outer -s 16
xfconf-query -c xfwm4 -p /general/gaps_maxed -s false
xfconf-query -c xfwm4 -p /general/tile_ratio -s 67
```
