In PHP 8.1 and later versions the function strftime [is deprecated](https://www.php.net/manual/de/function.strftime.php) . In 8/25 the Symfony polyfills were added to version 5.3.1 to improve compatibility with older plugins.

strftime([string] $format, [?] [int] $timestamp = [null]: [string]|[false]

* To sustain compatibility with old plugins, the old strftime was replaced with an emulated function strftime und added as [strftime.php](https://github.com/gtbu/Typesetter-5.3-p8/blob/main/include/thirdparty/time/strftime.php), so that old code still functions. Of Course this polyfill is can not be a full replacement - the original strftime was written as a huge lib for apache.

* You can instead use the DateTimeImmutable class to achieve similar functionality as the strftime() function.

$date = new DateTimeImmutable('now');
echo $date->format('%B %d, %Y'); // Outputs "March 24, 2024"

$now = new \DateTimeImmutable();<br>
$timestamp = $now->setTimezone(new \DateTimeZone('UTC'));

$day = new \DateTimeImmutable('2024-03-24');<br>
$day->setTimezone(new \DateTimeZone('UTC'));

$week = ($timestamp->format('z') - $day->format('z')) / 7;<br>
$week = 1 + floor($week);

$week_number = sprintf('% 2u', $week);<br>

$day_of_week = $timestamp->format('w');<br>
$day_of_week = 1 + $day_of_week;

$day_of_week_number = sprintf('% 2u', $day_of_week);

$time = $timestamp->format('H:i:s');<br>
$time_number = sprintf('% 2u', $time);

$date = $timestamp->format('d.m.Y');<br>
$date_number = sprintf('% 2u', $date);

$hour = $timestamp->format('G');<br>
$hour_number = sprintf('% 2u', $hour);

$minute = $timestamp->format('g');<br>
$minute_number = sprintf('% 2u', $minute);

$day = $timestamp->format('j');<br>
$day_number = sprintf('% 2u', $day);

$month = $timestamp->format('m');<br>
$month_number = sprintf('% 2u', $month);

$year = $timestamp->format('Y');<br>
$year_number = sprintf('% 2u', $year);

$week_number_of_year = sprintf('% 2u', $timestamp->format('W'));

$day_of_year = $timestamp->format('z') + 1;<br>
$day_of_year_number = sprintf('% 2u', $day_of_year);

$hour_of_day = $timestamp->format('H');<br>
$hour_of_day_number = sprintf('% 2u', $hour_of_day);

$minute_of_hour = $timestamp->format('i');<br>
$minute_of_hour_number = sprintf('% 2u', $minute_of_hour);

$second = $timestamp->format('s');<br>
$second_number = sprintf('% 2u', $second);

echo "$week_number_of_year-$week_number-$day_number_of_year\n";<br>
echo "$hour_number:$minute_number:$second_number\n";<br>
echo "Day of week number: $day_of_week_number\n";<br>
echo "Date: $date_number\n";<br>
echo "Hour: $hour_number\n";<br>
echo "Minute: $minute_number\n";<br>
echo "Year: $year_number\n";<br>
echo "Month: $month_number\n";<br>
echo "Week number: $week_number\n";<br>
echo "Day of year: $day_of_year_number\n";<br>
echo "Hour of day: $hour_of_day_number\n";<br>
echo "Minute of hour: $minute_of_hour_number\n";<br>
echo "Second: $second_number\n";

$date = DateTimeImmutable::createFromFormat('j-M-Y', '15-Feb-2009');<br>
echo $date->format('Y-m-d');


P-S. : Meanwhile the Symfony - polyfilles have been added to Typesetter CMS which emulate Time and Intl in the error-case