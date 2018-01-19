## SoapUI (Groovy)
### URL Sample
```html
http://${#Project#URL}${#Project#URL_CreateScheduler};${#TestSuite#session}
```
### Handle Jsessionid
```Groovy
// You can get http header of "Set-Cookie" from "login someone" test step in soapUI
def setCookie = testRunner.testCase.testSteps["GetToken"].testRequest.response.responseHeaders["Set-Cookie"]
// if you want to get JSESSIONID=value, use this regular expression
re = /(JSESSIONID=[A-Za-z0-9]+)/
matcher = ( setCookie =~ re )
def jsesid = matcher[0][0]
def (key, value) = jsesid.tokenize('=')
// confirm the JSESSIONID with log.info
log.info "$jsesid"
log.info "$key=$value"
// Set the ID to TestCase cookie property
//def tc = testRunner.testCase.testSuite.getTestCaseByName("sample testcase")
//tc.setPropertyValue("cookie","$jsesid")

return "jsessionid="+value
```
### Get Properties
```Groovy
def testDataFolder = testRunner.testCase.testSuite.getPropertyValue("OutputFolder");
```
### Get Test Step
```Groovy
def martMap = testRunner.testCase.testSuite.project.testSuites["CheckMartValide"].testCases["TC00_Init_Config"]
.testSteps["MartMap_Temp"];
```
### Set property in content
```Groovy
context.setProperty( "reportsConfig", reportsConfig )
```
### Run test step
```Groovy
testRunner.testCase.testSuite.project.testSuites["CheckMartValide"].testCases["TC00_Init_Config"]
.testSteps["InitialConfig"].run(testRunner, context);

def TS_CreateScheduler = testRunner.testCase.testSteps["CreateScheduler"];
TS_CreateScheduler.run(testRunner, context);
```
### Get EndPoint
```Groovy
def responseData = TS_CreateScheduler.testRequest.response.getResponseHeaders();
def statusCode = responseData["#status#"];
def endPoint = TS_CreateScheduler.testRequest.messageExchange.getEndpoint();
```