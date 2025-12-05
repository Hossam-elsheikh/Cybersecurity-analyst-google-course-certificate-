
## Understanding Packet Sniffing

- Packet sniffing involves using software or hardware to intercept and examine data packets as they travel across a network.
- These packets contain valuable information, including sender/receiver IP addresses, personal messages, financial details, and credit card numbers.

Malicious Use of Packet Sniffing

- Threat actors can insert themselves into a connection between devices to spy on data packets, aiming to find valuable information.
- Packet sniffing can be passive, where data is read in transit without manipulation, or active, where data packets are altered or redirected.

Preventing Malicious Packet Sniffing

- Using a Virtual Private Network (VPN) encrypts data, making it unreadable to attackers even if intercepted.
- Ensuring websites use HTTPS encrypts data between your browser and the website, preventing eavesdropping.
- Avoiding unprotected public Wi-Fi networks, which often lack encryption, is crucial unless a VPN is used.



## Understanding IP Spoofing

- IP spoofing involves an attacker changing the source IP of a data packet to impersonate an authorized system.
- This allows the attacker to bypass firewall rules and gain unauthorized access to a network.

Common IP Spoofing Attacks

- **On-path attacks:** The attacker positions themselves between two communicating devices, intercepts data, and learns IP and MAC addresses to impersonate either device.
- **Replay attacks:** A malicious actor intercepts a data packet and either delays it to cause connection issues or repeats it later to impersonate an authorized user.
- **Smurf attacks:** This combines a DDoS attack with IP spoofing, where an attacker floods an authorized user's IP address with packets, overwhelming the target and potentially bringing down the network.

Protecting Against IP Spoofing

- **Encryption:** Always implement encryption to prevent malicious actors from reading data during network transfers.
- **Firewall configuration:** Configure firewalls to reject incoming traffic from the internet that has the same IP address as the local network, as this indicates a potential spoofing attempt.