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
1. This method should define the jasmine test(s) by using the jasmine methods exposed by the environment that was passed in to the class constructor. Three commonly used methods that are exposed by the jasmine environment are `describe`, `it`, and `expect`. Any jasmine method exposed by the jasmine environment can be used in the Test class to define your test.  

The test runner will perform the following tasks:  

1. instanciate a `Jasmine` environment.
1. instanciate a `JasmineReporters.TerminalReporter` reporter
1. attach the terminal reporter to the jasmine environment
1. collect a list of all files in the `specDir` directory that match the `specFiles` filter.  
1. instanciate the `Test` class defined in each spec file, passing it the jasmine environment, and execute the `load` method exposed by the `Test` class.  
1. execute the `execute` method exposed by the jasmine environment.

The result of these tasks is that each test spec described is executed in order and the results are reported on the terminal.
    
## Example Spec File
`   
     
    import {ProjectedPayCalculator} from 'calculators/ProjectedPayCalculator';  
    
    export class Test {  
        constructor(env) {  
            describe = env.describe;  
            it = env.it;  
            expect = env.expect;  
        }  
    
        load () {  
            describe('ProjectedPayCalculator',() => {  
                it('should multiply invest with combination', () => {  
                    let calculatorUnderTest = new ProjectedPayCalculator();  
                    expect(calculatorUnderTest.calculate(1,2)).toBe(2);  
                    expect(calculatorUnderTest.calculate(2,2)).toBe(4);  
                });  
            });  
        }  
    }  

`