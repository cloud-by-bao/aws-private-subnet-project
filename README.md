<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Creating a Private Subnet

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-private)

**Author:** Bao Luong  
**Email:** baodevops21@gmail.com

---

## Creating a Private Subnet

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-private_afe1fdbd)

---

## Introducing Today's Project!

### What is Amazon VPC?

VPC allows you to create a logically isolated section within the AWS Cloud where you can launch AWS resources in a virtual network you define.

VPC are usefule because it isolates your AWS resources, like EC2 instances and databases, from the public internet and from other customers' resources, enhancing security. You can control inbound and outbound traffic using security groups and network access control lists (NACLs). 

### How I used Amazon VPC in this project

I used VPC to then create a private subnet, a private route table, and create a private network ACL to ensure  only direct traffic to another internal resource and not to the public internet. 

### One thing I didn't expect in this project was...

One thing that I didn't expect in this project is a default network ACL and route table is set up for every VPC, so I have to create a custom network ACL and route table each time.

### This project took me...

This project took me about an hour to complete.

---

## Private vs Public Subnets

The difference between public and private subnets is that public subnet allows direct access to and from the internet, and resources that we want to keep private are in private subnet.

Having private subnets are useful because it is a secure and controlled environment for any critical resources by limiting exposure to the public internet while still enabling controlled outbound access when required.

My private and public subnets cannot have the same CIDR Address overlapping with existing Subnet.

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-private_afe1fdbd)

---

## A dedicated route table

By default, my private subnet is associated with the default public subnet which was created by AWS.

I had to set up a new route table because the default route table to the entire VPC and that routes to an internet gateway, and having that route would make the subnet public.

My private subnet's dedicated route table only has one inbound and one outbound rule that allows only direct traffic to another internal resource (instead of the public internet).

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-private_b4b904b5)

---

## A new network ACL

By default, my private subnet is associated with the default network ACL since I haven't set up an explicit association between the private subnet and another network ACL.

I set up a dedicated network ACL for my private subnet because I want the subnet to deny all inbound and outbound traffic by default, then selectively allowing specific traffic that I want to allow.

My new network ACL has two simple rules one for inbound traffic and one for outbound traffic.

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-private_1ed2cb07)

---

---
