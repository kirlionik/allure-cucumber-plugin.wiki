### For define **Severity** of Scenario you should use annotation:

* @SeverityLevel.BLOCKER 
* @SeverityLevel.CRITICAL
* @SeverityLevel.NORMAL
* @SeverityLevel.MINOR
* @SeverityLevel.TRIVIAL

### Example:
```cucumber
  @SeverityLevel.BLOCKER
  Scenario: Check sum
   Given ...
   When ...
   Then ...
```