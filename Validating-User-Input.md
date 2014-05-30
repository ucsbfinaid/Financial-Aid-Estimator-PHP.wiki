Since the EFC calculation requires a significant number of input values from the user, a utility class is
provided to handle the validation of raw user input:

```php
$rawArgs = new RawDependentEfcCalculatorArguments();

// Utility function for retrieving POST values
function getPost($key) {
	return isset($_POST[$key]) ? htmlentities($_POST[$key]) : null;
}

// Collect user input
$rawArgs->oldestParentAge = getPost('oldest-parent-age');
$rawArgs->maritalStatus = getPost('marital-status');
$rawArgs->stateOfResidency = getPost('state-of-residency');

$rawArgs->isFirstParentWorking = getPost('first-parent-working');
$rawArgs->firstParentWorkIncome = getPost('first-parent-work-income');
$rawArgs->isSecondParentWorking = getPost('second-parent-working');
$rawArgs->secondParentWorkIncome = getPost('second-parent-work-income');
$rawArgs->isStudentWorking = getPost('student-working');
$rawArgs->studentWorkIncome = getPost('student-work-income');

$rawArgs->parentAgi = getPost('parent-agi');
$rawArgs->areParentsTaxFilers = getPost('are-parents-tax-filers');
$rawArgs->parentIncomeTax = getPost('parent-income-tax');
$rawArgs->parentUntaxedIncomeAndBenefits = getPost('parent-untaxed-income-and-benefits');
$rawArgs->parentAdditionalFinancialInfo = getPost('parent-additional-financial-information');

$rawArgs->studentAgi = getPost('student-agi');;
$rawArgs->isStudentTaxFiler = getPost('is-student-tax-filer');
$rawArgs->studentIncomeTax = getPost('student-income-tax');
$rawArgs->studentUntaxedIncomeAndBenefits = getPost('student-untaxed-income-and-benefits');
$rawArgs->studentAdditionalFinancialInfo = getPost('student-additional-financial-information');

$rawArgs->parentCashSavingsChecking = getPost('parent-cash-savings-checking');
$rawArgs->parentInvestmentNetWorth = getPost('parent-investment-net-worth');
$rawArgs->parentBusinessFarmNetWorth = getPost('parent-business-farm-net-worth');

$rawArgs->studentCashSavingsChecking = getPost('student-cash-savings-checking');
$rawArgs->studentInvestmentNetWorth = getPost('student-investment-net-worth');
$rawArgs->studentBusinessFarmNetWorth = getPost('student-business-farm-net-worth');

$rawArgs->numberInHousehold = getPost('number-in-household');
$rawArgs->numberInCollege = getPost('number-in-college');

$rawArgs->monthsOfEnrollment = "9";
$rawArgs->isQualifiedForSimplified = "false";

// Validate user input
$validator = new AidEstimationValidator();
$args = $validator->validateDependentEfcCalculatorArguments($rawArgs);

if ($validator->hasErrors())
{
	// Logic for displaying errors
}
else
{
	// Logic for continuing on with calculation
}
```

In this example, the raw, text input from the user is assigned to corresponding properties on a
`RawDependentEfcCalculatorArguments` object. This object is fed to the `validateDependentEfcCalculatorArguments`
function on the `AidEstimationValidator` object, which parses the raw user values into a
`DependentEfcCalculatorArguments` object that can be passed to the `EfcCalculator`.

If errors occur during the parsing/validation process, they are assigned to the `$errors` field of
the the `AidEstimationValidator` object.

Possible validation errors include providing letters where numbers are expected, negative numbers where only
positive values are allowed, or a higher number of household members in college than in
the household.

## Full Example

A full example is provided in the [sample web application](https://github.com/ucsbfinaid/Financial-Aid-Estimator-PHP/blob/master/example/full/dependent.php).