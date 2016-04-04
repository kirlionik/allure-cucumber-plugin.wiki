### Test Case ID
For add **Test Case ID** to Scenario you should use annotation:
* @TestCaseId("example-99")
* Add to allure.properties key: `allure.tests.management.pattern=<url_to_tm_tracker>/%s`

### Example:
**Feature file:**
```cucumber
  @TestCaseId("example-99")
  Scenario Outline: Check sum A and B
   Given ...
   When ...
   Then ...
```
**allure.properties file:**
```properties
allure.tests.management.pattern=https://github.com/kirlionik/allure-cucumber-plugin/issues/%s
```