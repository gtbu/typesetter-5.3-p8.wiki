Typesettercms uses the inbuilt scssphp - compiler 1.12 which is sufficient for Bootstrap up to 5.3 - but it is not fully DART - Sass - compatible. 

* The developers at [github /scssphp](https://github.com/scssphp/scssphp) developed a version 2.10 which is almost Dart - compatible. It uses just not one scssphp-directory but several libraries. 

* The new compiler is now for choice : If You want to use it : 

Renname /include/tool/Output/Css2.10.php to Css.php (before Css.php to Css1.12.php)