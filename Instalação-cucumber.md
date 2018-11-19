Siga este tutorial [link](https://proandroiddev.com/be-da-developer-cucumber-on-android-cfd07773e59d).

Na classe `Instumentation` adicione a anotação:

`@CucumberOptions(
        features = "features",
        glue = "br.com.belapp.belapp.test")`
`public class Instrumentation extends MonitoringInstrumentation {...`