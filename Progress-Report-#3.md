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
* TCP (port 5000) Source 0.0.0.0/0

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

## Deploy Flask

1. Created project directory

```
mkdir phish-awareness
cd phishing-awareness
```

2. Create flask App file

```
sudo nano app.py
``` 

```
from flask import Flask, request, render_template, redirect
import sqlite3
from datetime import datetime

app = Flask(__name__)

# Create or connect to SQLite database
def init_db():
    conn = sqlite3.connect('analytics.db')
    c = conn.cursor()
    c.execute('''
        CREATE TABLE IF NOT EXISTS clicks (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            email TEXT,
            timestamp TEXT
        )
    ''')
    conn.commit()
    conn.close()

# Landing Page with Video
@app.route('/')
def index():
    return render_template('index.html')

# Tracking Endpoint
@app.route('/track')
def track():
    email = request.args.get('email')
    timestamp = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    
    # Save to SQLite
    conn = sqlite3.connect('analytics.db')
    c = conn.cursor()
    c.execute("INSERT INTO clicks (email, timestamp) VALUES (?, ?)", (email, timestamp))
    conn.commit()
    conn.close()

    # Redirect to Video Page
    return redirect('/video')

# Video Page
@app.route('/video')
def video():
    return render_template('video.html')

# Admin Dashboard for Analytics
@app.route('/admin')
def admin():
    conn = sqlite3.connect('analytics.db')
    c = conn.cursor()
    c.execute("SELECT email, COUNT(*) as clicks FROM clicks GROUP BY email")
    analytics = c.fetchall()
    conn.close()
    return render_template('admin.html', analytics=analytics)

if __name__ == '__main__':
    init_db()  # Initialize the database
    app.run(host='0.0.0.0', port=5000)
```

This flask app servers a landing page with our educational video (which is not yet been created), a tracking endpoint to log clicks, and an admin dashboard to visualize click statistics

**Create Templates for Web Pages**

```
mkdir templates
cd templates
```
index.html: 

```
# Very basic landing page
<!DOCTYPE html>
<html>
<head>
    <title>Phishing Awareness</title>
</head>
<body>
    <h1>Welcome to Phishing Awareness Training</h1>
    <p>Learn how to avoid phishing emails and keep your data safe.</p>
    <a href="/video">Watch Video</a>
</body>
</html>
```

video.html: 

```
<!DOCTYPE html>
<html>
<head>
    <title>Phishing Awareness Video</title>
</head>
<body>
    <h1>Phishing Awareness Video</h1>
    <iframe width="560" height="315" src="https://www.youtube.com/our/soon/to/be/video/link" 
        frameborder="0" allowfullscreen></iframe>
</body>
</html>

```

admin.html: 

```
<!DOCTYPE html>
<html>
<head>
    <title>Admin Dashboard - Analytics</title>
</head>
<body>
    <h1>Phishing Awareness Analytics</h1>
    <table border="1">
        <tr>
            <th>Email</th>
            <th>Clicks</th>
        </tr>
        {% for row in analytics %}
        <tr>
            <td>{{ row[0] }}</td>
            <td>{{ row[1] }}</td>
        </tr>
        {% endfor %}
    </table>
</body>
</html>
```

**Run application**

```
python3 app.py
```

Now we can browse to our website by visiting 

1. http://ec2-ip-address:5000
2. http://ec2-ip-address:5000/admin
3. http://ec2-ip-address:5000/video

## Securing our Server with HTTPS

**Domain Name poiting to our Instances public IP**

1. Go to Namecheap
2. Go to Dashboard -> Domain List
3. Click on our domain (phishguardsecurity.com) and click manage
4. Go to advanced DNS tab
5. Add an A Record with our IP 
6. Add a CNAME record with our hostname 
7. Wait to verify -> once verified we can browse to our site by visiting 'http://www.phishguardsecurity.com'

**Configure Nginx as a Reverse Proxy**

1. Create nginx config file

```
sudo nano /etc/nginx/sites-available/phishing-awareness
```

Added the following configurations

```
server {
    listen 80;
    server_name phishguardsecurity.com www.phishguardsecurity.com;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Static Content Caching
    location ~* \.(css|js|jpg|png|gif|ico|svg)$ {
        expires 30d;
        add_header Cache-Control "public, no-transform";
    }
}
```

2. Enable configurating and restart nginx

```
sudo ln -s /etc/nginx/sites-available/phishing-awareness /etc/nginx/sites-enabled
sudo nginx -t  # Test the configuration
sudo systemctl restart nginx
```

3. Allow HTTP and HTTPS in Firewall

```
sudo ufw allow 'Nginx Full'
```

**Install Cerbot and creating SSL Certificate**

1. Install certbox and nginx plugin

```
sudo apt install certbot python3-certbot-nginx -y
```

2. Obtain and Install SSL Certificate

```
sudo certbot --nginx -d phishguardsecurity.com -d www.phishguardsecurity.com
```

3. Test SSL Configuration

```
sudo nginx -t
sudo systemctl reload nginx
```

4. Verify HTTPS is working 

* browse to 'https://phishguardsecurity.com' or 'https://www.phishguardsecurity.com'

## Update python script

1. Now we can go back to our python tracking link generator script and change the configuration to add our server name: 

```
import urllib.parse

# List of emails you want to track
emails = ["adie.stevens@mymail.champlain.edu", "adie.snevets@gmail.com"]

# Your tracking server domain
tracking_server = "https://phishguardsecurity.com"

# Generate unique tracking links
for email in emails:
    encoded_email = urllib.parse.quote(email)  # Encode email for URL safety
    tracking_link = f"{tracking_server}?email={encoded_email}"
    print(tracking_link)](https://phishguardsecurity.com/track?email=adie.stevens%40mymail.champlain.edu)
```

2. Then when we run the script we get the following results: 

![image](https://github.com/user-attachments/assets/e19a24a6-fa3b-4ef2-8e74-dbfa44b4fa85)

3. Now we can add these links into our phishing emails: 

```
tracking_link = "https://phishguardsecurity.com/track?email=adie.stevens%40mymail.champlain.edu"
```

4. Then when we click this link we get redirected to this page

![image](https://github.com/user-attachments/assets/6ff4f47b-5abf-4703-b1fd-17529ab5a04f)

**NOTE:** It does not look great but we are gonna do some fine tuning soon to make it look better

## Creating Admin Dashboard with Graphs and Analytics

Now our dashboard at the moment just has a table that is pulled from our SQL database that does not look great and we want to feed that data into a some sort of graph for it to be easier to look at. To do so we have to do the following: 

**Update App.py to provide analytics**

1. Add a new endpoint for JSON data

```
@app.route('/analytics-data')
def analytics_data():
    conn = sqlite3.connect('analytics.db')
    c = conn.cursor()
    c.execute("SELECT email, COUNT(*) as clicks FROM clicks GROUP BY email")
    analytics = c.fetchall()
    conn.close()

    # Prepare data for Chart.js
    emails = [row[0] for row in analytics]
    clicks = [row[1] for row in analytics]

    return {'emails': emails, 'clicks': clicks}
```

* This queries the dtabase for the number of clicks per email 
* It returns the JSON data, which is perfect for feeding into chart.js

2. Update admin.html for Visual Graphs

```
<!DOCTYPE html>
<html>
<head>
    <title>Admin Dashboard - Phishing Awareness Analytics</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            padding: 20px;
        }
        .container {
            width: 80%;
            margin: auto;
        }
    </style>
</head>
<body>
    <h1>Phishing Awareness Analytics</h1>
    <div class="container">
        <canvas id="clickChart"></canvas>
    </div>

    <script>
        // Fetch the analytics data from Flask
        fetch('/analytics-data')
            .then(response => response.json())
            .then(data => {
                const ctx = document.getElementById('clickChart').getContext('2d');
                new Chart(ctx, {
                    type: 'bar',
                    data: {
                        labels: data.emails,
                        datasets: [{
                            label: 'Clicks Per Email',
                            data: data.clicks,
                            backgroundColor: 'rgba(54, 162, 235, 0.6)',
                            borderColor: 'rgba(54, 162, 235, 1)',
                            borderWidth: 1
                        }]
                    },
                    options: {
                        scales: {
                            y: {
                                beginAtZero: true,
                                title: {
                                    display: true,
                                    text: 'Number of Clicks'
                                }
                            }
                        }
                    }
                });
            });
    </script>
</body>
</html>
```

* This displays clicks per email 
* Chart.js provides animations and hover effects
* Added coloring scheme for visually appealing and easy to read effect

3. Verify dashboar : 

![image](https://github.com/user-attachments/assets/cef28913-9846-4ca8-bf7d-79a8a483d4f3)

## Securing Admin Dashboard
