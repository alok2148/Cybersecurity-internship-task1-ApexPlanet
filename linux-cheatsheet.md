# Linux Command Cheat Sheet

Quick reference for commands used in Task 1 of the cybersecurity internship (Kali Linux lab).

## Navigation
| Command | Example | What it does |
|---|---|---|
| `pwd` | `pwd` | Print current working directory |
| `cd` | `cd /home/kali` | Change directory |
| `ls` | `ls -la` | List files (all, long format) |

## Permissions
| Command | Example | What it does |
|---|---|---|
| `chmod` | `chmod 755 script.sh` | Change file permissions |
| `chown` | `chown user:group file.txt` | Change file owner/group |

## Package Management
| Command | Example | What it does |
|---|---|---|
| `apt update` | `sudo apt update` | Refresh package index |
| `apt install` | `sudo apt install nmap` | Install a package |
| `dpkg -l` | `dpkg -l | grep nmap` | List installed packages |

## Networking
| Command | Example | What it does |
|---|---|---|
| `ifconfig` | `ifconfig` | Show network interfaces/IPs |
| `ping` | `ping 192.168.56.102` | Test connectivity to a host |
| `netstat` | `netstat -tulnp` | Show open ports/connections |
| `traceroute` | `traceroute google.com` | Trace network path to a host |

## Security Tools
| Command | Example | What it does |
|---|---|---|
| `nmap` | `nmap -sV 192.168.56.102` | Scan a host for open ports/services |
| `nc` (Netcat) | `nc -lvp 4444` | Listen on a port (or connect to one) |
| `openssl enc` | `openssl enc -aes-256-cbc -salt -in a.txt -out a.enc` | Encrypt a file |
| `openssl enc -d` | `openssl enc -d -aes-256-cbc -in a.enc -out a.txt` | Decrypt a file |
| `md5sum` / `sha256sum` | `echo "test" | sha256sum` | Generate a hash |
