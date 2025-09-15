Deliverable 1.  Run nslookup against 10.0.5.21 using the dns server 10.0.5.22.  Provide a screenshot showing the traffic similar to the one below that shows your nslookup command and an indication the protocol is UDP.
<img width="1118" height="309" alt="image" src="https://github.com/user-attachments/assets/daa72f5c-cb82-4359-a692-4b5941e1f47c" />

Deliverable 2. Figure out how to coax nslookup to use tcp and repeat the lookup, continuing to capture packets to tcp/udp 53. Provide a screenshot similar to the one below that shows the modified nslookup command and the new packets. The illustration is also a reminder of why UDP is so efficient.
<img width="1159" height="457" alt="image" src="https://github.com/user-attachments/assets/a682bd9d-9366-4478-8576-b2b650a9df83" />
I was able to get this to use tcp by proving the -vc flag. This means virtual circuit and forces the use of TCP. 

Deliverable 3. Change your capture so that you are monitoring eth0 using the same port 53 capture filter. Repeat the zone transfer from zonetransfer.me from Activity 3.1. Provide a screenshot showing the tcp stream of this transfer. (Yes, zone transfers use TCP)
<img width="1129" height="347" alt="image" src="https://github.com/user-attachments/assets/08501cd8-d1fe-46a5-ba93-0de33bb86388" />
