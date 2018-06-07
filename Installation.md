# Installation:

* 1 - Download latest build from Nuget ![NuGet This app ](http://flauschig.ch/nubadge.php?id=Unickq.SpecFlow.Selenium)

* 2 - Create App.config
* 3 - Add following config sections to config  
```xml
<configSections>
    <section name="specFlow" type="TechTalk.SpecFlow.Configuration.ConfigurationSectionHandler, TechTalk.SpecFlow" />
    <section name="autofac" type="Autofac.Configuration.SectionHandler, Autofac.Configuration" />
</configSections>
````
* 4 - Add specFlow parameters to config
```xml
<specFlow>
    <unitTestProvider name="Unickq.SpecFlow.Selenium" />
    <generator allowDebugGeneratedFiles="true" markFeaturesParallelizable="true"/>
    <plugins>
      <add name="Unickq.SpecFlow.Selenium"/>
    </plugins>
</specFlow>
```
* 5 - Add browser component services to autofac section
```xml
<autofac>
   <components>
      <component name="Chrome" type="OpenQA.Selenium.Chrome.ChromeDriver, WebDriver" service="OpenQA.Selenium.IWebDriver, WebDriver" instance-scope="per-dependency" />
      <component name="ChromeIphone" type="Unickq.SpecFlow.Selenium.Local.ChromeDriver, Unickq.SpecFlow.Selenium.SpecFlowPlugin" service="OpenQA.Selenium.IWebDriver, WebDriver" instance-scope="per-dependency">
         <parameters>
            <parameter name="capabilities">
               <dictionary>
                  <item key="arguments" value="--window-size=395,687" />
                  <item key="mobileEmulation" value="iPhone 6" />
               </dictionary>
            </parameter>
         </parameters>
      </component>
   </components>
</autofac>
```
* 6 - Add @Browser:Chrome to your feature file.
* 7.1 - Get and use **IWebDriver** instance 
```csharp
ScenarioContext.Get<IWebDriver>("Driver")
``` 
from **static** scenario context. 
* 7.2 - Create basic class for step binding classes if you want to use Parallelizable attributes in tests.
```csharp
    public class SeleniumHelperBinding
    {
        protected readonly ScenarioContext ScenarioContext;
        protected readonly IWebDriver Browser;

        protected SeleniumHelperBinding(ScenarioContext scenarioContext)
        {
            if (scenarioContext == null) throw new ArgumentNullException("scenarioContext");
            ScenarioContext = scenarioContext;
            Browser = scenarioContext.GetWebDriver();
        }
    }
```
* 8 - Enjoy 🙋