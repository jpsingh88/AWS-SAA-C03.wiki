![AWS-SG-NACL (1) drawio](https://github.com/user-attachments/assets/051b065c-397f-4cc6-9012-541b36822c21)
<br><br>
Note: I've created this image using draw.io

**Introduction**

This guide will walk you through the process of creating a Virtual Private Cloud (VPC) in Amazon Web Services (AWS), focusing on setting up security using Security Groups and Network Access Control Lists (NACLs). We'll then launch an EC2 instance within this VPC and configure its security. A VPC provides a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define. Security Groups and NACLs are essential for controlling network traffic in and out of your VPC.

**Prerequisites**

*   **AWS Account:** You need an AWS account. If you don't have one, sign up at [https://aws.amazon.com/](https://aws.amazon.com/). 


**Part 1: Creating a VPC**

1.  **Sign In to the AWS Management Console:**
    *   Open your web browser and go to [https://aws.amazon.com/](https://aws.amazon.com/).
    *   Click on "Sign In to the Console."
    *   Enter your AWS account credentials.

2.  **Navigate to the VPC Service:**
    *   In the AWS Management Console, search for "VPC" and click on the "VPC" service.
![image](https://github.com/user-attachments/assets/a783f382-791e-49e8-8c42-d5b48611e2a6)
<br><br>

3.  **Create a VPC:**
    *   In the VPC Dashboard, click "Create VPC".
![image](https://github.com/user-attachments/assets/1b4c36b2-e4e5-407b-9682-4e3cc2cd56d9)
<br><br>
    *   Select "VPC and more". AWS will create subnets, route tables, and an internet gateway for you.
![image](https://github.com/user-attachments/assets/aca936bc-db0c-4fad-a91f-b6a0c48b6811)
<br><br>

4.  **Configure VPC Settings:**
    *   **Name tag:** Give your VPC a descriptive name, like "vpc-mini-project".
    *   **IPv4 CIDR block:** This defines the IP address range for your VPC.  For example, `10.0.0.0/16` will give you 65,536 private IPv4 addresses (10.0.0.0 - 10.0.255.255). Using a smaller range of IPv4 addresses for this demo
    *   **Availability Zones (AZs):** Determine how many availability zones that you want. Since this project involves 1 AZ, so I'll be selecting 1 in this scenario.
    *   **Number of public subnets:** Specify the number of public subnets needed. Selecting 1 for this scenario
    *   **Number of private subnets:** Specify the number of private subnets needed. Selecting 1 for this scenario
    *   **NAT gateways:** Selecting `In 1 AZ` for this demo
    *   **VPC endpoints:** For now, you can put it as `None`.
    *   Click "Create VPC". AWS will create the VPC and associated resources (subnets, route tables, Internet Gateway, NACL).

![image](https://github.com/user-attachments/assets/b0035f83-916e-4b62-894d-ea59e44b0170)
<br><br>
![image](https://github.com/user-attachments/assets/4899e0da-97ce-44c2-b2b6-67f21c2d0337)
<br><br>


5.  **Inspect Your VPC:**
    *   In the VPC Dashboard, click on "Your VPCs" and select the VPC you just created.
    *   Go to `Resource map` to understand about the newly created VPC.
    *   Note the VPC ID. You'll need it later.
    *   Examine the subnets that were created. You'll see both public and private subnets.

![image](https://github.com/user-attachments/assets/f95d1e69-ef9b-4804-b0c9-3c5d36502160)
<br><br>

**Part 2: Understanding Security Groups and NACLs**

*   **Security Groups:** Act as a virtual firewall *at the instance level*. They control inbound and outbound traffic for EC2 instances.

    *   **Inbound Rules:** Determine which traffic is allowed *into* the instance.  You can specify protocols (TCP, UDP, ICMP), ports, and source IP addresses or CIDR blocks.
    *   **Outbound Rules:** Determine which traffic is allowed *to leave* the instance.  Similar to inbound rules, you can specify protocols, ports, and destination IP addresses or CIDR blocks.
    *   **Default Behavior:**
        *   *Inbound:*  By default, all inbound traffic is *denied*. You must explicitly add rules to allow it.
        *   *Outbound:* By default, all outbound traffic is *allowed*.  You can restrict it if needed.

*   **Network Access Control Lists (NACLs):** Act as a virtual firewall *at the subnet level*. They control traffic in and out of subnets.

    *   **Rules:** NACLs contain numbered rules that specify whether to allow or deny traffic based on protocol, port, and source/destination IP addresses or CIDR blocks.
    *   **Rule Evaluation:** NACLs evaluate rules in numerical order. The first rule that matches the traffic determines whether it's allowed or denied.
    *   **Explicit Allow/Deny:** NACLs have both *allow* and *deny* rules. This allows you to explicitly block certain types of traffic.
    *   **Default Behavior:**
        *   NACLs contain default rules that allow all traffic in and out. However, it's a best practice to customize them.

**Key Differences Between Security Groups and NACLs:**

| Feature          | Security Group                                    | NACL                                         |
| ---------------- | ------------------------------------------------- | --------------------------------------------- |
| Level            | Instance level                                     | Subnet level                                 |
| Allow/Deny       | Only Allow                                        | Allow and Deny                               |
| Stateful/Stateless| Stateful (responses to allowed inbound traffic are automatically allowed outbound) | Stateless (rules are evaluated for both inbound and outbound traffic) |
| Evaluation       | All rules are evaluated                             | Rules are evaluated in numerical order        |

**Part 3: Launching an EC2 Instance in Your VPC**

Refer to my previous article for details on how to launch an EC2 Instance here:
https://github.com/jpsingh88/AWS-SAA-C03/wiki/Launching-a-Website-on-AWS-EC2

1.  **Navigate to the EC2 Service:**
    *   In the AWS Management Console, search for "EC2" and click on the "EC2" service.

2.  **Launch an Instance:**
    *   In the EC2 Dashboard, click "Launch Instance".

3.  **Choose an AMI:**
    *   Select an Amazon Machine Image (AMI). For this example, choose Ubuntu or Amazon Linux 2 AMI.

4.  **Choose an Instance Type:**
    *   Select an instance type. `t2.micro` is suitable for testing and is often free tier eligible.

5.  **Configure Instance Details:**
    *   **Network:** Select the VPC you created ("MyCustomVPC").
    *   **Subnet:** Choose a *public* subnet within your VPC.
    *   **Auto-assign Public IP:** Enable "Auto-assign Public IP" so your instance gets a public IP address for internet access (important for this example).
    *   Leave the other configurations as default.
![image](https://github.com/user-attachments/assets/93eb59bd-5fd3-445c-821e-65e68a6d49f7)
<br><br>
![image](https://github.com/user-attachments/assets/99a8c953-bf9f-495b-9aec-e89c8c68cec9)
<br><br>

6.  **Configure Security Group:**
    *   Select "Create a new security group".
    *   Give your security group a name (e.g., "vpc-demo-sg").
    *   Add an inbound rule to allow SSH traffic from your IP address. This allows you to connect to the instance.
        *   Type: SSH
        *   Source: My IP (AWS will detect your current IP)
![image](https://github.com/user-attachments/assets/c74aa05c-3582-4899-9be9-93490a7168e0)
<br><br>

7.  **Add Storage, Tags, and Review:**
    *   Accept the default storage settings.
    *   Add a tag (optional) for easy identification (e.g., `Name`: `vpc-demo-ec2`).
    *   Review your settings and click "Launch".

8.  **Select Key Pair:**
    *   Select an existing key pair or create a new one. Download the `.pem` file and store it securely.  You'll need this to connect to your instance.

9.  **Launch the Instance:**
    *   Click "Launch Instances".

**Part 4: Connecting to Your Instance and Testing Security**

1.  **Get Your Instance's Public IP:**
    *   In the EC2 Dashboard, find your running instance.
    *   Note its "Public IPv4 address".

2.  **Connect to Your Instance via SSH:**

    *   **Linux/macOS:**
        ```bash
        ssh -i "path/to/your/key.pem" ubuntu@your_public_ip
        ```
        (Replace `ubuntu` with `ec2-user` if you're using Amazon Linux)

    *   **Windows (PuTTY):** Use PuTTY to connect.  You'll need to convert your `.pem` file to `.ppk` format using PuTTYgen.

3.  **Install a Web Server (Example: Python Simple HTTP Server):**

    ```bash
    sudo yum update -y
    sudo yum install python3 -y
    python3 -m http.server 8000
    ```
<br>

![image](https://github.com/user-attachments/assets/e6a72190-0058-410d-b1ee-b18f923ed6cd)
<br><br>
4.  **Test Website Access:**
    *   Open your web browser and enter `http://your_public_ip:8000`.
    *   Initially, you probably *won't* see anything because the Security Group only allows SSH traffic.


5.  **Configure Security Group to Allow Web Traffic:**
    *   In the EC2 Dashboard, find the security group associated with your instance.
    *   Edit the inbound rules.
    *   Add a new rule to allow HTTP traffic (port 8000) from anywhere.
        *   Type: Custom TCP
        *   Port Range: 8000
        *   Source: Anywhere IPv4 (0.0.0.0/0)

    *   Refresh your web browser. You should now see the directory listing from the Python web server.

![image](https://github.com/user-attachments/assets/27b81f76-fdbe-4093-86ee-4dc3d622b46b)
<br><br>
![image](https://github.com/user-attachments/assets/8532bf9e-b2b5-4e60-8e29-985d19f55db8)
<br><br>

6.  **Experiment with NACLs:**
    *   Navigate to the VPC service.
    *   Click "Network ACLs".
    *   Find the NACL associated with the *public* subnet you're using.
![image](https://github.com/user-attachments/assets/5ec3787f-5015-4f69-b7d7-9819f38037d2)
<br><br>
    *   **Deny Web Traffic (NACL):** Edit the inbound rules of the NACL and add a rule with a *lower* number (e.g., 100) to *deny* traffic on port 8000 from anywhere.
        *   Rule number: 100
        *   Type: Custom TCP
        *   Port Range: 8000
        *   Source: 0.0.0.0/0
        *   Action: Deny
![image](https://github.com/user-attachments/assets/a11a64e1-5843-4218-9d96-55a2848dabc8)
<br><br>
    *   Refresh your web browser. You'll find that the traffic is now blocked, even though the Security Group allows it. This is because NACLs are evaluated *before* Security Groups.

![image](https://github.com/user-attachments/assets/84c531f2-11c9-45b6-854b-d75ca1e3780e)
<br><br>


    *   **Allow Web Traffic (NACL):**  Edit the inbound rules. Set a rule with a lower number to allow traffic.
        *   Rule number: 100
        *   Type: Custom TCP
        *   Port Range: 8000
        *   Source: 0.0.0.0/0
        *   Action: Allow
    *   Refresh your web browser. The website should work again.
![image](https://github.com/user-attachments/assets/ae8f89b2-7470-4fea-ac40-40979dedefee)
<br><br>
![image](https://github.com/user-attachments/assets/4b164dda-05c3-4e4f-ac34-4d78abbe209f)

<br><br>


**Part 5:  Important Security Considerations**

*   **Least Privilege:** Only allow the minimum necessary traffic in your Security Groups and NACLs. Avoid allowing "all traffic" from "anywhere."
*   **Regularly Review Rules:** Periodically review your Security Group and NACL rules to ensure they are still appropriate and secure.
*   **Stateful vs. Stateless:** Remember that Security Groups are stateful, while NACLs are stateless. This affects how responses to traffic are handled.
*   **Shared Responsibility:** Remember that AWS has the fundamental responsibility to add security, however, security should be a shared responsibility with the AWS admins.

**Conclusion**

You've now created a secure VPC, launched an EC2 instance within it, and learned how to use Security Groups and NACLs to control network traffic. Keep playing and experiment with the configuration!
