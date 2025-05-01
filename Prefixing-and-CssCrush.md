Prefixing of css-files is necessary as long as the various browsers are not fully compatible to the CSS3 - standard.

Typesetter runs also at shared hostings without node.js, and therefore the use of inbuilt prefixers is limited. For this case are mixins for Lessphp and ScssPHP included. 

* For Css is the solution to use an inbuilt prefixer like CssCrush or to use an [online-prefixer](https://autoprefixer.github.io/)

Typesetter has under include/thirdparty/css-crush a minimizer and prefixer [Csscrush](https://github.com/gtbu/css-crush-p8), which is not yet implemented in demo-themes.  

You have to initialize it in a template (settings.php) with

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