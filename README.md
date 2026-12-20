# Pocket Puzzles

Eight games in a single static page. No build, accounts, external assets or internet connection required during play. Tap with a finger or the S Pen tip. The daily pick rotates games. Each launch starts a fresh round. Solved counts and daily completion stay in that browser at that address.

## Proxmox VE

Create an unprivileged Debian 12 or 13 LXC guest with 1 core, 512 MB RAM, 4 GB disk, a LAN bridge (usually vmbr0), and a reserved LAN IP. Enable Start at boot. In the guest console as root on a fresh guest:

```sh
apt update
apt install -y nginx curl ca-certificates
curl -fsSL https://raw.githubusercontent.com/matthewlshields/home-games/main/index.html -o /tmp/puzzles.html
install -m 644 /tmp/puzzles.html /var/www/html/index.html
systemctl enable --now nginx
hostname -I
```

Repeat the curl and install commands for updates. Alternatively copy index.html directly to /var/www/html/index.html with mode 644.

Allow TCP 80 only from your home subnet in the guest firewall, deny other inbound web traffic including public IPv6, and leave router port forwarding off. Open http://GUEST-IP/ on home Wi-Fi and add to the phone home screen.
