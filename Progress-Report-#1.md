## Progress Report Overview

In this progress report we have done the following: 

1. Generated tracking links
2. Set up a new flask tracking server
3. Extracted the emails and timestamps of those who have clicked the link
4. Update our automating phishing email script to include these links

## Generate Tracking Links

Before deploying the tracking server, we need to generate unique tracking links for each user. These links will embed their email addresses so that when they click the link, their email is captured automatically.

To do this we created the following script: 

```
import urllib.parse

# List of emails you want to track
emails = ["user1@example.com", "user2@example.com", "user3@example.com"]

# Your tracking server domain
tracking_server = "http://127.0.0.1:5000/track"

# Generate unique tracking links
for email in emails:
    encoded_email = urllib.parse.quote(email)  # Encode email for URL safety
    tracking_link = f"{tracking_server}?email={encoded_email}"
    print(tracking_link)
```

Then run the script to generate the links: 

```
python3 tracking_links.py
```

This will return something like the following: 

```
http://127.0.0.1:5000/track?email=user1%40example.com
http://127.0.0.1:5000/track?email=user2%40example.com
http://127.0.0.1:5000/track?email=user3%40example.com
```

## Set up the Flask Tracking Server

Going off of our old flask server this was pretty easy to create all we did was just change what we are extracting from the when a user clicks the link: 

```
from flask import Flask, request
import datetime

app = Flask(__name__)

@app.route('/track')
def track_email():
    email = request.args.get('email')  # Get email from URL
    if email:
        # Get the current timestamp
        timestamp = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")

        # Log email and timestamp
        with open("tracked_emails.txt", "a") as file:
            file.write(f"{email} - {timestamp}\n")

        # Display phishing warning message
        return """
        <html>
            <head>
                <title>Phishing Awareness</title>
                <style>
                    body {
                        font-family: Arial, sans-serif;
                        text-align: center;
                        margin: 50px;
                        background-color: #f8d7da;
                        color: #721c24;
                    }
                    .container {
                        padding: 20px;
                        border: 1px solid #f5c6cb;
                        background-color: #f8d7da;
                        display: inline-block;
                        border-radius: 5px;
                    }
                </style>
            </head>
            <body>
                <div class="container">
                    <h2>You Have Been Phished!</h2>
                    <p>An email will be sent to you shortly with phishing training to help prevent this in the future.</p>
                </div>
            </body>
        </html>
        """, 200

    return "No email found.", 400

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)

```

To run the server:

```
python3 server.py
```

Then to test we just navigating to one of the links I generated earlier but with my mymail.champlain.edu email and it looks like this when you click the link: 

![image](https://github.com/user-attachments/assets/1c08509a-eadb-43c4-84e2-223a5efa565b)

Then we generate a .txt file with the extracted email of the user that clicked that link: 

<img width="455" alt="image" src="https://github.com/user-attachments/assets/84c1062a-db39-4eef-b927-739136e8e029" />

So now we have obtained the email address of the user who has clicked on this email. 

## Combining this into our phishing email

Now we want to include this custome made link in our phishing email script and make our email looks legitimate. Below is the script we used to send out this phishing emails: 

```
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart

# Gmail account credentials
sender_email = "test@gmail.com"
receiver_email = "test@gmail.com"
password = "password here" 

# Web server tracking link
tracking_link = "http://127.0.0.1:5000/track?email=user1%40example.com"  # Put in our new tracking link here that we created with our script

# Create the email content
subject = "Urgent Message from LinkedIn"
disguised_link = f"https://www.linkedin.com/in/ricky-bobby"  # This is what the recipient sees

# Use HTML to format the message with line breaks and a clickable disguised link
body = f"""  
Good Afternoon,<br><br>
This is Adie from the IT Security Team. Ricky Bobby sent you an urgent message via LinkedIn. Click the link below to reply:<br><br>
<a href="{tracking_link}">{disguised_link}</a><br><br>
Thanks,<br>
Adie
"""

# Set up the MIME
message = MIMEMultipart("alternative")
message["From"] = sender_email
message["To"] = receiver_email
message["Subject"] = subject

# Attach the HTML version of the email
html_part = MIMEText(body, "html")
message.attach(html_part)

# Connect to Gmail’s SMTP server and send the email
try:
    with smtplib.SMTP("smtp.gmail.com", 587) as server:
        server.starttls()  # Secure the connection
        server.login(sender_email, password)
        server.sendmail(sender_email, receiver_email, message.as_string())
    print("Email sent successfully!")
except Exception as e:
    print(f"Error: {e}")
```

Now this will show up in the users inbox and look like this: 

![image](https://github.com/user-attachments/assets/0c6e7ad1-bff4-4f98-98b9-f21276bb939b)

Once a user clicks this link then they are redirected to our web server that tells them they have been phished and now we have extracted their emails. 