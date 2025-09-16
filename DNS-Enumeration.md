I made a script that is able to scan ports with bash agains a /24 subnet. 
<img width="625" height="200" alt="image" src="https://github.com/user-attachments/assets/8dca43c6-2874-4863-942e-d118a9722fd4" />
There is also a script that can scan dns with nslookup.
<img width="626" height="144" alt="image" src="https://github.com/user-attachments/assets/1f05d8d3-3bee-46a2-839e-e2d9e21f821c" />


Tools used:

Nmap can be used to can for ports.

sudo nmap -Pn -p 53 --open -oG dns-servers2.txt 10.0.5.0/24

Skips host discovery with -Pn

Scans only port 53 (DNS) with -p 53

Reports only open ports with --open

Outputs in grepable format to dns-servers2.txt with -oG

Scans the entire /24 subnet 10.0.5.0/24



You can revers lookup too.

sudo nmap -sL --dns-server 10.0.5.22 10.0.5.0/24

List targets with -sL

Output can be filtered with:

| grep "Nmap scan report" | grep "("
