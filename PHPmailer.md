* Typesetter 5.2 uses Phpmailer 5.2.7. 

* Typesetter 5.5 p8.3 will have phpmailer 6.9.1 in short :

The configuration can be tricky (several fields): 

1. The standard after Typesetter-setup is the integrated php-mail (AutomatedSender@yourdomain.com) for which only the email of the administrator is necessary. 

2. Sendmail [https://tecadmin.net/install-sendmail-on-ubuntu/](Sendmail) is very old and no more a standard. You should check if it is installed in Your linux-server. (In phpmailer.php line 222 : public $Sendmail = '/usr/sbin/sendmail'; stands the standard path; in Emailer.php line 190 : function Sendmail_Path() with the default path '/usr/sbin/sendmail'; ) Many systems install alternatives like ''postfix''.

3. Alternatives use the smtp-protocol (disadvantage : the mail-password of the provider is stored in Typesetter; advantage : The mail can be send encryted with TLS) :  

a : Google has smtp.gmail.com" (Port 465 or 587) ---  SSL (Port 465) and TLS and STARTTLS (Port 587)

b : Microsoft : SMTP AUTH client submission endpoint smtp.office365.com ; SMTP port 587 , SMTP encryption STARTTLS (also : smtp-mail.outlook.com )

* Some SMTP servers can forbid connections from "outsiders". Some SMTP servers don't support SSL (or TLS) connections.
** BUT there is one new problem** : Many email - providers use now  Oauth or Oauth2 (with second key send by Sms) , and for them a oauth-client is necessary. 

Therefore You will have to use a email-provider without this feature, in the most simple case an email account of Your website-provider.

There is a tool "https://www.heise.de/download/product/smtptool-65510" for problems with individual email-providers.

(will be continued with pictures etc.)