# greetd configuration (login screen)

A modern, secure graphical login for the ACO desktop: [greetd](https://sr.ht/~kennylevinsen/greetd/) runs
[ReGreet](https://github.com/rharish101/ReGreet) inside the [cage](https://github.com/cage-kiosk/cage) kiosk compositor.
Same look as the desktop: generated ACO background, floating card, accent button, quiet reboot/power buttons.

```bash
sudo aco-greeter enable          # use the graphical login from the next boot (never done automatically)
sudo aco-greeter theme michael   # take light/dark, accent and overrides from a user's aco-theme
sudo aco-greeter background ~/Pictures/Wallpapers/my.jpg   # own image (--reset for the ACO one)
sudo aco-greeter customize       # copy config.toml, regreet.toml, style.css to /etc/aco-greetd to edit
aco-greeter status
```

## Security

- The greeter runs as the unprivileged `greeter` user; cage is started without `-s`, so the login screen offers no VT
  switching. greetd restarts the greeter if it exits.
- Authentication is plain PAM (`/etc/pam.d/greetd` → `system-local-login`), including Arch's `pam_faillock`
  (temporary lock after repeated wrong passwords). No autologin.
- The package ships files only below `/usr` and has no install scriptlet: it neither enables the service nor touches
  `/etc/greetd`. A drop-in (`greetd.service.d/aco.conf`) points greetd at this configuration and renders the theme
  (root-owned, `/var/lib/aco-greetd`, readable by the greeter) before each start when it is missing or outdated.

## Files

| Path | Purpose |
| --- | --- |
| `/usr/share/arch-dotfiles/greetd/{config.toml,regreet.toml,style.css}` | Defaults; copies in `/etc/aco-greetd/` win |
| `/usr/share/arch-dotfiles/greetd/aco-theme/theme.css.tpl` | Colours, fonts and rounding (rendered by aco-theme) |
| `/var/lib/aco-greetd/` | Rendered `theme.css` and `background` (generated or custom) |
| `/usr/bin/aco-greeter` | The command above; also the greetd start (`greetd`) and greeter session (`run`) |

Package: `aco-arch-dotfiles-greetd`. Dependencies: greetd, greetd-regreet, cage, librsvg, aco-theme, aco-wallpaper
(background template). Details: [PACKAGING.md](PACKAGING.md). [MIT licence](LICENSE).
