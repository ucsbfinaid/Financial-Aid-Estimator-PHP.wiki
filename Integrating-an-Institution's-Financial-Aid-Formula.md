Given the variation in how each university calculates financial aid eligibility, the PHP Financial Aid Estimator project does not directly include logic for estimating financial aid at a particular university. Instead, the PHP Financial Aid Estimator provides tools to _support_ creating a financial aid estimator specific to each institution's financial aid methodology.

Thus, each institution's financial aid estimator will make use of one or more tools from the library, including:

* [Core EFC Formula](Getting-Started) or [Simplified Formula](Simplified-Formula)
* [Validation](Validating-User-Input)
* [Cost of Attendance Estimator](Cost-of-Attendance-Estimator)
* [Award Ranges](Using-Award-Ranges)

The following code sample demonstrates one way in which these pieces could be combined in a web application for a particular institution:

```php
<?php
spl_autoload_register(function ($class) {
    include 'src/' . $class . '.php';
});

use Ucsb\Sa\FinAid\AidEstimation\AwardRange;
use Ucsb\Sa\FinAid\AidEstimation\EducationLevel;
use Ucsb\Sa\FinAid\AidEstimation\EfcCalculation\UnitedStatesStateOrTerritory;
use Ucsb\Sa\FinAid\AidEstimation\HousingOption;
use Ucsb\Sa\FinAid\AidEstimation\Utility\AidEstimationValidator;
use Ucsb\Sa\FinAid\AidEstimation\Utility\CostOfAttendanceEstimatorFactory;
use Ucsb\Sa\FinAid\AidEstimation\Utility\EfcCalculatorFactory;
use Ucsb\Sa\FinAid\AidEstimation\Utility\RawSimpleDependentEfcCalculatorArguments;

EfcCalculatorFactory::$constantsPath = 'constants/';
CostOfAttendanceEstimatorFactory::$constantsPath = 'constants/';

// Utility function for retrieving POST values
function getPost($key) {
    return isset($_POST[$key]) ? htmlentities($_POST[$key]) : null;
}

// Collect user input using simplified formula
$rawArgs = new RawSimpleDependentEfcCalculatorArguments();

$rawArgs->maritalStatus = getPost('marital-status');
$rawArgs->stateOfResidency = getPost('state-of-residency');

$rawArgs->parentIncome = getPost('parent-income');
$rawArgs->parentOtherIncome = getPost('parent-other-income');
$rawArgs->parentIncomeEarnedBy = getPost('parent-income-earned-by');
$rawArgs->parentIncomeTax = getPost('parent-income-tax');
$rawArgs->parentAssets = getPost('parent-assets');

$rawArgs->studentIncome = getPost('student-income');
$rawArgs->studentOtherIncome = getPost('student-other-income');
$rawArgs->studentIncomeTax = getPost('student-income-tax');
$rawArgs->studentAssets = getPost('student-assets');

$rawArgs->numberInCollege = getPost('number-in-college');
$rawArgs->numberInHousehold = getPost('number-in-household');

// Validate user input
$validator = new AidEstimationValidator();
$args = $validator->validateSimpleDependentEfcCalculatorArguments($rawArgs);

// If validation fails, display errors
if ($validator->hasErrors())
{
	// Logic to display errors
}
else
{
	// Calculate EFC
	$calculator = EfcCalculatorFactory::getEfcCalculator("1314");
	$profile = $calculator->getDependentEfcProfile($args);

	// Determine Cost of Attendance
	$coaEstimator = CostOfAttendanceEstimatorFactory::GetCostOfAttendanceEstimator("1314");
	$coa = $coaEstimator->getCostOfAttendance(EducationLevel::Undergraduate, HousingOption::OnCampus);

	// Use calculated EFC values and COA values to estimate financial aid
	$selfHelp = 0;
	$grant = 0;
	$altHelp = 0;

	$selfHelpRange = AwardRange::getRangeFromValue($selfHelp, 1000);
	$grantRange = AwardRange::getRangeFromValue($grant, 1000);
	$altHelpRange = AwardRange::getRangeFromValue($altHelp, 1000);

	if ($args->stateOfResidency != UnitedStatesStateOrTerritory::California)
	{
		// Logic for displaying out-of-state status
	}
	
	// Display PC/SC/EFC and estimated Financial Aid to user
}
```