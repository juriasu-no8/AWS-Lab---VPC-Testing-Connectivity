<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Testing VPC Connectivity

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-connectivity)

**Author:** Julius Jaramillo  
**Email:** juliusjaramillo08@gmail.com

---
# Executive Summary

When systems stop communicating, the fault could be in any of several network controls, and guessing at a fix can cause delays or weaken security. This training project tested connections within a private cloud network in Amazon Web Services (AWS), then found and fixed the settings that were blocking them.

I tested three connections: from my computer to a public server, from that server to a private one, and from the public server to the internet. The first two failed. The public server's firewall had no rule allowing remote login, and the private server was blocked by two separate controls. After I corrected the rules, all three connections worked.

For a live system, I would restrict remote login to approved sources, because the rule used in this lab allowed login attempts from any internet address.

Tools: AWS VPC, EC2, EC2 Instance Connect, security groups, network ACLs, ping, curl
---

## Testing VPC Connectivity

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-connectivity_8ee57662)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC (Virtual Private Cloud) is a service that lets me create my own isolated virtual network inside AWS where I can launch and manage resources like EC2 instances. It is useful because it gives me full control over networking components such as IP address ranges, subnets, route tables, internet gateways, security groups, and network ACLs. By using a VPC, I can design secure architectures with public and private subnets, control which traffic is allowed in or out, and safely connect my resources to the internet or keep them private. This makes VPC essential for building secure, scalable, and real-world cloud environments.

### How I used Amazon VPC in this project

I used Amazon VPC to create an isolated network where I deployed and tested my cloud resources. In the project, I set up a custom VPC with defined IP ranges, created public and private subnets, attached an internet gateway, and configured route tables, network ACLs, and security groups. I then launched EC2 instances into each subnet and used the VPC networking controls to manage connectivity between them and to the internet. This allowed me to securely test internal communication using ping and external access using curl.

### One thing I didn't expect in this project was...

One thing I didn’t expect in this project was how many layers of networking controls could block connectivity at the same time. Even when my route tables were configured correctly, the connection still failed because both the network ACL and the security group were blocking ICMP traffic. It was surprising to see that I had to allow the same traffic in multiple places before communication worked, which really highlighted how important it is to troubleshoot VPC issues step by step.

### This project took me...

This project took me around 2 to 3 hours to complete. Most of the time was spent carefully setting up the VPC resources, launching the EC2 instances, and troubleshooting connectivity issues between the public and private subnets. Taking the time to investigate security groups and network ACLs helped reinforce the concepts, so the duration felt worthwhile for the amount I learned.

---

## Connecting to an EC2 Instance

Connectivity refers to the ability of your resources like EC2 instances, subnets, or VPCs to communicate with each other or with external networks. In this context, it means being able to successfully connect to your EC2 instance using tools like SSH or EC2 Instance Connect, ensuring that data and commands can flow between your local machine, the public server, and other instances in the VPC. Good connectivity shows that networking components such as route tables, security groups, and IP addresses are correctly configured and working as intended.

In this step, I was trying to connect to my jhulz-Public-Server-1 to verify that it was accessible from the AWS Management Console and to test my VPC’s public connectivity.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-connectivity_88727bef)

---

## EC2 Instance Connect

EC2 Instance Connect is a feature that lets me securely access an EC2 instance using SSH directly from the AWS Management Console without manually handling key pairs. Normally, connecting via SSH requires generating a key pair, associating the public key with the instance, storing the private key locally, and using an SSH client. With EC2 Instance Connect, AWS automatically generates a temporary key, links it to the instance, and allows a short-time SSH connection simplifying access while keeping it secure.

My first connection attempt failed because of missing inbound rule in the security group. This could have been due to the public EC2 instance not having a public IP assigned, the security group blocking inbound SSH traffic, or the key pair not being correctly associated with the instance. Once I identified and corrected these issues like enabling a public IP and allowing SSH in the security group the connection succeeded.

I fixed the connection error by updating the public security group for my EC2 instance. I added an inbound rule allowing SSH traffic, set the type to SSH, and the source to IPv4 Anywhere (0.0.0.0/0). This allowed my local machine to connect securely to the instance over the internet, resolving the access issue.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-connectivity_1cbb1b88)

---

## Connectivity Between Servers

Ping is a network utility that I use to test whether one device can reach another over a network. It works by sending small packets of data (ICMP requests) to the target device and waiting for a response. I used ping to check connectivity between my public and private EC2 instances, which helped me confirm that the instances could communicate within the VPC and that the security groups and network settings were configured correctly.

This sent ICMP packets from my public EC2 instance to the private EC2 instance with the IP address 10.0.1.118 to test if they could communicate within the VPC. Receiving replies confirmed that the internal connectivity and security settings were correctly configured.

The first ping returned “Request timed out” or no response, which meant that the public EC2 instance could not reach the private EC2 instance initially. This usually indicates a networking or security issue, such as the private server’s security group not allowing inbound traffic from the public server, or a misconfigured network ACL or route table blocking communication. It showed that adjustments were needed to enable proper internal connectivity.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-connectivity_defghijk)

---

## Troubleshooting Connectivity

I resolved this error by updating the private server’s security group to allow inbound traffic from the public server. Specifically, I added a rule permitting the required protocol (ICMP for ping) and set the source to the public server’s security group or IP address. After applying this change, the public server was able to successfully communicate with the private server, confirming that internal connectivity within the VPC was working correctly.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-connectivity_4a9e8014)

---

## Connectivity to the Internet

curl is a command-line tool that I use to transfer data to or from a server using various protocols, most commonly HTTP or HTTPS. In practice, it allows me to send requests to a web server and see the response directly in the terminal. For example, running curl example.com fetches the HTML content of the website. It’s very useful for testing internet connectivity from an EC2 instance, checking APIs, downloading files, or debugging web servers without needing a browser.

I used the curl command to test whether my public EC2 instance could successfully connect to the internet and retrieve data from external websites. Unlike ping, which only checks basic reachability, curl confirms that application-level traffic (HTTP/HTTPS) is working correctly. By running curl example.com and receiving HTML output, I verified that my internet gateway, route table, and security group were configured properly. This helped me confirm that my public subnet and instance had full outbound internet access, not just network-level connectivity.

### Ping vs Curl

Ping and curl are different because they test connectivity at different levels of the network. Ping uses ICMP to check whether one machine can reach another and how long the response takes, but it does not transfer application data. Curl works at the application layer and is used to send HTTP or HTTPS requests to retrieve real content from a server. In my lab, ping helped me confirm basic network connectivity between my public and private servers, while curl confirmed that my public server could access and receive data from the internet.

---

## Connectivity to the Internet

The successful curl command I ran was curl https://learn.nextwork.org/projects/aws-host-a-website-on-s3. This command returned a large amount of HTML data in the terminal, which confirmed that my public EC2 instance could successfully reach the internet and retrieve web content. It verified that my public subnet, route table, internet gateway, and security group were all configured correctly for outbound internet access.

![Image](http://learn.nextwork.org/amused_brown_quiet_lemon/uploads/aws-networks-connectivity_8ee57662)

---
# Conclusion

This project showed me that more than one control can block the same connection. My routes were correct, but traffic to the private server was stopped by both the network ACL and the security group. Fixing only one would have left the connection failing, which could easily have led me to think that the fix was wrong.

I also learned to choose a test that matches the question. Ping showed that one server could reach another, while curl showed that a server could retrieve real web content. A connection can pass one test and fail the other.
---

My next step would be to remove the open remote login rule and use AWS Systems Manager Session Manager, which doesn't need any inbound ports. I would also use VPC Flow Logs to identify blocked traffic from evidence instead of checking each rule by hand.
---
