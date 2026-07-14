# Lab-1

# Network Basics 101

How Data Travels
1. **Devices & IP Addresses**: Every device on a network has a unique identifier (like your home's physical address) known as an IP address. 
2. **Packets**: Instead of sending massive files all at once, data is chopped into tiny pieces called packets. 
3. **Routers & Switches**: Switches connect devices together within a single network. Routers connect multiple networks together (like linking your home network to the rest of the internet).
4. **Packets Reassembly**: Once packets reach their destination, the receiving device reassembles them into the original data, message, or website.
 Key Networking Protocols
Rules, or **protocols**, dictate how data is formatted and transmitted. The foundational suite is TCP/IP:
* **TCP (Transmission Control Protocol)**: Ensures data arrives exactly as it was sent. It tracks packets and resends anything that gets lost.
* **IP (Internet Protocol)**: Dictates how packets are routed to their correct destination.
* **DNS (Domain Name System)**: Translates human-readable names (like `google.com`) into computer-readable IP addresses (like `142.250.190.46`). 

 The OSI Model
Networks are conceptually broken down into 7 layers (from physical cables to user applications). The main ones you interact with daily are:
* **Layer 3 (Network Layer)**: Where IP addresses and routers work.
* **Layer 4 (Transport Layer)**: Where TCP/UDP ensure data delivery.
* **Layer 7 (Application Layer)**: The web browsers and apps you see, utilizing HTTP/HTTPS.




