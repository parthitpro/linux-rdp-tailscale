# linux-rdp-tailscale

A fresh **Ubuntu 24.04 XFCE** desktop on a GitHub Actions runner, reachable with
any RDP client over **Tailscale**. No per-run browser link — just click
**Run workflow**.

## Login

| Field | Value |
|---|---|
| Username | `abc` |
| Password | `123` |

The xrdp login box is **pre-filled** with these values, so you normally just
press **OK** (the box itself is xrdp's own login screen and always looks old;
it appears before your desktop starts).

## One-time setup

1. Create a free [Tailscale](https://login.tailscale.com) account.
2. In the Tailscale admin console: **Settings → Keys → Generate auth key**.
   - **Reusable:** on (so every run can use it)
   - **Ephemeral:** your choice (ephemeral nodes disappear when the run ends)
   - Copy the key (`tskey-auth-...`).
3. In this repo: **Settings → Secrets and variables → Actions → New repository secret**
   - Name: `TAILSCALE_AUTHKEY`
   - Value: the key from step 2.

## Run

1. **Actions → Ubuntu 24.04 Desktop over Tailscale (RDP) → Run workflow.**
2. Wait ~3–4 minutes. Open the run summary; it shows:
   - **RDP address** `100.x.x.x:3389`
   - **Username** `abc`
   - **Password** `123`
   (the same values are also committed to `connection.txt`)
3. On your own device, install Tailscale and log in with the same account.
4. Connect with an RDP client:
   - Windows: `mstsc` → `100.x.x.x:3389`
   - macOS: Microsoft Remote Desktop
   - Linux: `xfreerdp /v:100.x.x.x:3389 /u:abc`
   - Accept the self-signed certificate warning.
5. You land directly in the Ubuntu 24.04 XFCE desktop (Yaru-dark, left dock,
   top bar with 12-hour IST clock, Noble Numbat wallpaper).

## Notes

- Port 3389 is **not** exposed publicly; it is only reachable inside your
  Tailscale tailnet.
- The runner lives for up to ~5h50m per run. Stop the workflow to end it early.
- If you reuse a hostname, Tailscale may add `-1`, `-2`, … — always use the
  address printed in the run summary or in `connection.txt`.
- The password is set in `.github/workflows/rdp.yml`
  (`echo 'abc:123' | sudo chpasswd` and the xrdp pre-fill).
- `abc` has passwordless sudo.
