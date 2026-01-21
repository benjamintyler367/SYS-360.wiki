# Overview
This lab focuses on establishing the foundational security components required to launch and access EC2 instances in AWS. The first step involves creating a key pair using public-key cryptography, which serves as the secure authentication method for logging into Linux instances instead of traditional passwords. The key pair consists of a public key stored by AWS and a private key that you download and must protect carefully, as it's your only opportunity to save it. The private key file requires proper permissions (chmod 400) on Unix-based systems to ensure it can be used for SSH connections.

The second component involves creating a security group, which functions as a virtual firewall controlling inbound and outbound traffic to your instances. For this lab, you configure a security group with three essential inbound rules: HTTP and HTTPS access from anywhere to allow web traffic, and SSH access restricted to your specific IP address or network range for secure remote access. Both the key pair and security group must be created in the same AWS region where you plan to launch instances (US-East 1 for this lab), as these resources are region-specific and cannot be used across different regions without recreation.

# Lab
## Create a key pair

1. Launch the AWS console through canvas. AWS Academy Learner Lab > modules > Launch AWS Academy Learner Lab > Click the AWS logo after it turns green. 

2. Launch an EC2 instance.

3. Choose Key Pairs on the side menu.

4. Choose Create Key Pair.

5. Put in a descriptive name and save it as a .pem file

6. It will automatically download, save this key in a safe place such as a cloud storage platform. 

7. If you plan on using this key on a Linux or Mac computer run the following command to edit the permissions so that it can be used. ``chmod 400 my-key-pair.pem`` replace ``my-key-pair.pem`` with the name of your .pem file though. 

## Create a security group 

1. Find your IP address using [Check IP](https://checkip.amazonaws.com/)

2. Make sure that the correct region is selected. Mine is US-East-1

3. Select **Security Groups** in the side panel. 

4. Select **Create security group**

5. Enter a name for the security group, for me this was the format I used: Firstname_Lab-Number_SG_server-name

6. Use the default VPC

7. Inside of inbound rules add the following rules:

* Choose HTTP from the Type list, and make sure that Source is set to Anywhere (0.0.0.0/0).

* Choose HTTPS from the Type list, and make sure that Source is set to Anywhere (0.0.0.0/0).

* Choose SSH from the Type list. In the Source box, choose My IP to automatically populate the field with the public IPv4 address of your local computer. Alternatively, choose Custom and specify the public IPv4 address of your network in CIDR notation using the IP network you documented above ( Format example: 203.0.113.0/24).

8. Now select **Create Security Group** and you are done!







