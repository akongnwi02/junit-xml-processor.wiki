### Why this library?

As a QA automation engineer working with other teammates, tracking tests and updating the test case document is quite painful

* Updating the document before implementing each test is time consuming
* When members forget to include an automated test in the test case document, we can have redundant tests being implemented which increases runtime of all the tests

### What this library does
This library tries to solve the problem of having to update the test case document each time
* New test cases implemented are automatically available on the googlesheet
* Implemented test cases are always up-to-date with the test case document together with their status

### How to integrate this library into your project
1. Install through one of the following means
* Require with composer `composer require devert/phpunit-reporter`
* Include the library in your composer.json file for the project
```json
{
    "require": {
        "devert/phpunit-reporter": "1.0"
    }
}
```
2. You have to do a little update in the naming convention of the your test cases
* Your suites should be named with the underscore format for example **api_applicant_gateway** this will become a sheet on the google spreadsheet. Hence create a sheet **Api Applicant Gateway** in the google spreadsheet
* Name the parent directory of each test suite in the following format e.g **100_Login** be aware that in the test case document, you'll have a **Category** called **Login** and the name of the Class will become the **Sub category** for example **ApplicantLoginCest** which will have a number of test cases 
* Write the test case in camel case gherkin language since they become the test scenario on the sheet. For example **givenIamApplicantWhenIprovideMyUsernameAndPasswordThenILoginSuccessfully**

When you follow the above naming convention, this what you have as output for a particular test case

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
| Component             | Test Scenario                                                                          | Category | Sub category    | Signature                                                                                                    | Run 1  | Run 2  |
|-----------------------|----------------------------------------------------------------------------------------|----------|-----------------|--------------------------------------------------------------------------------------------------------------|--------|--------|
| Api Applicant Gateway | Given I am applicant when I provide my username and password then I login successfully | Login    | Applicant Login | /tests/100_Login/ApplicantLoginCest:givenIamApplicantWhenIprovideMyUsernameAndPasswordThenILoginSuccessfully | FAILED | PASSED |
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

3. Download your google credentials file from their [website](https://developers.google.com)

4. Create a google spreadsheet and name each sheet with the test suite name as described above

5. Create a json configuration file containing the following 
* Path to the xml output file
* Path to the google credentials file downloaded
* The spreadsheet Id

```json
    {
      "spreadsheetId": "1lfoCKSJz3yfd6TsWmVt8idLFFjfgwOU9e2Yu4NOv1KI",
      "google-credentials": "google-credentials.json",
      "xml": "report.xml"
    }
```
6. Implement and execute the test cases to generate the xml output file then run the command `php report -f path/to/config_file`

### How test cases are processed

* If a test case has no assertions, i.e empty test, it is flagged as **SKIPPED** 
* When updating the spreadsheet, if a test case in the document cannot longer  be found in the xml file, meaning it can no longer be traced, the test is deleted from the sheet
* If a new test has been implemented in the code, a new entry will be created in the sheet and the previous run status set to **empty**
