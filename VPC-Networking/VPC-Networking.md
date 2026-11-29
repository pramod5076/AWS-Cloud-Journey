\# AWS VPC and Networking – Complete Notes



\## 1. What is Computer Networking?



Computer networking is the process of connecting two or more devices so they can communicate and share data.



\*\*Real-time example:\*\* When you open Amazon's website, your computer communicates with Amazon's servers through a network.



\## 2. What is Amazon VPC?



Amazon VPC (Virtual Private Cloud) is a logically isolated virtual network in AWS where we can launch resources such as EC2 instances, databases and other services.



\*\*Why do we use VPC?\*\*

\- To create a private network in AWS.

\- To control network communication.

\- To separate public and private resources.

\- To improve network security.

\- To manage IP addresses and network traffic.



\*\*Example:\*\* An e-commerce company creates a VPC to host its website, application server and database.



\## 3. AWS Region and Availability Zone



\### Region

A Region is a geographical area where AWS has multiple data centers.



Example: Asia Pacific (Mumbai) – `ap-south-1`.



\### Availability Zone (AZ)

An Availability Zone is an isolated location within an AWS Region containing one or more data centers.



\*\*Example:\*\* A company can deploy servers in multiple Availability Zones to improve availability.



\*\*Important:\*\* A VPC belongs to one Region, while its subnets are created in individual Availability Zones.



\## 4. CIDR Block



CIDR stands for Classless Inter-Domain Routing.



It represents a range of IP addresses using an IP address and prefix length.



\*\*Example:\*\* `10.0.0.0/16`



\- `10.0.0.0` – Network address range begins here.

\- `/16` – Indicates how many bits are used for the network portion.



\*\*Why do we use CIDR?\*\*

\- To define the IP address range of a VPC.

\- To divide a network into smaller subnets.

\- To manage IP addresses efficiently.



\## 5. IP Address



An IP address identifies a resource on a network.



\### Types of IP addresses



\*\*Private IP\*\*

\- Used for communication within private networks.

\- Example: `10.0.1.10`.



\*\*Public IP\*\*

\- Used for communication over the internet.

\- Must be assigned or associated with a resource that supports public connectivity.



\*\*Elastic IP\*\*

\- A static public IPv4 address allocated to your AWS account.

\- Can be associated with supported AWS resources.



\*\*IPv4\*\*

\- Uses 32-bit addresses.

\- Example: `192.168.1.10`.



\*\*IPv6\*\*

\- Uses 128-bit addresses.

\- Example: `2001:db8::1`.



\## 6. Subnet



A subnet is a smaller network created inside a VPC.



\*\*Why do we use subnets?\*\*

\- To organize AWS resources.

\- To separate public and private resources.

\- To control network traffic.

\- To distribute resources across Availability Zones.



\### Types of Subnets



\*\*Public Subnet\*\*



A subnet whose route table has a route to an Internet Gateway.



Example: A web server that needs to be accessible from the internet.



\*\*Private Subnet\*\*



A subnet that does not have a direct route to an Internet Gateway.



Example: An application server or database server.



\*\*Important:\*\* A subnet is not automatically public just because an EC2 instance has a public IP. Its route table must also provide a route to an Internet Gateway.



\## 7. Route Table



A route table contains rules that determine where network traffic should go.



\*\*Why do we use it?\*\*



To direct traffic between subnets, gateways and other network destinations.



\*\*Example routes:\*\*



| Destination | Target |

|---|---|

| `10.0.0.0/16` | Local |

| `0.0.0.0/0` | Internet Gateway |



\- `10.0.0.0/16` represents the VPC's internal network in this example.

\- `0.0.0.0/0` represents all IPv4 destinations.



Every subnet is associated with a route table. If no explicit association is made, it uses the VPC's main route table.



\## 8. Internet Gateway (IGW)



An Internet Gateway allows communication between a VPC and the internet.



\*\*Why do we use it?\*\*

\- To allow public-facing resources to communicate with the internet.

\- To support internet access for appropriately configured instances.



\*\*How does it work?\*\*

1\. Create an Internet Gateway.

2\. Attach it to the VPC.

3\. Add a route to the Internet Gateway in the public subnet's route table.

4\. Configure the EC2 instance with a public IPv4 address or another suitable public connectivity method.

5\. Configure security rules to allow the required traffic.



\## 9. NAT Gateway



NAT stands for Network Address Translation.



A NAT Gateway allows resources in a private subnet to initiate connections to the internet without allowing unsolicited internet connections directly to those resources.



\*\*Why do we use it?\*\*

\- To download software updates.

\- To install packages.

\- To access external APIs.

\- To allow outbound internet access from private resources.



\*\*How does it work?\*\*

1\. Create a public NAT Gateway in a public subnet.

2\. Allocate an Elastic IP address.

3\. Configure the private subnet's route table to send internet-bound traffic to the NAT Gateway.

4\. Private EC2 instances send requests through the NAT Gateway.

5\. Responses return through the NAT Gateway.



\## 10. Security Group



A Security Group acts as a virtual firewall for AWS resources such as EC2 instances.



\*\*Why do we use it?\*\*

\- To control incoming traffic.

\- To control outgoing traffic.

\- To allow only required connections.



\*\*Example:\*\*



| Type | Port | Purpose |

|---|---:|---|

| SSH | 22 | Linux server access |

| HTTP | 80 | Web traffic |

| HTTPS | 443 | Secure web traffic |



\*\*Important concepts:\*\*

\- Security Groups are stateful.

\- They support allow rules, not explicit deny rules.

\- They are associated with network interfaces.



\## 11. Network ACL (NACL)



A Network Access Control List is a security layer that controls traffic entering and leaving a subnet.



\*\*Why do we use it?\*\*

\- To control subnet-level network traffic.

\- To allow or deny traffic based on rules.

\- To add another layer of network security.



\*\*Important concepts:\*\*

\- NACLs are stateless.

\- They support both allow and deny rules.

\- Inbound and outbound rules are evaluated separately.

\- Rules are evaluated in ascending rule-number order.



\### Security Group vs NACL



| Security Group | NACL |

|---|---|

| Works at network interface level | Works at subnet level |

| Stateful | Stateless |

| Supports allow rules | Supports allow and deny rules |

| Return traffic is automatically allowed | Return traffic must be permitted separately |



\## 12. Elastic Network Interface (ENI)



An ENI is a virtual network interface that can be attached to an EC2 instance.



It provides network connectivity to the instance.



\*\*It can contain:\*\*

\- Private IPv4 addresses.

\- Public IPv4 association.

\- Security Groups.

\- MAC address.



\*\*Example:\*\* An EC2 instance can use a primary network interface and, when supported and configured, additional network interfaces.



\## 13. VPC Peering



VPC Peering connects two VPCs so resources in them can communicate using private IP addresses.



\*\*Why do we use it?\*\*

\- To connect separate VPCs.

\- To allow private communication between applications.

\- To share network connectivity without using the public internet.



\*\*Example:\*\* A company has one VPC for development and another for production. It can use VPC Peering to connect them.



\*\*Important:\*\* VPC Peering does not support transitive routing. Two VPCs connected to a third VPC cannot automatically communicate with each other through it.



\## 14. VPC Endpoints



A VPC Endpoint allows resources in a VPC to connect to supported AWS services without requiring an Internet Gateway or NAT Gateway for that connection.



\*\*Why do we use it?\*\*

\- To access AWS services privately.

\- To reduce dependency on internet connectivity.

\- To improve network security.



\### Types of VPC Endpoints



\*\*Gateway Endpoint\*\*

\- Used for Amazon S3 and DynamoDB.

\- Configured through route tables.



\*\*Interface Endpoint\*\*

\- Uses AWS PrivateLink.

\- Creates private network interfaces in your VPC.

\- Supports many AWS services.



\*\*Example:\*\* An EC2 instance in a private subnet can access an S3 bucket through an S3 Gateway Endpoint without using a NAT Gateway.



\## 15. AWS PrivateLink



AWS PrivateLink provides private connectivity between VPCs and supported services.



\*\*Why do we use it?\*\*

\- To access services privately.

\- To avoid exposing service traffic to the public internet.

\- To connect service providers and consumers securely.



\*\*Example:\*\* A company provides an application service to customers in other VPCs using PrivateLink.



\## 16. VPC Flow Logs



VPC Flow Logs capture information about IP traffic going to and from network interfaces in a VPC.



\*\*Why do we use them?\*\*

\- To troubleshoot network connectivity.

\- To monitor network traffic.

\- To investigate rejected traffic.

\- To support security analysis.



Flow Logs can publish data to destinations such as CloudWatch Logs and Amazon S3.



\## 17. DHCP Options Set



DHCP stands for Dynamic Host Configuration Protocol.



A DHCP options set provides network configuration information to instances in a VPC.



It can define:

\- Domain names.

\- DNS servers.

\- Domain-name servers.

\- NTP servers.



\*\*Why do we use it?\*\*



To provide network configuration details to resources in a VPC.



\## 18. DNS in AWS VPC



DNS stands for Domain Name System.



It translates domain names into IP addresses.



\*\*Example:\*\* When you visit `www.amazon.com`, DNS helps resolve the domain name to an IP address.



VPC DNS features include:

\- DNS resolution.

\- DNS hostnames.

\- Amazon-provided DNS resolver.



These features help resources inside a VPC resolve domain names.



\## 19. Egress-Only Internet Gateway



An Egress-Only Internet Gateway allows IPv6 resources in a VPC to initiate outbound communication with the internet.



It prevents the internet from initiating connections back to those resources.



\*\*Why do we use it?\*\*



To provide outbound-only IPv6 internet connectivity for private resources.



\*\*Important:\*\* It is used for IPv6 traffic, whereas NAT Gateway commonly provides outbound IPv4 connectivity.



\## 20. AWS Transit Gateway



AWS Transit Gateway connects multiple VPCs and on-premises networks through a central network hub.



\*\*Why do we use it?\*\*

\- To connect many VPCs.

\- To simplify network management.

\- To connect on-premises networks.

\- To avoid managing many individual VPC peering connections.



\*\*Example:\*\* A company has 20 VPCs. Instead of creating many separate peering connections, it can connect them through Transit Gateway.



\## 21. Site-to-Site VPN



AWS Site-to-Site VPN creates an encrypted connection between an on-premises network and an AWS VPC through the internet.



\*\*Why do we use it?\*\*

\- To connect office networks to AWS.

\- To securely transfer data.

\- To access AWS resources from an office network.



\*\*Example:\*\* A company connects its office data center to AWS using Site-to-Site VPN.



\## 22. AWS Direct Connect



AWS Direct Connect provides a dedicated network connection between an organization's data center and AWS.



\*\*Why do we use it?\*\*

\- To establish dedicated connectivity.

\- To support consistent network performance.

\- To transfer large amounts of data.

\- To connect on-premises infrastructure to AWS.



\*\*Example:\*\* A bank connects its data center to AWS through Direct Connect.



\## 23. AWS Network Firewall



AWS Network Firewall is a managed network security service that helps protect VPC network traffic.



\*\*Why do we use it?\*\*

\- To filter network traffic.

\- To apply firewall rules.

\- To inspect traffic.

\- To protect workloads from unwanted network communication.



\## 24. AWS Network Access Analyzer



Network Access Analyzer helps identify unintended network access paths in AWS environments.



\*\*Why do we use it?\*\*

\- To check network exposure.

\- To identify unintended connectivity.

\- To validate network security requirements.



\## 25. AWS Global Accelerator



AWS Global Accelerator improves the availability and performance of applications for global users by routing traffic through the AWS global network to suitable endpoints.



\*\*Why do we use it?\*\*

\- To improve global application access.

\- To provide static anycast IP addresses.

\- To route users to healthy application endpoints.



\## 26. Amazon Route 53



Amazon Route 53 is AWS's scalable DNS service.



\*\*Why do we use it?\*\*

\- To register domain names.

\- To route users to applications.

\- To perform DNS health checks.

\- To route traffic using routing policies.



\*\*Example:\*\* When a user visits an e-commerce website, Route 53 can resolve its domain name and direct the user to the appropriate application endpoint.



\---



\# Complete VPC Networking Architecture



\### Real-world example: E-commerce application



An e-commerce company wants to host its application in AWS.



It creates:



1\. One VPC.

2\. Two public subnets in different Availability Zones.

3\. Two private subnets in different Availability Zones.

4\. An Internet Gateway for public internet connectivity.

5\. NAT Gateways for outbound internet access from private subnets.

6\. Route tables to control traffic.

7\. Security Groups and NACLs to control network access.

8\. VPC Endpoints for private access to supported AWS services.



\### Architecture flow



\*\*Customer → Internet → Internet Gateway → Public-facing web application → Private application services → Database\*\*



Private resources can use a NAT Gateway for outbound internet access when required. They can use VPC Endpoints to access supported AWS services privately.



\---



\# Quick Revision



| Concept | Main Purpose |

|---|---|

| VPC | Creates an isolated virtual network |

| Region | Geographical AWS location |

| Availability Zone | Isolated location within a Region |

| CIDR | Defines an IP address range |

| IP Address | Identifies a network resource |

| Subnet | Divides a VPC into smaller networks |

| Route Table | Directs network traffic |

| Internet Gateway | Connects a VPC to the internet |

| NAT Gateway | Provides outbound IPv4 internet access |

| Security Group | Controls traffic at network interface level |

| NACL | Controls traffic at subnet level |

| ENI | Provides network connectivity to instances |

| VPC Peering | Connects two VPCs |

| VPC Endpoint | Provides private access to supported AWS services |

| PrivateLink | Provides private service connectivity |

| Flow Logs | Records information about IP traffic |

| DHCP Options Set | Provides network configuration |

| DNS | Resolves domain names |

| Egress-Only IGW | Provides outbound IPv6 internet access |

| Transit Gateway | Connects multiple networks centrally |

| Site-to-Site VPN | Encrypted connection over the internet |

| Direct Connect | Dedicated network connection to AWS |

| Network Firewall | Filters and inspects network traffic |

| Network Access Analyzer | Identifies unintended network access |

| Global Accelerator | Improves global application traffic routing |

| Route 53 | DNS and domain routing service |

