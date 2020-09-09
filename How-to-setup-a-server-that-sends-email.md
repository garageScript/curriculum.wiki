# Intro

Setting up an email server is hard. When I started on this journey I didn't know what the keywords are. When you don't know what the keywords are, it is difficult to find the content you need to understand how it works. If you simply looked up `how to send emails`, you will get pagefuls of tutorials telling you how to connect to `gmail smtp`, `SES smtp`, etc. Very few article on how to setup your own server that sends emails, to run your own email delivery service.

This article teaches you how to setup an run your own server that deliver your emails directly. 

# Steps

Below will be a list of steps that you should do to set it up.

## port 25?

Make sure Port 25 is turned on. Sending emails requires back and forth communication between computers. Because of spam, most hosting companies block port 25. [Hostwinds](https://www.hostwinds.com/) ([referral](https://www.hostwinds.com/)) is an example of a hosting company that allows port 25 by default (we tested this tutorial on their $5 server - Ubuntu 18.04).

After you ssh in, there may be a firewall blocking the port so make sure you allow it: `ufw allow 25`

## Setup and try

We will use an application called `sendmail` so you need to install it 

```
sudo apt install sendmail
```

With that in the system, shoot off a message! **Do not** send to a gmail or an email powered by google. If you do this without your server configured correctly (covered in the later sections), your server's ip will be blacklist and may take 2 weeks to remove after filling out [this blacklist removal form](https://support.google.com/mail/troubleshooter/2696779). Instead, you can generate emails on the fly with this really cool tool called [ethereal.email](https://ethereal.email/create).

```
sendmail -v kurt.fahey@ethereal.email
Subject: sample email subject here
email body goes here. 
.
```

Make sure you hit that enter-period-enter to exit out of the program. You should see messages output from the console. If you do not, you can find the logs in `/var/log/mail.log`. 

## Becoming Legit

Now that you can send a shitty email (that will probably get your server immediately blacklisted), it is time to make it legit. 

### Domain

First you need a domain name. We got our domain name from [godaddy](https://www.godaddy.com/) ([referral](https://www.godaddy.com/)). For the rest of the example we will be using our domain `m8l.me`. We want our email server to be recognizable by name (`smtp.m8l.me`) so we added an `A` record for `smtp.m8l.me` to point to the ip address of our server. 

