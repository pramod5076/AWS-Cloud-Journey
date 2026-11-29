\# AWS Security and Compliance



\## 1. AWS Security and Compliance



\### What is AWS Security and Compliance?

AWS Security and Compliance refers to the tools, services, policies and practices used to protect AWS resources, applications and data.



\*\*Why do we use it?\*\*

\- To protect data from unauthorized access.

\- To secure applications and infrastructure.

\- To identify and prevent security threats.

\- To meet legal and industry requirements.

\- To maintain customer trust.



\*\*How does it work?\*\*

1\. Identify the resources that need protection.

2\. Configure access permissions.

3\. Protect data using encryption.

4\. Monitor network traffic and activities.

5\. Detect and respond to security threats.

6\. Follow applicable compliance requirements.



\*\*Real-world example:\*\*



An online banking company uses AWS security services to protect customer information, prevent attacks and control access to banking applications.



\*\*Important concepts:\*\*

\- Authentication: Verifying who a user is.

\- Authorization: Deciding what a user can access.

\- Encryption: Converting readable data into an unreadable format.

\- Compliance: Following required security standards and regulations.



\---



\## 2. AWS Shared Responsibility Model



\### What is the Shared Responsibility Model?

The AWS Shared Responsibility Model explains how security responsibilities are divided between AWS and the customer.



AWS is responsible for security \*\*of the cloud\*\*, while customers are responsible for security \*\*in the cloud\*\*.



\### Why do we use it?

\- To understand who is responsible for security.

\- To avoid security misconfigurations.

\- To protect customer data.

\- To clearly divide responsibilities between AWS and customers.



\### How does it work?



\*\*1. AWS responsibility – Security of the Cloud\*\*



AWS manages and protects:

\- Physical data centers.

\- Physical servers.

\- Networking infrastructure.

\- Hardware.

\- Virtualization infrastructure.

\- Physical access to AWS facilities.



\*\*2. Customer responsibility – Security in the Cloud\*\*



Customers manage and protect:

\- Customer data.

\- IAM users, roles and permissions.

\- Application security.

\- Operating system updates on EC2.

\- Security Group and network configurations.

\- Encryption settings.



\### Real-world example



An e-commerce company hosts its application on an EC2 instance.



\- AWS protects the physical server and data center.

\- The company updates the EC2 operating system.

\- The company configures security rules.

\- The company protects customer information.



\### Important concepts



The customer's responsibilities vary depending on the AWS service.



\*\*Example:\*\*



| Service | AWS Responsibility | Customer Responsibility |

|---|---|---|

| EC2 | Physical infrastructure and virtualization | OS, applications, data and security configuration |

| S3 | Infrastructure and storage service | Data, bucket permissions and access configuration |

| RDS | Managed database infrastructure | Data, access controls and applicable database settings |



\---



\## 3. AWS DDoS Protection



\### What is a DDoS Attack?

DDoS stands for Distributed Denial of Service.



It is an attack in which multiple systems send a huge amount of traffic to a website or application to make it unavailable to legitimate users.



\### Why do we use DDoS protection?

\- To protect websites from traffic-based attacks.

\- To maintain application availability.

\- To reduce service interruptions.

\- To protect online applications and services.



\### How does it work?



AWS provides DDoS protection through services such as AWS Shield and AWS WAF.



\*\*AWS Shield:\*\*

\- Detects and helps protect against DDoS attacks.

\- AWS Shield Standard is automatically included for AWS customers.

\- AWS Shield Advanced provides additional protection and response capabilities through a paid service.



\*\*AWS WAF:\*\*

\- Filters web requests.

\- Allows or blocks requests based on configured rules.

\- Helps protect applications from common web exploits.



\### Real-world example



An e-commerce website normally receives 10,000 visitors per day.



During a DDoS attack, attackers send millions of requests to the website.



AWS Shield helps protect against DDoS attacks, while AWS WAF can filter unwanted web requests.



\### Important concepts

\- DDoS: Distributed Denial of Service.

\- AWS Shield Standard: Basic DDoS protection.

\- AWS Shield Advanced: Enhanced DDoS protection.

\- AWS WAF: Web application traffic filtering.



\---



\## 4. AWS Network Firewall



\### What is AWS Network Firewall?

AWS Network Firewall is a managed network security service that helps protect VPC network traffic.



It allows us to create firewall rules to control and inspect network traffic.



\### Why do we use it?

\- To monitor network traffic.

\- To block unwanted connections.

\- To inspect traffic entering and leaving a VPC.

\- To protect applications from network threats.

\- To apply centralized network security policies.



\### How does it work?

1\. Create an AWS Network Firewall.

2\. Configure firewall policies.

3\. Define rules to allow or block traffic.

4\. Associate firewall endpoints with the required VPC subnets.

5\. Configure route tables to send the relevant traffic through the firewall.

6\. Monitor network traffic.



\### Real-world example



An e-commerce company runs web and application servers inside a VPC.



It uses AWS Network Firewall to inspect network traffic and block connections that violate its security policies.



\### Important concepts

\- Managed firewall service.

\- Stateful and stateless traffic inspection.

\- Firewall policies.

\- Rule groups.

\- Network traffic monitoring.



\---



\## 5. AWS Firewall Manager



\### What is AWS Firewall Manager?

AWS Firewall Manager is a security management service that helps centrally configure and manage firewall protections across multiple AWS accounts and resources.



\### Why do we use it?

\- To manage security policies centrally.

\- To apply firewall rules across multiple accounts.

\- To maintain consistent security configurations.

\- To monitor compliance with security policies.



\### How does it work?

1\. Set up AWS Organizations and the required Firewall Manager prerequisites.

2\. Configure Firewall Manager policies.

3\. Select the AWS resources and accounts covered by the policies.

4\. Apply protections across supported resources.

5\. Monitor policy compliance.



\### Real-world example



A large company has 50 AWS accounts.



Instead of configuring firewall protections separately in every account, the security team uses AWS Firewall Manager to manage supported protections centrally.



\### Important concepts

\- Centralized security management.

\- AWS Organizations integration.

\- Security policies.

\- Policy compliance.

\- Supports management of services such as AWS WAF, AWS Shield Advanced and AWS Network Firewall.



\---



\## 6. AWS Penetration Testing



\### What is Penetration Testing?

Penetration testing is an authorized security test in which security professionals simulate attacks to identify vulnerabilities in applications, networks and systems.



It is also called ethical hacking.



\### Why do we use it?

\- To identify security weaknesses.

\- To test application security.

\- To find vulnerabilities before attackers do.

\- To improve overall security.

\- To validate security controls.



\### How does it work?

1\. Obtain proper authorization.

2\. Define the testing scope.

3\. Identify possible vulnerabilities.

4\. Perform approved security tests.

5\. Analyze the results.

6\. Fix identified vulnerabilities.

7\. Retest the environment.



\### Real-world example



An e-commerce company wants to check whether its website is secure.



It hires an authorized penetration testing team to test its application and identify vulnerabilities before attackers can exploit them.



\### Important concepts

\- Ethical hacking.

\- Vulnerability assessment.

\- Security testing.

\- Authorization and testing scope.

\- Vulnerability remediation.



\*\*Important AWS note:\*\* AWS permits certain penetration testing activities against eligible customer-owned resources without prior approval, but restrictions apply to specific services and activities. Always check the current AWS penetration testing policy before testing.



\---



\## 7. AWS KMS (Key Management Service)



\### What is AWS KMS?

AWS KMS is a managed AWS service used to create, manage and control cryptographic keys used for encryption and decryption.



\### Why do we use it?

\- To encrypt sensitive data.

\- To manage encryption keys.

\- To control access to cryptographic keys.

\- To protect stored and transmitted data.

\- To maintain encryption-related audit records.



\### How does it work?

1\. Create a key in AWS KMS.

2\. Configure permissions for users and services.

3\. Use the key with supported AWS services.

4\. Data is encrypted or decrypted through authorized operations.

5\. Monitor key usage through AWS CloudTrail.



\### Real-world example



An e-commerce company stores customer information in Amazon S3.



The company uses AWS KMS to manage the encryption key used for S3 server-side encryption.



Only authorized users and services can use the key according to the configured permissions.



\### Important concepts

\- Customer managed keys.

\- AWS managed keys.

\- Key policies.

\- Encryption and decryption.

\- Automatic key rotation options for supported key types.

\- Integration with AWS services.

\- CloudTrail auditing.



\---



\## 8. AWS CloudHSM



\### What is AWS CloudHSM?

AWS CloudHSM is a cloud-based hardware security module service that allows customers to generate, store and use cryptographic keys in dedicated hardware security modules.



\### Why do we use it?

\- To manage cryptographic keys in dedicated hardware.

\- To meet specific security and compliance requirements.

\- To perform cryptographic operations.

\- To maintain greater control over cryptographic key management.



\### How does it work?

1\. Create a CloudHSM cluster.

2\. Configure the required network and security settings.

3\. Initialize the cluster.

4\. Create and manage cryptographic keys.

5\. Applications connect to the HSM to perform cryptographic operations.



\### Real-world example



A banking company needs dedicated hardware protection for cryptographic keys used in sensitive financial operations.



It uses AWS CloudHSM to store and manage keys in hardware security modules.



\### Important concepts

\- HSM stands for Hardware Security Module.

\- Dedicated hardware security.

\- Customer-controlled key management.

\- Cryptographic operations.

\- Cluster-based deployment.

\- Supports industry-standard cryptographic interfaces and APIs.



\---



\## KMS vs CloudHSM



| AWS KMS | AWS CloudHSM |

|---|---|

| Managed key management service | Managed HSM infrastructure |

| AWS manages the underlying key-management infrastructure | Customer has greater control over HSM operations and key management |

| Integrates with many AWS services | Applications interact with HSMs using supported interfaces |

| Suitable for common AWS encryption requirements | Suitable for specialized cryptographic and hardware security requirements |

| Supports AWS-managed and customer-managed keys | Keys are managed within the HSM environment |



\---



\# Quick Revision



| Topic | Main Purpose |

|---|---|

| AWS Security and Compliance | Protect AWS resources and data |

| Shared Responsibility Model | Divides security responsibilities between AWS and customers |

| DDoS Protection | Protects applications against DDoS attacks |

| AWS Network Firewall | Inspects and filters VPC network traffic |

| AWS Firewall Manager | Centrally manages firewall protections |

| Penetration Testing | Identifies security vulnerabilities through authorized testing |

| AWS KMS | Creates and manages encryption keys |

| AWS CloudHSM | Provides dedicated hardware security modules for cryptographic operations |# AWS Security and Compliance



\## 1. AWS Security and Compliance



\### What is AWS Security and Compliance?

AWS Security and Compliance refers to the tools, services, policies and practices used to protect AWS resources, applications and data.



\*\*Why do we use it?\*\*

\- To protect data from unauthorized access.

\- To secure applications and infrastructure.

\- To identify and prevent security threats.

\- To meet legal and industry requirements.

\- To maintain customer trust.



\*\*How does it work?\*\*

1\. Identify the resources that need protection.

2\. Configure access permissions.

3\. Protect data using encryption.

4\. Monitor network traffic and activities.

5\. Detect and respond to security threats.

6\. Follow applicable compliance requirements.



\*\*Real-world example:\*\*



An online banking company uses AWS security services to protect customer information, prevent attacks and control access to banking applications.



\*\*Important concepts:\*\*

\- Authentication: Verifying who a user is.

\- Authorization: Deciding what a user can access.

\- Encryption: Converting readable data into an unreadable format.

\- Compliance: Following required security standards and regulations.



\---



\## 2. AWS Shared Responsibility Model



\### What is the Shared Responsibility Model?

The AWS Shared Responsibility Model explains how security responsibilities are divided between AWS and the customer.



AWS is responsible for security \*\*of the cloud\*\*, while customers are responsible for security \*\*in the cloud\*\*.



\### Why do we use it?

\- To understand who is responsible for security.

\- To avoid security misconfigurations.

\- To protect customer data.

\- To clearly divide responsibilities between AWS and customers.



\### How does it work?



\*\*1. AWS responsibility – Security of the Cloud\*\*



AWS manages and protects:

\- Physical data centers.

\- Physical servers.

\- Networking infrastructure.

\- Hardware.

\- Virtualization infrastructure.

\- Physical access to AWS facilities.



\*\*2. Customer responsibility – Security in the Cloud\*\*



Customers manage and protect:

\- Customer data.

\- IAM users, roles and permissions.

\- Application security.

\- Operating system updates on EC2.

\- Security Group and network configurations.

\- Encryption settings.



\### Real-world example



An e-commerce company hosts its application on an EC2 instance.



\- AWS protects the physical server and data center.

\- The company updates the EC2 operating system.

\- The company configures security rules.

\- The company protects customer information.



\### Important concepts



The customer's responsibilities vary depending on the AWS service.



\*\*Example:\*\*



| Service | AWS Responsibility | Customer Responsibility |

|---|---|---|

| EC2 | Physical infrastructure and virtualization | OS, applications, data and security configuration |

| S3 | Infrastructure and storage service | Data, bucket permissions and access configuration |

| RDS | Managed database infrastructure | Data, access controls and applicable database settings |



\---



\## 3. AWS DDoS Protection



\### What is a DDoS Attack?

DDoS stands for Distributed Denial of Service.



It is an attack in which multiple systems send a huge amount of traffic to a website or application to make it unavailable to legitimate users.



\### Why do we use DDoS protection?

\- To protect websites from traffic-based attacks.

\- To maintain application availability.

\- To reduce service interruptions.

\- To protect online applications and services.



\### How does it work?



AWS provides DDoS protection through services such as AWS Shield and AWS WAF.



\*\*AWS Shield:\*\*

\- Detects and helps protect against DDoS attacks.

\- AWS Shield Standard is automatically included for AWS customers.

\- AWS Shield Advanced provides additional protection and response capabilities through a paid service.



\*\*AWS WAF:\*\*

\- Filters web requests.

\- Allows or blocks requests based on configured rules.

\- Helps protect applications from common web exploits.



\### Real-world example



An e-commerce website normally receives 10,000 visitors per day.



During a DDoS attack, attackers send millions of requests to the website.



AWS Shield helps protect against DDoS attacks, while AWS WAF can filter unwanted web requests.



\### Important concepts

\- DDoS: Distributed Denial of Service.

\- AWS Shield Standard: Basic DDoS protection.

\- AWS Shield Advanced: Enhanced DDoS protection.

\- AWS WAF: Web application traffic filtering.



\---



\## 4. AWS Network Firewall



\### What is AWS Network Firewall?

AWS Network Firewall is a managed network security service that helps protect VPC network traffic.



It allows us to create firewall rules to control and inspect network traffic.



\### Why do we use it?

\- To monitor network traffic.

\- To block unwanted connections.

\- To inspect traffic entering and leaving a VPC.

\- To protect applications from network threats.

\- To apply centralized network security policies.



\### How does it work?

1\. Create an AWS Network Firewall.

2\. Configure firewall policies.

3\. Define rules to allow or block traffic.

4\. Associate firewall endpoints with the required VPC subnets.

5\. Configure route tables to send the relevant traffic through the firewall.

6\. Monitor network traffic.



\### Real-world example



An e-commerce company runs web and application servers inside a VPC.



It uses AWS Network Firewall to inspect network traffic and block connections that violate its security policies.



\### Important concepts

\- Managed firewall service.

\- Stateful and stateless traffic inspection.

\- Firewall policies.

\- Rule groups.

\- Network traffic monitoring.



\---



\## 5. AWS Firewall Manager



\### What is AWS Firewall Manager?

AWS Firewall Manager is a security management service that helps centrally configure and manage firewall protections across multiple AWS accounts and resources.



\### Why do we use it?

\- To manage security policies centrally.

\- To apply firewall rules across multiple accounts.

\- To maintain consistent security configurations.

\- To monitor compliance with security policies.



\### How does it work?

1\. Set up AWS Organizations and the required Firewall Manager prerequisites.

2\. Configure Firewall Manager policies.

3\. Select the AWS resources and accounts covered by the policies.

4\. Apply protections across supported resources.

5\. Monitor policy compliance.



\### Real-world example



A large company has 50 AWS accounts.



Instead of configuring firewall protections separately in every account, the security team uses AWS Firewall Manager to manage supported protections centrally.



\### Important concepts

\- Centralized security management.

\- AWS Organizations integration.

\- Security policies.

\- Policy compliance.

\- Supports management of services such as AWS WAF, AWS Shield Advanced and AWS Network Firewall.



\---



\## 6. AWS Penetration Testing



\### What is Penetration Testing?

Penetration testing is an authorized security test in which security professionals simulate attacks to identify vulnerabilities in applications, networks and systems.



It is also called ethical hacking.



\### Why do we use it?

\- To identify security weaknesses.

\- To test application security.

\- To find vulnerabilities before attackers do.

\- To improve overall security.

\- To validate security controls.



\### How does it work?

1\. Obtain proper authorization.

2\. Define the testing scope.

3\. Identify possible vulnerabilities.

4\. Perform approved security tests.

5\. Analyze the results.

6\. Fix identified vulnerabilities.

7\. Retest the environment.



\### Real-world example



An e-commerce company wants to check whether its website is secure.



It hires an authorized penetration testing team to test its application and identify vulnerabilities before attackers can exploit them.



\### Important concepts

\- Ethical hacking.

\- Vulnerability assessment.

\- Security testing.

\- Authorization and testing scope.

\- Vulnerability remediation.



\*\*Important AWS note:\*\* AWS permits certain penetration testing activities against eligible customer-owned resources without prior approval, but restrictions apply to specific services and activities. Always check the current AWS penetration testing policy before testing.



\---



\## 7. AWS KMS (Key Management Service)



\### What is AWS KMS?

AWS KMS is a managed AWS service used to create, manage and control cryptographic keys used for encryption and decryption.



\### Why do we use it?

\- To encrypt sensitive data.

\- To manage encryption keys.

\- To control access to cryptographic keys.

\- To protect stored and transmitted data.

\- To maintain encryption-related audit records.



\### How does it work?

1\. Create a key in AWS KMS.

2\. Configure permissions for users and services.

3\. Use the key with supported AWS services.

4\. Data is encrypted or decrypted through authorized operations.

5\. Monitor key usage through AWS CloudTrail.



\### Real-world example



An e-commerce company stores customer information in Amazon S3.



The company uses AWS KMS to manage the encryption key used for S3 server-side encryption.



Only authorized users and services can use the key according to the configured permissions.



\### Important concepts

\- Customer managed keys.

\- AWS managed keys.

\- Key policies.

\- Encryption and decryption.

\- Automatic key rotation options for supported key types.

\- Integration with AWS services.

\- CloudTrail auditing.



\---



\## 8. AWS CloudHSM



\### What is AWS CloudHSM?

AWS CloudHSM is a cloud-based hardware security module service that allows customers to generate, store and use cryptographic keys in dedicated hardware security modules.



\### Why do we use it?

\- To manage cryptographic keys in dedicated hardware.

\- To meet specific security and compliance requirements.

\- To perform cryptographic operations.

\- To maintain greater control over cryptographic key management.



\### How does it work?

1\. Create a CloudHSM cluster.

2\. Configure the required network and security settings.

3\. Initialize the cluster.

4\. Create and manage cryptographic keys.

5\. Applications connect to the HSM to perform cryptographic operations.



\### Real-world example



A banking company needs dedicated hardware protection for cryptographic keys used in sensitive financial operations.



It uses AWS CloudHSM to store and manage keys in hardware security modules.



\### Important concepts

\- HSM stands for Hardware Security Module.

\- Dedicated hardware security.

\- Customer-controlled key management.

\- Cryptographic operations.

\- Cluster-based deployment.

\- Supports industry-standard cryptographic interfaces and APIs.



\---



\## KMS vs CloudHSM



| AWS KMS | AWS CloudHSM |

|---|---|

| Managed key management service | Managed HSM infrastructure |

| AWS manages the underlying key-management infrastructure | Customer has greater control over HSM operations and key management |

| Integrates with many AWS services | Applications interact with HSMs using supported interfaces |

| Suitable for common AWS encryption requirements | Suitable for specialized cryptographic and hardware security requirements |

| Supports AWS-managed and customer-managed keys | Keys are managed within the HSM environment |



\---



\# Quick Revision



| Topic | Main Purpose |

|---|---|

| AWS Security and Compliance | Protect AWS resources and data |

| Shared Responsibility Model | Divides security responsibilities between AWS and customers |

| DDoS Protection | Protects applications against DDoS attacks |

| AWS Network Firewall | Inspects and filters VPC network traffic |

| AWS Firewall Manager | Centrally manages firewall protections |

| Penetration Testing | Identifies security vulnerabilities through authorized testing |

| AWS KMS | Creates and manages encryption keys |

| AWS CloudHSM | Provides dedicated hardware security modules for cryptographic operations |

