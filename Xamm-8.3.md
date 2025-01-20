** For those users who wait for Xampp with php8.3 **

* At https://windows.php.net/download/  is the VS16 x64 Thread Safe - 8.3 -  zip.

* At https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/  is the old [Xampp 8.2.12 portable](xampp-portable-windows-x64-8.2.12-0-VS16.zip)
which you can unpack (7-zip) for installation like e:\xampp83\

* Then unzip the thread safe ...8.3.zip  into the Xampp - php directory (overwrite) and also into the \php\windowsXamppPhp - directory (overwrite).

* Then start setup_xampp.bat and then xampp-control and start Apache

* after it go to http://localhost/dashboard/phpinfo.php 

(not to forget : in the php.ini : **activate** intl and zip-extensions )

P.S.: Evtl. problems with php_curl.dll come from the old libssh2.dll in /apache/bin which needs exchange with the new one from /php/ext  


*** Alternatives are 
* https://www.wampserver.com/en/download-wampserver-64bits/ Wamp Server 3.3.7 (filehorse)  
* Xampp Lite https://sourceforge.net/projects/xampplite/files/8.4/8.4.1/x64/php-man-de/ ---  ( oder Zamp-Gui php8.3 )