This page describes the supported `reportValue` options. This options are data that can be parsed in a report and uploaded to a speadsheet. The report value should be specified in [columns.column.reportValue](https://github.com/klvl/allure-revision/wiki/Configuration#columnscolumnreportvalue) of the config.json. Check te table below for information.

| Report value          | Meaning                                                                                                            |
| --------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `package`             | The package name.                                                                                                  |
| `name`                | The test name.                                                                                                     |
| `fullName`            | The full name test value, e.g. `com.package.TestClass.myTestMethodName`.                                           |
| `epic`                | The test epic (e.g. when test is marked with Allure's `@Epic`.                                                     |
| `feature`             | The test feature (e.g. when test is marked with Allue's `@Feature`.                                                |
| `story`               | The test story (e.g. when test is marked with Allure's `@Story`.                                                   |
| `suite`               | The test suite.                                                                                                    |
| `status`              | The test status name.                                                                                              |
| `message`             | The assertion message and/or reason of failure.                                                                    |
| `shortMessage`        | The assertion message before `\n` sign.                                                                            |
| `stepFailed`          | The step name which failed a test.                                                                                 |
| `category`            | The defect category name.                                                                                          |
| `severity`            | The test severity (e.g. when test tis marked with Allure's @Severity).                                             |
| `retry`               | The boolean value ("TRUE/FALSE") which indicates whether test was retried.                                         |
| `retriesCount`        | The amount of test retries                                                                                         |
| `retriesStatusChange` | The bolean value ("TRUE/FALSE") which indicates whether test status was changed after retry.                       |
| `newFailed`           | The bolean value ("TRUE/FALSE") which indicates whether test passed in a previous test run but failed in current.  |
| `newPassed`           | The bolean value ("TRUE/FALSE") which indicates whether test failed in a previous test run but passed in current.  |
| `newBroken`           | The bolean value ("TRUE/FALSE") which indicates whether test passed in a previous test run but brroken in current. |
| `link`                | The links which were added by Allure's @Link/@Issue/@Tms.                                                          |
| `flaky`               | The boolean value ("TRUE/FALSE") which inddicatets wither test is falky.                                           |
| `durationMs`          | The test duration in milliseconds.                                                                                 |
| `durationSec`         | The test duration in seconds.                                                                                      |
| `durationMin`         | The test duration in minutes.                                                                                      |
| `durationHrs`         | The test duration in hours.                                                                                        |
