## Progress Report Overview 

In this progress report we did the following: 

1. Got test group of users

2. Sent out phishing emails

3. Analyzed Results

## Finding our Group

We got permission from Ryan Gillen to do some Phishing Email test on users who work at the Leahy Center. We got emails from two different types of groups that work at the Leahy Center. 

**Group #1:** Group number 1 was filled up with users that are not on any sort of IT Team. Leahy Center is surronded around Cyber Security and Digital Forensics so this group only consisted of 4 people. 

**Group #2:** Group number 2 was filled up with users that are on some sort of IT Team, whether it is system administrator or security team. This consisted of 10 users total. 

The goal was to run the SAME exact phishing emails to each group and analyze which group had more clicks. Again the first group only had 4 users in it, however, that is the best we could do for non-IT Team related employees. 

## Phishing Emails

In our Progress report #4 we created the phishing email templates that we were going to send out. We then took these templates and duplicated them to each user, then all we had to change was the tracking link and the reciever email. 

We split it out between two days - just so our email didn't get blocked for any sort of spam filters sent. 

**Day 1:** We sent out our first canvas templated phishing emails to the non-IT employees in the morning time. Then later that day we sent them the Linkedin templated phishing email.

**Day 2:** We did the exact same thing but to the IT-Team related employees. 

To double check to make sure our emails sent through, our SMTP Provider 'Mailgun' provides sending logs that tells us if these emails were not only accepted but delivered to the end user. So far every email was accepted and delivered then we were able to gather our analysis. 

## Analyse 

We have a spreadsheet that includes every single detial such as, email, phishing template, clicks, timestamp etc... These will be turned into a more visually pleasing chart in the near future once we finetune some of our data and make sure we have everything we need. 

For now we can look at our Admin page on our AWS Phishguardsecurity server. This admin page is connected to our sqlite database that shows us who has clicked a phishing link: 

<img width="1006" alt="image" src="https://github.com/user-attachments/assets/ab27355b-e126-46d0-b0be-bfc7ba3b0f0c" />

As you can see we did not add any emails to this image for privacy reasons. However, we had users from the IT-Team click on phishing links and users from Non-IT Teams click the link: 

**Group 1:** 2 users phished (%50)

**Group 2:** 4 users phished (%40)


## Next Steps

1. Bigger Test Group -> More accurate results. 