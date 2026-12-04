# Troubleshooting

[← README](../README.md) · Last updated: 2026-12-03

Problems hit so far, newest first. Add new ones at the top with symptom → cause → fix.

## NFS / EFS mount: `mount program didn't pass remote address`

- **Symptom:** `sudo mount -t nfs4 ... 10.0.30.207:/ ./data` → `fsconfig() failed: NFS: mount program didn't pass remote address`.
- **Cause:** `nfs-utils` wasn't installed, so there was no `mount.nfs4` helper. `mount` passed the options straight to
  the kernel, which needs the helper to add the server address (`addr=`).
- **Fix:** `nfs-utils` in `packages.yaml` ([tools](tools.md#nfs-mounts-aws-efs)). The same mount command works once it's installed.

## `chezmoi apply` wipes hand-added `Host` entries in `~/.ssh/config`

- **Symptom:** work/EC2 hosts added to `~/.ssh/config` disappear (or `chezmoi status` shows `MM .ssh/config`).
- **Cause:** the whole file was managed (`private_config`), so apply wrote back only the repo's git-hosts block. A
  first `modify_` attempt printed the block and then the whole current file, so the block was in it twice.
- **Fix:** `private_dot_ssh/modify_private_config` replaces only the block between the `# >>> chezmoi: git hosts` markers
  and passes every other line through ([tools](tools.md#ssh-agent-git-lazygit)). Tested on an empty file, the old
  whole-file version and the live 33-host file; running it twice gives the same output.

## Nested tmux (ssh) ignores `C-b C-b`

- **Symptom:** in tmux on a server (default prefix `C-b`), run from inside the local tmux, `C-b C-b <key>` does nothing.
- **Cause:** locally `C-b` is only the second prefix (`prefix2`); the main one is `C-Space`. After the local prefix, `C-b`
  had no binding, so it was swallowed. (`send-prefix` alone would send `C-Space`, which the server's tmux ignores.)
- **Fix:** `bind C-b send-keys C-b` in `tmux.conf` ([tools](tools.md#tmux-configtmuxtmuxconf)). Verified with a
  throwaway nested pair, with tmux-sensible loaded: `C-b C-b c` opens a window in the inner tmux only.
- **Came back after a reboot (2026-10-28):** the first fix was `bind C-b send-prefix -2`. tmux-sensible runs after
  `tmux.conf` and unbinds `C-b` if its binding looks like tmux's default (`C-b` + `send-prefix…`), and that pattern
  matched. It only seemed to work because the binding had also been added by hand in the running tmux. `send-keys C-b`
  does the same and doesn't match. Test nested setups with the plugins loaded (and `env -u TMUX` for the inner tmux).

## Horizontal scroll (MX Master thumb wheel, Shift+wheel) does nothing (Try Omarchy)

- **Symptom:** the thumb wheel doesn't scroll sideways, and Shift+wheel doesn't either. The normal wheel works.
- **Cause:** the Mac app never forwards horizontal scroll to the VM. The guest mouse (`QEMU Virtio Tablet`) advertises
  `REL_HWHEEL`, but a GTK test window (2026-10-21) got 16 vertical events and **zero** for the thumb wheel or
  Shift+wheel. macOS itself turns Shift+wheel into a horizontal scroll, so it's dropped the same way. No guest
  binding eats them either (`hyprctl binds`: nothing on `mouse_left`/`mouse_right`).
- **Fix:** a Try Omarchy (Mac app) fix for the real thing. Workaround on VMs: **Alt + wheel** scrolls sideways
  ([desktop](desktop.md#sideways-scrolling-vm)). On machines where the mouse is plugged
  into Linux directly (the desktop), libinput passes horizontal scroll through. Shift+wheel there is up to each app:
  browsers, Electron and GTK/Qt apps scroll sideways, terminals don't.

## Spotify web app won't play

- **Symptom:** the Spotify web app opens, but pressing play does nothing. Other sound works.
- **Cause:** not audio. Spotify needs the Widevine DRM module and Brave (which runs the web app) never opted in, so it
  never downloaded it.
- **Fix:** `brave.widevine_opted_in` set by chezmoi; apply with Brave closed, then restart Brave
  ([desktop](desktop.md#spotify-and-drm-sites)).

## Mullvad stuck after VM startup or Mac sleep; work VPN needs bringing up by hand

- **Symptom:** after starting or waking the VM, Mullvad shows connected or keeps reconnecting but nothing loads;
  restarting the app, reconnecting and `nmcli connection up work` fixed it.
- **Cause:** the VM network has no working IPv6, but Mullvad (IP protocol _any_) sometimes picked a relay's IPv6
  address: `Timeout while negotiating ephemeral peer`, `rx_bytes: 0`. `work` has `autoconnect no` (it must come up after
  Mullvad), so it always needed a manual `up`.
- **Fix:** Mullvad pinned to IPv4 relays on VMs, and `vpn-up` (then run at login on VMs) waits for Mullvad to pass
  traffic, then brings up `work`. Run `vpn-up` by hand if it happens again ([tools](tools.md#vpns-on-the-vms)).
- **Since 2026-12-03** the VMs don't run either VPN themselves (the Mac does), so this only applies to the `vpn-up`
  fallback.

## Screen share is black (VM)

- **Symptom:** Vesktop's share picker works, but the stream is black. Same in browsers.
- **Cause:** virtio-gpu lacks DRM format modifiers, so the Hyprland portal and Chromium loop on DMA-BUF format
  negotiation (`Incompatible formats, renegotiate stream`) and no frame arrives.
- **Fix:** `screencopy:force_shm = true` in `xdph.conf` on VMs, then restart the portal
  ([desktop](desktop.md#screen-sharing)).

## Discord (Vesktop) voice stuck on "DTLS connecting"

- **Symptom:** joining a voice channel never gets past "DTLS connecting", with Mullvad connected or disconnected.
- **Cause:** not our firewall or routing (Discord's servers, UDP and DNS all checked fine). A Vesktop/Chromium bug on Linux
  with several network interfaces (VPNs, Docker bridges).
- **Fix:** Vesktop's WebRTC IP handling policy `default_public_and_private_interfaces`, set by chezmoi
  ([desktop](desktop.md#discord-voice-calls)).

## tmux: restored windows have the wrong size on another monitor

- **Symptom:** after continuum restores sessions (or switching to a PC with a different monitor), old windows and panes
  have the previous screen's size and layout; only new windows fit.
- **Cause:** `aggressive-resize on` resizes a window only while a screen shows it. Restored windows keep the size they
  were saved at until something resizes them.
- **Fix:** `~/.config/tmux/fit-windows.sh` fits every window in the session on attach, session switch, terminal resize
  and after a restore; `prefix F` runs it by hand ([tools](tools.md#tmux-configtmuxtmuxconf)).

## Service can't reach Postgres/Redis on `localhost`, only on `0.0.0.0`

- **Symptom:** a Node service with host `localhost` gets `ECONNREFUSED ::1:5432`; host `0.0.0.0` or `127.0.0.1` works.
- **Cause:** `/etc/hosts` maps `localhost` to `127.0.0.1` and `::1`, and Node (17+) connects to `::1` first. The
  containers were only published on `127.0.0.1`.
- **Fix:** `pg-local` / `redis-local` also publish on `[::1]` and re-create older containers (data kept in the volumes).
  See [tools](tools.md#postgresql).

## App can't listen on port 80 ("EACCES" / permission denied)

- **Symptom:** a Node app with port 80 in its `.env` (`Professional/account`, `TRAVELLING_PORT=80`) fails to start on
  the VM; it ran fine on the Mac.
- **Cause:** Linux reserves ports below 1024 for root (`net.ipv4.ip_unprivileged_port_start = 1024`); macOS doesn't.
  Not the firewall: UFW doesn't filter `localhost`.
- **Fix:** `run_onchange_after_66-unprivileged-ports` sets the limit to 80 ([tools](tools.md#ports-below-1024)).

## Docker: published ports refuse connections, containers have no internet (Mullvad on)

- **Symptom:** `psql -h localhost -p 5432` gets "server closed the connection unexpectedly", even though `docker logs`
  shows the server ready. `docker run … wget https://…` fails.
- **Cause:** the Mullvad app is connected with local network sharing off. Its firewall drops traffic to private ranges,
  and Docker's bridge (`172.17.0.0/16`) is one. `docker-proxy` accepts on `127.0.0.1`, but can't reach the container.
- **Fix:** `run_onchange_after_56-docker-mullvad` marks VM ↔ container traffic with Mullvad's firewall mark and clamps
  TCP MSS ([tools](tools.md#docker-and-mullvad)).
- **Don't mark container → internet traffic.** The first version did, and container requests timed out (2 of 6
  worked). Mullvad's nat drops marked packets leaving through the tunnel, and its prerouting routes marked packets
  around the tunnel. Unmarked, Mullvad's forward chain lets them through the tunnel as intended.
- **Check:** `mullvad lan get` → block (expected). `docker run --rm alpine wget -qO- https://am.i.mullvad.net/connected`.

## Workspace import: GitLab repos "import forever", none arrive

- **Symptom:** `import-workspace.sh` printed `cloning …` for every repo. Personal (GitHub) repos arrived; the work
  GitLab repos never did, and nothing seemed to happen for a long time.
- **Causes:**
  - `~/.ssh/config` only named `id_ed25519` (personal). The GitLab key `id_gitlab_ed25519` wasn't in the config or
    the agent at the time, so every `git@gitlab.com` clone got `Permission denied (publickey)` within seconds.
  - The old script showed results only after **every** job was done. A 30-minute QEMU clone, then the 11.5 GB
    extras unpack (no progress output), made the failures look like a hang. The run was stopped during the unpack,
    so patches were never applied, and a re-run would have skipped the half-restored repos.
- **Fix:** `Host gitlab.com` → `IdentityFile ~/.ssh/id_gitlab_ed25519`, `IdentitiesOnly yes`
  ([tools](tools.md#ssh-agent-git-lazygit)). The import script now checks SSH access before cloning, never waits on
  a prompt, prints each result as it finishes, shows unpack progress, clones parents before nested repos, and
  resumes unfinished repos ([machines](machines.md#moving-the-mac-workspace)).
- **Check:** `ssh -T git@gitlab.com` → "Welcome to GitLab, @…", also with `SSH_AUTH_SOCK=` (no agent).

## Terminal opacity flips again after an Omarchy update (VM)

- **Symptom:** after an Omarchy update or reinstall on a VM, terminals flip between 0.90 and opaque again on tmux pane
  switches, even though `hypr/looknfeel.lua` matches terminals by class.
- **Cause:** Omarchy turns on *Appearance → Window Opacity → Opaque* on VMs (install script `vm-no-animations.sh` and
  migration `1791705142.sh`). It writes `~/.local/state/omarchy/toggles/hypr/window-opaque.lua`, which loads **after**
  `looknfeel.lua` and sets the `transparent-window` tag to `1 1`. It's tag-matched, so it only wins every other rule
  re-evaluation (same Hyprland behaviour as the entry below).
- **Fix:** `omarchy hyprland window transparency transparent` (Omarchy's default mode). `run_onchange_after_42-window-transparency`
  does this on apply when the mode is `opaque`. Don't pick *Opaque Windows* or *Glassy Windows* in the menu.
- **Check:** `omarchy hyprland window transparency` → `transparent`; `hyprctl getprop active opacity` → `0.9`, also after a
  few `tmux rename-window x` (each changes foot's title).

## Work WireGuard flaky/broken while the Mullvad app is connected

- **Symptoms:** work IPs time out or are slow; `ip -s link show work` shows TX errors and drops; DNS lookups stall.
- **Causes (three):**
  - Mullvad's firewall drops packets leaving through a non-Mullvad interface.
  - MTU: `work` was 1420 inside Mullvad's 1380.
  - DNS: the config's `DNS = 1.1.1.1` made `work` a catch-all DNS route, and Mullvad blocks DNS to non-Mullvad servers.
- **Fix:** see [tools](tools.md#work-vpn-alongside-mullvad):
  - an NM dispatcher adds Mullvad's split-tunnel marks for `oifname "work"`;
  - `wireguard.mtu 1280`;
  - clear the work connection's DNS.
- **Routing was already right:** work routes win via Mullvad's `suppress_prefixlength 0` rule, and the work endpoint goes
  through Mullvad.

## VM: audio delay on the Bluetooth headset

- **Cause:** mostly unavoidable. Bluetooth on the Mac adds ~150–250 ms, and the headset is connected to the Mac, not the
  VM. On top of that, Try Omarchy pins PipeWire's quantum at 4096 frames (~85 ms per cycle) to avoid dropouts from the
  emulated HDA card.
- **Fix:** `99-vm-audio-latency.conf` halves the quantum to 2048 (~43 ms). See [desktop](desktop.md#audio-latency-try-omarchy-vm).
  If audio starts crackling or dropping, raise it again.

## AUR install: `PGP keys need importing … keyserver receive failed: No route to host`

- **Seen:** installing `mullvad-vpn-bin` with yay on the Try Omarchy VM (2026-10-19). The workaround that day was
  `--keyserver hkp://keys.openpgp.org`.
- **Cause:** IPv6 doesn't work in the VM. QEMU's user-mode network gives the guest an IPv6 route (`via fe80::2`, address
  `fec0::…`), but IPv6 traffic never leaves the host: `curl -6 https://keyserver.ubuntu.com` fails with exit 7, while
  `curl -4` works. Keyservers publish IPv6 addresses, and `dirmngr` (which imports PGP keys for makepkg/yay) doesn't
  fall back to IPv4 the way browsers and curl do. When it picks an IPv6 address, the import fails.
  - Not caused by our DNS-over-TLS change: that only changes which DNS server answers, and the answers include IPv6
    addresses either way.
  - Confirmed by forcing dirmngr to IPv6 only (`disable-ipv4`) → "No keyserver available".
  - It's intermittent: 6/6 fetches worked while Mullvad was connected.
- **Fix:** `disable-ipv6` in `~/.gnupg/dirmngr.conf` on VMs (`private_dot_gnupg/dirmngr.conf.tmpl`). Then
  `gpgconf --kill dirmngr`.
- **If it still fails:** `gpg --keyserver hkps://keys.openpgp.org --recv-keys <fingerprint>`, then re-run yay.

## Terminal opacity flips between transparent and opaque

- **Symptom:** a terminal is sometimes 0.90 and sometimes fully opaque, changing on tmux pane switches or after a command.
- **Cause:** Hyprland re-evaluates window rules when a window's title changes. tmux `set-titles` and the shell prompt
  change it constantly. The terminal opacity rule matched Omarchy's `terminal` tag, which another rule sets (a dynamic
  tag). On re-evaluation the tag-matched rule only applied **every other time**, while the catch-all
  `".*" → opacity 1 1` always applied. Reproduced: consecutive title changes gave 0.9 → 1 → 0.9.
- **Fix:** match terminals by class (`terminal_classes` in `hypr/looknfeel.lua`). The class never changes for a window.
  It stayed at 0.9 / 0.85 over 6 title changes.
- **Check:** `hyprctl getprop active opacity`; change the title with `printf '\033]2;x\007'` a few times and re-check.
- **General rule:** don't key rules that must hold all the time (opacity etc.) on tags set by other rules.

## git / lazygit asks for the SSH passphrase on every commit, pull or push

- **Cause:** no SSH agent was running (`SSH_AUTH_SOCK` empty), so every ssh use decrypted the key from scratch.
  Omarchy runs gnome-keyring without its SSH part, and OpenSSH's `ssh-agent.socket` was disabled.
- **Fix:** enable the systemd user `ssh-agent.socket`, set `SSH_AUTH_SOCK`, and add `AddKeysToAgent yes` (see [tools](tools.md#ssh-agent-git-lazygit)).
- **Check:** `echo $SSH_AUTH_SOCK` → `/run/user/1000/ssh-agent.socket`; `ssh-add -l` lists the key; `systemctl --user status ssh-agent.socket`.
- **Still asked in an app opened from the launcher:** log out and back in once, so `environment.d` reaches the session.

## tmux: `prefix q` (reload) and `prefix ?` (keybindings) do nothing

- **Symptom:** neither key does anything after the Mac config was merged in (commit `5451dbb`).
- **Cause:** while the file was being edited, the `# Config and help` comment and the two `bind` lines below it were joined
  onto one line. The whole line became a comment, so tmux never created either binding.
- **Fix:** restored the three lines from the stock Omarchy version (`git show d48feab:dot_config/tmux/tmux.conf`).
- **Check:** `tmux list-keys -T prefix q` and `tmux list-keys -T prefix '?'` both print a binding.
  `git diff d48feab -- dot_config/tmux/tmux.conf` should only show lines added at the bottom.

## Discord goes Idle while AFK; keep-presence doesn't work

- **Symptom:** after ~10 min without input, Discord (Vesktop) shows Idle. [keep-presence](https://github.com/carrot69/keep-presence) does nothing on Wayland.
- **Cause:** keep-presence fakes input via X11 libraries, which can't inject input on Wayland. Discord's client idles itself after 10 min.
- **Fix:** Vencord's CustomIdle plugin with `idleTimeout: 0`, set by the `modify_settings.json` script. The screen still locks
  normally. See [desktop](desktop.md#discord-presence-vesktop--customidle).
- **Check:** `jq .plugins.CustomIdle ~/.config/vesktop/settings/settings.json` → `enabled: true, idleTimeout: 0`; restart Vesktop after changing it.

## VM: slow downloads, apps slow to start (Discord, fast.com)

- **Symptom:** fast.com takes ~10 s to start, then reaches ~200 Mb/s. Discord/Vesktop is sluggish. pacman crawls.
- **Cause 1:** ~5% of UDP DNS packets lost (QEMU NAT plus the host network; the Mac itself lost ~2.5%). Each loss costs a 3–5 s retry.
- **Cause 2:** the geo redirect `mirror.archlinuxarm.org` sent the VM to `nj.us` (~40 KB/s from Hong Kong).
- **Fix:** `run_onchange_before_05-vm-network` → DNS over TLS + `ca.us`/`tw2` mirrors. Afterwards: 0/180 slow lookups, mirror ~1.25 MB/s.
- **Check:** `resolvectl status` (Global shows `+DNSOverTLS`, link shows `Default Route: no`); `grep ^Server /etc/pacman.d/mirrorlist`.
- **Undo:** remove `/etc/systemd/resolved.conf.d/10-dns-over-tls.conf`, run
  `nmcli con mod "<con>" ipv4.ignore-auto-dns no ipv6.ignore-auto-dns no`, then restart `systemd-resolved`.

## nvim: `<leader>gg` does nothing

- **Cause:** LazyVim only creates the lazygit mappings when `lazygit` is executable.
- **Fix:** `lazygit` is in `packages.yaml`, so it's installed on every machine.

## Terminal: Ctrl+Shift+C stops copying

- **Seen once on the VM.** Config and keys were fine; a restart fixed it.
- **If it recurs:** `systemctl --user restart omarchy-native-clipboard-bridge`, or open a new terminal.

## chezmoi: `MM` on a file / apply would delete lines

- **Cause:** the live file was edited after it was added.
- **Fix:** `chezmoi diff <file>`, then `re-add` (keep live) or `merge`. Never re-add a file that contains secrets;
  move them to `~/.bashrc.local` first.
