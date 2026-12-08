# UniFi OS Server 6.0.24 on Ubuntu 24.04

Written 8 Dec 2026. Upgrade, certificate and host-update sections extended the same day.

Replace these placeholders: `<ADMIN_USER>`, `<SSH_PORT>`, `<FQDN>`, `<SERVER_IP>`, `<INSTALLER_URL>`, `<TIMEZONE>` (e.g. `Asia/Singapore`).

Works on any Ubuntu virtual machine or physical server, including AWS, Azure and Google Cloud.

## 1. Requirements

| Item | Requirement |
|---|---|
| OS | Ubuntu 24.04 or later (x86-64) |
| Podman | 4.9.3 or later |
| slirp4netns | 1.2 or later |
| RAM / disk | 2 GB and 10 GB free minimum; 4 GB RAM recommended |
| Public IP | Static, so it survives a stop/start (AWS Elastic IP, Azure static public IP, GCP static external IP) |
| DNS | A record: `<FQDN>` -> `<SERVER_IP>` |

## 2. Prepare the server (as root)

Cloud images usually log you in as a sudo user (such as `ubuntu`), so switch to root first.

```bash
sudo -i
apt-get update && apt-get -y upgrade
timedatectl set-timezone <TIMEZONE>
apt-get install -y chrony ufw

# Admin user (you are prompted for the password; never put it in a script)
adduser <ADMIN_USER>
usermod -aG sudo <ADMIN_USER>

# 2 GB swap (skip if `swapon --show` already lists one)
fallocate -l 2G /swapfile && chmod 600 /swapfile
mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

### SSH hardening
Copy your SSH key to `<ADMIN_USER>` first, allow `<SSH_PORT>` in your cloud firewall, and keep the
current session open until a new login works.

```bash
ufw allow <SSH_PORT>/tcp comment 'SSH'
cat > /etc/ssh/sshd_config.d/00-hardening.conf <<'CONF'
Port <SSH_PORT>
PermitRootLogin no
CONF
sshd -t && systemctl daemon-reload && systemctl restart ssh.socket ssh
```

## 3. Firewall

```bash
ufw allow 11443/tcp     comment 'UniFi OS web UI'
ufw allow 8080/tcp      comment 'Device inform'
ufw allow 3478/udp      comment 'STUN'
ufw allow 10001/udp     comment 'Device discovery'
ufw allow 6789/tcp      comment 'Mobile speed test'
ufw allow 5514/udp      comment 'Remote syslog'
ufw allow 8444/tcp      comment 'Hotspot portal HTTPS'
ufw allow 8880:8882/tcp comment 'Hotspot portal HTTP'
ufw enable
ufw status numbered
```

Cloud providers also filter traffic outside the server, so add the same inbound rules there:

| Platform | Where |
|---|---|
| AWS | Security group (EC2) |
| Azure | Network security group |
| Google Cloud | VPC firewall rules |
| On-premises | Edge firewall and port forwarding |

Skip the hotspot, syslog and speed test ports if you don't use those features.
Restrict 11443 to known source IPs where you can.

## 4. Install

```bash
apt-get install -y podman uidmap slirp4netns
podman --version && slirp4netns --version
```

Get the installer link: open https://ui.com/download/releases/unifi-os-server,
find **6.0.24 for Linux (x64)**, right-click, **Copy link address**.

6.0.24 is a staged rollout. On 8 Dec 2026 Ubiquiti's "latest release" API still
returned 5.1.42, so use the download page link, not the API.

```bash
cd /tmp
wget -O uos-installer "<INSTALLER_URL>"
chmod +x uos-installer
./uos-installer            # confirm it says version 6.0.24, then y
usermod -aG uosserver <ADMIN_USER>   # log out and back in afterwards
```

Verify:

```bash
systemctl is-active uosserver uosserver-updater
uosserver version
uosserver status
rm -f /tmp/uos-installer
```

Open `https://<SERVER_IP>:11443`, accept the temporary certificate warning and
finish the setup wizard. Enable MFA on the admin account.

## 5. Certificate (built-in Let's Encrypt)

No certbot, deploy hook or reverse proxy needed.

1. Confirm the A record for `<FQDN>` resolves to the server.
2. Go to **Settings > Control Plane > Console**, find **Certificates** and click **Add New**.
3. On the **Let's Encrypt** tab, fill in:

   | Field | Value |
   |---|---|
   | Name | Any label, e.g. the hostname |
   | Domain Name | `<FQDN>` (the full hostname you browse to) |
   | Manual DNS Setup | Leave unticked if your DNS provider is in the list |
   | DNS Provider | Your provider, then enter the credentials it asks for |

   If your provider isn't listed, tick **Manual DNS Setup** and create the DNS record shown.
4. Click **Add**. Issuing can take up to 15 minutes.
5. **Activate** the certificate if it isn't already active.
6. Check what is actually being served:

```bash
echo | openssl s_client -connect <FQDN>:11443 -servername <FQDN> 2>/dev/null \
  | openssl x509 -noout -subject -issuer -enddate
```

The form asks for a DNS provider, so validation is by DNS record and port 80 is not needed.
With a supported provider, create an API token limited to DNS edits for your zone, not a
global account key, and keep it out of chat, tickets and Git.

If you validate with a manually added DNS record, don't assume it renews by
itself. Note the expiry date and check again about 30 days before it.

### Moving an existing server off certbot
Do this only after step 6 shows the new certificate, and only if certbot serves
nothing else on this host (`certbot certificates` lists a single name).

A certbot setup for UniFi OS Server is often more than a timer. The one this guide replaced had
three parts, and any of them can fight the built-in option:

| Part | What it does |
|---|---|
| Deploy hook in `/etc/letsencrypt/renewal-hooks/deploy/` | Calls an import script after every renewal |
| Import script (here `/usr/local/bin/uos-cert-import.sh`) | Copies `fullchain.pem` and `privkey.pem` over `unifi-core.crt` and `unifi-core.key` in the container's config folder, sets them **immutable** with `chattr +i`, then reloads nginx |
| A systemd oneshot unit (here `uosserver-ssl.service`) with `Requires=uosserver.service` | Runs the import script again on every start or restart of UniFi OS Server |

Check for all three before you remove anything:

```bash
CFG=/home/uosserver/.local/share/containers/storage/volumes/uosserver_data/_data/unifi-core/config
systemctl list-timers | grep -i certbot
ls /etc/letsencrypt/renewal-hooks/deploy/
cat /usr/local/bin/<IMPORT_SCRIPT>                 # the script the hook calls
grep -rl "<IMPORT_SCRIPT>" /etc/systemd /etc/cron* /var/spool/cron 2>/dev/null
lsattr $CFG/unifi-core.crt $CFG/unifi-core.key     # an 'i' means immutable
```

**On 6.0.24 the copied file did not control what was served.** After the hook ran,
`unifi-core.crt` held the newly renewed certificate, but port 11443 kept serving a different
one, the active entry under **Certificates** in the web UI. Compare the expiry in the file with
the expiry the server actually presents, and trust the second:

```bash
openssl x509 -in $CFG/unifi-core.crt -noout -enddate        # what the hook wrote
echo | openssl s_client -connect <FQDN>:11443 -servername <FQDN> 2>/dev/null \
  | openssl x509 -noout -enddate                            # what is served
```

Also note that `certbot renew --dry-run` does not run deploy hooks, so it passing says nothing
about whether the certificate reaches UniFi OS Server.

**Order of removal.** Stop the importer and unlock the files first, so it can't re-lock them
and block the built-in certificate. Remove certbot last.

```bash
# 1. Stop the importer re-running at every start, and unlock the files
systemctl disable --now <IMPORT_UNIT>.service    # does not stop UniFi OS Server
chattr -i $CFG/unifi-core.crt $CFG/unifi-core.key
lsattr $CFG/unifi-core.crt $CFG/unifi-core.key
uosserver status | head -4                       # container still (healthy)

# 2. Add the built-in Let's Encrypt certificate (steps 1-6 above) and confirm the
#    served expiry is the new one. Do not continue until it is.

# 3. Remove the old pieces
rm -f /etc/systemd/system/<IMPORT_UNIT>.service && systemctl daemon-reload
mv /usr/local/bin/<IMPORT_SCRIPT> /root/<IMPORT_SCRIPT>.disabled
systemctl disable --now certbot.timer            # snap install: snap.certbot.renew.timer
apt-get purge -y certbot && apt-get autoremove -y
ufw delete allow 80/tcp                          # only if nothing else needs port 80
```

Also close port 80 in your cloud firewall if it was open only for certbot. Keep
`/etc/letsencrypt` for about a week as a fallback. When the built-in certificate is confirmed,
delete it (permanent):

```bash
rm -rf /etc/letsencrypt
```

Once unlocked, UniFi OS Server may replace `unifi-core.crt` and `unifi-core.key` with its own
self-signed pair at the next restart. Check the served certificate with `openssl s_client`
after a restart.

## 6. Upgrading in the future

### Before every upgrade
1. Read the release notes for the target version.
2. Download a backup from the web UI and keep a copy off the server.
3. Take a snapshot of the server disk or VM (AWS EBS snapshot or AMI, Azure disk snapshot,
   Google Cloud disk snapshot, or your hypervisor's snapshot).
4. Check space, memory and the Podman versions, and record the current version and certificate:

```bash
df -h / && free -h
podman --version && slirp4netns --version    # compare with section 1
uosserver version
echo | openssl s_client -connect <FQDN>:11443 -servername <FQDN> 2>/dev/null \
  | openssl x509 -noout -subject -enddate     # baseline to compare after the upgrade
```

A major version jump (for example 5.x to 6.0) makes the snapshot in step 3 mandatory,
because you can't go back any other way.

Avoid upgrading in the days before a live event.

### Option A: web UI
**Settings > Control Plane > Updates**, then apply the UniFi OS Server and
Network updates.

If it fails ("UniFi OS Server Update Failed"), collect the log and rule out disk and memory,
then use option B:

```bash
journalctl -u uosserver-updater -n 80 --no-pager
df -h / && free -h
```

The updater log can show only its own startup lines and no failed attempt, with plenty of
disk and RAM free. That is not a reason to keep retrying the UI. Go to option B.

### Option B: run the newer installer over the existing install
This worked for 5.1.15 -> 5.1.42 and 5.1.42 -> 6.0.24. After the second one the container was
`(healthy)` within 18 minutes and `uosserver version` reported 6.0.24.

Run it in `screen` so a dropped SSH session doesn't interrupt it (`screen -S uos`,
reattach with `screen -r uos`). Expect 5 to 10 minutes.

```bash
cd /tmp
wget -O uos-installer "<INSTALLER_URL>"   # copied from the download page
ls -lh uos-installer                      # roughly 100 MB or more; a few KB means the download failed
chmod +x uos-installer
sudo ./uos-installer                      # check the version shown, then y
```

The installer replaces the container (its creation time changes) and keeps your
certificate and configuration.

**Do not run `uosserver-purge`.** It wipes the install. If the installer errors out, keep the
last 30 lines of its output and restore the snapshot rather than purging.

### After the upgrade
```bash
systemctl is-active uosserver uosserver-updater
uosserver version
uosserver status
sudo ss -tlnp | grep 11443
```

- `uosserver status` shows the container as `(healthy)`.
- Repeat the certificate check in section 5 and compare it with the baseline from before the upgrade.
- If certbot manages the certificate, `certbot renew --dry-run` proves issuance works but skips
  deploy hooks, so it does not prove a renewed certificate reaches UniFi OS Server. Compare the
  expiry served on 11443 with `certbot certificates`; they should match.
- In **Settings > Control Plane > Updates**, UniFi OS Server shows the new version as Up to Date.
- Confirm devices show as online and the Network app opens.
- Delete `/tmp/uos-installer`.

Known harmless log line: with a certificate issued for `<FQDN>`, `uosserver status` repeats
`Supervisor error connecting ... certificate not valid for name "127.0.0.1"` about once a
minute. It is a name check against the loopback address, so it cannot match a domain certificate.
It was present on 5.1.15 and 5.1.42 with the container healthy and the Network app READY. It is
not an outage. If the web UI or updater stops working, send the output of
`journalctl -u uosserver -n 60 --no-pager` to support rather than assuming it is the cause.

### Rollback
Restore the server from the snapshot taken before the upgrade. Don't install an older version over a newer one.

### Ubuntu host updates
See what is waiting before you touch the server:

```bash
sudo apt-get update
apt list --upgradable 2>/dev/null
```

UniFi OS Server runs in Podman, so the packages that matter are `podman`, `slirp4netns`,
`passt`, `crun` and `netavark`, plus the kernel.

- **None of those are listed:** the upgrade is low risk. Stopping UniFi first is not needed.
- **Any of those are listed:** take a snapshot, then stop the services before upgrading.

```bash
sudo systemctl stop uosserver uosserver-updater
uosserver status | head -8          # confirm the container is no longer running
sudo apt-get upgrade -y
sudo apt-get autoremove -y
[ -f /var/run/reboot-required ] && cat /var/run/reboot-required.pkgs
sudo reboot                          # only if a reboot is required
```

Both services are enabled, so they start by themselves after a reboot. If you did not reboot,
start them with `sudo systemctl start uosserver uosserver-updater`. Then repeat the checks in
"After the upgrade". Plan for 5 to 10 minutes of downtime; adopted devices keep running on their
last configuration and reconnect.

**A package is "kept back".** `apt-get upgrade` never installs new dependencies or removes
packages, so it holds back upgrades that need them. Preview the change; it makes none:

```bash
apt-get -s install --only-upgrade <PACKAGE> | grep -E "^(Inst|Remv)|upgraded,"
```

If it shows only that package and a few new libraries, with no `Remv` lines and nothing from the
Podman list above, install it with `sudo apt-get install --only-upgrade <PACKAGE> -y`. `fwupd`
(firmware updates) is the usual case on a cloud VM. It has no firmware to update there, so
skipping it costs nothing.

This is package updates within Ubuntu 24.04. Don't move to a newer Ubuntu release on this server
without testing it first.

## 7. Troubleshooting

```bash
uosserver help
uosserver support        # collect diagnostics BEFORE restarting
sudo systemctl restart uosserver
```
