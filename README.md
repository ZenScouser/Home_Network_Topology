# Home Network Design & Implementation

## Project Overview
This project presents a comprehensive network design for a residential environment. It includes a **Physical Topology** (real-world 3D layout) and a **Logical Topology** (network addressing and data flow). The network is divided into four zones: Basement (Hub), My Bedroom, Living Room, and Hallway.

## Visual Topologies
### Physical Layout (Draw.io)
![Physical Topology](Physical_Topology.png)

### Logical Layout (Cisco Packet Tracer)
![Logical Topology](Logical_Topology.png)

## Network Configuration
The network uses a Class C private IP scheme with a mix of Static and Dynamic addressing.

* **Default Gateway:** `192.168.0.1`
* **Subnet Mask:** `255.255.255.0`
* **DHCP Range (WiFi):** `192.168.0.100` – `192.168.0.150` (50 Available Addresses)
* **Wireless Security:** WPA2-PSK (AES Encryption)

## IP Addressing Table
| Device | Location | Interface | IP Address | Assignment |
| :--- | :--- | :--- | :--- | :--- |
| **Wireless Router** | Basement | LAN/Gateway | 192.168.0.1 | Static |
| **Printer** | Living Room | FastEthernet | 192.168.0.10 | Static |
| **Smart TV** | Living Room | Wireless | 192.168.0.20 | Static |
| **Security Camera**| Hallway | FastEthernet | 192.168.0.30 | Static |
| **Laptop** | My Bedroom | Wireless | 192.168.0.40 | Static |
| **Smartphone** | My Bedroom | Wireless | DHCP | Dynamic (.100-.150) |

## Security & Credential Management
To maintain high security for this network, the following methods were implemented:

1. **Encryption:** WPA2-PSK with AES was configured on the Wireless Router to prevent unauthorized access to the wireless signal.
2. **Secure Credential Storage:** To ensure login credentials (Router Admin, WiFi PSK, and IoT device logins) are not compromised, the following method is used:
   * **Method:** A **Local Password Manager**  Bitwarden was used to store all network credentials.
   * **Reasoning:** Credentials are never stored in "Plain Text" within configuration files or documentation. The password manager utilizes **AES-256 bit encryption** and requires Multi-Factor Authentication (MFA) to access the vault, ensuring only the network administrator can retrieve sensitive keys.

## Verification
* **Connectivity:** Verified via successful `ping` tests from the Laptop to the Printer and Camera.
* **DHCP:** Smartphone successfully leased an IP within the assigned range.
