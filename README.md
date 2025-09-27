# Task 4 - Setup and Use a Firewall (Kali Linux)

## What I did
- Installed and enabled UFW on Kali Linux.
- Ensured SSH (port 22) allowed to avoid lockout.
- Added a rule to block inbound TCP port 23 (Telnet).
- Removed the test rule and saved outputs.

## Commands used
- sudo apt update && sudo apt install -y ufw netcat-openbsd nmap scrot
- sudo ufw allow 22/tcp
- sudo ufw --force enable
- sudo ufw deny 23/tcp
- sudo ufw status numbered
- sudo ufw delete deny 23/tcp
- sudo ufw status verbose > ufw-status-verbose.txt


