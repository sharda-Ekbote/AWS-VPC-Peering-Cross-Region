AWS-VPC-Peering-Cross-Region


 To establish a VPC Peering connection between two logically isolated networks in different AWS Regions (e.g., Singapore and Mumbai). 
 You will learn how to enable private communication between EC2 instances using their Private IP addresses,
 bypass the public internet, and configure cross-region route tables.

Architecture Components
*Source VPC (Singapore): A custom VPC with a unique CIDR block.

*Destination VPC (Mumbai): An existing VPC with a non-overlapping CIDR.

*VPC Peering Connection: The networking connection that routes traffic between VPCs.

*Route Tables: Updated to direct traffic destined for the peered VPC through the peering ID (pcx-xxxx).

*EC2 Instances: Ubuntu-based nodes used to test internal connectivity via curl
