** The development of Xampp 8.2 has stopped **

* At https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/ is the old [Xampp 8.2.12 portable](xampp-portable-windows-x64-8.2.12-0-VS16.zip)
which you can unpack (7-zip) for installation in a directory like e:\xampp83\ and start the setup_xampp.bat.

* **PHP** : At https://windows.php.net/download/ is for Php 8.3 : VS16 x64 **Non Thread Safe** - 8.3 -  zip.

* For 8.3 You can unzip the non thread safe ...8.3.zip  into the Xampp - php directory (overwrite) and also into the \php\windowsXamppPhp - directory (overwrite).  Then start setup_xampp.bat and then xampp-control and start Apache

* After it go to http://localhost/dashboard/phpinfo.php ans look at the php-version.  - But this patch is rather incomplete :

### For php 8.3 , 8.4 and 8.5 
_patches of the Apache-files would be necessary_ like replacement old libssh2.dll and more. 

So i recommend [**Laragon 8 portable**](https://github.com/leokhoa/laragon/releases/tag/8.1.0) or a licensed version, where You can paste all php-versions under bin/php  and also use apache- and nginx-versions (for usage are demo-videos at Youtube). If You have the error that intl is not installed, please add a [nts-php-version](https://windows.php.net/downloads/releases/) under bin/php und configure Laragon tu use it.

***

*** ** Free Alternatives** are 
* Xampp Lite 8.3 ** https://sourceforge.net/projects/xampplite/files/8.3/8.3.14/x64/  (portable) 
* Xampp Lite 8.4 ** https://sourceforge.net/projects/xampplite/files/8.4/8.4.1/x64/php-man-de/ (portable) 
Xammp-Lite needs a nts-php-version !
* https://www.wampserver.com/en/download-wampserver-64bits/ Wamp Server 3.3.7 (filehorse) 

***

** **Please do not to forget** ** : In the php.ini **activate** gd (for php 7 : gd2), intl and zip-extensions -- in lines 944, 947 and 975 of php.ini (remove the ;)

![php-ini](https://github.com/gtbu/Typesetter5-Versions-Themes-Plugins/blob/main/x_Cms/xampp-ini.jpg)
