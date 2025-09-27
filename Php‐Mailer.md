* Typesetter 5.2 uses Phpmailer 5.2.7. 
* Typesetter 5.3 p8.3 has now phpmailer 6.9.1 :

### php-mail() is often out of [DMARC](https://github.com/gtbu/Typesetter-5.3-p8/wiki/Php%E2%80%90Mailer#dmarc)-Reasons dead  

The configuration has 4 main - parameters and can be tricky (several fields): 

![SMTP-Contact](https://github.com/gtbu/Typesetter5-Versions-Themes-Plugins/blob/main/x_Addons/contact-smtp.jpg)

![Standard contact form](https://github.com/gtbu/Typesetter5-Versions-Themes-Plugins/blob/main/x_Addons/contact-mail.png)

1. The standard after Typesetter-setup is the integrated php-mail (AutomatedSender@yourdomain.com) for which only the email of the administrator is necessary. If You use it, then You must **remove the hook** which is active in the above picture : 
**The hook is necessary if You use SMTP, because otherwise the AutomatedSender@mailer.com will be send and the smtp-server rejects the mail. **
For php-mail You should remove the hook.

***

2. Sendmail [https://tecadmin.net/install-sendmail-on-ubuntu/](Sendmail) is very old and no more the standard. You should check if it is installed in Your linux-server. (In phpmailer.php line 222 : public $Sendmail = '/usr/sbin/sendmail'; stands the standard path; in Emailer.php line 190 : function Sendmail_Path() with the default path '/usr/sbin/sendmail'; ) Many systems install alternatives like ''postfix''.

***

3. Alternatives use the [https://de.wikipedia.org/wiki/Simple_Mail_Transfer_Protocol](**SMTP-Protocol**) (disadvantage : the mail-password of the provider is stored in Typesetter; advantage : The mail can be send encryted with TLS)  

* For smtp and smtp-auth : Please do not forget to set the hook into the standard contact-form: 

The sender is now  **Your email-address** like :  Your.user@emaildomain.com (or as above : peter.smith@mailer.com ) and beyond Your.user (instead of AutomatedSender@Yourdomain.com and AutomatedSender ) - please change it and **save** !

In the top - form (advanced) choose smtp and fill in the parameters of Your provider as in the examples.

......................................................................................

a : Google has smtp.gmail.com" (Port 465 or 587) ---  SSL (Port 465) and TLS and STARTTLS (Port 587)

b : Microsoft : SMTP AUTH client submission endpoint smtp.office365.com ; SMTP port 587 , SMTP encryption STARTTLS (also : smtp-mail.outlook.com )

* Some SMTP servers  forbid connections from "outsiders". Some SMTP servers do not support SSL (or TLS) connections.

* **BUT there is one new problem** : Many email - providers use now Oauth2 (with second key send by Sms) , and for them a oauth2-client is often necessary(a phpmailer-feature for which the installation of special apis would be necessary). 

Therefore You will have to use a email-provider without this feature, in the most simple case an email account of Your website-provider.

* There is a tool "https://www.heise.de/download/product/smtptool-65510" for problems with individual email-providers. 

* [Webserver Mailcheck](https://de.ssl-tools.net/subjects/3415d573b0183042663d7ae2323e0ff0e7604980) - online

**Some firewalls of shared hosting - providers may block the connection to the external email-provider and allow SMTP first with higher paid accounts.**

***
### Emailer.php 
In line 32 the code is : case 'smtpauth':<br />
					$this->SMTPAuth = true;<br />
					$this->Username = \gp\tool::ConfigValue('smtp_user','');<br />
					$this->Password = \gp\tool::ConfigValue('smtp_pass','');<br />
				case 'smtp';<br />
					$this->IsSMTP();<br />
In configuration.php are actual parameters . <br />
Line 32 ...... <br />         'mail_method'	=> '', <br />
                        'sendmail_path'	=> '', <br />
			'smtp_hosts'	=> '', <br />
			'smtp_user'	=> '', <br />
			'smtp_pass'	


 If You want to see details of the protocol , You can add    $this->SMTPDebug = 2; ( or 3 ) behind line 26 or 27

*** 
### DKIM : Safety for pishing 
If You use a personal email-sender, you should make a [Dns - DKIM-Entry](https://en.wikipedia.org/wiki/DomainKeys_Identified_Mail) into the dns of your domain and in php-mailer : $mail->DKIM_domain = 'example.com';

*    This means the outgoing email will be signed as coming from the "example.com" domain.

*   The recipient's mail server will check the DKIM signature against the public key in the DNS record for example.com
 (specifically, a subdomain like default._domainkey.example.com).

Purpose of DKIM Domain
*    Authenticates the domain as the sender, helping prevent spoofing.

*    Verifies email integrity, ensuring it hasn't been altered in transit

Is used for reputation and deliverability, as reputation can be tracked per DKIM domain. During DKIM setup, the domain owner generates a cryptographic key pair. The private key is used to sign emails, while the public key is published in a DNS TXT record under this DKIM domain so recipients can verify the signature

* You can generate a DKIM key pair manually using utilities such as openssl on your server or use an online DKIM generator (e.g. PowerDMARC, EasyDMARC). The private key remains secret and is stored on your mail server (e.g. in the configuration of Postfix, Exim or similar).

* In summary:

$mail->DKIM_domain should be set to the domain name for which you have published the DKIM public key in DNS, and which you want to claim authorship of the signed emails

***
# DMARC 
Email providers (like mail.de, but also recipients like GMX, Gmail, etc.) have tightened their security policies (DMARC).

The old, insecure php-mail() function is blocked because the emails look like fakes. Authenticated SMTP sending fails if the password in the CMS is no longer current or an app password is required.

Not a single email leaves your website reliably anymore. This affects everything: contact forms, system notifications, and most importantly, password reset links.

So your observation is not "just another problem," but the most serious consequence of the original problem.
This underscores the urgency of implementing a working solution.

You can no longer consider the php-mail() function an option. It has become unusable for professional use.

The solution is still the same, but its importance has now become even clearer. You'll need to set up a secure and authenticated SMTP method to restore basic website functionality.

My strongest recommendation remains the option of a dedicated email account that supports app passwords.

Concrete action plan:

Take 10 minutes and create a new, free Google account, for example. 

Name it something like mailer.yourwebsite@gmail.com. This account will be used exclusively for sending emails from your website.

Enable two-factor authentication (2FA) for this new account. This is mandatory to unlock the next step.

Create an app password. Google will give you a 16-character string without spaces. Copy it.

Go to the Typesetter  configuration. Enter the following SMTP information:

SMTP Server: smtp.gmail.com

SMTP Port: 465 (with SSL/TLS) or 587 (with STARTTLS). Both work with Google.

Username: mailer.yourwebsite@gmail.com (your full new Gmail address)

Password: The 16-character app password you just generated (NOT the main Google Account password).

Once you've set this up, all of your website's email features—contact forms, system messages, and especially the "Forgot Password" feature—will work reliably and securely again. This solves all of the problems described above in one fell swoop.

P.S. ....or choose an email-provider without such strong security (but how long ?)