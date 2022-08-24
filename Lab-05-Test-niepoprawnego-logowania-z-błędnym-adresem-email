# Lab 05
<br/>

1. Stwórz nową klasę w folderze `Tests` o nazwie `Lab05LoginWithIncorrectEmailTests`
2. Stwórz metodę testową `ShouldNotLoginWithIncorrectEmail` w klasie `Lab05LoginWithIncorrectEmailTests`.
3. Wykonaj kroki jak w przypadku poprawnego logowania [Lab 03](Lab-03-Test-poprawnego-logowania), wpisując w pole email zły adres email np `test`.
4. Po kliknięciu w "Log in" pojawią się notyfikacje o niepoprawnym logowaniu.
5. Wykonaj asercje sprawdzające czy te informacje się pojawiły:
    * Pierwsza asercja sprawdzająca czy nad polem email pojawił się czerwony napis "The Email field is not a valid e-mail address.":
    ```csharp
    IWebElement emailError = driver.FindElement(By.CssSelector("#Email-error"));
    Assert.AreEqual("The Email field is not a valid e-mail address.", emailError.Text);
    ```
    * Druga asercja sprawdzająca czy lista błędów logowania zawiera błąd "The Email field is not a valid e-mail address."
    
    Rozwiązanie nr 1 – Old School (użycie pętli for):
    ```csharp
    // Old school - Walidacja czy zadany błąd istnieje na liście błędów
    var validationErrors = driver.FindElements(By.CssSelector(".validation-summary-errors>ul>li"));
    bool doesErrorExists = false;

    for (int i = 0; i < validationErrors.Count(); i++)
    {
        if (validationErrors[i].Text.Equals("The Email field is not a valid e-mail address."))
        {
            doesErrorExists = true;
            break;
        }
    }
    Assert.IsTrue(doesErrorExists);
    ```
    
    Rozwiązanie nr 2 – New School (użycie Linq):
    ```csharp
    // New school (LINQ) - Walidacja czy zadany błąd istnieje na liście błędów
    var doesErrorExists = validationErrors.Any(error => error.Text.Equals("The Email field is not a valid e-mail address."));
    Assert.IsTrue(doesErrorExists);
    ```
---
<details>
  <summary>Rozwiązanie:</summary>
  
```csharp
[Test]
public void ShouldNotLoginWithIncorrectEmail()
{
    IWebDriver driver = new ChromeDriver();
    driver.Manage().Timeouts().ImplicitWait = TimeSpan.FromSeconds(10);
    driver.Manage().Window.Maximize();
    driver.Navigate().GoToUrl("http://spc-app-sprint4.azurewebsites.net/");

    IWebElement emailTxt = driver.FindElement(By.CssSelector("#Email"));
    emailTxt.SendKeys("test");

    IWebElement passwordTxt = driver.FindElement(By.CssSelector("#Password"));
    passwordTxt.SendKeys("Test1!");

    IWebElement loginBtn = driver.FindElement(By.CssSelector("button[type=submit]"));
    loginBtn.Click();

    IWebElement emailError = driver.FindElement(By.CssSelector("#Email-error"));
    Assert.AreEqual("The Email field is not a valid e-mail address.", emailError.Text);


    // Old school - Walidacja czy zadany błąd istnieje na liście błędów
    var validationErrors = driver.FindElements(By.CssSelector(".validation-summary-errors>ul>li"));
    bool doesErrorExists = false;

    for (int i = 0; i < validationErrors.Count(); i++)
    {
        if (validationErrors[i].Text.Equals("The Email field is not a valid e-mail address."))
        {
            doesErrorExists = true;
            break;
        }
    }
    Assert.IsTrue(doesErrorExists);

    // New school (LINQ) - Walidacja czy zadany błąd istnieje na liście błędów
    doesErrorExists = validationErrors.Any(error => error.Text.Equals("The Email field is not a valid e-mail address."));
    Assert.IsTrue(doesErrorExists);

    driver.Quit();
}
```
</details>
