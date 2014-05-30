The PHP Financial Aid Estimator project includes an `AwardRange` class to easily create and display "ranged" values for use in displaying financial aid estimations.

See the following examples for how to use this class:

```php
// Configure autoloading
spl_autoload_register(function ($class) {

	// NOTE: Update this code to point to the location of your "src" directory
	include 'src/' . $class . '.php';
	
});

// Import namespaces
use Ucsb\Sa\FinAid\AidEstimation\AwardRange;

$range = new AwardRange(500, 1000);
echo $range; // $500.00 - $1000.00

// Negative numbers are set to zero
$range = new AwardRange(-100, 300);
echo $range; // $0.00 - $300.00

// If the upper and lower values are the same, only one value is displayed
$range = new AwardRange(600, 600);
echo $range; // $600.00

// A static utility method is also provided to create a range given a base value and a lower/upper "buffer"
$range = AwardRange::GetRangeFromValue(4200, 500, 300);
echo $range; // $3700.00 - $4500.00
```