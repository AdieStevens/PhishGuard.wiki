## Progress Report Overview

In this progress report we created our server that users will be directed to when the link is clicked. This server is hosted through AWS, there is a page users will be directed to that includes a training video to try to prevent this from happening again. There is also a back-end page that tracks which users have clicked on a phishing link. Below you will find the step by step process we took to get here. 

## AWS EC2 Setup

AWS EC2 (Elastic Compute Cloud) allows you to launch virtual servers in the cloud. We used EC2 to host our Flask application and serve the phishing awareness platform.

**Launching an EC2 Instance**

1.1. Go to AWS Management Console

* Navigate to [AWS Console](https://console.aws.amazon.com/) and log in.

1.2. Go to EC2 Dashboard
* In the Services menu, select EC2.

1.3. Launch an Instance
* Click on Launch Instance.
* Name it: Phishing Awareness Server.

1.4. Choose an Amazon Machine Image (AMI)
* Select Ubuntu Server 22.04 LTS (HVM), SSD Volume Type.
* This is stable and secure for Flask and Nginx.

1.5. Choose an Instance Type
* Select t2.micro (Free Tier Eligible).
* This is enough for testing and lightweight web traffic.

1.6. Configure Security Group
* Allow the following Inbound Rules:
* SSH (Port 22) → To connect via SSH.
* HTTP (Port 80) → For the web server.
* HTTPS (Port 443) → For SSL/TLS (optional).

1.7. Create or Choose a Key Pair
* Select Create a new key pair.
* Download the .pem file → Keep it secure.

1.8. Launch the Instance
* Review all settings and click Launch.
* Wait for the instance to be in Running state.

**Connect to our EC2 Instance**

```
ssh -i /path/to/your-key.pem ubuntu@your-ec2-public-ip
```

```
#update system real quick

sudo apt update && sudo apt upgrade -y
```

**Install required software**

```
#Install Python and Flask
sudo apt install python3-pip -y
pip3 install Flask requests

#Install SQLite for Analytics Tracking
sudo apt install sqlite3 -y

#Install Nginx
sudo apt install nginx -y

#install Gunicorn
pip3 install gunicorn
```