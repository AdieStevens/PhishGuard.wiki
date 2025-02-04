## Progress Report Overview

In this progress report we have done the following: 

1. Generated tracking links
2. Set up a new flask tracking server
3. Extracted the emails of those who have clicked the link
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