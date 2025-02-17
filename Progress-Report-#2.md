## Progress Report Overview

Our biggest problem so far was that our phishing emails were just being sent to spam and not in the inbox. To get around this issue there were a couple things we had to do:

**1. Purhcased a Custom Domain:**

Why: 

1. Using a custom domain makes emails look more legitimate 
2. Free email services such as Gmail do not allow custom name spoofing

What we did:

1. Bought the domain 'phishguardsecurity.com' through Namecheap
2. Noted down DNS settings (SPF, DKIM and MX records) and deleted the rest that we were not using

**2. Set up Mailgun for Email Sending:**

Why: 

1. Mailgun is a cloud-based email service that allows bulk email sending
2. Needed an SMTP Provider to send emails from phishguardsecurity.com
3. Trusted cloud-based service so more chance of getting to inbox

What we did: 

1. Create Mailgun account

2. Added Domain (phishguardsecurity.com) to mailgun 

3. Verified our domain by adding DNS Records 

* Added Sender Policy Framework (SPF): Tells mail servers which IPs are allowed to send emails from phishguardsecurity.com

* Added DomainKeys Identified Mail (DKIM): Digitally signs emails to verify they were sent from an authorized server 

* Added Domain-based Message  Authentication (DMARC): Tells mail servers how to handle unverified emails. 

 
