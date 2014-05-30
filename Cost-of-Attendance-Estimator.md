The PHP Financial Aid Estimator project includes a utility for easily estimating cost of attendance. To use this feature, complete the following steps:

1. Download the [latest source code](https://github.com/ucsbfinaid/Financial-Aid-Estimator-PHP/archive/master.zip)
2. Upload the `src` directory to a location on your web server
3. Upload the `constants` directory to a location on your web server as well
4. Create a file within the `constants` directory named `AidEstimationConstants1314` with the following code:

```php
class AidEstimationConstants1314
{
   // Out-of-State Fees
   public $outOfStateFees = 5879;

   // Cost of Attendance Values
   public $costOfAttendanceValues = array(

      // Undergraduate Cost of Attendance Values
      'undergraduate' => array(

         // Undergraduate, Off-Campus Cost of Attendance Values
         'offcampus' => array(

            'Tuition and Fees' => array(
               'description' => 'Includes cost of education, university health care, and miscellaneous university fees',
               'value' => 1234
            ),

            'Room and Board' => array(
               'description' => 'Includes rent, food, and utilities',
               'value' => 5678
            ),

            'Books and Supplies' => array(
               'description' => 'Includes books and supplies',
               'value' => 9123
            ),

            'Other Expenses' => array(
               'description' => 'Includes transportation, loan fees, and miscellaneous personal expenses',
               'value' => 4567
            )

         ),

         // Undergraduate, On-Campus Cost of Attendance Values
         'oncampus' => array(

            'Tuition and Fees' => array(
               'description' => 'Includes cost of education, university health care, and miscellaneous university fees',
               'value' => 1234
            ),

            'Room and Board' => array(
               'description' => 'Includes rent, food, and utilities',
               'value' => 5678
            ),

            'Books and Supplies' => array(
               'description' => 'Includes books and supplies',
               'value' => 9123
            ),

            'Other Expenses' => array(
               'description' => 'Includes transportation, loan fees, and miscellaneous personal expenses',
               'value' => 4567
            )

         )

      ),

      // Graduate Cost of Attendance Values
      'graduate' => array(

         // Graduate, Off-Campus Cost of Attendance Values
         'offcampus' => array(

            'Tuition and Fees' => array(
               'description' => 'Includes cost of education, university health care, and miscellaneous university fees',
               'value' => 1234
            ),

            'Room and Board' => array(
               'description' => 'Includes rent, food, and utilities',
               'value' => 5678
            ),

            'Books and Supplies' => array(
               'description' => 'Includes books and supplies',
               'value' => 9123
            ),

            'Other Expenses' => array(
               'description' => 'Includes transportation, loan fees, and miscellaneous personal expenses',
               'value' => 4567
            )

         ),

         // Graduate, On-Campus Cost of Attendance Values
         'oncampus' => array(

            'Tuition and Fees' => array(
               'description' => 'Includes cost of education, university health care, and miscellaneous university fees',
               'value' => 1234
            ),

            'Room and Board' => array(
               'description' => 'Includes rent, food, and utilities',
               'value' => 5678
            ),

            'Books and Supplies' => array(
               'description' => 'Includes books and supplies',
               'value' => 9123
            ),

            'Other Expenses' => array(
               'description' => 'Includes transportation, loan fees, and miscellaneous personal expenses',
               'value' => 4567
            )

         )

      )

   );
}
```

You can now use the cost of attendance estimator:

```php
// Configure autoloading
spl_autoload_register(function ($class) {

	// NOTE: Update this code to point to the location of your "src" directory
	include 'src/' . $class . '.php';

});

use Ucsb\Sa\FinAid\AidEstimation\EducationLevel;
use Ucsb\Sa\FinAid\AidEstimation\HousingOption;
use Ucsb\Sa\FinAid\AidEstimation\Utility\CostOfAttendanceEstimatorFactory;

// NOTE: Update this code code to point to the location of your "constants" directory
CostOfAttendanceEstimatorFactory::$constantsPath = 'constants/';

$coaEstimator = CostOfAttendanceEstimatorFactory::getCostOfAttendanceEstimator("1314");
$coa = $coaEstimator->getCostOfAttendance(EducationLevel::Undergraduate, HousingOption::OffCampus);

$item = $coa->items[0];

echo $item->name; // "Tuition and Fees"
echo $item->description; // "Includes cost of education, university health care, and miscellaneous university fees"
echo $item->value; // "1234"
```