How to update from very old versions is described in the [Wiki of version 5.2](https://github.com/gtbu/Typesetter5.2/wiki/Updating-from-old-versions).

* For an update from 5.2 to 5.3 You should at first make a backup under "Tools -> Export". 

* Then exchange the include-directory with the include-directory of the version 5.3.

* After This You should exchange the addons and the themes in their directories.

* Problems may arise with some old plugins, which have php-deprecations under php 7.x , which are now bugs in php 8.x. 

* Since version 5.3.2, this problem has been largely resolved by the Symfony polyfills (i.e., only old deprecations that already occur in PHP 5 are still relevant).

