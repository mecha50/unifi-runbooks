# UniFi OS Server 6.0.24 on Ubuntu 24.04

Written 8 Dec 2026.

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

If you validate with a manually added DNS record, don't assume it renews by
itself. Note the expiry date and check again about 30 days before it.

### Moving an existing server off certbot
Do this only after step 6 shows the new certificate, and only if certbot serves
nothing else on this host.

```bash
systemctl list-timers | grep -i certbot
systemctl disable --now certbot.timer     # snap install: snap.certbot.renew.timer
ls /etc/letsencrypt/renewal-hooks/deploy/
mv /etc/letsencrypt/renewal-hooks/deploy/<HOOK_SCRIPT> /root/<HOOK_SCRIPT>.disabled
```

If the hook is stored elsewhere, check `grep -r hook /etc/letsencrypt/renewal/`.
Close port 80 if it was open only for certbot.

## 6. Upgrading in the future

### Before every upgrade
1. Read the release notes for the target version.
2. Download a backup from the web UI and keep a copy off the server.
3. Take a snapshot of the server disk or VM (AWS EBS snapshot or AMI, Azure disk snapshot,
   Google Cloud disk snapshot, or your hypervisor's snapshot).
4. Check space and memory, and record the current version:

```bash
df -h / && free -h
uosserver version
```

Avoid upgrading in the days before a live event.

### Option A: web UI
**Settings > Control Plane > Updates**, then apply the UniFi OS Server and
Network updates.

If it fails, collect the log, then use option B:

```bash
journalctl -u uosserver-updater -n 80 --no-pager
```

### Option B: run the newer installer over the existing install
This worked for 5.1.15 -> 5.1.42.

```bash
cd /tmp
wget -O uos-installer "<INSTALLER_URL>"   # copied from the download page
chmod +x uos-installer
sudo ./uos-installer                      # check the version shown, then y
```

**Do not run `uosserver-purge`.** It wipes the install.

### After the upgrade
```bash
systemctl is-active uosserver uosserver-updater
uosserver version
uosserver status
sudo ss -tlnp | grep 11443
```

- Repeat the certificate check in section 5.
- Confirm devices show as online and the Network app opens.
- Delete `/tmp/uos-installer`.

### Rollback
Restore the server from the snapshot taken before the upgrade. Don't install an older version over a newer one.

### Ubuntu host updates
```bash
sudo systemctl stop uosserver uosserver-updater
sudo apt-get update && sudo apt-get upgrade
sudo reboot
```

## 7. Troubleshooting

```bash
uosserver help
uosserver support        # collect diagnostics BEFORE restarting
sudo systemctl restart uosserver
```
