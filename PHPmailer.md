* Typesetter 5.2 uses Phpmailer 5.2.7. 

* Typesetter 5.5 p8.3 will have phpmailer 6.9.1 in short :

The configuration can be tricky (several fields): 

1. The standard after Typesetter-setup is the integrated php-mail (AutomatedSender@yourdomain.com) for which only the email of the administrator is necessary. 
2. Alternatives use the smtp-protocol  :  

a : Google has smtp.gmail.com" (Port 465 or 587) ---  SSL (Port 465) and TLS and STARTTLS (Port 587)

b : Microsoft : SMTP AUTH client submission endpoint smtp.office365.com ; SMTP port 587 , SMTP encryption STARTTLS (also : smtp-mail.outlook.com )

There is a tool "https://www.heise.de/download/product/smtptool-65510" for problems with individual email-providers.

(will be continued with pictures etc.)