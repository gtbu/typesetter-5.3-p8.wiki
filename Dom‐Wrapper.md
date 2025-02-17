The [PHP-Dom Wrapper](https://github.com/scotteh/php-dom-wrapper) is a useful tool for templates. It is similar to jquery but at the php8-level. Another similar old tool would be _phpquery_ which is no longer supported.

* It is now in the CMS at include/thirdparty/dom/  and loaded with : require 'vendor/autoload.php';

* Please look at the [Documentation](https://github.com/gtbu/Typesetter-5.3-p8/blob/main/include/thirdparty/dom/README.md)

* About [PHP - Document Object Model](https://www.php.net/manual/de/book.dom.php) (manual)


A basic autoloader  is 👍 
<pre>

spl_autoload_register(function ($class) {
    $prefix = 'Scotteh\\DOMWrapper\\';
    $base_dir = __DIR__ . '/path/to/domwrapper/src/';

    $len = strlen($prefix);
    if (strncmp($prefix, $class, $len) !== 0) {
        return; // class does not use the prefix
    }

    $relative_class = substr($class, $len);

    $file = $base_dir . str_replace('\\', '/', $relative_class) . '.php';

    if (file_exists($file)) {
        require $file;
    }
});
 and : require_once __DIR__ . '/vendor/scotteh/php-dom-wrapper/autoloader.php';
</pre>