**Network Communication and Security**

- Networks enable communication and connection within organizations, but this also creates opportunities for malicious actors to exploit vulnerabilities.
- Data transfer across a network occurs through data packets, which are basic units of information containing destination, source, and content details.

**Anatomy of a Data Packet**

- A data packet is structured similarly to a physical letter, with a header, body, and footer.
- The header includes the IP and MAC addresses of the destination device and a protocol number, while the body carries the message, and the footer signals the packet's end.

**Network Performance and Attacks**

- Network performance can be measured by bandwidth, which is the amount of data received per second, calculated by dividing data quantity by time.
- Irregularities in network bandwidth or speed can indicate a network attack, and packet sniffing is a technique used to capture and inspect data packets for such purposes.

**TCP (Transmission Control Protocol)**

- TCP is an internet communication protocol that enables two devices to establish a connection and stream data.
- It provides instructions for organizing data for network transmission and ensures packets reach their intended destination.

**IP (Internet Protocol)**

- IP defines standards for routing and addressing data packets as they move between devices on a network.
- It includes the IP address, which acts as a unique identifier for each private network.

**Ports for Data Transfer**

- Ports are software-based locations within an operating system that organize the sending and receiving of data.
- They divide network traffic into segments, allowing devices to prioritize and process data based on port numbers, similar to apartment numbers in a building.

**The Four Layers of the TCP/IP Model**

- The TCP/IP model consists of four distinct layers: the network access layer, the internet layer, the transport layer, and the application layer.
- Understanding how each layer functions helps security professionals monitor and secure network activities against potential risks.

**Functions of Each Layer**
![[Pasted image 20251101222142.png]]
## Network access layer 

The network access layer, sometimes called the data link layer, deals with the creation of data packets and their transmission across a network. This layer corresponds to the physical hardware involved in network transmission. Hubs, modems, cables, and wiring are all considered part of this layer. The address resolution protocol (ARP) is part of the network access layer. Since MAC addresses are used to identify hosts on the same physical network, ARP is needed to map IP addresses to MAC addresses for local network communication.

## Internet layer

The internet layer, sometimes referred to as the network layer, is responsible for ensuring the delivery to the destination host, which potentially resides on a different network. It ensures IP addresses are attached to data packets to indicate the location of the sender and receiver. The internet layer also determines which protocol is responsible for delivering the data packets and ensures the delivery to the destination host. Here are some of the common protocols that operate at the internet layer:

- **Internet Protocol (IP)**. IP sends the data packets to the correct destination and relies on the Transmission Control Protocol/User Datagram Protocol (TCP/UDP) to deliver them to the corresponding service. IP packets allow communication between two networks. They are routed from the sending network to the receiving network. TCP in particular retransmits any data that is lost or corrupt.
    
- **Internet Control Message Protocol (ICMP)**. The ICMP shares error information and status updates of data packets. This is useful for detecting and troubleshooting network errors. The ICMP reports information about packets that were dropped or that disappeared in transit, issues with network connectivity, and packets redirected to other routers.
    

## Transport layer

The transport layer is responsible for delivering data between two systems or networks and includes protocols to control the flow of traffic across a network. TCP and UDP are the two transport protocols that occur at this layer. 

### Transmission Control Protocol 

The **Transmission Control Protocol (TCP)** is an internet communication protocol that allows two devices to form a connection and stream data. It ensures that data is reliably transmitted to the destination service. TCP contains the port number of the intended destination service, which resides in the TCP header of a TCP/IP packet.

### User Datagram Protocol

The **User Datagram Protocol (UDP)** is a connectionless protocol that does not establish a connection between devices before transmissions. It is used by applications that are not concerned with the reliability of the transmission. Data sent over UDP is not tracked as extensively as data sent using TCP. Because UDP does not establish network connections, it is used mostly for performance sensitive applications that operate in real time, such as video streaming.

## Application layer

The application layer in the TCP/IP model is similar to the application, presentation, and session layers of the OSI model. The application layer is responsible for making network requests or responding to requests. This layer defines which internet services and applications any user can access. Protocols in the application layer determine how the data packets will interact with receiving devices. Some common protocols used on this layer are: 

- Hypertext transfer protocol (HTTP)
    
- Simple mail transfer protocol (SMTP)
    
- Secure shell (SSH)
    
- File transfer protocol (FTP)
    
- Domain name system (DNS)
    

Application layer protocols rely on underlying layers to transfer the data across the network.


## TCP/IP model versus OSI model
![[Pasted image 20251101222545.png]]The **OSI** visually organizes network protocols into different layers. Network professionals often use this model to communicate with each other about potential sources of problems or security threats when they occur.

The TCP/IP model combines multiple layers of the OSI model. There are many similarities between the two models. Both models define standards for networking and divide the network communication process into different layers. The TCP/IP model is a simplified version of the OSI model.