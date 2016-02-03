The full EFC formula requires a number of arguments from the user, which can lead to a poor user experience. To address this issue, a "simplified" EFC formula is provided for users who simply want a rough estimate of their EFC.

This "simplified" approach is not actually a different formula; instead, an alternate validation method is used when retrieving and validating user input. This alternate method uses some assumptions about the user's input values to create a set of arguments that can be passed to the `EfcCalculator`.

The following code example demonstrates this process:

```php
// Configure autoloading
spl_autoload_register(function ($class) {

	// NOTE: Update this code to point to the location of your "src" directory
	include 'src/' . $class . '.php';
	
});

// Import namespaces
use Ucsb\Sa\FinAid\AidEstimation\Utility\AidEstimationValidator;
use Ucsb\Sa\FinAid\AidEstimation\Utility\EfcCalculatorFactory;
use Ucsb\Sa\FinAid\AidEstimation\Utility\RawSimpleDependentEfcCalculatorArguments;

// NOTE: Update this code code to point to the location of your "constants" directory
EfcCalculatorFactory::$constantsPath = 'constants/';

// Collect user input
$rawArgs = new RawSimpleDependentEfcCalculatorArguments();

$rawArgs->maritalStatus = "married";
$rawArgs->stateOfResidency = "california";

$rawArgs->parentIncome = "123000";
$rawArgs->parentOtherIncome = "5678";
$rawArgs->parentIncomeEarnedBy = "both";
$rawArgs->parentIncomeTax = "24600";
$rawArgs->parentAssets = "3200";

$rawArgs->studentIncome = "5600";
$rawArgs->studentOtherIncome = "200";
$rawArgs->studentIncomeTax = "1120";
$rawArgs->studentAssets = "0";

$rawArgs->numberInCollege = "1";
$rawArgs->numberInHousehold = "3";

// Validate user input
$validator = new AidEstimationValidator();
$args = $validator->validateSimpleDependentEfcCalculatorArguments($rawArgs);

// If validation fails, display errors
if ($validator->hasErrors())
{
	// Display errors
}
else
{
	// Calculate EFC
	$calculator = EfcCalculatorFactory::getEfcCalculator("1617");
	$profile = $calculator->getDependentEfcProfile($args);

	echo $profile->expectedFamilyContribution;
}
```

## Assumptions

To reduce the number of arguments supplied estimator, the following values are "assumed":

* "Age of Oldest Parent" is 45
* "Parent's AGI" is equal to "Parent's Income"
* Parents are tax filers
* "Parent's Untaxed Income and Benefits" is equal to "Parent's Other Income"
* "Parent's Additional Financial Information" is zero
* "Student's AGI" is equal to "Student's Income"
* Student is a tax filer
* "Student's Untaxed Income and Benefits" is equal to "Student's Other Income"
* "Student's Additional Financial Information" is zero
* "Parent's Cash, Savings, and Checking" is equal to "Parent's Assets"
* "Parent's Net Worth of Investments" is zero
* "Parent's Net Worth of Business and/or Investment Farm" is zero
* "Student's Cash, Savings, and Checking" is equal to "Student's Assets"
* "Student's Net Worth of Investments" is zero
* "Student's Net Worth of Business and/or Investment Farm" is zero
* Student is NOT qualified for simplified formula
* Student is enrolled for nine months