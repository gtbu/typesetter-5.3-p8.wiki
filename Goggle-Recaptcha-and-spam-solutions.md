Typesetter has under "Available plugins" an anti-spam-plugin which You can install manually. It implements a mask with a cryptokey.

Typesettercms has also inbuilt Google recaptcha. It still uses Google recaptcha v2 (2 variants) and not yet v3. You have to paste the 2 encrypted numbers of Google domain registration into the bottom mail fields.

* You can get the [both numbers at Google](https://www.google.com/recaptcha/admin/create) or reCAPTCHA keys [for websites multilang](https://cloud.google.com/recaptcha/docs/create-key-website)

Recaptcha does not function if a provider has disabled sockets (example : free bplaced.net ).

***  Google migrates Recaptcha to the cloud . From 2026 recaptcha costs after [10000 hits](https://cloud.google.com/recaptcha/docs/compare-tiers). 
You have to "Enable Billing". You can delete or [modify your keys](https://cloud.google.com/recaptcha/docs/manage-keys) at google-cloud. 

There are also several [alternatives](https://zyszys.github.io/awesome-captcha/) und [captcha-image](https://fixthephoto.com/best-free-captcha-sources.html) - sites like [HCaptcha](https://github.com/hCaptcha/vanilla-hcaptcha).

***

For implementation of the new ["recaptcha v3"](https://developers.google.com/recaptcha/docs/v3)  You can add the html-code of the following examples with "ckeditor -> source-code" into the contact-page and the necessary php-code into the settings.php (also links to javascript-files) , which You will find parallel to the template.php of the selected theme. 

* "dev.to - [recaptcha 3](https://dev.to/thedevdrawer/implementing-recaptcha-v3-1mm6)

* "Stackoverflow : [recaptcha 3 - example](https://stackoverflow.com/questions/51507695/google-recaptcha-v3-example-demo)

** Another possibility for V3 is [this recaptcha v3](https://github.com/gtbu/Contact-Form-PHP-25) - code. You can for example add the Ajax-js to the settings.php and import the ajax-php into the template.php

*** For simple security is a spam-plugin with numbers in the CMS under "available plugins".

***

Another protection is an Apache-Filter like [SpamAssassin](https://en.wikipedia.org/wiki/Apache_SpamAssassin).

*** However, there is one type of spam that cannot be controlled, namely the entry of form data via East Asian or Russian hotlines!