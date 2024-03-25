Typesetter has under include/thirdparty/css-crush a minimizer and prefixer [Csscrush](https://github.com/peteboere/css-crush/tree/master), which is not yet implemented.

You must initialize it in a template (settings.php) with

<code>
require_once ('include/thirdparty/css-crush/CssCrush.php');

use CssCrush\Crush;
</code>
and call it in the template with
<code>
$file1 = __DIR__ . '/stylecrush.css';  (better ->  colordir)

echo csscrush_tag($file1); 

</code>

P.S.: You should not minimize already prefixed files ! Leave them in the styles.css and make a seperate stylecrush.css for unprefixed files
