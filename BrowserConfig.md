# Browser configuration in App.config

### Chrome
```
<component name="Chrome" type="OpenQA.Selenium.Chrome.ChromeDriver, WebDriver"
                 service="OpenQA.Selenium.IWebDriver, WebDriver" instance-scope="per-dependency">
</component>
```
### Firefox
```
<component name="Firefox" type="OpenQA.Selenium.Firefox.FirefoxDriver, WebDriver"
                 service="OpenQA.Selenium.IWebDriver, WebDriver" instance-scope="per-dependency">
</component>
```
### Internet Explorer
```
<component name="IE" type="OpenQA.Selenium.InternetExplorer.InternetExplorerDriver, WebDriver"
                 service="OpenQA.Selenium.IWebDriver, WebDriver" instance-scope="per-dependency">
</component>
```
### Edge
```
<component name="Firefox" type="OpenQA.Selenium.Edge.EdgeDriver, WebDriver"
                 service="OpenQA.Selenium.IWebDriver, WebDriver" instance-scope="per-dependency">
</component>
```
### Safari
```
<component name="Firefox" type="OpenQA.Selenium.Safari.SafariDriver, WebDriver"
                 service="OpenQA.Selenium.IWebDriver, WebDriver" instance-scope="per-dependency">
</component>
```
### Opera
```
<component name="Opera" type="OpenQA.Selenium.Opera.OperaDriver, WebDriver"
                 service="OpenQA.Selenium.IWebDriver, WebDriver" instance-scope="per-dependency">
</component>
```
### PhantomJS
```
<component name="PhantomJS" type="OpenQA.Selenium.PhantomJS.PhantomJSDriver, WebDriver"
                 service="OpenQA.Selenium.IWebDriver, WebDriver" instance-scope="per-dependency">
</component>
```