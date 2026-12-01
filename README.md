# Pi-hole Ad Blocker on a Raspberry Pi 3B+

<img width="736" height="736" alt="6d072db1aa625975cc3bd86e66de7861" src="https://github.com/user-attachments/assets/b61fc7b9-ebaf-4a0a-a02c-e065a61b344b" />

________________________________________________________________________________________________________________
A network-wide ad and tracker blocker i built as a hands-on Security lab.
Pi-hole runs in Docker and works as a DNS (Domain Name System)
sinkhole: ad domains get the address 0.0.0.0, so they never load.

!{Raspberry Pi setup}(images/pi.jpg) 
!{Pi-hole dashboard}(images/dashboard.jpg)
------------------------------------------
# What I used :
<img width="952" height="1269" alt="image" src="https://github.com/user-attachments/assets/b3f6d40f-54a2-4a5e-a843-82180d72bb04" />
------------------------ >Raspberry Pi 3B+, 2.5A power supply, microSD card, An RJ45 Ethernet cable
--------------------------------------------------- >Raspberry Pi OS Lite (64-bit), Docker, Pi-hole.

# All of these is being done on my daily Linux OS #
---------------------------------------------------
<img width="512" height="599" alt="images" src="https://github.com/user-attachments/assets/3621a7be-9afb-4200-ba3e-ddaf5ec6239a" />

 # What I did : 
Wrote Raspberry Pi OS Lite to the card with Raspberry Pi Imager 2 (Turn SSH on, custom my username,host name, and pwd).
Found the Pi on my network with nmap (Bash " nmap -sn myipaddres/range") and logged in over SSH.
Updated the system and reserved a fixed IP for the Pi on my router.
Installed Docker from its official, signed repository.
Ran Pi-hole with Docker Compose.
Tested it with dig: normal sites resolve, ad domains return 0.0.0.0.
--------------------------------------------------------------------
# Security choices #

<img width="512" height="512" alt="unnamed" src="https://github.com/user-attachments/assets/eb5a487f-1242-47d1-9e9d-4b5b10d35c2a" />
---------------------------------------------------------------------------------------------


Lite OS only (smaller attack surface)
No default username; password kept out of this repo
Docker packages verified by signature
Least privilege: only the container capabilities Pi-hole needs (NET_ADMIN removed), no docker group
DNS and web ports never exposed to the internet
---------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------
---------------------------------------------------------------------------------------------------
# what i learned # 
<img width="512" height="512" alt="268093" src="https://github.com/user-attachments/assets/463fd63b-37bc-415d-966a-445d51444bd7" />


- How DNS works and how a sinkhole blocks ads.
- Network discovery with Nmap tool.
- Integrity checks, digital signatures and PKI (public key infrastructure).
-  Containers vs. virtual machines.
-  troubleshooting: an old imager version silently skipped my ssh settings.
- -------------------------------------------------------------------------
# Next steps #
Point all home devices at Pi-hole
SSH keys and a firewall on the Pi
Tailscale to use Pi-hole away from home



