## Progress Report Overview

Our biggest problem so far was that our phishing emails were just being sent to spam and not in the inbox. To get around this issue there were a couple things we had to do:

**1. Purhcased a Custom Domain:**

Why: 

1. Using a custom domain makes emails look more legitimate 
2. Free email services such as Gmail do not allow custom name spoofing

What we did:

1. Bought the domain 'phishguardsecurity.com' through Namecheap
2. Noted down DNS settings (SPF, DKIM and MX records) and deleted the rest that we were not using

**2. Set up Mailgun SMTP for Email Sending:**

Why: 

1.Mailgun allows programmatic email sending via SMTP.
2.SMTP simulates real email servers, making emails appear more legitimate.
3.Can send bulk emails with tracking links.

What we did: 

1. Created a Mailgun account and added phishguardsecurity.com.
2. Configured Mailgun’s SMTP server (smtp.mailgun.org).
3. Generated Mailgun SMTP credentials (username & password).

**3. Verified & Modified DNS Records for Authentication**

Why:

1. Unverified emails get flagged as spam or blocked
2. SPF, DKIM, and DMARC tell mail providers that our emails are authentic.

What we did: 

1. Added Sender Policy Framework (SPF): Tells mail servers which IPs are allowed to send emails from phishguardsecurity.com
2. Added DomainKeys Identified Mail (DKIM): Digitally signs emails to verify they were sent from an authorized server 
3. Added Domain-based Message  Authentication (DMARC): Tells mail servers how to handle unverified emails. 

**4. Modified Python Script & Email Content to Avoid Phishing Detection**

Why: 

1.Even with Mailgun authentication, email content still looked suspicious.
2. Gmail uses AI-based filters to detect phishing.
3. Needed to make the email less "phishy" but still convincing.

What we did: 

1. Modified the email subject line → Removed trigger words like “urgent” and “message waiting.”
2. Changed the email body wording → Made it more generic (e.g., "Check your profile" instead of "Read your message").
3. Used a tracking subdomain (track.phishguardsecurity.com) instead of a raw IP address. (This is a place holder until we have an actual server setup) 
3. Slightly randomized email wording per recipient to avoid bulk detection.

**Next Step:**

1. Google Workspace SMTP: We want to try Google Workspace SMTP to see if we can create me convincing emails that can make it through the spam filter into the inbox. This will be a quick easy test. All we will do is take an email that got detected as spam with Mailgun and try it with Google Workspace SMTP. 

2. Depending on the results of number 1. We will purchase a mailgun subscription to get our own IP address rather than using shared ones as shared IP addresses can make our domain less trusted when sending emails

3. Set up our public facing server either with AWS or through Mailgun itself 