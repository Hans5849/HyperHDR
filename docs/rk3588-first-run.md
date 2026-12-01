# Orange Pi 5 Plus: first-run configuration (Debian 13 arm64)

> **Status: unmerged, unaccepted guidance** for the 2026-11-28/29 session (#84 H2).
> It has not been run on the board. Every step that touches the board is done
> and evidenced by the operator. The acceptance contract is #27, items F1–F10.

This guide takes a board from "candidate `.deb` downloaded" to "live preview,
LEDs driven over DDP, settings exported, rollback ready". It links the existing
procedures instead of repeating them:

- [Operator guide](rk3588-hardware-validation.md): backup, install, rollback, receiver facts.
- [Acceptance run](rk3588-acceptance-run.md) and [operator checklist](rk3588-operator-checklist.md): what is measured after first run.
- [Diagnostics](diagnostics.md): doctor check ids.
- [Colour patterns](rk3588-color-patterns.md): the `c2-layout` and `c5-edges` images.

Each step lists **Do**, **Expect** and **If not**. Keep all output in one
folder (`run=~/first-run-$(date +%Y%m%d); mkdir -p "$run"`). **Never paste
passwords, tokens, the WLED address with credentials, or the exported settings
file into an issue.**

Common variables, used by every step:

```sh
svc_user=$(id -un)                       # the account the service runs as
svc_home=$(getent passwd "$svc_user" | cut -d: -f6)
deb=~/HyperHDR-<version>-Linux-aarch64.deb   # the candidate package (H1 record)
run=~/first-run-$(date +%Y%m%d); mkdir -p "$run"
```

## 0. Back up first

**Do:** [Back up before installing](rk3588-hardware-validation.md#back-up-before-installing),
then check it as described at the end of [Roll back](rk3588-hardware-validation.md#roll-back).
The archive holds the settings database (password hash, API tokens); that
procedure creates it with mode `600`. Check it:
`sudo stat -c '%a %U' "$backup/hyperhdr-userdata.tgz"`.
**Expect:** `600 root` (if it shows anything wider, for example `644` from an
older copy of the procedure, run `sudo chmod 600 "$backup/hyperhdr-userdata.tgz"`
and check again); `$backup/installed.txt` names the current version; the saved `.deb`
reports the same `Version`; the archive lists `.hyperhdr/`.
**If not:** stop. Do not install a candidate without a rollback path.

## 1. Package integrity (F1)

**Do:**

```sh
# The H1 record gives the expected SHA-256. Put it in a check file:
echo "<sha256-from-H1>  $(basename "$deb")" > "$run/candidate.sha256"
( cd "$(dirname "$deb")" && sha256sum -c "$run/candidate.sha256" ) | tee "$run/install.txt"
[ "${PIPESTATUS[0]}" -eq 0 ] || echo "STOP: checksum mismatch, do not install"
dpkg-deb -f "$deb" Package Version Architecture | tee -a "$run/install.txt"
dpkg-deb -c "$deb" | grep -E ' \./usr/bin/hyperhdr$' | tee -a "$run/install.txt"
```

**Expect:** `sha256sum -c` prints `<file>: OK`; `Package: hyperhdr`,
`Architecture: arm64` and the `Version` in the H1 record; the listing contains
`./usr/bin/hyperhdr`.
**If not:** `FAILED` or a different version means the wrong or a corrupted file.
Download it again from the CI run named in H1 (artifacts expire after 7 days).
Never install a package whose checksum does not match.

## 2. Install and start the service (F2)

**Do:** follow [Install and run the service](rk3588-hardware-validation.md#install-and-run-the-service)
with `$deb`. Use `--allow-downgrades` only if `dpkg-query -W hyperhdr` shows a
version that sorts above the candidate (the one-off `24.0.0` case explained
there). Then:

```sh
sudo systemctl enable --now "hyperhdr@$svc_user"
```

**Now, before anything else (including the 5-minute wait below), do
[step 5](#5-authentication-straight-after-the-service-starts-f5).** Until the
admin password is changed, any LAN client can log in with the public default
password. If you can't do it at once, keep ports 8090 and 19444 reachable only
from your own client (for example a temporary firewall rule) until step 5 is done.
Then continue:

```sh
sleep 300
systemctl show "hyperhdr@$svc_user" -p ActiveState -p SubState -p NRestarts | tee -a "$run/install.txt"
pgrep -x hyperhdr | wc -l | tee -a "$run/install.txt"
hyperhdr --version | tee -a "$run/install.txt"
sha256sum /usr/bin/hyperhdr | tee -a "$run/install.txt"
```

**Expect:** `ActiveState=active`, `SubState=running`, `NRestarts=0` after five
minutes; exactly `1` process; `--version` shows the candidate commit; the binary
SHA-256 equals the `/usr/bin/hyperhdr` value in the H1 record.
**If not:** `journalctl -u "hyperhdr@$svc_user" -b | tail -50`. A missing
library shows up in doctor `bin.libraries` (step 3). A second process means
another instance (desktop autostart, a manual run) holds the ports: stop it.
If the service will not start, this is a stop condition: [roll back](#9-rollback-f10).

## 3. Doctor and service permissions (F2, F3)

The doctor is not in the package. Run it from a checkout of the candidate
commit (`git -C ~/HyperHDR checkout <candidate-sha>`):

```sh
cd ~/HyperHDR
scripts/diagnostics/hyperhdr-doctor.sh --user "$svc_user" | tee "$run/doctor.txt"
scripts/diagnostics/hyperhdr-doctor.sh --user "$svc_user" --json > "$run/doctor.json"; echo "exit $?"
id "$svc_user" | tee -a "$run/doctor.txt"
stat -c '%U %a %n' "$svc_home/.hyperhdr" | tee -a "$run/doctor.txt"
```

**Expect:** exit `0`. PASS for `pkg.installed`, `bin.version`, `bin.libraries`,
`pkg.version`, `svc.active`, `svc.restarts`, `proc.count`, `data.dir`,
`data.db` and `grp.video`. `id` lists `video`; `.hyperhdr` is owned by the
service user and its mode has no world-write bit (for example `755` or `700`,
not `777`). The service unit runs as `$svc_user`, not root, and nothing at
runtime needs `sudo`. `capture.signal` is WARN without a source: that is expected.
**If not:** each FAIL prints its fix. The usual ones:
`grp.video` → `sudo usermod -aG video "$svc_user"`, then restart the service;
`data.dir`/`data.db` owner → `sudo chown -R "$svc_user": "$svc_home/.hyperhdr"`.
Ids and expected values are in [diagnostics.md](diagnostics.md#checks).

## 4. Web interface (F4)

**Do:** from a LAN client, open `http://<board-address>:8090`.
On the board: `ss -ltnp | grep -E ':(8090|19444|19400)\b'`.
**Expect:** the HyperHDR login or overview page, **without** the warning *"WebUI
default password is set"* (step 5 was already done in step 2). Ports 8090, 19444 and 19400 are held by `hyperhdr`; doctor `net.webui`
and `net.port.*` PASS.
**If not:** a port held by another program is a doctor FAIL naming it. The web
UI and API are unencrypted HTTP: use them only on the local network, never
forwarded to the internet.

## 5. Authentication: straight after the service starts (F5)

Done from step 2, from one trusted LAN client, before any other setting.

**Do:**

1. Open `http://<board-address>:8090`. In the warning on the overview page, click **Change Password** (the old
   password is pre-filled with the default, `hyperhdr`). Set a new password and
   keep it in your password manager, not in session notes.
2. **Network Services**. The three API settings depend on each other
   (`BaseAPI::init`), and on an upgraded board their old values carry over, so
   check all three in this order:
   - **API Authentication** (`apiAuth`, default on) must be **on**. When it is
     off, `localApiAuth` is ignored.
   - **Local Admin API Authentication** (`localAdminAuth`, default on) must be
     **on**. When it is off, every local connection gets full admin access,
     whatever the other two say.
   - Then decide **Local API Authentication** (`localApiAuth`). Its code default
     is **off** (`AccessManager.cpp` reads it with default `false`). With the two
     settings above on, that means LAN clients can use the non-admin JSON API
     (colours, effects, server info) without a token, while admin actions still
     need the password. Turn it **on** unless a local client you use (for example
     a remote app without token support) needs it off. Save.
3. Write in the session notes the values of `apiAuth`, `localAdminAuth` and
   `localApiAuth`, and the reason for any that is off (SF-001). Do not write the
   password or any token.

**Expect:**
- The default-password warning is gone after reload; all three settings persist
  after `sudo systemctl restart "hyperhdr@$svc_user"`.
- **Enforcement check (required)**, from a second LAN host that has never logged
  in, with `localApiAuth` on:

  ```sh
  curl -s http://<board-address>:8090/json-rpc -H 'Content-Type: application/json' \
       -d '{"command":"serverinfo","tan":1}'
  printf '{"command":"serverinfo","tan":1}\n' | nc -w 2 <board-address> 19444
  ```

  Both replies contain `"success":false` and `"error":"No Authorization"`. Save
  them (they hold no secrets) as `auth-check.txt`. If `localApiAuth` is off by
  decision, run it anyway and record the reply with the reason.
**If not:** if the password dialog fails, do not continue configuring: a board
on the LAN with the default password is open to every client. Check the journal
for `AccessManager` errors. If the enforcement check returns server information
with `localApiAuth` on, the API is open: recheck the three settings, restart the
service, and record the result as a defect for SF-001 (#78) before continuing.

## 6. Native HDMI receiver and first preview (F6)

**Do:** **Video capturing** → device. Select the entry
`v4l2:snps_hdmirx@platform:fdee0000.hdmi_receiver`, **not** a `/dev/videoN` path
(the node number changes between boots; see
[Select the receiver by identity](rk3588-hardware-validation.md#select-the-receiver-by-identity)).
Save, then reboot once and check the selection is unchanged.
With the source at 1080p60 showing `docs/color-patterns/c2-layout-1920x1080.png`
full-screen ([prepare the source](rk3588-color-patterns.md#1-prepare-the-source)),
open the live preview.

**Expect:**
- Format BGR24 (`BGR3`), one plane (`v4l2-ctl -d "$RX" --get-fmt-video`, with `RX` from [Find the receiver node](rk3588-hardware-validation.md#find-the-receiver-node)).
- After the reboot, the identity still resolves and the preview starts without editing the device, even if the node number changed.
- One `RGB range evidence` line per start: `journalctl -u "hyperhdr@$svc_user" -b | grep -E "RGB range (evidence|mismatch)"`.
- With the source unplugged: the `no signal:` / `capture paused, checking every ...` lines from [Expected log lines](rk3588-hardware-validation.md#expected-log-lines), and no error loop.

**If not:** a missing identity in the list means the receiver is not
enumerated (`v4l2-ctl --list-devices`). HyperHDR then waits for the identity
and does not switch to another camera; check the cable and `power_present`. A
wrong picture is not fixed here: record it for steps 5 (C1/C2) of the
[acceptance run](rk3588-acceptance-run.md#5-orientation-channel-order-and-rgb-range-).

## 7. DDP output to WLED and the LED layout (F7, F8)

**Before changing anything, back up WLED:** open `http://<wled-address>/cfg.json`
in a browser and save it off-board (it can contain Wi-Fi credentials: never
attach it publicly). Record the WLED version from `/json/info`.

**WLED side:** Config → Sync Interfaces → Realtime: **Receive UDP realtime** on;
Config → LED Preferences: the LED count equals the real strip length; note the
brightness limiter (current limit) setting. Save in WLED.

**HyperHDR side, LED Hardware → LED Controller:**

| Field | Value |
|---|---|
| Controller type | **`ddp`** (DDP, UDP port 4048). The `wled` type is a different protocol (WLED realtime UDP on 21324), not DDP: see [DDP or the `wled` driver](led-output-stats.md#wled-ddp-or-the-wled-driver) |
| Target IP | The WLED address |
| Port | `4048` |
| Hardware LED count | Exactly the WLED segment length |
| Refresh / latch | Leave the defaults for the first run; record the values used |

**LED Hardware → LED Layout:** enter the LEDs per edge (top, right, bottom,
left), the input position (start corner), the direction (**Reverse direction**
if the strip runs counter-clockwise) and any gaps (**Corner Gap**, **Edge Gap**,
**Gap position/length**). Save.

**Expect:**
- Doctor with `--led-host <wled-address>`: `led.ping` and `led.wled` PASS.
- Every LED responds to a solid colour.
- With `docs/color-patterns/c5-edges-1920x1080.png` on the source, each edge's LEDs show that edge's colour ([C5 procedure](rk3588-color-patterns.md#6-c5-led-output-a-correct-preview-doesnt-validate-the-leds)).
- Checklist A8: packets on `udp port 4048`.

**If not:** no LEDs → realtime receive off in WLED, a wrong IP, or the `wled`
type selected by mistake (packets on 21324, not 4048). LEDs shifted or mirrored
→ the start corner or the direction is wrong. **A layout mismatch is a defect
to record (#10), not something to hide by editing this guide.**

## 8. Export the settings (F9)

**Do:** **General settings** → Import/Export Configuration → **Export**. Then
make the archive copy:

```sh
sudo systemctl stop "hyperhdr@$svc_user"
sudo sh -c 'umask 077; tar -C "$1" -czpf "$2" .hyperhdr' sh "$svc_home" ~/hyperhdr-userdata-firstrun.tgz
sudo systemctl start "hyperhdr@$svc_user"
sudo chown "$(id -un):" ~/hyperhdr-userdata-firstrun.tgz   # yours, still mode 600
stat -c '%a %U' ~/hyperhdr-userdata-firstrun.tgz       # expect: 600 <your user>
chmod 600 <exported-settings-file>
sha256sum <exported-settings-file> ~/hyperhdr-userdata-firstrun.tgz
# Off-board copy that keeps mode 600 (-p preserves it), into a private directory:
scp -p ~/hyperhdr-userdata-firstrun.tgz <exported-settings-file> <you>@<other-host>:<private-dir>/
```

**Expect:** both files mode `600` (`-rw-------`), saved **off-board**, their SHA-256 in the session notes.
**If not:** `Permission denied` on `sha256sum` or `scp` means the `chown` line
was skipped: run it, then repeat. A mode other than `600` (on the board or the
copy): `chmod 600` the file and check again. An export that fails or is empty is
a defect for #27. The files may contain the WLED address and settings: never
attach them to an issue.

## 9. Rollback (F10)

**Do:** rehearse [Roll back](rk3588-hardware-validation.md#roll-back) (session
step P12), or record that it is deferred and why. After a rollback:

```sh
dpkg-query -W hyperhdr; hyperhdr --version; sha256sum /usr/bin/hyperhdr
systemctl is-active "hyperhdr@$svc_user"
```

**Expect:** version and binary SHA-256 equal the values in `$backup/installed.txt`;
the service is `active`. Save the output as `rollback.txt`.
**If not:** restore the userdata archive again and check its ownership
(`stat -c %U "$svc_home/.hyperhdr"`); re-run step 3's doctor.

## Evidence for #27

| Item | File (in `$run`) | Goes to |
|---|---|---|
| F1, F2 | `install.txt` | #27 |
| F2, F3 | `doctor.txt`, `doctor.json` | #27 |
| F4 | web UI screenshot | #27 |
| F5 | session notes: `apiAuth`, `localAdminAuth`, `localApiAuth` values and reasons (no secrets); `auth-check.txt` | #27 |
| F6 | journal excerpt, screenshot after reboot | #11 |
| F7, F8 | LED photos, `doctor.json` with `--led-host` | #8, #10 |
| F9 | SHA-256 values only | #27 |
| F10 | `rollback.txt`, or the deferral reason | #27 |
