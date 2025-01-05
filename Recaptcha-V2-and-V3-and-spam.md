Typesetter still uses google recaptcha v2 and not yet v3.

* You can get the numbers for both at Google : https://www.google.com/recaptcha/admin/create or reCAPTCHA keys "for websites (multilang)":https://cloud.google.com/recaptcha/docs/create-key-website

For implementation of the new "recaptcha v3":https://developers.google.com/recaptcha/docs/v3  You can add the html-code of the following examples with "ckeditor -> souce-code" into the contact-page and the necessary php-code into the settings.php (also links to javascript-files) , which You will find parallel to the template.php of the selected theme. 

* "dev.to - recaptcha 3":https://dev.to/thedevdrawer/implementing-recaptcha-v3-1mm6

* "Stackoverflow : recaptcha 3 - example":https://stackoverflow.com/questions/51507695/google-recaptcha-v3-example-demo

** For simple security is a spam-plugin with numbers in the CMS under "available plugins".

Another way is a Apache-Filter like "SpamAssassin":https://de.wikipedia.org/wiki/SpamAssassin.

However, there is one type of spam that cannot be controlled, namely the entry of form data via East Asian or Russian hotlines!