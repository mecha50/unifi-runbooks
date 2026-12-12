# Migrate from UniFi Network Server to UniFi OS Server 6.0.24

Written 13 Dec 2026 from Ubiquiti's documentation and published user reports.

Placeholders: `<OLD_IP>`, `<NEW_IP>`, `<FQDN>`, `<DEVICE_SSH_USER>`.

This covers a self-hosted Network Server (also called Network Application or "controller")
on Linux. It does not cover moving to or from a Cloud Gateway or CloudKey.

## 1. Choose a path

| Path | Devices keep informing to | Rollback |
|---|---|---|
| **A. New server, same hostname (recommended)** | `<FQDN>`, after you move the DNS record | Point DNS back |
| **B. New server, new address** | `<NEW_IP>`, which you must set | Set the old address again |
| **C. Same server** | The same address | Restore the snapshot |

Use A or B if you can: the old server stays intact.

## 2. Before you start

- [ ] Check [the latest release](https://ui.com/download/releases/unifi-os-server). This guide targets 6.0.24.
- [ ] The host meets section 1 of the [install guide](unifi-os-server.md).
- [ ] Note the old Network version. The new Network app must be the same version or newer.
- [ ] Record device counts (total, online, offline) and screenshot the device list.
      Devices already offline will not fix themselves by migrating.
- [ ] Note networks, WLANs, port profiles, firewall rules and guest portal settings.
- [ ] Copy the device SSH credentials: **Devices > Device Updates & Settings > Device SSH Settings**.
- [ ] Find out how devices locate the server: IP address, hostname, DNS `unifi` record or DHCP option 43.
      On a device (over SSH), run `info` and read the status line.
- [ ] Check that **Override Inform Host** is not set to a value you are about to retire.
- [ ] Schedule a window. Avoid the days before a live event.

## 3. Back up the old server

1. Open **Settings > Control Plane > Backups** (older versions: **Settings > System > Backups**).
2. Download the Network backup (`.unf`) and copy it off the server.
3. Snapshot the old server or VM.

Verify the file:

```bash
ls -lh <BACKUP>.unf        # not zero, and a plausible size
sha256sum <BACKUP>.unf     # compare after every copy
```

One hosting provider [reports](https://help.cloudunifi.com/unifi/migrate-unifi-network-application-to-unifi-os-server/)
that UniFi OS Server rejects uploads over 1 GB. If yours is larger, shorten data retention and back up again.

## 4. Install UniFi OS Server

**Path C only:** stop the old server first, so it frees the ports.

```bash
sudo systemctl disable --now unifi
sudo ss -tulnp | grep -E ':(8080|8443|8880|8843|3478|10001)\b'   # expect no output
```

Then follow sections 2 to 4 of the [install guide](unifi-os-server.md).

Before `ufw enable`, make sure your current SSH port is allowed, or you can lock yourself out.

On Linux, don't count on automatic migration. Ubiquiti's
[self-hosting article](https://help.ui.com/hc/en-us/articles/34210126298775-Self-Hosting-UniFi)
says the installer offers it on Windows and macOS only. Keep your `.unf` either way.

Verify:

```bash
systemctl is-active uosserver
uosserver version                               # 6.0.24 or newer
uosserver status                                # (healthy)
sudo ss -tlnp | grep -E ':(8080|11443)\b'       # both listening
```

From a machine on a device network:

```bash
nc -vz <NEW_IP> 8080
curl -sI http://<NEW_IP>:8080/inform | head -1  # any HTTP reply proves the path; 400 is normal
```

## 5. Restore

1. Finish the setup wizard at `https://<NEW_IP>:11443`.
2. Update the Network app to the latest version.
3. In the Network app, go to **Settings > Control Plane > Backups** and restore the `.unf`.
4. Wait for the restart, then sign in again. Restored accounts may differ from the ones made in the wizard.

Verify before touching any device:

- [ ] Device total matches section 2. Devices showing offline is expected at this stage.
- [ ] Networks, WLANs, port profiles and firewall rules are present.
- [ ] There is no unexpected extra or empty site.
- [ ] Admin accounts and MFA work.
- [ ] **Override Inform Host** is empty or points to the new server, not the old one.

To move only one site of several, use **Export Site** on the old server and **Import Site**
on the new one instead of restoring the whole backup.

## 6. Move the devices

Move **one non-critical device first**. Continue only when it shows online.

- **Path A:** point `<FQDN>` at `<NEW_IP>`, then stop the old server (`sudo systemctl stop unifi`).
  Check with `getent hosts <FQDN>` from a device network.
- **Path B:** on the **old** server, turn on **Override Inform Host** and enter `<NEW_IP>`.
  Leave it running until the devices have moved.
- **Path C:** nothing to change if the address is the same.

For a device that does not move, SSH to it:

```bash
ssh <DEVICE_SSH_USER>@<DEVICE_IP>
info                                         # current inform URL and status
set-inform http://<NEW_IP>:8080/inform       # or http://<FQDN>:8080/inform
info                                         # expect: Connected
```

Do not factory reset or "Forget" a device to move it until the steps above have failed.
"Forget" on a server the device is still connected to resets the device.

## 7. Verify

- [ ] Online count matches the count from section 2.
- [ ] No device is stuck on Adopting, Offline or Managed by Another Console.
- [ ] A wired and a wireless client on each VLAN get an address and reach the internet.
- [ ] Guest portal loads, if used (it now uses port 8444 instead of 8843).
- [ ] A test config change provisions to one device.
- [ ] Reboot the server: it comes back healthy and devices reconnect.
- [ ] Automatic backups are turned on. Check this even if they were on before.
- [ ] Download a backup from the new server and copy it off the server.
- [ ] Check the device list again an hour later, and the next day.

Then set up the certificate (section 5 of the [install guide](unifi-os-server.md)).

## 8. Rollback

1. Stop the new server: `sudo systemctl stop uosserver`.
2. **Path A:** point DNS back and start the old server.
   **Path B:** start the old server and run `set-inform http://<OLD_IP>:8080/inform` on moved devices.
   **Path C:** restore the snapshot.
3. Confirm the online count on the old server.

Keep the old server or its snapshot for at least a week. Don't run both against the same devices.

## 9. Troubleshooting

| Symptom | Check |
|---|---|
| Restore finishes but nothing changes | Network app version is older than the backup, file over 1 GB, or damaged copy (compare `sha256sum`) |
| Restore says you are not the owner | Sign in as the Owner of the new server and retry |
| All devices offline after restore | Expected until they inform the new address: section 6 |
| `set-inform` accepted but still offline | `nc -vz <NEW_IP> 8080`, firewalls, DNS, then `info` again |
| Device returns to the old address | **Override Inform Host**, DHCP option 43 or the `unifi` DNS record still points there |
| Adopting loop | Device firmware, device SSH credentials, clock and reachability |

Before restarting anything on the new server, collect diagnostics with `uosserver support`.

## Sources

- [Backups and Migration in UniFi](https://help.ui.com/hc/en-us/articles/360008976393-Backups-and-Migration-in-UniFi)
- [Self-Hosting UniFi](https://help.ui.com/hc/en-us/articles/34210126298775-Self-Hosting-UniFi)
