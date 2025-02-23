**Introduction**

Welcome! This guide will walk you through the process of launching a web server on Amazon Web Services (AWS) using EC2 (Elastic Compute Cloud) and setting up a simple website. EC2 provides virtual servers in the cloud, allowing you to run applications and websites without managing physical hardware. We'll be using Linux as the operating system for our server.

**Prerequisites**

*   **AWS Account:** You'll need an AWS account. If you don't have one, you can sign up at [https://aws.amazon.com/](https://aws.amazon.com/). Note that AWS provides a Free Tier, but not all services are included. Be mindful of potential costs.
*   **Basic Computer Knowledge:** Familiarity with using a computer, internet browsing, and basic command-line concepts will be helpful.

**Step-by-Step Guide**

**Part 1: Launching an EC2 Instance**

1.  **Sign In to the AWS Management Console:**
    *   Open your web browser and go to [https://aws.amazon.com/](https://aws.amazon.com/).
    *   Click on "Sign In to the Console."
    *   Enter your AWS account credentials (email and password).

2.  **Navigate to the EC2 Service:**
    *   In the AWS Management Console, use the search bar at the top and type "EC2".
    *   Click on "EC2" from the search results to go to the EC2 Dashboard.

<img width="1035" alt="image" src="https://github.com/user-attachments/assets/6a7ec740-36f0-439f-a5d4-591d97923c7d" />
<br><br><br>



3.  **Launch a New Instance:**
    *   On the EC2 Dashboard, click the "Launch instance" button.
    *   Make sure to select the region on the top-right in which you want to create the instance.
    *   Give the Instance a name. For example, I've given the name "web-01"

<img width="1015" alt="image" src="https://github.com/user-attachments/assets/8e56a748-8d0a-4035-a2da-5b73889c4e13" />
<br><br><br>


4.  **Add Tags:**
    *   Tags are labels that help you organize and manage your resources. This step is optional, but adding a tag now can be helpful later.
    *   Click "Add Tag"
    *   Type `Name` in the Key field and `web-01` in the Value field.
    *   If you want to give additional tags, you may add `Environment` in the Key field and `dev` in the Value field and so on.
<img width="931" alt="image" src="https://github.com/user-attachments/assets/eb2e90ce-a298-4d37-895b-db35a6e37a60" />
<br><br><br>



5.  **Choose an Amazon Machine Image (AMI):**
    *   An AMI is a pre-configured template that contains the operating system and software you want to use.
    *   In the AMI selection screen, find "Amazon Linux 2023" and select it.
    *   It will be marked as "Free tier eligible".

<img width="920" alt="image" src="https://github.com/user-attachments/assets/d9ce6841-3b2b-48ae-913d-09c5a5657fa1" />
<br><br><br>



6.  **Choose an Instance Type:**
    *   The instance type determines the hardware configuration of your virtual server (CPU, memory, etc.).
    *   Select the `t2.micro` instance type. This instance type is generally free tier eligible.

<img width="918" alt="image" src="https://github.com/user-attachments/assets/b7374a38-2644-4377-8809-a433fbc6ee4d" />
<br><br><br>



7. **Select Key Pair:**
    *   You'll need a key pair to securely connect to your instance.
    *   If you don't have an existing key pair, select "Create a new key pair."
    *   Enter a name for your key pair (e.g., "web-01-key").
    *   Click "Create Key Pair" and save the `.pem` file to a secure location on your computer.  **This is very important! You won't be able to download it again.**

<img width="595" alt="image" src="https://github.com/user-attachments/assets/3d7d381f-3175-4692-9e6b-3ac10ca65708" />
<br><br><br>



8.  **Configure Network Settings:**
    *   A Security Group acts as a virtual firewall that controls traffic to and from your instance.
    *   Select "Create a new security group".
    *   Give your security group a name like "web-server-sg".
    *   Give your security group a description like "Allow HTTP and SSH traffic".
    *   Add a rule to allow HTTP (web traffic) from anywhere. Click "Add Rule".
        *   Type: HTTP
        *   Source: Anywhere
    *   Ensure that SSH rule to allow only your IP address (instead of anywhere) to connect.

<img width="859" alt="image" src="https://github.com/user-attachments/assets/4f66ccde-50d0-4305-9934-562a25624006" />
<br><br><br>

9.  **Configure Storage:**
    *   Leave the storage settings as default.


10. **Advance Details:**
    *   Under "User Data" add the following code (the purpose is to execute the script when the instance starts)

`#!/bin/bash`
`sudo yum update -y`
`sudo yum install -y httpd`
`sudo systemctl start httpd`
`sudo systemctl enable httpd`
`echo "<html><h1>Welcome to Apache Web Server on Amazon Linux!</h1></html>" >`
`/var/www/html/index.html`

<img width="642" alt="image" src="https://github.com/user-attachments/assets/a6fca76d-5301-490c-bd65-688acf0fcbc9" />
<br><br><br>

11. **Review and Launch:**
    *   Review all the settings you've configured.
    *   Click "Launch instance".

12. **View Launch Status:**
    *   You'll be redirected to a page showing the launch status.
    *   Click "View Instances" to see your instance in the EC2 Dashboard.

**Part 2: Connecting to Your Instance and Setting Up a Website**

1.  **Find Your Instance's Public IP Address:**
    *   In the EC2 Dashboard, find the instance you just launched.
    *   Select it, and look for the "Public IPv4 address" (or "Public IPv4 DNS") in the details below.  This is the address you'll use to connect to your server.

<img width="1147" alt="image" src="https://github.com/user-attachments/assets/f8d5b7e8-3742-4179-b28c-177ef893c36f" />
<br><br><br>

2.  **Connect to Your Instance Using SSH:**
    *   **Linux or macOS:** Open your terminal.
        *   Use the following command, replacing `your-key.pem` with the path to your key file and `your-public-ip` with the Public IP address you found:
        ```bash
        ssh -i "your-key.pem" ec2-user@your-public-ip
        ```
    *   **Windows (using PuTTY):**
        *   Download and install PuTTY from [https://www.putty.org/](https://www.putty.org/).
        *   Run PuTTYgen (PuTTY Key Generator).
        *   Load your `.pem` file.
        *   Click "Save private key" and save it as a `.ppk` file.
        *   Open PuTTY.
        *   Enter the Public IP address in the "Host Name (or IP address)" field.
        *   In the left-hand menu, go to "Connection" -> "SSH" -> "Auth".
        *   Click "Browse" and select your `.ppk` file.
        *   Click "Open".
        *   If prompted with the warning `PuTTY Security Alert`, click "Accept".
        *   When prompted for a login as, type `ec2-user` and press Enter.

3.  **Update Your Server:**
    *   Once connected, run the following commands to update the package manager and install updates:
    ```bash
    sudo yum update -y
    ```

4.  **Install a Web Server (Apache):**
    ```bash
    sudo yum install httpd -y
    ```

5.  **Start the Web Server:**
    ```bash
    sudo systemctl start httpd
    ```

6.  **Enable the Web Server to Start on Boot:**
    ```bash
    sudo systemctl enable httpd
    ```

7.  **Configure the Firewall:**
    *   You might need to configure the firewall to allow HTTP traffic. Run the following commands:
    ```bash
    sudo firewall-cmd --permanent --zone=public --add-service=http
    sudo firewall-cmd --reload
    ```

8.  **Create a Simple Website:**
    *   Create a basic `index.html` file:
    ```bash
    sudo nano /var/www/html/index.html
    ```
    *   Paste the following HTML code into the file:
    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <title>My First Website on AWS!</title>
    </head>
    <body>
        <h1>Hello from AWS!</h1>
        <p>This is a simple website hosted on an EC2 instance.</p>
    </body>
    </html>
    ```
    *   Press `Ctrl+X`, then `Y`, then `Enter` to save the file.

9.  **Test Your Website:**
    *   Open your web browser and enter your instance's Public IP address in the address bar.
    *   You should see your "Hello from AWS!" website.

**Part 3:  Important Considerations**

*   **Security:**
    *   Keep your key pair safe. If it's compromised, someone could gain access to your server.
    *   Regularly update your server's software to patch security vulnerabilities.
    *   Use strong passwords for any user accounts you create.
*   **Cost:**
    *   Be aware of the costs associated with running an EC2 instance. While `t2.micro` is often free tier eligible, other resources may incur charges.  Monitor your AWS billing dashboard.
    *   Stop your instance when you're not using it to avoid unnecessary costs.
*   **Storage:**
    *   The default storage is limited.  If you need more, you can add additional EBS volumes.

**Conclusion**

Congratulations! You've successfully launched an EC2 instance and deployed a simple website.  This is just a starting point. You can now explore more advanced configurations, install different web servers, and deploy more complex applications.  Good luck!

**Disclaimer:** This guide is for educational purposes and provides a basic setup.  Always research and implement security best practices for production environments. AWS pricing and services are subject to change, so always refer to the official AWS documentation.
