Typesettercms uses the inbuilt scssphp - compiler 1.12 which is sufficient for Bootstrap up to 5.3 - but it is not fully DART - Sass - compatible. 

* The developers at [github /scssphp](https://github.com/scssphp/scssphp) developed a version 2.10 which is almost Dart - compatible. It uses just not one scssphp-directory but several libraries. 

* The new compiler is now for choice : If You want to use it : 

Renname /include/tool/Output/Css2.10.php to Css.php (before Css.php to Css1.12.php)

## Bootstrap 6
Bootstrap 6 cannot be compiled directly using version 2.1 of scssphp.

There is a technical reason for this:

The Sass module system (@use / @forward): Bootstrap 6 relies consistently and entirely on the official, modern Sass module system (@use and @forward).

The limitation of scssphp: The PHP-based compiler scssphp (even in version 2.x) does not structurally support this modern @use module system (it is known to fail upon encountering the first @use command, throwing an error such as "Sass modules are not implemented yet"). It essentially only supports the legacy @import method, which Bootstrap used up until version 5.

* The only remaining options are to revert to using CSS (or to perform remote compilation via a Dart server).