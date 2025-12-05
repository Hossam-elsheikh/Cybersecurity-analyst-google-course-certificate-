Types of Firewalls

- **Hardware Firewalls:** These are physical devices that inspect data packets before they enter the network, acting as a basic defense.
- **Software Firewalls:** These are programs installed on computers or servers that perform the same functions as hardware firewalls but can add processing burden to devices.
- **Cloud-based Firewalls (FaaS):** Offered by cloud service providers, these software firewalls protect an organization's network and cloud assets by filtering incoming traffic.

Firewall Operations

- **Stateless Firewalls:** These firewalls operate based on predefined rules and do not retain information about past data packets, making them less secure.
- **Stateful Firewalls:** These firewalls track information passing through them and proactively filter out suspicious traffic, offering more robust security.
- **Next-Generation Firewalls (NGFWs):** Providing advanced security beyond stateful firewalls, NGFWs perform deep packet inspection and intrusion protection, often connecting to cloud-based threat intelligence for updates.


**Understanding Internet Vulnerabilities**

- When you connect to the internet, your Internet Service Provider (ISP) handles your requests, which contain private information.
- This private information, including your physical location and personal details like bank accounts, could be intercepted and exposed.

**How VPNs Protect Your Data**

- A VPN changes your public IP address and hides your virtual location, keeping your data private on public networks.
- VPNs encrypt your data as it travels across the internet, ensuring confidentiality.

**Encapsulation and Encrypted Tunnels**

- VPN services use encapsulation, wrapping sensitive data in other data packets that routers can read, allowing your requests to reach their destination while keeping your personal data encrypted.
- VPNs also create an encrypted tunnel between your device and the VPN server, making your data unhackable without a cryptographic key.

## WireGuard VPN vs. IPSec VPN

WireGuard and IPSec are two different VPN protocols used to encrypt traffic over a secure network tunnel. The majority of VPN providers offer a variety of options for VPN protocols, such as WireGuard or IPSec. Ultimately, choosing between IPSec and WireGuard depends on many factors, including connection speeds, compatibility with existing network infrastructure, and business or individual needs.

### WireGuard VPN

WireGuard is a high-speed VPN protocol, with advanced encryption, to protect users when they are accessing the internet. It’s designed to be simple to set up and maintain. WireGuard can be used for both site-to-site connection and client-server connections. WireGuard is relatively newer than IPSec, and is used by many people due to the fact that its download speed is enhanced by using fewer lines of code. WireGuard is also open source, which makes it easier for users to deploy and debug. This protocol is useful for processes that require faster download speeds, such as streaming video content or downloading large files.

### IPSec VPN

IPSec is another VPN protocol that may be used to set up VPNs. Most VPN providers use IPSec to encrypt and authenticate data packets in order to establish secure, encrypted connections. Since IPSec is one of the earlier VPN protocols, many operating systems support IPSec from VPN providers.

Although IPSec and WireGuard are both VPN protocols, IPSec is older and more complex than WireGuard. Some clients may prefer IPSec due to its longer history of use, extensive security testing, and widespread adoption. However, others may prefer WireGuard because of its potential for better performance and simpler configuration.


Understanding Security Zones and Network Segmentation

- Security zones divide a network into segments, each with its own access permissions and security rules, acting as a barrier to internal networks and maintaining privacy.
- An example is a hotel separating its public Wi-Fi from the staff's encrypted network, or a university having separate subnets for faculty and students.

Types of Security Zones

- **Uncontrolled Zone:** This refers to any network outside an organization's control, such as the internet.
- **Controlled Zone:** This zone protects the internal network from the uncontrolled zone and includes several sub-zones:
    - **Demilitarized Zone (DMZ):** Located on the outer layer, the DMZ hosts public-facing services like web servers, proxy servers, DNS servers, and email/file servers that handle external communications.
    - **Internal Network:** This contains private servers and data that the organization needs to protect.
    - **Restricted Zone:** Within the internal network, this zone safeguards highly confidential information accessible only to privileged employees.
![[Pasted image 20251108214727.png]]
Implementing Security Zones with Firewalls

- Ideally, the DMZ is positioned between two firewalls: one filtering traffic from outside the DMZ and another filtering traffic entering the internal network.
- This multi-layered defense prevents attacks that penetrate one zone from spreading to others, with additional firewalls protecting restricted zones.