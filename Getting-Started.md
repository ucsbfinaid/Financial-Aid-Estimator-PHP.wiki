To begin using the EFC calculator, complete the following steps:

1. Download the [latest source code](https://github.com/ucsbfinaid/Financial-Aid-Estimator-PHP/archive/master.zip)
2. Upload the `src` directory to a location on your web server
3. Upload the `constants` directory to a location on your web server as well
4. Create a PHP file with the following code:

```php
// Configure autoloading
spl_autoload_register(function ($class) {

	// NOTE: Update this code to point to the location of your "src" directory
	// if it's not in the same directory as this file
	include 'src/' . $class . '.php';
	
});

// Import namespaces
use Ucsb\Sa\FinAid\AidEstimation\EfcCalculation\Arguments\DependentEfcCalculatorArguments;
use Ucsb\Sa\FinAid\AidEstimation\EfcCalculation\HouseholdMember;
use Ucsb\Sa\FinAid\AidEstimation\Utility\EfcCalculatorFactory;

// NOTE: Update this code code to point to the location of your "constants" directory
// if it's not in the same directory as this file
EfcCalculatorFactory::$constantsPath = 'constants/';

$calculator = EfcCalculatorFactory::getEfcCalculator("1617");

$arguments = new DependentEfcCalculatorArguments();
$arguments->monthsOfEnrollment = 9;
$arguments->numberInHousehold = 2;
$arguments->numberInCollege = 1;

$mother = new HouseholdMember();
$mother->isWorking = true;
$mother->workIncome = 123000;
$arguments->firstParent = $mother;

$student = new HouseholdMember();
$student->isWorking = true;
$student->workIncome = 12000;
$arguments->student = $student;

$profile = $calculator->getDependentEfcProfile($arguments);
echo $profile->expectedFamilyContribution;
```

A full, working version of the EFC Calculator is provided in the `example` directory.