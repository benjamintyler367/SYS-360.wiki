# Overview
This lab focuses on establishing the foundational security components required to launch and access EC2 instances in AWS. The first step involves creating a key pair using public-key cryptography, which serves as the secure authentication method for logging into Linux instances instead of traditional passwords. The key pair consists of a public key stored by AWS and a private key that you download and must protect carefully, as it's your only opportunity to save it. The private key file requires proper permissions (chmod 400) on Unix-based systems to ensure it can be used for SSH connections.

The second component involves creating a security group, which functions as a virtual firewall controlling inbound and outbound traffic to your instances. For this lab, you configure a security group with three essential inbound rules: HTTP and HTTPS access from anywhere to allow web traffic, and SSH access restricted to your specific IP address or network range for secure remote access. Both the key pair and security group must be created in the same AWS region where you plan to launch instances (US-East 1 for this lab), as these resources are region-specific and cannot be used across different regions without recreation.

# Lab
## Create a key pair

## Create a security group 

