# Spec File Location and Filter
The testRunner is configured by the contents of testRunner.json.  
The location of spec files is defined by the `specDir` property.  
The spec files that will be run is defined by the `specFiles` property.  
## Example
`{
  "specDir": "./test",
  "specFiles": "\\.[sS]pec\\.js$"
}`
# Creating A Test Spec File
Each spec file is a class definition that defines a test that will be run by the test runner. The test runner uses jasmine to execute any tests that have been defined within the current jasmine environment. This means that each of our spec files must attach the definitions that they create to the current jasmine environment. It also means that our test runner must create the jasmine environment and then link each definition to this environment. For this to work in an system where our test runner can dynamicaly load and run any number of tests the following must be done.

1. Each spec must define and export a class called `Test`.
1. This class must define a constructor that takes a parameter being the jasmine environment defined by the test runner.
1. The class must expose a public method called `load`.
1. This method should define the jasmine test(s) by using the jasmine methods exposed by the environment that was passed in to the class constructor. Three commonly used methods that are exposed by the jasmine environment are `describe`, `it`, and `expect`.