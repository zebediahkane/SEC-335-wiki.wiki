Deliverable 4.  Use nmap's -sn switch to scan 10.0.5.21, it should report that it is up.  Execute nmap with this exercise.  Capture traffic on eth0 using Wireshark.  Provide a screenshot of your wireshark output.  
<img width="830" height="409" alt="image" src="https://github.com/user-attachments/assets/f8d71de6-6ba0-479d-9828-3dfbb5cd513e" />

Deliverable 5.  Closely examine What destination ports and protocols were used in the use case?  What observations do you have when comparing this to the ping and fping tests?
<img width="668" height="214" alt="image" src="https://github.com/user-attachments/assets/7166f079-c730-4432-bb8b-10bd6a03c198" />
The protocols were icmp and tcp. Ping only uses icmp but nmap seems to be using both. I was unable to find info about the ports being used. 

