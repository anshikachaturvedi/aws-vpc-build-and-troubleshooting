## Manual VPC Construction and Network Troubleshooting in AWS
This project documents the fundamental skills required to build an AWS Virtual Private Cloud (VPC) from the ground up and to diagnose and resolve common networking issues. The work demonstrates a deep understanding of core AWS networking components and practical troubleshooting methodologies.

## VPC Planning and Design
Before building, it's critical to plan the network layout. This project included designing a VPC to meet specific customer requirements for IP address capacity. A key task was calculating and implementing a custom **VPC CIDR block** (192.168.0.0/18) and a **Public Subnet CIDR block** (192.168.0.0/26) to satisfy the need for over 15,000 internal IP addresses.
<img width="762" height="132" alt="vpc_1" src="https://github.com/user-attachments/assets/8e3ab0ca-473e-4f11-9945-7271cec9314b" />

<img width="763" height="350" alt="vpc_2" src="https://github.com/user-attachments/assets/07e3e52b-947a-4ce3-97fa-a69da311aa94" />

## Manual VPC Construction
To demonstrate a foundational understanding of VPC components, a functional network was built manually, piece by piece. This included creating and configuring:
- A **VPC** to serve as the isolated network environment.
 <img width="760" height="162" alt="vpc_3" src="https://github.com/user-attachments/assets/f8336b29-1b05-4434-a112-a8428a26955a" />

- A **Public Subnet** to host internet-facing resources.
<img width="752" height="296" alt="subnet_1" src="https://github.com/user-attachments/assets/dc5d8fc3-40ee-484e-aab2-c751e9edfbec" />

- An **Internet Gateway (IGW)** to provide a path to the internet.
<img width="752" height="217" alt="internet gateway_1" src="https://github.com/user-attachments/assets/ca50ba1b-0f3a-4da8-b2ba-34be7262dd4f" />

- A **Route Table** with a route (0.0.0.0/0) pointing to the IGW, which was then associated with the public subnet.
<img width="752" height="320" alt="route table_1" src="https://github.com/user-attachments/assets/6eb9970d-4b05-4098-a9a0-b4938e559216" />
<img width="752" height="297" alt="route_1" src="https://github.com/user-attachments/assets/a78528f3-5b52-4ad0-8f60-e2b11449e107" />

- A **Network ACL (NACL)** and a **Security Group** to act as firewalls at the subnet and instance level, respectively.
<img width="752" height="457" alt="nacl_1" src="https://github.com/user-attachments/assets/7483e3bd-01b3-444f-840d-1389233262d8" />
<img width="766" height="166" alt="nacl_2" src="https://github.com/user-attachments/assets/34f8187a-c171-4d66-a044-e441b419b12d" />

## Network Security Troubleshooting
A key part of managing any network is the ability to troubleshoot connectivity issues. In this scenario, a deployed web server was unreachable despite the EC2 instance being in a running state.
- **Diagnostic Process**: The troubleshooting process involved verifying the instance status, checking the VPC routing, and finally, inspecting the **Security Group** rules.
- **Resolution**: The issue was identified as a missing inbound rule for HTTP traffic. Adding a new rule to **allow traffic on port 80** from 0.0.0.0/0 immediately resolved the problem and made the web server's test page accessible.
<img width="752" height="380" alt="vpc_4" src="https://github.com/user-attachments/assets/dd903380-d671-4dc1-9e77-4cdd22663808" />

<img width="751" height="471" alt="test_1" src="https://github.com/user-attachments/assets/844391eb-ba6a-42a9-8e73-2590cf96d41e" />

## Instance-Level Diagnostic Commands
To further diagnose connectivity issues, I practiced using essential Linux commands from within an EC2 instance. This toolkit is critical for determining if a problem exists at the instance, network, or application layer.
- `ping`: Used to verify basic Layer 3 (network) connectivity to an external host.
- `traceroute`: Used to map the network hops between the instance and an external host.
- `curl / telnet`: Used to test Layer 7 (application) connectivity to a specific port on a remote server.
<img width="617" height="357" alt="ping_1" src="https://github.com/user-attachments/assets/6e6111c1-fcb7-4d45-a6f3-214247d268dc" />

## Technologies Used
- AWS VPC,Subnets, Route Tables, Internet Gateway
- Security Groups & Network ACLs (NACLs)
- AWS EC2
- Linux Networking Commands (ping, traceroute, curl, telnet)







