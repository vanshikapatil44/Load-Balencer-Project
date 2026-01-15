# **AWS Auto Scalling Group With Application Load Balancer**
## Introduction
**AWS Auto Scaling Group with Application Load Balancer (ALB) — Short Introduction**

An **AWS Auto Scaling Group (ASG)** automatically adjusts the number of EC2 instances based on demand, while an **Application Load Balancer (ALB)** distributes incoming traffic across those instances. Together, they provide **high availability, scalability, and fault tolerance** for applications.

The ALB routes HTTP/HTTPS requests to healthy instances in the Auto Scaling Group using target groups and health checks. When traffic increases, the ASG launches new instances and the ALB starts sending traffic to them automatically. When demand decreases, unused instances are terminated, helping optimize cost.

This combination is commonly used for **web applications and APIs** that need to handle variable traffic reliably and efficiently.

Each Auto scalling group users a different Scalling policy:
- **Home**-Dynamic Auto Scalling (CPU based)
- **Mobile**-Static Auto Scalling (fixed capacity)
- **Laptop**-Schedualed Auto Scalling (Fixed based)

## Architecture Diagram
![](./images/archi.jpeg)
## Step by step project implementions
# step 1:-
## Lunch Templet
A **Launch Template** is an **AWS EC2 resource** that defines the settings used to launch EC2 instances. It includes details like the **AMI**, **instance type**, **key pair**, **security groups**, **storage**, and **user data**.

It is mainly used with **Auto Scaling Groups** to automatically create EC2 instances with the same configuration, ensuring **consistency, scalability, and easy management**.

![](./images/l1.png)

# Step 2:-
## Add User Data Script (Microservice Application)

**Home Service**

```bash
#!/bin/bash
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
echo "<h1>This is Home page $(hostname -f)</h1>" > /var/www/html/index.html
```
**Mobile Service**

```bash
#!/bin/bash
sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
sudo mkdir /var/www/html/mobile
echo "<h1>This is mobile page $(hostname -f)</h1>" >
/var/www/html/mobile/index.html
```
**Laptop Service**
```bash
#!/bin/bash
sudo yum update -y 
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
sudo mkdir /var/www/html/laptop
echo "<h1>This is laptop page $(hostname -f</h1>" >
/var/www/html/laptop/index.html
```

# Step 3:-
##  Create an Auto Scaling Group
An Auto Scaling Group (ASG) is a cloud feature (commonly used in AWS) that automatically manages a group of servers to keep an application running smoothly.

- **Key purposes of an Auto Scaling Group**:

- **High availability** – replaces unhealthy servers automatically

- **Scalability** – handles changing traffic without manual work

- **Cost savings** – runs only the servers you need

![](./images/l2.png)

# Step 4:-
## Create a Target Group
- A **Target Group** is used by a load balancer to **send traffic to the correct servers** and make sure only **healthy servers receive requests**.
- A target group ensures traffic is distributed safely and efficiently to available resources.

![](./images/target.png)

# Step 5:-
## Create Load Balencer
A load balancer shares incoming traffic between multiple servers.

Think of it like a traffic controller that makes sure no single server gets overloaded.

If one server is busy or goes down, the load balancer sends users to another working server.

This helps websites and apps stay fast, stable, and available.

It improves performance, reliability, and user experience.

![](./images/load%20balencer.png)


# Step 5:-
## Target Group Attached with Load balencer
**Target Group attached with Load Balancer** means a **group of servers (targets) that receive traffic from the Load Balancer**, helping share the load and keep the system fast and reliable.

![](./images/l4.png)

# Step 6:-
## Add Lisner Rule
 
A **Listener Rule** in a Load Balancer **defines how incoming traffic is handled and routed** to different target groups based on conditions like URL, host, or HTTP headers. It helps control traffic flow and improve application efficiency.

![](./images/lisnerrule.png)

# Step 6:-
## Final Click
- Access the ALB DNS name in a browser
Test the following paths:
- / → Home page
- /mobile → Mobile page
- /laptop → Laptop page
- This is home page:
![](./images/home.jpeg)

- This is Mobile page:
![](./images/laptop.png)

- This is laptop page
![](./images/lap.jpeg)

# Summry

**Project Summary:**
This project creates an **AWS Auto Scaling Group** with an **Application Load Balancer** and a **Target Group** using a **Launch Template**. It automatically **scales servers up or down** and **distributes traffic efficiently**, ensuring the application stays **available and performs well**.





 