1) On your Kali machine, start Google Chrome:
2) Login: You are welcome to use your Champlain account or any other google account.
3) Still on your Kali machine (and Google Browser), go to [https://remotedesktop.google.com/headlessLinks to an external site.](https://remotedesktop.google.com/headless), Download .deb file for debian (still on your Kali machine)
4) Before continuing with rest of the step, make sure to run: apt-get update
We will install the remote desktop installation file for debian with:
<img width="632" height="117" alt="{CC3181C6-33F6-4E1B-93BF-443714B235F8}" src="https://github.com/user-attachments/assets/13c25211-1797-4bee-a426-e15bdac69240" />
<img width="634" height="84" alt="{169ED3E3-B192-4AEE-ABAB-C3F78F5944FC}" src="https://github.com/user-attachments/assets/764ea628-2b79-4b44-bdce-65f7416295c9" />

5) Next -> Authorize 
6) On your Kali machine, run the Debian command where .deb file (from step 3) was downloaded (not root here):
<img width="628" height="441" alt="{BD1A3BB1-083F-4472-AD32-1BB684E1B2B0}" src="https://github.com/user-attachments/assets/d7c95a63-ed8d-4406-b287-24039b95127c" />

6) Set your PIN
7) Your new VM should appear in Remote Access Tab of Chrome browser:
<img width="695" height="244" alt="{99FF176C-A8A8-414D-B79D-B62FB23AB7CC}" src="https://github.com/user-attachments/assets/8749d23e-72bd-41d5-bcf5-13b037ebb81c" />

8) Log out of your Kali VM in proxmox (it won't work otherwise) 
9)  Now, on your host machine (NOT Kali) log into the Google account you set up the remote desktop on.

10) Visit remotedesktop.google.com/access, and connect to your Kali
<img width="1102" height="287" alt="{E6B11E00-D9BB-49B5-BB49-E34D0F2566D5}" src="https://github.com/user-attachments/assets/09010748-53c1-43b3-9ccc-e8342e96d2f4" />

Deliverable-1
Provide a screenshot similar to the one below that shows your access (to Kali VM) through remotedesktop.google.com:
<img width="1920" height="522" alt="{28CD5179-4F93-49F1-9F57-A570C931D24C}" src="https://github.com/user-attachments/assets/eac95521-b4fd-4fd3-a295-9b603d959788" />