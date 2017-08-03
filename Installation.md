# Installation:

* 1 - Download latest build from Nuget ![NuGet This app ](http://flauschig.ch/nubadge.php?id=Unickq.SeleniumHelper)

* 2 - Create App.config
* 3 - Add following config sections to config  
```
<configSections>
    <section name="specFlow" type="TechTalk.SpecFlow.Configuration.ConfigurationSectionHandler, TechTalk.SpecFlow" />
    <section name="autofac" type="Autofac.Configuration.SectionHandler, Autofac.Configuration" />
</configSections>
````
* 4 - Add specFlow parameters to config
```
<specFlow>
    <unitTestProvider name="UnickqNUnit" />
    <generator allowDebugGeneratedFiles="true" markFeaturesParallelizable="true"/>
    <plugins>
      <add name="Unickq.SeleniumHelper" path="..\SpecflowSelenium\bin\Release" />
    </plugins>
</specFlow>
```
* 5 - Add browser component services to autofac section
```
<autofac>
    <components>
      <component name="Chrome" type="OpenQA.Selenium.Chrome.ChromeDriver, WebDriver"
                 service="OpenQA.Selenium.IWebDriver, WebDriver" instance-scope="per-dependency">
      </component>
    </components>
</autofac>
```
* 6 - Add @Browser:Chrome to your feature file.
* 7.1 - Get and use **IWebDriver** instance ```ScenarioContext.Get<IWebDriver>("Driver")``` from **static** scenario context. 
* 7.2 - Create basic class for step binding classes if you want to use Parallelizable attributes in tests.
```
    public class SeleniumHelperBinding
    {
        protected readonly ScenarioContext ScenarioContext;
        protected readonly IWebDriver Browser;

        protected SeleniumHelperBinding(ScenarioContext scenarioContext)
        {
            if (scenarioContext == null) throw new ArgumentNullException("scenarioContext");
            ScenarioContext = scenarioContext;
                Browser = scenarioContext.Get<IWebDriver>("Driver");
        }
    }
```
* 8 - Enjoy 🙋