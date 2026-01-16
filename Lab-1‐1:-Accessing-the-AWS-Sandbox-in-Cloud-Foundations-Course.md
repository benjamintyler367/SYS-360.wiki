# Overview

This lab is an intro to AWS Academy which is integrated with Amazon AWS Canvas. The lab provides hands-on experience with AWS cloud infrastructure setup, configuration and management through AWS services. 

# Lab

## Getting into the AWS Environment 

1. Access AWS Academy Cloud Foundations on the AWS Canvas page.

2. Scroll down to to Sandbox Environment 

3. Click start lab. 

4. Click on the AWS button on the top right corner. 

## Setting up an EC2 instance

Search EC2 in the search bar the at top.

1. Go to EC2 Dashboard

2. Click on Instances from the side menu

3. "Launch instances" button will take you to "Launch an Instance" page

4. Use your name for the Name field under Name and tags

5. Other Settings: Amazon Linux, t3.micro free tier, Default key pair (vockey)

6. Create new Security group that allows Inbound SSH for anywhere

7. Launch instance

8. It will take a few minutes to initialize

## SSH-ing into your newly created instance from a windows machine. 

1. In the tab initially created when you launched AWS from canvas (the one with the V logo) go into details.

2. Go into Show.

3. Download the .pem file. 

4. Go into file explorer and launch the terminal from the directory where your .pem file is stored. 

5. Enter the following `ssh -i <filename>.pem ec2-user@<public-ip-address>`

6. You should now be in your AWS box. 












