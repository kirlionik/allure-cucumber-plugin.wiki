### Issue links
For add **Issue links** to Scenario you should use annotation:
* @Issue("bugId-108")
* Add to allure.properties key: `allure.issues.tracker.pattern=<url_to_issue_tracker>/%s`

### Example:
**Feature file:**
```cucumber
  @Issue("bugId-108")
  Scenario Outline: Check sum A and B
   Given ...
   When ...
   Then ...
```
**allure.properties file:**
```properties
allure.issues.tracker.pattern=https://github.com/kirlionik/allure-cucumber-plugin/issues/%s
```