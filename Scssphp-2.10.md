Typesettercms uses the inbuilt scssphp - compiler 1.12 which is sufficient for Bootstrap up to 5.3 - but it is not fully DART - Sass - compatible. 

* The developers at [github /scssphp](https://github.com/scssphp/scssphp) developed a version 2.10 which is almost Dart - compatible. It uses just not one scssphp-directory but several libraries. 

* The new compiler is now for choice : If You want to use it : 

Renname /include/tool/Output/Css2.10.php to Css.php (before Css.php to Css1.12.php)

## Bootstrap 6
Mit scssphp in Version 2.1 ist Bootstrap 6 direkt leider nicht kompilierbar.

Das hat einen technischen Grund:

Das Sass-Modulsystem (@use / @forward): Bootstrap 6 setzt konsequent und vollständig auf das offizielle, moderne Sass-Modulsystem (@use und @forward).

Die Einschränkung von scssphp: Der PHP-basierte Compiler scssphp (selbst in Version 2.x) unterstützt dieses moderne @use-Modulsystem strukturell nicht (bekannterweise bricht er beim ersten @use-Befehl mit einer Fehlermeldung wie „Sass modules are not implemented yet“ ab). Er unterstützt im Wesentlichen nur das alte @import-Verfahren, das Bootstrap noch bis Version 5 genutzt hat.

* Es bleibt nur die Rückkehr zu css (oder die remote Kompilierung über einen Dart-Server)