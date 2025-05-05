Prefixing of css-files is necessary as long as the various browsers are not fully compatible to the CSS3 - standard.

Typesetter runs also at shared hostings without node.js, and therefore the use of inbuilt prefixers is limited. For this case are mixins for Lessphp and ScssPHP included. 

* For Css is the solution to use an inbuilt prefixer like CssCrush or to use an [online-prefixer](https://autoprefixer.github.io/)

Typesetter has under include/thirdparty/css-crush a **minimizer and prefixer** [Csscrush](https://github.com/gtbu/css-crush-p8), 
which is not yet implemented in Typesetter - demo-themes.  

A documentation is at [Echoplex](https://the-echoplex.net/csscrush/).

You have to initialize it in a theme (for example in settings.php) with
<code>
require_once ('include/thirdparty/css-crush/CssCrush.php');

use CssCrush\Crush;
</code>
and call it in the template with
<code>
$file1 = __DIR__ . '/stylecrush.css';  (better ->  colordir)

echo csscrush_tag($file1); 
</code>

***
<pre>
Examples :

$options = [
    'minify' => true,         // Keep minimization enabled (default)
    'vendor-target' => 'none',  // Crucial: Disable vendor prefixing
    'boilerplate' => false,     // Optional: Remove the header comment
];

    // --- Example 1: Default Behavior (Minified) ---
    // You don't *need* to pass options if you want the defaults,
    // but being explicit can be clearer.
    echo "<!-- Default CSS (Minified) -->\n";
    $options_default = ['minify' => true]; // Explicitly setting the default
    echo csscrush_tag($inputFile, $options_default);
    echo "\n\n";


    // --- Example 2: Without Minification ---
    echo "<!-- CSS Without Minification -->\n";
    $options_no_minify = ['minify' => false];
    echo csscrush_tag($inputFile, $options_no_minify);
    echo "\n\n";


    // --- Example 3: Without Minification, adding HTML attributes ---
    echo "<!-- CSS Without Minification, with ID -->\n";
    $options_no_minify = ['minify' => false];
    $tag_attributes = ['id' => 'main-styles', 'media' => 'screen'];
    echo csscrush_tag($inputFile, $options_no_minify, $tag_attributes);
    echo "\n\n";


    // --- Example 4: Using csscrush_file to get only the URL ---
    echo "<!-- Manually created link tag (No Minification) -->\n";
    $options_no_minify = ['minify' => false];
    $processed_css_url = csscrush_file($inputFile, $options_no_minify);

    if ($processed_css_url) {
        // Note: You might need to adjust the path depending on your web root vs script location
        // csscrush_file usually returns a web-accessible relative path.
        echo '<link rel="stylesheet" href="' . htmlspecialchars($processed_css_url) . '" type="text/css" media="all">' . "\n";
    } else {
        echo "<!-- CSS Processing Error: csscrush_file failed -->\n";
    }
    echo "\n\n";


    // --- Example 5: Setting other options (e.g., source maps, output dir) ---
    echo "<!-- CSS With Source Map (implies no minification often) -->\n";
    // Note: Source maps generally work best with unminified code for debugging.
    // CSS Crush might automatically disable minification if source maps are enabled.
    // Check the specific version's documentation if needed.
    $options_sourcemap = [
        'source_map' => true,
        'minify'     => false, // Be explicit if you want readable output + map
        'output_dir' => APP_ROOT . '/css-cache', // Specify a writable cache directory
        'versioning' => 'query', // Add ?v=... query string for cache busting
    ];
    // Ensure the output directory exists and is writable by the web server!
    $outputDir = APP_ROOT . '/css-cache';
    if (!is_dir($outputDir)) {
        mkdir($outputDir, 0775, true); // Create recursively with appropriate permissions
    }
    if (!is_writable($outputDir)) {
         error_log("CSS Crush output directory is not writable: " . $outputDir);
         echo "<!-- CSS Processing Error: Output directory not writable -->";
    } else {
        echo csscrush_tag($inputFile, $options_sourcemap);
    }
    echo "\n\n";

    ?>
</pre>
***
<pre>
By default, when CSS Crush encounters an @import rule pointing to a local CSS file 
(using a relative or absolute filesystem path), it will:

**  Locate the File: It finds the CSS file specified in the @import rule 
    (relative to the file containing the @import).

**  Read the Content: It reads the entire content of the imported file.

**  Process the Content: It processes the imported CSS just like the main file. This means:

    * Variables are resolved.

    * Mixins are expanded.

    * Vendor prefixes are added where needed.

    * Other CSS Crush features are applied.

Nested @import rules within that file are also processed recursively.

* Inline the Content: It takes the processed content from the imported file and inserts it 
directly into the main output CSS file, replacing the original @import rule.

* Handle Media Queries: If the @import rule had media queries associated with it 
(e.g., @import url("print.css") print;), CSS Crush is smart enough to wrap the entire imported and 
processed content within the corresponding @media block 
(e.g., @media print { /* content of print.css */ }).

Benefit: This behavior is generally desirable because it combines multiple CSS files into a single file, 
reducing the number of HTTP requests the browser needs to make, which improves page load performance.

- Handling External Imports (URLs) -

If CSS Crush encounters an @import rule that points to an external URL 
(e.g., https://, http://, or protocol-relative //), 
it does not try to fetch and process that remote file. Instead:

- Leaves it As-Is: It keeps the @import url(...) rule intact.

- Moves it to the Top: According to the CSS specification, @import rules (except for @charset) must come 
before any other rules in a stylesheet. CSS Crush respects this and moves all unprocessed external 
@import rules to the very beginning of the final output file.

*  File Not Found: If a local @import points to a file that doesn't exist or isn't readable, CSS Crush 
will likely generate a warning or error (depending on configuration) and skip that import.

*  Circular Imports: CSS Crush has protection against circular imports (e.g., a.css imports b.css, and 
b.css imports a.css) to prevent infinite loops. It will typically detect this and stop processing the loop.
</pre>

***

P.S.: You should not minimize already prefixed files ! Leave them in the styles.css and make a seperate stylecrush.css 
for unprefixed files