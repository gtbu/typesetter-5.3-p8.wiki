In PHP 8.1 and later versions the function strftime [is deprecated](https://www.php.net/manual/de/function.strftime.php) 

strftime([string] $format, [?] [int] $timestamp = [null]: [string]|[false]

* To sustain compatibility the old strftime was [replaced with an emulated function strftime](https://gist.github.com/bohwaz/42fc223031e2b2dd2585aab159a20f30) und added as [strftime.php](https://github.com/gtbu/Typesetter-5.3-p8/blob/main/include/thirdparty/time/strftime.php) so that old code still functions.

* You can also  use the DateTimeImmutable class to achieve similar functionality as the strftime() function.
$date = new DateTimeImmutable('now');
echo $date->format('%B %d, %Y'); // Outputs "March 24, 2024"