### Overview
Nmap should always be run with sudo because it changes if not run with sudo.

### Usage
`sudo nmap [flags] [IP]`

### Flags
-p [port or range] allows for a port to be scanned.

-sV outputs the version

-O OS detection

-A provides more output

### Examples
Scan a port: `sudo nmap 10.0.17.107 -p 3389`

Scan with version detection: `sudo nmap -sV 10.0.17.107 -p 3389`

Scan with more info: `sudo nmap -A 10.0.17.107 -p 3389`

Scan a port range: `sudo nmap 10.0.17.107 -p 1-6000`




