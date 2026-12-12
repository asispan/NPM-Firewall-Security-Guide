# NPM Firewall Security Guide

`security` `nginx-proxy-manager` `ufw` `hostinger` `vps` `linux` `hardening` `iptables` `ssh` `best-practices`

## Table of Contents
- [Why firewall rules](#why-firewall-rules)
- [Risk](#risk)
- [VPS firewall rules](#vps-firewall-rules)
- [UFW backup](#ufw-backup)
- [Docker bypasses UFW](#docker-bypasses-ufw)
- [SSH hardening](#ssh-hardening)
- [NPM hardening](#npm-hardening)
- [Monitoring](#monitoring)


## Why firewall rules
NPM handles only HTTP/HTTPS proxying, SSL termination, basic rate limiting, and app-level access control. It does not provide port-level control, non-HTTP protection, network filtering, scan defense, direct-IP protection, or SSH/admin brute-force protection.

## Risk
### Without firewall
- **High risk**: Brute force and direct service access
- **Medium risk**: Container escape and reconnaissance
- **Low risk**: DDoS amplification

## VPS firewall rules

#### Figuring out home/office ISP block
I highly recommend using your home/office ISP block to enable primary ssh as we'd rarely have a dedicated static IP address to ourself to SSH from. To allow a subnet of IP addresses, you can do so using CIDR notation to specify a netmask. For example, if you want to allow all of the IP addresses ranging from 203.0.113.1 to 203.0.113.254 you would append 203.0.113.0/24 to the "Source" field in above code.

First, get your public ip address
```
dig +short myip.opendns.com @resolver1.opendns.com
```
Then running the below will output the routed CIDR which is under the BGP Prefix section “AS | BGP Prefix | CC | Registry | Allocated”. The BGP Prefix is outputted and can be pasted into your firewall rule.
```
dig +short <your IP address>.origin.asn.cymru.com TXT 
```

Prioritize essential controls first, then add service-specific allows, and end with a default deny. Keep the rule order correct and verify after each change.

### SSH protection
```
Rule Name: SSH-Primary
Port: 22
Protocol: TCP
Source: <your ISP's whole routed block/BGP Prefix>
Action: ALLOW
Priority: 1
```
```
Rule Name: SSH-Backup
Port: 2222
Protocol: TCP
Source: <second trusted range: VPN/bastion IP, mobile ISP prefix, office block>
Action: ALLOW
Priority: 2
Notes: Break-glass access. Do NOT use 0.0.0.0/0
```
Most VPS panel firewalls (Hostinger included) can only allow or deny; they cannot rate limit. A `0.0.0.0/0` rule here is a world-open SSH port with no throttling. Prefer a VPN (WireGuard/Tailscale) or a bastion for break-glass access. If you really must leave 2222 open to the internet, it is only acceptable with **all** of: `sudo ufw limit 2222/tcp` (instead of the source-restricted rule below), key-only auth and fail2ban on port 2222 (see [SSH hardening](#ssh-hardening)).

### HTTP (NPM)
```
Rule Name: HTTP-Web
Port: 80
Protocol: TCP
Source: 0.0.0.0/0
Action: ALLOW
Priority: 2
Notes: Required for NPM to serve websites
```

### HTTPS (NPM)
```
Rule Name: HTTPS-Web
Port: 443
Protocol: TCP
Source: 0.0.0.0/0
Action: ALLOW
Priority: 3
Notes: Required for NPM SSL termination
```

### NPM admin
```
Rule Name: NPM-Admin
Port: 81
Protocol: TCP
Source: YOUR_ADMIN_IP/32
Action: ALLOW
Priority: 4
Notes: Restrict to admin IPs only. NPM runs in Docker, so UFW alone does NOT protect this port (see Docker bypasses UFW)
```

### RustDesk
```
Rule Name: RustDesk-TCP
Ports: 21115, 21116, 21117, 21118, 21119
Protocol: TCP
Source: YOUR_TRUSTED_IPS/32
Action: ALLOW
Priority: 5-9
Notes: Only allow from trusted management IPs
```

### App services
```
Rule Name: App-Services
Ports: 3002, 3003, 3010, 4000, 5000, 5678, 8080, 8081
Protocol: TCP
Source: SPECIFIC_IP_RANGES (not 0.0.0.0/0)
Action: ALLOW
Priority: 10+
Notes: Only open if direct internet access is required. Docker-published ports bypass UFW (see Docker bypasses UFW)
```

### Default deny
```
Rule Name: Default-Deny
All other traffic
Action: DENY/DROP
Priority: 999
Notes: Block all other incoming traffic
```

## UFW backup
Run on the VPS for host-level protection as a safety net.

### Basic setup
```bash
# Reset and configure UFW
sudo ufw --force reset
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH from your IP/ISP block only, rate limited (REPLACE YOUR_IP)
sudo ufw limit proto tcp from YOUR_IP to any port 22 comment 'SSH (restricted + rate limited)'

# Break-glass SSH on 2222 from a second trusted range only (REPLACE BACKUP_SOURCE)
sudo ufw limit proto tcp from BACKUP_SOURCE to any port 2222 comment 'SSH backup (restricted + rate limited)'

# Allow web traffic
sudo ufw allow 80/tcp comment 'HTTP web traffic'
sudo ufw allow 443/tcp comment 'HTTPS web traffic'

# Allow NPM admin from trusted IPs only (REPLACE YOUR_ADMIN_IP)
# NOTE: this only applies if NPM is NOT a Docker container publishing 81. For the
# standard Docker install, also apply "Docker bypasses UFW" below.
sudo ufw allow from YOUR_ADMIN_IP to any port 81 comment 'NPM admin'

# Enable firewall
sudo ufw --force enable

# Check status
sudo ufw status verbose
```

### Advanced rules
```bash
# SSH rate limiting is already in the Basic setup rules (`ufw limit proto tcp from ...`).
# Do NOT run `sudo ufw limit ssh/tcp`: it adds "22/tcp LIMIT IN Anywhere", which opens
# SSH to the whole internet and undoes the source-IP restriction above.
# Check with: sudo ufw status numbered   (no 22 or 2222 rule should say "Anywhere")

# Allow RustDesk from specific IPs (REPLACE TRUSTED_IP)
sudo ufw allow from TRUSTED_IP to any port 21115:21119 proto tcp comment 'RustDesk'

# Block common attack ports
sudo ufw deny 23/tcp comment 'Block Telnet'
sudo ufw deny 135/tcp comment 'Block RPC'
sudo ufw deny 445/tcp comment 'Block SMB'
```

## Docker bypasses UFW
Docker writes its own iptables rules (`DOCKER`, `DOCKER-USER` chains) that are evaluated **before** UFW's rules. Any port published with `ports: "81:81"` or `-p 5678:5678` is reachable from the internet even with `ufw default deny incoming` and no UFW allow rule. If the panel firewall above is missing or misconfigured, the NPM admin UI (:81, which ships with known default credentials) and app ports such as n8n (:5678) are wide open.

Fix it on the host with one of these (best first):

1. **Bind admin/app ports to localhost (or a VPN interface)** and reach them via SSH tunnel or VPN:
   ```yaml
   # docker-compose.yml (NPM)
   ports:
     - "80:80"
     - "443:443"
     - "127.0.0.1:81:81"      # admin: ssh -L 8181:127.0.0.1:81 user@vps, then http://localhost:8181
   # docker-compose.yml (n8n)
   ports:
     - "127.0.0.1:5678:5678"  # publish n8n through NPM (with an access list) instead
   ```
   Better still, publish nothing for app containers and let NPM reach them on a shared Docker network.
2. **Filter in the `DOCKER-USER` chain** (evaluated before Docker's own accept rules). Replace `eth0` with your public interface:
   ```bash
   sudo iptables -I DOCKER-USER -i eth0 -p tcp -m conntrack --ctorigdstport 81 ! -s YOUR_ADMIN_IP -j DROP
   sudo iptables -I DOCKER-USER -i eth0 -p tcp -m conntrack --ctorigdstport 5678 ! -s YOUR_ADMIN_IP -j DROP
   ```
   These rules are not persistent by themselves: add them to `/etc/ufw/after.rules` (a `*filter` / `:DOCKER-USER - [0:0]` block) or use [`ufw-docker`](https://github.com/chaifeng/ufw-docker).
3. Verify from **outside** the VPS (e.g. a phone hotspot): `nc -vz <vps-ip> 81` and `nc -vz <vps-ip> 5678` must fail.

## SSH hardening
Required for any SSH port, and mandatory if 2222 is ever reachable beyond your own ranges.

```bash
# /etc/ssh/sshd_config.d/10-hardening.conf
Port 22
Port 2222
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no            # log in as a sudo user with a key
PubkeyAuthentication yes
MaxAuthTries 3
```
```bash
sudo sshd -t && sudo systemctl reload ssh   # keep your current session open until a new login works
```

fail2ban on both SSH ports:
```bash
sudo apt install fail2ban
sudo tee /etc/fail2ban/jail.d/sshd.local >/dev/null <<'EOF'
[sshd]
enabled  = true
port     = 22,2222
maxretry = 3
findtime = 10m
bantime  = 1h
EOF
sudo systemctl restart fail2ban && sudo fail2ban-client status sshd
```

## NPM hardening
- **Access lists**: Create access lists in NPM, add IP restrictions for sensitive routes, enable authentication where possible, and use strong unique passwords.
- **Security settings**: Enable block common exploits, configure rate limiting, force SSL redirects, disable unnecessary features, and apply regular updates.

## Monitoring
### Commands
```bash
# Monitor UFW logs
sudo tail -f /var/log/ufw.log

# Check failed SSH attempts
sudo grep "Failed password" /var/log/auth.log | tail -10

# Monitor NPM logs
docker logs nginx-proxy-manager | tail -20

# Check listening ports
netstat -tlnp | grep LISTEN
```


---

**Status**: Implementation required immediately  
**Risk level**: Critical without firewall  
**Estimated setup time**: 30â€“45 minutes
