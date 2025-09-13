XSS is a problem for scripts. This example shows a robust policy that handles local assets, Google Fonts, and your special nonce-protected inline script.
````    
<?php

// 1. Generate the nonce ONCE per request.

$nonce = base64_encode(random_bytes(16));

// 2. Define your policy sources.

$csp_directives = [
    // By default, only allow things from our own domain.
    "default-src" => "'self'",

    // For scripts, allow our own domain AND our special inline script.
    "script-src" => "'self' 'nonce-{$nonce}'",

    // For styles, allow our own domain and Google Fonts.
    "style-src" => "'self' https://fonts.googleapis.com",

    // Google Fonts needs to load font files from its own domain.
    "font-src" => "https://fonts.gstatic.com",

    // Example: If you load images from your domain and a CDN.
    "img-src" => "'self' https://my-image-cdn.com"
];

// 3. Build the final header string.
$header = "Content-Security-Policy: ";
foreach ($csp_directives as $directive => $value) {
    $header .= "{$directive} {$value}; ";
}

// 4. Send the header to the browser.
header($header);

?>
<!-- Your HTML starts here -->
<!DOCTYPE html>
<html>
<head>
    <!-- ✅ ALLOWED: Covered by style-src 'self' -->
    <link rel="stylesheet" href="/css/main.css">

    <!-- ✅ ALLOWED: Covered by style-src https://fonts.googleapis.com -->
    <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Roboto">
</head>
<body>

    <!-- ✅ ALLOWED: Covered by script-src 'self' -->
    <script src="/js/app.js"></script>

    <!-- ✅ ALLOWED: It has the correct nonce -->
    <script nonce="<?php echo $nonce; ?>">
    <?php
        if (!empty($page->jQueryCode)) {
            echo '$(function(){' . "\n";
            echo $page->jQueryCode . "\n";
            echo '});';
        }
    ?>
    </script>

    <!-- ❌ BLOCKED by default! The browser console will show a CSP error. -->
    <script>var test = 1;</script>

</body>
</html>
  
A CSP must account for all assets. The header() call in PHP is essential because it allows you to dynamically insert the per-request nonce. 
You cannot achieve this level of security with a static .htaccess file. 
The best practice is to manage your entire CSP within your PHP application (evtl. in the settings.php of a theme).